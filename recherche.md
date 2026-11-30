# Heattech : recherche du cours (relevé du 30/11/2026)

Faits écrits dans `contenu.json`, chacun avec son code de source [Sx] (table en bas). Les extraits du dossier d'Uniqlo du 13/11/2026 (`Uniqlo Heattech/sources.md`) sont repris avec la mention « dossier 13/11 » : source non rouverte aujourd'hui, extrait relu à l'époque. Les prix et compositions Uniqlo du 30/11/2026 sont lus directement dans l'API des fiches produit de uniqlo.com (JSON de la fiche, relu par script, pas de capture d'écran).
Convention : ⚠ = contradiction ou point fragile. Étiquettes : **V** = vérifié (document primaire ou mesure), **M** = revendication de marque, **A** = avis, **C** = calcul fait pour ce cours.
Taux : 1 EUR = 174,81 JPY (BCE, 27/11/2026, dernier publié) [S30].

## 1. Froid
- Température centrale normale ~37 °C (valeurs orales 36,1 à 37,8 °C), hypothermie sous 35 °C ; quatre voies de perte (évaporation, convection, conduction, rayonnement) ; quand l'air est plus chaud que la peau, l'évaporation est la seule voie ; à l'effort elle devient la principale. V [S27]
- Conductivité thermique : air sec 0,0262 W/(m·K) à 300 K (CRC), 0,024-0,025 selon d'autres entrées ; eau liquide 0,5918 W/(m·K) vers 20 °C. Rapport 0,5918 / 0,0262 = 22,6 : « plus de vingt fois ». C [S20]
- 1 clo = 0,155 K·m²/W ; tenue de bureau ; tables ASHRAE : T-shirt 0,08, haut de sous-vêtement long 0,20 (bas 0,15), gros pull manches longues 0,36, chemise + pantalon + veston 0,96, combinaison isolée + sous-vêtements longs 1,37, doudoune moyenne 6,83. Même dimension que le R des isolants de bâtiment. V [S19]
- « L'isolation est optimale avec trois couches » ; « les couches d'air emprisonnées entre la peau et l'extérieur jouent un rôle isolant majeur ». V [S19]
- Uniqlo FR 29/10/2021 : « un maximum de chaleur en un minimum d'épaisseurs » ; « Fini les vêtements lourds, épais et encombrants ». M [S3]
- Uniqlo ne publie pas de valeur clo absolue pour ses hauts : aucune source ouverte (« Non confirmé » du dossier 13/11, rechercher de nouveau : rien trouvé aujourd'hui).

## 2. Sueur
- Perte insensible par la peau : environ 400 mL/jour (approximation de manuel) ; sueur 100 à 8 000 mL/jour ; jusqu'à 2 L/h à effort moyen ; 2 à 4 L/h au maximum chez l'adulte. V [S21]
- Mizuno : Breath Thermo « absorbe l'humidité du corps, la perte insensible (不感蒸泄), et dégage de la chaleur ». M [S31]
- Étude Bröde et al., Eur J Appl Physiol 104(2):341-349, 2008 (PMID 18084775) : mannequin chauffant et volontaires, 2 couches de sous-vêtements séparées par une barrière imperméable sous un survêtement imperméable, 20 °C, 80 % HR, 0,5 m/s ; couche mouillée à distance de la peau : perte de chaleur +5 à 6 W/m² ; isolation totale -0,02 m²·K/W (16 %) à la marche ; évaporation réelle ≈ 1/3 de celle calculée par la perte de poids ; la conductivité de la couche mouillée « de minime importance comparée aux effets évaporatifs ». V (résumé trouvé par recherche web, PDF 403 : lu via le résumé PubMed/Lund, non ouvert en entier) [S22] ⚠ à relire en entier avant d'en faire un argument central.
- Reprise d'humidité (table des douanes japonaises) : viscose 11,0 ; laine 15,0 ; polyester 0,4. V [S26]
- Uniqlo Japon 26/09/2012 : fonction « absorption-libération d'humidité » ajoutée grâce à plus de rayonne, hommes et enfants seulement. M [S12]
- Uniqlo FR : « HEATTECH utilise l'énergie de votre humidité corporelle pour vous tenir chaud ». M [S3]
- Toray (Vogue Scandinavia, 09/11/2023, Yukiko Onishi) : le premier atout est qu'il absorbe l'humidité et dégage de la chaleur ; seule fibre nommée : la rayonne. M (dossier 13/11) [S13b]

## 3. Chimie
- Adsorption = adhésion de molécules à une surface, par opposition à l'absorption (dans le volume). V [S28b]
- Fibers 14(1):15 (20/01/2026), Abedin et DenHartog, « Measuring the Heat of Wetting of Clothing Fabrics by Isothermal Calorimetry » : TAM Air, 23 °C, cinq tissus (mérinos, coton, viscose, polyester), pliés et disséqués ; classement : laine > viscose > coton ; polyester « négligeable » ; valeurs de tissu plus basses et plus variables que celles de fibre dans la littérature, attribuées à la structure du tissu, la perméabilité à l'air, l'hydrophilie de surface et l'uniformité de l'échantillonnage. Aucune valeur en J/g dans le résumé. Ne teste PAS Heattech. V [S18]
- Taux officiels (douanes japonaises, calcul des mélanges) : laine 15,0 ; lin 12,0 ; soie 12,0 ; rayonne 11,0 ; coton 8,5 ; nylon 4,5 ; acrylique 2,0 ; polyuréthane 1,0 ; polyester 0,4. V [S26] ⚠ Des sources japonaises donnent aussi 16 % pour la laine (mérinos) ; l'acrylique à 2 % ne vient que de ce tableau et d'un glossaire : conventions commerciales, pas des mesures.
- Toray : « Rayon fibers adsorb the water molecules, and the resulting kinetic energy is converted to thermal energy » ; « the fabric traps the warm air in the air pockets between fine acrylic fibers ». M [S4]
- Uniqlo FR 2021 : section « Absorption de la chaleur : les fibres hautement absorbantes capturent l'humidité » ; fibres « dix fois plus fines qu'un cheveu humain ». M [S3] ⚠ Mot : l'absorption de l'eau n'est pas de la chaleur ; le communiqué japonais de 2012 écrit 吸着 (adsorbe). [S12]
- Brevet EP 1 260 355 A1 « Warmth retaining fiber structure » (Toray) : priorités japonaises 29/09/2000 et 10/11/2000, dépôt 26/09/2001, publication 27/11/2002 ; « indice d'énergie exothermique » sans unité ≥ 5 ; exemples tricotés 9 à 11, comparatifs 1 ; ne nomme pas HEATTECH. V (dossier 13/11) [S17]
- Mizuno : « 発売30周年 » en septembre 2023 pour le Breath Thermo (donc 1993 selon Mizuno) ; matériau « original ». M [S31] ⚠ Un autre article (Impress, autre date) évoque 1994 (ski) et 1997 (sous-vêtement) : non rouvert, ne pas écrire « 1993 » comme un fait. Le cours dit « selon Mizuno ».

## 4. Fibres
- Toray : quatre fibres (rayonne, acrylique, polyester, polyuréthane) tricotées en structure complexe ; > 10 000 prototypes ; partenariat stratégique « commencé en 2006 » (Nikkaku) ; fine polyester d'AIRism, nylon fin d'Ultra Light Down. M [S4]
- Toyo Keizai 2008 (Akira Ogawa, Toray) : chaleur (acrylique), hydratation (rayonne), séchage rapide (polyester), ajustement (polyuréthane). M (dossier 13/11) [S7]
- Viscose = rayonne, « fibre semi-synthétique à base de cellulose régénérée » ; brevets Cross, Bevan, Beadle 1894 (brevet britannique 8 700 de mai 1892 par Cross et Bevan) ; « tissus de rayonne très absorbants, frais, n'isolent pas toujours la chaleur du corps ». V [S28] ⚠ L'article cite aussi 1891 pour le procédé.
- Acrylique : ≥ 85 % d'acrylonitrile (définition américaine) ; DuPont 1941 (Orlon) ou 1948 selon la section ; « léger, doux, chaud, toucher de laine » ; peluche possible, variantes peu boulochantes ; usages : tricots, sport, doublures de gants et bottes. V [S28]
- Élasthanne (spandex) : Joseph Shivers, DuPont, 1958 ; jusqu'à cinq fois sa longueur ; mélangé en faible proportion. V [S28]
- Compositions du 30/11/2026 sur uniqlo.com/fr (JSON des fiches) : E461003-000 classique 40 % polyester fibre recyclée, 32 % acrylique, 21 % viscose, 7 % élasthanne, 14,90 € ; E469742-000 classique 33/31/21/15, 14,90 € ; E461001-000 manches courtes 40/32/21/7 ; E461011-000 Ultra Chaud 33 % polyester recyclé, 32 % acrylique, 21 % viscose, 14 % élasthanne, 29,90 € ; E479525-000 Ultra Chaud 35/34/23/8 ; E478965-000 Ultra Chaud 35 acrylique/34 polyester recyclé/23 viscose/8 élasthanne ; E478628-000 « coton mélangé Extra Chaud » 62 coton/29 acrylique/9 élasthanne ou 54/22/11/9/4 (coton, acrylique, polyester, élasthanne, viscose) selon la couleur, 14,90 € (12,90 € promo) ; E481441-000 cachemire mélangé Extra Chaud 57 acrylique/28 viscose/9 cachemire/6 élasthanne, 24,90 € (19,90 € promo, plus bas 30 j = 24,90 €), « meilleure vente » ; E493521-000 côtelé cachemire 56/33/6/5, 29,90 €. V (étiquette via fiche) [S1]
- Même jour, JP : E461003-000 40/32/21/7 (¥1 290) ; E469742-000 33/31/21/15 ; E461011-000 33/32/21/14 (¥1 990) ; E479525-000 35/34/23/8 ; E479450-000 极暖コットン 56/22/11/8/3 ou 64/28/8 (¥2 490) ; E495636-000 フリース タートル 70 acrylique/30 rayonne (¥1 990) ; E461148-000 ウルトラライト 65/28/7 (¥990) ; E482160-000 毯 64 acrylique/25 polyester/11 rayonne (¥5 990). V [S2]
- Uniqlo FR : Ultra Chaud « Une matière Ultra Stretch ». M [S1]
- Les chiffres de composition changent entre l'ancien modèle 2020 (50/33/13/4, relevé par un blog, dossier 13/11) et 2026 : composition = fait lu sur l'étiquette du modèle précis. ⚠

## 5. Versions
- Uniqlo FR 29/10/2021 : trois gammes ; HEATTECH Coton « 1,5 fois plus chaud », A/H 2021, « auparavant connu sous le nom de HEATTECH Extra Chaud », « doublure 100 % coton » ; Ultra Chaud « 2,25 fois plus chaud », « plus épaisse et opaque », « se portent seuls ou sous vos vêtements », tissu plus épais à fibres plus longues. M [S3]
- Uniqlo Japon 25/09/2013 : Extra Warm annoncé le 25/09/2013, en vente le 04/11/2013, col rond ¥1 500 TTC ; maille modifiée + face peau brossée ; « environ 1,5 fois » ; CLO ×1,4 (hommes), ×1,6 (femmes) ; méthode ISO 9920. M (dossier 13/11) [S14b]
- Uniqlo PH 06/12/2019 : 3 niveaux ; Ultra Warm = extérieur gaufré + doublure brossée à poil plus long, ×2,25 ; ≈ ×1,5 d'Extra Warm ; 11 fonctions. M (dossier 13/11) [S16]
- FashionSnap 26/09/2023 : 20e anniversaire, cumul « environ 1,5 milliard » (15億枚) ; Ultra Light « le plus fin » ; « environ 20 % plus léger » ; gamme 590 à 4 990 ¥ ; Heattech Cotton homme en polyester recyclé. M [S15]
- Gamme « Pile » : non trouvée en vente le 30/11/2026 (FR et JP). Heattech Fleece : trouvé au JP (E495636-000). « Heattech Pile » reste cité dans la mission : non vérifié.
- Fiche FR Ultra Chaud : « En coton ultra chaud » alors que la composition ne contient pas de coton ; « peut également être porté lors de vos activités sportives en pleine nature ». M [S1] ⚠ (le dossier du 13/11 signalait déjà la contradiction avec une limite « pas pour le sport »).

## 6. Couches
- Wikipedia (Clothing insulation) : trois couches, hygiène/peau, milieu épaisse qui emprisonne l'air, extérieure fine coupe-vent. [S19]
- Decathlon : « couche 1 ou seconde peau, pour rester au sec ; couche 2 ou couche isolante, pour conserver la chaleur ; couche 3 ou couche protectrice, pour protéger des intempéries ». M [S33]
- Uniqlo FR 2021 : classique « idéal à porter sous un pull pour une couche de chaleur supplémentaire » (page « secrets » de la technologie, 2017) ; cols ronds, V, U. M [S3, S3b]
- Accessoires Heattech FR 30/11/2026 : gants 12,90 à 24,90 €, bonnets 12,90 à 19,90 €, écharpe 24,90 €, chaussettes 7,90 € ; JP : couverture simple ¥5 990, double ¥6 990 (E482160/E482161). V [S1, S2]
- Température d'usage : fourchettes Uniqlo CA/BE (-20 à 10 °C Ultra, -5 à 15 °C Extra) vues dans un résumé de moteur de recherche, non ouvertes : non utilisées. ⚠

## 7. Histoire
- 24/04/2000 vers 14 h, réunion chez Toray, ~30 min en tête-à-tête Yanai/Maeda ; « We will be partnering with Toray ». M (entretien Toray postérieur à 2017) (dossier 13/11) [S5]
- Fleece : ~26 millions à l'A/H 2000. V (2 sources, dossier 13/11) [S7]
- Demande « un matériau fin et chaud qu'on puisse porter sous un jean » ; fibres pour un seul client « hors de question » sans ligne dédiée ; frictions (Uniqlo ne faisait que des tissus finis) ; ~50 personnes, 3 à 4 réunions par semaine (« société virtuelle »). M (dossier 13/11) [S5, S7]
- 2003 selon Uniqlo Japon (11e année en 2013) [S9b] ; 2006 selon Toray (partenariat, 1er produit à 4 fibres) [S4, S5] ; « il y a 17 ans » en 2021 selon Uniqlo FR, soit 2004 [S3]. ⚠ Trois dates pour le même fait.
- Daiwa 30/03/2016 + communiqué Uniqlo 10/2007 : 2003 homme/une fonction/coton creux ; 2004 « Plus » ; 2005 femme hydratante ; 2006 micro-acrylique ; 2007 stretch + pub TV ; automne 2008 international. V (dossier 13/11) [S6]
- 2012 : « absorption-libération » ; 2009 antistatique + tenue de forme ; 2011 désodorisant. M [S12]
- Conférence 25/08/2011 : Boeing carbone / Apple smartphone ; ~200 M cumulés dont 80 M l'an précédent. M (dossier 13/11) [S9]
- 22/10/2010 (Yanai) : > 100 M cumulés, objectif 70 M, 125 articles (27 hommes/77 femmes/21 enfants), prix 990 et 1 500 ¥ (adultes), 500 et 790 ¥ (enfants), boutiques éphémères JR Shinagawa et Shinjuku (100 000 pièces chacune), étranger 10 à 15 % attendu. M [S10]
- 17/11/2015 : plan Toray/Uniqlo 2016-2020, 1 000 milliards de yens cumulés (objectif). V (Newswitch, dossier 13/11) [S16b]
- HEATTECH™ marque déposée de Fast Retailing. M (Toray) [S5b]
- Ultra Warm : article WWD Japan 08/12/2016, « 1,5 à 2,25 fois » ; mois de lancement non confirmé. M (dossier 13/11) [S11b] ⚠

## 8. Ventes
- 2003 ≈ 1,5 M ; 2007 20 M ; 2008 28 M (dont 1 M étranger) ; 2009 50 M ; 2012 130 M (plan). V (Daiwa, Toyo Keizai, communiqué 05/11/2009, WWD Japan) [S6, S7, S8, S11]
- 05/11/2009 : « 28 M l'an dernier », 50 M préparés pour l'hiver 2009. M [S8]
- Cumul : > 100 M (octobre 2010) ; ~200 M (août 2011) ; > 400 M ≈ 2013 (FashionUnited 08/11/2013, source unique) ; ≈ 1 Md en 2017 (note ※1 : inclut une projection de fin de saison), 700 000 km de tissu = 17,5 tours de la Terre (Uniqlo) ; ≈ 1,5 Md en 2023 (FashionSnap 26/09/2023, DIME 12/10/2023, WWD Japan 27/12/2023). [S14, S15]
- ⚠ +600 M en 4 ans (2013-2017) puis +500 M en 6 ans (2017-2023) : sous le rythme de 130 M par an du plan 2012. Non tranché.
- ×18,7 = 28 / 1,5. C
- Fast Retailing exercice clos 31/08/2026 : CA 3 963 389 M¥ (+16,6 %) ; aucune ligne HEATTECH. V (dossier 13/11) [S38]
- WWD Japan 2012 : 130 M × 900-1 000 ¥ = 117-130 Md¥ : hypothèse de journaliste. [S11]
- Aucun chiffre Heattech 2024-2026 trouvé (recherches en japonais et en anglais).

## 9. Preuves
- Étiquettes : V / M / A (grille du cours). 
- Sondage Uniqlo 2017, 594 adultes japonais : 98,1 % connaissent Heattech, 67,8 % en ont acheté. M [S3]
- Öko-Test 09/10/2015 : 14 sous-vêtements fonctionnels (Bergans, Wed'ze, Odlo, Maier Sports, McKinley, X-Bionic, Spyder, Medico, Hickory, Falke, Kaikkialla, Icebreaker 200 Oasis, Skinfit, Ortovox) ; insuffisants en isolation : 12 sur 14 « comme du sous-vêtement ordinaire » ; Uniqlo absent. V [S25]
- Stiftung Warentest (test de T-shirts mérinos, 12 modèles dont 6 purs et 6 mélangés, numéro 9/2026 ou 10/2026, deux sources) : détail payant, non lu. ⚠
- Que Choisir : aucun test de sous-vêtements thermiques trouvé. Test-Achats : rien. 
- Avis clients sur uniqlo.com/fr : classique 4,8/5 (1 301 avis), Ultra Chaud 4,8 (829), cachemire 4,8 (421), 30/11/2026. A [S1]
- CNN Underscored (Smartwool vs Uniqlo Heattech Ultra Warm) : page inaccessible (HTTP 451), résumé de moteur de recherche seulement : verdict non cité. ⚠ Which? : classement fondé sur des avis de clients, pas sur des mesures (résumé de moteur de recherche). ⚠ My-best (Japon) : socquettes Heattech, +2,26 °C en moyenne au bout du pied (résumé de moteur de recherche, page non ouverte, non utilisé). ⚠

## 10. Rivaux
- Decathlon Wedze BL 500 haut homme : 15,99 € (prix actuel), tissu principal 9,0 % élasthanne et 91,0 % polyester, lu le 30/11/2026 via un service de lecture de page (Cloudflare bloque les robots). V [S33]
- Damart : créée en 1953 par la famille Despature, Thermolactyl 1953, « fibre aux propriétés triboélectriques de protection contre le froid et l'humidité » ; 300 M de pièces en 2012, > 400 M en 2017 (revendication). M (Wikipédia FR) [S37]
- Damart Thermolactyl degré 4 T-shirt manches longues : 27,99 € au lieu de 39,99 €, 83 % acrylique, 13 % modal, 4 % élasthanne (La Redoute*). ⚠ Lu dans un résumé de moteur de recherche, page non ouverte (Cloudflare) : fragile. [S37b]
- Icebreaker 200 Oasis (homme, col rond) : 100 % mérinos, 217 g en M (page eu.icebreaker.com, ouverte) [S35] ; prix conseillé 99,95 € (alltricks 89 € vu, snowleader 74,90 € soldé, eu.icebreaker.com outlet 89,95 €) lu dans des résumés de moteur de recherche, non confirmé sur la page. ⚠
- Smartwool Merino 150 baselayer manches longues : 84,95 € TTC (smartwool.eu/fr), résumé de moteur de recherche, page non rouverte (404 par le lecteur). ⚠ [S36]
- Mont-bell (webshop.montbell.jp, 30/11/2026) : Zeo-Line M.W. ラウンドネックシャツ ¥4 730 TTC, polyester 100 %, 159 g (id 1107704) ; Super Merino Wool M.W. ¥8 800 TTC, laine 85 % + polyester 15 %, 165 g (id 1107654). V [S32]
- Patagonia Capilene Thermal Weight Crew : 92 % polyester, 8 % élasthanne, 147 g (Hardloop) ; prix non relevé (page Hardloop sans prix lisible) : non utilisé dans le cours. [S34] ⚠
- Mizuno 14/09/2023 : édition 30 ans « 厚手ウール for 極寒 » ≈ 60 % mérinos, ¥9 900 la pièce. M [S31]
- Gunze Hot Magic « ふっくらCotton MH4646N » ¥1 956 TTC au 21/07/2026 (shopstaff.jp, vu dans un résumé de moteur de recherche), technologie « NextRA+WARM ». ⚠ [S39]
- Muji, GU : sites bloqués aux robots, rien relevé.
- Toyobo / Japan Exlan (JCFA News Letter n° 7, février 2014) : fibre acrylate « eks hyper », 3 fois plus de chaleur que la rayonne par absorption d'humidité ; ~35 % d'eau en poids contre ~11 % pour la rayonne. M [S40]
- Ratios de prix : 100/14,90 = 6,7 ; 84,95/14,90 = 5,7 ; 8 800/1 290 = 6,8 : « environ six à sept fois ». C
- 4 730 / 174,81 = 27,06 € : « environ 27 € ». C

## 11. Défauts et entretien
- Fiche FR (E461003-000 et autres) : « Lavage en machine sur cycle délicat à une température maximale de 40 °C, Ne pas nettoyer à sec, Ne convient pas au séchage en machine. Rejette des microfibres plastiques dans l'environnement lors du lavage. » V [S1]
- Napper et Thompson, Mar Pollut Bull 112(1-2):39-45, 2016 : par lavage de 6 kg, 728 789 fibres (acrylique), 496 030 (polyester), 137 951 (polyester-coton) ; 30 et 40 °C ; fibres de 11,9 à 17,7 µm de diamètre et 5,0 à 7,8 mm de long ; lessives biologiques et adoucissants tendaient à libérer davantage. V (PubMed 27686821 ; Université de Plymouth) [S23]
- Callewaert et al., Appl Environ Microbiol 80(21):6611-6619, 2014 : 26 volontaires, séance de vélo en salle ; polyester moins agréable et plus intense que le coton ; microcoques presque uniquement sur le synthétique ; staphylocoques sur les deux. V [S24]
- Bouloche : acrylique « peut peluche » mais variantes peu boulochantes (Wikipedia) [S28]. Mécanisme (fibre forte garde la boule, laine et cellulosiques la perdent) : tiré de brevets et d'un article Emerald dans un résumé de moteur de recherche, non rouverts. ⚠
- Statique : Uniqlo PH 2019 « fibres qui retiennent bien l'humidité limitent la statique » ; liste de 11 fonctions dont antistatique, anti-odeur, antibactérien, huile d'argan, tenue de forme, sans chiffre. M [S16]
- Loi AGEC art. 79 : filtre à microfibres sur lave-linge neufs « à compter du 1er janvier 2025 » ; le décret d'application ne serait pas publié d'après des questions écrites de députés (dates affichées incohérentes). ⚠ État actuel non vérifié.
- Pays de fabrication (fiches du 30/11/2026) : E461003-000 BD, CN, IN, VN ; E461011-000 BD, CN, VN ; E481441-000 BD, CN, VN ; E469742-000 BD, VN. V (fiche) [S1]

## 12. Test
- Noms japonais : 極暖 (Extra Warm), 超極暖 (Ultra Warm), ヒートテック (classique) dans les titres des fiches JP du 30/11/2026. [S2]
- Fourchettes de composition (viscose 21-23 %, acrylique 31-35 %, élasthanne 7-15 % sur les classiques et Ultra Chaud relevés ; 6 % sur le cachemire) : lues dans les fiches ci-dessus. [S1, S2]
- Doublure brossée, poil plus long pour l'Ultra : M (Uniqlo 2013, 2019, 2021).
- Aucun geste en rayon ne mesure la chaleur : avis du rédacteur du cours.

## 13. Prix
- FR 30/11/2026 (TTC) : classique 14,90 € ; coton mélangé Extra Chaud 14,90 € (12,90 € promo) ; cachemire mélangé Extra Chaud 24,90 € (19,90 € promo ; plus bas des 30 jours : 24,90 €) ; Ultra Chaud 29,90 € ; chaussettes 7,90 €. V (prix affichés) [S1]
- JP 30/11/2026 (TTC) : classique ¥1 290 ; Ultra ¥1 990 ; cachemire ¥2 490 ; coton Extra Warm ¥2 490 (E479450) ou ¥990 (E478628) ; chaussettes ¥590. V [S2]
- Conversions au cours BCE du 27/11/2026 : ¥1 290 = 7,38 € ; ¥1 990 = 11,38 € ; ¥2 490 = 14,24 € ; ¥590 = 3,38 €. Hors taxe (÷ 1,1) : ¥1 173 = 6,71 € ; ¥1 809 = 10,35 € ; ¥2 264 = 12,95 € ; ¥536 = 3,07 €. 4 × ¥1 173 = ¥4 691 ; 5 × ¥1 173 = ¥5 864. Écarts FR/JP : 14,90/7,38 = 2,02 ; 29,90/11,38 = 2,63. C
- Repères historiques JP (jamais le même modèle) : 2010 ¥990 et ¥1 500 [S10] ; 2017 T-shirt col V sans couture ¥1 500 hors taxe [S14] ; 2023 col roulé sans couture Princess Tam Tam ¥1 990 TTC, chaussettes ¥590 [S16c] ; 2026 col rond ¥1 290 TTC [S2].
- Détaxe : à partir du 1er novembre 2026, prix TTC en magasin, remboursement après confirmation à la douane au départ (avant l'enregistrement du vol) ; seuil ≥ ¥5 000 hors taxe par magasin et par jour ; confirmation sous 90 jours (30 jours avant) ; si un seul article d'un reçu manque, aucun n'est remboursé ; remboursement par le magasin ou son prestataire ; consommables consommés au Japon exclus ; Visit Japan Web pour certains aéroports. V (MLIT, JNTO) [S29]
- Taux de 10 % : japan-guide (« généralement 10 % ») ; non lu sur la page officielle MLIT. ⚠ [S29b]
- Procédure de remboursement propre à Uniqlo et participation de tous ses magasins : non vérifiées.
- Prix Vinted de Heattech d'occasion : non relevés.

## Incertain (non écrit comme un fait dans le cours ou signalé dans une note)
- Origine du nom « HEATTECH » : aucune source.
- Hausse de température en °C attribuable à Heattech ; chaleur d'adsorption en J/g de ses fibres ; valeur clo absolue : aucune source.
- Test indépendant avec mesures sur Heattech : aucun trouvé. Le résumé CNN Underscored et les avis Which? ne sont pas des mesures.
- 2003, 2004 ou 2006 : non tranché. 1,5 Md en 2023 : date d'arrêt du compteur inconnue.
- Mizuno 1993 : déduit du « 30e anniversaire » ; l'article Impress de 2023 que j'ai ouvert ne donne pas l'année.
- Étude Bröde et al. : lue par résumé, applicable à des vêtements de protection.
- Prix Icebreaker, Smartwool, Damart (La Redoute), Gunze : lus dans des résumés de moteur de recherche, non confirmés sur la page.
- Température d'usage par niveau : non relevée sur la page française.
- Heattech Pile : non trouvé. Muji, GU : rien relevé.

## Table des sources
| Code | Source | URL |
|---|---|---|
| S1 | Uniqlo France, fiches produit (API), 30/11/2026 | https://www.uniqlo.com/fr/fr/products/E461003/00 (et E461011, E469742, E478628, E481441, E479525, E478965, E493521) |
| S2 | Uniqlo Japon, fiches produit (API), 30/11/2026 | https://www.uniqlo.com/jp/ja/products/E461003-000 (et E469742, E479525, E461011, E479450, E495636, E461148, E482160) |
| S3 | Uniqlo France, « HEATTECH : pour en finir avec le froid », 29/10/2021 | https://www.uniqlo.com/fr/fr/news/topics/2021102901/ |
| S3b | Uniqlo France, « Les secrets derrière la technologie HEATTECH » | https://www.uniqlo.com/fr/fr/timeline/detail/201711143523/ |
| S4 | Toray × Uniqlo, partenariat | https://www.toray.com/partnership/uniqlo/ |
| S5 | Toray × NewsPicks (entretien) (dossier 13/11) | https://www.toray.com/story_newspicks/newspicks_09.html |
| S5b | Toray, histoire (marque déposée) (dossier 13/11) | https://www.toray.com/aboutus/history/his_2000_01.html |
| S6 | Daiwa Institute of Research, 30/03/2016 (dossier 13/11) | https://www.dir.co.jp/report/consulting/vision/20160330_010770.pdf |
| S7 | Toyo Keizai Online, fin 2008 (dossier 13/11) | https://toyokeizai.net/articles/-/2768?display=b |
| S8 | Uniqlo Japon, communiqué 05/11/2009 (dossier 13/11) | https://www.uniqlo.com/jp/ja/contents/corp/press-release/2009/11/110515_ht.html |
| S9 | Mynavi News, 26/08/2011 (dossier 13/11) | https://news.mynavi.jp/article/20110826-uniqlo |
| S9b | Kyodo News PR Wire, Uniqlo 25/09/2013 (dossier 13/11) | https://kyodonewsprwire.jp/release/201309254863 |
| S10 | Ryutsuu.biz, conférence du 22/10/2010 | https://www.ryutsuu.biz/backnumber/commodity/c102201.html |
| S11 | WWD Japan, 08/11/2012 (dossier 13/11) | https://www.wwdjapan.com/articles/196004 |
| S11b | WWD Japan, 08/12/2016 (dossier 13/11) | https://www.wwdjapan.com/articles/360435 |
| S12 | Uniqlo Japon, communiqué 26/09/2012 (dossier 13/11) | https://www.uniqlo.com/jp/ja/contents/corp/press-release/2012/09/092615_ht.html |
| S13b | Vogue Scandinavia, 09/11/2023 (dossier 13/11) | https://www.voguescandinavia.com/articles/uniqlo-heat-tech-in-scandinavian-staple-20th-anniversary |
| S14 | Uniqlo Japon, communiqué 25/09/2017 (dossier 13/11) | https://www.uniqlo.com/jp/ja/contents/corp/press-release/2017/09/17092514_ht.html |
| S14b | Uniqlo Japon, communiqué 25/09/2013 (dossier 13/11) | https://www.uniqlo.com/jp/ja/contents/corp/press-release/2013/09/092514_ht.html |
| S15 | FashionSnap, 26/09/2023 | https://www.fashionsnap.com/article/2023-09-26/uniqlo-heattech-ultra-light/ |
| S16 | Uniqlo Philippines, 06/12/2019 (dossier 13/11) | https://www.uniqlo.com/ph/en/news/topics/2019120601/ |
| S16b | Newswitch, 18/11/2015 (dossier 13/11) | https://newswitch.jp/p/2690 |
| S16c | DIME, 12/10/2023 (dossier 13/11) | https://dime.jp/genre/1666214/ |
| S17 | Office européen des brevets, EP 1 260 355 A1 (dossier 13/11) | https://data.epo.org/publication-server/rest/v1.2/patents/EP1260355NWA1/document.html |
| S18 | Abedin et DenHartog, Fibers 14(1):15, 2026 (Crossref) | https://api.crossref.org/works/10.3390/fib14010015 |
| S19 | Wikipedia, Clothing insulation | https://en.wikipedia.org/wiki/Clothing_insulation |
| S20 | Wikipedia, List of thermal conductivities | https://en.wikipedia.org/wiki/List_of_thermal_conductivities |
| S21 | Wikipedia, Insensible perspiration et Perspiration | https://en.wikipedia.org/wiki/Insensible_perspiration , https://en.wikipedia.org/wiki/Perspiration |
| S22 | Bröde et al., Eur J Appl Physiol 2008 (PMID 18084775) | https://www.pubmed.gov/18084775/ |
| S23 | Napper et Thompson, Mar Pollut Bull 2016 (PMID 27686821) ; Univ. de Plymouth | https://pubmed.ncbi.nlm.nih.gov/27686821/ |
| S24 | Callewaert et al., Appl Environ Microbiol 2014 | https://pmc.ncbi.nlm.nih.gov/articles/PMC4249026 |
| S25 | Öko-Test, « 14 Funktionstextilien für den Winter », 09/10/2015 | https://www.oekotest.de/freizeit-technik/14-Funktionstextilien-fuer-den-Winter-im-Test_106887_1.html |
| S26 | Douanes japonaises, taux officiels d'humidité (11部) | https://www.customs.go.jp/tariff/kaisetu/data2/11bd.pdf |
| S27 | Wikipedia, Thermoregulation | https://en.wikipedia.org/wiki/Thermoregulation |
| S28 | Wikipedia, Viscose ; Acrylic fiber ; Spandex | https://en.wikipedia.org/wiki/Viscose , https://en.wikipedia.org/wiki/Acrylic_fiber , https://en.wikipedia.org/wiki/Spandex |
| S28b | Wikipedia, Adsorption | https://en.wikipedia.org/wiki/Adsorption |
| S29 | MLIT (Agence du tourisme), « リファンド方式とは » ; JNTO | https://www.mlit.go.jp/kankocho/tax-free/page01_000001_00021.html , https://www.japan.travel/en/ca/news/changes-are-coming-to-japans-tax-free-shopping/ |
| S29b | japan-guide, tax-free shopping | https://www.japan-guide.com/news/tax-free-shopping.html |
| S30 | BCE, cours EUR/JPY | https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-jpy.en.html |
| S31 | Impress Watch, Mizuno Breath Thermo, 14/09/2023 | https://www.watch.impress.co.jp/docs/news/1531275.html |
| S32 | Mont-bell, boutique en ligne | https://webshop.montbell.jp/goods/disp.php?product_id=1107704 , https://webshop.montbell.jp/goods/disp.php?product_id=1107654 |
| S33 | Decathlon, Wedze BL 500 haut homme (via lecteur de page) | https://www.decathlon.fr/p/sous-vetement-thermique-de-ski-chaud-et-respirant-homme-bl-500-noir/340497/c382m8759460 |
| S34 | Hardloop, Patagonia Capilene Thermal Weight Crew | https://www.hardloop.fr/produit/10400-patagonia-capilene-thermal-weight-crew-sous-vetement-homme |
| S35 | Icebreaker Europe, 200 Oasis | https://eu.icebreaker.com/fr-fr/products/haut-thermique-manches-longues-col-rond-m-rinos-200-oasis-ib104365070 |
| S36 | Smartwool Europe, Merino 150 | https://www.smartwool.eu/fr/men-s-merino-150-baselayer-long-sleeve-45026.html |
| S37 | Wikipédia FR, Damart ; La Redoute | https://fr.wikipedia.org/wiki/Damart , https://www.laredoute.fr/ppdp/prod-601176783.aspx |
| S38 | Fast Retailing, résultats consolidés (dossier 13/11) | https://www.fastretailing.com/eng/ir/financial/pl_5yrs.html |
| S39 | Gunze Hot Magic MH4646N (shopstaff.jp) | https://shopstaff.jp/items/B0CDXBNYMF |
| S40 | Shinshu University / JCFA News Letter n° 7, Toyobo eks hyper | https://www.shinshu-u.ac.jp/faculty/textiles/db/seeds/pages/1971/en.php |

## Photos (Wikimedia Commons, voir `img/credits.json`)
une.jpg = neige à Mitaka (nakashi, CC BY-SA 2.0), laine-sem / rayonne-fibre / coton-fibre / troupeau (CSIRO, CC BY 3.0), acrylique (Edward Dowlman, domaine public), longjohns (Michael Coghlan, CC BY-SA 2.0), toray (CT-May, CC0), ginza (MIKI Yoshihito, CC BY 2.0), decathlon (Emilius123, CC BY-SA 4.0), montbell (掬茶, CC BY-SA 4.0), lave-linge (Petar Milošević, CC BY-SA 4.0), muji (Nick-D, CC BY-SA 4.0), narita (Nanashinodensyaku, CC BY-SA 4.0). Les photos du dossier de Damien : aucune (le dossier ne contient pas d'images).
