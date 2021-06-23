# Context
Context binnen code is eigenlijk een erg belangrijk ding maar niet omheen is te gaan. Bijna elk element heeft een context omdat een website/app nou eenmaal content moet hebben. Alle content/code bevindt zich in een folder ergens op een computer of de database. Waar deze content/code zich bevindt is de context waarin ze zich bevinden. Context is hierdoor ook eigenlijk overlappend met de scope maar niet helemaal. Bij een simpele html/css/js website bevindt de .css file zich namelijk vaak in een styles folder. html kan niet zomaar lezen dat .css in die folder zin dus je moet er context bij geven. Dit is dus: `./styles/style.css`. Maar dit is slechts een klein en simpel voorbeeld van context. Wanneer je met req, res begint te werken breid het nog meer uit omdat je niet alleen content in een bepaalde context kan requesten maar ook sturen.

Ook spreek je van context bij bijvoorbeeld javascript code wanneer een variabele zich binnen een lokale scope bevindt zoals een functie. De context van deze variabele is dus binnen de functie en niet in de globale scope van de code. Om deze variabele op te kunnen halen zal je dus eerst de code in de juiste context moeten krijgen wat in dit geval een functie is. zoals hieronder:

```js
function mijnFunctie() {
  
  var persoonNaam = "Gerard";
  // Hier zit je in de context van de funtie en kan je dus persoonNaam ophalen
  
}

// hier zit je buiten de context en kan het niet

```

The term “Context” in programming? (2011, May 26). Stack Overflow.
Bron: [Stackoverflow](https://stackoverflow.com/questions/6145091/the-term-context-in-programming#:~:text=Context%20refers%20to%20the%20execution,symbols%20in%20that%20particular%20execution)

![](https://nsaunders.files.wordpress.com/2010/11/tree.png)

Bron: [https://nsaunders.wordpress.com/2010/11/16/dropbox-tip-continued-convert-a-file-tree-to-html ](Nsaunders)