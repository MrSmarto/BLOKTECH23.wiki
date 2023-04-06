Een API (Application Programming Interface) is een hulpmiddel waarmee programma's met elkaar kunnen communiceren en informatie kunnen uitwisselen. Veel API's zijn open source die je gewoon kan implementeren zodat je eigenlijk gebruik kan maken van andere software en diensten zonder dat je het volledig hoeft te begrijpen. Dit kan handig zijn omdat je dan niet helemaal het wiel opnieuw moet uitvinden maar gewoon een toturial kan volgen hoe je de API kan gebruiken.

Via de webzite [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API) kan je verschillende api's opzoeken. Deze staan gewoon openbaar en zijn dus ook makkelijk te gebruiken door developers rondom de wereld.

## Extra gekozen `API` Herkansing [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)

Op `index.ejs` heb ik twee nieuwe stukjes toegevoegd over deze API. Daarnaast maak ik ook gebruik van de document.addEventListener("DOMContentLoaded") functie die ervoor zorgt dat mijn pagina eerst wacht totdat alle html is geladen.

### Video pauzeren/afspelen

* De video stopt met afspelen als deze uit het scherm (observer) gaat. Maar speelt zichzelf verder af zodra de video weer in beeld is. Om dit te laten werken maak ik gebruik van: `initObserver()` die bij houdt of de video in het beeld zit. In `initObserver()` kan je opties opstellen die bepalen wanneer de video als zichtbaar word gezien, in mijn geval is dat `threshold` van 0.5, de video moet 50% in het beeld zijn op als zichtbaar te worden gezien.

* Daarna maak ik een functie genaamd observerCallback, die wordt uitgevoerd wanneer de zichtbaarheid van de video verandert. Deze functie controleert of de video zichtbaar is met `entry.isIntersecting`. Als de video zichtbaar is, wordt de video afgespeeld met video.play() en wordt er een bericht naar de console gelogd. Als de video niet zichtbaar is, wordt de video gepauzeerd met video.pause() en wordt er een ander bericht naar de console gelogd.

<img width="858" alt="Screenshot 2023-04-06 at 12 09 04" src="https://user-images.githubusercontent.com/118122875/230346426-7062b5cd-00c2-4ed2-bcdd-6679132304e6.png">

### Foto inladen zodra het in de view zit

De lazyLoadImagesCallback functie controleert of de afbeelding in de vieuwport zitten. Als een afbeelding in beeld komt (zichtbaar wordt op het scherm), veranderen ik de bron van de afbeelding naar de echte afbeelding met img.src = img.dataset.src. Dit zorgt ervoor dat de afbeelding pas wordt geladen als deze zichtbaar is. 

Vervolgens heb ik een nieuwe IntersectionObserver met de naam lazyLoadObserver aangemaakt. Deze observer houdt eigenlijk gewoon in de gaten of een foto in beeld komt/verwijnd. En deze geef ik weer mee met de functie lazyLoadImagesCallback als parameter.

Daarna selecteer ik alle afbeeldingen met de class .lazy-image en deze sla ik op, in de variabele lazyImages. Als laatste voeg ik deze afbeelding toe aan lazyLoadObserver. Hierdoor krijg je de functionaliteit dat nu alle afbeeldingen met de .lazy-image class worden bijgehouden en ze pas laden als ze zichtbaar worden op het scherm.

<img width="859" alt="Screenshot 2023-04-06 at 12 09 22" src="https://user-images.githubusercontent.com/118122875/230346457-f62d4b0b-6d22-4137-b46f-31859fcbbbc7.png">


## Anime `API` animechan

Ik heb natuurlijk een applicatie gebouwd rondom het thema anime, daarom ging ik ook opzoek naar een API die kan bijdragen aan dit concept. Ik heb vervolgens een gratis API gevonden genaamd: Animechan

Animechan kan de volgende functies uitvoeren:

1. [Get a random quote](https://animechan.vercel.app/docs#random-quote)
2. [Get a random quote by anime title](https://animechan.vercel.app/docs#random-quote-by-anime)
3. [Get a random quote by anime character](https://animechan.vercel.app/docs#random-quote-by-character)
4. [Get 10 random quotes](https://animechan.vercel.app/docs#10-quotes)
5. [Get 10 quotes by anime title](https://animechan.vercel.app/docs#10quotes-by-anime)
6. [Get 10 quotes by anime character](https://animechan.vercel.app/docs#10quotes-by-character)
7. [Get all available anime names](https://animechan.vercel.app/docs#available-anime)
8. [Get all available character names](https://animechan.vercel.app/docs#available-characters)
9. [Pagination](https://animechan.vercel.app/docs#pagination)

Ik heb uiteindelijk gekozen om nummer 1. [Get a random quote](https://animechan.vercel.app/docs#random-quote) uit te werken voor mijn applicatie. Deze API is terug te vinden in de homepagina. 

Hieronder vindt je de code die ik heb gebruikt voor mijn `API`:

```javascript
const h1 = document.querySelector('section:nth-of-type(3) h1');
const h2 = document.querySelector('section:nth-of-type(3) h2');
const h3 = document.querySelector('section:nth-of-type(3) h3');

fetch('https://animechan.vercel.app/api/random')
    .then(response => response.json())
    .then(data => {
  console.log(data);
  h1.innerHTML = data.anime;
  h2.innerHTML = data.character;
  h3.innerHTML = data.quote;
})

```

Ik zal je stapsgewijs uitleggen wat er in mijn code hierboven gebeurd:

`1.` De eerste drie regels zijn variabelen die elementen selecteren in de HTML-pagina en deze verbindt je met de html elementen. Door middel van de querySelector kunnen we elementen selecteren door hun CSS-selector te selecteren.
> section:nth-of-type(3) h1

`2.` Daarna wordt de fetch-methode gebruikt om gegevens op te halen van een externe API die de animes-inhoud geeft. Het fetch verzoek wordt verzonden naar de URL https://animechan.vercel.app/api/random.
> fetch('https://animechan.vercel.app/api/random')

`3.` Wanneer de API de gegevens terug stuurt, wordt er op de response een .json()-methode aangeroepen om de gegevens om te zetten van JSON-tekst naar javascript. Dit gebeurt via de eerste then-functie die aan de fetch-methode is gekoppeld.
> .then(response => response.json())

`4.` In het tweede then-blok wordt de data - het object dat de API heeft terug gestuurd - gebruikt om de inhoud van de HTML-elementen die we in stap 1 hebben geselecteerd, te wijzigen. data.anime, data.character en data.quote zijn de eigenschappen van het object die de waarden bevatten die moeten worden gekoppeld aan de h1, h2 en h3 elementen.
> h1.innerHTML = data.anime;, h2.innerHTML = data.character; & h3.innerHTML = data.quote;

`5.` De nieuwe gegevens worden vervolgens ingevoegd in de HTML-elementen met behulp van de innerHTML -eigenschap. Dit zorgt ervoor dat de wijziging van de inhoud van de h1, h2 en h3 elementen worden omgezet naar de client-side.
<img width="150" alt="Screenshot 2023-03-15 at 21 51 44" src="https://user-images.githubusercontent.com/118122875/225439531-e353a229-de8f-4296-bb72-eaed420b40d1.png">


`6.` De laatste stap is dat de geretourneerde data wordt gelogd naar de console, zodat we de waarden kunnen bekijken die door de API zijn geretourneerd. Dit gebeurt met de console.log()-methode die de data als argument accepteert.
>  console.log(data);


![13782](https://user-images.githubusercontent.com/118122875/225277559-ccab64de-c543-417e-a362-0d70f4f6a73d.gif)
