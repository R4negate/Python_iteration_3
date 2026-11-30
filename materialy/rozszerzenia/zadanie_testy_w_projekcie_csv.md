# Uzupelnienie projektu CSV: zadanie testy

[Warsztat projektowy](testy_w_projekcie_csv.md)

Dodaj testy do tego samego commerce_pipeline. Wyniki maja potwierdzac konkretne reguly danych i dzialanie calego przeplywu, nie tylko brak wyjatku.

## Polecenie

1. Przygotuj fixture wczytujace wymyslone CSV. Kazdy test powinien dostac niezalezne tabele.
2. Sprawdz konwersje kwot: poprawne zapisy, zero, przecinek, NaN, nieskonczonosc, ujemna wartosc i ulamek grosza.
3. Sprawdz normalizacje statusow i odrzucenie nieznanego statusu oraz pustej wymaganej wartosci w rekordzie. Brak wymaganej kolumny jest bledem schematu calej dostawy, a nie pojedynczym odrzutem.
4. Sprawdz odrzucenie wszystkich wystapien powielonego ID zamowienia i zatrzymanie dostawy przy powielonym ID klienta.
5. Sprawdz zamowienie nieznanego klienta oraz kraj UNKNOWN dla klienta bez kraju. Paid o kwocie zero ma pozostac w raporcie.
6. Sprawdz rozliczenie record_number: kazdy wejsciowy rekord wystepuje dokladnie raz w clean albo rejected. Poprawne rekordy poza okresem policz osobno.
7. Sprawdz daty na granicach sierpnia wedlug UTC i odrzucenie daty bez strefy.
8. Porownaj rzeczywisty raport Pandas z niezaleznie zapisanym expected, a potem wynik Polars z Pandas. Sprawdz tez kolejnosc raportu.
9. Zapisz i odczytaj pliki w tmp_path. Sprawdz typ kwoty, typ daty z UTC oraz wartosci po odczycie Parquet.
10. Dodaj przypadki: pusty plik z poprawnym naglowkiem, brak paid i wszystkie rekordy odrzucone. Puste wyniki maja zachowac schemat.
11. Sprawdz bledny schemat CSV oraz brak publikacji nowych wynikow po bledzie dostawy. Nie narusz istniejacych poprawnych wynikow przy bledzie przed etapem publikacji.
12. Uruchom CLI jako osobny proces. Sprawdz kody 0, 1 i 2, --help oraz import main bez skutkow ubocznych.
13. Uruchom pipeline dwukrotnie, sprawdz identyczne wartosci wynikow i brak zmian bajtow surowych CSV.
14. Nie mockuj wszystkich etapow testu pipeline'u. Odczyt i zapis lokalnych plikow maja wykonac sie naprawde.

## Sprawdzenie

Pelny zestaw daje 15 raw, 7 clean, 8 rejected i 41050 groszy z 5 paid. Raport ma w tej kolejnosci kraje DE, PL, UNKNOWN i przychody 29000, 12050, 0 groszy.

Zielony wynik ma wynikac z poprawnych asercji. Nie pomijaj wymaganych testow przez skip ani nie wylaczaj sprawdzania wartosci po niepowodzeniu.

Odpowiedzia sa testy, ewentualne poprawki pipeline'u i dzialajace python -m pytest -q. Testy nie moga wymagac dostepu do API ani prawdziwych danych klientow.
