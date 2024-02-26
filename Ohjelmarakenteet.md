# Rakenteellinen ohjelmointi
Sovelluksissa käytetään toistorakenteita toimintojen toistamiseen ja valintarakenteita, joiden avulla ohjelmaan saadaan erilaisia toiminnallisia haaroja. Seuraavissa esimerkeissä on tärkeimmät rakenteet

## Silmukat
Toistorakenteita kutsutaan yleisesti silmukoiksi (loop). Silmukat voi olla joko ikuinen tai kertamääräinen. Yleensä silmukoista poistutaan, kun jokin tietty ehto täyttyy.

### While-silmukka
Silmukan sisällä olevaa ohjelmakoodia toistetaan, kunnes ehto täyttyy. Ehdon täyttyminen tutkitaan ennen silmukan sisällä olevan koodin suorittamista. Koodia ei siis välttämättä suoriteta lainkaan. Tämä on ns. alkuehtoinen silmukka.

```csharp
int counter = 10;
while (counter >= 0) 
{
    Console.WriteLine(counter);
    counter--;
}
Console.WriteLine("And lift off, engines started")
```
Silmukan sisälle voidaan tarvittaessa lisätä `break`- tai `continue`-komento, joiden avulla voidaan keskeyttää silmukan suoritus jonkin muun ehdon täyttyessä.

```csharp
string correctAnswer = "42";
string myAnswer = "?";
int counter = 0;

while (myAnswer != correctAnswer)
{
    Console.WriteLine("Mikä on elämän tarkoitus? ");
    myAnswer = Console.ReadLine();
    if (myAnswer == "")
        {
             Console.WriteLine("Päätit sitten jättää leikin kesken.");
             break;
        }

        counter++;
        Console.WriteLine("Olet vastannut " + counter + " kertaa.");

}
Console.WriteLine("Huh, huh, pääsimpäs pois silmukasta.");
```
`break`-komento päättää silmukan suorituksen ja siirtyy silmukan jälkeiselle koodiriville. `continue` siirtää suorituksen takaisin silmukan alkuun ja ohittaa silmukan sisällä olevat komennon jälkeiset rivit.

Silmukka voidaan toteuttaa myös loppuehtoisesti:

```csharp
int number = 1;

do
{
   number++;
   Console.WriteLine(number + " pientä elefanttia marssi näin, aurinkoista tietä eteenpäin");
   Console.WriteLine(" ja koska matka oli hauska niin, pyysivät he mukaan 1 toverin");
   Console.WriteLine();

} while (number < 10);
```
Edellisessä esimerkissä on syytä huomata, että koska ehto tarkistetaan vasta silmukan jälkeen, myös 10. elefantin säkeistö tulee näkyviin. Loppuehtoinensilmukka suoritetaan aina vähintään kerran. Alkuehtoista ei välttämättä suoriteta kertaakaan, jos ehto täyttyy.

### For-silmukka
For-silmukat on tarkoitettu toistamaan toimintoja määrätty kertamäärä tai käymään jonkin tietorakenteen kaikki osat läpi:
```csharp
// Luodaan satunnaislukugeneraattoriobjekti
Random random = new Random();

int numberOflapses = 10;
nt[] times = new int[10];
int totalTime = 0;

// Sijoitetaan kierrosajat vektoriin, indeksi alkaa 0:sta
for (int i = 0; i < numberOflapses; i++)
{
   int lapseNumber = i + 1;
   int time = random.Next(50, 60);
   Console.WriteLine("Kierros " + lapseNumber + " ajassa " + time);
   times[i] = time;

}

// Luetaan vektorin kaikki alkiot ja summataan kierrosajat yhteen
foreach (int time in times)
{
   totalTime += time;
                
}

Console.WriteLine("Ja kokonaisaika oli: " + totalTime);
```