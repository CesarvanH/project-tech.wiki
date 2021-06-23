# Hoisting
Hoisting is eigenlijk een slim javascript mechanisme om scopes te ontgaan. Het is namelijk mogelijk om variabelen als het ware naarboven te trekken/hoisten en deze variabele te gebruiken buiten hun scope. Dit kan dus voor meerdere situaties handig zijn. soms heb je in functies variabelen aangemaakt die toch ook andere functies moeten kunnen bedienen. Waar je dan wel op moet letten is dat het alleen de verklaring/declaration naar boven trekt en dus niet  de assignments. 

```js
function hoist() {
  a = 20;
  var b = 100;
}

hoist();

console.log(a);
/*
Accessible as a global variable outside hoist() function
Output: 20
*/

console.log(b);
/*
Since it was declared, it is confined to the hoist() function scope.
We can't print it out outside the confines of the hoist() function.
Output: ReferenceError: b is not defined
*/

```
Zoals je in de code hierboven ziet is de variabele a een globale variabele en als het ware naar boven getrokken/hoisted waardoor je buiten de scope van de functie nog a kan ophalen. Echter kan dit niet bij var b omdat deze variabele gedeclareerd wordt binnen de functie en dus ook binnen de functie blijft. 

Dit kan handig zijn om bijvoorbeeld een variabele te gebruiken voor hij is vastgesteld Variables worden namelijk wel gelezen door javascript wanneer ze nog niet zijn vastgesteld dus de computer weer dat het bestaat maar wanneer er een variabele wordt gebruikt wat later pas wordt vastgesteld is het dus nog een lege variabele en is het gebruiken nutteloos. Hierom kan het bijvoorbeeld handig zijn om deze variabele naar boven te hoisten zodat het eerder gebruikt kan worden. 



Wakio, M. (2021, April 25). Understanding Hoisting in JavaScript. DigitalOcean. 
Bron: [Digitalocean](https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:~:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local.)
