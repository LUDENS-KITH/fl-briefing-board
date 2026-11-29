# Journal des versions — FL Briefing Board

Les dates sont celles de la livraison effective. Chaque version note ce qui a été
**vérifié en exécutant**, pas seulement écrit.

## v1.36 — 2026-11-29

### Corrigé
- **Un pilote vu dans la trace d'un autre est dit « A volé, vu dans la trace d'un autre »** :
  FlightLedger compte désormais comme venu le pilote qui n'a pas versé sa trace mais que celle
  d'un autre nomme (Brindille et Lafman sur Tripwire). Sans ce libellé, le Board aurait écrit
  le code brut `seen_in_trace`.

### Vérifié
- `node tools/test_i18n.js` : 2909 vérifications, 0 en échec.

## v1.35 — 2026-11-26

### Corrigé
- **L'empilement des étiquettes de la v1.34 se voit enfin** : la v1.34 comptait l'écart en unités
  du terrain, minuscules à l'échelle du golfe ; vu dans le Board publié, les deux étiquettes
  restaient l'une sur l'autre. L'écart se compte maintenant en pixels d'écran.

## v1.34 — 2026-11-26

Second correctif du lot 32, vu le jour même sur la vraie opération Tripwire.

### Corrigé
- **Les étiquettes des pilotes partis du même endroit ne se couvrent plus** : Shoot et Guiness,
  catapultés du même porte-avions, avaient leurs deux étiquettes écrites au même point, illisibles.
  Une étiquette qui en recouvre une autre descend d'une ligne ; un départ ailleurs ne bouge pas.
  L'écart se calcule en pixels d'écran, à la vue où la planche des traces s'ouvre.

### Vérifié
- `node tools/test_traces.js` : 24/24 (4 cas neufs, en échec avant le correctif).

## v1.33 — 2026-11-26

Correctif du lot 32, vu le jour même sur la vraie opération Tripwire, depuis la page FlightLedger.

### Corrigé
- **L'étiquette d'une trace ne répète plus le nom du pilote** : « Guiness · Guiness · F/A-18C Hornet »
  devient « Guiness · F/A-18C Hornet ». L'indicatif n'est écrit que s'il dit autre chose que le nom
  du pilote (souvent le même dans DCS) ; « Shoot · Ledger 1-1 · F/A-18C » reste entier.

### Vérifié
- `node tools/test_traces.js` : 20/20, rouge avant le correctif sur le cas de Tripwire.

## v1.32 — 2026-11-26

Lot 32 du [plan d'action](docs/PLAN.md) : **chaque vol de l'opération sur la carte**
(plan FlightLedger du 2026-11-25, § 7, lot 4b).

### Ajouté
- **Une case « sur la carte » par vol** dans l'onglet Débrief du panneau Opération : cochée,
  la trace du vol est sur la planche « Traces des vols ». Toutes sont cochées à l'ouverture ;
  la planche déjà posée suit chaque case cochée ou décochée sans bouger la vue, pour
  comparer deux vols d'un coup d'œil. Tout décoché : la mission reste, le bouton se grise.
- **Une couleur par pilote**, pas par vol : deux vols du même pilote ont la même couleur,
  rappelée par une pastille devant son nom dans la liste. L'ordre suit le débrief.
- **Pilote · indicatif · appareil** écrit au départ de chaque trace, et l'appareil dans la
  liste des vols : ce que FlightLedger a dit (le registre du pilote), rien d'inventé.
- `traces.js` : ce qui se dessine, les couleurs, l'étiquette, les vols cochés et leur
  emprise, sans écran, testé par `tools/test_traces.js`.

### Rien d'enregistré
La sélection vit le temps de la page : ni localStorage ni IndexedDB, comme pour toute
opération.

### Vérifié en exécutant
`node tools/test_traces.js` 18/18, nouveau, en erreur sur la v1.31 (module absent) : vols
dessinables (trace effacée ou d'un seul point écartée), une couleur par pilote dans l'ordre
du débrief, la palette qui reprend au-delà de huit pilotes, étiquette sans indicatif ni
appareil inventé, vols cochés, emprise. `test_i18n` 2 904/2 904 · `test_kneeboards` 15/15 ·
`test_miz` 124/124 · `test_seo` · `test_symboles` 671 · `test_ecrans` 262 ·
`test_missiles` 468 · `test_radar` 26 · `test_magnetic` · banc de saisie en français et en
anglais. Au navigateur sans tête, servi en local, API simulée et vrai `.miz` de Tripwire,
par de vrais clics : trois cases pour trois vols tracés (la trace effacée n'en a pas), deux
pastilles de deux couleurs égales à celles des traits, deux vols de Shoot d'une couleur,
étiquette « Shoot · Ledger 1-1 · F/A-18C », un vol décoché quitte la planche sans changer la
vue, tout décoché garde la mission, aucune écriture locale, trois lectures sans cookie,
anglais, téléphone 375 px.

## v1.31 — 2026-11-25

Lot 31 du [plan d'action](docs/PLAN.md) : **l'opération FlightLedger dans le Board**
(plan FlightLedger du 2026-11-25, § 7, lots 4 et 4b).

### Ajouté
- **Ouverture depuis une opération** : FlightLedger ouvre le tableau sur
  `?op=<opération>&t=<jeton>` (bouton « Ouvrir le Briefing Board » de la page de
  l'opération). La mission jointe s'importe d'elle-même, en vue pilote ; le jeton quitte la
  barre d'adresse dès la lecture et revient seulement le temps d'un changement de langue.
- **Panneau « Opération »** (bouton ✈ Opération) : le titre, un lien vers l'opération sur
  FlightLedger, et deux onglets.
  - **Kneeboards** : les pages que la mission embarque, par appareil — communes
    (`KNEEBOARD/IMAGES`), puis celles du type (`KNEEBOARD/<type>/IMAGES`), casse et dossier
    IMAGES indifférents. Les appareils des places joueur d'abord ; un type qui a des pages
    sans place joueur est montré et le dit. Visionneuse : clic, ← →, Échap.
  - **Débrief** : qui a volé, chaque vol avec son lien vers FlightLedger, un vol privé dit
    comme tel ; le même filtre que la page de l'opération.
- **Traces sur la carte** (lot 4b) : une planche « Traces des vols », la mission clonée
  dessous et ancrée, la trace simplifiée de chaque vol (300 points au plus, venus de
  FlightLedger) en trait plein, le pilote écrit au départ. Une trace effacée par la
  conservation de l'offre, brouillée à l'enregistrement ou absente est dite, pas dessinée.
- `miz.js` : `kneeboards`, `kneeboardIndex`, `kneeboardPages`, `kneeboardTypes`, et
  `playerTypes` dans la lecture d'une mission.

### Rien d'enregistré
Comme la démo, une opération n'écrit rien dans le navigateur, ni localStorage ni
IndexedDB, et ne relit pas le tableau du visiteur : elle part d'un tableau vierge. Pour
garder son travail, on enregistre le briefing (⇩ Briefing).

### Refus dits au pilote
Lien expiré (15 minutes), lien d'une autre opération, droits perdus, mission du serveur
sans fichier, FlightLedger injoignable : chaque cas a sa phrase, en français et en
anglais, et dit quoi faire.

### Vérifié en exécutant
`node tools/test_kneeboards.js` 15/15, nouveau, en erreur sur la v1.30 (fonctions
absentes) : mission fabriquée (casse, dossier IMAGES, rangement trop profond refusé,
fichier non image écarté, ravitailleur IA hors des places joueur), puis le `.miz` réel
d'Opération Tripwire : 13 pages, 8 communes, **9 pages par Hornet**, 4 pages F-15ESE sans
place joueur. `test_i18n` 2 884/2 884 (il lit désormais `operation.js`) · `test_miz`
124/124 · `test_seo` · `test_symboles` 671 · `test_ecrans` 262 · `test_missiles` 468 ·
`test_radar` 26 · `test_magnetic` · banc 112/112. Au navigateur sans tête, servi en local
avec une API simulée et le vrai Tripwire : jeton retiré de l'adresse, mission importée en
vue pilote, 9 kneeboards du Hornet lus en image, débrief et liens en nouvel onglet,
planche des traces sur la mission, aucune écriture locale, trois lectures sans cookie,
anglais, refus 410 et 409, téléphone 375 px.

## v1.30 — 2026-11-19

Lot 30 du [plan d'action](docs/PLAN.md) : **un onglet Missiles, rangé par Fox**. Demande
de Vince : « un onglet pour les missiles et leurs classification Fox 1/2/3 ».

### Ajouté
- **Onglet Missiles** dans la palette, à côté de Formes et Écrans de bord : 56 missiles
  air-air de DCS en trois groupes — **Fox 1** (radar semi-actif : AIM-7, R-27R/ER,
  Super 530…), **Fox 2** (infrarouge : AIM-9, R-73, R-27T/ET, Magic, PL-5, PL-8…),
  **Fox 3** (radar actif : AIM-120, AIM-54, R-77, MICA EM, PL-12, SD-10). Chaque vignette
  porte le chiffre de son Fox, qui reste droit quel que soit le cap ; posé, le missile
  écrit son nom dessous. La recherche trouve « Fox 2 » ou « AIM-120 ». L'onglet choisi se
  garde.
- **Classement tiré du jeu** : `tools/build_missiles.py` lit l'autodirecteur
  (`Head_Type`) que déclarent les fichiers d'armement lisibles de l'installation ;
  47 missiles sont classés ainsi (relevé dans `tools/data/missiles_dcs.tsv`).

### Écart au plan
- Neuf missiles ont leur fiche dans la base chiffrée du jeu : R-73, R-77, MICA IR et EM,
  R-24R/T, R-40R/T, R-33. Ils sont classés d'après leur désignation dans le jeu
  (`wsTypes.lua` : « MICA, IR », « MICA, AR », « PBB-AE »…, lettre R ou T des
  désignations russes) ; la table le dit pour chacun.

### Vérifié en exécutant
`node tools/test_missiles.js` 468/468, rouge avant le code (61 échecs) : table sans
doublon, Fox de chaque missile du jeu égal à ce que déclare son fichier, exemples
attendus (AIM-7M Fox 1, AIM-9X Fox 2, AIM-120C Fox 3…), Sea Sparrow écarté, une vignette
par missile sous son Fox, dessin sans erreur. 2 scénarios au banc : onglet, trois
groupes dans la langue choisie, missile posé avec son nom et son chiffre, recherche,
onglet gardé à la réouverture ; le scénario des onglets attend désormais trois onglets.

## v1.29 — 2026-11-18

Lot 25 du [plan d'action](docs/PLAN.md) : **le cercle d'une menace importée dit sa vraie
portée**, celle que DCS donne au système.

### Ajouté
- **Portées relevées dans le jeu** : `tools/portees_probe.lua`, posé le temps d'un
  lancement de DCS, a demandé au jeu la fiche de chaque type (`ThreatRange`,
  `ThreatRangeMin`, `DetectionRange` : les rayons des cercles de l'éditeur de mission et
  de la carte F10) ; `portees.js` en garde 126 types — Buk 50 km, Kub 25 km, S-300PS
  120 km, Patriot 100 km, Hawk 45 km, Tor 12 km, Osa 10,3 km, Shilka 2,5 km… Le relevé
  brut est gardé dans `tools/data/fl_portees.tsv`.
- **Cercle au rayon réel** : une défense aérienne importée d'une mission (.miz) porte la
  plus grande portée de ses unités ; sur la carte ou sur la planche sans carte à
  l'échelle, son cercle est tracé à ce rayon, étiqueté « portée max. DCS » — une
  enveloppe, pas une zone de destruction. Un SAM posé à la main garde le cercle du
  symbole ; un radar d'alerte n'a pas de cercle d'engagement.

### Écart au plan
- **Les navires** ne sont pas dans le relevé (il ne demandait que les véhicules) : ils
  gardent leur symbole. Sur 40 missions réelles du poste, 182 menaces sur 210 prennent
  leur rayon ; les 28 autres sont des navires et le poste de commandement du Buk.
- L'altitude maximale n'est pas dans la fiche lue : le dôme de la coupe reste posé à la
  main.

### Vérifié en exécutant
`node tools/test_miz.js` 124/124, 7 contrôles nouveaux rouges avant le code (table bien
formée, Buk à 50 km, plus grande portée du groupe, radar d'alerte et type inconnu sans
cercle, sans table). 2 scénarios au banc : rayon dessiné égal à 50 000 m sur la carte du
Caucase et sur la planche sans carte de Normandie, étiquette écrite, SAM posé à la main
inchangé. Banc complet en français et en anglais.

## v1.28 — 2026-11-12

Lot 29 du [plan d'action](docs/PLAN.md) : **les deux écrans que les manuels ne
permettaient pas de dessiner**, pris dans les fichiers du jeu. Demande de Vince : « trouve
une solution ».

### Ajouté
- **F-14B : le VDI du pilote**, d'après les scripts de l'indicateur
  (`Mods/aircraft/F14/Cockpit/Scripts/VerticalDisplayIndicator`) et sa texture : horizon,
  trapèzes du sol, échelle de tangage, index de roulis, bande de cap, symbole avion ; boîtier
  relevé sur la figure de face du manuel Heatblur (p. 69), valeurs de la capture de jeu de
  Chuck's Guide (p. 52).
- **A-10C II : la page 1 du STAT**, d'après les scripts du MFCD
  (`Cockpit/Scripts/MFCD/indicator/STAT`) : tableau des LRU, états par défaut, journal des
  pannes, boutons.

### Corrigé
- **A-10C II, page 2 du STAT** : replacée sur les mêmes scripts (elle était décalée de
  0,02 vers la gauche et étirée en bas, figure prise de biais) ; elle montre enfin ce que
  l'A-10C II a de plus que l'A-10C de la figure 210 — la ligne HMCS, NEXT vers la page 3,
  → HMCS.

### Vérifié en exécutant
Chaque écran rendu à côté de la capture ou de la figure redressée, puis superposé ; la
conversion des places du jeu vers le tableau contrôlée sur la page 2 (aucun pixel d'écart
avec un placement indépendant) · `test_ecrans` 262 · `test_i18n` 2 575 · banc 108/108 en
français et en anglais. **Pas encore comparé au jeu ouvert.**

## v1.27 — 2026-11-12

Lot 28 du [plan d'action](docs/PLAN.md) : **la bibliothèque d'écrans, les autres pages
et les autres modules**. Demande de Vince : « Et les autres modules ? la bibliothèque est
quasiment vide ».

### Ajouté
- **27 écrans**, 35 en tout, chacun dans le boîtier de son poste :
  - F/A-18C : SA, HSI, AZ/EL, SMS air-sol, ATFLIR air-sol ;
  - F-16C : HSD, SMS, pod de désignation A-G, FCR GM ;
  - A-10C II : Maverick, STAT, pod en air-air, profils du DSMS ;
  - **AH-64D** (nouveau) : TSD, FCR GTM, WPN, ASE, dans le MPD ;
  - **F-14B** (nouveau) : TID et DDD du RIO, HSD du pilote ;
  - **F-15C** (nouveau) : VSD, TEWS ;
  - **Mirage F1** (nouveau) : scope du radar Cyrano, recherche et accroché ;
  - **Su-25T** (nouveau) : écran TV, acquisition et cible accrochée, SPO-15.
- Un fichier par module dans `ecrans/` ; la palette montre huit boutons de module.

### Vérifié en exécutant
Chaque écran mesuré sur l'image d'origine de sa figure et rendu à côté d'elle (figure,
rendu, superposition) jusqu'à coïncider · `test_ecrans` 248 vérifications (chaque fichier
chargé, chaque écran dessiné en grand et en vignette sans erreur, boîtier connu, module,
cité dans RADAR.md) · `test_i18n` 2 537 · 1 scénario au banc, rouge sans les fichiers
(chaque module a ses écrans dans sa palette, chacun des 27 se pose et se dessine) · banc
complet 108/108 en français et en anglais. **Pas encore comparé au jeu ouvert.**

## v1.26 — 2026-11-11

Lot 27 du [plan d'action](docs/PLAN.md) : **chaque écran dans le boîtier de son avion**.
Constat de Vince : les écrans du F/A-18C avaient le boîtier d'un MFD de F-16C — le même
cadre générique servait aux deux.

### Corrigé
- **F/A-18C** : le DDI du jeu — coins du haut coupés à 45°, platine du bouton
  NIGHT/DAY/OFF au-dessus du rang du haut, molettes BRT et CONT aux coins du bas, boutons
  arrondis marqués d'une barre, fentes entre eux, verre aux coins largement arrondis.
- **F-16C** : le MFD du jeu — boîtier carré gris bleuté, boutons carrés en relief, les
  quatre bascules GAIN, SYM, BRT et CON aux coins.
- **A-10C II** : le MFCD remis à la figure — boutons gris clair reliés au verre par un
  trait, bascules + ADJ −, + DSP −, + CON −, + BRT − et − SYM + écrites, bouton DAY/NT/OFF
  et sa plaque, vis du boîtier.
- Chaque boîtier est relevé sur l'image d'origine de la figure du manuel ED (DDI :
  figure 82 ; MFD : p. 394 ; MFCD : figure 228). Le contenu des pages ne bouge pas ; la
  vue radar liée suit le nouveau cadre.

### Vérifié en exécutant
1 scénario au banc, rouge sur la v1.25 (platine NIGHT/DAY du DDI, coin coupé, bascule GAIN
du MFD, bascule et boutons gris clair du MFCD) · 5 scénarios d'écrans mis au cadre du
boîtier · banc complet 107/107 en français et en anglais · les trois boîtiers rendus à
côté des figures.

## v1.25 — 2026-11-10

Lot 26 du [plan d'action](docs/PLAN.md) : **chercher dans la palette**.

### Ajouté
- Un champ en tête de palette : un nom, un mot d'écran, un module ou un type d'unité DCS
  ne laisse que les vignettes qui correspondent, tous onglets confondus, chaque groupe
  d'écrans avec son module ; un type donne la famille que l'import lui donnerait (et, en
  silhouettes, la forme qui la remplace). Sans résultat, un message le dit. `Échap` vide
  le champ ; les lettres tapées n'y déclenchent aucun raccourci.

### Vérifié en exécutant
2 scénarios au banc, rouges avant le code (filtre, écrans d'un autre onglet, type DCS en
silhouettes et en OTAN, vignette trouvée posée ; sans résultat, `Échap`, raccourcis,
invite), en français et en anglais · banc complet dans les deux langues.

## v1.24 — 2026-11-10

Lot 20 du [plan d'action](docs/PLAN.md) : **la carte F10 en thème russe**.

### Ajouté
- Troisième valeur du réglage des symboles : **Silhouettes · OTAN · Russe**. Les 30
  familles dessinées en OTAN ont leur glyphe du thème russe de DCS — trait à la couleur
  de l'objet, bordé de noir, sans cadre —, redessiné en vecteurs d'après les icônes du
  jeu ; le FARP garde l'icône commune aux deux thèmes. Les familles DCS sont dans la
  palette en OTAN comme en russe ; le réglage se garde dans le navigateur et le fichier.

### Vérifié en exécutant
`test_symboles` 671 vérifications (chaque famille a son glyphe, à la clé de son icône
OTAN, dans son icône, cité dans SYMBOLES.md) · 3 scénarios au banc, rouges avant le code,
et 2 scénarios OTAN mis au réglage à trois valeurs · banc complet en français et en
anglais · les 30 glyphes rendus à côté des icônes du jeu agrandies. **Pas encore vu sur
la carte du jeu** : il faut ouvrir DCS.

## v1.23 — 2026-11-10

Lot 24 du [plan d'action](docs/PLAN.md) : **l'A-10C II, module de l'escadrille Sucellus,
entre dans les écrans de bord**.

### Ajouté
- Onglet **A-10C II** dans les écrans de bord : page **TAD** (anneaux de distance à
  l'échelle, appareil au centre, nord et repères cardinaux, ↑ ↓ changent l'échelle),
  page du **pod de désignation** (A-G, vidéo, réticule de poursuite de zone), page
  d'état du **DSMS** (onze stations, profil actif, canon, chronomètre des Maverick) —
  boîtier MFCD à ses 20 boutons et ses bascules.
- Symboles du TAD et de la liaison SA : bullseye, point de navigation, point tournant
  actif, SPI, curseur, losange du pod, membre de la patrouille, appareil de la liaison,
  amis au sol, mini-SPI ; réticules du pod : poursuite de point, marqueur laser.
- `docs/RADAR.md` devient la table des sources de tous les écrans de bord.

### Vérifié en exécutant
4 scénarios au banc, rouges avant le code · banc complet en français et en anglais ·
les trois pages rendues à côté des figures 228, 246 et 211 du manuel : deux écarts
relevés, corrigés. **Pas encore vu dans le cockpit** : il faut ouvrir DCS.

## v1.22 — 2026-11-10

Lot 22 du [plan d'action](docs/PLAN.md) : **le briefing reprend ce que l'auteur a tracé sur
la carte de sa mission**.

### Ajouté
- Import des **dessins de la carte F10** : traits (segments, segment, main levée), cercles,
  rectangles, ovales, flèches et zones libres, textes, icônes — à leur couleur, leur
  épaisseur et leur style (plein, tirets, pointillés), sous tout le reste et ancrés.
  Calques Common et Author, plus celui de la coalition du vol ; un objet masqué dans
  l'éditeur n'est pas posé ; la carte cachée aux pilotes d'un camp ne leur pose aucun
  dessin, sauf en vue du concepteur. Le bilan les compte.
- Une icône de dessin prend la famille de son icône DCS ; sans famille, un repère
  « objectif » et le nom de l'icône.
- Un texte du tableau peut tenir sur plusieurs lignes.

### Corrigé
- Icône DCS 0054 : une frégate (son image et son nom dans l'éditeur), et non la seconde
  icône du SAM moyenne portée qu'en disait SYMBOLES.md au lot 19 d'après le titre de
  `classifier.lua`. Les icônes 0005 et 0212 sont nommées « Supply » et « Engineers » par
  l'éditeur.

### Vérifié en exécutant
`test_miz` 117/117 (mission fabriquée : chaque primitive et chaque mode, cinq calques,
objet masqué, carte cachée aux rouges) · 1 scénario au banc, rouge sur la v1.19 · banc
97/97 en français et en anglais. Sandbox Colchide (59 dessins) et Champ du Registan (9)
rendus dans Brave : les cercles des pas de tir du Registan tombent sur leurs waypoints.
**Pas encore relu à côté de la carte de l'éditeur** : il faut ouvrir DCS ; en particulier,
l'ancrage d'un texte (coin haut-gauche retenu) n'est écrit dans aucun fichier lisible.

## v1.21 — 2026-11-10

Lot 21 du [plan d'action](docs/PLAN.md) : **une mission importée ressemble à sa carte F10,
et ne montre au pilote rien de ce que la carte lui cache**.

### Ajouté
- **Tous les groupes au sol et en mer** sont importés, chacun à la famille de son unité
  principale (chars, véhicules de combat, artillerie, lance-roquettes, infanterie,
  camions, défenses aériennes par portée, navires) ; l'étiquette porte le nom du groupe
  et ses types comptés.
- `mapclass.js` : la table type DCS → icône de la carte F10 → famille, relevée dans
  l'installation par `tools/build_mapclass.py` (900 types des packs et des mods, 451 à
  une famille du tableau). Seule la table est publiée.
- Deux familles : **Infanterie** (icône 0201 de DCS) et **Unité terrestre** (cadre nu,
  pour un type que la table ne connaît pas).
- Réglage **Vue pilote / Vue du concepteur** : la seconde pose aussi les groupes cachés,
  marqués « caché ». Gardé.
- Bilan de l'import : groupes au sol, unités cachées non posées, unités au symbole de leur
  catégorie et leurs types.

### Corrigé
- Un groupe caché sur la carte F10 était posé sur la planche : le tableau dévoilait au
  pilote les sites que la mission lui cache (relevé sur la Sandbox Colchide).

### Vérifié en exécutant
`test_miz` 100/100 (mission fabriquée : artillerie, chars, SAM et navire cachés, type
inconnu) · `test_symboles` 309/309 · 2 scénarios au banc, rouges sur la v1.19 · banc 96/96
en français et en anglais. Sandbox Colchide relue : 41 groupes cachés (211 unités) ne sont
plus posés en vue pilote ; posés et marqués en vue du concepteur ; vue à l'écran en OTAN.
**Écart** : les véhicules et navires de base de DCS (121 unités, 32 types sur la Sandbox)
prennent le symbole de leur catégorie — leur base est chiffrée, aucun fichier lisible ne
donne leur icône.

## v1.20 — 2026-11-10

Lot 23 du [plan d'action](docs/PLAN.md) : **les écrans de bord rangés par module, et
remis au plus près des figures du manuel**.

### Ajouté
- Palette en deux onglets, **Formes** et **Écrans de bord** ; dans les écrans, un bouton
  par module (F/A-18C, F-16C). L'onglet et le module choisis se gardent.

### Corrigé
- **F/A-18C, pages RWS, TWS et STT** : verre à sa taille, bandeau et graduations
  d'azimut, échelle d'élévation, libellés à leur place sur la figure (`SET`, `RSET`,
  `NCTR` en colonne, `NCTR` encadré, `RDR PRI`, options choisies encadrées), libellés
  manquants (`RSET` et `NCTR` en STT, `NCTR` en TWS), bouts de l'horizon, chevron de
  droite, champs de données à leur place avec le texte de la figure, altitudes du curseur.
- **F-16C, pages FCR RWS et TWS** : cadre du format avec ses libellés posés dessus, `FCR`
  en vidéo inverse, échelle d'élévation en tirets, échelle d'azimut d'antenne, symbole de
  référence de l'appareil, champs de données, altitudes du curseur ; la page TWS reprend
  les libellés du bas de sa propre figure.
- Le refus d'une marque d'un autre appareil nomme les modules (« F/A-18C », « F-16C »).

### Vérifié en exécutant
4 scénarios au banc, rouges sur la v1.19 · banc 94/94 en français et 94/94 en anglais ·
`test_i18n` 2 135/2 135 · `test_radar` 26/26. Chaque écran rendu en grand à côté de sa
figure du manuel ; la table des écarts de [RADAR.md](docs/RADAR.md) est vide pour les cinq
pages. Pas vu dans le cockpit.

## v1.19 — 2026-11-10

Lot 19 du [plan d'action](docs/PLAN.md) : **les symboles OTAN, comme la carte F10 de DCS**.

### Ajouté
- **Réglage Silhouettes / Symboles OTAN** dans la barre : tout le briefing passe aux
  symboles que DCS dessine sur la carte F10 et dans l'éditeur de mission (MIL-STD-2525,
  APP-6), et revient aux silhouettes d'un clic. Comme dans le jeu : un seul cadre pour les
  deux camps, rempli de la couleur de l'objet, trait et signe noirs. La flèche de
  direction de la norme montre le cap posé d'un geste ; un liseré clair détache le
  symbole d'un fond sombre.
- **15 familles de la carte DCS** dans la palette, en symboles OTAN : avion d'attaque, de
  transport, de reconnaissance, hélicoptère d'attaque, véhicule de combat, artillerie,
  lance-roquettes, véhicule à roues, canons antiaériens, SAM courte, moyenne et longue
  portée, poste de commandement, guerre électronique, sous-marin. En silhouettes, elles
  prennent le dessin le plus proche et un repère écrit.
- Le réglage est gardé dans le navigateur et dans le fichier de briefing ; un fichier
  d'avant la v1.19 s'ouvre en silhouettes. Kneeboard, PNG et présentation le suivent.
- Démo : une planche **Ordre de bataille**, à voir en symboles OTAN.
- [docs/SYMBOLES.md](docs/SYMBOLES.md) : le code de chaque symbole et l'icône DCS qu'il
  reproduit. Les symboles sont dessinés par [milsymbol](https://github.com/spatialillusions/milsymbol)
  (licence MIT) ; aucune image de DCS n'est publiée.

### Inchangé
- Marqueurs tactiques, armement et effets, aéroport, kit radar et coupe gardent leur
  dessin : la norme n'a pas de symbole pour ces repères, ni de vue de profil.

### Vérifié en exécutant
`test_symboles` 285/285, nouveau, rouge sur la v1.18 (29 échecs) · banc 90/90 en français
et 90/90 en anglais, les 7 scénarios nouveaux rouges sur la v1.18 · `test_i18n`
2 115/2 115 · `test_miz` 91/91 · `test_radar` 26/26 · `test_seo` 135/135 ·
`test_magnetic` 100/100. Les 28 symboles codés comparés aux icônes de l'installation DCS ;
le rendu n'a pas été vu sur la carte F10 en jeu.

## v1.18 — 2026-10-09

Lot 16 du [plan d'action](docs/PLAN.md), livraison 2 : **les guides et les exports suivent la langue**.

### Corrigé
- Palette anglaise : « Écran FCR RWS » et « Écran FCR TWS » (radar F-16C) restaient en
  français ; ils deviennent « FCR RWS display » et « FCR TWS display ».

### Modifié
- Guide anglais : il cite les libellés anglais de l'écran (« ▶ Present », « ⇧ Open »,
  « ✚ New », « ⬚ Frame », « ◎ Ownship », « Clear », « AGL »…), et non plus les français.
- Guide français : les boutons de la coupe cités tels qu'à l'écran (« ⛰ Relief »,
  « ◠ Menace SA », « ▤ Bloc d'alt. »).
- Les deux guides et le README disent comment choisir la langue.

### Vérifié en exécutant
`test_i18n` 1 914/1 914 : il contrôle désormais les boutons cités par chaque guide, et
il était rouge sur les 11 libellés français du guide anglais et sur les deux écrans FCR.
Banc 83/83 en français et 83/83 en anglais ; le nouveau scénario des exports
(kneeboard et PNG en anglais, date américaine) est rouge sur la v1.16.
**Correction** de la v1.17 : son « 82/82 en anglais » avait en fait tourné en français,
car le lanceur du banc perdait `&lang=en`. Le lanceur est corrigé, et le vrai passage
anglais n'a trouvé que trois vérifications du banc écrites en français seulement.

## v1.17 — 2026-10-09

Lot 16 du [plan d'action](docs/PLAN.md), livraison 1 : **l'interface en anglais (US)**.

### Ajouté
- **Interface en anglais** : boutons, info-bulles, palette, panneaux, messages, questions,
  textes dessinés sur les planches et les écrans radar. La langue suit le navigateur ; le
  bouton **EN / FR** de la barre la change à tout moment, sans perdre le travail, et le choix
  est gardé. `?lang=en` ou `?lang=fr` dans l'adresse la force.
- En anglais : nombres et dates au format US, caps « T » (vrai), côtés « L / R »,
  déclinaison « W ». Les noms DCS (appareils, armes, cartes, missions) ne changent pas.

### Modifié
- Les pages de présentation ouvrent l'outil et sa démo dans leur langue ; la question
  « Is the interface in English? » répond oui.

### Vérifié en exécutant
`test_i18n` 1 624/1 624, en échec sur une traduction retirée ou un texte affiché sans
traduction · banc 82/82 en français et 82/82 en anglais, les 5 scénarios nouveaux rouges sur
la v1.16 · `test_seo` 134/134 · `test_miz` 91/91 · `test_radar` 26/26.

## v1.16 — 2026-10-08

Lot 18 du [plan d'action](docs/PLAN.md), avancé au jour même : FL Briefing Board passe sur
**[briefing.flightledger.io](https://briefing.flightledger.io/)**. L'ancienne adresse redirige.

### Ajouté
- **Page de récupération** ([ludens-kith.github.io/fl-briefing-board-recuperation](https://ludens-kith.github.io/fl-briefing-board-recuperation/)) :
  elle relit, dans le navigateur, les briefings gardés à l'ancienne adresse et les rend en
  fichier de briefing, à rouvrir avec ⇧ Ouvrir. Rien n'est envoyé ni effacé.
- **Bandeau à la nouvelle adresse**, sur un tableau vierge, hors démo, jusqu'à fin novembre :
  « FL Briefing Board a déménagé », avec « Récupérer mes briefings » et « Compris ».
- Lien de récupération dans le panneau ⓘ.

### Modifié
- Adresses publiques (canonique, partage, plan du site, README, Soutenir) sur le nouveau domaine.
- L'avertissement d'avant la bascule (v1.15) est remplacé par ce bandeau.

### Vérifié en exécutant
Banc 77/77, scénarios nouveaux rouges sur le moteur d'avant · `test_seo` 133/133 ·
`test_miz` 91/91 · `test_radar` 26/26 · page de récupération sur la vraie ancienne origine.

## v1.15 — 2026-10-08

Lot 18 du [plan d'action](docs/PLAN.md) : le déménagement vers `briefing.flightledger.io`,
le lundi 12 octobre 2026.

### Ajouté
- **Bandeau de déménagement**, sur l'ancienne adresse seulement, hors démo, et seulement si
  un briefing est gardé dans le navigateur : FL Briefing Board déménage le 12 octobre, les
  briefings gardés ici ne suivront pas ; « ⇩ Enregistrer maintenant » télécharge le fichier
  de briefing, « Compris » ferme le bandeau pour de bon.

### Vérifié en exécutant
Banc 77/77, les 6 scénarios nouveaux rouges sur le moteur d'avant · rendu dans Brave.

## v1.14 — 2026-10-08

Lots 14 et 15 du [plan d'action](docs/PLAN.md), chantier Visibilité
([VISIBILITE.md](docs/VISIBILITE.md)) : que les moteurs de recherche et les aperçus de
partage sachent ce qu'est l'outil.

### Ajouté
- **Pages de présentation** en français (`fr/`) et en anglais (`en/`) : ce que fait
  l'outil, en captures de la démo publique, boutons vers le tableau et la démo, questions
  fréquentes, mention de non-affiliation. Liées entre elles pour les moteurs (`hreflang`).
- **Référencement du tableau** : titre, description, adresse canonique, aperçu de partage
  (Open Graph, carte Twitter avec l'image du dépôt), texte lisible sans script, liens vers
  les présentations dans le panneau ⓘ.
- **Guides rendus par GitHub Pages** : nom du site, description, image de partage ; les
  documents de travail (PLAN, ETAT, MODELE, RADAR, DEVELOPPER, VISIBILITE) ne sont plus
  proposés aux moteurs (`noindex`).
- `sitemap.xml` et `robots.txt` ; ce dernier ne prendra effet qu'avec un domaine propre.

### Vérifié en exécutant
`node tools/test_seo.js` 149/149, 27 échecs avant le code ; deux mutations signalées ·
pages rendues dans Brave à 1 440 et 375 px, sans image cassée ni défilement horizontal ·
banc 71/71, `test_miz` 91/91, `test_radar` 26/26.

## v1.13 — 2026-10-08

Lot 13 du [plan d'action](docs/PLAN.md), demandé par Vince : les numéros de waypoint.

### Corrigé
- **Un nouveau waypoint prend le plus petit numéro libre** de sa vue, posé ou copié. Le
  compteur d'avant ne redescendait jamais : supprimer les waypoints 1 à 3 faisait
  poser le 4, et la DTC du F/A-18C, limitée à 59, pouvait refuser une planche de trois
  points. Les waypoints existants gardent leur numéro (mission importée, DTC).
- Les liens **Guides** du panneau ⓘ ouvrent la page mise en forme, plus le Markdown brut.

### Modèle
- Le champ `wpN` disparaît des planches, de l'historique et des fichiers : le numéro se
  déduit des waypoints présents. Un fichier qui le porte encore s'ouvre, le champ est
  ignoré.

### Vérifié en exécutant
Banc 71/71, les 6 nouveaux scénarios rouges sur le moteur d'avant · `test_miz` 91/91,
`test_radar` 26/26, déclinaison magnétique · dans Brave, vrais clics : 1-2-3-4 posés, 2
supprimé, le suivant porte 2.

## v1.12 — 2026-10-07

Lot 12 du [plan d'action](docs/PLAN.md), demandé par Vince : les ravitailleurs et AWACS
de la mission.

### Ajouté
- **Import `.miz` : ravitailleurs et AWACS de l'IA**, reconnus à la tâche de leur groupe
  (`Refueling`, `AWACS`), des deux camps : route en tireté, orbite en symbole
  d'hippodrome, appareil accroché dessus (lot 10), étiquette « nom · niveau de l'orbite ·
  TACAN · fréquence ». Les trois formes d'orbite de l'éditeur sont lues (Circle,
  Race-Track jusqu'au point suivant, Anchored par sa branche chaude) ; l'altitude est
  celle de l'orbite, qui gouverne en vol.
- Le bilan d'import compte ravitailleurs et AWACS ; la carte cadre aussi leurs routes.

### Vérifié en exécutant
`node tools/test_miz.js` 91/91, 6 contrôles rouges avant le code · banc 65/65, le
nouveau scénario rouge sur le moteur d'avant · mission réelle de Vince dans Brave :
Texaco 11 (FL200, TCN 12Y TEX, 251.000) et Overlord 1 (FL250, 260.000) posés sur leurs
orbites, routes tiretées, bilan « 1 ravitailleur, 1 AWACS ».

## v1.11 — 2026-10-07

Lots 10 et 11 du [plan d'action](docs/PLAN.md), demandés par Vince : accrocher un
symbole à un autre ; repartir d'un tableau vierge.

### Ajouté
- **🔗 Accrocher** (touche `J`) : sélectionner un symbole ou un texte, 🔗, toucher le
  symbole qui le porte. L'objet accroché garde sa place sur ce symbole à tout zoom de
  la carte et le suit quand on le déplace, le tourne ou l'agrandit, cap compris. 🔗 de
  nouveau le décroche. Chaînes possibles, boucles refusées ; refus jamais muets.
- Copie (`Ctrl+D`), « + phase », animation entre phases, fichier de briefing et export
  kneeboard gardent l'accroche.
- Démo : l'hippodrome TEXACO et son ravitailleur accroché, sur Ingress et Attaque.
- **✚ Nouveau** : un nouveau briefing, sur un tableau vierge. Le tableau se garde dans le
  navigateur et revenait à chaque ouverture ; Effacer ne vidait que la planche affichée.
  Après confirmation, toutes les planches et leurs images sont effacées ; les
  préférences d'affichage restent.

### Corrigé — signalé par Vince
- **Sur une carte, un ravitailleur posé sur un hippodrome s'en écartait au zoom.** Un
  symbole garde sa taille à l'écran quand sa position suit le terrain : l'écart entre
  deux symboles grandissait ou rétrécissait, pas leur dessin. Accroché, l'objet vit
  dans le repère du dessin de son hôte.

### Vérifié en exécutant
Nouveau briefing : 3 scénarios rouges avant le code (banc 64/64), et un vrai clic dans
la démo sous Brave (confirmation, tableau vierge, message).

Accroche : banc 60/60, les 8 nouveaux scénarios rouges avant le code, mis en échec par deux
mutations (zoom ignoré dans le repère de l'hôte, glissé non détecté), plus un témoin du défaut
(non accroché, l'écart passe de 20,-43 px à 56,6,-121,6 px en trois crans de zoom) ·
`node tools/test_magnetic.js`, `test_miz.js` 83/83, `test_radar.js` 26/26 · démo dans
Brave, vrais gestes clavier et souris : écart écran du ravitailleur à l'orbite
identique aux zooms 7,6, 8,6 et 10,1 ; page kneeboard (zoom 7,86) avec le ravitailleur
sur sa branche, écran rendu intact après l'export ; ravitailleur sur l'orbite à
mi-transition Ingress → Attaque ; pointillé d'accroche à la sélection.

## v1.10 — 2026-10-06

Lot 9 du [plan d'action](docs/PLAN.md), engagé par Vince : la route du tableau dans la
DTC du F/A-18C.

### Ajouté
- **⇩ DTC** écrit les waypoints de la planche dans la cartouche de données (DTC) des
  F/A-18C d'un vol d'une mission DCS choisie comme support, et rend une copie
  `<mission> - FL Briefing.miz` : le pilote démarre ses points chargés, sans outil tiers.
  La mission d'origine n'est jamais modifiée.
- Format lu dans l'éditeur de mission du jeu (`me_managerDTC.lua`,
  `CoreMods/aircraft/FA-18C/DTC`) et sur des cartouches réelles : fichier JSON
  `DTC/<nom>.dtc` dans l'archive, référence dans la table `DTC` de chaque unité.
- Une cartouche déjà présente sert de base : radios, contre-mesures, TACAN et réglages
  de navigation gardés, seuls les waypoints remplacés.
- Le repère d'une mission importée sans carte est gardé avec la planche, ses phases et
  le fichier de briefing.

### Vérifié en exécutant
`node tools/test_miz.js` 83/83, rouge avant le code · banc 51/51, les 4 nouveaux
scénarios rouges avant le code, et deux fois mis en échec par des mutations (repère
perdu en « + phase », x et y inversés) · mission réelle de l'escadron (Sandbox
Colchide, 9,7 Mo) : archive intègre (`unzip -t`), mission relue par l'interpréteur Lua de
DCS, **11 différences, toutes dans la table DTC des 4 Hornet du vol** ; cartouche
d'origine reprise à l'identique hors waypoints, points aux champs exacts de l'éditeur.
**Pas encore chargée dans un cockpit.**

## v1.9.2 — 2026-10-01

### Corrigé — trouvé en vérifiant la DT2 sur la démo publiée
- **La DT2 posée sur la piste L&S effaçait la L&S**, sans message. L&S et DT2 vont
  désormais sur deux pistes, comme dans l'avion (F/A-18C p. 173) : l'une posée sur la
  piste de l'autre les échange ; la DT2 est refusée sur la seule L&S ; la L&S posée sur
  la DT2 seule en fait la L&S.

### Vérifié en exécutant
Banc 47/47, le nouveau scénario rouge avant le code · Brave, vrais événements : la DT2
posée sur la piste L&S les échange.

## v1.9.1 — 2026-09-30

### Corrigé — signalé par Vince
- **L&S, DT2 et la cible désignée se posent sur l'écran** : près d'une piste, le bout
  de sa tige suffit ; sur une brique, elle devient la piste HAFU qui porte la marque ;
  sur le fond de l'écran, une piste inconnue marquée s'y pose, comme quand on désigne un
  écho au cockpit (F/A-18C p. 176). Côté F-16C, la cible désignée fait d'une cible de
  recherche une piste système (p. 416). Refus clair sur l'écran ou la piste de l'autre
  appareil.
- **Les marques se voient** : l'étoile L&S et le losange DT2 étaient couverts par les
  traits du HAFU, surtout le chevron hostile. Ils se dessinent par-dessus la tige de
  cap, avec un liseré sombre.

### Vérifié en exécutant
Banc 46/46, les 2 nouveaux scénarios rouges avant le code · Brave, vrais événements :
écrans RWS et TWS garnis, marques posées à la souris, relues grossies et à taille réelle.

## v1.9 — 2026-09-30

Lot 8 du [plan d'action](docs/PLAN.md), engagé par Vince : le cadrage du kneeboard.

### Ajouté
- **⬚ Cadre** pose sur le plan un cadre aux proportions de la page du kneeboard. On le
  déplace par son bord, on l'agrandit par sa poignée, et l'export ne prend que ce qu'il
  contient, sur toute la page. Un cadre par planche, recopié par « + phase », jamais
  dans le PNG ni en présentation.
- Banc de saisie : 4 scénarios de plus, 44 en tout.

### Corrigé — trouvé en lisant les fichiers du jeu
- La page du kneeboard sortait en 768 × 1024 (3:4). DCS étire toute image du dossier
  sur sa planchette, de proportions 0,142 × 0,214 : la page y était comprimée d'environ
  11 % en largeur. Elle sort désormais en **768 × 1157**.

### Vérifié en exécutant
Banc 44/44, les nouveaux scénarios rouges avant le code · démo dans Brave, vrais
événements : cadre posé, déplacé, réduit, la page montre exactement son contenu. Aucune
page n'a encore été vue dans le cockpit.

## v1.8 — 2026-09-30

Lot 7 du [plan d'action](docs/PLAN.md), engagé par Vince : l'animation entre phases.

### Ajouté
- En présentation, **passer d'une phase à l'autre joue la manœuvre** : chaque objet
  présent des deux côtés glisse de sa place à la nouvelle — position, cap par le plus
  court chemin, couleur, points d'un tracé —, ce qui n'existe que d'un côté paraît ou
  disparaît en fondu ; la carte, la route liée et la vue radar suivent. 1,6 s, entre
  deux planches du même repère.
- Chaque objet porte un **identifiant stable**, gardé par « + phase », neuf pour une
  copie Ctrl+D : c'est par lui qu'un appareil se reconnaît d'une planche à l'autre.
- La démo le joue : Ingress → Attaque.
- Banc de saisie : 3 scénarios de plus, 40 en tout.

### Corrigé — trouvé en regardant
- Un appareil recoloré entre deux phases changeait de couleur d'un coup : sa couleur
  glisse désormais aussi.

### Vérifié en exécutant
Banc 40/40, les 3 nouveaux rouges avant le code · démo dans Brave, vrais événements,
trois captures pendant la transition · vue radar liée : un contact passe de 40,x NM à
11° puis 0° pendant la transition.

## v1.7 — 2026-09-30

Lot 6 du [plan d'action](docs/PLAN.md), engagé par Vince : importer une mission DCS.

### Ajouté
- **⇧ Mission**, ou glisser un `.miz` : la mission devient une nouvelle planche — route
  du vol choisi (waypoints numérotés, noms, altitudes, route liée ouverte), bullseye de
  sa coalition, défenses aériennes et navires des deux camps.
- **Projection des théâtres mesurée** (`projections.js`, `tools/build_projections.py`) :
  une Mercator transverse WGS84 ajustée sur les balises de l'installation du jeu, qui
  portent leur position DCS et leur latitude/longitude. Écart de 4 cm sur 7 théâtres.
- Théâtre sans projection mesurée : planche sans carte à l'échelle exacte, nord de la
  grille en haut, caps « G ».
- `miz.js`, sans dépendance : archive zip, table Lua, contenu de la mission ;
  **`node tools/test_miz.js`**, 46 vérifications.
- Banc de saisie : 3 scénarios de plus, 37 en tout.

### Inconnue levée
Le plan voulait des paramètres de projection publiables. Le fichier du jeu qui les
déclare est chiffré : il n'est pas lu. Ils sont mesurés, sur les paires de coordonnées
des balises ; seules quatre valeurs par théâtre sont publiées, et elles tombent sur les
réglages de l'UTM (méridiens entiers, échelle 0,9996).

### Vérifié en exécutant
Projection et inverse contre pyproj à 1 mm · test en échec sur six calculs faussés ·
missions réelles de l'escadron : départ piste de Goudaouta à 0,00 km du point de
référence du terrain, sept départs parking à 0,3 – 1,1 km · deux missions réelles
importées dans Brave en `file://`, capture relue · banc 37/37.

### Constaté
- Une route plus longue que 160 NM dépasse la largeur maximale de la coupe.
- Beaucoup de groupes sur un même terrain serrent leurs étiquettes.

## v1.6 — 2026-09-30

Lot 5 du [plan d'action](docs/PLAN.md), engagé par Vince : le mode présentation.

### Ajouté
- **▶ Présenter** (`F5`) : plein écran, barres, palette, onglets et contrôles de carte
  masqués ; un repère discret dit la phase affichée.
- Phases au clavier : `→`, `Espace`, `PgSuiv` suivante ; `←`, `PgPréc` précédente ;
  `Début`, `Fin`.
- **Pointeur laser** : un point rouge suit la souris ; un glissé bouton gauche trace un
  trait qui s'éteint seul en une seconde et demie. Hors tableau, hors historique, hors
  export.
- La carte reste mobile en présentation ; rien ne s'édite. `Échap` sort, et sortir du
  plein écran par le navigateur sort aussi.
- Banc de saisie : 3 scénarios de plus, 34 en tout.

### Vérifié en exécutant
Banc 34/34, les 3 nouveaux rouges avant le code · Brave sans interface, vrais
événements d'entrée, en `file://` : plein écran accordé au clic, laser, phase suivante,
Échap qui rend les barres ; capture relue.

## v1.5 — 2026-09-30

Lot 4 du [plan d'action](docs/PLAN.md), engagé par Vince : le fichier de briefing.

### Ajouté
- **Enregistrer le briefing** (⇩ Briefing, `Ctrl+S`) : toutes les planches, leurs
  réglages et leurs images dans un fichier `.json` versionné.
- **Ouvrir un briefing** (⇧ Ouvrir, `Ctrl+O`, ou glisser le fichier sur la page) : il
  remplace le tableau affiché après confirmation. Un fichier qui n'est pas un briefing
  est refusé ; d'un fichier reçu, on ne garde que ce que le moteur sait dessiner.
- **Les images de fond sont gardées d'une ouverture à l'autre** : leurs octets vivent
  en IndexedDB. Une image introuvable au démarrage est retirée, et on le dit.
- Banc de saisie : 4 scénarios de plus, 31 en tout.

### Vérifié en exécutant
Banc 31/31, les 4 nouveaux rouges avant le code · Brave sans interface en `file://`,
comme le raccourci bureau : image relue après rechargement ; briefing enregistré dans un
profil, ouvert dans un second profil vierge : identique, image comprise · un nom de
planche piégé en HTML reste du texte · la barre garde sa hauteur.

### Constaté
- La persistance en `file://`, notée non vérifiée depuis la v0.9, l'est désormais, dans
  Brave.

## v1.4 — 2026-09-30

Lot 3 du [plan d'action](docs/PLAN.md) : la vue radar liée.

### Ajouté
- **Vue radar liée** : le panneau du bas montre, au choix, la coupe ou l'écran radar
  TWS d'un **porteur** (F/A-18C ou F-16C), calculé depuis la vue de dessus. Chaque
  aéronef y devient un contact, à son gisement et à sa distance ; sa tige ou son trait
  de nez montre son cap rapporté au porteur. Déplacer une cible ou tourner le porteur
  met l'écran à jour.
- La lecture de chaque contact : distance, gisement, **aspect** au format du F-16C
  (« 9D », « 14G », « 18 »), **chaude**, **froide** ou **au travers**, et **radiale**, la
  part de sa vitesse le long de la ligne de visée. Contacts hors balayage ou au-delà
  de l'échelle comptés.
- Le **cône balayé** du porteur se dessine sur la vue de dessus.
- Planche **« Interception »** dans la démo ; le kneeboard emporte la vue radar.
- `radar.js`, fonctions pures, et **`node tools/test_radar.js`** : 26 vérifications.
- Banc de saisie : 4 scénarios de plus, 27 en tout.

### Écart au plan
- Le plan annonçait les catégories HOT, FLANK, BEAM, COLD. Aucun manuel lu ne donne
  leurs bornes : la vue donne l'aspect chiffré (F-16C, p. 405), l'hémisphère (p. 404)
  et la part radiale, grandeur que juge le filtre Doppler (p. 391), sans trancher.

### Corrigé — trouvés en regardant
- L'écran et la première piste du panneau radar sortaient presque noirs : la couleur
  du trait est posée par `drawObj`, pas par `paintSym`.
- Une cible exactement au travers se lisait « froide » : à 0 % affiché, elle se lit
  désormais « au travers ».

### Vérifié en exécutant
`node tools/test_radar.js` 26/26, et en échec sur quatre calculs volontairement faussés
— dont un que la première version du test laissait passer · banc 27/27 · interception
relue en image, tiges comprises · kneeboard · démo sans erreur console.

## v1.3 — 2026-09-30

Lot 2 du [plan d'action](docs/PLAN.md) : le kit radar, F/A-18C puis F-16C comme décidé
par Vince.

### Ajouté
- **Kit radar F/A-18C**, un groupe de la palette : écrans RDR ATTK en **RWS, TWS et STT**
  (20 boutons et leurs libellés, B-scope, échelle des distances, B-sweep, chevron
  d'élévation, horizon et vecteur vitesse), **briques**, **HAFU** ami, inconnu et
  hostile avec leur **tige de cap**, marques **L&S** et **DT2**, **curseur TDC**.
- Chaque élément cite sa page du manuel ED dans [docs/RADAR.md](docs/RADAR.md) ; ce que
  le manuel ne donne pas n'est pas dessiné, et la liste en est tenue.
- Un écran se pose **sous** les pistes et reste traversable ; `↑` `↓` règlent son
  échelle, `←` `→` son azimut balayé.
- **L&S et DT2 sont des états de piste** : posés sur un HAFU, uniques par planche, comme
  dans l'avion.
- **Kit radar F-16C**, lu dans son propre manuel : écrans FCR en **RWS et TWS**
  (libellés, échelle entre ses flèches, largeur de balayage A6, A3, A1 et ses limites,
  échelle d'élévation d'antenne, horizon, repères de distance), cibles de recherche
  **chaude** et **froide**, **pistes TWS** et **pistes système** qui tournent avec le cap
  sol, **cible désignée**, **curseur A-A**, **brouillage**, **bullseye**.
- Une marque ne se pose que sur une piste **du même appareil**.
- Deux planches dans la démo, **« Radar F/A-18C »** et **« Radar F-16C »** : un écran TWS
  ancré, ses pistes et sa légende.
- Banc de saisie : 8 scénarios de plus, 23 en tout.

### Modifié
- Une forme peut être **droite** (elle ne tourne pas, seule sa tige suit le cap),
  **à taille fixe au geste** (la poignée redimensionne encore), **carrée** à la
  désignation, **posée dessous**, **posée par-dessus** ou porter une **couleur
  d'identité** : champs `upright`, `stem`, `fixed`, `box`, `under`, `over`, `col`
  ([MODELE.md](docs/MODELE.md) §8).
- `draw(c, o)` reçoit l'objet ; une vignette peut être inclinée (`tileA`) : sans cela,
  une piste TWS du F-16C ressemblait à une cible froide.

### Constaté en construisant
- **Un HAFU se saisissait au lieu de recevoir sa L&S** : avec une forme choisie, toucher
  une piste la déplace. L&S et DT2 sont devenus des marques de la piste, ce que dit le
  manuel (p. 173, 176) ; le curseur TDC se pose par-dessus.
- Les premiers scénarios du lot échouaient faute de vignettes, puis parce que la palette
  plantait sur `draw(c)` sans objet : des échecs qui ne prouvaient rien. Le moteur a été
  modifié en deux temps pour qu'ils échouent sur le comportement.

- Le scénario clavier du FCR passait dès que les formes existaient : le moteur était
  déjà générique. Seules les marques par appareil ont demandé du code, et leur scénario
  échouait avant.

### Vérifié en exécutant
Banc 23/23 · rendu relu en image : pages RWS, TWS et STT du F/A-18C, FCR RWS et TWS du
F-16C, vignettes, planches de démo, kneeboard · démo publique v1.2 vérifiée après
fusion du lot 1, aucune erreur console.

## v1.2 — 2026-09-30

Lot 1 du [plan d'action](docs/PLAN.md), demandé par Vince : ancrer une forme, et
retrouver l'outil de sélection d'un clic droit.

### Ajouté
- **Ancrer** (📌 ou `K`) : un objet ancré ne se déplace plus, ne tourne plus et ne
  s'efface plus (gomme, `Suppr`) ; on pose et on saisit par-dessus sans le bousculer.
  Couleur, trait et étiquette restent libres ; une copie naît libre. Sur une carte,
  glisser sur un objet ancré déplace la carte. Annulable, conservé à la réouverture.
- **Retour à la sélection** : un clic droit sans bouger, ou `Échap`, abandonne le geste
  en cours (zone commencée, forme en cours de pose) et reprend l'outil Sélection.
  Glissé, le clic droit déplace toujours la carte.
- **Banc de saisie** (`tools/banc-saisie.html`) : premier filet automatique du moteur,
  15 scénarios pilotés par de vrais événements pointeur et clavier.
- Un refus n'est plus muet : message bref en haut du tableau.

### Modifié
- L'application **s'ouvre sur l'outil Sélection** : le premier clic dans le vide ne pose
  plus de chasseur.
- Le menu du navigateur n'apparaît plus sur le tableau.
- Le clic molette ne sert plus qu'à déplacer la carte.

### Corrigé — trouvé au banc
- **Sans carte, un clic droit posait une forme** et ouvrait le menu du navigateur
  par-dessus : le bouton de la souris n'était regardé qu'avec une carte. Le clic molette
  posait aussi.

### Vérifié en exécutant
Banc : les 13 scénarios nouveaux échouent sur la v1.1.1, les 15 passent en v1.2 · souris
réelle dans l'aperçu intégré : chasseur posé, clic droit, outil Sélection, rien de posé ·
épingle dessinée à la sélection, absente sans sélection ; PNG et kneeboard identiques
avec ou sans sélection · démo sans erreur console · WMM2025 100/100.

### Constaté
Le banc a d'abord jugé l'ancien code : les scripts sont chargés à une adresse versionnée
(`board.js?v=1.1.1`) que le cache du navigateur gardait. Le paramètre passe à `v=1.2`, et
le banc recharge désormais chaque script à l'adresse exacte que cite la page.

## v1.1.1 — 2026-09-23

### Ajouté
- Guide d'utilisation **EN-US** complet : [docs/GUIDE.en-US.md](docs/GUIDE.en-US.md).
- Page **Soutenir / Ko-Fi** : invitations Discord, contreparties recommandées,
  politique de crédits et texte prêt à publier.
- Lien Discord permanent vérifié : `https://discord.gg/cTepFwBPUy`.

### Modifié
- README : liens visibles vers les guides FR/EN-US, la page Ko-Fi et l'invitation
  Discord cliquable.
- Crédits : règle de mention des soutiens communautaires, sans données personnelles
  ni montant publié sans accord explicite.

## v1.1 — 2026-09-18

Publication : dépôt public [LUDENS-KITH/fl-briefing-board](https://github.com/LUDENS-KITH/fl-briefing-board)
et démo en ligne [ludens-kith.github.io/fl-briefing-board](https://ludens-kith.github.io/fl-briefing-board/?demo),
le 2026-09-18 — vitrine de LK Studio. Vérifié depuis l'adresse publique : deux planches,
carte du Caucase et ses tuiles chargées en HTTPS, route liée, aucune erreur.

### Ajouté
- **Signature LK Studio** dans chaque export : « FL Briefing Board · LK Studio ·
  l-k-studio.com », sur le PNG et en pied de kneeboard.
- Fenêtre **À propos** (ⓘ) : écusson, logo LK Studio, lien vers l-k-studio.com, passerelle
  vers **FlightLedger**, licence et mentions.
- **Mode démo** (`?demo`) : une frappe préparée au Caucase, deux phases, carte, route liée
  et coupe — **sans jamais toucher au tableau du visiteur**. Badge DÉMO dans la barre.
- **README vitrine**, capture de la démo, **image d'aperçu** du dépôt (1280 × 640),
  **licence MIT**, **MARQUES-ET-CREDITS.md** (noms et logos réservés, non-affiliation,
  sources des cartes et des données).
- Guide d'utilisation (`docs/GUIDE.md`) et guide de développement (`docs/DEVELOPPER.md`),
  extraits de l'ancien README.

### Modifié — décidé par Vince
- **La couche d'aérodromes est retirée de la version publique** : sa source ne publie
  aucune licence. `theatres.js` ne garde que l'emprise de chaque théâtre ; la case
  « Aérodromes » disparaît quand la couche est absente. `--aerodromes` la reproduit en
  local, à ne pas publier.

### Vérifié en exécutant
Démo : deux planches, carte du Caucase, route 0 / 47,9 / 69,8 NM · un objet posé dans la
démo laisse le stockage du visiteur identique à l'octet (284 octets) — une première sonde
qui concluait l'inverse comparait à une valeur perdue au rechargement · signature
présente dans le PNG · fenêtre À propos à l'écran · capture de démo et aperçu relus.

## v1.0 — 2026-09-18

### Ajouté
- **Caps magnétiques** : bouton **Cap vrai / Cap mag.** Les caps portent désormais leur
  référence : `049°V` (vrai, sur une carte), `042°M` (magnétique), sans suffixe sur une
  planche sans carte (haut de l'écran).
- **Déclinaison** : bouton **Décl.** Sur une carte, elle est **calculée au point de
  chaque mesure** par le modèle magnétique mondial **WMM2025** du NOAA (valable jusqu'en
  2030). Une **valeur saisie pour la planche l'emporte** — celle de la mission DCS, pour
  des caps identiques au cockpit (« 6 », « 6,5 », « 6E », « 2W », « -2 »). Annulable.
- Le **kneeboard** indique en pied de page la référence des caps et la déclinaison
  utilisée, saisie ou calculée.
- `tools/build_magnetic.py` génère `magnetic.js` depuis les coefficients officiels
  (`tools/data/WMM2025.COF`, domaine public) ; **`node tools/test_magnetic.js`** le
  vérifie contre les 100 valeurs de test du NOAA. **Premier test automatique du projet.**

### Vérifié en exécutant
100 points de référence NOAA : écart maximal 0,005° (arrondi des valeurs publiées) ·
le test échoue bien sur trois calculs volontairement faussés, dont l'oubli de la
correction d'ellipsoïde (1,2° d'écart) · Batumi → Kutaïssi : 049°V, 042°M avec la
déclinaison calculée (7,0° E au milieu du trajet), 044°M avec 5° saisis · sans carte ni
saisie : cap écran inchangé, bouton « Décl. ? » en orange · sans carte, 6E saisis :
084°M pour un cap écran de 090° · annulation de la saisie · lectures « 6 », « 6,5 »,
« 6E », « 2W », « 2 O », « -2 », vide, refus de « abc » et « 45 » · mode et valeur relus
après rechargement · pied de page du kneeboard · ouverture en `file://`.

### Constaté
Le modèle donne **7,4° E** au centre du Caucase aujourd'hui ; le manuel du Ka-50 écrit
« environ 5° ». DCS n'utilise donc pas forcément la déclinaison réelle du jour : d'où
la saisie par planche, prioritaire.

## v0.9 — 2026-09-18

Décidé par Vince : carte vivante, trois fonds (topographique, satellite, plan routier).

### Ajouté
- **Cartes des 14 théâtres DCS** en fond de la vue de dessus (Caucase, Syrie, Golfe
  Persique, Sinaï, Irak, Afghanistan, Mariannes, Mariannes 1944, Nevada, Normandie,
  La Manche, Atlantique Sud, Kola, Allemagne Guerre froide), cadrées sur l'emprise
  réelle de leurs aérodromes. Ce sont les cartes réelles des régions que DCS
  reproduit : la carte F10 du jeu n'est ni extractable ni réutilisable.
- **Carte vivante** : molette ou pincement pour zoomer ; clic droit, clic molette,
  espace + glisser, outil main (`H`) ou glisser dans le vide à l'outil sélection pour
  se déplacer. **Tout ce qui est posé suit le terrain** ; symboles, textes et traits
  gardent leur taille à l'écran.
- **Échelle et caps automatiques** : distances calculées à la latitude du tracé, plus
  d'étalonnage. Règle, cotes et route liée en profitent.
- **Trois fonds** : topographique (OpenTopoMap, relief), satellite (Esri), plan routier
  (OpenStreetMap). Sources affichées sur la carte et dans les exports.
- **791 aérodromes DCS sous leur nom DCS**, par-dessus la carte (case Aérodromes),
  extraits des données de FlightLedger par `tools/build_theatres.py`.
- **Kneeboard avec la carte** : tuiles chargées avant de dessiner, même emprise qu'à
  l'écran.
- Une planche déjà dessinée qui reçoit une carte est **convertie sans que rien ne
  bouge à l'écran** ; revenir à « Sans carte » fait l'inverse. Annulable.

### Corrigé — trouvés en testant
- Un kneeboard dont la coupe ne contenait que la route liée n'exportait pas la
  coupe : l'export ne regardait que les objets dessinés à la main.
- Relâcher un glisser de carte aurait planté : la fin de geste lisait l'objet
  déplacé, et un glisser de carte n'en a pas. Trouvé en relisant avant d'exécuter.

### Vérifié en exécutant
Sonde des fournisseurs depuis `file://` : OpenStreetMap, OpenTopoMap et Esri
chargés et exportables ; **CARTO écarté**, il renvoie une image « API KEY REQUIRED »
que la sonde déclarait « chargée » — vu en regardant les tuiles · chasseur resté à
(400, 300) quand la carte arrive · zoom à la molette : le point sous le curseur ne
bouge pas · déplacements par sélection et par clic droit, objets inchangés sur le
terrain · saisie d'un symbole après zoom · règle Batumi → Kutaïssi : **52,2 NM · 049°**
contre 52,1 NM · 49° vrai par grand cercle · retour sans carte par annulation, chasseur
à (400, 300) · pincement : zoom +1,00 pour un écart doublé, geste du premier doigt
annulé · satellite · kneeboard avec carte, non contaminé, coupe et route comprises ·
carte, style, zoom et route relus après rechargement · non-régression complète sans
carte · ouverture en `file://` : 14 théâtres listés, aucune erreur.

## v0.8 — 2026-09-18

### Ajouté
- **Coupe liée à la route** : case **Route liée** dans le bandeau de la coupe. La
  route, ce sont les waypoints de la vue de dessus dans l'ordre de leurs numéros ;
  la coupe la trace seule, en **distance cumulée le long de la route**, avec la
  longueur de chaque branche et l'altitude de chaque waypoint.
- **Déplacer un waypoint en haut** recalcule la coupe en bas. **Tirer un waypoint en
  bas**, verticalement, règle son altitude (calée sur 500 ft) ; **double-clic** pour la
  taper (« FL250 », « 25 000 », « 8000 ft »). Un waypoint sans altitude reprend celle
  du précédent, le premier 10 000 ft.
- L'altitude s'affiche aussi **sous le waypoint en vue de dessus**, jointe à son
  étiquette (« IP NORD · 10 000 ft »).
- À l'activation, la **largeur de la coupe s'ouvre** assez pour montrer toute la
  route ; une seule annulation défait l'activation et l'élargissement ensemble.
- Sans deux waypoints, ou sans échelle en vue de dessus, la coupe **le dit** au lieu
  d'inventer une distance.
- La route liée part dans le **kneeboard**, avec la coupe.

### Vérifié en exécutant
Messages sans waypoint et sans échelle · route WP1 0,0 → WP2 30,0 → WP3 48,0 NM à
10 px/NM · largeur ouverte de 40 à 80 NM, défaite puis rétablie en une annulation ·
WP2 tiré à FL255, WP3 en hérite · FL180 tapé sur WP3 · WP2 déplacé en vue de dessus :
30,0 → 50,0 NM, WP3 recalculé · annulations du déplacement puis de l'altitude ·
lecture « FL250 », « 25 000 », « 8000 ft », « fl090 », refus de « abc » · altitude
affichée sous le waypoint du plan · case, largeur et altitudes relues après
rechargement · kneeboard : 1 210 pixels de route dans la bande de coupe, 0 route
déliée · non-régression plan et coupe libre, 40 annulations jusqu'au vide.

## v0.7 — 2026-09-18

Décidé par Vince : écran partagé, pieds et niveaux de vol.

### Ajouté
- **Coupe (vue de profil)** : bouton **⊟ Coupe**, qui partage l'écran — vue de dessus
  en haut, coupe en bas. Axe vertical en pieds, niveaux de vol au-dessus de 18 000 ft ;
  axe horizontal en distance au sol, en NM ou en km.
- **Silhouettes de profil** pour 14 formes : chasseur, bombardier, ravitailleur,
  civil, AWACS, drone, hélicoptère, missile, bombe, char, radar, lanceur sol-air,
  navire, porte-avions. Un appareil orienté vers la gauche est **retourné**, pas mis
  sur le dos. Les marqueurs tactiques gardent leur vue de dessus.
- **Altitude affichée** au-dessus de chaque aéronef ou munition de la coupe, avec son
  indicatif : « HAWG 1-1 · 1 000 ft ». Altitudes **calées sur 500 ft** au lâcher.
- Trois outils propres à la coupe, dans son bandeau : **relief** (crête tracée à main
  levée, remplie jusqu'au sol), **menace sol-air** (dôme posé au sol, rayon et plafond
  affichés), **bloc d'altitude** (tranche pleine largeur, « FL200 – FL250 »).
- **Plafond** (10 000 à 60 000 ft) et **largeur** (10 à 160 NM) réglables par planche.
  Les changer **recale** les objets : une altitude et une distance posées restent
  vraies. Annulable.
- La règle et les cotes, dans la coupe, donnent **distance au sol et écart
  d'altitude** (« 20.0 NM · +20 000 ft ») au lieu d'un cap.
- **Kneeboard** : quand la coupe est ouverte, elle est exportée en bas de page, sous
  le plan, avec des textes à taille lisible.

### Corrigé — trouvés en testant
- Près du sol, l'indicatif placé sous un appareil passait sous la ligne de sol et
  les graduations. Dans la coupe, tout s'écrit au-dessus du symbole.
- Dans le kneeboard, les textes de la coupe tombaient vers 7 px : la bande de coupe
  était réduite à 60 % et héritait du grossissement calculé pour le plan. Elle a
  désormais le sien, graduations comprises.

### Vérifié en exécutant
Chasseur lâché à 25 230 ft → FL250 · orienté à gauche : 180°, retourné · déplacé et
recalé à FL320 · dôme FL225, rayon 5,1 NM · bloc FL200 – FL250 · relief, dôme et bloc
posés sous les symboles · règle de coupe « 20.0 NM · +20 000 ft » · outil de coupe
sans effet dans le plan · plafond 40 000 → 60 000 ft et largeur 40 → 80 NM sans
altérer altitudes ni distances, puis annulés · kneeboard 768 × 1024 plan + coupe ·
écran partagé, plafond et scène relus après rechargement · non-régression du plan
écran partagé ouvert (pose, déplacement, étiquette, flèche, zone, règle étalonnée,
gomme, 30 annulations jusqu'au vide) · aucun mélange entre plan et coupe au clic.

## v0.6 — 2026-09-18

### Ajouté
- **Cotes sur les traits et les flèches** : bouton **📐 Cotes**. Allumé, il cote les
  prochains traits et flèches — distance et cap — et cote ou décote la sélection.
  Sur une flèche courbe, la distance est **celle du chemin tracé** (ce qu'on vole),
  le cap celui du départ vers l'arrivée. La cote se place au milieu du trait, décalée
  vers le haut pour ne pas le masquer.
- **Unité NM / km** : bouton qui bascule toutes les distances — cotes, règle — et la
  question d'étalonnage. 1 NM = 1,852 km. Préférence conservée d'une ouverture à
  l'autre.

### Corrigé — trouvé en relisant le code
- La regex qui retire les accents des noms de fichiers exportés contenait les
  caractères combinants eux-mêmes au lieu de `\u0300-\u036f` : invisibles, et
  réécrits par l'outil d'écriture. Échappement rétabli ; « Égress Öst — phase 2 »
  donne bien `egress-ost-phase-2`.

### Vérifié en exécutant
Trait de 300 px à 15 px/NM : « 20.0 NM · 090° », puis « 37.0 km · 090° » ·
caps 360° (nord) et 225° (sud-ouest) · flèche courbe : 22,0 NM le long du chemin
contre 20,0 NM de corde · cote retirée puis remise sur la sélection · trait tracé
cotes éteintes : non coté · étalonnage demandé en km, 55,56 km sur 300 px → 10 px/NM ·
unité km relue après rechargement · rendu à l'écran des cotes droites et courbes.

## v0.5.1 — 2026-09-18

### Ajouté
- **Raccourci bureau** « FL Briefing Board » : ouvre l'outil dans sa propre fenêtre
  (mode application de Brave, à défaut Chrome, à défaut Edge), avec l'icône de
  l'écusson. `tools/creer-raccourci.ps1` le recrée à la demande.
- `assets/fl-briefing-board.ico` (16 à 256 px), rastérisé depuis l'icône SVG.

### Vérifié en exécutant
Chargement en `file://` (Chrome sans interface) : 28 vignettes, onglets de planche,
aucun bandeau d'erreur — première vérification de l'ouverture locale. Raccourci
relu : cible, arguments et icône existent. Script lisible par Windows PowerShell 5.1
(BOM UTF-8 ajouté, accents corrects à l'exécution).

## v0.5 — 2026-09-18

Les sept suggestions retenues par Vince (« tout »).

### Ajouté
- **Étiquettes attachées** : double-clic sur une forme (ou outil texte sur une forme)
  pour y attacher indicatif, altitude, vitesse. L'étiquette suit la forme quand on la
  déplace ; la vider la supprime. Même geste sur un texte pour le corriger.
- **Planches par phase** : onglets en bas du tableau. « + phase » crée une copie de la
  planche affichée, à faire évoluer ; double-clic pour renommer ; `PgPréc` / `PgSuiv`.
  Chaque planche a sa scène, son historique d'annulation et son échelle.
- **Styles de trait** : plein (réel), tirets (prévu), pointillés (menace, incertain),
  pour flèches, traits, cercles, rectangles, crayon et zones ; applicables à la sélection.
- **Six symboles** : AWACS, drone, éjection (CSAR), leurres, FARP, bullseye. **28 formes.**
- **Zones hachurées** (`Z`) : cliquer les sommets, refermer sur le premier ou
  double-cliquer ; sommets déplaçables ; étiquette en haut de la zone ; placées sous
  les symboles.
- **Règle** (`M`) : distance et cap. En pixels tant que la planche n'est pas étalonnée ;
  bouton **Échelle** pour déclarer la distance réelle d'une mesure en NM. Agrandir la
  carte de fond met l'échelle à jour.
- **Export kneeboard DCS** : PNG portrait 768 × 1024, en-tête avec le nom de la
  planche, cadrage sur le contenu.

### Modifié
- Stockage local `v2` → `v3` (planches). Un tableau `v2` est relu une fois comme
  « Phase 1 ».
- « Effacer » n'efface que la planche affichée.

### Corrigé — trouvés en testant
- L'étiquette d'une zone, placée au centre, disparaissait sous le symbole qu'on y
  pose (« CAP NORD » sous l'AWACS). Elle est placée en haut de la zone.
- Le kneeboard réduisait une planche paysage à ~70 % : étiquettes à ~8 px, illisibles.
  À l'export, les textes gardent au moins leur taille écran.

### Vérifié en exécutant
Non-régression v0.4 (4 contrôles) · étiquette posée, suivie au déplacement, éditée à
l'outil texte, supprimée, annulée · style appliqué à la sélection · zone refermée sur
son premier point, placée sous les symboles, étiquetée, sommet déplacé, tracé annulé
par `Échap` · règle 300 px → 20,0 NM après étalonnage, caps 360° et 090° · étalonnage
annulable · planche ajoutée par copie, déplacement sans effet sur la précédente,
historique propre, renommage, `PgPréc`/`PgSuiv`, suppression · carte agrandie ×1,25 →
échelle ×1,25 · kneeboard 768 × 1024 non contaminé · scène de 21 objets relue après
rechargement de la page.

## v0.4 — 2026-09-18

### Corrigé — signalés par Vince
- **Une forme posée ne se déplaçait pas** sans passer par l'outil sélection (`V`),
  que rien ne signalait : chaque clic posait une nouvelle forme, même sur une forme
  existante. Désormais, avec une forme choisie dans la palette, **toucher une forme
  ou un texte existant le saisit** ; toucher le vide en pose une nouvelle. Le
  curseur passe en « déplacer » au survol. Flèches et carte de fond restent hors de
  cette saisie, pour pouvoir poser un symbole dessus.
- **Choisir une couleur repeignait la forme qu'on venait de poser** au lieu de
  préparer la suivante : elle restait sélectionnée. Une forme posée est maintenant
  lâchée ; on la reprend en la touchant.

### Corrigé — trouvés en testant
- Un simple toucher pour sélectionner laissait une entrée vide dans l'historique :
  l'instantané n'est plus pris qu'au premier mouvement.
- Les scripts portent un numéro de version (`?v=`) : le navigateur servait une
  ancienne copie de `symbols.js` depuis son cache.

### Ajouté
- Groupe **Armement / Effets** : missile (avec traînée indiquant le sens de vol),
  bombe, explosion, abattu (appareil barré, marque « splash »). **22 formes.**

### Vérifié en exécutant
Forme posée puis déplacée sans changer d'outil · toucher le vide pose · toucher sans
bouger n'ajoute rien à l'historique · couleur choisie après une pose ne repeint pas
la forme posée · pose sur carte de fond sans la déplacer · annulation du déplacement ·
rendu des quatre nouveaux symboles.

## v0.3 — 2026-09-18

### Ajouté
- **Logo** : écusson de sous-produit FL, frère de FL Creator Missions — écusson
  hexagonal, nom réparti haut / bas, axe d'attaque courbe (ami → waypoint →
  hostile) sur grille radar. Palette officielle seulement, aucune balise `<text>`,
  conformément au manuel de marque.
- Icône d'onglet et icône dans l'en-tête de la barre d'outils.
- `tools/build_logo.py` régénère le logo : maîtres dans
  `FlightLedger_BRAND/logo/master-svg/`, exports dans `assets/`.
- `tools/logo-preview.html` : planche de contrôle (tailles, fonds clair et sombre,
  16 px rastérisés réellement, comparaison avec Creator).

### Vérifié en exécutant
Planche rendue à 300, 128, 64, 32 et 16 px · icône lisible à 16 px réels ·
favicon et en-tête chargés dans l'application, 18 formes toujours présentes.

## v0.2.1 — 2026-09-17

### Corrigé
- La gomme pouvait supprimer l'**image de fond** : un clic dans une zone vide faisait
  disparaître la carte. Rendre les images sélectionnables (v0.2) les avait rendues
  effaçables. La gomme les ignore désormais ; une image se retire par sélection
  puis `Suppr`.
- La gomme **ratait le milieu d'un trait tracé vite** : le test de contact ne
  regardait que les points enregistrés, et un geste rapide n'en produit que
  quelques-uns. Il mesure désormais la distance aux segments. Trouvé en vérifiant le
  correctif précédent.

### Vérifié en exécutant
Gomme au milieu d'un trait rapide (supprimé) · gomme dans une zone vide au-dessus
d'une carte (carte conservée) · carte retirée par sélection puis `Suppr`.

### Ajouté
- Documentation structurée : [docs/ETAT.md](docs/ETAT.md) (où en est le projet, ce
  qui est vérifié et ce qui ne l'est pas) et [docs/MODELE.md](docs/MODELE.md)
  (schéma des objets, machine d'interaction, persistance, ajout d'une forme).

## v0.2 — 2026-09-17

Bascule de fond : **on pose des formes, on ne les dessine plus**.

### Ajouté
- **Palette de 18 formes** paramétriques rangées en trois groupes — aéronefs
  (chasseur, bombardier, ravitailleur, civil, hélicoptère), sol et mer (char, radar,
  menace sol-air, aéroport, navire, porte-avions), tactique (ami, hostile, inconnu,
  waypoint numéroté, objectif, orbite, point IP).
- **Pose orientée en un seul geste** : appuyer, tirer dans la direction du cap, la
  distance donne la taille.
- **Reprise des objets** : sélection, déplacement, poignée de rotation et d'échelle,
  rotation fine au clavier, duplication, premier plan, suppression.
- **Flèches incurvables** : tracé droit puis courbure par la poignée centrale ; la
  pointe suit la tangente. Mode double sens.
- **Recoloration de la sélection** : une pastille repeint l'objet choisi au lieu
  d'attendre le prochain tracé. Idem pour l'épaisseur.
- Palette masquable ; garde-fou affiché si un fichier ne se charge pas.

### Modifié
- Découpage en trois fichiers : `index.html` (coquille), `symbols.js` (formes),
  `board.js` (moteur).
- Numéro de waypoint replacé **à l'intérieur** du losange.
- Format de stockage local `v1` → `v2` (ajout de l'angle, de l'échelle et du point de
  contrôle). Un tableau `v1` est oublié plutôt que rechargé de travers.

### Corrigé
- **Les quatre voilures fixes étaient indiscernables** à petite taille. Envergure,
  flèche, nombre de moteurs et taille par défaut les séparent désormais ; le
  ravitailleur porte sa perche, le civil son empennage en T, le bombardier ses
  quatre moteurs.
- **La zone de préhension était un cercle centré sur le fuselage** : impossible
  d'attraper un bombardier par son aile ou un cercle SAM par son anneau. Chaque forme
  déclare maintenant son rayon.

### Vérifié en exécutant
Chargement (18 formes, 0 erreur console) · pose orientée (cap 135°, échelle 1,72) ·
courbure de flèche · recoloration · saisie par le bout d'aile · duplication et
suppression · quatre annulations en chaîne · export PNG · scène de 26 objets.

## v0.1 — 2026-09-17

Première version utilisable : fichier unique, zéro dépendance, zéro build.

### Ajouté
- Crayon, flèche, trait, cercle, rectangle, texte, gomme par objet.
- 10 symboles dessinés en code, 6 couleurs de la palette FlightLedger, 3 épaisseurs.
- Image de fond par glisser-déposer ou collage, fond sombre ou clair.
- Annuler / rétablir, export PNG horodaté, reprise locale hors images.

### Corrigé
- **Annuler après un effacement supprimait l'objet précédent** au lieu de restituer
  ce qui venait d'être effacé : l'historique empilait les objets retirés et non les
  états. Remplacé par des instantanés.

### Cadrage retenu le 2026-09-17
Projet autonome hors `FlightLedger_V2` (en production) · tableau libre, sans
dépendance aux données FL · un meneur dessine, les autres regardent.
