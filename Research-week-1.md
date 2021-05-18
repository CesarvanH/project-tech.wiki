### Data structures: Objects and arrays.
In dit hoofdstuk wordt eigenlijk de basis beschreven van objects en arrays. Deze 2 data structuren geeft een manier om dingen op te slaan in het geheugen van de computer en dit later weer ergens te gebruiken. Al deze values hebben properties (op null en undefined na). Deze properties kunnen naar boven gehaald worden door middel van value.x of value[“x”]. Arrays zijn ook een soort values met properties maar dit is een groepering op basis van een soort lijst dat altijd start bij 0 en dan optelt (Het eerste item in een array krijgt dus altijd het nummer 0 en niet 1). Booleans, numbers en strings zijn eigenlijk de atomen waarop deze data structures opgebouwd zijn, hierom zijn deze values ook niet te veranderen. 

Omdat al deze values properties hebben moet er natuurlijk ook wat mee worden gedaan. Zo kan een text uppercase gemaakt worden d.m.v .toUppercase. Niet alleen bij normale values kan dit worden gedaan maar ook bij Arrays. Zo kan je bijvoorbeeld het laatste value van een array toevoegen d.m.v push en verwijderen d.m.v pop. 

In deze uitleg wordt eigenlijk gebruik gemaakt van een uitleg op basis van een persoon dat in een eekhoorn verandert zoals een weerwolf maar hij weet niet waarom. Met gebruik van javascript is het mogelijk om naar alle events in zijn dag te kijken en dan met .math te kijken wanneer hij nou het meest in een eekhoorn veranderd en waarom dit gebeurd.

Data Structures: Objects and Arrays :: Eloquent JavaScript. (2018). Eloquent JavaScript. 
Bron: [eloquentjavascript Chapter 04](https://eloquentjavascript.net/04_data.html)


***

###  JavaScript and the Browser
Dit hoofdstuk gaat over webbrowsers en hoe de browsers allemaal javascript interpreteren maar ook allemaal op een andere manier. Het is natuurlijk erg fijn dat de gebruiker veel keuze heeft in de browser die ze gebruiken. Het enige nadeel daarvan is dat wij als web developers er altijd rekening mee moeten houden dat iedere browser iets anders werkt en dat wat je hebt gemaakt misschien niet altijd op welk webbrowser werkt. 

![image](https://user-images.githubusercontent.com/74185700/115712285-dfba6280-a374-11eb-979d-091264bb8d0a.png)
Bron: [academickids](https://academickids.com/encyclopedia/index.php/GameBoy_Advance)

Ook gaat het over het internet en hoe dat eerst is begonnen. Vroeger konden 2 computers met elkaar communiceren d.m.v een kabel (Eigenlijk net als de gameboy multiplayer) maar na een tijd werd het mogelijk om computers met elkaar te laten communiceren via het internet en waren de kabels dus niet meer nodig. 



The web is weer wat heel anders dan het internet. the web is een set van protocollen en formaten dat er voor zorgt dat wij een pagina kunnen bezoeken in de browser. 

een website bestaat dus uit een html format. Dit is eigenlijk de taal die de structuur van de website aangeeft en waar de elementen precies moeten staan. een html bestand bestaat uit veel elementen wat allemaal genesteld in elkaar zitten waardoor er een soort boom diagram komt wat allemaal of uit de head stamt of uit de body.

Het boek gaat natuurlijk over javascript dus ook dat wordt behandeld in dit hoofdstuk. javascript is te gebruiken binnen html met de `<script>` tags maar dit is eigenlijk niet heel gewild en er kan beter gelinkt worden naar een extern js bestand. 

JavaScript and the Browser :: Eloquent JavaScript. (2018). Eloquent JavaScript. 
Bron: [eloquentjavascript Chapter 13](https://eloquentjavascript.net/13_browser.html)
***


### The Document Object Model
Zoals ik eerder heb beschreven bestaat een website eigenlijk uit een soort familie boom van elementen. Bijna elk element heeft een ouder of een kind. Dit zorgt er voor dat er een structuur komt binnen de website en de browser kan interpreteren waar elementen moeten staan. Het is dus ook mogelijk om via code door deze stamboom te bewegen en bijvoorbeeld de parent of de child van een element te selecteren. 

![image](https://user-images.githubusercontent.com/74185700/115712138-aeda2d80-a374-11eb-8894-aa0f27f56cd9.png)

Om deze elementen te selecteren kan je javascript gebruiken en bijvoorbeeld een element selecteren op de parent of door een id dat is meegegeven. Ook is het dan mogelijk om via javascript elementen uit het document te veranderen met andere html code om bijvoorbeeld een volgorde te veranderen of allemaal andere dingen te customizen.

The Document Object Model :: Eloquent JavaScript. (2018). Eloquent JavaScript. 
Bron: [eloquentjavascript Chapter 14](https://eloquentjavascript.net/14_dom.html)
