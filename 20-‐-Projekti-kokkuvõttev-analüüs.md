# Projekti kokkuvõttev analüüs

Praktikaperioodi jooksul tegeles meie meeskond SciFilter süsteemi edasiarendamisega, lähtudes nii kliendi soovidest kui ka sidusrühmade intervjuudest kogutud tagasisidest. Projekti alguses töötasime läbi intervjuude transkriptid ja kogutud ettepanekud, et mõista kasutajate peamisi probleeme ning otsustada, millised funktsionaalsused on võimalik projekti piiratud aja jooksul realiseerida. Samuti analüüsisime kliendi ootusi ning koostasime prioriteetse nimekirja arendustöödest.

Intervjuude ja kliendi tagasiside põhjal selgus, et üheks suurimaks probleemiks oli publikatsioonide andmete käsitsi sisestamise ajamahukus. Selle lahendamiseks arendasime metadata otsingu funktsionaalsuse, mis võimaldab kasutajal sisestada publikatsiooni pealkirja ja saada automaatselt sobivaid soovitusi ning sisestades korrektse DOI on võimalik leida kohe õige publikatsioon. Valitud publikatsiooni korral täidetakse peamised väljad automaatselt, mis vähendab oluliselt käsitsi tehtavat tööd ja parandab kasutusmugavust.

Lisaks täiustasime olemasolevat failide üleslaadimise töövoogu. Kuna suuremate andmemahtude sisestamine käsitsi ei ole praktiline, töötasime välja Exceli põhja, mille abil saavad kasutajad oma andmeid ette valmistada ning süsteemi üles laadida. Selle eesmärk oli muuta bulk upload funktsionaalsuse kasutamine lihtsamaks ja vähendada võimalikke vormindusvigu.

Olulise arendusvaldkonnana keskendusime ka kasutajakogemuse parandamisele. Muutsime süsteemi juhised selgemaks, lisasime täiendavaid selgitusi publikatsioonide kvaliteedi hindamise kohta ning parandasime kasutajaliidese elemente, et süsteemi kasutamine oleks arusaadavam ka uutele kasutajatele. Samuti lisasime JUFO tasemete selgitused ja viited ametlikele allikatele, et kasutajad mõistaksid paremini, kuidas kvaliteeditasemed kujunevad ja mida need tähendavad.

Tehnilise arenduse poolelt realiseerisime kasutajate registreerimise ja sisselogimise funktsionaalsuse ning tugevdasime autentimise turvalisust. Samuti integreerisime süsteemi kliendi poolt antud referentsandmebaasiga, mille põhjal kuvatakse automaatselt publikatsioonide kvaliteeditasemed. Arenduse käigus ilmnes, et osa vajalikust metadata infost ei olnud referentsandmebaasis olemas, mistõttu kasutasime Crossrefi teenust puuduvate andmete täiendamiseks.

Kõiki esialgseid ideid ei olnud võimalik realiseerida. Näiteks jäi projektide püsiv salvestamine tulevikuarenduseks, kuna kasutatav majutuskeskkond seadis piiranguid andmebaasi kasutamisele. Samuti otsustasime mitte realiseerida AI-põhist publikatsioonide kokkuvõtete genereerimist, kuna selle kasutamine eeldaks täiendavaid kolmanda osapoole teenuseid ja kulusid. Need lahendused dokumenteeriti võimalike tulevikuarendustena.

Praktikaperioodi lõpus koondasime tehtud töö tulemused projekti dokumentatsiooni, kirjeldasime realiseeritud lahendusi ning edastasime kliendile prototüübi koos tagasiside küsimustikuga. Projekti käigus saime väärtusliku kogemuse nõuete analüüsimisest, kasutajate vajaduste kaardistamisest, meeskonnatööst ning tarkvaralahenduse arendamisest vastavalt kliendi ootustele ja projekti piirangutele.

## Peamised positiivselt mõjutanud tegurid

### 1. Kliendi aktiivne kaasatus

Kliendiga suhtlemise kogemus oli positiivne. Klient oli alati meie jaoks olemas kui tarvis, kuid pigem andis meile vabad käed ja soovis, et me kasutaks intervjueeritavate tagasisidet, et viia ellu arendamisel päris kasutajate soovitusi.
Klient osales projekti jooksul aktiivselt- see aitas vältida olukorda, kus arendus liiguks kliendi ootustest erinevas suunas. Samuti tuletas ta meile viimasel kohtumisel meelde, et tegemist on siiski projektiga, mille põhieesmärk on ikkagi see, et me õpiksime ja areneksime, mitte et looksime lõpp-produkti.

### 2. Stakeholder-intervjuud ja kasutajate tagasiside

Intervjuud andsid väärtuslikku infot kasutajate vajaduste ja probleemkohtade kohta. Tänu sellele oli võimalik teha teadlikumaid arendusotsuseid ning keskenduda funktsionaalsustele, mis pakuvad kasutajatele kõige rohkem väärtust. Samuti saime ka infot, mida algselt klient oleks soovinud ellu viia arenduses, kuid intervjueeritavad ei näinud sellel hetkel vajadust, näiteks rolli-põhine sisselogimine.

### 3. Reaalsete andmeallikate integreerimine

Projekti käigus õnnestus edukalt integreerida süsteem mitme välise andmeallikaga, sealhulgas kliendi referentsandmebaasi ja Crossrefi teenusega. See võimaldas automatiseerida publikatsioonide metadata kogumist ning kvaliteeditasemete määramist. Reaalsete andmeallikate kasutamine muutis prototüübi funktsionaalsemaks ja aitas luua lahenduse, mis vastab paremini tegelikele kasutusstsenaariumidele.

## Peamised negatiivselt mõjutanud tegurid

### 1. Töömahu alahindamine

Mõned ülesanded, eriti andmebaasi loomine, API-de arendamine ning dokumentatsiooni koostamine, võtsid oodatust rohkem aega.

### 2. Muutuvad ja täpsustuvad nõuded

Projekti jooksul täpsustusid mitmed nõuded ning mõned ideed muutusid pärast kliendiga arutelusid. Kuigi see on tarkvaraarenduses tavapärane, tähendas see mõningatel juhtudel lisatööd ja olemasolevate lahenduste kohandamist.

### 3. Piiratud aeg arenduseks

Arendusperiood oli suhteliselt lühike ning kõiki algselt mõeldud funktsionaalsusi ei olnud võimalik täielikult realiseerida. Seetõttu tuli teha valikuid, millised lahendused jõuavad prototüüpi ja millised jäävad tulevasteks arendusteks. 

Projekti käigus omandati väärtuslik kogemus nii kliendiga suhtlemisel, kasutajakesksel arendamisel kui ka meeskonnatöös. Valminud lahendus loob tugeva aluse SciFilteri edasiseks arendamiseks.
