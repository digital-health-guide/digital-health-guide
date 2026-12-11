# Teema 1.5 — Õigusraamistik ja vastavus

**Ühe lausega:** vastavus digitervises ja hoolekandes pole juriidiline järelmõte, vaid kattuvate seadusest tulenevate kohustuste, kohustuslike standardite ja vabatahtliku kindluse andmise kaart, millel tuleb navigeerida teadlikult, riskiga proportsionaalselt ja selge omandiga — sest eksimus on ohutuse, õigluse ja avalikkuse usalduse läbikukkumine, mitte üksnes trahv.

## Miks see tervishoius ja hoolekandes oluline on

Enamikus valdkondades seab regulatsioon põranda: järgige seda ja väldite karistusi. Tervishoius ja hoolekandes on õigusraamistikus talletatud raskelt omandatud õppetunnid sellest, kuidas digisüsteemid rikke korral inimesi kahjustavad — valesti märgistatud annus, kadunud lugu, kallutatud algoritm, andmeleke, mis paljastab inimese kõige tundlikumad andmed. Vastavus näitab siin, kas olete neile kahjudele üldse mõelnud. Juht, kes käsitleb seda paberitööna, ütleb teile, et ta pole.

Maastik on ka tõesti rahvarohke ja selles raskus peitubki. Ainus patsientidele suunatud rakendus võib olla korraga ühe asutuse reguleeritav meditsiiniseade, töödelda isikuandmeid teise pädevusalas, olla tellitav ainult riikliku hindamise läbimisel, asuda hooldusjärelevalve inspekteeritava teenuse sees ja olla loodud arstide poolt, kes vastutavad omaenda kutseregulaatorite ees. Keegi ei kirjutanud seda kaarti sidusa tervikuna; see kuhjus. Teie töö juhina pole pähe õppida iga reeglit, vaid hoida meeles maastiku *kuju* — kes mida katab, millised vahendid on kohustuslikud ja millised soovituslikud ning kus teie konkreetne teenus selles paikneb.

Lõpuks on tegu avaliku raha ja seadusest tuleneva kohustusega. Nõuetele mittevastava süsteemi kasutuselevõtmisel ei jäta te organisatsiooni üksnes järelevalvemeetmete ohtu; võite rikkuda kohustusi patsientide ja kodanike ees ning kulutada avalikke vahendeid millelegi, mida te ei tohi seaduslikult käitada. Seetõttu raamib see teema järgnevaid üksikasjalikumaid teemasid kliinilisest ohutusest (Teema 1.6 — Kliiniline ohutus ja riskijuhtimine), teabehaldusest (Teema 1.7 — Teabehaldus, andmekaitse ja küberturve), andmeeetikast (Teema 1.8 — Andmeeetika, nõusolek ja avalikkuse usaldus) ja kindluse andmisest (Teema 6.4 — Valitsemine ja kindluse andmine). See teema on navigaator; need on detailsed kaardid.

## Põhimõisted

**Kolm kohustuste tasandit.** Kõige kasulikum eristus on seadusest tuleneva regulatsiooni, kohustuslike standardite ja vabatahtliku kindluse andmise vahel. [Seadusest tulenev regulatsioon](https://en.wikipedia.org/wiki/Regulatory_compliance) on õigus — seda jõustab õiguslike volitustega järelevalveasutus ja selle üle ei kaubelda (näiteks andmekaitseõigus või nõue registreerida meditsiiniseade). *Kohustuslikud standardid* on lepingulised või poliitikast tulenevad nõuded, mida peate süsteemis tegutsemiseks täitma ka siis, kui need pole esmane õigusakt — näiteks riiklikud NHS-i vahendid, millest tellimine sõltub. *Vabatahtlik kindluse andmine* on see, kui otsustate näidata kvaliteeti tunnustatud võrdlusaluse suhtes, et luua usaldust, võita hankeid või ennetada tulevast regulatsiooni. Teadmine, millisele tasandile nõue kuulub, ütleb, mis juhtub, kui jätate selle täitmata: süüdistus, turult väljajätmine või mainekahju.

**Care Quality Commission (CQC).** [Care Quality Commission](https://en.wikipedia.org/wiki/Care_Quality_Commission) on Inglismaa tervishoiu ja täiskasvanute sotsiaalhoolekande sõltumatu järelevalveasutus. See registreerib, inspekteerib ja hindab teenuseosutajaid selle järgi, kas teenused on ohutud, tõhusad, hoolivad, reageerivad ja hästi juhitud. Digiteenused sellest ei pääse: kui tehnoloogia on osa abi osutamisest, ulatuvad CQC küsimused ohutuse ja juhtimise kohta teie käitatavate süsteemideni ning selle „hästi juhitud“ valdkond uurib üha enam digi- ja andmeküpsust.

**MHRA ja meditsiiniseadmed.** [Medicines and Healthcare products Regulatory Agency](https://en.wikipedia.org/wiki/Medicines_and_Healthcare_products_Regulatory_Agency) (MHRA) reguleerib Ühendkuningriigis ravimeid ja [meditsiiniseadmeid](https://en.wikipedia.org/wiki/Medical_device). Otsustav on, et tarkvara võib *ise olla* meditsiiniseade: tarkvara meditsiiniseadmena (Software as a Medical Device, SaMD) on meditsiiniliseks otstarbeks — diagnoosimiseks, ennetamiseks, seireks, raviks — mõeldud tarkvara, mis pole osa riistvaraseadmest. Kui teie rakendus arvutab annust, triaažib sümptomit või tõlgendab pilti, on see väga tõenäoliselt meditsiiniseade ning see tuleb enne turule laskmist klassifitseerida, registreerida ja varustada asjakohase vastavusmärgisega.

**Vastavusmärgised: UKCA ja CE.** Suurbritannia turule lastav meditsiiniseade vajab [UKCA-märgist](https://en.wikipedia.org/wiki/UKCA_marking) (UK Conformity Assessed), Brexiti-järgset Briti vastet [CE-märgisele](https://en.wikipedia.org/wiki/CE_marking) (Conformité Européenne). Praegu aktsepteeritakse CE-märgisega seadmeid Suurbritannias üleminekukorra alusel ja Põhja-Iirimaa järgib ELi reegleid — seega sõltub vajalik märgis sellest, kuhu seadme turule lasete. See on elav ja nihkuv valdkond; käsitlege täpset nõuet millenagi, mis tuleb kinnitada, mitte eeldada.

**NICE ja tõendusstandardite raamistik.** [National Institute for Health and Care Excellence](https://en.wikipedia.org/wiki/National_Institute_for_Health_and_Care_Excellence) (NICE) koostab juhiseid selle kohta, mis töötab ja mis on kulutõhus. Selle digitervise tehnoloogiate tõendusstandardite raamistik (ESF) sätestab riskiga proportsionaalselt, milliseid tõendeid peaks digitoode näitama, enne kui süsteem selle omaks võtab. NICE pole litsentsivärav nagu MHRA, kuid selle hinnangud kujundavad tellimist tugevalt — MHRA registreerimise läbimine tõendab, et seadet on ohutu müüa; NICE-iga joondatud tõendite ootuste täitmine aitab tõendada, et seda tasub osta (vt Teema 1.3 — Tõenduspõhised otsused).

**ICO ja andmekaitseõigus.** [Information Commissioner's Office](https://en.wikipedia.org/wiki/Information_Commissioner%27s_Office) (ICO) on Ühendkuningriigi sõltumatu andmekaitse ja teabevabaduse järelevalveasutus. See jõustab Ühendkuningriigi [isikuandmete kaitse üldmäärust](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) (GDPR) ja [2018. aasta andmekaitseseadust](https://en.wikipedia.org/wiki/Data_Protection_Act_2018), mis määravad, kuidas tohite isikuandmeid seaduslikult töödelda — ning terviseandmed on „eriliik“, millele kehtib tugevaim kaitse. ICO võib uurida, nõuda muudatusi ja määrata märkimisväärseid trahve. Sisu käsitleb Teema 1.7; siin piisab meeles pidada, et ICO on teie andmekaitse järelevalveasutus ja terviseandmetele kehtib kõrgem latt.

**Kohustuslikud NHS-i vahendid.** Esmaste õigusaktide kõrval haldab NHS oma kohustuslikke vahendeid. Data Security and Protection Toolkit (DSPT) on iga-aastane enesehindamine, mille peab täitma iga NHS-i patsiendiandmeid käitlev organisatsioon, et näidata andmeturbe ja teabehalduse standardite täitmist. Digital Technology Assessment Criteria (DTAC) on miinimumnõue, mille digitervise tehnoloogia peab NHS-i organisatsioonide poolt tellimiseks täitma, hõlmates kliinilist ohutust, andmekaitset, tehnilist turvalisust, koosvõimet ja kasutatavust. Kliinilise ohutuse standardid DCB0129 (tootjatele) ja DCB0160 (kasutuselevõtvatele organisatsioonidele) nõuavad dokumenteeritud kliinilise riskijuhtimise protsessi — ohulogi, kliinilise ohutuse spetsialisti, ohutusjuhtumit — ning on Teema 1.6 selgroog.

**Kutseregulaatorid.** Reguleeritakse inimesi, mitte üksnes tooteid. [General Medical Council](https://en.wikipedia.org/wiki/General_Medical_Council) (GMC) registreerib arste ja kehtestab neile standardid ning [Nursing and Midwifery Council](https://en.wikipedia.org/wiki/Nursing_and_Midwifery_Council) (NMC) teeb sama õdede ja ämmaemandate puhul. Kui arstid ja õed kavandavad, kinnitavad või käitavad digiteenuseid, rändavad nende kutsekohustused kaasa — süsteemi kinnitav kliinilise ohutuse spetsialist tegutseb kutsealase vastutuse alusel, mitte üksnes organisatsiooniskeemi rollis.

**Horisont ja kontekst: ELi kord.** Ka väljaspool ELi on [tehisintellekti määrus](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act) ja [määrus (EL) 2017/745](https://en.wikipedia.org/wiki/Regulation_(EU)_2017/745) (ELi meditsiiniseadmete määrus, MDR) olulised — need määravad liikumise suuna, seovad teid, kui teenindate ELi turge või Põhja-Iirimaad, ning näitavad sageli ette, kuhu Ühendkuningriigi reeglid järgmisena liiguvad. Selliste muutuste jälgimine on iseenesest vastavusdistsipliin.

**Vastavuskaart ja register.** Vastavuskaart loetleb teie teenuse kohta iga kehtiva kohustuse kõigil kolmel tasandil ning vastavusregister jäädvustab igaühe oleku, omaniku, tõendid ja ülevaatuse kuupäeva. Koos muudavad need hajusa maastiku juhitud ja auditeeritavaks positsiooniks — vahe lause „me arvame, et vastame nõuetele“ ja lause „siin on iga kohustuse nimeline omanik ja kehtivad tõendid“ vahel.

## Head tavad

1. **Klassifitseerige oma teenus enne kontrollide üle vaidlemist.** Esimene küsimus pole „kas vastame nõuetele?“, vaid „mis me õiguslikult oleme?“. Selgitage varakult välja, kas teie toode on meditsiiniseade (ja selle riskiklass), kas olete vastutav või volitatud andmetöötleja ning millised kohustuslikud NHS-i vahendid kehtivad. Vale klassifikatsioon teeb iga järgneva otsuse valeks; õige ütleb, millised ülaltoodud tasanditest ja asutustest teid tegelikult seovad.

2. **Koostage ja hoidke elus vastavuskaart ja register.** Loetlege teenuse iga kehtiv kohustus seadusest tuleneva regulatsiooni, kohustuslike standardite ja vabatahtliku kindluse andmise lõikes ning märkige igaühele omanik, hetkeolek, toetavad tõendid ja järgmise ülevaatuse kuupäev. Hoidke see elavana, ajakava järgi üle vaadatuna, mitte dokumendina, mis kirjutati kord ärijuhtumi jaoks ja mida pole enam avatud. Hea register vastab igal päeval küsimusele „kellele see kohustus kuulub ja kus on tõendid?“.

3. **Määrake iga kohustuse eest nimeline vastutus ühele inimesele.** Hajus vastutus on see, kuidas vastavus läbi kukub: igaüks eeldab, et keegi teine hoiab seda. Andke igale kohustusele nimeline omanik — andmekaitsespetsialist andmekaitsele, kliinilise ohutuse spetsialist DCB0129/0160-le, teaberiski tippomanik DSPT-le — ning tehke kaardi omandiveerg tegelikuks, koos selle täitmiseks vajaliku volituse ja ajaga. Nimetamata vastutus pole vastutus.

4. **Olge proportsionaalne ja riskipõhine, mitte linnukesi tegev.** Regulatsioon väärib sama proportsionaalsust kui tõendid (vt Teema 1.3): koondage rangus sinna, kus risk patsientidele, õiglusele ja usaldusele on suurim, ning hoidke väikese riskiga töö kerge. Linnukeste vastavus — vormi täitmine mõtet mööda lastes — on nii raiskav kui ka ohtlik, sest toodab näilist kindlust. Püüdke täita iga nõude *eesmärki*, mis tavaliselt täidab ka tähe.

5. **Käsitlege kohustuslikke NHS-i vahendeid disaini sisenditena, mitte väljumisväravatena.** DTAC, DSPT ja DCB0129/0160 on odavaimad ja tõhusaimad, kui need on tarnesse sisse ehitatud algusest, mitte lisatud enne kasutuselevõttu. Käivitamisel avastatud DTAC-i puudus võib maksta kuid; tagantjärele kokku pandud kliinilise ohutuse juhtum on õhuke ja ebaveenev. Põimige need vahendid avastusse ja tarnesse, nii et nende täitmine on hea töö kõrvalsaadus.

6. **Jälgige regulatiivseid muutusi horisondil ja võtke reageerimise eest vastutus.** Regulatsioon liigub — UKCA tähtajad nihkuvad, ELi tehisintellekti määrus jõustub etapiviisiliselt, tarkvara kui meditsiiniseadme kord areneb. Määrake keegi jälgima asjakohaseid järelevalveasutusi ja konsultatsioone, pidage vastavuskaardi kõrval lühikest „regulatiivsete muutuste“ jälgimisnimekirja ning muutke signaalid kavandatud tööks enne, kui tähtaegadest saavad hädaolukorrad. Ette teada olnud reeglimuutusest üllatumine on välditav, ise põhjustatud läbikukkumine.

7. **Koguge tõendeid pidevalt ja hoidke need auditivalmis.** Järelevalveasutused, tellijad ja CQC „hästi juhitud“ hindajad paluvad teil *näidata*, mitte väita. Hoidke ohulogid, andmekaitsealased mõjuhinnangud, DSPT esitused ja DTAC-i tõendid ajakohased ja leitavad, selle asemel et neid inspekteerimise surve all uuesti kokku panna. Pidevad tõendid on ka odavamad kui perioodiline rabelemine, mida need asendavad.

8. **Koordineerige regulaatorite lõikes, mitte silodes.** Kuna üks teenus puudutab paljusid asutusi, peavad selle vastavusfunktsioonid omavahel rääkima: kliinilise ohutuse, teabehalduse ja toote omanikel peaks olema teenusest ühine pilt, mitte kolm lahutatud. MHRA-d rahuldav muudatus võib tekitada andmekaitseprobleemi; kasutuskogemuse parandus võib muuta kliinilist riskiprofiili. Käitage vastavust ühe koordineeritud pildina, mis on seotud laiema valitsemisega (Teema 6.4 — Valitsemine ja kindluse andmine).

## Küsimused meeskonnaga arutamiseks

1. **Kas saame oma lipulaeva digiteenuse kohta nimetada iga kehtiva regulaatori ja kohustusliku standardi, nende omaniku ja koha, kus kehtivad tõendid asuvad — ilma et keegi peaks minema seda välja selgitama?**
   See paneb proovile, kas teil on kaart tegelikult olemas või üksnes usute, et vastate nõuetele. See on oluline, sest tervishoius ja hoolekandes kohustused tõesti kattuvad — triaažirakendus võib olla korraga MHRA meditsiiniseade, ICO andmetöötlustoiming, DTAC-i nõudev tellitav tehnoloogia ja osa CQC inspekteeritavast teenusest — ning lünk ükskõik millisel tasandil võib teenuse peatada või patsiente kahjustada. Esile tuleks tuua pinge mugava eelduse „teabehaldus tegeleb sellega“ või „reguleeritud on tarnija, mitte meie“ ning ebamugava nimelise omandi ja elavate tõendite kinnitamise vahel iga kohustuse puhul. Töötage teenus konkreetselt läbi: loetlege asutused, paigutage iga kohustus tasandile (seadusest tulenev, kohustuslik, vabatahtlik) ning püüdke kohapeal esitada kolme kohta kehtivad tõendid. Kui te ei suuda, olete leidnud esimese lünga. Hea ja aus vastus on täidetud vastavusregister nimeliste omanike ja kuupäevastatud tõenditega ning avameelsus selle kohta, millistel kohustustel pole praegu omanikku või tõendeid, mitte enesekindel viipamine „me vastame nõuetele“.

2. **Kus teeme linnukeste vastavust — täidame vormi mõtet mööda lastes — ja kus ülekonstrueerime väikese riskiga tööd?**
   Teema pooldab proportsionaalset ja riskipõhist vastavust ning see küsimus sunnib kontrollima ausalt mõlemat tõrkesuunda. See on oluline, sest näiline kindlus on ohutuskriitilises keskkonnas aktiivselt ohtlik: „täidetuks“ märgitud DSPT või nädal enne kasutuselevõttu kokku pandud kliinilise ohutuse juhtum võib näida nõuetele vastav, jättes tegelikud ohud juhtimata, samal ajal kui raske kindluse andmise protsess, mis kägistab väikese riskiga sisumuudatust, raiskab nappi võimekust ja külvab küünilisust kogu korra suhtes. Arutada tuleks kompromissi, et proportsionaalsus nõuab otsustusvõimet ja julgust seda kaitsta, mida on raskem hallata kui ühtset reeglit, mis käsitleb kõike suure riskina. Võtke kaks või kolm praegust asja — üks tõeliselt suure riskiga, üks väikesega — ja küsige, kas rakendatud rangus vastas riskile patsientidele, õiglusele ja usaldusele või juhtisid seda harjumus ja hirm. Mõelge, kas teie DTAC-i ja DCB0129/0160 töö kujundab tegelikult disaini või pannakse seda tagurpidi kokku, et läbi saada. Hea vastus nimetab konkreetse linnukeste näite ja konkreetse ülekonstrueerimise näite ning kohustub kalibreerima rangust riskile, mitte rakendama kõikjal üht jämedat standardit.

3. **Kuidas teaksime, kui meid mõjutav regulatsioon hakkab muutuma — ja kes vastutab selle signaali muutmise eest kavandatud tööks?**
   See uurib horisondi jälgimist, distsipliini, mis eristab tähtaegadest üllatunud organisatsioone neist, kes nende jaoks planeerivad. See on oluline, sest maastik on praegu ebatavaliselt elav — UKCA ja CE-märgise tähtajad, tarkvara kui meditsiiniseadme kord, etapiviisiline ELi tehisintellekti määrus, arenevad NHS-i vahendid — ning reeglimuutus, mille tulekut teadsite, kuid milleks ei valmistunud, on endale tekitatud haav, mis võib teenuse turult kõrvaldada. Pinge on selles, et horisondi jälgimisel pole kohest tasuvust, nii et see on esimene asi, mis tarnesurve all maha jäetakse, ning selle puudumine on nähtamatu, kuni tähtaeg saabub. Uurige, kes praegu jälgib asjakohaseid järelevalveasutusi ja konsultatsioone, kas on olemas teie vastavuskaardiga seotud jälgimisnimekiri ning kuidas signaalist saab omaniku ja kuupäevaga tööülesanne, mitte mure kellegi postkastis. Mõelge, kas kuuleksite üldse muutusest, mis puudutab ainult teie teenuse Põhja-Iirimaa või ELile suunatud osi. Hea vastus nimetab isiku või rolli, kellele regulatiivne horisondi jälgimine kuulub, osutab konkreetsele jälgimisnimekirjale ja kirjeldab viimast korda, kui eelseisev muutus tehti kavandatud tööks enne tähtaega.

4. **Kas oleme ausalt klassifitseerinud, mis me oleme — meditsiiniseade või mitte, vastutav või volitatud töötleja — või oleme vaikselt valinud tõlgenduse, mis meie koormust vähendab?**
   See toob avalikuks teema kõige tagajärjerikkama otsuse, sest klassifikatsioon juhib kõiki järgnevaid kohustusi ja on lihtsaim koht enesepetuks. See on oluline, sest kõik ajendid tõmbavad ühes suunas: toote nimetamine „heaolurakenduseks“, mitte tarkvaraks meditsiiniseadmena, või „volitatud töötlejaks“, mitte vastutavaks, hoiab ära kulu, tõendid ja kontrolli — kuid kui algoritm tõlgendab andmeid kliinilise tegevuse teavitamiseks või teie otsustate töötlemise eesmärgid, pole aus klassifikatsioon valikuline ja järelevalveasutus rakendab seda teie eelistusest hoolimata. Pinge on selles, et odavam tõlgendus on sageli piisavalt kaitstav, et elada üle sisevestlus, kuid mitte MHRA või ICO päring, ning valesti klassifitseerimine on kiireim tee järelevalvemeetmete ja kokku varisenud NHS-i müügitoruni. Töötage see konkreetselt läbi: sõnastage, mida toode tegelikult teeb, küsige õigusnõu, mitte asutaja vaistu, ning kontrollige, kas teie väidetud klass peaks vastu samu fakte lugevale järelevalveasutusele. Hea ja aus vastus näitab dokumenteeritud klassifikatsiooni, milleni jõuti varakult nõu toel, nimetab selle kinnitaja ning on avameelne iga piiripealse otsuse osas ja selles, kuidas seda toote muutudes üle vaadatakse.

5. **Kui üks muudatus meie teenuses puudutab korraga mitut regulaatorit, kas meie vastavusfunktsioonid näevad üht ühist pilti — või kolme lahutatud?**
   See paneb proovile koordineerimise, tõrke, mille eest teema hoiatab, kui kliinilisel ohutusel, teabehaldusel ja tootel on igaühel osaline vaade. See on oluline, sest üks teenus ulatub tõesti üle mitme asutuse — triaažirakenduse kasutuskogemuse muudatus võib muuta selle kliinilist riskiprofiili, MHRA-d rahuldav parandus võib avada andmekaitseküsimuse ja DTAC-i nõue võib puudutada neid kõiki —, nii et siloline struktuur tähendab, et keegi ei oma kogu vastavuspositsiooni ja muudatused kukuvad meeskondade vahele. Pinge on selles, et erialafunktsioonid on korraldatud erialade kaupa heal põhjusel, ometi kogeb patsient teenust ühe asjana, ning nende vaadete ühitamine maksab koordineerimispingutust, mida ühelgi meeskonnal pole ajendit rahastada. Uurige, kas teenuse kohta on üks ühine vastavuskaart või mitu eraldi, kas muudatus ühes valdkonnas käivitab usaldusväärselt ülevaatuse teistes ning kuidas see on seotud juhatuse tasandi valitsemisega (Teema 6.4). Hea vastus osutab iga teenuse ühele koordineeritud vaatele, kirjeldab hiljutist muudatust, mida hinnati korraga kõigi mõjutatud regulaatorite lõikes, ning on aus selles, kus erialad töötavad endiselt silodes.

6. **Kui meie teenus sõltub kolmanda osapoole tarnijast, kas teame täpselt, millised kohustused on nende ja millised jäävad meile — või eeldame „nad on reguleeritud, seega oleme kaetud“?**
   See toob esile jagatud vastutuse lünga, mida toidavad nii valesti klassifitseerimine kui ka hajus omand, sest reguleeritud komponendi ostmine ei kanna üle teie enda kohustusi. See on oluline, sest tarnijal võib olla meditsiiniseadme vastavusmärgis, samal ajal kui teie kasutuselevõtva organisatsioonina võlgnete endiselt DCB0160 kliinilise ohutuse juhtumi, jääte patsientide andmete vastutavaks töötlejaks ja vastate CQC ees selle eest, kuidas teenust käitatakse — ning õmblus „nende vastavuse“ ja „teie oma“ vahel on täpselt see koht, kus kohustused maha pillatakse. Pinge on nii äriline kui ka regulatiivne: tarnijad eelistavad lepinguid, mis jätavad mulje, et koorem on nende kanda, ning on ahvatlev see mugavus vastu võtta, mitte piiri täpselt kaardistada. Töötage läbi üks tegelik tarnijasuhe: loetlege, mida leping ja nende märgis tegelikult katavad, mis jääb teie seadusest tulenevaks või kohustuslikuks kohustuseks ning kas teie register jäädvustab selle jaotuse teie poole nimeliste omanikega. Hea ja aus vastus eristab kirjalikult tarnija kohustused teie säilivatest, nimetab iga säiliva kohustuse omaniku ning suudab näidata teie valduses olevaid tõendeid, mitte tõendeid, mida eeldate tarnijal olevat.

## Praktikas: näide tervishoiust ja hoolekandest

Integreeritud hooldussüsteem (ICS) kavatseb kasutusele võtta nutitelefonirakenduse, mis võimaldab pikaajaliste haigustega patsientidel sümptomeid kirja panna ja kasutab algoritmi, et märkida kliiniliseks ülevaatuseks need, kelle seisund võib halveneda. Kiusatus on käsitleda seda „lihtsalt rakendusena“ ja see käiku lükata.

Selle asemel alustab digidirektor klassifitseerimisest. Kuna algoritm tõlgendab patsiendiandmeid kliinilise tegevuse teavitamiseks, kinnitab õigusnõu, et tegu on tarkvaraga meditsiiniseadmena, seega kehtib MHRA kord ja tarnijal peab olema Suurbritannia turu jaoks õige vastavusmärgis — UKCA küsimus, mille meeskond märgib jälgimiseks, kuni CE üleminekukord areneb. ICS on patsiendiandmete vastutav töötleja, seega seovad teda ICO andmekaitsekohustused ja avatakse andmekaitsealane mõjuhinnang (mis toidab Teemat 1.7). Kuna rakenduse tellivad NHS-i asutused, kehtib DTAC, ning kuna see võetakse kliiniliselt kasutusele, nõuab DCB0160 kliinilise ohutuse juhtumit, ohulogi ja nimelist kliinilise ohutuse spetsialisti (Teema 1.6).

Meeskond koostab vastavuskaardi: iga kohustus on paigutatud tasandile, igaühel nimeline omanik — andmekaitsespetsialist, kliinilise ohutuse spetsialist, teaberiski tippomanik, tootejuht — ning register jälgib olekut ja tõendeid. DTAC-i ja ohutusjuhtumit ei käsitleta kasutuselevõtu väravatena, vaid need põimitakse tarnesse avastusest alates, nii et ohulogi kasvab koos disainiga. NICE-i tõendusstandardite raamistik kujundab, milliseid tõhususe tõendeid tarnijalt enne laiendamist nõutakse. Horisondi jälgimise märge toob välja, et ELi tehisintellekti määrus on asjakohane algoritmi tuleviku ja võimaliku ELile suunatud ambitsiooni jaoks. Kui CQC hiljem teenuse juhtimist üle vaatab, vastab ICS „hästi juhitud“ küsimustele elava registri ja kehtivate tõenditega, mitte rabelemisega. Rakendus jõuab kasutusse hiljem, kui naiivne plaan nägi, ja seaduslikult.

## Sektorivaated

Sama maastik paneb sõltuvalt asukohast väga erineva koorma.

### Iduettevõte

Väike digitervise ettevõte tunnetab meditsiiniseadmete ja DTAC-i korda kõige teravamalt, sest nende läbimine maksab raha ja aega, mida tal ei pruugi olla, ning kiusatus on alaklassifitseerida — rõhutada, et toode on „lihtsalt heaolurakendus“, mitte meditsiiniseade — koormast kõrvale hiilimiseks. See on ohtlikem võimalik käik: valesti klassifitseerimine on kiireim tee järelevalvemeetmeni ja kokku varisenud NHS-i müügitoruni. Distsiplineeritud tee on klassifitseerida ausalt ja varakult, koostada kerge, kuid tegelik vastavuskaart ning käsitleda DTAC-i ja puhast andmekaitsehoiakut müügivarana, mis avab NHS-i turu, mitte takistusena. Regulatiivse horisondi jälgimise nimeline omanik võib olla teist mütsi kandev asutaja, kuid jälgimisnimekiri peab ikkagi olemas olema.

### Väikeettevõte

Väljakujunenud väikesel teenuseosutajal — perearstipraksisel, kogukonnaapteegil, hooldekodul, ühe asukohaga kliinikul või iduettevõtte etapi ületanud väikesel tervisetehnoloogia tarnijal — on samad seadusest tulenevad ja kohustuslikud kohustused kui suurel haiglaühendusel, kuid ilma andmekaitsespetsialisti, kliinilise ohutuse spetsialisti või vastavusmeeskonnata nende täitmiseks. DSPT tuleb endiselt igal aastal täita, patsiendiandmetele kehtib endiselt eriliigi latt ja iga kasutusele võetud kliiniline tarkvara tõmbab endiselt kaasa DCB0160, ometi langevad need tavaliselt praksisejuhile või omanikule, kes juba juhib tegevust. Realistlik käik on teha vastavuskaart teadlikult väike, kuid tegelik, toetuda jagatud või tellitud asjatundlikkusele — föderatsioonile, CSU-le või tarnija kliinilise ohutuse dokumentatsioonile —, mitte teeselda, et kõik erialad on majas olemas, ning olla pedantne kohustustega, mida delegeerida ei saa, näiteks jääda oma patsientide andmete vastutavaks töötlejaks. Tarnija kindluse käsitlemine oma säilivaid kohustusi katvana on siin iseloomulik lõks: ostke abi sisse, kuid hoidke nimelist omandit sellel, mis on seaduslikult teie oma.

### Suurorganisatsioon

NHS-i haiglaühendusel või suurel ICS-il on korraga palju teenuseid, nii et tema väljakutse on portfelli mastaabis koordineerimine: kümned süsteemid, millest igaüks puudutab mitut regulaatorit, ning kohustused, mis ei tohi meeskondade vahele kukkuda. Ebaõnnestumisviis on organisatsioonilised silod — kliinilisel ohutusel, teabehaldusel ja hankel on igaühel osaline vaade, nii et keegi ei näe antud teenuse kogu vastavuspositsiooni. Parandus on ühine vastavuskaart teenuse kohta, juhatuse tasandi valitsemisega (Teema 6.4) seotud ühele inimesele nimeline vastutus ning pidevad auditivalmis tõendid, nii et CQC „hästi juhitud“ ülevaatusele või ICO päringule vastatakse elavalt positsioonilt. Suurel tervisetehnoloogia või ravimiettevõttel on küps regulatiivsete asjade masinavärk, kuid ta peab hoiduma käsitlemast seda toodete tegelikust loomisest lahutatud vastavustehasena.

### Avalik sektor

Riiklik asutus — NHS England, Department of Health and Social Care, MHRA, NICE — sageli *ise ongi* järelevalveasutus või kohustusliku vahendi autor, nii et tema töökorraldus seab lati, mille kogu süsteem peab ületama, ning tema otsused pälvivad parlamendi ja avalikkuse tähelepanu. Siin on vastavustöö rahvastiku mastaabis aruandekohustus: DTAC või ESF kujundab tervet turgu, nii et proportsionaalsus ja selgus standardis endas on kohustused, mitte peensused, sest halvasti kalibreeritud riiklik nõue peatab kõikjal kasuliku innovatsiooni või laseb kõikjal riski läbi. Riiklikud asutused kannavad ka süsteemi horisondi jälgimise vastutust, aimates, kuidas ELi tehisintellekti määrus, MDR ja vastavusmärgise korrad peaksid Ühendkuningriigi poliitikat kujundama. Läbipaistvus selle kohta, mida standard nõuab ja miks, on osa avalikkuse usalduse hoidmisest mastaabis.

## Levinud ebaõnnestumise mustrid

- **Valesti klassifitseerimine.** Rõhutatakse, et toode pole meditsiiniseade või et ollakse volitatud, mitte vastutav töötleja, et koormast kõrvale hiilida. Vastumürk: klassifitseerige ausalt ja varakult õigusnõu toel; klassifikatsioon juhib kõike muud.
- **Linnukeste vastavus.** DSPT või ohutusjuhtum täidetakse läbipääsuks, aluseks olev risk aga jääb juhtimata. Vastumürk: täitke eesmärki, mitte üksnes vormi; kontrollige, kas artefakt tegelikult disaini kujundas.
- **Vastavus kui kasutuselevõtu värav.** DTAC-i või kliinilise ohutuse lüngad avastatakse käivitamisel. Vastumürk: põimige kohustuslikud vahendid tarnesse avastusest alates.
- **Hajus omand.** Iga kohustust eeldatakse olevat kellegi teise oma. Vastumürk: igale kohustusele üks nimeline vastutaja elavas registris.
- **Silodesse jaotunud regulaatorid.** Kliinilisel ohutusel, teabehaldusel ja tootel on ühe teenuse kohta lahutatud vaated. Vastumürk: üks ühine vastavuskaart, koordineeritud valitsemine.
- **Horisondi jälgimise puudumine.** Üllatutakse reeglimuutusest, mida oleks saanud ette näha. Vastumürk: omanikuga jälgimisnimekiri, mis on seotud vastavuskaardiga.
- **Aegunud tõendid.** Ohulogisid ja hindamisi pannakse inspekteerimise surve all uuesti kokku. Vastumürk: pidevad ja auditivalmis tõendid.

## Küpsusmudel

| Mõõde | Algatamine | Arendamine | Standardimine | Juhtimine | Orkestreerimine |
|---|---|---|---|---|---|
| Klassifitseerimine | Eeldatud või välditud | Tehtud hilja, mitteametlikult | Formaalne, varane, õiguslikult kontrollitud | Klass kirja pandud, selle alus kinnitatud ja kindlas rütmis üle vaadatud | Toote muutudes uuesti vaadatud |
| Vastavuskaart ja register | Puudub | Juhuslik nimekiri ärijuhtumi jaoks | Elav register, omanikud, tõendid, ülevaatuskuupäevad | Registri olekut jälgitakse KPI-de järgi, lüngad raporteeritakse valitsemisele | Lõimitud tarne ja juhatuse valitsemisega |
| Vastutus | Hajus / ebaselge | Mõned nimetatud rollid | Igal kohustusel üks nimeline omanik | Omanike tulemuslikkust mõõdetakse, kohustuste täitmine tagatud | Omanikel ressursid ja volitused, neid auditeeritakse |
| Proportsionaalsus | Linnukesed või puudub | Ühetaoline rangus | Riskipõhine, kahjule kalibreeritud | Ranguse ja riski kalibreeritust mõõdetakse ja vaadatakse tulemuste valguses üle | Sõnaselge, kaitstav, pidevalt häälestatud |
| Horisondi jälgimine | Reageerib tähtaegadele | Juhuslik teadlikkus | Omanikuga jälgimisnimekiri | Nimekirja vaadatakse rütmis üle, reageerimisaegu jälgitakse tähtaegade suhtes | Signaalidest saab rutiinselt kavandatud töö |

## Kontrollnimekiri

- [ ] Teenuse õiguslik klassifikatsioon (meditsiiniseade ja klass; vastutav/volitatud töötleja) on kinnitatud ja dokumenteeritud.
- [ ] Elav vastavuskaart loetleb iga kohustuse seadusest tuleneval, kohustuslikul ja vabatahtlikul tasandil.
- [ ] Igal kohustusel on üks nimeline omanik, kellel on selle täitmiseks volitus ja aeg.
- [ ] Kohustuslikud NHS-i vahendid (DTAC, DSPT, DCB0129/0160) on tarnesse sisse ehitatud, mitte kasutuselevõtul külge poogitud.
- [ ] Rangus on kalibreeritud patsiendi-, õigluse- ja usaldusriskile — mitte ühetaoline linnukeste tegemine.
- [ ] Tõendid (ohulogid, DPIA-d, DSPT, DTAC) on kehtivad, leitavad ja auditivalmis.
- [ ] Nimeline omanik jälgib regulatiivset horisonti hallatud jälgimisnimekirja järgi.
- [ ] Asjaomase turu vastavusmärgise nõuded (UKCA/CE) on kinnitatud, mitte eeldatud.
- [ ] Vastavusfunktsioonid jagavad iga teenuse kohta üht koordineeritud vaadet, mis on seotud valitsemisega (Teema 6.4).
- [ ] Registrit vaadatakse ajakava järgi üle, mitte ei kirjutata kord ega unustata.

## Peamised allikad

- Care Quality Commission — *How CQC regulates* ja ühtne hindamisraamistik (cqc.org.uk).
- MHRA — juhised *Medical devices: software applications (apps)* ja *Software and AI as a Medical Device* (gov.uk).
- NICE — *Evidence Standards Framework for digital health technologies (ESF)* (nice.org.uk).
- Information Commissioner's Office — *Guide to Data Protection* ja *Guide to the UK GDPR* (ico.org.uk).
- NHS England — *Data Security and Protection Toolkit (DSPT)* (dsptoolkit.nhs.uk).
- NHS England — *Digital Technology Assessment Criteria (DTAC)*.
- NHS Digital / NHS England — kliinilise riskijuhtimise standardid *DCB0129* ja *DCB0160*.
- GMC — *Good medical practice*; NMC — *The Code* (kutsestandardid).
- GOV.UK — *UKCA marking* ja *CE marking* juhised Suurbritannia turu jaoks.

## Viited

1. Regulatory compliance — Wikipedia — https://en.wikipedia.org/wiki/Regulatory_compliance
2. Care Quality Commission — Wikipedia — https://en.wikipedia.org/wiki/Care_Quality_Commission
3. Medicines and Healthcare products Regulatory Agency — Wikipedia — https://en.wikipedia.org/wiki/Medicines_and_Healthcare_products_Regulatory_Agency
4. Medical device — Wikipedia — https://en.wikipedia.org/wiki/Medical_device
5. UKCA marking — Wikipedia — https://en.wikipedia.org/wiki/UKCA_marking
6. CE marking — Wikipedia — https://en.wikipedia.org/wiki/CE_marking
7. National Institute for Health and Care Excellence — Wikipedia — https://en.wikipedia.org/wiki/National_Institute_for_Health_and_Care_Excellence
8. Information Commissioner's Office — Wikipedia — https://en.wikipedia.org/wiki/Information_Commissioner%27s_Office
9. General Data Protection Regulation — Wikipedia — https://en.wikipedia.org/wiki/General_Data_Protection_Regulation
10. Data Protection Act 2018 — Wikipedia — https://en.wikipedia.org/wiki/Data_Protection_Act_2018
11. General Medical Council — Wikipedia — https://en.wikipedia.org/wiki/General_Medical_Council
12. Nursing and Midwifery Council — Wikipedia — https://en.wikipedia.org/wiki/Nursing_and_Midwifery_Council
13. Artificial Intelligence Act — Wikipedia — https://en.wikipedia.org/wiki/Artificial_Intelligence_Act
14. Regulation (EU) 2017/745 (EU Medical Device Regulation) — Wikipedia — https://en.wikipedia.org/wiki/Regulation_(EU)_2017/745
15. *How CQC regulates* — Care Quality Commission — https://www.cqc.org.uk/about-us/how-we-do-our-job/how-we-regulate
16. *Software and AI as a Medical Device* — MHRA, GOV.UK — https://www.gov.uk/government/publications/software-and-artificial-intelligence-ai-as-a-medical-device
17. *Evidence Standards Framework for digital health technologies (ESF)* — NICE — https://www.nice.org.uk/about/what-we-do/digital-health
18. *Guide to the UK GDPR* — Information Commissioner's Office — https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/
19. *Data Security and Protection Toolkit* — NHS England — https://www.dsptoolkit.nhs.uk/
20. *Digital Technology Assessment Criteria (DTAC)* — NHS England — https://www.nhs.uk/digital-technology-assessment-criteria-dtac/
21. *Clinical risk management standards DCB0129 and DCB0160* — NHS England — https://digital.nhs.uk/services/clinical-safety
22. *UKCA marking* guidance — GOV.UK — https://www.gov.uk/guidance/using-the-ukca-marking
