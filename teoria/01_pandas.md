# 01. Pandas: od podstaw do transformacji, joinow i pivotow

[Zadania do calej lekcji](../zadania/01_pandas.md)

## Mapa materialu

- Problemy 1-15: podstawowe struktury, wybieranie danych, maski, nowe kolumny, teksty, braki, duplikaty, konwersje i agregacje.
- Problemy 16-20: liczniki klientow, transform, kontrolowane joiny i dolaczanie tabel.
- Problemy 21-25: pivoty, sumy, melt, format CSV i porownanie z Polars.
- Problemy 26-33: praktyka na CSV oraz kod projektu potrzebny do dalszych lekcji.

## 1. Problem: chcemy wiedziec, do czego sluzy Pandas

**Problem:** Mamy liste rekordow i potrzebujemy wykonywac operacje na tabeli.

**Jak go rozwiazac:** Poznajmy role biblioteki i jej podstawowe struktury.

### Dlaczego nie zostac przy liscie slownikow?

**Problem:** Potrafimy juz zapisac zamowienia jako liste slownikow, przejsc po niej petla i policzyc raport. Po co poznawac kolejne narzedzie?

Lista slownikow nadal jest poprawnym sposobem przechowywania danych. Problem pojawia sie wtedy, gdy na tej samej tabeli potrzebujemy wykonac wiele operacji: oczyscic teksty, odfiltrowac zamowienia, dolaczyc klientow, policzyc sumy i zbudowac raport miesieczny. Kazda z tych operacji wymaga kolejnych fragmentow kodu.

Pandas daje gotowe operacje na tabelach. Nadal musimy okreslic, jakie dane sa poprawne i co chcemy policzyc, ale nie musimy za kazdym razem samodzielnie budowac mechanizmu grupowania czy laczenia rekordow.

### Ten sam raport na dwa sposoby

Mamy cztery zamowienia. Statusy i kody krajow sa juz poprawne, a kwoty sa liczbami calkowitymi. Chcemy policzyc sume kwot tylko oplaconych zamowien, osobno dla kazdego kraju.

```python
intro_orders = [
    {"order_id": 1, "country": "PL", "status": "paid", "amount": 120},
    {"order_id": 2, "country": "DE", "status": "pending", "amount": 80},
    {"order_id": 3, "country": "PL", "status": "paid", "amount": 0},
    {"order_id": 4, "country": "DE", "status": "paid", "amount": 200},
]
```

**Lista slownikow:**

```python
intro_revenue_by_country = {}

for order in intro_orders:
    if order["status"] == "paid":
        country = order["country"]

        if country not in intro_revenue_by_country:
            intro_revenue_by_country[country] = 0

        intro_revenue_by_country[country] += order["amount"]

print(intro_revenue_by_country)
```

Wynik:

```text
{'PL': 120, 'DE': 200}
```

Petla przeglada zamowienia pojedynczo. Warunek wybiera oplacone, a slownik przechowuje narastajaca sume dla kazdego kraju. Musimy sami utworzyc grupe przy pierwszym wystapieniu kraju i dopisywac do niej kolejne kwoty.

**Pandas:**

Na razie porownujemy oba zapisy. Przygotowanie srodowiska i instalacja biblioteki sa opisane w problemie 2, a kazda z ponizszych operacji bedzie pozniej omowiona osobno.

```python
import pandas as pd

intro_df = pd.DataFrame(intro_orders)
intro_paid = intro_df.loc[intro_df["status"] == "paid"]
intro_report = intro_paid.groupby("country", as_index=False).agg(
    total_amount=("amount", "sum"),
)

print(intro_report.to_string(index=False))
```

Wynik:

```text
country  total_amount
     DE           200
     PL           120
```

- `pd.DataFrame(intro_orders)` zamienia liste slownikow w tabele. Kazdy slownik jest wierszem, a klucze staja sie nazwami kolumn.
- `intro_df["status"] == "paid"` sprawdza statusy i wskazuje, ktore wiersze spelniaja warunek. Taki zestaw wskazan nazywamy maska.
- `.loc[...]` wybiera wskazane wiersze. W `intro_paid` zostaja zamowienia 1, 3 i 4. Zamowienie o kwocie zero tez zostaje, bo filtrujemy po statusie, a nie po kwocie.
- `groupby("country", as_index=False)` dzieli dane na grupy krajow; `as_index=False` pozostawia kraj jako zwykla kolumne wyniku.
- `total_amount=("amount", "sum")` oznacza: zsumuj kolumne `amount` w kazdej grupie i nazwij wynik `total_amount`.
- `to_string(index=False)` sluzy tylko do wypisania tabeli bez dodatkowych numerow wierszy.

Oba rozwiazania licza to samo. Pandas domyslnie uporzadkowal grupy po kraju, dlatego DE jest przed PL. Nie zmienilo to sum.

### Co konkretnie zyskujemy?

| Potrzeba | Na liscie slownikow | W Pandas |
| --- | --- | --- |
| Wybranie oplaconych zamowien | Petla lub comprehension z warunkiem | Maska i wybor wierszy |
| Oczyszczenie calej kolumny tekstu | Wywolanie metody dla kazdego rekordu | Operacja na kolumnie przez `.str` |
| Raport wedlug kraju | Slownik grup i aktualizowanie licznikow | `groupby` i agregacje |
| Dolaczenie danych klienta | Wyszukiwanie dopasowan, np. przez pomocniczy slownik | `merge`, czyli odpowiednik joina |
| Miesiace w wierszach, kraje w kolumnach | Samodzielne budowanie ukladu raportu | `pivot_table` |
| Wczytanie tabeli z CSV i zapis raportu | Modul `csv` i zbudowanie rekordow | `read_csv` i `to_csv` |

Najwazniejsza zmiana dotyczy sposobu myslenia: zamiast opisywac obsluge kazdego rekordu, opisujemy operacje na tabeli i jej kolumnach. W kodzie latwiej zobaczyc kolejne kroki: wybierz oplacone, pogrupuj po kraju, policz sume. Osoba znajaca SQL rozpozna tu filtrowanie, GROUP BY i SUM.

Gotowe operacje czesto oznaczaja mniej kodu do utrzymania. Mozemy tez od razu obejrzec nazwy kolumn, ich typy, braki danych i wynik kazdej transformacji.

Operacje liczbowe na calych kolumnach czesto sa szybsze od petli napisanej w Pythonie, bo korzystaja z gotowych, zoptymalizowanych mechanizmow. Nie oznacza to, ze kazdy kod w Pandas bedzie szybszy. Samo przeniesienie petli do pracy na DataFrame nie gwarantuje poprawy, a przy kilku rekordach tworzenie tabeli moze byc zbednym kosztem.

### Kiedy lista slownikow nadal wystarcza?

Przy kilku rekordach i jednej prostej operacji zwykla lista moze byc czytelniejsza. Pasuje tez do danych zagniezdzonych, np. odpowiedzi API, w ktorej kazde zamowienie zawiera liste produktow. Takie dane mozemy najpierw przygotowac funkcjami Pythona, a dopiero pozniej zamienic na tabele.

Pandas wybieramy, gdy dane maja postac tabeli i potrzebujemy serii transformacji lub raportow. Tabela musi miescic sie w pamieci procesu razem z wynikami posrednimi. Pandas nie jest baza danych ani narzedziem, ktore automatycznie rozdzieli obliczenia na wiele komputerow.

W tej lekcji poznajemy wiec nie zamiennik wszystkich list i slownikow, lecz narzedzie do wygodnej pracy na danych tabelarycznych.


Pandas to biblioteka Pythona do pracy z danymi w tabelach. Pozwala wybrac kolumny, odfiltrowac wiersze, policzyc sumy i polaczyc dwie tabele.

Znasz juz liste slownikow. Jeden slownik moze oznaczac zamowienie, a lista wiele zamowien. Z takiej listy Pandas potrafi zbudowac tabele. Zamiast samodzielnie przechodzic petla po kazdym rekordzie, wiele operacji zapisujemy dla calej kolumny.

Tabela Pandas nazywa sie **DataFrame**. Jest przechowywana w pamieci uruchomionego programu. Nie jest tabela w bazie: samo utworzenie DataFrame nie zapisuje danych na dysku.

Najpierw pracujemy na kilku wierszach zapisanych w kodzie. Dopiero koncowa czesc zastosuje poznane operacje do plikow CSV.

## 2. Problem: chcemy uruchomic pierwszy przyklad

**Problem:** Biblioteka nie jest jeszcze gotowa do uzycia w naszym srodowisku.

**Jak go rozwiazac:** Instalujemy Pandas i ustalamy, jak wykonywac kolejne bloki.

Wybierz srodowisko projektu i zainstaluj Pandas:

```powershell
python -m pip install pandas
python -c "import pandas as pd; print(pd.__version__)"
```

Pierwsze polecenie instaluje biblioteke dla uzywanego interpretera. Drugie sprawdza import i wypisuje wersje.

Przyklady wykonuj kolejno w jednej konsoli Python. Mozesz tez dopisywac je do jednego pliku pandas_examples.py i uruchamiac ten plik. Tabela df z podstaw pozostaje bez zmian; dodatkowe zestawy do grupowania i raportow sa jawnie tworzone w odpowiednich problemach.

Import zapisujemy tak:

```python
import pandas as pd
```

pandas to nazwa biblioteki, a pd to jej krotki alias. Dlatego tworzymy pd.DataFrame, a nie samodzielne DataFrame. Alias nie zmienia dzialania biblioteki.

## 3. Problem: chcemy przechowac jedna kolumne wartosci

**Problem:** Potrzebujemy jednej serii wartosci z etykietami.

**Jak go rozwiazac:** Tworzymy Series i sprawdzamy jej wartosci, nazwe oraz indeks.

Series przechowuje jeden ciag wartosci. Przy kazdej wartosci ma etykiete, nazywana elementem indeksu.

```python
temperatures = pd.Series([18.5, 20.0, 21.5], name="temperature")

print(temperatures)
print(temperatures.index.tolist())
print(temperatures.tolist())
```

Wynik:

```text
0    18.5
1    20.0
2    21.5
Name: temperature, dtype: float64
[0, 1, 2]
[18.5, 20.0, 21.5]
```

Lista przekazana do Series zawiera wartosci. name nadaje serii nazwe. Indeks 0, 1, 2 zostal utworzony automatycznie; nie jest czescia temperatur.

dtype opisuje typ wartosci. float64 oznacza tutaj liczby zmiennoprzecinkowe. tolist() pozwala zobaczyc same wartosci jako zwykla liste Python. index.tolist() pokazuje etykiety.

## 4. Problem: chcemy zbudowac DataFrame z danych Pythona

**Problem:** Mamy liste slownikow i chcemy obejrzec ja jako tabele.

**Jak go rozwiazac:** Tworzymy DataFrame; kazdy rekord bedzie wierszem, a kazdy klucz kolumna.

Przygotuj cztery zamowienia. amount oznacza kwote zamowienia w pelnych zlotych, a quantity liczbe sztuk.

```python
orders = [
    {"order_id": 1, "customer_id": 10, "country": "PL", "status": "paid", "amount": 120, "quantity": 2},
    {"order_id": 2, "customer_id": 11, "country": "DE", "status": "pending", "amount": 45, "quantity": 1},
    {"order_id": 3, "customer_id": 10, "country": "PL", "status": "paid", "amount": 300, "quantity": 5},
    {"order_id": 4, "customer_id": 12, "country": "DE", "status": "cancelled", "amount": 90, "quantity": 3},
]

df = pd.DataFrame(orders)
print(df)
```

Wydruk pokazuje cztery wiersze i szesc nazwanych kolumn. Po lewej stronie jest dodatkowo indeks 0, 1, 2, 3.

| Indeks | order_id | customer_id | country | status | amount | quantity |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 10 | PL | paid | 120 | 2 |
| 1 | 2 | 11 | DE | pending | 45 | 1 |
| 2 | 3 | 10 | PL | paid | 300 | 5 |
| 3 | 4 | 12 | DE | cancelled | 90 | 3 |

Jeden slownik stal sie jednym wierszem. Klucze slownikow staly sie nazwami kolumn. Indeks nie jest kolumna order_id: pierwszy wiersz ma indeks 0, ale identyfikator zamowienia 1.

### Drugi sposob: slownik list

Mozna zaczac od kolumn zamiast od rekordow:

```python
from_columns = pd.DataFrame({
    "product": ["Notebook", "Pen", "Folder"],
    "quantity": [2, 5, 1],
})
print(from_columns)
```

Klucz slownika jest nazwa kolumny, a lista zawiera kolejne wartosci tej kolumny. Listy musza miec zgodna dlugosc, aby daly sie ulozyc w wiersze.

Obie formy tworza DataFrame. Wybieramy te, ktora pasuje do danych, jakie juz mamy.

## 5. Problem: chcemy obejrzec strukture i zawartosc tabeli

**Problem:** Nie wiemy jeszcze, ile mamy wierszy, jakie sa kolumny i ich typy.

**Jak go rozwiazac:** Uzywamy podgladu, shape, dtypes i info zamiast zgadywac strukture.

```python
print(df.head(2))
print(df.tail(1))
print(df.shape)
print(df.columns.tolist())
print(df.dtypes)
df.info()
```

head(2) pokazuje pierwsze dwa wiersze. head() bez argumentu pokazuje maksymalnie piec. tail(1) pokazuje ostatni wiersz.

shape jest atrybutem, dlatego nie dodajemy nawiasow. Zwraca tuple (liczba_wierszy, liczba_kolumn), czyli tutaj (4, 6).

columns zawiera nazwy kolumn. dtypes pokazuje typ kazdej kolumny. Kolumny liczbowe w tym przykladzie sa calkowite. Opis typu tekstu moze miec postac str, string albo object, zalezne od wersji Pandas i sposobu utworzenia tabeli.

info() wypisuje podsumowanie: nazwy kolumn, liczbe niepustych wartosci, typy i informacje o pamieci. Wywolujemy df.info(), nie print(df.info()): sama metoda juz drukuje, a zwraca None.

### Statystyki liczbowe

```python
print(df[["amount", "quantity"]].describe())
print(df["amount"].sum())
print(df["amount"].mean())
print(df["amount"].min())
print(df["amount"].max())
```

sum daje 555, mean daje 138.75, min daje 45, a max daje 300.

describe() zbiera kilka statystyk naraz: liczbe niebrakujacych wartosci, srednia, odchylenie standardowe, minimum, kwartyle i maksimum. Tutaj wybieramy tylko kwote i liczbe sztuk. Srednia z identyfikatorow zamowien nie mialaby znaczenia biznesowego.

## 6. Problem: chcemy wybrac jedna lub kilka kolumn

**Problem:** Nie kazda operacja potrzebuje calej tabeli.

**Jak go rozwiazac:** Wybieramy Series albo DataFrame zalezne od sposobu zapisania nazw kolumn.

```python
amounts = df["amount"]
amount_table = df[["amount"]]
selected_columns = df[["order_id", "country", "amount"]]

print(type(amounts).__name__, amounts.shape)
print(type(amount_table).__name__, amount_table.shape)
print(selected_columns)
```

Pierwsze dwa wydruki:

```text
Series (4,)
DataFrame (4, 1)
```

df["amount"] zwraca Series: jedna serie wartosci. df[["amount"]] dostaje liste nazw kolumn i zwraca DataFrame, nawet jesli lista zawiera tylko jedna nazwe.

Dwie pary nawiasow nie oznaczaja dwoch poziomow danych: wewnetrzne nawiasy tworza liste ["amount"], a zewnetrzne wykonuja wybor kolumn z tabeli.

## 7. Problem: chcemy odczytac konkretny wiersz lub komorke

**Problem:** Potrzebujemy wskazac dane po etykiecie albo po pozycji.

**Jak go rozwiazac:** Porownamy loc i iloc na tych samych kolumnach oraz na nazwanym indeksie.

loc wybiera przez etykiete indeksu i nazwe kolumny. iloc wybiera przez pozycje liczone od zera.

```python
print(df.loc[0, "order_id"])
print(df.iloc[0, 0])

print(df.loc[0:2, ["order_id", "amount"]])
print(df[["order_id", "amount"]].iloc[0:2])
```

Oba pojedyncze odczyty zwracaja 1.

loc[0:2] obejmuje etykiety 0, 1 i 2: trzy wiersze. iloc[0:2] obejmuje pozycje 0 i 1: dwa wiersze, tak jak zakres w zwyklej liscie Python. W obu przykladach wybralismy te same kolumny, aby porownac tylko sposob wyboru wierszy.

### Gdy etykiety nie sa liczbami

```python
labeled = df.copy()
labeled.index = ["A", "B", "C", "D"]

print(labeled.loc["A", "amount"])
print(labeled.iloc[0]["amount"])
```

Oba odczyty daja 120. loc korzysta z etykiety A, a iloc z pozycji 0. Po zmianie indeksu loc[0] nie oznaczaloby juz pierwszego wiersza.

copy() tworzy osobna tabele do tego cwiczenia. Oryginalny df nadal ma indeks 0, 1, 2, 3.

## 8. Problem: chcemy wybrac wiersze spelniajace warunek

**Problem:** Interesuja nas tylko wybrane zamowienia, a nie cala tabela.

**Jak go rozwiazac:** Budujemy maske logiczna i przekazujemy ja do loc.

```python
mask = df["amount"] >= 100
print(mask.tolist())

large_orders = df.loc[mask]
print(large_orders[["order_id", "amount"]])
```

Maska to Series zawierajaca True albo False dla kolejnych wierszy. Tutaj daje [True, False, True, False]. Po przekazaniu jej do loc zostaja wiersze oznaczone True: zamowienia 1 i 3.

To dwa osobne kroki: najpierw ustalamy warunek, potem wybieramy pasujace wiersze.

### Kilka warunkow

```python
paid_pl = df.loc[(df["country"] == "PL") & (df["status"] == "paid")]
selected_statuses = df.loc[(df["status"] == "paid") | (df["status"] == "pending")]
known_countries = df.loc[df["country"].isin(["PL", "DE"])]

print(paid_pl["order_id"].tolist())
print(selected_statuses["order_id"].tolist())
print(len(known_countries))
```

Wyniki: [1, 3], [1, 2, 3] oraz 4.

& oznacza, ze oba warunki musza byc prawdziwe. | oznacza, ze wystarczy jeden. Kazdy warunek zapisujemy w nawiasach.

Dla calych Series nie uzywamy and ani or: te operatory oczekuja pojedynczych wartosci logicznych. isin sprawdza, czy wartosc nalezy do podanej listy, i rowniez tworzy maske.

### Indeks po filtrowaniu

```python
filtered = df.loc[df["amount"] >= 100].copy()
print(filtered.index.tolist())

renumbered = filtered.reset_index(drop=True)
print(renumbered.index.tolist())
print(renumbered["order_id"].tolist())
```

Wyniki to [0, 2], [0, 1] i [1, 3].

Filtrowanie zachowuje etykiety indeksu. reset_index(drop=True) nadaje nowy indeks od zera i nie przenosi starego do dodatkowej kolumny. Identyfikatory order_id nie zmieniaja sie.

## 9. Problem: chcemy dodac lub zmienic kolumne

**Problem:** Do kazdego zamowienia potrzebujemy dopisac obliczona wartosc albo kategorie.

**Jak go rozwiazac:** Wykonamy obliczenie na calej kolumnie, potem przypisanie i zmiane przez loc.

Dodamy do kazdej kwoty stala oplate 10 zl za dostawe:

```python
extended = df.copy()
extended["amount_with_delivery"] = extended["amount"] + 10
print(extended[["order_id", "amount", "amount_with_delivery"]])
print("amount_with_delivery" in df.columns)
```

Nowe kwoty to 130, 55, 310 i 100. Ostatni wydruk daje False: dodalismy kolumne do kopii extended, a nie do df.

W instrukcji extended["amount"] + 10 dodawanie dotyczy wszystkich wartosci Series. Nie piszemy osobnego for.

### Kolumna zalezna od warunku

```python
segments = df.copy()
segments["segment"] = "standard"
segments.loc[segments["amount"] >= 100, "segment"] = "high"
print(segments[["order_id", "segment"]])
```

Najpierw kazdy rekord dostaje standard. Potem loc wybiera wiersze z kwota co najmniej 100 i zmienia tylko ich kolumne segment. Zamowienia 1 i 3 maja high.

Przy modyfikacji wybranych wierszy podajemy warunek i kolumne razem w loc. Zapis w rodzaju df[mask]["segment"] = ... nie jest dobrym sposobem zmiany oryginalnej tabeli: pracuje na posrednim wyniku wyboru.

### Opcjonalnie: np.where i np.select

NumPy jest zaleznoscia Pandas. Jego funkcje moga pomoc utworzyc kolumne warunkowa.

```python
import numpy as np

choices = df.copy()
choices["segment"] = np.where(choices["amount"] >= 100, "high", "standard")
choices["tier"] = np.select(
    [choices["amount"] >= 300, choices["amount"] >= 100],
    ["premium", "standard"],
    default="low",
)
print(choices[["order_id", "segment", "tier"]])
```

np.where dostaje warunek, wartosc dla True oraz wartosc dla False. np.select dostaje liste warunkow, odpowiadajace im wyniki i default dla pozostalych wierszy.

W np.select wygrywa pierwszy pasujacy warunek. Dlatego kwote co najmniej 300 sprawdzamy przed kwota co najmniej 100. Wiersz z 300 trafia do premium, a nie standard.

## 10. Problem: chcemy oczyscic teksty w calej kolumnie

**Problem:** Kody krajow maja rozna wielkosc liter i skrajne spacje.

**Jak go rozwiazac:** Uzyjemy .str do metod tekstowych dla kazdej wartosci Series.

Dla jednego napisu znasz strip() i upper(). Dla tekstow w Series korzystamy z .str:

```python
countries = pd.Series([" pl ", "de", " PL"], dtype="string")
normalized = countries.str.strip().str.upper()

print(normalized.tolist())
print(countries.tolist())
```

Pierwszy wynik to ["PL", "DE", "PL"]. Drugi nadal zawiera oryginalne napisy ze spacjami.

.str udostepnia operacje tekstowe dla calej Series. strip usuwa skrajne biale znaki, a upper zamienia litery na wielkie. Wynik zapisujemy w nowej zmiennej; samo wywolanie nie podmienilo countries.

## 11. Problem: chcemy zamienic tekst na liczbe i poznac bledne wartosci

**Problem:** kwoty przyszly jako tekst, a jedna wartosc nie daje sie przeczytac jako liczba.

**Jak go rozwiazac:** najpierw zobaczymy bezpieczne zatrzymanie, potem jawnie rozdzielimy wartosci odczytane i nieodczytane. To dwa rozne sposoby reakcji; wybieramy je swiadomie.

```python
amount_text = pd.Series(["120,50", "0", "", None, "bad"], dtype="string")
normalized_amount_text = amount_text.str.strip().str.replace(",", ".", regex=False)
try:
    pd.to_numeric(normalized_amount_text, errors="raise")
except ValueError:
    print("Nie wszystkie wartosci sa liczbami")
```

str.replace zmienia doslowny przecinek na kropke, bo regex=False wylacza interpretowanie wzorca. errors="raise" zglasza blad dla nieczytelnej wartosci; nie zmienia jej w zero.

W drugim wariancie chcemy zobaczyc, ktore elementy byly nieczytelne:

```python
numeric_amounts = pd.to_numeric(normalized_amount_text, errors="coerce")
readable_amounts = numeric_amounts.loc[numeric_amounts.notna()]
unreadable_text = amount_text.loc[numeric_amounts.isna()]
print(readable_amounts.tolist())
print(unreadable_text.index.tolist())
```

Zostaja liczby 120.5 i 0.0; nieczytelne lub brakujace wartosci maja indeksy [2, 3, 4]. coerce zamienia problem konwersji w brak, dlatego zawsze sprawdzamy wynik maska. Nie stosujemy fillna(0), bo wtedy blad "bad" wygladalby jak prawdziwe zerowe zamowienie.

Ta maska sprawdza mozliwosc odczytu liczby, nie wszystkie reguly biznesowe. Np. nieujemnosc i dopuszczalna dokladnosc kwoty sa osobnymi wymaganiami. W czesci CSV tej lekcji konwerter Decimal kontroluje pelny kontrakt pieniedzy.

### Mapowanie znanych wartosci

Problemem moze byc tez zamiana kodow na opisy:

```python
country_codes = pd.Series(["PL", "DE", "XX"], dtype="string")
country_labels = country_codes.map({"PL": "Polska", "DE": "Niemcy"})
print(country_labels.isna().tolist())
print(country_labels.fillna("Nieznany kraj").tolist())
```

map korzysta ze slownika: dla kazdego kodu szuka odpowiadajacej wartosci. XX nie ma w slowniku, wiec daje brak. Jawny opis "Nieznany kraj" uzupelniamy tylko na potrzeby etykiety; nie dowodzi to poprawnosci kodu zrodlowego.

## 12. Problem: chcemy znalezc i obsluzyc braki danych

**Problem:** None i pusty napis moga wygladac podobnie, ale Pandas rozpoznaje je inaczej.

**Jak go rozwiazac:** Najpierw wykrywamy braki, a potem jawnie wybieramy uzupelnienie albo pominiecie.

Brak wartosci nie jest tym samym co zero ani pusty string.

```python
contacts = pd.DataFrame({
    "customer_id": [10, 11, 12],
    "email": ["anna@example.test", None, ""],
    "country": ["PL", None, "DE"],
})
contacts["email"] = contacts["email"].astype("string")

print(contacts["email"].isna().tolist())
print(contacts.isna().sum())
```

Maska email to [False, True, False]. Pusty napis nie zostal uznany za brak.

None jest znanym z Pythona brakiem wartosci. pd.NA to znacznik brakujacej wartosci Pandas, uzywany m.in. przez typ string. W innych typach mozna spotkac NaN. Do sprawdzania brakow uzywamy isna(), a nie porownywania do None lub do napisu "NaN".

astype("string") jawnie ustawia tekstowy typ kolumny. Nie dopisuje brakujacego adresu i nie sprawdza, czy adres jest poprawny.

### Uzupelnienie albo pominiecie

```python
filled = contacts.copy()
filled["country"] = filled["country"].fillna("UNKNOWN")
print(filled["country"].tolist())

without_missing_email = contacts.dropna(subset=["email"])
print(without_missing_email["customer_id"].tolist())
```

Pierwszy wynik to ["PL", "UNKNOWN", "DE"]. Drugi to [10, 12]: pusty email klienta 12 nadal nie jest brakiem Pandas.

fillna zwraca wartosci z uzupelnionymi brakami. dropna(subset=["email"]) zwraca wiersze bez braku w tej konkretnej kolumnie. Nie zmienia oryginalnej tabeli.

Wartosc domyslna musi wynikac z reguly danych. Brak kwoty nie oznacza automatycznie kwoty zero.

### Gdy pusty email ma tez oznaczac brak

```python
normalized_contacts = contacts.copy()
normalized_contacts["email"] = (
    normalized_contacts["email"].str.strip().replace("", pd.NA)
)
print(normalized_contacts["email"].isna().tolist())
print(normalized_contacts.dropna(subset=["email"])["customer_id"].tolist())
```

Wyniki to [False, True, True] oraz [10]. replace("", pd.NA) zamienia dokladnie pusty napis na znacznik braku, zgodnie z przyjeta teraz regula.

## 13. Problem: chcemy wykryc duplikaty wierszy lub kluczy

**Problem:** Musimy odroznic identyczna kopie od konfliktu dwoch wartosci dla tego samego ID.

**Jak go rozwiazac:** Porownamy duplicated dla wszystkich kolumn i dla wskazanego klucza.

```python
repeated = pd.DataFrame([
    {"order_id": 1, "amount": 120},
    {"order_id": 1, "amount": 120},
    {"order_id": 1, "amount": 999},
])

print(repeated.duplicated().tolist())
print(repeated.duplicated(subset=["order_id"], keep=False).tolist())
print(repeated.drop_duplicates())
```

Pierwsza maska to [False, True, False]. Metoda porownala cale wiersze i oznaczyla powtorzona kopie, pozostawiajac pierwsze wystapienie nieoznaczone.

Druga maska to [True, True, True]. Po wskazaniu subset sprawdzamy tylko klucz order_id. keep=False oznacza wszystkie wystapienia powtarzajacego sie klucza.

duplicated niczego nie usuwa. drop_duplicates() zwraca nowa tabele bez identycznych kopii, domyslnie zachowujac pierwsze wystapienie. W wyniku pozostana dwa wiersze o kwotach 120 i 999: te wiersze nie sa identyczne.

Sam Pandas nie zdecyduje, ktora z dwoch roznych kwot dla tego samego ID jest poprawna. To wymaga osobnej reguly biznesowej.

## 14. Problem: chcemy uporzadkowac wiersze i nazwy kolumn

**Problem:** Potrzebujemy czytelnego porzadku oraz nazw pasujacych do raportu.

**Jak go rozwiazac:** Uzyjemy sort_values i rename, zapisujac wyniki w osobnych tabelach.

```python
sorted_orders = df.sort_values(
    ["country", "amount"],
    ascending=[True, False],
)
print(sorted_orders["order_id"].tolist())

renamed = df.rename(columns={"amount": "order_amount"})
print(renamed.columns.tolist())
print("amount" in df.columns)
```

Kolejnosc zamowien po sortowaniu to [4, 2, 3, 1]. Najpierw country rosnaco: DE przed PL. Wewnatrz kraju amount malejaco: 90 przed 45 oraz 300 przed 120.

rename dostaje slownik: stara nazwa -> nowa nazwa. Zwrocilismy nowa tabele do renamed. Ostatni wydruk jest True, bo df nadal ma oryginalna nazwe amount.

sort_values tez zwraca wynik. Jezeli chcemy go zachowac, przypisujemy go do zmiennej.

## 15. Problem: chcemy policzyc podsumowanie grup

**Problem:** Lista zamowien ma zostac zamieniona w wynik dla kazdego kraju.

**Jak go rozwiazac:** Grupujemy po country i wykonujemy nazwane agregacje.

Chcemy policzyc liczbe zamowien oraz sume i srednia kwot dla kazdego kraju. W tym przykladzie uwzgledniamy wszystkie statusy.

```python
by_country = df.groupby("country", as_index=False).agg(
    orders_count=("order_id", "size"),
    total_amount=("amount", "sum"),
    average_amount=("amount", "mean"),
)
print(by_country.sort_values("country").to_string(index=False))
```

Wynik:

```text
country  orders_count  total_amount  average_amount
     DE             2           135            67.5
     PL             2           420           210.0
```

groupby dzieli wiersze na grupy o tym samym country. agg wykonuje obliczenia w kazdej grupie. Z kilku wierszy powstaje jeden wiersz podsumowania na kraj.

orders_count jest nazwa kolumny wynikowej. Tuple ("order_id", "size") wskazuje kolumne wejsciowa i operacje. size liczy wiersze grupy, sum dodaje kwoty, mean wylicza srednia.

as_index=False pozostawia country jako zwykla kolumne wyniku. Bez tego kraj zostalby indeksem.

### size a count

```python
example_ids = pd.Series([10, None], dtype="Int64")
print(example_ids.size)
print(example_ids.count())
```

Wyniki to 2 i 1. size liczy elementy, a count tylko niebrakujace wartosci. Typ Int64 z wielkim I jest calkowitym typem Pandas dopuszczajacym brak; zwykly int64 nie przechowuje pd.NA.

### Najpierw filtr, potem grupowanie

```python
paid_summary = (
    df.loc[df["status"] == "paid"]
    .groupby("country", as_index=False)
    .agg(orders_count=("order_id", "size"), total_amount=("amount", "sum"))
)
print(paid_summary.to_dict("records"))
```

Wynik zawiera tylko {"country": "PL", "orders_count": 2, "total_amount": 420}. Najpierw odrzucilismy z tego obliczenia pending i cancelled, potem policzylismy grupy.

to_dict("records") zamienia wynik na liste slownikow: jeden slownik dla kazdego wiersza.

## 16. Problem: chcemy policzyc unikalnych klientow i filtrowac grupy

**Problem:** chcemy policzyc nie tylko zamowienia, ale tez unikalnych klientow i odfiltrowac gotowe grupy.

**Jak go rozwiazac:** wykorzystamy mala tabele, w ktorej jeden klient moze zlozyc kilka zamowien. To nowe dane tylko do porownywania grup; tabela df z podstaw pozostaje bez zmian.

```python
analysis_orders = pd.DataFrame([
    {"order_id": 1, "customer_id": 10, "country": "PL", "status": "paid", "amount": 120},
    {"order_id": 2, "customer_id": 10, "country": "PL", "status": "paid", "amount": 180},
    {"order_id": 3, "customer_id": 20, "country": "PL", "status": "paid", "amount": 0},
    {"order_id": 4, "customer_id": 30, "country": "DE", "status": "paid", "amount": 80},
    {"order_id": 5, "customer_id": 30, "country": "DE", "status": "paid", "amount": 200},
    {"order_id": 6, "customer_id": 40, "country": "DE", "status": "pending", "amount": 150},
])
analysis_paid = analysis_orders.loc[analysis_orders["status"] == "paid"].copy()
country_summary = analysis_paid.groupby("country", as_index=False).agg(
    orders_count=("order_id", "size"),
    customers_count=("customer_id", "nunique"),
    total_revenue=("amount", "sum"),
    average_amount=("amount", "mean"),
)
print(country_summary.to_string(index=False))
```

Oczekiwany wynik: DE ma 2 zamowienia, 1 klienta, sume 280 i srednia 140; PL ma 3 zamowienia, 2 klientow, sume 300 i srednia 100. nunique liczy rozne wartosci, a nie wiersze. Ten sam klient nie zostaje policzony drugi raz.

Teraz wybieramy kraje z co najmniej dwoma zamowieniami i suma co najmniej 300:

```python
selected_groups = country_summary.loc[
    (country_summary["orders_count"] >= 2)
    & (country_summary["total_revenue"] >= 300)
].sort_values("total_revenue", ascending=False)
print(selected_groups["country"].tolist())
print(analysis_orders["status"].value_counts().to_dict())
```

Wyniki to ["PL"] oraz {"paid": 5, "pending": 1}. value_counts liczy wystapienia kazdej wartosci. To szybka kontrola zawartosci jednej kolumny.

Filtr przed groupby wybiera zamowienia; filtr po agregacji wybiera juz podsumowane grupy. To odpowiednik roznicy miedzy WHERE i HAVING w SQL.

## 17. Problem: chcemy porownac rekord z jego grupa przez transform

**Problem:** chcemy znalezc zamowienia drozsze niz srednia dla ich kraju, ale zachowac wszystkie pojedyncze rekordy.

**Jak go rozwiazac:** do kazdego zamowienia dopiszemy wynik jego grupy przez transform. Korzystamy z analysis_paid z poprzedniego problemu.

```python
analysis_with_average = analysis_paid.copy()
analysis_with_average["country_average"] = (
    analysis_with_average.groupby("country")["amount"].transform("mean")
)
print(analysis_with_average[["order_id", "country", "amount", "country_average"]])
```

Dla trzech zamowien z PL pojawi sie srednia 100. Dla dwoch z DE bedzie 140. Nadal mamy piec wierszy, a nie dwa.

groupby dzieli na kraje, ["amount"] wybiera kwoty, a transform("mean") liczy srednia i przypisuje ja kazdemu elementowi grupy, zachowujac jego indeks. Dlatego wynik pasuje do wierszy tabeli po lewej stronie przypisania.

```python
above_average = analysis_with_average.loc[
    analysis_with_average["amount"] > analysis_with_average["country_average"]
]
print(above_average["order_id"].tolist())
```

Oczekujemy [1, 2, 5]: 120 i 180 sa wieksze od 100, a 200 jest wieksze od 140.

agg tworzy jeden wiersz podsumowania na grupe. transform w tym przykladzie dopisuje wynik grupy do kazdego zamowienia.

### Udzial zamowienia w sprzedazy kraju

Chcemy tez policzyc, jaka czesc sprzedazy kraju pochodzi z kazdego zamowienia:

```python
shares = analysis_paid.copy()
country_totals = shares.groupby("country")["amount"].transform("sum")
shares["country_share_pct"] = pd.Series(float("nan"), index=shares.index)
positive_total = country_totals > 0
shares.loc[positive_total, "country_share_pct"] = (
    100 * shares.loc[positive_total, "amount"] / country_totals.loc[positive_total]
)
print(shares[["order_id", "country", "country_share_pct"]].round(2))
```

Dla PL kwota 120 daje 40%, 180 daje 60%, a zero daje 0%. Dla DE wyniki to okolo 28.57% i 71.43%.

Kolumna zaczyna od brakow. Wyliczamy udzial tylko tam, gdzie suma kraju jest dodatnia. Gdyby kraj mial same zera, dzielenie przez jego sume nie mialoby sensu i zostawilibysmy brak, a nie wymyslony procent. round(2) tutaj zmienia tylko przygotowany do wydruku wynik; nie podmienia shares.

## 18. Problem: chcemy dopisac informacje z drugiej tabeli

**Problem:** Zamowienia i nazwy klientow znajduja sie w dwoch roznych tabelach.

**Jak go rozwiazac:** Polaczymy je przez wspolny klucz customer_id.

Jedna tabela zawiera zamowienia, druga nazwy klientow. Laczymy je przez customer_id:

```python
customers = pd.DataFrame([
    {"customer_id": 10, "customer_name": "Anna"},
    {"customer_id": 11, "customer_name": "Jan"},
])

joined = df.merge(
    customers,
    on="customer_id",
    how="left",
    validate="many_to_one",
)
print(joined[["order_id", "customer_id", "customer_name"]])
print(joined["customer_name"].isna().sum())
```

Zamowienia 1 i 3 dostana nazwe Anna, zamowienie 2 nazwe Jan, a zamowienie 4 brak nazwy. Ostatni wydruk to 1, bo w customers nie ma klienta 12.

on wskazuje wspolny klucz. how="left" zachowuje wiersze tabeli po lewej stronie, czyli df. Przy braku dopasowania kolumny z prawej strony zawieraja brak.

validate="many_to_one" oznacza: wiele zamowien moze wskazywac tego samego klienta, ale w customers jeden identyfikator musi miec najwyzej jeden wiersz. Jesli prawa tabela powieli klienta, Pandas zglosi blad zamiast pozwolic na niezauwazone pomnozenie wierszy.

| how | Ktore klucze pozostaja? |
| --- | --- |
| left | Z lewej tabeli, wraz z dopasowaniami po prawej. |
| inner | Tylko majace dopasowanie po obu stronach. |
| right | Z prawej tabeli, wraz z dopasowaniami po lewej. |
| outer | Ze wszystkich wierszy obu tabel; przy braku dopasowania beda braki. |

Wybor left nie gwarantuje sam w sobie zachowania liczby wierszy: gdy prawa tabela ma kilka dopasowan do jednego klucza, wynik moze sie powielic. Dlatego sprawdzilismy rodzaj relacji przez validate.

## 19. Problem: chcemy kontrolowac dopasowanie i liczbe wierszy joina

**Problem:** chcemy zobaczyc, co dzieje sie przy braku dopasowania i jak wykryc klienta, ktorego nie ma w tabeli klientow.

**Jak go rozwiazac:** przygotujemy niezalezny dwuwierszowy przyklad. Nie zmieniamy tabeli df z podstaw.

```python
join_orders = pd.DataFrame([
    {"order_id": 101, "customer_id": 10, "amount": 120},
    {"order_id": 102, "customer_id": 99, "amount": 80},
])
join_customers = pd.DataFrame([
    {"customer_id": 10, "customer_name": "Anna"},
    {"customer_id": 20, "customer_name": "Jan"},
])
for how in ["left", "inner", "right", "outer"]:
    example = join_orders.merge(join_customers, on="customer_id", how=how)
    print(how, len(example))
```

Wyniki: left 2, inner 1, right 2, outer 3. Left zachowuje oba zamowienia, inner tylko zamowienie 101. Right zachowuje klientow 10 i 20; Jan nie ma zamowienia. Outer zachowuje tez zamowienie nieznanego klienta 99.

### Skad pochodzi wiersz?

```python
checked_join = join_orders.merge(
    join_customers,
    on="customer_id",
    how="left",
    validate="many_to_one",
    indicator=True,
)
missing_customers = checked_join.loc[checked_join["_merge"] == "left_only"]
print(missing_customers["order_id"].tolist())
```

Wynik to [102]. indicator=True dodaje kolumne _merge. both oznacza dopasowanie po obu stronach, left_only wiersz tylko z lewej, a right_only wiersz tylko z prawej, widoczny np. w outer join.

Wybor left_only to sposob na anti join: szukamy zamowien, dla ktorych nie ma klienta. Nie uznajemy brakujacego klienta za poprawnego tylko dlatego, ze left join zachowal zamowienie.

### Dlaczego join moze pomnozyc wiersze?

```python
duplicated_customers = pd.concat(
    [join_customers, join_customers.iloc[[0]]],
    ignore_index=True,
)
unprotected = join_orders.merge(duplicated_customers, on="customer_id", how="left")
print(len(unprotected))
try:
    join_orders.merge(
        duplicated_customers, on="customer_id", how="left", validate="many_to_one"
    )
except pd.errors.MergeError:
    print("Klient ma wiecej niz jeden wiersz")
```

Wynik bez kontroli ma 3 wiersze: zamowienie 101 dopasowalo sie do dwoch kopii klienta 10. validate="many_to_one" zatrzymuje taka sytuacje. pd.errors.MergeError jest wyjatkiem dotyczacym niepoprawnego laczenia.

W tym przykladzie concat dolacza identyczny wiersz, aby celowo przygotowac blad. Szczegolowo przejdziemy przez concat w kolejnym problemie.

### Dwie kolumny o tej samej nazwie

```python
delivery = pd.DataFrame({"customer_id": [10], "country": ["PL"]})
profiles = pd.DataFrame({"customer_id": [10], "country": ["DE"]})
countries_joined = delivery.merge(
    profiles, on="customer_id", suffixes=("_delivery", "_profile")
)
print(countries_joined.columns.tolist())
```

Otrzymujemy customer_id, country_delivery i country_profile. suffixes nadaje koncowki nazwom nakladajacych sie kolumn. Nie wybiera za nas, ktory kraj jest wlasciwy: adres dostawy i kraj profilu moga znaczyc cos innego.

### Gdy klucze maja rozne nazwy

```python
profiles_with_id = join_customers.rename(columns={"customer_id": "id"})
different_keys = join_orders.merge(
    profiles_with_id,
    left_on="customer_id",
    right_on="id",
    how="left",
    validate="many_to_one",
)
print(different_keys.loc[different_keys["order_id"] == 101, "customer_name"].tolist())
```

Wynik to ["Anna"]. left_on wskazuje klucz w lewej tabeli, a right_on odpowiadajacy mu klucz w prawej. Klucze w naszych przykladach sa wypelnione; brakujace identyfikatory sprawdzamy przed laczeniem, zamiast polegac na przypadkowym dopasowaniu brakow.

## 20. Problem: chcemy dolaczyc wiersze z kilku tabel

**Problem:** mamy dwa zbiory zamowien o tych samych kolumnach i chcemy zrobic z nich jedna tabele.

**Jak go rozwiazac:** dolaczymy wiersze przez concat. Nie szukamy par przez customer_id, tylko ustawiamy jeden zbior pod drugim.

```python
first_batch = pd.DataFrame([
    {"order_id": 201, "amount": 120},
    {"order_id": 202, "amount": 80},
])
second_batch = pd.DataFrame([
    {"order_id": 203, "amount": 200},
])
combined_batches = pd.concat([first_batch, second_batch], ignore_index=True)
print(combined_batches.to_dict("records"))
print(combined_batches.index.tolist())
```

Wynik ma trzy zamowienia [201, 202, 203] oraz indeks [0, 1, 2]. concat dostaje liste tabel, a ignore_index=True tworzy nowy indeks dla wspolnego wyniku.

merge dopasowuje wiersze wedlug kluczy. concat w tym zastosowaniu dolacza wiersze. concat nie usuwa duplikatow i nie sprawdza automatycznie, czy zamowienie bylo juz wczesniej dostarczone.

Domyslne axis=0 oznacza dolaczanie wierszy. Przy axis=1 Pandas zestawia kolumny wedlug etykiet indeksu; nie jest to zamiennik joina po customer_id. Gdy dostawy maja inne kolumny, trzeba uzgodnic schemat, bo domyslny concat moze utworzyc brakujace wartosci.

## 21. Problem: chcemy miesiace w wierszach i kraje w kolumnach

**Problem:** firma chce miesiace w wierszach, kraje w kolumnach i sume kwot paid w komorkach.

**Jak go rozwiazac:** wykorzystamy nowe, male dane miesieczne. sales_month jest gotowym tekstem miesiaca; nie parsujemy tu dat.

```python
monthly_orders = pd.DataFrame([
    {"order_id": 1, "sales_month": "2026-01", "country": "PL", "status": "paid", "amount": 120},
    {"order_id": 2, "sales_month": "2026-01", "country": "PL", "status": "paid", "amount": 180},
    {"order_id": 3, "sales_month": "2026-01", "country": "DE", "status": "paid", "amount": 80},
    {"order_id": 4, "sales_month": "2026-02", "country": "PL", "status": "paid", "amount": 200},
    {"order_id": 5, "sales_month": "2026-02", "country": "DE", "status": "pending", "amount": 150},
    {"order_id": 6, "sales_month": "2026-02", "country": "CZ", "status": "paid", "amount": 0},
])
monthly_paid = monthly_orders.loc[monthly_orders["status"] == "paid"].copy()
monthly_report = monthly_paid.pivot_table(
    index="sales_month",
    columns="country",
    values="amount",
    aggfunc="sum",
    fill_value=0,
)
print(monthly_report)
```

```text
country      CZ  DE   PL
sales_month
2026-01       0  80  300
2026-02       0   0  200
```

index wybiera miesiac jako etykiete wiersza. columns sprawia, ze wartosci CZ, DE i PL staja sie nazwami kolumn. values wskazuje kwoty, a aggfunc="sum" dodaje zamowienia trafiajace do tej samej pary miesiac-kraj. Dlatego styczen i PL daje 120 + 180 = 300.

fill_value=0 uzupelnia brak kombinacji w wyniku. Nie naprawia brakujacej kwoty w zamowieniu. W lutym nie ma paid z DE, dlatego suma jest zerowa. CZ w lutym ma prawdziwe paid o kwocie zero; do rozroznienia tych przypadkow potrzebny jest licznik zamowien.

```python
monthly_count = monthly_paid.pivot_table(
    index="sales_month", columns="country", values="order_id",
    aggfunc="count", fill_value=0,
)
print(monthly_count.loc["2026-02", "CZ"])
print(monthly_report.loc["2026-01", "PL"])
```

Wyniki to 1 oraz 300. country nad wydrukiem jest nazwa osi kolumn, a sales_month nazwa indeksu; to nie dodatkowe rekordy.

### Co zmienilo sie w grain?

Na wejsciu jeden wiersz oznaczal zamowienie. W wyniku jeden wiersz opisuje miesiac, a kazda komorka kraj-miesiac zawiera podsumowanie. Nie odtworzymy juz z samego 300 kwot 120 i 180.

Szczegoly stracilismy przez agregacje. Samo przestawienie juz policzonych sum nie musialoby ponownie agregowac. Uklad szeroki sluzy tutaj porownaniu krajow obok siebie; groupby tez policzyloby sumy, ale pokazaloby kraj jako wartosc w wierszu.

pivot bez slowa table nie wykonuje agregacji i wymaga jednej wartosci dla kazdej pary kluczy. Nasze dwa zamowienia PL w styczniu wymagaja pivot_table z okreslona agregacja.

## 22. Problem: chcemy sume miesiaca i zwykla kolumne zamiast indeksu

**Problem:** chcemy dodac sume miesiaca i znowu miec sales_month jako zwykla kolumne.

**Jak go rozwiazac:** suma w poziomie to sum(axis=1). Wykorzystamy niezmieniony monthly_report jako zrodlo, zeby nie doliczyc poprzedniej kolumny sumy przy ponownym uruchomieniu.

```python
monthly_with_total = monthly_report.copy()
monthly_with_total["total_revenue"] = monthly_report.sum(axis=1)
monthly_flat = monthly_with_total.reset_index()
print(monthly_flat.to_string(index=False))
```

Styczen ma total_revenue 380, luty 200. axis=1 przechodzi przez kolumny w danym wierszu; axis=0 sumowaloby w dol kazdej kolumny.

reset_index() przenosi miesiac z indeksu do kolumny sales_month i tworzy indeks 0, 1. Nie uzywamy tutaj drop=True, bo usuneloby etykiety miesiecy zamiast zachowac je w kolumnie.

Suma jest dodana do kopii, natomiast podstawowy monthly_report nadal ma tylko CZ, DE i PL. Mozna ponownie wykonac ten blok bez podwojenia przychodu.

## 23. Problem: chcemy zamienic szeroki raport na dluga tabele

**Problem:** otrzymalismy szeroki raport z kolumnami krajow, ale potrzebujemy zwyklej tabeli: miesiac, kraj, przychod.

**Jak go rozwiazac:** melt przeniesie nazwy wybranych kolumn do wartosci w jednej kolumnie.

```python
monthly_long = monthly_flat[["sales_month", "CZ", "DE", "PL"]].melt(
    id_vars=["sales_month"],
    value_vars=["CZ", "DE", "PL"],
    var_name="country",
    value_name="total_revenue",
).sort_values(["sales_month", "country"], ignore_index=True)
print(monthly_long.to_string(index=False))
```

Wynik ma szesc wierszy: po trzy kraje dla kazdego z dwoch miesiecy. Dla stycznia przychody CZ/DE/PL wynosza 0/80/300, a dla lutego 0/0/200.

id_vars to kolumny identyfikujace wiersz, ktore zachowujemy. value_vars to kolumny do przestawienia. var_name nadaje nazwe kolumnie przechowujacej dawne naglowki, a value_name kolumnie z ich wartosciami.

Przed melt wybieramy tylko miesiac i kolumny krajow. Pomijamy dotychczasowe total_revenue, bo jest suma wszystkich krajow, a nie kolejnym krajem. Dzieki temu ta nazwa jest tez wolna dla nowej kolumny wyniku. Dolaczenie sumy jako kraju podwoiloby sprzedaz przy dalszym sumowaniu.

melt zmienia uklad i powtarza miesiac przy kolejnych krajach. Mamy teraz takze kombinacje uzupelnione zerami przez fill_value, a nie tylko grupy rzeczywiscie obecne na wejsciu. Nie odtwarza to pojedynczych zamowien sprzed agregacji: otrzymalismy podsumowania miesiac-kraj, nie oryginalne order_id.

## 24. Problem: chcemy odczytac i zapisac mala tabele CSV

**Problem:** Chcemy zobaczyc, jak DataFrame wspolpracuje z tekstowym formatem pliku.

**Jak go rozwiazac:** Uzyjemy StringIO oraz read_csv i to_csv, bez organizowania jeszcze projektu.

Znamy juz CSV jako tekst z kolumnami. Tutaj nie potrzebujemy osobnego pliku, aby zobaczyc API Pandas:

```python
from io import StringIO

csv_source = StringIO("order_id;amount\n1;120\n2;45\n")
csv_table = pd.read_csv(
    csv_source,
    sep=";",
    dtype={"order_id": "string", "amount": "int64"},
)
print(csv_table.shape)

csv_text = df[["order_id", "amount"]].to_csv(index=False, sep=";")
print(csv_text)
```

StringIO udostepnia napis tak, jakby byl otwartym plikiem tekstowym. read_csv tworzy z niego DataFrame. sep podaje separator, a dtype okresla typ konkretnych kolumn. Pierwszy wynik to (2, 2).

to_csv zwraca tutaj tekst, poniewaz nie podalismy sciezki. index=False pomija indeks wierszy: zapisujemy kolumny order_id i amount, nie dodatkowe 0, 1, 2, 3.

## 25. Problem: chcemy rozumiec roznice miedzy Pandas a Polars

**Problem:** Te same dane mozna przetwarzac dwiema bibliotekami o innym sposobie zapisu.

**Jak go rozwiazac:** Porownamy te same male operacje i wyjasnimy tryb lazy.

Polars to inna biblioteka do pracy z tabelami. Nie jest dodatkiem do Pandas. Obie potrafia wybierac kolumny, filtrowac, grupowac i laczyc dane, ale ich sposob zapisu jest inny.

Zainstaluj Polars w tym samym srodowisku:

```powershell
python -m pip install polars
```

Porownajmy te same dane i to samo pytanie: ktore zamowienia maja kwote co najmniej 100?

```python
import polars as pl

df_pd = pd.DataFrame(orders)
df_pl = pl.DataFrame(orders)

pandas_result = df_pd.loc[df_pd["amount"] >= 100, ["order_id", "amount"]]
polars_result = df_pl.filter(pl.col("amount") >= 100).select("order_id", "amount")

print(pandas_result.to_dict("records"))
print(polars_result.to_dicts())
```

Oba wyniki to lista dwoch rekordow: zamowienie 1 z kwota 120 oraz zamowienie 3 z kwota 300.

W Pandas df_pd["amount"] pobiera Series, a porownanie daje maske. W Polars pl.col("amount") jest wyrazeniem: opisuje kolumne, na ktorej silnik ma wykonac operacje. filter stosuje warunek, a select wybiera kolumny.

### Dodanie kolumny w obu bibliotekach

```python
pandas_added = df_pd.copy()
pandas_added["amount_with_delivery"] = pandas_added["amount"] + 10

polars_added = df_pl.with_columns(
    (pl.col("amount") + 10).alias("amount_with_delivery")
)

print(pandas_added["amount_with_delivery"].tolist())
print(polars_added["amount_with_delivery"].to_list())
```

Oba wydruki daja [130, 55, 310, 100]. W tym zapisie Pandas zmienia utworzona kopie przez przypisanie. with_columns w Polars zwraca nowa tabele, a alias nadaje nazwe obliczonej kolumnie.

### Najwazniejsze roznice

| Obszar | Pandas | Polars |
| --- | --- | --- |
| Indeks wierszy | Ma etykiety indeksu; loc i iloc znacza co innego. | Nie ma odpowiednika automatycznego indeksu etykiet Pandas. ID zachowujemy jako zwykle kolumny. |
| Wybor i obliczenia | Czesto korzystamy z Series, masek i loc. | Czesto budujemy wyrazenia przez pl.col, select i with_columns. |
| Wykonanie | Zwykle operacje DataFrame wykonuja sie od razu. | Ma tryb wykonywany od razu oraz tryb lazy, ktory buduje plan obliczen. |
| Braki | W zaleznosci od typu wystepuja m.in. pd.NA, NaN i NaT. | Braki null i zmiennoprzecinkowe NaN sa odrebnymi przypadkami. |
| Wydajnosc | Zalezy od operacji, typow i wielkosci danych. | Moze korzystac m.in. z optymalizacji planu lazy i rownoleglego wykonania; nie ma gwarancji przewagi w kazdym zadaniu. |

NaT oznacza brak daty lub czasu w Pandas. W tej lekcji nie potrzebowalismy kolumn czasowych, ale warto rozpoznawac ten zapis.

### Lazy: opis operacji przed wykonaniem

```python
query = (
    df_pl.lazy()
    .filter(pl.col("amount") >= 100)
    .select("order_id", "amount")
)
lazy_result = query.collect()
print(lazy_result.to_dicts())
```

lazy() przechodzi z gotowej tabeli do budowania planu. Kolejne wywolania opisuja operacje. collect() wykonuje plan i zwraca wynik. Dostajemy te same dwa zamowienia.

To roznica sposobu wykonania, nie nowy rodzaj wyniku biznesowego. Samo uzycie lazy nie sprawia, ze kazde zadanie zmiesci sie w dowolnie malej pamieci.

## 26. Problem: chcemy odczytac CSV i ustalic jawne reguly danych

**Problem:** znamy juz operacje na malych tabelach. Chcemy zastosowac je do dwoch plikow CSV i przygotowac projekt, ktory bedzie rozwijany w kolejnych lekcjach.

**Jak go rozwiazac:** teraz przechodzimy z konsoli do osobnego projektu commerce_pipeline. Czesc podstawowa powyzej nie wymagala tego projektu; do nastepnej lekcji o datach potrzebny bedzie stan z konca tej praktyki.

Utworz katalog projektu z glownym main.py oraz katalogi commerce_pipeline/ i data/raw/. W pakiecie commerce_pipeline utworz pusty __init__.py. Nazwy modulu piszemy malymi literami z podkresleniami. Pliki CSV sa danymi, nie modulami do importowania.

Skopiuj [orders.csv](../materialy/dane/orders.csv) oraz [customers.csv](../materialy/dane/customers.csv) do data/raw/. To inny, pietnastowierszowy zestaw niz male przyklady z pierwszej czesci. Nie poprawiaj jego bledow recznie.

```text
commerce_pipeline/
    main.py
    commerce_pipeline/
        __init__.py
        ingestion.py
        schemas.py
        transformations.py
        pipeline.py
    data/
        raw/
            orders.csv
            customers.csv
```

Wszystkie sciezki ponizej sa wzgledem katalogu z main.py. Kazdy blok oznaczony file to pelna zawartosc danego pliku; append to funkcja dopisywana na jego koncu. Bloki context: project sa do konsoli Pythona otwartej w tym projekcie.

### Najpierw zwykly odczyt

Utworz commerce_pipeline/ingestion.py. Ta pierwsza wersja tylko czyta tekstowe pola i dodaje numer rekordu:

```python
# file: commerce_pipeline/ingestion.py
from pathlib import Path

import pandas as pd


def read_orders(path: Path) -> pd.DataFrame:
    frame = pd.read_csv(path, sep=";", dtype="string", keep_default_na=False)
    frame["record_number"] = pd.Series(range(1, len(frame) + 1), dtype="int64")
    return frame


def read_customers(path: Path) -> pd.DataFrame:
    return pd.read_csv(path, sep=";", dtype="string", keep_default_na=False)
```

Sprawdz pierwszy odczyt w konsoli:

```python
# context: project
from pathlib import Path
from commerce_pipeline.ingestion import read_orders, read_customers

raw_preview = read_orders(Path("data/raw/orders.csv"))
customer_preview = read_customers(Path("data/raw/customers.csv"))
print(raw_preview.shape)
print(customer_preview.shape)
print(raw_preview.head(3).to_string(index=False))
print(raw_preview.loc[0, "status"])
```

Oczekujemy (15, 6) dla zamowien, (4, 3) dla klientow i oryginalnego statusu " PAID " ze spacjami. Szosta kolumna zamowien to dodany record_number: numer sparsowanego rekordu po naglowku, liczony od 1. Nie musi odpowiadac fizycznej linii pliku, bo pole CSV moze miec nowa linie wewnatrz cudzyslowow.

### Potem kontrola formatu

Samo read_csv nie sprawdza wszystkich naszych wymagan. Zbyt krotki rekord moze zostac uzupelniony brakiem; my chcemy zatrzymac dostawe o niewlasciwym formacie.

W schemas.py zapisujemy dozwolone kolumny, a w ingestion.py kontrolujemy naglowek i szerokosc rekordow przed utworzeniem tabeli:

```python
# file: commerce_pipeline/schemas.py
ORDER_COLUMNS = ["order_id", "customer_id", "status", "amount", "ordered_at"]
CUSTOMER_COLUMNS = ["customer_id", "customer_name", "country"]
```

Zastap ingestion.py ponizszym pelnym modulem:

```python
# file: commerce_pipeline/ingestion.py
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

with zamyka plik rowniez po bledzie. Path zapewnia obiekt sciezki, encoding="utf-8-sig" obsluguje tekst UTF-8 z opcjonalnym BOM, a newline="" pozostawia rozpoznawanie granic rekordow parserowi CSV.

csv.reader kontroluje rekordy i cudzyslowy; sprawdzamy tez dokladna liste kolumn, liczbe pol oraz znak NUL. StringIO przekazuje te sama odczytana zawartosc do obu parserow. Pandas tworzy potem DataFrame z dtype="string" i keep_default_na=False. Puste napisy oraz doslowne NaN pozostaja tekstem do pozniejszej oceny.

To kod dla pliku mieszczacego sie w pamieci. Bledny format calego CSV daje ValueError. Blad wartosci w poprawnie zbudowanym rekordzie rozdzielimy osobno na poprawne dane i odrzuty.

Po zamianie modulu zamknij i otworz konsole Python, aby ponowny import pobral nowy kod. Powtorz podglad: liczba rekordow ma pozostac taka sama.

### Reguly tej dostawy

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

## 27. Problem: chcemy zachowac kolumny i typy takze dla pustych wynikow

**Problem:** Pusta lista nie wystarcza do odtworzenia kontraktu kolumn.

**Jak go rozwiazac:** Utworzymy wspolne stale i helpery budujace typowane DataFrame.

Schemat okresla nazwy, kolejnosc i typy kolumn. Nawet gdy wszystkie
zamowienia odrzucimy, nastepna funkcja musi dostac tabele o znanym ukladzie.
Kwoty w groszach i liczniki beda typu int64: to liczby calkowite o zakresie
od -2**63 do 2**63 - 1. Pola tekstowe beda miec typ Pandas string.
Metoda astype zmienia typ kolumny; bledna konwersja zglasza wyjatek.

Zastap cala zawartosc `commerce_pipeline/schemas.py` ponizszym modulem.
Zawiera dotychczasowe stale i nowe narzedzia budowania tabel.

```python
# file: commerce_pipeline/schemas.py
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
# context: project
from commerce_pipeline.schemas import REPORT_COLUMNS, typed_frame

empty_report = typed_frame([], REPORT_COLUMNS)
print(empty_report.shape)
print(empty_report.dtypes.to_dict())
```

Oczekujemy `(0, 3)`: zero wierszy i trzy kolumny. country ma typ string,
a oba pola liczbowe int64. Sposob wyswietlania nazw typow moze zalezec od wersji
Pandas. Do terminala wroc przez `exit()`.

## 28. Problem: chcemy walidowac tekst, ID i dokladne kwoty

**Problem:** Tekst z CSV nie jest jeszcze poprawnym ID ani kwota.

**Jak go rozwiazac:** Sprawdzamy pojedyncze wartosci; kwoty przeliczamy dokladnie na grosze.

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
# file: commerce_pipeline/transformations.py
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
# context: project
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

### Kwota: tekst PLN na calkowite grosze

Decimal reprezentuje liczbe dziesietna utworzona bezposrednio z tekstu.
To pozwala zachowac dokladnie np. 120.50 zamiast przechodzic przez float,
ktory nie potrafi dokladnie zapisac wielu ulamkow dziesietnych.
Konwerter bedzie zwracal int: '120,50' da 12050, '1.000' da 100,
a '1.001' zglosi ValueError, bo ulamek grosza jest niedozwolony.

Najpierw zobacz reprezentacje Decimal w konsoli. Ten przyklad niczego
nie dopisuje do transformations.py:

```python
# context: project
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

### Dokladny konwerter i jego zabezpieczenia

Konwerter najpierw sprawdzi zapis i zakres, potem policzy grosze z cyfr
i wykladnika. Dzieki temu zadna operacja Decimal nie zaokragli ulamka
grosza przy ograniczonej precyzji obliczen. To funkcja pomocnicza:
pozniejsze operacje Pandas beda korzystac z jej wyniku typu int.

Dopisz ponizsza kompletna funkcje na koncu
`commerce_pipeline/transformations.py`. Korzysta z importow z poczatku transformations.py.

```python
# append: commerce_pipeline/transformations.py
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
# context: project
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

## 29. Problem: chcemy rozdzielic poprawne rekordy od odrzuconych

**Problem:** Jedna niepoprawna kwota nie powinna ukryc pozostalych poprawnych rekordow.

**Jak go rozwiazac:** Dla kazdego zamowienia tworzymy oczyszczony rekord albo odrzut z przyczyna i numerem pochodzenia.

Normalizacja tekstu moze dzialac na calej Series: str.strip, str.lower.
To styl kolumnowy: jedna operacja opisuje wszystkie wartosci kolumny.

map wywoluje podana funkcje dla kazdej wartosci Series. W konsoli Pythona
projektu uruchom samodzielny przyklad na czterech poprawnych kwotach:

```python
# context: project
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
# context: project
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
# append: commerce_pipeline/transformations.py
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
# context: project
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

## 30. Problem: chcemy dolaczyc tylko jednoznacznych klientow

**Problem:** Polaczenie moze zgubic zamowienie lub pomnozyc je przez duplikat klienta.

**Jak go rozwiazac:** Sprawdzamy wymiar i wykonujemy left merge z kontrola relacji oraz wykrywaniem sierot.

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
# context: project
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
# append: commerce_pipeline/transformations.py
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
# context: project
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

## 31. Problem: chcemy policzyc raport kraju na zatwierdzonych danych

**Problem:** Chcemy zliczyc i zsumowac tylko poprawne paid, nie wszystkie wczytane teksty.

**Jak go rozwiazac:** Filtrujemy status, sprawdzamy bezpieczny zakres sumy i wykonujemy nazwane agregacje.

Grupowanie zbiera wiersze o tej samej wartosci, np. kraju. Agregacja
zamienia kazda grupe w podsumowanie: liczbe wierszy i sume kwot.
groupby wybiera klucz grupowania, a agg opisuje obliczenia.
as_index=False pozostawia kraj jako zwykla kolumne wyniku.

W konsoli Pythona tworzymy trzy poprawne, oplacone zamowienia:

```python
# context: project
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
# append: commerce_pipeline/transformations.py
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
# context: project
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

## 32. Problem: chcemy polaczyc etapy bez logiki biznesowej w main.py

**Problem:** Odczyt, walidacja i raport musza wykonac sie w ustalonej kolejnosci.

**Jak go rozwiazac:** Funkcja przebiegu w pipeline.py wywoluje znane etapy, a main.py tylko uruchamia te funkcje.

Utworz plik `commerce_pipeline/pipeline.py` z ponizszym kodem.
Funkcje przetwarzajace dane pozostaja w swoich modulach. Nie dopisuj ich do main.py.
run_lesson laczy odczyt, normalizacje, polaczenie tabel i raport.
Sciezki dotycza katalogu projektu z main.py, przygotowanego w problemie 26.

```python
# file: commerce_pipeline/pipeline.py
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
# file: main.py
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

## 33. Problem: chcemy sprawdzic puste i bledne dostawy

**Problem:** Poprawny podstawowy plik nie pokazuje, jak kod zachowa sie przy braku danych lub bledzie.

**Jak go rozwiazac:** Wykonamy male, odtwarzalne proby z okreslonym wynikiem, bez zmieniania plikow raw.

Proby wykonujemy na kopiach tabel w pamieci; pliki data/raw pozostaja
bez zmian. assert przerywa probe, gdy oczekiwany warunek jest falszywy.

### Puste wejscie i brak oplaconych zamowien

W nowej konsoli Pythona projektu wykonaj caly blok:

```python
# context: project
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

### Bledny rekord nie przerywa sprawdzania nastepnych

W nowej konsoli Pythona projektu wykonaj caly blok:

```python
# context: project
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

### Wadliwa tabela klientow zatrzymuje caly etap

W nowej konsoli Pythona projektu wykonaj caly blok:

```python
# context: project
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

### Jak szukac przyczyny zlego wyniku

Jesli przychod jest za duzy, sprawdz duplikaty i liczbe dopasowan w join,
a nie tylko funkcje sumujaca.
Jesli raport nie zawiera UNKNOWN, sprawdz, czy nie odfiltrowano kwoty 0.
Jesli join nie znajduje klienta, porownaj repr obu kluczy oraz ich typy.
Nie zamieniaj wszystkich ID na int: mogloby to scalic 001 z 1.
Blad konwersji int64 przy pustej tabeli wskazuje na niewlasciwy schemat.
Ujemny przychod lub dziwny wynik sumy moze oznaczac przepelnienie
albo obejscie walidatora przez innego wywolujacego.

Wykonaj [zadanie praktyczne](../zadania/01_pandas.md).
Wynikiem tego etapu sa tabele w pamieci i ich wydruk w terminalu.
ordered_at pozostaje surowym tekstem.

## Podsumowanie: jak wybierac operacje

| Potrzeba | Operacja |
| --- | --- |
| Wybrac wiersze | maska i loc |
| Zmienic lub dodac kolumne | przypisanie, loc, operacje Series |
| Wykryc braki | isna, notna |
| Zmienic zapis wartosci | .str, to_numeric, map |
| Znalezc powtorzenia | duplicated |
| Podsumowac grupy | groupby i agg |
| Dopisac wynik grupy do kazdego rekordu | groupby i transform |
| Dopasowac dane z dwoch tabel | merge |
| Dolaczyc kolejne wiersze | concat |
| Pokazac grupy w macierzy | pivot_table |
| Zamienic kolumny raportu w wartosci | melt |

Po czesci CSV projekt ma 8 poprawnych i 7 odrzuconych zamowien, 6 paid oraz 44050 groszy przychodu. Data ordered_at pozostaje jeszcze tekstem. Nastepna lekcja dolaczy parsowanie dat, dlatego jej wynik kontrolny bedzie inny.

## Dokumentacja

- [Pandas: podstawy tabel](https://pandas.pydata.org/docs/getting_started/intro_tutorials/01_table_oriented.html).
- [Wybor danych](https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data.html).
- [Konwersje liczbowe](https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html).
- [Grupowanie i transform](https://pandas.pydata.org/docs/user_guide/groupby.html).
- [Laczenie tabel](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html).
- [Concat](https://pandas.pydata.org/docs/reference/api/pandas.concat.html).
- [Tabele przestawne](https://pandas.pydata.org/docs/reference/api/pandas.pivot_table.html).
- [Melt](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.melt.html).
- [Roznice Polars i Pandas](https://docs.pola.rs/user-guide/migration/pandas/).

