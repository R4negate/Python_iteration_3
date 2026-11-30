# 03. Zadanie: normalizacja zamowien i raport po kraju

[Powrot do lekcji](../teoria/03_pandas_transformacje_i_joiny.md)

## Stan wejsciowy

Pracuj na tym samym projekcie commerce_pipeline po lekcji 02.
Potrzebujesz utwardzonego odczytu, pakietu z __init__.py oraz
oryginalnych orders.csv i customers.csv w data/raw.
Wystarcza Python 3.12+ i Pandas. Nie instaluj kolejnych bibliotek.

Fikcyjny sklep potrzebuje raportu paid wedlug kraju klienta.
Nie kazdy odczytany rekord jest poprawnym zamowieniem.
Kazde zamowienie ma zostac przyjete albo odrzucone z przyczyna.
Wadliwy wymiar klientow ma przerwac proces zamiast dac mylacy raport.

## Zakres implementacji

1. Zastap `commerce_pipeline/schemas.py` modulem z lekcji: zachowaj
   stale wejscia i dodaj schematy normalizacji, odrzutow i raportu,
   takze dla pustych wynikow.
2. Utworz `commerce_pipeline/transformations.py` i zaimplementuj
   required_text, normalize_identifier oraz parse_amount_cents.
3. Dodaj normalize_orders(raw), zwracajace clean i rejected.
   Nie zmieniaj raw i nie sprawdzaj jeszcze dat.
4. Dodaj normalize_customers(raw). Bledny wymiar jest bledem dostawy.
5. Dodaj enrich_orders(clean, customers), zwracajace enriched i odrzuty
   osieroconych zamowien.
6. Dodaj build_country_report(enriched), zwracajace raport tylko paid.
7. W `commerce_pipeline/pipeline.py` umiesc przebieg `run_lesson()`.
   W `main.py` pozostaw import, wywolanie funkcji oraz punkt wejscia.
   Kod wykonywany podczas importu nie moze odczytywac CSV.
8. Pokaz raport i wszystkie odrzuty uporzadkowane po record_number.
   Dodaj kontrole liczby raw = enriched + rejected.

Buduj etap w kolejnosci z lekcji: male walidatory, dokladny konwerter
kwot, normalizacja zamowien, tabela klientow i join, a na koncu raport.
Po kazdym kroku uruchom odpowiadajaca mu probe konsolowa z lekcji.
Demonstracje map, duplicated, merge i groupby sa osobnymi przykladami
konsolowymi. run_lesson ma wywolywac pelne funkcje etapu; sprawdzanie kwot
z dostawy nalezy do obslugi pojedynczego rekordu w normalize_orders.

## Reguly akceptacji danych

ID po strip ma zawierac tylko cyfry ASCII i co najmniej jedna niezerowa
cyfre. ID pozostaje tekstem: zera wiodace nie znikaja.
Status po strip/lower musi nalezec do paid, pending, cancelled.
Nowe, nieznane i puste wartosci sa odrzucane, nie domyslnie akceptowane.

Kwote parsuj z tekstu przez Decimal, bez posredniej konwersji na float.
Akceptuj przecinek lub kropke, wartosc skonczona i nieujemna,
dokladna liczbe groszy oraz limit 10**12 groszy wlacznie.
Nie zaokraglaj ulamka grosza. Dodatkowe zera w 1.000 nie stanowia bledu.
Nie naprawiaj NaN, bad ani pustej kwoty zerem.
Techniczne pole amount_cents przechowuje grosze PLN jako int64.

Wykryj powtorzenia order_id po normalizacji klucza.
Odrzuc wszystkie wystapienia powtorzonego poprawnego ID, rowniez gdy
inny element jednego z tych rekordow jest wadliwy.
Nie wybieraj arbitralnie pierwszego ani ostatniego rekordu.

Klient ma unikalne, poprawne customer_id i niepusta customer_name.
Kraj normalizuj przez strip/upper; pusty kraj ma wartosc UNKNOWN.
Nie oznacza ona braku klienta. Klient 3 istnieje i moze miec zamowienie za zero.

Uzyj left merge po customer_id, validate="many_to_one" oraz indicator=True.
Osierocone zamowienia musza trafic do odrzutow, a nie zniknac w inner join.
Wadliwy wymiar ma byc odrzucony rowniez przy bezposrednim wywolaniu enrich_orders.

## Schematy i raport

Odrzuty zachowuja wszystkie piec surowych pol CSV, record_number
i rejection_reason. Nie nadpisuj surowego statusu jego znormalizowana wersja.
record_number oznacza numer rekordu CSV od 1, nie numer linii.
Powtorzone order_id maja dwa odrebne record_number.

Normalizacja dodaje amount_cents i zachowuje ordered_at bez zmian.
Prywatna migawka _raw_record sluzy do wiernych pozniejszych odrzutow.
Nie jest polem raportu ani przyszlego eksportu.

Raport ma dokladnie country, paid_orders_count i paid_revenue_cents.
Grupuj przez Pandas groupby i nazwane agregacje.
Sortuj przychod malejaco, a przy remisie kraj rosnaco.
Poprawne paid za zero musi zwiekszyc licznik.
Kontrola nieujemnych calkowitych kwot i sumy Python int przed agregacja
ma zapobiegac przepelnieniu int64.
Brak paid ma dac pusta typowana tabele, nie blad ani brak kolumn.

## Proby lokalne

Uruchom `python main.py` na oryginalnych danych i porownaj wynik
z oczekiwanym wynikiem etapu 03 w lekcji.
Wymagany wynik: 15 rekordow wejsciowych, 9 po normalizacji i 8 po joinie,
7 odrzutow o record_number 5, 6, 7, 8, 12, 13, 14 oraz 6 paid.
Raport: DE 4/32000, PL 1/12050, UNKNOWN 1/0; lacznie 44050 groszy.
Nastepnie wykonaj proby na kopiach tabel, nie w data/raw:

- puste tabele obu CSV z zachowanymi kolumnami, np. raw.iloc[:0].copy();
- bledna kwota w pierwszym rekordzie: odrzut rekordu, pozostale sa sprawdzane;
- wszystkie zamowienia z nieznanym statusem;
- poprawne pending i cancelled, lecz brak paid;
- brakujacy klient, przy poprawnym kraju innego klienta;
- powtorzony klucz klienta po strip i pusta nazwa klienta;
- powtorzone order_id, z ktorych jeden rekord ma bad w amount;
- kwota zero, graniczna, ponad limit i ulamek grosza;
- remisy przychodu dla dwoch krajow.

Dodaj wykonywalne sprawdzenia z assert lub testy pytest: sprawdzaj wynik,
odrzuty i oczekiwane wyjatki. Sekcja 8 lekcji zawiera kompletne przyklady
importow i przygotowania kopii tabel. Sprawdz takze typy pustych tabel
oraz record_number: sam zgodny licznik nie wykryje zamiany rekordow.

## Wynik zadania

ordered_at zachowaj bez zmian; zamowienie 1011 przechodzi ten etap.
Wyniki pozostaja tabelami w pamieci i sa drukowane w terminalu.
Importy ogranicz do modulow utworzonych do konca lekcji 03.

Oddaj kod projektu, kod sprawdzen lub testow oraz wyniki `python main.py`
i uruchomionych sprawdzen. Osobny opis pisemny nie jest wymagany.

