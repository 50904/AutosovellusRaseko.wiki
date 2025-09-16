# Kirjastot
Sovellus käyttää ulkoisia kirjastoina sekä joitakin itse luotuja kirjastoja.

## Ulkoiset kirjastot
Ulkoiset kirjastot ladataan **Node Package Manger**-komennoilla **NPM**-repositorioista. Sovellus käyttää seuraavia ulkoisija kirjastoista:

| Kirjasto | Käyttötarkoitus | Asennuskomento |
|---|---|---|
Express | URL-reititys ja sivujen renderöinti | `npm install express`
Express-handelbars | sivumallinne dynaamisen datan esittämiseen | `npm install express-handlebars`
pg | PostgreSQL-tietokantojen käyttäminen | `npm install pg`
pg-pool | Useiden samanaikaisten yhteyksien tuki tietokantayhteyksien tuki | `npm install pg-pool`

## Omat kirjastot
Tavoitteena on pitää pääohjelma `app.js` mahdollisimman lyhyenä ja helposti luettavana. Web-palvelimen perustoimintojen ja URL-reitytkseen kuulumattomat tehtävät on määritelty erillisillä moduuleilla. Ne ilmenevät seuraavasta taulukosta:

| Kirjasto | Käyttötarkoitus |
|---|---|
postgres-tools | Tietokantaan liittyvät operaatitot

# Projektin hakemistorakenne
Projektia varten on luotu seuraava hakemistorakenne:

![Kansiorakenne](https://github.com/50904/AutosovellusRaseko/blob/main/docs/pictures/Kansiorakenne.png)