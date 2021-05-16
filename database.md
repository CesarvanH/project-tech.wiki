# Database structure

De structuur en schema’s van mijn database zijn atm eigenlijk best simpel. Later bij het implementeren van persoonlijke accounts zal het ingewikkelder worden maar voor nu moet ik eigenlijk alleen de data van de recepten opslaan.  dit doe ik in het volgende schema:

`const mongoose = require('mongoose');`

`const recepeSchema = new mongoose.Schema({`
    `title: String,`
    `description: String,`
    `ingredient: String`
`});`

`const Recepe = mongoose.model('Recepe', recepeSchema);`
