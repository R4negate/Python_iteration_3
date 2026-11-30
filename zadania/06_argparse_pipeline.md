# 06. Cwiczenia: argparse i konfiguracja

[Powrot do lekcji](../teoria/06_argparse_pipeline.md)

Zestaw zawiera 10 zadan.

Odpowiedzia jest kod Python oraz wyniki uruchomien. Pracuj w osobnym katalogu. Nie czytaj danych z CSV i nie rozbudowuj projektu. Skrypty maja byc bezpieczne do importowania: bez odczytu argumentow i drukowania wynikow podczas importu.

## 1. Wymagany argument i pomoc

Utworz welcome.py z wymagana opcja --name. Po uruchomieniu ma wypisac Hello, i podane imie. Sprawdz imie jednowyrazowe, imie ze spacja, brak opcji i --help. Brak wymaganego argumentu ma dac kod 2, a pomoc kod 0.

## 2. Typ, lista wyboru i flaga

Utworz settings.py z opcjami:

- --min-amount-grosze: int, domyslnie 0.
- --status: tylko paid, pending albo cancelled, domyslnie paid.
- --verbose: flaga logiczna, domyslnie False.

Wypisz odczytane wartosci i ich typy. Sprawdz wariant domyslny, inne poprawne wartosci, niepoprawny tekst zamiast liczby oraz status refunded. Nieznane opcje i skrocone nazwy maja byc odrzucane.

W tej czesci sprawdzamy konwersje int; kontrole nieujemnej wartosci dodasz w zadaniu 4.

## 3. Sciezka jako argument

Utworz path_check.py z wymagana opcja --input zamieniana na Path. Wypisz nazwe pliku oraz informacje, czy wskazuje istniejacy plik. Nie odczytuj zawartosci i nie tworz brakujacego pliku.

Sprawdz na osobnym pustym pliku utworzonym do cwiczenia oraz na nieistniejacej sciezce. Brak pliku ma dac wynik False z is_file, nie blad samej konwersji tekstu na Path.

## 4. Konfiguracja oddzielona od wyboru rekordow

```python
orders = [
    {"order_id": 101, "status": "paid", "amount_grosze": 12000},
    {"order_id": 102, "status": "pending", "amount_grosze": 8000},
    {"order_id": 103, "status": "paid", "amount_grosze": 0},
    {"order_id": 104, "status": "paid", "amount_grosze": 25000},
]
```

Utworz report.py z zamrozona dataclass ReportConfig: status, min_amount_grosze i limit. Status musi nalezec do paid/pending/cancelled, minimum byc nieujemnym int, a limit dodatnim int; bool nie jest poprawna liczba ustawienia. Kontrola ma dzialac takze przy tworzeniu konfiguracji bez terminala.

Parser ma opcje --status (domyslnie paid), --min-amount-grosze (0) i --limit (5). Funkcja select_orders otrzymuje dane i konfiguracje, a nastepnie zwraca pierwsze pasujace rekordy w kolejnosci wejsciowej. Nie sortuj ich po kwocie i nie zmieniaj orders.

main ma odczytac ustawienia, wywolac wybor i wypisac ID. Wariant domyslny zachowuje zerowe paid. Import report nie uruchamia wyboru.

## 5. Sprawdzenie kodow zakonczenia i bledow

Uruchom skrypty jako osobne procesy Pythona i sprawdz kod zakonczenia oraz przechwycone wyjscie:

- report.py bez opcji: sukces, ID [101, 103, 104].
- report.py --min-amount-grosze 10000 --limit 1: sukces, ID [101].
- report.py --status pending: sukces, ID [102].
- report.py --help: pomoc bez listy ID, kod 0.
- welcome.py bez --name: kod 2.
- report.py z --status refunded, --limit 0, --limit -1, --limit abc, --min-amount-grosze -1 lub nieznana opcja: kazdorazowo kod 2 i brak listy ID na stdout.

Osobno sprawdz tworzenie konfiguracji z minimum lub limitem typu bool oraz zaimportowanie skryptow bez skutkow ubocznych. Nie przechwytuj bledow przez udawany sukces.

## 6. Dolna i gorna granica kwoty

W osobnym bounded_report.py rozwin wariant z zadania 4 o opcjonalne --max-amount-grosze. Brak tej opcji oznacza brak gornej granicy, a podane 0 jest rzeczywista granica.

Konfiguracja ma przechowywac maksimum jako int albo None. Podane maksimum musi byc nieujemnym int, nie bool. Przy obu granicach minimum nie moze przekraczac maksimum. Kontrola dziala w terminalu i przy programowym tworzeniu konfiguracji.

Wybor uwzglednia obie granice wlacznie. Sprawdz brak maksimum, przedzial 0..0, 12000..12000 oraz 12001..25000 na orders z zadania 4. Odwrocony zakres ma dac kod 2, nie pusty poprawny raport.

## 7. Sciezki ze spacjami i nazwy opcji

Utworz file_options.py z wymaganymi --input oraz --output-dir jako Path. Skrypt nie czyta ani nie zapisuje plikow. Wypisuje nazwe pliku wejsciowego, nazwe katalogu wyjsciowego oraz faktyczne typy obu argumentow.

Uruchom go z wartosciami incoming orders/orders 01.csv oraz daily reports. Obie wartosci maja dotrzec w calosci, nie jako kilka argumentow. Nie wymagaj istnienia tych sciezek.

W kodzie odczytaj output_dir jako atrybut Namespace. Sprawdz tez brak --output-dir oraz nieznana opcje: maja zakonczyc proces kodem 2.

## 8. Taka sama konfiguracja z kodu i terminala

Wykorzystaj bounded_report.py z zadania 6. Utworz programowo konfiguracje paid z minimum 12000, maksimum 12000 i limitem 2. Druga konfiguracje uzyskaj przez funkcje odczytujaca podana liste argumentow.

Sprawdz rownosc ustawien oraz wynikow wyboru na orders. Nastepnie w tym samym procesie odczytaj konfiguracje z pustej listy argumentow. Ma miec pierwotne wartosci domyslne, a nie minimum, maksimum lub limit z poprzedniego wywolania.

Sprawdz tez programowe odrzucenie maksimum typu bool oraz maksimum mniejszego od minimum. Import modulu nie moze odczytywac rzeczywistych argumentow uruchomienia.

## 9. Macierz uruchomien jako dane testowe

Dla bounded_report.py przygotuj liste przypadkow zawierajacych argumenty, oczekiwany kod i oczekiwane ID albo informacje, ze wynikiem ma byc pomoc lub blad. Lista ma obejmowac:

- paid, zakres 0..0: [103], kod 0;
- paid, zakres 12000..12000: [101], kod 0;
- paid, zakres 12001..25000: [104], kod 0;
- --help: pomoc bez wyboru rekordow, kod 0;
- minimum 25000 i maksimum 12000: kod 2;
- maksimum abc, status refunded albo nieznana opcja: kazdorazowo kod 2.

Uruchom kazdy przypadek jako osobny proces tym samym interpreterem co sprawdzajacy kod. Przechwyc stdout i stderr, sprawdz oczekiwania i wypisz podsumowanie liczby poprawnie sprawdzonych przypadkow. Nie uzywaj shell=True ani nie uznawaj oczekiwanego kodu 2 za blad testu.

## 10. Ten sam wybor, dwa formaty wyniku

```python
summary_orders = [
    {"order_id": 201, "country": "PL", "status": "paid", "amount_grosze": 12000},
    {"order_id": 202, "country": "DE", "status": "paid", "amount_grosze": 0},
    {"order_id": 203, "country": "PL", "status": "pending", "amount_grosze": 7000},
    {"order_id": 204, "country": "DE", "status": "cancelled", "amount_grosze": 2000},
]
```

Utworz samodzielny summary.py. Ma obslugiwac --status (paid/pending/cancelled, domyslnie paid), opcjonalne --country (PL/DE, brak oznacza oba kraje) i --format (ids/total, domyslnie ids).

Format ids wypisuje liste ID w kolejnosci wejsciowej, total sume amount_grosze wybranych rekordow jako liczbe calkowita. Nie przeliczaj na float.

Sprawdz paid bez kraju, paid dla DE oraz pending dla DE w obu formatach. Pusty poprawny wybor oznacza [] albo 0 i kod 0. Nieznany kraj, format lub status ma dac kod 2. Import modulu nie moze wypisac podsumowania.

