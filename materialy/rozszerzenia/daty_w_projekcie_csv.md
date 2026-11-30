# Uzupelnienie projektu CSV: daty w UTC

[Zadanie projektowe](zadanie_daty_w_projekcie_csv.md)

Ten warsztat zachowuje kod warstwy dat potrzebny do kontynuacji projektu CSV w lekcji o Parquet. Samodzielna lekcja o datach i strefach jest [osobnym, krotkim materialem](../../teoria/02_daty_i_strefy_czasowe.md).

## 1. Punkt startowy i cel

Kontynuujemy projekt `commerce_pipeline`, ktory przetwarza pliki zamowien i klientow.
Fikcyjny sklep rozlicza sprzedaz wedlug dni UTC, a nie wedlug zegara komputera.
Wszystkie kwoty sa w PLN, niezaleznie od kraju klienta; sumujemy grosze.
Nazwa kolumny `amount_cents` oznacza tutaj liczbe groszy.
Pliki `materialy/dane/orders.csv` i `materialy/dane/customers.csv` sa fikcyjne.
Celowo zawieraja bledy, aby przecwiczyc walidacje i zapisywanie przyczyn odrzucenia.
W projekcie pracujemy na ich kopiach w `data/raw`, przygotowanych w lekcji 01.

Wymagana jest czesc projektowa lekcji 01 Pandas (problemy 26-33) oraz Python 3.12 lub nowszy.
W pakiecie istnieja juz `__init__.py`, `ingestion.py`, `schemas.py`,
`transformations.py` i `pipeline.py`.
Sa to pliki wewnatrz pakietu, a nie obok glownego `main.py`.
`read_orders` dodaje `record_number`, czyli numer rekordu CSV liczony od 1 bez naglowka.
To nie musi byc numer fizycznej linii: cytowane pole CSV moze zawierac nowa linie.
`normalize_orders`, `normalize_customers`, `enrich_orders` i `build_country_report` pochodza z lekcji 01.

Po lekcji 01 i polaczeniu klientow mamy 8 poprawnych rekordow i 7 odrzutow.
Raport obejmuje 6 platnych zamowien i 44050 groszy.
Zamowienie `1011` przeszlo sprawdzenie kwoty, ale jeszcze nie sprawdzenie czasu.
Teraz brak offsetu w jego dacie stanie sie osobnym powodem odrzucenia.
Nie poprawiamy zrodlowego CSV, aby uzyskac oczekiwany wynik.

W tej lekcji zbudujemy `commerce_pipeline/dates.py` w trzech krokach,
a nastepnie zaktualizujemy `schemas.py`, `pipeline.py` i glowny `main.py`.
Polecenia uruchamiaj w katalogu projektu, ktory zawiera `main.py` i katalog pakietu.
Krotkie eksperymenty wykonuj w konsoli Pythona otwartej poleceniem `python`.
Kod przeznaczony do pliku bedzie osobno oznaczony jako pelna zawartosc albo dodatek.
Aby wrocic z konsoli Pythona do terminala, wpisz `exit()`.
Po kazdej zmianie pliku otworz nowa konsole, aby import wczytal aktualny kod.

## 2. Tekst, date i datetime nie znacza tego samego

`"2024-08-01"` jest stringiem: kolejnoscia znakow bez sprawdzonego kalendarza.
`date(2024, 8, 1)` to dzien kalendarzowy bez godziny i bez strefy.
`datetime(2024, 8, 1, 10, 0)` zawiera date oraz godzine, ale nadal nie wskazuje jednej chwili na swiecie.
Import `from datetime import ...` wybiera klasy z modulu biblioteki standardowej.
Konstruktor klasy tworzy obiekt; pierwsze trzy liczby oznaczaja rok, miesiac i dzien,
a w pokazanym `datetime` kolejne dwie oznaczaja godzine i minute.

Zanim przejdziemy do kodu, ustalmy znaczenie zapisu.
ISO to standard zapisu dat i czasu: w `2024-08-01T10:00:00+02:00`
litera `T` oddziela date od godziny, a `+02:00` jest offsetem, czyli przesunieciem
wzgledem UTC. UTC to wspolna skala czasu uzywana do porownywania chwil.
Offset `+02:00` oznacza, ze lokalny zegar wskazuje o dwie godziny wiecej niz zegar UTC.
Dlatego lokalne 10:00 odpowiada 08:00 UTC.
`fromisoformat` zamienia tekst na obiekt daty lub czasu, a `isoformat()` zapisuje obiekt jako tekst.
`astimezone(timezone.utc)` przelicza wskazanie zegara na UTC, zachowujac te sama chwile.

W konsoli Pythona wykonaj:

```python
from datetime import date, datetime, timezone

day = date.fromisoformat("2024-08-01")
local = datetime.fromisoformat("2024-08-01T10:00:00+02:00")
utc = local.astimezone(timezone.utc)
print(type(day).__name__, day)
print(local.isoformat())
print(utc.isoformat())
```

Oczekiwany wynik:

```text
date 2024-08-01
2024-08-01T10:00:00+02:00
2024-08-01T08:00:00+00:00
```

`fromisoformat` odczytuje zapis ISO i sprawdza poprawnosc daty.
Przyklad `2024-02-30` wywola `ValueError`, bo luty nie ma trzydziestego dnia.
Offset moze byc tez ujemny: przy `-02:00` do lokalnej godziny dodajemy dwie godziny, aby otrzymac UTC.
Koncowe `Z` oznacza offset zerowy. Python 3.12 rozpoznaje je w `datetime.fromisoformat`.
`isoformat()` robi operacje odwrotna: zapisuje obiekt jako tekst ISO.
`type(...).__name__` pokazuje nazwe typu, nie zawartosc danych.

UTC jest wspolnym ukladem odniesienia, nie lokalna strefa z przejsciem lato/zima.
`timezone.utc` jest obiektem opisujacym offset zerowy.
`astimezone` zachowuje chwile, ale zmienia jej reprezentacje na zegarze docelowym.
Dlatego 10:00 z offsetem +02:00 i 08:00 UTC oznaczaja ten sam moment.

## 3. Aware i naive: brak strefy nie znaczy UTC

Obiekt aware ma informacje pozwalajaca wyznaczyc offset od UTC.
Obiekt naive jej nie ma. To angielskie nazwy dwoch rodzajow obiektow `datetime`.
Atrybut `tzinfo` przechowuje informacje o strefie, a metoda `utcoffset()` zwraca
przesuniecie wzgledem UTC jako roznice czasu. Sprawdzamy oba elementy.
`None` to brak wartosci, a nie napis `"None"` ani offset zero.
Nie porownujemy naive z aware i nie pozwalamy, aby Python zgadywal strefe systemowa.

```python
from datetime import datetime, timezone

naive = datetime.fromisoformat("2024-08-01T10:00:00")
aware = datetime.fromisoformat("2024-08-01T10:00:00+02:00")
print(naive.tzinfo is None)
print(aware.utcoffset())
print(aware.replace(tzinfo=timezone.utc).isoformat())
print(aware.astimezone(timezone.utc).isoformat())
```

```text
True
2:00:00
2024-08-01T10:00:00+00:00
2024-08-01T08:00:00+00:00
```

`is None` sprawdza brak obiektu. `replace(tzinfo=...)` podmienia etykiete strefy,
nie przelicza wskazania zegara. W tym przykladzie przesunaloby rzeczywista chwile o dwie godziny.
`astimezone(...)` jest konwersja. Te metody nie sa zamienne.
Przypisanie strefy do naive moze miec sens tylko przy osobnym, jawnym kontrakcie zrodla.
Nasz kontrakt wymaga offsetu w kazdym rekordzie i nie przewiduje takiego domyslu.

## 4. Warszawa, DST i dwie rozne godziny 02:30

Offset `+02:00` nie jest nazwa strefy. Nie zawiera regul zmian czasu.
`ZoneInfo("Europe/Warsaw")` wybiera reguly obowiazujace w Warszawie, w tym zmiany czasu.
Pochodza one z bazy stref IANA: zestawu nazw, takich jak `Europe/Warsaw`, i ich regul.
Skrot DST (Daylight Saving Time) oznacza czas letni.
Jesienia w Warszawie zegar cofa sie z 03:00 na 02:00, wiec godziny od 02:00 do 03:00
wystepuja drugi raz. Wiosna zegar przeskakuje z 02:00 na 03:00, pomijajac te godziny.

`zoneinfo` jest modulem biblioteki standardowej, lecz potrzebuje danych tej bazy.
Na Windows czesto dostarcza je pakiet `tzdata`.
Zakoncz konsole Pythona przez `exit()` i w terminalu projektu wykonaj:

```powershell
python -m pip install tzdata
```

`python -m pip` uruchamia instalator nalezacy do wybranego Pythona.
`tzdata` dostarcza dane stref, a daty nadal odczytuje biblioteka standardowa Pythona.
`ZoneInfoNotFoundError` oznacza problem z ich dostepnoscia lub bledna nazwe strefy.

Otworz ponownie konsole poleceniem `python` i wykonaj:

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

warsaw = ZoneInfo("Europe/Warsaw")
summer = datetime.fromisoformat("2024-07-01T12:00:00Z")
winter = datetime.fromisoformat("2024-01-01T12:00:00Z")
print(summer.astimezone(warsaw).isoformat())
print(winter.astimezone(warsaw).isoformat())
first = datetime.fromisoformat("2024-10-27T02:30:00+02:00")
second = datetime.fromisoformat("2024-10-27T02:30:00+01:00")
print(first.astimezone(timezone.utc).isoformat())
print(second.astimezone(timezone.utc).isoformat())
```

```text
2024-07-01T14:00:00+02:00
2024-01-01T13:00:00+01:00
2024-10-27T00:30:00+00:00
2024-10-27T01:30:00+00:00
```

Jesienia lokalne 02:30 wystepuje dwukrotnie. Jawne offsety rozrozniaja te chwile.
Samo `2024-10-27T02:30:00` nie pozwala wybrac jednej z nich.
Wiosna niektore lokalne godziny nie wystepuja wcale.
Samo `replace(tzinfo=warsaw)` nie jest walidatorem nieistniejacych lokalnych godzin.
`fold` to atrybut obiektu `datetime`: wartosc 0 oznacza pierwsze wystapienie
powtorzonej godziny, a 1 drugie. Mozna go wybrac tylko wtedy, gdy zrodlo dostarczylo
informacje rozstrzygajaca, o ktore wystapienie chodzi.
W naszym pliku te informacje przekazuje jawny offset. Rekord bez offsetu trafia do odrzutow.

## 5. Kolejnosc operacji i granice okresu

W tym projekcie wykonujemy kolejno: normalizacje, polaczenie klienta, sprawdzenie daty,
raport calosci, a potem wybor okresu i raport wybranego okresu.
Oba raporty powstaja dopiero po sprawdzeniu dat. Dzieki temu platne zamowienie
z bledna data nie zwieksza przychodu.
`ordered_at` zostaje oryginalnym tekstem do audytu, `ordered_at_utc` jest nowa kolumna czasu.
Kwoty nadal sa calkowitymi groszami. Zmiana reprezentacji dat nie zmienia kwot.

Okres od 1 do 31 sierpnia wlacznie oznacza w UTC:

```text
2024-08-01T00:00:00+00:00 <= czas < 2024-09-01T00:00:00+00:00
```

To przedzial polotwarty: lewa granica nalezy do okresu, prawa juz nie.
Nie wpisujemy `23:59:59`, bo pomineloby to ulamki ostatniej sekundy.
`timedelta(days=1)` oznacza roznice jednego dnia; dodajemy ja do koncowej daty.
W UTC dzien nie ma przejscia DST, wiec granice sa jednoznaczne.
Brak poczatku oznacza brak dolnej granicy, a brak konca brak gornej granicy.
Odwrocony zakres jest bledem konfiguracji, nie pustym, poprawnym raportem.
`date.max` to ostatnia data Pythona: nie wolno dodac do niej kolejnego dnia.

Zamowienie `1009` ma w zrodle 31 sierpnia, lecz w UTC juz 1 wrzesnia.
Zamowienie `1010` ma w zrodle 1 sierpnia, lecz w UTC jeszcze 31 lipca.
Oba sa poprawne, ale nie naleza do sierpniowego raportu UTC.
Nie dopisujemy ich do odrzutow. Odrzucenie danych i wybor okresu to rozne decyzje.

## 6. dates.py w trzech krokach

Najpierw napiszemy parser jednej wartosci, potem zastosujemy go do tabeli,
a na koncu dodamy wybor okresu. Kazdy krok ma osobna kontrole w konsoli.

### 6.1. Jeden tekst zamieniony na chwile UTC

W sekcji 2 przeliczylismy poprawna date w dwoch operacjach: odczyt tekstu
przez `fromisoformat` i konwersja przez `astimezone`.
Teraz opakujemy te operacje w funkcje, ktora sprawdza rowniez bledne dane.

Parser ma trzy zadania: wymagac niepustego tekstu, sprawdzic date i offset,
a potem zwrocic `datetime` w UTC. Brak offsetu dostanie osobny komunikat.
Skrajne daty moga miec poprawny zapis, lecz po przeliczeniu wyjsc poza zakres
lat obslugiwanych przez Pythona. Taki przypadek takze jest bledem rekordu.

Utworz `commerce_pipeline/dates.py` i wklej ponizszy kod jako cala poczatkowa zawartosc.
Importy przygotowuja caly modul: czesc z nich wykorzystamy w krokach 6.2 i 6.3.
`pandas` oraz pomocnicze funkcje z `schemas.py` pochodza z poprzedniej lekcji;
kropka w `from .schemas` oznacza import z tego samego pakietu.

```python
from datetime import date, datetime, time, timedelta, timezone

import pandas as pd

from .schemas import reject_record, rejected_frame


def parse_utc(value: str) -> datetime:
    if not isinstance(value, str) or not value.strip():
        raise ValueError("ordered_at: required ISO datetime text")
    try:
        parsed = datetime.fromisoformat(value.strip())
    except ValueError as exc:
        raise ValueError(f"ordered_at: invalid ISO datetime ({value!r})") from exc
    if parsed.tzinfo is None or parsed.utcoffset() is None:
        raise ValueError("ordered_at: timezone/offset required")
    try:
        return parsed.astimezone(timezone.utc)
    except OverflowError as exc:
        raise ValueError("ordered_at: UTC datetime outside supported range") from exc
```

`value: str` i `-> datetime` to adnotacje: opisuja oczekiwane wejscie i wynik.
Same nie wymuszaja typu. Tutaj robia to `isinstance` i warunki.
Operator `or` konczy sprawdzanie po pierwszym prawdziwym warunku,
wiec dla wartosci niebedacej tekstem Python nie wywola `.strip()`.
`strip()` usuwa biale znaki z obu koncow tekstu, ale nie dopisuje offsetu.

`raise ValueError` przerywa funkcje z informacja o blednych danych.
Pierwszy `try/except` obsluguje niepoprawny zapis lub kalendarz, a drugi
przepelnienie zakresu przy konwersji do UTC. Kontrola offsetu jest miedzy nimi,
wiec jej komunikat nie zostaje zastapiony ogolnym bledem parsowania.
`as exc` nadaje wyjatkowi nazwe, a `raise ... from exc` zachowuje jego przyczyne.
Zapis `{value!r}` wewnatrz f-stringa pokazuje reprezentacje tekstu,
w tym cudzyslowy i niewidoczne biale znaki.

Otworz nowa konsole `python` w katalogu projektu i wykonaj:

```python
from commerce_pipeline.dates import parse_utc

print(parse_utc("2024-08-01T10:00:00+02:00").isoformat())
try:
    parse_utc("2024-08-10T10:00:00")
except ValueError as exc:
    print(exc)
else:
    raise AssertionError("Oczekiwano bledu braku offsetu")
```

Oczekiwany wynik:

```text
2024-08-01T08:00:00+00:00
ordered_at: timezone/offset required
```

Modul importujemy jako `commerce_pipeline.dates` z katalogu zawierajacego pakiet.
Eksperymenty pozostaja w konsoli, a plik zawiera definicje funkcji i importy.

### 6.2. Od jednej daty do kolumny i odrzutow

Znamy juz z poprzednich lekcji DataFrame, czyli tabele pandas, i Series,
czyli pojedyncza kolumne z indeksem. Teraz utworzymy kolumne przechowujaca
chwile UTC zamiast tekstow. `pd.array` buduje tablice pandas o wskazanym typie.
`datetime64[us, UTC]` oznacza typ czasu z precyzja mikrosekund w UTC.
Skrot `us` oznacza mikrosekunde, czyli jedna milionowa sekundy.
Dzieki podaniu typu takze pusta tablica bedzie kolumna czasu, a nie tekstu.

Najpierw sprawdz samo dodanie kolumny dla dwoch poprawnych dat.
Ponizszy eksperyment wykonaj w konsoli, bez dopisywania go do pliku:

```python
import pandas as pd
from commerce_pipeline.dates import parse_utc

sample = pd.DataFrame({"ordered_at": [
    "2024-08-01T10:00:00+02:00",
    "2024-08-31T23:30:00-02:00",
]})
timestamps = [parse_utc(value) for value in sample["ordered_at"]]
sample["ordered_at_utc"] = pd.array(timestamps, dtype="datetime64[us, UTC]")
print(sample["ordered_at_utc"].dtype)
for timestamp in sample["ordered_at_utc"]:
    print(timestamp.isoformat())
```

Wynik:

```text
datetime64[us, UTC]
2024-08-01T08:00:00+00:00
2024-09-01T01:30:00+00:00
```

Lista skladana wywoluje parser dla kazdego tekstu. Dla poprawnych danych to wystarcza,
ale pierwszy blad przerwalby tworzenie calej listy. W dostawie potrzebujemy
przyjac poprawne rekordy, a wadliwe oddzielic z przyczyna.

Uzyjemy petli i trzech list: pozycji poprawnych wierszy, ich czasow UTC i odrzutow.
`to_dict("records")` daje slownik dla kazdego wiersza, a `enumerate` dodaje pozycje
od zera. Ta pozycja sluzy do wyboru przez `iloc`; nie jest numerem `record_number`.
Galaz `else` po `except` wykona sie tylko po udanym parsowaniu.

Poznany w lekcji 01 `reject_record` odzyskuje surowe pola z migawki `_raw_record`.
Dzieki temu odrzut zachowa pierwotny zapis kwoty i statusu.
`rejected_frame` tworzy tabele odrzutow o ustalonych kolumnach, takze bez wierszy.

Dopisz ponizszy blok na koncu `commerce_pipeline/dates.py`.
Zachowaj importy i funkcje `parse_utc` z kroku 6.1:

```python
def add_utc_dates(clean) -> tuple[pd.DataFrame, pd.DataFrame]:
    keep, timestamps, rejected = [], [], []
    for position, row in enumerate(clean.to_dict("records")):
        try:
            timestamp = parse_utc(row["ordered_at"])
        except ValueError as exc:
            rejected.append(reject_record(row, str(exc)))
        else:
            keep.append(position)
            timestamps.append(timestamp)
    result = clean.iloc[keep].copy().reset_index(drop=True)
    result["ordered_at_utc"] = pd.array(timestamps, dtype="datetime64[us, UTC]")
    return result, rejected_frame(rejected)
```

`tuple[pd.DataFrame, pd.DataFrame]` zapowiada pare tabel.
`keep`, `timestamps` i `rejected` sa trzema osobnymi listami.
`append` dopisuje element, zachowujac kolejnosc.
`iloc[keep]` wybiera poprawne pozycje, `copy()` tworzy osobna tabele,
a `reset_index(drop=True)` nadaje jej nowy indeks bez dodatkowej kolumny.
Kolumna `record_number` pozostaje bez zmian, podobnie jak oryginalne `ordered_at`.
W pandas `NaT` oznacza brakujaca date lub czas.
Tutaj kazdy blad konczy sie odrzutem z przyczyna, a nie zastapieniem daty przez `NaT`.

Po zapisaniu pliku otworz nowa konsole `python`.
Odtworz dane po polaczeniu klientow i sprawdz dzialanie nowej funkcji:

```python
from pathlib import Path
from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.transformations import (
    enrich_orders, normalize_customers, normalize_orders,
)
from commerce_pipeline.dates import add_utc_dates

raw = read_orders(Path("data/raw/orders.csv"))
raw_customers = read_customers(Path("data/raw/customers.csv"))
normalized, rejected_values = normalize_orders(raw)
customers = normalize_customers(raw_customers)
enriched, rejected_customers = enrich_orders(normalized, customers)
dated, rejected_dates = add_utc_dates(enriched)
print(len(enriched), len(dated), len(rejected_dates))
print(rejected_dates["rejection_reason"].iloc[0])
```

Wynik to `8 7 1`, a potem `ordered_at: timezone/offset required`.
Odrzucona data nalezy do zamowienia `1011`.
Dotychczasowe odrzuty nadal znajduja sie w `rejected_values` i `rejected_customers`;
polaczymy je w sekcji 7.

### 6.3. Od maski logicznej do wyboru okresu

Najpierw wybierzmy sierpien bez funkcji, dla trzech przygotowanych chwil.
Dwa porownania sprawdzaja dolna i gorna granice. Operator `&` laczy
warunki dla kazdego wiersza: oba musza byc prawdziwe.
Nawiasy oddzielaja pelne porownania przed ich polaczeniem.

W konsoli wykonaj:

```python
from datetime import datetime
import pandas as pd

sample = pd.DataFrame({"ordered_at_utc": pd.array([
    "2024-08-01T00:00:00Z",
    "2024-08-31T23:59:59.999999Z",
    "2024-09-01T00:00:00Z",
], dtype="datetime64[us, UTC]")})
lower = datetime.fromisoformat("2024-08-01T00:00:00Z")
exclusive = datetime.fromisoformat("2024-09-01T00:00:00Z")
mask = (sample["ordered_at_utc"] >= lower) & (sample["ordered_at_utc"] < exclusive)
print(sample.loc[mask].index.tolist())
```

Wynik `[0, 1]` oznacza, ze do sierpnia naleza dwa pierwsze wiersze.
Polnoc 1 wrzesnia jest juz poza okresem.

Funkcja zrobi to samo dla dowolnych granic podanych jako `date`.
`date | None` znaczy dzien albo brak ograniczenia, a `= None` ustala wartosc domyslna.
`datetime.combine` laczy dzien z godzina `time.min`, czyli polnoca, oraz strefa UTC.
Do koncowej daty dodajemy `timedelta(days=1)`, aby otrzymac wylaczna gorna granice.

Granice sprawdzamy przed filtrowaniem. Dokladne `type(value) is date` odrzuca
takze `datetime`, mimo ze jest on podklasa `date`: oczekujemy calego dnia,
a nie dowolnej godziny. Dla `end=date.max` pomijamy gorne ograniczenie,
poniewaz kazda reprezentowalna chwila UTC nalezy najpozniej do tego dnia.
Nie probujemy tworzyc nieistniejacej nastepnej daty.

Dopisz ponizszy blok na koncu `commerce_pipeline/dates.py`.
Zachowaj oba poprzednie kroki:

```python
def select_period(clean, start: date | None = None, end: date | None = None) -> pd.DataFrame:
    for value in (start, end):
        if value is not None and type(value) is not date:
            raise ValueError("period bounds must be calendar dates")
    if start is not None and end is not None and start > end:
        raise ValueError("start must not be after end")
    mask = pd.Series(True, index=clean.index)
    if start is not None:
        mask &= clean["ordered_at_utc"] >= datetime.combine(start, time.min, timezone.utc)
    if end is not None and end != date.max:
        exclusive = datetime.combine(end + timedelta(days=1), time.min, timezone.utc)
        mask &= clean["ordered_at_utc"] < exclusive
    return clean.loc[mask].copy().reset_index(drop=True)
```

Poczatkowa maska ma `True` dla kazdego wiersza i indeks zgodny z tabela.
`&=` laczy dotychczasowa maske z kolejnym warunkiem, zawezajac wybor.
`loc[mask]` wybiera tylko wiersze oznaczone jako `True`.
Brak obu granic zachowuje wszystkie wiersze.

Po zapisaniu modulu otworz nowa konsole `python` i sprawdz funkcje:

```python
from datetime import date
import pandas as pd
from commerce_pipeline.dates import select_period

sample = pd.DataFrame({"ordered_at_utc": pd.array([
    "2024-08-01T00:00:00Z",
    "2024-08-31T23:59:59.999999Z",
    "2024-09-01T00:00:00Z",
], dtype="datetime64[us, UTC]")})
selected = select_period(sample, date(2024, 8, 1), date(2024, 8, 31))
assert len(selected) == 2
assert selected["ordered_at_utc"].tolist() == sample["ordered_at_utc"].iloc[:2].tolist()
print("wybor sierpnia OK")
```

Oczekiwany komunikat to `wybor sierpnia OK`.
Modul `dates.py` zawiera teraz trzy funkcje; kolejne bloki konsolowe beda sprawdzaly
rowniez bledne granice, puste dane i brak zmian wejscia.

### 6.4. Pelna aktualizacja schemas.py po dodaniu czasu

Zastap cala zawartosc `commerce_pipeline/schemas.py` ponizszym modulem.
Zachowuje on narzedzia z lekcji 01 i dodaje publiczna liste dziewieciu kolumn clean.
Nowa galaz `elif column == "ordered_at_utc"` nadaje typ UTC z precyzja mikrosekund,
gdy tabela jest budowana przez `typed_frame`, rowniez bez wierszy.
Prywatne `_raw_record` sluzy tylko odrzutom i nie nalezy do eksportu.

```python
import pandas as pd

ORDER_COLUMNS = ["order_id", "customer_id", "status", "amount", "ordered_at"]
CUSTOMER_COLUMNS = ["customer_id", "customer_name", "country"]
REJECT_COLUMNS = [*ORDER_COLUMNS, "record_number", "rejection_reason"]
NORMALIZED_COLUMNS = [
    "record_number", "order_id", "customer_id", "status", "amount_cents",
    "ordered_at", "_raw_record",
]
CLEAN_COLUMNS = [
    "record_number", "order_id", "customer_id", "status", "amount_cents",
    "ordered_at", "customer_name", "country", "ordered_at_utc",
]
REPORT_COLUMNS = ["country", "paid_orders_count", "paid_revenue_cents"]
MAX_CENTS = 10**12
INT64_MAX = 2**63 - 1
STATUSES = frozenset({"paid", "pending", "cancelled"})


def typed_frame(records, columns) -> pd.DataFrame:
    frame = pd.DataFrame(records, columns=columns)
    for column in columns:
        if column in {"record_number", "amount_cents", "paid_orders_count", "paid_revenue_cents"}:
            frame[column] = frame[column].astype("int64")
        elif column == "ordered_at_utc":
            frame[column] = pd.array(frame[column], dtype="datetime64[us, UTC]")
        elif column != "_raw_record":
            frame[column] = frame[column].astype("string")
    return frame


def reject_record(row, reason: str) -> dict:
    # The private source snapshot keeps late-stage rejects faithful to the CSV.
    source = row.get("_raw_record", row)
    return {**{key: source[key] for key in ORDER_COLUMNS},
            "record_number": row["record_number"], "rejection_reason": reason}


def rejected_frame(records=()) -> pd.DataFrame:
    return typed_frame(records, REJECT_COLUMNS)
```

## 7. Kompletny pipeline.py i main.py na koniec etapu 02

Zastap `commerce_pipeline/pipeline.py` ponizszym kodem. Importy pochodza tylko z etapow 01-02.
`CLEAN_COLUMNS` jest lista dziewieciu publicznych kolumn z `schemas.py`.
`add_utc_dates` jeszcze zachowuje prywatna migawke `_raw_record`;
dopiero wybor publicznych kolumn ja usuwa.
Funkcja `prepare_orders` sklada etapy, `run_lesson` prezentuje wyniki, a `main` tylko wywoluje funkcje.

```python
from datetime import date
from pathlib import Path

import pandas as pd

from commerce_pipeline.dates import add_utc_dates, select_period
from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.schemas import CLEAN_COLUMNS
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
    print(f"raw={len(raw)} clean={len(clean)} rejected={len(rejected)}")
    print(report.to_string(index=False))
    selected = select_period(clean, date(2024, 8, 1), date(2024, 8, 31))
    selected_report = build_country_report(selected)
    print(f"selected={len(selected)} out_of_period={len(clean) - len(selected)}")
    print(selected_report.to_string(index=False))

```

Zastap glowny `main.py` kompletnym, malym punktem wejscia:

```python
from commerce_pipeline.pipeline import run_lesson


def main():
    run_lesson()


if __name__ == "__main__":
    main()
```

`Path` opisuje sciezke niezaleznie od separatora systemowego; sciezki wzgledne liczymy od katalogu terminala.
`pd.concat` laczy odrzuty pionowo, a `ignore_index=True` nie zachowuje roboczych indeksow etapow.
`sort_values` przywraca kolejnosc rekordow dostawy. Nie usuwamy duplikatow `order_id` w odrzutach.
Rozpakowanie `raw, clean, rejected, report` przypisuje cztery elementy zwroconej krotki.
`len` liczy wiersze, `to_string(index=False)` drukuje tabele bez indeksu.
Warunek `__name__ == "__main__"` odroznia uruchomienie skryptu od importu.
Dlatego pozniejszy `from commerce_pipeline.pipeline import prepare_orders` nie uruchamia calego raportowania.
Pliki `data/raw/orders.csv` i `data/raw/customers.csv` sa czytane przy wywolaniu
`prepare_orders()`, a nie podczas importu modulu.

Uruchom `python main.py`. Oczekiwany pierwszy wiersz to `raw=15 clean=7 rejected=8`.
Raport calosci i raport sierpnia maja nastepujace wartosci:

| Zakres | country | paid_orders_count | paid_revenue_cents |
|---|---|---|---|
| calosc | DE | 3 | 29000 |
| calosc | PL | 1 | 12050 |
| calosc | UNKNOWN | 1 | 0 |
| sierpien UTC | PL | 1 | 12050 |
| sierpien UTC | DE | 1 | 8000 |
| sierpien UTC | UNKNOWN | 1 | 0 |

Drugi licznik ma postac `selected=5 out_of_period=2`.
W calosci mamy 5 platnych i 41050 groszy, w okresie 3 platne i 20050 groszy.
Poza okresem sa poprawne zamowienia, a nie nowe odrzuty.

## 8. Kontrola granic i diagnoza

Po zmianach plikow otworz nowa konsole `python` w katalogu projektu.
Ponizszy blok jest kompletny: sam importuje funkcje i wczytuje dane.
`assert` sprawdza warunek i przy niezgodnosci zglasza `AssertionError`.
Uzywamy go tu do sprawdzenia wyniku, a walidacja danych w funkcjach nadal
zglasza `ValueError` niezaleznie od tych prob.

### 8.1. Okres, granice i niezmiennosc wejscia

```python
from datetime import date, datetime
import pandas as pd
from commerce_pipeline.pipeline import prepare_orders
from commerce_pipeline.dates import select_period
from commerce_pipeline.schemas import CLEAN_COLUMNS

raw, clean, rejected, report = prepare_orders()
assert (len(raw), len(clean), len(rejected)) == (15, 7, 8)
assert list(clean.columns) == CLEAN_COLUMNS
assert len(CLEAN_COLUMNS) == 9
before = clean.copy(deep=True)
assert len(select_period(clean)) == 7
assert len(select_period(clean, start=date.min)) == 7
assert len(select_period(clean, end=date.max)) == 7
assert len(select_period(clean, start=date(2024, 8, 1))) == 6
assert len(select_period(clean, end=date(2024, 8, 31))) == 6
assert len(select_period(clean, date(2024, 8, 1), date(2024, 8, 1))) == 1
assert len(select_period(clean.iloc[0:0])) == 0
pd.testing.assert_frame_equal(clean, before)

edges = pd.DataFrame({"ordered_at_utc": pd.array([
    "2024-08-01T00:00:00Z", "2024-08-31T23:59:59.999999Z",
    "2024-09-01T00:00:00Z",
], dtype="datetime64[us, UTC]")})
selected = select_period(edges, date(2024, 8, 1), date(2024, 8, 31))
pd.testing.assert_frame_equal(selected, edges.iloc[:2].reset_index(drop=True))
try:
    select_period(clean, date(2024, 9, 1), date(2024, 8, 1))
except ValueError:
    print("odwrocony zakres odrzucony")
else:
    raise AssertionError("Oczekiwano ValueError dla odwroconego zakresu")

for invalid_bound in ("2024-08-01", datetime(2024, 8, 1), 0):
    for start, end in ((invalid_bound, None), (None, invalid_bound)):
        try:
            select_period(clean, start, end)
        except ValueError:
            pass
        else:
            raise AssertionError("Oczekiwano ValueError dla granicy innej niz date")
print("kontrole granic OK")
```

Oczekiwane komunikaty to `odwrocony zakres odrzucony` i `kontrole granic OK`.
Galaz `else` po `except` powoduje, ze brak oczekiwanego wyjatku jest bledem testu.
`pd.testing.assert_frame_equal` porownuje wartosci i typy obu tabel.
Pusty wybor `iloc[0:0]` zachowuje kolumny oraz ich typy.

### 8.2. Parser, pusta tabela i wszystkie daty bledne

Nastepny blok mozesz wykonac w osobnej konsoli. Odtwarza `enriched` od surowych
zamowien i klientow, zamiast korzystac ze zmiennej lokalnej funkcji `prepare_orders`.
Dla proby samych dat naive zmieniamy kopie surowej tabeli przed normalizacja.
Wtedy takze migawka `_raw_record` opisuje rzeczywiste dane tej proby.

```python
from datetime import timedelta
from pathlib import Path
import pandas as pd
from commerce_pipeline.dates import add_utc_dates, parse_utc
from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.schemas import ORDER_COLUMNS, REJECT_COLUMNS
from commerce_pipeline.transformations import (
    enrich_orders, normalize_customers, normalize_orders,
)

for value in ("", " ", None, 42, "2024-02-30T10:00:00Z",
              "2024-10-27T02:30:00",
              "0001-01-01T00:00:00+14:00", "9999-12-31T23:59:59-14:00"):
    try:
        parse_utc(value)
    except ValueError:
        pass
    else:
        raise AssertionError(f"Oczekiwano bledu dla {value!r}")
try:
    parse_utc("2024-08-10T10:00:00")
except ValueError as exc:
    assert str(exc) == "ordered_at: timezone/offset required"
else:
    raise AssertionError("Oczekiwano bledu braku offsetu")
first = parse_utc("2024-10-27T02:30:00+02:00")
second = parse_utc("2024-10-27T02:30:00+01:00")
assert second - first == timedelta(hours=1)

raw = read_orders(Path("data/raw/orders.csv"))
raw_before = raw.copy(deep=True)
raw_customers = read_customers(Path("data/raw/customers.csv"))
customers = normalize_customers(raw_customers)
normalized, rejected_values = normalize_orders(raw)
enriched, rejected_customers = enrich_orders(normalized, customers)
enriched_before = enriched.copy(deep=True)

empty_dated, empty_rejected = add_utc_dates(enriched.iloc[0:0].copy())
assert len(empty_dated) == len(empty_rejected) == 0
assert list(empty_dated.columns) == [*enriched.columns, "ordered_at_utc"]
assert list(empty_rejected.columns) == REJECT_COLUMNS
assert str(empty_dated["ordered_at_utc"].dtype) == "datetime64[us, UTC]"

raw_naive = raw.copy(deep=True)
raw_naive["ordered_at"] = "2024-08-10T10:00:00"
normalized_naive, rejected_values_naive = normalize_orders(raw_naive)
enriched_naive, rejected_customers_naive = enrich_orders(normalized_naive, customers)
naive_before = enriched_naive.copy(deep=True)
all_bad, all_rejected = add_utc_dates(enriched_naive)
assert len(all_bad) == 0
assert len(all_rejected) == len(enriched_naive) == 8
assert str(all_bad["ordered_at_utc"].dtype) == "datetime64[us, UTC]"
assert all_rejected["record_number"].tolist() == enriched_naive["record_number"].tolist()
assert (all_rejected["rejection_reason"] == "ordered_at: timezone/offset required").all()
expected_raw = pd.DataFrame(
    enriched_naive["_raw_record"].tolist(), columns=ORDER_COLUMNS,
).astype("string")
pd.testing.assert_frame_equal(all_rejected[ORDER_COLUMNS], expected_raw)
pd.testing.assert_frame_equal(raw, raw_before)
pd.testing.assert_frame_equal(enriched, enriched_before)
pd.testing.assert_frame_equal(enriched_naive, naive_before)
print("parser i puste wyniki OK")
```

Wynik to `parser i puste wyniki OK`.
W ostatniej probie sprawdzamy etap dat: wszystkie osiem zamowien po polaczeniu
klientow trafia do odrzutow dat. Wczesniejsze odrzuty normalizacji i klientow
pozostaja osobnymi wynikami, tak jak w zwyklym przebiegu.
Porownanie pol z `expected_raw` sprawdza, ze pozny odrzut zachowal surowe teksty,
a nie znormalizowana kwote lub status.

### 8.3. Jak szukac przyczyny rozbieznosci

Gdy nadal widzisz 44050 groszy, sprawdz, czy raport powstaje dopiero po `add_utc_dates`.
Gdy odrzut ma brak `amount`, sprawdz migawke `_raw_record` z lekcji 01.
Gdy liczba odrzutow wynosi 10 po filtrze, sprawdz, czy dwa poprawne zamowienia
spoza sierpnia nie zostaly dopisane do blednych rekordow.
Przy bledzie porownania naive/aware sprawdz typ kolumny przez
`clean["ordered_at_utc"].dtype` oraz `tzinfo` i `utcoffset()` pojedynczej wartosci.
Poprawka powinna zapewnic konwersje do UTC, a nie usuwac informacje o strefie.

Wykonaj zadanie praktyczne, korzystajac z tych prob jako punktu wyjscia.

## Dokumentacja pierwotna

- [Python 3.12: date, datetime, aware/naive i konwersja stref](https://docs.python.org/3.12/library/datetime.html)
- [Python 3.12: ZoneInfo, dane stref i fold](https://docs.python.org/3.12/library/zoneinfo.html)
- [pandas: DatetimeTZDtype](https://pandas.pydata.org/docs/reference/api/pandas.DatetimeTZDtype.html)
- [pandas: tworzenie tablic z jawnym dtype](https://pandas.pydata.org/docs/reference/api/pandas.array.html)
