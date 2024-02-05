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