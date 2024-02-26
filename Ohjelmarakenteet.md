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