# 01. Pandas od podstaw: male tabele i proste operacje

[Zadania do lekcji](../zadania/01_pandas_wprowadzenie.md)

## 1. Czym jest Pandas i po co go uzywamy?

Pandas to biblioteka Pythona do pracy z danymi w tabelach. Pozwala wybrac kolumny, odfiltrowac wiersze, policzyc sumy i polaczyc dwie tabele.

Znasz juz liste slownikow. Jeden slownik moze oznaczac zamowienie, a lista wiele zamowien. Z takiej listy Pandas potrafi zbudowac tabele. Zamiast samodzielnie przechodzic petla po kazdym rekordzie, wiele operacji zapisujemy dla calej kolumny.

Tabela Pandas nazywa sie **DataFrame**. Jest przechowywana w pamieci uruchomionego programu. Nie jest tabela w bazie: samo utworzenie DataFrame nie zapisuje danych na dysku.

W tej lekcji pracujemy na kilku wierszach zapisanych bezposrednio w kodzie. Kazdy przyklad pokazuje konkretna operacje i jej wynik.

## 2. Przygotowanie i sposob pracy

Wybierz srodowisko projektu i zainstaluj Pandas:

```powershell
python -m pip install pandas
python -c "import pandas as pd; print(pd.__version__)"
```

Pierwsze polecenie instaluje biblioteke dla uzywanego interpretera. Drugie sprawdza import i wypisuje wersje.

Przyklady wykonuj kolejno w jednej konsoli Python. Mozesz tez dopisywac je do jednego pliku pandas_basics.py i uruchamiac ten plik. Wspolna tabela df zostanie utworzona w sekcji 4 i bedzie uzywana do konca lekcji.

Import zapisujemy tak:

```python
import pandas as pd
```

pandas to nazwa biblioteki, a pd to jej krotki alias. Dlatego tworzymy pd.DataFrame, a nie samodzielne DataFrame. Alias nie zmienia dzialania biblioteki.

## 3. Series: jedna kolumna z etykietami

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

## 4. DataFrame: tabela z wierszami i kolumnami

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

## 5. Pierwszy podglad tabeli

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

## 6. Wybor jednej lub kilku kolumn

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

## 7. loc i iloc: etykieta a pozycja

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

## 8. Filtrowanie: warunek tworzy maske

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

## 9. Operacje na calych kolumnach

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

## 10. Operacje tekstowe przez .str

Dla jednego napisu znasz strip() i upper(). Dla tekstow w Series korzystamy z .str:

```python
countries = pd.Series([" pl ", "de", " PL"], dtype="string")
normalized = countries.str.strip().str.upper()

print(normalized.tolist())
print(countries.tolist())
```

Pierwszy wynik to ["PL", "DE", "PL"]. Drugi nadal zawiera oryginalne napisy ze spacjami.

.str udostepnia operacje tekstowe dla calej Series. strip usuwa skrajne biale znaki, a upper zamienia litery na wielkie. Wynik zapisujemy w nowej zmiennej; samo wywolanie nie podmienilo countries.

## 11. Braki danych: None, pd.NA i pusty tekst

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

## 12. Duplikaty: cale wiersze a identyfikatory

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

## 13. Sortowanie i zmiana nazw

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

## 14. Grupowanie i agregacje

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

## 15. Laczenie dwoch tabel przez merge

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

## 16. Krotki odczyt i zapis CSV w pamieci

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

## 17. Czym Pandas rozni sie od Polars?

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

## 18. Co juz potrafimy?

Potrafimy utworzyc tabele z listy slownikow, obejrzec jej strukture, wybrac kolumny i wiersze, obsluzyc braki, znalezc duplikaty, dodac kolumne, zgrupowac dane i wykonac join. Znamy tez podstawowa roznice miedzy zapisem Pandas i Polars.

W nastepnej lekcji uzyjemy tych operacji podczas pracy z dostarczonymi plikami zamowien.

## Dokumentacja

- [Pandas: Series i DataFrame](https://pandas.pydata.org/docs/getting_started/intro_tutorials/01_table_oriented.html).
- [Pandas: wybor kolumn i wierszy](https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data.html).
- [Pandas: grupowanie](https://pandas.pydata.org/docs/user_guide/groupby.html).
- [Polars: roznice wzgledem Pandas](https://docs.pola.rs/user-guide/migration/pandas/).
- [Polars: tryb lazy](https://docs.pola.rs/user-guide/concepts/lazy-api/).

