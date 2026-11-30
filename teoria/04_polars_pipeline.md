# 04. Polars i Pandas: te same dane, inny sposob pracy

[Cwiczenia](../zadania/04_polars_pipeline.md)

Przyklady wykonujemy kolejno w jednym pliku lub konsoli. Wszystkie dane tworzymy w kodzie; nie potrzebujemy projektu ani plikow z poprzednich lekcji.

```powershell
python -m pip install pandas pyarrow "polars>=1,<2"
```

pd bedzie aliasem Pandas, a pl aliasem Polars. Obie biblioteki maja DataFrame i Series, ale ich metody nie sa identyczne.

## 1. Problem: znamy Pandas, wiec po co nam Polars?

Pandas i Polars sluza do pracy z tabelami: filtrowania, transformacji, grupowania i laczenia danych. Polars nie jest formatem pliku ani baza danych. Nie jest tez nakladka na Pandas: ma wlasny silnik obliczen.

**Rozwiazanie:** poznajemy roznice, zamiast uczyc sie drugiej skladni bez powodu.

| Obszar | Pandas | Polars |
| --- | --- | --- |
| Wybor danych | Kolumny, maski i operacje takie jak loc. | Wyrazenia w select, filter i with_columns. |
| Indeks wierszy | Ma indeks; etykiety moga uczestniczyc w dopasowywaniu danych. | Nie ma indeksu wierszy takiego jak Pandas; klucze przechowujemy w kolumnach. |
| Dodanie kolumny | Czesto przypisanie df["nowa"] = ... | Zwykle with_columns, ktore zwraca nowy DataFrame. |
| Moment wykonania | Zwykle operacje na DataFrame wykonuja sie od razu. | DataFrame dziala od razu; LazyFrame pozwala najpierw zbudowac plan. |
| Wykonanie obliczen | Wiele operacji kolumnowych korzysta z gotowych, zoptymalizowanych mechanizmow. | Wiele operacji moze wykorzystywac kilka rdzeni procesora i optymalizacje planu lazy. |

W praktyce Polars moze ograniczyc czas obliczen i ilosc niepotrzebnie odczytywanych danych. Nie oznacza to, ze zawsze bedzie szybszy albo zawsze zuzyje mniej pamieci. To zalezy od danych i operacji.

Pandas ma szeroki ekosystem narzedzi do analizy danych. Jezeli istniejacy kod dziala poprawnie i wystarczajaco szybko, sam fakt istnienia Polars nie jest powodem do przepisywania projektu. Polars warto sprawdzic przy rozbudowanych transformacjach tabel, szczegolnie gdy mozemy opisac je operacjami na kolumnach.

## 2. Problem: chcemy wykonac te same obliczenia w obu bibliotekach

**Rozwiazanie:** tworzymy dwie tabele z dokladnie tych samych rekordow.

```python
import pandas as pd
import polars as pl

data = [
    {"order_id": 1, "customer_id": 10, "country": "PL", "status": "paid", "amount_grosze": 12050},
    {"order_id": 2, "customer_id": 20, "country": "DE", "status": "pending", "amount_grosze": 8000},
    {"order_id": 3, "customer_id": 10, "country": "PL", "status": "paid", "amount_grosze": 0},
    {"order_id": 4, "customer_id": 30, "country": "DE", "status": "paid", "amount_grosze": 25000},
    {"order_id": 5, "customer_id": 40, "country": "CZ", "status": "cancelled", "amount_grosze": 5000},
    {"order_id": 6, "customer_id": 50, "country": "UNKNOWN", "status": "paid", "amount_grosze": 0},
]

pandas_orders = pd.DataFrame(data)
polars_orders = pl.DataFrame(data)

print(pandas_orders.shape)
print(polars_orders.shape)
print(polars_orders.schema)
```

Obie tabele maja shape (6, 5). schema pokazuje nazwy i typy Polars: tutaj liczby calkowite Int64 oraz tekst String. Kwoty sa calkowitymi groszami; 12050 oznacza 120,50 PLN.

Wazne rozroznienie:

```python
column = polars_orders["amount_grosze"]
expression = pl.col("amount_grosze")

print(type(column).__name__)
print(type(expression).__name__)
print(polars_orders.select(expression).shape)
```

Wynik to Series, Expr i (6, 1).

column zawiera wartosci. pl.col tworzy wyrazenie, czyli opis operacji na kolumnie o podanej nazwie. Samo wyrazenie nie ma jeszcze danych. select stosuje je do konkretnej tabeli i zwraca wybrane kolumny.

## 3. Problem: chcemy wybrac wiersze i kolumny

**Rozwiazanie:** w Pandas stosujemy maske i loc, a w Polars filter i select.

```python
pandas_selected = pandas_orders.loc[
    (pandas_orders["status"] == "paid")
    & (pandas_orders["amount_grosze"] >= 10000),
    ["order_id", "amount_grosze"],
]

polars_selected = polars_orders.filter(
    (pl.col("status") == "paid")
    & (pl.col("amount_grosze") >= 10000)
).select("order_id", "amount_grosze")

print(pandas_selected["order_id"].tolist())
print(polars_selected["order_id"].to_list())
```

Oba wyniki to [1, 4]. Warunki obejmujemy nawiasami, a & oznacza, ze oba musza byc spelnione.

filter wybiera wiersze, select kolumny. Kwota 0 jest tu pomijana tylko dlatego, ze zadalismy prog 10000. Nie znaczy to, ze zerowe paid jest bledne albo powinno zniknac z raportu wszystkich paid.

## 4. Problem: chcemy obliczyc nowe kolumny

**Rozwiazanie:** budujemy obliczenie dla calej kolumny, bez petli po rekordach.

```python
pandas_extended = pandas_orders.copy()
pandas_extended["amount_with_fee_grosze"] = pandas_extended["amount_grosze"] + 500
pandas_extended["segment"] = "standard"
pandas_extended.loc[pandas_extended["amount_grosze"] >= 10000, "segment"] = "high"

polars_extended = polars_orders.with_columns(
    (pl.col("amount_grosze") + 500).alias("amount_with_fee_grosze"),
    pl.when(pl.col("amount_grosze") >= 10000)
    .then(pl.lit("high"))
    .otherwise(pl.lit("standard"))
    .alias("segment"),
)

print(pandas_extended["amount_with_fee_grosze"].tolist())
print(polars_extended["amount_with_fee_grosze"].to_list())
print(polars_extended["segment"].to_list())
```

Kwoty w obu wynikach: [12550, 8500, 500, 25500, 5500, 500]. Segmenty: ['high', 'standard', 'standard', 'high', 'standard', 'standard'].

W tym przykladzie oplata i segment zaleza tylko od kwoty, niezaleznie od statusu.

with_columns dodaje kolumny lub zastepuje istniejace o tej samej nazwie. Zwraca nowy DataFrame: polars_orders pozostaje bez zmian. alias nadaje nazwe wynikowej kolumnie.

when okresla warunek, then wartosc przy jego spelnieniu, a otherwise wartosc dla pozostalych wierszy. pl.lit oznacza stala wartosc. Bez pl.lit tekst w wielu wyrazeniach Polars jest traktowany jako nazwa kolumny, a nie napis do wpisania do komorki.

## 5. Problem: chcemy raport przychodu wedlug kraju

**Rozwiazanie:** filtrujemy paid, grupujemy po kraju i liczymy agregaty.

```python
pandas_paid = pandas_orders.loc[pandas_orders["status"] == "paid"]
pandas_report = (
    pandas_paid.groupby("country", as_index=False)
    .agg(
        orders_count=("order_id", "size"),
        customers_count=("customer_id", "nunique"),
        revenue_grosze=("amount_grosze", "sum"),
    )
    .sort_values(["revenue_grosze", "country"], ascending=[False, True])
)

polars_report = (
    polars_orders.filter(pl.col("status") == "paid")
    .group_by("country")
    .agg(
        pl.len().alias("orders_count"),
        pl.col("customer_id").n_unique().alias("customers_count"),
        pl.col("amount_grosze").sum().alias("revenue_grosze"),
    )
    .sort(["revenue_grosze", "country"], descending=[True, False])
)

print(polars_report.to_dicts())
print(pandas_report.to_dict("records") == polars_report.to_dicts())
```

Wynik raportu:

| country | orders_count | customers_count | revenue_grosze |
| --- | --- | --- | --- |
| DE | 1 | 1 | 25000 |
| PL | 2 | 1 | 12050 |
| UNKNOWN | 1 | 1 | 0 |

Porownanie daje True. Dla Polars group_by tworzy grupy, a agg okresla obliczenia w kazdej grupie. pl.len liczy wiersze, n_unique roznych klientow, a sum sumuje kwoty. PL ma dwa zamowienia, ale tylko jednego klienta.

sort ustala kolejnosc: przychod malejaco, kraj rosnaco. Kolejnosc samych grup nie jest gwarancja uporzadkowania raportu.

to_dict("records") w Pandas i to_dicts() w Polars tworza liste slownikow. Tak sprawdzamy wartosci i kolejnosc, nie wyglad wydruku. Typy kolumn sprawdzamy osobno: np. liczniki obu bibliotek moga miec rozna szerokosc typu calkowitego mimo tych samych wartosci.

## 6. Problem: chcemy dolaczyc klientow, nie gubiac zamowien

**Rozwiazanie:** laczymy po kolumnie klucza i kontrolujemy unikalnosc tabeli klientow.

```python
customer_data = [
    {"customer_id": 10, "customer_name": "Anna"},
    {"customer_id": 20, "customer_name": "Ben"},
    {"customer_id": 30, "customer_name": "Celia"},
    {"customer_id": 40, "customer_name": "Darek"},
]

pandas_customers = pd.DataFrame(customer_data)
polars_customers = pl.DataFrame(customer_data)

pandas_joined = pandas_orders.merge(
    pandas_customers, on="customer_id", how="left", validate="many_to_one",
)
polars_joined = polars_orders.join(
    polars_customers, on="customer_id", how="left", validate="m:1",
).sort("order_id")

print(len(pandas_joined), polars_joined.height)
print(polars_joined.filter(pl.col("customer_name").is_null())["order_id"].to_list())

polars_labeled = polars_joined.with_columns(
    pl.col("customer_name").fill_null("UNKNOWN_CUSTOMER"),
)
print(polars_labeled["customer_name"].to_list())
```

Wynik to 6 6, nastepnie [6] oraz ['Anna', 'Ben', 'Anna', 'Celia', 'Darek', 'UNKNOWN_CUSTOMER'].

how="left" zachowuje wszystkie zamowienia. Klient 50 nie ma profilu, wiec nazwa pozostaje brakiem. validate="m:1" wymaga najwyzej jednego pasujacego klienta dla zamowienia; kopia klucza w wymiarze spowoduje blad zamiast powielenia rekordow.

Polars nie ma loc ani indeksu wierszy znanego z Pandas. Do dopasowania uzywamy jawnych kolumn klucza, a kolejnosc wyniku ustalamy sortowaniem.

is_null wykrywa brak, fill_null wstawia wartosc zastepcza. W Pandas odpowiadaja im w typowych takich przypadkach isna i fillna. W Polars null i liczbowy NaN sa rozne: fill_null nie sluzy do zastapienia NaN. Kwota 0 nie jest zadnym z tych brakow.

## 7. Problem: chcemy opisac kilka operacji przed ich wykonaniem

**Rozwiazanie:** budujemy LazyFrame, czyli plan obliczen.

```python
query = (
    polars_orders.lazy()
    .filter(pl.col("status") == "paid")
    .select("order_id", "amount_grosze")
    .sort("order_id")
)

print(type(query).__name__)
print(query.explain())

lazy_result = query.collect()
print(type(lazy_result).__name__)
print(lazy_result["order_id"].to_list())
```

Typy to LazyFrame przed collect i DataFrame po collect. ID w wyniku: [1, 3, 4, 6].

Eager oznacza wykonanie operacji od razu, jak dotychczasowe filter na DataFrame. Lazy oznacza zapisanie operacji w planie i wykonanie ich po collect. explain pokazuje plan, nie tabele wynikowa. Jego dokladny tekst zalezy od wersji Polars.

Silnik widzi kilka krokow naraz i moze je zoptymalizowac. W tym przykladzie zrodlowy DataFrame juz jest w pamieci: lazy() nie cofnie jego utworzenia i nie sprawi, ze dane przestana zajmowac RAM.

## 8. Problem: chcemy zaczac plan od pliku Parquet

**Rozwiazanie:** stosujemy scan_parquet, zamiast najpierw odczytac cala tabele.

```python
from pathlib import Path

output_dir = Path("polars_examples")
output_dir.mkdir(parents=True, exist_ok=True)
path = output_dir / "orders.parquet"
polars_orders.write_parquet(path, compression="snappy")

eager_file = pl.read_parquet(path)
file_query = (
    pl.scan_parquet(path)
    .filter(pl.col("status") == "paid")
    .select("order_id", "amount_grosze")
    .sort("order_id")
)
file_result = file_query.collect()

print(type(eager_file).__name__)
print(type(file_query).__name__)
print(file_result.to_dicts() == lazy_result.to_dicts())
```

Wynik to DataFrame, LazyFrame i True.

read_parquet odczytuje dane od razu. scan_parquet tworzy plan oparty na pliku; ustalenie jego struktury moze juz wymagac odczytu metadanych. collect wykonuje obliczenia i zwraca wynik.

Silnik moze przeniesc wybor kolumn i filtr blizej odczytu. Nie jest to obietnica nieograniczonej skali: wynik collect, sortowanie i inne operacje nadal potrzebuja zasobow. Lazy nie oznacza automatycznie obliczen na wielu komputerach.

Przyklad zapisuje wlasny plik w polars_examples wzgledem katalogu roboczego. Ponowne uruchomienie nadpisuje ten plik; nie dopisuje kolejnej dostawy.

## Ktora biblioteke wybrac?

Pandas jest dobrym wyborem do znanego juz warsztatu analitycznego i wspolpracy z narzedziami, ktore go oczekuja. Polars warto wyprobowac przy przetwarzaniu tabel przez wyrazenia i przy planach lazy, szczegolnie rozpoczynajacych sie od pliku.

Nie przepisujemy kodu w ciemno. Porownujemy ten sam wynik, na tych samych danych, a dopiero potem czas wykonania i zuzycie pamieci. Kod wykonujacy funkcje Python osobno dla kazdego wiersza nie wykorzystuje tych samych mozliwosci co gotowe operacje kolumnowe.

## Dokumentacja

- [Polars: przejscie z Pandas](https://docs.pola.rs/user-guide/migration/pandas/)
- [Polars: wyrazenia i ich konteksty](https://docs.pola.rs/user-guide/concepts/expressions-and-contexts/)
- [Polars: korzystanie z lazy](https://docs.pola.rs/user-guide/lazy/using/)
- [Polars: plan zapytania](https://docs.pola.rs/user-guide/lazy/query-plan/)

