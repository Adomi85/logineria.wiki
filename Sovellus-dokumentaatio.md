## Logineria sovellus dokumentaatio

### Kuvaus:
Logineria on JavaScript -pohjainen React sovellus, jolla voidaan simuloida logiikkaporttien ja niistä rakennettavien piirien toimintaa. Projektin aloituspohja on luotu käyttämällä [Viteä](https://vite.dev/).

### Pakettiriippuvuudet:
* [html2canvas](https://html2canvas.hertzen.com/)
* [konva](https://konvajs.org/)
* [use-image](https://www.npmjs.com/package/use-image)
* [react](https://react.dev/)
* [react-dom](https://react.dev/)
* [react-konva](https://konvajs.org/)

### Tietorakenne
Suunniteltaessa tietorakennetta, ajatuksena oli luoda ominaisuus/toiminnallisuus pohjainen malli. Tietorakenteessa siis keskitetään pääpiirteittäin ko. toiminnallisuudesta vastaavat osiot oman kansiorakenteen alle.

```Projektin tietorakenne
logineria/
|-- logineria-app/
|   |-- public/
|   |   \-- assets/
|   |-- src/
|       |-- canvas-components/
|       |-- dialog/
|       |-- logic/
|       |-- mainmenu-components/
|       |-- page-components/
|       |-- scripts/
|       \-- styles/
```
_(kuva 1) Sovelluksen kansiorakenne_

### Sovelluksen toimintaperiaate
Ajatuksena sovelluksen toiminalle on luotu seuraavasta lähtöpisteestä. Kun käyttäjä lisää komponentin canvas alueelle hän todellisuudessa lisää vain tiedon sovelluksen tilaan ko. komponentista, tämän jälkeen react ja konva kirjasto hoitavat ko. komponentin renderöinnin canvas alueelle. Tätä tilaa säädellään sovelluksessa eri tavoin, esim. komponenttien välisen johdotuksen ja sijainti tietojen uudelleen laskemiseen, ja täten myös uudelleen renderöintiin.

Tilassa oleva johdotus ja komponentit säilyttävät myös dataa siihen johdetusta input ja output tilasta. Näitä tiloja hyödynnetään itse simuloinnin ajamisessa jossa toiminta logiikka laskee reitin johdotuksia pitkin komponentille, komponentteihin johdetut inputit tuottavat logiikka sääntöjen mukaisen ulostulon eli outputin, jonka jälkeen seuraava reitti lasketaan jne.

Nyttemin julkaistussa versiossa on huomioitava, että kyseessä on frontend sovellus joka käyttää ajonaikaista muistia, ja joka ei käytä evästeitä. Sivuston uudelleen päivitys siis tyhjentää keskeneräisen työn. Sovelluksen toiminnasta vastaava oleellisin ydin löytyy projektin logic kansion alta, jonne on kerätty canvas ja simulaatio logiikasta vastaavat toiminnalliset funktiot.

### Mahdollisia jatkokehitys kohteita
* Evästeiden käyttö ja istunnot, jossa työskentelytila tallennetaan.
* Lisää logiikkakomponentteja ja erilaisia piirejä, kuten erilaiset esim. kiikut jne.
* Pulssi ja ajastus toiminnot
* Käyttäjäportaali tai muu integraatio jolla voidaan palauttaa opintoihin liittyviä tehtäviä
* Olemassa olevien toiminnallisuuksien optimointia


