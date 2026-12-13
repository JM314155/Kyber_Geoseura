# Geokätkö Sovellus
#### Sovelluksessa käyttäjät pystyvät etsimään geokätköjen koordinaatteja ja lisäämään niitä. Ilmoituksessa lukee missä ja milloin se on merkitty ja lyhyt kuvaus
#### Käyttäjä pystyy luomaan tunnuksen ja kirjautumaan sisään sovellukseen.
#### Käyttäjä pystyy lisäämään kätköjä ja poistamaan/muokkaamaan niitä.
#### Käyttäjä näkee sovellukseen lisätyt ilmoitukset kätköistä esim, että joku on käynyt kätköllään.
#### Käyttäjä pystyy etsimään ilmoituksia sen perusteella, missä kätköt on.
#### Käyttäjäsivu näyttää, montako ilmoitusta käyttäjä on tehnyt ja listan ilmoituksista ja käyneistä kätköistä.
#### Käyttäjä pystyy valitsemaan ilmoitukselle yhden tai useamman luokittelun (esim. Helsinki/Suomi ).
#### Käyttäjä pystyy ilmoittautumaan kätköön johon käyttäjä on määrittänyt koodin joka kätkössä on. Ilmoituksessa näytetään, ketkä käyttäjät ovat ilmoittautuneet.

# Sovelluksen asennus ja käynnistys

Sovellus käyttää Flaskia ja SQLite-tietokantaa. Ohjeet toimivat Windowsilla, Linuxilla ja macOS:llä.

**1. Asenna Flask**

Windows:
```
pip install flask
```
Linux / macOS:
```
pip3 install flask
```

**2. Luo tietokanta** (kaikki käyttöjärjestelmät)
```
sqlite3 database.db < schema.sql
sqlite3 database.db < init.sql
```
Windowsilla sqlite3-työkalu pitää olla asennettuna (lataa: https://www.sqlite.org/download.html).

**3. Käynnistä sovellus** (kaikki käyttöjärjestelmät)
```
flask run
```
Avaa selaimessa: http://127.0.0.1:5000

---

# Tietoturvahaavoittuvuudet ja kuvakaappaukset

**before** = haavoittuvuus päällä, **after** = korjaus päällä.

## Flaw 1  Broken Access Control (`app.py`)

before (haavoittuva, ylice pääsee alicen kätkön muokkaussivulle):

![Flaw 1 before](screenshots/flaw-1-before-1.png)

after (korjattu, 403 Forbidden):

![Flaw 1 after](screenshots/flaw-1-after-1.png)

## Flaw 2 Cryptographic Failures (`users.py`)

before (haavoittuva, salasanat selkokielisinä)

![Flaw 2 before](screenshots/flaw-2-before-1.png)

after (korjattu, salasanat tiivisteinä):

![Flaw 2 after](screenshots/flaw-2-after-1.png)

## Flaw 3 Injection (`items.py`)

before (haavoittuva, haku vuotaa käyttäjät ja salasanat):

![Flaw 3 before](screenshots/flaw-3-before-1.png)

after (korjattu, injektio ei palauta tietoja):

![Flaw 3 after](screenshots/flaw-3-after-1.png)

## Flaw 4 Identification and Authentication Failures (`app.py`)
(haavoittuva, heikko salasana kelpaa ja kirjautuminen onnistuu):

![Flaw 4 before](screenshots/flaw-4-before-1.png)

![Flaw 4 before](screenshots/flaw-4-before-2.png)

after (korjattu, heikko salasana hylätään):

![Flaw 4 after](screenshots/flaw-4-after-1.png)

## Flaw 5 Security Logging and Monitoring Failures (`app.py`)

(haavoittuva, epäonnistuneita kirjautumisia ei näy lokissa):

![Flaw 5 before](screenshots/flaw-5-before-1.png)

after (korjattu, epäonnistunut kirjautuminen näkyy lokissa):

![Flaw 5 after](screenshots/flaw-5-after-1.png)
