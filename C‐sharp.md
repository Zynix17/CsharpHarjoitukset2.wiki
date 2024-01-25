# C# on C-kielten perheeseen kuuluva ohjelmointikieli. Se on rakennettu alunperin Microsoftin ekosysteemiä ajatellen. Alkuperäisenä ajatuksena on ollut luoda perus C-kieltä joustavampi, mutta C++ kieltä yksinkertaisempi ohjelmointikieli kaupallishallinollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös pelejä.

Kielellä voi luoda konsolisovellusia (console application) ja graafisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä käytetään kahta eri työvälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF) 

# C# on oliekieli (Object Oriented Programming, OOP). Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). Esim. voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten


* ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokkaan voidaan myös määrritellä funktioita, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tiedoston tms. 

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

| Englanti | Suomi | Käyttötarkoitus
|---|---|---|
int kokonaisluku | Numerot ilman desimaaliosaa, esim 5
char | kirjain | Yksittäinen merkki, Esim. "k", huomaa kirjoitusasun lainausmerkit
string | merkkijono | Useammasta kirjaimesta koostuva tektsi, esim. "Mika" voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim. 'Mika' 'Kyylä' 'Vainio'