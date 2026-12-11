# Teema 3.4 — Avastusetapid

**Ühe lausega:** avastus on distsiplineeritud, ajaliselt piiratud pingutus mõista oma kasutajaid ja tegelikku probleemi *enne*, kui pühendate raha, kliinilist riski või mainet lahenduse ehitamisele.

## Miks see tervishoius ja hoolekandes oluline on

Enamikus sektorites raiskab vale asja ehitamine raha. Tervishoius ja hoolekandes võib see raisata ka kliinilist aega, kinnistada tervise ebavõrdsust ja — äärmuslikul juhul — kahjustada patsiente. Digiteenus, mis eeldab, et igal kasutajal on nutitelefon, usaldusväärne lairibaühendus ja enesekindel inglise keel, tõrjub vaikselt nõrgad, vaesed ja [digiliselt tõrjutud](https://en.wikipedia.org/wiki/Digital_divide): täpselt need inimesed, keda NHS ja sotsiaalhoolekanne teenindama peavad. Avastus on koht, kus saate selle teada paari uurimisnädala hinnaga, mitte pärast riiklikku kasutuselevõttu.

Tervishoiu- ja hoolekandekulutused on usalduse alusel hoitav avalik raha ning suur osa sellest voolab seadusjärgsete kohustuste kaudu: [NHS-i põhikiri](https://en.wikipedia.org/wiki/NHS_Constitution_for_England), avaliku sektori võrdõiguslikkuse kohustus [2010. aasta võrdõiguslikkuse seaduse](https://en.wikipedia.org/wiki/Equality_Act_2010) alusel ning Caldicotti põhimõtted konfidentsiaalse patsiendiandmete käitlemiseks. Avastus on etapp, kus testite, kas kavandatud teenust on *vaja*, kas see on *seaduslik*, *ohutu* ja *õiglane* — enne kui nendele küsimustele vastamine muutub kalliks. Selle vahelejätmine ei kõrvalda küsimusi; see lükkab need ainult punkti, kus aus vastus on poliitiliselt vastuvõetamatu.

NHS Digital Service Standard ja GOV.UK Service Manual teevad mõlemad avastuse mis tahes kasutajale suunatud digiteenuse kohustuslikuks esimeseks faasiks just sel põhjusel. See pole bürokraatlik teater. See on odavaim kindlustus, mille te kunagi ostate.

## Põhimõisted

**Avastus, määratletud.** Avastus on lühike (tavaliselt 6–10 nädalat) faas, mille eesmärk on mõista probleemiruumi: kes on kasutajad, mida nad teha püüavad, mis neid takistab, mis juba olemas on ja kas üldse on probleem, mida väärib lahendada. Selle väljund on *arusaamine ja tõendid*, mitte toode. Hea avastus võib õigustatult järeldada „ära tee midagi“ või „see on poliitikaprobleem, mitte digitaalne“.

**Topeltteemant.** [Design Council'i](https://en.wikipedia.org/wiki/Design_Council) [topeltteemant](https://en.wikipedia.org/wiki/Double_Diamond_(design_process_model)) (2005) raamib disaini kahe seotud teemandina. Esimene — **Avasta** ja siis **Määratle** — lahkneb, et probleemi laialt uurida, ning koondub siis, et see täpselt raamida. Teine — **Arenda** ja siis **Tarni** — lahkneb lahenduste uurimiseks ning koondub siis ühe ehitamiseks. Avastus kui tarnefaas asub peaaegu täielikult esimeses teemandis. Korduv ebaõnnestumine on meeskonnad, kes tormavad teise teemanti enne, kui esimene on lõppenud.

**Kasutajavajadus versus sidusrühma soov.** *Kasutajavajadus* on midagi, mida inimene püüab saavutada, väljendatud tema vaatenurgast („Pean teadma, et mu vastuvõtt on kinnitatud, et ma ei võtaks tööpäeva asjata vabaks“). *Sidusrühma soov* on funktsioon või lahendus, milles keegi on juba otsustanud („me vajame rakendust“). Avastuse põhidistsipliin on soovide tõlkimine tagasi vajadusteks, sest vajadused on stabiilsed ja lahendused on odavad ning omavahel asendatavad, kui vajadus on selge.

**Probleemi raamimine.** See, kuidas probleemi sõnastate, piirab iga lahendust, mida kaalute. „Patsiendid jätavad vastuvõtud vahele“ kutsub esile meeldetuletusrakenduse. „Patsiendid ei saa kergesti ümber korraldada vastuvõtte, mis neile enam ei sobi“ kutsub esile iseteenindusliku ümberbroneerimise. Sama sümptom, erinev probleem, radikaalselt erinev teenus. Avastus teenib oma koha suuresti selle [probleemipüstituse](https://en.wikipedia.org/wiki/Problem_statement) kvaliteedis, mille see toodab.

**Eeldused, hüpoteesid ja tõendid.** Iga projekt toetub eeldustele. Avastus teeb need sõnaselgeks, järjestab riski järgi ja testib kõige riskantsemaid päris kasutajatega. Eesmärk pole kindlus — see on saavutamatu —, vaid *vähenenud ebakindlus asjades, mis projekti uputaksid*.

## Head tavad

1. **Alustage probleemist, mitte lahendusest.** Kirjutage probleemipüstitus enne, kui keegi tehnoloogiat nimetab. Kui rahastustaotlus, juhatuse dokument või tarnija pakkumine juba määrab „rakenduse“ või „portaali“, käsitlege seda eeldusena, mida testida, mitte otsusena, mida rakendada. Lahendused, milleni jõutakse enne probleemi mõistmist, on peaaegu alati kellegi harjumus, mitte kasutaja vajadus.

2. **Tehke päris [kasutajauuringut](https://en.wikipedia.org/wiki/User_research) päris kasutajatega.** Intervjueerige ja vaadelge inimesi, kes teenust tegelikult kasutavad — patsiendid, lähedased, registratuuritöötajad, ringkonnaõed, sotsiaaltöötajad — nende päris kontekstis, mitte juhtide töötuba, kes räägivad nende nimel. Sihtige sügavust, mitte mahtu; tosin hästi valitud [kontekstuaalset intervjuud](https://en.wikipedia.org/wiki/Contextual_inquiry) paljastab rohkem kui tuhandevastuseline küsitlus. Värvake tahtlikult kasutajaid, kellele on kõige raskem ligi pääseda, sest just neid teenus kõige sagedamini alt veab.

3. **Kaardistage kogu teenus, mitte digitaalne riba.** Kasutajad kogevad teenust algusest lõpuni — saatekiri, hindamine, ravi, järelkontroll —, mille üks samm on teie digitaalne komponent. Kaardistage praegune teekond üle iga kanali ja organisatsiooni, sealhulgas paberi-, telefoni- ja silmast silma osad. Digimuudatused ebaõnnestuvad rutiinselt, sest need optimeerivad ühte sammu ja lõhuvad kaks selle mõlemal pool.

4. **Raamige probleem sõnaselgelt ja saage selles kokkulepe.** Koostage kirjalik probleemipüstitus ja selle taga olevad tõendid ning saage sõnaselge nõusolek oma kõrgemalt toetajalt. See artefakt on teie leping: see määratleb, mida „valmis“ järgmistes faasides tähendab, ja annab teile positsiooni öelda ei mahule, mis ei teeni kokkulepitud probleemi.

5. **Mõõtke võimalust ja riski ausalt.** Hinnake, kui palju inimesi on mõjutatud, kui rängalt ja mis see süsteemile täna maksab. Siduge see riskidega, mida lahendus sisse tooks — kliiniline, teabehaldus, õiglus, tarne. Juhid rahastavad avastusi; nad *otsustavad* kaitstava võimaluse-ja-riski pildi alusel, seega andke neile selline.

6. **Kavandage äärtele esimesest päevast.** Värvake uurimisosalisi üle digikaasatuse spektri, testige [Web Content Accessibility Guidelines](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) (WCAG 2.2 AA) ootuste vastu varakult ning käsitlege abistatud digi- ja võrguväliseid teid esmaklassilistena, mitte tagantjärele mõttena. Tervishoius ja hoolekandes on tõrjutud kasutaja sageli suure vajadusega kasutaja; teenus, mis töötab ainult enesekindlatele ja ühendatutele, laiendab ebavõrdsust.

7. **Hoidke see multidistsiplinaarne ja ajaliselt piiratud.** Komplekteerige avastus kasutajauurija, teenusedisaineri, tooteinimese, tehnilise arhitekti ja — kõige jaoks, mis puudutab hooldust — kliinilise ja teabehalduse sisendiga. Piirake aega kõvasti (nädalad, mitte kvartalid), et sundida koondumist. Lõputu avastus on hoiatusmärk, et meeskond väldib otsust.

8. **Pange kirja, mis paneks teid peatuma.** Leppige algusest peale kokku tingimustes, mille korral aus soovitus oleks „ärge jätkake“: tõelist kasutajavajadust pole, ületamatu teabehalduse või ohutuse tõke, parem mittedigitaalne lahendus või probleem, mida omab teine meeskond. Avastus, mis *ei saa* soovitada peatumist, ei ole avastus; see on eelnevalt õigustatud ehitus.

## Küsimused meeskonnaga arutamiseks

1. **Mida peaksime avastuses nägema, et aus soovitus oleks „ärge jätkake“, ja kas kellelgi selles ruumis on positsioon seda öelda?**
   Peatumistingimused on väärtusetud, kui neid ei saa kasutada, ja tervishoius ja hoolekandes on surve neid mitte kasutada tugev: direktor on rakenduse välja kuulutanud, tarnijaleping on pooleldi allkirjastatud või rahastusaken sulgub, kui meeskond kõhkleb. See küsimus sunnib meeskonda nimetama konkreetseid tõendeid — tõelise kasutajavajaduse puudumine, ületamatu teabehalduse või kliinilise ohutuse tõke, parem mittedigitaalne lahendus, probleem, mida omab teine teenus —, mis pööraksid soovituse peatumiseks, ja panema need kirja enne uurimistöö algust, et neid ei saaks hiljem vaikselt ümber määratleda. Arutamist väärt pinge on sponsori kindlustunde ja uurija sõltumatuse vahel: avastus, mis struktuuriliselt ei saa öelda ei, on eelnevalt õigustatud ehitus, mis kannab avastuse rõivaid. Mõelge, kes kaitseb uurija leide redigeerimise eest, kas kõrvaline vaatab tõendid üle ja milline oli viimane avastus, mille teie organisatsioon tegelikult peatas — kui sellist pole, on see iseenesest leid. Aus vastus tuvastab tegelikud põhjused, miks „ei“ on siin raske, ja konkreetse mehhanismi (kokkulepitud peatumiskriteeriumid, sõltumatu väljakutse, sponsor, kes on avalikult õnnistanud peatumise võimalust), mis teeb selle ütlemise võimalikuks.

2. **Kes on kasutajad, keda me kõige tõenäolisemalt tõrjume, ja kuidas saame nad uurimistöösse, mitte ei lükka neid betale?**
   Tervishoius ja hoolekandes on tõrjutud kasutaja — nõrk, digiliselt tõrjutud, inimene, kellel on madal enesekindlus inglise keeles, lähedane, kes žongleerib kolme süsteemiga — ebaproportsionaalselt suure vajadusega kasutaja, keda teenus teenindama peab, seega kavandab mugavusvalim vaikselt ebavõrdsuse arhitektuuri. Kompromiss, mida arutada, on sügavus ja kaasatus versus ajakava ja värbamiskulu: kõige raskemini ligipääsetavateni jõudmine võtab aega, kogukonnapartnereid, ajendeid ning abistatud või võrguvälised uurimismeetodid, mille kiirustav avastus on kiusatuses „praegu“ vahele jätta. Konkreetsed nurgad hõlmavad digikaasatuse spektri sõnaselget kaardistamist, värbamist vabatahtliku sektori ja kliiniliste väravavahtide kaudu, mitte meililisti kaudu, ning abistatud digi- ja mittedigitaalsete teede käsitlemist esmaklassiliste leidudena, mitte tagantjärele mõtetena. Tasub nimetada avaliku sektori võrdõiguslikkuse kohustust ja Caldicotti konteksti, et kaasatust mõistetaks õigusliku ja eetilise kohustusena, mitte viisakusena. Hea vastus toodab nimelise värbamiskava, mis tahtlikult üle-valimib äärtel olevaid, ja selge väite selle kohta, milliseid kasutajaid meeskond käsitleb disaini raskuskeskmena.

3. **Kas oleme raaminud probleemi või oleme smugeldanud lahenduse probleemipüstitusse?**
   See, kuidas probleem on sõnastatud, piirab vaikselt iga lahendust, mida meeskond kaaluma hakkab — „patsiendid unustavad vastuvõtud“ kutsub esile meeldetuletusrakenduse, samas kui „patsiendid ei saa kergesti ümber korraldada vastuvõtte, mis neile enam ei sobi“ kutsub esile iseteenindusliku ümberbroneerimise ja ajapoliitika ülevaatuse —, seega on probleemipüstituse sõnastus koht, kus avastus teenib suurema osa oma kohast. Arutelu on selle üle, kas rahastustaotlus, juhatuse dokument või tarnija pakkumine on juba vastuse fikseerinud („rakendus“, „portaal“, „tehisaru triaaživahend“) ja riietanud selle vajaduseks, ning kas meeskonnal on distsipliin tõlkida see soov tagasi aluseks olevaks kasutaja eesmärgiks. Kasulikud nurgad hõlmavad lahenduse nimisõnade keelamist probleemipüstituses, kogu teenuse algusest lõpuni kaardistamist üle iga kanali ja organisatsiooni, nii et digitaalne riba nähakse kontekstis, ning kontrollimist, et iga väljendatud vajadus on väljendatud kasutaja, mitte organisatsiooni vaatenurgast. Tõendid loevad siin: raam peaks olema jälgitav selleni, mida päris kasutajad ütlesid ja tegid, mitte harjumuseni või strateegiaslaidini. Aus vastus kas kinnitab, et püstitus nimetab stabiilset kasutajavajadust tõenditega selle taga, või möönab, et lahendus on eeldatud, ja avab raami uuesti enne mis tahes alfa piiritlemist.

4. **Kas meil on õiged distsipliinid ruumis ja kas kliiniline ohutus ja teabehaldus kujundavad tööd, mitte ei kiida seda lõpus heaks?**
   Avastus, mille komplekteerivad ainult tootejuht ja tarnejuht, leiab toote- ja tarneprobleeme; kasutajad, arstid ja õiguslikud kohustused, keda see kunagi ruumi ei kutsu, muutuvad riskideks, mis ilmnevad kalliselt alfas või veelgi hullem, pärast käiku minekut. Pinge on selles, et tõeliselt multidistsiplinaarne meeskond — kasutajauurija, teenusedisainer, tehniline arhitekt, kliinilise ohutuse ametnik, teabehalduse ja Caldicotti ekspertiis — on napp, selle pärast võideldakse ja seda on aeglane kokku kutsuda, seega on meeskonnad kiusatuses „laenata“ arst tunniks või poogida teabehaldus viimase väravana külge. See järjestus on lõks: kliiniline ohutus ja teabehaldus on raamimise ajal disainida odavad ja ümbermuutmiseks hukatuslikult kallid, kui arhitektuur eeldab andmete voolamist üle organisatsiooni piiride. Konkreetsed nurgad hõlmavad kliinilise ohutuse ametniku nimetamist esimesest nädalast kõige jaoks, mis puudutab hooldust, andmekaitsealase mõjuhinnangu käsitlemist elava avastuse artefaktina, mitte hilisema formaalsusena, ning kontrollimist, kas inimesed, kes mõistavad eesliini töövoogu, on panustajad või pelgalt konsulteeritavad. Aus vastus nimetab, kes meeskonnas tegelikult on, millised kohustused on esindatud inimese, mitte linnukesega, ja kus avastus oleks pime, sest distsipliin puudub.

5. **Kuidas me teame, et avastus on lõppenud, ja mis takistab selle triivimist kuudeks või kahe nädala järel katkestamist?**
   Avastusel on kaks vastandlikku ebaõnnestumisviisi ja mõlemad puudutavad aega: piiramatu uuring, mis kaardistab kõik ja ei otsusta midagi, ning lühendatud kaks nädalat, mis kiirustab ette määratud järelduseni, sest tarnekuupäev fikseeriti enne uurimistöö algust. Topeltteemandi nõutav distsipliin on koondumine — teadmine, millal probleemi on piisavalt mõistetud kaitstava otsuse tegemiseks, mitte millal igale küsimusele on vastatud, sest kindlus on saavutamatu ja eesmärk on vähendada ebakindlust asjades, mis projekti uputaksid. Arutamist väärt kompromiss on sügavus versus hoog: nädalate kõva ajapiir sunnib meeskonda prioriseerima kõige riskantsemaid eeldusi, kuid liiga kitsas piir näljutab kaasavat, raskesti ligipääsetavat uurimistööd, mida see valdkond kõige rohkem vajab. Kasulikud nurgad hõlmavad otsuse, mida avastus peab teavitama, ja artefaktide kokkuleppimist, mida sponsor selle tegemiseks vajab, eelduste järjestamist, et piir kuluks sellele, mis loeb, ning otsustuspunkti nimetamist, selle asemel et lasta faasil tunnistamata alfasse tilkuda. Aus vastus ütleb, kui pikk piir on, mis näeb selle probleemi jaoks välja „piisavalt mõistetud“ ja kes lõpu välja kuulutab.

6. **Kui avastus lõpeb, kas saame anda rahastusnõukogule kaitstava pildi võimalusest ja riskist — või ainult loo?**
   Juhid ei rahasta mõistmist; nad rahastavad otsuseid ja avastus, mis toodab rikkalikke arusaamu, kuid mitte nõukogule loetavat ülevaadet sellest, kui paljusid see mõjutab, kui rängalt, mis see süsteemile täna maksab ja mida lahendus ohtu seaks, jätab otsuse sellele, kes räägib kõige enesekindlamat lugu. Pinge on uurija nüansirikaste, reservatsioonidega leidude ja nõukogu vajaduse vahel mõõdetud, võrreldava, kaitstava juhtumi järele — kui suruda liiga kõvasti kokku, kaotate õigluse ja ohutuse nüansid, mis olid mõte; kui keelduda kokku suruda, ei jõua tõendid kunagi inimesteni, kes raha jaotavad. Tervishoius ja hoolekandes peab pilt siduma võimaluse riskidega, mida lahendus sisse toob — kliiniline, teabehaldus, õiglus, tarne —, sest nõukogu, kes näeb ainult tulu, seatakse halba panusse. Konkreetsed nurgad hõlmavad mõjutatud rahvastiku mõõtmist päris andmete, mitte lootusrikka hinnangu põhjal, leidude jälgitavaks tegemist, et skeptik saaks neid jälgida tagasi selleni, mida kasutajad ütlesid, ning soovituse (sealhulgas „ärge jätkake“ või „tehke alfas see kitsam asi“) raamimist terminites, mille alusel järgmine faas saab tegutseda. Aus vastus näitab, et meeskond suudab liikuda tõenditelt soovituseni, mida rahastusnõukogu saaks avalikult uurida, ilma et see laguneks.

## Praktikas: näide tervishoiust ja hoolekandest

Integreeritud hooldussüsteemi (ICS) peal on surve vähendada ambulatoorsete kliinikute kohalejätmise (DNA) määrasid. Tarnija on pakkunud tehisaruga rakendatud meeldetuletusrakendust ja direktor on innukas seda rahastama. Ostmise asemel viib ICS läbi kaheksanädalase avastuse.

Kasutajauurija intervjueerib kaheksateist patsienti, kes jätsid hiljuti vastuvõtu vahele, pluss registratuuritöötajaid ja kahte kliinikujuhti. Ilmneb muster, mille meeldetuletusteooria jättis märkamata: paljud „mittekohalejätjad“ olid *proovinud* ümber korraldada, kuid olid päevi kinnisesse telefoniliini otsa jooksnud või olid saanud vastuvõtu tööajal, mida nad ei saanud palka kaotamata võtta. Osa oli surnud või võetud mujale haiglaravile ja olid siiski nimekirjas. Meeldetuletused ei puudutaks ühtki neist põhjustest.

Meeskond kaardistab broneerimise teekonna algusest lõpuni ja leiab silmuses kolm organisatsiooni, kaks patsiendihalduse süsteemi ja faksimasina. Nad raamivad probleemi ümber „patsiendid unustavad vastuvõtud“ pealt „patsiendid ei saa meieni kergesti jõuda, et korraldada ümber vastuvõtte, mis neile enam ei sobi“. Nad kvantifitseerivad: umbes 40% valimisse kuulunud kliinikute DNA-dest hõlmas ebaõnnestunud eelnevat kontaktikatset. Nad tõstavad esile teabehalduse küsimuse (jagatud ümberbroneerimise vahend ületaks organisatsioonide piire) ja õigluse leiu (kõrgeimad DNA määrad olid kõige ilmajäetumates sihtnumbrites elavate patsientide seas, kellele oli tööaja pesa takistuseks).

Avastus soovitab rakenduse *vastu* ja iseteenindusliku ümberbroneerimise alfa uurimise ning pesaajastamise poliitika ülevaatuse *poolt*. Sponsor kiidab ümberraamitud probleemi heaks, alfa jaoks nimetatakse kliinilise ohutuse ametnik ning tellitakse [andmekaitsealane mõjuhinnang](https://en.wikipedia.org/wiki/Privacy_impact_assessment). ICS on kulutanud kaheksa nädalat ja vältinud lahenduse rahastamist, mis oleks avalikult mõõdetavalt ebaõnnestunud.

## Sektorivaated

### Iduettevõte

Digitervise iduettevõte käitab avastust napi eelarvega ja kella vastu — sageli on „avastus“ asutajate enda elukogemus pluss kaks nädalat kasutajaintervjuusid, mis on pressitud investorikohtumiste vahele. Rahastussurve on näidata traktsiooni, mis kiusab asutajaid otse demo juurde hüppama; kõige enam loeb distsipliin nimetada kõige riskantsem eeldus ja see odavalt tappa, kui see ebaõnnestub, sest iduettevõte ei saa endale lubada vale asja ehitamist isegi üks kord. Vastutus on investorite ja varajaste kasutuselevõtjate, mitte seadusjärgse nõukogu ees, seega on peatumistingimused kommertsilised (maksevalmiduse puudumine, kättesaamatu turg) sama palju kui kliinilised. Pluss on kiirus ja vabadus pöörata; risk on segi ajada veenev asutajalugu päris kasutajavajaduse tõendiga.

### Väikeettevõte

Väljakujunenud väikesel teenuseosutajal — perearstipraksisel, kogukonnaapteegil, hooldekodul, koduhooldusasutusel, ühe asukohaga kliinikul või eelmüügi etapi ületanud väikesel tervisetehnoloogia tarnijal — on päris patsiendid ja töötavad tegevused, kuid harva vaba kasutajauurijat või teenusedisainerit ametliku avastuse komplekteerimiseks. Siin on avastus kerge ja oportunistlik: „uurimistöö“ on registratuuritöötaja, kes juba teab, miks patsiendid telefonil läbi ei pääse, hooldustöötajad, kes näevad igapäevast paberitöö dubleerimist, ja käputäis tahtlikke vestlusi kasutajatega, keda muudatus mõjutaks. Lõks on selles, et samad seadusjärgsed kohustused — Caldicott, UK GDPR, võrdõiguslikkuse kohustus, kliiniline ohutus — kehtivad täielikult sõltumata sellest, kas majas on keegi, kes neid omab, seega on kõige olulisem distsipliin probleemi ausalt raamida ja kõige riskantsemat eeldust testida enne napi raha pühendamist tarnija tootele. Kuna pidev tegevus ei saa peatuda, käitab väike teenuseosutaja sageli oma avastust ühe konkreetse valupunkti ümber, mitte laia probleemiruumi ümber, ning tema kõige väärtuslikum peatumistingimus on äratundmine, et parandus on protsessimuudatus või jagatud piirkondlik platvorm, mitte ostetav süsteem.

### Suurorganisatsioon

NHS-i haiglaühendus või suur tervisetehnoloogia tarnija saab komplekteerida korraliku multidistsiplinaarse avastuse — kasutajauurijad, teenusedisainerid, kliiniline ohutus, teabehaldus —, kuid peab võitlema organisatsioonilise raskusjõuga: olemasoleva tarnijalepingu, juhatuse, mis on juba „rakenduse“ välja kuulutanud, või äriplaaniga, mis lahenduse eelnevalt otsustas. Siin on avastuse raskeim töö poliitiline — heakskiidetud lahenduse ümberraamimine tagasi kasutajavajaduseks ilma sponsori toetust kaotamata. Rahastus on aastane ja komitee-seotud, seega konkureerivad avastused kohtade pärast ja peavad tootma nõukogule loetavaid artefakte. Riskiisu on madal ja vastutus lai (regulaatorid, auditeerijad, avalikkus), mis teeb aus „ärge jätkake“ väärtuslikumaks ja raskemaks kõva häälega öelda.

### Avalik sektor

Riiklik või kohalik avalik asutus — NHS England, DHSC, detsentraliseeritud valitsus, kohalik omavalitsus — käitab avastust Service Standardi, kulukontrolli väravate ja avaliku kontrolli täie raskuse all, kus avastuse aruanne ise võidakse avaldada ja vaidlustada. Kasutajaskond on tohutu ja kohustus kaasata tõrjutuid on õiguslik, mitte valikuline mure, seega on kaasav värbamine ja abistatud digiteed kohustuslikud esimesest nädalast. Vastutus on ministrite, parlamendi ja valijaskonna ees, seega peab avastus olema avalikult kaitstav ja seda võib kulukontroll peatada, kui tõendid on nõrgad. Kompromiss on rangus versus tempo: valitsuse avastus on aeglasem ja kindlustatum, mis kaitseb avalikku raha, kuid võib frustreerida meeskondi, kes on harjunud kiiresti liikuma.

## Levinud ebaõnnestumise mustrid

- **Liiga varajane lahendamine.** Meeskond siseneb avastusse juba valitud vastusega ja kulutab nädalad selle äriplaani ehitamisele. Vastumeede: keelake lahenduse nimisõnad probleemipüstituses; tehke kõige riskantsem eeldus uurimisküsimuseks.
- **Uurimisteater.** Konsulteeritakse mõne sõbraliku sidusrühmaga, raskesti ligipääsetavad kasutajad jäetakse „aja puudusel“ vahele ja leiud kinnitavad mugavalt plaani. Vastumeede: värvake äärtele; laske uurimisleidudele väljakutse esitada kellelgi väljastpoolt meeskonda.
- **Avastus, mis ei saa öelda ei.** Rahastus, poliitika või allkirjastatud leping teeb „ärge jätkake“ ütlematuks, nii et avastusest saab rituaal. Vastumeede: leppige peatumistingimused ette kokku ja kaitske uurija sõltumatust.
- **Ookeani keetmine.** Piiramatu avastus triivib kuid, kaardistades kõike ja otsustades midagi. Vastumeede: kõva ajapiir ja nimeline otsus lõpus.
- **Mittedigitaalse teenuse eiramine.** Meeskond uurib ekraani ja jätab märkamata telefoniliini, kirja ja registratuuritöötaja, kes teekonda tegelikult kannavad. Vastumeede: kaardistage kõik kanalid ja organisatsioonid algusest lõpuni.
- **Ligipääsetavuse ja kaasatuse käsitlemine hilisemana.** Äärekasutajad lükatakse betale, mil arhitektuur neid juba tõrjub. Vastumeede: värvake kaasavalt ja testige WCAG vastu esimesest prototüübist.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Probleemi raamimine | Lahendus eeldatud; kirjalikku probleemipüstitust pole | Probleem kirjutatud, kuid lahenduskujuline | Sõnaselge, tõenduspõhine probleemipüstitus kokku lepitud sponsoriga | Raamimise kvaliteeti kinnitatakse kokkulepitud kriteeriumide vastu otsustusväravas; iga püstituse tõendeid ja ulatust vaadatakse üle | Probleemi raamimine kujundab rutiinselt strateegiat ümber ja peatab nõrgad ideed |
| Kasutajauuring | Juhtide arvamused asendavad kasutajaid | Mõned kasutajaintervjuud, mugavusvalimiga | Kontekstuaalne uurimistöö tahtliku, kaasava valimiga | Kaasatust ja valimi katvust jälgitakse sihtide vastu; uuringu kvaliteeti kinnitatakse korratava, juhitud protsessi kaudu | Pidev uurimisvõimekus; äärekasutajad kaasatud rutiinselt |
| Otsus jätkata | Ehitus eelnevalt otsustatud; avastus on rituaal | Jätkamise/mittejätkamise otsus on olemas, kuid harva „ei“ | Dokumenteeritud peatumistingimused; „ära tee midagi“ on tõeline tulemus | Otsuseid juhitakse kokkulepitud kriteeriumide vastu; peatumise ja jätkamise määrasid ja põhjendusi jälgitakse ja vaadatakse üle | Portfellitaseme triaaž tapab nõrgad avastused varakult ja odavalt |
| Tervishoiuspetsiifiline risk | Kliiniline ohutus, teabehaldus, õiglus arvestatud pärast ehitust | Tõstatatud hilja, erandina | Kliiniline, teabehalduse ja õigluse sisend põimitud meeskonda | Kliinilise ohutuse, teabehalduse ja õigluse riske logitakse, kvantifitseeritakse ja kinnitatakse kontrollide ja sihtide vastu | Ohutuse ja õigluse leiud kujundavad probleemi, mitte ainult heakskiitu |
| Väljundid | Slaidiloend, tõendite jälge pole | Aruanne segatud tõenditega | Jälgitavad leiud, järjestatud eeldused, selge soovitus | Väljundi kvaliteeti ja omaksvõttu mõõdetakse; soovitusi jälgitakse otsusteni, mida nad teavitasid | Taaskasutatav arusaam toidab laiemat portfelli ja seda taaskasutatakse teenuste vahel |

## Kontrollnimekiri

- [ ] On kirjalik probleemipüstitus, mis nimetab kasutajavajaduse, mitte lahenduse.
- [ ] Päris kasutajaid — sealhulgas raskeimini ligipääsetavaid — on intervjueeritud või vaadeldud kontekstis.
- [ ] Teenus on algusest lõpuni kaardistatud üle kõigi kanalite ja organisatsioonide.
- [ ] Kõige riskantsemad eeldused on loetletud, järjestatud ja tipud testitud.
- [ ] Kliiniline ohutus, teabehaldus (Caldicott, UK GDPR/DPIA) ja tervise ebavõrdsuse riskid on tuvastatud.
- [ ] Ligipääsetavust (WCAG 2.2 AA) ja digikaasatust arvestatakse esimesest prototüübist.
- [ ] Peatumistingimused lepiti kokku alguses ja „ärge jätkake“ on tõeline võimalik tulemus.
- [ ] Võimalus on mõõdetud ja soovitus on rahastusnõukogule kaitstav.
- [ ] Multidistsiplinaarne meeskond (sealhulgas kliiniline/teabehalduse sisend) viis faasi läbi kindla ajapiiri sees.
- [ ] Sponsor on probleemipüstituse heaks kiitnud enne mis tahes alfa algust.

## Peamised allikad

- NHS England — NHS Digital Service Manual ja NHS Service Standard (service.nhs.uk).
- GOV.UK Service Manual — „How the discovery phase works“ ja Government Service Standard (Government Digital Service).
- Design Council — *The Double Diamond* disainiprotsessi raamistik.
- NHS England — Digital Technology Assessment Criteria (DTAC): kliiniline ohutus, andmekaitse, tehniline kindlustamine, koosvõime, kasutatavus ja ligipääsetavus.
- NICE — Evidence Standards Framework for Digital Health Technologies.
- Web Content Accessibility Guidelines (WCAG) 2.2, W3C; ja GOV.UK juhised ligipääsetavuse ja abistatud digi kohta.
- UK Caldicott Principles ja Data Protection Act 2018 / UK GDPR (andmekaitsealased mõjuhinnangud).
- Equality Act 2010 — avaliku sektori võrdõiguslikkuse kohustus (asjakohane tervise ebavõrdsuse hindamiseks avastuses).

## Viited

1. Double Diamond (design process model) — Wikipedia — https://en.wikipedia.org/wiki/Double_Diamond_(design_process_model)
2. Design Council — Wikipedia — https://en.wikipedia.org/wiki/Design_Council
3. User research — Wikipedia — https://en.wikipedia.org/wiki/User_research
4. Contextual inquiry — Wikipedia — https://en.wikipedia.org/wiki/Contextual_inquiry
5. Problem statement — Wikipedia — https://en.wikipedia.org/wiki/Problem_statement
6. Web Content Accessibility Guidelines — Wikipedia — https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines
7. Equality Act 2010 — Wikipedia — https://en.wikipedia.org/wiki/Equality_Act_2010
8. NHS Constitution for England — Wikipedia — https://en.wikipedia.org/wiki/NHS_Constitution_for_England
9. Digital divide — Wikipedia — https://en.wikipedia.org/wiki/Digital_divide
10. Privacy impact assessment (data protection impact assessment) — Wikipedia — https://en.wikipedia.org/wiki/Privacy_impact_assessment
11. How the discovery phase works — Government Digital Service, GOV.UK Service Manual — https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works
12. NHS service standard and NHS digital service manual — NHS England — https://service-manual.nhs.uk/
13. The Double Diamond — Design Council — https://www.designcouncil.org.uk/our-resources/the-double-diamond/
14. Web Content Accessibility Guidelines (WCAG) 2.2 — W3C — https://www.w3.org/TR/WCAG22/
15. Equality Act 2010 — UK legislation (legislation.gov.uk) — https://www.legislation.gov.uk/ukpga/2010/15/contents
16. Data protection impact assessments (DPIAs) — Information Commissioner's Office (ICO) — https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/
17. The Caldicott Principles — National Data Guardian, GOV.UK — https://www.gov.uk/government/publications/the-caldicott-principles
18. Evidence standards framework for digital health technologies — NICE — https://www.nice.org.uk/about/what-we-do/digital-health
