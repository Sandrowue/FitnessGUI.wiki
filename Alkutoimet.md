# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asenneusta varten tehdään Python virtualliympäristön. Sen pitää käyttää Python versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjaston käyttäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käyttäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavasti `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` (komento tarvitsee antaa vain kerran).

Virtuaaliympäristö luodaan Visual Studio Coden Powershell Terminaali-ikkunassa komennolla:
`python -m venv venv` joka luo projektin hakemistoon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan. Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripts`-hakemiston löytyvän `Activate.ps1`-skriptin avulla. Terminaalissa voi antaa Skripts-kansiossa komennon
`.\Activate`, jolloin virtuaaliympäristö on aktiivinen. Tämän lisäksi kannattaa tarksitaa, mitä Python-tulkkia VS-Code käyttää.

![Code_T2jM1KXzf5](https://user-images.githubusercontent.com/71585959/227457280-a32751bd-75c1-4f58-a0c9-ef3ed9c85fc9.png)

## PyQt6-kirjastojen asennus
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää Qt Designer -ohjelmalla piirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja kyökalut `pip install pyqt6-tools`

Designer.exe polku: `Lib\site-packages\qt6_applications\Qt\bin\designer.exe`
