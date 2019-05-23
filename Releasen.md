Releasen gebeurt door een release aan te maken in github. Een release om te testen wordt gebaseerd op develop. Vink dan "this is a pre-release" aan. Een release op master is productie klaar. 
Na het releasen via github, push je ook de bijbehorende docker image naar docker hub:

`docker push idgis/geoide-composer:<versieNR>`