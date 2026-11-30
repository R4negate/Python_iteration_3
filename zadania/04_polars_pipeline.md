# 04. Cwiczenia: Polars i Pandas

[Powrot do lekcji](../teoria/04_polars_pipeline.md)

Zestaw zawiera 10 zadan.

Odpowiedzia jest kod Python i wyniki dzialania. Nie buduj pakietu ani pipeline'u. Zadania korzystaja ze wspolnych danych ponizej; kazde rozwiazuj niezaleznie. Nie zmieniaj list wejsciowych ani tabel utworzonych na poczatku.

```python
import pandas as pd
import polars as pl

data = [
    {"order_id": 101, "customer_id": 1, "country": "PL", "status": "paid", "amount_grosze": 10000},
    {"order_id": 102, "customer_id": 2, "country": "DE", "status": "paid", "amount_grosze": 8000},
    {"order_id": 103, "customer_id": 1, "country": "PL", "status": "pending", "amount_grosze": 5000},
    {"order_id": 104, "customer_id": 3, "country": "DE", "status": "paid", "amount_grosze": 8000},
    {"order_id": 105, "customer_id": 99, "country": "CZ", "status": "paid", "amount_grosze": 0},
    {"order_id": 106, "customer_id": 4, "country": "PL", "status": "cancelled", "amount_grosze": 1000},
]

customer_data = [
    {"customer_id": 1, "customer_name": "Anna"},
    {"customer_id": 2, "customer_name": "Ben"},
    {"customer_id": 3, "customer_name": "Celia"},
    {"customer_id": 4, "customer_name": "Darek"},
]
```

Kwoty sa calkowitymi groszami. Kody krajow i statusy sa juz znormalizowane.

## 1. Dwie tabele z tych samych danych

Z data utworz DataFrame Pandas i DataFrame Polars. Wypisz ich rozmiary, nazwy kolumn i typy. Pobierz amount_grosze jako Series w obu bibliotekach. Osobno utworz wyrazenie Polars wskazujace te kolumne, wypisz jego typ i zastosuj je do wyboru jednokolumnowego DataFrame.

## 2. Filtr i nowe kolumny

W obu bibliotekach wybierz paid o kwocie co najmniej 8000 groszy. W wyniku pozostaw order_id i amount_grosze, posortowane po order_id. Sprawdz zgodnosc wartosci i kolejnosci obu wynikow.

Osobno, dla wszystkich rekordow, dodaj amount_with_fee_grosze rowne kwocie plus 500 oraz segment rowny high od 10000 groszy i standard dla pozostalych. Status nie wplywa na te dwie kolumny. Zachowaj oryginalne tabele bez zmian.

## 3. Raport krajow

W Pandas i Polars przygotuj raport tylko dla paid: country, orders_count, customers_count jako liczbe roznych klientow i revenue_grosze. Zachowaj zerowe paid. Sortuj po przychodzie malejaco, potem po kraju rosnaco.

Sprawdz zgodnosc wartosci i kolejnosci raportow. Osobno wypisz typy kolumn, zamiast uznawac rowne wartosci za dowod zgodnych typow. Nie uwzgledniaj pending ani cancelled.

## 4. Join i brak klienta

W obu bibliotekach dolacz customer_data do wszystkich zamowien. Zachowaj wszystkie rekordy orders, a brakujaca nazwe klienta oznacz tekstem UNKNOWN_CUSTOMER. Wynik posortuj po order_id. Wypisz tez liste ID zamowien, dla ktorych nie znaleziono profilu, przed zastapieniem brakow.

Kontroluj relacje wiele zamowien do jednego klienta. Na osobnej kopii customer_data dodaj druga kopie klienta 1 i pokaz, ze oba joiny z kontrola relacji zglaszaja blad zamiast powielic zamowienia.

## 5. Ten sam wynik eager, lazy i z Parquet

W Polars policz raport z zadania 3 na trzy sposoby: od razu na DataFrame, przez LazyFrame utworzony z tabeli oraz przez scan pliku Parquet zapisanego z tych samych danych.

Plik utworz w osobnym katalogu polars_tasks jako orders.parquet. Pokaz plan wersji opartej na pliku, a nastepnie wykonaj go i sprawdz zgodnosc wartosci, kolejnosci kolumn i typow trzech raportow. Nie wymagamy konkretnego tekstu planu, bo zalezy od wersji biblioteki.

Wypisz typ planu przed wykonaniem oraz typ gotowego wyniku. Nie zamieniaj planu w gotowa tabele przed dodaniem filtrow i agregacji. Ponowne uruchomienie cwiczenia moze nadpisac jego wlasny plik.

## 6. Czyszczenie tekstow w obu bibliotekach

```python
profiles_data = [
    {"customer_id": 1, "country": " pl "},
    {"customer_id": 2, "country": None},
    {"customer_id": 3, "country": "   "},
    {"customer_id": 4, "country": "De"},
]
```

W Pandas i Polars utworz nowa tabele z oczyszczonym krajem: usun brzegowe biale znaki i zamien litery na wielkie. Brak i pusty tekst po oczyszczeniu zastap UNKNOWN.

Sprawdz zgodnosc wynikowych rekordow po customer_id. Wypisz tez posortowana liste unikalnych znanych krajow, bez UNKNOWN. Oryginalne dane maja pozostac bez zmian.

## 7. Null, NaN i zero

```python
values = [10.0, None, float("nan"), 0.0]
```

Utworz z tych wartosci kolumne float w Polars i w Pandas. W Polars wypisz osobno maski null oraz NaN; maski maja zawierac tylko True i False. Wypisz tez liczbe kazdego rodzaju braku.

Przygotuj dwa osobne wyniki Polars: w pierwszym zastap zerem tylko null, w drugim zarowno null, jak i NaN. Dla Pandas wypisz maske isna i wynik zastapienia wykrytych brakow zerem.

Nie zamieniaj oryginalnego poprawnego zera na brak i nie zmieniaj danych wejsciowych. Nie wymagamy rozroznienia None od NaN po konwersji do zwyklej kolumny float Pandas.

## 8. Rekordy bez dopasowania po obu stronach

Przygotuj dodatkowa tabele klientow z customer_data oraz klientem customer_id 5, customer_name Ewa.

W Pandas i Polars zwroc osobno zamowienia, ktorych klienta nie ma w tej tabeli, oraz klientow, ktorzy nie maja zadnego zamowienia w data. Uwzgledniaj wszystkie statusy, nie tylko paid.

W pierwszym wyniku zachowaj kolumny zamowien i sortowanie po order_id, w drugim kolumny klientow i sortowanie po customer_id. Kilka zamowien jednego klienta nie moze powielic go w wyniku klientow bez zamowien.

## 9. Pusty raport i raport bez paid

Dla danych wspolnych przygotuj dwie osobne proby: pusta tabele zachowujaca typy oraz niepusta tabele tylko z pending/cancelled.

W Pandas i Polars wykonaj raport o kolumnach i regulach z zadania 3. Kazdy wynik ma miec zero wierszy i te same kolumny oraz typy co niepusty raport danej biblioteki. Nie wymagamy identycznej szerokosci typow licznikow pomiedzy Pandas i Polars.

Nie dodawaj sztucznego wiersza i nie tworz pustego wyniku bez okreslonej struktury.

## 10. Prog przychodu dotyczy kraju, nie pojedynczego zamowienia

Z danych wspolnych policz raport paid wedlug kraju jak w zadaniu 3, a nastepnie pokaz tylko kraje o lacznym przychodzie co najmniej 15000 groszy.

Wykonaj rozwiazanie w Pandas oraz w Polars eager i lazy. Wersja lazy ma pozostac planem az do wykonania pelnego obliczenia. Porownaj wartosci i kolejnosc; wyniki Polars maja miec rowniez zgodne schematy.

Suma kraju obejmuje wszystkie jego paid, rowniez zamowienia tansze niz 15000. Nie stosuj progu do kwoty pojedynczego rekordu.

