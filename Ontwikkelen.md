### Software

Geoide-Composer is geschreven in Javascript met het Meteor framework. Installeer dus Meteor zoals aangegeven op hun [website](https://www.meteor.com/install).

### Configuratie

Er is een settings.json bestand nodig met de volgende inhoud:
```
{
  "legendGraphic": {
    "uploadFolder": "path/to/upload/images/"
  },
  "requestcache": {
    "delay" : 300000 
  }
}
```

De waarde voor 'uploadFolder' moet een map zijn op je harde schijf. Zet het settings.json bestand in de root van het project.

### Starten 
De applicatie start je door eerst `meteor npm install` en daarna `meteor --settings settings.json` uit te voeren. Op localhost:3000 draait nu een meteor applicatie.