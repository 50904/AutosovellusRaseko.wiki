GeoJSONin käyttö Leafletin kanssa:
GeoJSON on erittäin suosittu tietomuoto monien paikkatietoteknologioiden ja -palveluiden keskuudessa – se on yksinkertainen, kevyt, suoraviivainen, ja Leaflet on varsin hyvä käsittelemään sitä. Tässä esimerkissä opit luomaan ja käyttämään GeoJSON-objekteista luotuja karttavektoreita.

Tietoja GeoJSONista:

GeoJSON on formaatti erilaisten maantieteellisten tietorakenteiden koodaamiseen. GeoJSON-objekti voi edustaa aluetta (geometria), paikallisesti rajattua kokonaisuutta (ominaisuus) tai ominaisuusluetteloa (ominaisuuskokoelma). GeoJSON tukee seuraavia geometriatyyppejä: piste, viivamerkkijono, monikulmio, monipiste, monilinjamerkkijono ja geometriakokoelma. GeoJSONin ominaisuudet sisältävät geometriaobjektin ja lisäominaisuuksia, ja ominaisuuskokoelma sisältää ominaisuuksien luettelon.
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
Vaihtoehtoisesti voimme välittää funktion, joka muotoilee yksittäisiä ominaisuuksia niiden ominaisuuksien perusteella. Alla olevassa esimerkissä tarkistamme "party"-ominaisuuden ja muotoilemme polygonimme sen mukaisesti:

```JSON
var states = [{
    "type": "Feature",
    "properties": {"party": "Republican"},
    "geometry": {
        "type": "Polygon",
        "coordinates": [[
            [-104.05, 48.99],
            [-97.22,  48.98],
            [-96.58,  45.94],
            [-104.03, 45.94],
            [-104.05, 48.99]
        ]]
    }
}, {
    "type": "Feature",
    "properties": {"party": "Democrat"},
    "geometry": {
        "type": "Polygon",
        "coordinates": [[
            [-109.05, 41.00],
            [-102.06, 40.99],
            [-102.03, 36.99],
            [-109.04, 36.99],
            [-109.05, 41.00]
        ]]
    }
}];

L.geoJSON(states, {
    style: function(feature) {
        switch (feature.properties.party) {
            case 'Republican': return {color: "#ff0000"};
            case 'Democrat':   return {color: "#0000ff"};
        }
    }
}).addTo(map);
```
pointToLayer
Pisteitä käsitellään eri tavalla kuin polylinejä ja polygoneja. Oletusarvoisesti GeoJSON-pisteille piirretään yksinkertaiset merkit. Voimme muuttaa tätä välittämällä pointToLayer-funktion GeoJSON-asetusobjektissa luotaessa GeoJSON-tasoa. Tälle funktiolle välitetään LatLng, ja sen pitäisi palauttaa ILayer-instanssi, tässä tapauksessa todennäköisesti Marker tai CircleMarker.

Tässä käytämme pointToLayer-optiota CircleMarkerin luomiseen:

```JSON
var geojsonMarkerOptions = {
    radius: 8,
    fillColor: "#ff7800",
    color: "#000",
    weight: 1,
    opacity: 1,
    fillOpacity: 0.8
};

L.geoJSON(someGeojsonFeature, {
    pointToLayer: function (feature, latlng) {
        return L.circleMarker(latlng, geojsonMarkerOptions);
    }
}).addTo(map);
```

Voisimme myös asettaa tyyliominaisuuden tässä esimerkissä — Leaflet on tarpeeksi älykäs soveltamaan tyylejä GeoJSON-pisteisiin, jos luot vektorikerroksen, kuten ympyrän, pointToLayer-funktion sisään.

onEachFeature
onEachFeature-vaihtoehto on funktio, jota kutsutaan jokaiselle ominaisuudelle ennen sen lisäämistä GeoJSON-tasolle. Yleinen syy tämän vaihtoehdon käyttöön on ponnahdusikkunan liittäminen ominaisuuksiin, kun niitä napsautetaan.

```JSON
function onEachFeature(feature, layer) {
    // does this feature have a property named popupContent?
    if (feature.properties && feature.properties.popupContent) {
        layer.bindPopup(feature.properties.popupContent);
    }
}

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

L.geoJSON(geojsonFeature, {
    onEachFeature: onEachFeature
}).addTo(map);
```

suodatin
Suodatin-vaihtoehtoa voidaan käyttää GeoJSON-ominaisuuksien näkyvyyden hallintaan. Tämän saavuttamiseksi välitämme funktion suodatinvaihtoehtona. Tätä funktiota kutsutaan jokaiselle GeoJSON-tason ominaisuudelle, ja sille välitetään ominaisuus ja taso. Voit sitten käyttää ominaisuuden ominaisuuksien arvoja näkyvyyden hallintaan palauttamalla arvon true tai false.

Alla olevassa esimerkissä "Busch Field" ei näytetä kartalla.

```JSON
var someFeatures = [{
    "type": "Feature",
    "properties": {
        "name": "Coors Field",
        "show_on_map": true
    },
    "geometry": {
        "type": "Point",
        "coordinates": [-104.99404, 39.75621]
    }
}, {
    "type": "Feature",
    "properties": {
        "name": "Busch Field",
        "show_on_map": false
    },
    "geometry": {
        "type": "Point",
        "coordinates": [-104.98404, 39.74621]
    }
}];

L.geoJSON(someFeatures, {
    filter: function(feature, layer) {
        return feature.properties.show_on_map;
    }
}).addTo(map);
```
Katso esimerkkisivulta yksityiskohtaisesti, mitä GeoJSON-tasolla on mahdollista tehdä.

## Swagger UI
[Linkki swaggerin sivuille, jossa käytetään paikannin.com esimerkkejä](https://app.paikannin.com/public/docs/ui/index.html#/url)

Esimerkkien mukana voisi käyttää: /public/api/devices/location/{deviceId}/{startTime}/{endTime}

<img width="1431" height="721" alt="Screenshot 2026-01-23 113228" src="https://github.com/user-attachments/assets/a1df8705-a2fa-4e97-801b-1bbe1a8ad423" />

<img width="1435" height="721" alt="Screenshot 2026-01-23 113418" src="https://github.com/user-attachments/assets/a9e31cc3-7884-420d-86fc-694dcc843fc2" />

Esimerkki koodi, joka sisältää kaikki atribuutit: 

```JSON
{
  "device": {
    "id": 12345,
    "name": "...",
    "description": "...",
    "serialNumber": "...",
    "imei": "...",
    "model": "...",
    "odometer": 12345,
    "timeCounterInfo": {
      "totalChannel1": 12345,
      "totalChannel2": 12345,
      "totalChannel3": 12345,
      "totalChannel4": 12345,
      "diffChannel1": 12345,
      "diffChannel2": 12345,
      "diffChannel3": 12345,
      "diffChannel4": 12345,
      "diffLimitChannel1": 12345,
      "diffLimitChannel2": 12345,
      "diffLimitChannel3": 12345,
      "diffLimitChannel4": 12345
    },
    "ioChannels": [
      {
        "id": 12345,
        "name": "...",
        "enabled": true
      },
      {
        "id": 12345,
        "name": "...",
        "enabled": true
      }
    ],
    "remainingBatteryCapacityPercentage": 12345,
    "remainingFuelLitres": 12345,
    "remainingFuelKg": 12345,
    "remainingElectricBatteryPercentage": 12345,
    "faultCodes": "...",
    "deviceGroups": [
      {
        "id": 12345,
        "name": "...",
        "contactName": "...",
        "contactEmail": "...",
        "contactGsm": "...",
        "parent": {},
        "children": [
          {},
          {}
        ],
        "depth": 12345
      },
      {
        "id": 12345,
        "name": "...",
        "contactName": "...",
        "contactEmail": "...",
        "contactGsm": "...",
        "parent": {},
        "children": [
          {},
          {}
        ],
        "depth": 12345
      }
    ],
    "fleetManagementFields": {
      "averageFuelConsumption": "...",
      "contacts": "...",
      "costCenter": "...",
      "co2": "...",
      "engine": "...",
      "freeDescription": "...",
      "freeText": "...",
      "fuelType": "...",
      "standardDriver": "...",
      "licensePlate": "...",
      "make": "...",
      "mass": "...",
      "model": "...",
      "registrationDate": "...",
      "vehicleEmissionCalculationType": "...",
      "vehicleManager": "...",
      "vehicleResponsible": "...",
      "vehicleType": "...",
      "vin": "..."
    }
  },
  "locations": [
    {
      "lat": 12345,
      "lon": 12345,
      "speed": 12345,
      "heading": 12345,
      "altitude": 12345,
      "timestamp": 12345,
      "timest": "...",
      "namedLocations": [
        {
          "id": 12345,
          "name": "...",
          "active": true
        },
        {
          "id": 12345,
          "name": "...",
          "active": true
        }
      ]
    },
    {
      "lat": 12345,
      "lon": 12345,
      "speed": 12345,
      "heading": 12345,
      "altitude": 12345,
      "timestamp": 12345,
      "timest": "...",
      "namedLocations": [
        {
          "id": 12345,
          "name": "...",
          "active": true
        },
        {
          "id": 12345,
          "name": "...",
          "active": true
        }
      ]
    }
  ]
}
```

### Paikannin.com REST API
