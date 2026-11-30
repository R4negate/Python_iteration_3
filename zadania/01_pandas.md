# 01. Zadania: Pandas od kolumny do raportu biznesowego

[Powrot do lekcji](../teoria/01_pandas.md)

Zestaw zawiera 40 zadan:

- A: 5 zadan na pojedynczej kolumnie DataFrame.
- B: 25 zadan na tabelach, od wyboru danych do joinow i pivotow.
- C: 10 samodzielnych zadan biznesowych z danymi wejsciowymi i wymaganiami raportu.

Odpowiedzia jest kod Python oraz wyniki jego dzialania. Nie przygotowuj opisow slownych. Kazde zadanie rozwiazuj niezaleznie; nie zmieniaj tabel wejsciowych ani nie korzystaj z wyniku poprzedniego zadania, chyba ze polecenie wyraznie na to pozwala.

W kazdym pliku z rozwiazaniem dodaj import:

```python
import pandas as pd
```

Kwoty w kolumnach z koncowka _grosze sa calkowitymi liczbami groszy, a nie zlotych. Nie zamieniaj ich na float. Procenty pokazuj w skali 0-100 i zaokraglaj dopiero w wyniku do dwoch miejsc. Brak danych nie jest automatycznie zerem.

## A. Pojedyncza kolumna DataFrame: zadania 001-005

### Zadanie 001. Z kolumny do Series i listy

```python
df = pd.DataFrame({"amount": [120, 0, 250, 80]})
```

Pobierz amount raz jako Series, a raz jako jednokolumnowy DataFrame. Wypisz typ obu wynikow, ich ksztalt oraz zwykla liste wartosci z kolumny. Zachowaj zero i kolejnosc danych.

### Zadanie 002. Wybor wartosci spelniajacych warunek

```python
df = pd.DataFrame({"amount": [120, 0, 250, 80, 100]})
```

Utworz maske wskazujaca kwoty co najmniej 100. Wypisz ja jako liste wartosci logicznych. Przygotuj osobny DataFrame z pasujacymi wierszami oraz wypisz liczbe wybranych wierszy i sume ich kwot.

### Zadanie 003. Oczyszczenie kodow krajow

```python
df = pd.DataFrame({
    "country": pd.Series([" pl ", "de", None, "   ", " PL", "cz"], dtype="string"),
})
```

Przygotuj nowy jednokolumnowy DataFrame: usun brzegowe biale znaki i zamien litery na wielkie. Brak oraz tekst pusty po oczyszczeniu zastap UNKNOWN. Nastepnie wypisz posortowana liste unikalnych znanych krajow, bez UNKNOWN.

### Zadanie 004. Tekstowe kwoty i bledne wartosci

```python
df = pd.DataFrame({
    "amount_text": pd.Series(["120,50", " 0 ", "", None, "bad", "80.25"], dtype="string"),
})
```

Zbuduj Series liczb z tych tekstow; przecinek i kropka oznaczaja separator dziesietny. Pusty tekst, brak i bad maja pozostac brakiem, nie zerem. Przygotuj dwa osobne DataFrame: wiersze z poprawna kwota oraz wiersze z nieodczytana kwota. W pierwszym wyniku zachowaj oryginalny tekst i odczytana liczbe, w drugim tylko oryginalna kolumne.

### Zadanie 005. Powtorzenia w jednej kolumnie

```python
df = pd.DataFrame({"customer_id": [7, 2, 7, 9, 2, 7]})
```

Wypisz maske wszystkich wierszy nalezacych do powtarzajacego sie ID, liczbe roznych klientow oraz tabele customer_id i occurrences. Posortuj ja po occurrences malejaco, potem po customer_id rosnaco. Przygotuj tez osobny DataFrame zawierajacy tylko pierwsze wystapienie kazdego klienta w kolejnosci wejsciowej.

## B. Operacje na DataFrame: zadania 006-030

### Dane wspolne

Ponizsze tabele sa danymi startowymi tej czesci. Jesli zadanie zawiera dodatkowy blok danych, obowiazuje on w tym zadaniu. Brakujacy klient 99 oraz klient 6 bez zamowien sa celowe.

```python
orders = pd.DataFrame([
    {"order_id": 1001, "customer_id": 1, "status": "paid", "amount_grosze": 12000, "country": "PL", "sales_month": "2026-01"},
    {"order_id": 1002, "customer_id": 2, "status": "pending", "amount_grosze": 8000, "country": "DE", "sales_month": "2026-01"},
    {"order_id": 1003, "customer_id": 1, "status": "paid", "amount_grosze": 25000, "country": "PL", "sales_month": "2026-01"},
    {"order_id": 1004, "customer_id": 3, "status": "cancelled", "amount_grosze": 5000, "country": "CZ", "sales_month": "2026-01"},
    {"order_id": 1005, "customer_id": 2, "status": "paid", "amount_grosze": 0, "country": "DE", "sales_month": "2026-02"},
    {"order_id": 1006, "customer_id": 4, "status": "paid", "amount_grosze": 30000, "country": "PL", "sales_month": "2026-02"},
    {"order_id": 1007, "customer_id": 99, "status": "paid", "amount_grosze": 7000, "country": "AT", "sales_month": "2026-02"},
    {"order_id": 1008, "customer_id": 3, "status": "paid", "amount_grosze": 15000, "country": "CZ", "sales_month": "2026-02"},
    {"order_id": 1009, "customer_id": 4, "status": "pending", "amount_grosze": 4000, "country": "PL", "sales_month": "2026-02"},
    {"order_id": 1010, "customer_id": 5, "status": "paid", "amount_grosze": 20000, "country": "DE", "sales_month": "2026-01"},
])

customers = pd.DataFrame([
    {"customer_id": 1, "customer_name": "Anna", "country": "PL", "channel": "ads"},
    {"customer_id": 2, "customer_name": "Ben", "country": "DE", "channel": "organic"},
    {"customer_id": 3, "customer_name": "Celia", "country": "CZ", "channel": "ads"},
    {"customer_id": 4, "customer_name": "Darek", "country": "PL", "channel": None},
    {"customer_id": 5, "customer_name": "Eva", "country": "DE", "channel": None},
    {"customer_id": 6, "customer_name": "Filip", "country": "PL", "channel": "organic"},
])
```

### Zadanie 006. Pierwsze spojrzenie na tabele

Dla orders wypisz liczbe wierszy i kolumn, nazwy kolumn, ich typy, pierwsze trzy oraz ostatnie dwa wiersze. Ustal kodem liczbe brakow w kazdej kolumnie customers.

### Zadanie 007. Wybor kolumn w ustalonej kolejnosci

Z orders przygotuj nowy DataFrame zawierajacy tylko country, order_id i amount_grosze, dokladnie w tej kolejnosci. Zachowaj wszystkie rekordy w kolejnosci wejsciowej.

### Zadanie 008. Etykieta wiersza to nie jego pozycja

Utworz kopie orders, w ktorej indeksem jest order_id, a samo order_id nie pozostaje kolumna. Odczytaj kwote zamowienia 1003 oraz rekordy od etykiety 1003 do etykiety 1006 wlacznie. Wypisz customer_id i amount_grosze dla tego zakresu. Uzyj wyboru po etykietach, nie po numerach pozycji.

### Zadanie 009. Pozycje wierszy i kolumn

Z orders odczytaj pierwsze trzy wiersze i pierwsze dwie kolumny przez pozycje. Osobno odczytaj ostatni wiersz oraz wartosc w pierwszym wierszu i czwartej kolumnie. Nie zmieniaj indeksu tabeli.

### Zadanie 010. Kilka warunkow naraz

Wybierz oplacone zamowienia z Polski lub Niemiec o kwocie co najmniej 10000 groszy. Wynik ma zawierac order_id, country i amount_grosze. Posortuj go po kwocie malejaco, potem po order_id rosnaco.

### Zadanie 011. Dwie rozne grupy w jednym filtrze

Pokaz wszystkie oczekujace zamowienia z Polski oraz wszystkie oplacone zamowienia o kwocie zero, niezaleznie od kraju. Pokaz cale rekordy, zachowaj kolejnosc z orders i nie powielaj wierszy.

### Zadanie 012. Obliczana kolumna

Na kopii orders dodaj fee_grosze rowne 500 dla paid i 0 dla pozostalych oraz amount_with_fee_grosze jako kwote zamowienia powiekszona o fee_grosze. Oplacone zamowienie o kwocie zero tez dostaje oplate. Wypisz order_id oraz trzy kolumny kwot.

### Zadanie 013. Priorytet warunkow segmentacji

Do kopii orders dodaj segment: premium dla kwot od 25000, standard dla kwot od 10000 i low dla pozostalych. Segment zalezy tylko od kwoty, nie od statusu. Wypisz order_id, amount_grosze i segment. Rekord premium nie moze jednoczesnie dostac segmentu standard.

### Zadanie 014. Normalizacja kilku kolumn tekstowych

```python
profiles = pd.DataFrame([
    {"customer_id": 1, "name": " Anna ", "country": " pl ", "email": " ANNA@EXAMPLE.COM "},
    {"customer_id": 2, "name": " BEN", "country": None, "email": None},
    {"customer_id": 3, "name": "Celia ", "country": "  ", "email": "   "},
])
```

Utworz nowa tabele. Usun brzegowe biale znaki z tekstow; kraj zapisz wielkimi literami, email malymi. Brakujacy lub pusty kraj zastap UNKNOWN, a brakujacy lub pusty email pozostaw jako brak. Nie zmieniaj wielkosci liter w name i nie zamieniaj brakow na tekst "None".

### Zadanie 015. Rozdzielenie poprawnych i wadliwych kwot

```python
raw = pd.DataFrame([
    {"row_id": 1, "amount_text": "120,50"},
    {"row_id": 2, "amount_text": "0"},
    {"row_id": 3, "amount_text": "bad"},
    {"row_id": 4, "amount_text": None},
    {"row_id": 5, "amount_text": " -5 "},
    {"row_id": 6, "amount_text": "  "},
])
```

Przygotuj clean z row_id i amount jako liczba oraz rejected z row_id i oryginalnym amount_text. Poprawna kwota jest odczytywalna i nieujemna. Dopuszczone zapisy w danych to zwykle liczby z przecinkiem lub kropka, bad, brak i pusty tekst; nie ma nieskonczonosci. Nie poprawiaj ujemnej kwoty do zera.

### Zadanie 016. Brak a pusty email

```python
contacts = pd.DataFrame([
    {"customer_id": 1, "email": "anna@example.com"},
    {"customer_id": 2, "email": None},
    {"customer_id": 3, "email": ""},
    {"customer_id": 4, "email": "   "},
    {"customer_id": 5, "email": " ben@example.com "},
])
```

Wypisz liczbe brakow przed czyszczeniem. Nastepnie oczysc teksty i potraktuj pusty email jako brak. Podziel klientow na dwie osobne tabele: z podanym emailem i bez emaila. Wypisz liczbe wierszy w obu wynikach.

### Zadanie 017. Identyczny wiersz a powtorzony klucz

```python
repeated = pd.DataFrame([
    {"order_id": 1, "amount_grosze": 12000},
    {"order_id": 1, "amount_grosze": 12000},
    {"order_id": 1, "amount_grosze": 99900},
    {"order_id": 2, "amount_grosze": 5000},
])
```

Utworz osobno: maske kolejnych identycznych kopii wiersza, maske wszystkich wierszy z powtarzajacym sie order_id oraz tabele bez identycznych kopii. Nastepnie przygotuj jeszcze inny wynik: po jednym rekordzie na order_id, zachowujac rekord o najwyzszej kwocie. Przy remisie zachowaj pierwszy z danych wejsciowych. Wynik posortuj po order_id.

### Zadanie 018. Nazwy i kolejnosc w raporcie

Wybierz order_id, country i amount_grosze z orders. Zmien nazwy na id, sales_country i revenue_grosze. Posortuj po sales_country rosnaco, revenue_grosze malejaco i id rosnaco, po czym nadaj wynikowi nowy indeks od 0.

### Zadanie 019. Raport grupowy

Tylko dla paid policz per country: orders_count, customers_count jako liczbe roznych klientow, total_revenue_grosze, average_order_grosze, min_order_grosze i max_order_grosze. Uwzglednij takze klienta 99, bo tu nie sprawdzamy wymiaru customers. Kraj ma pozostac kolumna. Posortuj po kraju.

### Zadanie 020. Filtrowanie podsumowan

Na tych samych oplaconych zamowieniach z orders pokaz tylko kraje majace co najmniej dwa zamowienia oraz laczny przychod wiekszy niz 20000 groszy. Wynik: country, orders_count, total_revenue_grosze. Posortuj po przychodzie malejaco, potem po kraju.

### Zadanie 021. Zamowienie na tle kraju

Dla kazdego paid dopisz country_average_grosze jako srednia kwote paid w jego kraju. Nastepnie wybierz tylko zamowienia drozsze od tej sredniej. Wynik: order_id, country, amount_grosze, country_average_grosze, posortowany po order_id. Srednia nie moze uwzgledniac pending ani cancelled.

### Zadanie 022. Udzial zamowienia w sprzedazy

Dla kazdego paid dopisz country_total_grosze oraz revenue_share_pct jako udzial jego kwoty w sumie paid danego kraju. Zachowaj po jednym wierszu na zamowienie i kolejnosc wejsciowa. Zero w kraju z dodatnia suma daje 0%. Osobno sprawdz takie samo obliczenie dla ponizszej tabeli zero_orders: tam udzial ma byc brakiem, nie zerem ani nieskonczonoscia.

```python
zero_orders = pd.DataFrame([
    {"order_id": 2000, "country": "CZ", "status": "paid", "amount_grosze": 0},
])
```

### Zadanie 023. Dane klienta bez utraty zamowien

Do wszystkich orders dolacz customer_name, channel i kraj klienta. Zachowaj takze zamowienie klienta 99. W wyniku nazwij kraj zamowienia country_order, a kraj profilu country_customer. Liczba wierszy ma pozostac taka jak w orders. Dla nieznanego klienta dane profilu pozostaja brakami.

### Zadanie 024. Cztery rodzaje dopasowania

Na orders i customers przygotuj osobno left, inner, right oraz outer join po customer_id. Zachowaj order_id i customer_id, a nastepnie wypisz liczbe wierszy kazdego wyniku. Nie usuwaj powtorzen customer_id z orders przed laczeniem.

### Zadanie 025. Rekordy bez pary po obu stronach

Przygotuj dwie tabele: zamowienia, ktorych klient nie istnieje w customers, oraz klienci, ktorzy nie maja zadnego zamowienia. W pierwszej zachowaj kolumny orders, w drugiej kolumny customers. Posortuj odpowiednio po order_id oraz customer_id.

### Zadanie 026. Niebezpieczny wymiar klientow

Utworz osobna tabele customers_bad przez dolaczenie drugiej kopii klienta 1 do customers. Polaczenie z orders ma zakonczyc sie bledem kontroli relacji zamiast zwrocic powielone zamowienia. Przechwyc ten konkretny blad i wypisz informacje o niepoprawnym wymiarze. Nie usuwaj po cichu kopii klienta i nie zmieniaj customers.

### Zadanie 027. Rozne nazwy tego samego klucza

Przygotuj kopie customers z customer_id przemianowanym na id. Dolacz ja do orders bez zmiany nazwy customer_id w orders. Zachowaj wszystkie zamowienia, a w wyniku pozostaw jeden klucz customer_id, status, amount_grosze i customer_name. Nie zostawiaj technicznej kolumny id.

### Zadanie 028. Dwie dostawy rekordow

```python
first_batch = pd.DataFrame([
    {"order_id": 201, "amount_grosze": 10000},
    {"order_id": 202, "amount_grosze": 0},
], index=[10, 11])

second_batch = pd.DataFrame([
    {"order_id": 203, "amount_grosze": 5000},
    {"order_id": 204, "amount_grosze": 8000},
], index=[10, 11])
```

Polacz dostawy w jedna tabele w kolejnosci first_batch, potem second_batch. Nadaj wszystkim wierszom nowy indeks od 0 oraz source_batch rowne first lub second. Nie lacz wierszy po order_id; kazdy wejsciowy wiersz ma pozostac osobnym rekordem.

### Zadanie 029. Miesiace i kraje w tabeli przestawnej

Na paid z orders przygotuj dwa raporty: sume kwot oraz liczbe zamowien. Wiersze to sales_month, kolumny to kraje. Posortuj miesiace i kraje rosnaco, a brak kombinacji pokaz jako 0. Dodaj do raportu kwot kolumne total_revenue_grosze z suma miesiaca. Ponowne wyliczenie tej kolumny nie moze podwoic sumy.

### Zadanie 030. Raport dlugi i eksport CSV

Przygotuj raport kwot jak w zadaniu 029. Przenies miesiac do zwyklej kolumny i zbuduj tabele sales_month, country, total_revenue_grosze. Jeden wiersz ma oznaczac jedna kombinacje miesiaca i kraju z macierzy, rowniez z kwota zero. Nie traktuj kolumny sumy miesiaca jako kraju. Posortuj po miesiacu i kraju. Zapisz wynik jako tekst CSV z separatorem ;, naglowkiem i bez indeksu, a nastepnie wypisz ten tekst. Suma raportu dlugiego ma zgadzac sie z suma paid na wejsciu.

## C. Zadania biznesowe: zadania 031-040

Kazde zadanie jest osobnym scenariuszem. Nie korzystaj tu z orders i customers z czesci B. Dane dla kazdego scenariusza znajduja sie pod jego tytulem. Oczekiwanym rozwiazaniem sa transformacje oraz wynikowe DataFrame, a nie reczne wpisanie gotowego raportu.

### Zadanie 031. Zamowienia gotowe do rozliczenia

```python
raw_orders = pd.DataFrame([
    {"order_id": 1, "status": " PAID ", "amount_grosze": "12050", "country": " pl "},
    {"order_id": 2, "status": "pending", "amount_grosze": "8000", "country": "DE"},
    {"order_id": 3, "status": "paid", "amount_grosze": "0", "country": None},
    {"order_id": 4, "status": "paid", "amount_grosze": None, "country": "PL"},
    {"order_id": 5, "status": "Paid", "amount_grosze": "25000", "country": " de "},
    {"order_id": 6, "status": "cancelled", "amount_grosze": "5000", "country": "PL"},
    {"order_id": 7, "status": "refunded", "amount_grosze": "9000", "country": "PL"},
    {"order_id": 8, "status": "paid", "amount_grosze": "   ", "country": ""},
    {"order_id": 9, "status": "paid", "amount_grosze": "-10", "country": "CZ"},
])
```

Ksiegowosc potrzebuje czystych danych i raportu oplaconych zamowien wedlug kraju.

Przygotuj:

- clean_orders: order_id, status, country, amount_grosze.
- rejected_orders: wszystkie oryginalne kolumny oraz reason.
- country_report: country, paid_orders_count, paid_revenue_grosze.

Status jest wymaganym stringiem; po oczyszczeniu dopuszczamy tylko paid, pending i cancelled. Kraj jest stringiem albo brakiem; oczysc go do wielkich liter, a brak lub pusty tekst zastap UNKNOWN. Kwota jest stringiem z liczba calkowita groszy albo brakiem. Po oczyszczeniu dopuszczamy tylko niepusty ciag cyfr 0-9, np. 0 lub 12050, bez znaku plus i bez separatora dziesietnego.

Odrzucaj wedlug pierwszej pasujacej przyczyny: invalid_status, missing_amount, invalid_amount. missing_amount obejmuje brak i pusty tekst; invalid_amount oznacza pozostala niedozwolona kwote. Nie naprawiaj ujemnych kwot do zera.

Raport licz tylko z poprawnych paid. Zachowaj grupe z zerowym paid; nie tworz grup na podstawie samych pending lub cancelled. Posortuj clean_orders i rejected_orders po order_id, a raport po przychodzie malejaco, potem po kraju. Kazde zamowienie musi trafic dokladnie raz do clean_orders albo rejected_orders.

### Zadanie 032. Skutecznosc kanalow marketingowych

```python
customers = pd.DataFrame([
    {"customer_id": 1, "country": "PL", "channel": "ads"},
    {"customer_id": 2, "country": "DE", "channel": "ads"},
    {"customer_id": 3, "country": "PL", "channel": None},
    {"customer_id": 4, "country": "DE", "channel": "organic"},
    {"customer_id": 5, "country": "FR", "channel": "ads"},
    {"customer_id": 6, "country": "PL", "channel": "organic"},
    {"customer_id": 7, "country": "DE", "channel": "   "},
])

orders = pd.DataFrame([
    {"order_id": 101, "customer_id": 1, "status": "paid", "amount_grosze": 10000},
    {"order_id": 102, "customer_id": 1, "status": "paid", "amount_grosze": 5000},
    {"order_id": 103, "customer_id": 2, "status": "pending", "amount_grosze": 7000},
    {"order_id": 104, "customer_id": 3, "status": "paid", "amount_grosze": 2000},
    {"order_id": 105, "customer_id": 3, "status": "paid", "amount_grosze": 0},
    {"order_id": 106, "customer_id": 4, "status": "paid", "amount_grosze": 30000},
    {"order_id": 107, "customer_id": 5, "status": "paid", "amount_grosze": 50000},
    {"order_id": 108, "customer_id": 7, "status": "paid", "amount_grosze": 4000},
    {"order_id": 109, "customer_id": 4, "status": "cancelled", "amount_grosze": 12000},
])
```

Marketing porownuje kanaly klientow z PL i DE. Przygotuj raport channel, customers_count, paying_customers_count, paid_orders_count, paid_revenue_grosze.

customers_count obejmuje wszystkich klientow kanalu z tych krajow, rowniez bez paid. paying_customers_count to liczba roznych klientow z przynajmniej jednym paid. Kwoty i zamowienia licz tylko dla paid. Brak kanalu i tekst pusty po oczyszczeniu pokaz jako unknown. Pokaz tylko kanaly z przynajmniej dwoma paid. Posortuj po przychodzie malejaco, potem po kanale. Kontroluj, aby dolaczenie zamowien nie zawyzylo liczby klientow.

### Zadanie 033. Uzgodnienie zamowien z platnosciami

```python
expected = pd.DataFrame([
    {"order_id": 1, "expected_grosze": 10000},
    {"order_id": 2, "expected_grosze": 20000},
    {"order_id": 3, "expected_grosze": 0},
    {"order_id": 4, "expected_grosze": 5000},
])

payments = pd.DataFrame([
    {"order_id": 1, "paid_grosze": 10000},
    {"order_id": 2, "paid_grosze": 18000},
    {"order_id": 3, "paid_grosze": 0},
    {"order_id": 5, "paid_grosze": 7000},
])
```

Zespol finansowy szuka rozbieznosci. Kazda tabela ma unikalne order_id.

Przygotuj reconciliation ze wszystkimi ID z obu tabel oraz kolumnami order_id, expected_grosze, paid_grosze, difference_grosze i result. result moze miec jedna z wartosci:

- matched: obie strony istnieja i kwoty sa rowne.
- amount_mismatch: obie strony istnieja i kwoty sie roznia.
- missing_payment: zamowienie istnieje, platnosci brak.
- unexpected_payment: platnosc istnieje, zamowienia brak.

difference_grosze to paid_grosze minus expected_grosze, ale tylko przy istnieniu obu stron; w pozostalych przypadkach pozostaje brakiem. Braku platnosci nie traktuj jako platnosci zero. Kwoty i roznice maja byc calkowitymi groszami z dopuszczonym brakiem, bez float w wynikowej tabeli.

Przygotuj tez discrepancies, czyli tylko rekordy inne niz matched, oraz summary z result i rows_count. Dwie pierwsze tabele posortuj po order_id, summary po result.

### Zadanie 034. Sprzedaz produktow i kategorii

```python
orders = pd.DataFrame([
    {"order_id": 1, "status": "paid"},
    {"order_id": 2, "status": "paid"},
    {"order_id": 3, "status": "paid"},
    {"order_id": 4, "status": "pending"},
])

items = pd.DataFrame([
    {"order_id": 1, "product_id": "A", "quantity": 2, "unit_price_grosze": 1000},
    {"order_id": 1, "product_id": "A", "quantity": 1, "unit_price_grosze": 1000},
    {"order_id": 1, "product_id": "B", "quantity": 1, "unit_price_grosze": 5000},
    {"order_id": 2, "product_id": "A", "quantity": 2, "unit_price_grosze": 1000},
    {"order_id": 2, "product_id": "D", "quantity": 1, "unit_price_grosze": 2000},
    {"order_id": 3, "product_id": "C", "quantity": 1, "unit_price_grosze": 0},
    {"order_id": 4, "product_id": "B", "quantity": 3, "unit_price_grosze": 5000},
])

products = pd.DataFrame([
    {"product_id": "A", "product_name": "Keyboard", "category": "accessories"},
    {"product_id": "B", "product_name": "Monitor", "category": "screens"},
    {"product_id": "C", "product_name": "Gift", "category": "bonuses"},
    {"product_id": "D", "product_name": "Mouse", "category": "accessories"},
    {"product_id": "E", "product_name": "Cable", "category": "accessories"},
])
```

Handlowcy potrzebuja dwoch raportow tylko na podstawie paid:

- product_report: product_id, product_name, category, units_sold, orders_count, revenue_grosze.
- category_report: category, units_sold, orders_count, revenue_grosze.

Przychod pozycji to quantity razy unit_price_grosze. orders_count oznacza liczbe roznych zamowien, nie liczbe pozycji. Ten sam produkt moze wystapic kilka razy w jednym zamowieniu.

W product_report zachowaj wszystkie produkty z katalogu, takze bez sprzedazy, z zerowymi licznikami i przychodem. W category_report zachowaj wszystkie kategorie katalogu; zamowienie z kilkoma produktami tej samej kategorii policz raz. Sortuj po przychodzie malejaco, potem po product_id lub category rosnaco. Sumy przychodu obu raportow maja byc rowne sumie pozycji z paid.

### Zadanie 035. Miesieczna macierz sprzedazy

```python
sales = pd.DataFrame([
    {"order_id": 1, "sales_month": "2026-01", "country": "PL", "status": "paid", "amount_grosze": 12000},
    {"order_id": 2, "sales_month": "2026-01", "country": "PL", "status": "paid", "amount_grosze": 18000},
    {"order_id": 3, "sales_month": "2026-01", "country": "DE", "status": "paid", "amount_grosze": 8000},
    {"order_id": 4, "sales_month": "2026-02", "country": "PL", "status": "paid", "amount_grosze": 20000},
    {"order_id": 5, "sales_month": "2026-02", "country": "DE", "status": "pending", "amount_grosze": 15000},
    {"order_id": 6, "sales_month": "2026-02", "country": "CZ", "status": "paid", "amount_grosze": 0},
])
```

Zarzad potrzebuje raportu, w ktorym miesiace sa w wierszach, kraje w kolumnach, a wartosciami sa sumy paid. Przygotuj revenue_matrix dla krajow CZ, DE i PL w tej kolejnosci oraz miesiecy rosnaco. Brak sprzedazy pokaz jako 0. Dodaj total_revenue_grosze jako sume miesiaca, bez podwojnego doliczania przy ponownym obliczeniu.

Przygotuj tez orders_matrix z liczba paid dla tych samych miesiecy i krajow, ale bez kolumny sumy. Na koniec zbuduj long_report z kolumnami sales_month, country i revenue_grosze, posortowany po miesiacu i kraju. Ma obejmowac wszystkie kombinacje z revenue_matrix, bez kolumny sumy. Sprawdz kodem zgodnosc sum. Oplacone zerowe zamowienie CZ ma byc widoczne w liczniku mimo zerowego przychodu.

### Zadanie 036. Zapasy po rezerwacjach

```python
stock = pd.DataFrame([
    {"warehouse": "W1", "sku": "A", "on_hand": 10, "minimum_stock": 4},
    {"warehouse": "W1", "sku": "B", "on_hand": 2, "minimum_stock": 2},
    {"warehouse": "W2", "sku": "A", "on_hand": 5, "minimum_stock": 3},
    {"warehouse": "W2", "sku": "C", "on_hand": 4, "minimum_stock": 2},
])

reservations = pd.DataFrame([
    {"reservation_id": 1, "warehouse": "W1", "sku": "A", "status": "reserved", "quantity": 3},
    {"reservation_id": 2, "warehouse": "W1", "sku": "A", "status": "reserved", "quantity": 4},
    {"reservation_id": 3, "warehouse": "W1", "sku": "B", "status": "reserved", "quantity": 3},
    {"reservation_id": 4, "warehouse": "W2", "sku": "A", "status": "reserved", "quantity": 5},
    {"reservation_id": 5, "warehouse": "W2", "sku": "C", "status": "cancelled", "quantity": 2},
    {"reservation_id": 6, "warehouse": "W9", "sku": "Z", "status": "reserved", "quantity": 2},
])
```

Magazyn chce wiedziec, ile sztuk pozostaje do sprzedazy. Jednym stanem magazynowym jest para warehouse i sku; w stock takie pary sa unikalne.

Przygotuj stock_report: warehouse, sku, on_hand, reserved_quantity, available_quantity, minimum_stock, replenishment_quantity. Uwzgledniaj tylko reserved. available_quantity to on_hand minus suma aktywnych rezerwacji; moze byc ujemne. replenishment_quantity oznacza liczbe sztuk potrzebnych, aby available_quantity osiagnelo minimum_stock, ale nie moze byc ujemne.

Zachowaj kazda pare ze stock, nawet bez rezerwacji. Nie powielaj stanu magazynowego przez wiele rezerwacji. Osobno zwroc orphan_reservations: aktywne rezerwacje par, ktorych nie ma w stock. Nie doliczaj ich do zadnego istniejacego magazynu. Raport posortuj po warehouse i sku, osierocone rezerwacje po reservation_id.

### Zadanie 037. Laczenie kolejnych wersji zamowien

```python
first_batch = pd.DataFrame([
    {"raw_row_id": 1, "order_id": 1, "version": 1, "status": "paid", "amount_grosze": 10000},
    {"raw_row_id": 2, "order_id": 2, "version": 2, "status": "pending", "amount_grosze": 8000},
    {"raw_row_id": 3, "order_id": 3, "version": 1, "status": "paid", "amount_grosze": 0},
])

second_batch = pd.DataFrame([
    {"raw_row_id": 4, "order_id": 1, "version": 2, "status": "paid", "amount_grosze": 12000},
    {"raw_row_id": 5, "order_id": 2, "version": 2, "status": "paid", "amount_grosze": 9000},
    {"raw_row_id": 6, "order_id": 4, "version": 1, "status": "paid", "amount_grosze": 5000},
])
```

System dostarcza kolejne wersje zamowien; wyzszy version oznacza nowszy rekord. Polacz obie dostawy, dopisujac source_batch rowne first albo second. raw_row_id jest unikalne w calym wejsciu.

Dla kazdego order_id ustal najwyzszy version:

- Jesli wystepuje dokladnie jeden rekord z ta wersja, trafia do current_orders, a starsze do superseded_orders.
- Jesli najwyzszy version wystepuje wiecej niz raz, wszystkie rekordy tego order_id trafiaja do rejected_orders z reason rownym ambiguous_latest_version. Nie wybieraj arbitralnie jednej kopii ani starszej wersji.

Wszystkie wyniki maja zachowac oryginalne kolumny i source_batch. current_orders posortuj po order_id, pozostale po raw_row_id. Sprawdz kodem, ze kazdy raw_row_id trafil dokladnie raz do jednego z trzech wynikow. Policz summary z liczba aktualnych zamowien, liczba odrzuconych rekordow, liczba starszych rekordow i suma paid z current_orders.

### Zadanie 038. Produkty powyzej sredniej w swoim kraju

```python
sales = pd.DataFrame([
    {"order_id": 1, "country": "PL", "product_id": "A", "status": "paid", "quantity": 1, "unit_price_grosze": 10000},
    {"order_id": 2, "country": "PL", "product_id": "B", "status": "paid", "quantity": 2, "unit_price_grosze": 10000},
    {"order_id": 3, "country": "PL", "product_id": "C", "status": "paid", "quantity": 2, "unit_price_grosze": 20000},
    {"order_id": 3, "country": "PL", "product_id": "C", "status": "paid", "quantity": 1, "unit_price_grosze": 20000},
    {"order_id": 4, "country": "DE", "product_id": "A", "status": "paid", "quantity": 4, "unit_price_grosze": 5000},
    {"order_id": 5, "country": "DE", "product_id": "B", "status": "paid", "quantity": 1, "unit_price_grosze": 30000},
    {"order_id": 6, "country": "DE", "product_id": "C", "status": "paid", "quantity": 3, "unit_price_grosze": 10000},
    {"order_id": 7, "country": "PL", "product_id": "D", "status": "pending", "quantity": 100, "unit_price_grosze": 10000},
])
```

Firma szuka mocnych produktow. Przygotuj report z country, product_id, units_sold, orders_count, revenue_grosze i country_average_product_revenue_grosze.

Uwzgledniaj tylko paid. Przychod pozycji to quantity razy unit_price_grosze. orders_count to liczba roznych zamowien zawierajacych produkt w kraju. Pokaz produkty sprzedane w co najmniej 3 sztukach, ktorych przychod jest wiekszy niz sredni przychod produktu w tym samym kraju.

Srednia ma byc liczona ze wszystkich produktow sprzedanych w paid w danym kraju, rowniez sprzedanych w mniej niz 3 sztukach. Kazdy produkt uczestniczy w tej sredniej raz, ze swoim lacznym przychodem. Porownuj bez zaokraglania; srednia moze zawierac ulamek grosza, bo jest miara statystyczna. Posortuj po kraju rosnaco, przychodzie malejaco, potem product_id rosnaco.

### Zadanie 039. Przychod po zwrotach

```python
orders = pd.DataFrame([
    {"order_id": 1, "country": "PL", "status": "paid", "amount_grosze": 10000},
    {"order_id": 2, "country": "DE", "status": "paid", "amount_grosze": 20000},
    {"order_id": 3, "country": "PL", "status": "paid", "amount_grosze": 0},
    {"order_id": 4, "country": "PL", "status": "pending", "amount_grosze": 5000},
    {"order_id": 5, "country": "DE", "status": "paid", "amount_grosze": 7000},
])

refunds = pd.DataFrame([
    {"refund_id": 11, "order_id": 1, "refund_grosze": 2000},
    {"refund_id": 12, "order_id": 1, "refund_grosze": 1000},
    {"refund_id": 13, "order_id": 2, "refund_grosze": 25000},
    {"refund_id": 14, "order_id": 3, "refund_grosze": 0},
    {"refund_id": 15, "order_id": 4, "refund_grosze": 1000},
    {"refund_id": 16, "order_id": 99, "refund_grosze": 500},
])
```

Finanse potrzebuja raportu przychodu netto. Kwoty zwrotow na wejsciu sa poprawnymi nieujemnymi liczbami groszy. Jedno zamowienie moze miec wiele zwrotow.

Najpierw oddziel rejected_refunds, zachowujac oryginalne kolumny i reason: unknown_order dla nieistniejacego zamowienia albo order_not_paid dla istniejacego zamowienia innego niz paid. Tych zwrotow nie doliczaj dalej.

Zsumuj pozostale zwroty per zamowienie. Jesli suma przekracza kwote zamowienia, cale zamowienie odloz do rejected_orders z order_id, amount_grosze, refund_grosze i reason rownym refund_exceeds_amount. Nie obcinaj zwrotu do kwoty zakupu i nie pokazuj takiego zamowienia w poprawnym raporcie.

Dla pozostalych paid zbuduj net_orders: order_id, country, gross_grosze, refund_grosze, net_grosze. Brak zwrotow oznacza 0, a net_grosze to gross_grosze minus refund_grosze. Zachowaj zerowe paid.

Na koniec przygotuj country_report: country, orders_count, gross_grosze, refund_grosze, net_grosze. Posortuj po net_grosze malejaco, potem po kraju. Pozostale wyniki posortuj po ich identyfikatorach. Kazde paid ma trafic raz do net_orders albo rejected_orders. Kwota zakupu nie moze zostac zwielokrotniona przez dolaczenie kilku zwrotow.

### Zadanie 040. Realizacja planu sprzedazy

```python
sales = pd.DataFrame([
    {"order_id": 1, "sales_month": "2026-01", "shop": "S1", "status": "paid", "amount_grosze": 10000},
    {"order_id": 2, "sales_month": "2026-01", "shop": "S1", "status": "paid", "amount_grosze": 5000},
    {"order_id": 3, "sales_month": "2026-01", "shop": "S2", "status": "paid", "amount_grosze": 0},
    {"order_id": 4, "sales_month": "2026-01", "shop": "S3", "status": "paid", "amount_grosze": 5000},
    {"order_id": 5, "sales_month": "2026-02", "shop": "S1", "status": "paid", "amount_grosze": 20000},
    {"order_id": 6, "sales_month": "2026-02", "shop": "S2", "status": "pending", "amount_grosze": 6000},
])

targets = pd.DataFrame([
    {"sales_month": "2026-01", "shop": "S1", "target_grosze": 12000},
    {"sales_month": "2026-01", "shop": "S2", "target_grosze": 0},
    {"sales_month": "2026-01", "shop": "S4", "target_grosze": 7000},
    {"sales_month": "2026-02", "shop": "S1", "target_grosze": 25000},
    {"sales_month": "2026-02", "shop": "S2", "target_grosze": 10000},
])
```

Kierownik porownuje rzeczywista sprzedaz z planem. W targets para sales_month i shop jest unikalna. Zbuduj report:

sales_month, shop, paid_orders_count, revenue_grosze, target_grosze, difference_grosze, achievement_pct, result.

Uwzglednij wszystkie pary miesiac-sklep wystepujace w targets lub w sprzedazy paid. Brak paid dla zaplanowanego sklepu oznacza zerowa liczbe zamowien i zerowy przychod. Sprzedaz sklepu bez planu ma pozostac w raporcie, ale target_grosze i difference_grosze maja byc brakami. Kolumny kwot i roznicy maja zachowac calkowite grosze z dopuszczonym brakiem, bez float.

Dla istniejacego planu difference_grosze to revenue_grosze minus target_grosze. achievement_pct licz tylko przy dodatnim planie; dla planu zero i braku planu pozostaw brak. result ma wartosc above_target, on_target albo below_target, zalezne od porownania przychodu z istniejacym planem, oraz no_target przy braku planu. Zerowy plan jest istniejacym planem.

Posortuj po miesiacu i sklepie. Sprawdz, ze suma revenue_grosze zgadza sie z suma paid na wejsciu i ze w raporcie nie ma powtorzonych par miesiac-sklep.

