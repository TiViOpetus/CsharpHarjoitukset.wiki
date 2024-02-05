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