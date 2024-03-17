# Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaston avulla.


## Päivämäärän muodostaminen
```python
import datetime # Pythonin sisäinen kirjasto aikamuotojen käsittelyyn


# Päiväyksen muodostaminen
year = 2023
month = 3
day = 17

date = datetime.datetime(year, month, day)
print(date)

```

## Kuluvan päivämäärän muodostaminen

```python
just_now = datetime.datetime.now()
print(just_now)
```

## Kahden päivämäärien ero päivinä

```python
def datediff(d1, d2):
    d1 = datetime.datetime.strptime(d1, "%Y-%m-%d")
    d2 = datetime.datetime.strptime(d2, "%Y-%m-%d")
    difference = abs((d2 - d1).days)
    return difference

ero = datediff('2023-03-17', '2023-01-20')
print(ero)
```

## Kahden kellonajan välinen ero

```python

def timediff(t1, t2):

    t1 = datetime.datetime.strptime(t1, "%H:%M:%S")
    t2 = datetime.datetime.strptime(t2, "%H:%M:%S")
    seconds = abs((t2 - t1).seconds)
    hours = seconds / 3600
    return hours

kesto = timediff('10:00:00', '14:30:00')
print(kesto)
```

Linkki python Dates W3Schools [Python Dates](https://www.w3schools.com/python/python_datetime.asp)