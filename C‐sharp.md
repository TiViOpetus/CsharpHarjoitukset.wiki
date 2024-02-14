# C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on rakennettu alun perin Microsoftin ekosysteemiä ajatellen. Ajatuksena on ollut luoda alkuperäistä **C**-kieltä joustavampi, mutta **C++**-kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös muun tyyppisiä sovelluksia, kuten pelejä.

C#:lla voi luoda **konsolisovelluksia** (console application) ja graafisella käyttöliittymällä varustettuja ohjelmia (GUI applications, GUI = Graphical User Interface). Windows-ekosysteemissä käytetään kahta eri työvälinettä **Windows Forms** perinteisiin toimistosovelluksiin Windows-alustalle ja **Windows Presentation Foundation** (WPF), joka mahdollistaa sovellusten käyttöliittymien rakentamisen eri käyttöjärjestelmille.

C# on **oliokieli** (Object Oriented Programming, OOP). Siinä  ohjelmointi perustuu **luokkiin** (class) . Ne ovat myöhemmin muodostettavien olioiden eli objektien malleja. Olioilla on **ominaisuuksia** (property) ja **metodeja** (method). Esim. voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten:

* ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan **kentiksi** (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokaan voidaan myös määritellä **funktioita**, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms. 

Olio-ohjelmoinnin keskeinen filosofia liittyy ajatukseen uudelleen käytettävästä koodista. Kun määrittelemme luokan ihmiselle, voimme hyödyntää sille annettuja ominaisuuksia ja metodeja muissa luokissa periytymisen (inheritance) avulla. Voimme määritellä uuden opiskelija-luokan, joka perii ihminen-luokan ominaisuudet ja metodit ilman, että niitä pitäisi kirjoittaa uudelleen luokan määrittelyssä. Luokkien nimet kirjoitetaan isolla alkukirjaimella ja luokasta johdettujen olioiden nimet pienellä alkukirjaimella.

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia tai muita tietoja ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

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
Yksinkertaisia tietotyyppejä käytettäessä muuttujaan saattoi tallentaa yhden arvon kerrallaan. Usein kuitenkin haluttaisiin sijoittaa muuttujaan useampia arvoja. Tällöin puhutaan rakenteellisista tietotyypeistä (structured data type). Tärkein rakenteellinen tietotyyppi on olio. Niiden lisäksi **vektorit** (array) mahdollistavat useamman arvon tallentamisen samaan muuttujaan. Toisin kuin useimmissa tulkkia käyttävissä kielissä, vektorin kaikkien **alkioiden** (element) on oltava samaa tietotyyppiä. C# on erittäin vahvasti oliokieli, jossa vektorit luodaan samalla `new`-komennolla kuin oliotkin.

```csharp
// Declare an array of course names and scores
string[] kurssit;
int[] arvosanat;

// Initialize the arrays, necessary for compiler memory allocation 
kurssit = new string[3] {"ohjelmointi", "ohjelmistokehittäjänä toimiminen", "kyberturvallisuus"};
arvosanat = new int[3] {5, 5, 4};

// Write element values to the console
Console.WriteLine("Jonnen " + kurssit[0] + "-kurssin arvosana oli " + arvosanat[0]);

// Change the value of an array
arvosanat[2] = 5;
```

Edellisessä esimerkissä käytettiin kahta yksiulotteista vektoria. Vektorissa voi olla useampia ulottuvuuksia. 2-ulotteinen (2 dimensional, 2D) vektori muodostaa **taulukon**. Seuraavassa esimerkissä on esimerkki kahden rivin (row) ja kolmen sarakkeen (column) taulukosta (table).

```csharp
// Define and initialize 2D array with 2 rows and 3 columns
int[,] taulukko = new int[2,3] {{1, 3, 5}, {2, 4, 6}};
Console.WriteLine("2 rivin kolmannen sarakkeen arvo on " + taulukko[1,2]);

``` 
Huomaa, että vektorien indeksit alkavat aina `0`:sta. Ensimmäinen rivi on siis rivi 0.

Kääntäjästä johtuen vektoreiden koko määritellään etukäteen, jotta tiedetään kuinka paljon muistia vektoria varten pitää varata. Joskus halutaan käyttää muissa kielissä suosittuja **listoja** (list). Listat vaativat lisäkirjaston lataamisen ohjelman alkuun: `using System.Collections.Generic;`. Tämä kirjasto tulee yleensä sovelluksen runkoon automaattisesti Visual Studiota käytettäessä. Kirjasto mahdollistaa yleisempien rakenteellisten tietotyyppien muodostamisen.

Listaa käytettäessä voi määritellä listan jäsenten määrän tai antaa sen määräytyä tarpeen mukaan. Jos jäsenten määrän asettaa alun perin liian pieneksi, kääntäjä osaa kuitenkin kasvattaa listan kokoa automaattisesti. Listaan voidaan lisätä ja siitä poistaa jäseniä `List`-luokan metodien avulla:

```csharp
// Define and initialize an empty list with 3 items
List<string> kurssiLista = new List<string>(3);

// Add values to the list
kurssiLista.Add("Sovelluksen toteuttaminen komponenttikirjastolla");
kurssiLista.Add("Sulautetun järjestelmän toteuttaminen");
kurssiLista.Add("Työpaikkaohjaajaksi valmentautuminen");

// Remove values from the list
kurssiLista.Remove("Työpaikkaohjaajaksi valmentautuminen");
kurssiLista.RemoveAt(1);`
```

Toinen merkittävä perinteinen tietorakenne (data structure) on **pino** (stack). Sen ideana on se, että viimeksi pinoon lisätty arvo saadaan sieltä ensimmäisenä ulos. Tämä on ns. LIFO-rakenne (Last In, First Out). Seuraavassa esimerkissä rakennetaan pino:

```csharp
// Create a stack for a sandwich
Stack<string> sampyla = new Stack<string>();

// Add ingredients
sampyla.Push("Ruissämpylä");
sampyla.Push("Voita");
sampyla.Push("Kinkkuviipale");
sampyla.Push("Juustosiivu");
sampyla.Push("Suolakurkkua");
sampyla.Push("Sipulia");

// Check what's been added last
Console.WriteLine("Päälimmäisenä on " + sampyla.Peek());

// Does it contain onion which makes me feel sick
Console.WriteLine("Sisältää sipulia? " + sampyla.Contains("Sipulia"));

// Remove the topmost ingredient ie. onion
sampyla.Pop();

// What's now the topmost item?
Console.WriteLine("Päälimmäisenä on " + sampyla.Peek());

```
Silloin, kun halutaan säilyttää alkuperäinen järjestys, käytetään **jonoa** (queue), joka puolestaan on FIFO-rakenne (First In, First Out).

```csharp
// Define a new queue
Queue<string> ruokajono = new Queue<string>();

// Students are rushing to dining room
ruokajono.Enqueue("Jonne");
ruokajono.Enqueue("Assi");
ruokajono.Enqueue("Jakke");

// First who is being served is
Console.WriteLine("Ja nyt ruokaa saa " + ruokajono.Dequeue());

// Is Jonne still in the queue
Console.WriteLine("Jonne on jonossa? " + ruokajono.Contains("Jonne"));

```

**Avain-arvo-parit** (key-value pair) eli **sanakirjat** (dictionary) ovat tärkeä osa sovelluskehitystä. Seuraavassa esimerkissä on sanakirja, joka yhdistää kokonaisluvun sitä vastaavaan arvioon mielipiteestä:

```csharp
Dictionary<int, string> mielipide = new Dictionary<int, string>(){
  {0, "Täysin eri mieltä"},
  {1, "En ota kantaa"},
  {2, "Täysin samaa mieltä"}
};

Console.WriteLine("Valintasi 1 tarkoitti: " + mielipide[1])

```
**Hajautustaulu** (Hashtable) on toinen ratkaisu sanakirjojen rakentamiseen. Lisäksi käytettävänämme on muitakin rakenteellisia tietotyyppejä, joihin tutustumme tarkemmin myöhemmässä vaiheessa kurssia.

## Luokka
Luokat ovat myös rakenteellisia tietotyyppejä, mutta käsittelemme ne erikseen, koska koko ohjelmointiajattelu C#-ympäristössä perustuu luokkiin ja niiden perusteella luotuihin olioihin. Luokkiin liittyviä metodeja käsitellään erillisellä Wiki-sivulla. Tässä yhteydessä tutustutaan kuitenkin uusien olioiden luonnissa tarvittavaan **olionmuodostimeen** (constructor), joka on osittain jo tullut esille aiemmissa esimerkeissä.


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

Seuraavassa esimerkissä on kuvattu lohkorakenteen `{}` vaikutusta muuttujien näkyvyyteen.
```csharp
using System;
namespace VariableScope {
  class Ohjelma {

    // class level variable
    string luokkaMuuttuja = "Voit käyttää minua luokan sisällä";

    public void naytaMuuttujat() {

      // Method level variable
      string metodiMuuttuja = "Olen olemassa vain tämän metodin sisällä";

      // Variable in block structure (loop)
      for(int i=0;i<=3;i++) {
        Console.WriteLine(" Indeksin i arvo on nyt: " + i);
       	 
     }
      Console.WriteLine("luokkaMuuttujan arvo on: " + luokkaMuuttuja);
      Console.WriteLine("metodiMuuttujan arvo on: " + metodiMuuttuja);
      Console.WriteLine("indeksimuuttujan arvo on: " + i);
      

  }

    static void Main(string[] args) {

      // Luodaan luokasta uusi objekti ja kutsutaan 
      Program ohjelma = new Ohjelma();
      ohjelma.naytaMuuttujat();

      // Muuttujien käyttäminen johtaa virheeseen
      // Luokkamuuttujaa ei voi käyttää luomatta objektia eli staattinen metodi Console.Writeline() ei toimi
      Console.WriteLine("luokkaMuuttujan arvo on: " + luokkaMuuttuja);

      // Ei toimi, koska muuttuja on käytettävissä vain metodin sisällä
      Console.WriteLine("metodiMuuttujan arvo on: " + metodiMuuttuja);
      
      // Ei toimi, koska muuttuja on käytettävissä vain silmukan lohkon sisällä
      Console.WriteLine("indeksimuuttujan arvo on: " + i);
      

      Console.ReadLine();
    }
  }
}
```
Usein halutaan erikseen vaikuttaa muuttujien näkyvyyteen saantimääreiden (access modifier) avulla. Niitä voidaan käyttää sekä muuttujien että metodien kanssa. Seuraavassa taulukossa ovat tärkeimmät saantimääreet:

| Määre | Muuttujan käyttöalue |
|---|---|
`public` | Muuttujaa voidaan käyttää kaikkialla
`private` | Muuttujaa voidaan käyttää vain saman luokan sisällä
`protected` | Muuttuja on käytettävissä vain luokan tai luokan perillisen sisältä
`internal` | Muuttuja on käytettävissä saman assemblyn (`.exe`) sisällä. 

Esim. voimme määritellä kaikkialla käytettävissä olevan muuttujan seuraavasti:
`public string etunimi = "Jonne"`


