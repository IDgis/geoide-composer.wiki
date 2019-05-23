Tijdens het ontwikkelen (met ```meteor --settings settings.json```) wordt de applicatie continu gebouwd door Meteor. 
Echter om een docker-image te bouwen moet je shell 'gekoppeld' zijn aan een docker-machine. Dit kan met `docker-machine env <naam>`. Daarna voer je het volgende commando uit in de applicatie map:

`docker build .` 

Let op de punt aan het einde! Je kunt hier ook een tag meegeven: 

`docker build -t idgis/geoide-composer:<versieNR> .`

Voor ontwikkelen gebruiken we de tag \<nextVersieNr-dev-\<nr>>. Bijvoorbeeld: de huidige versie is 1.3.2 en we ontwikkelen voor 1.4.0 dan wordt de tag 1.4.0-dev-1.