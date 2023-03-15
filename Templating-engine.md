De manier hoe javascript templates worden gebruikt vond ik toen ik dat voor het eerst hoorde in de les moeilijk te begrijpen met de voorgaande kennis die we hebben geleerd tijdens CMD. We werkten namelijk alleen met statische html pagina's waarin we onze codes schreven.

## Javascript templating
Eigenlijk spreekt het wel voor zich, met javascript templating kan je templates maken die je gemakkelijk meerdere keren kan gebruiken zonder dat je telkens een volledig nieuwe pagina moet schrijven. Dit werkt heel goed met node.js omdat je vaak met een server en een database werkt waarin verschillende soorten informatie gerenderd moet worden in de javascript templates. Hierdoor wordt je website dynamisch en makkelijker beheerbaar. Er zijn verschillende soorten javascript templating talen die je kan gebruiken, wij kregen namelijk in de les de volgende talen voorgesteld:

* [EJS](https://ejs.co/)
* [Handlebars](https://handlebarsjs.com/)
* [PUG](https://pugjs.org/api/getting-started.html)
* [Express handlebars](https://www.npmjs.com/package/express-handlebars)

De leraren van blok TECH hebben ook allemaal een andere persoonlijke voorkeur. We hebben het kort gehad over de verschillen tussen de javascript templating talen. Persoonlijk sprong [EJS](https://ejs.co/) er wel uit bij mij, omdat de taal heel toegankelijk aanvoelde toen ik zag hoe het wordt gebruikt. Toch heb ik ook even naar de andere javascript templating talen gekeken. Ik vindt dat [Handlebars](https://handlebarsjs.com/) best oud en onefficient geschreven is vergeleken met EJS. PUG en Express handlebars hadden mij ook niet kunnen overtuigen. 

Een voorbeeld van hoe EJS wordt toegepast:

```EJS
<h1><strong><%= film.title %></strong></h1>
<p><strong>Afleveringen:</strong> <br> <%= film.episodes %></p>
<p><strong>Releasedatum:</strong> <br> <%= film.release %></p>
<p><strong>Beschrijving:</strong> <br> <%= film.descriptions %></p>
<img src="../public/upload/images/movies/<%= film.photo %>" alt="<%= film.title %>">
```

Ik heb dus besloten om [EJS](https://ejs.co/) te gebruiken voor mijn applicatie.

![download](https://user-images.githubusercontent.com/118122875/225400554-7e080154-fc12-410b-b41c-c0cf627c5e56.png)





