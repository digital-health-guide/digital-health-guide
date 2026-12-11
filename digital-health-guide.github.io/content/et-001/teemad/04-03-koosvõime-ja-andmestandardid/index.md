# Teema 4.3 — Koosvõime ja andmestandardid

**Tervishoius ja hoolekandes ei ole koosvõime tehniline peenus, vaid kliinilise ohutuse ja õigluse nõue: kui süsteemid ei suuda jagada õigeid andmeid, õiges vormis, ühemõttelise tähendusega, hoolduse osutamise kohas, saavad inimesed kahju ja ebavõrdsus võimendub.**

## Miks see tervishoius ja hoolekandes oluline on

Inimese hooldus toimub harva ühes kohas. Üks episood võib puudutada perearstipraksist, kiirabiteenistust, erakorralise meditsiini osakonda, haigla osakonda, kogukonnaõde, apteeki, hoolekandemeeskonda ja kodus olevat hooldajat. Igaüks neist hoiab osa kirjest. Kui neid osi ei saa ohutult ja kiiresti kokku tuua, teevad arstid otsuseid puuduva teabega: märkamata allergia, topeltmääratud ravim, tarbetult korratud test, kaitsmise märge, mis on meeskonnale, kes seda vajab, nähtamatu.

Koosvõime on see, mis muudab lahtiühendatud süsteemide kogumi millekski, mis käitub patsiendi vaatenurgast nagu ühtne teenus. See on integreeritud hoolduse all olev torustik. Kui see töötab, näeb ühe organisatsiooni arst, mida teine on salvestanud, ja võib usaldada, et see tähendab seda, mida ta arvab. Kui see tõrgub, on tõrge sageli vaikne, kuni keegi saab kahju.

See on ka õigluse küsimus. Inimesed kõige keerulisemate vajadustega — hapred vanemad täiskasvanud, need, kellel on mitu pikaajalist haigust, teenuste vahel liikuvad inimesed — on täpselt need, kelle andmed on kõige killustatumad. Halb koosvõime kahjustab seega kõige haavatavamaid kõige rohkem. Ja see on avaliku usalduse küsimus: inimesed eeldavad põhjendatult, et NHS jagab nende teavet juba mõistlikult, ning on pettunud, kui saavad teada, kui sageli see nii ei ole.

Lõpuks kaitseb koosvõime avalikku raha. Patenteeritud süsteemid, mis ei suuda andmeid vahetada, lukustavad organisatsioonid kallitesse, raskesti asendatavatesse lepingutesse ja sunnivad kuluka punkt-punkti integratsioonideni. Avatud standarditele ehitamine on viis, kuidas hoida võimalused lahti, hoida tarnijad ausana ja vältida sama probleemi lahendamise eest korduvalt maksmist.

## Põhimõisted

[Koosvõime](https://en.wikipedia.org/wiki/Interoperability) on erinevate süsteemide võime teavet vahetada ja seda kasutada. On kasulik eristada kahte kihti. Süntaktiline ehk tehniline koosvõime tähendab, et kaks süsteemi saavad sõnumit vahetada ja kumbki suudab selle struktuuri parsida — ümbrik saabub ja selle saab avada. [Semantiline koosvõime](https://en.wikipedia.org/wiki/Semantic_interoperability) tähendab, et vastuvõttev süsteem mõistab sisu tähendust samamoodi nagu saatja — et „penitsilliiniallergia“ kood tõlgendatakse mõlemal poolel identselt. Tehniline koosvõime ilma semantilise koosvõimeta on ohtlik: andmed voolavad, kuid tähendus kaob või väärastub.

Terviseandmeid vahetatakse standardite abil. [Health Level 7 (HL7)](https://en.wikipedia.org/wiki/Health_Level_7) on tervishoius kõige laialdasemalt kasutatav standardite perekond. Selle vanem HL7 versiooni 2 (v2) sõnumside, mis kasutab püstkriipsu ja katusemärgiga eraldatud teksti, toetab endiselt tohutul hulgal haiglasõnumeid ja teeb seda veel aastaid. Selle kaasaegne standard [HL7 Fast Healthcare Interoperability Resources (FHIR)](https://en.wikipedia.org/wiki/Fast_Healthcare_Interoperability_Resources) modelleerib kliinilist teavet „ressurssidena“, mida vahetatakse veebilaadsete [rakendusliideste (API-de)](https://en.wikipedia.org/wiki/API) kaudu, mis teeb sellega töötamise kaasaegsetele arendajatele palju lihtsamaks.

Sõnumi standardid ei piisa; vaja on ka standardseid sõnavarasid sisu jaoks. [SNOMED CT (Systematized Nomenclature of Medicine — Clinical Terms)](https://en.wikipedia.org/wiki/SNOMED_CT) on kliiniline terminoloogia, mis on kogu NHS-i hoolduses kohustuslik diagnooside, sümptomite, protseduuride ja muu salvestamiseks. NHS Dictionary of medicines and devices (dm+d) on ravimite ja meditsiiniseadmete standardne sõnavara ning toetab elektroonilist retseptide väljakirjutamist. [Rahvusvahelised haiguste klassifikatsioonid, 10. ja 11. redaktsioon (ICD-10 ja ICD-11)](https://en.wikipedia.org/wiki/ICD-11), mida haldab Maailma Terviseorganisatsioon, kasutatakse klassifitseerimiseks, statistikaks ja hüvitamiseks, mitte igapäevaseks kliiniliseks salvestamiseks. [openEHR](https://en.wikipedia.org/wiki/OpenEHR) on avatud spetsifikatsioon terviselooga ise struktureerimiseks jagatud, kliiniliselt juhitud „arhetüüpide“ kaudu ning seda kasutavad mõned organisatsioonid kliiniliste andmemudelite hoidmiseks sõltumatuna ühestki tarnijast.

Kaks täiendavat ideed on põhilised. [NHS Number](https://en.wikipedia.org/wiki/NHS_number) on ühine patsiendi identifikaator, mis laseb sama inimese kohta käivaid kirjeid organisatsioonide vahel usaldusväärselt siduda; ilma jagatud identifikaatorita on sobitamine aimamine. Ja [Integrating the Healthcare Enterprise (IHE)](https://en.wikipedia.org/wiki/Integrating_the_Healthcare_Enterprise) avaldab „profiile“, mis täpsustavad, kuidas olemasolevaid standardeid konkreetsete probleemide, nagu dokumentide jagamine, lahendamiseks kombineerida, nii et erinevad tarnijad rakendavad neid samamoodi.

Selle kõige all on strateegiline valik. [Avatud standarditele](https://en.wikipedia.org/wiki/Open_standard) ehitamine avaldatud, korduvkasutatavate API-dega hoiab turu konkurentsivõimelisena ja teie andmed teisaldatavatena. Patenteeritud liidestele toetumine tekitab [tarnijaga lukustumise](https://en.wikipedia.org/wiki/Vendor_lock-in), kus tarnija vahetamine muutub nii kulukaks, et te tegelikult ei saa. Ükski neist ei anna aga väärtust ilma [andmekvaliteedita](https://en.wikipedia.org/wiki/Data_quality): täpsed, täielikud, õigeaegsed, järjepidevalt kodeeritud andmed on koosvõime eeltingimus, mitte tagantjärele mõte.

## Head tavad

1. **Eristage semantilist ja tehnilist koosvõimet ning kavandage mõlema jaoks.** On lihtne tähistada, et sõnum voolab nüüd kahe süsteemi vahel, ja jätta märkamata, et vastuvõttev arst ei saa selle tähendusele ohutult toetuda. Küsige alati: kas teine pool tõlgendab neid koode, ühikuid ja eitusi täpselt nii nagu meie? Investeerige jagatud terminoloogiatesse (SNOMED CT, dm+d) ja väärtuskomplektidesse, mitte ainult sõnumivormingutesse, sest õigesti edastatud, kuid valesti mõistetud allergia on ohtlikum kui sõnumi puudumine.

2. **Ehitage avatud standarditele ja taaskasutage platvorme, mitte leiutage uuesti.** Võtke omaks laialdaselt toetatud printsiip: ehitage avatud standarditele ning taaskasutage olemasolevaid riiklikke platvorme ja teenuseid enne oma ehitamist. NHS-is tähendab see HL7 FHIR API-de eelistamist, NHS Numberi kasutamist identifikaatorina ja ühendamist riiklike teenustega, nagu Spine, GP Connect ja jagatud hooldusloo, mitte bespoke punkt-punkti linkide loomist. Taaskasutus vähendab kulu, jagab hoolduskoormust ja tähendab, et teie andmed saavad liikuda.

3. **Tehke NHS Number läbiräägitamatuks igas kirjes ja sõnumis.** Usaldusväärne kirjete sidumine sõltub usaldusväärsest ühisest identifikaatorist. Tagage, et NHS Number on jäädvustatud, kontrollitud riikliku demograafilise teenuse vastu ja kantud igal asjakohasel kirjel ja liidesel. Kus see puudub või on kontrollimata, käsitlege seda andmekvaliteedi veana, mis tuleb lahendada, sest nime ja sünnikuupäeva alusel sobitamine toodab nii ohtlikke valesobitusi kui ka märkamata sidemeid.

4. **Käsitlege andmekvaliteeti esmaklassilise tarnena.** Koosvõime eksportib teie andmekvaliteedi probleemid kõigile allavoolu. Profileerige oma andmeid, mõõtke täielikkust ja kodeerimise järjepidevust ning pange paika haldus, et vead leitakse ja parandatakse allikas. Kodeerimise triiv, vaba tekst seal, kus on vaja struktureeritud andmeid, ja ebajärjepidevad ühikud rikuvad vaikselt iga allavoolu analüüsi ja kliinilise vaate, seega rahastage seda tööd sõnaselgelt, mitte eeldage, et see juhtub ise.

5. **Eelistage API-esmaseid, lõdvalt seotud arhitektuure tihedatele integratsioonidele.** Kavandage nii, et võimekused on eksponeeritud hästi dokumenteeritud, versioonitud API-de kaudu, mida teised saavad tarbida ilma bespoke läbirääkimiseta. See on algul aeglasem kui otsene andmebaasilink, kuid just see laseb teil ühe komponendi asendada, ehitamata kõike selle ümber uuesti. See ühtib ka sellega, kuidas riiklikud teenused ja kaasaegsed tarnijad nüüd integreeruda ootavad, ning toetab Teema 3.5 — Tarne elutsüklid tarneviise.

6. **Kasutage avaldatud profiile ja vastavustestimist, mitte kohalikke tõlgendusi.** Standardid on paindlikud ja kaks meeskonda võivad „sama“ FHIR ressurssi rakendada kokkusobimatult. Võtke omaks riiklikud rakendusjuhendid ja IHE profiilid, mis määravad üksikasjad paika, ning nõudke, et tarnijad näitaksid vastavust nende suhtes enne käiku minekut. Vastavustestimine muudab „me toetame FHIR-i“ — väite, mis üksi tähendab väga vähe — kontrollitavaks, lepinguliseks faktiks.

7. **Kirjutage koosvõime ja avatud standardite nõuded hangetesse ja lepingutesse.** Odavaim aeg lukustumise vältimiseks on enne allkirjastamist. Nõudke avatud, dokumenteeritud API-sid, õigust oma andmed standardvormingus välja võtta, nimetatud standardite järgimist ja tasuta standardseid integratsioone. Töötage kommertskolleegidega (vt Teema 6.3 — Hanked ja ärisuhted), et neist saaksid kohustuslikud hindamiskriteeriumid, mitte püüdlused, mille üle hiljem läbi räägitakse.

8. **Valitsege koosvõimet nii, et kliiniline ohutus ja teabehaldus on ruumis.** Iga uus andmevoog muudab kliinilist riski ja konfidentsiaalse teabe käsitlemist. Tooge kliinilise ohutuse ametnikud ja teabehalduse juhid disainiotsustesse algusest peale, mitte viimase heakskiiduna, nii et jagatud kirjed on nii ohutud kui seaduslikud. See seostub otse Teemaga 1.6 — Kliiniline ohutus ja riskijuhtimine ning Teemaga 1.7 — Teabehaldus, andmekaitse ja küberturve.

## Küsimused meeskonnaga arutamiseks

1. **Kus meie hooldusteekondadel loob puuduv või valesti mõistetud andmestik täna suurima kliinilise riski?** Koosvõime investeering peaks järgima kahju ja väärtust, mitte arhitektuurset moodi. Kaardistage teekonnad, mida teie kõige keerulisemad patsiendid tegelikult läbivad, ja leidke üleandmised, kus teave kaob, hilineb või saabub ilma usaldusväärse tähenduseta. Küsige arstidelt, kus nad rutiinselt pimesi töötavad — ülekanded, väljaspool tööaega lüngad, piir tervishoiu ja hoolekande vahel. Eristage kohti, kus andmed üldse ei voola, kohtadest, kus need voolavad, kuid neid ei saa usaldada, sest need vajavad erinevaid parandusi. Mõelge, milliseid rahvastikurühmi see kõige rohkem mõjutab, sest killustatus langeb kõige raskemini inimestele, kellel on kõige keerulisemad vajadused. Vastus ütleb teile, kust alustada, ja annab teile kliinilise ohutuse juhtumi, mis kaalub rohkem kui ükski tehniline argument.

2. **Kui kokkupuutunud oleme tarnijaga lukustumisega ja mis meile tegelikult maksaks meie peamiste kliiniliste süsteemide vahetamine?** Paljud organisatsioonid avastavad suletud süsteemi tegeliku hinna alles siis, kui nad proovivad sellest lahkuda. Käige läbi konkreetselt, mis kuluks teie andmete kasutatavas, standardses vormis väljavõtmiseks ja teise tarnija juurde liikumiseks. Uurige oma lepinguid selle osas, kes andmeid omab, millised standardsed liidesed on olemas ja kas teilt võetakse tasu integratsioonide eest, mis peaksid olema rutiinsed. Tuvastage patenteeritud liidesed ja andmevormingud, mis tuleks lahti harutada. Kaaluge seda alternatiivide avatuse ja riiklike platvormide vastu, mida võiksite selle asemel taaskasutada. See ei ole tarnijate vahetamise kohta; see on teie hoova mõistmise ja riski vähendamise kohta, et ühe tarnija teekaardist saab teie ainus valik.

3. **Kas meie andmed on piisavalt head ohutuks jagamiseks ja kuidas me seda teaksime?** Halbade andmete jagamine ei tee teid mitte ainult piinlikuks — see levitab vigu teiste arstide otsustesse. Küsige, kas te tegelikult mõõdate andmete, mida kavatsete eksponeerida, täielikkust, täpsust, õigeaegsust ja kodeerimise järjepidevust. Arutage, kes teie organisatsioonis andmekvaliteeti omab ja kas neil on aega ja mandaati probleeme allikas parandada. Mõelge, milline osa kirjetest kannab kontrollitud NHS Numberit ja kui palju kliiniliselt olulist teavet asub endiselt vabas tekstis, mitte kodeeritud väljadel. Mõelge, kuidas te tuvastaksite süstemaatilise kodeerimisvea enne, kui see jõuab jagatud hoolduslooni. Kui te ei saa neile küsimustele tõenditega vastata, käsitlege seda iseenesest leiuna ja rahastage andmekvaliteedi tööd enne toru laiendamist.

4. **Kui tarnija ütleb „me toetame FHIR-i“, kuidas me seda enne käiku minekut tegelikult kontrolliksime?** Standardi silt on turundusväide, kuni seda pole konkreetse rakendusjuhendi vastu testitud. Arutage, kas teie organisatsioonil on mingit enda vastavustestimise võimekust või võtate tarnijaid lihtsalt sõna peale. Kaks süsteemi võivad mõlemad olla „FHIR-iga vastavad“ ja siiski mitte suuta vahetada kasutatavat sõnumit, sest standard on tahtlikult paindlik ja tähendus elab profiilides ja väärtuskomplektides, mis selle paika panevad. Küsige, millised riiklikud rakendusjuhendid ja IHE profiilid kõnealusele liidesele kehtivad ning kes teie poolel on pädev neid lugema. Mõelge, kas vastavus on lepingusse kirjutatud ühendamise tingimusena või avastatakse valusalt integratsiooni ajal. Aus vastus nimetab konkreetse profiili, mille vastu te testiksite, isiku või funktsiooni, kes testi läbi viiks, ja ajajoone punkti, kus ebaõnnestuv tarnija tagasi saadetakse, mitte läbi lastakse.

5. **Kes omab standardeid, terminoloogiat ja vastavust meie organisatsioonis ja kas neil on mandaat ei öelda?** Koosvõime laguneb ilma haldamiseta: väärtuskomplektid triivivad, kohalikud juhendid lahknevad ja iga uus projekt leiutab vaikselt oma tõlgenduse. Küsige, kas on nimeline funktsioon, mis vastutab standardite, SNOMED CT ja dm+d alamhulkade ning vastavuse eest, või asub see teadmine mõne üksikisiku peas. Mõelge pingele keskse järjepidevuse ja kohaliku tarnekiiruse vahel — surve all olevad meeskonnad ehitavad kiireima asja, kui standardite funktsioonil pole tõelist volitust nõuda taaskasutust. Arutage, kuidas terminoloogia hooldust rahastatakse, arvestades, et see on väheglamuurne, pidev ja kasulik kõigile, mitte ühelegi projektile. Vaadake, kuidas te hoiate rakendusi ühtlustatuna, kui FHIR, SNOMED CT ja riiklikud juhendid arenevad, mitte ei külmuta versioonile, mille te esmalt omaks võtsite. Aus vastus tuvastab vastutava omaniku, tema rahastuse ja hiljutise näite, kus ta kas jõustas standardi või ebaõnnestus.

6. **Kas inimesed, kelle kirjeid me ühendame, on teavitatud ja rahul sellega, kuidas nende andmed voolavad?** Koosvõime ei ole ainult tehniline ja kliiniline küsimus, vaid avaliku usalduse ja õigusliku aluse küsimus. Inimesed eeldavad põhjendatult, et NHS jagab nende teavet juba mõistlikult, ning on pettunud nii siis, kui see ei jaga, kui ka siis, kui see jagab viisil, mida nad ei oodanud. Arutage, kas patsiendid mõistavad, millised organisatsioonid näevad nende jagatud kirjet, kuidas riiklikku andmete väljaarvamist (National Data Opt-Out) või kohalikku nõusolekumudelit kogu voo ulatuses austatakse ja kuidas juurdepääsu registreeritakse ja auditeeritakse. Mõelge õigluse mõõtmele: inimesed, kelle andmed on kõige killustatumad — need, kellel on keerulised vajadused —, on ka need, kes on kõige vähem võimelised väljaarvamisi ja teabeteateid navigeerima. Tooge teabehaldus ja, kus asjakohane, patsiendid või nende esindajad disaini, mitte käsitlege nõusolekut lõppu märgitud linnukesena. Aus vastus suudab kirjeldada iga voo õiguslikku alust, kuidas inimene saaks teada, kes tema kirjet on näinud, ja kuidas tema valikuid kogu ulatuses austatakse.

## Praktikas: näide tervishoiust ja hoolekandest

Põhja-Inglismaa integreeritud hooldussüsteem asub andma arstidele ühtse vaate jagatud ravimitele üle perearstiabi, haigla ja kogukonnaapteegi, pärast seda, kui tõsise intsidendi ülevaade leidis, et patsiendile olid määranud kaks koostoimivat ravimit meeskonnad, kes ei näinud üksteise kirjeid.

Kiusatus on osta ühelt tarnijalt „ravimite töölaud“ ja ühendada see otse iga süsteemi andmebaasi. Koosvõime juht seisab sellele vastu. Selle asemel võtab programm omaks avatud standarditele ehitamise lähenemise. Iga lähtesüsteem eksponeerib ravimiandmeid HL7 FHIR ressurssidena; iga ravim kodeeritakse dm+d abil, nii et „sama ravim“ tähendab igal pool sama asja; ja iga kirje on võtmestatud kontrollitud NHS Numberiga, nii et õiged ravimid kinnituvad õigele inimesele. Perearstide andmeid tõmmatakse GP Connecti kaudu, mitte bespoke voo kaudu, taaskasutades riiklikku võimekust, mitte leiutades kohalikku.

Varajane andmeprofileerimine tõestab oma väärtust kohe. Ühe praksise süsteem on salvestanud teatud ravimeid vabas tekstis, mitte kodeeritud dm+d kirjetena, mis tähendab, et need oleksid olnud nähtamatud igale automatiseeritud koostoimekontrollile. See parandatakse allikas enne käiku minekut. Meeskond leiab ka rühma kirjeid kontrollimata NHS Numberitega ja suunab need riikliku demograafilise teenuse kaudu sobitamiseks.

Kliinilise ohutuse ametnik ja teabehalduse juht on kogu aeg disainirühma osad. Koos määravad nad täpselt, millist andmestikku jagatakse, kellega, millise õigusliku aluse all ja kuidas arsti juurdepääsu registreeritakse — Teema 1.7 — Teabehaldus, andmekaitse ja küberturve mured. Tarnijad peavad enne ühendamist läbima vastavustestimise riikliku FHIR rakendusjuhendi vastu. Kaksteist kuud hiljem on ühtne ravimivaade käigus, koostoime, mis oleks varem märkamata jäänud, on juba tabatud, ja — kuna kõik ehitati avatud liidestele — teine kasutusjuhtum, jagatud allergiateave, taaskasutab suurema osa samast torustikust murdosa algsest kulust.

## Sektorivaated

### Iduettevõte

Digitervise iduettevõte elab või sureb selle järgi, kui lihtsalt see olemasolevatesse süsteemidesse ühendub, seega käsitlege koosvõimet põhifunktsioonina, mitte vastavuskohustusena. FHIR API-de ehitamine ning SNOMED CT ja dm+d kasutamine algusest peale teeb teid palju lihtsamini ostetavaks ja integreeritavaks ning annab ettevaatlikele NHS-i ostjatele küpsuse märku. Vastake soovile leiutada oma andmemudel, kui standard on olemas; teie eristuvus peaks olema teie toode, mitte patenteeritud vorming, millest saab kohustus. NHS Numberi käsitluse ja teabehalduse varakult õigeks tegemine on see, mis laseb teil liikuda piloodist hankeni. Kavandage nii, et klient saaks põhimõtteliselt oma andmed välja võtta ja lahkuda — paradoksaalselt on see avatus see, mis teenib usalduse nende hoidmiseks.

### Väikeettevõte

Väljakujunenud väike teenuseosutaja — perearstipraksis, kogukonnaapteek, hooldekodu või ühe asukohaga kliinik — kannab samu kohustusi andmeid ohutult jagada kui suurim haiglaühendus, kuid murdosa tehnilisest võimekusest. Siin on koosvõime enamasti hanke- ja seadistusdistsipliin, mitte inseneeria: valige süsteemid, mis juba räägivad FHIR-i, ühenduge riiklike teenustega, nagu GP Connect ja Spine, ning kodeerige karbist välja SNOMED CT ja dm+d, nii et te pärite standardid, mitte ei ehita neid. Tehke kontrollitud NHS Numberi jäädvustamine osaks igapäevasest praktikast, sest ilma integratsioonimeeskonnata hilisemate valesobituste ühtlustamiseks on identifikaatori õigeks tegemine registreerimise hetkel teie odavaim kaitse. Toetuge jagatud hooldusloo programmidele ja oma integreeritud hooldussüsteemi jagatud infrastruktuurile, mitte tellige bespoke linke, mida te ei saa hooldada. Kui allkirjastate või pikendate süsteemi lepingut, nõudke andmete väljavõtmise õigusi ja avatud liideseid lihtsas keeles, sest väike organisatsioon tunneb tarnijaga lukustumist kõige teravamalt ja tal on kõige vähem hoovakut sellest pärast fakti põgeneda.

### Suurorganisatsioon

Suurel teenuseosutajal või tarnijal on tavaliselt aastakümnete pärand: HL7 v2 liidesed, mitu elektroonilist kirjesüsteemi ja integratsioonimootorid, mis kõike koos hoiavad. Realistlik strateegia ei ole kõike välja rebida, vaid panna API-esmane, standarditel põhinev kiht vara ette, migreerides vooge järk-järgult FHIR-ile, hoides v2 töös seal, kus see peab. Kaitske lukustumise eest kõvasti igal pikendamisel ja nõudke vastavustestimist, et „standarditele vastav“ oleks kontrollitud, mitte väidetud. Looge sisemine standardite ja vastavuse funktsioon, et üksikud projektid ei leiutaks igaüks oma tõlgendust. See on tihedalt seotud sellega, kuidas te haldate põhilisi operatiivplatvorme Teemas 5.4 — Ettevõtte ressursiplaneerimine (ERP), kus kehtib sama taaskasutuse-ja-avatud-liidese distsipliin.

### Avalik sektor

Riiklikud ja piirkondlikud asutused seavad turu reeglid, seega kajavad nende valikud standardite osas igasse organisatsiooni. Kõige väärtuslikum asi, mida valitsus saab teha, on avatud standardite kohustamine, selgete rakendusjuhendite ja vastavusnõuete avaldamine ning korduvkasutatavate riiklike platvormide pakkumine — Spine, GP Connect, jagatud hooldusloo raamistikud, NHS Numberi teenus —, et kohalikud organisatsioonid ehitaksid üks kord ja taaskasutaksid. Järjepidevus loeb rohkem kui täiuslikkus: kindlalt jõustatud piisavalt hea standard lööb teoreetiliselt parema, mida kõik rakendavad erinevalt. Valitsus peab rahastama ka terminoloogia hoolduse ja andmekvaliteedi parandamise väheglamuurset tööd, sest need on avalikud hüved, mida ükski üksik organisatsioon üksi ei rahasta. See haldamise roll seostub Teemaga 9.1 — Koostöö kohaliku ja keskvõimuga ja sellega, kuidas partnerid koostööd teevad Teemas 9.0 — Koostöö partnerorganisatsioonidega.

## Levinud ebaõnnestumise mustrid

- **Tehnilise ühenduse segiajamine semantilise mõistmisega.** Võidu kuulutamine, kui sõnum voolab, kinnitamata, et mõlemad pooled tõlgendavad selle koode, ühikuid ja eitusi identselt. Tulemus on andmed, mis näevad integreeritud välja, kuid on vaikselt valesti loetud.
- **Halbade andmete kiirem jagamine.** Toru laiendamine enne andmekvaliteedi parandamist, nii et kodeerimisvead, vaba tekst ja puuduvad NHS Numberid levivad teiste arstide otsustesse ja igasse allavoolu analüüsi.
- **„Me toetame FHIR-i“ tühja väitena.** Standardi sildi aktsepteerimine ilma vastavustestimiseta konkreetse rakendusjuhendi vastu, nii et kaks „vastavat“ süsteemi ei suuda endiselt omavahel rääkida.
- **Bespoke punkt-punkti integratsioonid.** Otseste linkide ehitamine iga süsteemipaari vahel, tootes habras võrgu, mille hooldamine muutub kasvades eksponentsiaalselt raskemaks ja kallimaks.
- **Lukustamine vaikimisi.** Lepingutele allakirjutamine patenteeritud liidestega ja ilma andmete väljavõtmise õigusteta, lõksu hinna avastamine alles siis, kui proovite tarnijat vahetada.
- **Valitsemise käsitlemine lõpuväravana.** Kliinilise ohutuse ja teabehalduse toomine sisse ainult heakskiitmiseks, nii et probleemid ilmnevad hilja ja kalliselt või lastakse tarnesurve all läbi.
- **Standardid ilma haldamiseta.** Terminoloogiate ja profiilide omaksvõtmine, kuid mitte kellegi rahastamine väärtuskomplektide hooldamiseks, vastavuse jälgimiseks või rakenduste ühtlustatuna hoidmiseks, kui standardid arenevad.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Standardite omaksvõtt | Juhuslik, enamasti patenteeritud või käsitsi tehtud liidesed | HL7 v2 ja mõni FHIR kasutusel; valikud erinevad projekti kaupa | FHIR, SNOMED CT ja dm+d võetud vaikimisi omaks kohalike juhenditega | Vastavust riiklikele juhenditele jälgitakse ja raporteeritakse; kõrvalekaldeid juhitakse ja kinnitatakse | Täielik vastavus riiklikele rakendusjuhenditele ja IHE profiilidele, kontrollitud testimisega |
| Identifikaator ja sidumine | NHS Number sageli puudub või on kontrollimata | Jäädvustatud, kuid mitte järjepidevalt kontrollitud | Kontrollitud riikliku teenuse vastu enamikul kirjetest | Kontrollimise määrasid mõõdetakse sihtide vastu, sobitamata kirjetega töötatakse aktiivselt | Kontrollitud kõikjal; sobitamise kvaliteeti jälgitakse aktiivselt |
| Andmekvaliteet | Mõõtmata; vaba tekst levinud seal, kus on vaja kodeerimist | Mõõdetud kohati; parandused reaktiivsed | Profileeritud, omatud ja parandatud allikas | Kvaliteedimõõdikuid jälgitakse lävendite vastu, haldust hoitakse vastutavana | Pidev jälgimine automatiseeritud defektide tuvastamisega enne andmete jagamist |
| Arhitektuur | Punkt-punkt, tihedalt seotud | Integratsioonimootor, segatud sidusus | API-esmane, taaskasutades riiklikke platvorme | API jõudlust ja sõltuvusi jälgitakse; muudatusi juhitakse versioonimise ja testimise kaudu | Lõdvalt seotud, standarditel põhinev, komponendid asendatavad ümbertegemiseta |
| Lukustus ja hange | Patenteeritud lepingud, väljumisõigusi pole | Mõned standardiklauslid, nõrgalt jõustatud | Avatud standardid ja andmete väljavõtmise õigused nõutud | Lepingu vastavust ja väljumisvalmidust vaadatakse üle ja kinnitatakse üle portfelli | Avatud liidesed kohustuslikud ja kontrollitud; tõeline tarnija asendatavus |

## Kontrollnimekiri

- [ ] Igal asjakohasel kirjel ja liidesel on kontrollitud NHS Number, protsessiga puuduvate või sobitamata lahendamiseks.
- [ ] Uued liidesed kasutavad HL7 FHIR-i ja nimetatud riiklikke rakendusjuhendeid, HL7 v2 säilitatud ainult seal, kus migratsioon pole veel õigustatud.
- [ ] Kliiniline sisu on kodeeritud SNOMED CT abil ja ravimid dm+d abil, kokkulepitud väärtuskomplektide vastu.
- [ ] Andmekvaliteet kõige jaoks, mida kavatsete jagada, on profileeritud, mõõdetud, omatud ja parandatud allikas enne toru laiendamist.
- [ ] Tarnijad peavad läbima vastavustestimise konkreetse profiili vastu enne ühendamist — „toetab FHIR-i“ ei aktsepteerita kunagi üksi.
- [ ] Riiklikke platvorme (Spine, GP Connect, jagatud hooldusloo) taaskasutatakse enne mis tahes bespoke integratsiooni ehitamist.
- [ ] Lepingud kohustavad avatud, dokumenteeritud API-sid, andmete väljavõtmise õigusi standardvormingus ja tasuta standardseid integratsioone.
- [ ] Kliinilise ohutuse ja teabehalduse juhid on disainirühmas algusest peale, mitte ainult heakskiitmisel.
- [ ] Arhitektuur on API-esmane ja lõdvalt seotud, nii et komponendi saab asendada, ehitamata kõike selle ümber uuesti.
- [ ] Nimeline funktsioon omab standardeid, vastavust ja terminoloogia hooldust kogu organisatsioonis.

## Peamised allikad

- NHS England — koosvõime standardid, Spine, GP Connect ja jagatud hooldusloo programmid.
- HL7 International — FHIR standard ja HL7 v2 spetsifikatsioonid.
- SNOMED International — SNOMED CT terminoloogia ja rakendusjuhised.
- NHS Business Services Authority — Dictionary of medicines and devices (dm+d).
- Integrating the Healthcare Enterprise (IHE) — koosvõime profiilid.
- openEHR International — avatud spetsifikatsioonid terviselooga struktureerimiseks.
- Maailma Terviseorganisatsioon — International Classification of Diseases (ICD-10 ja ICD-11).

## Viited

1. Interoperability — Wikipedia — https://en.wikipedia.org/wiki/Interoperability
2. Semantic interoperability — Wikipedia — https://en.wikipedia.org/wiki/Semantic_interoperability
3. Health Level 7 — Wikipedia — https://en.wikipedia.org/wiki/Health_Level_7
4. Fast Healthcare Interoperability Resources — Wikipedia — https://en.wikipedia.org/wiki/Fast_Healthcare_Interoperability_Resources
5. SNOMED CT — Wikipedia — https://en.wikipedia.org/wiki/SNOMED_CT
6. ICD-11 — Wikipedia — https://en.wikipedia.org/wiki/ICD-11
7. ICD-10 — Wikipedia — https://en.wikipedia.org/wiki/ICD-10
8. openEHR — Wikipedia — https://en.wikipedia.org/wiki/OpenEHR
9. NHS number — Wikipedia — https://en.wikipedia.org/wiki/NHS_number
10. Integrating the Healthcare Enterprise — Wikipedia — https://en.wikipedia.org/wiki/Integrating_the_Healthcare_Enterprise
11. Open standard — Wikipedia — https://en.wikipedia.org/wiki/Open_standard
12. Vendor lock-in — Wikipedia — https://en.wikipedia.org/wiki/Vendor_lock-in
13. API — Wikipedia — https://en.wikipedia.org/wiki/API
14. Data quality — Wikipedia — https://en.wikipedia.org/wiki/Data_quality
15. FHIR standard — HL7 International — https://www.hl7.org/fhir/
16. SNOMED CT — SNOMED International — https://www.snomed.org/
17. Dictionary of medicines and devices (dm+d) — NHS Business Services Authority — https://www.nhsbsa.nhs.uk/pharmacies-gp-practices-and-appliance-contractors/dictionary-medicines-and-devices-dmd
18. GP Connect — NHS England Digital — https://digital.nhs.uk/services/gp-connect
19. Spine — NHS England Digital — https://digital.nhs.uk/services/spine
20. International Classification of Diseases (ICD) — World Health Organization — https://www.who.int/standards/classifications/classification-of-diseases
