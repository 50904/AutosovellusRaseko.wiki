GeoJSONin käyttö Leafletin kanssa:
GeoJSON on erittäin suosittu tietomuoto monien paikkatietoteknologioiden ja -palveluiden keskuudessa – se on yksinkertainen, kevyt, suoraviivainen, ja Leaflet on varsin hyvä käsittelemään sitä. Tässä esimerkissä opit luomaan ja käyttämään GeoJSON-objekteista luotuja karttavektoreita.

Tietoja GeoJSONista:

GeoJSON on formaatti erilaisten maantieteellisten tietorakenteiden koodaamiseen. GeoJSON-objekti voi edustaa aluetta (geometria), paikallisesti rajattua kokonaisuutta (ominaisuus) tai ominaisuusluetteloa (ominaisuuskokoelma). GeoJSON tukee seuraavia geometriatyyppejä: piste, viivamerkkijono, monikulmio, monipiste, monilinjamerkkijono, monimonikulmio ja geometriakokoelma. GeoJSONin ominaisuudet sisältävät geometriaobjektin ja lisäominaisuuksia, ja ominaisuuskokoelma sisältää ominaisuuksien luettelon.
Leaflet tukee kaikkia yllä olevia GeoJSON-tyyppejä, mutta ominaisuudet ja ominaisuuskokoelmat toimivat parhaiten, koska niiden avulla voit kuvata ominaisuuksia ominaisuusjoukolla. Voimme jopa käyttää näitä ominaisuuksia Leaflet-vektoreidemme muotoiluun. Tässä on esimerkki yksinkertaisesta GeoJSON-ominaisuudesta:

```JSON
var geojsonFeature = {
    "type": "Feature",
    "properties": {
        "name": "Coors Field",
        "amenity": "Baseball Stadium",
        "popupContent": "This is where the Rockies play!"
    },
    "geometry": {
        "type": "Point",
        "coordinates": [-104.99404, 39.75621]
    }
};
```