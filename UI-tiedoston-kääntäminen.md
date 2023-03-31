# UI-tiedoston kääntäminen
komennolla `pyuic6 main.ui -o MainWindow.py` luodaan Python-tiedosto ohjelman pääikkunaa varten käyttöliittymätiedostolla (ui).
![kuva](https://user-images.githubusercontent.com/71585959/229040518-69e0d98f-57d5-42ad-a1a8-571071b7f01b.png)

`.ui`- tiedostosta käännetyn Python-sovelluksen heikkoutena on se, että tiedostoon käsin kirjoitetut ohjelmarivit häviävät, mikäli `.ui`-tiedostoa muokataan ja se käännetään uudelleen. Tämän voi estää jakamalla sovellus moduuleiksi, jossa käyttöliittymän elementit tuodaan import-komennolla varsinaisen toiminnallisen ohjelmakoodin sisältämään tiedostoon. Toinen vaihtoehto on se, että `.ui`-tiedostoa ei käännetä, vaan se ladataan erillisellä komennolla sovelluksen määrittelevässä luokassa.
