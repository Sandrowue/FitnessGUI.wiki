# Javascript Object Notation

JSON on menetelmä Objektien ominaisuuksien tallentamiseen avain-arvo-periaatella. JSON-objektit ovat tekstimuotoisia (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai objekteissa muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python sanakirjan tallennus JSON-muotoon

```python

import json # Sisäänrakennettu kurjasto objektion käsittelyä varten

# Määritellään Python sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}

# Luodaan JSON-merkkijono (objekti)
json_jumppari = json.dumps(jumppari)
print(json_jumppari)

```

JSON muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia `json.dump(data, tiedosto)`, jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Tiedosto on valmisteltava ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraavassa taulukossa on tiedoston käsittelyym liittyvät tärkeimmät kommennot:

| Kommento tai parametri | Tarkoitus|
|---|---|
open(file, mode) | Avaa nimetyn tiedoston (file) halutuun tilaan (mode)
file.close() | Sulkee tiedoston file
'r' | Lukumoodi(read): tiedostoa voi vain lukea, mutta ei muokata
'w' | Kirjoitusmoodi(write): tiedosto ylikirjoitetaan, vanhat tiedot häviävät
'a' | Lisäystila(append): tallennus tapahtuu tiedoston loppuun, vanhat tiedot säilyvät
'x' | Luontitila(create): luo uuden tiedoston, antaa virheen, jos ennestään olemassa

Edellisii moodeihin voidaan vielä yhdistää `t` -tekstimuoto tai `b` -binäärimuoto.
Tekstimuoto on oletus.

## Uuden tiedoston luominen
Perinteistä tpaa noudattaen uusi tiedosto voidaan luoda seuraavasti:

```python
file_to_use = open('kuntoilija.json', 'x')
file_to_use.close() # Suljetaan tiedosto operaation jälkeen
```

## Sanakirjan tallennus JSON-tiedostoksi
Perinteisellä tavalla toteudettu tallennus näyttää seuraavalta:

```python
file_to_use = open('kuntoilija.json', 'w')
json.dump(jumppari, file_to_use) # Muutetaan sanakirja JSON-muotoon ja tallenetaan
file_to_use.close()
``` 

## JSON-tiedoston lukeminen takaisin sanakirjaksi
Perinteisellä tavalla toteudettu lukuoperaatio on seuraava:

```python
file_to_use = open('kuntoilija.json', 'r',)
data = json.load(file_to_use)
file_to_use.close
print(data)
```
## Tiedoston lisääminen with-rakenteen avulla
Seuraavassa esimerkissä on käytetty `with` -rakennetta, joka huolehtii automaattisesti tiedeson sulkemisesta ja muistin siistimisestä kirjoitusoperaation jälkeen: 

```python
with open('kuntoilija.json', 'a') as file_to_use:
    json.dump(jumppari2, file_to_use)
```

## Useamman sanakirjan tallennus JSON-tiedostoksi
Sanakirjoista voi muodostaa listan. Listan puolestaan voi käyttää pinoa, josta saadaan ensimmäisenä sinne viimeeksi lisätty sanakirja. Luodaan rakenne esim. seuraavaksi:

```python
jumppari_Lista = []

# Määritellään Python sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}
jumppari2 = {'nimi': 'Essi', 'Pituus': 165, 'Paino': 61.2}

# Lisätään jumpparit listaan
jumppari_Lista.append(jumppari)
jumppari_Lista.append(jumppari2)

print(jumppari_Lista)
```

## Avataan tiedosto kirjoitustilaan ja tallennetaan lista

```python
with open('kuntoilija.json', 'w') as file_to_use:
    json.dump(jumppari_Lista, file_to_use)
```

## Avaa tiedoston lukutilaan

```python
with open('kuntoilija.json', 'r') as file_to_use:
    read_data = json.load(file_to_use)
    last_data = read_data.pop()
    print(last_data) 
```

:bulb:
Jos haluaa tehdä JSON-objektitilasta helposti luettavan, voi lisätä sarkauksen dump-komentoon: json.dump(jumppari_lista, file_to_use, indent=4) jolloin saadaan 4 välilyönnin mittainen sisennys.

```json
[
    {
        "nimi": "Erkki",
        "Pituus": 171,
        "Paino": 75.5
    },
    {
        "nimi": "Essi",
        "Pituus": 165,
        "Paino": 61.2
    }
]
```
