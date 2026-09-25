## Logineria sovellus

On Karelia AMK:lle kehitetty sovellus, logiikkaporttien toiminnan simulointiin ja opiskelun apuvälineeksi. Alustava sovelluskehitys on toteutettu työharjoittelun ja opinnäytetyön yhteydessä. Lopputuoteen käyttöönotosta ja sen jatkokehityksestä vastaa Karelia AMK.

Sovellus julkaistaan avoimeksi MIT lisenssillä, lisenssi ja siihen liittyvä teksti löytyvät dokumentaatiosta sekä tämän repositorion sivuilta.

## Vaatimusten määrittely:

Toiminnalliset vaatimukset

* Sovelluksessa tulee olla piirtoalue johon voidaan piirtää kaavio.
* Kaavion objekteja ovat: Input/Output, logiikkaportit, johdotukset.
* Sovelluksessa kaavioita voidaan muokata lisäämällä tai poistamalla kaavion objekteja.
* Sovelluksessa tulee voida simuloida logiikkaporttien ja piirien toimintaa, sekä tuottaa visuaalisesti havainnoitava tulos käyttäjälle.
* Sovelluksessa tulee olla toiminnot kaavioiden tallentamiselle ja tallennettujen töiden avaamiseen.


Ei toiminnalliset vaatimukset

* Sovelluksen tulee välttää pitkät latausajat, hyvän käyttökokemuksen takaamiseksi.
* Sovelluksen tulee olla käytettävissä alustasta riippumatta.
* Käyttöliittymän tulee olla intuitiivinen ja helppokäyttöinen.
* Sovelluksen tulee olla vikasietoinen ja käsitellä virhetilat.


Tietomallit

* Sovelluksessa käytetään json objekteja tiedon esittämiseen ja tallentamiseen:
* Logiikkaportti objekti { id, nimi, x, y, input, output }
* Input objekti { id, nimi, x, y, input }
* Output objekti { id, nimi, x, y, output }
* Johto objekti { id, nimi, x, y, input, output }
* Kaavio { id, nimi, [ objekti taulukko ] }

Alustavan sopimuksen mukaan sovellukselle ei luoda käyttäjätilejä tai ole tarkoitus suunnitella API backend rajapintaa.

