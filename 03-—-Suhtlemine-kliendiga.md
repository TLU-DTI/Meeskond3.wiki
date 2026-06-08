# Suhtlus kliendiga
Suhtlus kliendiga algas varasemalt kirja teel ning 27. veebruaril kohtusime ülikoolis, kus klient tutvustas SciFilteri demot ja selgitas, milline lahendus võiks tulevikus välja näha. Demo aitas paremini mõista lahenduse eesmärke ja kasutusvõimalusi ning muutis meie esialgse ettekujutuse projektist konkreetsemaks.
Kohtumise käigus selgus, et oluline on keskenduda kasutajate tegelikele vajadustele ning erinevate osapoolte kaasamisele. Projekti üheks eesmärgiks on kaasata doktorante ja kõrgkoolide teadlasi, R&D ettevõtete praktikuid, ülikoolide raamatukoguhoidjaid ning õppe- ja akadeemilise töö spetsialiste. See aitas meil paremini mõista projekti ulatust ja prioriteete.
Kohtumine sujus hästi ning suhtlus oli avatud ja konstruktiivne. Järgmisel kohtumisel näitame kliendile, mida oleme seni teinud ja kuhu plaanime projektiga edasi jõuda.


# SciFilter Phase 2 - Arendussuunad, eesmärgid ja soovitused

**SciFilteri ülevaade**
SciFilter on teaduspublikatsioonide allikate sõelumise ja kvaliteedi hindamise tööriist, mis võimaldab klassifitseerida publikatsioonide avaldamiskohti erinevate teadusregistrite alusel. Süsteem kasutab struktureeritud metaandmeid (nt pealkiri, autorid, avaldamisaasta, väljaande nimi ja ISSN) ning rakendab läbipaistvat registripõhist sõelumisloogikat publikatsioonide kvaliteedi määramiseks.

**Praegune süsteem võimaldab:**
* publikatsioonide metaandmete sisestamist;
* failide üleslaadimist;
* registripõhist klassifitseerimist;
* sõelumist ja kvaliteedi hindamist;
* tulemuste eksportimist.

SciFilteri põhiväärtuseks on läbipaistvus, korratavus ja kontrollitavus. Süsteemi otsused põhinevad etteantud registritel ja reeglitel, mitte läbipaistmatul automaatsel otsustusloogikal.

# Phase 2 eesmärk
Phase 2 eesmärk on laiendada olemasolevat SciFilter süsteemi kasutajakesksete töövoogude, uute funktsioonide ja kasutajakogemuse täiustamise kaudu.
Fookus ei ole olemasoleva sõelumismootori või klassifitseerimisalgoritmi ümberkujundamisel, vaid süsteemi kasutatavuse parandamisel ning uute võimalike töövoogude prototüüpimisel.

**Peamised eesmärgid:**
* vähendada käsitsi tehtavat tööd;
* parandada kasutajakogemust;
* luua terviklikumaid töövooge;
* toetada erinevaid kasutajagruppe;
* võimaldada süsteemi kasutamist organisatsioonilisel tasandil;
* valideerida lahendusi kasutajate ja sidusrühmadega.

# Tuvastatud arendusvajadused
Analüüsi käigus tuvastati mitmed valdkonnad, kus olemasolevat süsteemi oleks võimalik edasi arendada.

Praegused piirangud:
* metaandmete käsitsi sisestamine on ajamahukas;
* puudub automaatne metaandmete kogumine;
* puuduvad väliste andmeallikate integratsioonid;
* puudub rollipõhine kasutajamudel;
* puuduvad institutsionaalsed töövood;
* puuduvad statistilised ülevaated ja analüütika;
* tööprotsess koosneb mitmest eraldiseisvast etapist.

Need valdkonnad moodustavad SciFilteri järgmise arenguetapi põhisuunad.

# Võimalikud süsteemilaiendused
Automaatne metaandmete tuvastamine → Üheks olulisemaks arendussuunaks on automaatne metaandmete tuvastamine dokumentidest.

Kasutaja võiks üles laadida:
* CV;
* PDF-dokumendi;
* Wordi faili;
* publikatsioonide nimekirja;
* aruande.

Süsteem tuvastaks automaatselt:
* autorid;
* publikatsiooni pealkirja;
* väljaande nime;
* avaldamisaasta;
* ISSN või ISBN tunnused.

Pärast automaatset töötlemist kuvatakse kasutajale eelvaade, kus tuvastatud andmeid saab kontrollida, parandada ja kinnitada enne sõelumisprotsessi käivitamist.

# Töövoog:
Dokumendi üleslaadimine → Automaatne tuvastamine → Kasutaja kinnitamine → SciFilter sõelumine → Eksport
Metaandmete hankimine välistest allikatest
Praegu peab kasutaja omama metaandmeid enne süsteemi kasutamist.

Tulevikus võiks kasutaja:
1. sisestada otsingusõnad;
2. hankida metaandmed avalikest teadusandmete allikatest;
3. importida tulemused SciFilterisse;
4. käivitada sõelumisprotsessi;
5. eksportida tulemused.

Näited võimalikest allikatest:
* Crossref;
* OpenAlex;
* muud avalikud teadusregistrid.

Selline lahendus võimaldaks ühendada kirjanduse otsimise ja kvaliteedi hindamise üheks terviklikuks protsessiks.

# Rollipõhine kasutajamudel

Praeguses süsteemis puuduvad erinevad kasutajarollid.

Tulevikus võiks toetada:
* administraatorit;
* teadlast;
* vaatlejat;
* organisatsiooni esindajat.

Rollipõhine ligipääs võimaldaks paremini hallata kasutajaõigusi, projekte ja organisatsioonisiseseid töövooge.

# Institutsionaalne kasutus
SciFilteri potentsiaalne kasutajaskond ei piirdu üksikute teadlastega.

Süsteemi võiks laiendada:
* teadusgruppidele;
* instituutidele;
* ülikoolidele;
* teadusteenuste üksustele.

Võimalikud funktsioonid:
* institutsionaalne sisselogimine;
* organisatsioonipõhised projektid;
* ühised publikatsioonide kogud;
* koostöövõimalused uurimisrühmade vahel.

# Töövoogude ühendamine

Praegune protsess koosneb mitmest eraldiseisvast etapist.

Üheks oluliseks arendussuunaks on terviklik kasutajateekond:
Otsing → Metaandmete kogumine → Andmete valideerimine → SciFilter sõelumine → Analüüs → Eksport

Selline lähenemine vähendaks käsitööd ning muudaks süsteemi kasutamise loogilisemaks.

# Analüütika ja visualiseerimine

Praegune süsteem keskendub peamiselt sõelumistulemuste kuvamisele.

Tulevikus võiks lisada:
* registritasemete jaotused;
* publikatsioonide kvaliteedistatistika;
* trendianalüüsid;
* interaktiivsed juhtpaneelid;
* organisatsioonipõhised ülevaated.

Sellised funktsioonid toetaksid teadusjuhtimist ning võimaldaksid süsteemi kasutada ka analüütilise tööriistana.

# Sidusrühmapõhine kaasdisain

Phase 2 keskseks põhimõtteks on kaasdisain (co-design), mille käigus kaasatakse sidusrühmad aktiivselt lahenduste väljatöötamisse.

Kaasatud osapooled võivad olla:
* teadlased;
* doktorandid;
* magistrandid;
* teadusteenuste spetsialistid;
* raamatukogude töötajad;
* teadusandmete eksperdid.

Kaasdisaini protsess hõlmab:
1. intervjuusid;
2. vajaduste kaardistamist;
3. probleemide analüüsi;
4. kasutusstsenaariumite loomist;
5. prototüüpide arendamist;
6. kasutajatestimist;
7. iteratiivset täiustamist.

# Oodatavad tulemused

Phase 2 tulemusena võiksid valmida:

* kasutajakesksed prototüübid;
* töövoogude mudelid;
* rollipõhised lahenduskontseptsioonid;
* metaandmete kogumise töövoogude prototüübid;
* kasutatavuse hindamise tulemused;
* sidusrühmade valideeritud lahendusettepanekud;
* soovitused SciFilteri edasiseks arendamiseks.

**Eesmärk ei ole tootmisvalmis süsteem, vaid hästi põhjendatud ja valideeritud lahendused, mis toetavad SciFilteri tulevast arengut.**

**Soovitused, mis tulenevad projekti lähteülesandest ja Phase 2 fookusest**
* Säilitada olemasolev registripõhine sõelumisloogika.
* Keskenduda süsteemi laiendustele, mitte põhialgoritmi muutmisele.
* Uurida automaatse metaandmete töötlemise võimalusi.
* Kavandada metaandmete kogumise töövooge avalikest andmeallikatest.
* Luua rollipõhised kasutajamudelid.
* Uurida institutsionaalse kasutuse stsenaariume.
* Kaasata sidusrühmad lahenduste valideerimisse.
* Dokumenteerida kasutajate vajadused ja disainiotsused.
* Viia läbi kasutatavuse hindamine prototüüpide tasemel.
