# Yksikkötestaus
Yksikkötestausta (unit testing) tehdään **Jest**-kirjaston avulla. Kirjasto asnnetaan komennolla `npm install --save-dev jest`, jolloin siitä tulee projektin sovelluskehitys riippuvuus. Testejä voidaan ajaa komentoriviltä ja sitä tarkoitusta varten muokataan `package.json`-tiedoston `scripts`-lohkosta `test`-avaimen arvoa: 

```json
"scripts": {
    "test": "jest"
  },
```
Visual Studio Codea varten on useita eri laajennuksia, jotka mahdollistavat automatisoidun testien suorittamisen. Tässä projektissa käytetään **Jest**-laajennusta, jonka tekijä on **Orta**. Laajennuksen asennuksen jälkeen testit saadaa näkyviin Visualstudion vasemman reunan kuvapalkista tests-painikkeella. Kun JavaScript-tiedosto tallennetaan, testit suoritetaan automaattisesti.

![Jest-laajennus](https://github.com/50904/AutosovellusRaseko/blob/development/docs/Pictures/JestTestausVSCode.png)

# Testien kirjoittaminen
Testit kirjoitetaan testitedostoihin . Perinteisesti Jest-kirjastossa on tehty oma teksti kullekkin testattavalle luokalle tai funktioille. Nykyisin kirjasto mahdollistaa useamman testin tallentamisen samaan testitiedostoon. Jotta testaussovellukset löytyvät testit, ne on nimettävä oikealla tavalla
Testien tila näkyy myös ikkunan alareunan tilarivillä.


![Jest-laajennuksen statustiedot](https://github.com/50904/AutosovellusRaseko/blob/development/docs/Pictures/JestTestResults.png)

