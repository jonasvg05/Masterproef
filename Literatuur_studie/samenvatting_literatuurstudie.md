# Samenvatting literatuurstudie

> Werkdocument om de scriptie uit te schrijven. Bevat de belangrijkste begrippen, resultaten (met cijfers), argumenten en methodologische lessen uit de verwerkte bronnen, geordend per topic en per hoofdstuk van de scriptie. Elke bewering heeft een BibTeX-key, zodat je ze rechtstreeks kunt citeren met `\citet{key}` of `\citep{key}`.
>
> **Conventies**
> - `[key]` = de bron zelf beweert of meet dit.
> - `[via key: Auteur (jaar)]` = **secundaire vermelding**: de bron citeert een ander werk. Niet zo citeren in de scriptie zonder het originele werk zelf te lezen (dan is het een snowballing-kandidaat).
> - Engelse vakterm cursief, met de Nederlandse vertaling die in de scriptie gebruikt wordt.
>
> Laatst bijgewerkt: 29 november 2026. **Zoek- en leesfase afgerond**: er komen geen nieuwe bronnen meer bij; dit document is nu de basis om het hoofdstuk te schrijven (begin bij de stand per topic en de kerngaps in §5). Verwerkte bronnen: 58, waarvan 20 volledig, 25 skim en 13 abstract (`peringa2025uniform`, `houtmeyers2021managing`, `oonk2026databallpy`, `bergkamp2019methodological`, `bareli2024feudal`, `barraclough2022methodological`, `bennett2026talent`, `billen2022careers`, `denhartigh2016dynamic`, `johnston2025take`, `kite2025player`, `lundberg2026evidence`, `pintelon2026aigestuurde`, `davis2024methodology`, `herold2019machine`, `pappalardo2019playerank`, `gregory2022influence`, `fernandez2021framework`, `groom2026machine`, `ju2023tier`, `delaney2018importance`, `llana2022worth`, `martens2021space`, `anzer2021goal`, `andrienko2017visual`, `dick2022receive`, `gilson2026current`, `bekkers2025pressing`, `robberechts2021bayesian`, `bauer2021data`, `wang2024tacticai`, `morin2021individual`, `llana2020right`, `olthof2026perspectives`, `ju2023contextualised`, `spearman2017physics`, `goes2021unlocking`, `decroos2019actions`, `alonsocallejo2022effect`, `mann2025framework`, `shaw2019dynamic`, `olivalozano2020acceleration`, `narizuka2018clustering`, `sonderegger2016challenge`, `giles2020machine`, `delaney2018modelling`, `wu2023new`, `phatak2022context`, `franks2016meta`, `carling2013interpreting`, `denhartigh2018selection`, `baptista2019comparison`, `bradley2011effect`, `lagopenas2012role`, `carling2016match`, `wu2023calculation`, `mortensen2020estimating`, `bradley2018current`).

---

## 1. Begrippenlijst

| Begrip (NL / *EN*) | Definitie | Bron | Topic |
|---|---|---|---|
| Beschrijvende analyse / *descriptive analytics* | Stap 1 van het data-analyseframework: *wat is er gebeurd?* Data centraliseren en samenvatten, bv. in dashboards; werkelijk vs. gepland proces vergelijken. | `houtmeyers2021managing` | X |
| Diagnostische analyse / *diagnostic analytics* | Stap 2: *waarom is het gebeurd?* Relaties tussen variabelen onderzoeken (bv. correlaties, hiërarchische en mixture-modellen, ML). | `houtmeyers2021managing` | X |
| Voorspellende analyse / *predictive analytics* | Stap 3: *wat zal er gebeuren?* Alle methoden die nieuwe of toekomstige data accuraat voorspellen (bv. regressie, beslissingsbomen). | `houtmeyers2021managing` | X |
| Voorschrijvende analyse / *prescriptive analytics* | Stap 4: *hoe laten we het gebeuren?* Stelt acties voor en toont de gevolgen van elke beslissingsoptie; verwant met *decision support systems*. Kan steunen op probabilistische voorspellingen of op expertsystemen (optimalisatie, constraint programming). | `houtmeyers2021managing` | X |
| *Data-informed* vs. *data-driven* | Stappen 1-3 *informeren* beslissingen, stap 4 *stuurt* ze. Topsport zit vandaag in data-informed besluitvorming. | `houtmeyers2021managing` | X |
| Eventdata | Data over specifieke gebeurtenissen (passes, schoten) met locatie, uitkomst en betrokken speler. Goedkoop en wijd beschikbaar, veel gebruikt in scouting. | `oonk2026databallpy` | B |
| Trackingdata | Spatiotemporele posities van alle spelers en de bal aan 10-25 Hz, meestal via computer vision op videobeelden; bevat ruis afhankelijk van aantal en kwaliteit van de camera's. | `oonk2026databallpy` | B |
| Synchronisatie event ↔ tracking | Events uit de eventdata koppelen aan het juiste frame van de trackingdata. De tijdstempels van beide bronnen komen slecht overeen, dus een algoritme is nodig. Manueel verzamelde eventtijdstempels wijken af door menselijke fouten (tot 20 s) en doordat beide systemen een eigen klok hebben. | `oonk2026databallpy`, `anzer2021goal` | B |
| Contextuele analyse | Analyse van specifieke momenten of fasen in een wedstrijd door eventdata te verrijken met de spatiotemporele context uit trackingdata, i.p.v. enkel geaggregeerde metrieken. | `oonk2026databallpy` | B / E |
| Pitch control | Model dat per locatie op het veld de kans schat dat een team de bal daar controleert. DataBallPy implementeert de versie van Fernandez & Bornn (2018, Gaussische invloedszones). `pintelon2026aigestuurde` gebruikt de versie van Spearman: een gewogen kansfunctie over de geschatte tijd die elke speler nodig heeft om de locatie te bereiken (zie *time-to-intercept*). `fernandez2021framework` gebruikt hun eigen Gaussische versie: per speler een normaal verdeelde invloed (gemiddelde en covariantie aangepast aan snelheid en balpositie, positie 1 s vooruit), pitch control = logistische functie van het verschil in opgetelde invloed tussen beide ploegen. `martens2021space` vervangt die Gaussische invloed (straal 4-10 m afhankelijk van de afstand tot de bal, één vmax voor iedereen) door een datagedreven bewegingsmodel per speler en neemt pitch control = tanh(som invloed aanvallers − som invloed verdedigers). | `oonk2026databallpy`, `pintelon2026aigestuurde`, `fernandez2021framework`, `martens2021space` | D |
| *Time-to-intercept* (TTI) | Geschatte tijd die een speler nodig heeft om een locatie te bereiken: reactietijd plus de afstand (vanaf de positie na de reactietijd, rekening houdend met de huidige snelheid) gedeeld door een maximumsnelheid. In de gebruikte implementatie is die voor alle spelers gelijk: reactietijd 0,7 s, vmax = 5,0 m/s. In het oorspronkelijke model: de kortste tijd waarin een speler een punt van het baltraject bereikt volgens een bewegingsvergelijking met beperkingen op snelheid (vmax) en versnelling (amax), vertrekkend vanuit zijn huidige snelheid (eerst afremmen als hij de andere kant op loopt); geen aparte reactietijd, maar een logistische onzekerheid σ rond T − t_int. | `pintelon2026aigestuurde`, `spearman2017physics` | D |
| *Time-to-control* / controlesnelheid λ | Kans dat een speler die bij de bal is hem ook controleert, groeit exponentieel met de tijd dat hij in de buurt is: P(t) = 1 − e^(−λt). Met λ = 4,30 s⁻¹ is dat ~95% binnen 1 s. | `spearman2017physics` | D |
| Receiving/interception efficiency | Aantal werkelijk ontvangen (of onderschepte) passes gedeeld door het aantal dat het passmodel verwacht (som van de kansen, Poisson-binomiaal); > 1 = meer dan verwacht. Hangt ook af van de rol en de strategie van de ploeg. | `spearman2017physics` | D / E |
| Gepersonaliseerde pitch control | Voorstel om in de TTI de maximumsnelheid, maximale versnelling en de daling van de topsnelheid door vermoeidheid **per speler** uit trackingdata te gebruiken, zodat een snelle aanvaller tegen een trage verdediger correct gemodelleerd wordt. Enkel voorgesteld, niet uitgevoerd. Een uitgewerkt model met parameters voor spelerspecifieke maximale snelheid en versnelling: `wu2023new` (enkel abstract gelezen). | `pintelon2026aigestuurde`, `wu2023new` | D |
| Datagedreven bewegingsmodel / *probabilistic movement model* | Per speler uit historische trajecten geschat waar hij na een tijd Δ (0,2-5 s) kan geraken, gegeven zijn huidige snelheid (per klasse: stilstaan, wandelen, joggen, lopen, sprinten) en richting; de eindpunten worden samengevat met een kernel density. Legt individuele verschillen in wendbaarheid, versnelling en topsnelheid vast zonder fysische formules [via martens2021space: Brefeld et al. (2019)]. | `martens2021space` | D / A |
| Dominante regio vs. zone of control | Dominante regio: deel van het veld dat een speler als eerste bereikt (binair). Pitch control van Fernández & Bornn: continue mate van controle. Zone of control: bereikbare zone uit een (datagedreven) bewegingsmodel. | `martens2021space` | D |
| Beschikbaarheid / *Availability* | Kans dat een ploegmaat een pass kan ontvangen zonder dat een tegenstander hem onderschept, gemaximaliseerd over alle mogelijke passen (richting, hoek, snelheid) en gemiddeld over uitvoeringsfouten van de passer. Een eigenschap van de ontvanger op een moment, niet van één gespeelde pass. | `dick2022receive` | D / E |
| Bereikbaarheid / *reachability* | Kans dat een speler een plek binnen een tijd t kan bereiken; afgeleid uit een bewegingsmodel (verdeling van toekomstige posities) via een cumulatieve verdeling met een afkapwaarde. Basis voor de kans op onderschepping per verdediger. | `dick2022receive` | D |
| Graph recurrent mixture density network (GRMDN) | Bewegingsmodel dat met een graph-netwerk (attention tussen alle 22 spelers en de bal) en GRU's de interacties en het tijdsverloop vat, en de toekomstige positie van een speler voorspelt als mengsel van Gaussianen. Beschrijft de gemiddelde speler in die situatie, niet een individuele speler. | `dick2022receive` | D |
| Geometric deep learning / D2-equivariantie | Een netwerk zo bouwen dat het dezelfde uitvoer geeft voor gespiegelde versies van het veld (horizontaal, verticaal of beide); de symmetrie hoeft dan niet uit data geleerd te worden, wat helpt bij weinig data. | `wang2024tacticai` | D |
| Gegenereerde tactische aanpassing | Een conditioneel generatief model (auto-encoder) stelt nieuwe posities en snelheden voor de spelers van één ploeg voor, gegeven een gewenste uitkomst (bv. lagere schotkans), terwijl de andere ploeg vastligt. | `wang2024tacticai` | D |
| Pitch value / space quality | Pitch value: hoe waardevol een plek is = defensieve invloed die verdedigers daar gewoonlijk uitoefenen (geleerd uit data) × nabijheid tot doel. Space quality = pitch control × pitch value: gecontroleerde ruimte die er ook toe doet. | `martens2021space` | D / E |
| Space generation (SGrec / SGpas) | Waardevolle ruimte die een speler meer controleert dan elke andere speler: som over het raster van max(SQ speler − SQ ander, 0), berekend op het moment van een pass; toegekend aan de ontvanger (SGrec, zelf ruimte maken om de bal te krijgen) of de passer (SGpas, de ruimte vinden). | `martens2021space` | D / E |
| Bezitsdetectie uit tracking | Bepalen welke speler de bal heeft uit ruwe trackingdata: dichtste speler binnen 1,5 m van de bal, aaneengesloten frames groeperen, en enkel als balbezit tellen als de bal binnen die periode > 10° van richting of > 5 m/s van snelheid verandert (methode van Vidal-Codina et al.). Nodig wanneer enkel tracking beschikbaar is (bv. tijdens de rust). | `pintelon2026aigestuurde` | B |
| Externe vs. interne belasting / *external vs. internal load* | Extern: hoeveelheid en soort activiteit (afstand, sprints, acceleraties; gemeten met GNSS, accelerometers, LPS). Intern: de fysiologische reactie van het lichaam daarop. | `davis2024methodology` | A |
| Afgeleide vs. modelgebaseerde indicator | Afgeleid: rechtstreeks uit de data geteld of gemiddeld (bv. aantal progressieve passes), zonder context. Modelgebaseerd: geschat met een getraind model dat context meeneemt (bv. xG, VAEP). | `davis2024methodology` | C / E |
| Temporele afhankelijkheid en *subject consistency* | Opeenvolgende metingen (frames, acties, wedstrijden) zijn sterk gecorreleerd, en dezelfde speler gedraagt zich gelijkaardig over metingen heen. Willekeurig splitsen in train/test meet dan een proxy (vorige waarde, zelfde speler) i.p.v. het doel. | `davis2024methodology` | B |
| Walk-forward / subject-level / leave-one-competition-out cross-validatie | Groepsgewijze splits: steeds een tijdsplit die opschuift (walk-forward); alle data van één speler in dezelfde fold (subject-level); één competitie als testset (leave-one-competition-out), afhankelijk van waarnaar je wilt veralgemenen. | `davis2024methodology` | B |
| Normalisatie van een indicator | Per actie (gemiddelde per actie; steekproefgrootte vermelden), per 90 min (maar wedstrijdduur varieert), per balspeeltijd (*ball-in-play time*; SkillCorner normaliseert sommige fysieke metrieken per 60 min balspeeltijd) of per balbezit (bezit moet vaak heuristisch afgeleid worden). | `davis2024methodology` | B |
| Betrouwbaarheid van een indicator / *reliability* | Een indicator die een vaardigheid meet, moet binnen een seizoen en tussen twee opeenvolgende seizoenen gelijkaardige waarden geven. Gemeten door de data in twee te splitsen (of opeenvolgende seizoenen te nemen) en de indicatorwaarden te correleren. | `davis2024methodology` | B / C |
| *Face validity* | Een indicator die flagrant ingaat tegen wat algemeen aanvaard is (bv. de beste aanvallers scoren slecht), heeft waarschijnlijk een probleem. Werkt beter voor offensieve dan voor defensieve prestaties. | `davis2024methodology` | E |
| *Credit assignment* | Het is vaak onduidelijk waarom een actie slaagt of faalt of waarom ze voorkomt (bv. veel tackles omdat een ploegmaat slecht staat, of omdat de tegenstander een zwakke verdediger viseert). | `davis2024methodology` | D / E |
| Verificatie van een model | Een getraind model bevragen over situaties die niet in de data zitten (robuustheid, counterfactual explanations, gedrag in situaties met sterke domeinintuïtie), eventueel met formele garanties; vindt labelfouten en onrealistisch modelgedrag die testmetrieken missen. | `davis2024methodology` | E |
| Pressure / druk | Maat voor de defensieve druk van een verdediger (*presser*) op een doel (de bal of een tegenstander). Volgens `andrienko2017visual`: de drukzone is een ovaal rond het doel, gericht naar de dreigingsrichting (naar het aangevallen doel of naar een ploegmaat die een pass kan geven of krijgen); maximale afstand 9 m als de verdediger vóór het doel staat en 3 m erachter (met experts bepaald); druk = (1 − d/L)^q × 100% met d de afstand en L de grens in die richting (q = 1,75). Druk hangt dus af van afstand én hoek, niet van snelheid. Pressing = veel gelijktijdige drukrelaties. Geïmplementeerd in DataBallPy (ook volgens Herold et al., 2022) en gebruikt in het xG-model van `anzer2021goal`. | `oonk2026databallpy`, `andrienko2017visual`, `anzer2021goal` | D |
| Pressing intensity | Druk van verdediger i op aanvaller (of bal) j per frame = kans dat i j binnen T = 1,5 s bereikt, berekend uit de time-to-intercept (reactietijd + afstand tussen geprojecteerde posities / vmax + straf voor bewegen in de verkeerde richting) via een logistische functie (σ = 0,45). Totale druk op j = 1 − Π(1 − p_ij). Geeft een matrix verdediger × aanvaller; in tegenstelling tot de drukmaat van Andrienko et al. telt snelheid mee. Een 'active pressing'-drempel (bv. 2 m/s) zet druk op 0 als de verdediger te traag beweegt. | `bekkers2025pressing` | D |
| Defensieve transitie / counterpressing | Defensieve transitie: de periode na balverlies tot de ploeg in haar ideale defensieve organisatie staat. Counterpressing: in die fase zet minstens één speler (ruimtelijk en/of in tijd) druk op de balbezitter of nabije tegenstanders; geslaagd als de bal binnen 5 s heroverd is. Alternatief: terugvallen (*fallback*). | `bauer2021data` | D |
| Stretch index (globaal / lokaal) | Gemiddelde afstand van spelers tot het zwaartepunt van (een deel van) de ploeg: maat voor compactheid; lokaal = enkel de spelers het dichtst bij de bal (bv. 5). | `bauer2021data` | D |
| Individuele balbezittijd | Tijd dat één speler de bal onder controle heeft (volgens Link & Hoernig, 2017); korte balbezittijden wijzen op ongecontroleerde situaties waarin geen bewuste defensieve keuze mogelijk is. | `bauer2021data` | B / D |
| Expected Goals (xG) / Expected Threat (xT) | xG: kans dat een schot een doelpunt wordt; xT: waarde van balposities op basis van de kans op een doelpunt. Beide beschikbaar in DataBallPy. | `oonk2026databallpy` | E |
| Schotlijn / *line of shot* | Driehoek tussen de schotlocatie en beide palen; het aantal verdedigers en of de doelman erin staat zijn sterke xG-features die enkel uit tracking komen. | `anzer2021goal` | E |
| Druk t.o.v. verwacht / *pressure difference* | Druk op een speler (totaal over alle verdedigers of maximaal per verdediger, volgens Andrienko et al.) min de gemiddelde druk op die plek; zegt of een speler meer of minder onder druk staat dan normaal in die zone. | `anzer2021goal` | D / E |
| Ranked probability score (RPS) | Maat voor de nauwkeurigheid van voorspelde kansen (i.p.v. enkel een classificatie); geschikt voor onevenwichtige data. Voor winst/gelijk/verlies: som van de gekwadrateerde verschillen tussen cumulatieve voorspelde en werkelijke kansen, gedeeld door 2; **lager = beter**, en een gelijkspel voorspellen bij een uitwinst wordt minder bestraft dan een thuiswinst `robberechts2021bayesian`. In `anzer2021goal` is de interpretatie onduidelijk (zie §2, topic E). | `anzer2021goal`, `robberechts2021bayesian` | E |
| Brier loss | Gemiddelde kwadratische fout van voorspelde kansen (lager = beter); gebruikt om xG-modellen te evalueren. Te verkiezen boven log loss als kansen later opgeteld of afgetrokken worden; combineren met een reliability diagram of ECE om kalibratie te controleren. | `oonk2026databallpy`, `pintelon2026aigestuurde`, `davis2024methodology` | E |
| *Expected calibration error* (ECE) | Kalibratiemaat: verdeel de voorspellingen in K bins (hier 10 kwantielbins), neem per bin het verschil tussen gemiddelde voorspelling en gemiddelde uitkomst en weeg naar het aantal voorbeelden per bin. Lager = beter gekalibreerd; samen met een reliability plot. | `fernandez2021framework` | E |
| Temperature scaling | Kalibratie achteraf voor neurale netwerken: de logits voor de softmax delen door een constante T (geschat op de validatieset). Verandert de verdeling van de kansen, niet de rangorde. | `fernandez2021framework` | E |
| Expected Passes (xPass) | Kans dat een pass aankomt, gegeven passer-, ontvanger- en passlijncontext en fysische features (*speed window* en *angle window*: de marge in balsnelheid en -hoek waarbinnen de ontvanger de bal als eerste bereikt). | `pintelon2026aigestuurde` | E |
| Isotone kalibratie | Nabewerking die de voorspelde kansen van een classifier (hier XGBoost) laat overeenkomen met de werkelijke frequenties. Nodig wanneer de kans zelf gebruikt wordt (in een formule) en niet enkel om te rangschikken. | `pintelon2026aigestuurde` | E |
| Expected Value (EV) van een passoptie | Verwachte offensieve waarde van een pass naar een ploegmaat: xPass × xG op de verwachte positie van de ontvanger, plus een term voor terreinwinst, vrijheid van de ontvanger en pitch control op die plek. Rangschikt alle passopties in één frame. | `pintelon2026aigestuurde` | E |
| Delta-evaluatie (ΔEV) | Verschil tussen de EV van de beste (aanbevolen) optie en de EV van de werkelijk gespeelde pass, berekend met dezelfde pijplijn. Positief = gemiste kans. Verschilt van passnauwkeurigheid: een geslaagde pass kan suboptimaal zijn. | `pintelon2026aigestuurde` | E |
| Decision Quality Score (DQS) | EV van de gespeelde pass gedeeld door de EV van de aanbeveling (in %), geaggregeerd over een campagne; bedoeld om spelers positie-onafhankelijk te vergelijken, maar instabiel in zones met lage EV. | `pintelon2026aigestuurde` | E |
| *Wordalisation* | Modeloutput omzetten naar tekst voor coaches in vier stappen (Caut et al.): modeloutput → populatierelatieve labels (bv. klein/matig/groot via p25/p75) → gestructureerde prompt → tekst door een LLM. | `pintelon2026aigestuurde` | X |
| Supervised vs. unsupervised leren | Supervised: een model leren op gelabelde voorbeelden om een gekende respons (binair, meerdere klassen of continu) te voorspellen, y = f(x). Unsupervised: structuur of patronen zoeken in data zonder labels, bv. clustering. Binnen supervised onderscheiden de auteurs classificatie (categorische y) en voorspelling (continue y). | `herold2019machine` | C / E |
| Dominante regio / *dominant region* | Het deel van het veld dat een speler eerder kan bereiken dan alle anderen, berekend met een bewegingsmodel; basis voor zones of control [via herold2019machine: Taki & Hasegawa (2000)]. | `herold2019machine` | D |
| *Off-ball scoring opportunity* (OBSO) | Kans dat een speler die de bal niet heeft, zal scoren; berekend uit trackingdata als combinatie van waar de bal naartoe kan, wie hem controleert en de scoringskans op die plek [via herold2019machine: Spearman (2018)]. | `herold2019machine` | E |
| *Ghosting* | Met deep imitation learning het gemiddelde verdedigende bewegingspatroon ("league average") leren uit tracking en dat als spookspeler naast de werkelijke posities tonen, om verdedigend positiespel te beoordelen [via herold2019machine: Le et al. (2017)]. | `herold2019machine` | D |
| Toewijzing van markeringen / *marking assignment* | Per frame bepalen welke verdediger welke aanvaller dekt (mandekking, *man-marking*) of een vaste ruimte bewaakt (zonedekking, *zonal marking*); de meeste ploegen combineren beide (hybride). Voorwaarde om matchups en duels te analyseren. | `groom2026machine` | D |
| Hidden Markov Model (HMM) / *covariate-dependent HMM* (CDHMM) | Model met verborgen (latente) toestanden die in de tijd overgaan en via een emissieverdeling een waarneming opleveren. Hier: toestand = mandekking op aanvaller k of zonedekking, waarneming = positie van de verdediger. In een CDHMM hangen de overgangskansen af van covariaten per frame (afstand, relatieve snelheid, lengte, gewicht). Geschat met EM (forward-backward), meest waarschijnlijke reeks met Viterbi; geen labels nodig. | `groom2026machine` | D |
| Strakheid van de mandekking / *marking tightness* (γo) | Parameter van de mandekkingsemissie: de verwachte positie van de verdediger ligt op de lijn aanvaller-doelcentrum, op fractie γo van de aanvaller (γo + γg = 1); geschat per vak van 3 × 3 m. Hoger = strakker op de man. | `groom2026machine` | D |
| Hongaars algoritme / *Kuhn-Munkres* | Lost een toewijzingsprobleem optimaal op (elke verdediger precies één zone, minimale totale afstand). In de bron gebruikt voor de begintoewijzing aan zones en om zones tussen modellen te matchen. Ook gebruikt om spelers van twee formaties aan elkaar en aan de rollen van een formatiesjabloon te koppelen. | `groom2026machine`, `shaw2019dynamic` | D |
| Verwachte toestandsbezetting / *expected state occupancy* (ESO) | Posterieure kans dat een verdediger op een moment in een toestand (bv. mandekking op k) zit, gegeven de volledige reeks; gebruikt als gewicht voor defensieve credit. Gebruikt ook toekomstige frames, dus voor causale analyses enkel de forward-kansen nemen. | `groom2026machine` | D / E |
| Rolgeconditioneerde ghost / *expected ghost* | Contrafactische positie voor een verdediger, getrokken uit de geleerde emissie van een rol (bv. strikte mandekking op aanvaller k) in dezelfde ploeg- en spelcontext; het uitkomstmodel wordt gemiddeld over Monte Carlo-trekkingen omdat f(E[X]) ≠ E[f(X)]. Verschilt van klassiek ghosting, dat een gemiddelde speler zonder tactische rol simuleert. | `groom2026machine` | D / E |
| Group Coverage Advantage (GCA) | Verschil tussen de laagste verwachte ontvangstkans van de groep haalbare aanvallers K als de verdediger strikt één van hen zou dekken (beste ghost) en de ontvangstkans bij zijn werkelijke positie. GCA > 0: de werkelijke positie is beter dan elke haalbare mandekking. | `groom2026machine` | D / E |
| Off-Ball Pass Restriction (OBPR) | Som over frames en aanvallers van ESO × (1 − ontvangstkans): credit voor het onderdrukken van passopties van de gedekte aanvallers. Eenvoudig, maar houdt geen rekening met overloads, druk op de passer of de bijdrage van ploegmaats. | `groom2026machine` | D / E |
| Context-aware man-marking attention | Gemiddeld aantal verdedigers dat een aanvaller per frame dekt, min het gemiddelde dat de verdedigende ploeg aan een aanvaller geeft; gemiddeld over corners. Toont welke aanvallers meer aandacht krijgen dan normaal voor die tegenstander. | `groom2026machine` | D |
| Evasion score | Hoeveel afstand een aanvaller wint op zijn dichtste dekker tussen het eerste frame van mandekking en het eerste balcontact, gewogen met de nabijheid tot doel (gewicht 1 − min(18 yd, afstand)/18 yd). | `groom2026machine` | D |
| Effectief aantal begintoewijzingen / switch rate | Effectief aantal: exp(entropie) van de aanvallers die een verdediger per wedstrijd als eerste dekt (1 = altijd dezelfde, ≈ 2 = gelijk verdeeld over twee). Switch rate: aantal wissels van mandekking per frame binnen een corner. Samen onderscheiden ze vaste, flexibele en zonale rollen. | `groom2026machine` | D |
| Convergentie, tangentiële relatieve snelheid, richtingsovereenkomst | Paargebonden bewegingsfeatures tussen verdediger en aanvaller: of ze naar elkaar toe bewegen (relatieve snelheid geprojecteerd op hun verbindingslijn), hoe snel de aanvaller dwars op die lijn 'wegglipt', en de cosinus van de hoek tussen hun snelheidsvectoren. | `groom2026machine` | D |
| Zwaartepunt van prestatie / *center of performance* | Gemiddelde x- en y-positie van de events van een speler in één wedstrijd; benadering van de positie die hij t.o.v. ploegmaats innam, gebruikt als input voor rolclustering. | `pappalardo2019playerank` | C |
| Rolherkenning / *role detector* | Rollen afleiden uit data i.p.v. vaste posities: k-means op de zwaartepunten van alle spelers in alle wedstrijden. Een rol is geen vast label: een speler kan van wedstrijd tot wedstrijd en binnen een wedstrijd van rol wisselen. | `pappalardo2019playerank` | C |
| Silhouettescore | Maat voor de kwaliteit van een clustering: vergelijkt per punt de gemiddelde afstand tot de eigen cluster met die tot de dichtstbijzijnde andere cluster (−1 tot 1, hoger = beter gescheiden). Gebruikt om het aantal clusters k te kiezen. | `pappalardo2019playerank` | C |
| Hybride rol / *soft clustering* | Een zwaartepunt dat tussen clusters ligt (k-silhouette onder een drempel delta) wordt aan meerdere rollen toegewezen i.p.v. aan één. | `pappalardo2019playerank` | C |
| Versatiliteit / *versatility* | Neiging van een speler om van rol te wisselen tussen wedstrijden, gemeten als de genormaliseerde Shannon-entropie van zijn rolverdeling (0 = altijd dezelfde rol, 1 = alle rollen even vaak). | `pappalardo2019playerank` | C |
| Absolute versnelling | Grootte van de versnelling zonder teken, zodat versnellen en afremmen allebei meetellen; in de bron afgevlakt over 5 frames (1/5 s) tegen trackingfouten. | `gregory2022influence` | A |
| Gemiddelde versnelling/vertraging / *Ave Acc/Dec* | Gemiddelde van de absolute waarde van alle versnellingen en vertragingen over een periode (wedstrijd, oefening, venster), in m/s²; ook apart als Ave Acc en Ave Dec. Telt alle snelheidsveranderingen mee, ongeacht hun grootte, en heeft geen drempel nodig. | `delaney2018importance` | A / B |
| Versnelling-snelheidsprofiel / *acceleration-speed (AS) profile* (in situ) | Lineair verband tussen loopsnelheid en de maximale versnelling die een speler bij die snelheid haalt, afgeleid uit de hoogste versnellingen per snelheidsvak (0,2 m/s, vanaf 3 m/s) in gewone trainingsdata, zonder sprinttest. Kenmerken: **A0** = theoretische maximale versnelling (snijpunt met de y-as, m/s²), **S0** = theoretische maximale snelheid (snijpunt met de x-as, m/s), ASslope = −A0/S0. Mechanisch verwant met F0 en V0 uit het kracht-snelheidsprofiel van een sprinttest. Kan ook per sessie berekend worden (~60 punten), met daarnaast ACCmax (hoogste versnelling vanaf > 3 m/s) en Smax. | `morin2021individual`, `alonsocallejo2022effect` | A |
| Microcyclus / *MD-x* | De trainingsweek tussen twee wedstrijden; dagen benoemd t.o.v. de wedstrijddag (MD): MD-1 = dag vóór de wedstrijd, enz. De belasting daalt doorgaans naar de wedstrijd toe (MD-2/MD-1 lichter dan MD-4/MD-3). | `alonsocallejo2022effect` | B |
| Startsnelheid / *start speed* (Vo) | Snelheid van de speler bij het begin van een versnelling of vertraging. In wedstrijden starten versnellingen meestal rond 5-6 km/u, harde vertragingen bij ~15-17 km/u; de haalbare versnelling daalt met de startsnelheid, dus absolute drempels hangen ervan af. | `olivalozano2020acceleration` | A / B |
| Percentage acceleration | Maximale versnelling van een actie gedeeld door de maximale versnelling die de speler (of groep) kan halen vanuit dezelfde beginsnelheid, × 100. Vermijdt dat acties vanuit stilstand overschat en acties vanuit hoge snelheid onderschat worden. Voorgestelde zones: > 75% (hoog), > 50%, > 25%, ≤ 25%. | `sonderegger2016challenge` | A / B |
| Standaardmeetfout (SEM) en systematische verandering | Betrouwbaarheid tussen twee meetperiodes: de verandering in het gemiddelde (systematisch) en de typische toevallige fout (SEM), in absolute eenheden en in % van het gemiddelde (volgens Hopkins, 2000). | `morin2021individual` | B |
| Versnellingsdrempels / *acceleration bands* | Tellingen, tijd of afstand boven vaste drempels (in de bron 1, 2 en 3 m/s² voor laag, matig, hoog). Gevoelig voor kleine meetverschillen rond de drempel (3,01 vs. 2,99 m/s² telt wel of niet). | `delaney2018importance` | B |
| Piekperiode / *peak period* (voortschrijdend gemiddelde) | Hoogste waarde van een metriek over een venster van vaste duur (bv. 1-10 min) binnen een wedstrijd; maat voor de intensiteit van de zwaarste fase i.p.v. het totaal. De piek daalt met de vensterduur volgens een power law i = c·t^n: c = piek over 1 min, n = snelheid van daling. | `delaney2018importance`, `delaney2018modelling` | A |
| Betrouwbaarheid tussen toestellen / *interunit reliability* | Overeenkomst tussen verschillende meettoestellen die dezelfde beweging meten, uitgedrukt als CV (goed < 5%, matig 5-10%, slecht > 10%). Verschilt van betrouwbaarheid binnen één toestel en van stabiliteit van wedstrijd tot wedstrijd. | `delaney2018importance` | B |
| Tortuositeit / *tortuosity* | Hoe krom een loopbaan is: 1 − (rechte afstand / werkelijk afgelegde afstand) over de laatste 3 s. 0 = rechte lijn, 1 = terug op het vertrekpunt. Afkomstig uit de ecologie (dierbewegingen in een beperkte ruimte). | `gregory2022influence` | A |
| Richtingsverandering / *change of direction* (COD) | Beweging van het hele lichaam met een verandering van snelheid of richting (definitie via Brughelli et al., 2008). In de bron automatisch gedetecteerd als piek in de voorspelde kans per frame, met een minimale hoekverandering van 20°, en ingedeeld in gemiddelde of hoge intensiteit volgens expertlabels. | `giles2020machine` | A |
| Spelfase / *phase of play* | Opdeling van balbezit in build-up (de eerste verdedigingslinie van de tegenstander is nog niet doorbroken), progression (wel doorbroken) en finishing (doorbroken én bal binnen 25 m van doel met ≤ 7 tegenstanders achter de bal, of ≤ 2 tegenstanders achter de bal), elk met een tegenhanger zonder bal. Verdedigingslinies per frame via 1D-k-means (K = 3) op de x-coördinaat [methode via gregory2022influence: Llana et al. (2020)]. In de oorspronkelijke bron enkel kwalitatief, voor aanvallen in open spel: opbouw (eigen helft, hele tegenstander tussen bal en eigen doel), progressie (eerste verdedigingslinie overwonnen, op weg naar het laatste kwart) en afwerking (dicht bij de zestien); fasen hoeven niet na elkaar te komen; linies via k-means met k = 3. De drempels (25 m, ≤ 7 of ≤ 2 tegenstanders) staan niet in `llana2020right`. | `gregory2022influence`, `llana2020right` | B |
| High-intensity running (HI) | Lopen boven 19,8 km/u gedurende minstens 1 s (drempel en minimumduur in de bron). Wordt doorgaans als totale afstand per wedstrijd gerapporteerd, opgesplitst in en uit balbezit. | `ju2023tier` | A |
| Gecontextualiseerde high-intensity run / *integrated approach* | Elke HI-run uit tracking wordt (manueel, met video) gelabeld met zijn tactisch doel, bv. in balbezit *Move to Receive/Exploit Space*, *Run with Ball*, *Run in Behind*, *Break into Box*, *Over/Underlap*, *Support Play*, *Push up Pitch*; zonder bal *Close Down/Press*, *Covering*, *Recovery Run*, *Interception*; plus richting en zone. Zo wordt duidelijk *waarom* er hard gelopen wordt, niet enkel *hoeveel*. | `ju2023tier` | A |
| Run (segmentatie van het snelheidssignaal) | Het afgevlakte snelheidssignaal wordt opgedeeld van dal tot dal; elk stuk is één run, met als snelheid de piek. Drie momenten per run: einde van het dal (vertrekpunt), begin van de piek (bepaalt fase en context) en einde van de piek (eindpunt). HI-run in de bron: piek > 21 km/u. | `llana2022worth` | A / B |
| Zones t.o.v. het blok / runtypes | Zones bepaald t.o.v. de verdediging van de tegenstander: *inside* (in het blok, tussen de linies), *wing* (naast het blok, binnen de linies), *back* (achter de laatste linie); het blok = convex hull van de veldverdedigers, de linies = 3 clusters op de x-coördinaat. Een runtype combineert begin- en eindzone (bv. inside-to-back = run in de diepte van binnenuit). | `llana2022worth` | A / D |
| Aanvals- en verdedigingstype | Regelgebaseerde fasen van balbezit: georganiseerde aanval, direct spel (na een lange verticale bal), counter, standaardsituatie; verdediging volgens de hoogte van het blok: hoge druk, middenblok, laag blok. | `llana2022worth` | B |
| Effectieve speeltijd in/uit balbezit | Normalisatie per 60 min effectieve (bal-in-spel)tijd, of per 30 min effectieve speeltijd in resp. uit balbezit voor metrieken die bij één fase horen; vermijdt dat ploegen met meer balbezit of meer speeltijd automatisch meer lijken te lopen. | `llana2022worth` | B |
| Normalisatie voor balbezit / *possession adjustment* | Een metriek die bij één fase hoort (bv. defensieve acties) delen door het aandeel tijd in die fase: Norm KPI = KPI / (1 − balbezit%/100). Zonder die correctie weerspiegelen ruwe tellingen vooral ploegsterkte en kan de richting van een verband omkeren. | `phatak2022context` | B |
| EPV added van een run | Verschil tussen de EPV van de aanvallende ploeg 2 s na het einde van de piek en bij het begin van de versnelling; de gemiddelde bijdrage van een speler wordt geschat met een OLS-regressie (hoek + afstand tot doel + dummy per speler en rol). | `llana2022worth` | E |
| *Within* vs. *between dualities* | Correlaties tussen fysiek-tactische acties van ploegmaats in dezelfde wedstrijd (*within*) en tussen acties van beide ploegen (*between*, bv. Support Play van ploeg A ↔ Recovery Run van ploeg B). Een eerste kwantificering van fysieke interactie met de tegenstander. | `ju2023tier` | A / D |
| Variatiecoëfficiënt (CV) van wedstrijd tot wedstrijd | Standaardafwijking gedeeld door het gemiddelde van een metriek over wedstrijden; maat voor (in)stabiliteit. Hoe hoger, hoe meer wedstrijden nodig voor een betrouwbaar profiel. Per speler ligt de CV hoger dan per ploeg (HI-afstand 21-22% vs. 13%). | `ju2023tier`, `ju2023contextualised` | B |
| Discriminatie / *discrimination* (meta-metriek) | Aandeel van de variantie tussen spelers binnen een seizoen dat niet aan toeval (steekproefvariantie) te wijten is: D = 1 − gemiddelde steekproefvariantie / totale variantie tussen spelers. Hoog = de metriek onderscheidt spelers betrouwbaar. | `franks2016meta` | B |
| Stabiliteit / *stability* (meta-metriek) | Hoe constant de waarde van een speler blijft over seizoenen, na aftrek van toeval: S = 1 − (variantie binnen een speler − steekproefvariantie) / (totale variantie − steekproefvariantie). 1 = constant, 0 = de verschillen binnen een speler zijn even groot als tussen spelers. | `franks2016meta` | B |
| Onafhankelijkheid / *independence* (meta-metriek) | 1 − R² van een metriek op alle andere metrieken: hoeveel nieuwe informatie ze toevoegt. Laag = redundant. | `franks2016meta` | B |
| Algemene vs. gespecialiseerde rol | Algemene positie = brede positiegroep (centrale verdediger, wide defensive player, centrale middenvelder, wide offensive player, centrale aanvaller); gespecialiseerde rol = onderverdeling volgens speelstijl of formatie (bv. full-back vs. wing-back, box-to-box vs. verdedigende vs. aanvallende middenvelder, één vs. twee spitsen). In de bron manueel toegekend op basis van gemiddelde positie, heatmap en video. | `ju2023contextualised` | A / C |
| In-game winstkans / *in-game win probability* | Kans op winst, gelijkspel of verlies op elk moment van de wedstrijd, bijgewerkt met stand, kaarten en spelverloop; continue maat voor wedstrijdcontext, fijner dan alleen de stand. `robberechts2021bayesian` modelleert het aantal toekomstige goals per ploeg als Poisson met een scoringsintensiteit die afhangt van de spelsituatie via coëfficiënten die over de wedstrijd veranderen (100 tijdsvakken; rust = 50); gebruikt door `gregory2022influence`. | `gregory2022influence`, `robberechts2021bayesian` | B / E |
| Tijdsafhankelijke coëfficiënten / *time-varying coefficients* | Regressiegewichten die per tijdsvak mogen verschillen maar via een random walk aan elkaar gekoppeld zijn, zodat het model informatie deelt tussen tijdsvakken (ook voor zeldzame situaties, bv. een vroege rode kaart). Vat dat het belang van een feature verandert over de wedstrijd. | `robberechts2021bayesian` | E |
| Expected possession value (EPV) | Verwachte uitkomst van het lopende bezit op elk moment: EPV_t = E[G | T_t] met G = 1 als de ploeg in balbezit de volgende goal maakt, −1 als de tegenstander die maakt en 0 als de helft eindigt; T_t = de trackingsnapshot. Opgesplitst in de kans op elke actie (pass, balvoering, schot) × de verwachte waarde van die actie, met slagen en mislukken apart. | `fernandez2021framework` | E |
| EPV added | Waarde die een actie toevoegt: EPV aan het einde min EPV aan het begin van de actie. Off-ball variant: de potentiële EPV added als een speler op zijn plek een pass zou ontvangen. | `fernandez2021framework` | E |
| VAEP (*Valuing Actions by Estimating Probabilities*) | Waarde van een balactie = verandering in de kans dat de ploeg binnen de volgende 10 acties scoort, min de verandering in de kans dat ze een tegendoelpunt krijgt; beide kansen geschat met een classifier op de laatste 3 acties. Een waarde van +0,05 = verwacht 0,05 doelpunt in het voordeel van de ploeg. Spelersrating = som van de waarden per 90 min. | `decroos2019actions` | E |
| SPADL | Uniforme actietaal voor eventdata: elke actie met dezelfde 9 attributen (start- en eindtijd, start- en eindlocatie, speler, ploeg, actietype uit 21, lichaamsdeel, resultaat); converteert Opta, Wyscout en StatsBomb naar één formaat. | `decroos2019actions` | E |
| Off-ball voordeel / *off-ball advantage* | Situatie waarin een speler zonder bal zo staat dat een pass naar hem de waarde (EPV) van het bezit op korte termijn zou verhogen. Geschat met een probabilistische classifier op de EPV vóór de pass, afstand/hoek tot doel en de potentiële EPV added; positief gelabeld als de ontvanger zijn actie met een hogere EPV afsluit. | `llana2020right` | D / E |
| Verdedigende zone / *defensive area of action* | Deel van het veld waarvoor één verdediger verantwoordelijk is: Voronoi-cel rond zijn verwachte positie, afgeleid uit de dynamische formatie (gemiddelde onderlinge vectoren over 2 min), herschaald naar de spreiding en verschoven naar het zwaartepunt van het blok op het moment van de pass. | `llana2020right` | D |
| Pass in de rug / *pass behind the back* | Pass die ontvangen wordt in de zone van een verdediger, terwijl de ontvanger dichter bij doel staat dan die verdediger; wijst een defensieve fout of een bewuste keuze (bv. druk zetten) toe aan één verdediger. | `llana2020right` | D |
| Effective value added | Aandeel van de eind-EPV van een bezit dat aan een actie wordt toegekend: positieve EPV added van de actie gedeeld door de som van de positieve EPV added van alle balacties in dat bezit. Per verdediger gemiddeld over de passes in zijn rug: hoe gevaarlijk is het als hij bespeeld wordt? | `llana2020right` | E |
| Balvoering / *ball drive* | Actie waarbij een speler de bal houdt tot de volgende actie of tot het spel stilligt; in de bron opgesplitst in stukken van 1 s. Geslaagd als de ploeg de bal daarna nog heeft. | `fernandez2021framework` | E |
| Dynamische druklinies / *dynamic pressure lines* | Linies van een ploeg op een bepaald moment: complete-linkage clustering van de spelersposities in k groepen (k = 3: verdedigers, middenvelders, aanvallers) op de lengteas (verticale linies) of breedteas (horizontale linies, de randen van het blok); de linie = gemiddelde positie van de groep. Wordt per paar seconden herberekend. | `fernandez2021framework` | D |
| Uitgespeelde spelers / *outplayed players* | Aantal tegenstanders dat door een actie (bv. een pass) gepasseerd wordt; samen met de positie van het blok geeft dat aan of een pass naar binnen of buiten het blok gaat. | `fernandez2021framework` | D / E |
| Wasserstein-afstand / *earth mover's distance* | Afstand tussen twee verdelingen: de minimale "hoeveelheid × afstand" die verschoven moet worden om de ene verdeling in de andere om te zetten. Bruikbaar als effectgrootte; enkel vergelijkbaar binnen dezelfde metriek. Voor twee bivariate normale verdelingen gesloten formule (verschil in gemiddelde + covariantieterm); zo te gebruiken om formaties (10 spelers als verdelingen) te vergelijken. | `gregory2022influence`, `shaw2019dynamic` | B |
| Formatieobservatie / *formation observation* | Relatieve posities van de 10 veldspelers van een ploeg over een venster van 2 minuten balbezit (in of uit balbezit apart), berekend uit de gemiddelde vectoren tussen elk paar spelers; elke speler als bivariate normale verdeling (gemiddelde positie + spreiding). Clustering van zulke observaties geeft formatiesjablonen, en elke speler krijgt een rol in het sjabloon. | `shaw2019dynamic` | C |
| Delaunay-netwerk van een formatie | Formatie op één moment voorgesteld als adjacentiematrix: twee ploegmaats zijn verbonden als hun Voronoi-regio's aan elkaar grenzen (Delaunay-triangulatie). Twee formaties vergelijk je via het aantal verschillende verbindingen; positiewissels veranderen het netwerk, verschillen in compactheid niet. | `narizuka2018clustering` | C |

---

## 2. Resultaten met cijfers

### Topic A: Fysieke prestatie-indicatoren
**Bewegingsprofielen per positie en spelfase** `gregory2022influence` (WK vrouwen 2019, alle 52 wedstrijden, StatsPerform optische tracking 25 Hz; volledig gelezen). Snelheid, absolute versnelling en tortuositeit per frame, niet geaggregeerd; perioden met de bal > 5 s stil verwijderd.

| Positie | Gem. snelheid met bal (build-up → finishing) | Gem. snelheid zonder bal (opp. build-up → opp. finishing) |
|---|---|---|
| Aanvaller | 1,84 → 2,90 m/s | 2,31 → 1,99 m/s |
| Vleugelspeler | 1,90 → 2,90 m/s | 2,20 → 2,35 m/s |
| Centrale middenvelder | 2,11 → 2,48 m/s | 2,19 → 2,60 m/s |
| Back | 2,05 → 2,27 m/s | 1,93 → 2,75 m/s |
| Centrale verdediger | 2,13 → 1,83 m/s | 1,80 → 2,67 m/s |

- Aanvallers en vleugelspelers lopen vooral hoog tempo in de finishing-fase en wandelen in de build-up; zonder bal is het omgekeerd voor verdedigers (wandelen bij opp. build-up, sprinten bij opp. finishing). Centrale middenvelders hebben de gelijkmatigste verdeling. `gregory2022influence`
- Versnelling volgt dezelfde trends maar zwakker. In de finishing-fase lopen alle posities behalve aanvallers meer in rechte lijn; centrale verdedigers het meest (ongeveer 20% meer rechtlijnig dan in de build-up). `gregory2022influence`

**Formatie en high-intensity running in de Premier League** `bradley2011effect` (J Sports Sci 2011; skim). EPL 2006/07, 20 wedstrijden (strikt geselecteerd: telkens tegen een 4-4-2, ploegen van vergelijkbare rang, doelverschil ≤ 2, formatie constant), ProZone; 153 volledige spelerobservaties. HI ≥ 14,4 km/u, VHI ≥ 19,8 km/u.

| Per wedstrijd | 4-4-2 | 4-3-3 | 4-5-1 |
|---|---|---|---|
| VHI-afstand (m) | 956 ± 302 | 924 ± 316 | 901 ± 305 |
| VHI met eigen balbezit (m) | 433 ± 261 | 410 ± 270 | 312 ± 196 (lager) |
| VHI zonder balbezit (m) | 461 ± 156 | 459 ± 169 | 547 ± 217 (hoger) |
| HI-afstand aanvallers (m) | 2250 ± 454 | 2988 ± 614 (hoger) | 2333 ± 458 |
| Geslaagde passes | 80% | 73% | 72% |

- Totale afstand en totale (V)HI-afstand verschillen niet tussen formaties; de verdeling over fasen (met/zonder bal) en de eisen van specifieke rollen wel (aanvallers in 4-3-3; verdedigers in 4-4-2 ~11% meer HI dan in 4-5-1). `bradley2011effect`
- Na de piek-5-min HI daalt de afstand in de volgende 5 min met ~48-50%, in alle formaties. `bradley2011effect`
- Beperkingen: één seizoen, weinig wedstrijden per formatie, alle formaties enkel tegen een 4-4-2, brede positiegroepen, subjectieve formatiebepaling. `bradley2011effect`

**Fysieke eisen per positie in twee formaties** `baptista2019comparison` (PLOS ONE 2019; skim). Eén Noorse eersteklasser (2017), 15 thuiswedstrijden (7-8 per formatie, wissel na een trainerswissel), LPM 20 Hz; 22 spelers, enkel volledige wedstrijden op dezelfde positie (108 observaties). Formaties subjectief bepaald door twee UEFA-coaches.

| Per wedstrijd (schatting ± SE) | 1-4-5-1 | 1-3-5-2 | p / r |
|---|---|---|---|
| Centrale verdedigers: HIR-acties ≥ 19,8 km/u | 36,1 ± 3,5 | 28,2 ± 3,5 | 0,008 / 0,37 |
| Flankspelers: HIR-afstand (m) | 838,9 ± 62,5 | 977,2 ± 73,7 | n.s. / 0,19 |
| Ploeg: HIR-acties | 43,6 ± 1,9 | 40,0 ± 2,0 | 0,005 / 0,25 |
| Ploeg: versnellingen / vertragingen (aantal) | 75,8 / 77,8 | 71,1 / 72,5 | 0,022 / 0,014 (r ~0,2) |

- Per positie nauwelijks verschillen; de verschillen die er zijn, volgen uit de ruimte die elke speler moet dekken (twee vs. drie centrale verdedigers; flank door één wingback vs. twee spelers). `baptista2019comparison`
- Volgens de auteurs is de variabiliteit tussen wedstrijden waarschijnlijk groter dan het effect van de formatie; de formatiewissel viel samen met een andere speelstijl en betere resultaten (confounding). `baptista2019comparison`
- Beperkingen: één ploeg, kleine steekproef, subjectieve formatiebepaling, inconsistenties tussen abstract en tekst (108 vs. 139 observaties, andere p- en r-waarden). `baptista2019comparison`

**Fysieke wedstrijdprestatie pragmatisch interpreteren** `carling2013interpreting` (Sports Medicine 2013, opiniestuk; volledig gelezen). Geen eigen dataset; voorbeelden uit de literatuur en ongepubliceerde Ligue 1-data.

| Voorbeeld | Absoluut | Relatief / genuanceerd |
|---|---|---|
| HS-afstand > 19,8 km/u per positie (EPL) [via carling2013interpreting: Bradley et al. (2009)] | flankmiddenvelders 1214 m > alle andere (centrale verdedigers 603 m) | als % van de totale afstand: 10,5% vs. 8,1% (centrale middenvelders), 9,2% (backs), 9,3% (spitsen), 6,1% (centrale verdedigers) |
| Explosieve sprints > 25,2 km/u [via carling2013interpreting: Di Salvo et al. (2010)] | backs, flankspelers en spitsen meer dan centrale spelers | als % van alle sprints 22-24% voor elke positie |
| Herhaalde HS-bouts [via carling2013interpreting: Carling et al. (2012)] | backs ~4× meer dan centrale verdedigers | 1,6 vs. gemiddeld 1,1 per wedstrijd |
| Daling tussen helften (7 studies) | 'significant' | −186 ± 98 m (−3,5 ± 1,9%) |
| HS in de 5 min na de piek | −45% t.o.v. de piek | −6% t.o.v. het gemiddelde van alle 5-min-periodes |

- Lager gerangschikte ploegen lopen meer op hoge snelheid (EPL, Serie A); de kampioen van Ligue 1 2010/11 was 9e in totale afstand maar top 3 in goals, balbezit en passes (ongepubliceerd). Fysieke volumes onderscheiden succes niet; techniek en tactiek wel. `carling2013interpreting`
- High-speed varieert sterk tussen wedstrijden (CV ~16-30%) door speelstijl, formatie, tegenstander en individuele regulering; confounders zoals balspeeltijd, stand, balbezit en wissels worden bij vermoeidheidsanalyses zelden meegenomen. `carling2013interpreting`
- Voorstel: data individueel interpreteren t.o.v. de fysiologische capaciteit van elke speler (bv. VO2max 60,2-64,8 mL/kg/min binnen 5 centrale middenvelders van één ploeg), en een belastingsindex die macro-data (afstanden) met korte, zware acties combineert. `carling2013interpreting`

**Traditionele vs. geïntegreerde aanpak** `bradley2018current` (IJSPP 2018, commentaar; skim). Voorbeeld uit één EPL-ploeg over drie seizoenen; HI ≥ 21 km/u ≥ 1 s, elke actie manueel gecodeerd naar tactisch doel en zone (vijf positiespecifieke variabelen + 'other').

| Aandeel van de HI-afstand | Centrale verdedigers | Backs | Centrale middenvelders | Flankmiddenvelders | Spitsen |
|---|---|---|---|---|---|
| Ruimte/ploegmaats dekken (zonder bal) | 26-31% | 26-31% | 26-31% | 13% | – |
| Druk zetten / onderscheppen | 16-19% | 14-16% | 16-19% | 14-16% | 23% |
| Terugspurten | 20% | 15-17% | 15-17% | 15-17% | – |
| Langs de flank lopen (met bal) | – | 20-24% | – | 20-24% | 11% |
| Overige specialistische acties | bal over de verdediging 20% | overlap 9% | – | – | door het centrum 32%, in de rug 12%, in de zestien 10% |

- Centrale middenvelders, backs en spitsen liepen elk ~600 m op hoge intensiteit: traditioneel 'vergelijkbaar', geïntegreerd een totaal ander profiel. `bradley2018current`
- Slechts ~5-10% van de HI-afstand valt wanneer de bal uit het spel is; de auteurs stellen voor dat te vervangen door effectieve speeltijd. `bradley2018current`
- Toekomst volgens de auteurs: automatisering met (supervised) ML, indeling per spelfase (opbouw, counter, laag/middenblok, tegendruk), een waardescore per actie, en context voor versnellingen. `bradley2018current`
- Beperkingen: commentaar zonder statistiek, één ploeg, manuele en soms ambigue codering. `bradley2018current`

**Gecontextualiseerde HI-runs per niveau in de Premier League** `ju2023tier` (Biology of Sport 2023; volledig gelezen). 50 EPL-wedstrijden uit 2018/19, 100 ploeg- en 583 spelerobservaties (179 centrale verdedigers, 147 backs, 167 centrale middenvelders, 54 vleugelspelers, 36 centrale aanvallers; enkel volledige wedstrijden op dezelfde positie). HI > 19,8 km/u, ≥ 1 s; elke run manueel gecodeerd naar tactisch doel (27.054 enkelvoudige, 4718 hybride, 3398 'Other'; 350 uur codering; intra-beoordelaar 88%, kappa 0,87). Niveaus volgens eindrangschikking: A = 1-5, B = 6-10, C = 11-15, D = 16-20.

| HI-afstand per ploeg (m) | A | B | C | D | Verschil |
|---|---|---|---|---|---|
| Totaal | 7778 ± 1039 | 7242 ± 962 | 7078 ± 1233 | 7153 ± 1190 | geen (ES 0,1-0,6) |
| In balbezit | 3277 ± 533 | 2914 ± 742 | 2439 ± 647 | 2447 ± 512 | A > C, D (ES 1,4-1,6); A vs. B niet (ES 0,6) |
| Zonder bal | 3835 ± 838 | 3653 ± 798 | 3968 ± 878 | 4057 ± 952 | geen (ES 0,1-0,5) |
| Other | 666 ± 195 | 675 ± 191 | 671 ± 173 | 649 ± 239 | geen |

- Niveau A loopt 39-51% meer HI voor *Move to Receive/Exploit Space* (ES 1,3-1,6, P < 0,01) en *Run with Ball* (ES 0,9-1,0, P < 0,05) dan C en D, en 23-94% meer voor *Over/Underlap* (ES 1,0), *Run in Behind* (ES 0,7) en *Break into Box* (ES 0,9) dan C. Centrale verdedigers en backs van niveau A: 65-551% meer HI *Move to Receive* (ES 0,6-1,0). Geen enkele actie zonder bal verschilt tussen niveaus. `ju2023tier`
- Zones: niveau A 88-118% meer HI-acties centraal en achterwaarts (bv. aanvallers die kort komen, verdedigers die breed uitwijken in de opbouw; ES 1,0-1,1); 54-78% meer *Run with Ball* en 25-43% meer *Run in Behind* centraal (ES 0,7-1,2). Niveau C ~25% meer *Covering* in het eigen derde. `ju2023tier`
- Per minuut effectieve speeltijd (m/min) **verdwijnen de verschillen tussen niveaus**: het effect loopt via het grotere balbezit van de top. `ju2023tier`
- Correlaties: *within* Run with Ball ↔ Move to Receive r = 0,5; *between* Support Play (ploeg A) ↔ Recovery Run (ploeg B) r = 0,6-0,7. Met technische metrieken (OPTA): Move to Receive ↔ passes r = 0,53, Run with Ball ↔ dribbels 0,42, Close Down/Press ↔ intercepties 0,39, Run in Behind ↔ nauwkeurige lange ballen 0,34, Break into Box ↔ voorzetten 0,3, Covering ↔ passes −0,33. `ju2023tier`
- Technisch: niveau A 36-57% meer schoten op doel, 24-34% meer balcontacten, 38-55% meer passes (ES 1,5-1,8); passnauwkeurigheid 82 ± 5% (A) vs. 78 ± 6% (B), 74 ± 5% (C), 73 ± 7% (D). `ju2023tier`
- **Variabiliteit:** CV van wedstrijd tot wedstrijd 13 ± 4% voor HI-afstand, 48 ± 31% voor de gecontextualiseerde acties. `ju2023tier`
- Beperkingen volgens de auteurs: technische metrieken enkel geaggregeerd, geen stand of sterkte van de tegenstander, geen spelfasen, enkel de EPL. `ju2023tier`

**Gecontextualiseerde HI-runs per algemene en gespecialiseerde rol** `ju2023contextualised` (Biology of Sport 2023; volledig gelezen). **Zelfde 50 EPL-wedstrijden (2018/19) als `ju2023tier`**, dus geen onafhankelijke replicatie. Enkel spelers die de hele wedstrijd op dezelfde positie speelden: 244 spelers / 583 observaties (5 algemene posities) en 236 / 529 (11 gespecialiseerde rollen). HI > 19,8 km/u ≥ 1 s, elke run manueel gecodeerd naar tactisch doel; rolindeling via gemiddelde positie, heatmap en video (κ = 0,84 tussen twee beoordelaars, intra 1,00).

| Gespecialiseerde rol vs. algemene positie | HI-afstand (m) | Verschil |
|---|---|---|
| WDP (algemeen) | 830 ± 238 | referentie |
| Full-back (FB, n = 39) | 618 ± 178 | −34% (ES 0,9, P < 0,01) |
| Wing-back (WB, n = 70) | 981 ± 203 | +15% (ES 0,7, P < 0,01) |
| CMP (algemeen) | 689 ± 251 | referentie |
| Verdedigende middenvelder (CDM, n = 49) | 532 ± 187 | −30% (ES 0,7, P < 0,01) |
| Aanvallende middenvelder (CAM, n = 11) | 880 ± 305 | +22% (n.s.) |

- Algemene posities: COP meer HI voor *Break into Box* (ES 0,6-2,8), *Run in Behind/Penetrate* (ES 1,1-5,2) en *Close Down/Press* (ES 1,1-4,2); WOP meer *Run with Ball* (ES 0,7-1,7); WDP meer *Over/Underlap* (ES 0,9-1,4); CDP en WDP meer *Covering* (ES 0,4-2,4); WDP en CMP meer *Recovery Run* (ES 0,5-1,8). `ju2023contextualised`
- Gespecialiseerd: WB, B2BM, CAM en WM lopen veel meer *Support Play* dan CB2, CB3 en CDM (ES 1,0-5,0); WB het meest *Over/Underlap* (ES 0,6-1,8); één spits (CF1) ~40% meer *Close Down/Press* dan twee spitsen (~270 vs. ~190 m). Het aantal acties per wedstrijd van de gespecialiseerde rol wijkt significant af van de algemene positie (bv. *Close Down/Press*: CDM 2, CAM 9, CMP 5). `ju2023contextualised`
- Een HI-actie duurt gemiddeld ~2 s en ~21 ± 11 m, voor alle rollen ongeveer gelijk. `ju2023contextualised`
- **Variabiliteit:** CV van wedstrijd tot wedstrijd 22 ± 13% (algemeen) en 21 ± 14% (gespecialiseerd) voor HI-afstand, 67 ± 25% en 62 ± 29% voor de gecontextualiseerde acties; volgens de auteurs 'metric stability will be difficult to establish'. (Hoger dan de 13% en 48% in `ju2023tier`, vermoedelijk omdat het hier om individuele spelers gaat.) `ju2023contextualised`
- Beperkingen: zelfde dataset als `ju2023tier`; kleine groepen (CAM 11, WF 14, CF1 14); wissels uitgesloten; manuele en subjectieve rol- en actiecodering (350 uur); enkel HI-afstand, geen versnellingen (centrale verdedigers versnellen vaak onder de drempel, volgens de auteurs); enkel EPL; n in Tabel 2 wijkt af van de tekst (bv. CDP 163 vs. 179). `ju2023contextualised`

**Fysieke metrieken in context op SkillCorner-data** `llana2022worth` (arXiv-preprint 2022, Barça Innovation Hub + Zelus Analytics; volledig gelezen). Broadcast tracking (SkillCorner, 10 Hz) + StatsBomb-events van ongeveer 70% van de wedstrijden uit de Big-5 in 2020/21; spelers met ≥ 450 min (per rol). HI-run = piek > 21 km/u; rollen per seconde via formatiesjablonen (6 rollen); context via balbezit, aanvals-/verdedigingstype en zones t.o.v. het blok.

| Analyse | Resultaat |
|---|---|
| Afstand in vs. uit balbezit (per 30 min eff. tijd) | ploegen lopen meer zonder bal, totaal én op hoge intensiteit |
| Balbezit ↔ 'meer HI in verdediging dan in aanval' | correlatie −0,78 volgens de tekst (richting tegenstrijdig met de beschrijving van Fig. 7: ploegen met veel balbezit lopen relatief meer HI zonder bal) |
| PCA op fysieke + tactische ploegmetrieken (EPL, Bundesliga, La Liga) | 2 componenten verklaren 87,4%; balbezit ↔ hoge druk 0,81; direct spel ↔ HI in aanval 0,55; hoge druk ↔ HI in verdediging 0,78; xG-verschil hangt niet duidelijk samen met meer lopen |
| Wingers | 60-80% van de HI-runs in aanval zonder directe balbetrokkenheid |
| Gnabry (runs per 30 min eff. tijd in balbezit) | als inverted winger 3,0 in de rug van de verdediging; op zijn natuurlijke flank 3,8 naar binnen en 5,3 op de flank |
| Chelsea, lineup CL-finale vs. alternatief zonder Werner | runs in de diepte van binnenuit 17,6 → 14,4; vanaf links 9,8 → 7,5 |
| Tijdsverloop | afstand zonder bal daalt vanaf minuut 65; HI-afstand daalt sterker |

- Rollen verschillen in de snelheid waaraan ze balacties uitvoeren: centrale verdedigers vaker wandelend (< 6 km/u), vleugelspelers en spitsen vaker sprintend (> 21 km/u), met grote spreiding binnen een rol. Snelheid 2 s vóór balontvangst onderscheidt spitsen (Messi vaak wandelend, Werner top 5% op hoge intensiteit); spitsen voegen meer EPV toe bij hogere snelheid. `llana2022worth`
- Spelersprofielen tonen per runtype de frequentie en het percentiel binnen de rol (alle wingers van de Big-5 met ≥ 450 min). `llana2022worth`
- Geen statistische toetsen of onzekerheid; casestudies en visualisaties. `llana2022worth`

**Individueel versnelling-snelheidsprofiel uit trainingsdata** `morin2021individual` (J Biomech 2021, short communication; volledig gelezen). 13 profvoetballers van een Italiaanse eersteklasser (≥ 5 trainingen per fase), GPS 18 Hz, twee periodes van twee weken (augustus-september 2018); ~500.000 ruwe punten; officiële wedstrijden niet opgenomen.

| Variabele | Fase 1 | Fase 2 | Verschil | SEM |
|---|---|---|---|---|
| S0 (m/s) | 9,21 ± 0,43 (8,41-9,92) | 9,47 ± 0,52 (8,68-10,3) | +0,26 (+2,86%) | 0,30 (3,31%) |
| A0 (m/s²) | 7,70 ± 0,53 (6,55-8,43) | 7,20 ± 0,40 (6,72-7,84) | −0,50 (−6,43%) | 0,41 (5,38%) |
| ASslope (1/s) | −0,839 ± 0,086 | −0,764 ± 0,070 | +0,08 (−9,03%) | 0,06 (7,64%) |

- Alle profielen bijna perfect lineair (R² > 0,984); ~50 punten per speler na verwijderen van uitschieters. Grote verschillen tussen spelers, ook in een homogene groep met hetzelfde trainingsprogramma. `morin2021individual`
- Waarden in lijn met sprinttesten bij profvoetballers (S0 9-10 m/s vs. V0 ≈ 9,2-9,3; A0 7,2-7,7 m/s² vs. F0 ≈ 7,1-8,5 N/kg) [via morin2021individual: Jiménez-Reyes et al. (2018, 2020), Haugen et al. (2019, 2020b)].
- Beperkingen volgens de auteurs: systematische verschillen tussen de fasen niet verwaarloosbaar; afhankelijk van de kwaliteit van het GPS-signaal; niet vergeleken met klassieke sprinttesten; minimale hoeveelheid data onbekend (niet-gepubliceerde observaties: mogelijk volstaat één wedstrijd(helft), ook met videogebaseerde systemen). Twee auteurs zijn consultant voor de GPS-fabrikant. `morin2021individual`

**AS-profiel per positie en per dag van de microcyclus** `alonsocallejo2022effect` (Scientific Reports 2022; volledig gelezen). 25 profvoetballers van één Spaanse tweedeklasser (1-4-4-2), GPS 18 Hz, 6 opeenvolgende microcycli (31 sessies: 25 trainingen, 6 wedstrijden; wedstrijddata bij ≥ 60 min). AS-profiel per speler en per sessie volgens `morin2021individual`; linear mixed models met speler als random effect.

| Wedstrijddag (MD), gemiddelde ± SD | Spitsen | Centrale verdedigers | Flankmiddenvelders | Backs | Middenvelders |
|---|---|---|---|---|---|
| A0 (m/s²) | 8,31 ± 0,36 | 8,68 ± 0,63 | 8,34 ± 0,40 | 8,46 ± 0,64 | 8,26 ± 0,81 |
| S0 (m/s) | 9,34 ± 0,52 | 9,34 ± 0,42 | 9,50 ± 0,34 | 9,22 ± 0,32 | 9,30 ± 0,85 |
| ACCmax (m/s²) | 5,10 ± 0,26 | 5,35 ± 0,48 | 4,78 ± 1,18 | 5,24 ± 0,44 | 5,10 ± 0,32 |
| Smax (m/s) | 8,35 ± 0,66 | 8,48 ± 0,40 | 8,82 ± 0,41 | 8,47 ± 0,37 | 7,96 ± 0,57 |

- **Wedstrijd vs. training:** A0, ACCmax en Smax zijn op de wedstrijddag significant hoger dan op elke trainingsdag, voor alle posities (A0 op trainingsdagen ~5,7-6,6 m/s², ACCmax ~3,3-4,5 m/s², Smax ~5,7-7,8 m/s). De lichtste trainingsdag (MD-2) scoort het laagst: S0 −10 tot −15% en Smax −13 tot −20% t.o.v. MD-1, MD-3 en MD-4 (ES 0,5-1,7). `alonsocallejo2022effect`
- **Positie:** centrale verdedigers hebben de hoogste versnellingswaarden (A0 8,68 op MD), flankspelers de hoogste snelheid (Smax 8,82 m/s; middenvelders 7,96 m/s, ES 1,8). Volgens de auteurs wijkt dat af van eerder werk (waar flankspelers het best versnelden) en hangt het mogelijk af van de speelstijl. `alonsocallejo2022effect`
- Meer significante verschillen voor ACCmax en Smax dan voor A0 en S0, omdat die laatste theoretisch zijn en afhangen van de fit (R²). Profielen uit één lichte trainingssessie zijn onstabiel (bv. A0 7,27 ± 4,88 m/s² bij centrale verdedigers op MD-2). `alonsocallejo2022effect`
- Beperkingen: één ploeg, kleine groepen per positie (3 backs), 6 weken, geen context (stand, tegenstander), geen R² of betrouwbaarheid gerapporteerd, enkele rekenfouten in de tekst (bv. een Smax-verschil van −5,39 m/s met BI −0,97 tot −0,11). `alonsocallejo2022effect`

**Versnellings- en sprintprofielen per positie in wedstrijden** `olivalozano2020acceleration` (PLOS ONE 2020; volledig gelezen). 23 profvoetballers van één ploeg uit LaLiga 123, 13 officiële wedstrijden (4-4-2), enkel volledige wedstrijden; GPS 10 Hz (WIMU Pro), variabelen uit de software van de fabrikant. Hoge intensiteit = versnelling > 3 m/s² of vertraging < −3 m/s²; sprint > 24 km/u.

| Per wedstrijd (M ± SD) | Centrale verdedigers | Backs | Middenvelders | Flankmiddenvelders | Spitsen |
|---|---|---|---|---|---|
| Afstand in versnelling (m) | 290,8 ± 76,0 | 351,3 ± 99,3 | 260,7 ± 64,1 | 436,5 ± 86,3 | 333,6 ± 118,1 |
| Versnellingen hoge intensiteit (aantal) | 26,5 ± 6,1 | 30,4 ± 7,6 | 27,1 ± 5,5 | 34,9 ± 6,7 | 29,9 ± 9,6 |
| Vertragingen hoge intensiteit (aantal) | 50,9 ± 8,6 | 54,1 ± 13,3 | 54,8 ± 12,4 | 64,5 ± 15,8 | 55,2 ± 12,1 |
| ACC_MAX / DEC_MAX (m/s²) | 4,5 / −5,7 | 4,5 / −6,1 | 4,4 / −5,8 | 4,7 / −6,2 | 4,5 / −6,3 |
| Sprints > 24 km/u (aantal) | 8,6 ± 3,7 | 11,7 ± 3,9 | 4,6 ± 2,9 | 15,9 ± 4,7 | 8,7 ± 3,1 |
| Sprintafstand (m) | 148,9 ± 73,1 | 228,3 ± 92,5 | 88,2 ± 53,9 | 338,2 ± 103,9 | 165,3 ± 58,1 |
| Vmax (km/u) | 30,6 ± 1,4 | 30,7 ± 1,6 | 28,5 ± 1,7 | 32,0 ± 1,6 | 29,9 ± 2,0 |

- Positieverschillen voor de meeste variabelen (p < 0,05), niet voor gemiddelde versnelling/vertraging, het verschil tussen harde versnellingen en vertragingen, en de sprintduur (~2,5-3,1 s). Flankmiddenvelders zijn het meest belast in beide profielen; middenvelders doen meer acties met lage intensiteit maar het minst sprints. `olivalozano2020acceleration`
- Alle posities vertragen vaker met hoge intensiteit dan ze met hoge intensiteit versnellen (verschil −24 tot −30 per wedstrijd). `olivalozano2020acceleration`
- Startsnelheid: versnellingen starten rond 5-6 km/u, met nauwelijks verschil tussen lage en hoge intensiteit (0,4 km/u bij flankmiddenvelders en spitsen, ES ~0,1); harde vertragingen starten 2,7-4,3 km/u sneller dan lichte (ES 0,57-0,79). `olivalozano2020acceleration`
- Beperkingen: één ploeg, 13 wedstrijden, 4-5 spelers per positie, enkel volledige wedstrijden, propriëtaire filters en drempels (volgens de auteurs niet gestandaardiseerd), geen context zoals formatie of speelstijl. `olivalozano2020acceleration`

**Percentage acceleration** `sonderegger2016challenge` (PLOS ONE 2016; skim). 72 goed getrainde Zwitserse U18-spelers (17,1 ± 0,6 jaar, zeven topploegen), LPM ~28 Hz; vier maximale sprints over 50 m vanuit stilstand en drie constante beginsnelheden.

| Beginsnelheid (km/u) | amax (m/s²) | Vmax (km/u) | Drempel 'hoog' (> 75% amax) |
|---|---|---|---|
| stilstand | 6,01 ± 0,55 | 31,3 ± 1,5 | > 4,51 |
| 6,2 ± 0,8 (draven) | 4,33 ± 0,40 | 31,1 ± 1,4 | > 3,25 |
| 11,4 ± 1,3 (joggen) | 3,20 ± 0,49 | 30,7 ± 1,5 | > 2,40 |
| 16,7 ± 1,2 (lopen) | 2,29 ± 0,34 | 30,7 ± 1,5 | > 1,72 |

- amax daalt lineair met de beginsnelheid: amax = −0,23 × v_init (km/u) + 5,99 (r = −0,98). Omgerekend (eigen berekening) is dat ≈ −0,83 m/s² per m/s, in lijn met de ASslope van `morin2021individual` (−0,76 tot −0,84). `sonderegger2016challenge`
- Een absolute drempel van 3 m/s² is slechts 50% van amax vanuit stilstand; vanuit 15 km/u halen maar weinig spelers 3 m/s². Absolute drempels overschatten dus acties vanuit lage snelheid en onderschatten acties vanuit hoge snelheid. `sonderegger2016challenge`
- Test-hertest (22 spelers, één week): geen verschillen (ES < 0,4), CV van amax 5,4-10,9% (hoogst vanuit 15 km/u). Individuele regressielijnen verschillen (SD helling ±0,03, intercept ±0,51): individuele lijnen geven een beter beeld dan een groepslijn. `sonderegger2016challenge`
- Beperkingen: één populatie (U18, Zwitserland), beginsnelheden tot 15 km/u (geëxtrapoleerde vmax 26 km/u vs. gemeten ~31: niet lineair over het hele bereik), amax uit een aparte sprinttest, enkel voorwaartse versnelling. `sonderegger2016challenge`

**Richtingsveranderingen automatisch detecteren uit tracking** `giles2020machine` (J Sports Sci 2020; volledig gelezen). Tennis: 19 proffen (Australian Open 2016-2018), 285 punten, Hawk-Eye 25 Hz. Drie strength-and-conditioningexperts labelden 1710 COD op video; enkel volledige overeenkomst behouden (1494, 87,4%; 989 gemiddelde en 505 hoge intensiteit).

| Model op testset (15%) | F1 | Fout-positief | Fout-negatief |
|---|---|---|---|
| Random forest, alle hoeken, 2% uitschieters weg (beste) | 0,729 | 26,1% | 16,6% |
| idem, enkel gemiddelde intensiteit | 0,748 | 34,2% | 3,3% |
| idem, enkel hoge intensiteit | 0,773 | 17,3% | 18,9% |
| XGBoost, hoeken ≥ 45° | 0,648 | 28,3% | 23,7% |

- Werkwijze: features per frame uit totale en laterale afstand, hoekverandering, min./max. snelheid en versnelling (1128 na paarsgewijze bewerkingen), classificatie per frame, daarna 'fusie': een COD wordt geregistreerd bij een piek in de voorspelde kans (venster 3 frames, drempel 0,80) met een hoekverandering ≥ 20°. `giles2020machine`
- Gemiste COD hebben vooral een kleinere hoekverandering (1,4 SD) en een lagere maximale versnelling; fout-positieven lijken in hun kenmerken op echte COD en zijn volgens de auteurs mogelijk ook fysiek belastend. `giles2020machine`
- Beperkingen: tennis, kleine steekproef, enkel gemiddelde en hoge intensiteit gelabeld, subjectieve labels, nauwkeurigheid van Hawk-Eye-spelertracking niet gepubliceerd, rekenfout in de tekst (3 frames = '12 ms', bij 25 Hz 120 ms). `giles2020machine`

Indirect: fysieke predictoren uit geïsoleerde testen (sprint, sprong, uithouding) hebben in talentstudies kleine tot matige effecten en hun onderscheidend vermogen hangt af van leeftijd en voorselectie `bergkamp2019methodological`.

### Topic B: Meten, betrouwbaarheid en normalisatie
- Gewoon de tijdstempels van event- en trackingdata naast elkaar leggen geeft een fout van **1.82 (±4.06) s** `anzer2021goal` (oorspronkelijke bron, nu zelf verwerkt; via `oonk2026databallpy`). De willekeurige component is het probleem: in 4 s kan de spelsituatie volledig veranderd zijn. `oonk2026databallpy`
- Met correcte synchronisatie daalt de **Brier loss van een xG-model van 0.096 naar 0.082**; features die event- en trackinginformatie combineren hebben enkel bij correcte synchronisatie een niet-nul belang [via oonk2026databallpy: Oonk, Grob & Kempe (2025)].
- DataBallPy synchroniseert een wedstrijd in **enkele seconden** i.p.v. ~10 min voor de oorspronkelijke Needleman-Wunsch-aanpak; alternatieven zoals ETSY duren tot 3 min per match en kunnen events niet toewijzen. `oonk2026databallpy`
- Ruwe trackingbestanden van **tot 400 MB per wedstrijd** worden 20-100 MB als opgeslagen Game-object (Parquet/JSON). `oonk2026databallpy`
- **RBFA-dataplatform** (beschreven in een eerdere masterproef): event- en trackingdata van 369 interlands (UEFA Nations League 2024, WK-kwalificatie 2026); tracking van Second Spectrum aan 25 Hz, veldcoördinaten met de oorsprong in het midden (x ∈ [−52,5; 52,5] m, y ∈ [−34; 34] m). Twee formaten: JSONL (coördinaten wisselen van teken na de rust) en genormaliseerde PKL-bestanden (thuisploeg valt altijd naar +x aan). Events zijn door de RBFA al aan een trackingframe gekoppeld (`tracking_frame`), maar bij 2 wedstrijden ontbrak die kolom. Batchresultaten in BigQuery. `pintelon2026aigestuurde`
- De aanvalsrichting kan automatisch gedetecteerd worden uit de gemiddelde x-positie van de doelman in beide helften. `pintelon2026aigestuurde`

**Methodologie en evaluatie van indicatoren** `davis2024methodology` (positionpaper, KU Leuven + Arne Jaspers; volledig gelezen):
- Zeven uitdagingen bij sportdata: geen ground truth, credit assignment, ruis in features en labels (annotatiefouten, occlusies in tracking die doorwerken in snelheid en versnelling), kleine steekproeven (34-38 competitiewedstrijden per seizoen, 1500-3000 balacties per wedstrijd), niet-stationaire data (data ouder dan één of twee seizoenen is mogelijk niet meer relevant), counterfactuals en interventies (de staf beïnvloedt wat geobserveerd wordt).
- Data zijn niet i.i.d.: splits groepsgewijs op tijd (single split midden of tussen seizoenen, walk-forward), op speler of op competitie. Er is weinig onderzoek naar wanneer data verouderd raakt.
- Contextfactoren die **fysieke** indicatoren beïnvloeden: tactisch systeem (back three vs. back four), thuis/uit, veldconditie, omgevingsvariabelen (temperatuur, hoogte). Veldafmetingen beïnvloeden ruimtelijke metrieken zoals pitch control en zonedefinities. Op indicatorniveau: speeltijd, tempo, stand, tegenstander, moment in het seizoen; invallers genereren meer waarde dan basisspelers.
- Biases: goede spelers en ploegen voeren meer acties uit, wat herhaalde metingen per speler geeft; hiërarchische/multilevelmodellen of multicalibratie kunnen groepsstructuur (posities, ploegen) opvangen.
- Betrouwbaarheid (Fig. 5): Pearson-correlatie van indicatoren over 10 paren opeenvolgende seizoenen in de Premier League (2009/10-2019/20, ≥ 900 min per seizoen). *Minutes played* is de minst betrouwbare indicator; Atomic-VAEP is betrouwbaarder dan VAEP en xT; schoten weglaten verhoogt de betrouwbaarheid. Een chronologische split binnen een seizoen is hier minder geschikt (blessures clusteren, moeilijkheid van de kalender is niet gelijk verdeeld, veroudering).
- Andere stabiliteitsmaten: bootstrap binnen een seizoen om te meten hoeveel een indicator van context en vaardigheidsverandering afhangt [via davis2024methodology: Franks et al. (2016)]; nearest-neighbour over opeenvolgende seizoenen: op welke plaats staat de speler zelf in de lijst van meest gelijkaardige spelers [via davis2024methodology: Decroos & Davis (2019)].
- Data uit topsport (GNSS-variabelen, vragenlijsten) zijn vaak slecht gevalideerd en meten vaak indirect het mechanisme van interesse (bv. afstand aan hoge snelheid als proxy voor spierbelasting). `houtmeyers2021managing`
- **Context: spelfase vs. winstkans** `gregory2022influence`. Wasserstein-afstand (WD) van de snelheidsverdeling in één fase t.o.v. de andere fasen, per positie: grootst bij aanvaller finishing met bal (0,79), vleugelspeler finishing (0,75), centrale verdediger finishing zonder bal (0,70), aanvaller build-up (0,70) en vleugelspeler build-up (0,67). Voor versnelling max. 0,23. Winstkans ≤ 30% vs. ≥ 70%: WD 0,05 (aanvallers, centrale verdedigers) en 0,03 (andere posities), lager dan het kleinste fase-effect (0,09). Fase-effecten zijn soms > 10× groter dan winstkans-effecten.
- Alle Kolmogorov-Smirnov-tests waren significant (p < 0,01), ook voor visueel identieke verdelingen, door ongeveer 4 miljoen observaties per wedstrijd. Bij zulke steekproeven zegt significantie niets over praktische relevantie. `gregory2022influence`
- Casestudy: een aanvaller liep bij een winstkans < 30% veel meer op hoge snelheid in de opp. finishing-fase dan bij een hogere winstkans; op positieniveau verdwijnen zulke individuele verschillen. `gregory2022influence`
- Snelle, onvoorspelbare bewegingen en frequente occlusies tussen spelers maken trackingdata minder nauwkeurig; vergelijk resultaten tussen verschillende trackingsystemen voorzichtig [via herold2019machine: Linke et al. (2018)]. `herold2019machine`

**Betrouwbaarheid en bruikbaarheid van versnellingsmaten** `delaney2018importance` (JSCR 2018; rugby league; volledig gelezen). 48 profspelers (NRL), seizoenen 2015-16 + voorbereiding; 672 wedstrijdbestanden (≥ 35 min) met GPS aan 5 Hz; betrouwbaarheid met 38 toestellen (19 × 5 Hz GPSports, 19 × 10 Hz Catapult) samen op een slee tijdens een simulatie van 40 min; spierpijn over 16 weken voorbereiding.

| Metriek | CV 5 Hz | CV 10 Hz | Positieverschillen | Verband met spierpijn (ES r) |
|---|---|---|---|---|
| Ave Acc/Dec | 5,7% | 1,2% | duidelijk (hookers/halves 0,90-0,92 m/s² vs. 0,84-0,89) | 0,23 (0,17-0,29) |
| Ave Acc / Ave Dec | 6,5% / 4,9% | 2,8% / 2,2% | duidelijk | 0,23 / 0,23 |
| Tellingen boven drempels | 3,7-13,2% (hoge acc 13,2%) | 3,3-5,9% | minder duidelijk | 0,16-0,23 (zwakst voor hoge acc/dec) |
| Tijd boven drempels | 5,5-24,3% (hoge acc 24,3%) | 1,6-11,8% (hoge dec 11,8%) | duidelijk voor alle drempels | 0,20-0,23 |
| Afstand boven drempels | 4,5-27,1% (hoge acc 27,1%) | 1,7-11,1% (hoge dec 11,1%) | minder duidelijk | 0,20-0,23 |

- Piekperiodes van snelheid en versnelling vallen bij korte vensters (< 5 min) meestal niet samen, bij langere vensters vaker (χ² = 943, df = 9, p < 0,001): versnelling is een aparte component naast snelheid. `delaney2018importance`
- Hoe groter de snelheidsverandering, hoe minder betrouwbaar de meting (beperkte samplefrequentie); de auteurs raden minstens 10 Hz aan om drempelmaten te vergelijken tussen spelers of posities. Toestellen van de twee fabrikanten waren op **geen enkele** metriek vergelijkbaar (bv. Ave Acc/Dec 0,72 vs. 0,56 m/s²). `delaney2018importance`

**Piekintensiteit en haar daling met de duur in het voetbal** `delaney2018modelling` (Sci Med Football 2018; volledig gelezen). 24 profvoetballers van één A-League-ploeg (4-3-3), 40 wedstrijden, 434 observaties, GPS 10 Hz. Per maat het maximum van voortschrijdende gemiddelden over 1-10 min, per wedstrijd gefit als power law i = c·t^n (r = 0,97-0,98 op log-log).

| Intercept c (piek over 1 min) | Centrale middenv. | Centrale verd. | Spits | Back | Middenv. flank | Vleugelspeler |
|---|---|---|---|---|---|---|
| Relatieve afstand (m/min) | 196 ± 12 | 173 ± 14 | 193 ± 13 | 194 ± 17 | 193 ± 14 | 184 ± 15 |
| High-speed > 5,5 m/s (m/min) | 51 ± 16 | 45 ± 14 | 61 ± 15 | 62 ± 16 | 48 ± 16 | 55 ± 16 |
| AveAcc (m/s²) | 0,79 ± 0,05 | 0,78 ± 0,06 | 0,78 ± 0,06 | 0,86 ± 0,05 | 0,79 ± 0,06 | 0,82 ± 0,06 |
| Metabolic power (W/kg) | 17,8 ± 1,2 | 16,1 ± 1,2 | 17,8 ± 1,3 | 18,3 ± 1,5 | 17,6 ± 1,3 | 17,4 ± 1,5 |

- Hellingen n tussen −0,16 en −0,20 voor alle maten en posities; verschillen tussen posities klein (ES 0,32-0,55): posities verschillen in **hoogte** van de piek, nauwelijks in de **daling**. Centrale verdedigers het laagst in relatieve afstand en metabolic power (ES 0,79-1,84), backs het hoogst in AveAcc (ES 0,67-1,42). `delaney2018modelling`
- De piek over 1 min (~170-200 m/min) ligt veel hoger dan het gemiddelde over een helft (~100-120 m/min) [via delaney2018modelling: Bradley & Noakes (2013)]. Toepassing: de verwachte intensiteit voor een oefening van t minuten, bv. ~132 m/min voor een centrale verdediger over 5 min. `delaney2018modelling`
- Beperkingen: één ploeg, GPS, vensters over de totale tijd (spelonderbrekingen kunnen de daling mee verklaren, volgens de auteurs), geen context, magnitude-based inference; in het voorbeeld ontbreekt een minteken (t^0,17 moet t^−0,17 zijn). `delaney2018modelling`
- Conclusie van de auteurs: drempels zijn ongeschikt voor tijdreeksen; gemiddelde versnelling/vertraging over een periode is stabieler zonder aan gevoeligheid in te boeten. Ze zeggen zelf niets over de validiteit van de maten in een chaotische wedstrijdomgeving. `delaney2018importance`
- Correlatie tussen versnelling en maximale sprintsnelheid r = 0,56-0,87 [via delaney2018importance: o.a. Little & Williams (2005), Vescovi & McGuigan (2008)].

**Belasting schatten uit broadcast tracking** `mortensen2020estimating` (arXiv-preprint 2020; skim). 18 thuiswedstrijden van Chelsea (EPL 2014/15), multicameratracking 10 Hz; broadcast gesimuleerd met een venster van 40 × 40 m rond een cameratraject tussen eventlocaties. Training op 13, test op 5 wedstrijden.

| Metriek (beste model, per deeltraject voorspeld) | RMSPE | CV |
|---|---|---|
| Totale afstand | 183 m | 0,05 |
| High-speed afstand (3,5-5,7 m/s) | 106 m | 0,14 |
| Very high-speed afstand (> 5,7 m/s) | 42,8 m | 0,31 |
| Tijd > 5,7 m/s | 6,4 s | 0,31 |
| Totale versnelling | 1365 m/s² | 0,06 |
| Tijd in versnellingsband > 2,77 m/s² | 20,9 s | 0,13 |

- Spelers zijn 19,7-60% van de tijd buiten beeld (verdedigers 52,5%, aanvallers 43,4%, middenvelders 35,4%); de fout op totale afstand is daardoor het grootst bij verdedigers (216 vs. 160-164 m). `mortensen2020estimating`
- Een eenvoudige schaling (waargenomen metriek × verhouding tijd) is vertekend: spelers bewegen buiten beeld systematisch anders (meer traag). Tijd buiten beeld is de belangrijkste voorspeller; voorspellen per deeltraject en optellen werkt beter dan op wedstrijdniveau. `mortensen2020estimating`
- Alle piek-snelheden (gemiddeld over 1-10 s) vielen binnen het camerabeeld. Ruwe versnellingen gingen tot > 50 m/s² en werden met een kernel afgevlakt. `mortensen2020estimating`
- Beperkingen: gesimuleerde camera en posities in beeld als correct verondersteld; één ploeg, één seizoen; preprint. `mortensen2020estimating`

**Snelheid berekenen uit trackingdata** `wu2023calculation` (IJSSC 2023, short communication; volledig gelezen). Optische tracking uit de Chinese Super League 2019 (10 Hz, coördinaten op 0,1 m) en NFL-GPS (10 Hz).

- Snelheid als centrale differentie ŝ(t) = afstand tussen de posities op t − Δ en t + Δ, gedeeld door 2Δ. Een vaste plaatsfout E geeft een relatieve fout |E|/Δl: kleiner bij hogere snelheid en bij een groter venster (bij 8 m/s en 1 m fout 0,0625 met Δ = 1 vs. 0,016 met Δ = 4). `wu2023calculation`
- Voetbal: met Δ = 1 schommelt de snelheid ~1 m/s per 0,1 s (onrealistisch, door de afronding); Δ = 4 (0,8 s) geeft een plausibel verloop. NFL-GPS: Δ = 1 volstaat voor snelheid, maar versnelling vraagt Δ = 2. Groter venster = gladder maar meer een gemiddelde dan een ogenblikkelijke snelheid. `wu2023calculation`
- Opta berekent topsnelheid als het gemiddelde van de middelste 7 van 15 opeenvolgende frame-snelheden; de auteurs vragen leveranciers hun berekening expliciet te maken. Afvlakfilters noemen ze als toekomstig werk. `wu2023calculation`
- Beperkingen: twee korte voorbeeldtrajecten, geen grondwaarheid, keuze van Δ visueel. `wu2023calculation`

**Situationele variabelen en fysieke prestatie** `lagopenas2012role` (J Hum Kinet 2012, kort overzicht; skim). Stelling: spelers reguleren hun fysieke inspanning naar de eisen van de wedstrijd en de wedstrijdperiode; stand, sterkte van de tegenstander en thuis/uit (en hun interacties) moeten in verklarende modellen. `lagopenas2012role`
- Spelers lopen minder op hoge intensiteit bij een voorsprong dan bij gelijkspel of achterstand; tegen sterkere tegenstanders meer afstand; thuisploegen meer afstand aan lage intensiteit; bij een overvolle kalender meestal geen verschil in afstanden. `lagopenas2012role`
- De gesimuleerde afstand boven 23 km/u verschilt tot 31% naargelang stand, sterkte van de tegenstander en thuis/uit (bv. 295 m thuis bij achterstand tegen een zwakke ploeg vs. 189 m uit bij voorsprong tegen een sterke ploeg) [via lagopenas2012role: Lago et al. (2010)].

**KPI's normaliseren voor balbezit** `phatak2022context` (Scientific Reports 2022; skim). Seizoensstatistieken per ploeg (FBref/StatsBomb) uit de top-5-competities, 2017/18 tot 2020/21; uitkomst xGA.

| Model | R² kruisvalidatie |
|---|---|
| Lineair: blocks + genormaliseerde blocks | 51,5 ± 12,1% (blocks +10,98 xGA per SD, genormaliseerd −4,01) |
| Lineair: tackles + interceptions + genormaliseerd | 39,7 ± 12,2% (+10,09 vs. −5,52 xGA per SD) |
| GBM ruw / genormaliseerd / beide / ruw + balbezit | 49,9 ± 7,3% / 37,2 ± 4,1% / 57,8 ± 2,4% / 57,0 ± 2,6% |

- Na normalisatie voor tijd zonder bal keert het teken om: in absolute aantallen lijken meer defensieve acties slecht (zwakkere ploegen verdedigen meer), per tijd zonder bal goed. `phatak2022context`
- De auteurs stellen normalisatie op wedstrijd- en spelerniveau voor, en met positiedata zelfs per mogelijke actie (bv. tackles per kans op een tackle). `phatak2022context`
- Beperkingen: ploeg-seizoensniveau (Simpson's paradox), twee KPI's, seizoensgemiddelde balbezit, aantal observaties niet gerapporteerd, kleine inconsistenties tussen tekst en tabellen. `phatak2022context`

**Variabiliteit van high-speed running van wedstrijd tot wedstrijd** `carling2016match` (J Sports Sci 2016, gelezen als manuscript; skim). Eén Ligue 1-ploeg (2012/13), AMISCO; 12 spelers met ≥ 10 volledige wedstrijden op dezelfde positie in hetzelfde systeem (207 observaties). Maximale aerobe snelheid (MAS) per speler uit een loopbandtest.

| Metriek | CV over wedstrijden (alle spelers) |
|---|---|
| Totale high-speed running ≥ 19,8 km/u | 19,8% (95%-BI 17,1-22,5; per speler 11,0-25,7%) |
| High-speed running 19,8-25,2 km/u / sprint > 25,2 km/u | 18,1% / 37,1% |
| THSR met / zonder balbezit van de ploeg / in eigen balbezit | 31,5% / 26,1% / 60,1% |
| Piek-5-min THSR | 23,9% |
| Afstand ≥ 80% MAS / > 100% MAS | 11,8% / 17,0% |
| Daling tussen helften: THSR / ≥ 80% MAS | 37,1% / 20,9% |
| Daling na de piek-5-min: THSR / ≥ 80% MAS | 134-143% / ~50% |

- Grote verschillen tussen spelers op dezelfde positie (drie backs: 11,0, 17,4 en 21,4%); waarden uit grote studies over een competitie gelden niet zomaar voor één club. `carling2016match`
- Metrieken relatief t.o.v. de eigen aerobe capaciteit zijn duidelijk stabieler dan vaste drempels; volgens de auteurs mogelijk omdat spelers hun inspanning binnen hun fysiologische grenzen reguleren. Correctie voor effectieve speeltijd veranderde de CV nauwelijks (19,8 vs. 20,0%). `carling2016match`
- Beperkingen: één ploeg, 12 spelers, context (stand, tegenstander) niet meegenomen, MAS één keer gemeten. `carling2016match`

**Meta-analytics: metrieken zelf evalueren** `franks2016meta` (JQAS 2016; skim). NBA (> 70 metrieken, seizoenen vanaf 2000; 5182 speler-seizoenen met ≥ 250 min) en NHL (40 metrieken, 4291 speler-seizoenen). Drie meta-metrieken (discriminatie, stabiliteit, onafhankelijkheid), onzekerheid via bootstrap over wedstrijden.

- Metrieken die sterk aan positie gekoppeld zijn (rebounds, blocks, assists) zijn zeer discriminerend en stabiel; vrijeworppercentage is weinig discriminerend binnen een seizoen maar zeer stabiel; driepuntspercentage is het minst stabiel en discriminerend (meer dan 50% van de verschillen tussen spelers is toeval). `franks2016meta`
- Totalen (afhankelijk van gespeelde minuten) zijn discriminerender maar minder stabiel dan metrieken per minuut of per wedstrijd, o.a. door blessures. De twee soorten dienen verschillende beslissingen (attributie vs. aanwerving). `franks2016meta`
- Veel redundantie tussen metrieken; steals (NBA, I ≈ 0,40) en takeaways (NHL, slechts 27% verklaard door de rest) voegen het meest nieuwe informatie toe. Plus/minus is in het ijshockey niet discriminerend door de weinige doelpunten. `franks2016meta`
- Empirische-Bayes-shrinkage van driepuntsvaardigheid verbetert zowel stabiliteit als discriminatie. `franks2016meta`
- Beperkingen: basketbal en ijshockey, geen fysieke metrieken, enkel seizoensniveau. `franks2016meta`

### Topic C: Fysieke profilering en rolclustering
*Nog geen bron clustert **fysieke** profielen. Wel rolclustering op eventposities (PlayeRank), formatie- en rolbepaling uit tracking (`shaw2019dynamic`, `narizuka2018clustering`) en een manuele gespecialiseerde rolindeling (`ju2023contextualised`, topic A).* In de review van ML in het profvoetbal komen unsupervised methoden (k-means, EM, PCA, DBSCAN) even vaak voor als supervised classificatie (Fig. 2, afgelezen: 14 supervised classificatie, 13 supervised voorspelling, 14 unsupervised clustering, 7 beide), maar steeds voor technisch-tactische patronen (passreeksen, formaties, rollen) `herold2019machine`. Rollen per tijdsvenster uit tracking met minimum-entropiepartitionering, zonder vooraf bepaald model [via herold2019machine: Bialkowski et al. (2014)]. 

**PlayeRank: rolherkenning en prestatierating uit eventdata** `pappalardo2019playerank` (Wyscout; volledig gelezen als arXiv-preprint v3). 31.496.332 events, 19.619 wedstrijden, 18 competities, 4 seizoenen, 21.361 spelers (doelmannen uitgesloten); gemiddeld 1628 events per wedstrijd, ongeveer 57 per speler, 3,45 s tussen events, 48,6% passes.

| Onderdeel | Resultaat |
|---|---|
| Rolherkenning (k-means op zwaartepunten, k = 1-20) | k = 8 rollen, silhouette 0,43, stabiel over initialisaties; delta = 0,1 → 5% hybride centra. Clustering op heatmaps (zoals in het ijshockey) gaf silhouette < 0,2. 10 veldspelers maar 8 rollen: minstens één rol bevat meer dan één speler per ploeg |
| Rolverdeling | centrale aanvaller 18,06% van de prestaties (19,49% van de spelers), centrale middenvelder 16,45% (15,87%); andere rollen ongeveer 10-12% |
| Featuregewichten (lineaire SVM, winst vs. geen winst, 76 features) | AUC 0,89, F1 0,81, accuracy 0,82 (baselines AUC 0,50); belangrijkst: assists, key passes, accurate schoten; rode/gele kaarten sterk negatief |
| Gewichten per competitie | gem. NRMSE ongeveer 6%, 16 van 18 < 7%; EK 2016 17%, WK 2018 20% (weinig wedstrijden, nationale ploegen); per rol 8-15% |
| Verdeling ratings | gem. 0,39, sd 0,05; ongeveer 93,6% binnen gem. ± 2 sd; uitzonderlijke prestaties ongeveer 5%; 11% van de spelers haalt er minstens één; sterkere spelers zijn variabeler (r = 0,61 tussen gemiddelde en sd) |
| Validatie met 3 scouts (211 paren, 202 spelers; 8% weggelaten zonder meerderheid) | overeenkomst 68% (meerderheid) en 74% (unaniem); bij rangverschil ≤ 10: 59%/61%, bij ≥ 20: 86%/91%. Scouts zelf unaniem in 58% ([1,10]) tot 71% ([21,∞]) |
| Vergelijking | tot 16% (relatief) / 13% (absoluut) beter dan Pass Shot Value, 30% / 21% beter dan Flow Centrality |
| Versatiliteit | Sergi Roberto 0,45 (alle 8 rollen), Neymar 0,016 (bijna altijd linksvoor) |

- Een speler komt in de ranking van een rol als hij die rol in minstens 40% van zijn wedstrijden speelt (max. twee rollen). De verdeling van ratings verschilt per rol, wat volgens de auteurs rolgebaseerde rankings rechtvaardigt. `pappalardo2019playerank`
- Beperkingen volgens de auteurs: eventdata bevat geen acties zonder bal (pressing, ruimte creëren); uitbreiding met tracking- en GPS-data en fysiologische features is mogelijk en voorgesteld. `pappalardo2019playerank`

Methoden om de stabiliteit van profielen te testen (split-half, opeenvolgende seizoenen, nearest-neighbour) staan onder topic B `davis2024methodology`. Indirect: bij veel gecorreleerde variabelen zijn regressiegewichten geen goede maat voor belang; gebruik relatief belang (dominance analysis) `peringa2025uniform` of datareductie zoals PCA `houtmeyers2021managing`.

**Formaties dynamisch meten en classificeren** `shaw2019dynamic` (Barça Sports Analytics Summit 2019; volledig gelezen). 180 wedstrijden uit één seizoen van een niet genoemde topcompetitie, tracking 25 Hz; trainingsset 100 wedstrijden (3976 formatieobservaties), testset 80 wedstrijden.

- Formatie per venster van 2 min balbezit (balbezitten < 5 s weggelaten, venster afgesloten bij een wissel), in en uit balbezit apart: gemiddelde vectoren tussen elk paar spelers, opgebouwd vanaf de speler in het dichtste deel van de ploeg; zo hangt de positie van een speler enkel af van zijn buren en niet van het zwaartepunt van de hele ploeg. Ongeveer 10 observaties in en 10 uit balbezit per ploeg per wedstrijd. `shaw2019dynamic`
- Afstand tussen twee formaties: som van de Wasserstein-afstanden tussen de spelers (elk een bivariate normale verdeling) na optimale koppeling (Kuhn-Munkres), met een schaalfactor k zodat een compacte en een uitgerekte 4-4-2 als dezelfde vorm gelden. Ward-clustering geeft **20 formatiesjablonen**; nieuwe observaties krijgen het meest waarschijnlijke sjabloon (Bayesiaanse modelselectie) en elke speler een rol in dat sjabloon. `shaw2019dynamic`
- De clusters scheiden verdedigende en aanvallende formaties duidelijk (bv. 4-4-2 en 4-1-4-1 vooral zonder bal; 3-4-3/3-5-2-varianten en formaties met in feite twee verdedigers vooral met bal), en de koppelingen tussen beide zijn consistent (bv. een 4-3-3 zonder bal gaat over in twee verschillende aanvallende vormen). In aanval beslaat de ploeg ongeveer twee keer de oppervlakte van in verdediging. `shaw2019dynamic`
- Toepassingen: tactische samenvattingen per wedstrijd (formatiewissels, bv. 3-4-3 → 4-3-3 bij de rust; een coach deed dat in meer dan een kwart van zijn wedstrijden), effect van een wissel op de kansen van de tegenstander, en volgens de auteurs combinatie met pitch control om zwaktes van formaties te vinden en uitbreiding met snelheden voor mandekking en pressing. `shaw2019dynamic`
- Beperkingen: geen kwantitatieve validatie of nauwkeurigheid op de testset gerapporteerd; aantal clusters niet onderbouwd; competitie niet genoemd; jaartal niet in de PDF; geen code. `shaw2019dynamic`

**Formaties clusteren met Delaunay-netwerken** `narizuka2018clustering` (arXiv-preprint, gelezen als v2 2019; skim). J1 League 2016 (tweede fase): 45 wedstrijden van 18 ploegen, tracking 25 Hz; enkel eerste helften zonder wissels.

- Formatie = adjacentiematrix van de Delaunay-triangulatie van de 10 veldspelers (genormaliseerd t.o.v. zwaartepunt en spreiding); Ward-clustering van die matrices per seconde, aantal clusters gekozen waar de dendrogramhoogte sterk stijgt. Over wedstrijden heen wordt eerst manueel een van vijf gemiddelde formaties (442, 4141, 433, 541, 343) en per speler een rolnummer toegekend; daarna wordt binnen die formatie geclusterd (notatie bv. '442-C1'). `narizuka2018clustering`
- Clusters binnen een gemiddelde formatie verschillen vooral door spelers die van positie wisselen; met meer clusters verschijnen aparte patronen voor aanval en verdediging. Het transitienetwerk van één ploeg (Sendai) toont twee gemeenschappen die zelden in elkaar overgaan, consistent over vijf wedstrijden. `narizuka2018clustering`
- Beperkingen: manuele indeling, enkel eerste helften, één uitgewerkte ploeg, geen validatie; het Delaunay-netwerk bevat geen tegenstanders (de auteurs stellen die uitbreiding zelf voor). `narizuka2018clustering`

### Topic D: Matchups en mismatches
*Nog geen bron die een fysieke mismatch zelf definieert en meet* (`groom2026machine` neemt lengte en gewicht op om fysieke mismatches te vatten, maar rapporteert hun effect niet). De bouwstenen bestaan wel: wie tegenover wie staat (`groom2026machine`, `llana2020right`, `shaw2019dynamic`), wie een plek het eerst bereikt (`spearman2017physics`, `martens2021space`, `wu2023new`, `dick2022receive`) en capaciteit per speler (`morin2021individual`, `alonsocallejo2022effect`). Beschikbare tooling: pitch control, pressure, Voronoi-ruimte en *Dangerous Accessible Space* zijn geïmplementeerd in DataBallPy. `oonk2026databallpy`
- In een prescriptief systeem op RBFA-data gebruikt `pintelon2026aigestuurde` Spearman-pitch control met **voor elke speler dezelfde** vmax = 5,0 m/s en reactietijd 0,7 s. De auteur noemt dat een gekende beperking: een snelle aanvaller en een trage verdediger worden identiek gemodelleerd, wat tot foute TTI-schattingen leidt in duels waar het snelheidsverschil beslist. Voorstel: topsnelheid, maximale versnelling en vermoeidheidsverloop per speler uit tracking afleiden en in de TTI invullen [via pintelon2026aigestuurde: Vermeulen (2025)].
- Looplijnadvies (*AI-Advised Movement*): per aanvaller 32 kandidaatposities in een polaire grid, bereikbaar met v = max(huidige snelheid, 2,0 m/s) in de tijd dat de bal onderweg is; gefilterd op veldgrenzen, fysieke haalbaarheid (≤ 1,05 × v × T), 2 m afstand tot ploegmaats, buitenspel en ≥ 0,5 m progressie. Looptempo vertaald naar labels: ≥ 5,5 m/s *full sprint*, ≥ 3,5 m/s *sharp run*. `pintelon2026aigestuurde`
- Passmodellen gebruiken een bewegingsmodel om te bepalen hoe snel een speler een punt bereikt (dominant regions, "fysiologische attributen") [via herold2019machine: Horton et al. (2015), Gudmundsson & Wolle (2014)]. Ghosting vergelijkt de werkelijke verdedigende posities met een geleerde gemiddelde ploeg [via herold2019machine: Le et al. (2017)]. Geen van beide definieert een fysieke mismatch. `herold2019machine`
- Linies operationeel gedefinieerd als *dynamic pressure lines*: complete-linkage clustering (k = 3) op de lengteas per moment; een actie breekt een linie als ze die passeert. Bij de analyse van Liverpools opbouw (2014/15) wordt de formatie van de tegenstander afgeleid uit het aantal spelers per linie; per formatie (top 5) on- en off-ball voordelen als heatmap t.o.v. het seizoensgemiddelde: tegen 4-3-3 bleef Liverpool het best buiten het blok, 4-2-4 liet ruimte naast de middenvelders, 5-3-2 gaf de meeste voordelen. De keuze hangt volgens de auteurs af van de kwaliteiten van de eigen spelers (bv. luchtsterkte, snelle wingbacks), die zelf niet gemodelleerd worden. `fernandez2021framework`


**Wie dekt wie bij corners (CDHMM)** `groom2026machine` (arXiv-preprint 2026, Universiteit van Birmingham + Nottingham Forest; volledig gelezen). Tracking aan 25 Hz uit vier volledige Premier League-seizoenen (2020/21 t.e.m. 2023/24): 14.678 corners, 13.752 zonder korte corners. Corners: ongeveer 10 per wedstrijd en 11% van alle goals in de Premier League 2024/25 (StatsBomb). Eén CDHMM per verdedigende ploeg en per levering (inswinger/outswinger); 10 veldverdedigers × (10 mandekkingstoestanden + 1 zonetoestand); 10 zones per ploeg en levering; mandekking → zone verboden (op advies van coaches).

| Resultaat | Waarde |
|---|---|
| Zones | inswinger: geconcentreerd bij eerste paal en doelgebied; outswinger: verspreider, tot de rand van de zestien |
| Strakheid mandekking γo | strakker naarmate de aanvaller dichter bij doel komt; outswinger iets strakker over een groter gebied |
| Overgangsgewichten | βm (mandekking houden) smal en rond 0 over ploegen; βz (zone houden) breder en sterk verschillend tussen inswinger en outswinger binnen een ploeg |
| Eerste ontvanger, top-3, analisten (8, 30 corners) | 23,75% ± 4,52% |
| Gecanonicaliseerd GNN vs. TacticAI-herimplementatie | 100% data: 48,07% vs. 47,43% (p = 0,0088); 75%: 47,00% vs. 46,71% (p = 0,0740); 50%: 44,81% vs. 45,22% (p = 0,2472); origineel TacticAI-artikel ~75% |
| GCA inswinger vs. outswinger | Cohen's d < 0,11 voor alle |K| ≤ 4; maar andere vorm (|K| = 1: p_KS = 1,24 × 10⁻⁴³, p_MWU = 8,96 × 10⁻¹⁷); outswingers: grotere spreiding |
| GCA vs. complexiteit | spreiding en IQR van GCA groeien met het aantal haalbare aanvallers |K| (1 → 5) |

- Bij snellere verdedigers kent het model lagere kansen op 'mandekking houden' toe aan posities achter de aanvaller en hogere aan posities in lijn met zijn baan: relatieve beweging bepaalt of een duel blijft bestaan. `groom2026machine`
- Spelersprofielen (spelers met ≥ 20 corners) in kwadranten: aanvallers op attention × evasion (tegelijk veel gedekt én veel afstand winnen = hoogste dreiging), verdedigers op switch rate × effectief aantal begintoewijzingen; verdedigers met veel verschillende begintoewijzingen maar weinig wissels werden door coaches herkend als zonespelers. `groom2026machine`
- Gevoeligheid bij hertraining (2023/24, chronologisch +10 corners per stap, 10 seeds): zones en βm/βz stabiliseren met meer data (met af en toe uitschieters), βs blijft variabel omdat wissels zeldzaam zijn; de auteurs stellen hiërarchische priors over ploegen voor. `groom2026machine`
- Beperkingen volgens de auteurs: geen 'niet-betrokken'-toestand, geometrische verblijfsduren, snelheden niet in de emissie, symmetrische Gaussische zones, enkel corners (open spel vraagt andere emissies), ESO gebruikt toekomstige frames, ghost = strikte mandekking (geen globaal optimum); geen code of data. `groom2026machine`


**Druk kwantificeren en visueel analyseren** `andrienko2017visual` (DMKD 2017; enkel abstract, gelezen als ingediend manuscript): computationele aanpak om drukrelaties van verdedigers op de bal en tegenstanders te detecteren en te kwantificeren, met visuele analyse en een interactief *time mask* om situaties te selecteren (balbezit, afstand tot doel, tijd sinds balverlies, densiteit ...); toegepast op Bundesligawedstrijden met actieve pressing. Resultaten en validatie nog niet gelezen.

**Fysica-gebaseerd passmodel en pitch control** `spearman2017physics` (MIT Sloan Sports Analytics Conference 2017; skim). 38 Premier League-wedstrijden van Crystal Palace (2015/16), tracking 25 fps + events; 11 wedstrijden training (5404 passes), 12 test (5471 passes). Elke pass is een Bernoulli-experiment; de ontvanger is de volgende speler met een gecontroleerde aanraking.

| Analyse | Resultaat |
|---|---|
| Gefitte parameters (maximum likelihood) | σ = 0,45 ± 0,01 (stat) ± 0,04 (syst) s; λ = 4,30 ± 0,28 (stat) ± 1,1 (syst) s⁻¹ |
| Juiste ploeg (test) | 80,5% (81,9% met drempel 0,27) |
| Juiste ontvanger (test) | 67,9% |
| Gemiddelde voorspelde vs. werkelijke slaagkans | 67,9% vs. 78,9% (model onderschat) |
| Totale receiving efficiency per positie | verdedigers 1,06; middenvelders 1,03; aanvallers 0,91; keepers 0,65 |
| Interception efficiency | verdedigers 1,13; middenvelders 0,57; aanvallers 0,23 |
| Per ploeg (20 ploegen): receiving efficiency ↔ schoten / passes in laatste derde | r = 0,64 / 0,70 |
| Pass value ↔ schoten / passes in laatste derde | r = 0,63 / 0,83 |
| Corners: pitch control verdediging binnen 5 m van doel | 0,79 (goal) vs. 0,82 (gered schot) |

- De TTI volgt uit een bewegingsvergelijking met maximale snelheid en maximale versnelling, vertrekkend van de huidige snelheid; σ vangt volgens de auteurs effecten op die ze niet modelleren, 'such as differing speeds, reaction times, and effort levels of the players'. De waarden van vmax en amax worden niet gerapporteerd en zijn voor alle spelers gelijk. `spearman2017physics`
- Fenomenen zoals het effect van druk op het ontvangen van een pass volgen vanzelf uit het model; de pitch control function is de passkans voor een stilliggende bal op elk punt, per speler of per ploeg, en een uitbreiding van Voronoi-diagrammen omdat ze snelheid en controletijd meeneemt. `spearman2017physics`
- Beperkingen: één ploeg in één seizoen; geen Magnus-kracht en geen rolwrijving; onderschatting van de slaagkans (o.a. door spelerstendensen en strategie, volgens de auteurs); correlaties per ploeg zonder toets; hypothetische passes enkel als voorbeeld; geen code. `spearman2017physics`

**Pitch control met een intuïtief bewegingsmodel** `wu2023new` (manuscript, jaar en venue onbekend; enkel abstract): pitch control bepaald door de tijd die bal en spelers nodig hebben om een plek te bereiken, rekening houdend met huidige snelheid, versnelling en maximale snelheid; parameters om spelerspecifieke maximale snelheden en versnellingen in te voeren. Validatie: de ploeg met controle volgens het diagram was in 91% van 5887 passes de werkelijke ontvanger.

**Pressing Intensity** `bekkers2025pressing` (arXiv-preprint 2025; enkel abstract): een probabilistische drukmaat per frame die posities, snelheden, looprichting en reactietijd combineert via de time-to-intercept uit Spearmans pitch control, zodat zichtbaar wordt hoe elke beweging druk zet; bedoeld om pressingsituaties te herkennen en afgeleide metrieken te berekenen; open source in het Python-pakket unravelsports. Geen empirische evaluatie beschreven.

**Counterpressing automatisch detecteren** `bauer2021data` (DMKD 2021; skim). Bundesliga, TRACAB 25 Hz + officiële events + live balbezit/balstatus. Labels voor 11.108 balverliezen uit 97 wedstrijden (eerste 11 speeldagen 2018/19, thuisploeg), waarvan 3196 (28,77%) counterpressing; toepassing op 4118 wedstrijden.

| Analyse | Resultaat |
|---|---|
| Detectie (testset) | XGBoost AUC 0,874 (F1 0,67); met class balancer recall 0,80; logistische regressie 0,841; random forest 0,867; naïeve regel 0,602; Andrienko-drukregel 0,568 |
| Betrouwbaarheid tussen labelaars (3 studenten, 20 wedstrijden) | 82,01% |
| Geslaagde counterpressing (herovering ≤ 5 s), binnen 20 s | goals 0,75% voor / 0,25% tegen; schoten 6,27% voor / 1,76% tegen |
| Mislukte counterpressing, binnen 20 s | goals 0,16% voor / 1,02% tegen; schoten 1,83% voor / 6,7% tegen |
| Correlatie met eindrangschikking | aandeel geslaagde counterpressings r = −0,44; schotbalans −0,36; doelbalans −0,42 |
| Numerieke meerderheid binnen 10 m van de bal | herovering binnen 5 s 36,2% vs. 30,2% (109.852 counterpressings) |

- Belangrijkste features (SHAP): individuele balbezittijd, **snelheid van de heroverende ploeg 2 s na balverlies**, aantal tegenstanders achter de bal (vanaf 4 positief), lokale stretch index van de tegenstander. Ongeveer 62,5% van de balverliezen is noch counterpressing noch terugvallen (vaak ongecontroleerd). `bauer2021data`
- Aandachtspunt: het abstract spreekt van meer dan 20.000 gelabelde transities, de methode van 11.108; citeer de cijfers uit de methode. `bauer2021data`

**Pitch control met bewegingsmodellen per speler** `martens2021space` (Frontiers 2021; skim). 54 Bundesligawedstrijden 2017/18 (25 fps, DFL). Vergelijkt de Gaussische pitch control van Fernández & Bornn (2018) (basismodel) met pitch control op basis van een datagedreven bewegingsmodel per speler (Brefeld et al., 2019); tijdshorizon afgeleid uit de passafstand (25.663 passes).

| Analyse | Resultaat |
|---|---|
| Pitch control op de plek van een doelpunt (voorbeeld) | 0,57 (datagedreven) vs. −0,21 (basismodel) |
| Laatste pass vóór een schot (289 balbezitten) | positieve pitch control op de bestemming in bijna 75% met het datagedreven model; basismodel niet informatief |
| Voorspellen of een balbezit in een schot eindigt (5277 balbezitten, 5,5% positief; lineaire SVM, 1000× 80/20) | met enkel pitch control geen significant verschil; met space quality is het datagedreven model significant beter (AUC enkel in figuur) |
| SGrec ↔ npxG per 90 (98 spelers, 30 wedstrijden) | r = 0,66 (BI 0,54-0,76); zonder 4 uitschieters ook 0,66 |
| SGpas ↔ xA per 90 | r = 0,21 (BI 0,02-0,40) |
| Marktwaarde (OLS log-log, team als fixed effect) | +10% SGtotal ↔ +6,5% marktwaarde (p = 0,013); SGrec 0,35 (p = 0,029); SGpas 0,94 (p = 0,035, enkel middenvelders) |

- De invloedszones van het basismodel zijn veel groter en bedekken een groot deel van het veld (ook achter een speler die vooruit loopt); datagedreven zones zijn kleiner, vooral dicht bij de bal. Het basismodel negeert individuele bewegingscapaciteiten (wendbaarheid, versnelling) en gebruikt één vmax voor alle spelers. `martens2021space`
- Beperkingen: bewegingsmodellen per speler vragen veel historische data (hoeveel wordt niet besproken); verschillen tussen spelers in die modellen worden niet getoond of gevalideerd; tijdshorizon enkel uit de passafstand; evaluatie via proxies (schot, xG, marktwaarde); geen code. `martens2021space`


**Availability: wie kan de pass ontvangen?** `dick2022receive` (DMKD 2022; skim). 58 Bundesligawedstrijden 2017/18 (TRACAB 25 Hz): 38.851 passes, slaagkans 0,86; test op 4 wedstrijden. Geleerd balmodel + bewegingsmodel (GRMDN) vs. een fysicamodel (Peralta Alguacil et al., 2020).

| Analyse | Resultaat |
|---|---|
| Bereikbaarheid echte ontvanger / niet-betrokken tegenstanders | 0,850 / 0,202 (fysicamodel 0,772 / 0,100); AUC 0,913 vs. 0,892 |
| Balmodel: duur en maximale hoogte van een pass | 1,135 s en 0,51 m (waargenomen 1,128 s en 0,52 m; fysicamodel 0,947 s en 0,36 m) |
| Uitkomst van een pass voorspellen | AUC 0,886 (fysicamodel en hybride 0,879) |
| Availability geslaagde vs. onderschepte passes | 0,884 vs. 0,572; AUC 0,870; gemiddelde Availability 0,84 vs. slaagkans 0,86 |
| Coaches (4 coaches, 60 situaties, schaal −2 tot +2) | correlatie model-coach 0,64-0,77, coach-coach 0,74-0,84; uitkomst voorspellen: model AUC 0,889 vs. coaches 0,729-0,826 |

- Availability is goed gekalibreerd boven 0,5; daaronder ligt de werkelijke slaagkans hoger, vooral door fouten in de geregistreerde balpositie en weinig data. Zonder druk op de passer overschat het model de slaagkans dicht bij het doel van de tegenstander en onderschat het die dicht bij het eigen doel. `dick2022receive`
- Availability daalt snel vlak vóór de pass (tegenstanders lezen de lichaamshouding van de passer), sterker bij mislukte passes. `dick2022receive`
- Het bewegingsmodel beschrijft 'the average player' in die situatie; vaardigheidsparameters (3°, 6°, 2 m/s) en bereikbare hoogte (1,9 m) zijn gelijk voor iedereen. De auteurs noemen individuele waarden (lengte, atletische en sprongvaardigheid) als uitbreiding. `dick2022receive`


**TacticAI** `wang2024tacticai` (Nature Communications 2024; skim). 7176 corners uit de Premier League 2020-2021 (80/20), tracking 25 fps; elke corner als graaf van 22 spelers (positie, snelheid, lengte, gewicht).

| Taak | Resultaat |
|---|---|
| Eerste ontvanger (top-3) | 0,782 ± 0,039 |
| Schot | rechtstreeks F1 0,52; via ontvanger 0,68; met geometric deep learning 0,71 |
| Echt vs. gegenereerd onderscheiden | classifier F1 0,53 (toeval); experts F1 0,60 (0,54-0,65) |
| Experts: ontvangers in top-3 | 0,79 ± 0,18; experts verschillen onderling (drie clusters) |
| Experts: gelijkaardige corners opzoeken | recall 0,59 vs. 0,36 voor de baseline; experts het eens |
| Experts: nut van aanpassingen | gemiddeld 0,7 ± 0,1 (schaal −1 tot +1); 45 van 50 situaties (90%) gunstig; significant positief voor elke expert |

- Expertstudie met 5 experts van Liverpool FC (3 data scientists, 1 videoanalist, 1 assistent-coach), vier taken, 50 situaties per taak, toetsen per expert en tussen experts. `wang2024tacticai`
- Beperkingen: enkel corners en het moment van de trap; aanpassingen voor één ploeg; geen expliciete onzekerheid; enkel hoogwaardige tracking (broadcast tracking zou meer, maar ruisere data geven); experts van de partnerclub. Een latere herimplementatie haalt top-3 ~47% i.p.v. ~78% `groom2026machine`. `wang2024tacticai`

**Off-ball voordelen en passes in de rug** `llana2020right` (MIT Sloan Sports Analytics Conference 2020, FC Barcelona; skim). 65 wedstrijden van FC Barcelona (La Liga en Champions League, 2018/19 en 2019/20), event + tracking aan 25 fps (FootoVision, Metrica Sports); 46.780 passes met de actie van de ontvanger; EPV-model van Fernández, Bornn & Cervone (2019).

| Analyse | Resultaat |
|---|---|
| Off-ball advantage (XGBoost, 2000 bomen, lr 0,01, diepte 4; 10-fold CV, 70/30) | kalibratieplot dicht bij de diagonaal (legende: train 0,554, test 0,578, maat niet benoemd); ROC-curve getoond, geen AUC |
| Messi vs. Coutinho (progressiefase, t.o.v. linies en blok) | Messi: vooral tussen middelste en laatste linie, centraal in het blok (hoewel rechtsbuiten); Coutinho: iets minder, minder centraal |
| Spitsen na ontvangst | gelijke potentiële EPV added; Messi's verdeling van gerealiseerde EPV added ligt hoger (geen toets) |
| Passes in de rug van middenvelders, dichtste centrale verdediger (ploeg A, 3 wedstr., twee centrale MF) | linker CV: 14 achter linker MF, 7 achter rechter; rechter CV: 13 achter rechter, 9 achter linker |
| Idem, ploeg B (4 wedstr., één verdedigende MF) | rechter CV 10, linker CV 3 |
| Aantal passes in de rug (TOT-FCB, INT-FCB) | aanvallers het vaakst, dan middenvelders, dan verdedigers |
| Gemiddelde effective value added per verdediger | Tottenham: hoogst achter de backs Trippier en Davies; Inter compacter, enkel Barella twee keer met hoge waarde |

- Elke ruimte wordt in open spel aan één verdediger toegewezen via de dynamische formatie en een Voronoi-diagram; statische zones (vaste opstelling) en gemiddelde posities zijn volgens de auteurs te grof omdat het blok beweegt en rollen wisselen. `llana2020right`
- De auteurs stellen 'passes in de rug' expliciet voor om **spelersprofielen** van verdedigers te maken (verlaten ze hun zone, worden ze makkelijk overspeeld?) en om automatisch videoclips te knippen voor coaches. `llana2020right`
- Uit de positie van de verdediger volgt niet automatisch een fout: veel passes in de rug met een lage effective value added wijzen op een bewuste strategie (druk zetten), een hoge waarde op een zwakke plek in het systeem. `llana2020right`
- Beperkingen: één ploeg, casestudies zonder toetsen of onzekerheid, geen AUC, zonetoewijzing en 'in de rug' niet gevalideerd, geen fysieke kenmerken, geen code. `llana2020right`

### Topic E: Link met wedstrijduitkomst
Zie het xG-resultaat onder topic B: de kwaliteit van de koppeling tussen event en tracking beïnvloedt rechtstreeks de kwaliteit van uitkomstmodellen. `oonk2026databallpy`

**xG op gesynchroniseerde tracking + events** `anzer2021goal` (Frontiers 2021; skim). 105.627 schoten uit Bundesliga en 2. Bundesliga (2013/14-2019/20), TRACAB 25 Hz; drie submodellen (81.462 voetschoten open spel, 18.748 kopballen, 5417 directe vrije trappen); split 60/20/20 per wedstrijd.

| Onderdeel | Resultaat |
|---|---|
| Synchronisatie (219 manueel gelabelde schoten) | 0,23 (±0,49) s afwijking vs. 1,82 (±4,06) s voor ruwe eventtijdstempels; 95,9% binnen 0,3 s vs. 28,8%; 3,4% van alle schoten niet synchroniseerbaar |
| XGBoost gecombineerd | AUC 0,823, RPS 0,197 (voet 0,825; kop 0,813; vrije trap 0,830) |
| Vergelijking | logistische regressie AUC 0,807; enkel eventfeatures 0,772; manueel kanslabel 0,688 |
| Gemiddelde fout | 0,0928 vs. 0,1439 bij Lucey et al. (2014) |
| Kalibratie (54 wedstrijden 2020/21, 1357 schoten) | 150 goals vs. 151,6 voorspeld |
| Wedstrijdniveau | winnaar had meer xG in 73,3% van de niet-gelijke wedstrijden (meer schoten: 56,2%) |
| Expertvalidatie | coaches klasseren wedstrijden als (on)verdiend: > 85% overeenkomst met het model (102 wedstrijden, 293 goals) |

- Belangrijkste features (SHAP): afstand en hoek tot doel, afstand doelman-doel, daarna de maximale individuele druk t.o.v. de verwachte druk op die plek; het effect van verdedigers in de schotlijn daalt bijna lineair van 0 tot 4 verdedigers. `anzer2021goal`
- Aandachtspunt: de auteurs noemen RPS 0,197 het beste resultaat, maar in hun eigen tabel haalt AdaBoost 0,076 en lager is bij RPS doorgaans beter; precision/recall bij een drempel van 0,5 zegt weinig voor xG. Citeer de AUC en de kalibratiecheck, niet de RPS-claim. `anzer2021goal`
- Beperkingen volgens de auteurs: balhoogte wordt slecht getrackt (vooral bij kopballen), kansen zonder schot ontbreken (0,93 per wedstrijd); voor het kopbalmodel stellen ze lengte en sprongcapaciteit als extra features voor. `anzer2021goal`

**In-game winstkans** `robberechts2021bayesian` (KDD '21; skim). Eventdata (WhoScored) en Elo-ratings van de top-5-competities: training 2011/12-2017/18 (12.758 wedstrijden), test 2018/19 (1826 wedstrijden); 46% thuiswinst, 25% gelijk, 29% uitwinst.

| Model | ECE eerste helft | ECE tweede helft | ECE laatste 10% | ECE overall |
|---|---|---|---|---|
| Logistische regressie | 0,031 | 0,069 | 0,174 | 0,023 |
| Meerdere logistische regressies | 0,023 | 0,067 | 0,170 | 0,027 |
| Random forest | 0,051 | 0,013 | 0,101 | 0,024 |
| **Bayesiaans model** | **0,012** | **0,013** | **0,002** | **0,011** |

- Gemiddelde RPS: enkel scoreverschil en tijd 0,1571; + Elo-verschil 0,1448; + contextfeatures 0,1338. Ploegsterkte helpt vooral vroeg, context zodra de wedstrijd loopt; op het einde volstaat het scoreverschil bijna. Real-time versie zonder detailfeatures: RPS 0,138. `robberechts2021bayesian`
- Meer duels winnen heeft een **negatief** effect op de winstkans, tegen de intuïtie in (de auteurs melden dat dit al eerder werd opgemerkt). `robberechts2021bayesian`
- Toegevoegde tijd geschat met een random forest: MAE 46,2 s (eerste helft) en 59,4 s (tweede helft). `robberechts2021bayesian`

**Evaluatie van indicatoren en modellen** `davis2024methodology`:
- Een indicator moet (1) nieuwe inzichten geven, (2) gebaseerd zijn op domeinkennis zodat niet-ML-experts ze begrijpen, en (3) vertrouwd worden door experts (o.a. robuust, niet wild fluctuerend).
- Vijf manieren om een indicator te evalueren: correlatie met bestaande succesindicatoren (afgeraden als doel: marktwaarde en transferprijs bevatten ook commerciële waarde en contractduur, speeltijd is niet altijd op verdienste), face validity, een voorspelling vooraf publiceren, expertvalidatie (ook bruikbaarheid: tijdwinst, correcte interpretatie) en betrouwbaarheid.
- Verificatie met Veritas: van 200 gegenereerde schoten buiten de zestien met de hoogste xG lag een cluster bij de cornervlag; in die 5 m-zone 11 schoten en 8 goals (72%), een labelfout (zo'n actie wordt enkel als schot gelabeld als ze een goal of redding oplevert). Bij VAEP sprong de scoringskans plots rond minuut 27 bij verder identieke features: tijd moet anders voorgesteld worden.

**Machine learning en aanvalsspel** `herold2019machine` (beschrijvende review, IJSSC 2019; volledig gelezen). Literatuur 1996-2018 over volwassen mannelijke profs; Tabel 1 vat per studie aanpak, algoritmen, reproduceerbaarheid, data en transfer naar de praktijk samen.
- **Eventdata** levert vooral teampatronen en KPI's die succes voorspellen: bv. ranking voorspeld uit passes, schoten, tackles enz. op 6396 wedstrijden en 10 miljoen events, met als conclusie dat tracking de spatiotemporele dynamiek beter zou beschrijven [via herold2019machine: Pappalardo & Cintia (2017)]; scouting van 966 veldspelers in de Championship (2008/09-2009/10) met een neuraal netwerk [via herold2019machine: Barron et al. (2018)]. xG-modellen negeren vaak de positie van de tegenstanders.
- **Trackingdata** levert procesgerichte inzichten: passkwaliteit (85,6% nauwkeurigheid bij 3 klassen, 2932 observaties uit 4 Arsenal-wedstrijden, Cohen's kappa tussen twee experts 0,393 [via herold2019machine: Horton et al. (2015)]; 90,2% overeenkomst met een menselijke observator [via herold2019machine: Chawla et al. (2017)]), xG uit de 10 s voor een schot [via herold2019machine: Lucey et al. (2014)], *dangerous passes* met > 6% kans op een schot binnen 10 s [via herold2019machine: Power et al. (2017)], OBSO [via herold2019machine: Spearman (2018)], verstoring van de verdediging na een pass (D-Def, t0 vs. t0 + 3 s) [via herold2019machine: Goes et al. (2018)], tegenaanvallen automatisch detecteren [via herold2019machine: Hobbs et al. (2018)].
- **Uitdagingen volgens de auteurs:** modellen zijn een black box; het meeste werk komt van informatici met weinig betrokkenheid van sportwetenschappers, analisten of coaches; veel studies voorspellen enkel de uitslag; er is geen leercurve (steeds nieuwe methodes i.p.v. voortbouwen); vroege studies valideerden zelden met een testset en sommige gebruikten maar één of twee wedstrijden. `herold2019machine`
- **Aanbevelingen:** grotere samples, aparte train- en testdata, de methode reproduceerbaar beschrijven (code delen, bv. via GitHub), meer onderzoek naar off-ball bewegingen, en multidisciplinaire teams om resultaten bruikbaar te maken voor coaches. `herold2019machine`

**Prescriptieve passanalyse op RBFA-data** `pintelon2026aigestuurde` (masterproef UGent, niet peer-reviewed, vertrouwelijk; skim). 215.859 open-spelpasses uit 367 interlands (93,8% geslaagd; 21,3% < 10 m, 68,1% 10-30 m, 10,6% > 30 m; gemiddelde pashoek 81,6°, dus vooral zijwaarts/achterwaarts; 72,9% zonder directe druk).

| Model / analyse | Resultaat |
|---|---|
| xG (XGBoost, 11 features; 58.573 StatsBomb-schoten, 11,1% doelpunten) | AUC = 0,817; isotone kalibratie: Brier 0,161 → 0,081 |
| xPass (XGBoost, 23 features, RBFA-passes) | AUC = 0,930 (Anzer & Bauer: 0,955 op ~5× meer Bundesligadata); BSS = 0,370 vs. 0,241 voor hun event-only baseline; kalibratie: Brier 0,090 → 0,035; werkpunt τ = 0,85: TPR 93,0%, TNR 72,9% |
| Feature importance xPass (mean gain) | pasafstand 9,7%, tegenstanders dichter bij doel dan de ontvanger 8,9%, x-positie ontvanger 7,7%; speed window 3,6%, angle window 3,3% |
| DQS, alle open-spelpasses (8 WK-kwalificatiewedstrijden, 3.484 passes, 18 spelers met ≥ 30 passes over ≥ 3 wedstrijden) | van 16,1% (doelman) tot 53,1% (De Ketelaere) |
| DQS, enkel progressieve passes | Saelemaekers 67,0%, Doku 64,0%, Meunier 60,1%, De Cuyper 56,3%, Castagne 50,8%, De Bruyne 50,4% |

- Een ranking op enkel xPass bevoordeelt veilige terugspeelpasses (93% slaagt); daarom combineert de EV slaagkans met dreiging. Filters in de campagneanalyse: onderschepte passes uit, enkel open spel, ΔEV ≥ 0,005. `pintelon2026aigestuurde`
- Beperkingen volgens de auteur: doelmannen en diepe verdedigers scoren structureel laag door instabiele normalisatie bij lage EV, niet door slechte beslissingen; de multiplicatieve xPass-factor straft risicovolle diepe passes (verklaart de relatief lage DQS van De Bruyne); gewichten van de EV-formule (0,15; 0,6/0,4) heuristisch; geen stand, speeltijd, formatie of vermoeidheid; EV van een niet-gespeelde pass is een counterfactual zonder reactie van de tegenstander. `pintelon2026aigestuurde`

**Expected possession value uit tracking** `fernandez2021framework` (Machine Learning 2021; skim). 633 Premier League-wedstrijden (2013/14 en 2014/15, STATS LLC, tracking 10 Hz + event), willekeurig per wedstrijd gesplitst in 379 / 127 / 127; 480.670 passes (79,64% geslaagd), 413.123 balvoeringen van 1 s (90,60%), 13.735 schoten (8,54% goal); gemiddeld 2,8 goals tegenover 1433 acties per wedstrijd. Beloning = uitkomst van het bezit, 0 als de goal meer dan ε = 15 s later valt (gemiddelde bezitsduur); enkel open spel (≥ 5 s na de start van een standaardsituatie).

| Component (testset) | Loss | ECE |
|---|---|---|
| Passslaagkans (SoccerMap, 104×68-oppervlak) | 0,1900 | 0,0047 |
| Balvoering-slaagkans | 0,2803 | 0,0051 |
| EPV geslaagde / mislukte pass | 0,0075 / 0,0085 | 0,0011 / 0,0015 |
| EPV balvoering geslaagd / mislukt | 0,0128 / 0,0072 | 0,0022 / 0,0025 |
| Schot-EPV (xG) | 0,2421 | 0,0095 |
| Actiekeuze (pass/balvoering/schot) | 0,6454 | – |
| **Joint EPV** | **0,0078** | **0,0023** |

- Alle componenten en de samengestelde EPV zijn gekalibreerd; enkel de passmodellen kregen temperature scaling (T = 0,82 en 0,5). Het traagste model voorspelt 899 voorbeelden per seconde, 89× de samplefrequentie: realtime haalbaar. De baseline-xG op OPTA-eventdata (117.948 schoten, XGBoost) haalt log loss 0,2540 en ECE 0,00594. `fernandez2021framework`
- Verdeling van EPV added per actietype: passes die de eerste linie breken liggen meestal in [−0,01; 0,015], die de derde linie breken in [−0,025; 0,05] (gecentreerd rond 0,005); acties zonder druk in [−0,01; 0,01], acties onder druk (pitch control < 0,4) breder en vaker negatief; crosses verliezen het vaakst veel waarde maar geven ook de grootste winsten; lange passes (> 30 m) idem; terugspeelpasses hebben de smalste verdeling, met bijna de helft positief. `fernandez2021framework`
- Paaranalyse "Growing around David Silva" (Manchester City 2014/15): on-ball EPV added, verwachte off-ball EPV added en selectiepercentage per spelerpaar, genormaliseerd per 90 gedeelde minuten. `fernandez2021framework`
- Beperkingen volgens de auteurs: geen speler- of ploegspecifieke features (bv. passvaardigheid, neiging tot schieten), geen stand, tijd of matchbelang, enkel één competitie en oudere data, standaardsituaties niet apart. Spelerspecifieke features zouden de toewijzing van waarde wel moeilijker maken. Geen code; propriëtaire data. `fernandez2021framework`

**VAEP: waarde van spelersacties** `decroos2019actions` (KDD 2019; skim). Wyscout-eventdata van 11.565 competitiewedstrijden (2012/13-2017/18) uit de Engelse, Spaanse, Duitse, Italiaanse, Franse, Nederlandse en Belgische eerste klasse; chronologische split (training op eerdere seizoenen, evaluatie op 2016/17 en 2017/18).

| Kansmodel (CatBoost, alle features) | Brier | ROC AUC |
|---|---|---|
| P(scoren) | 0,01376 | 0,7693 |
| P(tegendoelpunt) | 0,00547 | 0,7313 |
| P(scoren) met enkel locatie + actietype | 0,01549 | 0,7417 |
| P(scoren) met XGBoost / random forest / logistische regressie | 0,01390 / 0,01409 / 0,01601 | 0,7556 / 0,7050 / 0,7231 |

- Slechts 1,5% (0,5%) van de spelsituaties leidt binnen 10 acties tot een doelpunt voor (tegen): sterk onevenwichtige labels, daarom Brier en AUC. `decroos2019actions`
- Top 10 VAEP per 90 min in de Premier League 2017/18 (≥ 900 min): Coutinho 0,899, Salah 0,817, De Bruyne 0,641, Hazard 0,636, Mahrez 0,635 ...; De Bruyne, Hazard en Mahrez staan in geen enkele top 10 voor goals, assists of beide. `decroos2019actions`
- Profielen per actietype (passen, dribbels, voorzetten, schoten) om spelers met een gelijkaardige stijl te vinden; afweging tussen kwaliteit (gemiddelde waarde per actie) en kwantiteit (acties per 90 min). `decroos2019actions`
- Beperkingen volgens de auteurs: enkel balacties (verdedigen gaat vaak over positionering en anticipatie), vergelijking tussen competities en tussen ploegen moeilijk (makkelijker waarde in kleinere competities en met sterke ploegmaats), ratings minder intuïtief voor scouts. `decroos2019actions`

### Topic F: Jeugd, talent en ethiek
Studie bij **18 scouts** van een Nederlandse profclub (gem. 9.5 jaar ervaring), die elk dezelfde **50 centrale verdedigers** beoordelen op 4 cues (FIFA 22-ratings: tackles, interceptions, sprintsnelheid, spelinzicht); criterium = marktwaarde. `peringa2025uniform`

| Parameter | Resultaat (gemiddelde, 95%-BI) | Betekenis |
|---|---|---|
| *Rₛ* | .93 [.92; .94], bereik .86-.95 | Scouts zijn consistent, maar niet perfect |
| *rₐ* | .62 [.56; .67], bereik .39-.74 | Accuraatheid van de scouts |
| *Rₑ* | .77 [.70; .84] | Wat de cues optimaal toelaten (opgeblazen door outlierverwijdering en n = 50) |
| *rₘ* | .68 [.64; .73] | **Voor elke scout** is het eigen model accurater dan de scout zelf |
| Δ *rₘ − rₐ* | .07 [.05; .09], bereik .02-.15 | Inconsistentie voegt ruis toe |
| *C* | −.04 [−.10; .02] | Afwijkingen van het eigen beleid zijn ruis, geen extra inzicht |
| *G* | .88 [.82; .94] | Hoog door gecorreleerde cues, niet door gelijke gewichten |

- *Rₑ* vs. *rₐ*: z = 2.46, p = .02: scouts hadden significant accurater kunnen zijn. *Rₑ* vs. *rₘ*: z = 1.93, p = .05 (niet significant).
- Relatief belang, scouts vs. optimaal: spelinzicht **35% vs. 11%**, interceptions 24% vs. 34%, tackles **23% vs. 44%**, sprintsnelheid 18% vs. 11%. Grote spreiding tussen scouts (sprintsnelheid 3-72%).
- Hoe dichter het beleid van een scout bij de optimale weging ligt, hoe accurater (r = −.96 met het gemiddelde absolute verschil); consistentie hangt samen met accuraatheid (*Rₛ* ↔ *rₐ*: r = .60).
- Uit eerdere literatuur: actuariële combinatie met optimale gewichten verslaat het klinische oordeel; zelfs gelijke of willekeurige gewichten doen het vaak beter, zolang ze consistent toegepast worden [via peringa2025uniform: Dawes & Corrigan (1974); Karelaia & Hogarth (2008); Yu & Kuncel (2020)]. Meta-analyse van 86 Lens Model-studies: r = .56 tussen accuraatheid en consistentie [via peringa2025uniform: Karelaia & Hogarth (2008)].
- Weinig tot geen consensus tussen scouts bij het rangschikken van spelers [via peringa2025uniform: Lüdin et al. (2023)].

**Methodologie van talentidentificatie** `bergkamp2019methodological` (position statement; overzichtstabel van 40 voetbalstudies, 2000-2018, n = 16 tot >20.000, U9 tot volwassen):
- **Criterium:** de meeste studies gebruiken het prestatieniveau of de selectiebeslissing als uitkomst; slechts enkele gebruiken een individuele prestatiemaat (gestructureerde ratings, succesvolle/onsuccesvolle acties in wedstrijden). Analyses zijn dan meestal t-tests/ANOVA op groepsgemiddelden.
- **Fidelity:** effectgroottes van klassieke predictoren (fysiek, fysiologisch, psychologisch) zijn **klein tot matig**. Voetbalspecifieke technische testen discrimineren consistenter, maar ook die missen context: de Loughborough Soccer Passing Test voorspelt passprestatie in een wedstrijd slecht [via bergkamp2019methodological: Serpiello et al. (2016)]. Predictoren op basis van acties in SSG's of wedstrijden (eventdata) onderscheiden elite van sub-elite relatief goed.
- **Range restriction:** in een nationale academie (U14-U16) waren er weinig grote verschillen tussen latere internationals, profs en amateurs; bij U16 onderscheiden enkel maximaal anaeroob vermogen en lengte (matig effect), niet sprint over 10-40 m of verticale sprong [via bergkamp2019methodological: le Gall et al. (2010)]. Sprintvermogen onderscheidt beter bij U14-U16 dan bij U17-U19 (meer fysiek divers, minder voorgeselecteerd).
- **Base rate, rekenvoorbeeld (Taylor-Russell):** 100.000 U12-spelers, 5.000 geselecteerd (selectieratio 5%), validiteit r = .4, base rate 1% → **success ratio 5.3%** (265/5.000), tegenover 1% zonder selectie; **73.5%** (735/1.000) van de geschikte spelers wordt niet geselecteerd; ±95% van de ongeschikte spelers wordt terecht afgewezen.
- Slechts **één** studie in de tabel bekijkt utiliteit [via bergkamp2019methodological: Höner & Votteler (2016)].
- Oordelen van coaches/scouts zijn vatbaar voor bias: huidskleur, reputatie, systematische voorkeur voor rijpere of vroeger geboren spelers (relative age effect).

**Subjectief vs. objectief vs. big data** `bareli2024feudal` (enkel abstract; conceptueel, geen cijfers): talentselectie steunt op het subjectieve *coach's eye* en op objectieve testformules (motorisch, psychologisch), die als complementair gezien worden; de auteurs pleiten voor big data / sport analytics als derde aanpak die beide verbindt.

**Methodologie TID in teamsporten** `barraclough2022methodological` (enkel abstract; narrative review, geen cijfers): drie aandachtspunten, namelijk de tijdspanne van het design, mono- vs. multidisciplinaire variabelen en de fidelity van de methode. Longitudinale, multidisciplinaire en ecologisch valide designs zijn te verkiezen. Sluit aan bij `bergkamp2019methodological`.

**Expertconsensus over TID/TD-aanbevelingen** `bennett2026talent` (real-time Delphi, 20 experts: 10 onderzoekers, 5 praktijkmensen, 5 beide; 15 aanbevelingen, beoordeeld op instemming en haalbaarheid; consensus = IQR ≤ 1.25):
- Consensus over instemming voor 100% van de TID-, 83% van de TD- en 80% van de systeemaanbevelingen.
- *Intuïtie aanvullen met contextueel gepaste, gevalideerde objectieve data*: **90% eens, 80% haalbaar**.
- *Longitudinaal de meest voorspellende prestatie-indicatoren opvolgen*: **75% eens, maar slechts 10% haalbaar** (60% onhaalbaar).
- *TID uitstellen tot na de groeispurt*: 50% eens, 35% haalbaar.
- Vier drempels: middelen en tijd, opleiding van coaches en atleten, **gebrek aan betekenisvolle objectieve data** (prestatiedata bevat "te veel variabiliteit en ruis"; data moet bruikbaar zijn voor selectors), concurrentie tussen sporten.

**Relative age effect en jeugdtraject bij de Belgische nationale ploegen** `billen2022careers` (bachelorproef KU Leuven, **niet peer-reviewed**; RBFA-data via Arne Jaspers: spelers geboren 1982-2006, wedstrijden 1995-2021, 29.631 datapunten):
- Significant RAE (oververtegenwoordiging van spelers uit het eerste geboortekwartaal) in **U15-U18** (p = .006-.016, Q1 vs. Q4), **niet** in U19 (p = .110), U21 (p = .293) en de Rode Duivels (p = .763). Geen verschil in RAE tussen posities.
- Selectie bij de **U21 (OR = 4.55)** en de **Olympische ploeg (OR = 6.89)** voorspelt een selectie bij de Rode Duivels; U15-U19 zijn niet significant. Spelers uit Q1 hebben lagere odds dan Q4 (OR = 0.55).
- 75% van de topspelers (>50 caps) speelde in de U21; sommige topspelers kwamen pas in oudere categorieën in beeld.
- De RBFA richtte het project *Futures* op voor laatrijpe jeugdspelers.
- Kanttekening: one-way ANOVA op aantallen per kwartaal (in plaats van een chi-kwadraattest tegen de geboorteverdeling) en een wisselende definitie van "selectie". Gebruik de peer-reviewed bronnen erachter (o.a. Helsen et al., Herrebrøden & Bjørndal) als je dit wilt onderbouwen.

**Dynamisch netwerkmodel van excellentie** `denhartigh2016dynamic` (enkel abstract; theorie + simulaties): excellentie ontstaat niet uit specifieke componenten (aanleg, motivatie, training, coaching) maar uit hun voortdurende interacties in een idiosyncratisch netwerk; simulaties reproduceren de idiosyncratische ontwikkelingstrajecten naar excellentie en de sterk scheve verdeling van productiviteit.

**Beslissingsgedrag van selectors** `johnston2025take` (enkel abstract; methodologische beschrijving + pilotstudie): de auteurs ontwikkelen een aanpak om het beslissingsgedrag van selectors (coaches, scouts, administrators) bij het beoordelen en selecteren van atleten te onderzoeken, testen die in een gesimuleerde selectieomgeving en bespreken de methodologische uitdagingen om cognitieve "quirks" rigoureus en valide in de juiste context te onderzoeken.

**Spelersselectie in academievoetbal** `kite2025player` (enkel abstract; narrative review): identificatie en selectie zijn cruciaal in de ontwikkeling van talent; spelers moeten in academies op verschillende leeftijden selectierondes overleven, en dat proces kan de ontwikkeling van veel talenten belemmeren. De review bundelt wat bekend is over het verbeteren van talentselectie, benoemt gaps en bespreekt persoonlijke en systemische cognitieve biases die beïnvloeden welke spelers ontwikkelingskansen krijgen.

**Vroege talentpromotie vs. duurzame ontwikkeling** `lundberg2026evidence` (enkel abstract; leading article, Zweedse context): het debat over vroege talentpromotieprogramma's tegenover inclusieve langetermijnmodellen weerspiegelt een wereldwijde spanning tussen topsportambities en levenslange sportdeelname. De auteurs stellen dat evidence-based jeugdsportsystemen beide doelen tegelijk kunnen dienen en geven principes (geen one-size-fits-all) voor federaties en clubs, met nadruk op welzijn, intrinsieke motivatie, contextueel bestuur en continue evaluatie.

**Objectieve testen vs. oordeel van coaches** `gilson2026current` (enkel abstract; begeleider Laurens Gilson, promotor Matthieu Lenoir): 331 elitejeugdspelers (9-14 jaar) deden testen voor antropometrie, fysieke en technische prestatie en motorische coördinatie; coaches scoorden huidige prestatie en toekomstig potentieel op een schaal van 0-100. Prestatie- en potentieelscores hangen sterk samen (r = 0,70); snellere sprints, hogere sprongen en betere richtingsverandering gaan samen met hogere scores; de sprint (bv. 30 m) voorspelt prestatie (4,04 [1,27; 6,79]) en potentieel (6,27 [2,90; 9,63]); spelers boven 50 of 66 scoren beter op sprint, richtingsverandering en sprong. De auteurs pleiten voor een geïntegreerde aanpak.
- **Cognitieve biases bij talentidentificatie** `mann2025framework` (*Int Rev Sport Exerc Psychol* 2025; enkel abstract): 38 biases uit de wetenschappelijke en populaire literatuur, via clusteranalyse geordend in vijf clusters: sequentiële effecten (bv. anchoring), presentatie-effecten (bv. framing), cognitieve modellen (bv. confirmation bias), associatie-effecten (bv. correlation bias) en egocentrische effecten (bv. bandwagon effect). Bedoeld als kader om biases bij talentoordelen op te sporen.
- **Selectieprocedures vanuit de selectiepsychologie** `denhartigh2018selection` (*Eur J Sport Sci* 2018; enkel abstract): selectiebeslissingen berusten meestal op de totaalindruk van scouts en trainers (klinisch oordeel), terwijl expliciete beslisregels (actuarieel) vaak betere voorspellingen geven; vaardigheden worden meestal apart getest in een gecontroleerde setting ('signs'), terwijl gedrag in een representatieve context ('samples') mogelijk beter voorspelt. De auteurs pleiten voor meer actuariële beoordeling en meer sample-tests.

### Topic X: Algemeen / kaders
- Vier analysestappen, hiërarchisch geordend naar waarde en complexiteit; idealiter worden ze gelijktijdig toegepast zodat inzichten uit de ene stap de andere verbeteren. `houtmeyers2021managing`
- Predictive en prescriptive analytics zijn nog weinig ingeburgerd in topsport; er is nog geen sterk bewijs voor accurate voorspelling van trainingsprocesdata. `houtmeyers2021managing`
- Dashboards met enkel beschrijvende data lopen het risico op *cherry picking* om bestaande overtuigingen te bevestigen. `houtmeyers2021managing`
- Het RBFA-platform ondersteunt vooral descriptieve analyse en toont geen alternatieve acties binnen spelsituaties; prescriptieve systemen die in open spel concrete alternatieven genereren zijn schaars. `pintelon2026aigestuurde`
- Zonder scenario-specifieke promptinstructies koos het LLM steeds de framing "gemiste kans", ook wanneer de speler de betere keuze had gemaakt; bij falen van de API valt het systeem terug op een sjabloonzin uit de labels. `pintelon2026aigestuurde`
- **Computationele aanpakken voor tactiek** `olthof2026perspectives` (commentaar, *Sci Med Football* 2026; skim). Geen eigen data; overzicht van onderzoek dat vooral in AI-, datamining- en OR-venues verschijnt, ontstaan op Dagstuhl-seminar 24081.
  - Drie onderzoekslijnen: tactiek evalueren (counterpressing, pressing, corners), succes meten met voorspellende modellen (xG, EPV/xT/VAEP, passmodellen, beschikbaarheid) en beweging modelleren (pitch control, ghosting). `olthof2026perspectives`
  - Huidige pitch control-modellen nemen geen individuele kenmerken mee, bv. het onderscheid tussen spelers op basis van hun maximale snelheid. `olthof2026perspectives`
  - Opkomende topics: analyse automatiseren (formaties per spelfase, patronen bij corners en in open spel met een analist in de lus), beslissingen evalueren (EPV waardeert acties, geen keuzes), generatieve AI (o.a. spelers buiten beeld bij broadcast tracking aanvullen) en trustworthy AI. `olthof2026perspectives`
  - Trustworthy AI: interpreteerbaarheid (begrijpelijke features, interpreteerbare modelklassen of post-hoc SHAP), fairness (bv. 'goals above expectation' onderschat goede afmakers) en transparantie (datasheets, model cards); modellen getraind op mannelijke topcompetities zijn mogelijk niet valide voor vrouwen- of lagere competities. `olthof2026perspectives`
  - Samenwerking: start met een concrete vraag uit de praktijk, maak datakwaliteit en -deling expliciet, investeer in elkaars terminologie (KPI vs. feature), bespreek publicatieplannen vooraf. Anekdotisch, geen systematische review. `olthof2026perspectives`
- **Big data en tactische analyse** `goes2021unlocking` (systematic review, *Eur J Sport Sci* 2021; skim). 73 studies met positietrackingdata over tactisch gedrag (2338 gescreend, zoekopdracht juni 2019): 54 sportwetenschap (74%), 19 computerwetenschap (26%).

  | Kenmerk | Sportwetenschap | Computerwetenschap |
  |---|---|---|
  | Probleemdefinitie | 63% effect van een interventie (vaak small-sided games), 20% nieuwe variabele, 17% relatie tussen variabelen | 84% nieuwe techniek of model, 11% voorspelling, 5% interventie |
  | Ruimtelijke aggregatie | 84% (centroid 57%, oppervlakte/spreiding 46%, lengte/breedte 30%, space control 7%) | 58% (centroid 32%, lengte/breedte 11%, space control 11%); 42% werkt op ruwe posities |
  | Temporele aggregatie | 60% vaste vensters (helft of wedstrijd), 24% flexibele eventvensters | 68% eventgebonden vensters (26% vast, 42% flexibel) |

  - Over alle studies: 64% optische tracking, 18% baltracking, 42% eventdata; slechts 19% definieert tactisch gedrag expliciet, 30% gebruikt prestatie-indicatoren (meestal schoten of goals). `goes2021unlocking`
  - Weinig consensus over de link tussen tactische features en prestatie: de centroid toont geen duidelijk verband, oppervlakte/spreiding en passgerelateerde features wel enige. `goes2021unlocking`
  - Features op drie niveaus: macro (hele ploeg, bv. centroid), micro (subgroep van minstens twee spelers, bv. de centroid van de verdedigingslinie) en individueel (bv. afstand tot de centroid, stretch index). `goes2021unlocking`
  - Optische tracking heeft een fout van −2,5 tot 2,5 m in afgelegde afstand bij runs van 20-100 m met richtingsverandering, en 0-0,5 m in positie; volgens de auteurs beperkend voor fysieke analyse, voldoende voor tactiek [via goes2021unlocking: Mara et al. (2017)].
  - Aanbevelingen: cyclische samenwerking (sportwetenschap formuleert vragen en theorie, computerwetenschap ontwikkelt technieken), eventgebonden vensters i.p.v. aggregatie over een hele wedstrijd, en formaties en rollen automatisch afleiden i.p.v. manueel vaste posities toe te kennen. `goes2021unlocking`

---

## 3. Bouwstenen per hoofdstuk van de scriptie

### Inleiding (context en probleemstelling)
- Positioneer de masterproef in het framework van `houtmeyers2021managing`: fysieke profielen = **descriptive**, mismatches verklaren en koppelen aan kansen = **diagnostic/predictive**, advies over matchups (*welke back tegen Yamal?*) = richting **prescriptive**.
- De RBFA evolueert van scoutoordeel naar datagestuurde profielen; `peringa2025uniform` onderbouwt waarom een consistente, actuariële combinatie van metrieken accurater is dan een holistisch oordeel.
- Event- en trackingdata leveren elk iets anders; samen geven ze context die geen van beide apart biedt `oonk2026databallpy`.
- Talentidentificatie evolueert van subjectieve evaluatie door coaches en scouts naar evidence-based procedures, maar de bevindingen zijn inconsistent en er is geen eenduidige set predictoren `bergkamp2019methodological`.
- Een eerdere masterproef bij RBFA/IDLab bouwde een prescriptief tactisch dashboard (pass- en looplijnadvies) en ging ervan uit dat alle spelers dezelfde fysieke capaciteiten hebben; deze masterproef vult de fysieke kant in `pintelon2026aigestuurde`.
- ML in het profvoetbal is (anno 2019) een relatief nieuw veld: eventdata vindt vooral uitkomstgerelateerde KPI's, trackingdata maakt procesgerichte analyse mogelijk. Fysieke metrieken komen in die ML-literatuur nauwelijks voor `herold2019machine`.
- Computationeel voetbalonderzoek verschijnt vooral in AI-, datamining- en OR-venues en staat los van de sportwetenschap; een tighter samenwerking wordt bepleit `olthof2026perspectives`. Deze masterproef (IDLab + RBFA, met een promotor uit de bewegingswetenschappen) zit precies op die brug.

### Data-hoofdstuk (RBFA-dataplatform)
- Beschrijf het platform zoals het al gedocumenteerd is: Second Spectrum-tracking aan 25 Hz, coördinaten met oorsprong in het midden, JSONL- vs. genormaliseerde PKL-bestanden, `tracking_frame`-koppeling door de RBFA, BigQuery `pintelon2026aigestuurde`. Na te gaan welke van deze bronnen ook SkillCorner-fysieke data bevatten.
- Controleer de aanvalsrichting per helft (bv. via de doelman) en ontbrekende `tracking_frame`-kolommen vóór je fysieke metrieken per balbezit berekent `pintelon2026aigestuurde`.

### Lit. 2.1 / 2.3: Waarom fysieke profielen uit wedstrijddata?
- **Van 'hoeveel' naar 'waarom':** afstanden per snelheidszone zijn 'blind'; posities met hetzelfde HI-volume (~600 m) kunnen totaal verschillende tactische profielen hebben `bradley2018current`. Profielen moeten dus het tactisch doel, de zone en de fase van de inspanning tonen, zoals `ju2023tier` (manueel) en `llana2022worth` (automatisch op SkillCorner) doen.
- **Kritische noot:** positieverschillen die in absolute volumes groot lijken, kunnen relatief (t.o.v. de totale afstand) klein zijn, en fysieke volumes onderscheiden succesvolle ploegen niet `carling2013interpreting`. Bekijk profielen daarom zowel absoluut als relatief en, waar mogelijk, t.o.v. de capaciteit van de speler.
- Fysieke metrieken uit trackingdata van wedstrijden zijn **high-fidelity samples** van het criteriumgedrag, i.p.v. geïsoleerde testen (*signs*); samples voorspellen in de selectiepsychologie beter, zeker in homogene groepen en bij multidimensionale uitkomsten `bergkamp2019methodological`.
- Verschillende posities vereisen andere taken en vaardigheden: vergelijk spelers binnen positie (sluit aan bij de normalisatie per positie van het RBFA-platform) `bergkamp2019methodological`.
- Een volledige, automatische pijplijn op SkillCorner-data bestaat: snelheid afvlakken → runs van dal tot dal → HI-runs → context (balbezit, aanvals-/verdedigingstype, rol, zone t.o.v. het blok) → profiel per speler als percentiel binnen de rol `llana2022worth`. Dezelfde databron als de RBFA, en hetzelfde idee als de percentielen per positie in het RBFA-platform.
- Totale HI-afstand onderscheidt topploegen niet van de rest; HI in balbezit en het **tactische doel** van de run wel (bv. +34% in balbezit voor de top 5) `ju2023tier`. Argument om fysieke profielen op te splitsen naar balbezit en type actie i.p.v. enkel volumes.
- Fysieke metrieken zonder context zijn weinig informatief; de eisen van een positie verschillen sterk per spelfase (bv. aanvallers 1,84 m/s in de build-up vs. 2,90 m/s in de finishing-fase) `gregory2022influence`.

### Lit. 2.2: Meten
- **Situationele variabelen als confounder:** stand, sterkte van de tegenstander en thuis/uit beïnvloeden fysieke output en worden best opgenomen in modellen of als strata, zeker bij de koppeling van mismatches aan uitkomsten (OV3) `lagopenas2012role`.
- **Normaliseer fase-specifieke metrieken naar de tijd in die fase:** ruwe defensieve tellingen hangen positief samen met xGA (zwakke ploegen verdedigen meer), genormaliseerd voor tijd zonder bal negatief `phatak2022context`. Hetzelfde geldt voor fysieke metrieken zonder bal (bv. HI-runs bij pressing): normaliseer per tijd uit balbezit, zoals `llana2022worth`.
- Trackingdata bevat ruis; filteren en afleiden van snelheid en versnelling is een noodzakelijke preprocessingstap `oonk2026databallpy`.
- **Kies en rapporteer het venster voor snelheid en versnelling:** bij 10 Hz-tracking met afgeronde coördinaten geeft een centrale differentie over ±1 frame onrealistische schommelingen; ±4 frames (0,8 s) werkte voor voetbal, en versnelling vraagt een groter venster dan snelheid `wu2023calculation`. Topsnelheid, versnelling en het AS-profiel hangen dus af van die keuze; vraag bij leverancierswaarden (SkillCorner) hoe ze berekend zijn.
- **Broadcast tracking (SkillCorner):** spelers zijn 20-60% van de tijd buiten beeld, verdedigers het meest; volumes (totale afstand, totale versnelling) zijn goed te schatten, zeldzame high-intensity metrieken (very high-speed afstand, tijd boven 5,7 m/s) hebben grote relatieve fouten, en piek-snelheden vallen doorgaans in beeld `mortensen2020estimating`. Rapporteer het aandeel tijd in beeld per speler, interpreteer sprintvolumes van verdedigers voorzichtig en verkies capaciteitsmaten (topsnelheid, AS-profiel uit acties in beeld).
- Naïeve synchronisatie (±4 s willekeurige fout) is onvoldoende voor contextuele analyse `oonk2026databallpy`; een eenvoudige regelgebaseerde synchronisatie (aftrap uitlijnen, bal binnen 2 m van de speler, gewogen afstand tot de eventlocatie) brengt de afwijking naar 0,23 s `anzer2021goal`.
- Valideer variabelen en wees je bewust dat fysieke metrieken proxy's zijn `houtmeyers2021managing`.
- Trackingfouten (occlusies, lage resolutie) werken door in afgeleide snelheid en versnelling, en dus in fysieke indicatoren `davis2024methodology`.
- Kies de normalisatie bewust: per 90 min houdt geen rekening met variabele wedstrijdduur en balspeeltijd; SkillCorner normaliseert sommige fysieke metrieken per 60 min balspeeltijd `davis2024methodology`.
- Verwijder dode-balperioden (bal > 5 s stil) en bekijk metrieken per frame als verdeling i.p.v. enkel totalen `gregory2022influence`.
- Kies de noemer bewust: per minuut effectieve speeltijd verdwijnen de niveauverschillen in HI in balbezit, omdat ze via het aandeel balbezit lopen `ju2023tier`. Rapporteer dus zowel absolute als genormaliseerde waarden.
- Normaliseer per effectieve speeltijd, en voor fase-specifieke metrieken per 30 min effectieve speeltijd **in** resp. **uit** balbezit; filter spelers met < 450 min (per rol) `llana2022worth`. Het RBFA-platform gebruikt nu ≥ 180 min.
- Rapporteer effectgroottes (bv. Wasserstein-afstand) i.p.v. p-waarden: met trackingdata is elke test significant `gregory2022influence`.
- Occlusies en snelle bewegingen beperken de nauwkeurigheid van tracking; vergelijk metrieken uit verschillende systemen (bv. Second Spectrum vs. SkillCorner) niet zonder meer `herold2019machine`.
- Maten boven versnellingsdrempels (vooral tijd en afstand boven matige/hoge drempels, en bij 5 Hz) zijn het minst betrouwbaar tussen toestellen; gemiddelde versnelling/vertraging is het stabielst en even gevoelig voor positieverschillen. Tijd boven drempels onderscheidt posities wel goed `delaney2018importance`. Na te gaan welke versnellingsmetrieken het RBFA-platform/SkillCorner rapporteert.
- Meetsystemen van verschillende fabrikanten zijn niet uitwisselbaar (op geen enkele versnellingsmetriek vergelijkbaar): meng geen bronnen zonder kalibratie en vergelijk spelers binnen hetzelfde systeem `delaney2018importance`.

### Lit. 2.3 / Methodologie (Taak 3: baselinemodel)
- Kies variabelen op basis van evidentie en reduceer gecorreleerde variabelen (bv. PCA) zonder unieke informatie te verliezen `houtmeyers2021managing`.
- Bij gecorreleerde metrieken: relatief belang via dominance analysis i.p.v. ruwe regressiegewichten `peringa2025uniform`.
- Consistente weging (ook van een niet-optimale formule) verhoogt de accuraatheid t.o.v. een holistisch oordeel: argument voor vaste profielscores `peringa2025uniform`.
- Neem contextfactoren op die fysieke metrieken beïnvloeden: formatie van de ploeg (back three vs. back four), thuis/uit, stand, tegenstander `davis2024methodology`.
- Herhaalde metingen van dezelfde speler en verschillen tussen posities: overweeg hiërarchische modellen (groepen = positie, ploeg) `davis2024methodology`.
- Afgeleide indicatoren (tellingen, gemiddelden) negeren context; modelgebaseerde indicatoren leren die uit historische data `davis2024methodology`. Het RBFA-platform werkt nu met afgeleide metrieken.
- Tooling: DataBallPy voor inladen, synchroniseren, snelheid/versnelling en afstand in snelheids- en acceleratiezones `oonk2026databallpy`.
- Bepaal de fysieke eisen van een rol per spelfase (build-up, progression, finishing, met en zonder bal): spelfasen af te leiden uit tracking via 1D-k-means op de verdedigingslinies `gregory2022influence`.
- Rollen per seconde via toewijzing aan formatiesjablonen (Shaw & Glickman) en vereenvoudiging tot 6 rollen; spelers met verschillende rollen krijgen per rol een apart profiel `llana2022worth`.
- **Rollen per periode uit tracking:** meet per venster van 2 min balbezit de formatie (in en uit balbezit apart), wijs ze toe aan een sjabloon en geef elke speler de rol waaraan hij gekoppeld wordt `shaw2019dynamic`. Dat automatiseert de gespecialiseerde rolindeling die `ju2023contextualised` manueel deed; normaliseer fysieke profielen dan per rol (en per fase).
- Profielkenmerken naast volumes: aandeel HI-runs zonder bal, runtypes t.o.v. het blok (bv. inside-to-back), snelheid bij balontvangst `llana2022worth`.
- **Capaciteit i.p.v. volume:** bereken per speler een versnelling-snelheidsprofiel (A0, S0) uit de hoogste versnellingen per snelheidsvak over meerdere wedstrijden/trainingen; eenvoudig, interpreteerbaar en redelijk betrouwbaar (SEM 3-8%) `morin2021individual`. Controleer eerst of versnellingen uit de RBFA-tracking (vooral SkillCorner) betrouwbaar genoeg zijn (zie `delaney2018importance`).
- **Bereken capaciteitsprofielen uit wedstrijden, niet uit trainingen:** A0, ACCmax en Smax liggen op de wedstrijddag significant hoger dan op elke trainingsdag (A0 ~8,3-8,7 vs. ~5,7-6,6 m/s²) `alonsocallejo2022effect`; profielen uit training en wedstrijd zijn dus niet uitwisselbaar. Dat past bij de RBFA-data (enkel wedstrijden). Aggregeer over meerdere wedstrijden, want een profiel uit één sessie met weinig maximale acties is onstabiel.
- **Vertraging als aparte dimensie:** spelers vertragen vaker hard dan ze hard versnellen, op alle posities `olivalozano2020acceleration`; neem harde vertragingen apart op in het profiel naast versnellingen en sprints. Absolute drempels (> 3 m/s²) hangen af van de startsnelheid, wat pleit voor capaciteitsmaten zoals het AS-profiel `morin2021individual`.
- **Intensiteit relatief t.o.v. de eigen capaciteit:** druk de intensiteit van een versnelling uit als percentage van de maximale versnelling bij die beginsnelheid i.p.v. met een vaste drempel `sonderegger2016challenge`. Het AS-profiel per speler uit wedstrijddata (`morin2021individual`) levert die referentie zonder aparte sprinttest; zo krijg je per speler een eerlijkere telling van hoge-intensiteitsacties.
- Neem versnelling/vertraging als **aparte** profieldimensie naast snelheid (piekmomenten vallen niet samen), bij voorkeur als gemiddelde (Ave Acc/Dec), eventueel aangevuld met tijd boven een drempel, en eventueel als piekwaarde over een venster van enkele minuten `delaney2018importance`.
- **Piekintensiteit als profieldimensie:** naast volumes per 90 min de piek over korte vensters (1-10 min) en de daling ervan met de duur, samengevat in twee parameters per speler (power law: piek bij 1 min en helling) `delaney2018modelling`. Bereken de vensters bij voorkeur op effectieve speeltijd, want spelonderbrekingen drukken de langere vensters.
- Tortuositeit (kromming van de loopbaan over 3 s) als kandidaat-maat voor richtingsverandering `gregory2022influence`.
- Richtingsveranderingen kunnen ook als gebeurtenissen gedetecteerd worden: expertlabels op video, features uit afstand, hoekverandering, snelheid en versnelling, ML per frame en een piekregel met hoekdrempel (20°) gaven F1 0,73 in tennis `giles2020machine`. Voor voetbal (en SkillCorner) eerst valideren met eigen labels; tortuositeit is een eenvoudiger alternatief.
- Als je wil corrigeren voor de wedstrijdsituatie: een gekalibreerd winstkansmodel uit eventdata bestaat (KU Leuven) en is fijner dan de stand `robberechts2021bayesian`.
- De in-game winstkans had weinig effect op de snelheidsverdeling per positie: een zware correctie voor stand/winstkans lijkt minder prioritair dan rekening houden met de spelfase `gregory2022influence`.
- Rollen uit data i.p.v. vaste posities: k-means op de gemiddelde positie per speler per wedstrijd, k kiezen met de silhouettescore, tussenliggende spelers als hybride rol, en versatiliteit als entropie over wedstrijden `pappalardo2019playerank`. Met trackingdata kan de gemiddelde positie nauwkeuriger berekend worden dan uit events.
- Vergelijk fysieke profielen enkel binnen een rol: de verdeling van ratings verschilt sterk per rol `pappalardo2019playerank`.
- **Granulariteit van de rol:** normaliseer fysieke profielen per gespecialiseerde rol, niet per brede positie. Algemene posities vertekenen de eisen sterk: full-backs lopen 34% minder en wing-backs 15% meer HI dan 'wide defensive players', verdedigende middenvelders 30% minder dan 'centrale middenvelders' `ju2023contextualised`. Het RBFA-platform vergelijkt met 'dezelfde positie': de rolindeling bepaalt dus mee de percentielen.

### Lit. 2.4 / Methodologie (OV2: mismatches)
- Een Delaunay-netwerk met spelers van beide ploegen (door `narizuka2018clustering` voorgesteld, niet uitgewerkt) geeft per moment welke aanvaller aan welke verdediger grenst: een eenvoudige, label-vrije kandidaat om duels af te bakenen.
- In wedstrijden starten versnellingen meestal vanuit 5-6 km/u en niet vanuit stilstand `olivalozano2020acceleration`: neem de huidige snelheid mee als beginvoorwaarde in een duelmodel (zoals de time-to-intercept van `spearman2017physics`).
- Een formatiesjabloon met rollen geeft per periode de verwachte positie van elke speler en zijn tegenhanger(s) in de formatie van de tegenstander: een referentie om linies af te bakenen en duels (bv. back ↔ vleugelspeler) te bepalen; `llana2020right` bouwt er de verdedigende zones op `shaw2019dynamic`.
- De drie niveaus van een mismatch (duel, linie, team) sluiten aan bij het onderscheid tussen individuele, micro- (subgroep, bv. een linie) en macrofeatures (hele ploeg) in tactische analyse `goes2021unlocking`.
- **Waar zit fysieke capaciteit in pitch control?** In het oorspronkelijke model in de bewegingsvergelijking van de time-to-intercept (vmax, amax, vanuit de huidige snelheid) en in de globale onzekerheid σ = 0,45 s, die verschillen in snelheid, reactietijd en inzet tussen spelers opvangt `spearman2017physics`. Een duelmismatch: vervang de uniforme vmax/amax door waarden per speler (bv. A0/S0 uit `morin2021individual`) en vergelijk de TTI van aanvaller en verdediger naar hetzelfde punt.
- Pitch control en pressure als bestaande bouwstenen om duels en linies te kwantificeren `oonk2026databallpy`.
- Onderscheppingskans per verdediger (bereikbaarheid van de baltrajectorie) is een natuurlijke duelmaat: kan deze verdediger de bal bij deze aanvaller onderscheppen? Een geleerd bewegingsmodel doet het beter dan een fysicamodel (AUC 0,913 vs. 0,892), maar is niet speler-specifiek `dick2022receive`. Fysieke profielen als extra input (topsnelheid, versnelling, lengte) zijn de logische stap voor OV2.
- **Parameters voor een duelmodel:** vervang de uniforme vmax en reactietijd in de time-to-intercept door A0 en S0 per speler `morin2021individual`; een duelmismatch is dan het verschil in AS-profiel tussen aanvaller en verdediger (wie is vanuit een gegeven snelheid eerst op een plek?).
- **Gepersonaliseerde pitch control bestaat al:** met een datagedreven bewegingsmodel per speler (bereikbare posities per snelheidsklasse en tijdshorizon) worden invloedszones realistischer dan met één vmax voor iedereen `martens2021space`. Een duelmismatch kan je dan meten als het verschil in bereikbare ruimte tussen aanvaller en verdediger, of als het verschil tussen gepersonaliseerde en uniforme pitch control in dezelfde situatie.
- Het bewegingsmodel per speler is ook een fysiek profiel (OV1): hoe ver en in welke richting een speler vanuit elke snelheid kan geraken, rijker dan topsnelheid alleen `martens2021space`.
- Bestaande pitch control op RBFA-data neemt voor iedereen vmax = 5,0 m/s en 0,7 s reactietijd aan, wat duels met een groot snelheidsverschil fout modelleert; fysieke profielen (topsnelheid, versnelling, vermoeidheid) kunnen de TTI personaliseren. Dat geeft een concrete, meetbare definitie van een fysieke mismatch op duelniveau: het verschil in bereikbare ruimte tussen gepersonaliseerde en uniforme pitch control `pintelon2026aigestuurde`.
- Fysieke haalbaarheid van looplijnen wordt nu begrensd met een vaste snelheid (max(huidige snelheid, 2,0 m/s)); met spelersprofielen kan die grens per speler gezet worden `pintelon2026aigestuurde`.
- Bewegingsmodellen die bepalen hoe snel een speler een punt bereikt, bestaan al in passmodellen (dominant regions); ghosting levert een referentiegedrag om de werkelijke verdediging mee te vergelijken. Beide zijn mogelijke vertrekpunten voor een duelmismatch `herold2019machine`.
- Linies operationeel definiëren als *dynamic pressure lines* (complete-linkage clustering, k = 3, per paar seconden) en een linie-mismatch meten over spelers die tot dezelfde linie behoren; het aantal uitgespeelde tegenstanders per actie is een bijhorende maat `fernandez2021framework`.
- De tactische analyses van EPV (pressing per formatie, waarde per spelerpaar) laten expliciet de fysieke kwaliteiten van spelers weg en verwijzen daarvoor naar de kennis van de coach: fysieke profielen kunnen die leemte vullen (OV1 → OV2) `fernandez2021framework`.
- **Eerst de matchup, dan de mismatch:** een duelmismatch veronderstelt dat je weet wie tegenover wie staat. Een label-vrij HMM kan die toewijzing per frame uit tracking schatten (mandekking vs. zone, met wissels) `groom2026machine`. Voor open spel moet het model aangepast worden (de auteurs noemen dat zelf toekomstig werk).
- Fysieke kenmerken zitten al in zo'n model als covariaten (lengte en gewicht, 'to capture physical mismatches'); topsnelheid, acceleratie en richtingsverandering uit de fysieke profielen (OV1) zijn een logische uitbreiding `groom2026machine`.
- Paarfeatures (convergentie, tangentiële relatieve snelheid, richtingsovereenkomst) beschrijven of een aanvaller zijn dekker 'ontglipt': kandidaat-maten voor een duelmismatch in snelheid `groom2026machine`.
- Runs t.o.v. de linies en het blok van de tegenstander (inside, wing, back) maken een fysiek profiel tegenstander-afhankelijk; een lineupvergelijking (runs in de diepte met of zonder een bepaalde speler) is een eerste stap naar 'wie past tegen wie' op linie- en teamniveau `llana2022worth`.
- Fysieke interactie met de tegenstander is meetbaar: de HI-acties van de ene ploeg correleren met die van de andere (Support Play ↔ Recovery Run, r = 0,6-0,7); de auteurs noemen individuele duels (aanvallers vs. centrale verdedigers) zelf als volgende stap `ju2023tier`. Onderbouwt OV2 als open vraag.
- Op ploegniveau: welke aanvallers krijgen meer aandacht dan normaal (context-aware attention) en welke verdedigers wisselen vaak (switch rate) `groom2026machine`.
- De gap dat pitch control geen individuele kenmerken zoals maximale snelheid gebruikt, wordt ook in een recent overzicht expliciet genoemd `olthof2026perspectives`: geen persoonlijke observatie, maar een erkend open probleem.
- **Matchup in open spel zonder labels:** wijs elke ruimte toe aan één verdediger via de dynamische formatie (gemiddelde onderlinge vectoren over 2 min, aangepast aan het blok op dat moment) en een Voronoi-diagram; de aanvaller die in die zone ontvangt, is de tegenstander van die verdediger `llana2020right`. Eenvoudiger dan een HMM en niet beperkt tot corners: een kandidaat om duels (back ↔ vleugelspeler) en linieniveau (wie dekt de ruimte achter de middenvelder?) af te bakenen.
- 'Passes in de rug' per verdediger, met de effective value added als ernst, is een kant-en-klaar sjabloon voor een mismatchanalyse: koppel het aan de fysieke profielen (OV1) om te testen of verdedigers met een lagere topsnelheid of acceleratie vaker en gevaarlijker in de rug bespeeld worden (OV2 → OV3) `llana2020right`.

### Lit. 2.5 / Evaluatie (OV3, Taak 7)
- VAEP is een open uitkomstmaat op eventdata (socceraction), getraind en toegepast op o.a. de Belgische competitie: geschikt om mismatches te koppelen aan de waarde van acties in een duel of aanval (OV3). Omdat VAEP enkel balacties waardeert, mist het wat een mismatch zonder bal veroorzaakt; combineer met trackingmaten (EPV, pitch control) `decroos2019actions`.
- Koppel mismatches aan uitkomsten in **eventgebonden vensters** (bv. de seconden rond een duel of een aanval) en niet over een hele wedstrijd: op die tijdschaal zijn structurele patronen veel makkelijker te vinden; over tactische features en prestatie bestaat weinig consensus `goes2021unlocking`.
- Correlatie ≠ causaliteit; observationeel sportonderzoek laat zelden causale conclusies toe → formuleer de link mismatch ↔ kans als associatie `houtmeyers2021managing`.
- EPV added van HI-runs met een regressie per speler (hoek, afstand, spelerdummy) koppelt fysieke inspanning aan waarde op SkillCorner-data `llana2022worth`; voeg onzekerheid (BI) en een validatie toe, want de bron rapporteert die niet.
- Het xG-verschil van een ploeg hangt niet duidelijk samen met meer lopen, de speelstijl wel `llana2022worth`: verwacht geen eenvoudige link tussen fysieke volumes en uitkomst (OV3).
- Waarde toewijzen aan een verdediger kan via de effective value added: het aandeel van de eind-EPV van een bezit dat volgt op een pass in zijn rug `llana2020right`. Maak onderscheid tussen frequentie (hoe vaak) en ernst (hoeveel waarde): veel passes in de rug met weinig waarde kan een bewuste keuze zijn.
- Evalueer voorspellende modellen out-of-sample (split-sample) en met geschikte maten (sensitiviteit, specificiteit, MAE) `houtmeyers2021managing`.
- Rapporteer onzekerheid (betrouwbaarheidsintervallen); data bevat meetfout en biologische variatie `houtmeyers2021managing`.
- Synchronisatiekwaliteit beïnvloedt de kwaliteit van xG-modellen `oonk2026databallpy`.
- Een xG-model met trackingfeatures (druk, verdedigers en doelman in de schotlijn) presteert duidelijk beter dan één met enkel eventfeatures (AUC 0,823 vs. 0,772) en is goed gekalibreerd `anzer2021goal`: bruikbare uitkomstmaat om mismatches aan kansen te koppelen (OV3). Controleer kalibratie door het totaal van voorspelde en werkelijke goals te vergelijken.
- **Keuze van de uitkomstmaat:** gebruik een individuele, positiespecifieke prestatiemaat (gewogen events per positie, met gewichten van experts of via ML; of positiedata), niet het prestatieniveau of de selectie. Valideer de betrouwbaarheid en validiteit van die maat vóór je ze als criterium gebruikt `bergkamp2019methodological`.
- Individuele prestatie hangt af van ploegmaats en tegenstanders: een directe brug naar mismatches (OV2) en een confounder om te benoemen bij OV3 `bergkamp2019methodological`.
- **Range restriction bij de RBFA:** nationale jeugd- en A-ploegspelers zijn sterk voorgeselecteerd, dus fysieke verschillen en verbanden met uitkomsten zullen kleiner lijken dan in de populatie. Vermeld expliciet naar welke populatie je veralgemeent `bergkamp2019methodological`.
- Meet prestatie longitudinaal over een reeks wedstrijden voor betrouwbare individuele scores: onderbouwt de stabiliteitstest (OV1, Taak 7) `bergkamp2019methodological`.
- Een gekalibreerde xG/EV-pijplijn op RBFA-tracking bestaat al (xG AUC 0,817, xPass AUC 0,930) en kan dienen als uitkomstmaat om mismatches aan kansen te koppelen (OV3). Kalibreer kansen als je ze in een formule gebruikt (Brier halveert) `pintelon2026aigestuurde`.
- Split op wedstrijdniveau (80/20) om lekken tussen train en test te vermijden `pintelon2026aigestuurde`.
- Let op met verhoudingsmaten in zones met lage waarden: de DQS wordt instabiel wanneer teller en noemer bijna nul zijn. Hetzelfde risico geldt voor relatieve mismatchmaten `pintelon2026aigestuurde`.
- Gebruik een aparte testset, beschrijf de methode reproduceerbaar (code in Git) en kies interpreteerbare modellen: precies de tekortkomingen van vroege ML-studies in voetbal `herold2019machine`.
- Koppel een situatie aan uitkomsten binnen een vast venster na de gebeurtenis (bv. schoten en goals binnen 20 s na een balverlies) en leg vensters en succesdefinities samen met analisten vast door videovoorbeelden met verschillende drempels te bespreken `bauer2021data`.
- Koppel mismatches aan gebeurtenissen binnen de wedstrijd (kansen, xG) i.p.v. aan de uitslag: uitslagvoorspelling is volgens de review weinig bruikbaar voor coaches `herold2019machine`.
- Gebruik een vaste CV-schaal (goed < 5%, matig 5-10%, slecht > 10%) om de betrouwbaarheid van profielmetrieken te rapporteren `delaney2018importance`.
- Verwacht veel ruis bij fijnmazige profielmetrieken: CV 48% voor gecontextualiseerde HI-acties tegenover 13% voor totale HI-afstand `ju2023tier`. Rapporteer de CV per metriek en bepaal hoeveel wedstrijden nodig zijn voor een stabiel profiel.
- Per speler is de variabiliteit nog groter: CV 21-22% voor HI-afstand en 62-67% voor gecontextualiseerde HI-acties, ongeacht algemene of gespecialiseerde rol `ju2023contextualised`. Plan voor de stabiliteitstest (OV1) dus aggregatie over meerdere wedstrijden.
- Rapporteer bij de stabiliteitstest zowel de systematische verandering als de standaardmeetfout tussen twee periodes, in absolute eenheden en in % (S0: +2,9% en 3,3%; A0: −6,4% en 5,4% over twee weken) `morin2021individual`.
- **Meta-metrieken voor de stabiliteitstest:** rapporteer per fysieke metriek de discriminatie (binnen een seizoen) en stabiliteit (over seizoenen), met bootstrap over wedstrijden, en de onafhankelijkheid t.o.v. de andere metrieken om redundante kenmerken te schrappen vóór clustering `franks2016meta`. Verwacht een afweging: metrieken per minuut zijn stabieler, totalen discriminerender. Shrinkage (empirical Bayes) verbetert beide, wat de regressie naar het gemiddelde bij kleine samples in het RBFA-platform onderbouwt.
- **Verwacht grote variabiliteit per speler en kies stabielere maten:** in één Ligue 1-ploeg was de CV van wedstrijd tot wedstrijd ~20% voor high-speed running, 37% voor sprint, ~24% voor de piek-5-min en 37-143% voor dalingen; afstand boven 80% van de eigen maximale aerobe snelheid had een CV van 11,8% `carling2016match`. Individuele drempels (t.o.v. capaciteit) zijn dus stabieler dan vaste; meet de variabiliteit in de eigen RBFA-spelers.
- Houd rekening met de belasting van de sessie: het AS-profiel van dezelfde spelers verschilt tot 20% tussen dagen van dezelfde week `alonsocallejo2022effect`. Een 'instabiel' profiel kan dus de context weerspiegelen (minder maximale acties) en niet de capaciteit.
- **Stabiliteitstest (OV1):** correlatie van profielmetrieken tussen twee helften van de data of tussen opeenvolgende seizoenen (minimum speeltijd, bv. ≥ 900 min zoals in de illustratie); of een nearest-neighbourtest: vindt het profiel van seizoen t de speler terug in seizoen t+1? Een chronologische split binnen een seizoen is minder geschikt `davis2024methodology`.
- Evalueer de profielen (indicator) en de modellen eronder (bv. clustering, mismatchmodel) apart `davis2024methodology`.
- Space generation als ontvanger hangt sterk samen met npxG per 90 (r = 0,66): ruimtemaken is een tussenstap naar kansen `martens2021space`. Bruikbaar als uitkomstmaat voor OV3 naast xG en EPV.
- Valideer niet via correlatie met marktwaarde of speeltijd: die bevatten veel niet-prestatiegebonden informatie, en een hoge correlatie betekent dat de indicator niets nieuws toevoegt `davis2024methodology`.
- Splits voor voorspellende tests (mismatch ↔ xG) op wedstrijd of seizoen, niet willekeurig over frames of acties `davis2024methodology`.
- Bij gebrek aan ground truth kan de uitkomst op ploegniveau (winst) dienen om featuregewichten te leren, maar dat veronderstelt dat elke actie even zwaar weegt voor alle rollen `pappalardo2019playerank`.
- Credit assignment, counterfactuals en interventies (coaches passen tactiek aan aan de stand) beperken causale uitspraken over mismatches ↔ kansen (OV3) `davis2024methodology`.
- Evalueer kalibratie ook per fase (bv. de laatste 10% van een wedstrijd): een model dat overall goed scoort, kan op het einde slecht gekalibreerd zijn (LR: ECE 0,023 overall vs. 0,174 op het einde) `robberechts2021bayesian`.
- Bij kansmodellen waarvan je kansen optelt of aftrekt (bv. xG-verschillen): Brier-score + reliability diagram `davis2024methodology`.
- Les uit dezelfde context: een formele expertvalidatie werd niet uitgevoerd wegens tijdgebrek (enkel informele feedback van RBFA-analisten). Plan de expertvalidatie van Taak 7 dus vroeg in `pintelon2026aigestuurde`.
- **EPV als uitkomstmaat voor OV3:** EPV added per actie of per bezitsfase is fijnmaziger dan xG van schoten (die zeldzaam zijn: 2,8 goals tegenover 1433 acties per wedstrijd) en is ook gedefinieerd voor balvoeringen en mislukte acties. Zo kan je nagaan of duels met een fysieke mismatch samengaan met waardewinst of -verlies, ook zonder schot `fernandez2021framework`.
- Controleer de kalibratie van elke component én van het samengestelde model (ECE + reliability plot) als je kansen of verwachtingen combineert `fernandez2021framework`.
- De beloningshorizon (hier 15 s tot de goal) bepaalt de balans tussen korte- en langetermijnwaarde van een actie: verantwoord die keuze als je een uitkomstvenster rond een mismatch definieert `fernandez2021framework`.
- **Contrafactische evaluatie van een matchup:** vergelijk de uitkomst (ontvangstkans, xT) bij de werkelijke positie met een realistisch alternatief van dezelfde rol (rolgeconditioneerde ghost, gemiddeld over Monte Carlo-trekkingen), niet met de afwezigheid van de verdediger `groom2026machine`. Bruikbaar om te testen of een gesignaleerde mismatch tot meer gevaar leidt (OV3).
- Rapporteer effectgroottes naast p-waarden: met duizenden corners zijn KS- en MWU-tests significant bij Cohen's d < 0,11 `groom2026machine` (zelfde les als `gregory2022influence`).
- Stabiliteit van een geleerd model bij hertraining (pairwise afstanden tussen parameters over seeds en groeiende datasets, Wasserstein-matching van zones) is een sjabloon voor de stabiliteitstest van profielen of clusters (OV1) `groom2026machine`.
- Voor causale uitspraken enkel informatie uit het verleden gebruiken (forward-kansen i.p.v. ESO) `groom2026machine`.

### Evaluatie: expertvalidatie met RBFA-analisten (Taak 7)
- **Expertvalidatie in twee stappen:** laat analisten vooraf de features rangschikken op verwachte invloed en vergelijk dat met de feature importance (SHAP); laat coaches achteraf hun eigen wedstrijden klasseren (bv. verdiend/onverdiend) en meet de overeenkomst met het model (> 85% bij xG) `anzer2021goal`. Vertaalbaar naar mismatches: laat analisten duels als gunstig/ongunstig klasseren.
- Combineer een face validity-check (staan de spelers die iedereen als snel/sterk kent bovenaan?) met een diepere expertvalidatie die ook bruikbaarheid meet: tijdwinst, nieuwe inzichten, correcte interpretatie door de analist `davis2024methodology`. Let op: face validity werkt slechter voor defensieve prestaties.
- Verificatie laat domeinexperts zelf het model bevragen in situaties met sterke intuïtie, zonder ML-kennis `davis2024methodology`.
- Meet de **betrouwbaarheid tussen beoordelaars** (bv. 3 labelaars, overeenkomst 82%) vóór je het model evalueert: die betrouwbaarheid is een bovengrens voor wat het model kan halen `bauer2021data`. Stel definities op met analisten en bespreek ze opnieuw als labelaars onderling verschillen.
- **Expertstudie met meerdere taken:** test niet enkel of experts het model geloven, maar ook (1) realisme (kunnen ze echte van gegenereerde situaties onderscheiden?), (2) voorspellingen (komen hun keuzes overeen met het model?), (3) retrieval (vinden ze opgehaalde situaties gelijkaardig?) en (4) nut van aanbevelingen (verbetert de aanpassing de situatie?); kies experts met verschillende rollen en toets per expert en tussen experts `wang2024tacticai`. Vertaalbaar naar profielen (vinden analisten gelijkaardige spelers ook gelijkaardig?) en matchupadviezen.
- **Validatie met coaches op dezelfde situaties:** laat enkele coaches (bv. 4) dezelfde situaties (bv. 60, gespreid over spelfasen) beoordelen op een vaste schaal met vooraf afgesproken betekenis; vergelijk de correlatie model-coach met die tussen coaches, en test wie de werkelijke uitkomst beter voorspelt `dick2022receive`. Rechtstreeks overdraagbaar naar het beoordelen van duels of mismatches.
- **Validatie met paren:** leg experts paren spelers voor (wie is sterker/sneller, of gelijk) en meet de overeenkomst met het model, opgesplitst naar rangafstand. Zo kan je zonder ground truth valideren; verwacht een lage overeenkomst bij spelers die dicht bij elkaar staan, want ook de experts zijn het daar oneens `pappalardo2019playerank`.
- Automatische classificatie haalde een overeenkomst met experts die vergelijkbaar is met die tussen twee experts, maar de overeenkomst tussen experts zelf was slechts matig (kappa 0,393 bij twee observatoren) [via herold2019machine: Horton et al. (2015)]. Laat dus meerdere analisten beoordelen en meet hun onderlinge overeenkomst `herold2019machine`.
- Gebruik de **subjectzijde van het Lens Model**: laat analisten profielen/mismatches beoordelen op basis van fysieke metrieken (≤ 7 cues), schat hun beoordelingsbeleid (*bₛ*) en consistentie (*Rₛ*), en vergelijk met de modelscores. Kan zonder prestatiecriterium `peringa2025uniform`.
- Aandachtspunten uit de studie: 50 beoordelingen per expert is klein (overfitting); bij één positie is de taak makkelijker consistent dan bij meerdere posities `peringa2025uniform`.
- Experts verzetten zich soms tegen gestandaardiseerde procedures; laat hen bv. eigen wegingsregels opstellen om de acceptatie te verhogen [via peringa2025uniform: Neumann et al. (2021)]. Acceptatie van voorschrijvende analyse hangt ook af van haalbaarheid, complexiteit en bruikbaarheid `houtmeyers2021managing`.
- **Menselijke baseline:** laat analisten dezelfde taak doen als het model (8 analisten, 30 corners, top-3 nominaties: 23,75% ± 4,52% tegenover ~48% voor de modellen) `groom2026machine`. Let op: de analisten kregen enkel een statisch beeld, wat de taak voor hen moeilijker maakt.
- Bespreek de modeloutput (profielkwadranten) met coaches om clusters te benoemen: zo werden zonespelers herkend `groom2026machine`.

### Lit. 2.6 / Ethische reflectie
- Gestandaardiseerde beoordeling is transparanter (indicatoren communiceerbaar naar spelers) en eerlijker (dezelfde procedure voor iedereen) `peringa2025uniform`.
- Expertkennis is gevoelig voor cognitieve biases zoals confirmation bias `houtmeyers2021managing`.
- Oordelen over talent worden beïnvloed door factoren die los staan van prestatie (huidskleur, reputatie, maturiteit, geboortemaand) `bergkamp2019methodological`.
- Bij Belgische jeugdinternationals is er een RAE t.e.m. U18: fysieke profielen van jeugdspelers kunnen vertekend zijn door maturiteit en geboortekwartaal. Overweeg om dat te vermelden of te corrigeren, en benoem het als ethisch risico als profielen gebruikt worden voor selectie `billen2022careers`.
- Trackingdata wordt bij de RBFA gepseudonimiseerd opgeslagen (interne tracking-ID's); volledige anonimisering is niet haalbaar zonder bruikbaarheid te verliezen, dus transparantie naar spelers is aangewezen `pintelon2026aigestuurde`.
- Risico dat een spelersscore (daar de DQS) buiten de coachingcontext gebruikt wordt, bv. bij transfers of contracten; hetzelfde geldt voor fysieke profielscores. Het systeem als gesprekspartner van de coach, niet als autoriteit `pintelon2026aigestuurde`.
- Zelfs een valide procedure (r = .4) mist bij een lage base rate de meerderheid van de geschikte spelers (73.5% in het rekenvoorbeeld): realistische verwachtingen communiceren naar staf en spelers `bergkamp2019methodological`.

---

- Trustworthy AI als kader: interpreteerbaarheid, fairness en transparantie zijn niet meetbaar met accuraatheid of ROC; modellen uit mannelijke topcompetities zijn niet zomaar overdraagbaar naar andere populaties (voor deze masterproef: jeugd en nationale ploegen) `olthof2026perspectives`. Meer data verzamelen vraagt aandacht voor de rechten van atleten [via olthof2026perspectives: West et al. (2024)].
## 4. Synthese: technieken en tools

| Techniek / tool | Sterktes | Beperkingen | Benodigde data | Bron |
|---|---|---|---|---|
| Lens Model (subject + ecologie) | Maakt weging en consistentie van experts zichtbaar; vergelijkt met optimale combinatie | Vereist kwantificeerbare cues en voor accuraatheid een prestatiecriterium; kleine n per expert | Cues, expertoordelen, (criterium) | `peringa2025uniform` |
| Dominance analysis | Relatief belang bij gecorreleerde variabelen | Rekenintensief bij veel variabelen | Regressiemodel | `peringa2025uniform` |
| PCA / datareductie | Beschrijft gecorreleerde metrieken efficiënter | Componenten minder interpreteerbaar | Veel gecorreleerde metrieken | `houtmeyers2021managing` |
| Split-sample validatie | Detecteert overfitting | Minder data voor training | Voldoende observaties | `houtmeyers2021managing` |
| Needleman-Wunsch-synchronisatie (DataBallPy) | Snel (seconden), provider-onafhankelijk, learning-free | Validatie in aparte paper; SkillCorner-ondersteuning nog na te gaan | Event- + trackingdata | `oonk2026databallpy` |
| Regelgebaseerde synchronisatie van schoten (aftrap, bal binnen 2 m, gewogen afstand) | Eenvoudig; 0,23 s afwijking; 95,9% binnen 0,3 s | Enkel voor schoten getest; 3,4% niet synchroniseerbaar; gewichten via grid search op gelabelde data | Event + tracking, kleine gelabelde set | `anzer2021goal` |
| xG met XGBoost op tracking- + eventfeatures (+ SHAP) | AUC 0,823, goed gekalibreerd, interpreteerbaar via SHAP, features met experts bepaald | Balhoogte onnauwkeurig; geen kansen zonder schot; data niet openbaar | Gesynchroniseerde tracking + events, veel schoten | `anzer2021goal` |
| Pitch control / pressure (DataBallPy) | Kant-en-klaar, kwantificeert ruimte en druk | Aannames van het onderliggende model | Trackingdata (+ snelheden) | `oonk2026databallpy` |
| Correctie voor range restriction | Schat het verband in de onbeperkte populatie | Vereist variantie van de volledige kandidatenpool; nog niet toegepast in talentonderzoek | Predictorscores van alle kandidaten | `bergkamp2019methodological` |
| Spearman-pitch control met TTI (uniforme parameters) | Fysisch interpreteerbaar; per frame berekenbaar, cachebaar | Zelfde vmax (5,0 m/s) en reactietijd (0,7 s) voor iedereen: fout bij snelheidsverschillen | Tracking (posities + snelheden) | `pintelon2026aigestuurde` |
| Fysica-gebaseerd passmodel (TTI + time-to-control, Spearman et al.) | Interpreteerbare parameters; gefit op echte passes met likelihood; geeft per speler de kans om een pass te ontvangen en een pitch control function; basis van latere drukmaten | vmax/amax voor iedereen gelijk (niet gerapporteerd); onderschat de slaagkans (67,9% vs. 78,9%); vereenvoudigde balfysica; één ploeg, één seizoen | Tracking 25 fps + events (synchronisatie) | `spearman2017physics` |
| Gepersonaliseerde pitch control (voorstel) | Koppelt fysieke profielen aan ruimtecontrole en duels | Niet geïmplementeerd of gevalideerd in de bron | Tracking + spelersspecifieke topsnelheid, versnelling, vermoeidheid | `pintelon2026aigestuurde` |
| Datagedreven bewegingsmodel per speler (Brefeld et al.) + pitch control | Individuele capaciteiten zonder fysische formules; realistischere zones; beter voor voorspelling met space quality | Veel data per speler nodig; zwaar om te berekenen; individuele verschillen niet gevalideerd | Tracking (veel wedstrijden per speler) | `martens2021space` |
| Availability met geleerd bal- en bewegingsmodel (GRMDN) | Combineert balfysica, bereikbaarheid, onderschepping en uitvoeringsfouten; beter dan fysicamodel en coaches | Niet speler-specifiek; geen druk op de passer; rekenintensief; gevoelig voor fouten in de balpositie | Tracking met balhoogte + events | `dick2022receive` |
| Supervised detectie van een tactisch patroon (XGBoost + expertfeatures + SHAP) | Veel beter dan regelgebaseerde drukmaten; interpreteerbaar; schaalbaar naar duizenden wedstrijden | Vraagt duizenden gelabelde situaties; labelbetrouwbaarheid begrenst; features op vaste tijdstippen | Gesynchroniseerde tracking + events + balbezit, labels van experts | `bauer2021data` |
| TacticAI (GATv2 + D2-equivariantie, generatief model) | Data-efficiënt; voorspelt, zoekt op en genereert aanpassingen; uitgebreid gevalideerd met experts | Enkel corners en één moment; moeilijk te reproduceren (~47% vs. ~78% top-3); grote rekenkost | Hoogwaardige tracking + lengte/gewicht | `wang2024tacticai` |
| Pitch value (geleerde defensieve invloed × nabijheid tot doel) en space quality | Waardeert ruimte zonder EPV-model; enkel tracking nodig | Neemt aan dat verdedigers gemiddeld de juiste ruimte dekken | Tracking (± 34 miljoen observaties) | `martens2021space` |
| Space generation (SGrec/SGpas) | Krediet voor ruimte maken aan ontvanger of passer; sterk verband met npxG | Enkel op passmomenten; zegt niets over wat de speler met de ruimte doet | Tracking + events | `martens2021space` |
| Bezitsdetectie uit tracking (Vidal-Codina et al.) | Werkt zonder eventdata (realtime, rust) | Vaste drempels (1,5 m; 10°; 5 m/s) | Tracking speler + bal | `pintelon2026aigestuurde` |
| xG/xPass met XGBoost + isotone kalibratie | Goede discriminatie (AUC 0,817 / 0,930), gekalibreerde kansen | xG op andere data dan xPass (domain shift) | Event + tracking; StatsBomb voor schoten | `pintelon2026aigestuurde` |
| EV per passoptie + ΔEV / DQS | Vergelijkt gespeelde met beste optie in dezelfde situatie; positie-onafhankelijk bedoeld | Heuristische gewichten; geen matchcontext; counterfactual; instabiel bij lage EV | Event + tracking, xG/xPass, pitch control | `pintelon2026aigestuurde` |
| Wordalisation (4 stappen, LLM) | Maakt modeloutput leesbaar voor coaches | Drempels voorlopig heuristisch; framing moet expliciet per scenario | Modeloutput + populatieverdeling | `pintelon2026aigestuurde` |
| Split-half / seizoen-op-seizoen-correlatie | Eenvoudig, interpreteerbaar maat voor betrouwbaarheid | Chronologische split binnen een seizoen vertekend (blessures, kalender); vraagt minimum speeltijd | Indicator per speler over ≥ 2 periodes | `davis2024methodology` |
| Nearest-neighbour over seizoenen | Test of een multidimensioneel profiel een speler herkenbaar terugvindt | Afhankelijk van afstandsmaat en populatie | Profielvectoren in opeenvolgende seizoenen | [via davis2024methodology: Decroos & Davis (2019)] |
| Groepsgewijze cross-validatie (walk-forward, subject-level, leave-one-competition-out) | Vermijdt lekken door temporele afhankelijkheid en zelfde speler | Minder trainingsdata per fold; seizoenen lopen niet overal gelijk | Tijd-, speler- of competitie-ID | `davis2024methodology` |
| Hiërarchische modellen / multicalibratie | Vangen herhaalde metingen en groepsstructuur (positie, ploeg) op | Complexer te fitten en uit te leggen | Spelers- en groeps-ID's | `davis2024methodology` |
| Face validity + expertvalidatie | Meet vertrouwen en bruikbaarheid in de praktijk | Toegang tot experts; vaak niet publiceerbaar; zwakker voor defensie | Experts (bv. RBFA-analisten) | `davis2024methodology` |
| Modelverificatie (bv. Veritas voor tree ensembles) | Vindt labelfouten en onrealistisch gedrag buiten de data | Je moet weten wat te zoeken; iteratief | Getraind model + domeinkennis | `davis2024methodology` |
| Taylor-Russell-utiliteitsmodel | Vertaalt validiteit naar praktisch nut (success ratio) | Dichotomiseert het criterium; base rate moeilijk te schatten (eventueel via experts) | Validiteit, selectieratio, base rate | `bergkamp2019methodological` |
| Unsupervised clustering van rollen/patronen uit tracking (k-means, EM, minimum-entropiepartitionering) | Geen labels nodig; rollen per tijdsvenster i.p.v. vaste posities | Enkel technisch-tactisch toegepast; interpretatie van clusters nodig | Tracking | [via herold2019machine: Bialkowski et al. (2014)] |
| Ghosting (deep imitation learning) | Referentiegedrag (gemiddelde ploeg) om werkelijke posities mee te vergelijken | Commerciële conferentie, weinig kritisch getoetst; vraagt veel data | Een seizoen tracking | [via herold2019machine: Le et al. (2017)] |
| OBSO | Waardeert spelers zonder bal; combineert bereikbaarheid, controle en scoringskans | Geen rekening met verdedigende druk, speelsnelheid of afwerkvaardigheid | Tracking | [via herold2019machine: Spearman (2018)] |
| Rolclustering met k-means op zwaartepunten (+ silhouette, hybride rollen) | Eenvoudig, schaalbaar, interpreteerbaar (8 rollen met namen door scouts); rollen per wedstrijd | Enkel gemiddelde positie; geen verschil tussen bv. back en vleugelspeler aan dezelfde kant | Event- of trackingposities | `pappalardo2019playerank` |
| PlayeRank-rating (gewichten via SVM op winst, EWMA over wedstrijden) | Multidimensioneel, rolbewust, geen ground truth nodig | Winst als proxy; lineaire gewichten gelijk voor alle rollen; geen acties zonder bal | Eventdata | `pappalardo2019playerank` |
| Expertvalidatie met paren spelers (concordantie) | Valideert een ranking zonder ground truth; resultaat per rangafstand | Weinig experts (3); experts onderling vaak oneens | Experts, rankings | `pappalardo2019playerank` |
| Versatiliteit (entropie van rollen) | Kwantificeert flexibiliteit van een speler | Hangt af van de rolclustering | Rollen per wedstrijd | `pappalardo2019playerank` |
| Spelfasedetectie (1D-k-means op verdedigingslinies, K = 3) | Eenvoudig, per frame, enkel tracking nodig; geeft tactische context | Vaste K = 3 linies; regelgebaseerde drempels (25 m, ≤ 7 / ≤ 2 spelers) | Tracking (alle spelers + bal) | `gregory2022influence` |
| Tortuositeit (1 − rechte/afgelegde afstand, 3 s) | Eenvoudige maat voor de vorm van een loop, aanvulling op snelheid/versnelling | Benadering; vensterlengte arbitrair; niet gevalideerd in voetbal | Tracking | `gregory2022influence` |
| COD-detectie met ML (features uit 2D-tracking + piekdetectie, expertlabels) | Telt richtingsveranderingen als gebeurtenissen, met intensiteitsklasse; enkel posities nodig | Vraagt expertlabels; veel fout-positieven; enkel in tennis gevalideerd | Tracking 25 Hz + gelabelde video | `giles2020machine` |
| Wasserstein-afstand tussen verdelingen | Effectgrootte voor volledige verdelingen; vergelijkbaar tussen analyses van dezelfde metriek | Niet vergelijkbaar tussen metrieken; geen drempel voor "relevant" | Verdelingen per frame | `gregory2022influence` |
| Geïntegreerde fysiek-tactische codering (HI-runs + tactisch doel + zone) | Verklaart *waarom* er hard gelopen wordt; onderscheidt niveaus waar volumes dat niet doen; interpreteerbaar voor coaches | Manueel (350 uur voor 50 wedstrijden), één codeur, niet schaalbaar; hoge variabiliteit (CV 48%) | Tracking + video (of event/tracking voor automatische benadering) | `ju2023tier` |
| Gespecialiseerde rolindeling (manueel: gemiddelde positie + heatmap + video) | Gevoeliger dan algemene posities (FB vs. WB −34%/+15% HI-afstand); goede interbeoordelaarsbetrouwbaarheid (κ = 0,84) | Arbeidsintensief, subjectief, kleine groepen; volgens de auteurs te automatiseren met ML | Tracking + video | `ju2023contextualised` |
| Automatische contextualisering van HI-runs (SkillCorner + StatsBomb) | Schaalbaar (Big-5), tegenstander-afhankelijk (zones t.o.v. het blok), rollen per seconde, percentielen binnen de rol | Regels en drempels niet volledig gerapporteerd of gevalideerd; geen onzekerheid; preprint | Broadcast tracking + events, EPV-model | `llana2022worth` |
| Runsegmentatie van dal tot dal (Pons et al.) | Eenvoudig; geeft begin, piek en einde per run voor context | Gevoelig voor afvlakking en ruis; niet gevalideerd in de bron | Snelheid per frame | `llana2022worth` |
| Formatiedetectie via sjablonen (Shaw & Glickman; toegepast) | Rollen per seconde i.p.v. vaste posities | Beperkt tot bekende systemen; vereenvoudigd tot 6 rollen | Tracking | `llana2022worth` |
| Formaties meten en clusteren (gemiddelde onderlinge vectoren, Wasserstein + Kuhn-Munkres, Ward-clustering, Bayesiaanse classificatie) | In en uit balbezit apart; onafhankelijk van het zwaartepunt; vergelijkt vormen los van compactheid (schaalfactor); detecteert tactische wissels; rol per speler per periode | Vensters van 2 min mengen fasen; aantal clusters (20) niet onderbouwd; geen kwantitatieve validatie; geen snelheden | Tracking (posities) + balbezit | `shaw2019dynamic` |
| Formaties clusteren via Delaunay-adjacentie (Ward per seconde, gemiddelde formatie + rolnummers) | Onafhankelijk van schaal; maakt positiewissels en transities tussen varianten zichtbaar; eenvoudig (scipy) | Gemiddelde formaties manueel ingedeeld; geen tegenstanders; enkel eerste helften zonder wissels; geen validatie | Tracking (posities) | `narizuka2018clustering` |
| EPV added per HI-run + OLS met spelerdummies | Waarde van fysieke inspanning per speler, gecorrigeerd voor hoek en afstand | Geen onzekerheid, geen controle voor tegenstander/situatie | Tracking + EPV-model | `llana2022worth` |
| Niveauvergelijking via eindrangschikking (ANOVA + effectgroottes) | Eenvoudig, link fysiek ↔ succes | Grove uitkomstmaat; herhaalde metingen per ploeg genegeerd; veel vergelijkingen | Wedstrijddata + eindklassement | `ju2023tier` |
| Gemiddelde versnelling/vertraging (Ave Acc/Dec) | Geen drempel; betrouwbaar (CV 1,2% bij 10 Hz); onderscheidt posities | Mengt lage en hoge versnellingen (zegt niets over explosieve acties apart); getest met GPS in rugby league | Snelheid per frame (GPS of tracking) | `delaney2018importance` |
| Versnelling-snelheidsprofiel in situ (A0, S0) | Capaciteit per speler zonder test; interpreteerbaar; lineair en redelijk betrouwbaar; direct bruikbaar in time-to-intercept | Proof of concept met GPS (13 spelers); gevoelig voor signaalkwaliteit; enkel voorwaartse versnelling; nog niet op tracking of wedstrijden getest | Snelheid per frame over meerdere sessies Per sessie berekenbaar, maar dan sterk afhankelijk van de context (wedstrijd > training) `alonsocallejo2022effect`. | `morin2021individual`, `alonsocallejo2022effect` |
| Percentage acceleration (actie / amax bij dezelfde beginsnelheid) | Corrigeert de bias van absolute drempels; individuele drempels mogelijk; betrouwbaar (CV 5-11%) | amax uit een aparte sprinttest; enkel tot 15 km/u getest; enkel U18 | Snelheid en versnelling per actie + referentie-amax per beginsnelheid | `sonderegger2016challenge` |
| Drempelmaten van versnellingen (tellingen, tijd, afstand boven 1/2/3 m/s²) | Intuïtief, veel gebruikt | Minder betrouwbaar, vooral tijd/afstand boven hoge drempels en bij 5 Hz; afhankelijk van systeem | Snelheid per frame, voldoende samplefrequentie | `delaney2018importance` |
| Piekperiodes via voortschrijdend gemiddelde (1-10 min) | Meet de zwaarste fase; toont dat snelheid en versnelling apart pieken | Keuze van vensterlengte beïnvloedt de conclusie | Tijdreeks per speler Power law (piek bij 1 min + helling) vat het hele bereik samen in twee parameters, met zeer goede fit (r ≈ 0,98) `delaney2018modelling`. | `delaney2018importance`, `delaney2018modelling` |
| Normalisatie voor balbezit (KPI / tijd in de fase) | Eenvoudig; corrigeert voor ploegsterkte en speelstijl; kan de richting van verbanden omkeren; ruw + genormaliseerd samen verbetert ML-modellen | Op seizoensniveau grof (gemiddeld balbezit); keuze van de noemer bepaalt de interpretatie | Balbezit per ploeg (of per wedstrijd/fase) | `phatak2022context` |
| Meta-metrieken (discriminatie, stabiliteit, onafhankelijkheid) + bootstrap | Scheiden signaal van toeval; maken metrieken onderling vergelijkbaar; helpen redundante metrieken schrappen | Interpretatie hangt af van de beslissing; enkel op seizoensniveau gedemonstreerd; geen voetbal | Metrieken per speler en seizoen (meerdere seizoenen) + schatting van steekproefvariantie | `franks2016meta` |
| Snelheid/versnelling als centrale differentie over ±Δ frames + exploratieve controle | Eenvoudig; venster afstembaar op meetfout en sport; maakt ruis zichtbaar | Geen formele keuze van Δ; afweging ogenblikkelijk vs. gemiddeld; versnelling gevoeliger | Posities per frame (bv. 10 Hz) | `wu2023calculation` |
| In-game winstkansmodel (Bayesiaans, tijdsafhankelijke coëfficiënten) | Continue, goed gekalibreerde wedstrijdcontext i.p.v. enkel de stand, ook op het einde | Enkel eventfeatures; goals van beide ploegen onafhankelijk verondersteld; vergt veel wedstrijden | Event (stand, kaarten, kansen, xT, duels) + Elo | `gregory2022influence`, `robberechts2021bayesian` |
| Opgesplitste EPV (actiekeuze × waarde van pass, balvoering, schot) | Gekalibreerd, interpreteerbaar per component, realtime, ook voor niet-gespeelde opties | Veel modellen te trainen; geen speler-/ploegfeatures of matchcontext; oude EPL-data | Gesynchroniseerde tracking + event, veel wedstrijden | `fernandez2021framework` |
| SoccerMap (fully convolutional netwerk, leren uit één pixel) | Volledige kansoppervlakken over het veld voor pass-slaagkans, -keuze en -waarde | Rekenintensief (~400.000 parameters); geen code beschikbaar in de paper | Tracking als lagen van 104×68 | `fernandez2021framework` |
| Dynamic pressure lines (complete-linkage, k = 3) + outplayed players | Eenvoudige, dynamische definitie van linies en blok; formatie afleidbaar | Vaste k; geen validatie van de linies zelf | Tracking (posities) | `fernandez2021framework` |
| Verdedigende zones via dynamische formatie + Voronoi (passes in de rug) | Label-vrij, per frame, open spel; wijst verantwoordelijkheid toe aan één verdediger; eenvoudig te communiceren (videoclips) | Niet gevalideerd; één verdediger per zone (geen gedeelde verantwoordelijkheid); 'in de rug' enkel via afstand tot doel; geen fysieke kenmerken | Tracking (verdedigers), events (passes) | `llana2020right` |
| Off-ball advantage-classifier (XGBoost op EPV-features) | Detecteert potentiële, niet-gespeelde passes met waarde; analyse per fase en t.o.v. het blok | Geen AUC; label hangt af van de uitkomst van de actie; afhankelijk van een EPV-model; één ploeg | Tracking + events + EPV-model | `llana2020right` |
| Effective value added | Verdeelt de eind-EPV over de acties met positieve waarde; aggregeerbaar per speler of verdediger (frequentie vs. ernst) | Negatieve acties genegeerd; afhankelijk van het EPV-model; geen onzekerheid | EPV per actie | `llana2020right` |
| EPV added (on- en off-ball) | Waardeert elke actie en elke positie zonder bal; aggregeerbaar per speler of spelerpaar | Hangt af van de kwaliteit en context van het EPV-model | EPV-model + tracking | `fernandez2021framework` |
| VAEP (CatBoost op SPADL-acties) | Waardeert alle balacties met context; per 90 min en per actietype aggregeerbaar; open source (socceraction); enkel eventdata nodig | Enkel balacties; geen grondwaarheid; ratings hangen af van ploeg en competitie; geen tracking- of fysieke features | Event (Opta, Wyscout, StatsBomb) | `decroos2019actions` |
| ECE + temperature scaling | Meet en herstelt kalibratie van kansmodellen | Afhankelijk van het aantal bins | Validatieset | `fernandez2021framework` |
| CDHMM voor mandekking/zonedekking | Label-vrij, interpreteerbare toestanden, tijdsgebonden toewijzing, covariaten (o.a. lengte/gewicht) in de overgangen | Enkel corners; geen niet-betrokken-toestand; geometrische verblijfsduren; zeldzame wissels moeilijk te schatten | Tracking (posities, snelheden) + lengte/gewicht; veel sequenties per ploeg | `groom2026machine` |
| Hongaars algoritme (Kuhn-Munkres) | Optimale één-op-één-toewijzing (spelers ↔ zones of spelers ↔ tegenstanders) | Hard, geen onzekerheid | Afstandsmatrix | `groom2026machine` |
| Rolgeconditioneerde expected ghost + GCA | Contrafactische vergelijking met een realistisch alternatief binnen dezelfde rol; houdt druk op de passer en moeilijkheid constant | Ghost = strikte mandekking, geen globaal optimum; enkel ontvangstkans empirisch getest | CDHMM + uitkomstmodel (ontvangst, xT) | `groom2026machine` |
| Rolprofielmetrieken (attention, evasion, switch rate, effectief aantal) | Interpreteerbaar voor coaches, kwadrantenplots | Hangt af van de kwaliteit van de toewijzing; enkel corners | Toewijzingen per frame | `groom2026machine` |
| GNN voor eerste ontvanger (gecanonicaliseerd MLP + GATv2 vs. D2-equivariant) | Verslaat analisten ruim (top-3 ~48% vs. 23,75%) | Veel lager dan het origineel TacticAI-artikel (~75%); afhankelijk van de alignering van events | Tracking op het moment van levering + lengte/gewicht | `groom2026machine` |

---

## 5. Gaps en open punten

### Stand per topic (29 november 2026, afgesloten)

| Topic | Aantal | Kernbronnen (relevantie 3) | Wat de literatuur biedt | Wat ontbreekt (gap) |
|---|---|---|---|---|
| A. Fysieke indicatoren | 13 | `ju2023tier`, `ju2023contextualised`, `llana2022worth`, `morin2021individual`, `alonsocallejo2022effect`, `bradley2018current` | Output per positie, rol, formatie en fase; HI-runs met tactisch doel; versnellings-, sprint- en AS-profielen; richtingsveranderingen (tennis) | Capaciteitsprofielen uit wedstrijdtracking (i.p.v. GPS/training) en richtingsverandering in voetbal |
| B. Meten, betrouwbaarheid, normalisatie | 10 | `davis2024methodology`, `franks2016meta`, `carling2016match`, `mortensen2020estimating`, `wu2023calculation` | Normalisatie (effectieve tijd, balbezit), variabiliteit tussen wedstrijden, meta-metrieken, afleiden van snelheid, broadcast buiten beeld | Betrouwbaarheid van **capaciteits**maten uit (broadcast)tracking over wedstrijden en seizoenen |
| C. Profilering en rolclustering | 3 | `shaw2019dynamic` | Rollen via k-means op eventposities, formatiesjablonen uit tracking | Clustering van **fysieke** profielen per rol |
| D. Matchups en mismatches | 10 | `groom2026machine`, `martens2021space`, `spearman2017physics`, `llana2020right`, `wu2023new` | Wie dekt wie (corners, zones in open spel), pitch control/time-to-intercept, onderschepping, druk | Een **fysieke** duelmismatch gedefinieerd en gevalideerd, duelparen in open spel |
| E. Link met uitkomst | 6 | – | xG, EPV, VAEP, winstkans, kalibratie | Link tussen fysieke (mis)match en duel- of kansuitkomst; fysieke volumes onderscheiden succes niet |
| F. Jeugd, talent, ethiek | 13 | – | Methodologie van talentidentificatie, expertoordeel vs. data, biases, RAE | Context en ethiek; geen fysieke wedstrijdprofielen bij jeugd |
| X. Kaders | 3 | – | Descriptive → prescriptive, samenwerking computer- en sportwetenschap, big data | – |

### Kerngaps per onderzoeksvraag (vertrekpunt voor de gap-alinea's)

- **Profielen (OV1):** fysieke profielen worden in de literatuur als **output** (volumes per positie) gerapporteerd; capaciteit per speler (topsnelheid, A0/S0, deceleratie, richtingsverandering) uit **wedstrijdtracking** en de **stabiliteit** ervan zijn nauwelijks onderzocht `morin2021individual`, `alonsocallejo2022effect`, `carling2016match`, `franks2016meta`. Fysieke rolclustering ontbreekt `pappalardo2019playerank`, `shaw2019dynamic`.
- **Mismatches (OV2):** modellen voor ruimte en onderschepping gebruiken dezelfde vmax/reactietijd voor iedereen `pintelon2026aigestuurde`, `dick2022receive`, `bekkers2025pressing`; matchups worden afgeleid bij corners `groom2026machine` of via zones zonder fysieke kenmerken `llana2020right`. Een duelmismatch op basis van individuele capaciteit is open; `martens2021space` en `wu2023new` tonen dat gepersonaliseerde bewegingsmodellen haalbaar zijn.
- **Uitkomst (OV3):** waarde- en kansmodellen (xG, EPV, VAEP) bevatten geen fysieke kenmerken `anzer2021goal`, `fernandez2021framework`, `decroos2019actions`; fysieke volumes onderscheiden succesvolle ploegen niet `carling2013interpreting`, `ju2023tier`. Of fysieke mismatches duels of kansen verklaren, is open.
- **Data (SkillCorner/RBFA):** broadcast tracking mist spelers buiten beeld, vooral verdedigers `mortensen2020estimating`; afgeleide snelheid en versnelling hangen af van het gekozen venster `wu2023calculation`. Een validatie van echte broadcast tracking voor fysieke capaciteiten ontbreekt.

### Gaps en open punten per bron
- Gap: pitch control en looplijnmodellen op RBFA-data gaan uit van **identieke fysieke capaciteiten** voor alle spelers (vmax 5,0 m/s, reactietijd 0,7 s) `pintelon2026aigestuurde`. Pitch control met een datagedreven bewegingsmodel per speler bestaat al (`martens2021space`, Bundesliga), maar wordt daar niet gebruikt om duels of mismatches te meten, en de individuele verschillen worden niet gevalideerd. Die bewegingsmodellen, of de A0/S0-parameters uit een versnelling-snelheidsprofiel (`morin2021individual`), gebruiken om een duelmismatch te definiëren (OV2) blijft een concrete bijdrage. Brefeld et al. (2019) en Vermeulen (2025) zijn niet gelezen (zoekfase afgesloten); enkel via `martens2021space` en `pintelon2026aigestuurde` bekend. Ook `olthof2026perspectives` noemt het ontbreken van individuele kenmerken (maximale snelheid) in pitch control als open punt. `wu2023new` stelt een pitch control-model voor met parameters voor spelerspecifieke maximale snelheid en versnelling (enkel abstract gelezen; hoe vaak die parameters echt per speler geschat worden, is na te gaan).
- Gap: het prescriptieve RBFA-systeem werd **niet formeel gevalideerd** met experts `pintelon2026aigestuurde`; een expertvalidatie (Taak 7) zou de eerste in deze context zijn.
- Gap: EPV-modellen gebruiken geen spelerspecifieke kenmerken; de auteurs noemen speler- en ploegfeatures zelf als uitbreiding `fernandez2021framework`. Of fysieke mismatches (OV2) waardeverandering in het bezit verklaren bovenop de positionele context, is dus open (OV3).
- Gap: VAEP waardeert enkel **balacties** op eventdata en kent geen fysieke of trackingfeatures `decroos2019actions`; de waarde van fysieke duels en van gedrag zonder bal (bv. een verdediger die in een sprint wordt geklopt) valt erbuiten (OV3).
- Gap: xG-modellen met trackingfeatures gebruiken context (druk, positie van verdedigers en doelman) maar geen fysieke kenmerken van de betrokken spelers; de auteurs stellen zelf lengte en sprongcapaciteit voor bij kopballen `anzer2021goal`. Of fysieke mismatches (bv. in de lucht) de kans op een doelpunt beïnvloeden, is open (OV2-OV3).
- Gap: de standaard drukmaat hangt enkel af van afstand en hoek tot het doel, niet van de snelheid of fysieke capaciteit van verdediger en aanvaller `andrienko2017visual`. `bekkers2025pressing` neemt snelheid en richting wel mee, maar met dezelfde vmax en reactietijd voor iedereen en zonder validatie. Een drukmaat die rekening houdt met fysieke profielen (wie kan het duel nog winnen?) is open (OV2).
- Gap: geleerde bewegings- en onderscheppingsmodellen beschrijven de gemiddelde speler, met dezelfde lengte en vaardigheid voor iedereen `dick2022receive`. Een onderscheppings- of duelmodel met spelerspecifieke fysieke parameters is open (OV1 → OV2).
- Gap: tactische patronen zoals counterpressing worden gedetecteerd met de snelheid van de ploeg als feature `bauer2021data`, maar niet met de fysieke capaciteit van de individuele spelers. Of fysieke mismatches tussen verdedigers en aanvallers het succes van zulke transities bepalen, is open (OV2-OV3).
- Gap: modellen voor standaardsituaties gebruiken enkel lengte en gewicht als fysieke kenmerken `wang2024tacticai`; luchtsterkte, sprongkracht of snelheid van individuele spelers in duels in de zestien zijn niet meegenomen (OV1 → OV2).
- Gap: matchups worden label-vrij afgeleid bij **corners**; voor open spel noemen de auteurs het zelf toekomstig werk `groom2026machine`. Een matchupmodel voor open spel (duels tussen back en vleugelspeler) is nodig voor OV2. `llana2020right` wijst in open spel wel zones toe aan verdedigers (dynamische formatie + Voronoi), maar zonder validatie en zonder fysieke kenmerken; of fysieke mismatches verklaren wie in de rug bespeeld wordt, is open (OV2 → OV3).
- Gap: in het matchupmodel zijn de enige fysieke kenmerken lengte en gewicht, en hun effect wordt niet gerapporteerd `groom2026machine`. Fysieke **capaciteit** (topsnelheid, acceleratie, richtingsverandering) als bepalende factor in duels is open (OV1 → OV2).
- SkillCorner/broadcast tracking wordt gebruikt door `llana2022worth` (pijplijn en profielen). `mortensen2020estimating` onderzoekt het probleem van spelers buiten beeld, maar enkel met een **gesimuleerde** camera op multicameradata: volumes zijn goed te schatten, zeldzame high-intensity metrieken minder (CV ~0,3), verdedigers het slechtst. De nauwkeurigheid van echte broadcast tracking (kalibratie, occlusie, afgeleide snelheid en versnelling) blijft onbesproken in de verwerkte bronnen. Relevant voor Lit. 2.2 en de keuze van metrieken (Taak 3).
- Gap: volgens een systematic review over tactische analyse is optische tracking minder nauwkeurig voor afgelegde afstand bij richtingsveranderingen (±2,5 m) dan voor posities [via goes2021unlocking: Mara et al. (2017)]; een eigen bron over de nauwkeurigheid van fysieke metrieken uit optische of broadcast tracking ontbreekt nog (Lit. 2.2).
- Gap: de ML-literatuur over voetbal tot 2018 richt zich op technisch-tactische aspecten van aanvalsspel; **fysieke** metrieken en profielen komen er niet in voor, en veel studies hebben kleine samples zonder testset `herold2019machine`. Raakt OV1 en de evaluatieopzet van Taak 7.
- Gap: rolgebaseerde spelersbeoordeling (PlayeRank) gebruikt enkel eventdata; de auteurs noemen tracking-, GPS- en fysiologische features zelf als uitbreiding `pappalardo2019playerank`. Rolclustering met fysieke metrieken uit tracking is dus open (OV1).
- Gap: rollen en formaties uit tracking worden afgeleid uit posities alleen; de methode werd niet kwantitatief gevalideerd en gebruikt geen snelheden of fysieke kenmerken `shaw2019dynamic`. Rollen die ook fysieke eisen meenemen, en de stabiliteit van zo'n roltoewijzing per speler, zijn open (OV1).
- Gap: contextualisering van fysieke metrieken per spelfase is gedaan op positieniveau en enkel bij vrouwen (WK 2019); de auteurs noemen richtingsverandering en analyse per speler zelf als uitbreiding `gregory2022influence`. Fysieke eisen per rol **en** per fase, vergeleken met de capaciteit van individuele spelers, zijn open (OV1).
- Gap: **richtingsveranderingen** zijn een gevraagde profieldimensie, maar geen verwerkte bron meet ze in voetbal uit tracking; automatische detectie is enkel in tennis gevalideerd `giles2020machine`. Een COD-maat uit (broadcast)tracking voor voetbal en de betrouwbaarheid ervan zijn open (OV1).
- Gap: gecontextualiseerde HI-runs worden **manueel** gecodeerd (350 uur voor 50 wedstrijden) `ju2023tier`; `llana2022worth` automatiseert dat op SkillCorner-data, maar zonder validatie van de regels, onzekerheid of stabiliteit van de profielen over wedstrijden en seizoenen. Die stabiliteit (OV1) en de koppeling met duels (OV2) blijven open.
- Gap: gespecialiseerde rollen worden **manueel** toegekend; automatische classificatie met ML noemen de auteurs zelf als nodige volgende stap `ju2023contextualised`. Rollen automatisch afleiden uit tracking (clustering, Taak 3) en daarbinnen fysieke profielen normaliseren, is open (OV1).
- Gap: de betrouwbaarheid van versnellingsmaten is onderzocht **tussen GPS-toestellen** en in rugby league `delaney2018importance`; voor optische en broadcast tracking (SkillCorner) in voetbal, en voor de stabiliteit van wedstrijd tot wedstrijd per speler, ontbreekt dat in de verwerkte bronnen (OV1).
- Gap: het versnelling-snelheidsprofiel in situ is getest met GPS tijdens trainingen (13 spelers) `morin2021individual` en per sessie bij 25 spelers van één tweedeklasser, met hogere waarden in wedstrijden dan in trainingen `alonsocallejo2022effect`. Of het betrouwbaar af te leiden is uit wedstrijd**tracking** (optisch of broadcast/SkillCorner), hoe stabiel het is over een seizoen en hoe het zich verhoudt tot sprinttesten, is open (OV1).
- Gap: fysieke interactie met de tegenstander is enkel op **ploegniveau** gekwantificeerd (correlaties tussen acties van beide ploegen); individuele duels noemen de auteurs zelf als toekomstig onderzoek `ju2023tier` (OV2).
- Gap: methoden voor de **betrouwbaarheid** van indicatoren bestaan en zijn toegepast op technische indicatoren (VAEP, xT, minuten), maar niet op **fysieke profielen** of matchupmaten `davis2024methodology`; `franks2016meta` geeft daarvoor meta-metrieken (discriminatie, stabiliteit, onafhankelijkheid), maar paste ze toe op NBA- en NHL-statistieken, niet op fysieke metrieken. Stabiliteit over wedstrijden en seizoenen blijft dus open voor OV1.
- Gap: er is weinig onderzoek naar wanneer sportdata verouderd raakt (hoeveel seizoenen mee te nemen) `davis2024methodology`. Relevant voor de keuze van het aantal seizoenen in het baselinemodel.
- Gap: er bestaat nog geen gevalideerde **individuele, objectieve maat voor wedstrijdprestatie** die rekening houdt met ploegmaats en tegenstanders `bergkamp2019methodological`. Relevant voor de uitkomstmaat in OV3 en de context-afhankelijkheid in OV2.
- Gap: modellen van talentontwikkeling zoals `denhartigh2016dynamic` zijn theoretisch en gebruiken grove uitkomsten (doelpunten, caps); hoe **fysieke** wedstrijdprofielen zich individueel ontwikkelen over seizoenen is niet onderzocht. Raakt de stabiliteitsvraag van OV1.
- Gap: er zijn weinig valide methoden om het beslissingsgedrag van selectors te onderzoeken in een representatieve context `johnston2025take`. Raakt de opzet van de expertvalidatie met RBFA-analisten (Taak 7).
- Aandachtspunt (geen gap): bij de expertvalidatie kunnen de volgorde en de presentatie van informatie (anchoring, framing) en verwachtingen (confirmation bias) het oordeel van analisten sturen `mann2025framework`; houd daar rekening mee bij de opzet van Taak 7.
- Gap: volgens `kite2025player` blijven er belangrijke gaps in onderzoek naar talentselectie in academievoetbal, o.a. over cognitieve biases bij selectie. Enkel abstract gelezen; niet verder uitgewerkt (context voor Lit. 2.6).
- Gap die al te formuleren is: het Lens Model is nog weinig toegepast in sport `peringa2025uniform` en nog niet op **fysieke** tracking-metrieken of matchup-oordelen. Mogelijke bijdrage in Taak 7.
