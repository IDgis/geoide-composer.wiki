# Composer
De composer voor Ca-webapp is te bereiken op https://composer.geoide.nl
De \<server\> variable van de wms en wfs staat in de google drive spreadsheet in de kolom 'CA-webapp adres'
# Services

## wms

url: `https://<server>/crs-deegree-webservices/services?`
wms versie is 1.1.1 en print formaat is png

## wfs

url: `https://<server>/crs-deegree-webservices/services?`
wfs versie is 1.1.0

# Lagen
## Contractpercelen
- De laag contractpercelen bevat de laag '___Contractpercelen' uit bovenstaande wms.
- Deze laag heeft als featureType-service bovenstaande wfs met als FeatureType 'cg:contract_gebruiker_env'.
- De properties zijn 'gebruiker' (label:Gebruiker), 'contractnr' (label: Contractnummer) en eventueel 'objectnaam' (label: Objectnaam). 
- Zet bij beide de vinkjes voor 'Zoeken' en 'Info' aan
## Kadastrale percelen
- De laag Kadastrale percelenbevat de laag '___kadpercelen_default' uit bovenstaande wms.
- Deze laag heeft als featureType-service bovenstaande wfs met als FeatureType 'kpd:kadpercelen_default'.
- De properties zijn 'perceel_gemcode' (label:Kad.perceel - gem.code) en 'perceel_gemnaam' (label: Kad.perceel - gem.naam). 
- Zet bij beide de vinkjes voor 'Zoeken' en 'Info' aan

# Kaarten
De kaart heeft in elk geval de hierboven aangemaakte lagen 'Contractpercelen' en 'Kadastrale percelen'.