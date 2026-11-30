# Uzupelnienie projektu CSV: kontrola Pydantic

[Zadanie projektowe](zadanie_pydantic_w_projekcie_csv.md)

Ten warsztat zachowuje kod kontroli Pydantic potrzebny do kontynuacji projektu w dalszych lekcjach. Samodzielna lekcja typow i walidacji jest [osobnym materialem](../../teoria/05_typowanie_i_pydantic.md).

## Punkt wyjscia i cel

Wymagany jest projekt CSV z koncowej czesci Pandas, rozbudowany o [warstwe dat](daty_w_projekcie_csv.md), [eksport Parquet](parquet_w_projekcie_csv.md) oraz [raport Polars](polars_w_projekcie_csv.md). Lekcje 02-04 sa samodzielnymi materialami; potrzebny kod projektu zawieraja wskazane uzupelnienia.
Potrzebne sa funkcje ingestii, normalizacji, laczenia, dat i zapisu z tych materialow.
Raport Polars z uzupelnienia projektu CSV pozostaje alternatywnym odczytem kanonicznego Parquet.
Nadal czyta plik zapisany przez ten sam pipeline.

Uzywamy Pythona 3.12 lub nowszego oraz tego samego srodowiska.
Katalog roboczy zawiera `main.py` i pakiet `commerce_pipeline/`.
Nowy modul tej lekcji to `commerce_pipeline/models.py`.
Dane sa fikcyjnymi zamowieniami sklepu zapisanymi w CSV.

W terminalu, w katalogu zawierajacym main.py, uruchom:

```powershell
python main.py
python -X utf8 compare_reports.py
```

Dla calego zestawu przykladowych danych oczekujemy 15 raw, 7 clean i 8 rejected
oraz komunikatu `Raporty zgodne` z drugiego polecenia.
Raport zawiera DE 3/29000, PL 1/12050 i UNKNOWN 1/0.
Nie poprawiaj surowych CSV, aby uzyskac zgodnosc liczb.

Dzis dodajemy zabezpieczenie pomiedzy oczyszczeniem danych a zapisem.
Chcemy wykryc sytuacje, w ktorej blad w kodzie popsul juz oczyszczony rekord.
To inne zadanie niz zamiana tekstu `"120,50"` na 12050 groszy.
Ta zamiana pozostaje odpowiedzialnoscia funkcji z lekcji 01.
Wszystkie kwoty sa w PLN, a amount_cents oznacza liczbe groszy.

Pandas przechowuje nasze dane w DataFrame, czyli tabeli z nazwanymi kolumnami.
Pydantic to biblioteka do sprawdzania wartosci wedlug zadanych typow i regul.
Zdefiniujemy model: klase opisujaca jeden rekord zamowienia.
Nastepnie sprawdzimy nim kolejne wiersze tabeli, zanim program zapisze wyniki.

## 1. Co oznacza adnotacja typu?

Uruchom `python` w terminalu projektu. W otwartej konsoli wykonaj:

```python
def show_amount(amount_cents: int) -> str:
    return f"{amount_cents} groszy"


print(show_amount(12050))
print(show_amount("blad"))
```

Adnotacja `: int` opisuje oczekiwany argument.
`-> str` opisuje wynik funkcji.
Python nie dodaje na tej podstawie automatycznej kontroli argumentu.
Drugi wydruk to `blad groszy`, mimo ze argument nie byl liczba.
Edytor kodu lub analizator statyczny moze ostrzec przed takim wywolaniem.
Analiza statyczna polega na sprawdzaniu kodu bez wykonywania jego instrukcji.

Adnotacje pomagaja czytac kod i wykrywac pomylki przed uruchomieniem.
Walidacja runtime to osobne instrukcje wykonywane podczas pracy programu.
Nie traktujemy zadnej adnotacji jako dowodu poprawnosci danych.

## 2. TypedDict opisuje ksztalt slownika

`TypedDict` z modulu `typing` opisuje wymagane klucze i typy ich wartosci.
Jego instancja pozostaje zwyklym slownikiem Python.
W `commerce_pipeline/models.py` bedzie klasa `RawOrder` opisujaca piec pol CSV.
`record_number` nie jest polem CSV: dodala go ingestia.
To numer sparsowanego rekordu od 1, nie fizyczny numer linii pliku.

Wszystkie piec pol CSV ma wartosci tekstowe, takze `amount` i identyfikatory.
Na tym poziomie zapis `"NaN"` jest po prostu tekstem, nie liczba brakujaca.
RawOrder nie obiecuje, ze tekst kwoty jest poprawny lub ze klient istnieje.

Osobny, uruchamialny przyklad w konsoli:

```python
from typing import NotRequired, TypedDict


class ContactExample(TypedDict):
    customer_id: str
    email: NotRequired[str]


contact: ContactExample = {"customer_id": "1"}
print("email" in contact)
contact["email"] = "anna@example.test"
print(contact["email"])
```

`class` definiuje nazwany opis typu.
`NotRequired[str]` oznacza, ze klucz moze nie wystapic.
Nie oznacza to automatycznie, ze wartoscia moze byc `None`.
Wynik to `False`, a potem adres z przykladu.
Ten kontakt to przyklad konsolowy; schematy plikow projektu pozostaja bez zmian.

Brak wymaganego klucza TypedDict nie uruchomi sam z siebie wyjatku walidacji.
Blad moze pojawic sie dopiero przy dostepie `row["brakujacy_klucz"]`.
Nie uzywamy TypedDict do kwalifikowania poprawnych rekordow.

## 3. Dataclass przechowuje obiekt, ale sama nie waliduje typow

W odrebnym przykladzie konsoli:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class LabelExample:
    name: str


label = LabelExample(name="raport")
print(label.name)
wrong = LabelExample(name=123)
print(wrong.name)
```

Dekorator, czyli zapis `@...` przed klasa lub funkcja, modyfikuje jej definicje.
`dataclass` generuje m.in. inicjalizacje pol.
`frozen=True` blokuje zwykle przypisanie nowej wartosci do pola po utworzeniu.
Nie dodaje jednak sprawdzania typu `name`: drugi wydruk to `123`.
Niezmiennosc nie jest tym samym co poprawnosc.

Dataclass przydaje sie np. do przechowywania konfiguracji programu.
Adnotacja `start: date | None = None`, uzywana w filtrze okresu projektu CSV,
oznacza date albo None; znak `|` laczy dopuszczalne typy,
a `= None` ustawia wartosc domyslna. Brak daty oznacza brak granicy filtra.
Wymagana sciezka do pliku to inna sytuacja: jej brak powinien byc bledem,
a nie wyborem przypadkowego pliku. Kolejnosc dat i poprawnosc sciezek
musza sprawdzic osobne instrukcje; frozen dataclass jedynie przechowuje ustawienia.

## 4. BaseModel sprawdza wartosci w runtime

Zakoncz konsole przez `exit()`. W terminalu, w aktywnym srodowisku projektu,
zainstaluj nowa zaleznosc:

```powershell
python -m pip install "pydantic>=2,<3"
python -c "import pydantic; print(pydantic.__version__)"
```

Pydantic 2 udostepnia `BaseModel`: klase bazowa modeli walidacyjnych.
Dziedziczenie `class OrderInput(BaseModel)` dodaje mechanizm sprawdzania pol.
Pole modelu opisujemy nazwa i typem, np. `amount_cents: int`.
Pydantic odczytuje te deklaracje podczas tworzenia i walidacji modelu.
`python -m pip` nadal korzysta z tego samego interpretera co program.

Przed docelowym modelem poznajmy jego elementy:
- `ConfigDict(strict=True, extra="forbid")` ustala polityke modelu;
- `strict=True` ogranicza niejawna konwersje wartosci do oczekiwanych typow;
- `extra="forbid"` odrzuca klucze spoza zdefiniowanych pol;
- `Literal["paid", "pending", "cancelled"]` wymienia zamkniety zbior statusow;
- `Field(ge=0, le=10**12)` ogranicza wartosc do przedzialu domknietego;
- `field_validator` dolacza wlasna kontrole konkretnego pola;
- `@classmethod` przekazuje klase jako pierwszy argument metody `cls`.

`ge` to "wieksze lub rowne", a `le` to "mniejsze lub rowne".
Samo `Literal` tez jest adnotacja; egzekwuje je tutaj silnik Pydantic.
Nie stosujemy listy zabronionych statusow, bo nowy status ominalby taka liste.
Nowe `refunded` i `chargeback`, pusty tekst oraz None maja nie przejsc.
Wymagania trzeba zmienic swiadomie, zanim nowy status bedzie dopuszczony.

W modelu kontrolujemy rekord PO recznej normalizacji i parsowaniu dat.
W szczegolnosci nie oczekujemy, ze strict model zamieni tekst kwoty w grosze.
`"12050"`, `12050.0` oraz `True` nie sa tu poprawnym strict int.
W Pythonie bool jest spokrewniony z int, ale strict Pydantic int odrzuca bool.

## 5. Zakres kontroli i kolejnosc

Przeplyw danych z poprzednich lekcji pozostaje taki sam:
1. Czytanie CSV jako tekst i kontrola dokladnego schematu.
2. Normalizacja ID, statusu, kwoty i odrzucenie duplikatow.
3. Walidacja wymiaru klientow oraz left join many_to_one.
4. Parsowanie dat ze strefa i przeliczenie do UTC.
5. Pydantic jako kontrola kontraktu juz oczyszczonego rekordu.
6. Raport, kontrole zbioru, ewentualny filtr okresu i zapis.

Model rekordu sprawdza piec pol:
`order_id`, `customer_id`, `status`, `amount_cents`, `ordered_at_utc`.
`order_id` i `customer_id` sa dodatnimi identyfikatorami z cyfr ASCII, wciaz str.
Zera wiodace pozostaja czescia ID.
`status` ma juz byc malymi literami, bez otaczajacych spacji.
`amount_cents` to int z zakresu od zera do 10**12 wlacznie.
`ordered_at_utc` to swiadomy datetime w UTC, nie surowy napis ani data naiwna.

Pozostale cztery pola eksportu to:
- `record_number`: numer sluzacy do rozliczania rekordow;
- `ordered_at`: zachowany oryginalny tekst daty;
- `customer_name`: nazwa z wymiaru klientow;
- `country`: znormalizowany kraj lub UNKNOWN.

Model sprawdza jeden rekord. Unikalnosc wszystkich ID, istnienie klienta
i zgodnosc raportu sprawdzaja pozostale etapy oraz modul quality.
Dziewieciokolumnowego wiersza nie przekazujemy w calosci do pieciopolowego modelu.
Wybieramy piec pol modelu; `extra="forbid"` dotyczy slownika przekazanego modelowi.
Osobno quality sprawdza liste dozwolonych kolumn calej tabeli.

Wewnetrzne `_raw_record` moze nadal przechowywac obraz surowych pieciu pol.
Pomaga tworzyc wierne odrzuty po joinie i po parsowaniu dat.
Nie jest dziesiata kolumna kontraktu clean ani polem OrderInput.
Eksport z uzupelnienia projektu CSV wybiera dziewiec jawnych kolumn.

## 6. Literal i Field: maly model do zrozumienia deklaracji

Otworz nowa konsole poleceniem `python` w katalogu projektu.
Ponizszy fragment to samodzielne cwiczenie konsolowe.
`Field` deklaruje ograniczenia bez pisania osobnego validatora.
W tej malej klasie nie stosujemy wartosci domyslnych: oba pola sa wymagane.

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, ValidationError


class PaymentExample(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    status: Literal["paid", "pending", "cancelled"]
    amount_cents: int = Field(ge=0, le=10**12)


example = PaymentExample.model_validate({"status": "paid", "amount_cents": 0})
print(example.model_dump())
try:
    PaymentExample.model_validate({"status": "refunded", "amount_cents": -1})
except ValidationError as exc:
    print([(error["loc"], error["type"]) for error in exc.errors()])
```

`model_validate` tworzy sprawdzona instancje albo zglasza ValidationError.
`model_dump()` zwraca zwykly slownik; domyslnie zachowuje obiekty Python.
`try/except` pozwala obejrzec oczekiwany blad cwiczenia bez zatrzymania konsoli.
`errors()` daje liste informacji o bledach; `loc` wskazuje pole, `type` rodzaj bledu.
Pierwszy wydruk zawiera paid i zero; drugi bledy statusu oraz ujemnej kwoty.
Lista skladana zbiera z kazdego bledu tylko lokalizacje i rodzaj.

Docelowy model nizej stosuje rownowazne reguly statusu i zakresu przez validatory.
Dzieki temu korzysta ze wspolnych `STATUSES` i `MAX_CENTS` z modulu schemas.
Literal i Field sa alternatywnym zapisem wybranych regul, nie dodatkowa normalizacja.

## 7. Wlasna regula: jeden field_validator

Gdy regule latwiej zapisac jako warunek, dodajemy wlasny walidator pola.
To funkcja, ktora zwraca zaakceptowana wartosc albo zglasza ValueError.
Pydantic zamienia ten ValueError w ValidationError z nazwa sprawdzanego pola.

`@field_validator("amount_cents")` wskazuje pole obslugiwane przez metode.
`@classmethod` pozwala wywolac metode dla klasy, bez tworzenia jej instancji;
jej pierwszy parametr `cls` oznacza klase modelu. Pydantic wywola metode sam.
Dekoratory sa nakladane od dolu: najpierw classmethod, potem field_validator.
Domyslnie wlasny walidator dziala po sprawdzeniu typu, wiec dostanie juz int.

W konsoli Python wykonaj caly samodzielny przyklad:

```python
from pydantic import BaseModel, ConfigDict, ValidationError, field_validator


class AmountExample(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    amount_cents: int
    @field_validator("amount_cents")
    @classmethod
    def nonnegative(cls, value: int) -> int:
        if value < 0:
            raise ValueError("amount_cents must be nonnegative")
        return value


print(AmountExample.model_validate({"amount_cents": 0}).model_dump())
for value in (-1, "0"):
    try:
        AmountExample.model_validate({"amount_cents": value})
    except ValidationError as exc:
        print([(error["loc"], error["type"]) for error in exc.errors()])
```

Wynik to kolejno `{'amount_cents': 0}`,
`[(('amount_cents',), 'value_error')]` i
`[(('amount_cents',), 'int_type')]`.
Ujemny int dochodzi do naszego warunku i powoduje ValueError.
Tekst "0" odpada juz podczas kontroli typu, przed wywolaniem nonnegative.
`return value` jest konieczne: jego brak zastapilby zaakceptowana wartosc None.
Teraz rozszerzymy te sama zasade na piec pol zamowienia.

## 8. Kompletny models.py zgodny z projektem

Utworz `commerce_pipeline/models.py` z ponizsza zawartoscia.
`datetime` reprezentuje date z czasem, a `timedelta(0)` zerowy offset UTC.
Import `.schemas` oznacza sasiedni modul w tym samym pakiecie.
`MAX_CENTS` i `STATUSES` pochodza z lekcji 01: limit kwoty i dozwolone statusy.
`normalize_identifier` jest dotychczasowym walidatorem ID z transformations.

```python
from datetime import datetime, timedelta
from typing import TypedDict

import pandas as pd
from pydantic import BaseModel, ConfigDict, field_validator

from .schemas import MAX_CENTS, STATUSES
from .transformations import normalize_identifier


class RawOrder(TypedDict):
    """Static description only: constructing a dict runs no validation."""

    order_id: str
    customer_id: str
    status: str
    amount: str
    ordered_at: str


class OrderInput(BaseModel):
    """Runtime boundary AFTER CSV normalization, enrichment and date parsing."""

    model_config = ConfigDict(strict=True, extra="forbid", frozen=True)
    order_id: str
    customer_id: str
    status: str
    amount_cents: int
    ordered_at_utc: datetime

    @field_validator("order_id", "customer_id")
    @classmethod
    def identifier(cls, value: str) -> str:
        if normalize_identifier(value, "identifier") != value:
            raise ValueError("identifier must already be normalized")
        return value

    @field_validator("status")
    @classmethod
    def allowed_status(cls, value: str) -> str:
        if value not in STATUSES:
            raise ValueError("status not in allowlist")
        return value

    @field_validator("amount_cents")
    @classmethod
    def cents_range(cls, value: int) -> int:
        if not 0 <= value <= MAX_CENTS:
            raise ValueError("amount_cents outside allowed range")
        return value

    @field_validator("ordered_at_utc")
    @classmethod
    def utc_datetime(cls, value: datetime) -> datetime:
        if value.tzinfo is None or value.utcoffset() != timedelta(0):
            raise ValueError("ordered_at_utc must be aware UTC")
        return value


def validate_order_record(raw: dict) -> dict:
    return OrderInput.model_validate(raw).model_dump()


def validate_clean_orders(clean) -> pd.DataFrame:
    columns = list(OrderInput.model_fields)
    if not set(columns).issubset(clean.columns):
        raise ValueError("clean orders missing canonical fields")
    for row in clean[columns].to_dict("records"):
        validate_order_record(row)
    return clean.copy(deep=True)
```

Ciag w potrojnych cudzyslowach to docstring, opis klasy dostepny takze w narzedziach.
`RawOrder` obejmuje tylko piec pol CSV, bez metadanej record_number.
Wszystkie pola modelu sa wymagane, bo nie maja wartosci domyslnych.
`frozen=True` chroni pola gotowej instancji przed zwyklym przypisaniem.

Dekoratory czytamy od gory, lecz sa nakladane od dolu:
`@classmethod` przygotowuje metode klasowa, a `@field_validator` rejestruje kontrole.
`cls` to klasa modelu; Pydantic wywoluje walidatory podczas sprawdzania rekordu.
Bez `mode=` validator dziala po podstawowym sprawdzeniu typu pola.
Dlatego np. cents_range dostaje juz int, nie dowolny tekst z CSV.
Validator musi zwrocic zaakceptowana wartosc; brak return zastapilby ja None.

Identifier wywoluje znana funkcje, ale porownuje wynik z oryginalem.
`" 1001 "` zostanie uznane za naruszenie kontraktu, nie po cichu naprawione.
Dodatnie cyfry ASCII i zachowanie zer wiodacych dzialaja jak w lekcji 01.
Status jest sprawdzany przez przynaleznosc do allowlisty, bez lower ani strip.
Zakres groszy ma oba konce domkniete, wiec zero jest poprawne.

Validator czasu wymaga tzinfo i zerowego offsetu.
Akceptuje swiadomy datetime o offsetcie zero, nie wymaga nazwy obiektu strefy "UTC".
Nie przelicza tutaj +02:00 do UTC: zrobila to juz funkcja dat z uzupelnienia projektu CSV.
Naiwna data i offset rozny od zera zostana odrzucone.
`ValueError` z validatora jest przez Pydantic wlaczany do ValidationError.

`model_fields` udostepnia nazwy pieciu pol modelu.
`issubset` sprawdza obecnosc kazdego z nich nawet w pustej tabeli.
Brak kolumny daje ValueError, a nie sukces petli bez wierszy.
`to_dict("records")` daje pojedyncze slowniki do sprawdzenia.
`copy(deep=True)` zwraca odrebna ramke; nie mutujemy danych wywolujacego.
Jesli tabela zawiera _raw_record ze slownikami, deep=True nie kopiuje ich zawartosci;
nasza funkcja jedynie je zachowuje i nie modyfikuje ich.
Funkcja nie podmienia danych wynikami model_dump i nie tworzy listy odrzutow.

## 9. Jeden rekord: sukces i kontrolowany blad

Po zapisaniu models.py zakoncz poprzednia konsole przez `exit()`.
Uruchom nowa konsole `python` w katalogu projektu.
Sprawdz model, zanim zmienisz quality i pipeline. Wykonaj caly fragment:

```python
from datetime import datetime, timezone

from pydantic import ValidationError

from commerce_pipeline.models import validate_order_record

good = {
    "order_id": "1001",
    "customer_id": "1",
    "status": "paid",
    "amount_cents": 12050,
    "ordered_at_utc": datetime(2024, 8, 1, 8, tzinfo=timezone.utc),
}
print(validate_order_record(good))
bad = dict(good, status="refunded", amount_cents="12050")
try:
    validate_order_record(bad)
except ValidationError as exc:
    print([(error["loc"], error["type"]) for error in exc.errors()])
```

`timezone.utc` to gotowa strefa UTC z biblioteki standardowej.
`dict(good, ...)` tworzy nowy slownik z podmienionymi wartosciami.
Poprawny wynik zawiera int 12050 i datetime, nie date zamieniona na napis.
Drugi wydruk to `[(('status',), 'value_error'), (('amount_cents',), 'int_type')]`.
Status refunded nie nalezy do dozwolonych, a tekst kwoty nie jest int.
Slownik good pozostaje bez zmian.

Dla kazdej kolejnej proby tworz nowy slownik przez `dict(good, nazwa_pola=wartosc)`.
Powtorz wywolanie i obsluge ValidationError z przykladu osobno dla:
- ID ze spacjami, ID zero, puste ID oraz poprawne ID "0001";
- status pusty, None, nowy status chargeback i status PAID;
- kwota -1, 0, 10**12 oraz 10**12 + 1;
- kwota True, 12050.0, None i tekst "12050";
- usuniety klucz status i dodatkowy klucz debug;
- datetime bez strefy oraz datetime z offsetem +02:00.

Przy probie brakujacego pola utworz `bad = dict(good)` i wykonaj
`del bad["status"]`, a dopiero potem wywolaj validate_order_record.
Dodatkowy klucz dodasz przez `bad = dict(good, debug=True)`.
Do skonstruowania offsetu zaimportuj `from datetime import timedelta`:
`timezone(timedelta(hours=2))` daje strefe +02:00.
Przekaz ja jako tzinfo do datetime z przykladu.

Z wymienionych prob kwoty przechodza tylko 0 i 10**12; przechodzi tez ID "0001".
Brak pola zglasza blad typu `missing`, a dodatkowy klucz `extra_forbidden`.
Nieznane i puste statusy nie dostaja wartosci domyslnej.
Przy bledach czytaj najpierw loc, potem type i komunikat, nie tylko koniec tracebacku.

## 10. Aktualizacja quality.py w projekcie CSV

Po sprawdzeniu modelu zastap CALY plik `commerce_pipeline/quality.py` ponizsza wersja.
Pydantic przejmuje kontrole pieciu pol zamowienia.
Quality zachowuje kontrole calej tabeli: dozwolone kolumny, zgodnosc dat,
unikalnosc ID, rozliczenie rekordow, strukture odrzutow oraz zgodnosc raportu.

```python
from numbers import Integral

import pandas as pd

from .dates import parse_utc
from .models import validate_clean_orders
from .schemas import CLEAN_COLUMNS, INT64_MAX, ORDER_COLUMNS, REJECT_COLUMNS, REPORT_COLUMNS
from .transformations import build_country_report, required_text


def _ordinals(frame, label) -> set[int]:
    if "record_number" not in frame:
        raise ValueError(f"{label}: missing record_number")
    values = frame["record_number"].tolist()
    if any(isinstance(value, bool) or not isinstance(value, Integral) or value <= 0 for value in values):
        raise ValueError(f"{label}: invalid record_number")
    if len(set(values)) != len(values):
        raise ValueError(f"{label}: duplicate record_number")
    return set(values)


def validate_selected_outputs(selected, report) -> None:
    if not set(CLEAN_COLUMNS).issubset(selected.columns):
        raise ValueError("clean: missing canonical columns")
    allowed = set(CLEAN_COLUMNS) | {"_raw_record"}
    if not set(selected.columns).issubset(allowed):
        raise ValueError("clean: unexpected columns")
    _ordinals(selected, "clean")
    validate_clean_orders(selected)
    if selected["order_id"].duplicated().any():
        raise ValueError("clean: duplicate order_id")
    dtype = selected["ordered_at_utc"].dtype
    if not isinstance(dtype, pd.DatetimeTZDtype) or str(dtype.tz) != "UTC":
        raise ValueError("clean: ordered_at_utc must be pandas UTC datetime")
    for row in selected.to_dict("records"):
        required_text(row["customer_name"], "customer_name")
        country = required_text(row["country"], "country")
        if country != row["country"] or country.upper() != country:
            raise ValueError("clean: country must be normalized")
        if parse_utc(row["ordered_at"]) != row["ordered_at_utc"]:
            raise ValueError("clean: original date and UTC disagree")
    if list(report.columns) != REPORT_COLUMNS:
        raise ValueError("report: invalid columns")
    if report["country"].isna().any() or report["country"].duplicated().any():
        raise ValueError("report: invalid countries")
    for name in REPORT_COLUMNS[1:]:
        if any(isinstance(v, bool) or not isinstance(v, Integral) or not 0 <= v <= INT64_MAX
               for v in report[name].tolist()):
            raise ValueError(f"report: invalid {name}")
    expected = build_country_report(selected)
    if report.to_dict("records") != expected.to_dict("records"):
        raise ValueError("report: paid counts, sums, countries or ordering disagree")


def validate_outputs(raw, enriched, rejected, report) -> None:
    if list(rejected.columns) != REJECT_COLUMNS or rejected.isna().any().any():
        raise ValueError("rejected: invalid schema or null")
    for row in rejected.to_dict("records"):
        if any(not isinstance(row[column], str) for column in ORDER_COLUMNS):
            raise ValueError("rejected: source fields must be text")
    raw_numbers = _ordinals(raw, "raw")
    clean_numbers = _ordinals(enriched, "clean")
    rejected_numbers = _ordinals(rejected, "rejected")
    if raw_numbers != set(range(1, len(raw) + 1)):
        raise ValueError("raw: record_number must be parsed data ordinal")
    if clean_numbers & rejected_numbers:
        raise ValueError("clean and rejected ordinals overlap")
    if clean_numbers | rejected_numbers != raw_numbers:
        raise ValueError("row reconciliation failed")
    if "rejection_reason" not in rejected:
        raise ValueError("rejected: missing reason")
    for reason in rejected["rejection_reason"]:
        required_text(reason, "rejection_reason")
    validate_selected_outputs(enriched, report)
```

`validate_outputs` rozlicza wszystkie rekordy raw pomiedzy clean i rejected.
`validate_selected_outputs` sprawdza tabele przeznaczone do eksportu,
takze gdy pozniej wybierzemy z clean tylko okreslony okres.

Pierwsze issubset wymaga wszystkich kolumn clean.
Drugie dopuszcza tylko te kolumny oraz prywatny _raw_record;
przypadkowa kolumna debug powoduje blad, zamiast zostac pominieta.
To osobna kontrola od extra="forbid" w pieciopolowym modelu.
Eksporter z uzupelnienia projektu CSV wybiera dziewiec publicznych kolumn i pomija _raw_record.

Model potwierdza, ze ordered_at_utc jest czasem z offsetem zero.
Warunek z `parse_utc(row["ordered_at"])` dodatkowo sprawdza,
czy ten czas odpowiada oryginalnemu tekstowi daty.
Dwie rozne daty moga miec poprawne typy, dlatego potrzebujemy obu kontroli.

Lista REJECT_COLUMNS okresla pelna kolejnosc pol odrzutow.
Sprawdzamy tez braki wartosci i tekstowy typ oryginalnych pol CSV:
np. bledna kwota ma pozostac oryginalnym tekstem, a nie naprawiona liczba.
Puste napisy pochodzace z CSV sa tekstem; nie sa tym samym co None lub NaN.
Kontrola przyczyny odrzucenia wymaga natomiast niepustego tekstu.
Eksporter z uzupelnienia projektu CSV rowniez sprawdza REJECT_COLUMNS; quality dodaje kontrole zawartosci.

Wywolanie modelu bezposrednio po datach sprawdza wynik etapu parsowania.
Wywolanie w quality chroni rowniez kod, ktory przekazuje tabele prosto do eksportera.
Zakoncz konsole przez `exit()` i uruchom w terminalu:

```powershell
python -c "import commerce_pipeline.quality"
```

Poprawny import nie wypisuje wyniku, nie odczytuje CSV i nie tworzy eksportow.

## 11. Wpiecie kontroli do pipeline.py i main.py

Zastap etapowy plik `commerce_pipeline/pipeline.py` z uzupelnienia projektu CSV ponizszym kodem.
Pozostawiamy funkcje `prepare_orders` i `run_lesson`.
Nowy krok to `validate_clean_orders` po datach, przed raportem i zapisem.
Wybor `dated[CLEAN_COLUMNS]` usuwa prywatne metadane i zachowuje dziewiec pol clean.
Sciezki do plikow pozostaja takie jak w 04; parametry terminala dodamy w 07.

```python
from pathlib import Path

import pandas as pd

from commerce_pipeline.dates import add_utc_dates
from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.models import validate_clean_orders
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
    clean = validate_clean_orders(dated[CLEAN_COLUMNS])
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

`pd.concat` laczy tabele odrzutow pionowo, z nowym indeksem.
Sortowanie przywraca kolejnosc wedlug numeru rekordu, nie wedlug przyczyny.
`prepare_orders` zwraca cztery wyniki; `run_lesson` rozpakowuje je do czterech nazw.
Zapis otrzymuje sprawdzona tabele clean, po laczeniu z klientami i parsowaniu dat.
Cienki plik `main.py` w katalogu projektu ma pozostac taki:

```python
from commerce_pipeline.pipeline import run_lesson


def main():
    run_lesson()


if __name__ == "__main__":
    main()
```

W terminalu projektu wykonaj:

```powershell
python main.py
python -X utf8 compare_reports.py
```

Pierwsze polecenie wypisze `raw=15 clean=7 rejected=8`, raport
oraz `zapisano trzy pliki w data/out`.
Raport ma ponizsze wartosci; licznik uwzglednia tylko zamowienia paid.

| country | paid_orders_count | paid_revenue_cents |
| --- | --- | --- |
| DE | 3 | 29000 |
| PL | 1 | 12050 |
| UNKNOWN | 1 | 0 |

W data/out maja znalezc sie clean_orders.parquet, rejected_orders.csv
i country_report.parquet. Drugie polecenie ma wypisac `Raporty zgodne`.
Main nie zawiera odczytu, transformacji ani zapisu; tylko wywoluje funkcje.

## 12. Proby tabeli: pusty wynik i przerwanie zapisu

### Pusta tabela oraz niezmiennosc wejscia

Uruchom nowa konsole `python` w katalogu projektu. Wykonaj caly fragment:

```python
import pandas as pd

from commerce_pipeline.models import validate_clean_orders
from commerce_pipeline.pipeline import prepare_orders

_, clean, _, _ = prepare_orders()
before = clean.copy(deep=True)
validated = validate_clean_orders(clean)
assert validated is not clean
pd.testing.assert_frame_equal(validated, clean)
pd.testing.assert_frame_equal(clean, before)

empty = clean.iloc[0:0].copy()
checked_empty = validate_clean_orders(empty)
assert checked_empty is not empty
pd.testing.assert_frame_equal(checked_empty, empty)
print("pusta tabela OK; wejscie bez zmian")

try:
    validate_clean_orders(empty.drop(columns=["status"]))
except ValueError as exc:
    print(type(exc).__name__, str(exc))
else:
    raise AssertionError("brak kolumny status powinien powodowac blad")
```

Pierwszy wydruk to `pusta tabela OK; wejscie bez zmian`.
Drugi to `ValueError clean orders missing canonical fields`.
`iloc[0:0]` zachowuje kolumny i ich typy, ale wybiera zero wierszy.
`drop(columns=["status"])` tworzy tabele bez wymaganej kolumny.
Sprawdzamy tu validate_clean_orders: obecnosc pieciu pol i rekordy, jesli istnieja.
Kontrola calego eksportu w quality dodatkowo wymaga dziewieciu kolumn,
odpowiedniego typu czasu, poprawnego raportu i pozostalych regul zbioru.
`assert_frame_equal` z Pandas porownuje wartosci, indeksy i typy tabel;
przy zgodnosci nic nie wypisuje, a przy roznicy zglasza AssertionError.

### Uszkodzony status ma zatrzymac zapis

Ta proba wymaga trzech eksportow utworzonych poprawnym `python main.py`.
W konsoli Python wykonaj ponizszy samodzielny fragment.
Korzystamy z patch z unittest.mock, znanego z testow w iteracji 2:
na czas bloku with podmieniamy kontrole w module pipeline na funkcje testowa.
Funkcja zmienia tylko kopie tabeli i przekazuje ja do prawdziwego modelu.
Druga podmiana rejestruje ewentualne wywolanie write_outputs, bez zapisywania plikow.

```python
from hashlib import sha256
from pathlib import Path
from unittest.mock import patch

from pydantic import ValidationError

from commerce_pipeline import pipeline
from commerce_pipeline.models import validate_clean_orders

out = Path("data/out")
names = ("clean_orders.parquet", "rejected_orders.csv", "country_report.parquet")
before = {name: sha256((out / name).read_bytes()).hexdigest() for name in names}


def validate_corrupted(clean):
    broken = clean.copy(deep=True)
    broken.loc[broken.index[0], "status"] = "refunded"
    return validate_clean_orders(broken)


with patch.object(pipeline, "validate_clean_orders", side_effect=validate_corrupted):
    with patch.object(pipeline, "write_outputs") as write_mock:
        try:
            pipeline.run_lesson()
        except ValidationError as exc:
            print([(error["loc"], error["type"]) for error in exc.errors()])
        else:
            raise AssertionError("uszkodzony status powinien zatrzymac przebieg")
        write_mock.assert_not_called()

after = {name: sha256((out / name).read_bytes()).hexdigest() for name in names}
assert before == after
print("zapis niewywolany; trzy eksporty bez zmian")
```

Oczekuj `[(('status',), 'value_error')]`, a potem
`zapis niewywolany; trzy eksporty bez zmian`.
`broken.index[0]` wskazuje pierwszy wiersz siedmiowierszowej tabeli z naszych CSV.
`side_effect` kieruje wywolanie podmienionej funkcji do validate_corrupted.
`assert_not_called()` sprawdza, ze przebieg nie dotarl do zapisu.
SHA-256 oblicza skrot zawartosci pliku; takie same skroty przed proba i po niej
potwierdzaja, ze bajty istniejacych eksportow pozostaly bez zmian.
Po wyjsciu z with obie podmienione funkcje sa automatycznie przywracane.
Pliki kodu i surowe CSV pozostaja bez zmian.

## 13. Dwa rozne znaczenia bledu

W 02 i 03 wadliwe dane wejsciowe trafiaja do rejected.
Przykladowo 1006 ma nieobslugiwany status, a 1011 date bez strefy.
Ich odrzuty zawieraja piec oryginalnych pol, record_number i rejection_reason.
Nadal mamy 8 odrzutow, nie dodatkowe odrzuty z Pydantic.

Blad modelu na granicy clean oznacza naruszenie umowy miedzy modulami.
Przerywamy caly przebieg, poniewaz dalsze wyniki moglyby byc bledne.
Zatrzymanie przed eksporterem nie jest transakcja wieloplikowa.
Zasady stagingu i osobnych podmian z uzupelnienia projektu CSV pozostaja bez zmian.

Wykonaj [zadanie projektowe](zadanie_pydantic_w_projekcie_csv.md).
Przy niepowodzeniu modelu naprawiamy naruszenie kontraktu miedzy modulami.
Przy niepoprawnym rekordzie CSV zachowujemy jego oryginalne pola i przyczyne w rejected.

## Dokumentacja zrodlowa

- [Python: adnotacje i TypedDict](https://docs.python.org/3.12/library/typing.html)
- [Python: dataclasses](https://docs.python.org/3.12/library/dataclasses.html)
- [Pydantic: strict mode](https://docs.pydantic.dev/latest/concepts/strict_mode/)
- [Pydantic: validatory](https://docs.pydantic.dev/latest/concepts/validators/)
- [Pydantic: Field](https://docs.pydantic.dev/latest/api/fields/)
- [Pydantic: BaseModel i jego metody](https://docs.pydantic.dev/latest/api/base_model/)
