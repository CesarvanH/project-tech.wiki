# Scope

Als we het over de scope hebben binnen de “computer science” wereld is de verbinding van een element of naam bij bijvoorbeeld een variabele binnen een bepaald gebied van je code. Je kan dus bijvoorbeeld een variabele aanmaken binnen een functie maar als die functie die variabele nooit returned dan kan je dat variabele niet gebruiken. Wat zich binnen die functie bevindt is dus eigenlijk de scope van die variabele. Hieronder een voorbeeld:

``` js function mijnFunctie() {
  
  var persoonNaam = "Gerard";
  // Hier kan de code persoonNaam gebruiken
  
}

// hier begrijpt de code niet wat persoonNaam is

```

Het werken en begrijpen van scopes is dus best belangrijk omdat dit er voor zorgt dat je bijvoorbeeld 1 functienaam meerdere keren kan gebruiken en op 2 verschillende plekken een andere betekenis kan geven. Ook is dit natuurlijk erg belangrijk voor bugfixing omdat er anders veel bugs ontstaan.

Wikipedia contributors. (2021, May 10). Scope (computer science). Wikipedia. 
Bron: [Wikipedia](https://en.wikipedia.org/wiki/Scope_(computer_science))
