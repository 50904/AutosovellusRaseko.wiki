# Yksikkötestaus
Yksikkötestausta (unit testing) tehdään **Jest**-kirjaston avulla. Kirjasto asnnetaan komennolla `npm install --save-dev jest`, jolloin siitä tulee projektin sovelluskehitys riippuvuus. Testejä voidaan ajaa komentoriviltä ja sitä tarkoitusta varten muokataan `package.json`-tiedoston `scripts`-lohkosta `test`-avaimen arvoa: 

```json
"scripts": {
    "test": "jest"
  },
```
Visual Studio Codea varten on useita eri laajennuksia, jotka mahdollistavat automatisoidun testien suorittamisen. Tässä projektissa käytetään **Jest**-laajennusta, jonka tekijä on **Orta**. Laajennuksen asennuksen jälkeen testit saadaa näkyviin Visualstudion vasemman reunan kuvapalkista tests-painikkeella. Kun JavaScript-tiedosto tallennetaan, testit suoritetaan automaattisesti.

![Jest-laajennus](https://github.com/50904/AutosovellusRaseko/blob/development/docs/Pictures/JestTestausVSCode.png)

Testien tila näkyy myös ikkunan alareunan tilarivillä.

![Jest-laajennuksen statustiedot](https://github.com/50904/AutosovellusRaseko/blob/development/docs/Pictures/JestTestResults.png)

# Testien kirjoittaminen
Testit kirjoitetaan testitedostoihin . Perinteisesti Jest-kirjastossa on tehty oma teksti kullekkin testattavalle luokalle tai funktioille. Nykyisin kirjasto mahdollistaa useamman testin tallentamisen samaan testitiedostoon. Jotta testaussovellukset löytyvät testit, ne on nimettävä oikealla tavalla: `moduuli.test.js`. `moduuli` korvataan testattavan moduulin nimellä.

Testausta varten moduulin luokat ja funktiot on julkaistava. Tämä tehdään moduulin lopussa olevalla komennolla `module.exports` Joskus joudutaan testausta varten julkaisemaan kirjastosta komponentteja, joita ei tarvitse normaalisti moduulia (kirjastoa) käyttäessä julkaista. Esim. testattessa moduulin `postgres-tools.js` toimintoja on julkaistava `pool -olio`, jotta Jest osaa suoritettua testit oikein.

```javascript
// TODO: Export all functions and the pool itself. Jest needs the pool to run tests
module.exports = {pool, insertQuery, selectQuery, getFreeVehicles, getVehiclesInUse, getVehicleDetails, getVehicleDetails2, getDiary, runQueryWithValues, getLocationByReg, getVehicleData};
```
Testitiedostossa tuodaan testattava tiedosto `require`-komennolla:

```javascript
// Custom module to make queries from PostgreSQL databases
const pgTools = require('./postgres-tools');
```
>:warning: vaikka testattava moduuli on samassa hakemistossa testaustiedoston kanssa sen polku pitää määritellä.
Täsät syystä projektin juuressa olevien moduulien eteen pitää muistaa lisätä `./` Huomaa Unix-tyyppinen hakemistoerotin.

## Useamman testin sijoittaminen samaan tiedostoon
Jos halutaan suorittaa useampia testejä yhdessä testaustiedostossa, testit on sijoitettava `describe`-funktion sisälle:

```javascript
// Container function to include serveral test functions
describe('a string to describe the module to be tested', () => {

    // 1st test for an object or funktion in the module
    test('a string to identify funktion etc to be tested', () => {

    ...

    });

// 2st test for another object or funktion in the module
   test('a string to identify funktion etc to be tested', () => {

    ...

    });
})

```
## Synkronisen koodin testaaminen 
Silloin kun testataan funktioita tai metodeja, joissa ei ole käytetty callback-funktioita, promise- tai async-await-rakenteita, testin kirjoittaminen on suoraviivaista:

```javascript

```
## Asynkronisen koodin testaaminen
Seuraavassa esimerkissä testataan postgres-tools-moduulin asynkronista funktiota:

```javascript
// 2nd test for runQueryWithValues function
  test('runQueryWithValues', () => {
    let query = {
            text: 'SELECT * FROM jest_test WHERE id = $1',
            values: [2]
        };

        // Define the properties of an object to compare against
        let correctResultSet = {
            id: 2,
            nimi: 'Calle Keckelberg',
            palkka: 7650,
            koodari: false,
            aikaleima: '2025-09-29T08:19:08.101Z'
        };
        // Run the query and wait for the results
            pgTools.selectQuery(query).then((resultset) => {
        
                // Because rows are objects use toEqual for comparison: properties
                // are the same, but objects are different objects
                expect(resultset.rows[0]).toEqual(correctResultSet);
        });
    })
```