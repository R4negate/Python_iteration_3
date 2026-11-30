# 03. Parquet i jawny schemat eksportu

[Cwiczenia](../zadania/03_parquet_i_schemat.md)

Pracujemy na malej tabeli zapisanej w kodzie. Przyklady wykonujemy kolejno w jednym pliku lub konsoli; nie potrzebujemy projektu ani wejsciowych CSV.

W pustym katalogu cwiczenia zainstaluj biblioteki:

```powershell
python -m pip install pandas pyarrow
```

Pandas przechowuje nasz DataFrame. PyArrow jest biblioteka, ktora potrafi zapisac i odczytac Parquet oraz opisac typy jego kolumn. Parquet to format pliku, nie kolejna biblioteka.

## 1. Problem: CSV nie zapisuje informacji o typach kolumn

W CSV widzimy tekst, np. 001001 i 12050. Przy odczycie musimy zdecydowac, czy to identyfikator i liczba groszy, czy dwie zwykle liczby. Nieostrozny odczyt moze usunac zera wiodace z ID.

**Rozwiazanie:** gdy przekazujemy dalej przygotowana tabele, mozemy zapisac ja jako Parquet, razem z typami.

| CSV | Parquet |
| --- | --- |
| Tekst z separatorem; mozna go obejrzec w edytorze. | Format binarny; do odczytu uzywamy biblioteki. |
| Typy trzeba ustalic przy odczycie. | Plik przechowuje typy kolumn i informacje o brakach. |
| Wygodny do prostego przekazania danych. | Wygodny do przechowywania tabel do dalszych obliczen. |

Parquet przechowuje dane kolumnowo, wewnatrz grup wierszy. Jesli raport potrzebuje tylko ID i kwoty, czytnik moze odczytac te kolumny bez odczytywania wartosci pozostalych kolumn. Kompresja pozwala dodatkowo ograniczyc rozmiar pliku.

To nie oznacza, ze kazdy maly Parquet bedzie mniejszy i szybszy od CSV. Znaczenie maja wielkosc tabeli, jej zawartosc i sposob odczytu.

## 2. Problem: chcemy zapisac DataFrame i pozniej go odtworzyc

**Rozwiazanie:** zapisujemy Parquet bez technicznego indeksu Pandas.

```python
from pathlib import Path

import pandas as pd

orders = pd.DataFrame({
    "order_id": pd.Series(["001001", "001002", "001003"], dtype="string"),
    "amount_grosze": pd.Series([12050, 0, 25000], dtype="int64"),
    "country": pd.Series(["PL", None, "DE"], dtype="string"),
    "ordered_at_utc": pd.to_datetime([
        "2024-08-01T08:00:00Z",
        "2024-08-02T09:00:00Z",
        "2024-08-03T11:00:00Z",
    ], utc=True),
})

output_dir = Path("parquet_examples")
output_dir.mkdir(parents=True, exist_ok=True)
path = output_dir / "orders.parquet"

orders.to_parquet(path, engine="pyarrow", compression="snappy", index=False)
restored = pd.read_parquet(path, engine="pyarrow")

print(restored["order_id"].tolist())
print(restored["amount_grosze"].tolist())
print(restored["country"].isna().tolist())
print(restored["ordered_at_utc"].iloc[0].isoformat())
```

Wynik:

```text
['001001', '001002', '001003']
[12050, 0, 25000]
[False, True, False]
2024-08-01T08:00:00+00:00
```

- dtype="string" zachowuje ID jako tekst, razem z zerami wiodacymi.
- amount_grosze zawiera calkowite grosze; 12050 oznacza 120,50 PLN. Zero nie jest brakiem.
- utc=True tworzy kolumne czasu UTC. Zapis zachowuje informacje o strefie.
- Path opisuje sciezke; operator / dolacza nazwe pliku.
- mkdir tworzy katalog. parents=True pozwala utworzyc brakujace katalogi nadrzedne, exist_ok=True dopuszcza katalog juz istniejacy.
- to_parquet zapisuje tabele; engine wybiera biblioteke obslugujaca format.
- compression="snappy" wlacza bezstratna kompresje: nie zmienia kwot ani tekstow.
- index=False pomija indeks Pandas. order_id pozostaje zwykla kolumna i trafia do pliku.
- read_parquet odtwarza dane jako DataFrame.

Plik powstaje w parquet_examples wzgledem katalogu roboczego. Ponowne wykonanie zapisu pod ta sama sciezka nadpisuje plik; to nie jest dopisywanie kolejnej partii rekordow.

## 3. Problem: z duzej tabeli potrzebujemy tylko dwoch kolumn

**Rozwiazanie:** wskazujemy potrzebne kolumny podczas odczytu, zamiast wczytywac cala tabele i dopiero potem je wybierac.

```python
selected = pd.read_parquet(
    path,
    engine="pyarrow",
    columns=["order_id", "amount_grosze"],
)
print(selected.columns.tolist())

large_orders = pd.read_parquet(
    path,
    engine="pyarrow",
    columns=["order_id", "amount_grosze"],
    filters=[("amount_grosze", ">=", 10000)],
)
print(large_orders["order_id"].tolist())
```

Wynik to ['order_id', 'amount_grosze'] oraz ['001001', '001003'].

columns wybiera kolumny wyniku. filters opisuje warunek: nazwa kolumny, operator, wartosc. W drugim odczycie zostaja tylko kwoty od 10000 groszy.

Czytnik moze pominac czesci pliku, gdy pozwalaja na to informacje zapisane w Parquet. Sam filtr nie gwarantuje jednak, ze dla kazdego pliku uda sie uniknac odczytania wszystkich grup wierszy.

## 4. Problem: chcemy miec te same typy w kazdym eksporcie

Automatyczne rozpoznanie typow bywa wygodne, ale odbiorca pliku moze wymagac konkretnej struktury: ID jako tekst, kwota jako liczba calkowita, czas w UTC.

**Rozwiazanie:** definiujemy jawny schemat, czyli liste nazw, typow i zasad dopuszczania brakow.

```python
import pyarrow as pa
import pyarrow.parquet as pq

schema = pa.schema([
    pa.field("order_id", pa.string(), nullable=False),
    pa.field("amount_grosze", pa.int64(), nullable=False),
    pa.field("country", pa.string(), nullable=True),
    pa.field("ordered_at_utc", pa.timestamp("us", tz="UTC"), nullable=False),
])

if orders.columns.tolist() != schema.names:
    raise ValueError("Niepoprawne kolumny lub ich kolejnosc")

table = pa.Table.from_pandas(
    orders,
    schema=schema,
    preserve_index=False,
    safe=True,
)
typed_path = output_dir / "orders_typed.parquet"
pq.write_table(table, typed_path, compression="snappy")

print(schema)
```

Schemat opisuje:

| Pole | Typ | Czy brak jest dozwolony? |
| --- | --- | --- |
| order_id | string: tekst | nie |
| amount_grosze | int64: liczba calkowita | nie |
| country | string: tekst | tak |
| ordered_at_utc | timestamp w UTC, z precyzja mikrosekund | nie |

pa i pq to aliasy importow. pa.field opisuje jedna kolumne, a pa.schema laczy pola w schemat. nullable=False zabrania braku wartosci; nie zabrania pustego tekstu ani liczby zero. "us" oznacza mikrosekundy.

pa.Table.from_pandas tworzy tabele Arrow z naszego DataFrame. Tabela Arrow to obiekt w pamieci, jeszcze nie plik. schema okresla docelowe typy, preserve_index=False pomija indeks, a safe=True zabrania niebezpiecznej konwersji, np. obciecia czesci ulamkowej kwoty. Dopiero pq.write_table zapisuje te tabele jako Parquet.

Sprawdzamy tez liste kolumn. Samo przekazanie schema do from_pandas nie jest kontrola zakazujaca wszystkich dodatkowych kolumn: niewskazane pola moga zostac pominiete.

## 5. Problem: liczba z ulamkiem mialaby zostac zapisana jako calkowite grosze

**Rozwiazanie:** nie pozwalamy, aby konwersja po cichu zgubila czesc kwoty.

```python
bad_orders = orders.copy()
bad_orders["amount_grosze"] = [12050.5, 0.0, 25000.0]

try:
    pa.Table.from_pandas(
        bad_orders,
        schema=schema,
        preserve_index=False,
        safe=True,
    )
except pa.ArrowInvalid:
    print("Odrzucono ulamek grosza")
```

Wynik to Odrzucono ulamek grosza. Wyjatek pojawia sie przed zapisem. Nie zaokraglamy 12050.5 do poprawnego grosza i nie wylaczamy kontroli przez safe=False.

safe=True nie jest zakazem kazdego float: wartosc 12050.0 moze zostac bez straty zamieniona na int64. Jesli wymagamy rowniez konkretnego typu wejsciowego, sprawdzamy go osobno.

Schemat nie jest jednak kompletem regul biznesowych. int64 dopuszcza liczby ujemne, a string dowolny tekst. Jesli kwota nie moze byc ujemna albo status ma byc tylko paid, pending lub cancelled, takie reguly sprawdzamy osobnymi warunkami przed zapisem.

## 6. Problem: nie ma rekordow, ale odbiorca nadal potrzebuje tabeli

**Rozwiazanie:** zapisujemy pusta tabele z tym samym schematem, bez dopisywania sztucznych rekordow.

```python
empty_orders = orders.iloc[0:0].copy()
empty_table = pa.Table.from_pandas(
    empty_orders,
    schema=schema,
    preserve_index=False,
    safe=True,
)
empty_path = output_dir / "empty_orders.parquet"
pq.write_table(empty_table, empty_path, compression="snappy")

empty_restored = pq.read_table(empty_path)
print(empty_restored.num_rows)
print(empty_restored.schema.equals(schema, check_metadata=False))
```

Wynik to 0 i True. Plik ma zero rekordow, ale nadal opisuje cztery kolumny i ich typy. Nie jest plikiem o rozmiarze zero bajtow.

iloc[0:0] wybiera zero wierszy, zachowujac kolumny i ich typy Pandas. Jawny schemat dodatkowo ustala kontrakt Arrow, w tym dopuszczalnosc brakow. Pusta tabela i tabela z jednym wierszem brakow to rozne dane.

## 7. Problem: plik powstal, ale czy ma oczekiwana strukture?

**Rozwiazanie:** odczytujemy rzeczywisty schemat i porownujemy go z wymaganym.

```python
actual_schema = pq.read_schema(typed_path)

if not actual_schema.equals(schema, check_metadata=False):
    raise ValueError("Nieoczekiwany schemat pliku")

typed_restored = pq.read_table(typed_path).to_pandas()
print(typed_restored.columns.tolist())
print(typed_restored["amount_grosze"].sum())
print(typed_restored["country"].isna().sum())
```

Wynik to ['order_id', 'amount_grosze', 'country', 'ordered_at_utc'], nastepnie 37050 oraz 1.

read_schema odczytuje opis kolumn bez wczytywania calej tabeli danych. equals sprawdza nazwy, kolejnosc, typy i dopuszczalnosc brakow. check_metadata=False pomija dodatkowe metadane, np. opis pochodzenia z Pandas, a nie same typy kolumn.

Zgodny schemat nie dowodzi jeszcze zgodnosci wartosci. Dlatego sprawdzamy tez kwoty, braki i identyfikatory. Nieistniejacy plik ma zglosic blad odczytu, a nie udawac poprawnej pustej tabeli.

## Najwazniejsze rozroznienia

- DataFrame i tabela Arrow sa obiektami w pamieci; Parquet jest formatem zapisu na dysku.
- Schemat okresla strukture danych; osobne warunki sprawdzaja reguly biznesowe.
- Brak danych, zerowa kwota i pusta tabela nie oznaczaja tego samego.
- Bezposredni zapis pod istniejaca sciezka nadpisuje plik; nie jest automatycznym dopisaniem rekordow.

## Dokumentacja

- [Apache Parquet: format kolumnowy](https://parquet.apache.org/docs/overview/)
- [Pandas: zapis Parquet](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_parquet.html)
- [Pandas: odczyt Parquet](https://pandas.pydata.org/docs/reference/api/pandas.read_parquet.html)
- [Arrow: Table.from_pandas i schemat](https://arrow.apache.org/docs/python/generated/pyarrow.Table.html)
- [Arrow: odczyt schematu Parquet](https://arrow.apache.org/docs/python/generated/pyarrow.parquet.read_schema.html)
