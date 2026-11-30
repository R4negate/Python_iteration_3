# 03. Transformacje, walidacja i join: raport kraju klienta

[Zadanie praktyczne: poprawne zamowienia i raport](../zadania/03_pandas_transformacje_i_joiny.md)

## 1. Kontynuacja projektu i jawne reguly

Wymagany jest koniec lekcji 02: dzialajacy pakiet commerce_pipeline,
utwardzony ingestion, schemas z nazwami kolumn, main.py oraz oba CSV
w data/raw. Powinnismy rozumiec Series, DataFrame, indeks, loc, iloc,
maska, copy oraz przypisanie przez loc. Nadal wystarcza Python 3.12 i Pandas.
Nie instalujemy nowych bibliotek. Decimal, re i numbers sa czescia Pythona.

Sklep potrzebuje raportu: ile oplaconych zamowien pochodzi od klientow
z poszczegolnych krajow i jaki daja przychod. Status paid oznacza zamowienie
oplacone; pending czeka na platnosc, a cancelled jest anulowane.
Rozbudujemy ten sam projekt o transformations.py i pipeline.py.
Surowa dostawa nie zmieni sie ani na dysku, ani w przekazanym DataFrame.
Potrzebujemy dwoch wynikow: rekordow poprawnych i odrzutow z przyczyna.
Nie chcemy, aby jeden wadliwy status zatrzymal pozostale zamowienia.

Blad formatu calej dostawy pozostaje fatalny, czyli przerywa proces.
Tak samo traktujemy uszkodzona tabele klientow: kazdy customer_id musi
wskazywac jednego klienta. Polaczenie tabel po wspolnym kluczu nazywamy
joinem. Powtorzony klient moglby zwielokrotnic zamowienia i przychod.
Blad konkretnego zamowienia zapisujemy jako odrzut i idziemy dalej.
Nie lapmy wszystkich wyjatkow przez except Exception z pustym wynikiem.

Uzgodnione reguly biznesowe sa czescia kodu, nie domyslem parsera:

| Pole lub sytuacja | Dzialanie |
| --- | --- |
| ID | strip, tylko cyfry ASCII 0-9, wartosc dodatnia, pozostaje tekstem |
| Zera wiodace | zachowane; 001 i 1 to rozne klucze |
| Status | strip i lower, potem tylko paid, pending, cancelled |
| Pusty lub nowy status | odrzut, takze refunded |
| Kwota | Decimal z tekstu, przecinek albo kropka, bez float |
| Zakres kwoty | od 0 do 10**12 groszy wlacznie |
| Ulamki | dokladna liczba groszy; 1.000 jest poprawne, 1.001 nie |
| Powtorzone order_id | odrzucamy wszystkie wystapienia po normalizacji ID |
| Brak klienta | odrzut zamowienia po left join |
| Klient: puste lub powtorzone ID | fatalny blad wymiaru |
| Klient: pusta nazwa | fatalny blad wymiaru |
| Klient: pusty kraj | jawna kategoria UNKNOWN |
| ordered_at | zachowujemy surowy tekst, bez walidacji dat w tej lekcji |

Wszystkie kwoty sa w PLN. Kraj klienta nie wyznacza waluty.
Nazwy amount_cents i paid_revenue_cents w API oznaczaja tutaj grosze.
Zero jest prawidlowa kwota, nie sygnalem bledu.
Nie zamieniamy bad ani NaN na zero, nie uzupelniamy brakujacego statusu paid.

Bloki z poleceniem utworzenia lub dopisania modulu sa kodem projektu.
Pozostale przyklady uruchamiaj w konsoli: z katalogu z main.py wykonaj
`python` i wklej wskazany blok. Kazdy blok konsolowy ma wlasne importy.
Po zmianie modulu zakoncz poprzednia konsole przez `exit()` i uruchom
nowa, aby import pobral aktualny kod.

## 2. Schemat wyniku takze dla pustej tabeli

Schemat okresla nazwy, kolejnosc i typy kolumn. Nawet gdy wszystkie
zamowienia odrzucimy, nastepna funkcja musi dostac tabele o znanym ukladzie.
Kwoty w groszach i liczniki beda typu int64: to liczby calkowite o zakresie
od -2**63 do 2**63 - 1. Pola tekstowe beda miec typ Pandas string.
Metoda astype zmienia typ kolumny; bledna konwersja zglasza wyjatek.

Zastap cala zawartosc `commerce_pipeline/schemas.py` ponizszym modulem.
Zawiera dotychczasowe stale i nowe narzedzia budowania tabel.

```python
import pandas as pd

ORDER_COLUMNS = ["order_id", "customer_id", "status", "amount", "ordered_at"]
CUSTOMER_COLUMNS = ["customer_id", "customer_name", "country"]
REJECT_COLUMNS = [*ORDER_COLUMNS, "record_number", "rejection_reason"]
NORMALIZED_COLUMNS = [
    "record_number", "order_id", "customer_id", "status", "amount_cents",
    "ordered_at", "_raw_record",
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

`[*ORDER_COLUMNS, ...]` rozwija elementy listy do nowej listy.
`10**12` to potegowanie, a `2**63 - 1` to najwieksza liczba int64 ze znakiem.
`frozenset` jest niezmiennym zbiorem: sprawdzamy przynaleznosc,
nie zalezy nam na kolejnosci. STATUSES to jawna lista dozwolonych statusow:
wartosc spoza niej jest bledem, takze gdy pojawi sie dopiero w nowej dostawie.

`pd.DataFrame(records, columns=columns)` ustala kolumny nawet dla records=[].
Petla w typed_frame nadaje typ int64 liczbom i string tekstom.
`column in {...}` sprawdza przynaleznosc nazwy do zbioru.
Slowniki w prywatnej kolumnie _raw_record pozostaja obiektami Pythona.
To migawka surowych pol, nie kolumna do raportowania ani eksportu.

`row.get("_raw_record", row)` wybiera migawke, jesli istnieje,
w przeciwnym razie sam wiersz. Pozniejszy odrzut zachowa np. ' PAID ',
a nie tylko znormalizowane paid.
`{key: source[key] for key in ORDER_COLUMNS}` tworzy slownik pol zrodla.
`**` w slowniku rozwija jego pary klucz-wartosc; pozniej dodajemy
record_number i rejection_reason. `records=()` oznacza domyslny pusty
niezmienny ciag. rejected_frame() zwroci wiec pusta, lecz typowana tabele.

Sprawdz pusty raport. Z katalogu projektu uruchom `python`, a w konsoli
Pythona wykonaj ponizszy blok. To proba konsolowa, nie dodatek do modulu.

```python
from commerce_pipeline.schemas import REPORT_COLUMNS, typed_frame

empty_report = typed_frame([], REPORT_COLUMNS)
print(empty_report.shape)
print(empty_report.dtypes.to_dict())
```

Oczekujemy `(0, 3)`: zero wierszy i trzy kolumny. country ma typ string,
a oba pola liczbowe int64. Sposob wyswietlania nazw typow moze zalezec od wersji
Pandas. Do terminala wroc przez `exit()`.

## 3. Male walidatory tekstu i ID

Walidator sprawdza pojedyncza wartosc. Zwraca poprawna wartosc albo zglasza
ValueError. required_text usunie skrajne spacje i wymaga niepustego tekstu.
normalize_identifier dodatkowo wymaga cyfr ASCII i wartosci innej niz zero;
zachowa przy tym tekstowe ID, np. 001.

Do sprawdzenia calego tekstu uzyjemy wyrazenia regularnego, czyli wzorca.
`re.fullmatch(r"[0-9]+", text)` wymaga co najmniej jednej cyfry od 0 do 9
i nie dopuszcza innych znakow.

Utworz plik `commerce_pipeline/transformations.py` z ponizszym poczatkiem.
Kolejne sekcje dopisujemy do tego samego modulu, bez usuwania tego kodu.

```python
import re
from decimal import Decimal, InvalidOperation
from numbers import Integral

import pandas as pd

from .schemas import (
    CUSTOMER_COLUMNS, INT64_MAX, MAX_CENTS, NORMALIZED_COLUMNS, ORDER_COLUMNS,
    REPORT_COLUMNS, STATUSES, reject_record, rejected_frame, typed_frame,
)


def required_text(value, field) -> str:
    if not isinstance(value, str) or not value.strip():
        raise ValueError(f"{field}: required nonempty text")
    return value.strip()


def normalize_identifier(value, field) -> str:
    text = required_text(value, field)
    if not re.fullmatch(r"[0-9]+", text) or not any(c != "0" for c in text):
        raise ValueError(f"{field}: expected positive ASCII decimal digits")
    return text
```

`isinstance(value, str)` sprawdza rzeczywisty typ w trakcie dzialania.
Pusty string po strip jest falszywy w warunku; `not` odwraca warunek.
required_text nie zamienia None, pd.NA ani liczby na tekst.
Inaczej blad moglby zmienic sie w pozornie poprawny identyfikator.

re to modul wyrazen regularnych, czyli wzorcow opisu tekstu.
`fullmatch` wymaga zgodnosci calego tekstu, nie samego fragmentu.
`r"..."` to surowy literal tekstowy przydatny dla ukosnikow we wzorcu.
`[0-9]+` oznacza co najmniej jedna cyfre ASCII. Nie uzywamy isdigit,
ktore moze uznawac rowniez cyfry spoza ASCII.
`any(c != "0" for c in text)` wymaga choc jednej cyfry roznej od zera.
Nie robimy int(ID), wiec zachowujemy zera wiodace.

W konsoli Pythona projektu sprawdz male walidatory:

```python
from commerce_pipeline.transformations import normalize_identifier, required_text

print(required_text(" PAID ", "status"))
print(normalize_identifier(" 001 ", "order_id"))
for value in ["0", "", "1.0", None, "\u0661"]:
    try:
        normalize_identifier(value, "order_id")
    except ValueError:
        print(repr(value), "-> odrzut")
```

Pierwsze wyniki to PAID i 001. Kazda wartosc z petli daje odrzut;
`\u0661` oznacza cyfre spoza ASCII.

### 3.1. Kwota: tekst PLN na calkowite grosze

Decimal reprezentuje liczbe dziesietna utworzona bezposrednio z tekstu.
To pozwala zachowac dokladnie np. 120.50 zamiast przechodzic przez float,
ktory nie potrafi dokladnie zapisac wielu ulamkow dziesietnych.
Konwerter bedzie zwracal int: '120,50' da 12050, '1.000' da 100,
a '1.001' zglosi ValueError, bo ulamek grosza jest niedozwolony.

Najpierw zobacz reprezentacje Decimal w konsoli. Ten przyklad niczego
nie dopisuje do transformations.py:

```python
from decimal import Decimal

amount = Decimal("120.50")
sign, digits, exponent = amount.as_tuple()
print(sign, digits, exponent)
print(Decimal("1.000") == Decimal("1"))
```

Wynik to `0 (1, 2, 0, 5, 0) -2` oraz True. Cyfry skladaja sie
na wspolczynnik 12050, a wykladnik -2 oznacza mnozenie przez 10**-2.
Znak 0 oznacza liczbe nieujemna. Dodatkowe zera po przecinku nie zmieniaja
wartosci, dlatego 1.000 mozemy zaakceptowac.

### 3.2. Dokladny konwerter i jego zabezpieczenia

Konwerter najpierw sprawdzi zapis i zakres, potem policzy grosze z cyfr
i wykladnika. Dzieki temu zadna operacja Decimal nie zaokragli ulamka
grosza przy ograniczonej precyzji obliczen. To funkcja pomocnicza:
pozniejsze operacje Pandas beda korzystac z jej wyniku typu int.

Dopisz ponizsza kompletna funkcje na koncu
`commerce_pipeline/transformations.py`. Korzysta z importow z sekcji 3.

```python
def parse_amount_cents(value) -> int:
    text = required_text(value, "amount").replace(",", ".")
    # Decimal accepts underscores and non-ASCII digits; the CSV contract does not.
    if not re.fullmatch(r"[+-]?(?:[0-9]+(?:\.[0-9]*)?|\.[0-9]+)(?:[eE][+-]?[0-9]+)?", text):
        raise ValueError("amount: expected finite decimal text")
    try:
        amount = Decimal(text)
        if not amount.is_finite() or amount < 0 or amount > MAX_CENTS // 100:
            raise ValueError("amount: outside allowed range")
        if amount == 0:
            return 0
        _, digits, exponent = amount.as_tuple()
        digits = list(digits)
        # Inspect Decimal's exact representation: context precision must never round a cent.
        while digits[-1] == 0:
            digits.pop()
            exponent += 1
        if exponent < -2:
            raise ValueError("amount: fractional cent")
        coefficient = 0
        for digit in digits:
            coefficient = coefficient * 10 + digit
        return coefficient * 10 ** (exponent + 2)
    except InvalidOperation as exc:
        raise ValueError("amount: invalid decimal") from exc
```

replace zamienia przecinek na kropke przed utworzeniem Decimal.
Wzorzec kwoty dopuszcza opcjonalny znak, czesc dziesietna i wykladnik.
W nim `?` oznacza opcjonalnosc, `*` zero lub wiecej znakow,
`|` alternatywe, a `(?:...)` grupuje fragment bez zapamietywania go.
`[+-]` to znak, `[eE]` oznacza zapis wykladniczy, np. 1e2.
Escapowana kropka we wzorcu oznacza doslowna kropke, nie dowolny znak.
Wzorzec odrzuca NaN, Infinity, podkreslenia i cyfry spoza ASCII.
Decimal sprawdza wartosc; sam regex nie wystarcza do kontroli zakresu.

Decimal(text) przechowuje zapis dziesietny bez posredniego float.
is_finite sprawdza skonczonosc. `//` daje dzielenie calkowite,
wiec limit MAX_CENTS // 100 jest limitem w PLN.
Zero wraca od razu; dzieki temu pozniejsza petla ma co najmniej jedna
niezerowa cyfre i nigdy nie usunie wszystkich cyfr.

as_tuple() daje znak, cyfry wspolczynnika i wykladnik potegi 10.
Zapis `_, digits, exponent = ...` rozpakowuje te trzy elementy;
podkreslenie oznacza, ze znak juz sprawdzilismy przez amount < 0.
Dla 1.000 cyfry to (1, 0, 0, 0), wykladnik -3.
Petla while usuwa koncowe zera przez pop i zwieksza wykladnik.
Po tej operacji zostaje 1 * 10**0. To dokladnie 100 groszy.
Dla 1.001 zostaje wykladnik -3, czyli niedozwolony ulamek grosza.

Petla `coefficient = coefficient * 10 + digit` sklada cyfry w int.
Mnozenie przez 10**(exponent + 2) przechodzi z PLN do groszy.
Koncowe dzialania uzywaja Python int, wiec nie zaokraglaja wyniku.
InvalidOperation jest konkretnym wyjatkiem Decimal, przeksztalcanym
w blad wartosci z zachowaniem pierwotnej przyczyny przez from exc.

Punkt kontrolny w konsoli Pythona projektu:

```python
from commerce_pipeline.transformations import parse_amount_cents

for value in ["120,50", "1.000", "0", "10000000000"]:
    print(value, "->", parse_amount_cents(value))
for value in ["1.001", "-5", "NaN", "", "bad", "10000000000.01"]:
    try:
        parse_amount_cents(value)
    except ValueError:
        print(repr(value), "-> odrzut")
```

Pierwsza petla wypisze kolejno 12050, 100, 0 i 1000000000000 groszy.
Kazda wartosc drugiej petli daje odrzut. Wyjatek jest przechwycony wewnatrz
petli, dlatego po blednej kwocie sprawdzamy nastepna.

## 4. Od kolumn do pelnego rekordu

Normalizacja tekstu moze dzialac na calej Series: str.strip, str.lower.
To styl kolumnowy: jedna operacja opisuje wszystkie wartosci kolumny.

map wywoluje podana funkcje dla kazdej wartosci Series. W konsoli Pythona
projektu uruchom samodzielny przyklad na czterech poprawnych kwotach:

```python
import pandas as pd

from commerce_pipeline.transformations import parse_amount_cents

amounts = pd.Series(["120,50", "80.00", "50", "0"], dtype="string")
cents = amounts.map(parse_amount_cents)
print(cents.tolist())
print(cents.index.tolist())
```

Wynik to `[12050, 8000, 5000, 0]` oraz `[0, 1, 2, 3]`.
Indeks wyniku odpowiada indeksom wejsciowej Series.
Przekazujemy funkcje bez nawiasow: map wywola ja dla kazdej wartosci.
Gdy konwerter zglosi wyjatek, map przerwie operacje. Dlatego ten przyklad
jest osobna demonstracja, a nie czescia odczytu dostawy. Dla surowych
zamowien potrzebujemy obslugi wyjatku osobno przy kazdym rekordzie.

Przed normalizacja calego rekordu trzeba tez poznac maske duplikatow.
W nowej lub tej samej konsoli wykonaj:

```python
import pandas as pd

ids = pd.Series(["1013", "1013", "1014"], dtype="string")
print(ids.duplicated(keep=False).tolist())
print(ids.duplicated(keep="first").tolist())
print(ids.tolist())
```

Oczekujemy `[True, True, False]`, `[False, True, False]` oraz
`['1013', '1013', '1014']`. duplicated zwraca maske: nie usuwa zadnego ID.
keep=False oznacza wszystkie wystapienia powtorzonej wartosci. Przy
keep="first" pierwsze wystapienie nie zostaje oznaczone. Nasza petla
odrzuci kazdy rekord oznaczony maska keep=False.

Pelna funkcja wykona dwa przejscia. Najpierw znormalizuje ID i przygotuje
maske duplikatow; dzieki temu blad kwoty drugiego wystapienia nie ukryje
powtorzenia. Nastepnie sprawdzi caly rekord w try/except i dopisze go do
jednej z dwoch list: accepted albo rejected.

Dopisz kompletna funkcje do `commerce_pipeline/transformations.py`:

```python
def normalize_orders(raw: pd.DataFrame) -> tuple[pd.DataFrame, pd.DataFrame]:
    if not set([*ORDER_COLUMNS, "record_number"]).issubset(raw.columns):
        raise ValueError("orders: missing required columns")
    rows = raw.to_dict("records")
    ids = []
    for row in rows:
        try:
            ids.append(normalize_identifier(row["order_id"], "order_id"))
        except ValueError:
            ids.append(None)
    duplicates = pd.Series(ids, dtype="string").duplicated(keep=False).tolist()
    accepted, rejected = [], []
    for row, identifier, duplicate in zip(rows, ids, duplicates, strict=True):
        try:
            if identifier is not None and duplicate:
                raise ValueError("order_id: duplicate in batch (all occurrences rejected)")
            identifier = normalize_identifier(row["order_id"], "order_id")
            customer_id = normalize_identifier(row["customer_id"], "customer_id")
            status = required_text(row["status"], "status").lower()
            if status not in STATUSES:
                raise ValueError("status: not in paid/pending/cancelled allowlist")
            amount_cents = parse_amount_cents(row["amount"])
            accepted.append({
                "record_number": row["record_number"], "order_id": identifier,
                "customer_id": customer_id, "status": status,
                "amount_cents": amount_cents, "ordered_at": row["ordered_at"],
                "_raw_record": {key: row[key] for key in ORDER_COLUMNS},
            })
        except ValueError as exc:
            rejected.append(reject_record(row, str(exc)))
    return typed_frame(accepted, NORMALIZED_COLUMNS), rejected_frame(rejected)
```

`set(...).issubset(raw.columns)` sprawdza wymagane kolumny wejscia.
To ochrona API funkcji; scisly schemat CSV sprawdzil juz ingestion.
`to_dict("records")` daje liste slownikow, po jednym na wiersz.
append dodaje element do listy. None w ids oznacza ID odrzucone walidatorem.

Duplikaty sprawdzamy przed walidacja pozostalych pol.
`duplicated(keep=False)` oznacza wszystkie wystapienia powtorzonego ID.
Przy keep="first" nasza petla odrzucilaby tylko kolejne wystapienia.
Jezeli drugi duplikat ma bad jako kwote, pierwszy tez musi byc odrzucony.
Nieprawidlowe ID nie staje sie duplikatem poprawnego ID:
warunek `identifier is not None` oddziela te przypadki.

`zip(..., strict=True)` laczy odpowiadajace elementy trzech list
i sprawdza rowne dlugosci zamiast po cichu uciac dluzsza liste.
Dwie listy accepted i rejected sa rozdzielnymi wynikami etapu.
`tuple[pd.DataFrame, pd.DataFrame]` opisuje pare zwracanych tabel.
Wywolujacy rozpakowuje ja przez `clean, rejected = normalize_orders(raw)`.

Kazdy rekord ma najwyzej jedna przyczyne: pierwsza napotkana w ustalonej
kolejnosci. Nie jest to pelna lista wszystkich mozliwych wad rekordu.
Surowe ordered_at kopiujemy bez strip, parsowania i przypisywania strefy.
Data 1011 bez strefy pozostaje w tym etapie przyjeta.
Do kolejnego etapu przechodzi tez migawka _raw_record.
Nie modyfikujemy slownikow wejsciowych, tylko tworzymy nowe wyniki.

Sprawdz normalizacje przed dodaniem klientow. Ponizszy blok jest kompletna
proba w konsoli Pythona uruchomionej z katalogu projektu:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_orders
from commerce_pipeline.transformations import normalize_orders

raw = read_orders(Path("data/raw/orders.csv"))
clean, rejected = normalize_orders(raw)
print(len(raw), len(clean), len(rejected))
print(rejected["record_number"].tolist())
print(clean.columns.tolist())
print(repr(raw.loc[0, "status"]), repr(clean.loc[0, "status"]))
```

Wynik: `15 9 6`, odrzuty `[6, 7, 8, 12, 13, 14]` i siedem kolumn
z NORMALIZED_COLUMNS. Surowy status to `' PAID '`, a poprawiony to `'paid'`.
Zamowienie 1005 przechodzi normalizacje; dopiero polaczenie z klientami
wykaze, ze customer_id 99 nie istnieje.

## 5. Wymiar klientow i bezpieczny join

Wymiar klientow to tabela opisowa, gdzie jeden klucz ma jeden opis.
Wiele zamowien moze miec tego samego klienta; dwa rozne opisy jednego
klienta nie sa dozwolone w tej dostawie.
Chcemy dopisac kraj do kazdego zamowienia. on="customer_id" wskaze wspolny
klucz; how="left" zachowa wszystkie wiersze lewej tabeli, takze bez klienta.
validate="many_to_one" wymaga jednego wiersza klienta dla danego klucza,
choc wiele zamowien moze miec ten sam klucz. indicator=True doda _merge:
both dla dopasowania i left_only dla braku klienta.

Najpierw uruchom w konsoli Pythona maly, samodzielny przyklad:

```python
import pandas as pd

orders = pd.DataFrame({"order_id": ["1001", "1002", "1003"], "customer_id": ["1", "1", "99"]})
customers = pd.DataFrame({"customer_id": ["1"], "country": ["PL"]})
joined = orders.merge(
    customers, on="customer_id", how="left", validate="many_to_one", indicator=True
)
print(joined.to_string(index=False))
missing = joined["_merge"] == "left_only"
print(joined.loc[missing, "order_id"].tolist())
```

W wyniku 1001 i 1002 maja kraj PL oraz _merge rowne both. Zamowienie 1003
pozostaje w tabeli, ale kraj jest brakujaca wartoscia, a _merge ma left_only.
Lista zamowien bez dopasowania to `['1003']`.

Po dodaniu drugiego klienta z kluczem 1 polaczenie bez validate utworzyloby
po dwa wiersze dla 1001 i 1002. validate="many_to_one" zamiast tego zglosi blad.
W pelnym etapie najpierw sprawdzimy tabele klientow, a potem przeniesiemy
niedopasowane zamowienia do odrzutow, zachowujac ich surowe pola.

Dopisz funkcje do `commerce_pipeline/transformations.py`:

```python
def normalize_customers(raw: pd.DataFrame) -> pd.DataFrame:
    if list(raw.columns) != CUSTOMER_COLUMNS:
        raise ValueError("customers: invalid schema")
    rows, seen = [], set()
    for row in raw.to_dict("records"):
        identifier = normalize_identifier(row["customer_id"], "customer_id")
        if identifier in seen:
            raise ValueError(f"customers: duplicate customer_id {identifier}")
        seen.add(identifier)
        if not isinstance(row["country"], str):
            raise ValueError("country: expected text (empty allowed)")
        rows.append({"customer_id": identifier,
                     "customer_name": required_text(row["customer_name"], "customer_name"),
                     "country": row["country"].strip().upper() or "UNKNOWN"})
    return typed_frame(rows, CUSTOMER_COLUMNS)

def enrich_orders(clean, customers) -> tuple[pd.DataFrame, pd.DataFrame]:
    # Revalidate callers' dimensions as well; no silent m:m multiplication.
    dimension = normalize_customers(customers)
    joined = clean.merge(dimension, on="customer_id", how="left", validate="many_to_one", indicator=True)
    orphan = joined["_merge"] == "left_only"
    rejected = rejected_frame([
        reject_record(row, "customer_id: missing customer")
        for row in joined.loc[orphan].to_dict("records")
    ])
    return joined.loc[~orphan].drop(columns="_merge").reset_index(drop=True), rejected
```

`seen = set()` przechowuje juz spotkane ID klientow; add dopisuje klucz.
Tu nie ma try/except na pojedynczym kliencie: wada wymiaru przerywa calosc.
Strip i upper normalizuja kraj, np. ' de' -> DE.
`tekst or "UNKNOWN"` wybiera UNKNOWN dla pustego tekstu.
To jawna, biznesowo dozwolona wartosc zastepcza tylko dla kraju,
nie uniwersalna metoda naprawiania brakow.

merge laczy tabele po nazwanej kolumnie customer_id, nie po indeksie.
how="left" zachowuje wszystkie zamowienia do momentu kontroli dopasowania.
inner join zgubilby nieznanych klientow bez sladu w odrzutach.
validate="many_to_one" dopuszcza wiele wierszy po lewej i jeden po prawej.
Bez tej kontroli duplikat klienta moglby zwielokrotnic zamowienie i przychod.
enrich_orders ponownie waliduje wymiar, takze gdy ktos wywola funkcje
bez wczesniejszego normalize_customers.

indicator=True dodaje techniczna kolumne _merge.
left_only oznacza brak klienta, both poprawne dopasowanie.
orphan to maska osieroconych zamowien. Operator ~ odwraca maske.
Nie rozpoznajemy osierocenia po pustym kraju: klient 3 istnieje,
ma dozwolony kraj UNKNOWN i poprawne zamowienie za 0 PLN.

Lista budowana przez `[reject_record(...) for row in ...]` wywoluje
funkcje dla kazdego niedopasowanego wiersza.
drop usuwa _merge, a reset_index(drop=True) tworzy nowy indeks bez
przenoszenia starego indeksu do kolumny. record_number pozostaje bez zmian.
Znormalizowany wynik ma najpierw 7 kolumn, wzbogacony 9 z _raw_record.
Join dopisal customer_name i country. Migawka _raw_record nadal sluzy
do zachowania surowych wartosci przy odrzucaniu rekordu.

Sprawdz polaczenie na danych projektu w konsoli Pythona:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.transformations import enrich_orders, normalize_orders

raw = read_orders(Path("data/raw/orders.csv"))
customers = read_customers(Path("data/raw/customers.csv"))
clean, normalization_rejected = normalize_orders(raw)
enriched, orphan_rejected = enrich_orders(clean, customers)
print(len(enriched), len(orphan_rejected))
print(orphan_rejected["record_number"].tolist())
print(enriched.loc[enriched["customer_id"] == "3", ["country", "amount_cents"]].to_string(index=False))
```

Oczekujemy `8 1`, listy `[5]` i jednego wiersza z UNKNOWN oraz 0 groszy.
Klient 3 istnieje, wiec jego zamowienie nie jest odrzutem.

## 6. Raport: filtr, grupowanie i agregacja

Grupowanie zbiera wiersze o tej samej wartosci, np. kraju. Agregacja
zamienia kazda grupe w podsumowanie: liczbe wierszy i sume kwot.
groupby wybiera klucz grupowania, a agg opisuje obliczenia.
as_index=False pozostawia kraj jako zwykla kolumne wyniku.

W konsoli Pythona zacznij od trzech poprawnych, oplaconych zamowien:

```python
import pandas as pd

paid = pd.DataFrame({
    "country": ["PL", "PL", "DE"],
    "order_id": ["1", "2", "3"],
    "amount_cents": [100, 0, 200],
})
report = paid.groupby("country", as_index=False).agg(
    paid_orders_count=("order_id", "size"),
    paid_revenue_cents=("amount_cents", "sum"),
)
print(report.to_string(index=False))
```

Oczekujemy DE: 1 zamowienie i 200 groszy, PL: 2 zamowienia i 100 groszy.
Zapis `paid_orders_count=("order_id", "size")` nadaje nazwe kolumnie wyniku,
wskazuje kolumne zrodlowa i operacje. size liczy wiersze, sum dodaje kwoty.
Zamowienie za zero nadal zwieksza licznik.

Pelny raport najpierw wybierze tylko status paid. Sprawdzi tez typ i zakres
kwot przed sumowaniem: int64 ma ograniczony zakres i suma moglaby sie
przepelnic. Do kontroli uzyjemy Python int, ktory nie ma takiego limitu.
Na koncu posortujemy wynik i nadamy mu schemat, takze dla braku paid.

Dopisz ostatnia funkcje do `commerce_pipeline/transformations.py`:

```python
def build_country_report(enriched) -> pd.DataFrame:
    paid = enriched.loc[enriched["status"] == "paid"]
    amounts = paid["amount_cents"].tolist()
    if any(isinstance(v, bool) or not isinstance(v, Integral) or v < 0 for v in amounts):
        raise ValueError("report requires nonnegative integer cents")
    if sum(map(int, amounts)) > INT64_MAX or len(paid) > INT64_MAX:
        raise ValueError("total paid revenue exceeds int64")
    for country in paid["country"]:
        required_text(country, "country")
    if paid.empty:
        return typed_frame([], REPORT_COLUMNS)
    # With nonnegative cents, the global Python-int bound also bounds every group sum.
    report = paid.groupby("country", as_index=False).agg(
        paid_orders_count=("order_id", "size"),
        paid_revenue_cents=("amount_cents", "sum"),
    )
    return typed_frame(report.to_dict("records"), REPORT_COLUMNS).sort_values(
        ["paid_revenue_cents", "country"], ascending=[False, True], ignore_index=True
    )
```

Najpierw wybieramy tylko paid. Pending i cancelled pozostaja poprawnymi
zamowieniami, lecz nie buduja przychodu paid.
Integral z numbers rozpoznaje calkowite typy liczbowe, takze NumPy.
bool jest w Pythonie odmiana int, ale nie jest poprawna kwota;
dlatego sprawdzamy go osobno.
Ten warunek broni tez innych wywolujacych API przed ujemna lub float kwota.

`sum(map(int, amounts))` sumuje przez nieograniczony Python int.
Kontrola sumy przed groupby zapobiega cichemu przepelnieniu int64.
Kwoty sa nieujemne: zadna suma grupy nie moze przekroczyc sumy calosci.
Kontrolujemy rowniez liczbe rekordow i niepusty tekst kraju.
paid.empty wykrywa brak rekordow. Wtedy zwracamy poprawny pusty schemat,
nie tabele bez kolumn i nie pusty slownik.

`groupby("country", as_index=False)` tworzy grupy wedlug kraju,
zachowujac country jako zwykla kolumne.
agg wylicza po jednym wyniku dla kazdej grupy.
Zapis `paid_orders_count=("order_id", "size")` to nazwana agregacja:
nowa kolumna, kolumna zrodlowa i operacja.
size liczy wiersze, sum dodaje amount_cents.
Zero nie znika: jedno paid za zero daje licznik 1 i przychod 0.

typed_frame przywraca uzgodnione typy i kolejnosc kolumn.
sort_values sortuje przychod malejaco, a przy remisie kraj rosnaco.
Lista ascending=[False, True] odpowiada kolejnosci nazw kolumn.
ignore_index=True tworzy prosty indeks wyniku.
Nie polegamy na kolejnosci grup ani na przypadkowej kolejnosci CSV.

Sprawdz pelny raport w nowej konsoli Pythona projektu:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.transformations import (
    build_country_report, enrich_orders, normalize_orders,
)

raw = read_orders(Path("data/raw/orders.csv"))
customers = read_customers(Path("data/raw/customers.csv"))
clean, rejected = normalize_orders(raw)
enriched, orphan_rejected = enrich_orders(clean, customers)
report = build_country_report(enriched)
print(report.to_string(index=False))
```

Wynik ma trzy kraje: DE z licznikiem 4 i przychodem 32000 groszy,
PL z licznikiem 1 i 12050 groszy oraz UNKNOWN z licznikiem 1 i zerem.

## 7. Modul przebiegu i cienki main

Utworz plik `commerce_pipeline/pipeline.py` z ponizszym kodem.
Wczesniejsze funkcje z inspection.py zostaja do podgladu, lecz glowny
proces wykonuje teraz transformacje. Nie dopisuj ich do main.py.
run_lesson laczy odczyt, normalizacje, polaczenie tabel i raport.
Sciezki dotycza katalogu projektu, jak w lekcji 02.

```python
from pathlib import Path

import pandas as pd

from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.transformations import (
    build_country_report,
    enrich_orders,
    normalize_customers,
    normalize_orders,
)


def run_lesson() -> None:
    raw = read_orders(Path("data/raw/orders.csv"))
    raw_customers = read_customers(Path("data/raw/customers.csv"))
    clean, normalization_rejected = normalize_orders(raw)
    customers = normalize_customers(raw_customers)
    enriched, orphan_rejected = enrich_orders(clean, customers)
    rejected = pd.concat([normalization_rejected, orphan_rejected], ignore_index=True)
    rejected = rejected.sort_values("record_number", ignore_index=True)
    report = build_country_report(enriched)
    print("Raw:", len(raw))
    print("Po normalizacji:", len(clean), "odrzucone:", len(normalization_rejected))
    print("Po join:", len(enriched), "wszystkie odrzuty:", len(rejected))
    print(report.to_string(index=False))
    print(rejected[["record_number", "order_id", "rejection_reason"]].to_string(index=False))
    print("Paid:", int(report["paid_orders_count"].sum()))
    print("Przychod w groszach:", sum(map(int, report["paid_revenue_cents"])))
    print("Rozliczenie:", len(raw) == len(enriched) + len(rejected))

```

Zastap cala zawartosc `main.py` ponizszym punktem wejscia:

```python
from commerce_pipeline.pipeline import run_lesson


def main() -> int:
    run_lesson()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

concat skleja dwie tabele odrzutow pionowo, z tym samym schematem.
ignore_index tworzy wspolny indeks techniczny; record_number nie znika.
Nie robimy merge odrzutow po order_id, bo duplikaty maja dwa rozne rekordy.

Wykonaj `python main.py` z katalogu projektu. Oczekiwane wyniki:

```text
Raw: 15
Po normalizacji: 9 odrzucone: 6
Po join: 8 wszystkie odrzuty: 7
country  paid_orders_count  paid_revenue_cents
     DE                  4               32000
     PL                  1               12050
UNKNOWN                  1                   0
 record_number order_id                                        rejection_reason
             5     1005                           customer_id: missing customer
             6     1006         status: not in paid/pending/cancelled allowlist
             7     1007                           amount: outside allowed range
             8     1008                    amount: expected finite decimal text
            12     1012                    amount: expected finite decimal text
            13     1013 order_id: duplicate in batch (all occurrences rejected)
            14     1013 order_id: duplicate in batch (all occurrences rejected)
Paid: 6
Przychod w groszach: 44050
Rozliczenie: True
```

Odrzuty to 1005 (klient 99), 1006 (refunded), 1007 (ujemna kwota),
1008 (NaN), 1012 (bad) oraz oba rekordy 1013.
record_number dla tych rekordow to 5, 6, 7, 8, 12, 13 i 14.
Pierwszy etap odrzuca 6 rekordow, join dodaje siodmy.
1003 pending i 1014 cancelled pozostaja w osmiu poprawnych rekordach.

Data zamowienia 1011 nie jest jeszcze sprawdzana, wiec wnosi ono 3000 groszy.
Rozliczenie samych liczb jest potrzebne, ale nie dowodzi jeszcze, ze
kazdy rekord wystapil dokladnie raz. Do takiej kontroli uzywamy record_number,
poniewaz powtorzone order_id nadal oznaczaja dwa rozne rekordy dostawy.

## 8. Przypadki brzegowe i diagnoza

Proby wykonujemy na kopiach tabel w pamieci; pliki data/raw pozostaja
bez zmian. assert przerywa probe, gdy oczekiwany warunek jest falszywy.

### 8.1. Puste wejscie i brak oplaconych zamowien

W nowej konsoli Pythona projektu wykonaj caly blok:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.schemas import NORMALIZED_COLUMNS, REJECT_COLUMNS, REPORT_COLUMNS
from commerce_pipeline.transformations import (
    build_country_report, enrich_orders, normalize_orders,
)

raw = read_orders(Path("data/raw/orders.csv"))
customers = read_customers(Path("data/raw/customers.csv"))
empty_orders = raw.iloc[:0].copy()
empty_customers = customers.iloc[:0].copy()
clean, rejected = normalize_orders(empty_orders)
enriched, orphan_rejected = enrich_orders(clean, empty_customers)
report = build_country_report(enriched)
assert clean.empty and rejected.empty and orphan_rejected.empty and report.empty
assert clean.columns.tolist() == NORMALIZED_COLUMNS
assert rejected.columns.tolist() == REJECT_COLUMNS
assert report.columns.tolist() == REPORT_COLUMNS
assert str(clean["amount_cents"].dtype) == "int64"
assert str(rejected["record_number"].dtype) == "int64"
assert str(report["paid_revenue_cents"].dtype) == "int64"
print(clean.shape, rejected.shape, enriched.shape, report.shape)

probe = raw.copy()
probe["status"] = "pending"
clean, rejected = normalize_orders(probe)
enriched, orphan_rejected = enrich_orders(clean, customers)
report = build_country_report(enriched)
assert not enriched.empty and report.empty
assert report.columns.tolist() == REPORT_COLUMNS
print("Bez paid:", report.shape)
```

Pierwszy wydruk: `(0, 7) (0, 7) (0, 9) (0, 3)`. Pusta tabela wejsciowa
zachowuje kolumny tak samo jak CSV zawierajacy sam naglowek.
Drugi wydruk: `Bez paid: (0, 3)`. Poprawne pending zostaja w enriched,
ale nie tworza wierszy raportu paid.

### 8.2. Bledny rekord nie przerywa sprawdzania nastepnych

W nowej konsoli Pythona projektu wykonaj caly blok:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_orders
from commerce_pipeline.transformations import normalize_orders

raw = read_orders(Path("data/raw/orders.csv"))
probe = raw.copy()
probe.loc[0, "amount"] = "bad"
clean, rejected = normalize_orders(probe)
assert 1 in rejected["record_number"].tolist()
assert 2 in clean["record_number"].tolist()
assert raw.loc[0, "amount"] == "120,50"
print("Bledna pierwsza kwota:", len(clean), len(rejected))

for status in ["refunded", ""]:
    probe = raw.copy()
    probe["status"] = status
    clean, rejected = normalize_orders(probe)
    assert clean.empty and len(rejected) == len(raw)
    assert rejected["record_number"].tolist() == raw["record_number"].tolist()
    print(repr(status), "->", len(clean), len(rejected))
```

Oczekujemy `Bledna pierwsza kwota: 8 7`, a dla kazdego statusu `0 15`.
Zmieniona kwota pierwszego rekordu nie zatrzymala kolejnych zamowien.
Duplikaty nadal sa odrzucane w pierwszej kolejnosci, zgodnie z funkcja.

### 8.3. Wadliwa tabela klientow zatrzymuje caly etap

W nowej konsoli Pythona projektu wykonaj caly blok:

```python
from pathlib import Path

from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.transformations import enrich_orders, normalize_orders

raw = read_orders(Path("data/raw/orders.csv"))
customers = read_customers(Path("data/raw/customers.csv"))
clean, rejected = normalize_orders(raw)
for column, value in [("customer_id", " 1 "), ("customer_name", " ")]:
    probe = customers.copy()
    row_number = 1 if column == "customer_id" else 0
    probe.loc[row_number, column] = value
    try:
        enrich_orders(clean, probe)
    except ValueError as exc:
        print(column, "-> blad dostawy:", exc)
    else:
        raise AssertionError("Wadliwa tabela klientow zostala przyjeta")
```

Obie proby maja wypisac blad dostawy: duplicate customer_id 1 oraz
customer_name: required nonempty text. Obsluga wyjatku jest tu czescia
proby; w run_lesson wyjatek przerywa proces i raport nie powstaje.

### 8.4. Jak szukac przyczyny zlego wyniku

Jesli przychod jest za duzy, sprawdz duplikaty i liczbe dopasowan w join,
a nie tylko funkcje sumujaca.
Jesli raport nie zawiera UNKNOWN, sprawdz, czy nie odfiltrowano kwoty 0.
Jesli join nie znajduje klienta, porownaj repr obu kluczy oraz ich typy.
Nie zamieniaj wszystkich ID na int: mogloby to scalic 001 z 1.
Blad konwersji int64 przy pustej tabeli wskazuje na niewlasciwy schemat.
Ujemny przychod lub dziwny wynik sumy moze oznaczac przepelnienie
albo obejscie walidatora przez innego wywolujacego.

Wykonaj [zadanie praktyczne](../zadania/03_pandas_transformacje_i_joiny.md).
Wynikiem tego etapu sa tabele w pamieci i ich wydruk w terminalu.
ordered_at pozostaje surowym tekstem.

## Dokumentacja zrodlowa

- [Pandas: Series.map](https://pandas.pydata.org/docs/reference/api/pandas.Series.map.html)
- [Pandas: duplicated](https://pandas.pydata.org/docs/reference/api/pandas.Series.duplicated.html)
- [Pandas: merge i validate](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html)
- [Pandas: grupowanie i nazwane agregacje](https://pandas.pydata.org/docs/user_guide/groupby.html)
- [Pandas: concat](https://pandas.pydata.org/docs/reference/api/pandas.concat.html)
- [Python 3.12: Decimal](https://docs.python.org/3.12/library/decimal.html)
- [Python 3.12: wyrazenia regularne](https://docs.python.org/3.12/library/re.html)

