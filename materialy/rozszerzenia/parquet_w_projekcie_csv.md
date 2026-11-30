# Uzupelnienie projektu CSV: eksport Parquet

[Zadanie projektowe](zadanie_parquet_w_projekcie_csv.md)

Ten warsztat zachowuje kod eksportu potrzebny do kontynuacji projektu CSV w kolejnych lekcjach. Samodzielna lekcja o Parquet jest [osobnym, krotkim materialem](../../teoria/03_parquet_i_schemat.md).

## 1. Co juz dziala

Wracamy do projektu CSV z koncowej czesci lekcji Pandas, na Pythonie 3.12 lub nowszym.
Lekcja 02 o datach jest samodzielna. Przed kontynuacja projektu przygotuj jego warstwe czasu wedlug [uzupelnienia projektu CSV](daty_w_projekcie_csv.md), ktore zawiera kompletny kod potrzebnych modulow.
Potrzebne sa dzialajace moduly `schemas`, `ingestion`, `transformations` i `dates` w pakiecie `commerce_pipeline/`.
Glowny `main.py` lezy obok katalogu pakietu, nie wewnatrz niego.
Pliki `data/raw/orders.csv` i `data/raw/customers.csv` sa kopiami fikcyjnych danych z `materialy/dane/`.
Surowych plikow nie nadpisujemy.
Wszystkie kwoty sa w PLN, niezaleznie od kraju klienta; `amount_cents` oznacza liczbe groszy.
Analitycy sklepu potrzebuja tabel z ustalonymi typami kolumn, rowniez dla pustego okresu.
Dzial operacyjny potrzebuje osobnego pliku z odrzutami do sprawdzenia.

Po walidacji dat jest 7 poprawnych zamowien i 8 odrzutow.
W calosci 5 platnych zamowien daje 41050 groszy; raport ma kraje DE, PL i UNKNOWN.
Po wyborze sierpnia UTC zostaje 5 poprawnych rekordow, w tym 3 platne za 20050 groszy.
W tej lekcji zapisujemy calosc. Filtr okresu pozostaje dostepny, ale domyslnie go nie stosujemy.

W tej lekcji utworzysz `commerce_pipeline/quality.py` do kontroli wynikow
oraz `commerce_pipeline/storage.py` do ich zapisu i ponownego odczytu.
Odczyt zrodel i normalizacja pozostaja w dotychczasowych modulach.
Wynik tej lekcji obejmuje dokladnie trzy pliki:

```text
data/out/clean_orders.parquet
data/out/rejected_orders.csv
data/out/country_report.parquet
```

Odrzuty zostaja tekstowym CSV do przejrzenia i audytu.
Poprawne rekordy oraz raport sa tabelami Parquet.
Przyklady uzywaja katalogu `data/out`; zapis podmienia w nim tylko trzy wymienione pliki.
Jesli potrzebujesz innego katalogu, zmien sciezke zarowno w `run_lesson` w sekcji 7,
jak i w zmiennej `out` w sekcji 8. Inne pliki w katalogu pozostaja bez zmian.
Katalog wyjscia musi byc oddzielony od `data/raw`.

Polecenia uruchamiaj z katalogu projektu zawierajacego `main.py` i pakiet.
Eksperymenty wykonuj w konsoli otwartej poleceniem `python`.
Po zmianie modulow zamknij stara konsole przez `exit()` i uruchom nowa.

## 2. Dlaczego CSV nie wystarcza jako schemat

CSV opisuje tekst pol, separator i cytowanie, ale nie deklaruje typu kolumny.
Napis `1001` moze oznaczac identyfikator albo liczbe; parser musi otrzymac nasza decyzje.
Pusty tekst, doslowne `NaN` i brak wartosci moga zostac pomylone przy domyslnym odczycie.
Dlatego wczesniej stosowalismy `dtype="string"` i `keep_default_na=False`.
CSV nadal jest dobrym formatem wejsciowym, jesli znamy kontrakt i wykonujemy walidacje.

Parquet to binarny format tabelaryczny z typami i organizacja kolumnowa.
Dane sa dzielone na grupy wierszy, a wewnatrz nich przechowywane w segmentach kolumn.
Odczyt samych identyfikatorow i kwot nie musi dekodowac wszystkich pozostalych kolumn.
To projekcja kolumn: wybor pol potrzebnych do konkretnego obliczenia.

Kompresja moze ograniczyc rozmiar kosztem pracy procesora.
Wplyw maja liczba wierszy, powtarzalnosc tekstu, typy, algorytm kompresji i sposob odczytu.
Nie istnieje staly mnoznik szybkosci lub rozmiaru wzgledem CSV.
Na naszych 15 rekordach narzut metadanych moze byc wazniejszy niz oszczednosc danych.
Dlatego wydajnosc porownujemy na zestawie podobnym do danych, ktore bedziemy przetwarzac.

Poznany pandas przechowuje tabele w obiektach `DataFrame`.
Arrow to inny model przechowywania tabel w pamieci, z wlasnymi typami kolumn.
Biblioteka `pyarrow` pozwala tworzyc tabele Arrow, konwertowac je z pandas
oraz zapisywac i odczytywac Parquet. Parquet jest formatem pliku, a nie obiektem pandas.
Instalujemy ja dopiero teraz, w interpreterze projektu:

```powershell
python -m pip install pyarrow
python -c "import pyarrow; print(pyarrow.__version__)"
```

`ModuleNotFoundError` zwykle oznacza inny interpreter terminala i projektu.
Polecenie `python -m pip --version` pokazuje, gdzie jest zainstalowany pip.
Nie zmieniaj rozszerzenia CSV na `.parquet`: nazwa nie zmienia formatu.
Parquet odczytujemy biblioteka, nie edytorem tekstu.

## 3. Maly zapis, odczyt i jawny schemat

Najpierw zapiszmy jedno zamowienie, bez uruchamiania calego projektu.
`pa.table` tworzy tabele Arrow ze slownika: klucze sa nazwami kolumn, listy ich wartosciami.
`pq.write_table` zapisuje te tabele do Parquet, a `pq.read_table` odczytuje plik.
`pa` i `pq` to skroty nazw importowanych bibliotek.

W konsoli `python` wykonaj caly blok. `TemporaryDirectory` tworzy katalog tymczasowy,
a blok `with` usuwa go razem z plikiem po zakonczeniu eksperymentu.
`Path` opisuje sciezke; operator `/` dolacza nazwe pliku do katalogu.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

import pyarrow as pa
import pyarrow.parquet as pq

table = pa.table({"order_id": ["001001"], "amount_cents": [12050]})
with TemporaryDirectory() as temporary:
    path = Path(temporary) / "one_order.parquet"
    pq.write_table(table, path, compression="snappy")
    restored = pq.read_table(path)
    print(restored.to_pydict())
    print(restored.schema)
```

Wynik:

```text
{'order_id': ['001001'], 'amount_cents': [12050]}
order_id: string
amount_cents: int64
```

`to_pydict()` zamienia tabele na slownik list, zebys mogl obejrzec wartosci.
Zera wiodace zostaly zachowane, bo identyfikator jest tekstem.
`compression="snappy"` wybiera Snappy, algorytm bezstratnej kompresji.
Odczyt odtwarza te same wartosci bez recznego rozpakowywania pliku.

### Od typow rozpoznanych do ustalonego kontraktu

W pierwszym przykladzie Arrow rozpoznal typy z wartosci. W eksporcie projektu
ustalimy je sami, aby kazda dostawa miala taka sama strukture.
Schemat jest uporzadkowana lista nazw, typow i regul dopuszczania brakow.
`pa.field` definiuje jedno pole, a `pa.schema` laczy pola w schemat.
`pa.string()` oznacza tekst, `pa.int64()` liczbe calkowita ze znakiem na 64 bitach.
`nullable=False` oznacza zakaz wartosci null (brakow), nie zakaz pustego napisu.
Okreslenie `nullability` oznacza wlasnie dopuszczalnosc brakow.

Teraz przejdzmy od pandas do Arrow. `dtype` to typ kolumny pandas.
Jawne `dtype="string"` i `dtype="int64"` zachowuja typy takze przy zerowej liczbie wierszy.
`Table.from_pandas` tworzy tabele Arrow z DataFrame; argument `schema` ustala
typy docelowe i dopuszczalnosc brakow. `safe=True` zabrania niebezpiecznej konwersji,
np. obciecia ulamkowej czesci liczby przy zamianie na int64.
`preserve_index=False` pomija indeks pandas: robocze `0, 1, 2` nie sa kluczem zamowienia.

Ponizszy blok jest osobnym, kompletnym eksperymentem w konsoli:

```python
from pathlib import Path
from tempfile import TemporaryDirectory

import pandas as pd
import pyarrow as pa
import pyarrow.parquet as pq

frame = pd.DataFrame({
    "order_id": pd.Series(["001001"], dtype="string"),
    "amount_cents": pd.Series([12050], dtype="int64"),
})
schema = pa.schema([
    pa.field("order_id", pa.string(), nullable=False),
    pa.field("amount_cents", pa.int64(), nullable=False),
])
empty = frame.iloc[0:0].copy()
empty_table = pa.Table.from_pandas(
    empty, schema=schema, preserve_index=False, safe=True,
)
with TemporaryDirectory() as temporary:
    path = Path(temporary) / "empty_orders.parquet"
    pq.write_table(empty_table, path, compression="snappy")
    restored = pq.read_table(path)
    print("puste wiersze:", restored.num_rows)
    print("schemat zgodny:", restored.schema.equals(schema, check_metadata=False))
```

Wynik: `puste wiersze: 0` oraz `schemat zgodny: True`.
`.iloc[0:0]` wybiera zero wierszy, zachowujac kolumny i ich typy.
`num_rows` podaje liczbe wierszy tabeli Arrow.
`schema.equals` porownuje nazwy, kolejnosc, typy i dopuszczalnosc brakow.
`check_metadata=False` pomija dodatkowy opis pochodzenia tabeli z pandas, nie jej pola.
Oba eksperymenty zapisywaly pliki tymczasowe; docelowy eksport powstanie w sekcji 7.

### Schemat naszego eksportu

Pusty kraj zostal juz zamieniony na `UNKNOWN` w lekcji 01.
Niepusty, ale nieznany status nie zostaje dzieki schematowi poprawnym statusem.
Schemat fizyczny i reguly biznesowe sa dwiema roznymi warstwami kontroli.

| Pole poprawnych zamowien | Typ Arrow | Czy null dozwolony? |
|---|---|---|
| record_number | int64 | nie |
| order_id | string | nie |
| customer_id | string | nie |
| status | string | nie |
| amount_cents | int64 | nie |
| ordered_at | string | nie |
| customer_name | string | nie |
| country | string | nie |
| ordered_at_utc | timestamp[us, tz=UTC] | nie |

`int64` jest liczba calkowita ze znakiem zapisana na 64 bitach.
Nie zamieniamy groszy na float: `12050` jest dokladna wartoscia.
`string` zachowuje tekstowe ID, w tym ewentualne zera wiodace.
`us` oznacza mikrosekundy. `tz=UTC` oznacza wspolny uklad czasu.
Nie usuwamy strefy tylko po to, aby zapis przestal zglaszac blad.
`ordered_at` pozostaje tekstem zrodlowym, niezaleznie od kolumny UTC.

Raport ma trzy niepuste pola: `country: string`, `paid_orders_count: int64`
i `paid_revenue_cents: int64`. Wartosci zero sa poprawne, nie sa brakami.
Odrzuty zachowuja `order_id`, `customer_id`, `status`, `amount`, `ordered_at`,
`record_number` oraz `rejection_reason`; sa to surowe pola i powod odrzucenia.
Nie eksportujemy surowego tekstu `amount` do dziewieciokolumnowego clean.

Wazny przypadek to zero zaakceptowanych rekordow.
Arrow moze rozpoznac typ pustej kolumny na podstawie jej jawnego dtype w pandas.
Problem pojawia sie wtedy, gdy typ wejsciowy jest niejednoznaczny, np. pusta kolumna
ma dtype `object`, ktory moze przechowywac rozne obiekty Pythona.
Jawny schemat Arrow ustala kontrakt eksportu, w tym zakaz null, niezaleznie od liczby wierszy.
Pusta kolumna ID ma pozostac stringiem, kwota int64, a czas timestamp z UTC.
Ten sam kontrakt musi dzialac dla pierwszej pustej dostawy i dla pelnej tabeli.
Typy opisujemy w schemacie, bez dopisywania fikcyjnych zamowien.

## 4. Kontrola przed publikowaniem

Najpierw sprawdzamy nazwy kolumn, ich typy, wartosci null oraz podstawowe reguly.
Nie naprawiamy kwot przez `fillna(0)` i nie odgadujemy brakujacego czasu.
Blad danych na tej granicy przerywa zapis, zamiast publikowac wiarygodnie wygladajacy wynik.
Dodamy tez rozliczenie kazdego surowego rekordu i raportu kazdego kraju.
W sekcjach 8-10 sprawdzimy pelny eksport, puste tabele i odrzucanie blednych danych.

Najpierw przygotujemy obie tabele Arrow i tabele odrzutow w pamieci.
Potem zapiszemy wszystkie pliki w katalogu tymczasowym pod `output_dir`.
Dopiero udany etap przygotowania pozwoli podmieniac nazwy docelowe.
Ten sam katalog nadrzedny pomaga utrzymac pliki na tym samym systemie plikow.
`TemporaryDirectory` jest zarzadca kontekstu: blok `with` sprzata katalog po wyjsciu.
`os.replace` podmienia jedna nazwe pliku, zamiast pisac bezposrednio po starym wyniku.

Zapis do katalogu tymczasowego przed podmiana plikow nazywamy stagingiem.
Blad walidacji lub zapisu do tego katalogu pozostawia stare pliki docelowe bez zmian.
Podmiany trzech plikow nie sa jednak jedna transakcja, czyli operacja zatwierdzana w calosci.
Jesli druga podmiana sie nie uda, clean moze byc juz nowy, a odrzuty i raport nadal stare.
Usuniecie katalogu tymczasowego nie cofa pierwszej podmiany.
Dlatego po bledzie podmiany trzeba ponowic pelny eksport przed uzyciem zestawu wynikow.

## 5. Kontrola wynikow w quality.py

Utworz `commerce_pipeline/quality.py` z calym ponizszym kodem.
`validate_outputs` sprawdza calosc przed filtrem okresu.
`validate_selected_outputs` sprawdza wybrane zamowienia i raport wyliczony dla tych zamowien.
Nie porownuje ich liczby z cala dostawa, bo poprawne rekordy moga lezec poza okresem.
Modul korzysta z pandas, biblioteki standardowej i funkcji poznanych w etapach 01-02.

Czytaj kod w trzech czesciach:

1. `_ordinals` zbiera unikalne, dodatnie numery rekordow i odrzuca niepoprawne numery.
2. `validate_selected_outputs` kontroluje kolumny, wartosci, daty i zgodnosc raportu z clean.
3. `validate_outputs` dodatkowo rozlicza cala dostawe: kazdy numer ma trafic
   dokladnie do clean albo do rejected, a surowe pola odrzutow musza pozostac tekstem.

Wyjatek `ValueError` oznacza przerwanie przed zapisem.
Ponowne obliczenie raportu sluzy porownaniu z przekazanym raportem, nie poprawianiu go.
Na przyklad usuniecie UNKNOWN jest bledem, nawet jesli suma pieniedzy sie nie zmieni.

```python
from numbers import Integral

import pandas as pd

from .dates import parse_utc
from .schemas import (
    CLEAN_COLUMNS, INT64_MAX, MAX_CENTS, ORDER_COLUMNS, REJECT_COLUMNS, REPORT_COLUMNS, STATUSES,
)
from .transformations import build_country_report, normalize_identifier, required_text


def _ordinals(frame, label) -> set[int]:
    if "record_number" not in frame:
        raise ValueError(f"{label}: missing record_number")
    values = frame["record_number"].tolist()
    if any(isinstance(v, bool) or not isinstance(v, Integral) or v <= 0 for v in values):
        raise ValueError(f"{label}: invalid record_number")
    if len(set(values)) != len(values):
        raise ValueError(f"{label}: duplicate record_number")
    return set(values)


def validate_selected_outputs(selected, report) -> None:
    allowed = set(CLEAN_COLUMNS) | {"_raw_record"}
    if not set(CLEAN_COLUMNS).issubset(selected.columns) or set(selected.columns) - allowed:
        raise ValueError("clean: invalid canonical columns")
    _ordinals(selected, "clean")
    if selected.isna().any().any():
        raise ValueError("clean: null values forbidden")
    if selected["order_id"].duplicated().any():
        raise ValueError("clean: duplicate order_id")
    if selected["ordered_at_utc"].dtype != pd.DatetimeTZDtype(unit="us", tz="UTC"):
        raise ValueError("clean: expected datetime64[us, UTC]")
    for row in selected.to_dict("records"):
        for field in ("order_id", "customer_id"):
            if normalize_identifier(row[field], field) != row[field]:
                raise ValueError(f"clean: {field} not normalized")
        if row["status"] not in STATUSES:
            raise ValueError("clean: status outside allowlist")
        cents = row["amount_cents"]
        if isinstance(cents, bool) or not isinstance(cents, Integral) or not 0 <= cents <= MAX_CENTS:
            raise ValueError("clean: invalid amount_cents")
        required_text(row["customer_name"], "customer_name")
        country = required_text(row["country"], "country")
        if country != row["country"] or country.upper() != country:
            raise ValueError("clean: country not normalized")
        if parse_utc(row["ordered_at"]) != row["ordered_at_utc"]:
            raise ValueError("clean: original date and UTC disagree")
    if list(report.columns) != REPORT_COLUMNS:
        raise ValueError("report: invalid columns")
    if report.isna().any().any() or report["country"].duplicated().any():
        raise ValueError("report: null or duplicate country")
    for name in REPORT_COLUMNS[1:]:
        if any(isinstance(v, bool) or not isinstance(v, Integral) or not 0 <= v <= INT64_MAX
               for v in report[name].tolist()):
            raise ValueError(f"report: invalid {name}")
    expected = build_country_report(selected)
    if report.to_dict("records") != expected.to_dict("records"):
        raise ValueError("report: paid counts, sums, countries or order disagree")


def validate_outputs(raw, enriched, rejected, report) -> None:
    raw_numbers = _ordinals(raw, "raw")
    clean_numbers = _ordinals(enriched, "clean")
    rejected_numbers = _ordinals(rejected, "rejected")
    if raw_numbers != set(range(1, len(raw) + 1)):
        raise ValueError("raw: invalid parsed record ordinals")
    if clean_numbers & rejected_numbers:
        raise ValueError("clean and rejected overlap")
    if clean_numbers | rejected_numbers != raw_numbers:
        raise ValueError("row reconciliation failed")
    if list(rejected.columns) != REJECT_COLUMNS or rejected.isna().any().any():
        raise ValueError("rejected: invalid schema or null")
    for row in rejected.to_dict("records"):
        required_text(row["rejection_reason"], "rejection_reason")
        for field in ORDER_COLUMNS:
            if not isinstance(row[field], str):
                raise ValueError("rejected: original CSV fields must be text")
    validate_selected_outputs(enriched, report)
```

`Integral` rozpoznaje liczby calkowite Pythona i numpy; jawnie wykluczamy `bool`,
bo `True` technicznie zachowuje sie jak 1, ale nie jest poprawna kwota ani numerem rekordu.
`any(...)` konczy sprawdzanie przy pierwszym naruszeniu. Wyrazenie `for v in values`
wewnatrz nawiasow jest generatorem: dostarcza kolejne warunki bez tworzenia listy.
`set` przechowuje unikalne elementy; roznica dlugosci wykrywa powtorzony numer rekordu.
Znak `_` na poczatku nazwy oznacza pomocnicza funkcje wewnetrzna, nie blokade dostepu.
`&` wyznacza wspolne numery, `|` ich sume. Zbiory clean i rejected maja byc rozlaczne
i razem pokrywac zbior raw. Samo `7 + 8 == 15` nie wykrywa zamiany jednego rekordu na drugi.
`range(1, len(raw) + 1)` daje wszystkie numery od 1 do liczby rekordow wlacznie.
`isna().any().any()` sprawdza braki najpierw w kazdej kolumnie, potem w calej tabeli.
Lista slownikow raportu uwzglednia wartosci i kolejnosc. Odtworzenie raportu z clean
wykrywa tez pominiety kraj UNKNOWN, nie tylko bledna sume calkowita.
`issubset` sprawdza obecnosc wszystkich wymaganych nazw. Znak `-` na zbiorach
wykrywa niedozwolone dodatkowe kolumny. Wewnetrznie dopuszczamy tylko `_raw_record`;
eksport zawsze wybiera dokladnie dziewiec kolumn `CLEAN_COLUMNS` i usuwa snapshot.
`ORDER_COLUMNS` to nazwy pieciu surowych pol zamowienia z `schemas.py`.
Kontrola odrzutow wymaga dla nich tekstu, takze gdy tekst jest pusty lub ma wartosc `"NaN"`.
`pd.DatetimeTZDtype(unit="us", tz="UTC")` opisuje oczekiwany typ kolumny czasu pandas.
Samo poprawne dtype nie dowodzi, ze czas zgadza sie ze zrodlem:
dlatego porownujemy `parse_utc(row["ordered_at"])` z `ordered_at_utc`.
Adnotacja `-> None` oznacza brak zwracanej wartosci: sukces to brak wyjatku.

## 6. Kompletny storage.py

Wklej calosc do `commerce_pipeline/storage.py`. Nazwy i typy odpowiadaja kontraktowi.
Zapis rozbudowuje dwa eksperymenty z sekcji 3: dodaje pelne schematy,
kontrole quality i przygotowanie trzech plikow przed podmiana wynikow.
Snappy kompresuje pliki bez zmiany wartosci ani typu kwot.

```python
import os
from pathlib import Path
from tempfile import TemporaryDirectory

import pandas as pd
import pyarrow as pa
import pyarrow.parquet as pq

from .quality import validate_selected_outputs
from .schemas import CLEAN_COLUMNS, REJECT_COLUMNS, REPORT_COLUMNS

CLEAN_SCHEMA = pa.schema([
    pa.field("record_number", pa.int64(), nullable=False),
    pa.field("order_id", pa.string(), nullable=False),
    pa.field("customer_id", pa.string(), nullable=False),
    pa.field("status", pa.string(), nullable=False),
    pa.field("amount_cents", pa.int64(), nullable=False),
    pa.field("ordered_at", pa.string(), nullable=False),
    pa.field("customer_name", pa.string(), nullable=False),
    pa.field("country", pa.string(), nullable=False),
    pa.field("ordered_at_utc", pa.timestamp("us", tz="UTC"), nullable=False),
])
REPORT_SCHEMA = pa.schema([
    pa.field("country", pa.string(), nullable=False),
    pa.field("paid_orders_count", pa.int64(), nullable=False),
    pa.field("paid_revenue_cents", pa.int64(), nullable=False),
])


def write_outputs(clean, rejected, report, output_dir: Path) -> None:
    validate_selected_outputs(clean, report)
    if list(rejected.columns) != REJECT_COLUMNS or rejected.isna().any().any():
        raise ValueError("rejected: invalid schema or null")
    clean_table = pa.Table.from_pandas(
        clean[CLEAN_COLUMNS], schema=CLEAN_SCHEMA, preserve_index=False, safe=True,
    )
    report_table = pa.Table.from_pandas(
        report[REPORT_COLUMNS], schema=REPORT_SCHEMA, preserve_index=False, safe=True,
    )
    output_dir = Path(output_dir)
    names = ("clean_orders.parquet", "rejected_orders.csv", "country_report.parquet")
    for name in names:
        if (output_dir / name).is_dir():
            raise ValueError(f"output target is a directory: {name}")
    output_dir.mkdir(parents=True, exist_ok=True)
    with TemporaryDirectory(prefix=".stage-", dir=output_dir) as temporary:
        stage = Path(temporary)
        pq.write_table(clean_table, stage / names[0], compression="snappy")
        rejected.to_csv(stage / names[1], sep=";", index=False, encoding="utf-8", lineterminator="\n")
        pq.write_table(report_table, stage / names[2], compression="snappy")
        for name in names:
            os.replace(stage / name, output_dir / name)


def read_clean(path: Path) -> pd.DataFrame:
    table = pq.read_table(path)
    if not table.schema.equals(CLEAN_SCHEMA, check_metadata=False):
        raise ValueError("clean parquet: unexpected physical schema")
    table.validate(full=True)
    result = table.to_pandas()
    if result.isna().any().any():
        raise ValueError("clean parquet: null values forbidden")
    return result
```

`pa` i `pq` sa aliasami importow, tak jak poznane `pd`.
`pa.field` definiuje jedno pole, `pa.schema` ich uporzadkowana liste.
Stale pisane wielkimi literami opisujemy raz i wykorzystujemy w kolejnych zapisach.
`Table.from_pandas` tworzy tabele Arrow; `schema=` nie zgaduje typow z zawartosci.
`safe=True` wymaga bezpiecznej konwersji, ale nie zastepuje kontroli biznesowej w quality.
`preserve_index=False` pomija indeks pandas. Jawny `record_number` zostaje normalna kolumna.
Operator `/` na obiektach `Path` laczy katalog z nazwa pliku.
`mkdir(parents=True, exist_ok=True)` tworzy brakujace katalogi bez bledu, jesli juz istnieja.
Blok `with` usuwa staging takze po wyjatku; nie cofa juz wykonanych `os.replace`.
CSV ma separator srednik, UTF-8, brak indeksu oraz jawny znak nowej linii.
W `read_clean` sprawdzamy rzeczywisty schemat pliku przed konwersja, zamiast narzucac go
czytnikowi i niechcacy ukrywac roznice. `check_metadata=False` pomija dodatkowy opis pandas,
nie nazwy, typy ani nullability. `validate(full=True)` sprawdza strukture tabeli Arrow.
Odczyt struktury nie dowodzi jeszcze zgodnosci raportu; do tego wraca quality.

## 7. Kompletny pipeline.py i main.py na koniec etapu 03

Zastap `commerce_pipeline/pipeline.py` ponizsza wersja. Wczesniejsze moduly pozostaja bez zmian.
`validate_outputs` dziala przed ewentualnym filtrem okresu; zapis ponownie kontroluje wybrany raport.

```python
from pathlib import Path

import pandas as pd

from commerce_pipeline.dates import add_utc_dates
from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.quality import validate_outputs
from commerce_pipeline.schemas import CLEAN_COLUMNS
from commerce_pipeline.storage import write_outputs
from commerce_pipeline.transformations import (
    build_country_report, enrich_orders, normalize_customers, normalize_orders,
)


def prepare_orders():
    raw = read_orders(Path("data/raw/orders.csv"))
    customers = normalize_customers(read_customers(Path("data/raw/customers.csv")))
    normalized, rejected_values = normalize_orders(raw)
    enriched, rejected_customers = enrich_orders(normalized, customers)
    dated, rejected_dates = add_utc_dates(enriched)
    clean = dated[CLEAN_COLUMNS].copy()
    rejected = pd.concat(
        [rejected_values, rejected_customers, rejected_dates], ignore_index=True,
    ).sort_values("record_number", ignore_index=True)
    return raw, clean, rejected, build_country_report(clean)


def run_lesson():
    raw, clean, rejected, report = prepare_orders()
    validate_outputs(raw, clean, rejected, report)
    write_outputs(clean, rejected, report, Path("data/out"))
    print(f"raw={len(raw)} clean={len(clean)} rejected={len(rejected)}")
    print(report.to_string(index=False))
    print("zapisano trzy pliki w data/out")

```

Zastap glowny `main.py` kompletnym, malym punktem wejscia:

```python
from commerce_pipeline.pipeline import run_lesson


def main():
    run_lesson()


if __name__ == "__main__":
    main()
```

Uruchom `python main.py`. Oczekuj `raw=15 clean=7 rejected=8`, raportu DE 3/29000,
PL 1/12050, UNKNOWN 1/0 oraz komunikatu `zapisano trzy pliki w data/out`.
Jesli cos jest niepoprawne, wyjatek zatrzyma funkcje przed komunikatem sukcesu.

## 8. Checkpoint: ponowny odczyt i projekcja

W konsoli `python` z katalogu projektu wykonaj calosc:

```python
from pathlib import Path
import pandas as pd
import pyarrow.parquet as pq
from commerce_pipeline.storage import CLEAN_SCHEMA, REPORT_SCHEMA, read_clean
from commerce_pipeline.quality import validate_outputs
from commerce_pipeline.pipeline import prepare_orders

raw, expected, rejected, expected_report = prepare_orders()
out = Path("data/out")
clean = read_clean(out / "clean_orders.parquet")
report = pd.read_parquet(out / "country_report.parquet", engine="pyarrow")
rejects = pd.read_csv(out / "rejected_orders.csv", sep=";", dtype="string", keep_default_na=False)
rejects["record_number"] = rejects["record_number"].astype("int64")
pd.testing.assert_frame_equal(clean, expected, check_dtype=False)
pd.testing.assert_frame_equal(report, expected_report, check_dtype=False)
pd.testing.assert_frame_equal(rejects, rejected, check_dtype=False)
validate_outputs(raw, clean, rejects, report)
assert pq.read_schema(out / "clean_orders.parquet").equals(CLEAN_SCHEMA, check_metadata=False)
assert pq.read_schema(out / "country_report.parquet").equals(REPORT_SCHEMA, check_metadata=False)
assert len(clean) == 7 and len(rejects) == 8 and len(report) == 3
row = clean.loc[clean["order_id"] == "1001"].iloc[0]
print(row["amount_cents"], row["ordered_at_utc"].isoformat())
projection = pd.read_parquet(out / "clean_orders.parquet", columns=["order_id", "amount_cents"])
print(projection.columns.tolist())
print("odczyt i schematy OK")
```

Oczekiwane komunikaty: `12050 2024-08-01T08:00:00+00:00`,
`['order_id', 'amount_cents']` i `odczyt i schematy OK`.
`check_dtype=False` dopuszcza roznice reprezentacji stringow pandas po konwersji Arrow,
ale nie roznice wartosci. Fizyczne typy i nullability sprawdzamy osobnymi asercjami schematu.
Odczyt odrzutow zachowuje doslowne `NaN` w kwocie zamowienia `1008`, zamiast robic z niego null.
`astype("int64")` dotyczy tylko znanego numeru rekordu w kontrolnym odczycie CSV, nie kwot surowych.

## 9. Pusty okres i pusta dostawa

### Pusty okres w niepustej dostawie

Pusty okres to poprawny wynik, a nie brak pliku.
Ponizszy kompletny blok mozesz wykonac w nowej konsoli `python` z katalogu projektu.
Najpierw kontrolujemy cala dostawe, potem wybieramy okres bez zamowien.

```python
from datetime import date
from pathlib import Path

import pandas as pd
import pyarrow.parquet as pq

from commerce_pipeline.dates import select_period
from commerce_pipeline.pipeline import prepare_orders
from commerce_pipeline.quality import validate_outputs
from commerce_pipeline.storage import CLEAN_SCHEMA, REPORT_SCHEMA, read_clean, write_outputs
from commerce_pipeline.transformations import build_country_report

raw, expected, rejected, report = prepare_orders()
validate_outputs(raw, expected, rejected, report)
empty = select_period(expected, date(2030, 1, 1), date(2030, 1, 31))
empty_report = build_country_report(empty)
empty_out = Path("data/out-empty")
write_outputs(empty, rejected, empty_report, empty_out)
assert len(read_clean(empty_out / "clean_orders.parquet")) == 0
assert len(pd.read_parquet(empty_out / "country_report.parquet")) == 0
assert pq.read_schema(empty_out / "clean_orders.parquet").equals(CLEAN_SCHEMA, check_metadata=False)
assert pq.read_schema(empty_out / "country_report.parquet").equals(REPORT_SCHEMA, check_metadata=False)
assert len(pd.read_csv(empty_out / "rejected_orders.csv", sep=";")) == 8
print("puste tabele zachowaly schemat")
```

Oczekiwany komunikat: `puste tabele zachowaly schemat`.
Osiem odrzutow pozostaje odrzutami. Siedem poprawnych zamowien jest tylko poza okresem.

### Osobna proba dostawy bez rekordow

Teraz sprawdzimy inny przypadek: wszystkie tabele wejsciowe kontroli maja zero rekordow.
Tworzymy je przez wybranie zera wierszy z poprawnie typowanych tabel.
Nie zmieniamy CSV. To proba walidacji i zapisu pustych tabel, nie odczytu pustego pliku zrodla.
Blok jest kompletny i mozna go wykonac w osobnej konsoli:

```python
from pathlib import Path

import pandas as pd
import pyarrow.parquet as pq

from commerce_pipeline.pipeline import prepare_orders
from commerce_pipeline.quality import validate_outputs
from commerce_pipeline.schemas import REJECT_COLUMNS
from commerce_pipeline.storage import CLEAN_SCHEMA, REPORT_SCHEMA, read_clean, write_outputs
from commerce_pipeline.transformations import build_country_report

raw, clean, rejected, report = prepare_orders()
empty_raw = raw.iloc[0:0].copy()
empty_clean = clean.iloc[0:0].copy()
empty_rejected = rejected.iloc[0:0].copy()
empty_report = build_country_report(empty_clean)
validate_outputs(empty_raw, empty_clean, empty_rejected, empty_report)
out = Path("data/out-no-records")
write_outputs(empty_clean, empty_rejected, empty_report, out)
restored_clean = read_clean(out / "clean_orders.parquet")
restored_report = pd.read_parquet(out / "country_report.parquet", engine="pyarrow")
restored_rejected = pd.read_csv(
    out / "rejected_orders.csv", sep=";", dtype="string", keep_default_na=False,
)
assert len(restored_clean) == len(restored_report) == len(restored_rejected) == 0
assert list(restored_rejected.columns) == REJECT_COLUMNS
assert pq.read_schema(out / "clean_orders.parquet").equals(CLEAN_SCHEMA, check_metadata=False)
assert pq.read_schema(out / "country_report.parquet").equals(REPORT_SCHEMA, check_metadata=False)
print("pusta dostawa: clean=0 rejected=0 report=0; schematy OK")
```

Wynik: `pusta dostawa: clean=0 rejected=0 report=0; schematy OK`.
CSV zawiera naglowek, wiec `read_csv` nadal odtwarza nazwy kolumn.
W odroznieniu od pustego okresu nie ma tu osmiu odrzutow: w tej probie cala dostawa jest pusta.

## 10. Bledy danych i ochrona istniejacych wynikow

Sprawdzmy piec bledow na osobnych kopiach tabel. Nie zmieniamy danych zrodlowych.
Kazda proba powinna wywolac `ValueError` przed podmiana plikow.
`read_bytes()` odczytuje cala zawartosc pliku jako bajty: porownanie przed i po
sprawdzi, czy zadna z trzech zawartosci sie nie zmienila.
Katalog tymczasowy oddziela te proby od wynikow w `data/out`.

Wykonaj caly blok w konsoli `python`:

```python
from pathlib import Path
from tempfile import TemporaryDirectory

import pandas as pd

from commerce_pipeline.pipeline import prepare_orders
from commerce_pipeline.quality import validate_outputs
from commerce_pipeline.storage import write_outputs

raw, clean, rejected, report = prepare_orders()
validate_outputs(raw, clean, rejected, report)
bad_float = clean.copy()
bad_float["amount_cents"] = bad_float["amount_cents"].astype("float64")
bad_null = clean.copy()
bad_null["amount_cents"] = pd.array(bad_null["amount_cents"], dtype="Int64")
bad_null.loc[0, "amount_cents"] = pd.NA
bad_missing = clean.drop(columns=["amount_cents"])
bad_extra = clean.copy()
bad_extra["debug"] = "test"
bad_report = report.copy()
bad_report.loc[bad_report["country"] == "DE", "paid_revenue_cents"] += 1

cases = [
    ("float", bad_float, report),
    ("null", bad_null, report),
    ("brak kolumny", bad_missing, report),
    ("dodatkowa kolumna", bad_extra, report),
    ("bledny raport", clean, bad_report),
]
with TemporaryDirectory() as temporary:
    out = Path(temporary)
    write_outputs(clean, rejected, report, out)
    names = ("clean_orders.parquet", "rejected_orders.csv", "country_report.parquet")
    before = {name: (out / name).read_bytes() for name in names}
    for label, candidate, candidate_report in cases:
        try:
            write_outputs(candidate, rejected, candidate_report, out)
        except ValueError:
            print(label + ": odrzucono")
        else:
            raise AssertionError(label + ": oczekiwano ValueError")
        after = {name: (out / name).read_bytes() for name in names}
        assert after == before, label + ": zmieniono pliki docelowe"
    print("piec bledow odrzuconych; trzy pliki bez zmian")
```

Oczekuj kolejno `float: odrzucono`, `null: odrzucono`, `brak kolumny: odrzucono`,
`dodatkowa kolumna: odrzucono`, `bledny raport: odrzucono`
i `piec bledow odrzuconych; trzy pliki bez zmian`.
`astype("float64")` zmienia typ calej kolumny, nawet gdy liczby nie maja czesci ulamkowej.
`Int64` (z wielkim I) to typ calkowity pandas dopuszczajacy `pd.NA`;
uzywamy go tylko do przygotowania blednego wejscia z brakiem.
`drop(columns=[...])` zwraca tabele bez wskazanej kolumny.
W petli kazda proba dostaje osobna pare tabel, a `else` po `try/except`
wykrywa brak oczekiwanego bledu. Same asercje niczego nie wypisuja, gdy warunek jest prawdziwy.

Brak uprawnien, plik otwarty z blokada na Windows lub katalog zamiast pliku docelowego
to bledy wejscia/wyjscia (I/O). Odczyt nieistniejacego Parquet powinien zglosic blad,
a nie zwracac pusta tabele. Sprawdz ostatni wiersz traceback i nazwe pliku;
nie ukrywaj bledu przez `except: pass`.
Ochrona sprawdzona powyzej dotyczy bledow danych przed publikacja.
Blad podczas podmian nadal moze zostawic mieszany zestaw, jak opisano w sekcji 4.

Przejdz do zadania, aby wykonac dodatkowe proby statusow, dat i odrzutow.

## Dokumentacja pierwotna

- [Apache Parquet: organizacja formatu](https://parquet.apache.org/docs/overview/)
- [Arrow: definicja pola i nullability](https://arrow.apache.org/docs/python/generated/pyarrow.field.html)
- [Arrow: Table.from_pandas i schemat](https://arrow.apache.org/docs/python/generated/pyarrow.Table.html)
- [Arrow: zapis tabel Parquet i kompresja](https://arrow.apache.org/docs/python/generated/pyarrow.parquet.write_table.html)
- [pandas: to_parquet i indeks](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_parquet.html)
- [pandas: read_parquet i projekcja kolumn](https://pandas.pydata.org/docs/reference/api/pandas.read_parquet.html)
- [Python: TemporaryDirectory](https://docs.python.org/3.12/library/tempfile.html)
- [Python: os.replace](https://docs.python.org/3.12/library/os.html#os.replace)
