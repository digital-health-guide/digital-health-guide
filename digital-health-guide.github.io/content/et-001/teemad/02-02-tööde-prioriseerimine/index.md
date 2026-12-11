# Teema 2.2 — Tööde prioriseerimine

**Ühe lausega:** prioriseerimine on triaaži üle elanud töö teadlik, läbipaistev järjestamine — väärtuse, kiireloomulisuse, riski ja vaeva tasakaalustamine piiratud võimekusega —, nii et organisatsioon teeb igal hetkel kõige väärtuslikumaid asju, mida ta suudab, ning oskab selgitada, miks.

## Miks see tervishoius ja hoolekandes oluline on

Prioriseerimine on koht, kus strateegiast saab tegelikkus. Organisatsiooni tõeline strateegia ei ole tema avaldatud plaan, vaid järjekord, milles ta asju tegelikult teeb — ning tervishoius ja hoolekandes kannab see järjekord ohutuse, õigluse ja avalike vahendite tagajärgi. Jätke koosvõimetöö madalama prioriteediga ja jagatud hooldusloo areng seisab; jätke tehniline võlg madalama prioriteediga ja süsteem lakkab töötamast kell kaks öösel pühapäeval; jätke ligipääsetavuse parandus madalama prioriteediga ja te tõrjute välja inimesed, kes teenust kõige rohkem vajavad.

Surve on struktuurne: nõudlus ületab alati võimekust ja suur osa sellest nõudlusest on õiguspärane. Juhid vajavad seega meetodeid, mis teevad kompromissid sõnaselgeks ja kaitstavaks, mitte protsessi, kus võidab viimane e-kiri või iga projekt on „tipptähtsusega“. Läbipaistev prioriseerimine muudab ka poliitilist ilma: kui sidusrühmad näevad kriteeriume ja järjestust, nihkub läbirääkimine lobitööst ühiseks vestluseks väärtuse ja viivituse hinna üle. See teema järgneb vastuvõtule (Teema 2.0) ja triaažile (Teema 2.1); see eeldab, et teil on juba nähtav, hinnatud tööde nimekiri järjestamiseks, ning see toidab tarne elutsüklit (Teemad 3.4–8) ja portfelli juhtimist (Teema 5.3 — Ettevõtteülene projektiportfelli juhtimine (EPPM)).

## Põhimõisted

**[Prioriseerimine](https://en.wikipedia.org/wiki/Prioritization)** järjestab tööde nimekirja või portfelli; see erineb triaažist (mis hindas ja suunas iga kirjet eraldi). Prioriseerimine võrdleb kirjeid *üksteise vastu* piiratud võimekuse nimel ning teeb selle võrdluse uuesti, kui tegelikkus muutub.

**[Viivituse hind](https://en.wikipedia.org/wiki/Cost_of_delay)** (Cost of Delay) on parimate meetodite aluseks olev majanduslik lääts: mis maksab — väärtuses, kahjus või rahas — iga nädal, mil seda *ei* tehta? Viivituse hinna sõnaselgeks tegemine raamib prioriseerimise ümber küsimusest „mis on kõige olulisem?“ (kõik) küsimuseks „mis on viivitada kõige kallim?“ (järjestatav küsimus).

**Levinud raamistikud**, igaühel oma sobivus:

- **WSJF (Weighted Shortest Job First)**, [Scaled Agile Frameworkist](https://en.wikipedia.org/wiki/Scaled_agile_framework) (SAFe): hinnake viivituse hind (kasutaja/äriväärtus + ajakriitilisus + riski vähendamine/võimaluse võimaldamine) ja jagage töö suurusega. Kõrgeim WSJF tehakse esimesena. See eelistab loomulikult väikest, suure väärtusega, ajakriitilist tööd ja ignoreerib põhjendamatut kulu.
- **RICE** (Reach × Impact × Confidence ÷ Effort, populariseeris Intercom): tootejuhtimise skoor, mis tasakaalustab entusiasmi kindluse teguriga.
- **[MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method)** (Must / Should / Could / Won't-this-time), [DSDM-ist](https://en.wikipedia.org/wiki/Dynamic_systems_development_method): kategoriseerimine, suurepärane väljalaske või kindla kuupäevaga programmi ulatuse määramiseks, nõrgem peenjärjestusena.
- **Väärtus versus vaev** (2×2): kiire visuaal kiirete võitude ja rahaauku tuvastamiseks; jäme, kuid kiire.
- **[Kano mudel](https://en.wikipedia.org/wiki/Kano_model)**: klassifitseerib funktsioonid põhilisteks (hädavajalikud), toimivust määravateks või rõõmustajateks — kasulik, et tasakaalustada lauapanuseid eristajatega.

Ükski raamistik pole „õige“; igaüks kodeerib erineva väärtuse definitsiooni ning koos hindamise akt on sageli väärtuslikum kui number.

**Käitus versus muutus** on portfelli tasandi tasakaal: „tuled põlema“ operatiivtöö (käitus) versus uus võimekus (muutus). Prioriseerimine peab hõlmama mõlemat, või nähtamatu käitustöö — sealhulgas **[tehniline võlg](https://en.wikipedia.org/wiki/Technical_debt)** ning **ohutuse/turbe parandus** — kaotab iga võistluse säravatele uutele funktsioonidele, kuni see katastroofiliselt ebaõnnestub.

**Võimekuspõhine versus kuupäevapõhine** prioriseerimine: võimekuspõhine järjestus täidab teadaolevat piiratud läbilaset (jätkusuutlik tempo); kuupäevapõhine järjestus töötab tagasi liikumatust tähtajast (regulatiivne kasutuselevõtt) ja kasutab MoSCoW-d mahu painutamiseks. Enamik portfelle vajab mõlemat, rakendatuna eri kirjetele.

## Head tavad

1. **Valige üks peamine raamistik ja rakendage seda järjepidevalt.** Valige oma tööle sobiv meetod — WSJF segatud muudatusportfelli jaoks tõelise ajakriitilisusega, RICE tootefunktsioonide nimekirjade jaoks, MoSCoW kindla kuupäevaga väljalaskete jaoks — ja kasutage seda järjepidevalt, et skoorid oleksid võrreldavad. Raamistiku vahetamine kirje kaupa teeb nimekirja võrreldamatuks ja kutsub üles mängimisele.

2. **Tehke viivituse hind sõnaselgeks, eriti ohutuse ja seadusjärgse töö puhul.** Küsige iga kirje kohta: „Mis maksab kuu viivitus?“ Ohutusparanduse või regulatiivse tähtaja puhul on vastus sageli tõsine ja mittelineaarne, mistõttu need tuleb hinnata, mitte eeldada. Viivituse hind on ühine valuuta, mis lubab vastavustähtaega ja kasutajakogemuse parandust ausalt võrrelda.

3. **Reserveerige sõnaselge võimekus käitusele, tehnilisele võlale ja ohutusele.** Ärge laske „tuled põlema“ tööl, tehnilisel võlal ning turbe-/ohutusparandusel konkureerida funktsioonipõhiselt uue võimekusega — need kaotavad, kuni midagi puruneb. Eraldage püsiv protsent võimekusest (levinud rusikareegel on tähenduslik, kaitstud osa) selle töö jaoks ja käsitlege seda vaieldamatuna.

4. **Prioriseerige tulemuste ja väärtuse, mitte taotleja auastme alusel.** Hinnake organisatsiooni väljendatud tulemuste ja prioriteetide (ideaalis tema [OKR-ide](https://en.wikipedia.org/wiki/Objectives_and_key_results) — vt Teema 10.0) vastu, mitte selle järgi, kes küsis. Kui kõrgema sidusrühma kirje saab madala skoori, on see süsteem, mis töötab; raamistik annab teile õiglase, mitteisikliku aluse selleks vestluseks.

5. **Sobitage meetod piiranguga: võimekus või kuupäev.** Jätkusuutliku muutuste voo puhul järjestage väärtuse järgi ja tõmmake töö teadaoleva võimekuseni. Liikumatu kuupäeva puhul töötage tagasi ja kasutage MoSCoW-d „Musts“ kaitsmiseks ja „Coulds“ painutamiseks. Nende kahe segiajamine — püüd mahutada kindel maht kindlasse aega ja kindlasse võimekusse — on klassikaline tee ebaõnnestunud programmini.

6. **Prioriseerige läbipaistvalt ja läbirääkige avalikult.** Avaldage järjestatud tööde nimekiri ja selle taga olev hindamine. Läbipaistvus muudab prioriseerimise eraviisiliste tehingute jadast ühiseks läbirääkimiseks, kus kompromissid on nähtavad: teie kirje liigutamiseks ülespoole peab midagi muud liikuma allapoole ja kõik näevad hinda. See on kõige võimsam de-politiseerimise käik, mis tarnejuhile saadaval on.

7. **Prioriseerige uuesti korrapärase rütmiga — ja ainult siis.** Seadke rütm (näiteks igakuine või kvartaalne portfelli ülevaatus, pluss kergem tööde nimekirja täpsustamine vahepeal), mille juures prioriteete uute tõendite vastu uuesti vaadatakse. Ülevaatuste vahel hoidke joont, et meeskonnad saaksid stabiilse stardiraja. Pidev ümberprioriseerimine on sama kahjulik kui mitte kunagi ümberprioriseerimine — see hävitab voo ja ei lõpeta midagi.

8. **Kaitske mängimise ja vale täpsuse eest.** Suhtelised skoorid (Fibonacci, T-särgi suurused) on hinnangud, mitte tõed; WSJF 8,3 pole tähenduslikult parem kui 7,9. Kasutage numbreid *järjestatud vestluse teavitamiseks*, jälgige paisutatud sisendeid ja laske kogenud otsustusel ilmselgelt perverssest skoorist üle sõita — pannes põhjuse kirja.

## Küsimused meeskonnaga arutamiseks

1. **Mis on meie aus vastus küsimusele „mis maksab kuu viivitus tegelikult?“ töö kohta, mida me järjest edasi lükkame?**
   Viivituse hind on ühine valuuta, mis lubab vastavustähtaega ja kasutajakogemuse näpunäidet ausalt võrrelda, kuid enamik organisatsioone ei tee seda kunagi sõnaselgeks ja jääb seetõttu vaikeväärtuse „kõik on oluline“ juurde — mis pole järjestatav väide. See loeb tervishoius ja hoolekandes teravalt, sest mõne töö edasilükkamise hind on tõsine ja mittelineaarne: edasi lükatud ohutusparandus või koosvõime sõltuvus võib kuude kaupa kahjutult seista ja siis katastroofiliselt ebaõnnestuda, samal ajal kui edasi lükatud mugavusfunktsioon maksab peaaegu mitte midagi. Meeskond peaks arutama, kas nad suudavad oma kõige vaidlustatumate kirjete viivituse hinda tegelikult sõnastada, ja astuma ebamugavatele juhtumitele vastu, kus aus vastus on „väga vähe“ populaarse projekti puhul ja „potentsiaalselt tõsine intsident“ nähtamatu puhul. Konkreetsed nurgad: võtke kolm kirjet, mis praegu nimekirja keskel kinni on, ja sundige igaühe kohta kirjutama viivituse hinna lause; küsige, kas tehnilist võlga ja ohutusparandust on kunagi viivituse hinna järgi üldse hinnatud või kaotavad nad iga võistluse, sest ei sisene sellesse kunagi. Hea vastus eristab kirjeid, mille viivituse hind on ligikaudu lineaarne, neist, kus see tõuseb tähtaja või rikkepunkti juures, ning kasutab seda kuju järjekorra õigustamiseks. Ebaaus versioon peidab end sõnade „see kõik on prioriteet“ taha, mis ongi täpselt prioriseerimise puudumine, mida see küsimus peaks paljastama.

2. **Kui palju võimekust oleme valmis käituse, tehnilise võla ja ohutuse jaoks eraldi tagama — ja kas kaitseme seda, kui saabub särav uus pakkumine?**
   See on kompromiss, mis kõige töökindlamalt valesti läheb: „tuled põlema“ töö, tehniline võlg ning turbe- või ohutusparandus on nähtamatud ja kaotavad funktsioonipõhiselt uuele võimekusele, kuni midagi puruneb kell kaks öösel pühapäeval. Arutelu ei ole selle üle, kas osa võimekusest kaitsta — peaaegu kõik nõustuvad põhimõtteliselt —, vaid konkreetse protsendi üle ja, palju raskem, kas juhtkond tõesti seda joont hoiab, kui kõrgema toetaja põnev projekt esimest korda eraldise kallale tahab minna. Tervishoius ja hoolekandes hõlmavad panused patsiendiohutust ja süsteemide töökindlust, millele arstid toetuvad, seega on osa vaieldamatuks käsitlemine ohutushoiak, mitte ainult hea hügieen. Konkreetsed nurgad: vaadake tagasi viimasele suurele intsidendile või möödakukkumisele ja küsige, kas see tuleneb edasi lükatud käitus- või võlatööst, mis ei võitnud kunagi prioriteedivõistlust; nimetage inimene, kellel on volitus keelduda kaitstud võimekuse rüüstamisest, ja testige, kas ta tõesti keelduks. Tugev vastus kohustub konkreetsele kaitstud osale ja, mis kriitilisem, kirjeldab valitsemist, mis hoiab seda surve all kaitstuna, mitte ei usalda häid kavatsusi. Aus versioon möönab, et eraldis on päris ainult siis, kui see elab üle kokkupuute ruumi kõige võimsama sidusrühmaga.

3. **Kui kõrgema sidusrühma kirje saab madala skoori, kas meil on läbipaistvus ja julgus lasta järjestusel püsida?**
   Prioriseerimine tulemuste, mitte taotleja auastme alusel kõlab ilmselgelt, kuid HiPPO efekt — kõige kõrgemalt tasustatud inimese arvamus, mis vaikselt hindamisest üle sõidab — on hierarhilistes NHS-i ja valitsusorganisatsioonides vaikimisi ebaõnnestumine ning see on kahjulik just seetõttu, et see on vaikne. Pinge on selles, et madala skooriga kõrgema isiku kirje on sageli süsteem, mis töötab õigesti, kuid ilma läbipaistva, avaldatud järjestuse ja selle hindamispõhjenduseta pole tarnejuhil mitteisiklikku alust selleks vestluseks ja ta järeleandmine on tavaline. Meeskond peaks arutama, kas nende tööde nimekiri ja skoorid on taotlevatele organisatsioonidele tõeliselt nähtavad, sest avatud kompromissiläbirääkimine — „et teie oma ülespoole liigutada, milline kõrgema skooriga kirje liigub allapoole ja kas olete selle viivituse hinnaga rahul?“ — on kõige võimsam de-politiseerimise käik, ja see toimib ainult avalikult. Konkreetsed nurgad: tuletage meelde viimast korda, kui kõrgema isiku taotlus järjekorrast mööda hüppas, ja küsige, mis oleks juhtunud, kui järjestus oleks olnud avalik; kaaluge hindamispõhjenduse hoidmist valitsemiskirjena, mida saaksite näidata juhatusele, ICB-le või auditeerijatele. Hea vastus seob läbipaistvuse (avaldage järjestus ja skoorid) harjutatud, mitteisikliku stsenaariumiga ülesõidu vestluseks ning tuvastab, kellel on volitus seda hoida. Kõrvalepõikav vastus käsitleb seda hüpoteesina; tegelikkuses juhtub see enamikul nädalatel ja plaan peab sellele vastu pidama.

4. **Kas oleme tegelikult ühele prioriseerimisraamistikule pühendunud või hindame vaikselt iga kirjet sellise meetodiga, mis sellele meeldib?**
   Ühe peamise raamistiku valimine ja selle järjepidev rakendamine on see, mis muudab tööde nimekirja võrreldavaks; hetkel, kui WSJF-i kasutatakse ühe pakkumise jaoks, väärtus-versus-vaev aavet teise jaoks ja „direktor tõesti tahab seda“ kolmanda jaoks, lakkab järjestus midagi tähendamast ja mängimine hiilib sisse. Pinge on selles, et ükski üksik raamistik ei sobi igat liiki tööle — WSJF sobib segatud muudatusportfelli, RICE tootefunktsioonide nimekirja, MoSCoW kindla kuupäevaga väljalaske jaoks —, seega on aus arutelu see, milline on teie *peamine* meetod ja kus teine on õigustatult lubatud, mitte mugav põgenemisluuk. Tervishoius ja hoolekandes loeb see, sest vastavustähtaega, arsti taotletud funktsiooni ja andmebaasi uuendust tuleb kaaluda samal skaalal ning ainult järjepidev meetod lubab seadusjärgset kirjet ja mugavuskirjet omavahel järjestada ilma erilise palveta. Konkreetsed nurgad: auditeerige viimast tosinat prioriseerimisotsust ja kontrollige, kas sama meetodit rakendati tõeliselt või nihkus meetod eelnevalt kindlaksmääratud vastuse õigustamiseks; jälgige „raamistikuteatrit“, kus keerukas hindamine toodab numbri, mille alusel keegi siis ei tegutse. Hea vastus nimetab peamise raamistiku, selgitab kitsaid, põhimõttelisi juhtumeid, kus kasutatakse teist, ning käsitleb skoori järjestatud vestluse teavitajana, mitte tõena. Nõrk vastus laseb igal taotlejal tuua oma matemaatika, mis ei erine meetodi puudumisest.

5. **Kas oleme ausad selle suhtes, milline töö on võimekusega seotud ja milline kuupäevaga seotud — või püüame fikseerida mahtu, kuupäeva ja võimekust korraga?**
   Prioriseerimine peab sobima piiranguga: jätkusuutlik muutuste voog järjestatakse väärtuse järgi ja tõmmatakse teadaoleva võimekuseni, samal ajal kui liikumatu regulatiivne kasutuselevõtt töötatakse tagasi kuupäevast, MoSCoW kaitseb „Musts“ ja painutab „Coulds“. Klassikaline tee ebaõnnestunud programmini on nende kahe segiajamine — mahu, kuupäeva ja võimekuse samaaegne lukustamine — ja see on tervishoius ja hoolekandes eriti ahvatlev, kus seadusjärgne tähtaeg tundub vaieldamatu ning sidusrühmad eeldavad, et täismaht on sama vaieldamatu. Meeskond peaks arutama, kirje kaupa, kas iga suurem töö on tõeliselt võimekuse- või kuupäevapõhine, sest kuupäevapõhise programmi käsitlemine justkui paindliku ajaga või igapäevase voo käsitlemine justkui kõva tähtajaga prioriseerib vääralt kõik allavoolu. Konkreetsed nurgad: võtke liikumatu kasutuselevõtt ja küsige, millised nõuded on tõeliselt „Must“ õigusliku miinimumi jaoks versus „Should“ või „Could“, mis on kohustuslikku kogumisse sisse smugeldatud; otsige programmi, kus kõik kolm piirangut on vaikselt fikseeritud, ja nimetage, mis tegelikult järele annab, kui tegelikkus hammustab. Hea vastus klassifitseerib töö selle siduva piirangu järgi ja rakendab sobivat meetodit teadlikult, hoides võimekuspõhist voogu ja kuupäevapõhist tarnet eraldi distsipliinidena. Ebarealistlik vastus lubab täismahtu, fikseeritud kuupäeval, fikseeritud võimekuse piires, ja loodab.

6. **Mis on meie ümberprioriseerimise rütm ja kas meil on distsipliin hoida järjestust ülevaatuste vahel stabiilsena?**
   Prioriteete tuleb uute tõendite vastu uuesti vaadata, kuid rütmiga — igakuine või kvartaalne portfelli ülevaatus kergema täpsustamisega vahepeal —, sest pidev ümberprioriseerimine on sama kahjulik kui mitte kunagi ümberprioriseerimine: see hävitab voo ja ei lõpeta midagi. Pinge on tõeline: tegelikkus tõepoolest muutub, uus ohutussignaal või rahastuse nihe võib õigustada ümberjärjestamist, kuid iga poolel teel tehtud ümberkorraldus maksab meeskondadele nende stardiraja ja jätab poolelioleva töö hätta. Tervishoius ja hoolekandes, kus tarnemeeskonnad on sageli ülepingutatud ja sõltuvused ulatuvad mitme organisatsiooni vahel, on loksumine kallis ja moraali närbutav, seega on stabiilne stardirada ülevaatuste vahel nii tootlikkuse ja töötajate hoidmise kui ka tarne küsimus. Konkreetsed nurgad: kontrollige, mitu korda viimasel kvartalil tööde nimekirja tipp väljaspool ajastatud ülevaatust muutus ja mis selle tulemusena tarniti; leppige ette kokku kitsad kriteeriumid — tõeline hädaolukord, mitte vali sidusrühm —, mis õigustavad rütmi rikkumist. Hea vastus seab sõnaselge rütmi, kaitseb stardirada ülevaatuste vahel ja suudab osutada tööle, mis tegelikult lõppes, sest järjestus püsis. Läbikukkuv vastus prioriseerib uuesti iga kord, kui viimane e-kiri saabub, ajades liikumise segi reageerimisvõimega, samal ajal kui mitte miski ei jõua finišisse.

## Praktikas: näide tervishoiust ja hoolekandest

ICB digiportfelli meeskonnal oli kaksteist konkureerivat pakkumist ja võimekus ehk viiele. Ajalooliselt oli järjestus järginud organisatsioonilist vanemust ja tehniline võlg ei esinenud üldse. Nad võtsid muudatustöö jaoks kasutusele WSJF-i ja eraldasid kindla osa võimekusest käitusele, tehnilisele võlale ja ohutusele.

Iga pakkumist hinnati koos — äriväärtus, ajakriitilisus, riski vähendamine/võimaluse võimaldamine ja töö suurus — ühel istungil tarne-, kliiniliste ja rahandushäältega. Seadusjärgne andmeesituse tähtaeg sai ajakriitilisuse osas väga kõrge hinde ja, olles mõõduka suurusega, tõusis WSJF-is tippu. Suur, populaarne analüütikaplatvorm sai hästi väärtuse osas, kuid selle suurus lükkas selle järjestuses allapoole — tulemus, mis oleks vanemuspõhise järjestuse korral olnud mõeldamatu ja mille raamistik tegi kaitstavaks. Pikalt edasi lükatud andmebaasi uuendus, varem nähtamatu, rahastati kaitstud käituse osast, enne kui see jõudis ebaõnnestuda.

Otsustavalt jagati järjestatud tööde nimekirja ja selle skoore kõigile taotlevatele organisatsioonidele. Kui üks haiglaühendus nõudis oma pakkumise järjekorrast mööda hüppamist, ei olnud vestlus „keda te tunnete?“, vaid „milline neist kõrgema skooriga kirjetest peaks allapoole liikuma ja kas olete selle viivituse hinnaga rahul?“. Läbirääkimine toimus avalikult ja ICB sai oma juhatusele tõendada, et järjestus peegeldas väärtust ja viivituse hinda, mitte poliitikat.

## Sektorivaated

### Iduettevõte

Rahastuspiiranguga digitervise iduettevõte prioriseerib kõigepealt tegutsemisaja suhtes, seega peaks selle järjestusmeetod olema kerge ja väärtusjuhitud — väärtus-versus-vaev 2×2 või lihtne RICE skoor on tavaliselt piisav ning keerukas WSJF-masinavärk on kolmekümne kirjega tööde nimekirja jaoks liialdus. Domineeriv viivituse hind on eksistentsiaalne: NICE hinnangu või juhtkliendi vajamineva tõendi puudumine võib ettevõtte lõpetada, mis järjestab selgelt kõrgemale meeldiva funktsiooni. Raskeim distsipliin on reserveerida mingit võimekust tehnilisele võlale ja ohutusparandusele, kui iga nädal nõuab järgmist tulufunktsiooni, ometi on selle täielik vahelejätmine see, mis põhjustab noore toote kinnijäämist just siis, kui see skaleerub. Ümberprioriseerimine on sage ja asutajapõhine, seega on risk loksumine — vastumeede on hoida stabiilset järjestust vähemalt lühike sprint, et midagi tegelikult välja jõuaks.

### Väikeettevõte

Väljakujunenud väike teenuseosutaja — perearstipraksis, kogukonnaapteek, hooldekodu või ühe asukohaga kliinik — prioriseerib peaaegu ilma varuta: sama käputäis inimesi juhib teenust ja kõiki muudatustöid, seega peab järjestus olema jõhkralt lihtne ning väärtus-versus-vaev 2×2, mida igaüks meeskonnas lugeda suudab, on väärtuslikum kui hindamismudel, mida kellelgi pole aega hoida. Domineeriv viivituse hind on tavaliselt seadusjärgne või ohutusest ajendatud — andmeturbe tööriistakomplekti tähtaeg, kliinilise ohutuse parandus, riikliku tarnija kohustuslik süsteemiuuendus — ja need peavad olema tipus, sest väikese teenuseosutaja kohustused on samad mis suurel haiglaühendusel, ilma ressurssideta tõrke neelamiseks. Vabatahtlikud parendused konkureerivad tõeliselt teenuse käitamisega, seega on aus distsipliin kaitsta väikest korrapärast ajaosa vaieldamatu käitus- ja paranduse töö jaoks, mitte lasta sellel igal nädalal patsiendile suunatud nõudlusele kaotada. Õhukese või puuduva eraldi IT-võimekusega määravad suure osa „kuidast“ tarnijad ja raamlepingud, seega on prioriseerimine sageli tarnijast ajendatud muudatuste ja vähestest asjadest, mida praksis kontrollida saab, järjestamine ning järjestuse hoidmine piisavalt kaua, et midagi ühe kiire nädala ja järgmise vahel lõpule jõuaks.

### Suurorganisatsioon

NHS-i haiglaühendus või ICS haldab segatud muudatusportfelli tõelise ajakriitilisuse ja suurte käitusekohustustega, mis on täpselt see kuju, mille jaoks WSJF ja eraldi tagatud käitus/tehniline võlg/ohutus osa on kavandatud. Poliitika on tõeline väljakutse: mitu toetavat organisatsiooni, HiPPO surve ja pärandootused, et vanemus määrab järjestuse, seega on järjestatud tööde nimekirja ja selle skooride läbipaistvus suurorganisatsiooni peamine de-politiseerimise tööriist. Prioriseerimine hõlmab siin portfellibürood ja peab ühitama võimekuspõhise voo igapäevaste muudatuste jaoks kuupäevapõhiste programmidega, mis töötavad tagasi liikumatutest regulatiivsetest kasutuselevõttudest, painutades mahtu MoSCoW kaudu. Kuna haiglaühendus peab tõendama raha eest saadavat väärtust oma juhatusele, ICB-le ja auditeerijatele, säilitatakse hindamispõhjendus valitsemiskirjena, mitte ei visata ära pärast otsuse tegemist.

### Avalik sektor

NHS Englandis, DHSC-s või detsentraliseeritud valitsuses on prioriseerimine portfelli juhtimine riiklikus mastaabis, ametlikustatud portfellide juhtimise (MoP) ja rahandusministeeriumi viie juhtumi mudeli kaudu, kus viivituse hinda mõõdetakse rahvastiku tervises, seadusjärgses vastavuses ja miljardites naeltes. Suur osa portfellist on mittekaalutlus — kohustuslikud esitused, õiguslikud tähtajad, ministri lubadused —, seega peab meetod järjestama kohustusliku töö *kuidas* ja *millal*, mitte *kas* seda teha, ning liikumatu kuupäevaga programmid domineerivad. Riskiisu on madal ja kontroll vastandlik: National Audit Office ja Public Accounts Committee testivad, kas järjestus peegeldas väärtust ja viivituse hinda või ainult poliitilist mugavust, seega on sõnaselge, avaldatud prioriseerimise alus nii kaitse kui ka juhtimisvahend. Õiglus on väärtuse seadusjärgne mõõde, seega peaks valitsuse hindamismudel kaaluma mõju kõige vähem teenindatud rahvastikule, mitte ainult koondkasu, või see eelistab süstemaatiliselt juba hästi teenindatuid.

## Levinud ebaõnnestumise mustrid

- **Kõik on esimese prioriteedi.** Tõelist järjestust pole, nii et valitseb valjem hääl või lähim tähtaeg. *Parandus:* sundige range järjestus; viigid pole tipus lubatud.
- **Käitus ja tehniline võlg kaotavad alati.** Nähtamatu operatiiv- ja parandustöö näljutatakse, kuni see ebaõnnestub. *Parandus:* eraldi tagatud, kaitstud võimekus.
- **HiPPO ülesõit.** Kõige kõrgemalt tasustatud isiku arvamus sõidab iga kord vaikselt hindamisest üle. *Parandus:* läbipaistvad skoorid ja avatud kompromissiläbirääkimine.
- **Raamistikuteater.** Keerukas hindamine toodab numbri, mille alusel keegi ei tegutse. *Parandus:* laske skooril teavitada tõelist, rakendatud järjestatud järjekorda.
- **Kindel maht + kindel kuupäev + kindel võimekus.** Kõik kolm piirangut lukustatud, mis garanteerib ebaõnnestumise. *Parandus:* painutage mahtu MoSCoW-ga või võimekust või kuupäeva.
- **Loksumine.** Prioriteedid muutuvad iganädalaselt; midagi ei lõppe. *Parandus:* kindel ümberprioriseerimise rütm ja stabiilsed stardirajad vahepeal.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| **Meetod ja alus** | Meetodit pole; järjestus vanemuse või tähtaja järgi | Raamistikku kasutatakse ebajärjekindlalt või ainult osa töö jaoks | Üks peamine raamistik rakendatud järjepidevalt; viivituse hinda arvestatakse | Hindamise sisendeid juhitakse ja kalibreeritakse; prioriseerimisotsuseid mõõdetakse väljendatud tulemuste vastu | Raamistik häälestatud tulemustele/OKR-idele; võimekus- ja kuupäevapõhiseid meetodeid kasutatakse teadlikult |
| **Käitus/muutus ja tehnilise võla tasakaal** | Käitus ja tehniline võlg nähtamatud; rahastatakse ainult uut tööd | Mõningane teadlikkus käitusest/võlast, kuid kaitstud võimekust pole | Eraldi tagatud võimekus käitusele, tehnilisele võlale ja ohutusele | Kaitstud osa jälgitakse mõõdikuna; käitus/võlg ja ohutusparandus kinnitatud sihi vastu | Käitus/muutus tasakaalu juhitakse aktiivselt ja vaadatakse üle väärtuse vastu |
| **Läbipaistvus ja rütm** | Prioriteedid läbipaistmatud; muudetud reaktiivselt ja pidevalt | Tööde nimekiri osaliselt nähtav; ebakorrapärased ülevaatused | Järjestatud tööde nimekiri avaldatud; kindel ümberprioriseerimise rütm | Rütmist kinnipidamist ja ümberprioriseerimise loksumist jälgitakse; hindamispõhjendus säilitatud juhatuste ja auditeerijate valitsemiskirjena | Avatud kompromissiläbirääkimine on norm; rütm stabiilne; skoore kontrollitakse tulemuste vastu |

## Kontrollnimekiri

- [ ] Valitud on üks peamine prioriseerimisraamistik ja seda rakendatakse järjepidevalt.
- [ ] Viivituse hind on tehtud sõnaselgeks, eriti ohutuse ja seadusjärgse töö puhul.
- [ ] Võimekus on eraldi tagatud käitusele, tehnilisele võlale ning ohutuse/turbe tööle.
- [ ] Kirjeid hinnatakse tulemuste/OKR-ide, mitte taotleja vanemuse vastu.
- [ ] Võimekus- ja kuupäevapõhiseid meetodeid kasutatakse õigete kirjete jaoks.
- [ ] Järjestatud tööde nimekiri ja selle hindamine on sidusrühmadele avaldatud.
- [ ] Kompromissidest peetakse läbirääkimisi avalikult: ühe ülespoole liigutamiseks liigub teine allapoole.
- [ ] Ümberprioriseerimine toimub kindla rütmiga, stabiilsete stardiradadega vahepeal.
- [ ] Skoore käsitletakse hinnangutena; mängimise ja vale täpsuse suhtes ollakse valvsad.
- [ ] Praegust järjestust saab juhatusele selgitada ja kaitsta.

## Peamised allikad

- Scaled Agile Framework (SAFe) — Weighted Shortest Job First (WSJF) ja viivituse hind.
- Reinertsen, D. — *The Principles of Product Development Flow* (viivituse hind, järjekordade majandus).
- Intercom — RICE hindamismudel (Reach, Impact, Confidence, Effort).
- DSDM / Agile Business Consortium — MoSCoW prioriseerimine.
- Kano, N. — Kano kliendirahulolu mudel.
- Cabinet Office / AXELOS — Management of Portfolios (MoP) — portfelli prioriseerimine ja tasakaal.
- NHS Digital Service Standard ja GOV.UK Service Manual — kõige olulisemate kasutajavajaduste prioriseerimine; OKR-id (Doerr, *Measure What Matters*) tulemuste joondamiseks.

## Viited

1. Prioritization — Wikipedia — https://en.wikipedia.org/wiki/Prioritization
2. Cost of delay — Wikipedia — https://en.wikipedia.org/wiki/Cost_of_delay
3. Scaled agile framework — Wikipedia — https://en.wikipedia.org/wiki/Scaled_agile_framework
4. MoSCoW method — Wikipedia — https://en.wikipedia.org/wiki/MoSCoW_method
5. Dynamic systems development method — Wikipedia — https://en.wikipedia.org/wiki/Dynamic_systems_development_method
6. Kano model — Wikipedia — https://en.wikipedia.org/wiki/Kano_model
7. Technical debt — Wikipedia — https://en.wikipedia.org/wiki/Technical_debt
8. Objectives and key results — Wikipedia — https://en.wikipedia.org/wiki/Objectives_and_key_results
9. Weighted Shortest Job First (WSJF) and Cost of Delay — Scaled Agile Framework (SAFe) — https://framework.scaledagile.com/wsjf
10. Reinertsen, D. — *The Principles of Product Development Flow* — Celeritas Publishing — https://www.celeritas.com/
11. The RICE scoring model (Reach, Impact, Confidence, Effort) — Intercom — https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/
12. MoSCoW prioritisation — DSDM / Agile Business Consortium — https://www.agilebusiness.org/dsdm-project-framework/moscow-prioritisation.html
13. Management of Portfolios (MoP) — AXELOS / Cabinet Office — https://www.axelos.com/
14. Doerr, J. — *Measure What Matters* (OKRs) — Portfolio/Penguin — https://www.whatmatters.com/
15. The Green Book: appraisal and evaluation in central government (five-case model) — HM Treasury — https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government
