# Versiohallinnan käsitteet
Git-versiohallinnasta ei ole virallisia suomenkielisiä termejä. Seuraavassa taulukossa on keskeiset termit ja niiden selitykset.

| Termi | Selitys |
|---|---|
Git | Versiohallinta ohjelmisto, jonka komentoihin Githubin toiminta perustuu
Repository | Paikka, johon ohjelmakoodi on tallennettu ja joka tukee versiohallintaa -> repository
Local repository | Omassa koneessa oleva kansio, jonka sisällöstä tehdään versioita
Remote repository | Pilvipalveluun, esim. Github-sivustoon luotu etärepositorio 
Origin | Etärepositorio (tai paikallinen), josta ohjelmakoodi on alunperin kopioitu -> esim. Github 
Stage | Siirtää ohjelmakooda versiohallintaan
Commit | Vahvistaa koodin tehdyt muutokset uudeksi versioksi
Push | Siirtää vahvistetut muutokset etärepositorioon
Fetch | Selvittää, onko etärepositorioon tehty muutoksia
Pull | Tallentaa etärepositorion muutokset paikalliseen repositorioon
Branch | Haara, esim. master (valmis koodi), development (työstettävä koodi)
Merge | Haaran koodin lisääminen toiseen haaraan.
Clone | Kloonaus, tehdään etärepositoriosta paikallinen repositorio
Fork | Toisen omistajan repositoriosta oman käyttöön tehty klooni

![Versiohallinta kaavio](https://github.com/Sandrowue/Aloitus/blob/main/Docs/Pictures/Versiohallinta.drawio.png)

# Versiohallinta Visual Studio Codessa

Koodieditorin käyttöliittymä on seuraava:

![image](https://user-images.githubusercontent.com/71585959/212312841-4cf555db-1d9e-409f-a5d4-c5e2feab23bd.png)

1. Tiedostohallinta: tiedostojen ja kansioiden lisäminen. Normaali koodin editointi tehdään täällä
2. Versiohallinta: Tiedostojen siirto versiohallintaan ja uusien versioiden luonti
3. Debuggaus-tila: Virheiden haku ja muuttujien valvonta
4. Laajennusten hallinta: Lisäosien lisääminen, konfigurointi ja päivittäminen
5. Testaustila: Testien suorittaminen ja testitulesten katselu
6. Tallentamattoman muutoksen symbooli, `Ctrl` + `S` tallentaa muutoksen, `Ctrl` + `K` `S` tallentaa kaikki muuttuneet tiedostot
7. Ohjelman suoritus: Suorittaa aktiivisessa ikkunassa olevan ohjelmakoodin
8. Ikkunan jako: Tekee uusia ruuduja ikkunaan. Ruuduissa voi selata eri tiedostoja tai katsoa saman tiedoston eri kohtia.

## Versiohallinnan painikkeet

![image](https://user-images.githubusercontent.com/71585959/212320032-6d1d11a5-6050-4063-bc52-7e3cb0c9536a.png)

1. Avaa tiedoston katselua varten
2. Kumoa tiedostoon tehdynt muutokset
3. Lisää tiedosto versiohallintaan _Stage_ (ei tee vielä uutta versiota)
4. Muutoksen tyyppi (tila): Mitä tiedostolle on tapahtunut
5. Puunäkymä: mikä tiedostot ja missä
6. Uuden version luominen: _Commit_, vaatii selityksen kirjoittamisen
7. Päivitys: Tarkistaa muutokset _Fetch_
8. Yhteenvetoteksti versiosta: **Pakollinen** tieto uutta versiota luotaessa!
9. _Commit_-painike

### Muutoksen tyypit
Edellisen kuvan kohdassa 4 näkyy kirjain, jonka perusteella nähdään, mitä tiedostolle on tapahtunut. Kirjainten selitykset ilmenevät seuraavasta taulukosta:

| Kirjain | Nimi | Merkitys |
|---|---|---|
U | Untracked | uusi tiedosto, jota ei ole vielä viety versiohallintaan.
A | Added | uusi tiedosto, joka on viety versiohallintaan
M | Modifyed | tiedosto on mukattu edellisen version tallennuksen jälkeen.
D | Deleted | tiedosto on poistettu edellisen version tallennuksen jälkeen.

![image](https://user-images.githubusercontent.com/71585959/212325111-4d3a6926-4478-4d6d-b813-2c64c9115645.png)

1. Haara, johon muutokset tallentetaan (Branch)
2. Päivityspainike (Fetch)
3. Etäreposotoriosta tuotavat muutokset (Pull from origin)
4. Paikallisesta repositoriosta etärepositorioon vietävät muutokset (Push to origin / create pull request, jos paikallinen repositorio on Fork)