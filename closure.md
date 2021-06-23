# Closure
Closure is eigenlijk het toepassen van een scope om bepaalde functies of variabele te handhaven. Door variabelen en functies op te sluiten in bijvoorbeeld een andere functie kan erg handig zijn niet alleen voor de redenen die ik eerder heb besproken in scopes maar ook omdat je op deze manier dingen kan updaten wanneer je dat zelf wil doen. Stel je voor je hebt een counter functie maar die wil je alleen aanroepen wanneer er een andere functie wordt aangeroepen. Dan kan je er dus voor kiezen om de counter functie in de andere functie te zetten zodat de counter pas hoeft te beginnen wanneer er bijvoorbeeld op een knop wordt geklikt en dan pas ook update wanneer de functie weer opnieuw wordt aangeroepen. 

Eigenlijk moet je het bekijken als een soort bubbel waarin het zich bevindt waar je volledige controle over kan hebben.

Hier een voorbeeld van closure:

```js
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```

Dit is dus eigenlijk een soort functie fabriek. bij de `makeAdder(x)` functie geef je alleen het x argument mee (wat natuurlijk vervangen kan worden met alles) en je returned en functie met y als argument. door op deze manier deze argumenten hun eigen closure te geven kan je op een dynamische manier functies schrijven zoals je ziet bij de `var add5` en `var. add10` variabelen die dus eigenlijk de x vervangen en bij de `console.log` de y vervangen.

Bronen:

JavaScript Closures | Daniel Shiffman. (2015). Shiffman [Shiffman](https://shiffman.net/a2z/closures/)

Closures - JavaScript | MDN. (2021, June 6). Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

![](https://cdn.climatechangenews.com/files/2020/12/15103628/14533116017_52edd885b7_c-e1608028652441.jpg)

Bron: [Climatechangenews](https://www.climatechangenews.com/2020/12/15/hydrogen-bubble-burst-europes-face/)