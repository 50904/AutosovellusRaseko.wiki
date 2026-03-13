# Ajoneuvojen paikannustiedot 
Ajoneuvojen paikannustiedot saadaan `app.paikannin.com`-osoitteesta API-kutsujen avulla. Seuraavassa esimerkissä haetaan Rasekon kaikkien ajoneuvojen nykyinen sijainti URL-osoitteesta `https://app.paikannin.com/public/api/devices/location/allpublic`. Kyselyn otsakkeisiin lisätään `API_KEY`-otsake, jonka arvoksi annetaan yrityksen toimittamaan avaimen arvo. API-kysely palauttaa seuraavan tulosjoukon:

```json
[
  {
    "altitude": 0,
    "deviceId": 104619,
    "deviceName": "FNK-129",
    "heading": 0,
    "lat": 60.47749710083008,
    "lon": 22.165159225463867,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-12T12:22:19Z",
    "timestamp": 1770898939000
  },
  {
    "altitude": 0,
    "deviceId": 98457,
    "deviceName": "FPB-343",
    "heading": 0,
    "lat": 60.4775390625,
    "lon": 22.165109634399414,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-12T12:59:20Z",
    "timestamp": 1770901160000
  },
  {
    "altitude": 0,
    "deviceId": 110844,
    "deviceName": "FPV-789",
    "heading": 0,
    "lat": 60.479000091552734,
    "lon": 22.162464141845703,
    "namedLocations": [
      {
        "id": 273687,
        "name": "EK4"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T10:20:39Z",
    "timestamp": 1770978039000
  },
  {
    "altitude": 0,
    "deviceId": 59640,
    "deviceName": "OXZ-915",
    "heading": 0,
    "lat": 60.477760314941406,
    "lon": 22.165241241455078,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T10:01:53Z",
    "timestamp": 1770976913000
  },
  {
    "altitude": 0,
    "deviceId": 70417,
    "deviceName": "XOE-689",
    "heading": 0,
    "lat": 60.479007720947266,
    "lon": 22.16250991821289,
    "namedLocations": [
      {
        "id": 273687,
        "name": "EK4"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T08:04:26Z",
    "timestamp": 1770969866000
  },
  {
    "altitude": 0,
    "deviceId": 98437,
    "deviceName": "XUX-682",
    "heading": 0,
    "lat": 60.67884826660156,
    "lon": 21.970617294311523,
    "namedLocations": [],
    "speed": 0,
    "timest": "2026-02-13T07:23:11Z",
    "timestamp": 1770967391000
  }
]
```

# Paikannin-palvelun käyttäminen Fetch-kirjasto avulla 

Järjestelmässä käytetään API-kutsuja. Selainkäyttäjä saa omalta sovelluspalvelimelta dataa rajapinnan (Application Interface, API) kautta. Oma pelvelin puolestaan hakee ajoneuvojen sijaintitietoja **paikannin.com**-palvelun rajapinnan kautta. Sen käyttämiseen tarvitaan erillinen avain (API-key), joka on vain oman palvelimen käytössä. Sitä ei milloinkaan paljasteta selainsoveluksessa. Toimintaperiaate ilmenee seuraavasta kaaviosta:
 
<img width="491" height="241" alt="image" src="https://github.com/user-attachments/assets/b3fb1952-818e-4ae6-88e9-28f95a4b92c8" />


Autolainaus-sovelluksen palvelimella on omat URL-osoitteet API-kutsujen tekemistä varten. Käyttäjän selain hakee auton paikkatiedot `.handlebars`-tiedostoon upotetun skriptin perusteella oman palvelimen kautta. Auton paikantamiseen ja kartan piirtämiseen tarvittava koodi on seuraava:

```handlebars
             <script>
                // Async funktion to get data from server API
                const loadJsonData = async() => {
                     
                    let queryRegister = document.getElementById('register').innerHTML;
                    let apicall = 'api/vehiclePositionData?register=' + queryRegister;
                   
                    // Use function to get data from server API                   
                    const response = await fetch(apicall);
                    const jsonData = await response.json();

                    // Convert it back to object
                    const data = await JSON.parse(jsonData);

                    // Get individual properties
                    let latitude = data.lat;
                    let longitude = data.lon;
                    let register = data.rekister;

                    // Initialize the map and set its view to the specified coordinates and zoom level
                    let rasekomap = L.map('mapid').setView([latitude, longitude], 16);

                    // Add a tile layer to the map (OpenStreetMap tiles)
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: 'Map data © <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
                        maxZoom: 19,
                    }).addTo(rasekomap);

                    // Add a marker at the specified coordinates
                    let marker = L.marker([latitude, longitude]).addTo(rasekomap);

                    // Set the popup text
                    let info = dokument.getElementById('register').innetHTML
                    marker.bindPopup(info)
                }

                // Call the function 
                loadJsonData();
            </script>
```
Palvelinsovelluksen `app.js`-tiedostossa on URL-reititys, joka palauttaa tarvittavat tiedot. Seuraavassa esimerkissä annetaan esimerkkinä kiinteät paikkatiedot:

```javascript
app.get('/api/vehiclePositionData', (req, res) => {

    register = req.query.register
    console.log(register)

    // Example data as JavaScript object from external source
    let data = {lat: 60.4786,
                lon: 22.1636,
                register: register
    }

    // Convert data to JSON 
    let jsonData = JSON.stringify(data)
    
    // Send JSON-data as response
    res.json(jsonData);
})
```

Silloin, kun palvelin hakee dynaamisesti tiedot toiselta palvelimelta, URL-reititys käyttää `fetch`-funktiota lukeakseen tiedot paikannin.com:n API-kutsujen avulla. Ne on suojattu API-avaimella, joka on lisättävä API-kutsun otsaketietoihin (HTTP header). Seuraavassa esimerkissä on kuvattu, miten otsaketietoihin lisätään API-avain.

```Javascript
// Vaadittu URL
fetch("https://api.example.com/data", {
  // tehdään pyyntö GET metodina
  method: "GET",

  // Headerin käyttö
  headers: {
    "Authorization": "Bearer YOUR_TOKEN"
  }
})
  // Response kääntää datan JSON muodossa
  .then(response => response.json())

  // Tulostetaan sivulta tuleva tieto konsoliin
  .then(data => console.log(data))

  // Catch hoitaa vikatilanteen ja tulostaa vian konsoliin
  .catch(error => console.error(error));
```


# Paikannin-palvelun käyttäminen Requests-kirjaston avulla

**Requests** on kirjasto, jonka avulla Python-sovellus pystyy hakemaan dataa Web-palveluista. Seuraavassa koodikatkelmassa on esmerkki kirjaston käyttämiseen, Kirjasto asennetaan komennolla pip install requests.


```Python
import requests

# Vaadittu URL
url = "https://api.example.com/data"

# Headerin käyttö 
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# Tallenetaan GET metodi data response muuttujaan
response = requests.get(url, headers=headers)

# Tulostetaan response JSON muodossa.
print(response.json())
```

