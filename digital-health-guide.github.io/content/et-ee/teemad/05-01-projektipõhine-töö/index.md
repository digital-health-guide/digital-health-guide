# Teema 5.1 — Projektipõhine töö

**Ühe lausega:** projektipõhine töö on õige vahend, kui tööl on määratletud ulatus, piiratud eluiga ja selge lõppseisund — ajutine, kontrollitud ettevõtmine, mis tarnitakse kokkulepitud aja, kulu ja kvaliteediga ning seejärel suletakse.

## Miks see tervishoius ja hoolekandes oluline on

Kõik ei ole elav teenus. Mõni tervishoiu ja hoolekande kõige olulisemaid töid on tõeliselt lõplik: [migreerimine](https://en.wikipedia.org/wiki/Data_migration) ühelt [elektroonilt patsiendikirjelt](https://en.wikipedia.org/wiki/Electronic_health_record) teisele, Wi-Fi kasutuselevõtt kogu haiglavaras, eluea lõpus olevate serverite asendamine, pärandsüsteemi kasutuselt kõrvaldamine enne tarnijalepingu lõppu või uue haiglaehituse digitaalse osa tarnimine. Sellel tööl on algus, keskpaik ja kindel lõpp. Selle haldamine lõputu tootena raiskaks raha ja hägustaks vastutust; see vajab projekti distsipliini.

[Projektijuhtimine](https://en.wikipedia.org/wiki/Project_management) teenib siin oma koha just seetõttu, et panused on kõrged ja piirangud karmid. Andmete migratsiooni üleminekul on kindel käiku minemise nädalavahetus, patsiendiohutuse risk, kui kirjed lähevad kaduma või rikutakse, ja lepinguline kaljuserv, kui vana süsteem välja lülitub. Avalik raha on seotud ärijuhtumiga ning parlament, audiitorid ja juhatused küsivad, kas seda kulutati nii, nagu heaks kiidetud. Projektipõhine töö pakub valitsemist — ärijuhtum, etapivärav ja kontrollitud lõpetamine —, mis laseb juhatusel kapitali kindlalt kohustada ja töö puhtalt peatada, kui õigustus langeb ära.

Oht on selle vahendi kasutamine vale töö jaoks. Projektipõhine valitsemine, mida rakendatakse arenevale digiteenusele, toodab „ehita ja hülga“ patoloogiat, mida kirjeldati Teemas 5.0 — Tootepõhine töö. See teema selgitab, kus projektipõhine töö on õige instrument ja kus selle piirid algavad. See asub Teema 5.2 — Programmipõhine töö kõrval, mis koordineerib mitut projekti, ja Teema 5.3 — Ettevõtteülene projektiportfelli juhtimine (EPPM) kõrval, mis valib nende vahendite vahel.

## Põhimõisted

**Projekt.** Ajutine organisatsioon, mis luuakse ühe või mitme määratletud väljundi tarnimiseks kokkulepitud spetsifikatsiooni järgi, aja, kulu ja kvaliteedi piirangute sees. Määrav tunnus on, et see on *ajutine* — see on olemas, et jõuda määratletud lõpuni ja siis laiali minna.

**[Raudkolmnurk](https://en.wikipedia.org/wiki/Project_management_triangle) (ulatus, aeg, kulu).** Klassikaline piirangumudel: ulatus, ajakava ja eelarve on vastastikku sõltuvad ning kvaliteeti mõjutab see, kuidas neid tasakaalustatakse. Muutke ühte ja te muudate teisi; projekti kontroll on suuresti selle kompromissi läbipaistva haldamise distsipliin.

**[PRINCE2](https://en.wikipedia.org/wiki/PRINCE2) (PRojects IN Controlled Environments).** Ühendkuningriigi valitsuse struktureeritud projektimeetod, mida kasutatakse laialdaselt NHS-is ja avalikus sektoris. See on ehitatud põhimõtetele (jätkuv ärialane õigustus, määratletud rollid, juhtimine etappide kaupa, juhtimine erandite kaupa, keskendumine toodetele, kogemustest õppimine, keskkonnale kohandamine) ja korraldab töö kontrollitud etappideks, kus projektijuhatus annab suuna.

**PMI / PMBOK.** [Project Management Institute](https://en.wikipedia.org/wiki/Project_Management_Institute) *[Guide to the Project Management Body of Knowledge](https://en.wikipedia.org/wiki/Project_Management_Body_of_Knowledge)* on domineeriv rahvusvaheline vaste, mis raamistab projektitööd tulemuslikkuse valdkondade ja põhimõtete ümber, mitte ettekirjutatud etapiviisilise protsessina. PRINCE2 ja PMBOK on üksteist täiendavad vaatenurgad samale distsipliinile.

**[Ärijuhtum](https://en.wikipedia.org/wiki/Business_case).** Dokument, mis projekti õigustab: probleem, hinnatud variandid, oodatud kasud, kulud ja riskid. PRINCE2-s on ärijuhtum elav — seda kontrollitakse iga etapi piiril ja kui jätkuv õigustus kaob, on õige otsus peatada. Ühendkuningriigi avalikes asutustes on see tavaliselt struktureeritud [HM Treasury](https://en.wikipedia.org/wiki/HM_Treasury) viie juhtumi mudelina (strateegiline, majanduslik, kommertslik, finantsiline, juhtimis-).

**[Etapiväravad](https://en.wikipedia.org/wiki/Phase-gate_process).** PRINCE2 projekt jaotatakse juhtimisetappideks, mida eraldavad otsuseväravad. Igal piiril teeb projektijuhatus tahtliku peatamise/jätkamise otsuse: see vaatab üle edenemise ja ärijuhtumi, kiidab heaks järgmise etapi plaani ja kohustab ressursse ainult selleks etapiks. Nii hoiab juhatus kontrolli ja väldib hea raha halva järele viskamist.

**RAID-logi.** Üks register Riskidest, Eeldustest (Assumptions), Probleemidest (Issues) ja Sõltuvustest (Dependencies) — projektijuhi põhikontrolli artefakt. RAID teeb ebakindluse nähtavaks ja hallatavaks: riskid on asjad, mis võivad juhtuda, probleemid on asjad, mis on juhtunud, eeldused on see, millele plaan toetub, ja sõltuvused on see, mida plaan mujalt vajab.

## Head tavad

1. **Alustage ausast ärijuhtumist ja hoidke see elus.** Kasutage tunnustatud struktuuri (viie juhtumi mudel Ühendkuningriigi avalikes asutustes), et hinnata päris variante, mitte ühte ette määratud vastust. Seejärel käsitlege ärijuhtumit elava dokumendina, mida vaadatakse üle igal etapiväravas — jätkuv ärialane õigustus on PRINCE2 esimene põhimõte ja selle kaotamine on legitiimne põhjus peatada.

2. **Määratlege ulatus täpselt ja kontrollige selle muudatusi.** Projekti väärtus on selge, piiratud definitsioon sellest, mida „valmis“ tähendab. Leppige ulatus kokku, seadke algtase ja suunake iga kavandatud muudatus läbi muudatuste kontrolli protsessi, nii et [ulatuse ronimine](https://en.wikipedia.org/wiki/Scope_creep) (scope creep) ei tarbi vaikselt eelarvet ja ajakava.

3. **Juhtige etappide kaupa päris otsuseväravatega.** Jaotage töö juhtimisetappideks ja pidage igal piiril tõeline peatamise/jätkamise ülevaatus. Värav, mis alati ütleb „jätka“, on teater; distsipliin töötab ainult siis, kui peatamine või ümberplaneerimine on päris võimalus, mida juhatus kasutab.

4. **Käitage elavat RAID-logi ja eskaleerige erandite kaupa.** Hoidke riskid, eeldused, probleemid ja sõltuvused ühes kohas, vaadake neid regulaarselt üle ja kasutage PRINCE2 „juhtimist erandite kaupa“ — projektijuht töötab kokkulepitud tolerantside sees ja eskaleerib juhatusele ainult siis, kui tolerants on ohus. See hoiab vanemajuhi aja keskendunud päris otsustele.

5. **Määrake selge, ühe punkti vastutus.** PRINCE2 nõuab määratletud rolle: projektijuhatus, kus täitevisik omab ärijuhtumit, vanemkasutaja esindab neid, kes väljundit kasutavad, ja vanemtarnija. Ebaselge vastutus on triivi kõige tavalisem põhjus.

6. **Planeerige üleminek elavale teenusele enne alustamist.** Projekt tarnib väljundi; keegi peab seda pärast käitama. Leppige vastuvõttev meeskond, tugimudel ja kliinilise ohutuse üleandmine (DCB0160 kasutuselevõtu jaoks) kokku projekti osana, nii et käiku minek ei ole kaljuserv omandi vaakumisse.

7. **Põimige kliiniline ohutus, teabehaldus ja testimine sisse.** Mis tahes patsiendiandmeid puudutava süsteemi puhul ei ole kliinilise ohutuse juhtum, DPIA ja ülemineku/tagasipööramise testimine valikulised lisad — need on väravat läbivad tarned. Migratsioon ilma testitud tagasipööramise plaanita ei ole käiku minekuks valmis.

8. **Sulgege projekt tahtlikult ja jäädvustage õppetunnid.** Määratletud lõpp tähendab määratletud sulgemist: kinnitage, et väljundid on vastu võetud, andke üle operatsioonidele, vabastage meeskond ja registreerige õppetunnid (PRINCE2 õppetundide logi). Sulgemata projekt lekitab ressursse ja vastutust lõputult.

## Küsimused meeskonnaga arutamiseks

1. **Kas töö meie ees on tõeliselt lõplik määratletud lõppseisundiga või haarame me projektipõhise valitsemise järele, sest see on rahastustee, mida me tunneme?**
   See on otsustav küsimus, mille ümber teema keerleb, sest projektipõhine distsipliin on õige instrument ainult siis, kui tööl on tõeliselt algus, keskpaik ja kindel lõpp. Tervishoiu- ja hoolekandeorganisatsioonis on tõmme projektikuju poole tugev — kapitalieelarvestus, ärijuhtumi aparaat ja juhatuse aruandlus on kõik selleks ehitatud —, nii et arenev digiteenus võib saada projektiks riietatud lihtsalt seetõttu, et nii raha vabastatakse, mis siis toodab ehita-ja-hülga patoloogia. Arutelu peaks iga kandidaati ausalt uurima: patoloogiasüsteemi asendamisel enne, kui tarnija toe tagasi võtab, on kõva lepinguline kaljuserv ja see on üheselt lõplik, samas kui „parandage patsiendirakendust“ ei ole lõppseisundit ja kuulub Teemasse 5.0. Mõelge, kas on päris käikuminek, pärast mida meeskond peaks laiali minema, või peab keegi toda asja lõputult parandama. Hea vastus vastu seisab projektipõhise valitsemise kasutamisele harjumusena, nimetab konkreetse lõppseisundi ja sündmuse, mis määratleb „valmis“, ning on valmis ütlema, et mõned asjad, mida me praegu projektidena käitame, poleks kunagi pidanud projektideks olema.

2. **Kas see juhatus tegelikult peataks või planeeriks ümber projekti, mis on oma õigustuse kaotanud — ja kas me saame osutada ajale, mil me seda tegime?**
   Etapiväravad on kontroll ainult siis, kui peatamine on päris võimalus, mida juhatus kasutab; värav, mis alati ütleb „jätka“, on teater, ja jätkuv ärialane õigustus on PRINCE2 esimene põhimõte just seetõttu, et selle kaotamine peaks töö lõpetama. Pinge tervishoius ja hoolekandes on terav: pooleli oleva EPR-i migratsiooni või laborisüsteemi ülemineku peatamine tundub nagu ebaõnnestumise tunnistamine, uppunud kulu raiskamine ja arstide häirimine, kes on oma plaane juba muutnud, nii et juhatused ratsionaliseerivad jätkamist, isegi kui ärijuhtum vaikselt aurustub. Tooge arutelule päris näide — projekt, kus testimine paljastas, et andmekaardistuse risk oli hullem kui eeldatud, või kus kasud libisesid — ja küsige, kas väravat kasutati nii, nagu kavandatud, või kummitempliga. Mõelge, millised tolerantsid käivitavad eskaleerimise, kellel juhatuses on seisund peatamist nõuda ja kas uppunud kulu mõtlemist nimetatakse ning vaidlustatakse ruumis. Aus vastus tunnistab, kus väravad on olnud formaalsused, kirjeldab tingimusi, mille all juhatus tõesti peataks või muudaks ulatust, ja käsitleb volitust peatada enne avalikku mahakandmist distsipliini tegeliku väärtusena, mitte ohuna.

3. **Kes võtab iga projekti väljundi vastu elava teenusena ja kuidas me teeme kliinilise ohutuse üleandmise ja jätkuva omandi väravat läbiva tarne, mitte kaljuserva?**
   Projekt tarnib väljundi; midagi lõplikku lõpeb, kuid see, mille see tootis, tuleb käitada, parandada ja hoida ohutuna kaua pärast meeskonna laialiminekut — ja kõige tavalisem vaikne ebaõnnestumine on see, et keegi ei oma seda teisel pool. Patsiendiandmeid puudutavas süsteemis ei ole see haldusliku korrasoleku küsimus: DCB0160 kasutuselevõtu ohutusjuhtum, DPIA, testitud tagasipööramine ja nimeline vastuvõttev meeskond on see, mis seisab kontrollitud käiku minemise ja omandi vaakumi vahel, kus ohutusriskid kuhjuvad haldamata. Arutelu peaks sundima selgust üleminekus enne projekti algust, mitte käiku minemise nädalavahetusel: milline operatiivmeeskond selle võtab, milline on tugimudel ja kas sellel meeskonnal on võimekus ja töörežiim (tootepõhine, Teema 5.0 järgi) seda pidevalt parandada. Mõelge hiljutistele konkreetsetele käiku minekutele ja kas üleandmine oli planeeritud või improviseeritud ning kas „projekt on valmis“ lubati tähendada „ja nüüd see ei ole kellegi töö“. Hea vastus nimetab vastuvõtva meeskonna ja tugimudeli ette, käsitleb ohutuse üleandmist väravana, mida projekt ei saa ilma läbida, ja määrab selgesõnaliselt elava teenuse jätkuva parandamise õigele töörežiimile, mitte ei jäta seda triivima.

4. **Kui raudkolmnurk hammustab ja ulatus, aeg ja kulu põrkuvad, millist piirangut me painutame ja kas patsiendiohutus tohib kunagi olla muutuja, mis järele annab?**
   Iga päris projekt jõuab lõpuks hetkeni, kus ajakava, eelarve ja lubatud ulatus ei saa kõik kehtida, ja see, kuidas meeskond selle pressi lahendab, paljastab, mida see tegelikult väärtustab. Tervishoius ja hoolekandes on lõks eristuv: kuna lõppkuupäev on sageli kõva lepinguline kaljuserv — tarnija võtab toe tagasi, rendileping lõpeb, andmekeskus suletakse —, ei saa aeg sageli liikuda, nii et surve langeb vaikselt kvaliteedile, mis kliinilises süsteemis tähendab testimise lõikamist, valideerimise pressimist või tarnimist teadaolevate andmekaardistuse defektidega. Arutelu peaks nimetama ette, millist kolmnurga nurka organisatsioon kaitseb ja millist ohverdab, ning olema selge, et kliiniline ohutus ja teabehaldus ei ole turvaventiil isegi siis, kui kõik muu on fikseeritud. Vaadake hiljutist üleminekut ja küsige, mis vaikselt järele andis, kui kuupäevad pidasid: kas see oli tagasipööramise harjutus, kliinilise valideerimise aken, koolitus? Mõelge, kellel on volitus liigutada käiku minemise kuupäeva, mitte erodeerida ohutuse varu, ja kas see vestlus toimub avalikult juhatuses või vaikimisi maapinnal. Aus vastus seab prioriteetide järjekorra enne pressi, käsitleb libisenud kuupäeva või ümber planeeritud etappi legitiimse tulemusena ja keeldub laskmast väljaöeldud ajakavasurvel muutuda logimata kliiniliseks riskiks.

5. **Kas meie RAID-logi on elav instrument, mis muudab seda, mida me teeme, või dokument, mida me hoiame, et näida valitsetuna — ja kas see toob esile riski, mis projekti tegelikult uputab?**
   RAID-logi teenib oma koha ainult siis, kui selle ülevaatamine muudab otsuseid; tavaline patoloogia on register, mis kirjutatakse algusel, esitatakse juhatustele ja mille põhjal ei tegutseta kunagi päriselt, kuni olulised riskid küpsevad jälgimata. Migratsioonis või üleminekul on otsustavad riskid sageli konkreetsed ja teada — ajaloolised tulemused, mis ei kaardistu puhtalt uute referentsvahemike järgi, sõltuvus teise meeskonna tulemüüri muudatustest, eeldus, et kliinilise valideerimise ressurss on vaba, kui seda vaja on — ja küsimus on, kas logi nimetab neid konkreetselt või peidab end üldiste kirjete taha nagu „ressursipiirangud“. Arutelu peaks testima, kas eskaleerimine erandite kaupa on päris: kas projektijuht töötab kokkulepitud tolerantside sees ja tõstab juhatuse tähelepanu ainult siis, kui üks on ohus, või jääb kõik kas vaikseks või muutub kriisiks? Mõelge, kas peaaegu-intsidendid ja realiseerunud probleemid toidavad tagasi seda, kuidas järgmist etappi planeeritakse, või lihtsalt logitakse ja unustatakse. Hea vastus suudab osutada otsusele, mida RAID-logi tegelikult muutis, eristab kaks või kolm riski, mis võiksid projekti tõeliselt peatada, pika saba väikestest ja käsitleb logi töötava kontrollina, mitte kindluse andmiseks toodetud artefaktina.

6. **Kas pärast sulgemist ja laialiminekut keegi kontrollib, kas ärijuhtumi kasud tegelikult realiseerusid — ja kas me teaksime, kui nad ei realiseerunud?**
   Ärijuhtum lubab kasusid kulu õigustamiseks, kuid projektipõhine töö lõpeb loomulikult käiku minekul ja meeskonna vabastamisel, nii et tõe hetk — kas migratsioon tegelikult vähendas riski, kärpis kulu või parandas hooldust — langeb tavaliselt pärast seda, kui kõik on edasi läinud ja keegi ei vastuta selle kinnitamise eest. See loeb teravalt avalikus tervishoius ja hoolekandes, kus raha on seotud viie juhtumi ärijuhtumiga, mis parlamendile, audiitoritele ja juhatustele öeldi andvat konkreetseid tulemusi, ometi on kasude realiseerimine samm, mis kõige sagedamini vahele jäetakse, sest projekt, mis oleks seda omanud, enam ei eksisteeri. Arutelu peaks otsustama, kes pärib kasude jälgimise, kui projekt suletakse, milleks perioodiks ja milliste algtaseme mõõtmiste vastu — mis tuleb jäädvustada enne käiku minekut või need lähevad kaduma. Mõelge hiljutisele lõpetatud projektile ja küsige otse, kas keegi on sellest ajast kontrollinud selle lubatud kasusid ja kas puudujääk jõuaks kunagi juhatuseni, kes selle heaks kiitis. Aus vastus määrab sulgemisjärgse kasude omandi püsivale funktsioonile, mitte laiali läinud meeskonnale, jäädvustab algtaseme, kui projekt on veel elus, ja on valmis kirja panema, et projekt tarnis oma väljundi õigel ajal ja eelarve piires, kuid ei tarninud väärtust, mis seda õigustas.

## Praktikas: näide tervishoiust ja hoolekandest

Ägedate juhtumite haiglaühendus peab asendama oma vananeva patoloogialabori infohaldussüsteemi enne, kui praegune tarnija 14 kuu pärast toe tagasi võtab. See on õpikunäide projektipõhisest tööst: kindel lõppkuupäev, määratletud ulatus, kõva lepinguline kaljuserv ja äge patsiendiohutuse risk, kui tulemused migratsioonis kaovad.

Haiglaühendus kirjutab viie juhtumi ärijuhtumi, mis hindab kolme varianti (uuendus kohapeal, uue süsteemi hankimine, piirkondliku instantsi jagamine), valib hanke ja püstitab PRINCE2 projekti selge juhatusega: täitevisik, kes omab ärijuhtumit, vanemkasutaja (juhtiv biomeditsiiniteadlane) ja vanemtarnija. Töö jaotatakse juhtimisetappideks — hange, ehitus ja konfigureerimine, andmete migratsioon, testimine ja käikuminek —, igaüks lõpeb otsuseväravaga.

Projektijuht peab RAID-logi. Võtmerisk on, et ajaloolised tulemused ei kaardistu puhtalt uue süsteemi referentsvahemike järgi; sõltuvus on võrgumeeskonna tulemüüri muudatused; eeldus on, et kliinilise valideerimise ressurss on testimiseks saadaval. Migratsiooni etapiväravas paljastab testimine, et andmekaardistuse risk on hullem kui eeldatud, nii et juhatus kasutab väravat nii, nagu kavandatud: see ei jätka pimesi, vaid kiidab heaks ümber planeeritud etapi pikendatud valideerimisaknaga ja testitud tagasipööramise plaaniga, kaitstes patsiendiohutust algse ajakava ees.

Käikuminek toimub kontrollitud nädalavahetusel tagasipööramise plaaniga ootel ja DCB0160 kliinilise ohutuse heakskiiduga. Süsteem võetakse vastu, antakse üle operatsioonide meeskonnale, kes seda käitab, õppetunnid logitakse ja projekt suletakse ametlikult. Meeskond läheb laiali — õigesti, sest töö on tõeliselt tehtud. See, mis järgmisena tuleb (elava teenuse pidev parandamine), on teistsugune töörežiim ja haiglaühendus on ettevaatlik, et mitte hoida täielikku projektimeeskonda lõputult seda tegemas.

## Sektorivaated

### Iduettevõte

Väike digitervise ettevõte käitab harva ametlikke PRINCE2 projekte, kuid tõeliselt lõplik töö ilmub siiski — ühekordne andmete migratsioon uuele pilveplatvormile, Cyber Essentials või DTAC sertifitseerimise tõuge, pentesti parandused enne suurt NHS-i lepingut. Iduettevõte käsitleb neid kergete, ajaliselt piiratud pingutustena nimelise omaniku ja selge „valmis“ definitsiooniga, laenates distsipliini (fikseeritud ulatus, lõppkuupäev, mine/ära mine) ilma tseremooniata (ametlikku projektijuhatust ega viieetapilisi väravaid pole). Rahastus on tegelikult asutaja tähelepanu ja tegevusaeg, seega on risk, et lõplik töö surutakse tootespriintide vahele ja ei suleta kunagi tegelikult. Parandus on nimetada üks omanik ja kõva tähtaeg ning käsitleda sertifitseerimist või migratsiooni tehtuna ja lõpetatuna, mitte igavesti „pooleli“.

### Väikeettevõte

Väljakujunenud väike teenuseosutaja — perearstipraksis, kogukonnaapteek, hooldekodu või ühe asukohaga kliinik — kohtab projektipõhist tööd harvaesinevate, kuid vältimatute sündmustena: kliinilise süsteemi tarnija vahetamine, migreerimine uuele praksise haldusplatvormile või eluea lõpus seadmete asendamine enne toe lõppu. Organisatsioonil on päris patsiendid ja jätkuv tegevus, kuid pühendatud projekti- või IT-funktsiooni pole, nii et „projektimeeskond“ on tavaliselt praksise juht või registreeritud juht, kes teeb seda päevatöö kõrvalt, toetudes sageli sissetulevale tarnijale migratsiooni läbiviimisel. Distsipliin, mis selle tegelikkusega kokkupuute üle elab, on kerge tuum: selge lõppseisund, algtasemega ulatus, nii et tarnija seda vaikselt ei laienda, nimeline vastutav isik ja testitud tagasipööramine enne iga ülemineku, mis puudutab patsiendikirjeid. Lõks on mitte ainult töö, vaid ka otsustusvõime allhange — tarnija käiku minemise kuupäeva ja andmekaardistuse kinnituste vastuvõtmine sõltumatu kontrollita —, sest samad kliinilise ohutuse ja teabehalduse kohustused (DCB0160, DPIA) kehtivad olenemata organisatsiooni suurusest. Parandus on hoida mine/ära mine otsuse ja vastuvõtukriteeriumide omand majasiseselt, isegi kui iga teine paar käsi kuulub tarnijale.

### Suurorganisatsioon

Suur NHS-i haiglaühendus või integreeritud hooldussüsteem (ICS) on koht, kus projektipõhine töö on kõige rohkem kodus: EPR-i asendamised, kogu vara hõlmav Wi-Fi, andmekeskuse väljumised ja üleminekud kannavad kõik kõvu lepingulisi ja patsiendiohutuse kaljuservi. Siin on täielik aparaat õigustatud — viie juhtumi ärijuhtum, PRINCE2 juhatus nimelise täitevisiku/SRO, vanemkasutaja ja vanemtarnijaga, juhtimisetapid päris väravatega ja elav RAID-logi —, sest summad on suured, ohutusrisk äge ning siseaudit ja juhatus uurivad kulu. Iseloomulik ebaõnnestumine selles mastaabis on sama valitsemise piiramatu rakendamine nii elavatele teenustele (Teema 5.0 — Tootepõhine töö) kui lõplikule tööle, nii et portfellivaade (Teema 5.3 — Ettevõtteülene projektiportfelli juhtimine (EPPM)), mis suunab iga töö õigele režiimile, loeb. Kliiniline ohutus (DCB0160) ja testitud tagasipööramine on väravat läbivad tarned, mitte valikulised lisad.

### Avalik sektor

Riiklikul või suure projekti tasandil asub projektipõhine töö valitsuse kindluse andmise režiimi sees: Infrastructure and Projects Authority viib läbi värava ülevaateid, HM Treasury Green Book ja viie juhtumi mudel reguleerivad ärijuhtumit ning suurimad projektid sisenevad Government Major Projects Portfolio'sse avaldatud vastutusega parlamendi ja National Audit Office ees. Vastutus on intensiivselt avalik — vanem vastutav omanik on isiklikult vastutav ja teda võidakse kutsuda erikomisjoni ette —, seega on etapiväravad ja variantide hindamised seadusliku taseme kontroll, mitte teater. Rahastus vabastatakse osade kaupa heakskiidetud ärijuhtumite vastu ja riskiisu on madal, sest ebaõnnestumine muutub esilehe uudiseks. Distsipliini tegelik väärtus siin on volitus peatada või muuta ulatust ebaõnnestuval projektil enne, kui see muutub avalikuks mahakandmiseks.

## Levinud ebaõnnestumise mustrid

- **Areneva teenuse projektijuhtimine.** Fikseeritud ulatusega, lõpus laialiminevate valitsemise rakendamine elavale digitootele toodab hülgamise patoloogia. Parandus: kasutage tootepõhist tööd (Teema 5.0), kui teenus on jätkuv.
- **Ärijuhtum ühekordse piletina rahastuseni.** Kirjutatud üks kord raha vabastamiseks, seejärel kunagi uuesti läbi vaatamata. Parandus: vaadake see üle igal etapiväravas; olge valmis peatama.
- **Kummitempli etapiväravad.** Väravad, mis ei ütle kunagi „peata“, ei anna kontrolli. Parandus: tehke peatamine või ümberplaneerimine päris juhatuse variandiks ja kasutage seda.
- **Ulatuse ronimine ilma muudatuste kontrollita.** Kontrollimata lisandused rikuvad aja ja kulu. Parandus: seadke ulatuse algtase ja suunake iga muudatus läbi muudatuste kontrolli.
- **Üleminekuplaani teenusele pole.** Projekt lõpeb ja keegi ei oma väljundit. Parandus: leppige vastuvõttev meeskond ja tugimudel kokku enne käiku minekut.
- **RAID kui toimikukapp.** Logi, mis on kirjutatud ja mille põhjal ei tegutseta kunagi. Parandus: vaadake RAID regulaarselt üle ja eskaleerige erandite kaupa.
- **Päriselt mitte kunagi sulgemine.** Zombiprojektid, mis tarbivad ressursse lõputult. Parandus: tahtlik sulgemine vastuvõtu, üleandmise ja jäädvustatud õppetundidega.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Õigustus | Rahastust taotletakse ilma variantide hindamiseta | Ärijuhtum kirjutatud üks kord, seejärel riiulil | Elav ärijuhtum (viis juhtumit) üle vaadatud igal väravas | Ärijuhtumit jälgitakse kvantifitseeritud kasusihtide vastu ja kinnitatakse igal väravas | Juhatus peatab/planeerib rutiinselt ümber projektid, mis kaotavad õigustuse |
| Ulatuse kontroll | Ulatus ebamäärane; ronimine haldamata | Ulatus määratletud, kuid muudatused juhuslikud | Ulatus algtasemega ametliku muudatuste kontrolliga | Muudatuse mõju kvantifitseeritud; läbilaskevõimet ja jääkronimist mõõdetakse algtaseme vastu | Muudatuste kontroll on kiire, läbipaistev ja usaldatud |
| Valitsemine | Selget juhatust ega rolle pole | Juhatus olemas, kuid väravad formaalsused | PRINCE2 rollid selged; päris peatamise/jätkamise väravad | Tolerantsid seatud ja jälgitud; väravaotsused tõendatud jälgitud mõõdikutega | Juhtimine erandite kaupa vabastab vanemaja päris otsusteks |
| Risk ja kontroll | Riske jälgitakse mitteametlikult või üldse mitte | RAID-logi olemas, kuid aegunud | Elav RAID; eskaleerimine erandite kaupa | Riskiekspositsioon kvantifitseeritud ja kontrollid kinnitatud kokkulepitud riskiisu vastu | RAID juhib otsuseid; peaaegu-intsidendid toidavad õppetunde |
| Sulgemine ja üleminek | Projektid triivivad, ei suleta kunagi ametlikult | Üleandmine juhuslik | Tahtlik sulgemine; teenusele ülemineku planeerimine | Sulgemist ja kasude realiseerimist mõõdetakse pärast üleandmist algtaseme vastu | Õppetunnid süstemaatiliselt taaskasutatud üle projektide |

## Kontrollnimekiri

- [ ] Kas töö on tõeliselt lõplik määratletud ulatuse ja lõppseisundiga (mitte jätkuv teenus)?
- [ ] Kas on elav ärijuhtum (viie juhtumi mudel), mida vaadatakse üle igal etapiväravas?
- [ ] Kas ulatusel on algtase ja töötav muudatuste kontrolli protsess?
- [ ] Kas töö etapid on määratletud, igaüks lõpeb päris peatamise/jätkamise otsuseväravaga?
- [ ] Kas projektijuhatuse rollid on selged — täitevisik/SRO, vanemkasutaja, vanemtarnija?
- [ ] Kas hoitakse elavat RAID-logi, eskaleerimisega erandite kaupa?
- [ ] Kas kliiniline ohutus (DCB0160), DPIA ning ülemineku/tagasipööramise testimine on väravat läbivad tarned?
- [ ] Kas vastuvõttev operatsioonimeeskond ja tugimudel on kokku lepitud enne käiku minekut?
- [ ] Kas on tahtlik sulgemine: vastuvõtt, üleandmine, meeskonna vabastamine, õppetunnid logitud?
- [ ] Kas elava teenuse jätkuv parandamine on määratud õigele töörežiimile?

## Peamised allikad

- AXELOS / PeopleCert — *Managing Successful Projects with PRINCE2* (7. väljaanne) ning PRINCE2 põhimõtted, teemad ja protsessid.
- Project Management Institute (PMI) — *A Guide to the Project Management Body of Knowledge (PMBOK Guide)* ja *The Standard for Project Management*.
- HM Treasury — *Guide to Developing the Project Business Case* (viie juhtumi mudel / Green Book).
- Infrastructure and Projects Authority (IPA), Cabinet Office — kindluse andmise ja värava ülevaate juhised suurtele projektidele.
- NHS Digital kliinilise ohutuse standard DCB0160 (tervise-IT süsteemide kasutuselevõtt).
- NHS England — NHS Service Manual ja Digital Service Standard (teenusele ülemineku ja kasutajavajaduse konteksti jaoks).

## Viited

1. Project management — Wikipedia — https://en.wikipedia.org/wiki/Project_management
2. PRINCE2 — Wikipedia — https://en.wikipedia.org/wiki/PRINCE2
3. Project management triangle (iron triangle) — Wikipedia — https://en.wikipedia.org/wiki/Project_management_triangle
4. Project Management Institute — Wikipedia — https://en.wikipedia.org/wiki/Project_Management_Institute
5. Project Management Body of Knowledge — Wikipedia — https://en.wikipedia.org/wiki/Project_Management_Body_of_Knowledge
6. Business case — Wikipedia — https://en.wikipedia.org/wiki/Business_case
7. Phase-gate process (stage gates) — Wikipedia — https://en.wikipedia.org/wiki/Phase-gate_process
8. Scope creep — Wikipedia — https://en.wikipedia.org/wiki/Scope_creep
9. Data migration — Wikipedia — https://en.wikipedia.org/wiki/Data_migration
10. Electronic health record — Wikipedia — https://en.wikipedia.org/wiki/Electronic_health_record
11. HM Treasury — Wikipedia — https://en.wikipedia.org/wiki/HM_Treasury
12. *Managing Successful Projects with PRINCE2* (7th edition) — AXELOS / PeopleCert — https://www.peoplecert.org/browse-certifications/project-programme-and-portfolio-management/PRINCE-2-1005
13. *A Guide to the Project Management Body of Knowledge (PMBOK Guide)* — Project Management Institute — https://www.pmi.org/
14. *The Green Book* and *Guide to Developing the Project Business Case* (Five Case Model) — HM Treasury — https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-governent
15. Assurance and gateway review guidance for major projects — Infrastructure and Projects Authority, Cabinet Office — https://www.gov.uk/government/organisations/infrastructure-and-projects-authority
16. Clinical risk management standard DCB0160 — NHS England — https://digital.nhs.uk/services/clinical-safety
