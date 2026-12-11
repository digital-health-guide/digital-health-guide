# Teema 1.10 — Haavatavate inimeste kaitse digiteenustes

**Tervishoius ja hoolekandes on digiteenus, mis paljastab, kus naine elab, laseb kontrolliva partneri tema sõnumeid lugeda või annab väärkohtlejale juurdepääsu lapse loole, põhjustanud sama tõelist kahju nagu kliiniline viga — seega tuleb kaitse (safeguarding) kavandada sisse, mitte hiljem külge poogitada.**

## Miks see tervishoius ja hoolekandes oluline on

Safeguarding on seadusjärgsete kohustuste kogum kaitsta lapsi ja riskirühma kuuluvaid täiskasvanuid väärkohtlemise, kahju ja hooletusse jätmise eest. Inglismaal tulenevad need kohustused 2004. aasta lastekaitseseadusest (Children Act 2004), 2014. aasta hoolekandeseadusest (Care Act 2014) ja asutustevahelistest juhistest, nagu *Working Together to Safeguard Children*. Need ei ole digiprogrammi valikulised lisad; need on õiguslikud kohustused, mis järgnevad teie teenusele kõikjale, kus see haavatava inimesega kokku puutub.

Digiteenused muudavad kaitsepilti korraga kahes suunas. Need loovad uusi võimalusi — noor inimene võib avaldada enesevigastamisest sõnumikanalis, mida ta silmast silma kunagi ei tõstataks, ning jagatud lugu võib tuua esile vahelejäänud vastuvõttude mustri, mis viitab hooletusse jätmisele. Need loovad ka uusi riske. Vastuvõtumeeldetuletuse tekstisõnum, korduvretsepti teade või volitatud esindaja (proxy) juurdepääsu andmine võib lekitada inimese asukoha, diagnoosi või viibimiskoha täpselt sellele inimesele, kelle eest ta end varjab.

Inimesed, keda need riskid kõige rohkem ohustavad, on sageli needsamad, kellele on kõige raskem ligi pääseda. Perevägivalla ohvritel, hoolekandel olevatel lastel, teovõimetutel täiskasvanutel ja sunniviisilise kontrolli all elavatel inimestel on tavaliselt vähem kontrolli oma seadmete, kontode ja posti üle. Kui kavandate patsiendirakendust või jagatud hooldusloo, teete vaikselt otsuseid selle kohta, kes mida näeb — ja väärkohtlejaga elava inimese jaoks võib see otsus olla füüsilise ohutuse küsimus. Seepärast seisab kaitse koos kliinilise ohutuse (vt Teema 1.6 — Kliiniline ohutus ja riskijuhtimine) ja teabehaldusega (vt Teema 1.7 — Teabehaldus, andmekaitse ja küberturve) teenuse ohutuse põhitingimusena.

## Põhimõisted

[Safeguarding](https://en.wikipedia.org/wiki/Safeguarding) on katustermin inimeste tervise, heaolu ja inimõiguste kaitsmiseks, et nad elaksid vabana väärkohtlemisest, kahjust ja hooletusse jätmisest. See jaguneb kaheks seotud, kuid eraldiseisvaks režiimiks: [lastekaitse](https://en.wikipedia.org/wiki/Child_protection) kõigile alla 18-aastastele ning täiskasvanute kaitse hoolekande- ja tugivajadusega täiskasvanutele, kes ei saa end ise kaitsta — viimane põhineb [2014. aasta hoolekandeseadusel](https://en.wikipedia.org/wiki/Care_Act_2014). Mõlemad toimivad *asutustevahelise koostöö* kaudu: tervishoid, sotsiaalhoolekanne, politsei, haridus ja vabatahtlik sektor jagavad teavet ja tegutsevad koos, sest ükski üksik organisatsioon ei näe tervet pilti.

[2005. aasta teovõime seadus](https://en.wikipedia.org/wiki/Mental_Capacity_Act_2005) (Mental Capacity Act 2005) reguleerib otsuseid, mis tehakse täiskasvanute jaoks, kellel puudub võime konkreetset otsust ise langetada. See on digitaalse juurdepääsu jaoks äärmiselt oluline: teovõime on otsusespetsiifiline ja võib kõikuda, nii et „hooldajale rakenduse täieliku juurdepääsu andmine“ on harva üksik, püsiv valik. Volitatud ja delegeeritud juurdepääs — vanem, kes tegutseb väikese lapse eest, hooldaja eaka täiskasvanu eest, esindaja pikaajalise volikirja alusel — peab olema põhjendatud, proportsionaalne ja ülevaadatud, eriti kui laps läheneb east, mil ta saab oma konfidentsiaalsusõigused.

Mitut kahjuvormi võimendab digitaalne disain. [Perevägivald](https://en.wikipedia.org/wiki/Domestic_violence) ja [kontrolliv käitumine suhetes](https://en.wikipedia.org/wiki/Controlling_behavior_in_relationships) — sunniviisiline kontroll — muudavad tavalised funktsioonid relvaks: jagatud sisselogimine muutub jälitamiseks, asukohta paljastav teade muutub jälgimismajakaks. [Jälitamine](https://en.wikipedia.org/wiki/Stalking) kasutab ära iga andmepunkti, mis paljastab rutiini või asukoha. „Kaitse disainiga“ (safeguarding by design) on distsipliin, mis ootab neid kahjusid ette ja ehitab sisse võime riskirühma kuuluvate inimeste jaoks teavet peita, redigeerida, summutada või edasi lükata.

Pilti täiendavad kaks mõistet. [Autentimine](https://en.wikipedia.org/wiki/Authentication) ja [isikusamasuse kontroll](https://en.wikipedia.org/wiki/Identity_verification_service) määravad, kas teenusele ligi pääsev inimene on see, kes ta väidab end olevat — esimene kaitseliin esinemise vastu ja mehhanism, mille kaudu tugev [digitaalne identiteet](https://en.wikipedia.org/wiki/Digital_identity) kas kaitseb või seab ohtu. Kui teenus majutab kaaslastugi, foorumeid või sõnumeid, reguleerivad [sisumodereerimine](https://en.wikipedia.org/wiki/Content_moderation) ja [2023. aasta veebiohutuse seaduse](https://en.wikipedia.org/wiki/Online_Safety_Act_2023) (Online Safety Act 2023) kohustused, kuidas hoiate inimesi kahjuliku sisu ja üksteise eest turvaliselt.

## Head tavad

1. **Käsitlege kaitset disaininõudena, mitte poliitikadokumendina.** Kirjutage kaitsestsenaariumid oma avastusse ja kasutajauuringusse esimesest sprindist alates, kliiniliste ja ligipääsetavuse vajaduste kõrvale (vt Teema 1.9 — Digikaasatus ja ligipääsetavus). Küsige iga funktsiooni kohta, mis teavet näitab või saadab: „Mis siis, kui vale inimene seda näeb?“ Kaitse disaini ülevaatus peaks olema nimeline värav teie tarne elutsüklis, mille kiidab heaks arst või kaitsejuht, mitte kasutuselevõtu ajal märgitav linnuke.

2. **Tehke tundlikud andmed peidetavaks, summutatavaks ja redigeeritavaks vaikimisi võimekusena.** Igal teatel, meeldetuletusel, kirjal ja jagatud loo vaatel peaks olema dokumenteeritud viis see riskirühma kuuluva inimese jaoks summutada, muuta üldiseks või ümber suunata. Väärkohtlejast põgenev naine võib vajada vastuvõtumeeldetuletuste väljalülitamist, oma aadressi tundlikuks märkimist ja konkreetsete lookirjete peitmist volitatud vaatajate eest. Ehitage need kontrollid üks kord, tsentraalselt, et eesliini töötaja saaks neid rakendada minutitega, mitte esitama nädalaid aega võtvat muudatustaotlust.

3. **Kavandage volitatud ja delegeeritud juurdepääs täpseks, ajaliselt piiratuks ja üle vaadatavaks.** Volitatud juurdepääs on tõeline hüve — hooldajad ja vanemad vajavad seda —, kuid „kõik või mitte midagi, igaveseks“ on ohtlik. Toetage osalist juurdepääsu (nt broneeringud, kuid mitte kliinilised märkmed), automaatseid ülevaatuspunkte (eelkõige kui laps saab 11-aastaseks ja uuesti east, mil ta saab konfidentsiaalsusõigused, tavaliselt 16) ning ühe klõpsuga tühistamist. Siduge iga andmine teovõime või parima huvi hinnanguga kooskõlas Mental Capacity Actiga ning pange kirja, kes selle lubas ja miks.

4. **Kontrollige isikusamasust proportsionaalselt ja kaitske end esinemise vastu.** Nõrk kontroll lubab väärkohtlejal end ohvrina registreerida või temaga siduda; range kontroll tõrjub just need, kes hoolt kõige rohkem vajavad. Sobitage kindlus riskiga: tavalise vastuvõtu broneerimine vajab vähem kui teismelise vaimse tervise loole volitatud juurdepääsu andmine. Kasutage tunnustatud identiteedi kindlustamise lähenemisi (NHS login, GOV.UK One Login mustrid) ja jälgige sunni tunnusmärke — sama telefoninumber või seade, mis on seotud paljude kontodega, või „hooldaja“, kes vastustab igasugust otsekontakti patsiendiga.

5. **Ehitage selge eskaleerimine ja suunamine teenusesse, mitte selle kõrvale.** Kui töötaja — või automaatne signaal — märkab digikanali kaudu kaitsemuret, peab tee suunamiseni olema ilmne, kiire ja logitud. Integreerige kohalike omavalitsuste asutustevaheliste kaitsekeskustega (MASH) ja nimeliste kaitsejuhtidega ning veenduge, et kell kaks öösel sõnumiteenuse kaudu tõstatatud mure jõuab inimeseni, kes saab tegutseda. Ärge laske digiteenusel muutuda kohaks, kus avaldusi võetakse vastu, kuid mitte edasi suunata.

6. **Modereerige majutatud ruume aktiivselt ja seaduslikult.** Kui teie teenus majutab kaaslastuge, foorumeid või kasutajatevahelisi sõnumeid, on teil nii hoolsuskohustus kui ka 2023. aasta veebiohutuse seaduse alusel õiguslikud kohustused ebaseadusliku ja kahjuliku sisu osas. Ühendage automaatne filtreerimine koolitatud inimmoderaatorite, selgete teavitusvahendite ja eskaleerimisteedega väärkohtlemise, enesevigastamise või enesetapukavatsuse avalduste jaoks. Avaldage reeglid, reageerige teadetele märgitud aja jooksul ja säilitage tõendid asjakohaselt, kui suunate edasi.

7. **Koolitage töötajaid tundma ära riski ja sellele reageerima digikanalite kaudu.** Väärkohtlemise äratundmine vestluses, videos või portaalisõnumis on teistsugune oskus kui kliinikus. Andke eesliini ja kontaktkeskuse töötajatele stsenaariumipõhine koolitus digitaalse avaldamise, sunni tunnuste ning kirjete redigeerimise ja teadete summutamise mehaanika kohta. Kaitsejuhid peaksid süsteemi kontrolle mõistma piisavalt hästi, et suunata nende kasutamist surve all.

8. **Pidage meeles, et digitaalne tõrjutus koondub riskirühma kuuluvate inimeste hulka.** Rühmad, kes on kõige tõenäolisemalt tõrjutud — väärkohtlemist kogevad inimesed, kognitiivse häirega inimesed, hoolekandest lahkunud noored, vaesuses elavad inimesed —, kattuvad suuresti nendega, keda teenus kõige rohkem kaitsma peab. „Vaikimisi digi“ kanal võib nad abist ära lõigata või sundida neid seadmele, mida väärkohtleja kontrollib. Hoidke alati ohutu mittedigitaalne tee ja käsitlege tõrjutust ennast kaitseriskina (vt Teema 1.9 — Digikaasatus ja ligipääsetavus ning Teema 3.3 — Patsiendi- ja kodanikule suunatud digiteenused).

9. **Logige, auditeerige ja vaadake juurdepääs üle, et väärkasutust tabada.** Pidage rikkumiskindlaid juurdepääsulogisid, tehke ennetavaid auditeid ebatavalise juurdepääsu avastamiseks (volitatud esindaja, kes vaatab palju rohkem kui oodatud, töötajad, kes otsivad kirjeid ilma hooldussuhteta) ning andke patsientidele läbipaistvus selle üle, kes on nende andmeid näinud. Auditeeritavus nii heidutab siseisikute väärkasutust kui ka annab tõendeid, kui muret uuritakse. Suunake mustrid tagasi disaini, et korduvad riskid välja ehitada.

## Küsimused meeskonnaga arutamiseks

1. **Kelle võiks kahjustada iga teave, mida meie teenus näitab või saadab, kui vale inimene seda näeks — ja kas eesliini töötaja saab selle minutitega peatada?** See küsimus viib teid „õnneliku tee“ kasutajast eemale inimeseni, kes elab väärkohtlejaga, teismelise juurde, kelle vanem veel volitatud juurdepääsu hoiab, täiskasvanuni, kelle asukoht peab jääma varjatuks. Pinge on enamiku mugavuse ja haavatava vähemuse ohutuse vahel: vaikimisi sisselülitatud meeldetuletused ja rikkalikud jagatud lood aitavad enamikku ja seavad ohtu mõned. Käige läbi konkreetsed vood — vastuvõtu SMS, korduvretsepti teade, kliiniliste märkmete volitatud vaade — ja küsige iga juhtumi puhul, kellel on seade ja konto. Hea vastus nimetab konkreetsed kontrollid (summutamine, redigeerimine, tundliku aadressi märgistamine), kinnitab, et mittetehniline töötaja saab neid kiiresti rakendada, ning tunnistab ausalt, kus täna on ainus võimalus aeglane käsitsi lahendus, mis jätab inimesed vahepeal kaitseta.

2. **Kuidas käsitleme volitatud ja delegeeritud juurdepääsu, kui teovõime, vanus ja suhted aja jooksul muutuvad?** Volitatud juurdepääs on harva vale selle andmise hetkel ja sageli vale hiljem — laps kasvab suureks, hooldajasuhe laguneb, teovõime kõigub. Arutelu peaks tooma esile, kuidas neid üleminekuid tuvastate ja nende alusel tegutsete, mitte ei jäta aegunud juurdepääsu paika. Mõelge üheteistaastasele, kelle vanem näeb endiselt kõike, täiskasvanule, kelle esindaja huvid on lahknenud tema omadest, inimesele, kelle teovõime taastub pärast kriisi. Toetuge arutelus Mental Capacity Acti põhimõttele, et teovõime on otsusespetsiifiline ja eeldatud. Tugev vastus kirjeldab automaatseid ülevaatuse käivitajaid, täpseid juurdepääsutasemeid, lihtsat tühistamist ning selget kirjet selle kohta, kes iga andmise lubas ja mis alusel — ning on aus selles, kui suur osa sellest on praegu käsitsi või puudu.

3. **Kui keegi avaldab kahju või väärkohtlemise digikanali kaudu, mis täpselt edasi juhtub — ja kuidas me teame, et see toimis?** Digikanalid kutsuvad esile avaldusi, mis kliinikus kunagi pinnale ei tule, mis on tõeline võimalus, kuid ainult siis, kui avaldus jõuab inimeseni, kes saab tegutseda. Arutelu peaks jälgima kogu teed vestlussõnumist kell kaks öösel, portaalimärkmest või automaatsest riskilipust kuni logitud suunamiseni asutustevahelisse kaitsekeskusse või nimelise juhini. Arutage rasked servad: väljaspool tööaega kate, teenuse kohustuse ja seadusjärgsete teenuste vaheline piir ning mis juhtub, kui modereeritud foorum toob esile enesetapusõnumi. Vaadake oma intsidendi- ja suunamisandmeid — kas avaldusi võetakse vastu, kuid mitte edasi suunata? Hea vastus näitab testitud, logitud, inimesega toetatud eskaleerimisteed, nimetab selle omaniku ning suudab osutada tõendile, et suunamised tegelikult lõpuni jõuavad, mitte ei eelda seda.

4. **Kuidas me teaksime, kui meie enda teenust kasutataks kellegi väärkohtlemiseks, jälitamiseks või sundimiseks — ja kes seda jälgib?** Ohtlikud juhtumid kuulutavad end harva välja; väärkohtleja näeb välja nagu õiguspärane volitatud esindaja, hooliv sugulane või kontoomanik ise. See küsimus nihutab meeskonna kontrollide kavandamiselt väärkasutuse aktiivsele tuvastamisele: jagatud seade, mis on seotud tosina kontoga, volitatud esindaja, kes loeb palju rohkem kui lapse hool nõuab, „hooldaja“, kes blokeerib iga otsekontakti patsiendiga. Arutage, milliseid signaale saaksite juurdepääsulogidest ja registreerimisandmetest esile tuua, kes vastutab nende ülevaatamise eest ja kuidas kahtlusest saab kaitsetegevus, mitte märkus, mida keegi ei loe. Kaaluge ennetava seire privaatsuskulu pimeduses püsimise kahju vastu. Aus vastus nimetab anomaaliad, mida otsiksite, ütleb, kes auditit omab, ning tunnistab, kus täna jääks väärkasutus märkamata, kuni keegi viga saab.

5. **Kui ohutus ja privaatsus tõmbavad vastassuundades, kuidas otsustame — ja kes on ruumis?** Kaitse pole andmekaitse puhas võit: kirje peitmine volitatud esindaja eest, mure jagamine politseiga või inimese väljendatud soovide tühistamine võivad kõik olla pingeväljas konfidentsiaalsuse ja inimese enda autonoomiaga. See küsimus sunnib meeskonda kompromisse sõnaselgelt nimetama, mitte laskma vaikimisi otsustada sellel distsipliinil, kes kõige valjemini hüüab. Mõelge kõikuva teovõimega täiskasvanule, kes palub teil anda juurdepääsu, mida tema parim huvi ei pruugi toetada, või asutustevahelisele jagamisele, mis kaitseb last, kuid rikub täiskasvanu privaatsusootust. Toetuge arutelus Mental Capacity Actile, Caldicotti põhimõtetele ja õiguslikele alustele jagamiseks tõsise kahju ärahoidmiseks. Hea vastus kirjeldab, kes neid otsuseid lahendab — kaitse-, kliinilise ohutuse ja teabehalduse juhid koos —, kuidas arutluskäik salvestatakse ning kuidas vältida nii refleksiivset liigjagamist kui ka halvatud alajagamist.

6. **Kuidas hoiame kaitse toimimas, kui teenus, selle tarnijad ja ümbritsevad ohud muutuvad?** Kaitsekontrollid kuluvad: uus väljalase lülitab vaikselt tagasi vaiketeate, kolmanda osapoole sõnumitarnija muudab modereerimist, platvormi uuendus rikub summutusreegli ja ilmub uus sunnitaktika, mille jaoks keegi pole kavandanud. See küsimus paneb meeskonna käsitlema kaitset töötava teenuse elava omadusena, mitte ühekordse väravana, mis läbitakse kasutuselevõtul. Arutage, kuidas muudatuste juhtimine, tarnijate kindlustamine ja intsidentidest õppimine kontrolle tagasisidestavad ning kes pärast iga olulist muudatust riskirühma konfiguratsiooni uuesti testib. Vaadake, kas regressioonitestimine hõlmab üldse kaitsestsenaariume. Aus vastus osutab nimelisele omanikule, ülevaatuse rütmile, tõendile, et kontrolle kontrollitakse pärast muudatusi uuesti, ning mehhanismile uute ohtude ja möödakukkumiste põimimiseks tagasi disaini, mitte nende kahju kaudu taasavastamiseks.

## Praktikas: näide tervishoiust ja hoolekandest

Integreeritud hooldussüsteem (ICS) võtab kasutusele jagatud hooldusloo ja kaasneva patsiendirakenduse oma aktiivravi-, kogukonna-, vaimse tervise ja sotsiaalhoolekande partnerite seas. Varane kasutuselevõtt on tugev ja volitatud juurdepääs on lubatud, et vanemad saaksid hallata laste abi ja hooldajad toetada eakaid sugulasi.

Kolm kuud hiljem tõstatab kogukonnaämmaemand mure. Rase naine on vaikselt küsinud, kas tema partner, kellel on volitatud juurdepääs nende väikelapse loole, näeb tema vastuvõtte ja aadressi. Ta näeb: volitatud suhe loodi registreerimisel ja annab laia nähtavuse ning tema sünnitusjärgsed vastuvõtumeeldetuletused saadetakse vaikimisi SMS-iga telefonile, mida mees vahel kontrollib. Naist kontrollitakse ja ta plaanib lahkuda; teenus, nii nagu see on seadistatud, aitab tema väärkohtlejal teda jälitada.

Kaitsejuht kutsub kokku digi-, kliinilise ohutuse ja teabehalduse juhid. Lühiajaliselt rakendavad nad tundliku aadressi lipu, summutavad tema SMS-meeldetuletused turvalisele numbrile tehtava kõne kasuks ning tühistavad partneri võime tema kirjeid näha, säilitades samal ajal tema õiguspärase juurdepääsu lapse omale. Nad avastavad, et see võttis päeva käsitsitööd kolmes süsteemis — mastaabis ohutuks liiga aeglane.

Püsiv lahendus on disainimuudatus. ICS ehitab ühe „riskirühma“ konfiguratsiooni, mida eesliini töötaja saab rakendada minutitega: see summutab või muudab üldiseks teated, peidab tundliku kirje nimeliste volitatud esindajate eest ning suunab edasise kirjavahetuse turvalisele kanalile. Nad lisavad kõigile lapse volituse andmistele üheteistkümne ja kuueteistkümne ülevaatuse käivitaja, karmistavad uute volitatud sidemete identiteedikontrolli ning koolitavad kontaktkeskuse töötajaid sunni signaale ära tundma. Muudatus logitakse kliinilise ohutuse ja kaitse parendusena, vaadatakse läbi ICS-i kindlustamise nõukogus ning jagatakse naabersüsteemidega, mis kasutavad sama platvormi.

## Sektorivaated

### Iduettevõte

Väike digitervise ettevõte, mis ehitab näiteks teismeliste vaimse tervise rakendust, kannab kaitseriski, mis ületab kaugelt selle töötajate arvu — selle kasutajad on alaealised, kes avaldavad enesevigastamist ja väärkohtlemist. Piiratud ressursside korral on kiusatus lükata modereerimine ja eskaleerimine „hiljem“, kuid üksainus käsitlemata enesetapukavatsuse avaldus on eksistentsiaalne ja eetiline läbikukkumine. Seadke esikohale lahja, kuid tõeline kaitsepakk esimesest päevast: koolitatud valveandur või lepinguline kriisieskaleerimise partner, selged sisureeglid ja riskiga proportsionaalsed identiteedikontrollid. Põimige kaitse vastuvõtukriteeriumid oma valmisoleku definitsiooni ja olge valmis neid ostjatele tõendama DTAC ja 2023. aasta veebiohutuse seaduse alusel.

### Väikeettevõte

Väljakujunenud väikesel teenuseosutajal — perearstipraksisel, kogukonnaapteegil, hooldekodul või koduhooldusasutusel — on samad kaitsekohustused kui suurel haiglaühendusel, kuid puudub eraldi digi- või IT-meeskond nende rakendamiseks. Tavaliselt kasutab ta tarnija pakutavaid süsteeme, mida ta ümber seadistada ei saa, seega on praktiline ülesanne teada, milliseid kaitsekontrolle need süsteemid juba pakuvad ja kuidas neid kiiresti kasutada: vastuvõtumeeldetuletuse summutamine, tundliku aadressi märgistamine, kirje peitmine volitatud esindaja eest. Määrake nimeline kaitsejuht ja veenduge, et vähemalt üks inimene teab, kuidas teadete summutamist ja volituse tühistamist rakendada, ootamata tarnijat. Kuna raha ja aeg on napid, toetuge jagatud ressurssidele — CQC ootused, kohaliku omavalitsuse MASH kontaktid ja NHS Englandi volitatud juurdepääsu juhised — mitte ehitage oma — ning suruge tarnijaid muutma riskirühma kontrollid kiireks ja ilmseks. Hoidke ohutu mittedigitaalne tee avatud, sest teie patsiendid ei saa tagasi langeda sisemisele abilauale, mida teil pole.

### Suurorganisatsioon

NHS-i haiglaühendus või ICS haldab palju süsteeme, palju volitatud esindajaid ja miljoneid kirjeid, seega on väljakutse järjepidevus ja kiirus mastaabis. Risk on killustatus — igal süsteemil on oma aeglane, ebajärjekindel viis andmeid peita —, mis jätab lüngad, mida väärkohtleja saab ära kasutada, ning töötajad, kes ei suuda piisavalt kiiresti tegutseda. Investeerige tsentraliseeritud, taaskasutatavatesse kaitsekontrollidesse (tundlikud lipud, teadete summutamine, volitatud juurdepääsu valitsemine), mis kehtivad kogu varade ulatuses, toetatuna nimeliste kaitsejuhtide, MASH integratsiooni ja ennetavate juurdepääsuauditite poolt. Valitsemise ja kindlustamise nõukogud (vt Teema 6.4 — Valitsemine ja kindluse andmine) peaksid käsitlema kaitset disaini kaudu püsiva väravana, mitte ühekordsena.

### Avalik sektor

Riiklik asutus — NHS England, DHSC või detsentraliseeritud valitsus — kehtestab standardid, platvormid ja identiteedi taristu, millele kõik teised ehitavad, seega kajavad selle disainiotsused läbi kogu süsteemi. Valikud NHS loginis, GOV.UK One Loginis, volitatud juurdepääsu reeglites ja kirjete jagamise vaikeseadetes määravad, millised kaitsekontrollid on allavoolu üldse võimalikud. Vastutus on parlamendi ja avalikkuse ees ning ebaõnnestumise viis on riiklik vaikeseade, mis paljastab vaikselt riskirühma kuuluvaid kodanikke mastaabis. Valitsus peaks nõudma kaitset disaini kaudu teenusestandardites, rahastama jagatud komponente (turvalise aadressi käsitlemine, tundliku kirje summutamine) ning õigusaktide ja reguleerimise kaudu — 2023. aasta veebiohutuse seaduse ja Ofcomi kaudu — võtma haavatavad kasutajad sõnaselgelt reguleerimisalasse.

## Levinud ebaõnnestumise mustrid

- **Külge poogitud kaitse.** Kaitse käsitlemine poliitika-PDF-ina, mitte disaininõudena, nii et kontrollid puuduvad, kui risk saabub, ja töötajad improviseerivad aeglaseid käsitsi lahendusi.
- **Vaikimisi sees, väljapääsu pole.** Meeldetuletuste, kirjade ja teadete saatmine vaikimisi ilma kiire, töötaja rakendatava teeta nende summutamiseks või üldiseks muutmiseks riskirühma kuuluvate inimeste jaoks.
- **Kõik või mitte midagi volitatud juurdepääs.** Laia, püsiva volitatud juurdepääsu andmine ilma täpsuse, võtmevanuste ülevaatuse ja lihtsa tühistamiseta — jättes aegunud juurdepääsu ärakasutamiseks.
- **Nõrgad või pimedad identiteedikontrollid.** Kontroll liiga nõrk esinemise peatamiseks või liiga range, nii et see tõrjub riskirühma kasutajaid, ilma et jälgitaks sunni signaale, nagu jagatud seadmed.
- **Avaldused vastu võetud, kuid mitte edasi suunatud.** Sõnumite või modereeritud foorumite pakkumine ilma testitud, logitud, inimesega toetatud eskaleerimiseta kaitseteenustele, eriti väljaspool tööaega.
- **Nende tõrjumine, keda peate kaitsma.** „Vaikimisi digi“ ilma ohutu mittedigitaalse teeta, mis lõikab ära või seab ohtu väärkoheldud, segaduses ja vaesed.
- **Auditit pole, õppimist pole.** Juurdepääsu mitte logimine ja auditeerimine, nii et siseisikute väärkasutus jääb avastamata ja korduvaid riske ei ehitata kunagi välja.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Kaitse disaini kaudu | Ei arvestata; kaitse on eraldi poliitika | Juhuslikud ülevaatused mõnel tootel | Nimeline värav tarne elutsüklis kinnitusega | Värava järgimist mõõdetakse toodete lõikes KPI-dega ja kinnitust tagatakse kindlustamise nõukogus | Kaitsestsenaariumid juhivad avastust; riskid ehitatakse ennetavalt välja |
| Tundlike andmete peitmine | Summutamise või redigeerimise võimalust pole | Käsitsi, aeglased, süsteemipõhised lahendused | Tsentraalsed kontrollid, mida töötaja saab rakendada minutitega | Rakendamise aega ja katvust jälgitakse sihtide vastu, kontrolli tõhusust kinnitatakse | Tundlik käsitlemine automatiseeritud ja järjepidev kogu varade ulatuses |
| Volitatud ja delegeeritud juurdepääs | Lai, püsiv, valitsemata | Mõned piirangud, käsitsi ülevaatus | Täpne, ajaliselt piiratud, vanuse/teovõime ülevaatuse käivitajad | Ülevaatuse ja tühistamise KPI-sid jälgitakse; tähtaja ületanud või ebatavalisi andmisi juhitakse aktiivselt | Pidev ülevaatus; tühistamine ja üleminekud suuresti automatiseeritud |
| Eskaleerimine ja asutustevaheline | Digikanalitest määratletud teed pole | Tee on olemas, kuid testimata või ainult tööajal | Logitud 24/7 tee, integreeritud MASH-i ja juhtidega | Suunamiste mahtu ja lõpetamisaegu mõõdetakse ja juhitakse kokkulepitud standardite vastu | Suunamisi jälgitakse lõpuni; mustrid voolavad disaini |
| Töötajate võimekus ja audit | Digitaalse kaitse koolitust ega juurdepääsuauditit pole | Mõningane koolitus; ainult reaktiivne audit | Rollipõhine koolitus; korrapärased ennetavad auditid | Koolituse katvust ja auditi leide jälgitakse mõõdikutena, parandust juhitakse sulgemiseni | Pidev õppimissilmus auditist ja intsidentidest disaini |

## Kontrollnimekiri

- [ ] Igal teavet paljastaval funktsioonil on dokumenteeritud „mis siis, kui vale inimene seda näeb?“ ülevaatus kliinilise/kaitse kinnitusega.
- [ ] Eesliini töötaja saab summutada või muuta üldiseks teated ja märgistada tundliku aadressi minutitega, kõigis kanalites.
- [ ] Konkreetseid lookirjeid saab peita või redigeerida nimeliste volitatud esindajate eest, eemaldamata õiguspärast juurdepääsu.
- [ ] Volitatud juurdepääs on täpne, ajaliselt piiratud ja automaatselt üle vaadatud võtmevanustes (tavaliselt 11 ja 16) ning teovõime muutumisel.
- [ ] Isikusamasuse kontroll on riskiga proportsionaalne, kaitseb esinemise vastu ja jälgib sunni signaale.
- [ ] Testitud, logitud, inimesega toetatud eskaleerimistee kulgeb igast digikanalist MASH-i ja nimeliste kaitsejuhtideni, sealhulgas väljaspool tööaega.
- [ ] Majutatud kaaslastugi ja sõnumid omavad aktiivset modereerimist, teavitusvahendeid ja veebiohutuse seaduse järgimist.
- [ ] Eesliini ja kontaktkeskuse töötajad on koolitatud riski äratundmiseks ja sellele reageerimiseks digikanalite kaudu.
- [ ] Ohutu mittedigitaalne tee on olemas igaühele, kes ei saa või ei julge digiteed kasutada.
- [ ] Juurdepääs on logitud, väärkasutuse suhtes ennetavalt auditeeritud ja mustrid voolavad tagasi disaini.

## Peamised allikad

- **Care Act 2014 ja seadusjärgne hoolekande- ja toetusjuhend** — täiskasvanute kaitse õiguslik alus Inglismaal (Department of Health and Social Care).
- **Working Together to Safeguard Children** — asutustevaheline seadusjärgne juhend lastekaitse kohta (HM Government / Department for Education).
- **Mental Capacity Act 2005 ja selle praktikakoodeks** — raamistik otsuste ja volitatud juurdepääsu jaoks, kui teovõime on küsitav.
- **NHS Englandi juhised kaitse ning veebikonsultatsioonide / patsiendi veebijuurdepääsu kohta**, sealhulgas volitatud juurdepääs ja sunni riskid perearstiteenuste veebiteenustes.
- **Perevägivalla ja „safe surgeries“/kaitse disaini ressursid** — nt SafeLives, Refuge ja Domestic Abuse Act 2021 seadusjärgne juhend.
- **Online Safety Act 2023 ja Ofcomi praktikakoodeksid** — kohustused kasutajatevaheliste ja sisu majutavate teenuste jaoks.
- **NHS Digital Technology Assessment Criteria (DTAC)** ja NHS Service Standard — kaitse- ja ohutusootused digitervisetoodetele.
- **Digitaalne identiteet: NHS login ja GOV.UK One Login** identiteedi kindlustamise juhised.

## Viited

1. Safeguarding — Wikipedia — https://en.wikipedia.org/wiki/Safeguarding
2. Child protection — Wikipedia — https://en.wikipedia.org/wiki/Child_protection
3. Care Act 2014 — Wikipedia — https://en.wikipedia.org/wiki/Care_Act_2014
4. Mental Capacity Act 2005 — Wikipedia — https://en.wikipedia.org/wiki/Mental_Capacity_Act_2005
5. Domestic violence — Wikipedia — https://en.wikipedia.org/wiki/Domestic_violence
6. Controlling behavior in relationships (coercive control) — Wikipedia — https://en.wikipedia.org/wiki/Controlling_behavior_in_relationships
7. Stalking — Wikipedia — https://en.wikipedia.org/wiki/Stalking
8. Authentication — Wikipedia — https://en.wikipedia.org/wiki/Authentication
9. Identity verification service — Wikipedia — https://en.wikipedia.org/wiki/Identity_verification_service
10. Digital identity — Wikipedia — https://en.wikipedia.org/wiki/Digital_identity
11. Content moderation — Wikipedia — https://en.wikipedia.org/wiki/Content_moderation
12. Online Safety Act 2023 — Wikipedia — https://en.wikipedia.org/wiki/Online_Safety_Act_2023
13. Care Act 2014 and Care and Support Statutory Guidance — Department of Health and Social Care / GOV.UK — https://www.gov.uk/government/publications/care-act-statutory-guidance
14. Working Together to Safeguard Children — HM Government / Department for Education — https://www.gov.uk/government/publications/working-together-to-safeguard-children--2
15. Mental Capacity Act Code of Practice — Ministry of Justice / GOV.UK — https://www.gov.uk/government/publications/mental-capacity-act-code-of-practice
16. Patient online access and proxy access guidance — NHS England — https://www.england.nhs.uk/long-read/patient-online-access-to-general-practice/
17. Online Safety Act 2023: guidance and codes — Ofcom — https://www.ofcom.org.uk/online-safety
18. Digital Technology Assessment Criteria (DTAC) — NHS England — https://www.nhs.uk/digital-technology-assessment-criteria-dtac/
19. NHS login — NHS England — https://www.nhs.uk/nhs-services/online-services/nhs-login/
