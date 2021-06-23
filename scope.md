# Scope
Als we het over de scope hebben binnen de “computer science” wereld is de verbinding van een element of naam bij bijvoorbeeld een variabele binnen een bepaald gebied van je code. Je kan dus bijvoorbeeld een variabele aanmaken binnen een functie maar als die functie die variabele nooit returned dan kan je dat variabele niet gebruiken. een scope van een variabele is dus eigenlijk de regio/het gebied waarin je die variabele kan gebruiken. Hieronder zie je een voorbeeld code van hoe scopes werken:
```js
function mijnFunctie() {
  
  var persoonNaam = "Gerard";
  // Hier kan de code persoonNaam gebruiken
  
}

// hier begrijpt de code niet wat persoonNaam is
```
Het werken en begrijpen van scopes is dus erg belangrijk omdat je zo meer controle hebt over de variabele die je aanmaakt, ophaalt en natuurlijk het fixen van bugs. Wat ook belangrijk is is dat je 2 verschillende scopes hebt. 1 i dus de lokale scope wat dus bijvoorbeeld binnen een functie zit en 1 is de globale scope en dat is dus eigenlijk alles wat standaard bereikbaar is en niet binnen een lokale scope valt.

Bronnen:

Busbee, K. L. (2018, December 15). Scope – Programming Fundamentals. Pressbooks. https://press.rebus.community/programmingfundamentals/chapter/scope/
Wikipedia contributors. (2021, May 31). Scope (computer science). Wikipedia. https://en.wikipedia.org/wiki/Scope_(computer_science)
