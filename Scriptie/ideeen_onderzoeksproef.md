1. Adhv een machine learning model voorspellen hoeveel duels (grond en lucht) een speler gaat winnen op basis van physieke data, event data van vorige wedstrijden, positie, rol en de tegenstanders waar mee deze speler het meest in duel zal zijn (adhv formatie en trackings data van vorige wedstrijden)

2. Fysical consistency score = Hoe consistent preseteren spelers op fysiek vlak: Lopen ze altijd even veel of meer dan hun rol en positie verwacht? Winnen ze even veel of meer duels dan het machine learning model voorspeld dat ze zouden winnen?

3. Player profiles uitbreiden door te kijken hoe physiek een speler gepast is voor een rol, ipv enkel naar on en off ball acties te kijken.

---

## Uitwerking na feedback (28 november 2026)

> Herwerkte versie van de drie ideeën, getoetst aan de literatuur. Verwijzingen met een key (bv. `davis2024methodology`) zijn verwerkte bronnen. Verwijzingen als "leeslijst #43" komen uit `Literatuur_studie/leeslijst_snowballing.md`: die bronnen zijn **niet gelezen** (zoekfase afgesloten op 29 november 2026) en steunen enkel op de beschrijving in de leeslijst. Verwijzingen naar bronnen die intussen verwerkt zijn, zijn vervangen door hun key (29 november 2026). Technieken zonder bron (ICC, Spearman-Brown, SHAP) zijn standaardmethodes; voor het Hongaarse algoritme zie `groom2026machine`, `shaw2019dynamic`; voor stabiliteitsmaten zie de notities onderaan.

### Keuzes

- **Idee 3 is de basis.** Focus op fysieke **capaciteit** (wat een speler kan: topsnelheid, versnelling, ...) i.p.v. output (wat hij in een wedstrijd doet, sterk afhankelijk van tactiek en context).
- **Idee 2 wordt geen aparte onderzoeksvraag**, maar een stabiliteitstest binnen OV1: het bewijs dat de capaciteiten betrouwbaar zijn voor ze in OV3 gebruikt worden.
- **Idee 1 voorspelt de winkans van een duel** tussen twee spelers op basis van hun profielen. Een zeer lage of zeer hoge winkans = mismatch (mogelijke exploit). Een aparte vraag (OV2) bepaalt welke tegenstander een speler het vaakst in duel zal treffen.

### Onderzoeksvragen

- **OV1. Capaciteitsprofielen.** Welke fysieke capaciteiten (topsnelheid, versnelling, deceleratie, richtingsverandering) kunnen betrouwbaar uit trackingdata afgeleid worden, vanaf hoeveel wedstrijden, en hoe verhouden ze zich tot de fysieke eisen van een rol?
- **OV2. Duelparen.** In welke mate kan op basis van formatie en trackingdata voorspeld worden welke tegenstander een speler het vaakst in duel zal treffen?
- **OV3. Duelmismatch.** In welke mate voorspellen de capaciteitsprofielen van twee spelers de winkans van een grond- of luchtduel, en vanaf welk verschil is dat een bruikbare mismatch?

| | Input | Output |
|---|---|---|
| **OV1** | trackingdata | capaciteitsprofiel per speler + rol; welke capaciteiten betrouwbaar zijn en vanaf hoeveel wedstrijden |
| **OV2** | formaties + trackingdata | verwachte duelparen |
| **OV3** | profielen (OV1) + paren (OV2) | winkans per duel → mismatches |

Volgorde: OV1 → OV2 → OV3. OV1 is op zich al een bruikbaar resultaat; OV2 en OV3 bouwen erop verder.

---

### OV1: capaciteitsprofielen

**Stap 1. Trackingdata opschonen.** Uit posities (x, y) aan 25 Hz worden snelheid en versnelling berekend door af te leiden. Afleiden vergroot ruis sterk, dus eerst **filteren**.
- *Filter* (bv. Butterworth of Savitzky-Golay): strijkt kleine trillingen in de data glad zonder echte bewegingen weg te werken.
- *Plausibiliteitsdrempels*: waarden voor snelheid en versnelling die een mens niet kan halen, worden verwijderd.
- Elke keuze documenteren: de literatuur doet dit heel inconsistent (leeslijst #43). DataBallPy bevat hier functies voor `oonk2026databallpy`.

**Stap 2. Capaciteiten per speler berekenen.**

| Capaciteit | Uit tracking? | Hoe |
|---|---|---|
| Topsnelheid | Ja | Per wedstrijd de hoogste snelheid die minstens ~1 s aangehouden wordt (geen piek door ruis). Over alle wedstrijden een hoog *percentiel* (bv. de waarde waar 90% van de wedstrijdmaxima onder ligt), niet het absolute maximum: dat kan een meetfout zijn. Spelers sprinten niet elke wedstrijd maximaal (leeslijst #44). |
| Versnelling | Ja | *Versnelling-snelheidsprofiel* `morin2021individual`: snelheid opdelen in kleine stappen (3,0-3,2 m/s, 3,2-3,4 m/s, ...), per stap de hoogste versnelling die de speler ooit haalde, en daar een rechte door trekken. Snijpunt met de y-as = maximale versnelling vanuit stilstand; snijpunt met de x-as = theoretische topsnelheid. Zo krijg je capaciteiten uit wedstrijddata zonder aparte test. |
| Deceleratie | Ja | Zelfde idee voor afremmen; belangrijk voor verdedigers. |
| Richtingsverandering (behendigheid) | Deels | Hoe snel de bewegingsrichting verandert bij hoge snelheid. Geen standaarddefinitie: zelf vastleggen en verantwoorden. Gevoelig voor ruis en occlusies in tracking `davis2024methodology`, `herold2019machine`. |
| Kracht | Nee | Niet meetbaar uit posities. Navragen of de RBFA fysieke testdata heeft. **Geen** proxy op basis van gewonnen duels: dan voorspel je in OV3 duels met duels (circulair). |
| Luchtsterkte | Nee | Tracking is 2D; lengte eventueel als stamgegeven. |

**Stap 3. Betrouwbaarheid (stabiliteitstest).** Meet je echt iets van de speler, of vooral toeval en omstandigheden?
- *Split-half*: verdeel de wedstrijden van elke speler willekeurig in twee helften, bereken de capaciteit op beide en correleer ze `davis2024methodology`. Hoge correlatie = betrouwbaar.
- *ICC (intraclass correlation coefficient)*: het deel van de totale variatie dat **tussen** spelers zit en niet binnen één speler. ICC 0,8 = 80% van de verschillen komt echt van de spelers; ICC 0,2 = vooral ruis.
- *Minimum aantal wedstrijden* met de *Spearman-Brown-formule*: `betrouwbaarheid(n) = n · ICC / (1 + (n − 1) · ICC)`. Oplossen naar n voor een doel (bv. 0,8). Empirisch controleren met *bootstrapping* (herhaaldelijk willekeurige deelsets van n wedstrijden trekken en de betrouwbaarheid meten).
- **Regel:** een capaciteit die niet betrouwbaar blijkt, gaat niet mee naar OV3.
- Waarom praktisch nodig: het RBFA-platform werkt nu met een minimum van 180 minuten en trekt kleine samples terug naar het gemiddelde. Dit geeft een onderbouwd minimum per capaciteit.
- Bewust **niet** gedaan (te zwaar of te weinig data bij interlands): contextcorrectie met een mixed model, vergelijking tussen seizoenen, nearest-neighbourtest `davis2024methodology`. Als beperking vermelden: een deel van de variatie komt uit context (tegenstander, stand, balspeeltijd; `lagopenas2012role`, `carling2016match`; leeslijst #29, #45, #47), en capaciteiten zijn maxima die je enkel meet als de situatie erom vraagt.

**Stap 4. Rollen bepalen.**
- Per speler per wedstrijd de gemiddelde positie berekenen, apart in en zonder balbezit.
- Groeperen met *k-means* `pappalardo2019playerank`: verdeelt punten in k groepen zodat elk punt zo dicht mogelijk bij het centrum van zijn groep ligt.
- k kiezen met de *silhouettescore*: meet hoe goed de groepen gescheiden zijn (−1 tot 1, hoger = beter).
- Alternatief: *GMM (Gaussian Mixture Model)*: geeft per speler een kans per rol i.p.v. één harde toewijzing, handig voor spelers tussen twee rollen.

**Stap 5. Eisen van een rol en geschiktheid.**
- Per rol de *piekbelasting* bepalen: de zwaarste minuut van een wedstrijd, bv. de meeste sprintmeters in een venster van 1 minuut (`ju2023contextualised`, `delaney2018modelling`; leeslijst #45).
- *Geschiktheid*: hoe de capaciteit van een speler zich verhoudt tot de eisen van zijn rol, als percentiel binnen de rol of als "reserve" (capaciteit min wat de rol op piekmomenten vraagt).
- Vergelijken met de beste spelers per rol is circulair en gevoelig voor survivorship bias.
- Meerwaarde t.o.v. het bestaande RBFA-platform (radar 1-20 per positie met outputmetrieken) expliciet maken: capaciteit i.p.v. output.

---

### OV2: duelparen

**Stap 1. Historische duelparen vastleggen.**
- In eventdata staat bij een duel vaak de tegenstander, of er is een apart event voor de verliezer.
- Zo niet: via tracking de dichtste tegenstander op het moment van het duel. Vereist een correcte synchronisatie van event- en trackingdata `oonk2026databallpy`.

**Stap 2. Voorspellen voor een komende wedstrijd.**
- *Baseline*: de formaties gespiegeld op elkaar leggen en elke speler koppelen aan de tegenstander wiens gemiddelde positie het dichtst bij de zijne ligt. Koppelen met het *Hongaarse algoritme*: zoekt de beste één-op-één-toewijzing tussen twee groepen zodat de totale afstand zo klein mogelijk is.
- *Verfijnd*: uit tracking leren wie wie dekt met een *Hidden Markov Model*: de "verborgen toestand" is de aanvaller die een verdediger op elk moment dekt; die zie je niet rechtstreeks, het model leidt hem af uit de posities (`groom2026machine`, preprint, enkel corners).
- Alternatief: *zones of control*: welke tegenstander bereikt de ruimte van een speler het eerst? (leeslijst #40, niet gelezen; toegepast in `martens2021space`)

**Stap 3. Evalueren.**
- *Top-1-accuracy*: hoe vaak is de voorspelde meest frequente tegenstander correct?
- *Top-3-accuracy*: zit de echte tegenstander bij de eerste drie?
- Altijd vergelijken met de baseline.

---

### OV3: duelmismatch

**Stap 1. Dataset opbouwen.** Eén rij per duel. Kolommen: het profiel van speler A en van speler B (of beter: de verschillen, zoals topsnelheid A − topsnelheid B), duel-type (grond/lucht) en context (plaats op het veld, minuut). Label: won A, ja of nee.
- Model per duel, niet per speler per wedstrijd: paren hebben te weinig onderlinge duels, het model moet veralgemenen over profielen.
- Grond- en luchtduels apart modelleren.

**Stap 2. Modellen trainen.**
- *Baseline 1*: historisch winstpercentage van de speler, zonder profiel. Het model moet dit verslaan.
- *Baseline 2*: *logistische regressie* op de verschillen in capaciteit: een eenvoudig model dat een kans tussen 0 en 1 geeft, met interpreteerbare gewichten (hoeveel stijgt de winkans per km/u verschil in topsnelheid?). Lijkt op een *Bradley-Terry-model*: de winkans hangt af van het verschil in "sterkte" tussen twee spelers, zoals bij schaakratings.
- *Complexer*: *gradient boosting* (bv. XGBoost): veel kleine beslisbomen die samen niet-lineaire verbanden vangen (bv. snelheid telt pas mee boven een bepaalde afstand).

**Stap 3. Kalibreren.** Een model kan goed rangschikken maar foute kansen geven. *Kalibratie* (bv. *isotone kalibratie*) past de kansen achteraf aan zodat "30%" ook echt in ongeveer 30% van de gevallen uitkomt `pintelon2026aigestuurde`.

**Stap 4. Evalueren.**
- Splitsen **per wedstrijd of seizoen**, nooit willekeurig per duel: anders zitten duels uit dezelfde wedstrijd in train- en testset en lijkt het model beter dan het is `davis2024methodology`.
- *AUC*: hoe goed scheidt het model gewonnen van verloren duels (0,5 = gokken, 1 = perfect).
- *Brier-score*: gemiddelde gekwadrateerde fout van de voorspelde kansen (lager = beter).
- *Reliability diagram*: voorspelde kans tegenover de werkelijk waargenomen frequentie; bij een goed gekalibreerd model liggen de punten op de diagonaal `davis2024methodology`.
- Duels zijn schaars en de labels zijn ruisig (wat als "gewonnen" telt, verschilt per dataleverancier) `davis2024methodology`.
- Eerst evalueren met de werkelijke tegenstanders, daarna met de voorspelde uit OV2. Zo is duidelijk welk model faalt als het resultaat slecht is.

**Stap 5. Uitleggen.** Met *SHAP-waarden* zie je per voorspelling hoeveel elke feature bijdroeg ("de winkans is laag vooral omdat de aanvaller 3 km/u sneller is"). Interpreteerbaarheid maakt het bruikbaar voor analisten `herold2019machine`.

**Stap 6. Mismatch definiëren.**
- OV2 en OV3 combineren: voor elk verwacht duelpaar de voorspelde winkans.
- Mismatch = paar waarvan de kans buiten een **vooraf** gekozen grens valt (bv. de 10% meest extreme paren). Niet achteraf de grens zoeken die het mooiste resultaat geeft.
- Onzekerheid tonen: via bootstrapping een interval i.p.v. één getal.

---

### Af te stemmen met de begeleiders

1. **Afbakening:** de oorspronkelijke OV2 vroeg mismatches op duel-, linie- én teamniveau; dit voorstel beperkt zich tot het duelniveau.
2. **Stabiliteit:** het werkplan (Taak 7) bevat een stabiliteitstest; die wordt hier een stap binnen OV1 i.p.v. een aparte onderzoeksvraag, zonder contextcorrectie en vergelijking tussen seizoenen.
3. **Koppeling met kansen** (oorspronkelijke OV3): behouden als extra validatie van OV3 (leiden voorspelde mismatches tot meer xG/kansen?) of bewust laten vallen.
4. **Data:** is er fysieke testdata (kracht, sprong)? Is er tracking- of SkillCorner-data van tegenstanders op clubniveau, of enkel van interlands?
5. **Haalbaarheid:** drie op elkaar steunende vragen; OV2 en OV3 eventueel als uitbreiding plannen.

---

## Notities na de literatuurstudie (29 november 2026)

> Nieuwe inzichten uit de 58 verwerkte bronnen die het voorstel hierboven aanvullen, bijsturen of onderbouwen. Enkel verwerkte bronnen (keys); cijfers uit `Literatuur_studie/samenvatting_literatuurstudie.md`.

### Algemeen

- **De gap is bevestigd.** Geen enkele bron definieert een fysieke mismatch tussen twee spelers en valideert die; de bouwstenen bestaan wel (wie tegenover wie staat, wie een plek het eerst bereikt, capaciteit per speler). Ook een recent overzicht noemt het ontbreken van individuele kenmerken (maximale snelheid) in pitch control expliciet als open punt `olthof2026perspectives`.
- **Capaciteit i.p.v. output is de juiste keuze.** Fysieke volumes onderscheiden succesvolle ploegen niet (lagere ploegen lopen vaak meer) `carling2013interpreting`, `bradley2011effect`, `ju2023tier`, en hangen sterk af van formatie, stand, tegenstander en balbezit `baptista2019comparison`, `lagopenas2012role`, `phatak2022context`. Capaciteitsmaten (maxima, AS-profiel) zijn minder contextgevoelig, al meet je een maximum enkel als de situatie erom vraagt.
- **Databron kiezen.** De RBFA heeft optische tracking aan 25 Hz voor interlands (Second Spectrum, `pintelon2026aigestuurde`) en SkillCorner (broadcast, 10 Hz). Bij broadcast zijn spelers 20-60% van de tijd buiten beeld, verdedigers het meest; volumes zijn daardoor onzeker, maar piek-snelheden vielen in de studie altijd in beeld `mortensen2020estimating`. Gevolg: capaciteiten bij voorkeur uit de 25 Hz-data; bij SkillCorner per speler het aandeel tijd in beeld rapporteren.

### OV1: capaciteitsprofielen

- **Afleiden van snelheid en versnelling.** Bij 10 Hz-tracking met afgeronde coördinaten geeft een centrale differentie over ±1 frame onrealistische schommelingen; ±4 frames (0,8 s) werkte voor voetbal, en versnelling vraagt een groter venster dan snelheid `wu2023calculation`. Ruwe versnellingen uit tracking kunnen > 50 m/s² geven en moeten afgevlakt worden `mortensen2020estimating`. Plausibiliteitsdrempels zoals > 10 m/s en > 6 m/s² `delaney2018modelling`. Een gelezen bron over filters (Butterworth, Savitzky-Golay) ontbreekt nog (leeslijst #43 niet gelezen); de keuze dus zelf onderbouwen en de gevoeligheid testen.
- **Topsnelheid.** Sprintvolumes variëren sterk tussen wedstrijden (CV sprint 37% vs. ~20% voor high-speed running) `carling2016match`: een hoog percentiel over meerdere wedstrijden (zoals voorgesteld) is verdedigbaar. Leveranciers berekenen topsnelheid verschillend (Opta: gemiddelde van de middelste 7 van 15 frame-snelheden) `wu2023calculation`: eigen berekening documenteren.
- **Versnelling (AS-profiel).** `morin2021individual` (GPS, training) geeft A0 en S0 met SEM 3-5% tussen twee periodes. In wedstrijden liggen A0, ACCmax en Smax duidelijk hoger dan in trainingen (A0 ~8,3-8,7 vs. ~5,7-6,6 m/s²), en een profiel uit één sessie met weinig maximale acties is onstabiel `alonsocallejo2022effect`: profielen enkel uit wedstrijden, gepoold over meerdere wedstrijden. Nieuw idee: de intensiteit van een versnelling uitdrukken als percentage van de eigen maximale versnelling bij die beginsnelheid (*percentage acceleration*) `sonderegger2016challenge`, met het AS-profiel als referentie.
- **Deceleratie** als aparte dimensie: alle posities vertragen vaker hard dan ze hard versnellen, en harde vertragingen starten bij hogere snelheid `olivalozano2020acceleration`.
- **Richtingsverandering.** Drie opties uit de literatuur: tortuositeit van de loopbaan over 3 s `gregory2022influence`; detectie met ML op expertlabels (F1 0,73 in tennis) `giles2020machine`; draaien > 90° uit gyroscoopdata (enkel LPS) `baptista2019comparison`. Voor voetbal uit tracking niet gevalideerd: eventueel als verkennend kenmerk, niet als kerncapaciteit.
- **Betrouwbaarheid.** Bruikbare maten met een bron: discriminatie (welk deel van de verschillen tussen spelers geen toeval is), stabiliteit (over seizoenen) en onafhankelijkheid (redundantie met andere metrieken) `franks2016meta`; split-half of opeenvolgende seizoenen `davis2024methodology`; SEM en systematische verandering tussen periodes `morin2021individual`. Referentiewaarden: CV van wedstrijd tot wedstrijd ~20% (high-speed running), 37% (sprint), 24% (piek-5-min), maar 11,8% voor afstand t.o.v. de eigen aerobe capaciteit `carling2016match`: maten relatief t.o.v. de capaciteit van de speler zijn stabieler. Onafhankelijkheid gebruiken om redundante capaciteiten te schrappen vóór clustering.
- **Rollen.** Alternatief voor k-means op gemiddelde posities per wedstrijd: formatie per venster van 2 min balbezit (in en uit balbezit apart), formatiesjablonen via clustering, en per speler een rol via optimale koppeling (Kuhn-Munkres) `shaw2019dynamic`; zo krijgen spelers per periode een rol en wordt de gespecialiseerde rolindeling geautomatiseerd die `ju2023contextualised` manueel deed (full-back vs. wing-back verschillen −34%/+15% in HI-afstand t.o.v. 'wide defensive player'). SkillCorner-pijplijn met 6 rollen per seconde `llana2022worth`.
- **Eisen van een rol (piekbelasting).** De piek over voortschrijdende vensters volgt een power law (piek bij 1 min + helling), per positie verschillend in hoogte maar niet in daling `delaney2018modelling`; vensters best op effectieve speeltijd. Eisen ook tactisch duiden (waarom hard gelopen wordt) `bradley2018current`, `ju2023tier`. Geschiktheid als percentiel binnen de rol sluit aan bij het RBFA-platform en `llana2022worth`.

### OV2: duelparen

- **Open spel zonder labels:** elke ruimte toewijzen aan één verdediger via de dynamische formatie (gemiddelde onderlinge posities over 2 min, aangepast aan het blok) en een Voronoi-diagram; de aanvaller die in die zone ontvangt, is de tegenstander van die verdediger `llana2020right`. Eenvoudiger dan een HMM en niet beperkt tot corners: een sterke kandidaat-baseline naast de gespiegelde formaties.
- **Gespiegelde formaties met literatuursteun:** formatiesjablonen met rollen en optimale koppeling `shaw2019dynamic`; Delaunay-netwerk met spelers van beide ploegen als alternatief (voorgesteld, niet uitgewerkt) `narizuka2018clustering`.
- **HMM:** `groom2026machine` leidt mandekking vs. zonedekking af, maar enkel bij corners; open spel noemen de auteurs zelf toekomstig werk. Evaluatie met analisten (top-3: 23,75% voor 8 analisten vs. ~48% voor het model) is een sjabloon voor top-k-evaluatie.

### OV3: duelmismatch

- **Fysisch interpreteerbare feature naast de verschillen in capaciteit:** het verschil in *time-to-intercept* tussen aanvaller en verdediger naar hetzelfde punt, berekend met spelerspecifieke vmax en amax (of A0/S0) i.p.v. één waarde voor iedereen. Structuur uit `spearman2017physics` (logistische onzekerheid σ = 0,45 s), spelerspecifieke parameters zoals in `wu2023new`, A0/S0 uit `morin2021individual`; datagedreven alternatief `martens2021space`. Een versnelling start in wedstrijden meestal vanuit 5-6 km/u `olivalozano2020acceleration`: huidige snelheid als beginvoorwaarde.
- **Verwante duelmaten:** onderscheppingskans per verdediger `dick2022receive`, druk per verdediger-aanvallerpaar (open source) `bekkers2025pressing`.
- **Kalibratie is nodig:** zelfs het fysicamodel van `spearman2017physics` onderschatte de slaagkans (67,9% voorspeld vs. 78,9% werkelijk); ECE en kalibratie per fase `robberechts2021bayesian`, Brier + reliability diagram `davis2024methodology`.
- **Uitkomst voorbij 'duel gewonnen':** de waarde van een duel of van een aanval na een mismatch via VAEP of EPV `decroos2019actions`, `fernandez2021framework`; 'passes in de rug' van een verdediger met de *effective value added* als maat voor uitgebuite zwaktes `llana2020right`. Zo blijft de koppeling met kansen (oorspronkelijke OV3) mogelijk.
- **Verwachtingen temperen:** fysieke volumes hangen nauwelijks samen met succes `carling2013interpreting`, `ju2023tier`, `llana2022worth`; effecten van mismatches op duels kunnen klein zijn. Een vooraf gekozen grens voor 'mismatch' blijft belangrijk.
- **Expertvalidatie (Taak 7):** sjablonen met coaches of analisten `dick2022receive` (60 situaties, 4 coaches), `wang2024tacticai` (5 experts, vier taken); let in de opzet op volgorde en framing van de informatie (biases) `mann2025framework`.

### Extra af te stemmen met de begeleiders

6. **Databron voor capaciteiten:** Second Spectrum (25 Hz, interlands) of SkillCorner (broadcast, spelers buiten beeld)? En zijn er wedstrijden van clubs, of enkel interlands (aantal wedstrijden per speler bepaalt de betrouwbaarheid)?
7. **Duel-events:** hoe registreert de eventleverancier een duel (winnaar, tegenstander, grond/lucht)? Dat bepaalt het label in OV3 en de historische duelparen in OV2.
8. **Mag `pintelon2026aigestuurde` geciteerd worden?** (vertrouwelijk tot 2036). Het voorstel bouwt voort op zijn pitch control met uniforme parameters.
9. **Richtingsverandering:** opnemen als capaciteit (eigen definitie, niet gevalideerd in voetbal) of buiten scope laten?

