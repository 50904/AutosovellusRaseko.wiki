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

GeoJSON-kerros
GeoJSON-objektit lisätään karttaan GeoJSON-kerroksen kautta. Sen luomiseen ja lisäämiseen karttaan voimme käyttää seuraavaa koodia:

```JSON
L.geoJSON(geojsonFeature).addTo(map);
```

GeoJSON-objektit voidaan välittää myös kelvollisten GeoJSON-objektien taulukkona.

```JSON
var myLines = [{
    "type": "LineString",
    "coordinates": [[-100, 40], [-105, 45], [-110, 55]]
}, {
    "type": "LineString",
    "coordinates": [[-105, 40], [-110, 45], [-115, 55]]
}];
```
Vaihtoehtoisesti voisimme luoda tyhjän GeoJSON-tason ja liittää sen muuttujaan, jotta voimme lisätä siihen myöhemmin lisää ominaisuuksia.

```JSON
var myLayer = L.geoJSON().addTo(map);
myLayer.addData(geojsonFeature);
```

Asetukset
tyyli
Tyyli-asetusta voidaan käyttää ominaisuuksien tyylittämiseen kahdella eri tavalla. Ensinnäkin voimme välittää yksinkertaisen objektin, joka muotoilee kaikki polut (murtoviivat ja monikulmiot) samalla tavalla:

```JSON
var myLines = [{
    "type": "LineString",
    "coordinates": [[-100, 40], [-105, 45], [-110, 55]]
}, {
    "type": "LineString",
    "coordinates": [[-105, 40], [-110, 45], [-115, 55]]
}];

var myStyle = {
    "color": "#ff7800",
    "weight": 5,
    "opacity": 0.65
};

L.geoJSON(myLines, {
    style: myStyle
}).addTo(map);
```
