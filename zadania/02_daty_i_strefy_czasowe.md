# 02. Cwiczenia: daty i strefy czasowe

[Powrot do lekcji](../teoria/02_daty_i_strefy_czasowe.md)

Zestaw zawiera 10 zadan.

Odpowiedzia jest kod Python i wyniki jego dzialania. Kazde zadanie wykonaj niezaleznie, bez plikow CSV i bez rozbudowy projektu. Nie zmieniaj danych wejsciowych.

## 1. Data w znanym formacie

```python
texts = ["01/08/2024", "15/08/2024", "31/02/2024", ""]
```

Odczytaj teksty jako daty w formacie dzien/miesiac/rok. Przygotuj osobne listy poprawnych dat i tekstow, ktorych nie mozna odczytac. Do kazdej poprawnej daty oblicz date nastepnego dnia. Nie zastepuj blednej wartosci dzisiejsza data.

## 2. Rozne zegary, ta sama chwila

```python
timestamps = [
    "2024-08-01T10:00:00+02:00",
    "2024-08-01T08:00:00Z",
    "2024-08-01T03:00:00-05:00",
]
```

Zamien wszystkie teksty na datetime w UTC. Wypisz je w ISO i sprawdz kodem, czy reprezentuja ten sam moment.

## 3. Czas Warszawy i jesienna zmiana zegara

```python
moments_utc = ["2024-07-01T12:00:00Z", "2024-01-01T12:00:00Z"]
repeated_hour = ["2024-10-27T02:30:00+02:00", "2024-10-27T02:30:00+01:00"]
```

Przelicz moments_utc na Europe/Warsaw i wypisz wyniki razem z offsetami. Osobno przelicz repeated_hour na UTC i oblicz rzeczywista roznice miedzy druga a pierwsza chwila. Nie usuwaj informacji o strefie przed odejmowaniem.

## 4. Lokalna godzina bez informacji o strefie

```python
import pandas as pd

local_times = pd.Series(["2024-08-01 10:00:00", "2024-01-01 10:00:00"])
```

Dostawca potwierdzil, ze sa to lokalne godziny Warszawy. Odczytaj je, przypisz poprawna strefe i przelicz na UTC. Nie traktuj wejsciowych godzin jako UTC. Dla czasu niejednoznacznego lub nieistniejacego obliczenie ma zglaszac blad zamiast wybierac domyslny wariant.

## 5. Sierpien UTC i dzien lokalny

```python
import pandas as pd

events = pd.DataFrame([
    {"event_id": 1, "occurred_at": "2024-08-01T00:00:00Z"},
    {"event_id": 2, "occurred_at": "2024-08-31T23:59:59.999999Z"},
    {"event_id": 3, "occurred_at": "2024-09-01T00:00:00Z"},
    {"event_id": 4, "occurred_at": "2024-08-01T00:30:00+02:00"},
    {"event_id": 5, "occurred_at": "bad"},
    {"event_id": 6, "occurred_at": None},
])
```

Wszystkie poprawne teksty na wejsciu maja jawny offset albo Z. Dodaj osobna kolumne czasu UTC i oddziel wiersze z nieodczytana data. Z poprawnych wybierz caly sierpien UTC, obejmujac ulamki ostatniej sekundy miesiaca. Rekordy poza okresem pozostaja poprawne.

Do wszystkich poprawnych rekordow dopisz dzien w UTC i dzien w Warszawie. Dzien wyznacz dopiero po przeliczeniu na odpowiednia strefe. Wypisz ID z sierpnia, ID z nieodczytana data oraz rekordy, dla ktorych dzien UTC i Warszawy sa rozne.

## 6. Czas trwania mimo roznych zegarow

```python
runs = [
    {"run_id": 1, "started_at": "2024-08-01T10:00:00+02:00", "finished_at": "2024-08-01T08:45:00Z"},
    {"run_id": 2, "started_at": "2024-10-27T02:50:00+02:00", "finished_at": "2024-10-27T02:10:00+01:00"},
    {"run_id": 3, "started_at": "2024-08-01T10:00:00Z", "finished_at": "2024-08-01T09:59:00Z"},
    {"run_id": 4, "started_at": "2024-08-01T10:00:00Z", "finished_at": "2024-08-01T10:00:00Z"},
]
```

Oblicz rzeczywisty czas trwania kazdego uruchomienia jako calkowite duration_seconds. Wszystkie teksty maja poprawny zapis i jawny offset. Zero sekund jest poprawne, ale koniec wczesniejszy od poczatku oznacza odrzucenie rekordu z przyczyna finish_before_start.

Zwroc osobno poprawne rekordy z run_id i duration_seconds oraz odrzucone z run_id i reason. Nie porownuj samych lokalnych godzin i nie zamieniaj ujemnego wyniku na wartosc bezwzgledna.

## 7. Brak offsetu nie oznacza UTC

```python
values = [
    "2024-08-01T10:00:00+02:00",
    "2024-08-01T08:00:00Z",
    "2024-08-01T10:00:00",
    "2024-02-30T10:00:00Z",
    None,
    "   ",
]
```

Napisz funkcje odczytujaca jedna wartosc jako datetime w UTC. Wymagaj niepustego tekstu, poprawnej daty i jawnego offsetu lub Z. Wartosci niepoprawne maja zglaszac ValueError; brak offsetu ma miec inny komunikat niz niepoprawny kalendarz.

Zastosuj funkcje do listy, numerujac rekordy od 1. Przygotuj osobne wyniki z zaakceptowanymi chwilami i odrzutami zachowujacymi numer, oryginalna wartosc i powod. Nie pozwol, aby data bez strefy zostala automatycznie uznana za UTC.

## 8. Sprzedaz wedlug dnia Warszawy

```python
import pandas as pd

sales = pd.DataFrame([
    {"order_id": 1, "occurred_at": "2024-08-31T21:30:00Z", "status": "paid", "amount_grosze": 1000},
    {"order_id": 2, "occurred_at": "2024-08-31T22:30:00Z", "status": "paid", "amount_grosze": 2000},
    {"order_id": 3, "occurred_at": "2024-09-01T00:30:00+02:00", "status": "paid", "amount_grosze": 0},
    {"order_id": 4, "occurred_at": "2024-09-01T02:00:00Z", "status": "paid", "amount_grosze": 3000},
    {"order_id": 5, "occurred_at": "2024-09-01T03:00:00Z", "status": "pending", "amount_grosze": 9000},
])
```

Przygotuj raport sales_day, paid_orders_count, revenue_grosze wedlug dni Europe/Warsaw. Wszystkie daty sa poprawne i maja offset lub Z. Uwzgledniaj tylko paid, takze zerowe. Posortuj po dniu rosnaco.

Osobno wypisz ID oplaconych zamowien, ktore naleza do 1 wrzesnia w Warszawie. Nie wyznaczaj dnia przez obciecie oryginalnego tekstu ani przez pobranie dnia przed konwersja strefy.

## 9. Lokalne godziny, ktorych nie wolno odgadnac

```python
import pandas as pd

local_events = pd.DataFrame([
    {"event_id": 1, "local_time": "2024-08-01 10:00:00"},
    {"event_id": 2, "local_time": "2024-10-27 02:30:00"},
    {"event_id": 3, "local_time": "2024-03-31 02:30:00"},
    {"event_id": 4, "local_time": "2024-01-01 10:00:00"},
])
```

Dostawca potwierdzil strefe Europe/Warsaw. Teksty maja poprawny format kalendarzowy, ale niekoniecznie wskazuja jednoznaczna lokalna chwile.

Przygotuj clean_events z event_id i occurred_at_utc oraz rejected_events z oryginalnymi kolumnami i reason. Odrzuc godzine powtorzona oraz nieistniejaca z powodem unresolved_local_time. Pozostalych rekordow nie zatrzymuj przez blad jednego wiersza. Nie wybieraj pierwszego wystapienia godziny i nie przesuwaj nieistniejacej godziny na 03:00.

## 10. Ten sam pomiar zapisany z roznymi offsetami

```python
import pandas as pd

measurements = pd.DataFrame([
    {"measurement_id": 1, "device_id": "A", "measured_at": "2024-08-01T10:00:00+02:00", "value": 12},
    {"measurement_id": 2, "device_id": "A", "measured_at": "2024-08-01T08:00:00Z", "value": 12},
    {"measurement_id": 3, "device_id": "B", "measured_at": "2024-08-01T08:00:00Z", "value": 30},
    {"measurement_id": 4, "device_id": "A", "measured_at": "2024-08-01T08:00:00.001Z", "value": 13},
    {"measurement_id": 5, "device_id": "A", "measured_at": "2024-08-02T08:00:00Z", "value": 14},
])
```

Umowa z dostawca mowi, ze jedno urzadzenie wysyla jeden pomiar dla konkretnej chwili. Powtorzona para device_id i chwila oznacza kopie tego pomiaru; w tej probce wartosci kopii sa zgodne.

Przygotuj unique_measurements z measurement_id, device_id, measured_at_utc i value, zachowujac pierwsze wystapienie kazdej pary. Osobno zwroc duplicates z oryginalnymi kolumnami. Zachowaj kolejnosc wejsciowa. Nie uznawaj za duplikat pomiaru innego urzadzenia ani pomiaru o milisekunde pozniejszego.
