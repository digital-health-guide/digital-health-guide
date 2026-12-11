# Teema 3.5 — Tarne elutsüklid

**Ühe lausega:** [tarne elutsükkel](https://en.wikipedia.org/wiki/Systems_development_life_cycle) on faaside ja otsustusväravate jada — avastus, alfa, beeta, käitus ja lõpuks kasutuselt kõrvaldamine —, mille kaudu digiteenus liigub, kusjuures kliiniline ohutus, teabehaldus ja kindluse andmine on põimitud igasse faasi, mitte lõppu külge poogitud.

## Miks see tervishoius ja hoolekandes oluline on

Elutsükkel on viis, kuidas organisatsioon muudab idee ohutuks töötavaks teenuseks ja lõpuks vastutustundlikult selle kasutuselt kõrvaldab. Tervishoius ja hoolekandes kannab iga üleminek seadusjärgset ja kliinilist kaalu: te ei saa kasutusele võtta süsteemi, mis puudutab patsiendihooldust, ilma kliinilise ohutuse juhtumita, ning te ei saa töödelda konfidentsiaalseid patsiendiandmeid ilma õigusliku aluse ja lõpetatud [andmekaitsealase mõjuhinnanguta](https://en.wikipedia.org/wiki/Privacy_impact_assessment) (DPIA). Elutsükkel, mis käsitleb neid projekti lõpu paberitööna, toodab teenuseid, mis on hilinenud, ohtlikud või mõlemat.

Panused on asümmeetrilised. Tarbijarakendus, mis väljastab vea, ärritab kasutajaid; jagatud hooldusloo viga võib näidata arstile vale patsiendi allergiaid. Seepärast põimib NHS GOV.UK faasimudeli *ja* kliinilise riskijuhtimise standardid DCB0129 ning DCB0160 samasse elutsüklisse. Elutsükli õigeks tegemine pole valitsemise viisakus — see on mehhanism, mille kaudu ohutus, õiglus ja avaliku raha eest saadav väärtus tegelikult tarnitakse, mitte pelgalt ei lubata.

Juhid vajavad elutsüklit ka seetõttu, et see teeb edasimineku *loetavaks*. Nimelised faasid ja väravad lasevad juhatusel näha, kus teenus asub, millised tõendid on olemas ja milline otsus on ees — asendades „see on peaaegu valmis“ udu kaitstava, etapiviisilise avaliku raha kohustumisega.

## Põhimõisted

**Faasimudel: avastus → alfa → beeta → käitus.** NHS-i ja GOV.UK teenusestandardid määratlevad neli faasi. **Avastus** (vt Teema 3.4 — Avastusetapid) mõistab probleemi. **Alfa** ehitab [ühekordseid prototüüpe](https://en.wikipedia.org/wiki/Software_prototyping), et testida, kas lahendus *võiks* töötada, ja põletada maha kõige riskantsemad eeldused. **Beeta** ehitab päris, esmalt privaatse, siis avaliku teenuse tootmistaristule, iteerides päris kasutajatega kasvavas mastaabis. **Käitus** (live) käitab teenust pidevas töös, iteerides endiselt, kuni see kasutuselt kõrvaldatakse. Faasid on riski vähendamise tõus: igaüks pühendab rohkem raha ja paljastab rohkem kasutajaid, õigustatuna eelmise faasi tõenditega.

**Pidev iteratsioon, mitte konveier.** Faasid ei ole ühesuunaline koskmudel. Beetas olev teenus võib raske funktsiooni jaoks naasta alfasse; töötav teenus iteerib pidevalt. Mudeli väärtus on selle *väravad*, mitte lubadus, et töö voolab ühes suunas.

**Agiilne, koskmudel ja hübriid.** *[Koskmudel](https://en.wikipedia.org/wiki/Waterfall_model)* fikseerib mahu ette ja liigub järjest — sobib ainult seal, kus nõuded on tõeliselt stabiilsed ja tuntavad (andmekeskuse migratsioon, kohustuslik regulatiivne muudatus). *[Agiilne](https://en.wikipedia.org/wiki/Agile_software_development)* tarnib väikeste sammudena, kontrollides ja kohandades — sobib kasutajale suunatud teenuste ebakindlusele. *Hübriid* on enamiku suurte tervishoiuprogrammide aus tegelikkus: agiilsed tootemeeskonnad, mis tegutsevad organisatsiooni ja selle regulaatorite nõutud verstaposti- ja rahastuskesta sees. Sobitage meetod ebakindlusega, mitte moega.

**Teenusehindamised ja standardite väravad.** Faaside vahelistel üleminekutel — eriti alfast beetasse ja enne avalikku käivitamist — seisavad NHS-i ja GOV.UK teenused silmitsi **teenusehindamisega**: sõltumatu paneel testib tööd Service Standardi punktide vastu (kasutajavajadus, ligipääsetavus, turvalisus, töökindlus, meeskond, tehnoloogiavalikud). Läbimine on värav rohkema raha kulutamiseks ja rohkemate kasutajate paljastamiseks. Hindamine on tõenduspõhine kolleegide ülevaatus, mitte tempel.

**Kliiniline ohutus ja teabehaldus elutsükli lõimedena.** DCB0129 (tootja/tarnija jaoks) ja DCB0160 (kasutusele võtva tervishoiu- või hoolekandeorganisatsiooni jaoks) nõuavad kliinilise riskijuhtimise süsteemi, **ohulogi** ja **kliinilise ohutuse juhtumi aruannet**, mille kiidab heaks nimeline, koolitatud kliinilise ohutuse ametnik (CSO). Teabehaldus nõuab õiguslikku alust, DPIA-d ja Caldicotti põhimõtete järgimist. Mõlemad on *lõimed*, mis kulgevad läbi avastuse, alfa, beeta ja käituse — mitte väravad lõpus.

**Kasutuselt kõrvaldamine.** Elutsüklil on lõpp. Teenuse ohutu kõrvaldamine — andmete migreerimine või arhiveerimine säilitusseaduse alusel, kasutajate ümbersuunamine, arstide teavitamine ja lugude säilitamine — on iseseisev faas ja üks kõige hooletusse jäetumaid.

## Head tavad

1. **Kasutage faase riski vähendamise väravatena, mitte kalendri verstapostidena.** Laske iga faasi otsusel olla „kas tõendeid on piisavalt, et õigustada järgmise raha ja kasutajate osa pühendamist?“ Faas, mis lõpeb sellepärast, et kuupäev saabus, mitte sellepärast, et tõendid on kohal, on värava mõtte vahele jätnud.

2. **Põimige kliiniline ohutus sisse alfast, mitte enne käitust.** Nimetage kliinilise ohutuse ametnik ja avage ohulogi niipea, kui lahenduse kuju on olemas. Alfas tuvastatud ohud on odavad välja kavandada; käiku minekul leitud ohud on käivitust blokeeriv kriis. Ohutusjuhtum küpseb teenuse kõrval, nii et DCB0129/0160 heakskiit on juba tehtud töö kokkuvõte, mitte kiirustav jooks.

3. **Alustage DPIA ja teabehalduse tööd avastuses ja hoidke see elavana.** Andmevood, õiguslik alus ja Caldicotti kaalutlused kujundavad arhitektuuri, seega tooge need esile, kuni arhitektuur on veel pehme. Pärast ehitust kirjutatud DPIA on dokumenteerimisharjutus; disaini kõrval kirjutatud DPIA vähendab tegelikult riski ja hoiab ära ümbertegemise.

4. **Automatiseerige tee tootmisse [CI/CD](https://en.wikipedia.org/wiki/CI/CD) ja [DevOpsiga](https://en.wikipedia.org/wiki/DevOps).** [Pidev integreerimine](https://en.wikipedia.org/wiki/Continuous_integration) ja [pidev tarne](https://en.wikipedia.org/wiki/Continuous_delivery) — automatiseeritud ehitus-, testimis- ja juurutustorujuhtmed — lasevad meeskonnal väljastada väikseid, tagasipööratavaid muudatusi ohutult ja sageli. Ohutuskriitilises valdkonnas on võime juurutada parandus minutitega ja puhtalt tagasi pöörata iseenesest ohutuskontroll. Siduge see seire, hoiatuste ja [infrastruktuur koodina](https://en.wikipedia.org/wiki/Infrastructure_as_code) lahendustega, et töötav teenus oleks [jälgitav](https://en.wikipedia.org/wiki/Observability_(software)) ja taastatav.

5. **Sobitage meetod ebakindlusega.** Kasutage agiilset seal, kus kasutajavajadused on ebakindlad ja avastus õpetab teile veel asju; aktsepteerige koskmudeli-laadset järjestust ainult seal, kus nõuded on tõeliselt fikseeritud ja muutuste risk madal. Olge sõnaselge hübriidi käitamise osas — agiilsed meeskonnad programmikesta sees —, mitte teeskleda, et üks meetod valitseb kõike, mis ei peta kedagi ja frustreerib kõiki.

6. **Käsitlege teenusehindamist disainivahendina, mitte eksamina.** Tooge kindlustamise, kliinilise ohutuse, turvalisuse ja ligipääsetavuse ülevaatajad kaasa *varakult* ja sageli, et ametlik hindamine kinnitaks teenust, mis on juba standardi järgi ehitatud. Meeskonnad, kes kohtuvad standardiga esimest korda nädal enne hindamist, kukuvad aeglaselt ja kallilt läbi; meeskonnad, kes selle omaks võtavad, läbivad selle kõrvalproduktina.

7. **Jätkake iteratsiooni käituses — ja ressursistage seda.** Teenus ei lakka meeskonda vajamast, kui see käiku läheb. Käitus on koht, kus päris kasutus paljastab viimased ebavõrdsused, haruldased, kuid tõsised kliinilised servajuhtumid ja ligipääsetavuse lüngad. Rahastage püsivat tootemeeskonda teenuse käitamisaja jooksul (vt Teema 5.0 — Tootepõhine töö); töötav teenus ilma meeskonnata on tehniline võlg, mis kuhjab kliinilist riski.

8. **Planeerige kasutuselt kõrvaldamist enne, kui seda vaja on.** Otsustage ehitamise ajal, kuidas teenus lõpuks kõrvaldatakse: andmete säilitamine ja migreerimine dokumendihalduse seaduse alusel, kasutajate ümbersuunamine, arstide teavitamine ning kliinilise ohutuse juhtumi ja auditijälje arhiveerimine. Planeerimata kõrvaldamine jätab andmed ja kasutajad hätta; planeeritud kõrvaldamine on kontrollitud, auditeeritav faas.

## Küsimused meeskonnaga arutamiseks

1. **Kas meie faasiväravaid juhivad tõesti tõendid või on neist vaikselt saanud plaani kuupäevad?**
   Avastus–alfa–beeta–käitus mudeli kogu väärtus on see, et iga üleminek pühendab rohkem raha ja paljastab rohkem kasutajaid ainult siis, kui eelmise faasi tõendid seda õigustavad; hetkel, kui värav tulistab, sest kvartal lõppes, mitte sest tõendid on kohal, lakkab tõus riski vähendamast ja muutub „koskmudeliks agiilses kostüümis“. See küsimus palub meeskonnal ausalt vaadata oma viimaseid üleminekuid ja küsida, mis oleks juhtunud, kui tõendid oleksid öelnud „veel mitte“ — kas oli ruumi oodata, saata beeta raske funktsiooni jaoks tagasi alfasse või oli käiku minemise kuupäev poliitiliselt liigutamatu? Arutamist väärt pinge on organisatsiooni vajaduse vahel loetavate, juhatuse ajastatud verstapostide järele ja tegelikkuse vahel, et ohutud teenused liiguvad tõendite tempos, ning hübriidtarne elab just selles hõõrdumises. Konkreetsed nurgad hõlmavad järgmise värava juures oleva konkreetse otsuse ja tõendi nimetamist, kontrollimist, kas „sprindid“ tegelikult muudavad mahtu või jälgivad lihtsalt fikseeritud plaani, ning küsimist, kellel on volitus väravat edasi lükata ilma karjääririskita. Hea vastus suudab osutada päris juhtumile, kus tõendid muutsid plaani, ja suudab sõnastada, millised tõendid õigustaksid — või blokeeriksid — järgmise avaliku raha ja kasutajate pühendamise.

2. **Kas kliiniline ohutus ja teabehaldus on elavad lõimed läbi iga faasi või paberitöö, mille kavatseme lõpetada enne käitust?**
   Tervishoius ja hoolekandes ei ole DPIA ja DCB0129/0160 kliiniline riskitöö projekti lõpu heakskiidud, vaid lõimed, mis peavad kujundama arhitektuuri ja disaini alfast alates, sest varakult välja kavandatud oht on odav, samas kui käiku minekul avastatud oht on käivitust blokeeriv kriis — või veelgi hullem, surve ohutusjuhtum läbi lasta. See küsimus toob esile, kas nimeline, koolitatud kliinilise ohutuse ametnik ja avatud ohulogi on olemas niipea, kui lahenduse kuju ilmneb, ning kas DPIA ja õigusliku aluse analüüs algas avastuses, kui andmevood olid veel piisavalt pehmed muutmiseks. Arutamist väärt kompromiss on selle pideva tegemise tajutav koormus versus tagantjärele paikamise palju suurem hind ja kliiniline risk, eriti väiksemate meeskondade või iduettevõtete puhul, kus regulaator pole veel jälgimas, kuid DCB0129 kohustus kehtib tootja suhtes sõltumata. Mõelge konkreetsetele tõenditele: kas ohulogi näitab alfas leitud ja leevendatud ohte, kas ohutusjuhtum loeb kui juba tehtud töö kokkuvõte ja kas DPIA on jälgitav päris disainiotsusteni? Aus vastus eristab meeskonda, kes küpsetab oma ohutusjuhtumit teenuse kõrval, sellest, kes suundub dokumenteerimiskiirustamisele kuu enne käivitamist.

3. **Kuidas seda teenust käituses käitatakse ja lõpuks kõrvaldatakse — ja kes on selleks rahastatud?**
   Elutsüklitel on pikk saba, mida organisatsioonid rutiinselt alarahastavad: käitus on koht, kus päris kasutus paljastab viimased ebavõrdsused, haruldased, kuid tõsised kliinilised servajuhtumid ja ligipääsetavuse lüngad, ning see vajab püsivat tootemeeskonda, seiret ja kiiret, tagasipööratavat juurutamist, mitte meeskonda, mis laiali läheb käiku minekul, jättes teenuse mädanema ja vaikselt kliinilist riski kuhjama. Sama hooletusse jäetud on kasutuselt kõrvaldamine — teenuse kõrvaldamine dokumendisäilitusseaduse alusel, andmete migreerimine või arhiveerimine, kasutajate ümbersuunamine, arstide teavitamine ning ohulogi ja auditijälje säilitamine —, mis on riikliku süsteemi puhul iseseisev suur programm, mitte tagantjärele mõte, kui asendus saabub. Arutamist väärt pinge on iga-aastased rahastustsüklid ja surve kuulutada projekt käivitamisel „valmis“ versus ohutu teenuse tegelikult nõutav kogu eluea omand. Kasulikud nurgad hõlmavad seda, kas CI/CD torujuhet seire ja kiire tagasipööramisega käsitletakse elava ohutuskontrollina, kas valve- ja iteratsioonieelarve elab üle käiku minemise tähistamise ning kas väljumisplaan kirjutati ehitamise ajal, mitte ei improviseeritud paanikas. Hea vastus nimetab, kes teenust selle käitamisaja jooksul omab, ja kirjeldab kontrollitud, auditeeritavat kõrvaldamist, mitte lootust, et keegi hiljem selle eest hoolitseb.

4. **Millal laskime viimati prototüübi ebaõnnestumisel end peatada — ja kas me ehitame ikka asju äraviskamiseks?**
   Alfa on olemas kõige riskantsemate eelduste odavaks põletamiseks, mis tähendab, et ebaõnnestuv ühekordne prototüüp on oma töö teinud: see on ostnud kalli õppetunni enne, kui tootmisraha ja päris patsiendid olid pühendatud. See küsimus uurib, kas meeskond tõesti käsitleb alfat ühekordse õppimisena või on vaikselt libisenud oma esimest prototüüpi lõpptooteks lihvima, sest koodi hävitamine tundub raiskamisena — põhjendamatu kulu lõks, mis muudab riski vähendamise faasi kalliks pimesi tehtud pühendumiseks. Pinge, mida esile tuua, on surve „midagi näidata“ ja iga kirjutatud rida taaskasutada versus distsipliin tõestada, et lahendus *võiks* töötada, enne kui päris asi ehitatakse tootmistaristule. Konkreetsed nurgad hõlmavad küsimist, milliseid eeldusi viimane alfa tegelikult testis, kas ühtki prototüüpi on kunagi tõendite põhjal hüljatud ja kas privaatbeeta ehitus taaskasutas ühekordset koodi, mis oleks tulnud tootmisstandardile ümber kirjutada. Aus vastus suudab osutada konkreetsele eeldusele, mille prototüüp tappis või kinnitas, ning suudab eristada õppeartefakte, mida meeskond oli valmis kõrvale heitma, kinnitatud koodist, mida see nüüd käituses käitab.

5. **Kas käitame üht ausat hübriidi või mitut maskeeritud meetodit, mis vaikselt üksteisele vastu räägivad?**
   Enamik suuri tervishoiuprogramme on tõeliselt hübriidsed — agiilsed tootemeeskonnad organisatsiooni ja selle regulaatorite nõutud verstaposti- ja rahastuskesta sees — ning ebaõnnestumine pole hübriid ise, vaid teeskemine, et see on puhas agiilne või puhas koskmudel, nii et kaks loogikat põrkuvad haldamata igal väraval. See küsimus palub meeskonnal nimetada, kus fikseeritud, järjestatud kohustused tegelikult asuvad (rahastustranšid, regulatiivsed verstapostid, integratsiooni külmutused) ja kus toimub tõeline iteratsioon, mitte lasta „agiilsel“ ja „plaanil“ kumbki kogu programmi enda omaks nõuda ja kõiki frustreerida. Arutamist väärt kompromiss on organisatsiooni õigustatud vajadus ennustatavate verstapostide ja auditeeritava kulutuse järele versus tarnemeeskonna vajadus muuta mahtu tõendite alusel ning aus käik on teha õmblused sõnaselgeks, et mõlemat saaks ümber planeerida. Kasulikud nurgad hõlmavad seda, kas tööde nimekirja ümberprioriseerimine kunagi programmiplaaniga kokkupuudet üle elab, kas tarnijad on lepinguga seotud fikseeritud mahule, samal ajal kui neilt palutakse iteratiivselt töötada, ja kas aruandlus, mida juhatus näeb, vastab sellele, kuidas töö tegelikult tehakse. Hea vastus kirjeldab tahtlikult kavandatud hübriidi nimeliste fikseeritud punktide ja nimeliste paindlike ruumidega, mitte segadust, kus meetodit nõutakse näo pärast.

6. **Kui hästi me teame, mida töötav teenus oma kasutajatega praegu teeb — ja kas märkaksime kahju enne, kui nad sellest teatavad?**
   Töötav terviseteenus on nii ohutu kui selle jälgitavus: seire, hoiatused ja kliinilise ohutuse instinktid, mis muudavad mõõdiku ohuks, tähendavad vahet, kas püüate aegunud andmete vea kinni minutitega või saate sellest teada intsidendiaruandest nädalaid hiljem. See küsimus uurib, kas meeskond näeb teenust tootmises — veamäärad, integratsiooni tõrked, ligipääsetavuse loobumine, õigluse lüngad, mis ilmnevad ainult päris kasutuses — ja kas keegi vaatab töölaudu kliinilist riski silmas pidades, mitte ainult taristu tööaega. Pinge on korraliku jälgitavuse ja valve hind ja distsipliin versus vaikne eeldus, et „uudiste puudumine on hea uudis“, kui teenus on käiku läinud, mis ongi see, kuidas vaikne kahju ohutuskriitilises valdkonnas kuhjub. Konkreetsed nurgad hõlmavad seda, kas ohulogi uuendatakse elavatest intsidentidest, kas hoiatused vastavad kliinilisele mõjule, mitte ainult serveri tervisele, ja kas halba väljalaset saab tuvastada ja tagasi pöörata enne, kui see jõuab paljude patsientideni. Aus vastus kirjeldab konkreetseid signaale, mida meeskond jälgib, päris intsidenti, mille seire tabas (või märkamata jättis), ja kuidas elavad tõendid toidavad järgmist iteratsiooni.

## Praktikas: näide tervishoiust ja hoolekandest

Kogukonna NHS-i haiglaühendus asendab pärand paberi- ja arvutustabelisüsteemi ringkonnaõdede külastuste ajastamiseks. Avastusest tulles (Teema 3.4) siseneb meeskond **alfasse** ja ehitab kaks ühekordset prototüüpi kõige riskantsemate eelduste testimiseks: et õed kasutavad patsientide kodudes telefoni ja et ajakava saab integreerida elektroonilise patsiendilooga. Kliinilise ohutuse ametnik määratakse alfa esimesel päeval ja ta avab ohulogi; varajane oht — aegunud ajakava, mis näitab külastust, mille kolleeg on juba lõpetanud — ajendab disainiotsust näidata reaalajas sünkroonimise olekut. Avastuses alustatud DPIA tõstab esile, et üksikute töötajate asukohaandmed vajavad määratletud õiguslikku alust ja säilituspiiri.

**Alfast beetasse** teenusehindamisel uurib sõltumatu paneel ligipääsetavust (nägemispuudega õed), turvalisust ja meeskonna arutluskäiku. Teenus läbib tegevustega. **Privaatbeetas** kasutavad kümme õde päris süsteemi tootmistaristul; CI/CD torujuhe lubab meeskonnal iga päev väljastada ja halva väljalaske alla kümne minutiga tagasi pöörata. Kasutus paljastab õigluse probleemi — agentuuri töötajad ilma haiglaühenduse seadmeteta —, mis viib brauseripõhise varulahenduseni. **Avalik beeta** skaleerub kolmele piirkonnale; kliinilise ohutuse juhtumi aruanne lõpetatakse ja kiidetakse DCB0160 alusel heaks enne laiemat kasutuselevõttu.

Teenus läheb **käitusse** püsiva tootemeeskonna, seiretöölaudade ja valverotatsiooniga. Kaheksateist kuud hiljem, kui haiglaühendus võtab kasutusele piirkondliku platvormi, **kõrvaldatakse** ajakava plaanipäraselt: andmed migreeritakse säilitusgraafiku alusel, õed koolitatakse ümber ja suunatakse ümber ning ohulogi ja ohutusjuhtum arhiveeritakse auditiks. Iga üleminek oli tõenditega toetatud otsus, mitte kuupäev Gantti diagrammil.

## Sektorivaated

### Iduettevõte

Iduettevõtte elutsükkel on tihendatud ja suuresti ise juhitud: sõltumatut teenusehindamise paneeli pole, seega peab alfa–beeta–käitus väravate distsipliin olema ise kehtestatud või see variseb kokku „väljastame pidevalt ja loodame“. Eelis on, et väike meeskond saab käitada tõelist CI/CD-d esimesest päevast ja iteerida kiiremini kui ükski suur organ. Oht on vaikselt kliinilise ohutuse ja DPIA lõimed maha jätta, sest regulaator pole veel jälgimas — saatuslik viga tervishoius, kus DCB0129 kohustused kehtivad tootja suhtes sõltumata ettevõtte suurusest ning üks haldamata oht võib lõpetada nii toote kui ka ettevõtte. Iduettevõtted peaksid võtma omaks faasimudeli kavatsuse — tõendid enne paljastamist — isegi ilma tseremooniata, nimetades kliinilise ohutuse ametniku (sageli osakoormusega) niipea, kui lahenduse kuju on olemas.

### Väikeettevõte

Väljakujunenud väike teenuseosutaja — perearstipraksis, kogukonnaapteek, hooldekodu või ühe asukohaga kliinik — kohtab elutsüklit tavaliselt *kasutuselevõtjana*, mitte ehitajana: ta hangib või seadistab tarnija süsteemi, seega langevad DCB0160 kasutuselevõtu heakskiit ja kohalik DPIA temale isegi ilma majasisese digimeeskonnata. Faasid kehtivad endiselt, kuid tihendatult ja allhankena: „alfa“ on jälgitud pilooti mõne päris patsiendiga, „beeta“ on etapiviisiline kasutuselevõtt kogu praksises ja käitus on igapäevatöö, kus tarnija uuendused saabuvad pidevalt ja suuresti praksise kontrollist väljaspool. Organisatsioon peab nimetama kliinilise ohutuse ametniku (sageli kliiniline partner, kes võtab rolli oma igapäevatöö kõrvale) ja pidama ohulogi selle kohta, kuidas süsteemi kohapeal *kasutatakse*, sest tootja DCB0129 töö ei hõlma kasutuselevõtu konkreetseid riske. Napi raha ja eraldi IT puudumisega on realistlik distsipliin toetuda tarnija kindlustamisele, omades samal ajal vähesed otsused, mida saab teha ainult kohalik teadmine — kes on koolitatud, mis on varulahendus, kui süsteem on maas, ja kuidas patsiendiandmed selles konkreetses keskkonnas voolavad.

### Suurorganisatsioon

NHS-i haiglaühendus või suur tarnija käitab elutsüklit kõige täielikumal, kõige kindlustatumal kujul: ametlikud teenusehindamised, nimeline kliinilise ohutuse ametnik, DCB0160 kasutuselevõtu heakskiit, muudatuste nõuandekogud ja iga-aastane rahastustsükkel, mille sisse agiilne töö peab mahtuma. Iseloomulik väljakutse on hübriid — agiilsed tarnemeeskonnad, mis tegutsevad organisatsiooni ja selle auditeerijate nõutud programmi- ja verstapostikesta sees — ning klassikaline ebaõnnestumine on „koskmudel agiilses kostüümis“, kus väravad muutuvad vaikselt kalendrikuupäevadeks. Suurorganisatsioonidel on ressursid teha CI/CD-d, jälgitavust ja püsivaid tootemeeskondi korralikult, kuid organisatsiooniline inerts ja pärandintegratsioon aeglustavad sageli juurutamist roomamiseni. Vastutus on lai ja plahvatusraadius suur, seega pole etapiviisiline tõus privaatbeetast käitusse valikuline ettevaatlikkus, vaid oluline riskikontroll.

### Avalik sektor

Riiklik asutus tarnib täieliku Service Standardi, avaldatud teenusehindamiste, kulukontrollide ja parlamentaarse kontrolli all, seega on iga faasivärav ka avaliku vastutuse punkt. Elutsüklid on siin pikad ja paljastatus tohutu — töötav NHS-i-ülene teenus võib puudutada miljoneid —, mis tõstab panuseid etapiviisilise tõusu, kliinilise ohutuse kindlustamise ja asendatavate pärandsüsteemide kasutuselt kõrvaldamise osas. Hankereeglid ja mitmeaastased rahastussaldod kujundavad, mida „agiilne“ praktikas tähendada saab, ning riikliku süsteemi kõrvaldamine (selle aastakümnete dokumentide ja seadusjärgsete säilituskohustustega) on iseseisev suur programm. Kompromiss on kindlustamine versus kiirus: valitsuse tarne on tugevalt väravatega, mis kaitseb ohutust ja avalikku raha, kuid nõuab tahtlikku pingutust, et hoida meeskondi iteratsioonis, mitte tagasi suure ettedisaini juurde libisemas.

## Levinud ebaõnnestumise mustrid

- **Koskmudel agiilses kostüümis.** Meeskond käitab „sprinte“, kuid maht, kuupäevad ja disain olid kõik ette fikseeritud; iteratsioon on teater. Vastumeede: laske iga värava tõenditel plaani tõeliselt muuta.
- **Ohutus ja teabehaldus lõppu külge poogitud.** Kliinilise ohutuse juhtum ja DPIA kirjutatakse kuu enne käiku minekut, blokeerides käivituse või veelgi hullem, lastakse surve all läbi. Vastumeede: avage ohulogi ja DPIA alfas ja küpsetage neid pidevalt.
- **Suure pauguga käivitus.** Teenus jätab privaat-/avaliku beeta vahele ja läheb otse täielikku kasutuselevõttu, paljastades kõik kasutajad tõestamata tarkvarale. Vastumeede: kasutage etapiviisilist tõusu; kasvatage paljastatust tõenditega.
- **Hüljatud käituse teenus.** Tarnemeeskond laiali läheb käiku minekul; teenus mädaneb ja kliiniline risk kuhjub vaikselt. Vastumeede: rahastage püsivat tootemeeskonda käitamisajaks.
- **Hindamiseks tuupimine.** Standardeid eiratakse, kuni hindamine ähvardab, siis täidetakse pealiskaudselt. Vastumeede: kaasake kindlustamise ja kliinilised ülevaatajad pidevalt.
- **Väljumisplaani puudumine.** Teenus kõrvaldatakse paanikas, kui asendus saabub, jättes andmed ja kasutajad hätta. Vastumeede: planeerige kasutuselt kõrvaldamist esmaklassilise faasina.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Faasidistsipliin | Juhuslik; faase jäetakse vahele või nimetatakse ümber | Faasid nimetatud, kuid väravad kalendripõhised | Tõenduspõhised väravad juhivad kulutust ja paljastatust | Värava otsuseid jälgitakse määratletud kriteeriumide vastu; kulutust ja paljastatust raporteeritakse ja kinnitatakse | Portfelli ülene etapiviisiline rahastus; nõrgad teenused peatatakse varakult |
| Meetodi sobivus | Üks meetod sunnitud kogu tööle | Agiilset kasutatakse, kuid jäiga fikseeritud mahu sees | Meetod sobitatud ebakindlusega; hübriid tehtud sõnaselgeks | Meetodi sobivust vaadatakse üle tarnemõõdikute vastu; hübriidi õmblusi juhitakse ja mõõdetakse | Meeskonnad painutavad meetodit pidevalt, kui ebakindlus muutub |
| Kliiniline ohutus ja teabehaldus | Käsitletakse pärast ehitust, kui üldse | Tõstatatud hilja; CSO/DPIA käivituse kiirustamine | Ohulogi, ohutusjuhtum, DPIA hoitakse alfast alates | Ohte ja teabehalduse kontrolle jälgitakse KPI-dega ja kinnitatakse sihtide vastu | Ohutuse ja teabehalduse tõendid kujundavad disaini; heakskiit on rutiin |
| CI/CD ja käitamine | Käsitsi, harvad, riskantsed juurutused | Mõningane automatiseerimine; aeglased, kardetud väljalasked | Automatiseeritud torujuhe, seire, kiire tagasipööramine | Juurutuse ja töökindluse mõõdikuid (DORA) jälgitakse ja juhitakse sihtideni | Pidev tarne ohutuskontrollina; tugev jälgitavus |
| Käitus ja kõrvaldamine | Püsivat meeskonda ega väljumisplaani pole | Meeskond hoitud juhuslikult; kõrvaldamine improviseeritud | Rahastatud tootemeeskond; kasutuselt kõrvaldamine planeeritud | Käituse tulemuslikkust ja kõrvaldamisvalmidust mõõdetakse ja juhitakse | Kogu eluea omand; kõrvaldamised kontrollitud ja auditeeritud |

## Kontrollnimekiri

- [ ] Teenusel on sõnaselge praegune faas (avastus / alfa / beeta / käitus) ja nimeline järgmine otsus.
- [ ] Faasiüleminekud põhinevad tõenditel, mitte kuupäevadel.
- [ ] Kliinilise ohutuse ametnik on määratud ja ohulogi (DCB0129/0160) on avatud alfast alates.
- [ ] DPIA ja õigusliku aluse hindamine (Caldicott, UK GDPR) algas avastuses ja on ajakohane.
- [ ] Tarnemeetod on sobitatud ebakindluse tasemega ja mis tahes hübriid on sõnaselge.
- [ ] Teenusehindamised on planeeritud ning kindlustamise/turvalisuse/ligipääsetavuse ülevaatajad kaasatud varakult.
- [ ] CI/CD torujuhe seire ja kiire tagasipööramisega on paigas enne avalikku beetat.
- [ ] Teenust paljastatakse kasutajatele etapiviisilises tõusus (privaatbeeta → avalik beeta → käitus), mitte suure pauguga.
- [ ] Püsiv tootemeeskond on rahastatud teenuse käitamisajaks (vt Teema 5.0).
- [ ] Kasutuselt kõrvaldamise plaan hõlmab andmete säilitamist/migreerimist, kasutajate ümbersuunamist ning ohutus- ja auditikirjete arhiveerimist.

## Peamised allikad

- GOV.UK Service Manual — agiilse projekti faasid (avastus, alfa, beeta, käitus) ja Government Service Standard.
- NHS England — NHS Service Standard ja NHS Digital Service Manual; NHS-i teenusehindamised.
- NHS England Digital — DCB0129 (Clinical Risk Management: its Application in the Manufacture of Health IT Systems) ja DCB0160 (its Application in the Deployment and Use of Health IT Systems).
- NHS England — digitaalse kliinilise ohutuse kindlustamine; kliinilise ohutuse ametniku roll, ohulogi ja kliinilise ohutuse juhtumi aruanne.
- NHS England — Digital Technology Assessment Criteria (DTAC).
- UK Caldicott Principles; Data Protection Act 2018 / UK GDPR ja andmekaitsealased mõjuhinnangud.
- NICE — Evidence Standards Framework for Digital Health Technologies.
- DevOpsi ja pideva tarne praktika (nt DORA võimekused: pidev integreerimine, juurutuse automatiseerimine, seire); GOV.UK Service Manual juhised pideva tarne ja teenuse käitamise kohta.

## Viited

1. Systems development life cycle — Wikipedia — https://en.wikipedia.org/wiki/Systems_development_life_cycle
2. Waterfall model — Wikipedia — https://en.wikipedia.org/wiki/Waterfall_model
3. Agile software development — Wikipedia — https://en.wikipedia.org/wiki/Agile_software_development
4. Software prototyping — Wikipedia — https://en.wikipedia.org/wiki/Software_prototyping
5. CI/CD — Wikipedia — https://en.wikipedia.org/wiki/CI/CD
6. Continuous integration — Wikipedia — https://en.wikipedia.org/wiki/Continuous_integration
7. Continuous delivery — Wikipedia — https://en.wikipedia.org/wiki/Continuous_delivery
8. DevOps — Wikipedia — https://en.wikipedia.org/wiki/DevOps
9. Infrastructure as Code — Wikipedia — https://en.wikipedia.org/wiki/Infrastructure_as_code
10. Observability (software) — Wikipedia — https://en.wikipedia.org/wiki/Observability_(software)
11. Privacy impact assessment (data protection impact assessment) — Wikipedia — https://en.wikipedia.org/wiki/Privacy_impact_assessment
12. Agile delivery: the phases of an agile project — Government Digital Service, GOV.UK Service Manual — https://www.gov.uk/service-manual/agile-delivery
13. NHS service standard and NHS digital service manual — NHS England — https://service-manual.nhs.uk/
14. Clinical risk management standards DCB0129 and DCB0160 — NHS England (Clinical Safety) — https://digital.nhs.uk/services/clinical-safety
15. DevOps Research and Assessment (DORA) capabilities — Google Cloud / DORA — https://dora.dev/
16. Continuous delivery — Jez Humble and David Farley — https://continuousdelivery.com/
17. Data protection impact assessments (DPIAs) — Information Commissioner's Office (ICO) — https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/
18. Evidence standards framework for digital health technologies — NICE — https://www.nice.org.uk/about/what-we-do/digital-health
