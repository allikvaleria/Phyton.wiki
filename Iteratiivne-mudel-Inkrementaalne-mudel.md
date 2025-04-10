# Iteratiivne mudel

### Definitsioon oma sõnadega
Iteratiivne lähenemine tarkvaraarenduses seisneb selles, et süsteemi loomine toimub mitme iteratiivse tsükli kaudu. Iga tsükkel esindab süsteemi osa, mis areneb ja täiustub iga uue etapiga. Iga tsükli lõpus hinnatakse tulemusi ja tehakse saadud tagasiside põhjal muudatusi või täiendusi. Iga uus iteratiivne tsükkel tugineb eelmisele.

### Peamised omadused
*  **Pidev täiustamine:** Iga tsükkel toob kaasa uue toote versiooni, mis põhineb eelmise tsükli tulemuste ja tagasiside analüüsil.
*  **Tagasiside integreerimine:** Iga toote (või prototüübi) tsükli lõpus kogutakse tagasisidet ja tehakse muudatusi.
*  **Paindlikkus:** Iteratiivne mudel võimaldab kiireid muudatusi ja täiustusi, mis põhinevad uutel nõudmistel.
* **Funktsionaalsuse järkjärguline täiustamine:** Kõigepealt töötatakse välja minimaalne funktsionaalsus ja seda täiustatakse järk-järgult.
* **Riskide vähendamine:** toodet arendatakse ja hinnatakse pidevalt, vähendades lõpptoote halva kvaliteedi riski.

### Iteratsiooni näide
Näide: Veebipoe veebiplatvormi arendamine. Esimeses tsüklis luuakse ainult toodete vaatamise funktsionaalsus (minimaalne versioon). Teises tsüklis lisame võimaluse lisada tooteid ostukorvi. Igal järgneval tsüklil lisatakse uusi funktsioone, näiteks toetus makseviisidele, tellimuste haldamine jne. Pärast iga tsüklit testitakse ja viimistletakse toode.

### Lisa skeem või joonis
![](https://lh6.googleusercontent.com/tKHgp1jzF011EbWfODbsapt9-RinhR-BUMCJyhmhNW63UnX3V0FFhW2g6h7YnndgJgXPnKNEkuvft_Szd_SpiduTYvzKO32dvWGZphYkQUvsvDG3ivzdJBg2aGxf0XsuVCydDohGBvVolsWxBw)

### Eelised
* Paindlikkus ja kohandatavus: mudel võimaldab tagasiside põhjal teha muudatusi igas arenguetapis.
* Riskikontroll: Kuna toodet arendatakse ja hinnatakse pidevalt, saab võimalikke probleeme varakult avastada ja parandada.
* Kasutajate tagasiside: Iga arendustsükkel võimaldab saada kasutajatelt tagasisidet, mis aitab suunata arendustegevust nende tegelikele vajadustele.

### Puudused
* Aja- ja ressursikulud: Pärast iga tsüklit on vaja aega testimiseks ja tagasiside kogumiseks, mis võib suurendada projekti kestust.
* Ebaühtlane lõpptulemus: Kuna iga tsükkel keskendub väikestele muudatustele, võib lõpptoode koosneda erinevatest osadest, mis ei pruugi ideaalselt kokku sobida.

# Inkrementaalne mudel

### Definitsioon oma sõnadega
Tarkvaraarenduse inkrementaalne mudel seisneb selles, et süsteemi loomine toimub etappide kaupa, lisades funktsionaalseid komponente (inkremente). Iga inkrement lisab süsteemile funktsionaalsust ja iga inkrement loob toote uue versiooni koos täiendavate funktsioonidega. Põhjendus on, et iga samm on osa keerukamast ja terviklikumast süsteemist.

### Peamised etapid
* **Nõuded:** Esialgsed süsteemi nõuded määratakse ja määratakse ära, millised funktsionaalsused tuleks esimeses inkrementis arendada.
* **Disain:** Kujundatakse süsteemi arhitektuur ja iga inkrementi eraldi.
* **Arendus:** Arendatakse välja esimene inkrement, mis sisaldab kõiki vajalikke funktsioone, mis on valitud.
* **Testimine:** Iga inkrementi testitakse eraldi, et tagada see, et see täidab oma funktsionaalsed nõuded.
* **Täiendamine:** Pärast esialgsete inkrementide valmimist lisatakse järk-järgult uusi funktsioone või täiendusi.

### Inkrementide näide
Näide: Arendatakse sisuhaldussüsteemi (CMS). Esimene juurdekasv võib sisaldada ainult sisu loomise ja redigeerimise funktsioone. Teine samm lisab sisu korraldamise ja kategooriate loomise funktsioonid. Kolmas samm lisab kasutajahalduse ja õiguste haldamise funktsioonid.

### Lisa skeem või joonis
![](https://www.guru99.com/images/6-2015/052615_1049_WhatisIncre1.png)

### Eelised
* Varajane funktsioonide omandamine: iga samm on süsteemi töötav versioon, mida saab kasutada.
* Funktsioonide järkjärguline lisamine: Iga juurdekasvuga laiendatakse süsteemi uute funktsioonidega, mis võimaldab töötada üheaegselt mitme projektiosaga.
* Paindlikkus: Iga lisandunud versioon lisab uusi funktsioone, mis võimaldab süsteemi hõlpsasti kohandada uutele nõuetele.
* Tagasiside: Pärast iga sammu saab koguda kasutajate tagasisidet ja teha kohandusi.

### Puudused
* Integratsiooniprobleemid: Kuna iga sammu arendatakse eraldi, võib olla raske integreerida erinevaid samme lõpptootesse.
* Muutuvad nõuded: arendusprotsessi käigus võivad ilmneda uued nõuded, mis raskendab muudatuste kontrollimist projektis.

### Võrdlus: Iteratiivne vs Inkrementaalne mudel

| Omadus                  | Iteratiivne mudel                               | Inkrementaalne mudel                              |
|-----------------------------|-----------------------------------------------------|-----------------------------------------------------|
| Lähenemine               | Tsükliline (sammude kordamine)                      | Kasvav (järkjärguline lisamine)                      |
| Tagasiside sagedus       | Kõrge, iga tsükli järel                              | Madalam, iga inkremendi järel                         |
| Sobivus projekti tüübi järgi | Projektid, mis vajavad kiiret kohanemist ja pidevat täiustamist | Projektid, kus funktsionaalsus lisandub samm-sammult |
| Riskide juhtimine        | Madal risk, kuna iga tsükkel on sõltumatu            | Riskid võivad suureneda, kuna iga inkrement lisab uusi komponente |
| Funktsionaalsuse valmimise järjekord | Funktsionaalsus areneb iga tsükli jooksul     | Funktsionaalsus lisandub inkremente kaupa            |
