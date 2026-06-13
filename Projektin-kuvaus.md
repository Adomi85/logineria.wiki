## Logineria sovellus

On Karelia AMK:lle kehitetty sovellus, logiikkaporttien toiminnan simulointiin ja opiskelun apuvälineeksi. Alustava sovelluskehitys on toteutettu työharjoittelun ja opinnäytetyön yhteydessä. Lopputuoteen käyttöönotosta ja sen jatkokehityksestä vastaa Karelia AMK.

Sovellus julkaistaan avoimeksi MIT lisenssillä, lisenssi ja siihen liittyvä teksti löytyvät dokumentaatiosta sekä tämän repositorion sivuilta.

## Vaatimusten määrittely:

Toiminnalliset vaatimukset

* Sovelluksessa tulee olla piirtoalue johon voidaan piirtää kaavio
* Kaavion elementtejä ovat: Input/Output, logiikkapiirit, johdotukset
* Sovelluksessa kaavioita voidaan muokata lisäämällä tai poistamalla kaavion elementtejä
* Sovelluksessa tulee voida simuloida kaavion avulla piirien toimintaa ja tuottaa visuaalisesti havainnoitava tulos käyttäjälle
* Sovelluksessa tulee olla toiminnot kaavioiden tallentamiselle ja tallennettujen töiden avaamiseen


Ei toiminnalliset vaatimukset

* Sovelluksen tulee välttää pitkät latausajat, hyvän käyttökokemuksen takaamiseksi
* Sovelluksen tulee olla käytettävissä alustasta riippumatta
* Käyttöliittymän tulee olla intuitiivinen ja helppokäyttöinen
* Sovelluksen tulee olla vikasietoinen ja käsitellä virhetilat


Tietomallit

* Sovelluksessa käytetään json objekteja tiedon esittämiseen ja tallentamiseen:
* Logiikkapiiri elementti { id, nimi, x, y, input, output }
* Input elementti { id, nimi, x, y, input }
* Output elementti { id, nimi, x, y, output }
* Johto elementti { id, nimi, x, y, input, output }
* Kaavio { id, nimi, [ objekti taulukko ] }

Alustavasti sovellukselle ei luoda käyttäjätilejä tai ole suunniteltu backend API rakennetta.

