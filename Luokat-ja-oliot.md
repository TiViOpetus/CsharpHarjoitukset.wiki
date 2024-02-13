# Luokka
**Luokka** (class) on **olion** (object) malli, jossa määritellään luokasta **muodostettavien** (instantiated) objektien rakenne: se kertoo, mitä  **ominaisuuksia** (property) ja **metodeja** (method) luokan olioilla on. Luokassa olioiden ominaisuuksia kutsutaan **kentiksi** (field). Luokassa on **konstruktori**ksi kutsuttu metodi, jonka avulla luokasta saadaan muodostettua objekteja:
```csharp

// Määritellään luokka Hooman (koiran omistaja)
class Hooman 
{
  // Kentät etunimelle ja sukunimelle
  string etunimi = "Erkki";
  string sukunimi = "Esimerkki";
  
  // Määritellään Kehu-metodi, huom. metodien nimet isolla alkukirjaimella
  void Kehu() 
  {
    Console.WriteLine("Hyvä koira, hyvä koira!");
  }  
}

...

// Luodaan uusi Hooman-luokan olio automaattisesti luodulla konstruktorilla 
Hooman naapuri = new Hooman();

// Luetaan oletusetunimi
Console.WriteLine(naapuri.etunimi);

// Kutsutaan naapuri-olion Kehu-metodia
naapuri.Kehu();
```
Esimerkissä käytettiin oletuskonstruktoria (default constructor), joka on saman niminen kuin itse luokka. Konstruktori määritellään useimmissa tapauksissa erikseen ja sille annetaan **parametreina** esim. luotavan olion ominaisuuksia.

```csharp
class Hooman 
{
  // Kentät etunimelle ja sukunimelle
  string etunimi = "Erkki";
  string sukunimi = "Esimerkki";

  // Konstruktori kahdella parametrilla
  Hooman(string enimi, string snimi)
  {
    etunimi = enimi;
    sukunimi = snimi;
  }
  
  // Määritellään Kehu-metodi, huom. metodien nimet isolla alkukirjaimella
  void Kehu() 
  {
    Console.WriteLine("Hyvä koira, hyvä koira!");
  }  
}
```
Konstruktoreita voidaan määritellä myös useampia: esim. ilman parametreja, yhdellä parametrilla ja kahdella parametrilla. Konstruktori-metodin nimi on aina sama luokan nimi, mutta sulkeiden sisällä olevien parametrien määrä vaihtelee. Tästä mahdollisuudesta käytetään nimitystä konstruktorin ylikirjoitus (constructor overloading).

Useasti konstruktorissa viitataan tulevaan olioon `this`-avainsanalla:

```csharp
class Hooman 
{
  // Kentät etunimelle ja sukunimelle
  string etunimi = "Erkki";
  string sukunimi = "Esimerkki";

  // Konstruktori kahdella parametrilla, huom. parametrien nimet
  Hooman(string etunimi, string sukunimi)
  {
    this.etunimi = etunimi;
    this.sukunimi = sukunimi;
  }
  
  // Määritellään Kehu-metodi, huom. metodien nimet isolla alkukirjaimella
  void Kehu() 
  {
    Console.WriteLine("Hyvä koira, hyvä koira!");
  }  
}
```
Edellisessä esimerkissä parametrin (luokan sisällä voidaan myös käyttää termiä argumentti) nimi saa olla sama kuin ominaisuuden (kentän) nimi, kun käytetään `this`-määrettä. 

Kun luokka on määritelty, siitä voidaan luoda olioita:

```csharp
Hooman toinenNaapuri = new Hooman("Essi", "Esimerkki);
Console.WriteLine(toinenNaapuri.etunimi);
toinenNaapuri.Kehu();
```
## Periytyminen
Luokka voi **periä** (inherit) toiselta luokalta kenttiä, ominaisuuksia ja metodeja. Luokkaa, jonka ominaisuuksia peritään  kutsutaan yliluokaksi (superclass, parent class, base class) ja perivää luokkaa aliluokaksi (subclass, child class). Perimisen keskeinen idea on se, että yliluokassa määriteltyjä ominaisuuksia (property) tai kenttiä (field) ja metodeja (method) ei tarvitse enää määritellä aliluokassa, riittää, että kerrotaan niiden periytyvän yliluokasta. Yliluokalla ja aliluokalla voi olla saman nimisiä metodeja, jotka toimivat eri tavalla. Tätä kutsutaa metodien ylikirjoittamiseksi (method overload). Aiemmissa versioissa aliluokassa määritelty metodi, joka on kirjoitettu eri tavalla kuin yliluokassa, syrjäytti aliluokan saman nimisen metodin. Uusimmat kääntäjät eivät kuitenkaan toimi näin. Aliluokan metodi voi myös syrjäyttää yliluokan metodin silloin, kun yliluokan metodi on määritetty virtuaaliseksi (virtual) ja aliluokassa metodi on määritelty syrjäytettäväksi (override). Toinen vaihtoehto on käyttää aliluokan metodin määrityksessä `new`-komentoa yliluokan metodin syrjäyttämiseksi. Jos `new` jätetään pois aliluokka syrjäyttää edelleen yliluokan (toisin kuin dokumentaatiossa lukee). Seuraavassa esimerkissä on kolme luokkaa: yliluokka lemmikinomistajalle sekä kaksi aliluokkaa kissanomistajalle ja koiranomistajalle.

```csharp
// Super/Base/Parent class definition
class Hooman
{
    // Define properties of Hooman ie. fields
    public string name = "Essi Esimerkki";
    public int age = 30;
    public string gender = "Emäntä";

    // Default constructor w/o arguments
    // No need to define, will be crated automatically
    public Hooman()
    {

    }
}

// Sub/Derived/Child class inherits Hooman class
class CatOwner : Hooman
{
    // Define the method differently in subclass
    public new void SayOpinion()
    {
       Console.WriteLine("Kissat ovat itsenäisiä ja pitävät hiiret loitolla");
    }
}
```
Peritytyminen määritellään `:`-operaattorilla. Määritys tehdään muodossa `class Aliluokka : Yliluokka`.
Jos on tarpeen määritellä konstruktorimetodien periytyminen se tehdään `base`-määreen avulla.

```csharp
class Hooman 
{
  // Kentät etunimelle ja sukunimelle
  string etunimi = "Erkki";
  string sukunimi = "Esimerkki";

  // Konstruktori kahdella parametrilla, huom. parametrien nimet
  Hooman(string etunimi, string sukunimi)
  {
    this.etunimi = etunimi;
    this.sukunimi = sukunimi;
  }

class DogOwner : Hooman
{

  // Konstruktorissa peritään yliluokan konstruktorin rakenne
  DogOwner(string etunimimi, string sukunimi) : base(etunimi, sukunimi)
  {
  }
  
```
## Ominaisuudet ja kentät

Luokassa olevia sisäisiä muuttujia, joiden näkyvyys on `private` kutsutaan **kentiksi** field. Ajatuksena on suojata olioiden luokkien ja olioiden käyttämiä muuttujia tahattomalta ylikirjoittamiselta. Niin sanotussa hyvässä ohjelmointitavassa sellaiset muuttujat, joiden arvoja halutaan muutettavan määritellään ominaisuuksiksi. Seuraavassa esimerkissä on `Hooman`-luokkaa määritelty erilliset kentät ja ominaisuudet. Huomaa kirjoitusasu kenttien nimet ovat pienellä ja ominaisuuksien isolla:

```csharp
class Hooman
{
  // Define a field
  string fullName; 
  
  // Define a property for field
  public string FullName   
  {
    // Define a method to get value of fullName field
    get { return fullName; }   
    
    // And a method to set the value of fullName field
    set { fullName = value; }  
  }
}
```
