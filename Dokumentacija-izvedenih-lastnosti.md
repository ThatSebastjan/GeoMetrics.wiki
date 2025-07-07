# Spletno programiranje


## 1. Prikaz parcel na zemljevidu

**Namen implementacije:**<br>
Omogočiti uporabniku enostaven, jasen in performančno učinkovit pregled parcel na zemljevidu.


**Način implementacije:**<br>
Zemljevid je implementiran s pomočjo odprtokodne knjižnice [MapBox GL JS](https://docs.mapbox.com/mapbox-gl-js/overview/).

Prikaz mej parcel in njihovih identifikatorjev (številka parcele) je izveden s pomočjo MapBox plasti (Layers), katerim se podatki prirejajo dinamično ob premiku po zemljevidu.

Pridobivanje podatkov o parcelah se izvede ob pomiku ali spremembi povečave zemljevida. Podatki se zahtevajo samo za območje, ki prej ni bilo vidno, da zmanjšamo količino prenesenih podatkov.

Podatki so pridobljeni z GET zahtevkom na API pot `/map/query` z dvema parametroma - prejšnjim in trenutnim vidnim območjem. Strežnik izračuna novo vidno območje, pridobi in filtrira parcele ter vrne odgovor v obliki polja parcel (JSON).
Odjemalec nato procesira podatke o novih parcelah in jih doda v prikaz na zemljevidu.


**Način uporabe:**<br>
Uporabnik izbere kateri koli pogled v aplikaciji, kjer je prikazan zemljevid (Assess, Smart Select, Side By Side, Risk Lens) in ob zadostni ravni povečave (>13.5) se bodo na zemljevidu prikazale parcele z identifikacijskimi številkami v sredini.

<br>



## 2. Izračun tveganja za parcelo

**Namen implementacije:**<br>
Uporabniku omogočiti enostaven način za izračun tveganja posameznih naravnih dejavnikov (poplav, plazov in potresov) za določeno parcelo.

Poenotiti in poenostaviti ravni tveganja posameznih naravnih dejavnikov ter jih uporabniku prikazati na jasen način z dodatno razlago.


**Način implementacije:**<br>
V razdelku aplikacije za oceno tveganja (Assess) se ob kliku na posamezno parcelo pošlje POST zahtevek na API pot `/map/assess` s parametrom `bounds` v telesu zahtevka (ta podaja meje izbrane parcele).

Strežnik na podagi podatkov o poplavnih in plazovitih območjih ter zgodovini bližnjih potresov izračuna tveganje za posamezen dejavnik (v razponu od 0 do 100).
Na zahtevek odgovori z izračunanimi tveganji in opisom, ki je prikazan kot dodatna razlaga. Slednji je pridobljen iz predefiniranega seznama opisov za posamezen naravni dejavnik, s korakom 5%.


**Način uporabe:**<br>
Uporabnik izbere v aplikaciji pogled "Assess". Na zemljevidu poišče želeno parcelo in klikne nanjo.<br>
V razdelku aplikacije s števci, ki se nahaja na dnu zemljevida, se bodo po izračunu prikazale ocene tveganj naravnih dejavnikov za izbrano parcelo.<br>
Ob kliku na gumb s puščico navzgor, ki se nahaja na vrhu tega razdelka, se bo meni razširil in prikazali se bodo opisi za vsako izmed tveganj. Če je uporabnik prijavljen bo imel na voljo možnost shraniti poročilo ocene za kasnejši podrobnejši pregled.

<br>



## 3. Iskanje glede na naslov ali številko parcele

**Namen implementacije:**<br>
Omogočiti uporabniku fleksibilen način iskanja - glede na naslov, regijo ali številko parcele.


**Način implementacije:**<br>
Ob vnosu v polje za iskanje in pritisku tipke enter, se izvede funkcija, ki preveri tip vnešenih podatkov.<br>

Ob vnosu identifikatorja parcele (ta je lahko v obliki `<št. katastrske občine>`-`<št. parcele>` ali samo `<št. parcele>`) se na strežnik pošlje GET zahtevek na pot `/map/find` z obveznim parametrom št. parcele in opcijskim parametrom št. katastrske občine.<br>
Strežnik iz podatkovne baze pridobi vse parcele ki ustrezajo podani številki parcele in jih ob navedeni številki katastrske občine še filtrira glede na to.<br>
Strežnik nato vrne seznam parcel, ki se ujemajo z navedenimi podatki, in še doda okvirne meje vsake izmed parcel (bounding box), ki bodo odjemalcu služile za navigacijo na zemljevidu.<br>

Ob vnosu naslova, se s pomočjo [MapBox foward Geocoding API-ja](https://docs.mapbox.com/api/search/geocoding) izvede iskanje 5 najbližjih ujemajočih naslovov v Sloveniji (to so lahko regije, mesta, ulice ali točni naslovi).


**Način uporabe:**<br>
Uporabnik izbere pogled "Assess" in v iskalno vrstico, ki se nahaja na vrhu zemljevida, vnese iskalni niz (številko parcele, naslov) in pritisne tipko enter.<br>
Iz prikazanega seznama rezultatov s klikom izbere enega izmed njih, kar sproži premik pogleda na zemljevidu.

<br>


## 4. Izbira in filtriranje parcel na poljubnem območju

**Namen implementacije:**<br>
Omogočiti uporabniku iskanje parcel, ki ustrezajo željenim merilom, na poljubnem območju.<br>
Iskanje najboljših parcel na določenem območju.


**Način implementacije:**<br>
Zemljevid je prekrit s prozornim `<canvas>` elementom, ki se razteza čez celoten zaslon. Uporabljen je za izris grafike, ki je knjižnica MapBox ne omogoča ali pa bi bila implementacije z uporabo te knjižnice prezahtevna.<br>
Na tem canvas elementu, se prikazuje trenutno izbrano območje, obrobe parcel in zatemnjeno ozadje ob fokusiranju izbrane parcele (clipping mask).
<br>

Ob izbiri območja se na strežnik pošlje POST zahtevek na pot `/map/smartSelect` s podatki o izbranem območju in filtru v telesu (bounds in filter lastnosti v telesu zahtevka).<br>
Strežnik iz podatkovne baze pridobi vse parcele na izbranem območju (samo tiste, ki so v celoti zajete. Delna prekrivanja niso upoštevana) in za vsako izmed njih izvede funkcijo za oceno tveganja.<br>
Rezultati so filtrirani in razvrščeni glede na izbrano metodo filtriranja, ter posredovani odjemalcu.<br>

Na odjemalčevi strani se pogled na zemljevidu prilagodi tako, da zajame vse parcele v odgovoru strežnika, ter vsako izriše z barvno obrobo.


**Način uporabe:**<br>
Uporabnik v stranskem meniju aplikacije izbere zavihek "Smart Select" -> "Select Area".<br>
Na zemljevidu lahko z levim klikom dodaja točke, ki omejujejo izbrano območje ali pa jih z desnim klikom v bližini točke odstrani. V primeru desnega klika brez bližnjih točk (>10px) bo ponujena možnost resetiranja celotnega območja izbire.<br>
Uporabnik izbiro zaključi z desnim klikom na začetno točko izbire.<br>
Po končani izbiri je uporabniku ponujena možnost izbire filtra. Tukaj lahko izbira med prikazom deleža najboljših parcel (1%-50%) ter poljubnim filtriranjem glede na posamezeno naravno nevarnost (max. % možnosti poplav, plazov in potresov).<br>
Ob kliku gumba "Apply" se izvede filtriranje - to lahko za večja območja traja nekaj časa, zaradi velikega števila parcel.
<br>

Po filtriranju so ustrezne parcele na zemljevdiu prikazane z barvno obrobo. S klikim na katero izmed njih se uporabniku prikaže ocena naravnih tveganj v spodnjem razdelku s števci.
<br>

Z desnim klikom na zemljevidu odpremo kontekstni meni, v katerem je ponujena možnost izvedbe ponovnega filtriranja nad istim območjem s spremenjenimi parametri (Change filters), kot tudi možnost resetiranja za ponovno izbiro območja (Reset selection).

<br>



## 5. Primerjava dveh parcel

**Namen implementacije:**<br>
Uporabniku omogočiti enostavno primerjavo naravnih tveganj dveh poljubno izbranih parcel v enem pogledu aplikacije.

**Način implementacije:**<br>
Parcele za primerjavo lahko izberemo ali odstranimo preko kontekstnega menija. Ob izbiri parcele se ta prikaže na zemljevidu s obarvano oborbo, za katero je uporabljen `<canvas>` element omenjen pri [prejšnji lastnosti](#4-izbira-in-filtriranje-parcel-na-poljubnem-območju).<br>
Ob izbiri dveh parcel se za vsako pošlje na strežnik POST zahtevek na API pot `/map/assess` kot je to opisano pri [implementaciji druge lastnosti](#2-izračun-tveganja-za-parcelo).


**Način uporabe:**<br>
Uporabnik v navigacijskem meniju izbere zavhiek "Side By Side".<br>
Na zemljevidu poišče parcelo, ki jo želi izbrati za primerjavo in z desnim klikom nanjo odpre kontekstni meni. V kontekstnem meniju izbere možnost "Add to comparison".<br>
Če želi za primerjavo, kot prvo, izbrati katero drugo parcelo, lahko trenutno odstrani iz izbire z desnim klikom na parcelo in izbiro možnosti "Remove from comparison" v kontekstnem meniju.<br>
Po izbiri prve parcele za primerjavo, uporabnik na zemljevidu poišče drugo parcelo in jo primerja s prvo izbrano z desnim klikom in izbiro možnosti "Compare with selected" v kontekstnem meniju.<br>
Izvede se izračun tveganj za obe parceli, ki se prikaže v spodnjem razdelku s števci. Na levi strani so prikazani rezultati izračuna za prvo izbrano parcelo, na desni pa za drugo.<br>
Ob podrobnem ogledu ocene za posamezno parcelo (klik na puščico na vrhu razdelka s števci) se parcela prikaže na nasprotni strani zemljevida, ki ni pokrita z razdelkom z oceno, da je uporabniku jasno na katero parcelo se nanašajo prikazani rezultati.
<br>

Po pregledu rezultatov je uporabniku omogočeno shranjevanje podrobnejšega poročila za posamezno parcelo (samo v primeru da je prijavljen), kot tudi ponovna primerjava drugih parcel.

<br>



## 6. Prikaz območij naravnih nevarnosti na zemljevidu

**Namen implementacije:**<br>
Uporabniku omogočiti pregled podatkov posameznih naravnih nevarnosti za celotno območje Slovenije.<br>
Uporabno za hitro površinsko oceno tveganja naravnih nevarnosti na večjem območju interesa.


**Način implementacije:**<br>
Podatki so prikazani kot toplotni zemljevid (heatmap), ki je implementiran kot MapBox plast (layer) na podlagi točkovnih podatkov, ki zajemajo celotno območje Slovenije. Barva je določena na podlagi seštevka uteži/nevarnosti točk v okolici.
Vir podatkov za poplave in plazove je statičen, saj je količina točk zelo velika (podatki se nahajajo v `/public` direktoriju zalednega dela aplikacije).
Podatki za potrese so dinamično pridobljeni iz baze z GET zahtevkom na API pot `/map/earthquakes`, kajti novi potresi se pojavljajo na (skoraj) dnevni ravni.
Na zemljevidu so ob zadostni povečavi prikazane točke potresov, ki so implementirane kot lastna MapBox plast. Informacije o bližnjih potresih so prikazane z uporabo MapBox Pop-up elementa in preproste HTML tabele.


**Način uporabe:**<br>
Uporabnik v stranskem meniju izbere zavihek "Risk Lens".<br>
Privezto se na zemljevidu prikažejo podatki o poplavni nevarnosti. Tip prikazanih podatkov je mogoče spremeniti z izbiro v meniju na desni strani zaslona, kjer so prikazane ikone za posamazen tip nevarnosti (te si od zgoraj navzdol sledijo v naslednjem vrstnem redu: poplavna območja, plazovita območja in potresi).<br>
Ob zadostni povečavi na zemljevidu, bo plast s toplotnim zemljevidom počasi spremenila prosojnost in postala nevidna, da ne zakrije prikazanih parcel.
<br>

Ob izbiri prikaza potresne nevarnosti se bodo ob zadnostni povečavi prikazale točke, katerim lahko uporabnik približa kazalec in sproži prikaz tabele s seznamom potresov v bližini te točke. Potresi so časovno razvrščeni in za vsakega sta prikazana magnituda in datum pojavitve.

<br>





## 7. Shranjevanje parcel

**Namen implementacije:**<br>
Uporabniku omogočiti shranjevanje parcel za poznejši pregled in primerjavo.


**Način implementacije:**<br>
V vseh pogledih z zemljevidom (z izjemo zavihka "Risk Lens") je v kontkestnem meniju, ki ga uporabnik odpre z desnim klikom na parcelo, prisotna možnost "Save lot".<br>
Ob izbiri je uporabniku ponujena možnost vnosa imena pod katerim bo parcela shranjena, kot tudi avtomatično pridobljen naslov parcele, ki ga lahko uporabnik popravi (za pridobitev naslova je uporabljen [MapBox reverse Geocoding API](https://docs.mapbox.com/api/search/geocoding/)). Vnosno polje je lastna implementacija s podobno funkcionalnostjo vgrajeni funkciji `alert`, le da je asinhrona in bolj prilagodljiva.<br>
Ob kliku na gumb "Save", se izvede POST zahtevek na API pot `/users/saveLot` z vnešenimi podatki in identifikatorjem parcele v telesu.<br>
Shranjene parcele so prikazane v zavihku "Locations", kjer so pridobljene z GET zahtevkom na API pot `/users/getSavedLots`.<br>
Ob brisanju shranjene parcele se izvede DELETE zahtevek na pot `/users/savedLots`.


**Način uporabe:**<br>
Uporabnik lahko v večini pogledov (razen v zavihku "Risk Lens"), z desnim klikom na parcelo, odpre kontekstni meni v katerem je ponujena možnost "Save lot".<br>
Ob izbiri te možnosti je uporabniku prikazan meni z vnosnim poljem za ime shranjene parcele in avtomatično izpolnjenim poljem z naslovom parcele, ki ga lahko uporabnik po želji popravi.<br>
Ob kliku na gumb "Save" se parcela shrani, s klikom gumba "Cancel" pa uporabnik prekliče postopek shranjevanja.<br>
<br>

Uporabnik lahko pregleda shranjene parcele v zavihku "Locations", kjer ima možnost ogleda parcele na zemljevidu (popeljan je v pogled "Assess"), izbiro te parcele za primerjavo in odstranitev shranjene parcele.

<br>



## 8. Shranjevanje poročil

**Namen implementacije:**<br>
Uporabniku omogočiti shranjevanje in deljenje poročil o oceni parcele ter zagotoviti podrobnejši vpogled v oceno.


**Način implementacije:**<br>
Za shranjevanje poročila je odgovorna API pot `/users/saveReport`. POST zahtevkek na to točko API-ja se izvede ob kliku gumba za shrambo poročila in vnosu ustreznih podatkov (ime poročila in naslov parcele).<br>
Na strani strežnika se pridobijo podatki o najbližjem vodnem telesu, najbližji gasilski postaji ter nadmorski višini parcele. Ti so uporabljeni za generacijo povzetka poročila s pomočjo umetne inteligence (uporabljen [GitHub Models API](https://docs.github.com/en/github-models)).<br>
Poročila so shranjena posebej za vsakega uporabnika, a z ustrezno povezavo lahko do njih dostopa kateri koli uporabnik, kar omogoča deljenje.
<br>

Seznam shranjenih poročil pridobi odjemalec z GET zahtevkom na API pot `/users/getReports`, podatke o posameznem poročilu pa z GET zahtevkom na pot `/users/getReportDetails/<id poročila>`.<br>
Ob brisanju poročila se pošlje DELETE zahtevek na API pot `/users/report/<id poročila>`.


**Način uporabe:**<br>
Uporabniku je na vseh pogledih s funkcionalnostjo izračuna tveganja za parcelo ponujena možnost shrambe poročila za podrobnejši vpogled. Do te možnosti uporabnik dostopa s pregledom podrobnosti ocene in klikom na gumb "Save Report", ki se nahaja na dnu razdelka z oceno.<br>
Ob kliku tega gumba bo uporabniku ponujena možnost za vnos imena poročila in dopolnitve naslova parcele.<br>
Po uspešni shrambi, bo prikazana možnost ogleda poročila.
<br>

Uporabnik lahko v zavihku "Results" površinsko pregleda shranjena poročila in s klikom na gumb "View Details" odpre posamezno poročilo za podrobnejši vpogled.<br>
V podrobnejšem vpogledu ima možnost deliti poročilo (avtomatično kopiranje URL-ja), izvoziti poročilo v obliki PDF dokumenta ali pa to izbrisati.<br>
Prikazani so tudi podrobnejši podatki, ki niso zajeti v osnovnem pogledu ocene parcele. To so: datum izvedbe ocene, površina parcele, nadmorska višina, oddaljenost od najbližjega vodnega telesa in oddaljenost najbližje gasilske postaje v primeru naravne katastrofe.<br>
Dodatno je prikazana splošna številska ocena varnosti parcele (od 1 do 10), kot tudi povzetek ocene in podrobnejši opis za vsako izmed naravnih nevarnosti.

<br>




# Prevajanje programskih jezikov


## 1. Leksikalni analizator - Scanner

**Namen implementacije:**<br>
Razčlemba vhodnega programa na osnovne leksikalne simbole (tokene), tj. števila, separatorje, identifikatorje, rezervirane besede, ...


**Način implementacije:**<br>
Leksikalni analizator je implementiran kot variacija determinističnega končnega avtomata, ki podpira preprosta pravila podobna regularnim izrazom.
Pravila so definirana kot zaporedje vzorcev, izmed katerih ima vsak določena pravila ujemanja (točno ujemanje, nič ali večkrat, enkrat ali več).
Analizator je implementiran kot razred, ki izpostavlja funkcijo nextToken za pridobitev naslednjega leksikalnega simbola ali EOF v primeru konca datoteke.


**Način uporabe:**<br>
Uporabnik ustvari instanco razreda `Scanner`, ki kot argument prejme vhodni tok znakov (vhodna datoteka). S klicanjem metode `nextToken` pridobi leksikalne simbole vhodnega programa.

<br>



## 2. Sintaktični analizator - Parser

**Namen implementacije:**<br>
Iz zaporedja osnovnih leksikalnih simbolov generirati abstraktno sintaktično drevo na osnovi definirane BNF notacije jezika. 


**Način implementacije:**<br>
Parser je implementiran kot razred, ki kot argument prejme instanco leksikalnega analizatorja.<br>
Izpostavlja eno javno metodo `parse`, ki vrne zgrajeno abstraktno sintaktično drevo ali `null` v primeru napake.<br>
Funckije v parserju so preslikava neterminalov jezika definiranih z BNF notacijo, kjer vsaka izmed njih vrača instanco razreda `Node`.<br>
`Node` je obstrakten razred in je osnoven gradnik/vozlišče abstraktnega sintaktičnega drevesa iz katerega so izpeljani vsi osnovni konstrukti jezika.
<br>
V primeru napake (pričakovan je bil drug leksikalni simbol, kot je bil prejet) javi analizator napako z informacijami v kateri vrstici in stolpcu je do napake prišlo ter kateri simbol je bil pričakovan.


**Način uporabe:**<br>
Uporabnik ustvari instanco razreda `Parser` in kot argument poda instanco razreda `Scanner`.<br>
S klicem metode `parse` pridobi zgrajeno abstraktno sintaktično drevo ali `null` v primeru napake.

<br>



## 3. Interpreter

**Namen implementacije:**<br>
Ovrednotiti abstraktno sintaktično drevo, ki ga dobimo kot rezultat sintaktične analize in vrniti rezultat izvedenega programa.<br>
Omogočiti izvoz rezultata izvedbe programa v tekstovni ali GeoJSON obliki za vizualizacijo.


**Način implementacije:**<br>
Interpreter je implementiran na podlagi vzorca obiskovalca (visitor pattern). Implementira vse metode vmesnika `Visitor` v razredu `Node`.<br>
Posamezna metoda ustreza interpretaciji enega izmed vozljišč abstraktnega sintaktičnega drevesa in vrača rezultat tipa `Object`.<br>
`Object` je osnoven podatkovni tip jezika in predstavlja ovoj okoli vseh podprtih podatkovnih tipov jezika.
Jezik je dinamično tipiziran, zato je bila potrebna uporaba lastnega osnovnega tipa, da se tako izognemu uporabi nadtipa Any in konstantnega preverjanja tipov
z operatorjem `is`. Posledično omogoča avtomatsko dodelitev tipa brez eksplicitne specifikacije, kot tudi preverjanje veljavnosti tipa podane vrednosti.
<br>

Podprte so tudi vgrajene nativne funkcije, ki jih lahko poljubno dodajamo. Te kot argument prejmejo seznam vrednosti tipa `Object` in vrnejo v `Object` zapakirano vrednost. Podprte so tudi getter lastnosti, ki interno sprožijo klic vgrajene funckije.
<br>

Kot rezultat interpretacije, vrne metoda `interpret` vrednost tipa `Block`, ki vsebuje druge blokovne konstrukte jezika in omogoča rekurziven izvoz v tekstovno ali GeoJSON obliko preko metod `toString`, `toFeatureCollection` in `toGeoJSON`.


**Način uporabe:**<br>
Uporabnik ustvari instanco razreda `Interpreter` in pokliče metodo `interpret` z abstraktnim sintaktičnim drevesom, ki je rezultat `Parser-ja` kot argument.
Nad rezultatom pokliče metodo `toFeatureCollection().json()` ali `toString` in rezultat shrani v datoteko za kasnejšo vizualizacijo.

Jezik podpira definicije objektov (katastrov, parcel in območij naravnih nevarnosti), osnovne aritmetične operacije, definicijo lastnosti objektov, lambda izraze, uvažanje ene ali več GeoJSON lastnosti iz datoteke, vejitve (foreach zanke, if/else stavke), gnezdenje, prekiravnaje lokalnih spremenljivk, vgrajene funkcije in druge konstrukte. Za primere programov poglejte datoteke v direktoriju `DSL/Interpreter/src/main/resources`.
<br>
# Principi programskih jezikov

## 1. Posodabljanje podatkovne baze

**Namen implementacije:**<br>
Adminu omogoča posodabljanje podatkovne baze z aktualnimi podatki.

**Način implementacije:**<br>
Posodabljanje je implementirano s pomočjo uporabe web scraper-ja, podatki se pa potem primerjajo s podatki v podatkovni bazi in se dodajo manjkajoči. Ker je scrape-anje potresov precej počasno, se podatki primerjajo sproti in se ustavijo, ko je datum najnovejšega potresa v podatkovni bazi bolj nedaven, kakor scrapan potres.

**Način uporabe:**<br>
Uporabnik ima na voljo gumb, s katerim dobi podatke iz scraper-ja in ti podatki se primerjajo s podatki v podatkovni bazi. Če so novi podatki najdeni, se mu izpišejo in dobi možnost posodobiti podatkovno bazo. Če novih podatkov ni, se mu to izpiše.
<br>

## 2. Ustvarjanje namišljenih podatkov

**Namen implementacije:**<br>
Ustvarjanje namišljenih podatkov nam omogoča testiranje delovanja aplikacije, saj nam omogoča dodajanje vseh naravnih katastrofin gasilskih postaj. S temi lahko preverimo pravilno posodabljanje zemljevida na spletni aplikaciji, pravilen izpis podatkov in testiranje robnih primerov.

**Način implementacije:**<br>
Implementirali smo universal generator tab, kjer lahko izbereš kateri element v podatkovni bazi želiš ustvariti.

Za vsak element lahko vpišeš longitude in latitude ter posamezne komponente elementov (na primer magnitude in depth pri earthquake). Earthquake in firestation podpirata le point, flood in landslide pa podpirata polygon.

**Način uporabe:**<br>
Uporabnik najprej izbere kateri element želi ustvariti, kateremu potem dodeli zaželene podatke. Ko uporabnik vse potrebne podatke za element vpiše, potem klikne gumb, ki element vstavi v podatkovno bazo.


## 3. Prikaz delovanja scraper-ja

**Namen implementacije:**<br>
Če uporabnika aplikacije zanima kako se scrapajo podatki, lahko delovanje vidi na tem zavihku.

**Način implementacije:**<br>
Razred Scraper uporablja knjižnico skrape.it za spletno pridobivanje podatkov o gasilskih postajah in potresih iz javno dostopnih virov. Metoda scrapeFireStations prenese XML podatke, jih obdela in pretvori v seznam objektov ScrapedFireStation. Metoda scrapeEarthQuakes pridobi zadnje potrese s spletne strani, preveri, ali so novejši od časovnega žiga v bazi, in asinhrono obdela podrobnosti (globino in koordinate) po serijah za boljšo učinkovitost. Rezultat so strukturirani podatki v obliki ScrapedEarthQuake, ki so pripravljeni za nadaljnjo uporabo v aplikaciji.

**Način uporabe:**<br>
Na scraper zavihku imaš button, s katerim zaženeš scraper. Potek scraper-ja in končni podatki se ti na koncu izpišejo v oknu na tem zavihku.

## 4. Vpogled v podatkovno bazo

**Namen implementacije:**<br>
Ta zavihek prikazuje vse elemente podatkovne baze v obratnem vrstnem redu. Omogoča nam lažji vpogled v nazadnje dodane podatke in urejanje teh podatkov.

**Način implementacije:**<br>
DatabaseViewerTab je implementiran kot Composable funkcija v Jetpack Compose in omogoča modularno upravljanje različnih tipov podatkov iz baze. Znotraj funkcije se uporablja stanje (remember in mutableStateOf) za sledenje trenutno izbranega zavihka, strani paginacije in shranjevanje pridobljenih podatkov za posamezne entitete. Struktura uporabniškega vmesnika temelji na Column, kjer zgoraj definiran TabRow omogoča preklapljanje med tipi podatkov (npr. potresi, poplave, plazovi). Za prikaz podatkov se uporablja LazyColumn, ki omogoča učinkovit seznam z možnostjo urejanja posameznih zapisov. Ko uporabnik klikne “Edit”, se prikaz preklopi v urejevalni način z vnosnimi polji (OutlinedTextField), kjer lahko posodobi atribute zapisa. Shrani operacije potekajo z asinhrono uporabo CoroutineScope, kar zagotavlja nemoteno uporabniško izkušnjo. Celotna funkcija je zasnovana tako, da ločuje prikazne in urejevalne komponente ter omogoča enostavno prilagoditev za dodatne entitete.

**Način uporabe:**<br>
Ko odpreš zavihek, se ti bodo prikazali vsi podatki izbranega elementa. Z uporabo gumbov se potem lahko premikaš po straneh podatkovne baze. S klikom na edit lahko vsak posamezen element tudi urejaš. S klikom na save se potem spremembe shranijo in podatkovna baza se posodobi.

## 5. Spletna storitev

**Namen implementacije:**<br>
Za centraliziran dostop do podatkov. Vse se dogaja prek back-end serverja, kar vodi do lažje preglednosti in organiziranosti.

**Način implementacije:**<br>
Spletna storitev je implementirana s pomočjo API client razreda in knjižnice okhttp3. Funkcije, ki so implementirane v API client pošljejo na naš back-end request za neke informacije, server pa temu pošlje odgovor. Funkcije uporabljajo template, tako da nam vsaka funkcija omogoča uporabo vseh razredov, tako da je koda bolje organizirana in berljiva.

**Način uporabe:**<br>
Count, get, insert in update funkcije se uporabljajo kjer koli se zahtevajo podatki iz podatkovne baze. Ko je potrebna interakcija s podatkovno bazo, se pokliče primerna funkcija za request na back-end, kjer se potem izvede logika za pridobivanje podatkov iz podatkovne baze. Ti podatki se potem prikažejo na dodeljenih mestih v programu.

# Sistemska Administracija

## 1. Oracle Cloud strežnik

**Namen implementacije:**<br>
Omogočiti zmogljiv, zanesljiv in vedno razpoložljiv strežnik za gostovanje spletne aplikacije preko brezplačnega paketa storitve Oracle Cloud. Strežnik mora biti dovolj zmogljiv da bo lahko gostil podatkovno bazo in zaledni del naše aplikacije in pri tem ohranjal performančnost ter nizke odzivne čase za zahteve s strani odjemalcev.

**Način implementacije:**<br>
Preko spletne strani storitve Oracle Cloud administrator ustvaril brezplačen račun in ustvaril Linux virtualno napravo (VM), ki jo pokriva brezplačen paket storitev Oracle Cloud platforme. V času ustvarjanja VM administrator preme SSH zasebni ključ, ki ga je uporabi za upravljanje z VM.

**Način uporabe:**
Kot administrator se lahko z uporabo SSH zasebnega ključa prijavim na strežnik in ga upravljam. Preko terminalnega okna lahko nameščam, prenašam in zaganjam vse potrebno za delovanje naše storitve – zaledni, čelni del in podatkovno bazo v Docker kontejnerjih.

## 2. Zagotavljanje varnosti strežnika

**Namen implementacije:**<br>
Preprečiti nepooblaščen dostop do VM ter zagotoviti integriteto shranjenih uporabniških podatkov.

**Način implementacije:**<br>
Za nadzor omrežnega prometa se uporabi `iptables`, s katerim se nastavi pravila požarnega zidu za dohodni in odhodni promet. S tem preprečimo nepooblaščen dostop do VM in zmanjšamo možnost izgube podatkov ali izpada storitve zaradi napada.

Dostop do podatkovne baze MongoDB dodatno zaščitimo z geslom. Geslo je shranjeno v `.env` datoteki, ki ni vključena v Git repozitorij (zaradi ustrezne konfiguracije `.gitignore `datoteke), s čimer preprečimo razkritje občutljivih podatkov.

**Način uporabe:**<br>
Kot administrator zagotovim da se zagonu strežnika najprej naloži konfiguracija iptables, ki določa varnostna pravila za omrežni promet ter da aplikacija ob zagonu prebere občutljive podatke iz .env datoteke, vključno z geslom za povezavo z MongoDB.

## 3. Docker in nameščanje storitve na strežnik

**Namen implementacije:**<br>
Poenastavitev nameščanja in vzpostavitve storitve v izoliranem okolju. To nam omogoči hitro in zanesljivo nameščanje in posodabljanje storitve tekom razvoja.

**Način implementacije:**<br>
Na navidezni strežnik (VM) sta nameščena Docker in Docker Compose, preko katerih se celotna aplikacija zažene v ločenih kontejnerjih za frontend in backend del. S tem se zagotovi večja prenosljivost, izolacija in dosledno delovanje ne glede na osnovni sistem.
CI/CD proces je avtomatiziran z uporabo GitHub Actions. Ob vsakem potisku na vejo release, če je bila spremenjena katera koli datoteka v mapi WebApp/frontend ali WebApp/backend, se sproži potek dela (workflow), ki:
-	preveri spremembe v frontend/backend delu,
-	po potrebi zgradi novo različico kontejnerja za ustrezni del aplikacije,
-	ter sliko naloži na Docker Hub (glede na platformo linux/arm64).

Vse občutljive informacije, kot so dostopni podatki do Docker Huba in API ključi, so varno shranjeni v GitHub Secrets.

**Način uporabe:**<br>
Kot administrator poskrbim, da se ko razvijalec potisne kode na vejo release samodejno sproži CI/CD proces preko GitHub Actions.
Ta delovni tok preveri, ali je prišlo do sprememb v mapi frontend ali backend. Če jih zazna, zgradi ustrezno Docker sliko.
Slika se po uspešni gradnji naloži na Docker Hub, v repozitorij uporabnika, definiranega v GitHub Secrets
Po zaključku procesa se sproži webhook obvestilo (npr. za potrebe spremljanja ali dodatne avtomatizacije), ki na ciljnem strežniku sproži prenos in vzpostavitev storitve z uporabo ukaza docker pull in ustrezne docker-compose.yml konfiguracije.

## 4. Avtomatsko testiranje kode
**Namen implementacije:**<br>
Z avtomatskimi testi zagotovimo, da ključne funkcionalnosti aplikacije delujejo pravilno, še preden se koda prenese v produkcijsko okolje. To zmanjšuje tveganje za napake, povečuje zanesljivost aplikacije in omogoča varno nadgrajevanje obstoječe kode.

**Način implementacije:**<br>
Testiranje je izvedeno z uporabo testnega ogrodja Jest v kombinaciji z Mockingoose, ki omogoča simulacijo delovanja MongoDB modelov brez povezave na dejansko podatkovno bazo. Testi pokrivajo tako uporabniške funkcionalnosti kot tudi funkcionalnosti zemljevida (map), vključno z obdelavo podatkov in analizo tveganj.

Testirane so naslednje funkcionalnosti:
- Uporabniški sistem (userRoutes.test.js):
- Registracija novega uporabnika (uspešna in neuspešna).
- Prijava z veljavnimi in neveljavnimi podatki.
- Pridobivanje uporabniškega profila.
- Posodabljanje profila z validacijo gesel in preverjanjem podvojenih podatkov.
- Avtentikacija z JWT (uspešna in neuspešna).
- Zemljevidni sistem (mapRoutes.test.js):
- Iskanje zemljišč glede na prostorsko poizvedbo (mapQuery).
- Iskanje posameznega zemljišča (mapFind).
- Pridobivanje podatkov o potresih (queryEarthquakes).
- Ocena tveganja za podano območje (assessArea).
- Pametna izbira zemljišč na podlagi filtrov in izračunanih tveganj (smartSelect), vključno z obravnavo napačnih vhodnih podatkov.

**Način uporabe:**<br>
Kot administrator poskrbim, da se ob vsakem potisku kode v podmapo WebApp/backend ali ob vsakem pull requestu samodejno sproži CI proces preko GitHub Actions.
Ta delovni tok se izvede na okolju z operacijskim sistemom Ubuntu in trenutno testira kodo z uporabo Node.js različice 22.x.
Ob zagonu se:
- koda klonira iz repozitorija,
- namestijo vse odvisnosti preko npm i in izvedejo vsi avtomatski testi z ukazom npm test.

V primeru neuspešnih testov CI proces označi spremembo kot neuspešno, s čimer preprečimo združevanje ali nalaganje neveljavne kode.
S tem zagotovimo, da so vse spremembe v backend delu aplikacije predhodno preverjene in delujoče.



