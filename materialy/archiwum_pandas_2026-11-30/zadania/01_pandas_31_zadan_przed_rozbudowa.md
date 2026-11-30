# 01. Zadania: Pandas od podstaw do raportu

[Powrot do lekcji](../teoria/01_pandas.md)

Odpowiedz plikami Python i wynikami dzialania. Nie przygotowuj opisu slownego. W czesciach A-D korzystaj z malych tabel z odpowiednich problemow lekcji. Czesc E dotyczy osobnego projektu commerce_pipeline i dostarczonych CSV.

## A. Podstawy i transformacje

1. Na tabeli df pokaz shape, nazwy kolumn, typy i pierwsze dwa rekordy. Wybierz amount jako Series i jako jednokolumnowy DataFrame.
2. Odczytaj pierwsze order_id przez loc i iloc. Na tych samych kolumnach porownaj zakresy loc[0:2] i iloc[0:2].
3. Wybierz paid o kwocie co najmniej 100, pozostaw order_id i amount oraz posortuj kwoty malejaco. Oczekiwane ID: [3, 1].
4. Na kopii df dodaj amount_with_delivery = amount + 10 oraz segment high dla kwot od 100 i standard dla pozostalych. Oryginalne df ma pozostac bez zmian.
5. Na Series [" pl ", "de", " PL"] usun skrajne spacje i zamien litery na wielkie.
6. Na contacts policz braki email, potem na kopii potraktuj pusty email tez jako brak. Oczekiwane liczby: 1 i 2.
7. Na repeated z lekcji pokaz maske identycznych wierszy, maske powtarzajacego sie order_id i wynik usuniecia tylko identycznych kopii.
8. Zamien tekstowe kwoty ["120,50", "0", "", None, "bad"] na liczby z jawnym rozdzieleniem wartosci odczytanych i problematycznych. Zero musi pozostac liczba, a bad nie moze stac sie zerem.

## B. Podsumowania i wynik grupy przy rekordzie

9. Na analysis_paid policz per kraj liczbe zamowien, unikalnych klientow, sume oraz srednia kwot. Wyniki: DE 2/1/280/140; PL 3/2/300/100.
10. Wybierz podsumowania z co najmniej dwoma zamowieniami i suma od 300; ma pozostac PL.
11. Do kazdego zamowienia dopisz srednia kraju. Wybierz zamowienia powyzej tej sredniej: ID [1, 2, 5].
12. Dopisz udzial zamowienia w sumie kraju. Dla PL oczekujemy 40%, 60% i 0%. Osobno sprawdz kraj z sama zerowa sprzedaza: udzial ma pozostac brakiem, nie wynikiem dzielenia przez zero.

## C. Joiny i laczenie dostaw

13. Polacz join_orders i join_customers przez left, inner, right i outer. Sprawdz liczby wierszy: 2, 1, 2, 3.
14. Wykryj zamowienia bez klienta za pomoca indicator: oczekiwane ID [102].
15. Celowo dodaj druga kopie klienta 10. Sprawdz, ze kontrola relacji zatrzyma join zamiast zwrocic powielone zamowienie.
16. Polacz dwie tabele z kolumna country, nadajac nazwy country_delivery i country_profile. Zachowaj obie wartosci.
17. Dolacz wiersze first_batch i second_batch przez concat. Wynik ma ID [201, 202, 203] i indeks [0, 1, 2].

## D. Pivot i powrot do ukladu dlugiego

18. Na monthly_orders przygotuj sprzedaz paid: miesiace w wierszach, kraje CZ/DE/PL w kolumnach, sumy kwot w komorkach. Brak kombinacji pokaz jako zero.
19. Dodaj laczna sprzedaz miesiaca. Styczen ma dac 380, luty 200. Ponowne wykonanie obliczenia nie moze podwoic sum.
20. Utworz drugi pivot z liczba zamowien. CZ ma 0 zamowien w styczniu oraz 1 w lutym mimo zerowego przychodu.
21. Przenies miesiac do zwyklej kolumny, a nastepnie przez melt przygotuj sales_month, country i total_revenue. Ma byc szesc wierszy; nie dolicz kolumny sumy jako kolejnego kraju.
22. Sprawdz, ze suma raportu dlugiego wynosi 580 i zgadza sie z suma paid na wejsciu. Nie zmieniaj monthly_orders.

## E. Zastosowanie na CSV

Utworz projekt commerce_pipeline wedlug problemow 26-33. Skopiuj [orders.csv](../materialy/dane/orders.csv) i [customers.csv](../materialy/dane/customers.csv) do data/raw.

23. Utworz moduly ingestion.py, schemas.py, transformations.py i pipeline.py w pakiecie oraz cienki main.py w katalogu glownym. Sam import main nie moze przetwarzac plikow.
24. Odczytaj CSV jako tekst z dokladna kontrola naglowka i szerokosci rekordow. Dodaj record_number, liczony od 1 po naglowku.
25. Normalizuj status i ID. Dopuszczaj tylko paid, pending i cancelled. Nie zamieniaj ID na int i nie usuwaj zer wiodacych.
26. Przelicz tekstowe kwoty dokladnie na grosze. Odrzucaj brak, pusta wartosc, niepoprawny zapis, ujemna lub nieskonczona kwote oraz ulamek grosza. Nie zaokraglaj do poprawnej wartosci.
27. Odrzuc wszystkie wystapienia powielonego ID zamowienia, takze pierwsze. Wadliwy rekord ma dostac przyczyne i zachowac oryginalne pola.
28. Sprawdz unikalnosc i wymagane dane klientow. Nieznanego klienta odrzuc przy joinie; pusty kraj istniejacego klienta pokaz jako UNKNOWN.
29. Policz raport paid per kraj. Zachowaj zerowe paid. Wynik sortuj po przychodzie malejaco, potem po kraju.
30. Sprawdz puste wejscie, brak paid, bledny rekord i bledna tabele klientow. Przy poprawnym pustym schemacie wynik ma zachowac kolumny i typy.
31. Sprawdz, ze kazdy record_number trafil dokladnie raz do poprawnych albo odrzuconych. Oryginalne CSV musza pozostac bez zmian.

Wynik tej czesci: 15 raw, 8 poprawnych, 7 odrzuconych; 6 paid i 44050 groszy. Raport: DE 4/32000, PL 1/12050, UNKNOWN 1/0. Data ordered_at pozostaje jeszcze tekstem; jej walidacja pojawi sie w kolejnej lekcji.

