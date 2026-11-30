# 02. Pandas: od pliku zamowien do pierwszej tabeli

[Zadanie praktyczne: inspekcja dostawy](../zadania/02_pandas_podstawy.md)

## 1. Punkt startu i cel

W [lekcji 01](01_pandas_wprowadzenie.md) poznalismy podstawowe operacje na malych tabelach. Teraz wykorzystamy je do odczytania i sprawdzenia plikow zamowien.

Budujemy jeden projekt `commerce_pipeline`, rozwijany przez osiem lekcji.
Pipeline to uporzadkowany przeplyw: odczyt, kontrola, transformacja i wynik.
W tej lekcji odczytamy dane i obejrzymy ich zawartosc.

Pandas to biblioteka Pythona do pracy z danymi tabelarycznymi.
Znany modul `csv` pomaga odczytac kolejne rekordy pliku. Pandas dodatkowo
pozwala wybierac kolumny, filtrowac wiersze i wykonywac operacje na calej
kolumnie bez pisania osobnej petli dla kazdej operacji.

Podstawowa struktura Pandas to `DataFrame`: tabela z nazwanymi kolumnami
i indeksem, czyli etykietami wierszy. Pojedyncza kolumne mozemy otrzymac
jako `Series`: jednowymiarowy ciag wartosci z indeksem.
Najpierw zobaczymy te struktury na danych, potem porownamy sposob ich wyboru.

Dane pochodza z fikcyjnego sklepu. Jeden rekord `orders.csv` opisuje
zamowienie; `customers.csv` opisuje klientow. Wszystkie kwoty sa w PLN.
W dalszej czesci projektu kwoty zapiszemy jako calkowita liczbe groszy
w polu `amount_cents`. Kraj klienta nie zmienia waluty zamowienia.

Zestaw zawiera celowe bledy. Zachowujemy oryginalne CSV bez zmian:
sa zapisem tego, co otrzymalismy. Pozniej funkcje projektu rozdziela
rekordy poprawne i odrzucone. Teraz poznajemy zawartosc dostawy.

Po lekcji odczytasz 15 zamowien i 4 klientow, rozroznisz Series
od DataFrame oraz wybierzesz wiersze przez etykiety, pozycje i maski.

## 2. Projekt, interpreter i pliki

Utworz nowy projekt o nazwie `commerce_pipeline`.
Wybierz interpreter Python 3.12+ i osobne srodowisko wirtualne projektu.
Srodowisko wirtualne oddziela zainstalowane biblioteki od innych projektow.

Utworz plik `main.py` w katalogu glownym projektu.
Utworz katalogi `commerce_pipeline`, `data/raw`, `data/out` i `tests`.
Na tym etapie `data/out` i `tests` pozostaja puste.

Utworz pusty plik `commerce_pipeline/__init__.py`.
Ten plik oznacza zwykly pakiet Pythona: katalog z modulami, ktore mozemy
importowac wspolna nazwa. Modul to tutaj pojedynczy plik `.py`.
Zewnetrzny katalog jest projektem, wewnetrzny katalog jest pakietem.

Skopiuj dwa pliki danych z katalogu materialow tej iteracji:

- `materialy/dane/orders.csv` -> `commerce_pipeline/data/raw/orders.csv`;
- `materialy/dane/customers.csv` -> `commerce_pipeline/data/raw/customers.csv`.

Po prawej stronie pierwsze `commerce_pipeline` oznacza katalog projektu.
Wzgledem katalogu z `main.py` sciezki to `data/raw/orders.csv`
i `data/raw/customers.csv`. Zachowaj pliki w oryginalnej postaci;
ponowny zapis w arkuszu kalkulacyjnym moze zmienic ich wartosci.

Docelowy widok po wykonaniu tej lekcji:

```text
commerce_pipeline/             katalog projektu, tutaj terminal
    main.py
    commerce_pipeline/         pakiet importowany przez Pythona
        __init__.py
        ingestion.py
        inspection.py
        schemas.py             dodamy w sekcji 8
    data/
        raw/
            orders.csv
            customers.csv
        out/                   na razie pusty
    tests/                     na razie pusty
```

W terminalu projektu, nie w konsoli ze znakiem `>>>`, wykonaj:

```powershell
python --version
python -m pip install pandas
python -m pip show pandas
```

`python -m pip` uruchamia instalator dla wybranego interpretera.
Jedyna dodatkowa biblioteka tej lekcji to Pandas.
Moduly `csv`, `io`, `pathlib` i `tempfile` sa czescia Pythona.

Jesli terminal nie uzywa interpretera projektu, wybierz go w IDE.
Mozesz tez utworzyc srodowisko i wywolac jego interpreter bez aktywacji:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install pandas
.\.venv\Scripts\python.exe --version
```

W tym wariancie w dalszych poleceniach zastap `python` przez
`.\.venv\Scripts\python.exe`, np. `.\.venv\Scripts\python.exe main.py`.
Nie trzeba zmieniac globalnych ustawien bezpieczenstwa PowerShell.

## 3. Co odczytujemy i czego nie zgadujemy

Pierwszy rekord CSV zawiera nazwy kolumn.
Separator `;` oddziela pola; przecinek w kwocie nie dzieli rekordu.

```csv
order_id;customer_id;status;amount;ordered_at
1001;1; PAID ;120,50;2024-08-01T10:00:00+02:00
1002;2;paid;80.00;2024-08-02T12:00:00+02:00
```

Kolumny zamowien maja dokladnie taka kolejnosc:

```text
order_id, customer_id, status, amount, ordered_at
```

Klienci maja kolumny `customer_id, customer_name, country`.
To dwa rozne schematy. Schemat opisuje nazwy i uklad pol, pozniej takze typy.

ID jest identyfikatorem, nie wielkoscia do dodawania.
Tekst `001` nie musi oznaczac tego samego klienta co `1`.
Dlatego odczytujemy pola jako tekst i nie pozwalamy parserowi zgadywac liczb.
Kwota `NaN` tez pozostanie tekstem. Jej ocena biznesowa nastapi w lekcji 03.

Przy wybranych ustawieniach odczytu puste pole da tekst `""`, a nie
brak Pandas `pd.NA`. Brak oznacza nieobecna wartosc w modelu tabeli.
Pusty tekst jest obecna wartoscia o zerowej dlugosci.
Ustawienie `keep_default_na=False` zapobiega automatycznemu rozpoznawaniu
pustych pol oraz napisow takich jak `NaN` jako brakow.

Rekord CSV moze zawierac nowa linie w polu zapisanym w cudzyslowach.
Parser rozumie takie pole; zwykle `split(";")` lub `splitlines()`
nie wystarczy do poprawnego odczytu CSV.
Numer `record_number` bedzie pozycja rekordu danych po naglowku,
liczona od 1. To nie musi byc fizyczny numer linii w edytorze.

## 4. Pierwszy odczyt

Odczyt umiescimy w osobnym module, zeby ten sam sposob wczytywania danych
mogly wykorzystywac rozne funkcje projektu.
`pd.read_csv` odczytuje CSV i zwraca DataFrame.
Argument `sep=";"` wybiera separator, a `dtype="string"` ustawia
tekstowy typ Pandas dla pol CSV.

Utworz plik `commerce_pipeline/ingestion.py` i wstaw caly ponizszy modul.
To pierwszy etap odczytu. Kontrole formatu pliku dodamy w sekcji 8.

```python
from pathlib import Path

import pandas as pd


def read_orders(path: Path) -> pd.DataFrame:
    frame = pd.read_csv(path, sep=";", dtype="string", keep_default_na=False)
    frame["record_number"] = pd.Series(range(1, len(frame) + 1), dtype="int64")
    return frame


def read_customers(path: Path) -> pd.DataFrame:
    return pd.read_csv(path, sep=";", dtype="string", keep_default_na=False)
```

`import pandas as pd` nadaje bibliotece krotki alias `pd`.
`Path` reprezentuje sciezke: `Path("data/raw/orders.csv")` wskazuje plik,
ale samo nie odczytuje jego zawartosci.
`path: Path` oraz `-> pd.DataFrame` to adnotacje opisujace wejscie i wynik;
same nie sprawdzaja typow podczas wykonania.

`len(frame)` liczy wiersze tabeli.
`range(1, len(frame) + 1)` daje numery od 1 do liczby rekordow wlacznie.
`pd.Series(..., dtype="int64")` tworzy Series liczb calkowitych.
Przypisanie `frame["record_number"] = ...` dodaje ja jako nowa kolumne,
za kolumnami odczytanymi z CSV. Typ `int64` oznacza 64-bitowe liczby calkowite.
Oryginalny plik i wartosci `order_id` pozostaja bez zmian.

## 5. Pierwszy podglad, potem diagnostyka tabeli

### 5.1. Odczyt, rozmiary i widoczny indeks

`shape` to para: liczba wierszy i kolumn.
`head(3)` zwraca pierwsze trzy wiersze bez zmiany tabeli.
`to_string()` przygotowuje tekstowy wydruk tabeli.

Utworz `commerce_pipeline/inspection.py` z cala ponizsza zawartoscia:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_customers, read_orders


def inspect_delivery() -> None:
    orders = read_orders(Path("data/raw/orders.csv"))
    customers = read_customers(Path("data/raw/customers.csv"))
    print("Zamowienia:", orders.shape)
    print("Klienci:", customers.shape)
    print(orders.head(3).to_string())
```

W pliku `main.py` umiesc kompletny punkt wejscia:

```python
from commerce_pipeline.inspection import inspect_delivery


def main() -> int:
    inspect_delivery()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

W `main.py` importujemy funkcje z modulu `inspection`.
Ten modul korzysta z funkcji odczytu z `ingestion`.
`None` w adnotacji oznacza funkcje bez wyniku do dalszych obliczen.
`main` wywoluje funkcje, a logika pracy na tabelach pozostaje w pakiecie.

Warunek z `__name__` uruchamia program przy bezposrednim wykonaniu pliku.
Sam import `main` nie odczytuje danych ani nie drukuje wynikow.
`SystemExit` przekazuje kod 0 do systemu jako oznaczenie sukcesu.

Uruchom z katalogu zawierajacego `main.py`:

```powershell
python main.py
```

Otrzymasz rozmiary `(15, 6)` i `(4, 3)` oraz pierwsze trzy zamowienia.
Przy tym odczycie Pandas nadaje wierszom indeks `0, 1, 2, ...`.
Lewa, nienazwana czesc wydruku to indeks, a nie dodatkowa kolumna CSV.
W pierwszym wierszu zobaczysz trzy rozne informacje:

```text
indeks    order_id    record_number
0         1001        1
1         1002        2
2         1003        3
```

To fragment danych pokazujacy relacje miedzy numerami, nie pelny wydruk.
Indeks sluzy do wyboru wierszy w Pandas, `order_id` identyfikuje zamowienie,
a `record_number` wskazuje jego pozycje w otrzymanej dostawie.

### 5.2. Typy, statusy i braki

Dodamy podsumowania, ktore pozwalaja sprawdzic sposob odczytu:
`dtypes` pokazuje typ kazdej kolumny, a `info()` drukuje rozmiar,
typy i liczby obecnych wartosci. `info()` zwraca `None`,
wiec wywolujemy je bez dodatkowego `print`.

`orders["status"]` wybiera jedna kolumne jako Series.
Jej `value_counts()` liczy wystapienia poszczegolnych wartosci;
`dropna=False` wlacza do zliczenia takze braki.
`orders.isna()` zwraca tabele wartosci logicznych: True oznacza brak.
`sum()` liczy True w kazdej kolumnie, a `to_dict()` zamienia wynik na slownik.

Zastap cala zawartosc `commerce_pipeline/inspection.py` ponizszym modulem.
Plik `main.py` pozostaw bez zmian.

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_customers, read_orders


def inspect_delivery() -> None:
    orders = read_orders(Path("data/raw/orders.csv"))
    customers = read_customers(Path("data/raw/customers.csv"))
    print("Zamowienia:", orders.shape)
    print("Klienci:", customers.shape)
    print(orders.head(3).to_string())
    print(orders.dtypes)
    orders.info()
    print(orders["status"].value_counts(dropna=False))
    print("Braki:", orders.isna().sum().to_dict())
```

Ponownie wykonaj `python main.py`.
Piec kolumn z CSV ma typ tekstowy `string`, a `record_number` ma typ `int64`.
Format opisu typu tekstowego oraz `info()` moze zalezec od wersji Pandas.
Wiersz z liczba brakow bedzie wygladal tak:

```text
Braki: {'order_id': 0, 'customer_id': 0, 'status': 0, 'amount': 0, 'ordered_at': 0, 'record_number': 0}
```

Zero brakow nie oznacza poprawnosci wszystkich danych.
`NaN` w `amount` jest napisem, wiec `isna()` go nie zaznacza.
Status `' PAID '` ze spacjami jest w surowym zliczeniu inna wartoscia niz `'paid'`.

## 6. Wybor kolumn, wierszy i masek

### 6.1. Series i DataFrame oraz loc i iloc

`orders["amount"]` daje Series o ksztalcie `(15,)`.
`orders[["amount"]]` przekazuje liste nazw kolumn i daje DataFrame
o ksztalcie `(15, 1)`: 15 wierszy, jedna kolumna.
Przecinek w `(15,)` oznacza jednoelementowa krotke.
`type(wynik).__name__` pozwala wydrukowac nazwe typu wyniku.

`loc` wybiera wiersze i kolumny przez etykiety.
`iloc` wybiera je przez pozycje liczone od zera.
W zapisie `[wiersze, kolumny]` przecinek rozdziela oba wybory.
Dlatego `orders.loc[0, "order_id"]` i `orders.iloc[0, 0]`
wskazuja tutaj te sama wartosc: `1001`.

Zakres `loc[0:2]` obejmuje koncowa etykiete 2, czyli trzy wiersze.
Zakres `iloc[0:2]`, jak zwykly wycinek listy, pomija koncowa pozycje 2,
czyli wybiera dwa wiersze. W obu podgladach wybierzemy te same kolumny.

Dopisz ponizsza kompletna funkcje na koncu `commerce_pipeline/inspection.py`.
Zachowaj dotychczasowe importy i `inspect_delivery`.

```python
def inspect_selection() -> None:
    orders = read_orders(Path("data/raw/orders.csv"))
    amounts = orders["amount"]
    amount_table = orders[["amount"]]
    print(type(amounts).__name__, amounts.shape)
    print(type(amount_table).__name__, amount_table.shape)
    print("loc order_id:", orders.loc[0, "order_id"])
    print("iloc order_id:", orders.iloc[0, 0])
    print(orders.loc[0:2, ["order_id", "customer_id"]].to_string())
    print(orders.iloc[0:2, 0:2].to_string())
```

Zastap caly plik `main.py` ponizsza wersja:

```python
from commerce_pipeline.inspection import inspect_delivery, inspect_selection


def main() -> int:
    inspect_delivery()
    inspect_selection()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Wykonaj `python main.py`.
Nowa czesc wypisze `Series (15,)`, `DataFrame (15, 1)`,
dwa odczyty `1001`, a potem podglady trzech i dwoch wierszy.

### 6.2. Normalizacja tekstu i pierwsza maska

Przed porownaniem statusow usuniemy skrajne biale znaki i zmienimy litery
na male. Takie sprowadzenie roznych zapisow do wspolnej postaci nazywamy
normalizacja. Napis `' PAID '` i napis `'paid'` dadza wtedy `'paid'`.

`Series.str` udostepnia operacje tekstowe dla wartosci calej Series.
`.str.strip()` usuwa skrajne biale znaki, a `.str.lower()` zmienia litery
na male. Wynik przypiszemy do nowej zmiennej `status`;
nie nadpisuje to kolumny w `orders`.

Porownanie `status == "paid"` tworzy maske: Series wartosci True albo False
dla kolejnych wierszy. `loc[maska, kolumny]` wybiera te wiersze,
dla ktorych maska ma True, i wskazane kolumny.
Tworz maske z tej tabeli, ktora filtrujesz: Pandas dopasowuje etykiety
indeksu maski do etykiet indeksu tabeli.

Zastap tylko funkcje `inspect_selection` ponizsza wersja.
Importy, `inspect_delivery` oraz `main.py` pozostaja bez zmian.

```python
def inspect_selection() -> None:
    orders = read_orders(Path("data/raw/orders.csv"))
    amounts = orders["amount"]
    amount_table = orders[["amount"]]
    print(type(amounts).__name__, amounts.shape)
    print(type(amount_table).__name__, amount_table.shape)
    print("loc order_id:", orders.loc[0, "order_id"])
    print("iloc order_id:", orders.iloc[0, 0])
    print(orders.loc[0:2, ["order_id", "customer_id"]].to_string())
    print(orders.iloc[0:2, 0:2].to_string())
    status = orders["status"].str.strip().str.lower()
    paid_mask = status == "paid"
    print("Maska paid:", paid_mask.head(4).tolist())
    chosen = orders.loc[paid_mask, ["record_number", "order_id", "amount"]].copy()
    print("Paid tekstowo:", len(chosen))
    print("Indeks paid:", chosen.index.tolist())
    print("Trzeci przez pozycje:", chosen.iloc[2]["order_id"])
```

Wykonaj `python main.py`. Pierwsze cztery wartosci maski to
`[True, True, False, True]`. Wybranych rekordow jest 12.
`tolist()` zamienia wartosci Series albo etykiety indeksu na liste.

Wybor zachowuje indeks z tabeli zrodlowej: jego poczatek to `[0, 1, 3, 4]`.
Dlatego trzeci wybrany wiersz ma pozycje 2, ale etykiete 3.
`chosen.iloc[2]["order_id"]` wypisze `1004`;
`chosen.loc[2, "order_id"]` zglosiloby `KeyError`, bo etykiety 2 tu nie ma.
`copy()` tworzy niezalezna kopie wybranych danych do dalszych zmian.

## 7. Laczenie masek i bezpieczna zmiana podgladu

`&` laczy maski przez "i", a `|` przez "lub".
Kazde porownanie zamykamy w nawiasach.
Pythonowe `and` i `or` oczekuja pojedynczej wartosci logicznej,
wiec nie zastepuja tych operatorow przy laczeniu calych Series.
`int(maska.sum())` daje zwykla liczbe wierszy spelniajacych warunek.

Aby zmienic podglad, utworzymy `preview = orders.copy()`.
Przypisanie `preview.loc[:, "status"] = ...` zmienia wskazana kolumne
we wszystkich wierszach kopii; dwukropek oznacza wszystkie wiersze.
`repr(...)` pokazuje napis z cudzyslowami, ulatwiajac dostrzezenie spacji.
Zapis `orders[mask]["status"] = ...` nie wskazuje jednoznacznie tabeli,
ktora chcemy zmienic; stosujemy pojedyncze przypisanie przez `loc`.

Zastap tylko funkcje `inspect_selection` ponizsza kompletna wersja.
To jej docelowy kod w tej lekcji. Zachowaj importy i `inspect_delivery`
z sekcji 5.2 oraz `main.py` z sekcji 6.1.

```python
def inspect_selection() -> None:
    orders = read_orders(Path("data/raw/orders.csv"))
    amounts = orders["amount"]
    amount_table = orders[["amount"]]
    print(type(amounts).__name__, amounts.shape)
    print(type(amount_table).__name__, amount_table.shape)
    print("loc order_id:", orders.loc[0, "order_id"])
    print("iloc order_id:", orders.iloc[0, 0])
    print(orders.loc[0:2, ["order_id", "customer_id"]].to_string())
    print(orders.iloc[0:2, 0:2].to_string())
    status = orders["status"].str.strip().str.lower()
    paid_mask = status == "paid"
    print("Maska paid:", paid_mask.head(4).tolist())
    chosen = orders.loc[paid_mask, ["record_number", "order_id", "amount"]].copy()
    print("Paid tekstowo:", len(chosen))
    print("Indeks paid:", chosen.index.tolist())
    print("Trzeci przez pozycje:", chosen.iloc[2]["order_id"])
    other_mask = (status == "pending") | (status == "cancelled")
    check_mask = paid_mask & (orders["customer_id"] == "2")
    print("Pending lub cancelled:", int(other_mask.sum()))
    print("Paid klienta 2:", int(check_mask.sum()))
    preview = orders.copy()
    preview.loc[:, "status"] = preview["status"].str.strip().str.lower()
    print("Podglad:", preview.loc[0, "status"])
    print("Raw nadal:", repr(orders.loc[0, "status"]))
    print("Pusty amount:", int((orders["amount"].str.strip() == "").sum()))
    print("Literalny NaN:", int((orders["amount"] == "NaN").sum()))
```

Wykonaj `python main.py`. Nowe wyniki na koncu wydruku to:

```text
Pending lub cancelled: 2
Paid klienta 2: 5
Podglad: paid
Raw nadal: ' PAID '
Pusty amount: 0
Literalny NaN: 1
```

Dwanascie rekordow ze statusem tekstowym `paid` to jeszcze nie liczba
poprawnych platnosci. Sa wsrod nich bledne kwoty, powtorzone identyfikatory,
nieznany klient i data bez strefy. Sprawdzenie statusu odpowiada tylko
na jedno pytanie: jaki napis znajduje sie w tej kolumnie po normalizacji.

## 8. Kontrola formatu dostawy

Prosty odczyt pozwolil poznac tabele, ale nie sprawdza jeszcze calego formatu
dostawy. Pandas moze uzupelnic zbyt krotki rekord brakujacym polem.
Dodamy wiec kontrole dokladnego naglowka i liczby pol przed utworzeniem tabeli.
Blad formatu ma zatrzymac odczyt, a nie spowodowac ciche pominiecie rekordu.

Kontrola przebiega w trzech krokach:

1. Odczytujemy tekst pliku i odrzucamy znak NUL, ktory nie nalezy do tego formatu.
2. Parserem `csv.reader` sprawdzamy skladnie CSV, naglowek i szerokosc rekordow.
3. Z tego samego tekstu tworzymy DataFrame i ponownie sprawdzamy kolumny.

`StringIO` z modulu `io` udostepnia tekst jako obiekt podobny do otwartego
pliku. Dzieki temu oba parsery dostaja te sama zawartosc, nawet gdyby plik
na dysku zmienil sie pozniej. Parser `csv` kontroluje strukture rekordow,
a Pandas tworzy tabele, na ktorej bedziemy pracowac.

Nazwy dozwolonych kolumn umiescimy we wspolnym module `schemas.py`.
Porownanie list sprawdzi zarowno nazwy, jak i ich kolejnosc.
Utworz `commerce_pipeline/schemas.py` z cala ponizsza zawartoscia:

```python
ORDER_COLUMNS = ["order_id", "customer_id", "status", "amount", "ordered_at"]
CUSTOMER_COLUMNS = ["customer_id", "customer_name", "country"]
```

Pomocnicza funkcja `_read` obsluzy oba schematy.
Podkreslenie na poczatku nazwy sygnalizuje funkcje przeznaczona do uzycia
wewnatrz modulu. Parametr `columns: list[str]` przyjmuje liste nazw kolumn.
Funkcje `read_orders` i `read_customers` zachowaja dotychczasowe nazwy i wynik.

Zastap cala zawartosc `commerce_pipeline/ingestion.py` ponizszym modulem.
To docelowy kod odczytu; `inspection.py` i `main.py` pozostaja bez zmian.

```python
import csv
from io import StringIO
from pathlib import Path

import pandas as pd

from .schemas import CUSTOMER_COLUMNS, ORDER_COLUMNS


def _read(path: Path, columns: list[str]) -> pd.DataFrame:
    with Path(path).open(encoding="utf-8-sig", newline="") as handle:
        text = handle.read()
    if "\x00" in text:
        raise ValueError(f"malformed CSV: NUL character: {path}")
    try:
        records = list(csv.reader(StringIO(text, newline=""), delimiter=";", strict=True))
    except csv.Error as exc:
        raise ValueError(f"malformed CSV: {path}: {exc}") from exc
    if not records or records[0] != columns:
        raise ValueError(f"CSV schema must be exactly {columns}: {path}")
    if any(row and len(row) != len(columns) for row in records[1:]):
        raise ValueError(f"malformed CSV field count: {path}")
    try:
        frame = pd.read_csv(StringIO(text), sep=";", dtype="string", keep_default_na=False)
    except (pd.errors.ParserError, pd.errors.EmptyDataError) as exc:
        raise ValueError(f"malformed CSV: {path}") from exc
    if list(frame.columns) != columns:
        raise ValueError(f"CSV schema must be exactly {columns}")
    return frame


def read_orders(path: Path) -> pd.DataFrame:
    frame = _read(path, ORDER_COLUMNS)
    frame["record_number"] = pd.Series(range(1, len(frame) + 1), dtype="int64")
    return frame


def read_customers(path: Path) -> pd.DataFrame:
    return _read(path, CUSTOMER_COLUMNS)
```

### Jak dzialaja kontrole

Kropka w `from .schemas import ...` wskazuje modul w tym samym pakiecie.
Nie jest sciezka wzgledem katalogu roboczego. Program nadal uruchamiamy
przez `python main.py`, a nie przez bezposrednie wykonanie `ingestion.py`.

`with` zamyka otwarty plik takze po bledzie.
`Path(path)` zapewnia obiekt sciezki, a `handle.read()` pobiera caly tekst.
`utf-8-sig` obsluguje UTF-8 z opcjonalnym znacznikiem BOM na poczatku pliku.
`newline=""` pozostawia obsluge nowych linii parserowi CSV.
`"\x00"` to zapis znaku NUL. Sprawdzamy go jawnie, aby odczyt tabeli
nie zmienil po cichu zawartosci pola.

`list(csv.reader(...))` zbiera rekordy w liste.
Argument `strict=True` wlacza scisle parsowanie CSV, ale nie sprawdza
wymagan naszego sklepu: liczbe pol i nazwy kolumn kontrolujemy osobno.
To rozwiazanie przechowuje maly plik w pamieci;
dla duzych dostaw potrzebny bylby odczyt strumieniowy.

`not records` wykrywa plik bez rekordow, a `records[0] != columns`
wykrywa niezgodny naglowek. `or` laczy tu pojedyncze warunki logiczne.
Dzieki krotkiemu obliczaniu `or` nie probujemy pobrac naglowka pustej listy.
Naglowek z dodatkowa kolumna lub zamieniona kolejnoscia tez jest bledem.

`records[1:]` to rekordy po naglowku.
`any(...)` zwraca True, gdy co najmniej jeden warunek jest prawdziwy.
Wyrazenie `row and len(row) != len(columns)` sprawdza liczbe pol
w niepustym rekordzie. Calkiem puste fizyczne linie sa pomijane;
rekord z polami oddzielonymi srednikami podlega kontroli, nawet gdy pola sa puste.
Zbyt mala i zbyt duza liczba pol powoduja `ValueError`.

`try/except` obsluguje konkretne rodzaje bledow.
`csv.Error` oznacza blad skladni wykryty przez parser CSV.
`pd.errors.ParserError` i `pd.errors.EmptyDataError` to bledy odczytu Pandas.
Zapis `except (typ1, typ2)` obsluguje oba wskazane typy.
`raise ValueError(...) from exc` nadaje bledowi danych wspolny typ
i zachowuje pierwotna przyczyne. F-string wstawia sciezke do komunikatu.
Inne bledy, np. brak pliku, dochodza do wywolujacego bez tej zamiany.

Poprawny naglowek bez rekordow daje pusta tabele z kolumnami;
plik bez naglowka zglasza blad. To rozne przypadki.
Funkcje inspekcji z tej lekcji wybieraja konkretne pozycje, wiec uruchamiamy
je na dolaczonym zestawie. Puste wejscie sprawdzamy osobno przez funkcje odczytu,
jak w zadaniu praktycznym.

Ponownie wykonaj `python main.py`. Wyniki maja pozostac takie same.
Nowe kontrole zmieniaja reakcje na wadliwy format, nie zawartosc poprawnej tabeli.

## 9. Diagnostyka uruchomienia

Gdy pojawi sie `ModuleNotFoundError: pandas`, sprawdz interpreter
i `python -m pip show pandas` w tym samym terminalu.
Gdy brakuje pakietu `commerce_pipeline`, sprawdz polozenie `__init__.py`
oraz katalog roboczy. Nazwy wlasnych plikow `pandas.py` i `csv.py`
kolidowalyby z importowanymi modulami.

`FileNotFoundError` wskazuje problem ze sciezka.
Ponizsze kompletne polecenie wypisze katalog roboczy; wykonaj je w terminalu:

```powershell
python -c "from pathlib import Path; print(Path.cwd())"
```

Powinien to byc katalog z `main.py` i podkatalogiem `data/raw`.
`KeyError` moze oznaczac nieistniejaca kolumne albo etykiete indeksu.
Nazwy kolumn i etykiety sprawdzisz takim poleceniem:

```powershell
python -c "from pathlib import Path; from commerce_pipeline.ingestion import read_orders; orders = read_orders(Path('data/raw/orders.csv')); print(list(orders.columns)); print(orders.index.tolist())"
```

Blad niejednoznacznej wartosci logicznej Series czesto wskazuje `and/or`
zamiast `&/|` albo brak nawiasow wokol porownan.
Bledu formatu nie obchodzimy ustawieniem `on_bad_lines="skip"`:
usuneloby ono rekordy z dostawy bez ich rozliczenia.

## 10. Gotowy etap

Projekt odczytuje i kontroluje format CSV, pokazuje zawartosc tabel
oraz wybiera rekordy za pomoca masek.
`main.py` pozostaje punktem wejscia, katalog wyjsciowy jest pusty,
a dane surowe sa niezmienione.
W lekcji 03 wykorzystamy te same funkcje odczytu do transformacji danych.

Wykonaj [zadanie praktyczne](../zadania/02_pandas_podstawy.md).
Odpowiedzia bedzie kod oraz wyniki uruchomienia i prob kontrolnych.

## Dokumentacja zrodlowa

- [Pandas: read_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
- [Pandas: podstawowe struktury danych](https://pandas.pydata.org/docs/user_guide/dsintro.html)
- [Pandas: indeksowanie i maski](https://pandas.pydata.org/docs/user_guide/indexing.html)
- [Python 3.12: moduly i pakiety](https://docs.python.org/3.12/tutorial/modules.html)
- [Python 3.12: csv](https://docs.python.org/3.12/library/csv.html)
- [Python 3.12: srodowiska wirtualne](https://docs.python.org/3.12/library/venv.html)

