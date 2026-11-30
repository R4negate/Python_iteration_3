# 02. Daty i strefy czasowe: problemy i rozwiazania

[Cwiczenia](../zadania/02_daty_i_strefy_czasowe.md)

Przyklady uruchamiamy w jednym pliku lub konsoli. Nie potrzebujemy plikow z danymi ani projektu z poprzedniej lekcji. Korzystamy z Pythona 3.12+ i Pandas. Do przykladow z nazwanymi strefami zainstaluj tez dane stref:

```powershell
python -m pip install pandas tzdata
```

## 1. Problem: data przyszla jako tekst

"2024-08-01" to string. Sam tekst nie sprawdza, czy dzien istnieje w kalendarzu, i nie sluzy do obliczania roznic czasu.

**Rozwiazanie:** zamieniamy tekst na date albo datetime.

```python
from datetime import date, datetime, timedelta

day = date.fromisoformat("2024-08-01")
meeting = datetime.fromisoformat("2024-08-01T10:30:00")

print(day)
print(meeting)
print(day + timedelta(days=1))
print((date(2024, 8, 3) - day).days)
```

Wynik: 2024-08-01, 2024-08-01 10:30:00, 2024-08-02 oraz 2.

- date przechowuje dzien kalendarzowy, bez godziny.
- datetime przechowuje date oraz godzine.
- fromisoformat odczytuje zapis ISO: rok-miesiac-dzien, opcjonalnie godzine oddzielona litera T.
- timedelta(days=1) oznacza jeden dzien; dodanie go przesuwa date na nastepny dzien. Odejmowanie dat tez daje timedelta. Atrybut days odczytuje liczbe dni roznicy.

Data urodzenia moze byc date. Moment zlozenia zamowienia wymaga datetime oraz informacji o strefie, ktora dodamy za chwile.

## 2. Problem: nie wiadomo, jak odczytac 01/08/2024

To moze byc 1 sierpnia albo 8 stycznia. Sam zapis nie rozstrzyga, jakiej kolejnosci uzywa dostawca.

**Rozwiazanie:** ustalamy format wejscia, zamiast go zgadywac.

```python
from datetime import datetime

parsed = datetime.strptime("01/08/2024 10:30", "%d/%m/%Y %H:%M")
print(parsed.isoformat())
print(parsed.strftime("%d.%m.%Y"))
```

Wynik: 2024-08-01T10:30:00 oraz 01.08.2024.

strptime odczytuje tekst wedlug podanego wzorca; strftime zapisuje obiekt jako sformatowany tekst. %d to dzien, %m miesiac, %Y czterocyfrowy rok, %H godzina, a %M minuta. Wielkosc liter ma znaczenie.

Poprawny wzorzec nie naprawi nieistniejacej daty:

```python
from datetime import date

try:
    date.fromisoformat("2024-02-30")
except ValueError:
    print("Bledna data")
```

Wynik to Bledna data. Nie zastepujemy takiego bledu dzisiejsza data ani innym dniem.

## 3. Problem: 10:00 nie wskazuje jednej chwili na swiecie

10:00 w Warszawie i 10:00 w Nowym Jorku to rozne momenty.

**Rozwiazanie:** przy zapisie momentu zdarzenia zachowujemy informacje o przesunieciu wzgledem UTC.

UTC jest wspolnym punktem odniesienia dla zegarow. +02:00 oznacza, ze lokalny zegar pokazuje dwie godziny wiecej niz UTC. Z oznacza UTC, czyli przesuniecie +00:00.

```python
from datetime import datetime, timezone

local = datetime.fromisoformat("2024-08-01T10:00:00+02:00")
utc = local.astimezone(timezone.utc)

print(local.isoformat())
print(utc.isoformat())
print(local == utc)
```

Wynik:

```text
2024-08-01T10:00:00+02:00
2024-08-01T08:00:00+00:00
True
```

To ta sama chwila, tylko inaczej pokazana na zegarze. astimezone przelicza czas, a isoformat zapisuje go jako tekst.

datetime bez informacji o strefie nazywamy naive; z informacja pozwalajaca wyznaczyc przesuniecie od UTC nazywamy aware.

```python
from datetime import datetime

without_zone = datetime.fromisoformat("2024-08-01T10:00:00")
print(without_zone.tzinfo is None)
```

Wynik True oznacza brak informacji o strefie, nie UTC. Przed porownywaniem lub odejmowaniem chwil potrzebujemy tej informacji. Porzadkowe porownanie naive z aware, np. operatorem <, wywola TypeError.

## 4. Problem: Warszawa nie ma przez caly rok offsetu +02:00

Staly offset nie przechowuje zasad zmiany czasu. Dla Warszawy +02:00 pasuje do pokazanego dnia letniego, ale nie do zimowego.

**Rozwiazanie:** do wyswietlania lokalnego czasu uzywamy nazwanej strefy.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

warsaw = ZoneInfo("Europe/Warsaw")

for text in ["2024-07-01T12:00:00Z", "2024-01-01T12:00:00Z"]:
    moment = datetime.fromisoformat(text)
    print(moment.astimezone(warsaw).isoformat())
```

Wynik:

```text
2024-07-01T14:00:00+02:00
2024-01-01T13:00:00+01:00
```

ZoneInfo korzysta z regul danej strefy. Europe/Warsaw to nazwa strefy, a +02:00 to tylko konkretne przesuniecie zegara.

Przy jesiennej zmianie czasu lokalne 02:30 wystepuje dwa razy. Przy wiosennej niektore godziny nie wystepuja wcale. Dlatego sam lokalny tekst bez offsetu moze nie wystarczyc do ustalenia chwili.

## 5. Problem: podmiana strefy zmienila znaczenie daty

**Rozwiazanie:** odrozniamy przeliczenie czasu od przypisania informacji o strefie.

```python
from datetime import datetime, timezone

source = datetime.fromisoformat("2024-08-01T10:00:00+02:00")

print(source.replace(tzinfo=timezone.utc).isoformat())
print(source.astimezone(timezone.utc).isoformat())
```

Wynik to odpowiednio 2024-08-01T10:00:00+00:00 oraz 2024-08-01T08:00:00+00:00.

replace podmienil informacje o strefie i zostawil 10:00, przez co wskazal inna chwile. astimezone zachowal chwile i poprawnie przeliczyl godzine na 08:00 UTC. Do konwersji uzywamy astimezone, nie replace.

## 6. Problem: zrodlo podaje lokalny czas bez strefy

Dostawca potwierdzil, ze wszystkie jego daty sa lokalnym czasem Warszawy. Nie mozemy potraktowac ich jako UTC, bo przesunelibysmy moment zdarzenia.

**Rozwiazanie:** najpierw przypisujemy znana strefe, potem przeliczamy na UTC.

```python
import pandas as pd

local_times = pd.Series(["2024-08-01 10:00:00"])
parsed_local = pd.to_datetime(local_times, format="%Y-%m-%d %H:%M:%S")

warsaw_times = parsed_local.dt.tz_localize(
    "Europe/Warsaw",
    ambiguous="raise",
    nonexistent="raise",
)
utc_times = warsaw_times.dt.tz_convert("UTC")

print(utc_times.iloc[0].isoformat())
```

Wynik to 2024-08-01T08:00:00+00:00.

- .dt udostepnia operacje daty i czasu dla calej kolumny.
- tz_localize przypisuje strefe danym, ktore jej jeszcze nie maja. Nie zmienia wskazania lokalnego zegara.
- tz_convert przelicza czas, ktory juz ma strefe.
- ambiguous="raise" zatrzymuje obliczenie przy powtorzonej godzinie, np. 2024-10-27 02:30:00.
- nonexistent="raise" zatrzymuje obliczenie przy godzinie, ktora nie wystapila, np. 2024-03-31 02:30:00.

Zatrzymanie pozwala wyjasnic niejednoznacznosc z dostawca. Nie wybieramy losowo jednego wystapienia godziny. Jesli nie znamy strefy zrodla, nie przypisujemy Warszawy ani UTC na podstawie domyslu.

## 7. Problem: kolumna zawiera rozne offsety i bledne daty

**Rozwiazanie:** odczytujemy poprawne chwile jako UTC, a nieodczytane wartosci oddzielamy.

W tym przykladzie wszystkie poprawne teksty maja jawny offset albo Z. Nie dopuszczamy dat bez informacji o strefie.

```python
import pandas as pd

events = pd.DataFrame([
    {"event_id": 1, "occurred_at": "2024-08-01T02:00:00+02:00"},
    {"event_id": 2, "occurred_at": "2024-08-31T23:59:59.999999Z"},
    {"event_id": 3, "occurred_at": "2024-09-01T00:00:00Z"},
    {"event_id": 4, "occurred_at": "2024-02-30T10:00:00Z"},
    {"event_id": 5, "occurred_at": None},
])

parsed_events = events.copy()
parsed_events["occurred_at_utc"] = pd.to_datetime(
    parsed_events["occurred_at"],
    format="ISO8601",
    utc=True,
    errors="coerce",
)

clean_events = parsed_events.loc[parsed_events["occurred_at_utc"].notna()].copy()
invalid_events = parsed_events.loc[parsed_events["occurred_at_utc"].isna()].copy()

print(clean_events["event_id"].tolist())
print(invalid_events["event_id"].tolist())
```

Wynik to [1, 2, 3] oraz [4, 5].

format="ISO8601" okresla rodzaj zapisu. utc=True przelicza daty z offsetami na wspolna strefe UTC. errors="coerce" zamienia nieodczytane daty na NaT, czyli brak daty lub czasu. isna i notna pozwalaja je rozdzielic; oryginalny tekst nadal mamy w occurred_at.

Wazne: utc=True samo nie sprawdza, czy tekst zawieral strefe. Poprawna date bez offsetu uzna za UTC. Uzywamy tego wariantu wtedy, gdy znamy taki sposob zapisu danych; dla lokalnych dat bez strefy stosujemy rozwiazanie z problemu 6.

## 8. Problem: raport pomija koncowke miesiaca albo wybiera zly dzien

23:59:59 nie obejmuje ulamkow ostatniej sekundy. Dodatkowo ta sama chwila moze nalezec do roznych dni w UTC i w Warszawie.

**Rozwiazanie:** najpierw wybieramy strefe raportu, potem granice okresu. Stosujemy poczatek wlacznie i poczatek nastepnego okresu wylacznie.

Kontynuujemy na clean_events z problemu 7:

```python
import pandas as pd

start = pd.Timestamp("2024-08-01T00:00:00Z")
end = pd.Timestamp("2024-09-01T00:00:00Z")

mask = (
    (clean_events["occurred_at_utc"] >= start)
    & (clean_events["occurred_at_utc"] < end)
)
august_events = clean_events.loc[mask].copy()
print(august_events["event_id"].tolist())

moment = pd.Series(pd.to_datetime(["2024-08-31T23:30:00Z"], utc=True))
print(moment.dt.date.astype(str).tolist())
print(moment.dt.tz_convert("Europe/Warsaw").dt.date.astype(str).tolist())
```

Wynik to [1, 2], nastepnie ['2024-08-31'] i ['2024-09-01'].

Maska obejmuje caly sierpien UTC, w tym 23:59:59.999999. Polnoc 1 wrzesnia juz do niego nie nalezy. Wiersz poza okresem nie staje sie przez to blednym rekordem.

.dt.date pobiera dzien kalendarzowy. Gdy raport ma byc wedlug dni Warszawy, najpierw wykonujemy tz_convert("Europe/Warsaw"), a dopiero potem pobieramy date. Nie obcinamy tekstu do pierwszych dziesieciu znakow, aby ustalic dzien raportu.

## Najwazniejsze rozroznienia

| Potrzeba | Rozwiazanie |
| --- | --- |
| Odczyt znanego formatu tekstu | fromisoformat lub strptime |
| Dzien bez godziny | date |
| Jednoznaczna chwila zdarzenia | datetime z informacja o strefie |
| Lokalny czas bez strefy, ktorej nazwe znamy | tz_localize |
| Przeliczenie czasu z istniejaca strefa | astimezone albo tz_convert |
| Nieodczytana data w Pandas | NaT i osobne sprawdzenie brakow |
| Caly miesiac | poczatek <= czas < poczatek kolejnego miesiaca |

## Dokumentacja

- [Python: datetime i formaty dat](https://docs.python.org/3.12/library/datetime.html)
- [Python: nazwane strefy ZoneInfo](https://docs.python.org/3.12/library/zoneinfo.html)
- [Pandas: to_datetime](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
- [Pandas: tz_localize](https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.tz_localize.html)
