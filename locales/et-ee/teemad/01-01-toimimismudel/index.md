# Teema 1.1 — Toimimismudel

**Ühe lausega:** sihtoimimismudel (target operating model, TOM) on teadlik kavand sellest, kuidas teie organisatsiooni strateegia voolab läbi väärtusvoogude, võimekuste, meeskondade, valitsemise, tehnoloogia, andmete ja tarnijate, et saavutada digitervise ja hoolekande tulemusi — ning selle kuju õigsus määrab, kas kõik järgnev on kiire ja ohutu või aeglane ja habras.

## Miks see tervishoius ja hoolekandes oluline on

Enamik digitervise organisatsioone ei ebaõnnestu talendi või tehnoloogia puudumise tõttu; nad ebaõnnestuvad, sest nende toimimismudel võitleb nende vastu. Rahastus on seotud ajaliselt piiratud projektidega, otsustusõigused on ebaselged ning iga meeskond ehitab uuesti sama sisselogimise, integratsiooni ja auditi torustikku. Tulemuseks on avaliku raha dubleeritud kulu, ebaühtlane kliiniline ohutus ja teenused, mis ei suuda integreeritud hooldussüsteemis (ICS) andmeid jagada.

Selles valdkonnas on toimimismudel eripärane, sest see peab ühitama konkureerivaid hüvesid. See peab olema **piisavalt föderaalne**, et austada iseseisvate organisatsioonide — haiglaühenduste, kohalike omavalitsuste, perearstipraksiste — autonoomiat, ent **piisavalt sidus**, et pakkuda patsiendile nende üleselt ühtset ja ohutut kogemust. See peab tasakaalustama **käitamist** (kliiniliste süsteemide ohutult kättesaadavana hoidmine) ja **muutmist** (nende parandamine), kui seisakud võivad abi mõjutada. Ja see peab kulutama proportsionaalselt: kindluse andmine peab olema piisavalt kaalukas avalikuks aruandekohustuseks ja kliiniliseks ohutuseks, kuid piisavalt kerge, et mitte lämmatada iteratsiooni. TOM on koht, kus need kompromissid tehakse sõnaselgeks, mitte ei jäeta juhuse hooleks.

## Põhimõisted

**[Toimimismudeli](https://en.wikipedia.org/wiki/Operating_model) kihid.** Kasulik TOM on virn, kus iga kiht teenib ülemist:

- **Strateegia ja tulemused** — mõõdetavad rahvastiku- ja teenusetulemused, mida parandada olete olemas (sageli väljendatud [eesmärkide ja võtmetulemustena (OKR)](https://en.wikipedia.org/wiki/Objectives_and_key_results); vt Teema 1.3 — Tõenduspõhised otsused).
- **[Väärtusvood](https://en.wikipedia.org/wiki/Value_stream)** — otsast lõpuni vood, mis loovad kasutajale väärtust, näiteks „patsiendi suunamine, triaaž ja ravi“ — korraldatud kodaniku teekonna, mitte organisatsiooniskeemi järgi.
- **Võimekused** — asjad, mida peate suutma teha (identiteet, vastuvõtuaja broneerimine, kliiniline dokumenteerimine, analüütika). Võimekused püsivad stabiilsena isegi siis, kui lahendused muutuvad.
- **Meeskonnad** — inimesed, kes on korraldatud võimekusi ja väärtusvooge tarnima (vt allpool Team Topologies).
- **Valitsemine ja otsustusõigused** — kes mida otsustab ja kuidas kindlust antakse.
- **Tehnoloogia ja andmed** — platvormid, standardid ja andmearhitektuur, millele meeskonnad ehitavad.
- **Tarnijad** — turg, kust ostate, ja viis, kuidas seda juhite.

Ülalt alla kavandamine (strateegia → väärtusvood → võimekused) hoiab meeskonnad ja tehnoloogia joondatuna tulemustele, mitte pärandstruktuuridele.

**Tsentraliseeritud, föderaalne ja platvormimudel.** **Tsentraliseeritud** mudel koondab tarne ühte meeskonda või sõltumatusse asutusse: järjepidev ja odav standardida, kuid pudelikael ja sageli kohalikust vajadusest kaugel. **Föderaalne** mudel delegeerib tarne haiglaühendustele ja piirkondadele: reageerimisvõimeline ja kohapeal omatud, kuid altis dubleerimisele ja lahknemisele. **Platvormimudel** on lepitav muster: keskne meeskond pakub jagatud ja taaskasutatavaid võimekusi (identiteet, koosvõime, majutus, disainisüsteem) *platvormina* ning föderaalsed meeskonnad ehitavad selle peale kiiresti. Enamik küpseid tervisesüsteeme koondub mustrile „platvorm pluss föderatsioon“.

**Team Topologies.** See raamistik nimetab nelja meeskonnatüüpi — vooga joondatud (omab väärtusvoogu), platvormimeeskond (pakub iseteenindusvõimekusi), võimestav (aitab teistel võimekust omandada) ja keeruka alamsüsteemi meeskond (sügav erialatöö, näiteks algoritm) — ning rõhutab nende väikese hõõrdega suhtlust. See sobitub hästi platvormimudeliga: platvormimeeskonnad vähendavad vooga joondatud meeskondade kognitiivset koormust, et need saaksid keskenduda kasutaja- ja kliinilisele väärtusele.

**Käitamine ja muutmine.** *Käitamine* tähendab töötavate teenuste hoidmist ohutu ja kättesaadavana; *muutmine* nende parandamist või ehitamist. Tootemeeskonnad, kes teenust nii ehitavad kui ka käitavad („sina ehitad, sina käitad“), sulgevad tagasisideahela ja parandavad ohutust, kuid tasakaal tuleb ausalt rahastada — käitamise näljutamine muudatuste rahastamiseks on see, kuidas kliinilised süsteemid alla käivad.

**Õhim toimiv platvorm (thinnest viable platform, TVP).** Team Topologies'i mõiste: platvorm peaks olema *väikseim* jagatud teenuste kogum, mis vooga meeskondade hõõrdumist tegelikult vähendab — mitte rohkem. Üleehitatud platvorm muutub iseenda pudelikaelaks ja iseenda pärandiks. Alustage mõnest võimekusest, mida iga meeskond tõeliselt vajab (autentimine, koosvõimekiht, majutus, disainisüsteem), ja kasvatage ainult tõendatud nõudluse järgi.

## Head tavad

1. **Kavandage mudel tulemustest alla, mitte organisatsiooniskeemist üles.** Alustage rahvastiku- ja teenusetulemustest, mida peate nihutama, tuletage neid tarnivad väärtusvood ja alles siis kavandage meeskonnad ja tehnoloogia. Olemasolevas hierarhias ankurdatud TOM üksnes automatiseerib praegused silod.

2. **Võtke omaks platvormi ja föderatsiooni kuju.** Pakkuge jagatud võimekusi keskselt iseteenindusplatvormina ning laske haiglaühenduste ja piirkondade vooga joondatud meeskondadel selle peale ehitada. Nii saate ohutuses ja koosvõimes riikliku järjepidevuse koos kohaliku kiiruse ja omanikutundega — valdkonna nõutava lepituse.

3. **Rahastage tooteid, mitte projekte.** Viige raha ajaliselt piiratud projektidelt väärtusvoogudele joondatud püsivalt rahastatud tootemeeskondadele. Projektirahastus sunnib meeskondi laiali minema just siis, kui nad on valdkonna selgeks õppinud; tootepõhine rahastus säilitab ohutusteadmised ja iteratsiooni, mida terviseteenused vajavad (vt Teema 5.0 — Tootepõhine töö).

4. **Muutke kulukontroll proportsionaalseks ja astmeliseks.** Kasutage tõenditega seotud etapiviisilist rahastust — vabastage raha avastus-, alfa-, beeta- ja kasutusväravates, mitte ärge kinnitage tervet programmi ette. [GDS](https://en.wikipedia.org/wiki/Government_Digital_Service)-i stiilis kulukontrollid ja NHS-i kindluse andmise tee on olemas selleks, et vältida suuri pöördumatuid kulusid tõestamata ideedele; rakendage neid lävenditena, mis on skaleeritud riski ja väärtuse järgi, mitte üldise bürokraatiana.

5. **Tehke otsustusõigused sõnaselgeks RACI või RAPID kaardiga.** Ebaselge volitus on takerdunud tarne kõige sagedasem põhjus. Nimetage iga olulise otsusetüübi puhul, kes teeb / vastutab / annab nõu / saab teavet ([RACI](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix)) või kes soovitab, nõustub, viib ellu, annab sisendi ja otsustab (RAPID). Avaldage see, et meeskonnad lõpetaksid nende otsuste ülespoole viimise, mida neil on volitus ise teha.

6. **Hoidke platvorm õhuke ja nõudlusest juhitud.** Ehitage jagatud võimekusi ainult siis, kui kaks või enam meeskonda vajavad tõendatult sama asja, ning käsitlege platvormi tootena, millel on omad kasutajad (sisemised meeskonnad). Pidage vastu kiusatusele ehitada ette uhke platvorm; õhim toimiv platvorm teenib oma ulatuse välja kasutuselevõtu kaudu.

7. **Juhtige tarnijaid mudeli osana, mitte väljaspool seda.** Otsustage teadlikult, millised võimekused on strateegilised (ehitada/omada) ja millised tavakaup (osta), vältige põhiliste kliiniliste andmete puhul ühe tarnija [lukustust](https://en.wikipedia.org/wiki/Vendor_lock-in) ning nõudke lepingutes avatud standardeid ja väljumisõigusi. Teie tarnijad on teie toimimismudeli kiht ja nende töökorraldus peab sobima teie omaga.

8. **Tehke otsustusõigused selgeks.** Toimimismudel töötab ainult siis, kui inimesed teavad, kes mida otsustab — millised valikud kuuluvad tootemeeskonnale, millised kliinilise ohutuse instantsile ja millised peavad jõudma juhatuseni. Kaardistage otsustusõigused ja viige iga otsus madalaimale tasandile, mis suudab seda ohutult kanda, et tarnet ei kägistaks tarbetu eskaleerimine. Ebaselge volitus on aeglase ja kaitsliku tarne üks sagedasemaid põhjusi.

9. **Käsitlege toimimismudelit tootena, mida arendate.** Sihtoimimismudelit ei seata üks kord paika ega raamita seinale; vaadake seda üle, kui nõudlus, tehnoloogia ja partnerlused muutuvad, ning kohandage tõendite põhjal. Jälgige paari signaali — töövoogu, otsuseni kuluvat aega, ümbertegemist ja meeskonna tervist — ning muutke struktuure siis, kui need on tõendatult ees, mitte reorganiseerimismoe järgi.

## Küsimused meeskonnaga arutamiseks

1. **Kas meie toimimismudel on kavandatud tulemustest ja väärtusvoogudest alla või on see lihtsalt automatiseerinud olemasoleva organisatsiooniskeemi ja selle silod?**
   See küsimus puudutab teema keskset hoiatust, et praegusesse hierarhiasse ankurdatud TOM üksnes kinnistab juba olemasolevaid silosid, seega tasub see lauale panna enne mis tahes reorganiseerimist. Tervishoius ja hoolekandes on see oluline, sest väärtusvood järgivad kodaniku teekonda — suunamine, triaaž, ravi — üle iseseisvate organisatsioonide, samas kui organisatsiooniskeemid järgivad asutuste piire, ning viimasele ehitatud mudel toodab avaliku raha eest jätkuvalt killustunud ja koosvõimetuid teenuseid. Ausalt tuleks arutada pinget, et tulemustest ülalt alla kavandamine on tõeliselt häiriv: see lõikub läbi osakondliku omandi, eelarvete ja aruandlusliinide, mille ümber kõrgemad juhid on karjääri ehitanud, seega on selle korralikul tegemisel tegelik poliitiline hind. Proovige end konkreetselt, nimetades kolm peamist tulemust ja jälgides, kas teie tegelikud meeskonnapiirid ja rahastusliinid järgivad neid väärtusvooge või osakondi; kui meeskonnad kattuvad puhtalt osakondadega, ongi vastus käes. Hea ja aus vastus tunnistab, kus mudel on organisatsiooniskeemi kujuline, tuvastab vähemalt ühe väärtusvoo, mis on praegu silode vahel enda kahjuks jaotatud, ning on realistlik selles, milliseid struktuurseid piire organisatsioon on valmis ümber joonistama.

2. **Mis kuulub meie õhimasse toimivasse platvormi ja kuidas väldime nii selle üleehitamist pudelikaelaks kui ka alaehitamist, nii et iga meeskond ehitab uuesti sama torustikku?**
   Platvormi ja föderatsiooni kuju toimib ainult siis, kui platvorm püsib õhuke ja nõudlusest juhitud, ning see küsimus sunnib meeskonda vaatama mõlemat teemas nimetatud ebaõnnestumisviisi — uhke platvorm, millest saab iseenda pärandpudelikael, ja selle puudumine, mis sunnib iga meeskonda uuesti ehitama sisselogimist, integratsiooni ja auditit. See on oluline, sest ICS-is on platvorm sisuliselt jagatud taristu (identiteet, FHIR-i koosvõimekiht, ohutuse baasnõuetega majutus, disainisüsteem) ning selle ulatuse valesti määramine mitmekordistab kulu või hõõrdumist kõigi vooga meeskondade jaoks. Arutada tuleks ajastuse ja tõendite kompromissi: ehitate liiga vara, arvate valesti ja tekitate pudelikaela; ehitate liiga hilja ja dubleerimine on juba kivistunud — seega on tuumaks test „kaks või enam meeskonda vajavad tõendatult sama asja“ ning meeskond peaks proovile panema, kas ta seda tegelikult rakendab või ehitab lihtsalt seda, mis tundub ilmselgelt kesksena. Vaadake, mida praegu platvormina käsitlete ja mida meeskonnad uuesti ehitavad, ning küsige, kas platvormi käitatakse tootena, millel on oma sisekasutajad ja teenustaseme lepped, või järjekorrana, mille taga kõik ootavad. Aus vastus nimetab konkreetsed võimekused, mis kahe meeskonna testi täna läbivad, peab vastu kiusatusele ülejäänu ette ehitada ning kohustub käsitlema platvormimeeskonna sisekasutajaid päris klientidena päris teenustasemetega.

3. **Kus on meie otsustusõigused tõeliselt ebaselged ja mida viivad meeskonnad täna ülespoole, kuigi neil peaks olema volitus ise otsustada?**
   Ebaselge volitus on nimetatud takerdunud tarne kõige sagedasemaks põhjuseks, seega toob see küsimus esile igapäevase hõõrdumise, mida avaldatud RACI või RAPID kaart on mõeldud kõrvaldama. See on eriti oluline föderaalses tervisesüsteemis, kus piirkonna meeskondadel, ICS-i digijuhatusel, kliinilisel ohutusel ja teabehaldusel on kõigil õigustatud nõue otsusele ning ebaselged piirid tähendavad, et kas kõik eskaleerub või, mis veel hullem, keegi ei vastuta otsuse eest enne, kui midagi läheb valesti. Uurimist väärt pinge on see, et otsuste delegeerimine nõuab meeskondade usaldamist piirete sees, millele tippjuhid ja nõukogud sageli vastu seisavad just seal, kus on mängus kliiniline ohutus või avalik raha — ometi loobki just selle usalduse andmisest keeldumine eskalatsiooniummiku. Muutke see konkreetseks, loetledes viis viimast eskaleerunud otsust ning küsides igaühe kohta, kes oleks pidanud otsustama ja milline piire oleks seda lubanud; muster paljastab tavaliselt väikese hulga korduvaid ebaselgeid otsusetüüpe. Hea vastus annab konkreetse ja avaldatava sõnastuse selle kohta, kes mida otsustab — eristades platvormistandardeid, teenusedisaini ja kliinilise ohutuse kinnitust — ning on aus selle suhtes, milliseid otsuseid organisatsioon on tõesti valmis delegeerima ja milliseid hoiab kesksena ning miks.

4. **Kas rahastame käitamist ja muutmist ausalt või näljutame vaikselt töötavate teenuste käitust, et maksta uute funktsioonide eest?**
   Teema ütleb otse, et käitamise näljutamine muudatuste rahastamiseks on see, kuidas kliinilised süsteemid alla käivad, ning see küsimus sunnib tasakaalu avalikuks enne, kui katkestus või ohutusjuhtum seda teie eest teeb. See on tervishoius ja hoolekandes oluline, sest „käitamine“ pole tugiüksuse üldkulu — see on süsteemide kättesaadavus, millele arstid abi andmise hetkel toetuvad, nii et kärbitud käitamiseelarve ilmneb seisakutena, mis võivad mõjutada patsiente, mitte üksnes häirida kasutajaid. Kompromiss on ebamugav, sest muutmine on nähtav ja tähistatav, käitamine aga nähtamatu, kuni see ebaõnnestub, nii et nõukogud ja teekaardid kalduvad loomupäraselt uue poole; mudel „sina ehitad, sina käitad“ aitab, hoides tagasisideahela suletuna, kuid ainult siis, kui meeskonna käitamisaega tõesti kaitstakse, mitte ei eraldata nimeliselt ja siis rüüstata. Muutke see konkreetseks, vaadates, kui suur osa iga tootemeeskonna võimekusest läks eelmises kvartalis tegelikult teenuste ohutu ja kättesaadavana hoidmisele võrreldes planeerituga ning kas käitamistööd jälgitakse ja väärtustatakse või käsitletakse segajana. Aus vastus nimetab, kus käitamine on täna alarahastatud, kaitseb realistlikku käitamiseraldist esimese kohustusena, mitte jäägina, ning on avameelne selle suhtes, millised töötavad teenused kannavad kogunenud operatsiooniriski.

5. **Milliseid võimekusi otsustame teadlikult ise ehitada ja omada ning milliseid osta ja kas aktsepteerime teadmatult lukustust oma põhiliste kliiniliste andmete puhul?**
   Hea tava on siin otsustada teadlikult, kas ehitada või osta, vältida põhiliste kliiniliste andmete puhul ühe tarnija lukustust ning käsitleda tarnijaid toimimismudeli kihina, mitte millegi välisena — see küsimus paneb proovile, kas neid valikuid tegelikult tehakse või kujunevad need iseenesest. See on oluline, sest digitervises on kõige tagajärjerikkam lukustus kliinilise loo ja selle andmete ümber, kus realistliku väljapääsuta omandiline andmehoidla võib terve süsteemi kümneks aastaks lõksu püüda ja dikteerida, mida iga allavoolu teenus teha saab. Pinge on kiiruse ja valikuvabaduse vahel: ostmine on täna kiirem ja sageli odavam, eriti ülekoormatud meeskonnale, kuid iga mugav ost ilma avatud standardite ja väljumisõigusteta kitsendab vaikselt homseid valikuid ning hind muutub nähtavaks alles siis, kui proovite lahkuda. Muutke see konkreetseks, loetledes oma põhivõimekused, märkides igaühe kas strateegiliseks (ehitada/omada) või tavakaubaks (osta) ning kontrollides, kas tavakauba taga olevad lepingud tegelikult nõuavad avatud standardeid (HL7 FHIR, SNOMED CT) ja jõustatavaid väljumisõigusi. Hea vastus eristab vähesed tõeliselt strateegilised võimekused paljudest, mida võib ohutult osta, on aus selle suhtes, kus organisatsioon on kliiniliste andmete puhul juba lukustatud, ning pühendub avatud standarditele ja väljumisõigustele kõige olulisemates lepingutes.

6. **Kuidas teame, millal meie toimimismudel vajab muutmist, ja millised signaalid seda ütleksid — selle asemel et reorganiseerida moe pärast või uue juhi tuleku tõttu?**
   Teema käsitleb toimimismudelit tootena, mida arendatakse tõendite põhjal, mitte seinale raamitud skeemina, seega palub see küsimus meeskonnal ette määratleda, millised tõendid õigustaksid selle ümberkujundamist. See on tervishoius ja hoolekandes oluline, sest reorganiseerimine on häiriv ja kallis — see lõhub raskelt võidetud valdkonna- ja kliinilise ohutuse teadmised —, kuid sektor on altis struktuurilisele voolavusele, mida veavad poliitikatsüklid ja uued ametisse määramised, mitte see, kas praegune mudel on tegelikult ees. Pinge on stabiilsuse ja kohanemise vahel: muutke mudelit liiga kergekäeliselt ja meeskonnad ei jõua kunagi settida ega ohutuspädevust koguda, muutke seda liiga harva ja kivistunud struktuurid kägistavad voogu ammu pärast seda, kui need tööle enam ei sobi. Muutke see konkreetseks, valides väikese signaalide komplekti — töövoog, otsuseni kuluv aeg, ümbertegemine ja meeskonna tervis — ning leppides kokku, milline liikumine neis käivitaks teadliku ümberkavandamise ja milline väiksema kohanduse. Aus vastus pühendub paarile juhtnäitajale, eristab tõenditest juhitud muutust reorganiseerimisteatrist ning ütleb selgelt, kes vastutab mudeli ülevaatamise ja tegutsemise eest, kui signaalid näitavad, et see takistab tarnet.

## Praktikas: näide tervishoiust ja hoolekandest

Viit piirkonda hõlmavas ICS-is ehitab iga haiglaühendus oma patsientidele suunatud broneerimistööriistu. Kulud dubleeruvad, kogemused lahknevad ja keegi ei jaga andmeid puhtalt. ICS kavandab oma toimimismudeli ümber.

Ta määratleb kolm tulemust (vähendada ilmumata jäämisi, kärpida välditavaid haiglaravile võtmisi, parandada juurdepääsu õiglust) ja neid tarnivad väärtusvood. Ta moodustab väikese **platvormimeeskonna**, kes omab nelja õhima toimiva platvormi võimekust: jagatud identiteet/sisselogimine, [FHIR](https://en.wikipedia.org/wiki/Fast_Healthcare_Interoperability_Resources)-il põhinev koosvõimekiht, ühine turvalisuse ja kliinilise ohutuse baasnõuetega majutus ning disainisüsteem. Iga piirkond säilitab **vooga joondatud meeskonna**, kuid ehitab nüüd platvormi peale, mitte nullist.

Rahastus nihkub iga-aastastelt projektitaotlustelt igale voole määratud püsivatele tooteeelarvetele, mis vabastatakse avastus-/alfa-/beetaväravate kaudu. Avaldatud RAPID kaart teeb selgeks, et piirkonna meeskonnad *otsustavad* oma teenusedisaini üle platvormi ja kliinilise ohutuse piirete sees, samas kui ICS-i digijuhatus *otsustab* platvormistandardid. Aasta jooksul jagavad kolm piirkonda ühte broneerimisvõimekust, disaini ja ohutuse baastase on ühtne ning uued funktsioonid, mis varem võtsid terve projektitsükli, jõuavad kasutusse nädalatega — sest platvorm võttis enda peale eristamatu raske töö.

## Sektorivaated

Toimimismudel mõõdetakse välja teenitava organisatsiooni järgi; samu kihte — väärtusvooge, võimekusi, meeskondi, valitsemist, platvormi ja tarnijaid — joonistavad iduettevõte, suurorganisatsioon ja avaliku võimu asutus väga erinevalt.

### Iduettevõte

Väikeses digitervise ettevõttes on toimimismudel enamasti vaikimisi olemas ja see on korras: üks või kaks vooga joondatud meeskonda, asutaja, kellel on enamik otsustusõigusi, ja platvormimeeskonda pole, sest pole veel midagi platvormiks teha. Distsipliin on teha vähesed tegelikud otsused varakult sõnaselgeks — kas kliiniliste andmete hoidla ehitada või osta, millistele avatud standarditele pühenduda —, et tänasest otseteest ei saaks homme lukustus. Käitamine ja muutmine on samades kätes, nii et oht on, et esimeste klientide jaoks tulede põlemas hoidmine näljutab teekaarti; lihtne ja aus inseneriaja jaotus on kaitstud käitamiseelarve kergekaaluline vaste. Tarnijaid valitakse kiiruse järgi, kuid iduettevõte peaks siiski keelduma põhiliste kliiniliste andmete lukustusest, sest tulevased NHS-i ostjad nõuavad väljumisõigusi.

### Väikeettevõte

Väljakujunenud väikesel teenuseosutajal — perearstipraksisel, kogukonnaapteegil, hooldekodul või koduhooldusel, ühe asukohaga kliinikul või väikesel tervisetehnoloogia tarnijal pärast tulueelset etappi — on päris patsiendid ja jätkuv tegevus, kuid puudub platvormimeeskond, eraldi digi- või IT-võimekus ning raha ega töötajate varu on napilt. Siin on toimimismudel suuresti kokku õmmeldud ostetud võimekuste kogum, nii et otsustavad valikud on tarnijavalikud: nõuda hangitavates kliinilistes süsteemides avatud standardeid ja väljumisõigusi, sest kannate samu koosvõime ja kliinilise ohutuse kohustusi nagu suur haiglaühendus, kuid ilma selle ostujõu ja sisemise asjatundlikkuseta. Käitamine ja muutmine langevad samadele vähestele inimestele, kes osutavad ka abi, nii et aus distsipliin on kaitsta veidi aega süsteemide ohutu ja ajakohasena hoidmiseks, mitte üksnes tulekahjude kustutamiseks. Otsustusõigused on lihtsad — tavaliselt otsustab partner või omanik-juhataja —, kuid see teeb digiotsuste lõputu edasilükkamise lihtsaks, nii et väärtus on nimetada vähesed olulised (millist kliinilist lugu kasutada, millise jagatud piirkondliku platvormiga liituda) ja teha need teadlikult. Kui ICS või riiklik asutus pakub jagatud identiteedi-, koosvõime- või disainiplatvormi, on väikeettevõtte parim käik sageli ehitada selle peale, mitte uuesti leiutada, laenates võimekust, mida ta ise mehitada ei suuda.

### Suurorganisatsioon

NHS-i haiglaühendus või ICS on koht, kus platvormi ja föderatsiooni kuju end õigustab: iseseisvad organisatsioonid, mis peavad patsiendile tunduma ühe teenusena. Rasked probleemid on sama palju poliitilised kui tehnilised — raha viimine ajaliselt piiratud projektitaotlustelt püsivatele tooteeelarvetele ning RACI/RAPID kaardi avaldamine, et piirkonna meeskonnad lõpetaksid nende endi omatud otsuste ülespoole viimise. Suurel tervisetehnoloogia või ravimiettevõttel on platvormiinseneriks jõudu, kuid oht on üle ehitada uhke siseplatvorm, millest saab iseenda pudelikael; piduriks on õhima toimiva platvormi test — kaks või enam meeskonda vajavad tõendatult sama asja. Sellel mastaabil on otsustusõigused ja rahavoog ise toimimismudel; tehnoloogia pole tavaliselt piirang.

### Avalik sektor

Riiklik või kohalik avalik asutus kavandab toimimismudeleid, milles teised organisatsioonid peavad elama, nii et tema valikud standardite ja platvormide kohta on sisuliselt riiklik taristu. Kui NHS England või DHSC pakub jagatud identiteedikihti, koosvõime selgroogu või disainisüsteemi, on see platvormimuster rahvastiku mastaabis ning tema kulukontrollid ja astmelised kindluse andmise väravad on viis, kuidas avaliku raha eest vastutust nõutakse. Ebaõnnestumisviis on tsentraliseeritud mudel, millest saab kauge pudelikael, mis surub igale kohalikule olukorrale peale ühe lahenduse; parandus on teha platvormiks tõeliselt ühised võimekused ja ülejäänu föderaliseerida haiglaühendustele ja kohalikele omavalitsustele. Parlamendi ees vastutamine tähendab ka, et ehitamise/ostmise otsused ja tarnijahaldus on avalik teave, nii et avatud standardid ja väljumisõigused pole üksnes mõistlikud, vaid oodatud.

## Levinud ebaõnnestumise mustrid

- **Organisatsiooniskeemi automatiseerimine.** Meeskondade kavandamine olemasolevate osakondade, mitte väärtusvoogude ümber, nii et TOM kinnistab silod. Vastumürk: kavandage tulemustest ja väärtusvoogudest alla.
- **Platvorm, millest saab pudelikael.** Ülemäära laia ulatusega keskne platvormimeeskond, mille järjekorras peab iga päring ootama. Vastumürk: õhim toimiv platvorm, mida käsitletakse teenustaseme lepetega tootena.
- **Projektirahastus tootetööle.** Aeguv raha sunnib laialisaatmise ja uuesti koostamise voolavust. Vastumürk: püsiv tooterahastus astmeliste väravatega.
- **Käitamise näljutamine muudatuste toitmiseks.** Töötavate teenuste käituse alarahastamine, kuni kliinilised süsteemid alla käivad. Vastumürk: rahastage käitamist ja muutmist sõnaselgelt ning kaitske käitamiseelarvet.
- **Omanikuta otsused.** Keegi ei tea, kes otsustab, nii et kõik eskaleerub. Vastumürk: avaldatud RACI/RAPID.
- **Vaikimisi lukustus.** Põhilised kliinilised andmed on lõksus tarnija omandilises süsteemis ilma väljapääsuta. Vastumürk: avatud standardid ja väljumisõigused igas strateegilises lepingus.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Struktuur | Organisatsiooniskeemist juhitud, siloliselt | Osaline joondumine väärtusvoogudega | Platvormi ja föderatsiooni mudel kehtestatud | Piire valitsetakse ja vaadatakse üle voomõõdikute järgi | Pidevalt tulemuste ümber ümberkujundatud |
| Rahastus | Aastaprojektid | Projektide ja toodete segu | Tooterahastus astmeliste väravatega | Kulusid ja tarnet jälgitakse KPI-de järgi, väravaid kinnitatakse | Tulemuspõhine, tõendite alusel vabastatav rahastus |
| Otsustusõigused | Ebaselged, kõik eskaleerub | Osaliselt dokumenteeritud | RACI/RAPID avaldatud ja kasutusel | Otsuste viivitust ja eskaleerimisi mõõdetakse ja juhitakse | Delegeeritud selgete piirete sees, harva eskaleeritakse |
| Platvorm | Puudub; iga meeskond ehitab uuesti | Juhuslikud jagatud killud | Õhim toimiv platvorm, nõudlusest juhitud | Platvormi teenustasemeid, kasutuselevõttu ja töökindlust jälgitakse sihtide järgi | Platvorm küpse sisetootena |
| Tarnijad | Lukustus, taktikalised ostud | Mõned standardid on nõutud | Ehitada/osta otsustatakse teadlikult | Tarnijate tulemuslikkust ja standarditele vastavust kinnitatakse | Avatud standardid, väljumisõigused, terve turg |

## Kontrollnimekiri

- [ ] Toimimismudel on kavandatud tulemustest ja väärtusvoogudest, mitte olemasolevast hierarhiast.
- [ ] Jagatud võimekused pakutakse õhima toimiva platvormina, mille peale ehitavad vooga meeskonnad.
- [ ] Tootemeeskonnad on püsivalt rahastatud ja joondatud väärtusvoogudele.
- [ ] Kulukontroll on astmeline (avastus-/alfa-/beeta-/kasutusväravad) ning proportsionaalne riski ja väärtusega.
- [ ] Otsustusõigused on dokumenteeritud (RACI või RAPID) ja avaldatud.
- [ ] Käitamist ja muutmist rahastatakse sõnaselgelt ning käitamiseelarvet kaitstakse.
- [ ] Meeskonnatüüpe (vooga joondatud, platvormi-, võimestav, keeruka alamsüsteemi) mõistetakse ja kasutatakse.
- [ ] Ehitada või osta on iga võimekuse puhul teadlik valik; põhilistes kliinilistes andmetes lukustust välditakse.
- [ ] Lepingud nõuavad avatud standardeid (nt HL7 FHIR, [SNOMED CT](https://en.wikipedia.org/wiki/SNOMED_CT)) ja väljumisõigusi.

## Peamised allikad

- Matthew Skelton ja Manuel Pais — *Team Topologies* (vooga joondatud, platvormi-, võimestavad ja keeruka alamsüsteemi meeskonnad; õhim toimiv platvorm).
- GOV.UK Service Manual — *spend controls* ja astmeline kindluse andmine (avastus/alfa/beeta/kasutus); Government Digital Service.
- NHS-i digiteenuste käsiraamat — *NHS service standard* (service-manual.nhs.uk).
- AXELOS — *Management of Portfolios (MoP)* ja *Managing Successful Programmes (MSP)* portfelli ja programmi valitsemiseks.
- Bain & Company — *RAPID* otsustusõiguste raamistik ning RACI vastutuse jaotamise mudel.
- John Doerr — *Measure What Matters* (OKR) tulemuste määratlemiseks.

## Viited

1. Operating model — Wikipedia — https://en.wikipedia.org/wiki/Operating_model
2. Value stream — Wikipedia — https://en.wikipedia.org/wiki/Value_stream
3. Objectives and key results (OKRs) — Wikipedia — https://en.wikipedia.org/wiki/Objectives_and_key_results
4. Responsibility assignment matrix (RACI) — Wikipedia — https://en.wikipedia.org/wiki/Responsibility_assignment_matrix
5. Vendor lock-in — Wikipedia — https://en.wikipedia.org/wiki/Vendor_lock-in
6. Government Digital Service — Wikipedia — https://en.wikipedia.org/wiki/Government_Digital_Service
7. Fast Healthcare Interoperability Resources (HL7 FHIR) — Wikipedia — https://en.wikipedia.org/wiki/Fast_Healthcare_Interoperability_Resources
8. SNOMED CT — Wikipedia — https://en.wikipedia.org/wiki/SNOMED_CT
9. *Team Topologies: Organizing Business and Technology Teams for Fast Flow* — Matthew Skelton & Manuel Pais, IT Revolution — https://teamtopologies.com/book
10. Spend controls and staged assurance (discovery/alpha/beta/live) — GOV.UK Service Manual, Government Digital Service — https://www.gov.uk/service-manual/agile-delivery
11. NHS service standard — NHS digital service manual, NHS England — https://service-manual.nhs.uk/standards-and-technology/service-standard
12. *Managing Successful Programmes (MSP)* and *Management of Portfolios (MoP)* — AXELOS/PeopleCert — https://www.axelos.com/
13. *Measure What Matters* (OKRs) — John Doerr — https://www.whatmatters.com/the-book
