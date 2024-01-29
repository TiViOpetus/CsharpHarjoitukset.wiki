# C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on rakennettu alun perin Microsoftin ekosysteemiä ajatellen. Alkuperäisenä ajatuksena on ollut luoda alkuperäistä **C**-kieltä joustavampi, mutta **C++**-kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös pelejä.

C#:lla voi luoda **konsolisovelluksia** (console application) ja graafisella käyttöliittymällä varustettuja ohjelmia (GUI applications, GUI = Graphical User Interface). Windows-ekosysteemissä käytetään kahta eri työvälinettä **Windows Forms** perinteisiin toimistosovelluksiin Windows-alustalle ja **Windows Presentation Foundation** (WPF), joka mahdollistaa sovellusten käyttöliittymien rakentamisen eri käyttöjärjestelmille.

C# on **oliokieli** (Object Oriented Programming, OOP). Siinä kaikki ohjelmointi tehdään **luokkien** (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on **ominaisuuksia** (property) ja **metodeja** (method). Esim. voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten:

* ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan **kentiksi** (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokaan voidaan myös määritellä **funktioita**, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms.

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

## Yksinkertaiset tietotyypit
Silloin, kun muuttujaan voidaan sijoittaa kerrallaan vain yksi arvo, puhutaan yksinkertaisista tietotyypeistä (simple data type). C#-ohjelmointikielen tärkeimmät yksinkertaiset tietotyypit ilmenevät seuraavasta taulukosta:

| Englanti | Suomi | Käyttötarkoitus
|---|---|---|
int | kokonaisluku 32 bittiä, mukana etumerkki | Numerot ilman desimaaliosaa, esim.  `5`, 
long | kokonaisluku 64 bittiä, mukana etumerkki | `894558945748762689234`
char | kirjain | Yksittäinen merkki, esim. `"k"`, huomaa kirjoitusasun lainausmerkit
string | merkkijono | Useammasta kirjaimesta koostuva teksti, esim. `"Mika"` voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim `'Mika "Kyylä" Vainio'` suositeltavaa on kuitenkin käyttää täysiä lainausmerkkejä `"Mika's favourite language is Python"`
bool | totuusarvo | Boolen algebran totuusarvot `true` (tosi) ja `false` (epätosi)
decimal | desimaaliluku|  suuri numeerinen tarkkuus max 29 numeroa, esim. `36.9834537464372`
float | perustarkkuuden liukuluku| tarkkuus max 9 numeroa, esim. `36.25`
double | kaksoistarkkuuden liukuluku | tarkkuus max 17 numeroa

> :bulb: Kokonaislukutyypeistä on useita variaatioita. Jos haluaa pelkästään positiivisia lukuja voi lisätä tietotyypin eteen u-kirjaimen (unsigned, etumerkitön). Tämän eteen voi vielä lisätä n-kirjaimen (native), jolloin saadaan käyttöjärjestelmän maksimi.

Täydellinen dokumentaatio löytyy: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types

## Rakenteelliset tietotyypit
Yksinkertaisia tietotyyppejä käytettäessä muuttujaan saattoi tallentaa yhden arvon kerrallaan. Usein kuitenkin haluttaisiin sijoittaa muuttujaan useampia arvoja. Tällöin puhutaan rakenteellisista tietotyypeistä (structured data type).

## Muuttujat
Ohjelmistossa olioiden ominaisuudet ja joissain tilanteissa myös muita tietoja tallennetaan muuttujiin. Yksinkertaisemmissa tulkkeihin perustuvissa ohjelmointikielissä muuttuja luodaan **sijoituslauseessa** määrittelemällä muuttujan nimi ja antamalla sille arvo. Esimerkiksi **Python**-kielessä muuttuja voitaisiin luoda seuraavasti:
`sukunimi = "Keckelberg"`. Muuttujan tietotyyppi määrittyy sille annettavan arvon perusteella. Sitä ei erikseen määritellä ja arvo on pakollinen. Kääntäjää käyttävissä kielissä muuttujan tietotyyppi on erikseen määriteltävä, eikä muuttujalle välttämättä heti anneta arvoa. C#-kielessä muuttuja voidaan ensin **esitellä** (declare variable) ja antaa sille arvo (assign value) vasta myöhemmin.

```csharp

// Declare variables
string sukunimi;
int ika;

// Assign values
sukunimi = "Jäynä";
ika = 32;
```

### Näkyvyys
Muuttujaa voidaan käyttää sen **näkyvyysalueella** (scope). Näkyvyyttä säädellään pääasiassa ohjelman lohkorakenteen perusteella (variable scope) sekä erilaisten saantimääreiden (access modifier) avulla. Lisäksi käytettävissä ovat nimiavaruudet (name space) joiden avulla muuttujia voidaan suojata tahattomalta ylikirjoittamiselta. Seuraavissa esimerkissä on tärkeimmät lohkomääritykset ja saantimääreet.
