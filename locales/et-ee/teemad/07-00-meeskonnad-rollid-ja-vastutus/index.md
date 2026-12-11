# Teema 7.0 — Meeskonnastruktuurid, rollid ja vastutus

**Ühe lausega:** digitervise tarne õnnestub või ebaõnnestub selle järgi, kuidas te meeskondade vahel piire tõmbate ja kui selgelt te nimetate, kes mida teeb — seega struktureerige meeskonnad väärtuse kiireks ja ohutuks vooluks, komplekteerige need multidistsiplinaarselt ja tehke vastutused selgesõnaliseks.

## Miks see tervishoius ja hoolekandes oluline on

See, kuidas te oma meeskondi korraldate, muutub selleks, kuidas teie teenused käituvad. **[Conway seadus](https://en.wikipedia.org/wiki/Conway%27s_law)** — et süsteemi disain peegeldab seda ehitanud organisatsiooni suhtlusstruktuuri — ei ole tervishoius ja hoolekandes uudishimu; see on patsiendiohutuse risk. Killustatud meeskonnad toodavad killustatud hoolduslugusid, hapraid integratsioone ja üleandmisi, kus kliiniline risk peidab end.

NHS-is ja sotsiaalhoolekandes kulutate te ka avalikku raha ja kannate seadusjärgseid kohustusi: kliiniline ohutus DCB0129/DCB0160 all, teabehaldus UK GDPR-i ja konfidentsiaalsuse üldõigusliku kohustuse all ning ligipääsetavuskohustused. Neid kohustusi ei saa lõpus külge kruvida. Need peavad olema esindatud meeskonna *sees*, nimeliste inimestega, kellel on volitus ja aeg neid täita.

Tehke struktuur õigesti ja multidistsiplinaarsed meeskonnad tarnivad töötavat tarkvara, mida arstid usaldavad ja patsiendid saavad kasutada. Tehke see valesti ja te saate hõivatud spetsialiste, kes optimeerivad oma silo, samal ajal kui teenus tervikuna takerdub — klassikaline muster hilinenud, eelarvet ületavate ja vaikselt hüljatud digiprogrammide taga.

## Põhimõisted

**[Multidistsiplinaarsed meeskonnad](https://en.wikipedia.org/wiki/Interdisciplinarity) (MDT-d).** Digitarne meeskond peaks sisaldama iga distsipliini, mida on vaja teenuse kavandamiseks, ehitamiseks ja käitamiseks ilma pideva välise sõltuvuseta — toode, tarne, disain, uuring, inseneeria, andmed ning kliiniline ja valitsemise vaatenurk. See peegeldab kliinilise MDT kontseptsiooni, mida töötajad juba tunnevad: segatud ekspertiis, jagatud vastutus tulemuse eest.

**Team Topologies.** Mudel (Skelton ja Pais), mis taandab tõhusa meeskonnadisaini neljale põhitüübile ja kolmele suhtlusrežiimile, kõik *väärtuse kiire voo* teenistuses:

- **Vooga joondatud meeskond** — korraldatud ühe väärtusliku tööjoa (teenus, kasutajateekond, toode) ümber ja omab seda otsast lõpuni. See on vaikimisi meeskonnatüüp; enamik inimesi peaks olema ühes.
- **Platvormimeeskond** — pakub sisemisi iseteenindusvõimekusi (jagatud infrastruktuur, integratsioonimootor, sisselogimisteenus, jagatud hooldusloo API), et vooga joondatud meeskonnad saaksid kiiremini minna, leiutamata neid uuesti.
- **Võimaldav meeskond** — ajaliselt piiratud spetsialistide meeskond (nt kliiniline ohutus, ligipääsetavus, testiautomaatika), mis juhendab teisi võimekuse tõstmisel ja siis taandub.
- **Keeruka alamsüsteemi meeskond** — omab osa, mis vajab sügavaid eriteadmisi (riskiskoori algoritm, NHS Spine liides) ja mis ülekoormaks universaalset meeskonda.

Kolm **suhtlusrežiimi** reguleerivad, kuidas mis tahes kaks meeskonda omavahel suhtlevad: **koostöö** (tihe töö määratletud perioodi jooksul, suure ribalaiusega, taludes mõnda ebatõhusust avastamiseks), **X-teenusena** (üks meeskond tarbib teise võimekust minimaalse vaevaga, madala hõõrdumisega vaikeseade mastaabis) ja **hõlbustav** (üks meeskond aitab teisel õppida). Režiimi nimetamine ennetab ebaselgust, mis kasvatab viivitusi ja süüdistamist.

**[Kognitiivne koormus](https://en.wikipedia.org/wiki/Cognitive_load).** Meeskond saab oma peas hoida ainult nii palju. Team Topologies väidab, et peaksite piirama *valdkonda*, mida iga meeskond omab, sellega, mille üle see saab ohutult arutleda — otsustav põhimõte, kui valdkond on kliiniline.

**Conway seadus ja pöördne Conway manööver.** Kuna arhitektuur järgib organisatsiooni struktuuri — [sotsiotehnilise süsteemi](https://en.wikipedia.org/wiki/Sociotechnical_system) vaade, mis käsitleb meeskondi ja tehnoloogiat ühe disainina —, kujundage meeskondi tahtlikult nii, et need toodaksid soovitud arhitektuuri. Kui soovite modulaarset, koosvõimelist hooldusloo, ärge ehitage seda ühe monoliitse meeskonnaga.

## Head tavad

1. **Komplekteerige iga teenuse ümber täielik multidistsiplinaarne meeskond.** Lisage vähemalt tootejuht, tarnejuht, kasutajauurija, teenuse-/interaktsioonidisainer, insenerid ja andme-/analüütikavõimekus pluss nimeline kliinilise ohutuse ja teabehalduse sisend. Meeskond, kellelt puudub distsipliin, kas ootab kellegi teise või jätab selle töö vahele — ja vahelejäetud töö tervishoius on tavaliselt ohutus, ligipääsetavus või valitsemine.

2. **Tehke enamik meeskondi vooga joondatuks ja andke neile otsast lõpuni omand.** Korraldage kasutaja teekonna ümber (nt „ambulatoorne saatekiri“), mitte tehnoloogiakihi ümber (nt „andmebaasimeeskond“). Otsast lõpuni omand lühendab tagasisideahelaid ja peatab üleandmislüngad, kus kliiniline risk kuhjub.

3. **Ehitage platvormid toodetena, tarbitavatena teenusena.** Käsitlege oma integratsioonimootorit, identiteediteenust või jagatud hooldusloo API-t sisemise tootena oma meeskonna, teekaardi ja kasutajatega. Avaldage see „teenusena“, nii et vooga joondatud meeskonnad saavad ise teenindada, mitte esitada pileteid ja oodata.

4. **Kasutage võimaldavaid meeskondi napi ekspertiisi levitamiseks, mitte selle kokku kuhjamiseks.** Kliinilise ohutuse ametnikud, ligipääsetavuse spetsialistid ja turvainsenerid on haruldased. Rakendage neid, et juhendada tarnemeeskondi kõrgema standardini ja liikuge siis edasi, mitte muutuge püsivaks pudelikaelaks, mille taga iga meeskond järjekorras seisab.

5. **Nimetage iga roll ja selle otsustusõigused selgesõnaliselt.** Kasutage vastutusmudelit — [RACI](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix) (Responsible, Accountable, Consulted, Informed) või lihtsamat „otsustaja/nõustaja“ jaotust — otsuste jaoks, mis loevad: kliinilise ohutuse allkiri, käikuminek, teabehalduse heakskiit, kulu. Ebaselgus siin on koht, kus vastutus aurustub.

6. **Andke kliinilise ohutuse ametnikule päris volitus ja päris aeg.** DCB0129/0160 nõuavad nimelist, sobivalt koolitatud kliinilise ohutuse ametnikku, kes saab väljalaske peatada. Tehke roll meeskonnas selgesõnaliseks, kaitske selle aega ja veenduge, et see saab öelda ei — CSO ainult nime poolest on valitsemise ebaõnnestumine, mida intsident ära ootab.

7. **Hallake kognitiivset koormust valdkonna piiramise kaudu.** Kui meeskond omab liiga palju teenuseid või liiga keerukat kliinilist valdkonda, jagage see. Jälgige signaali: meeskond, kes ei suuda enam enesekindlalt selgitada oma enda muudatuse ohutusmõjusid, on ülekoormatud.

8. **Rakendage pöördne Conway manööver tahtlikult.** Tõmmake meeskonnapiirid vastavaks arhitektuurile ja koosvõimele, mida soovite — modulaarsed meeskonnad modulaarsete, standardipõhiste (nt [HL7 FHIR](https://en.wikipedia.org/wiki/Fast_Healthcare_Interoperability_Resources)) süsteemide jaoks. Ärge laske juhuslikul organisatsiooniskeemil teie hooldusloo enda eest kavandada.

## Küsimused meeskonnaga arutamiseks

1. **Kus meie praegune organisatsiooniskeem juba meie eest arhitektuuri kavandab — ja kas see on arhitektuur, mida me tegelikult tahame?**
   Conway seadus ei ole valikuline: olenemata meie meeskondade kujust hakkavad süsteemid seda peegeldama, nii et aus esimene käik on vaadata hooldusloo, integratsioone ja üleandmisi, mis meil juba on, ja küsida, milline meeskonnapiir iga õmbluse tootis. Tervishoiu- ja hoolekandekeskkonnas on need õmblused koht, kus kliiniline risk peidab end — killustatud kirje, habras Spine liides, ohutusjuhtum, mida ükski üksik meeskond ei oma —, seega on see patsiendiohutuse vestlus, mitte esteetiline. Arutelu pinge on selles, et meeskonnapiiride ümberjoonistamine soovitud arhitektuuri saamiseks (pöördne Conway manööver) on häiriv, ähvardab väljakujunenud võimukohti ja läbib rahastus- ja liinijuhtimise struktuure, mida me ehk täielikult ei kontrolli. Kaaluge kahe-kolme kõige valusama integratsiooni kaardistamist tagasi meeskondadeni, mis iga otsa omavad, ja küsige, kas vooga joondatud piir oleks üleandmise täielikult eemaldanud. Hea vastus nimetab vähemalt ühe konkreetse piiri, mida te liigutaksite, on aus selles, kes vastu seisaks ja miks, ning eristab muudatusi, mis väärivad häiret, neist, kus teenusena liides parandaks hõõrdumise odavamalt.

2. **Kas meie napid spetsialistid — kliiniline ohutus, teabehaldus, ligipääsetavus — asuvad meeskondades päris volitusega või on need välised väravad, mille taga kõik järjekorras seisavad?**
   Iga selle perekonna teenus kannab seadusjärgseid kohustusi (DCB0129/0160 kliiniline ohutus, UK GDPR ja konfidentsiaalsuse üldõiguslik kohustus, ligipääsetavusseadus), mida ei saa lõpus külge kruvida, ometi on need võimekused haruldased ja kallid, mis tõmbab organisatsioone neid tsentraalselt kokku kuhjama. Kompromiss on tõeline: põimige kliinilise ohutuse ametnik igasse meeskonda ja te laotate õhukese ekspertiisi laiali, kuni see lahjeneb; tsentraliseerige see ja te loote kangelasliku pudelikaela, kus üks inimene on Consulted kõige juures ja iga väljalase ootab. Võimaldava meeskonna muster — ajaliselt piiratud spetsialistid, kes juhendavad meeskondi oma ohuseminare läbi viima ja siis taanduvad — on pakutud lahendus, kuid see töötab ainult siis, kui juhtkond kaitseb spetsialistide aega õpetamiseks, mitte tegemiseks. Vaadake ausalt oma väljalaskeajalugu: kui sageli libises käikuminek ühe nimelise isiku ootamisel ja kas sellel isikul oli volitus ja kaitstud aeg ohutult ei öelda? Tugev vastus vaatab nappusele otse silma, valib tahtliku positsiooni põimi-vs.-võimalda iga kohustuse puhul ja nimetab konkreetse volituse (võimu väljalase peatada), mida ei tohi kunagi lahjendada, olenemata sellest, kuidas te võimekuse laiali jagate.

3. **Kuidas me teaksime, et meeskond on võtnud rohkem kognitiivset koormust, kui see ohutult kanda suudab — ja mida me selle vastu tegelikult teeksime?**
   Kognitiivne koormus on ohutu tarne vaikne regulaator: meeskond saab arutleda ainult nii palju kliinilise valdkonna ja teenuste üle, enne kui selle enesekindlus oma muudatuste ohutusmõjudes hakkab erodeeruma, ja tervishoius on see erosioon nähtamatu, kuni intsident selle paljastab. Raskus on selles, et ülekoormus ei teata harva endast — see näeb välja veidi aeglasema tarne, rohkemate defektide, rohkemate „las ma kontrollin kellegagi“ kujul ning surve all olevad meeskonnad kipuvad seda neelama, mitte märku andma, eriti kui meeskonna jagamine on poliitiliselt kallis või peade arv külmutatud. Arutage, millised oleksid teie varase hoiatuse signaalid (meeskond, kes ei suuda enam enesekindlalt selgitada oma väljalaske ohutusjuhtumit, on tugev) ja kas teil on täna mingit mehhanismi, mis tooks ülekoormuse esile enne, kui tarne nähtavalt seiskub. Kaaluge ka vastupidist survet: meeskondade jagamine loob uusi piire ja üleandmisi, nii et ravi võib taasluua esimese küsimuse killustumisriski. Aus vastus lepib kokku konkreetsetes, jälgitavates signaalides, mitte ebamäärases „me tunneksime“, nimetab, kellel on volitus meeskonna valdkonda piirata või seda jagada, ja tunnistab kompromissi koormuse leevendamise ja piiride paljunemise vahel.

4. **Milliseid meie jagatud võimekusi tuleks käitada platvormidena, mida tarbitakse teenusena, ja kas me tegelikult ressursseerime neid nii — või anname lihtsalt pileti järjekorrale uue nime?**
   Platvormimeeskonna lubadus on, et vooga joondatud meeskonnad teenindavad ise integratsioonimootorit, identiteediteenust või jagatud hooldusloo API-t, esitamata piletit ja ootamata, nii et kogu süsteem läheb kiiremini; ebaõnnestumine on millegi „platvormiks“ nimetamine, samal ajal kui see jääb alaressurssidega keskfunktsiooniks, mille taga kõik ikka järjekorras seisavad. Kompromiss on päris: võimekuse ehitamine tõelise sisemise tootena tähendab selle jaoks oma meeskonna, teekaardi, dokumentatsiooni ja kasutajate andmist, mis on tõsine investeering, mis konkureerib kasutajale suunatud funktsioonide tarnimisega, ja rahapiiratud NHS-i keskkonnas on seda investeeringut lihtne lõputult edasi lükata. Tervishoius ja hoolekandes on panused teravamad, sest jagatud võimekused on sageli ohutuskriitilised — isikuseose register, FHIR liidesed, auditijälg —, kus õhuke platvormimeeskond muutub ühe punkti tõrkeks iga selle peal oleva teenuse jaoks. Vaadake võimekusi, mille peale mitu meeskonda juba sõltub, ja küsige iga kohta, kas suhtlus on tõeliselt madala hõõrdumisega X-teenusena või varjatud koostöö peidetud ootamistega. Aus vastus nimetab, millised võimekused väärivad platvormiinvesteeringut praegu versus hiljem, on selge selles, kes neid rahastab ja komplekteerib, ning seisab vastu kiusatusele kuulutada platvormiks midagi, millel pole tootejuhti, teekaarti ega iseteenindustee.

5. **Kus me tugineme lepingulistele tarnijatele või laenatud töötajatele ja milliseid rolle peame majasiseselt hoidma, et jääda intelligentseks kliendiks, mitte õõnestatuks?**
   Suur osa digitarnest tervishoius ja hoolekandes on allhangitud ja tarnija võib tuua võimekust ja eriteadmisi kiiresti — kuid kui tootevastutus, tehniline kindlustus ja kliinilise ohutuse allkiri lahkuvad hoonest koos lepinguga, kaotab organisatsioon võime hinnata, mida talle müüakse, täpsustada, mida ta vajab, või tulemust ohutult omada. Pinge on kiiruse ja võimekuse vahel: töötajate laiendamine ja võtmed-kätte ehitused saavad midagi kiiresti käiku, kuid need võivad vaikselt erodeerida majasisest lihast, mis laseb teil tarnijat vastutusele võtta, ja need tarnivad sageli komponendikujulisi, üleandmisrikkaid struktuure, mitte vooga joondatud meeskondi, mis omavad tulemust. Selles valdkonnas koonduvad mittevaidlustatavad hoitud rollid ümber vastutuse, mida ei saa delegeerida — Senior Responsible Owner, kliinilise ohutuse ametnik, kes kirjutab alla käikuminekule, tootejuht, kes otsustab prioriteedid, ja piisav tehniline kindlustus, et kontrollida, mida tarnijad ehitavad. Uurige oma praegust tarnet ja küsige, milliseid võimekusi te ei saaks taastada, kui tarnija homme lahkuks. Hea vastus eristab tööd, mida on tõeliselt korras allhankida, intelligentse kliendi tuumast, mis peab jääma majasiseseks, nõuab lepingulistelt meeskondadelt tulemuse omandit, mitte tööjõurendi komplekteerimist, ning nimetab ohutuse ja valitsemise otsused, mis peavad alati toetuma teie enda vastutavatele inimestele.

6. **Kuidas me teame, et meie meeskonnastruktuur tegelikult toodab väärtuse kiiret ja ohutut voogu — ja mis paneks meid selle ümber joonistama?**
   Meeskonnadisain on vahend, mitte eesmärk: vooga joondatud meeskondade, platvormide ja nimetatud suhtlusrežiimide mõte on väärtuse kiirem, ohutum tarne, ometi instrumenteerivad organisatsioonid harva, kas struktuur seda tegelikult annab, nii et reorganiseerimised toimuvad poliitika ja intuitsiooni, mitte tõendite põhjal. Raskus on valida signaale, mis peegeldavad voogu ja ohutust ilma neid mängimata — toores kiirus või lugude punktide läbilaskevõime kutsub esile vale käitumise, samal ajal kui voo mõõdikud (ooteaeg ideest käiku, kasutuselevõtu sagedus, üleandmiste arv muudatuse kohta) ja ohutusnäitajad (kui kiiresti ohud suletakse, kas meeskonnad omavad oma ohutusjuhtumit) ütlevad teile rohkem selle kohta, kas piirid aitavad või kahjustavad. Stabiilsusega on päris pinge: pidev reorganiseerimine hävitab meeskonna püsivuse ja jagatud kognitiivse ruumi, mis teevad tarne ohutuks, nii et vajate enne piiride ümberjoonistamist kõrget lati ja selgeid käivitajaid. Arutage, millised tõendid ütleksid teile, et piir on vale — püsivad meeskondadevahelised ootamised, ohutusjuhtum, mida ükski üksik meeskond ei oma, platvorm, mida keegi ise ei teeninda — ja kes on volitatud selle põhjal tegutsema. Aus vastus kohustub väikese hulga voo- ja ohutussignaalide jälgimisele, mida te tegelikult vaatate, seab tahtliku läve, mis kaitseb meeskonna stabiilsust, ning nimetab käivitustingimused ja otsustaja mis tahes tulevase ümberkujundamise jaoks.

## Praktikas: näide tervishoiust ja hoolekandest

Integreeritud hooldussüsteem (ICS) juurutab **jagatud hooldusloo** üle ägedate juhtumite, kogukonna, vaimse tervise, esmatasandi ja sotsiaalhoolekande.

Instinkt on luua üks suur „jagatud hooldusloo meeskond“. Selle asemel rakendab ICS Team Topologiesit. **Platvormimeeskond** omab jagatud kirje tuuma: isikuseose registrit, FHIR API-sid ja integratsioonimootorit, avaldatuna iseteenindusvõimekustena. Mitu **vooga joondatud meeskonda** omavad igaüks päris kasutajateekonda selle peal — „vaata patsiendi kirjet EMO-s“, „sotsiaaltöötaja kaitsevaade“, „perearsti ravimite ühtlustamine“ — ja tarbivad platvormi teenusena. **Keeruka alamsüsteemi meeskond** omab tõenäosuslikku patsiendiseose algoritmi, kus vale seos on päris ohutusintsident. Kliinilise ohutuse ja ligipääsetavuse spetsialistide **võimaldav meeskond** rotatsioonib läbi vooga joondatud meeskondade, juhendades neid oma DCB0160 ohuseminare läbi viima, mitte tehes seda nende eest.

Igal meeskonnal on nimeline tootejuht, tarnejuht ja kliinilise ohutuse ametnik ning RACI teeb selgeks, et käikuminek on *vastutav* Senior Responsible Owneri ees, kuid *ei saa jätkuda* ilma CSO ja teabehalduse allkirjata. Kui EMO meeskond vajab uut andmevälja, on suhtlusrežiim selgesõnaline: X-teenusena platvormimeeskonnalt dokumenteeritud API taotluse kaudu, mitte kuuenädalane koostöö. Tarne on kiirem ja, otsustavalt, iga teekonna ohutusjuhtumit omab meeskond, mis seda tarnib.

## Sektorivaated

### Iduettevõte

Kümneliikmeline digitervise iduettevõte ei saa komplekteerida nelja eraldi meeskonnatüüpi — see *on* tavaliselt üks vooga joondatud meeskond, kus üks inimene kannab mitut mütsi (insener, kes viib läbi ka kasutajauuringut, kliinik-asutaja, kes on de facto kliinilise ohutuse ametnik). Prioriteet on hoida kogu meeskond ühes jagatud kognitiivses ruumis, et otsused oleksid kiired; ametlik RACI on liigne, kui kõik on samas ruumis. Päris risk on asutaja pudelikael: kliiniline ohutus ja teabehaldus toetuvad ühele hõivatud inimesele ning DCB0129/0160 kohustusi on lihtne edasi lükata. Kui ettevõte võidab oma esimese NHS-i lepingu, peaksid esimesed spetsialistide palkamised olema need, mis vähendavad selle värava riski — nimeline CSO ja teabehalduse juht — enne inseneride arvu skaleerimist.

### Väikeettevõte

Väljakujunenud väikesel teenuseosutajal — perearstipraksis, kogukonnaapteek, hooldekodu või ühe asukohaga kliinik — on päris patsiendid ja jätkuv tegevus, kuid harva pühendatud digi- või IT-meeskond, nii et „meeskonnatopoloogiat“ pole kavandada; praksise juht või kliiniline juht on tegelikult kogu tarnevõimekus päevatöö kõrval. Realistlik käik ei ole platvormi- ja võimaldavate meeskondade ehitamine, vaid vastutuste selgesõnaline nimetamine inimestele, kes teil juba on — kes on kliinilise ohutuse ametnik teie kasutatavate süsteemide jaoks, kes omab teabehaldust, kes kirjutab muudatusele alla —, isegi kui need on osalise tööajaga mütsid käputäiele töötajatele. Kuna kehtivad samad seadusjärgsed kohustused (DCB0129/0160, UK GDPR, ligipääsetavus) nagu suurel haiglaühendusel, on praktiline muster toetuda oma tarnijate ja ICS-i jagatud platvormidele ja võimaldavale toele, mitte neid uuesti leiutada, säilitades samal ajal piisavalt intelligentse kliendi võimekust tarnijate vastutusele võtmiseks. Suurim risk on ühe inimese pudelikael: kui ainus inimene, kes kliinilist süsteemi mõistab, lahkub, kaovad nii ohutus kui järjepidevus koos temaga, seega on RACI üleskirjutamine ja teise inimese ristkoolitus siin olulisem kui ükski ametlik meeskonnamudel.

### Suurorganisatsioon

Suurel NHS-i haiglaühendusel või terviketehnoloogia ettevõttel on vastupidine probleem: liiga palju meeskondi, tõmmatud pärandkomponendi- ja osakonnajoonte mööda, üleandmised kõikjal. Siin teenib tahtlik meeskonnadisaini mudel oma koha — komponendimeeskondade ümberkujundamine vooga joondatuteks, platvormimeeskondade püstitamine jagatud hooldusloo ja integratsioonivõimekuste jaoks ning võimaldavate meeskondade kasutamine napi kliinilise ohutuse ja ligipääsetavuse ekspertiisi levitamiseks. RACI ja selgesõnalised otsustusõigused muutuvad hädavajalikuks, sest sidusrühmade suur hulk teeb mitteametliku koordineerimise võimatuks. Pöördne Conway manööver on siin elav hoob: aastakümneid vana organisatsiooniskeem kujundab arhitektuuri juba, seega peavad juhid meeskonnapiire tahtlikult ümber joonistama, mitte laskma struktuuril hooldusloo enda eest kavandada.

### Avalik sektor

Riiklik asutus (NHS England, DHSC) või kohalik omavalitsus seab standardid, mille vastu teised töötajaid komplekteerivad — Government Digital and Data capability framework, Service Standard, DCB0129/0160 — ja vastutab parlamendi ja avalikkuse ees selle eest, kuidas raha meeskonna võimekust ostab. Struktuure kujundavad siin hanke- ja rahastusreeglid: suur osa tarnest on tarnijatele allhangitud, seega on olulised majasiseselt hoitavad rollid intelligentse kliendi omad (tootevastutus, tehniline kindlustus, kliinilise ohutuse allkiri), mis ennetavad võimekuse õõnestamist. Vastutus on ametlik ja auditeeritav — nimeline Senior Responsible Owner, avaldatud kulukontrollid, läbipaistvuskohustused —, seega on vastutusmudelid avaliku kirje küsimus, mitte valikuline hügieen. Iseloomulik risk on, et struktuur luustub püsivateks programmijuhatusteks ja väravateks, mis kägistavad voogu; vastukäik on hoida tarnijaid vooga joondatud, tulemust omavate meeskondade juures, mitte töötajate laienduse tööjõurendi juures.

## Levinud ebaõnnestumise mustrid

- **Komponendimeeskonna lõks.** Tehnoloogiakihi järgi jagatud meeskonnad („esiotsa meeskond“, „andmebaasimeeskond“) loovad igale funktsioonile üleandmisi ja ei oma ühtegi tulemust. Korraldage meeskonnad väärtuse voogude ümber.
- **Cargo-cult Spotify.** „Squadide, tribe'ide, chapterite, gildide“ kopeerimine siltidena ilma aluseks oleva autonoomia, joonduse ja platvormiinvesteeringuta. Spotify mudel oli ühe ettevõtte hetktõmmis ühel ajal — isegi Spotify liikus edasi. Laenake põhimõtteid, mitte organisatsiooniskeemi.
- **Kangelaslik pudelikael.** Üks CSO, üks arhitekt või üks teabehalduse juht kui Consulted kõige juures, nii et iga meeskond ootab. Muutke nad võimaldavaks võimekuseks, mis tõstab kõigi pädevust.
- **Valitsemine tagantjärele mõttena.** Kliiniline ohutus ja teabehaldus esindatud väliste väravatena, mitte põimitud meeskonnaliikmetena, nii et nende mured saabuvad liiga hilja, et neile odavalt tegutseda.
- **Piiramata meeskonnad.** Meeskond, mis jätkab teenuste neelamist, kuni keegi ei mõista tervikut. Kognitiivne ülekoormus ilmneb aeglustuva tarnena ja erodeeruva ohutusliku enesekindlusena.
- **Püsiv koostöö.** Kaks meeskonda „koostööd tegemas“ lõputult on tavaliselt puuduv piir. Piirake koostöö ajaga ja liikuge puhtale teenusena liidesele.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Meeskonna kuju | Jagatud tehnoloogiakomponendi järgi; üleandmised kõikjal | Mõned funktsioonideülesed meeskonnad, ikka sõltuvusrikkad | Vooga joondatud meeskonnad omavad teenuseid otsast lõpuni | Meeskonna kuju tervist jälgitakse voomõõdikute vastu; üleandmisi ja piire vaadatakse üle rütmiga | Meeskonnapiirid kujundavad arhitektuuri tahtlikult (pöördne Conway manööver) |
| Multidistsiplinaarne komplekteerimine | Rollid laenatud juhuslikult silodest | Põhirollid olemas, kliiniline/teabehaldus osalise tööajaga | Täielik MDT sh nimeline CSO volitusega | Komplekteerimise lünki mõõdetakse võimekuse algtaseme vastu ja ressursseeritakse aktiivselt sihini | Meeskonnad hindavad end ise ja täidavad võimekuse lüngad ennetavalt |
| Suhtluse selgus | Määratlemata; eskaleerimine suhete kaudu | Mõned protsessid, ikka piletijärjekorrad | Suhtlusrežiimid nimetatud iga sõltuvuse jaoks | Sõltuvuse hõõrdumist ja ooteaegu mõõdetakse; SLA-sid ja liideseid hallatakse sihtide vastu | Režiime vaadatakse üle ja arendatakse; madala hõõrdumisega platvormid domineerivad |
| Vastutused | Ebaselge, kes otsustab | RACI olemas paberil | RACI elav ja kasutatud peamiste otsuste jaoks | Otsuste läbilaskevõimet ja allkirja viivitusi jälgitakse; vastutust kinnitatakse auditi kaudu | Otsustusõigusi häälestatakse pidevalt viivituse vähendamiseks |
| Kognitiivne koormus | Ülekoormatud meeskonnad, ohutuse enesekindlus madal | Koormus tunnistatud, kuid mitte hallatud | Valdkonnad piiratud meeskonna võimekusega | Koormust kvantifitseeritakse selgesõnaliste lävedega ja valitsetakse hallatud mõõdikuna | Koormust jälgitakse aktiivselt; meeskonnad jagatakse enne ülekoormust |

## Kontrollnimekiri

- [ ] Igal teenusel on vooga joondatud meeskond, mis seda otsast lõpuni omab.
- [ ] Iga meeskond sisaldab või sellel on nimeline ligipääs tootele, tarnele, uuringule, disainile, inseneeriale, andmetele, kliinilisele ohutusele ja teabehaldusele.
- [ ] Nimeline, koolitatud kliinilise ohutuse ametnik meeskonna kohta kaitstud aja ja volitusega väljalase peatada.
- [ ] Jagatud võimekusi (integratsioon, identiteet, hooldusloo API-d) käitatakse sisemiste platvormidena, mida tarbitakse teenusena.
- [ ] Napid spetsialistid töötavad ajaliselt piiratud võimaldavate meeskondade kaudu, mitte püsivate pudelikaeltena.
- [ ] RACI (või samaväärne) on olemas kliinilise allkirja, käiku minemise, teabehalduse heakskiidu ja kulu jaoks ning seda tegelikult kasutatakse.
- [ ] Igal meeskondadevahelisel sõltuvusel on nimetatud suhtlusrežiim (koostöö / X-teenusena / hõlbustav).
- [ ] Meeskonna valdkonnad on piiratud hallatava kognitiivse koormusega; ülekoormatud meeskonnad jagatakse.
- [ ] Meeskonnapiirid valitakse tahtlikult soovitud arhitektuuri ja koosvõime tootmiseks.

## Peamised allikad

- Team Topologies — Matthew Skelton ja Manuel Pais (neli meeskonnatüüpi, kolm suhtlusrežiimi, kognitiivne koormus): teamtopologies.com
- NHS Digital Service Standard ja NHS Service Manual — multidistsiplinaarse meeskonna rollid ja töötamisviisid
- GOV.UK Service Manual (GDS) — „Set up a service team“ ja agiilse tarne juhised
- Government Digital and Data (varem DDaT) Profession Capability Framework — rollide määratlused: ddat-capability-framework.service.gov.uk
- Kliinilise riskijuhtimise standardid DCB0129 (tootmine) ja DCB0160 (kasutuselevõtt), NHS Digital — kliinilise ohutuse ametniku roll
- Conway seadus — Melvin Conway, „How Do Committees Invent?“ (1968)
- Spotify inseneerikultuur (Henrik Kniberg) — squadid/tribe'id/chapterid/gildid, loetuna kriitiliselt ühe ajapunkti mudelina

## Viited

1. Conway's law — Wikipedia — https://en.wikipedia.org/wiki/Conway%27s_law
2. Cognitive load — Wikipedia — https://en.wikipedia.org/wiki/Cognitive_load
3. Responsibility assignment matrix (RACI) — Wikipedia — https://en.wikipedia.org/wiki/Responsibility_assignment_matrix
4. Interdisciplinarity — Wikipedia — https://en.wikipedia.org/wiki/Interdisciplinarity
5. Sociotechnical system — Wikipedia — https://en.wikipedia.org/wiki/Sociotechnical_system
6. Fast Healthcare Interoperability Resources — Wikipedia — https://en.wikipedia.org/wiki/Fast_Healthcare_Interoperability_Resources
7. Team Topologies: Organizing Business and Technology Teams for Fast Flow — Matthew Skelton & Manuel Pais — https://teamtopologies.com
8. NHS Service Manual and NHS Digital Service Standard — NHS England — https://service-manual.nhs.uk
9. Service Manual — Government Digital Service (GDS), GOV.UK — https://www.gov.uk/service-manual
10. Government Digital and Data Profession Capability Framework — GOV.UK — https://ddat-capability-framework.service.gov.uk
11. Clinical risk management standards DCB0129 and DCB0160 — NHS England — https://digital.nhs.uk/services/clinical-safety
12. "How Do Committees Invent?" (1968) — Melvin E. Conway — http://www.melconway.com/Home/Committees_Paper.html

*Vt ka Teema 7.2 — Tööjõu planeerimine, Teema 7.3 — Tööjõustrateegia, Teema 7.5 — Inimeste ja organisatsiooni arendamine ning Teema 8.1 — Muudatuste juhtimine.*
