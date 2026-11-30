# 01. Cwiczenia: podstawowe operacje na tabeli

[Powrot do lekcji](../teoria/01_pandas_wprowadzenie.md)

Odpowiedz kodem Python. Korzystaj z czterech zamowien orders i tabeli df z lekcji. Kazde cwiczenie mozesz uruchomic osobno po odtworzeniu tych danych. Nie potrzebujesz plikow wejsciowych.

1. Wypisz liczbe wierszy i kolumn, nazwy kolumn oraz pierwszy i ostatni rekord.
2. Pobierz amount jako Series, a nastepnie jako jednokolumnowy DataFrame. Wypisz typ i shape obu wynikow.
3. Odczytaj order_id pierwszego wiersza przez loc i iloc. Pokaz roznice miedzy zakresem loc[0:2] a iloc[0:2].
4. Zbuduj nowa tabele z samymi paid o kwocie co najmniej 100. Zachowaj kolumny order_id, country i amount; posortuj po amount malejaco. Oczekiwane ID: [3, 1].
5. Na kopii df dodaj amount_with_delivery jako amount + 10 oraz segment high dla kwot od 100, a standard dla pozostalych. Oryginalny df ma pozostac bez tych kolumn.
6. Policz per kraj liczbe wszystkich zamowien i sume amount. Posortuj po kraju. Oczekiwane wartosci: DE 2/135, PL 2/420.
7. Na osobnej Series [" pl ", "de", " PL"] usun skrajne spacje i zamien litery na wielkie.
8. Na tabeli contacts z lekcji policz braki email. Nastepnie potraktuj pusty email tez jako brak i policz ponownie. Oczekiwane liczby: 1 oraz 2. Nie podmieniaj contacts.
9. Na tabeli repeated pokaz maske identycznych wierszy i maske powtarzajacego sie order_id. Zwroc osobna tabele bez identycznych kopii.
10. Polacz df z customers przez customer_id tak, aby pozostawic wszystkie zamowienia. Sprawdz relacje many_to_one i wypisz ID zamowien bez nazwy klienta. Oczekiwany wynik: [4].
11. W Pandas i Polars wybierz zamowienia o kwocie co najmniej 100, pozostaw order_id i amount i porownaj oba wyniki jako listy rekordow. Oczekiwane ID: [1, 3].

