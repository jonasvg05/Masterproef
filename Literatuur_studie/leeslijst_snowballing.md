# Leeslijst snowballing (projectrelevant)

> Kandidaten uit `davis2024methodology` en `pintelon2026aigestuurde` over fysieke metrieken uit data en machine learning in sports analytics. Gegevens online gecontroleerd op 27 november 2026, tenzij anders vermeld. Prioriteit: **1** = lees eerst (rechtstreeks voor OV1/OV2), **2** = nuttig voor methode of evaluatie, **3** = context.
>
> Een gelezen bron verwerk je zoals altijd (bib, spreadsheet, LaTeX, samenvatting); haal ze daarna hier weg.

## Prioriteit 1

| # | Bron | Waarom | Toegang |
|---|---|---|---|
| 1 | Vermeulen, B. (2025). *Inserting individualized characteristics into pitch control.* Masterproef KU Leuven (promotoren Jesse Davis en Arne Jaspers). | Topsnelheid/versnelling per speler in pitch control: precies de brug OV1 → OV2. Nagaan of het idee al uitgewerkt is. | **Niet online gevonden.** Link uit Pintelon: https://repository.teneo.libis.be/delivery/DeliveryManagerServlet?dps_pid=IE48081732. Anders vragen aan Arne Jaspers. Gegevens enkel uit Pintelons referentielijst. |
| 3 | Spearman, W. (2018). *Beyond Expected Goals.* MIT Sloan Sports Analytics Conference. | Fysica-gebaseerde pitch control (time-to-intercept) en off-ball scoring opportunity. Basis voor OV2. | PDF niet gevonden in de zoekresultaten; te zoeken in het archief van de Sloan-conferentie. Bevestigd in de referentielijst van `herold2019machine`: MIT Sloan Sports Analytics Conference, Boston, 23-24 februari 2018. |
| 5 | Franks, A.M., D'Amour, A., Cervone, D., Bornn, L. (2016). *Meta-analytics: tools for understanding the statistical properties of sports metrics.* Journal of Quantitative Analysis in Sports, 12(4), 151-165. https://doi.org/10.1515/jqas-2016-0098 | Metrieken beoordelen op stabiliteit, discriminatie en onafhankelijkheid: methode voor de stabiliteitstest (OV1, Taak 7). | Preprint open: https://arxiv.org/abs/1609.09830 |
| 7 | Modric, T., Versic, S., Winter, C., Coll, I., Chmura, P., Andrzejewski, M., Konefał, M., Sekulic, D. (2022). *The effect of team formation on match running performance in UEFA Champions League matches: implications for position-specific conditioning.* Science and Medicine in Football. https://doi.org/10.1080/24733938.2022.2123952 | Formatie beïnvloedt positiespecifieke loopprestaties (226 observaties, 4 formaties): context voor normalisatie per positie (Taak 3). Volume/pagina's verschillen tussen bronnen (6, 1-8 vs. 7(4), 366-373): controleren via de DOI. | Mogelijk betalend; UGent-proxy. |

## Prioriteit 2

| # | Bron | Waarom | Toegang |
|---|---|---|---|
| 11 | Decroos, T., Davis, J. (2019). *Player vectors: Characterizing soccer players' playing style from match event streams.* ECML PKDD 2019, LNCS 11908, 569-584. https://doi.org/10.1007/978-3-030-46133-1_34 | Spelersprofielen als vectoren + nearest-neighbourtest over seizoenen: model voor profielen en stabiliteit (OV1, topic C). | Lirias (KU Leuven). |
| 13 | Forcher, L., Beckmann, T., Wohak, O., Romeike, C., Graf, F., Altmann, S. (2023/2024). *Prediction of defensive success in elite soccer using machine learning - tactical analysis of defensive play using tracking data and explainable AI.* Science and Medicine in Football, 8(4), 317-332 (online 4 aug. 2023). https://doi.org/10.1080/24733938.2023.2239766 | Tracking (153 Bundesligawedstrijden), Random Forest/XGBoost + XAI; druk, numerieke meerderheid en compactheid: bouwstenen voor mismatches op linie-/teamniveau (OV2). | Mogelijk betalend; code op GitHub. |
| 15 | Jaspers, A., Op De Beéck, T., Brink, M.S., et al. (2018). *Relationships between the external and internal training load in professional soccer: what can we learn from machine learning?* IJSPP, 13(5), 625-630. | ML (ANN, LASSO) op externe belasting van 38 profs; deceleraties belangrijk. Van je begeleider. DOI niet gevonden: controleren via PubMed. | Accepted manuscript op Lirias (KU Leuven). |

## Prioriteit 3

| # | Bron | Waarom | Toegang |
|---|---|---|---|
| 17 | *Will artificial intelligence solve the riddle of athlete development? A critical review of how AI is being used for athlete identification, selection, and development.* Psychology of Sport and Exercise, 82, 102978. https://doi.org/10.1016/j.psychsport.2025.102978 | AI in talentidentificatie (Lit. 2.6, ethiek). Pintelon noemt Baker, Cattle, McAuley, Kelly & Johnston (2026); de online gegevens tonen 2025 en geen auteurs: beide controleren. | Mogelijk betalend. |
| 18 | Rein, R., Memmert, D. (2016). *Big data and tactical analysis in elite soccer: future challenges and opportunities for sports science.* SpringerPlus, 5, 1410. https://doi.org/10.1186/s40064-016-3108-2 | Context: big data en tactische analyse. **Niet online gecontroleerd**; gegevens uit Pintelon, en identiek in de referentielijst van `herold2019machine`. | Open access. |

## Toevallig gevonden tijdens het zoeken (geen snowballing, gegevens nog te controleren)

- *Interplay between pitch control and top speed in soccer: The stamina factor* (arXiv:2504.18250, https://arxiv.org/abs/2504.18250): verband tussen pitch control en topsnelheid. Mogelijk rechtstreeks relevant voor OV1/OV2.

## Extra gezocht op vraag van Jonas (27 november 2026)

> Geen snowballing: op vraag van Jonas online gezocht naar papers over metrieken in voetbal (fysieke metrieken, event- en trackingdata, machine learning). Titel, auteurs, tijdschrift en DOI zijn gecontroleerd in de zoekresultaten. De inhoud komt uit abstracts en samenvattingen; de volledige tekst is nog niet gelezen. P = voorgestelde prioriteit (zelfde schaal als hierboven).

| # | P | Bron | Waarom | Toegang |
|---|---|---|---|---|
| 21 | 1 | Di Salvo, V., Baron, R., Tschan, H., Calderon Montero, F.J., Bachl, N., Pigozzi, F. (2007). *Performance characteristics according to playing position in elite soccer.* International Journal of Sports Medicine, 28(3), 222-227. https://doi.org/10.1055/s-2006-924294 | Klassieke referentie voor fysieke profielen per positie (300 spelers, Amisco, 5 intensiteitszones). Basis voor de positienormen in OV1. | Mogelijk betalend (Thieme); UGent-proxy. |
| 22 | 1 | Linke, D., Link, D., Lames, M. (2020). *Football-specific validity of TRACAB's optical video tracking systems.* PLOS ONE, 15(3), e0230179. https://doi.org/10.1371/journal.pone.0230179 | Validiteit van optische tracking voor positie, snelheid en versnelling. Nodig om te verantwoorden hoe betrouwbaar topsnelheid en versnellingen uit trackingdata zijn (Data-hoofdstuk, Taak 3). | Open: https://pmc.ncbi.nlm.nih.gov/articles/PMC7064167/ |
| 23 | 1 | Fernández, J., Bornn, L. (2018). *Wide Open Spaces: A statistical technique for measuring space creation in professional soccer.* MIT Sloan Sports Analytics Conference. | Parametrisch pitch control-model op basis van positie en snelheid; ruimte innemen vs. ruimte creëren. Naast Spearman de tweede basis voor pitch control in OV2. Volledige titel nog controleren op de PDF. | Sloan-archief; Python-implementatie: https://github.com/anenglishgoat/Metrica-pitch-control |
| 28 | 2 | Goes, F.R., Meerhoff, L.A., Bueno, M.J.O., Rodrigues, D.M., Moura, F.A., Brink, M.S., Elferink-Gemser, M.T., Knobbe, A.J., Cunha, S.A., Torres, R.S., Lemmink, K.A.P.M. (2021). *Unlocking the potential of big data to support tactical performance analysis in professional soccer: A systematic review.* European Journal of Sport Science, 21(4), 481-496. https://doi.org/10.1080/17461391.2020.1747552 | Systematische review (73 studies) van trackingdata voor tactiek; knelpunten zijn feature-constructie en ruimtelijke/temporele aggregatie. Relevant voor de keuze van aggregatieniveau (Taak 3) en voor topic B. | Open (CC BY-NC-ND): https://scholarlypublications.universiteitleiden.nl/access/item%3A2965857/view |

### Tweede zoekronde (27 november 2026)

| # | P | Bron | Waarom | Toegang |
|---|---|---|---|---|
| 29 | 1 | Gregson, W., Drust, B., Atkinson, G., Di Salvo, V. (2010). *Match-to-match variability of high-speed activities in Premier League soccer.* International Journal of Sports Medicine, 31(4), 237-242. https://doi.org/10.1055/s-0030-1247546 | 485 spelers (Prozone): variatiecoëfficiënt van wedstrijd tot wedstrijd ca. 16 % voor high-speed running en ca. 31 % voor sprintafstand. Kernbron voor de stabiliteitstest en het minimale aantal wedstrijden per profiel (OV1, Taak 7). | Manuscript: https://researchonline.ljmu.ac.uk/id/eprint/3395/ |
| 30 | 1 | Abt, G., Lovell, R. (2009). *The use of individualized speed and intensity thresholds for determining the distance run at high-intensity in professional soccer.* Journal of Sports Sciences, 27(9), 893-898. | Een individuele drempel (snelheid bij VT2, mediaan 15 km/u) geeft een veel grotere high-intensity-afstand dan de standaarddrempel. Relevant voor de keuze tussen absolute en individuele drempels (OV1, Taak 3). DOI nog op te zoeken. | Hull-repository: https://hull-repository.worktribe.com/output/396000 |
| 31 | 1 | Bradley, P.S., Sheldon, W., Wooster, B., Olsen, P., Boanas, P., Krustrup, P. (2009). *High-intensity running in English FA Premier League soccer matches.* Journal of Sports Sciences, 27(2), 159-168. https://doi.org/10.1080/02640410802512775 | 370 spelerobservaties (multicamera-tracking): high-intensity running per positie, met en zonder balbezit, en vermoeidheidspatronen. Referentie voor fysieke positieprofielen (OV1). | Mogelijk betalend; UGent-proxy. |
| 32 | 1 | Akenhead, R., Hayes, P.R., Thompson, K.G., French, D. (2013). *Diminutions of acceleration and deceleration output during professional football match play.* Journal of Science and Medicine in Sport, 16(6), 556-561. | Versnellingen en deceleraties (10 Hz GPS, 36 spelers) als aparte fysieke metriek, en hoe ze binnen een wedstrijd afnemen. Relevant voor versnellingsprofielen en de context binnen een wedstrijd (OV1/OV2). DOI nog op te zoeken. | Northumbria-repository: https://nrl.northumbria.ac.uk/id/eprint/11146 |
| 35 | 2 | Low, B., Coutinho, D., Gonçalves, B., Rein, R., Memmert, D., Sampaio, J. (2020). *A systematic review of collective tactical behaviours in football using positional data.* Sports Medicine, 50(2), 343-385. https://doi.org/10.1007/s40279-019-01194-7 | 77 studies, 27 tactische variabelen uit positiedata. Overzicht van teamvariabelen (breedte, compactheid, synchronisatie) als context voor mismatches op linieniveau (OV2). | Mogelijk betalend. |
| 36 | 2 | Rossi, A., Pappalardo, L., Cintia, P., Iaia, F.M., Fernández, J., Medina, D. (2018). *Effective injury forecasting in soccer with GPS training data and machine learning.* PLOS ONE, 13(7), e0201264. | ML op GPS-belastingsdata van een profclub; voorbeeld van validatie via simulatie over een seizoen. Relevant voor ML op fysieke data en voor de evaluatieopzet (topic B). DOI nog op te zoeken. | Open: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6059460/ |
| 37 | 3 | Pappalardo, L., Cintia, P., Rossi, A., Massucco, E., Ferragina, P., Pedreschi, D., Giannotti, F. (2019). *A public data set of spatio-temporal match events in soccer competitions.* Scientific Data, 6, 236. https://doi.org/10.1038/s41597-019-0247-7 | Openbare Wyscout-eventdata (7 competities). Handig om methodes te testen buiten de NDA-data om, en als beschrijving van het formaat van eventdata (Data-hoofdstuk). | Open: https://pmc.ncbi.nlm.nih.gov/articles/PMC6817871/ |
| 38 | 3 | Lucey, P., Bialkowski, A., Monfort, M., Carr, P., Matthews, I. (2015). *"Quality vs Quantity": Improved shot prediction in soccer using strategic features from spatiotemporal data.* MIT Sloan Sports Analytics Conference. | Eerste xG-model met features uit trackingdata (Prozone, één seizoen). Historische basis voor #25 en voor het koppelen van tracking aan uitkomsten (OV3). **Jaar waarschijnlijk 2014:** `herold2019machine` en `pappalardo2019playerank` citeren allebei de 8e Sloan-conferentie (2014, pp. 1-9); de zoekresultaten noemden de 9e editie (2015). | Open: https://la.disneyresearch.com/?p=13947 |

### Derde zoekronde: enkel prioriteit 1 (27 november 2026)

> Gericht op OV1 (fysieke profielen: topsnelheid, versnelling, stabiliteit, context) en OV2 (pitch control/zones of control met individuele capaciteiten, matchups).

| # | P | Bron | Waarom | Toegang |
|---|---|---|---|---|
| 40 | 1 | Brefeld, U., Lasek, J., Mair, S. (2019). *Probabilistic movement models and zones of control.* Machine Learning, 108, 127-147. https://doi.org/10.1007/s10994-018-5725-1 | Leert **individuele bewegingsmodellen per speler** uit positiedata en zet die om in zones of control, in plaats van te veronderstellen dat iedereen even snel is. Kernbron voor gepersonaliseerde pitch control (OV2). | Preprint: https://ml3.leuphana.de/publications/mlj-soccer2018.pdf |
| 42 | 1 | Harper, D.J., Carling, C., Kiely, J. (2019). *High-intensity acceleration and deceleration demands in elite team sports competitive match play: a systematic review and meta-analysis of observational studies.* Sports Medicine, 49, 1923-1947. https://doi.org/10.1007/s40279-019-01170-1 | Meta-analyse: in voetbal komen intense deceleraties vaker voor dan versnellingen; grootste risico op bias zit in de dataverzameling. Onderbouwing om versnelling en deceleratie apart in het profiel op te nemen (OV1). | Open: https://pmc.ncbi.nlm.nih.gov/articles/PMC6851047/ |
| 43 | 1 | Ellens, S., Middleton, K., Gastin, P.B., Varley, M.C. (2022). *Techniques to derive and clean acceleration and deceleration data of athlete tracking technologies in team sports: a scoping review.* Journal of Sports Sciences, 40(16), 1772-1800. https://doi.org/10.1080/02640414.2022.2054535 | 276 studies: grote inconsistentie in hoe versnelling wordt afgeleid, gefilterd en geteld. Nodig om je preprocessing (smoothing, drempels, minimale duur) te verantwoorden (OV1, Taak 3). | Mogelijk betalend; UGent-proxy. |
| 44 | 1 | Djaoui, L., Chamari, K., Owen, A.L., Dellal, A. (2017). *Maximal sprinting speed of elite soccer players during training and matches.* Journal of Strength and Conditioning Research, 31(6), 1509-1517. https://doi.org/10.1519/JSC.0000000000001642 | Maximale sprintsnelheid in wedstrijden per positie en speelniveau, vergeleken met trainingsvormen. Relevant om te bepalen of de topsnelheid in wedstrijden de echte capaciteit benadert (OV1). | Mogelijk betalend; auteursversie op ResearchGate. |
| 45 | 1 | Riboli, A., Semeria, M., Coratella, G., Esposito, F. (2021). *Effect of formation, ball in play and ball possession on peak demands in elite soccer.* Biology of Sport, 38(2), 195-205. | Piekbelasting per minuut (vier keer hoger dan het gemiddelde over 90 minuten) hangt af van balspeeltijd, balbezit, positie en formatie (Serie A). Relevant voor piekmetrieken en normalisatie per balspeeltijd (OV1). DOI nog op te zoeken. | Open: https://pmc.ncbi.nlm.nih.gov/articles/PMC8139352/ |
| 47 | 1 | Bradley, P.S., Noakes, T.D. (2013). *Match running performance fluctuations in elite soccer: indicative of fatigue, pacing or situational influences?* Journal of Sports Sciences, 31(15), 1627-1638. | High-intensity running per 5 minuten: komt een daling door vermoeidheid, pacing of de wedstrijdsituatie? Relevant voor de keuze van tijdsvensters en hoe je dalingen interpreteert (OV1). DOI volgens de referentielijst van `gregory2022influence`: https://doi.org/10.1080/02640414.2013.796062. | Mogelijk betalend; UGent-proxy. |

## Verwerkt (uit deze lijst gehaald)

- #27 Herold et al. (2019) → `herold2019machine` (28 november 2026, volledig).
- #26 Pappalardo et al. (2019, PlayeRank) → `pappalardo2019playerank` (28 november 2026, volledig).
- #24 Fernández, Bornn & Cervone (2021, EPV) → `fernandez2021framework` (28 november 2026, skim). Volume 110 en pagina's 1389-1427 gecontroleerd op de PDF.
- #48 Groom, Belo, Rice, Anderson & Wang (2026, arXiv:2601.00748, CDHMM voor mandekking/zonedekking bij corners) → `groom2026machine` (29 november 2026, volledig). Auteurs gecontroleerd op de PDF.
- #2 Llana, Burriel, Madrero & Fernández (2022, arXiv:2204.02313, fysieke metrieken in context op SkillCorner-data) → `llana2022worth` (29 november 2026, volledig).
- #41 Martens, Dick & Brefeld (2021, Frontiers, pitch control met datagedreven bewegingsmodellen per speler) → `martens2021space` (29 november 2026, skim). Het onderliggende model (#40, Brefeld et al., 2019) is nu de logische volgende bron voor OV2.
- #25 Anzer & Bauer (2021, Frontiers, xG op gesynchroniseerde tracking + events) → `anzer2021goal` (29 november 2026, skim). Ook snowballing-kandidaat uit Oonk et al. (2026).
- #14 Dick, Link & Brefeld (2022, DMKD, Availability) → `dick2022receive` (29 november 2026, skim; vindplaats volgens Jonas: Andere).
- #34 Bauer & Anzer (2021, DMKD, counterpressing) → `bauer2021data` (29 november 2026, skim). Ook kandidaat uit Bekkers (2025).
- #16 Wang et al. (2024, Nature Communications, TacticAI) → `wang2024tacticai` (29 november 2026, skim).
- #39 Morin et al. (2021, J Biomech, versnelling-snelheidsprofiel in situ) → `morin2021individual` (29 november 2026, volledig).
- #20 Ju, Doran, Hawkins, Evans, Laws & Bradley (2023, Biol Sport 40(1), 291-301, algemene vs. gespecialiseerde rollen) → `ju2023contextualised` (29 november 2026, volledig). Pagina's gecontroleerd op de PDF.
- #4 Spearman, Basye, Dick, Hotovy & Pop (2017, 11th MIT Sloan Sports Analytics Conference, fysica-gebaseerde passkansen) → `spearman2017physics` (29 november 2026, skim). Auteursvolgorde gecontroleerd op de titelpagina: Spearman, Basye, Dick, Hotovy, Pop.
- #12 Decroos, Bransen, Van Haaren & Davis (2019, KDD '19, VAEP) → `decroos2019actions` (29 november 2026, skim; gelezen als arXiv:1802.07127v2).
- Wu & Swartz (*A New Metric for Pitch Control based on an Intuitive Motion Model*, toevallig gevonden) → `wu2023new` (29 november 2026, abstract). Jaartal en venue niet in de PDF.
- #33 Carling (2013, Sports Med 43(8), 655-663, pragmatische interpretatie van fysieke wedstrijddata) → `carling2013interpreting` (29 november 2026, volledig; gelezen als geaccepteerd manuscript).
- #8 Baptista, Johansen, Figueiredo, Rebelo & Pettersen (2019, PLOS ONE 14(4), e0214952, formatie en fysieke eisen) → `baptista2019comparison` (29 november 2026, skim).
- #46 Lago-Peñas (2012, J Hum Kinet 35, 89-95, situationele variabelen) → `lagopenas2012role` (29 november 2026, skim).
- #10 Phatak et al. (2022, Sci Rep 12, 1117, normalisatie van KPI's) → `phatak2022context` (29 november 2026, skim; vindplaats volgens Jonas: Andere).
- #9 Wu & Swartz (2023, IJSSC 18, snelheid berekenen uit tracking) → `wu2023calculation` (29 november 2026, volledig; gelezen als manuscript).
- #6 Mortensen & Bornn (2020, arXiv:2001.07692, belasting uit broadcast tracking) → `mortensen2020estimating` (29 november 2026, skim).
- #19 Bradley & Ade (2018, IJSPP 13(5), 656-664, traditionele vs. geïntegreerde aanpak) → `bradley2018current` (29 november 2026, skim; gelezen als geaccepteerd manuscript).
