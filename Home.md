# GEOMETRICS - PROJEKTNE SPECIFIKACIJE

## Kaj je GeoMetrics?

**GeoMetrics** je orodje za oceno naravnih tveganj izbranih zemljišč, razvito v okviru študentskega projekta **_Blockchain in digitalni dvojčki._** Namen orodja je omogočiti enostavno oceno izpostavljenosti zemljišča poplavam, potresom in plazovom, obenem pa ponuja funkcionalnosti za iskanje optimalnih parcel glede na vnaprej določene kriterije ter primerjavo med posameznimi zemljišči.

## Katere so ciljne skupine uporabnikov?

* Posamezniki (npr. kupci ali lastniki zemljišč): pridobitev vpogleda v naravna tveganja (poplave, potresi, plazovi) na izbranih lokacijah za lažje sprejemanje odločitev ob nakupu ali uporabi zemljišča.
* Občine in upravne enote: analiza zemljišč z vidika prostorskega načrtovanja, upravljanja tveganj in iskanja primernih območij za razvoj.
* Investitorji in nepremičninski razvijalci: analiza potencialnih lokacij z vidika varnosti in dolgoročne vzdržnosti pred investicijo v gradnjo ali razvoj.

## Opis rešitve

Naša rešitev sestoji iz: **(TODO VSE TEHNOLOGIJE NASTEJ)**
* Zalednih sotritev 
* Čelnega dela
* Namizne aplikacije

## Kako rešitev naslavlja uporabnikove potrebe in zagteve?

* Uporabniki spletne aplikacije lahko na podlagi javno dostopnih podatkov, shranjenih v naši podatkovni bazi, izvedejo oceno tveganja. Rezultati se prikažejo v vizualni obliki števca (gauge view) skupaj s kratkim povzetkom.

* Posamezniki oziroma nepremičninski razvijalci lahko s pomočjo funkcij **Risk Lens** in **Smart Select** hitro najdejo območje, ki ustreza njihovim željam in potrebam.

* Omogoča uporabnikom, da dve parceli med seboj primerjajo s funkcijo **Side By Side**

## Katere so funkcionalne zahteve projekta?

### Ključne funkcionalnosti naše rešitve so:
* izračun ocene tveganja za zemljišče na podlagi podatkov iz podatkovne baze,
* iskanje optimalnih parcel na podlagi nastavljenih parametrov,
* prikaz ogroženih območij na zeljevidu s heatmap-om,
* prijava uporabnika in shranjevanje ter deljenje povzetkov ocen tveganja,
* namizna aplikacija za scraping in manipulacijo podatkovne baze
* možnost izvažanja podrobih povzetkov v obliki pdf dokumenta.

### Sistemske zahteve

* Podprti operacijski sistemi:
  * Linux
  * MacOS
  * Windows

* Zahtevana programska oprema:
  * Docker
  * Docker Compose

* Minimalne sistemske zahteve:
  * CPE: 2 ali več jederni
  * RAM: 4 GB ali več
  * Disk: 10 GB ali več

* Za vzpostavitev je potrebna internetna povezava, saj so vse komponente rešitve zgrajene, zapakirane in shranjene v Docker Hub.