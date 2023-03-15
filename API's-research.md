Een API (Application Programming Interface) is een hulpmiddel waarmee programma's met elkaar kunnen communiceren en informatie kunnen uitwisselen. Veel API's zijn open source die je gewoon kan implementeren zodat je eigenlijk gebruik kan maken van andere software en diensten zonder dat je het volledig hoeft te begrijpen. Dit kan handig zijn omdat je dan niet helemaal het wiel opnieuw moet uitvinden maar gewoon een toturial kan volgen hoe je de API kan gebruiken.

Via de webzite [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API) kan je verschillende api's opzoeken. Deze staan gewoon openbaar en zijn dus ook makkelijk te gebruiken door developers rondom de wereld.

## Gekozen `API`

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


Write about what client or third party you researched and why you used specific API's for your feature.

* What web API's did you find that could be implemented in your project?
* What third party API's did you find that could be implemented in your project? 
* Why did you choose your specific API? Based on documentation? Based on ease of use?
* Did the API hav exactly the data you were looking for or did you need to combine multiple API calls?
* How does the web API work?
* If you are using a third-party API how does it work? Do you need extensive authentication to interact with it?

![13782](https://user-images.githubusercontent.com/118122875/225277559-ccab64de-c543-417e-a362-0d70f4f6a73d.gif)
