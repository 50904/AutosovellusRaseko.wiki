# Kirjastot
Sovellus käyttää ulkoisia kirjastoja sekä joitakin itse luotuja kirjastoja.

## Ulkoiset kirjastot
Ulkoiset kirjastot ladataan **Node Package Manger**-komennoilla **NPM**-repositorioista. Sovellus käyttää seuraavia ulkoisija kirjastoista:

| Kirjasto | Käyttötarkoitus | Asennuskomento |
|---|---|---|
Express | URL-reititys ja sivujen renderöinti | `npm install express`
Express-handelbars | sivumallinne dynaamisen datan esittämiseen | `npm install express-handlebars`
Express-session | Evästeet istuntotietojen tallentamiseen | `npm install express-session`
dotenv | Ympäristömuuttujien käsittely | `npm install dotenv`
pg | PostgreSQL-tietokantojen käyttäminen | `npm install pg`
pg-pool | Useiden samanaikaisten yhteyksien tuki tietokantayhteyksien tuki | `npm install pg-pool`

## Omat kirjastot
Tavoitteena on pitää pääohjelma `app.js` mahdollisimman lyhyenä ja helposti luettavana. Web-palvelimen perustoimintojen ja URL-reitytkseen kuulumattomat tehtävät on määritelty erillisillä moduuleilla. Ne ilmenevät seuraavasta taulukosta:

| Kirjasto | Käyttötarkoitus |
|---|---|
postgres-tools | Tietokantaan liittyvät operaatitot

# Projektin hakemistorakenne
Projektia varten on luotu seuraava hakemistorakenne:

<img width="305" height="698" alt="image" src="https://github.com/user-attachments/assets/7c981722-94b4-4a44-8df6-990ce435ae78" />

## Juurihakemisto
Projektin juurihakemistossa on pääohjelma `app.js` sekä itse tehdyt kirjastot sekä ulkoisten kirjastojen lataamiseen tarvittavat tiedostot. Tiedostojen nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta.

| Tiedosto | Käyttötarkoitus |
|---|---|
`app.js` | Varsinainen Express-sovellus, projektin pääohjelma
`postgres-tools.js` | Moduuli tietokantaoperaatioiden suorittamiseen
`settings.json` | Sovelluksen asetukset 
`package.json` | Sovelluksen tiedot ja riippuvuudet
`package-lock.json` | Tarkennetut riippuvuudet
`.gitignore` | Estää node.js:n roskatiedostojen päivitykset etärepositoriion

## Public
Hakemistosta löytyvät alihakemistot sivujen staattisille elementeille, kuten **css**-tiedostoille, kuville, kuvakkeille ja selainpään javascript-koodille.

## Views 
Hakemistossa sijaitsevat **handlebars**-sivupohjat kullekkin sivuston sivulle. Sivupohjissa on sivun `body`-osan elementit. `head`-elementin sisältö on määritelty tiedostossa `main.handlebars` ja se on tallennettu alihakemistoon `layouts`. Sivuilla toistuvat elementit on tallennettu `partials`-hakemistoon.

Useammalla sivulla käytetty valikko `menu.handlebars` on tallennettu `view/partials`-hakemistoon. Yksittäisillä sivuilla valikko tuodaan näkyviin
seuraavasti:

```handlebars
<body>
    {{> menu }}
<div class="container">
    <h1 class="align-center">Auton kaikki ajot</h1>
    <p class="align-center">Seuraavasta taulukosta näkyy valitsemasi auton kaikki ajot</p>
    <div class="alignment-box">
    <table>
        <tr>
            <th>Kuljettaja</th>
            <th>Tarkoitus</th>
            <th>Lähtö</th>
            <th>Paluu</th>
        </tr>
```
Huomaa merkintätapa `{{> partials_tiedostoon_nimi }}`.

## docs
Hakemisto on tarkoitettu sovelluksen dokumenttien säilyttämiseen. Wiki-sivujen kuvat löytyvät alihakemistosta `pictures`.