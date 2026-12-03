# Radar ATC

Un jeu de contrôle aérien en 2D dans l'esprit d'IVAO : un scope radar à phosphore vert, une piste, quatre vrais points de sortie, et un ciel qui se remplit peu à peu. Il tient dans un seul fichier HTML, sans installation, et se joue sur ordinateur comme sur mobile.

**▶ Jouer en ligne : https://atolane.github.io/radar-atc/**

## Installer l'application

Radar ATC s'installe comme une vraie application depuis le lien ci-dessus (PWA) : icône sur l'écran d'accueil, ouverture en plein écran sans barre de navigateur, et jeu **hors ligne** après la première ouverture.

| Appareil | Comment faire |
| --- | --- |
| Android (Chrome) | Bouton **Installer l'application** sur l'écran d'accueil du jeu, ou menu ⋮ ▸ *Installer l'application* |
| iPhone / iPad (Safari) | Bouton **Partager** ▸ *Sur l'écran d'accueil* |
| Ordinateur (Chrome, Edge) | Icône d'installation à droite de la barre d'adresse |

L'application se met à jour toute seule : à la prochaine ouverture avec du réseau, elle récupère la dernière version.

## Le principe

Vous êtes le contrôleur d'approche d'un vrai aérodrome du Grand Est, à choisir au début :

| Aérodrome | Piste en service | Approche | Points de report | Entrées / sorties |
| --- | --- | --- | --- | --- |
| **Chambley** (LFJY) | 23 (2100 m) | RNP 23 (IF IJY23, FAF FJY23) | MTZ, JY400, LFJL | DIK, PHALO, EPL, MMD |
| **Metz-Nancy-Lorraine** (LFJL) | 22 (3050 m) | ILS 22 (FAP 22) | MTZ, LFJY, NANCY | DIK, PHALO, EPL, MMD |
| **Strasbourg-Entzheim** (LFST) | 23 (2400 m) | ILS 23 (IF 23, FAP) | STB28, STS40, TL054 | STG48, SB052, TL053, ST820 |

Orientation des pistes, longueurs, points d'approche, points de report et fréquences viennent de l'AIP France (SIA). Les distances des points de report sont raccourcies pour tenir à l'écran, mais leur direction est respectée. Les points d'entrée et de sortie sont placés sur le bord de l'écran dans leur vraie direction : exacte pour Strasbourg (coordonnées de l'AIP), approchée pour Chambley et Metz-Nancy (DIK au nord vers Diekirch, MMD à l'ouest, PHALO à l'est, EPL au sud). Chambley n'a en réalité qu'une fréquence d'auto-information (A/A 120.405) : dans le jeu, on imagine un service d'approche. La météo affichée est fictive.

Trois sortes de vols arrivent sur votre fréquence :

| Vol | Symbole | Ce qu'il faut faire |
| --- | --- | --- |
| **ARR** (arrivée) | petit avion vert | L'amener sur l'axe d'approche et lui donner l'autorisation d'approche |
| **DEP** (départ) | petit avion blanc | L'autoriser à décoller quand la piste est libre ; il suit ensuite seul sa route vers son point de sortie |
| **OUT** (transit) | petit avion bleu clair | Le faire sortir par le point de sortie indiqué (par exemple MMD ou SB052) |

### Niveaux et tutoriel

- **Tutoriel guidé** : un premier atterrissage puis un décollage, pas à pas.
- **Découverte** : 3 à 5 avions, carburant large, pas d'orage, urgences rares.
- **Normal** : 4 à 7 avions, orages, urgences de temps en temps.
- **Expert** : 5 à 9 avions, carburant serré, orages fréquents, plus d'urgences.

Le meilleur score est gardé séparément pour chaque niveau.

### Décoller

Les départs attendent au point d'arrêt de la piste en service. Touchez-les (sur le radar ou dans la liste de trafic) puis **Autorisé décollage** (touche `T`).
Attendez qu'aucune arrivée ne soit à moins de 3 NM du seuil et que le départ précédent soit parti depuis 20 s : sinon l'arrivée doit remettre les gaz (−50) ou les départs sont trop rapprochés (−20). Un départ qui attend plus de 1 min 30 coûte des points.

### Urgences

| Urgence | Effet |
| --- | --- |
| MAYDAY carburant | Carburant à 35 %, transpondeur 7700 |
| PANNE moteur | 180 kt maximum, montée lente, 7700 |
| MÉDICAL (PAN PAN) | Délai plus court pour le bonus |
| VIP | Priorité à l'atterrissage |
| NORDO | Transpondeur 7600 : sans radio un moment, il n'obéit à aucun ordre ; faites passer les autres autour |

Posé avant la fin de son compte à rebours, un vol prioritaire rapporte +200 au lieu de +100.

### Atterrir

1. Appuyez sur **Autorisé ILS 22 / ILS 23 / RNP 23** selon l'aérodrome (ou la touche `C`).
2. Amenez l'avion vers l'axe d'approche (les pointillés cyan) à **2000 ou 3000 ft**, avec moins de **45°** d'écart avec le cap de la piste (230° à Chambley, 219° à Metz-Nancy, 229° à Strasbourg).
3. L'avion capte l'axe, s'aligne, ralentit et se pose tout seul.

Astuce : en glissant le vecteur de cap, un cap d'interception à 30° de l'axe s'aimante et passe au vert.

### Sécurité

- Gardez **3 NM ou 1000 ft** entre deux avions. En dessous, l'alerte **TCAS** rouge se déclenche et vous perdez des points.
- Une **collision** ou une **panne sèche** de carburant met fin à la partie.
- Les arrivées ne quittent pas l'espace aérien : au bord de l'écran, elles font demi-tour (−20 points).

## Commandes

| Action | Souris / tactile | Clavier |
| --- | --- | --- |
| Ouvrir le panneau d'un avion | Clic ou appui simple sur l'avion, ou sur sa ligne dans la liste de trafic | `Tab` (avion suivant) |
| Donner un cap | Glisser depuis l'avion (vecteur façon Aurora) | `←` `→` (±5°, `Maj` pour ±15°) |
| Direct sur une balise | Relâcher le glissement sur un point de report (MTZ, STB28…) | — |
| Altitude (2000 à 10 000 ft) | Panneau | `↑` `↓` |
| Autoriser un décollage | Panneau d'un départ au sol | `T` |
| Zoomer / se déplacer | Pincer à deux doigts ou molette ; glisser le fond du radar ; bouton « Vue complète » | — |
| Vitesse en nœuds | Panneau : curseur de 130 à 320 kt, ±10 kt, ou Lente 130 / Normale 170 / Rapide 250 | `+` `−` (±10 kt), `1` `2` `3` |
| Autorisé approche (ILS / RNP) | Panneau | `C` |
| Attente (Hold) | Panneau | `H` |
| Journal de bord | Bouton « Journal » | `J` |
| Pause / accélérer le temps | Boutons du haut | `Espace` / `F` |
| Couper le son | Bouton haut-parleur | `M` |
| Mode jour / nuit | Bouton soleil / lune (ou dans la pause) | `N` |
| Fin de service | Bouton « Fin de service » (barre du haut, pause ou journal) | — |

Chaque ordre s'affiche en phraséologie dans le bandeau radio en bas de l'écran, par exemple : *« AFR123, tournez à gauche cap 199, descendez 3000 ft, autorisé ILS 23 »*. Une seconde plus tard, le pilote collationne avec son indicatif (*« Gauche cap 199, descend 3000 ft, autorisé ILS 23, AFR123 »*), avec un bruit de squelch radio.

## Événements et réalisme

Ces événements arrivent **au hasard** : certaines parties en ont, d'autres non (plus souvent en Expert, rarement en Découverte, jamais dans le tutoriel).

- **Changement de piste avec le vent** : le METAR annonce une bascule du vent et, une minute plus tard, la piste s'inverse (23 → 05, 22 → 04) avec une approche RNP. Les avions déjà établis en finale ont le temps de se poser, les autorisations d'approche sont annulées et les STAR recalculées : à vous de reséquencer.
- **Zone militaire (TSA)** : elle est annoncée 40 secondes avant son activation, puis reste active 2 à 3 minutes, du sol jusqu'à 5000, 6000 ou 7000 ft. Faites-la contourner ou survoler : chaque avion dedans coûte 3 points par seconde.
- **Turbulence de sillage** : derrière un gros porteur (B744, B748, B77L, MD11, A306, B763, marqués « H »), le suivant en finale doit rester à 5 NM (4 NM s'il est lui-même gros porteur), sinon 2 points par seconde. Au décollage, attendez 60 secondes derrière un gros porteur.
- **Arrivées par STAR** : environ 7 arrivées sur 10 entrent sur une route (par exemple DIK1A : DIK → MTZ → IF) et descendent seules vers 5000 ft. À vous de les espacer, de les faire descendre et d'autoriser l'approche. Un cap ou une attente leur fait quitter la STAR.
- **Remise de gaz** : bouton dans la fiche d'un avion établi en finale, ou appui long sur lui.

## Données réelles de Metz-Nancy (cartes SIA)

D'après les cartes SIA (SID RWY 22, STAR RWY ALL, RNP RWY 04) :
- **Points de sortie** : DIK (nord), PHALO (sud-est), EPL (sud), MMD (nord-ouest), dans leur vraie direction.
- **STAR** : DIK 3A, MMD 3J et EPL 3B vers MTZ, PHALO 3B vers GTQ, puis vers l'approche.
- **SID** : DIK 6S et MMD 6S via MTZ, PHALO 6S via GTQ (piste 22).
- **Piste 04** : approche RNP 04 avec IF IJL04 (14,7 NM) et FAF FJL04 (9,7 NM).
- **Zone réglementée R 97** (3800 ft – FL065) au sud-est, près de MONCE, qui peut s'activer en cours de partie.
- **Secteurs voisins** : TMA Luxembourg, Sarre, Strasbourg, Nancy et Étain.

## Données réelles de Chambley (cartes SIA)

D'après la carte RNP A RWY 23 et la VAC :
- **Piste 23L** (2095 m), approche **RNP A 23** : IF IJY23 (9,3 NM), FAF FJY23 (5,3 NM).
- **Transitions** vers l'approche : par l'IAF JY400 (JY400 → JY402 → JY404 → IJY23) pour les arrivées du nord et de l'ouest, par l'IAF MTZ (MTZ → JY404 → IJY23) pour celles de l'est.
- **Pas de changement de piste** à Chambley : il n'existe pas d'approche aux instruments en 05, le QFU 228° est préférentiel.
- **Zone R 45 N3** au nord (environ 1700 à 3600 ft, soit 800 à 2700 ft sol), qui peut s'activer.
- **Secteurs voisins** : TMA Lorraine, TMA Étain, CTR Ochey.

## Données réelles de Strasbourg (cartes SIA)

D'après la STAR RNAV RWY 23, la SID RNAV RWY 23, l'approche INA RNAV ILS 05 et la VAC :
- **Fréquence** : Strasbourg Approche 120.410.
- **Points de sortie** : STG48, SB052, TL053 (coordonnées AIP) et **POGOL** à l'ouest.
- **STAR EPL 1C** pour les arrivées de l'ouest, via l'IAF BERUG.
- **SID POGOL 8Z** via OBORN pour les départs vers l'ouest.
- **Piste 05** : ILS 05, avec IF LOPSU (ramené à 15,5 NM au lieu de 17,3 pour tenir à l'écran).
- **Secteurs voisins** : TMA Phalsbourg, Baden, Karlsruhe, SIV Bâle et TMA 2 Strasbourg.

Les autres arrivées et départs de Strasbourg sont guidés au radar, faute de carte RNAV publiée pour ces directions dans les documents fournis.

À Chambley, l'approche IFR est assurée par Lorraine Approche (119.125), comme sur la carte RNP A 23 ; 120.405 est la fréquence d'auto-information de l'aérodrome.

## Trafic des alentours (comme Aurora)

La zone de contrôle a une forme de secteur propre à chaque aérodrome (polygone au trait clair). Autour, une bande assombrie montre les secteurs voisins (limites en tirets et noms indicatifs : Reims ACC, Luxembourg, Langen…), les terrains des alentours (Nancy-Essey, Étain, Ochey, Haguenau, Colmar, Baden-Baden… positions approximatives) et le trafic voisin, en gris et non contrôlable.

- Les arrivées et transits apparaissent d'abord comme un **repère au bord de l'écran** (indicatif, niveau et temps avant l'entrée), puis en gris dans la bande, 35 à 50 secondes avant d'entrer.
- À l'entrée, le pilote se présente et l'avion devient le vôtre. **En Expert**, il faut toucher l'avion pour accepter le transfert dans les 25 secondes (sinon −30).
- Un départ ou un transit qui sort continue en gris dans la bande avant de disparaître.
- La liste de trafic indique le nombre d'avions entrants.
- **Vue large** : dézoomez (pincer, molette, ou double toucher sur le fond) jusqu'à ×0,5 pour voir le trafic voisin 35 à 50 secondes avant son entrée ; le bouton « Vue secteur » ou un nouveau double toucher revient à la vue normale.

## Scénarios

Quatre situations avec un objectif et un temps limité, sur l'aérodrome choisi : **Rush du matin** (10 posés en 10 min), **Brouillard** (approches seulement, 4 NM en finale, 8 posés en 8 min), **Panne radar partielle** (un quart de l'écran sans étiquettes, 8 min sans TCAS), **Journée agitée** (vent et zone militaire garantis, 800 points en 10 min). Les scénarios réussis sont cochés.

## Sur téléphone

Un affichage simplifié s'active tout seul sur téléphone (désactivable dans Réglages → « Affichage sur téléphone ») :
- **Toucher un avion ouvre le menu rapide** autour de lui (Autorisé, Direct, Attente, ±1000 ft, Remise de gaz, Autorisé décollage) ; la fiche complète est dans « Fiche ». Glisser depuis l'avion donne toujours un cap.
- **Étiquettes sur une ligne** (indicatif et niveau) ; l'étiquette complète s'affiche pour l'avion sélectionné.
- **Radar plus discret** : graduations, secteurs voisins et terrains restent affichés, en plus léger.
- **Messages sur une seule ligne en bas**, au-dessus de la radio, au lieu de cartes par-dessus le radar.
- **Zones de toucher plus grandes** et **un avion de moins** en même temps (sauf défi du jour, scénarios et tutoriel, pour que tout le monde joue la même chose).

## Confort et réglages

- **Appui long sur un avion** (ou clic droit) : menu rapide en cercle autour de l'avion (approche, direct, attente, ±1000 ft, fiche).
- **Annuler** : la dernière instruction peut être annulée pendant 20 secondes (bouton « Annuler », Ctrl+Z ou U). Le pilote reçoit la correction à la radio.
- **Étiquettes** : elles se placent automatiquement pour ne pas se chevaucher ; les avions au sol s'empilent proprement.
- **Messages** : un message répété s'affiche une seule fois avec « ×2 », « ×3 »…
- **Menu ⋯** : son, mode jour/nuit, journal et réglages (sur téléphone, la barre du haut garde seulement pause, vitesse, menu et fin de service).
- **Réglages** : taille du texte sur le radar, couleurs pour daltoniens, thème, vibrations, volume des bips et de la radio séparés, conseil de démarrage.
- **Règles du jeu** dans un écran à part, pour un accueil plus court.
- L'écran reste allumé pendant une partie, et le jeu se met en pause tout seul si vous quittez l'app.

## Score

| Événement | Points |
| --- | --- |
| Atterrissage | +100 (+ bonus selon le carburant restant) |
| Vol prioritaire (MAYDAY ou VIP) posé à temps | +200 (+ bonus carburant) |
| Départ ou transit sorti par le bon point de sortie | +80 |
| Secteur propre : 3 vols réussis d'affilée sans incident | ×1.5 sur tous les points suivants |
| Demi-tour d'une arrivée au bord de l'écran | −20 |
| Sortie ailleurs que par le point prévu | −60 |
| Décollage avec une arrivée à moins de 3 NM | −50 |
| Départs à moins de 20 s d'écart | −20 |
| Départ qui attend plus de 1 min 30 | −0,4 par seconde |
| Conflit TCAS | −5 par seconde |
| Avion dans une cellule orageuse (CB) | −2 par seconde |

Le **Journal de bord** liste en direct chaque vol traité : résultat, points, carburant restant et alertes TCAS. Le bouton **Fin de service** (barre du haut, pause ou journal) arrête la partie quand vous voulez et affiche le bilan complet avec le taux de réussite. Le meilleur score reste enregistré dans votre navigateur, par niveau. Le bouton **Revoir la partie** rejoue toute la partie en accéléré (×4, ×8, ×16), avec une frise des événements (atterrissages, alertes TCAS, erreurs) sur laquelle on peut se déplacer — idéal pour comprendre une collision. Le bouton **Partager le bilan** crée une image de votre partie (score, réussite, statistiques) à envoyer à vos amis. Sur Android, le téléphone vibre lors d'une alerte TCAS ou d'un accident.

## Carrière façon IVAO

Chaque partie rapporte de l'**XP** : votre score ×0,5 en Découverte, ×1 en Normal et au défi du jour, ×1,5 en Expert (le tutoriel ne compte pas). L'XP vous fait monter en grade, comme les qualifications de contrôleur IVAO :

| Grade | Titre | XP | Débloque |
| --- | --- | --- | --- |
| AS1 | ATC Applicant | 0 | Chambley, niveaux Découverte et Normal |
| AS2 | ATC Trainee | 800 | Metz-Nancy-Lorraine |
| AS3 | Advanced ATC Trainee | 2 500 | Strasbourg-Entzheim |
| ADC | Aerodrome Controller | 5 000 | Niveau Expert |
| APC | Approach Controller | 9 000 | — |
| ACC | Centre Controller | 15 000 | — |
| SEC | Senior Controller | 24 000 | — |
| SAI | Senior ATC Instructor | 36 000 | — |
| CAI | Chief ATC Instructor | 50 000 | — |

Le défi du jour reste ouvert à tous, même sur un aérodrome pas encore débloqué. Le bouton **Carrière** de l'écran d'accueil montre votre grade, vos statistiques cumulées et vos badges.

**Sauvegarde** : tout est enregistré automatiquement sur l'appareil (stockage du navigateur ou de l'application). Pour changer de téléphone ou se protéger d'un nettoyage des données, l'écran Carrière donne un **code de sauvegarde** à copier, puis à coller sur l'autre appareil avec « Restaurer ce code ».

## Défi du jour

Chaque jour, le bouton **Défi du jour** de l'écran d'accueil lance une partie identique pour tous les joueurs : même aérodrome (il change chaque jour), niveau Normal, même trafic (indicatifs, types, urgences), et **8 minutes** chrono. Le temps restant s'affiche en haut ; à zéro, le bilan tombe. Votre meilleur score du jour est gardé, et le partage indique qu'il s'agit du défi : idéal pour comparer avec vos amis.

## Badges

Dix badges à débloquer, visibles dans l'écran **Carrière**. Un message s'affiche quand vous en gagnez un, et le bilan liste ceux de la partie.

| Badge | Comment l'obtenir |
| --- | --- |
| Premier posé | Poser votre premier avion |
| Secteur propre | Activer le multiplicateur ×1.5 |
| Héros du MAYDAY | Poser un vol prioritaire avant la fin de son compte à rebours |
| Radio silence | Poser ou faire sortir un avion NORDO sans alerte TCAS |
| Ballet des départs | 5 décollages propres dans une même partie |
| Sans faute | Finir un service avec au moins 10 vols, aucun raté, aucune alerte TCAS |
| Tour du Grand Est | Poser un avion à Chambley, à Metz-Nancy et à Strasbourg |
| Expert confirmé | 1000 points en niveau Expert |
| Défi relevé | Terminer un défi du jour |
| Marathon | Tenir 15 minutes de service |

## Technique

- Un seul fichier `index.html` : HTML, CSS et JavaScript, dessin en Canvas 2D.
- Tous les sons (squelch radio, bip d'arrivée sur fréquence, alarme TCAS…) sont synthétisés avec la Web Audio API, sans aucun fichier audio.
- Mode nuit (par défaut) et mode jour clair, mémorisés.
- Interface moderne : liste de trafic triée par urgence (bandeau de puces sur mobile) avec l'état de la piste, barre d'indicateurs, fiche de vol avec boussole de cap.
- Radar inspiré du logiciel IVAO Aurora : fond ardoise, data blocks flottants (`EZY19B ARR` / `085↓080 248`), vecteur vitesse d'une minute, sélection en ambre, anneaux tous les 5 NM, axe d'approche gradué tous les 2 NM, historique de 4 positions, barre supérieure avec horloge UTC, fréquence et QNH, panneau de commande à voyants LED, type réel et code transpondeur.
- Aucune dépendance, à part deux polices Google Fonts (Inter et JetBrains Mono). Sans connexion, le jeu utilise les polices du système.

- Application installable : `manifest.webmanifest` (nom, icônes, plein écran) et `sw.js` (service worker : cache hors ligne, page du jeu rechargée depuis le réseau en priorité pour recevoir les mises à jour).

Sans installation, vous pouvez aussi télécharger `index.html` et l'ouvrir dans votre navigateur.
