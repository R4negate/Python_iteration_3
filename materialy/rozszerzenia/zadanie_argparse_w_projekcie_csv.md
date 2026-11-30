# Uzupelnienie projektu CSV: zadanie argparse

[Warsztat projektowy](argparse_w_projekcie_csv.md)

Rozwin istniejacy commerce_pipeline. Ten sam kod ma przetworzyc rozne dostawy i okresy bez edytowania sciezek lub dat w plikach Pythona.

Punktem startowym jest projekt po [uzupelnieniu Pydantic](pydantic_w_projekcie_csv.md), nie same male przyklady z samodzielnej lekcji 05.

## Polecenie

1. Dodaj wymagane argumenty --orders, --customers i --output-dir.
2. Dodaj opcjonalne --start i --end w formacie YYYY-MM-DD. Dotycza dat UTC; obie daty graniczne naleza do okresu.
3. Przekaz ustawienia do PipelineConfig. Sprawdz istnienie i odrebnosc plikow, poprawny zakres dat oraz brak kolizji wyjscia z wejsciem.
4. Pozostaw reguly biznesowe w dotychczasowych modulach. main ma przyjac konfiguracje, uruchomic pipeline, wypisac podsumowanie i zwrocic kod.
5. Podsumuj raw_count, clean_count, rejected_count, selected_count, out_of_period_count, paid_count i paid_revenue_cents.
6. Zwroc kod 0 po sukcesie, 2 dla blednych argumentow lub konfiguracji i 1 dla bledu przetwarzania dostawy.
7. --help ma pokazac sposob uzycia bez przetwarzania plikow. Import main nie moze uruchamiac pipeline'u.
8. Wykonaj uruchomienie bez zakresu, za sierpien 2024 UTC i z niepoprawnym zakresem. Powtorne poprawne uruchomienie ma zastapic poprzedni wynik, nie dopisac go ponownie.
9. Nie modyfikuj surowych CSV i nie publikuj nowych wynikow po bledzie konfiguracji.

## Sprawdzenie

- Bez filtra: 15 raw, 7 clean, 8 rejected, 7 selected, 0 poza okresem, 5 paid, 41050 groszy.
- Za 2024-08-01..2024-08-31 UTC: 5 selected, 2 poza okresem, 8 rejected, 3 paid, 20050 groszy.
- Brak --orders, nieistniejacy plik i start pozniejszy od end: kod 2.
- Plik o blednym naglowku, ale poprawnej sciezce: kod 1.
- Wznowienie z tym samym wejsciem nie powiela zadnych wierszy w wynikach.
