# KuM analüüsitööde tööprotsess

**Versioon 4.1 · 08.12.2026 · staatus: eelnõu (valideerimisel)**

Selles hoidlas on Kultuuriministeeriumi (KuM) uuringute, analüüside, andmeteenuste ja ad hoc päringute TO-BE tööprotsess koos jooniste, dokumendivormide, andmemudeli ja AI-assistentide kirjeldusega. Projekt on osa KuM analüüsitööde korralduse uuendamisest ja sellel on kaks eesmärki (prioriteedi järjekorras):

1. lihtsustada tööprotsesse ning täpsustada rolle, sisendeid, väljundeid, dokumendivorme ja andmevoogu;
2. valmistada ette agentse andmeanalüüsi töövoo loomist.

Protsessi omanik on andmevaldkonna juht (ettepanek). Kehtiva uuringute töökorra (TK2) muutmise algatab andmevaldkonna juht pärast valideerimist ja pilooti.

## Protsess lühidalt

Iga analüüsitöö algab ühise algusega (Ü1) ja lõpeb ühise lõpuga (Ü2). Vahepeal tehakse töö ühel kolmest teostusviisist:

```
Ü1 Ühine algus ──┬── A1 Majasisene analüüs ──┬── Ü2 Ühine lõpp
                 ├── A2 Majasisene andmeteenus┤
                 └── B  Hange ────────────────┘

C  Ad hoc päring (eraldi lühike protsess)
```

- **Rajad.** Majasisene töö käib kiiret rada või täisrada. Kiire rada on töö, mis võtab kuni ~10 tööpäeva ja milles ei ole isikuandmeid. Hankele rada ei määrata, sest hankes kehtivad alati täisraja nõuded.
- **Hange.** Väikeost alla 50 000 € teeb KuM ise. Riigihange alates 50 000 € käib Riigi Tugiteenuste Keskuse (RTK) kaudu KuM hankekorra järgi.
- **Rollid.** Põhirollid on tellija (koos juhtrühmaga), projektijuht, analüütik ja väline partner. Tugirollid on jurist (andmekaitse), teabehaldur, RTK hankeüksus, kommunikatsioon ja andmevaldkonna juht.
- **Kvaliteedikontroll.** Kontrollväravaid on üheksa (KV1–KV9). Eraldi otsus kirjutatakse ainult otsustusväravates KV2, KV4, KV5 ja KV6.
- **AI põhimõte.** AI ei töötle andmeid. AI aitab kirjutada skripte ja dokumente, andmeid töödeldakse skriptiga, mida saab kontrollida ja korrata. AI-assistendid on Microsoft 365 Copiloti deklaratiivsed agendid.

## Kaustad ja failid

```
KuM_analuusitood_v4.1/
├── 1_BPMN_tooprotsessid/                  7 protsessijoonist (.bpmn + .png)
├── 2_andmevoodiagrammid/                  6 andmevoodiagrammi (.drawio + .png)
├── 3_aastatsukkel/                        aastatsükli kalender (.drawio + .png)
├── KuM_analuusitood_andmemudelid_ja_metaandmed_v4.1.xlsx
├── KuM_analuusitood_kvaliteedikontrolli_vaeravad_v4.1.docx
├── KuM_analuusitood_AI-assistentide_kirjeldused_v4.1.docx
├── KuM_analuusitood_tooprotsess_tervikjuhend_v4.1.docx
├── LICENSE
└── README.md
```

### 1_BPMN_tooprotsessid

BPMN 2.0 joonised, millel on rollide rajad, sisend- ja väljunddokumendid, andmehoidlad ning kontrollväravate ja AI-assistentide märgised. `.bpmn` on muudetav mudel ja `.png` on lugemiseks.

| Tähis | Joonis                                   | Sisu                                                                                   | Tegevusi |
| ----- | ---------------------------------------- | -------------------------------------------------------------------------------------- | -------- |
| 0     | `…_0_uldvaade_TO-BE_v4.1`                | Kogu töö teekond ühel joonisel                                                         | –        |
| Ü1    | `…_U1_uhine_algus_TO-BE_v4.1`            | Lähteülesanne, ülevaatus ja rada, tööplaan ja eelkontroll, kinnitus                    | 5        |
| A1    | `…_A1_majasisene_analuus_TO-BE_v4.1`     | Uuringuplaan, andmed, analüüs, vahetulemused, retsensioon, vastuvõtt                   | 9        |
| A2    | `…_A2_majasisene_andmeteenus_TO-BE_v4.1` | Teenuse kirjeldus, arendus, testimine, käitus ja kasutuse jälgimine                    | 11       |
| B     | `…_B_hange_TO-BE_v4.1`                   | Tehniline kirjeldus, väikeost või riigihange, leping, partneri töö, vastuvõtt          | 18       |
| Ü2    | `…_U2_uhine_lopp_TO-BE_v4.1`             | Pakett ja mõisted, andmestiku üleandmine, avaldamine, sulgemine, retro, järelhindamine | 8        |
| C     | `…_C_adhoc_paring_TO-BE_v4.1`            | Päringu triaaž, vastus ja kontroll                                                     | 9        |

### 2_andmevoodiagrammid

Iga protsessi andmevoog Gane–Sarsoni notatsioonis: kes annab või saab millise dokumendi ning millisesse andmehoidlasse (D1–D7) see läheb. Fail `.drawio` sisaldab kuut lehte (Ü1, A1, A2, B, Ü2, C) ja igal lehel on oma `.png`.

### Andmemudelid ja metaandmed (`.xlsx`)

Excelis on andmeobjektid, atribuudid, seosed, klassifikaatorid, SelectZero viited, dokumendiliigid, dokumentide struktuur, dokumendivoo maatriks ja dokumentide metaandmed. Lehelt „Sammud“ leiab iga joonise sammu koos sisendite, väljundite, rolli ja AI-assistendiga.

### Kvaliteedikontroll (`.docx`)

Kontrollväravate KV1–KV9 kontrollnimekirjad. Igal kontrollküsimusel on märge, kas see kehtib kõigile töödele („kõik“) või ainult täisrajal ja hankes („täis“).

### AI-assistendid (`.docx`)

Kümne M365 Copiloti agendi (AG1–AG10) kirjeldus: milles iga agent aitab, milliseid juhiseid ja teadmusallikaid ta kasutab ja millise protsessisammu juures teda kasutatakse.

### Tervikjuhend (`.docx`)

Tervikjuhend koondab kõik ühte dokumenti: põhimõtted, rajad, rollid ja RACI, sammutabelid, kvaliteedikontrolli, õigusliku raamistiku, andmevood, keskkonnad ja failid, AI kasutuse, töövoo halduse ja avatud küsimused. Juhendi lisades on mõisted (lisa A) ja tarnekomplekti failide loend (lisa B).

### 3_aastatsukkel

Aasta kalender kolmel lehel: aastaring, dokumendivoog ja tegevuste tabel. Tegevuste vood on SK (sügiskorje), KK (kevadkorje), RS (riiklik statistika), SE (seire, aruandlus ja õppimine), NV (andmehaldus ja nõuetele vastavus) ja PT (pidevad tegevused).

## Tähised

Komplekti failid on omavahel seotud ühiste tähiste kaudu. Sama tähis tähendab kõigis failides sama asja.

| Tähis                  | Tähendus                                       | Näide                                              |
| ---------------------- | ---------------------------------------------- | -------------------------------------------------- |
| Ü1, A1, A2, B, Ü2, C   | Protsess (joonis)                              | A1 Majasisene analüüs                              |
| Protsess: samm         | BPMN-joonise samm (elemendi ID `.bpmn`-failis) | Ü1: T3, B: V1, Ü2: L2                              |
| Ü1.3, B.6 …            | Andmevoodiagrammi protsess                     | A1.3 Vahekontroll                                  |
| KV1–KV9                | Kvaliteedikontrolli värav                      | KV2 Õiguslik ja andmekaitseline eelkontroll        |
| DK01–DK16              | Dokumendiliik                                  | DK13 Retro ja järelhindamise kokkuvõte             |
| AO01–AO09              | Andmeobjekt                                    | AO01 Analüüsitöö (registrikirje)                   |
| KL01–KL13              | Klassifikaator                                 | KL13 Korjevoor                                     |
| D1–D7                  | Andmehoidla või keskkond                       | D1 Delta, D3 SelectZero, D6 Analüüsitööde register |
| AG1–AG10               | AI-assistent                                   | AG1 KuM lähteülesande abi                          |
| SK, KK, RS, SE, NV, PT | Aastatsükli tegevus                            | SK6 Plaan kinnitatud                               |

## Kuidas juhiseid kasutada

**Alusta tervikjuhendist.** Juhendi peatükk 3 ja üldvaate joonis näitavad, millist teed töö läheb. Edasi saab liikuda vajaduse järgi:

| Kui on vaja …                                              | Vaata                                             |
| ---------------------------------------------------------- | ------------------------------------------------- |
| aru saada, millist teed töö läheb ja kas see on kiire rada | juhendi ptk 3, joonis 0                           |
| teada, kes mida teeb ja otsustab                           | ptk 4 (rollid ja RACI)                            |
| teha tööd samm-sammult                                     | ptk 5 ja vastav BPMN-joonis                       |
| kontrollida tööd                                           | ptk 6 ja kvaliteedikontrolli dokument (`.docx`)   |
| hinnata isikuandmete ja avaldamise küsimusi                | ptk 7                                             |
| teada, milliseid dokumente ja andmeid töö loob             | ptk 8 ja Exceli lehed „Sammud“ ja „Dokumendivoog“ |
| teada, kuhu fail panna (töö kaust, Delta, SharePoint)      | ptk 9                                             |
| kasutada AI-assistenti                                     | ptk 10 ja AI-assistentide dokument (`.docx`)      |
| planeerida aastat                                          | ptk 11 ja kaust `3_aastatsukkel`                  |

**Rolli järgi:**

- **Tellija:** juhendi ptk 3–4, Ü1 ja Ü2 joonis, lähteülesande abiks AG1. Tellija kinnitab väravad KV3 ja KV6.
- **Projektijuht:** joonised Ü1, B ja Ü2, juhendi ptk 9 ja 11, aastatsükkel.
- **Analüütik:** joonised A1, A2 ja C, kvaliteedikontrolli dokument, Exceli leht „Sammud“, AI-assistendid.
- **Jurist ja teabehaldur:** juhendi ptk 7 ja 9, KV2 kontrollnimekiri, Ü1 ja Ü2 joonis.

**Failide avamine:**

- `.bpmn`: Bizagi Modeler (_Import → BPMN_), Camunda Modeler või [bpmn.io](https://demo.bpmn.io). Failid on struktuurselt valideeritud, kuid importi Bizagisse ei ole veel testitud.
- `.drawio`: [diagrams.net](https://app.diagrams.net) (veebis või töölauarakendusena) või VS Code'i Draw.io laiendus.
- `.docx` ja `.xlsx`: Microsoft Word ja Excel.

**Muudatuste tegemine:**

- Muudatused tehakse versioonidena. BPMN-joonised, andmevoodiagrammid ja Excel uuendatakse koos, et tähised püsiksid kõigis failides ühesugused.
- Iga versiooni muudatused kirjeldatakse tervikjuhendi punktis 1.2 ja selle faili versiooniajaloos.
- Failinimedes on versiooninumber. Uue versiooni tegemisel nimeta failid ümber käsuga `git mv`, et faili ajalugu säiliks.
- `.bpmn` ja `.drawio` on XML-failid ja nende muudatusi saab gitis võrrelda. `.docx`, `.xlsx` ja `.png` on binaarfailid, seega kirjelda nende sisulised muudatused commit-sõnumis.

## Avatud küsimused

Need küsimused vajavad veel otsust või valideerimist teabehalduse ja andmekaitsega (tervikjuhendi ptk 12):

- mida loetakse kiire raja mõttes isikuandmeteks (KÜ09);
- kas analüütiku täidetud eelkontrolli leht kiirel rajal on piisav;
- kus hoitakse isikuandmetega faile töö ajal, kui töö käib analüütiku arvutis (KÜ29);
- Delta dokumentide nimekiri, sarjad ja säilitustähtajad;
- andmestiku loomise ja halduse protsess ning ärisõnastiku kord;
- kevadkorje lisamine töökorda (TK2) ja Bizagi impordi test.

## Järgmised tööetapid

- Tööprotsesside valideerimine teiste osakondadega (sh. andmekaitse, teabehaldus, infoturve, kommunikatsioon) ja pilootanalüüs;
- Kvaliteediväravate ja dokumendivormide valideerimine ja kinnitamine;
- Agentide loomine ja katsetamine Microsoft 365 Copilotis;
- Töökorrale (TK2) muudatuste ettevalmistamine ja kinnitamine.

## Versiooniajalugu

**v4.1 · 08.12.2026.** Sisse viidi 8. detsembri valideerimiskoosoleku otsused. Ühises alguses on eelkontrolli leht ja kinnitatud töö kantakse uuringute plaani, mis on registri vaade. Hanke joonisel on kaks haru (väikeost ja riigihange RTK kaudu) ning ühises lõpus lisandusid mõistete kandmine SelectZerosse, andmestiku üleandmine, kommunikatsioon ja protsessi retro. Delta nimekiri kitsendati õigusliku tagajärjega dokumentidele, kevad- ja sügiskorje on võrdväärsed ning tegevusi on joonistel 60.

**v4.0 · 06.12.2026.** Protsessi lihtsustati KuM vastuste S1–S33 põhjal: tegevusi jäi 74-st 50, kontrollväravaid 13-st 9 ja dokumendiliike 37-st 16. Kontrolli tasemete asemel on kaks rada (kiire ja täis) ning registrid koondati üheks analüüsitööde registriks. Andmemudel kirjeldab ainult protsessi enda objekte, ülejäänu kirjeldatakse SelectZeros.

**v3.1 · 06.12.2026.** Ühine algus (Ü1) ja ühine lõpp (Ü2) tõsteti eraldi joonistele ning tähised ühtlustati kujule „protsess: samm“. Uuringuplaan ja analüüsiplaan liideti üheks kaheosaliseks dokumendiks. Protsessi sisu ja kontrollväravad jäid samaks.

**v3.0 · 06.12.2026.** Versioon lähtus KuM vastustest K1–K20 ning õiguse, andmekaitse, infoturbe ja teabehalduse nõuetest. Lisandusid õiguslik eelkontroll (KV2), majasisese töö jaotus analüüsiks (A1) ja andmeteenuseks (A2), hanke 50 000 € piir ja teise analüütiku ülevaatused. Valmisid tervikjuhend ja kümne AI-assistendi kirjeldus põhimõttega, et AI ei töötle andmeid.

**v2 · 29.11.2026.** Joonis jagati teostusviisi järgi majasiseseks tööks (A) ja hankeks (B) ning lisandusid üldvaade ja ad hoc päringu protsess. Valmisid andmevoodiagrammid, kolm andmemudelit ja aastatsükkel. Seis ja AI-lahenduse ettevalmistus on kokku võetud raportis „KuM uuringute tööprotsess ja AI-lahenduse ettevalmistus“.

**v1 · november 2026.** Toorversiooni (`uuringute_tooprotsess.png`) põhjal koostati esimene detailne BPMN-joonis koos rollide radade, andmehoidlate, kvaliteediväravate ja AI-toe märgistega. Lähtealus oli kehtiv uuringute töökord, kaasajastatud protsessimudel ja 16.11.2026 intervjuu andmevaldkonna juhi ja andmete peaanalüütikuga.
