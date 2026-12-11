# Teema 3.0 — Kasutajauuringud ja teenusedisain

**Tervishoius ja hoolekandes pole teenuse kasutajate ja pakkujate mõistmine esialgne viisakus, vaid peamine ohutuse, õigluse ja usalduse distsipliin, mis määrab, kas miski, mida ehitate, tegelikult aitab.**

## Miks see tervishoius ja hoolekandes oluline on

NHS Service Standardi esimene punkt, mis on päritud Government Digital Service'ilt (GDS), on „mõista kasutajaid ja nende vajadusi“. See on pandud esimeseks tahtlikult. Peaaegu iga välditav ebaõnnestumine digitaalses terviseteenuses taandub teenusele, mis on kavandatud eelduse, mitte inimeste kohta käiva tõendi ümber: broneerimisvoog, mis eeldab, et kõigil on nutitelefon ja stabiilne aadress, sümptomikontrollija, mida on valideeritud ainult sujuvalt inglise keelt lugevatel inimestel, koju saatmise kiri, mis on kirjutatud arstidele ja ulatatud hirmunud patsiendile.

Enamikus sektorites toodab kasutajate valesti mõistmine raiskamist. Tervishoius ja hoolekandes võib see tekitada kahju. Inimene, kes ei suuda veebis saatekirja lõpetada, ei jäta lihtsalt ostukorvi maha; ta võib jääda ilma abita, pöörduda hiljem ja haigemana või langeda ravitee küljest üldse välja. Kuna inimesed, kes abi kõige rohkem vajavad, on sageli need, kes suudavad halvasti kavandatud teenuses kõige vähem orienteeruda — eakad, kognitiivse häirega inimesed, kriisis olevad inimesed, inimesed, kes ei räägi inglise keelt, inimesed ilma digitaalse ligipääsuta —, laiendab halb disain aktiivselt ebavõrdsust. See seostub otse Teemaga 1.9 — Digikaasatus ja ligipääsetavus ning seepärast on kasutajauuringud selles sektoris valitsemisküsimus, mitte ainult disaini viisakus.

Terviseteenused on ka ebatavaliselt keerulised mõistmiseks. „Kasutaja“ pole harva üks inimene, kes tegutseb üksi. See on patsient ja lähedane, registratuuritöötaja ja perearst, ringkonnaõde ja haigla apteekri, igaühel erinevad vajadused, liikudes mööda ravitee, mis ületab organisatsioonide piire. Teenusedisain annab teile vahendid, et näha kogu seda süsteemi, mitte üht ekraani oma ees. Selle töö hea tegemine on see, kuidas teenite õiguse teha tõenduspõhiseid otsuseid (Teema 1.3 — Tõenduspõhised otsused), selle asemel et kaitsta arvamusi koosolekuruumis.

## Põhimõisted

[Kasutajakeskne disain](https://en.wikipedia.org/wiki/User-centered_design) (UCD) on raamistik, milles toote või teenuse kasutajate vajadustele, omadustele, ülesannetele ja keskkonnale pööratakse pidevat tähelepanu igas etapis, nii et teenus kohandub inimestega, mitte ei sunni inimesi end kohandama. Selle laiem sugulane, [inimkeskne disain](https://en.wikipedia.org/wiki/Human-centered_design) (HCD), rakendab sama filosoofiat tervetele süsteemidele, teenustele ja poliitikatele ning on kodifitseeritud rahvusvahelises standardis ISO 9241-210.

[Teenusedisain](https://en.wikipedia.org/wiki/Service_design) on praktika planeerida ja korraldada teenuse inimesed, taristu, kommunikatsioon ja materiaalsed komponendid, et parandada selle kvaliteeti ning teenuse ja kasutajate vahelisi interaktsioone. See erineb kitsamatest distsipliinidest — ja sõltub neist —: interaktsioonidisain kujundab, kuidas inimene liigub läbi üksiku liidese, ning sisudisain tagab, et sõnad, struktuur ja teave vastavad kasutajavajadusele kõige selgemal viisil. Teenusedisain suumib välja kogu teekonnale, sealhulgas osadele, mis toimuvad võrguväliselt, telefonil või töötajate vahel.

[Topeltteemant](https://en.wikipedia.org/wiki/Double_Diamond_(design_process_model)), mida populariseeris Ühendkuningriigi Design Council, kirjeldab disaini kahe seotud faasina: lahknev, siis koonduv mõtlemine: **avasta** (uuri probleemi laialt), **määratle** (koondu õigele lahendatavale probleemile), **arenda** (uuri võimalikke lahendusi) ja **tarni** (koondu ühele, mis toimib, ja lihvi seda). Esimene teemant kaitseb vale probleemi lahendamise eest; teine lahenduse halvasti ehitamise eest. See vastendub loomulikult Teemaga 3.4 — Avastusetapid.

Teie tõendid tulevad [kvalitatiivsest uurimistööst](https://en.wikipedia.org/wiki/Qualitative_research) — mittenumbrilised andmed, mis selgitavad, *miks* ja *kuidas* inimesed käituvad — ning kvantitatiivsest uurimistööst, mis ütleb, *kui palju* ja *kui sageli*. Kvalitatiivsed meetodid hõlmavad [kontekstuaalset uuringut](https://en.wikipedia.org/wiki/Contextual_inquiry) ja [etnograafiat](https://en.wikipedia.org/wiki/Ethnography), kus vaatlete inimesi nende päris keskkonnas; süvaintervjuusid; ning [kasutatavuse testimist](https://en.wikipedia.org/wiki/Usability_testing), kus vaatate inimest päris ülesandeid prototüübi või töötava teenusega proovimas. Kvantitatiivsed meetodid hõlmavad küsitlusi, analüütikat ja A/B testimist. Vajate mõlemat: numbrid näitavad, kus probleem on; lood näitavad, mis see on.

Leiud muudate kasutatavaks disainiartefaktide kaudu. [Persona](https://en.wikipedia.org/wiki/Persona_(user_experience)) on kasutajarühma tõenduspõhine, esinduslik iseloomustus. [Kasutajateekonna](https://en.wikipedia.org/wiki/User_journey) kaart jälgib inimese kogemust ajas ja kokkupuutepunktides, paljastades, kus vaev ja ärevus koonduvad. [Teenuse plaan](https://en.wikipedia.org/wiki/Service_blueprint) (service blueprint) laiendab teekonda „nähtavuse joone“ alla, et näidata töötajate esiplaani- ja tagaplaanitegevusi ning tugisüsteeme, mis iga sammu võimalikuks teevad.

Lõpuks on [kaastootmine](https://en.wikipedia.org/wiki/Co-production_(approach)) (co-production) lähenemine, kus patsiendid, lähedased ja avalikkus pole pelgalt konsulteeritud, vaid tõelised partnerid teenuse kontseptsioonis, kavandamises ja käitamises. NHS-is kattub see patsientide ja avalikkuse kaasamisega (PPI), ootusega, et inimesed, keda teenus puudutab, aitavad seda kujundada.

## Head tavad

1. **Alustage vajadusest, mitte lahendusest.** Pange kasutajavajadus kirja enne, kui keegi ekraani visandab või tehnoloogia nimetab. Hea vajaduse väide on väljendatud kasutaja vaatenurgast („Kui olen hiljuti koju saadetud, pean teadma, kellele helistada, kui mu haav näeb vale välja, et ma ei satuks tagasi erakorralisse meditsiini“). Kui te ei suuda vajadust uuringuga tõendada, töötate eelduse alusel — märgistage see nii ja minge ning testige seda, enne kui sellele raha kulutate.

2. **Uurige kogu teenust, mitte liidest.** Kaardistage teekond algusest lõpuni, sealhulgas telefonikõne, kiri, ootesaal ja meeskondadevaheline üleandmine. Koostage teenuse plaan, et nähtamatu tagaplaanitöö — töötajad, kes andmeid uuesti sisestavad, tulemusi jälitavad või katkise süsteemi ümber töötavad — muutuks nähtavaks. Enamik valu, mida patsiendid tunnevad, tekib organisatsioonide vahelistes õmblustes, kuhu üksiku ekraani ümberkujundamine ei ulatu.

3. **Kasutage segameetodeid ja triangulatsiooni.** Ühendage kvalitatiivne sügavus kvantitatiivse laiusega, et üks kontrolliks teist. Analüütika võib näidata suurt loobumist teatud sammus; intervjuud ja kasutatavuse seansid ütlevad, et see on seetõttu, et sõnastus vihjab tasule, mida pole. Ärge laske veenval anekdoodil andmeid üle trumbata ega suurel andmestikul mustri taga olevat inimlikku põhjust peita. Väikesed, sagedased uurimisringid löövad ühe suure uuringu, mis tuleb liiga hilja, et midagi muuta.

4. **Värvake äärtele, tahtlikult.** Kui värvate ainult enesekindlaid, digiliselt võimekaid, ingliskeelseid inimesi, ehitate teenuse, mis töötab neile ja tõrjub kõik teised. Seadke sõnaselged värbamiskvoodid eakatele, digiliselt tõrjutud, kliiniliselt haavatavatele, neurovähemuse ja abitehnoloogiat kasutavatele inimestele ning minge nende juurde, mitte oodake, et nad teie juurde tuleksid. Tehke koostööd heategevusorganisatsioonide, kogukonnarühmade ja kliiniliste meeskondadega, et jõuda inimesteni, keda te paneeli kaudu värvata ei saa.

5. **Tehke uurimistöö eetiliseks ja ohutuks disaini poolest.** Võtke teadlik nõusolek tõsiselt, selgitage selgelt, kuidas andmeid kasutatakse, ja laske inimestel igal ajal taganeda. Koostage kaitseplaan seanssideks kliiniliselt või emotsionaalselt haavatavate osalejatega, sealhulgas see, mida teete, kui keegi avaldab riski või satub ahastusse, ning makske osalejatele nende aja eest õiglaselt. Kui uurimistöö läheb üle tegevusteks, mis nõuavad ametlikku heakskiitu — näiteks patsientide kaasamine uurimissubjektidena —, kontrollige, kas kehtivad Health Research Authority (HRA) valitsemine ja eetikaheakskiit, ning kaasake oma Caldicott Guardian ja teabehalduse kolleegid varakult (vt Teema 1.7 — Teabehaldus, andmekaitse ja küberturve).

6. **Kaastootke, mitte ainult konsulteerige.** Liikuge üles redelil inimeste teavitamisest nende konsulteerimiseni ja tõelise võimu jagamiseni patsientide, lähedaste ja eesliini töötajatega kogu töö vältel. Tooge elukogemuse partnerid meeskonda avastusest alates, andke neile tõeline mõju otsustele ja hüvitage neile korralikult. Konsultatsioon palub inimestel reageerida teie valmis ideele; kaastootmine tähendab, et nad aitasid seda kujundada, mis toodab paremaid teenuseid ja palju suuremat usaldust.

7. **Käitage uurimistöö toiminguid jagatud taristuna.** Käsitlege „ResearchOps“ võimekusena, mitte tagantjärele mõttena: standardsed nõusolekuvormid, osalejate värbamise torujuhe, tasustamisprotsessid, eetika kontrollnimekirjad ja ennekõike otsitav uurimishoidla, kuhu leiud, klipid ja arusaamad salvestatakse ja märgistatakse. Ilma selleta uurivad kõik meeskonnad samu asju uuesti, arusaamad kaovad, kui inimesed edasi liiguvad, ning samadelt haavatavatelt osalejatelt küsitakse korduvalt samu küsimusi.

8. **Kavandage kaasavalt ja testige abitehnoloogiaga.** Kaasav uurimistöö ja ligipääsetav disain on sama distsipliin, nähtuna kahest otsast. Testige oma prototüüpe ekraanilugejate, suurenduse, ainult klaviatuuriga navigeerimise ja lihtsa keele sisuga ning kaasake puudega inimesed oma osalejate hulka standardina, mitte eriuuringuna. Web Content Accessibility Guidelines (WCAG) täitmine on põrand, mitte lagi; päris ekraanilugeja kasutaja ülesande lõpetamise vaatamine õpetab teile asju, mida kontrollnimekiri kunagi ei õpeta (Teema 1.9 — Digikaasatus ja ligipääsetavus).

9. **Sulgege ring arusaamast otsuse ja tooteni.** Uurimistöö loob väärtust ainult siis, kui see muudab, mida ehitatakse. Siduge arusaamad tööde nimekirjaga, et prioriseerimine peegeldaks vajaduse tõendeid (Teema 5.0 — Tootepõhine töö), ja andke uurimistulemused tagasi osalejatele ja töötajatele, et nad näeksid, et nende panus loeb. Hoidke nähtavat kirjet „mida me õppisime ja mida muutsime“, mis kaitseb tööd, kui prioriteete vaidlustatakse, ja ehitab organisatsiooni mälu.

## Küsimused meeskonnaga arutamiseks

1. **Kelle vajadustele me tegelikult kavandame ja kes puudub ruumist?** Enne uurimiskava heakskiitmist küsitlege valimit. Loetlege kõik inimtüübid, kes selle teenusega kokku puutuvad — patsiendid, lähedased ja konkreetsed töötajarollid — ning märkige ausalt, kelle kohta teil on tegelikud tõendid ja kelle kohta te oletate. Pöörake erilist tähelepanu inimestele äärtel: neile, kel pole digitaalset ligipääsu, kes on kriisis, kes ei räägi inglise keelt, kellel on kognitiivsed või meelepuuded. Küsige, mis kulub nendeni jõudmiseks ja milline oleks nendeni mitte jõudmise hind kahju ja ebavõrdsuse mõttes. Kui teie tõendibaas kaldub kergesti värvatavate poole, kaldub ka teie teenus. See on erinevus teenuse vahel, mis näib demos töötavat, ja selle vahel, mis töötab kogukonnas.

2. **Kus me ütleme „me eeldame“ ja nimetame seda „me teame“?** Koguge meeskond kokku ja loetlege uskumused, millest teie praegune plaan sõltub — selle kohta, kuidas inimesed käituvad, mida nad tahavad, mida nad saavad teha ja mis neid aitab. Iga uskumuse puhul küsige, mis tõendid teil on: kas see on otsene vaatlus, sidusrühma arvamus, tarnija väide või tõeliselt kellegi idee, mis on riietatud faktiks? Järjestage eeldused selle järgi, kui kahjulik oleks, kui need osutuksid valeks. Kõige riskantsemad testimata eeldused on see, kuhu teie järgmine uurimisring peaks minema, sest seal on raha ja ohutus kõige enam avatud. Eelduste sõnaselgeks tegemine on ebamugav, kuid palju odavam kui nende avastamine pärast käivitamist. Küps meeskond käsitleb „me eeldasime“ punase lipuna, mida uurida, mitte fraasina, mida kaitsta.

3. **Kuidas uurimistöö otsust muudab ja mis juhtub, kui see ei muuda?** On võimalik teha väga palju uurimistööd, mis ei muuda midagi, mis on halvem kui mitte teha, sest see tarbib heatahtlikkust ja osalejate aega. Iga kavandatud uuringu puhul leppige ette kokku, millist otsust see teavitab ja millised erinevad leiud viiksid teid teisiti tegutsema. Arutage, kes otsust omab, kuidas arusaamad temani jõuavad ja kas meeskond on tõeliselt valmis kurssi muutma — sealhulgas peatuma —, kui tõendid selles suunas osutavad. Mõelge, kuidas hoiate arusaama elus: hoidla, mida keegi ei otsi, on surnuaed. Rääkige sellest, kuidas annate leide tagasi osalejatele ja eesliini töötajatele, et kaasamine tunduks tõeline, mitte kurnav. Kui aus vastus on, et otsus on juba tehtud, öelge seda ja säästke kõigi vaeva.

4. **Kas uurime kogu teenust või ainult osa, mida juhtumisi omame?** Enamik kahju ja frustratsiooni, mida patsiendid kogevad, tekib õmblustes — kirja ja telefoniliini vahel, esmase ja teisese abi vahel, digitaalse esiukse ja inimese vahel, kes peab uuesti sisestama, mida see jäädvustas. Küsige ausalt, kui kaugele teie uurimistöö ulatub: kas see peatub teie ekraani serval või järgib inimest ootesaali, kõnekeskusesse ja töötajate tagaplaanitöösse, kes teenust toetavad? Arutage, kas olete tegelikult varjutanud registratuuritöötajaid, broneerimisametnikke ja õdesid, kelle kõrvalekalded hoiavad ravitee elus, sest nende nähtamatu töö on tavaliselt koht, kus tegelik disainiprobleem asub. Olge ettevaatlik mugava ulatuse suhtes, mis vastab teie meeskonna pädevusele, mitte patsiendi teekonnale, sest organisatsioonide piirid on täpselt see koht, kus vastutus aurustub. Aus vastus nimetab teekonna osad, mida te ei näe, ja kohustub teenuse plaanile, mis teeb tagaplaani nähtavaks, isegi kui see seostub süsteemidega, mida te ei kontrolli. Õmbluste välja jätmine on see, kuidas ekraani ümberkujundamine ei lahenda midagi.

5. **Kuidas hoiame osalejad ohutuna ja kas käsitleme nende aega ja lugusid kuluna, mida võlgneme?** Uurimistöö tervishoius ja hoolekandes puudutab rutiinselt inimesi, kes on haiged, hirmunud, leinas või kriisis, ning halvasti käsitletud seanss võib teha tõelist kahju või uuesti traumeerida. Arutage oma kaitseplaan enne väljatööd läbi: mida teete, kui osaleja avaldab riski või satub ahastusse, kes on valves ja millal peatate seansi inimese, mitte uuringu huvides. Uurige nõusolekut kui jätkuvat suhet, mitte allkirjastatud vormi — inimesed peavad mõistma, kuidas nende andmeid ja sõnu kasutatakse, ja saama igal ajal karistuseta taganeda. Arutage tasu otse, sest haavatavatelt inimestelt oma aja tasuta andmise ootamine on nii kurnav kui ka kallutab teie valimi nende poole, kes saavad endale vabatahtlikkust lubada. Mõelge, kas küsite samadelt üleuuritud kogukondadelt jälle samu küsimusi ja mida võlgnete neile vastutasuks. Aus vastus käsitleb hoolt, nõusolekut ja õiglast hüvitist töö tegemise vaieldamatute tingimustena, mitte valikulise lihvina.

6. **Kui tõendid põrkuvad sellega, mida juhtkond, arst või tarnija tahab, kelle versioon võidab?** Uurimistöö teenib oma koha just siis, kui see toob ebamugavaid leide, ja see on hetk, kui organisatsiooni raskusjõud tõmbab kõige tugevamalt nende matmise poole. Arutage, mis teie meeskonnas tegelikult juhtub, kui uuring läheb vastuollu äriplaani, kõrgema arsti intuitsiooni või tarnija teekaardiga: kas leidu uuritakse või julgustatakse uurijat vaikselt seda pehmendama? Uurige, kui sõltumatud teie uurijad tegelikult on — kas nad saavad teatada, et lipulaevatoode tõrjub inimesed, kelle jaoks see oli mõeldud, ilma et see maksaks neile nende positsiooni või järgmise lepingu. Nimetage survet ausalt, sealhulgas ärilised ajendid, põhjendamatu kulu ja vastumeelsus avada uuesti otsust, mis tundus lahendatud. Mõelge kaitsemeetmete sisseehitamisele: leiud jagatakse toorena laiema meeskonnaga, nähtav kirje sellest, mida õpiti, ja tee ebamugavatele tõenditele jõuda otsustajateni filtreerimata. Aus vastus möönab, kus meeskond on varem lasknud autoriteedil või ärisurvel tõendid üle sõita, ja ütleb, mida ta järgmine kord teisiti teeb.

## Praktikas: näide tervishoiust ja hoolekandest

Integreeritud hooldussüsteem (ICS) tahab vähendada vahelejäänud ambulatoorseid vastuvõtte, mis on ilmajäetud linnapiirkonnas kõrged. Ilmne lahendus laual on uus SMS-meeldetuletus ja iseteeninduslik ümberbroneerimise rakendus. Tarnejuht nõuab enne eelarve kinnitamist kahenädalast avastust.

Meeskond värbab tahtlikult äärtele: lisaks enesekindlatele nutitelefoni kasutajatele kaasavad nad eaka mehe, kes jagab oma naisega ühte telefoni, naise, kes loeb vähe inglise keelt ja toetub oma täiskasvanud tütrele kirjade tõlkimisel, ning mehe ajutises majutuses, kelle aadress muutub igakuiselt. Nad viivad läbi kontekstuaalset uuringut inimeste kodudes ja varjutavad registratuuri- ja broneerimistöötajaid kaks päeva. Teenuse plaan paljastab tagaplaani tõe: vastuvõtukirjad genereeritakse tsentraalselt ja postitatakse, jõudes sageli kohale pärast vastuvõttu inimestele, kes kolivad; „kinnitatud“ mobiilinumbrid patsiendi loos on aastaid aegunud; ja registratuuritöötajad kulutavad tunde parandusi uuesti sisestades, mis ei jõua kunagi lähtesüsteemi.

Teekonnakaart näitab, et enamikku „vahelejäänud“ vastuvõtte ei pakutud kunagi tõeliselt — inimesed ei teadnud, ei saanud läbi telefoniliinil, mis avaneb kell 8, või ei saanud endale lubada bussi sel päeval. Eeldus, et patsiendid valisid mitte kohale tulla, variseb vaatluse all kokku. Elukogemuse paneel, kes kaastoodab iganädalaselt, märgib, et ümberbroneerimise rakendus tõrjuks välja täpselt need inimesed, kes praegu vastuvõtte vahele jätavad.

Meeskond raamib probleemi ümber „meenutage inimestele paremini“ pealt „tehke võimalikuks oma vastuvõtust teada saada, selleni jõuda ja seda endale lubada“. Nad ehitavad endiselt meeldetuletused, kuid parandavad ka aadressi- ja telefoninumbri andmevoogu, lisavad tagasihelistamise võimaluse, pakuvad vastuvõtte kodule lähemal ning kirjutavad kirja ümber lihtsas keeles tõlketeega. Nõusolek, kaitse ja teabehalduse heakskiit korraldati enne ühtki kodukülastust, Caldicott Guardianiga konsulteerides. Leiud, anonüümitud klipid ja plaan lähevad jagatud hoidlasse, et järgmine meeskond pärib teadmised. Vahelejäänud vastuvõtud vähenevad — ja, mis olulisem, need vähenevad kõige rohkem inimeste seas, keda kõige rängemalt alt veeti.

## Sektorivaated

### Iduettevõte

Digitervise iduettevõte elab või sureb tõelise kasutajavajaduse kiire leidmisega ja selle eelis on kiirus. Te saate läbi viia partisaniliku kasutatavuse seansse ja iganädalasi intervjuusid ilma raske protsessita ning peaksite seda tegema, sest vale asja ehitamine on kõige tavalisem viis, kuidas varased ettevõtted surevad. Oht on segi ajada varajaste kasutuselevõtjate entusiasmi — tavaliselt noored, digiliselt enesekindlad ja terved — kliinilise rahvastiku laiapõhjalise vajaduse tõendiga. Värvake vähemalt mõned tõeliselt esindavad ja haavatavad kasutajad varakult, isegi kui see on aeglane ja kallis, ja hoidke esimesest päevast kerget hoidlat, et raskelt võidetud arusaam ei kaoks järgmises pöördes. Kui plaanite NHS-ile müüa, on kogu teenuse ja selle ohutuskonteksti mõistmine see, mis eraldab demot juurutatavast tootest.

### Väikeettevõte

Väljakujunenud väike teenuseosutaja — perearstipraksis, kogukonnaapteek, hooldekodu, koduhooldusasutus või ühe asukohaga kliinik — teenindab juba iga päev päris patsiente, kuid tal on harva disainer, uurija või eraldi IT-võimekus, kelle poole pöörduda. Ametlik kasutajauuring tundub luksusena, kuid need organisatsioonid hoiavad midagi, mida iduettevõte kadestaks: registratuuritöötaja, praksisejuht ja arstid, kes räägivad teenusekasutajatega pidevalt ja oskavad täpselt öelda, kus praegune protsess laguneb. Praktiline käik on teha see igapäevane kontakt tahtlikuks — pidage lihtsat logi küsimustest ja kaebustest, mida inimesed tõstatavad, käige teekond ise läbi esiuksest järelkontrollini ja kontrollige iga uue tarnija toodet selle vastu, kuidas teie kõige haavatavamad patsiendid tegelikult käituvad, mitte demo vastu. Peate siiski täitma samu nõusoleku-, kaitse- ja ligipääsetavuskohustusi kui suur haiglaühendus, seega toetuge jagatud NHS-i mallidele ja standarditele, mitte leiutage oma. Süsteemi valimine, mis on tõeliselt kavandatud patsientide ja töötajate ümber, ning vastu seismine, kui see pole, on suurima mõjuga uurimisotsus, mille väike teenuseosutaja teeb.

### Suurorganisatsioon

Suurel teenuseosutajal või tarnijal on mastaap, olemasolevad kasutajad ja rikkalikud andmed, kuid sageli on uurimistöö killustatud meeskondade vahel, kes ei jaga kunagi, mida nad õpivad. Võimalus on tõeline uurimistöö toimingute funktsioon: jagatud hoidla, standardsed eetika- ja nõusolekuprotsessid, hallatud osalejate kogum ja distsipliin triangulatsiooniks kvalitatiivse arusaamaga analüütikaga, mis teil juba on. Risk on uurimisteater — uuringud, mis tellitakse juba tehtud otsuste õigustamiseks, või personad, mis trükitakse plakatitele, mida keegi ei kasuta. Nõudke, et uurimistöö seostuks tõeliste otsuste ja tööde nimekirjaga, ning kaitske uurijate sõltumatust, et nad saaksid ebamugavatest leidudest teatada ilma karjääririskita.

### Avalik sektor

Ühendkuningriigi valitsuses ja NHS-is pole kasutajakeskne disain valikuline: NHS Service Standard ja GDS-i teenusehindamised nõuavad, et näitaksite, et mõistate kasutajaid ja nende vajadusi, ning teenuseid hinnatakse selle vastu faasipiiridel. See on tugevus, sest see annab uurijatele mandaadi ja koha laua ääres. Kohustused ulatuvad vastavusest sügavamale: avalikud teenused peavad töötama kogu rahvastiku, sealhulgas kõige tõrjutumate jaoks, mis teeb kaasava värbamise ja kaastootmise kohustuseks, mitte viisakuseks. Töötage avalikult, avaldage leiud, kus saate, ning olge valvas seadusjärgsete kaasamise ja võrdõiguslikkuse kohustuste suhtes. Ebaõnnestumise viis on teenusehindamise käsitlemine tõkkena, mille ületada, mitte tõelise testina selle kohta, kas olete mõistnud inimesi, keda teenindate.

## Levinud ebaõnnestumise mustrid

- **„Me eeldasime“ riietatud faktiks.** Otsused, mis on ehitatud sidusrühma arvamusele või tarnija väidetele, ilma kasutajatõenditeta ja ilma et keegi neid kahte eristaks.
- **Ainult kättesaadavate värbamine.** Valimid, mis kaldub digiliselt enesekindlate, ingliskeelsete, tervete inimeste poole, nii et teenus tõrjub neid, kes seda kõige rohkem vajavad.
- **Liidese tunnelnägemine.** Ekraani ümberkujundamine, eirates kirju, telefoniliine, töötajate kõrvalekaldeid ja organisatsioonidevahelisi üleandmisi, kus tegelik valu asub.
- **Uurimisteater.** Uuringud, mis tehakse juba tehtud otsuse õigustamiseks või hindamise rahuldamiseks, ilma valmisolekuta kurssi muuta.
- **Konsultatsioon, mis maskeerub kaastootmiseks.** Patsientidele valmis disaini näitamine ja nende reaktsiooni nimetamine „kaasamiseks“, jagamata kunagi tõelist võimu.
- **Arusaamade surnuaed.** Leiud, mis jäävad slaidiloenditesse ja üksikisikute mällu, nii et meeskonnad uurivad samu küsimusi uuesti ja põletavad osalejate heatahtlikkust.
- **Kurnav uurimistöö.** Inimeste aja ja lugude võtmine, mõnikord valusatel teemadel, ilma nõusolekuhoolduse, kaitse, õiglase tasuta või kunagi neile ütlemata, mis muutus.
- **Ligipääsetavus tagantjärele mõttena.** Testimine ainult võimekate kasutajatega ja WCAG auditi külge poogitamine lõpus, selle asemel et disainida ja uurida kaasavalt algusest peale.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Vajaduse tõendid | Otsused põhinevad eeldusel ja arvamusel | Aeg-ajalt uurimistöö, sageli pärast ehitust | Uurimistöö eelneb ehitusele; eeldused sõnaselged ja testitud | Tõendite katvust ja eeldusriski jälgitakse; tõendibaasi lünki juhitakse aktiivselt kokkulepitud lävendite vastu | Pidev avastus toidab elavat tõendibaasi; vajadusi kontrollitakse aja jooksul uuesti |
| Disaini ulatus | Üksikud ekraanid ja vormid | Teekonnad kaardistatud mõne teenuse jaoks | Teekonnad algusest lõpuni ja teenuse plaanid, sealhulgas tagaplaan | Plaane hoitakse ajakohasena ja nende üleandmispunkte mõõdetakse, õmbluste valu seiratakse ja omatakse | Terved organisatsioonidevahelised ravi teed kavandatud ja mõõdetud koos |
| Osalejate kaasamine | Mugavusvalim kergesti kättesaadavatest kasutajatest | Teadlikkus lünkadest; mõningane ulatus | Sõnaselged kvoodid tõrjutud ja haavatavatele rühmadele; abitehnoloogia testimine | Värbamist kaasatuse kvootide vastu mõõdetakse ja kinnitatakse; esindatuse lünki raporteeritakse ja parandatakse | Kaastootmine elukogemuse partneritega põimitud avastusest alates |
| Uurimistöö toimingud | Juhuslik, inimese kohta | Jagatud mallid ja mõningane eetikapraktika | ResearchOps funktsioon: hoidla, nõusolek, kaitse, värbamise torujuhe | Hoidla kasutust, nõusoleku vastavust ja kaitsekontrolle seiratakse määratletud standardite vastu | Hoidlat kasutatakse aktiivselt meeskondade vahel; arusaamade taaskasutus on norm |
| Mõju otsustele | Uurimistöö muudab harva midagi | Leiud teavitavad mõnikord tööde nimekirja | Arusaamad seotud prioriseerimisega ja tagasi antud osalejatele | Uurimistöö mõju otsustele jälgitakse, iga uuringu otsus ja tulemus registreeritakse ning vaadatakse üle | Tõendid nähtavalt juhivad ja mõnikord peatavad investeerimisotsuseid |

## Kontrollnimekiri

- [ ] Kasutajavajadus on kirjutatud kasutaja vaatenurgast ja toetatud tõenditega, mitte eeldusega.
- [ ] Olete tuvastanud iga kasutajatüübi — patsiendid, lähedased ja iga töötajarolli — ning teate, kus teie tõendid on õhukesed.
- [ ] Värbamine hõlmab digiliselt tõrjutud, kliiniliselt haavatavaid, mitteingliskeelseid ja abitehnoloogia kasutajaid sõnaselge kvoodi alusel.
- [ ] Teadlik nõusolek, kaitseplaanid, õiglane osalejatasu ja teabehalduse heakskiit on paigas enne väljatööd; HRA ja Caldicotti teed kontrollitud, kus asjakohane.
- [ ] Olete kaardistanud teekonna algusest lõpuni ja koostanud teenuse plaani, mis näitab esi- ja tagaplaani.
- [ ] Kvalitatiivseid ja kvantitatiivseid meetodeid kasutatakse koos ja triangulatsioonis.
- [ ] Prototüüpe testitakse päris abitehnoloogia ja lihtsa keele sisuga.
- [ ] Patsiendid ja töötajad kaastoodavad tööd tõelise mõjuga, mitte ainult konsulteerimisega.
- [ ] Otsitav uurimishoidla hoiab leide, on märgistatud ja seda tegelikult kasutavad teised meeskonnad.
- [ ] Igal uuringul on nimeline otsus, mida see teavitab, ning on nähtav kirje sellest, mida õppisite ja mida muutsite.

## Peamised allikad

- NHS Service Standard — NHS England — riiklik standard, mille esimene punkt on mõista kasutajaid ja nende vajadusi.
- GOV.UK Service Manual — Government Digital Service — praktilised juhised kasutajauuringute, kasutajavajaduste ja teenuste kasutaja-esimeseks käitamise kohta.
- Design Council: Framework for Innovation (Topeltteemant) — Design Council — avasta, määratle, arenda, tarni kanooniline kirjeldus.
- ISO 9241-210: Human-centred design for interactive systems — International Organization for Standardization — HCD protsessi rahvusvaheline standard.
- Health Research Authority guidance — HRA — valitsemine ja eetikaheakskiit patsiente ja avalikkust hõlmava uurimistöö jaoks.
- NIHR guidance on patient and public involvement and co-production — National Institute for Health and Care Research — standardid inimeste kaasamiseks tervishoiu uurimistöösse ja teenusedisaini.

## Viited

1. NHS Service Standard — NHS England — https://service-manual.nhs.uk/standards-and-technology/service-standard
2. Government Service Manual: User research — Government Digital Service — https://www.gov.uk/service-manual/user-research
3. Framework for Innovation: The Double Diamond — Design Council — https://www.designcouncil.org.uk/our-resources/the-double-diamond/
4. User-centered design — Wikipedia — https://en.wikipedia.org/wiki/User-centered_design
5. Human-centered design — Wikipedia — https://en.wikipedia.org/wiki/Human-centered_design
6. Service design — Wikipedia — https://en.wikipedia.org/wiki/Service_design
7. Double Diamond (design process model) — Wikipedia — https://en.wikipedia.org/wiki/Double_Diamond_(design_process_model)
8. Qualitative research — Wikipedia — https://en.wikipedia.org/wiki/Qualitative_research
9. Contextual inquiry — Wikipedia — https://en.wikipedia.org/wiki/Contextual_inquiry
10. Ethnography — Wikipedia — https://en.wikipedia.org/wiki/Ethnography
11. Usability testing — Wikipedia — https://en.wikipedia.org/wiki/Usability_testing
12. Persona (user experience) — Wikipedia — https://en.wikipedia.org/wiki/Persona_(user_experience)
13. User journey — Wikipedia — https://en.wikipedia.org/wiki/User_journey
14. Service blueprint — Wikipedia — https://en.wikipedia.org/wiki/Service_blueprint
15. Co-production (approach) — Wikipedia — https://en.wikipedia.org/wiki/Co-production_(approach)
16. ISO 9241-210: Ergonomics of human-system interaction — Human-centred design for interactive systems — International Organization for Standardization — https://www.iso.org/standard/77520.html
17. Health Research Authority — HRA — https://www.hra.nhs.uk/
18. Patient and public involvement and engagement — National Institute for Health and Care Research — https://www.nihr.ac.uk/patients-carers-and-the-public
