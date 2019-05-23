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

De waarde voor 'uploadFolder' moet een map zijn op je harde schijf.
