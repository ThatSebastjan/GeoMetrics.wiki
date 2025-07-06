# Splošni uporabnik

## Prijava v sistem

Uporabnikom, ki ne želijo upravljati z lokalno različico projekta ali dodajati/spreminjati funkcionalnosti, je na [tej povezavi (TODO URL)](http://example.com) na voljo najnovejša produkcijska različica aplikacije.

Nadaljne informacije za prijavo v aplikacijo in uporabo najdete na [podstrani z primeri uporabe](./Primeri-uporabe#1-uporabniški-računi).

<br>



# Razvijalec

Sledeča navodila so namenjena uporabnikom, ki želijo za lastno uporabo in nadaljni razvoj vzpostaviti lokalno instanco projekta.

<br>

Večji del projekta je napisan v programskem jeziku JavaScript, za katerega potrebujete izvajalno okolje [Node.js](https://nodejs.org/en).

<br>

## Namestitev

Najprej klonirajte repozitorij z uporabo naslednjega ukaza (priporočeno je kloniranje glavne veje, saj ta vsebuje najnovejšo stabilno kodo):

```
git clone https://github.com/ThatSebastjan/GeoMetrics.git
```
<br>


## Spletna aplikacija

Za delovanje spretne aplikacije je potreben lasten MapBox API ključ. Za kreacijo se obrnite na [MapBox dokumentacijo](https://docs.mapbox.com/help/dive-deeper/access-tokens/).

Ko imate svoj API ključ je potrebno v mapi `/WebApp/frontend/` ustvariti datoteko z imenom `.env` z naslednjo vsebino:

```
REACT_APP_MAPBOX_TOKEN=<Vaš MapBox API ključ>
```
<br>

Potreben je tudi GitHub access token za uporabo GitHub Models (umetna inteligenca za generiranje povzetka poročila). Access token lahko ustvarite v nastavitvah uporabniškega profila pod razdelkom Developer Settings > Personal access tokens > Fine-grained tokens. Ustvarjen žeton mora imeti Read-only dovoljenje za dostop do GitHub Models.<br>

Generiran žeton shranite v datoteko `.env` v direktorij `/WebApp/backend/` na sledeč način:
```
ACCESS_TOKEN=<generiran žeton>
```

<br>


### Namestitev in zagon v okolju Docker

Če želite spletno aplikacijo zagnati v Docker kontejnerju izvedite naslednje korake:

```
cd ./GeoMetrics/WebApp
docker-compose up -d
```
<br>


### Lokalna namestitev

V primeru, da želite spletno aplikacijo pognati brez kontejnerizacije lahko to storite na spodaj naveden način.


#### Zaledni del

Pred zagonom zalednega dela aplikacije, te potrebno namestiti in zagnati MongoDB, ki ga lahko prensete [tukaj](https://www.mongodb.com/).

```
cd ./GeoMetrics/WebApp/backend && npm i
npm start
```


#### Čelni del

Najprej se premestite v mapo `/frontend`

```
cd ../frontend
```

Nato namestite odvisnosti in zaženite začetno skripto

```
npm i
npm start
```

Aplikacija vam je sedaj dostopna na povezavi http://localhost:3000.

<br>



### Uvoz podatkov

Za uporabo aplikacije je potrebno v podatkovno bazo uvoziti podatke.
Pred pričetkom tega postopka se prepričajte da podatkovna baza teče!
<br>

Za uvoz podatkov boste potrebovali **MongoDB Command Line Database Tools**, ki jih lahko prensete na [tej povezavi](https://www.mongodb.com/try/download/database-tools).

Potrebovali boste tudi arhiv podatkov, ki je dostopen [tukaj](https://univerzamb.sharepoint.com/:u:/r/sites/3-logy/Dokumenti%20v%20skupni%20rabi/General/GeoMetricsDB.zip?csf=1&web=1&e=OWLd4X).
<br>

Ko ste prenesli zgoraj navedeno, razširite arhiv z podatki in nato zaženite naslednji ukaz:

```
mongorestore --host localhost:27017 --gzip --db GeoMetricsDB <pot do razširjenega arhiva podatkov>
```

V primeru da ste prenesli zip arhiv **MongoDB Command Line Database Tools**, je ukaz potrebno zagnati iz direktorija kjer se nahajajo izvedljive datoteke ali pa to mapo dodati v sistemsko pot (sistemska okoljska spremenljivka `PATH`).

Počakajte da se ukaz zaključi (to traja nekaj časa, saj na koncu poteka indeksiranje in lahko izgleda kot da je mongorestore obvisel).

<br>



### Konfiguracija

Čelni del aplikacije bo privzeto dostopen na vratih 3000, zaledni del pa na vratih 3001.
V primeru da želite spremeniti vrata na katerih teče zaledni del to lahko storite v konfiguracijski datoteki `/WebApp/backend/config.js`.

V primeru zagona v Docker-ju ne pozabite posodobiti vrat v datoteki `/WebApp/docker-compose.yaml`.

<br>



## Upravljalec podatkovne baze

Pred začetkom uporabe upravljalca podatkovne baze je potrebno zagnati zaledni del spletne aplikacije, kajti komunikacija med upravljalcem in potakovno bazo poteka preko API strežnika. Če še tega niste storili sledite [navodilom za vzpostavitev spletne aplikacije](#spletna-aplikacija).

Dodatno, je za izgradjno in zagon aplikacije je potrebno namestiti [Javo](https://www.oracle.com/java/technologies/downloads/).

<br>


### Zagon

#### Z uporabo ukazne vrstice

Odprite ukazno vrstico in se premestite v direktorij `/DesktopApp`.

Če ste na sistemu Windows zaženite ukaz `gradlew.bat run`, drugače zaženite `./gradlew run`, kar bo sprožilo izgradnjo in zagon aplikacije.

#### Z uporabo IDE-ja IntelliJ IDEA

Mapo `/DesktopApp` odprite v IDE-ju in zaženite Main.kt

<br>



### Konfiguracija

Privzeto upravljalec pričakuje da je zaledni del dostopen na povezavi http://localhost:3001/manegement.<br>V primeru da ste vrata spremenili ali se želite povezati na oddaljen strežnik, lahko spremenite API URL tako, da v direktoriju `/DesktopApp` ustvarite datoteko `.env` z naslednjo vsebino:

```
API_URL=<povezava do /manegement točke API-ja>
```