# Radar ATC

Un jeu de contrôle aérien en 2D dans l'esprit d'IVAO : un scope radar à phosphore vert, une piste, quatre portes de sortie, et un ciel qui se remplit peu à peu. Il tient dans un seul fichier HTML, sans installation, et se joue sur ordinateur comme sur mobile.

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

Vous êtes le contrôleur d'approche de LFAT (piste 31). Trois sortes de vols arrivent sur votre fréquence :

| Vol | Symbole | Ce qu'il faut faire |
| --- | --- | --- |
| **ARR** (arrivée) | petit avion vert | L'amener sur l'axe ILS et lui donner l'autorisation d'atterrir |
| **DEP** (départ) | petit avion blanc | Rien, sauf en cas de conflit : il décolle et suit seul sa route vers sa porte |
| **OUT** (transit) | petit avion bleu clair | Le faire sortir par la porte indiquée (NORD, SUD, EST ou OUEST) |

### Atterrir

1. Appuyez sur **Autorisé ILS** (ou la touche `C`).
2. Amenez l'avion vers l'axe ILS (les pointillés cyan) à **2000 ou 3000 ft**, avec moins de **45°** d'écart avec le cap 310°.
3. L'avion capte l'axe, s'aligne, ralentit et se pose tout seul.

Astuce : en glissant le vecteur de cap, un cap d'interception à 30° de l'axe (280° ou 340°) s'aimante et passe au vert.

### Sécurité

- Gardez **3 NM ou 1000 ft** entre deux avions. En dessous, l'alerte **TCAS** rouge se déclenche et vous perdez des points.
- Une **collision** ou une **panne sèche** de carburant met fin à la partie.
- Les arrivées ne quittent pas l'espace aérien : au bord de l'écran, elles font demi-tour (−20 points).

## Commandes

| Action | Souris / tactile | Clavier |
| --- | --- | --- |
| Ouvrir le panneau d'un avion | Clic ou appui simple sur l'avion, ou sur sa ligne dans la liste de trafic | `Tab` (avion suivant) |
| Donner un cap | Glisser depuis l'avion (vecteur façon Aurora) | `←` `→` (±5°, `Maj` pour ±15°) |
| Direct sur une balise | Relâcher le glissement sur ALPHA, BRAVO ou CHARLIE | — |
| Altitude (2000 à 10 000 ft) | Panneau | `↑` `↓` |
| Vitesse en nœuds | Panneau : curseur de 130 à 320 kt, ±10 kt, ou Lente 130 / Normale 170 / Rapide 250 | `+` `−` (±10 kt), `1` `2` `3` |
| Autorisé ILS | Panneau | `C` |
| Attente (Hold) | Panneau | `H` |
| Journal de bord | Bouton « Journal » | `J` |
| Pause / accélérer le temps | Boutons du haut | `Espace` / `F` |
| Couper le son | Bouton « SON » | `M` |
| Fin de service | Bouton « Fin de service » (barre du haut, pause ou journal) | — |

Chaque ordre s'affiche en phraséologie dans le bandeau radio en bas de l'écran, par exemple : *« AFR123, tournez à gauche cap 280, descendez 3000 ft, autorisé ILS 31 »*. Une seconde plus tard, le pilote collationne avec son indicatif (*« Gauche cap 280, descend 3000 ft, autorisé ILS 31, AFR123 »*), avec un bruit de squelch radio.

## Score

| Événement | Points |
| --- | --- |
| Atterrissage | +100 (+ bonus selon le carburant restant) |
| Vol prioritaire (MAYDAY ou VIP) posé à temps | +200 (+ bonus carburant) |
| Départ ou transit sorti par la bonne porte | +80 |
| Secteur propre : 3 vols réussis d'affilée sans incident | ×1.5 sur tous les points suivants |
| Demi-tour d'une arrivée au bord de l'écran | −20 |
| Sortie par la mauvaise porte | −60 |
| Conflit TCAS | −5 par seconde |
| Avion dans une cellule orageuse (CB) | −2 par seconde |

Le **Journal de bord** liste en direct chaque vol traité : résultat, points, carburant restant et alertes TCAS. Le bouton **Fin de service** (barre du haut, pause ou journal) arrête la partie quand vous voulez et affiche le bilan complet avec le taux de réussite. Le meilleur score reste enregistré dans votre navigateur.

## Technique

- Un seul fichier `index.html` : HTML, CSS et JavaScript, dessin en Canvas 2D.
- Tous les sons (squelch radio, bip d'arrivée sur fréquence, alarme TCAS…) sont synthétisés avec la Web Audio API, sans aucun fichier audio.
- Interface moderne : liste de trafic triée par urgence (bandeau de puces sur mobile) avec l'état de la piste, barre d'indicateurs, fiche de vol avec boussole de cap.
- Radar inspiré du logiciel IVAO Aurora : fond ardoise, data blocks flottants (`EZY19B ARR` / `085↓080 248`), vecteur vitesse d'une minute, sélection en ambre, anneaux tous les 5 NM, axe ILS gradué tous les 2 NM, historique de 4 positions, barre supérieure avec horloge UTC, fréquence et QNH, panneau de commande à voyants LED, type réel et code transpondeur.
- Aucune dépendance, à part deux polices Google Fonts (Inter et JetBrains Mono). Sans connexion, le jeu utilise les polices du système.

- Application installable : `manifest.webmanifest` (nom, icônes, plein écran) et `sw.js` (service worker : cache hors ligne, page du jeu rechargée depuis le réseau en priorité pour recevoir les mises à jour).

Sans installation, vous pouvez aussi télécharger `index.html` et l'ouvrir dans votre navigateur.
