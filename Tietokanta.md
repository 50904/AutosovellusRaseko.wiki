# Postgresql-palvelin
Palvelimen asetukset ovat seuraavat:

```sql
const pool = new Pool({user: 'websovellus',password: 'Q2werty7',host: '127.0.0.1',port: '5432',database: 'autolainaus'});
```

Kättäjältä `websovellus` on seuraavat oikeudet tietokantaobjekteihin:

| Objekti | Tyyppi | Oikeudet |
|---|---|---|
kaikki tietokannat | tietokanta | login
ajossa | näkymä | select, reference (rx)
vapaana | näkymä | select, reference (rx)
ajopaivakirja | näkymä | select, reference (rx)
autoittain | näkymä | select, reference (rx)
autojen_tila | näkymä | select, reference (rx)
aktiivinen_ajo | näkymä | select, reference (rx)


Muihin tietokantaobjekteihin `websovellus`-roolilla ei ole oikeuksia.

## Web-sovelluksen näkymät
Selainpohjaisista sovellusta ajatellen tietokantaan tehtiin uusia näkymiä. Niiden käyttämiseen luotiin uusi käyttäjärooli
`websovellus`.

Käyttäjätunnus voidaan luoda seuraavalla komennolla:

```sgl
-- Role: websovellus
-- DROP ROLE IF EXISTS websovellus;

CREATE ROLE websovellus WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  NOBYPASSRLS
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:ORfDcXkLragaCfX79lJ3sQ==$l2ULk46oA/sg6ITZmGEBuZ0B6VmMFVAmhP2AIFpRVRc=:u79lxGmxQ1Tw8NFBPyfBlBbG2+Ykrj6RIAAC5yIv8Tw=';
```