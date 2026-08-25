# Le logbook au quotidien — l'écran de saisie détaillé

C'est ici que vous passerez 95 % de votre temps : l'écran **📋 LOGBOOK** réunit la saisie des QSO, la table du log, le score en direct et tous les outils de concours. Ce chapitre décrit chaque champ, chaque bouton et chaque automatisme, dans l'ordre où vous les rencontrez à l'écran.

**Préalable** : cette page a besoin du serveur LogX AI démarré sur votre PC (un écran d'erreur dédié s'affiche si vous ouvrez le fichier directement sans serveur). Au tout premier lancement, un assistant **⚡ LOGBOOK MULTI-OP** vous demande votre indicatif, votre locator (bouton **📍 GPS** pour le calculer automatiquement), votre identifiant d'opérateur et le concours (sélecteur cherchable avec horaires 2026 en UTC et heure locale, et e-mail de soumission). Si votre configuration est déjà complète, le logbook démarre directement.

### 6.1 Le formulaire « ⌨ SAISIE QSO », champ par champ

Le panneau de gauche, titré **⌨ SAISIE QSO**, est conçu pour être piloté au clavier seul : chaque champ valide le QSO avec Entrée, et le focus revient toujours sur l'indicatif après enregistrement.

#### OPÉRATEUR et BANDE (même ligne)

Ces deux sélecteurs partagent le même principe : un bouton qui affiche la valeur courante (flèche ▼), et un clic ouvre une grille de choix. C'est volontaire : afficher en permanence jusqu'à 17 boutons de bande (de 1,8 MHz à 47 GHz) ou 40 boutons d'opérateur serait illisible. Les grilles se referment d'un clic en dehors.

- **OPÉRATEUR** (bouton orange, pour le distinguer des sélecteurs cyan) : la grille liste les indicatifs réellement déclarés dans votre configuration (jusqu'à 40 en mode radioclub) — la couleur d'étiquette propre à chaque opérateur apparaît dans la colonne OP de la table du log et dans le classement des opérateurs. Ce sélecteur est **masqué** si vous opérez seul : catégorie single-op, un seul opérateur configuré, ou mode LOGBOOK SIMPLE.
- **BANDE** : la grille ne propose que les bandes **autorisées par le concours choisi** (ex. IARU VHF = 144 MHz seulement) et cochées dans votre CONFIG. Les libellés sont en longueur d'onde (« 2m », « 70cm », « 23cm », et 160m→10m en HF). Changer de bande pré-remplit la fréquence (fréquence d'appel de la bande, ou fréquence réelle de la radio si le pilotage CAT est actif et déjà dans cette bande), met à jour le numéro envoyé (les séries sont comptées par bande), rafraîchit le **📻 BAND MAP** et remet le focus sur l'indicatif.

Le band map affiche **deux sources** : les spots du cluster DX, et **les stations que vous avez entendues vous-même** en balayant la bande — celles-ci portent l'icône 👂 et une couleur distincte, pour que vous sachiez toujours si vous regardez une information du réseau ou votre propre note. C'est la moitié « Search & Pounce » : en concours mono-opérateur, une station entendue mais que personne n'a spottée était jusqu'ici perdue.

Trois gestes, tous au clavier :

| | |
|---|---|
| **Ctrl+Entrée** | note la station : l'indicatif tapé, à la fréquence où la radio est posée (bouton 👂 aussi) |
| **Ctrl+↓** | saute au spot suivant vers le bas de la bande — QSY et indicatif pré-rempli |
| **Ctrl+↑** | saute au spot suivant vers le haut |

Les notes sont **enregistrées sur le serveur** : elles survivent à un rechargement de page, et en multi-opérateur la station entendue depuis un poste est visible des autres. Elles **s'effacent d'elles-mêmes au bout de 30 minutes** — en concours, une station entendue il y a une heure a presque sûrement changé de fréquence, et l'afficher encore vous enverrait sur une fréquence vide.

#### La barre de trafic portable (POTA, SOTA, IOTA, WWFF…)

Visible uniquement en mode portable, elle affiche le programme, votre référence, la progression vers le minimum de QSO exigé (POTA 10, SOTA 4, IOTA 1, WWFF 44, ARLHS 2, WCA 50), un badge **✅ VALIDÉE** (ou « encore N »), le compteur de contacts Park-to-Park et une barre de progression. Elle se met à jour toutes les 15 secondes.

#### FRÉQUENCE (MHz)

Champ texte libre (exemple affiché : 144.300). Deux intelligences :

- Taper une fréquence **sélectionne automatiquement la bonne bande** (parmi les bandes autorisées uniquement).
- Si le pilotage CAT est activé, la fréquence **suit la radio en direct** — sauf pendant que vous tapez dans le champ ou après une modification manuelle, pour ne pas écraser un split ou une fréquence annoncée. Un changement de bande réactive le suivi. Le bouton **📻 Radio** (visible seulement avec le CAT actif) force la relecture de la fréquence de la radio ; sans CAT, un message vous invite à saisir la fréquence à la main.

#### MODE

Même principe bouton + grille que la bande. Les modes proposés sont ceux du concours (ex. CQ WW SSB → SSB seul ; ARRL Field Day → SSB/CW/FT8/FT4/RTTY), filtrés par vos réglages de CONFIG. Passer en CW affiche le panneau des macros et le décodeur ; passer en phonie affiche le keyer vocal (voir §6.4). **Depuis le 11/08/2026, passer en FT8 ou en RTTY n'affiche plus aucun panneau ici** : le décodage/l'émission de ces deux modes ont été extraits dans leurs propres fenêtres détachables, ouvertes depuis le lien de nav **MODE NUMÉRIQUE** — voir [Modes-Numeriques](Modes-Numeriques) pour le détail. Le sélecteur MODE du logbook reste utile pour loguer un QSO FT8/RTTY passé ailleurs.

#### INDICATIF CORRESPONDANT

Le champ le plus assisté du logiciel. La saisie est forcée en majuscules, et dès 2 caractères plusieurs aides se déclenchent :

- **Autocomplétion** (façon « Super Check Partial » de N1MM) : d'abord les stations de votre log courant (tag « 📋 LOG »), puis la base fusionnée du serveur (base d'indicatifs, archives, anciens concours) — par préfixe, puis par fragment n'importe où dans l'indicatif dès 3 caractères. Les stations déjà travaillées lors d'un concours passé remontent en tête avec le tag « ✓ DÉJÀ VU ». Chaque ligne montre le drapeau, l'indicatif, le locator, le département, le pays, et un tag rouge « DUPE » si la station est déjà dans le log sur la bande courante. Navigation ↑/↓, Entrée pour choisir, Échap pour fermer. La sélection pré-remplit le locator et place le curseur directement sur le RST.
- **Alerte doublon** : bandeau rouge « ⚠️ DOUBLON — Ce correspondant est déjà dans le log ! » si l'indicatif est déjà loggé sur la même bande, avec bordure rouge du champ. Désactivée en mode LOGBOOK SIMPLE, où recontacter une station au fil des années est normal.
- **Badge de statut serveur** (calculé par le moteur de score sur le log partagé multi-op) : « ⚠️ DOUBLON sur cette bande » (rouge), « 📈 NOUVEAU MULTIPLICATEUR » (vert), ou « ✔ nouveau · N pts » (cyan).
- **Fiche du correspondant** : interrogation automatique des annuaires en cascade — QRZ.com (uniquement si vous avez configuré vos identifiants), puis HamQTH, puis HamDB. S'affichent le nom, le QTH et le grid (« 👤 · 📍 · 🗺 ») avec la source utilisée ; le locator est pré-rempli s'il était vide. Ces annuaires sont des services tiers, parfois bénévoles : une absence de réponse est possible et sans gravité. Le **prénom** du correspondant, son **drapeau** et son locator apparaissent automatiquement dès la saisie de l'indicatif — d'abord depuis la **base interne** du poste, puis depuis internet — dans un champ **éditable** : vous pouvez corriger le prénom, et la correction est mémorisée localement. Cette base interne des prénoms peut aussi être **amorcée en une fois depuis vos QSO déjà enregistrés**.
- **Badge pays DXCC** : drapeau, nom du pays en français, continent et zone CQ, reconnus par une table de préfixes embarquée (environ 160 préfixes — les entités les plus exotiques peuvent ne pas être reconnues).
- **Alerte double-bande** : « 📡 Double-bande possible — déjà loggé en 2m ! » quand la station a été faite sur une autre bande mais pas encore sur celle-ci : un contact facile à aller chercher.
- **« Déjà contacté »** : votre historique complet avec cette station, tous concours confondus — « 🌟 » si c'est un nouveau pays ou département à vie, nombre de QSO par bande, nombre de confirmés, date du dernier contact et les 3 QSO les plus récents. Ou « jamais contacté ».
- **Widget jour/nuit** : « ☀️/🌙 CHEZ TOI » et « ☀️/🌙 DX » avec l'heure solaire approximative de chaque côté, dès qu'un locator DX est connu — pratique pour juger une ouverture en bandes basses. C'est une heure solaire estimée, pas le fuseau horaire officiel du pays.

#### RÉF. CORRESPONDANT (P2P / S2S)

Visible uniquement en mode portable. Si votre correspondant active lui aussi un parc ou un sommet, saisissez sa référence (ex. DL-0042) : le QSO est enregistré comme Park-to-Park / Summit-to-Summit (champs SIG/MY_SIG) dans les fichiers ADIF générés par le serveur — notamment ceux de l'archivage 📦 ARCHIVER. Attention : l'export rapide 📥 ADIF de la barre d'outils n'inclut pas ces champs.

#### RST ENVOYÉ / RST REÇU

Deux champs côte à côte, pré-remplis à 59 (3 caractères maximum), remis à 59 après chaque QSO.

#### N° ENVOYÉ / N° REÇU — des libellés qui s'adaptent au concours

| Concours | Champ « envoyé » | Champ « reçu » |
|---|---|---|
| Concours VHF/UHF (défaut) | **N° ENVOYÉ** — auto-incrémenté **par bande**, en lecture seule (vous ne pouvez ni le modifier ni revenir en arrière ; après une suppression, la série repart du plus grand numéro déjà utilisé) | **N° REÇU** — saisi, formaté 001/002 à la sortie du champ |
| ARRL Field Day | **CLASSE ENV** (fixe, ex. « 1D DX ») | **CLASSE RCU** (ex. « 2A TN ») |
| CQ WW | **ZONE ENV** (14 par défaut) | **ZONE RCU** (1 à 40) |
| ARRL DX | **PUISS. (W)** | **ÉTAT/PROV** |
| REF CDF HF, REF 160m, F9NL, UFT | **DEPT ENV** | **DEPT RCU** — pré-rempli automatiquement depuis la base ou un QSO antérieur, seulement s'il est vide |
| CQ WPX | numéro de série standard automatique | numéro reçu |

Cette ligne est entièrement masquée en mode LOGBOOK SIMPLE et en mode expédition (hors concours).

**Concours à échange « département » (REF CDF HF, THF…)** : une **grille cliquable 00-99** s'affiche pour poser le département reçu d'un clic, sans le taper. Le département ainsi saisi **prime sur le locator** pour le calcul du score et des diplômes. Sur l'écran contest, un panneau **« départements à faire »** liste ceux qu'il vous reste à contacter, triés au choix par **proximité de fréquence** (pour minimiser le QSY) ou par **rareté** (bascule d'un bouton).

#### LOCATOR CORRESPONDANT

6 caractères, majuscules, au format AA00AA (ex. JN03QQ) — sinon « ⚠️ Format invalide » et bordure rouge. Trois intelligences :

- **Autocomplétion inversée** : dès 4 caractères, la liste propose les indicatifs connus dans ce carré locator. Sélectionner remplit l'indicatif (s'il est vide) et le locator exact.
- **Distance et points en direct** : dès que le locator est complet et valide, une ligne affiche « 📏 distance km, 🧭 cap et cardinal, → 🏆 points », calculés en temps réel selon le barème du concours actif (avec un calcul de secours si le serveur est injoignable). Un avertissement jaune « ⚠️ Locator déjà loggué » signale un carré déjà travaillé, et un tag indique d'où vient le pré-remplissage : « [📡 cluster] », « [📋 log] », « [🗂️ base] » ou « [🌐 HamQTH] ».
- **Compas** : une petite rose des caps avec aiguille orientée, le cap en degrés, le cardinal (en français, « O » pour Ouest), la distance et les points. Si un rotor est piloté, le bouton **🧭 POINTER** envoie directement l'azimut au rotor.

Ce champ est masqué en mode expédition.

#### ✅ ENREGISTRER LE QSO

Le gros bouton vert valide le contact (Entrée fait la même chose depuis n'importe quel champ). Ce qui se passe :

- Indicatif vide → refus (« Indicatif manquant ! »). Locator invalide → refus.
- Locator vide (hors expédition) → simple avertissement « le QSO va être enregistré sans locator (0 pt) » — le QSO **est** enregistré.
- Doublon → demande de confirmation ; si le serveur détecte de son côté un doublon saisi par un autre poste, une seconde confirmation affiche l'heure et l'opérateur du QSO existant.
- Succès → bip de confirmation (désactivable par le bouton 🔔 de l'en-tête), formulaire vidé, focus sur l'indicatif, table et statistiques mises à jour.
- **Serveur injoignable** → le QSO est stocké localement dans le navigateur (bip plus grave) et resynchronisé automatiquement dès le retour du serveur. Vous ne perdez rien.

#### Sous le formulaire

Une zone secondaire à défilement indépendant regroupe : **REMARQUES EDI (soapbox)** (une zone de texte par bande 144/432/1296, reprise dans l'export EDI), les panneaux RADIO et AMPLI si votre matériel est piloté (fréquence, mode, bouton **■ STOP CW** ; puissance, ROS, bascule STANDBY/OPERATE), les macros et le keyer vocal (§6.4), et « DERNIERS QSO SAISIS » (les 5 derniers).

#### Le panneau « 📻 BAND MAP »

Entre la saisie et la table (masqué sur les écrans étroits), le **📻 BAND MAP** affiche les spots du cluster DX pour la bande courante uniquement, triés par fréquence. Le filtrage se fait **par fréquence réelle** : un spot mal étiqueté ne peut pas apparaître sur la mauvaise bande. Une ★ verte signale un nouveau multiplicateur, les stations déjà faites sont barrées et estompées, et un marqueur « ▶ (radio) » suit la fréquence de votre radio. **Un clic sur un spot remplit l'indicatif et fait QSY la radio** si le CAT est actif. En concours à départements, les spots de stations situées dans un **département que vous n'avez pas encore fait** ressortent d'une couleur distincte (avec le numéro de département) : un clic dessus fait QSY **et** pré-remplit le QSO, prêt à logguer. Au-dessus, un « bandscope » sans SDR représente l'activité : une barre par spot, placée à sa fréquence, cliquable. Deux boutons permettent de détacher le Band Map (**⇱**) ou le bandscope (**📡**) dans une fenêtre séparée pour un second écran. Rafraîchissement toutes les 15 secondes.

### 6.2 Le mode ESM (Enter Sends Message), pas à pas

L'ESM transforme la touche Entrée en chef d'orchestre du pile-up, comme sur N1MM : vous ne touchez plus la souris entre deux QSO. Activez-le par le bouton **ESM ○** en haut du panneau de saisie (il devient **ESM ●**, vert).

Une fois actif, Entrée **dans le champ indicatif** enchaîne trois étapes :

1. **Champ vide** → envoi de votre appel CQ (macro CW F1 si la radio est en CW avec le CAT, sinon message vocal V1). Rien n'est loggé.
2. **Indicatif saisi** → envoi de votre échange (macro F2 ou message vocal V3), et le curseur saute dans le numéro reçu. Rien n'est loggé.
3. **Entrée suivante** → le QSO est enregistré pour de bon, et le « merci » (F3 ou V4) part automatiquement.

Le champ indicatif se vide alors, prêt pour l'appel suivant. ESM désactivé, Entrée valide simplement le QSO depuis n'importe quel champ. Convention à respecter dans vos macros : F1 = CQ, F2 = échange, F3 = merci (et côté vocal : V1 = CQ, V3 = REPORT, V4 = MERCI). Le détail est rappelé dans l'aide (bouton **?**), section « ⏎ ESM (Enter Sends Message) — comme sur N1MM ».

### 6.3 Les raccourcis clavier

Appuyez sur **?** (ou cliquez le bouton **?** de l'en-tête) pour afficher le modal **⌨️ RACCOURCIS CLAVIER** :

| Touche | Action |
|---|---|
| Entrée | Valider le QSO — depuis n'importe quel champ de saisie |
| F9 | Valider le QSO — depuis n'importe où sur la page |
| Échap | Fermer une fenêtre ou une liste de suggestions |
| ↑ / ↓ | Naviguer dans les suggestions d'indicatif ou de locator |
| Ctrl+Z | Annuler le dernier QSO enregistré |
| Ctrl+F | Focus sur le champ INDICATIF |
| F1 – F8 | Macros — clic pour copier, double-clic pour modifier |
| Ctrl+↑ / Ctrl+↓ | Search & Pounce : sauter au spot précédent/suivant du band map (QSY + indicatif pré-rempli, détaillé en §6.1) |
| Ctrl+Entrée | Noter la station entendue dans le band map, à la fréquence où la radio est posée |
| Ctrl+Espace | SO2R : basculer l'émission sur l'autre radio (QSY, macros et manipulateur suivent) |
| ? | Afficher/masquer cette aide |

Précisions utiles : Ctrl+Z demande toujours confirmation (avec l'indicatif, la bande et l'heure du QSO concerné) ; la touche ? est ignorée pendant une saisie dans un champ ; Échap ferme aussi l'édition de QSO, la vérification, les diplômes et l'aperçu d'import ; Ctrl+F (ou Cmd+F sur Mac) est détourné de la recherche du navigateur vers le champ indicatif. Ctrl+Espace est réservé à une configuration **SO2R** (deux radios pilotées en parallèle, réglage avancé de CONFIG) : sans deuxième radio configurée, il ne fait rien.

### 6.4 Macros CW, keyer vocal et CALLBOT

Ces trois outils automatisent vos messages répétitifs. Ils sont masqués si vous avez choisi le mode débutant dans la CONFIG.

#### Macros F1–F8 (mode CW)

Le panneau « MACROS — clic: copier · double-clic: modifier » apparaît quand le mode est CW. Huit macros par défaut :

| Touche | Label | Texte |
|---|---|---|
| F1 | CQ RPH | CQ RPH {CALL} {CALL} |
| F2 | ÉCHANGE | 59 {NR} {LOC} |
| F3 | TU | TU {CALL} TEST |
| F4 | QSY 432? | QSY 432.200? |
| F5 | LOCATOR | {LOC} {LOC} |
| F6 | ? | {CALL}? |
| F7 | AGN? | AGN? |
| F8 | 73 | 73 {CALL} |

Attention à la convention : dans les macros CW, `{CALL}` est **votre** indicatif (celui de votre station), `{LOC}` votre locator, `{NR}` le prochain numéro de série. Un clic envoie le texte **directement par le keyer de la radio** si elle est pilotée en CAT et en CW (toast « 📻 CW → … ») ; sinon, le texte est copié dans le presse-papier. Double-clic pour modifier le label puis le texte. Le bouton **■ STOP CW** (panneau RADIO) interrompt un envoi en cours.

#### 🎙 KEYER VOCAL (modes phonie)

**Le décodeur RTTY n'est plus un panneau de LOGBOOK.** Depuis le 11/08/2026, RTTY (comme FT8) a été extrait vers sa propre fenêtre détachable, ouverte depuis le lien de nav **MODE NUMÉRIQUE** (`logx_modes_numeriques.html` → « Ouvrir en fenêtre détachée »). Le principe reste le même — audio de réception (câble virtuel ou interface dédiée, pas le micro du PC), réglages **Mark**/**Shift**, indicatifs décodés cliquables — mais la fenêtre RTTY renvoie l'indicatif choisi directement dans le champ INDICATIF de LOGBOOK (les deux fenêtres restent synchronisées tant qu'elles sont ouvertes dans le même navigateur). Détail complet dans [Modes-Numeriques](Modes-Numeriques). En mode RTTY, LOGBOOK lui-même n'affiche donc plus ni macros ni keyer vocal — la fenêtre RTTY prend le relais.

Le panneau « 🎙 KEYER VOCAL — clic: jouer · ⏺: enregistrer » remplace les macros quand le mode n'est ni CW, ni RTTY, ni SSTV (donc en phonie — SSB, FM...). Quatre slots : **CQ**, **RÉPONSE**, **REPORT**, **MERCI**. Le bouton ⏺ enregistre au micro de votre PC (re-clic pour arrêter), ▶ rejoue le message. Le message part **par la radio** : le serveur lève le PTT, l'envoie vers le périphérique de sortie choisi dans CONFIG (le câble vers l'entrée micro de la radio — voir §5, carte Radio), puis relâche le PTT en vérifiant qu'il est bien retombé. La durée de chaque message est affichée sur son bouton. Les enregistrements vivent **sur le serveur** : vous les retrouvez depuis n'importe quel poste du réseau, et ils survivent au vidage du cache du navigateur. Le pilotage radio et le keyer vocal doivent être activés dans CONFIG — sans eux, le PTT ne peut pas être levé et le message est refusé avec un message explicite plutôt que joué dans le vide.

#### 🤖 CALLBOT (phonie automatisée par la radio)

Le panneau « 🤖 CALLBOT — clic: dire · double-clic: modifier » va plus loin : des messages vocaux **dynamiques**, générés par synthèse vocale et émis **par la radio avec PTT automatique** (nécessite le pilotage CAT). Contrairement aux macros CW, ici `{CALL}` désigne **le correspondant** tapé dans la saisie ; `{MYCALL}` est votre station, et `{RST_SENT}`, `{RST_RCVD}`, `{NR}` sont disponibles. Quatre boutons par défaut : B1 « CQ » (« CQ Contest, {MYCALL} »), B2 « RÉPONSE » (« {CALL} »), B3 « REPORT » (« {RST_SENT}, {MYCALL} »), B4 « MERCI » (« Thank you, {MYCALL} »). Le texte réellement prononcé s'affiche sous les boutons.

### 6.5 La table du log : recherche, filtres, édition, doublons

Le panneau de droite liste tous les QSO avec ces colonnes : **#** (position, préfixée ⚠️ si le QSO est incomplet), **HEURE** (UTC), **INDICATIF**, **BANDE** (avec la fréquence exacte en petit si elle a été enregistrée), **MODE**, **ENVOYÉ**, **REÇU**, **LOCATOR**, **DIST/CAP** (km coloré : rouge > 1000, jaune > 500, bleu clair > 200, avec le cardinal), **PTS**, **OP** (badge coloré par opérateur), plus les icônes ✏️ (corriger) et ✕ (supprimer).

- **Recherche** : le champ « 🔍 Rechercher indicatif, locator... » filtre en direct, sur l'indicatif ou le locator, sans tenir compte de la casse.
- **Filtres** : boutons **TOUS** / **144** / **432** / **MES QSO** (vos QSO seulement). Les filtres de bande sont masqués en mode LOGBOOK SIMPLE. Le compteur « N QSO » signale aussi les incomplets.
- **Édition** : double-cliquez une ligne (ou ✏️) pour ouvrir **✏️ CORRIGER LE QSO** : indicatif, date (UTC, AAAAMMJJ), heure (UTC, HH:MM), RST et numéros, bande (limitée aux bandes du concours), mode, locator — la distance et les points sont recalculés en direct pendant la correction. **ANNULER** / **✅ SAUVEGARDER**.
- **Suppression** : ✕ puis confirmation.
- **Doublons** : les lignes en double (même indicatif + même bande) sont barrées et estompées — sauf en mode LOGBOOK SIMPLE, où retravailler une station est normal. Les QSO **incomplets** (champ critique manquant) sont sur fond jaune avec ⚠️ : jamais supprimés automatiquement, mais ignorés à l'export.
- **En arrière-plan** : la table se rafraîchit depuis le serveur toutes les 5 secondes, une sauvegarde locale automatique tourne toutes les 5 minutes (heure affichée dans la barre réseau), les onglets ouverts se synchronisent entre eux, et le navigateur vous avertit si vous tentez de fermer la page en pleine session avec des QSO.

### 6.6 La barre d'outils : boutons fixes et menu ☰ DÉBUT / FIN

**Réorganisée le 11/08/2026** suite à un retour direct : « le logbook a énormément d'icônes qui ne servent qu'à la fin d'un concours ou au début ; épure cette page ». Sur trente commandes recensées, onze n'étaient utiles qu'avant ou après l'épreuve — elles encombraient la barre pendant tout le trafic pour rien. Le principe retenu : ne restent en permanence visibles que les commandes qu'on touche **la main sur le manipulateur** ; tout le reste part dans un menu déroulant unique.

#### Les boutons toujours visibles

| Bouton | Rôle |
|---|---|
| **🗺️ CARTE** | Bascule la table en carte OpenStreetMap : marqueur jaune pour votre station, un point par correspondant coloré par bande, lignes vers chaque DX, popup par contact (indicatif, locator, bande/mode, km, points). Signale les contacts sans locator non affichés. Le bouton devient **📋 TABLEAU** pour revenir. |
| **📡 SELF-SPOT** | Publie votre indicatif et votre fréquence sur le cluster DX (visible seulement si l'auto-spot est activé dans la config). La confirmation rappelle : « ⚠️ Vérifie que l'auto-spot est autorisé par le règlement du concours. » |
| **✉ QTC : N** | Visible uniquement en WAE : enregistre un échange de QTC (indicatif + nombre de 1 à 10 ; 1 point chacun, maximum 10 par station). Le compteur du bouton se met à jour. |
| **AIDE** | Raccourci direct vers l'assistant IA de CONFIG, pour poser une question sans quitter des yeux le log en cours de concours. |
| **PROPAG.** | Prédiction de propagation VOACAP pour l'indicatif actuellement saisi (réglage avancé, masqué en mode débutant). |

**SCOPE, MUR et le filtre BANDES ont été retirés sans remplacement direct** de cette barre : ils font double emploi avec le menu **🗔 DISPOSITION** de la barre de statut (voir « La barre de statut, présente sur toutes les pages » en fin de chapitre), disponible depuis n'importe quelle page et capable d'enregistrer des agencements nommés — trois boutons de moins sans rien perdre.

#### Le menu ☰ DÉBUT / FIN

Un seul bouton regroupe tout ce qui encadre une session — préparation et clôture — et **s'adapte au mode d'utilisation en cours** : en LOGBOOK SIMPLE ou en mode expédition, il n'y a ni règlement à respecter ni score à soumettre, donc VÉRIFIER/EDI/ARCHIVER n'apparaissent pas.

| Groupe | Éléments |
|---|---|
| **AVANT LA SESSION** | **✅ CHECKLIST** (5 contrôles : configuration complète, base d'indicatifs chargée, serveur connecté, heure du PC synchronisée à 30 s près, postes connectés — visible seulement si un concours est actif) · **📂 IMPORTER un log** (ADIF — formats sources courants : N1MM+, Win-Test, DXLog, Log4OM, Cloudlog, LoTW... — aperçu chiffrant les QSO valides, nouveaux et doublons exacts avant confirmation) |
| **SUIVI** | **📊 STATS** (rythme et répartition, 3 onglets : taux QSO/heure, par bande, heure × bande) · **🏅 DIPLÔMES & QSL** (voir description ci-dessous) · et, réservés au mode expert (masqués en mode débutant) : 🔎 FILTRE AVANCÉ, 🧬 RECHERCHE DE DOUBLONS, 🌐 RE-RÉSOUDRE (locator/état), 📋 CONTRÔLE DE NET |
| **APRÈS LA SESSION** | **🔍 VÉRIFIER le log avant envoi** (visible si concours actif) · **📥 Exporter le log** — le libellé du bouton change selon ce qu'attend l'organisateur : « **(EDI)** » pour un concours VHF/UHF REG1TEST, « **(Cabrillo)** » pour tout concours HF (CQ WW, WPX, ARRL, REF CDF HF, IARU HF, WAE...) — le format n'est plus deviné, il vient du règlement de chaque concours · **📥 Exporter ADIF** · **📥 Exporter CSV** · **🖼️ CARTE QSL — designer imprimable** (nouveau, voir ci-dessous) · **📦 ARCHIVER ce concours** (si concours actif) · **💾 SAUVEGARDER maintenant** · **📡 Message ON4KST** (si concours actif) |
| *(isolé, en rouge)* | **🗑️ NOUVEAU LOG** — réinitialisation protégée par deux confirmations : un message expliquant que les QSO sont d'abord archivés dans un dossier permanent (rien n'est perdu), puis la saisie obligatoire du mot « RESET ». Les compteurs de série repartent à zéro. |

Détail des éléments hérités de l'ancienne barre, inchangés dans leur fonctionnement :
- **Exporter le log (EDI)** : validation préalable (incomplets ignorés, sans-locator = 0 pt, doublons signalés), puis un fichier .edi par bande avec l'en-tête complet issu de votre config. Un rappel final affiche l'adresse de soumission et le délai.
- **DIPLÔMES & QSL** : votre carnet permanent tous concours — DXCC travaillés/confirmés, départements français (barre de progression et manquants), continents, matrice bande × mode, et la section 📮 QSL avec envois eQSL, ClubLog, QRZCQ, HRDLog et téléchargement des confirmations LoTW (boutons grisés tant que le service correspondant n'est pas configuré).
- **ARCHIVER** : la confirmation propose deux issues — OK = archiver **et** vider ce concours du log actif ; Annuler = archiver **sans** rien effacer.
- **SAUVEGARDER** : sauvegarde immédiate vers le dossier configuré (NAS Synology, Dropbox…) ; une sauvegarde automatique existe aussi si vous l'avez activée dans la CONFIG.
- **ON4KST** : copie dans le presse-papier une annonce prête à coller dans le chat (indicatif, locator, fréquence, mode) ; un rappel « 📡 PENSE À REPOSTER TON CQ » surgit toutes les 10 minutes pendant le concours.

#### 🖼️ Carte QSL — le designer imprimable (nouveau)

Accessible par **☰ DÉBUT / FIN → CARTE QSL — designer imprimable**, ce panneau dessine une carte QSL prête à imprimer, entièrement dans le navigateur (rendu sur un `<canvas>`, comme le proposent Wavelog, Log4OM ou GridTracker2). Choisissez le QSO à représenter dans une liste cherchable (les plus récents en tête), un **gabarit** (« Classique » ou « Épuré »), une **image de fond** optionnelle (votre propre photo de station ou de QTH), et un message personnalisable (`73 de {MYCALL} — merci pour ce QSO !` par défaut, avec `{MYCALL}` qui se remplace automatiquement). L'aperçu se met à jour en direct. Deux boutons téléchargent le résultat en **PNG** ou en **JPG**, prêt à envoyer à l'impression ou à joindre à un e-mail.

### 6.7 Le décodeur CW intégré

LogX AI embarque un décodeur Morse temps réel qui tourne entièrement dans le navigateur, sans logiciel supplémentaire. Le panneau **🔤 DÉCODEUR CW** est fixé en bas à gauche de l'écran et **n'apparaît qu'en mode CW** — dans les autres modes il s'efface, comme le décodeur SSTV (§ ci-dessous) n'apparaît qu'en mode SSTV (en-tête cliquable pour l'ouvrir ou le replier ; la vitesse détectée en mots/minute s'affiche dans l'en-tête). Depuis le 11/08/2026, c'est le seul décodeur qui reste dans LOGBOOK : FT8 et RTTY ont leur propre fenêtre détachable (voir la note sous MODE, §6.1, et [Modes-Numeriques](Modes-Numeriques)) — LOGBOOK garde le CW « à demeure » car son fonctionnement (rythme, macros au clavier) diffère trop d'un cycle de décodage indépendant pour justifier une fenêtre séparée.

**Prérequis matériel important** : il doit écouter **l'audio de réception de votre radio** (câble audio virtuel ou interface dédiée), **pas le micro du PC**. Choisissez le bon périphérique d'entrée dans le sélecteur — le navigateur demande une autorisation micro à l'ouverture pour pouvoir lister les périphériques. Réglez le **Ton (Hz)** sur la tonalité de votre récepteur (650 Hz par défaut, réglable de 300 à 1200, même en cours de décodage), puis **▶ Démarrer**. Le texte décodé défile ; **🗑 Effacer** vide la zone.

Soyez lucide sur ses limites, affichées dans le panneau lui-même : le décodage est fiable sur un signal propre et pas trop rapide — ce n'est **pas** un substitut à l'oreille en QRM ou en pile-up serré.

Un second décodeur, plus simple (**🎧 DÉCODEUR CW**, dans la colonne de saisie, visible en mode CW et masqué en mode débutant), offre un raccourci précieux : **cliquer sur un mot décodé contenant un chiffre le place directement dans le champ indicatif**.

Au même emplacement, le panneau **🖼 DÉCODEUR SSTV** n'apparaît qu'en **mode SSTV** : cochez d'abord **SSTV** dans CONFIG > MODES, puis choisissez SSTV dans le sélecteur de mode du logbook. Il reçoit les images à balayage lent — sorties portables, dimanches SSTV, et les transmissions de l'**ISS** (mode PD120) — sans MMSSTV ni RX-SSTV à côté. Mêmes prérequis audio que le décodeur CW (audio de réception de la radio, pas le micro du PC). Aucun réglage de mode : l'en-tête **VIS** du signal est détecté automatiquement (Martin M1/M2, Scottie S1/S2/DX, Robot 36/72, PD50 à PD290) et l'image se construit ligne par ligne sur l'écran, avec la progression en pourcentage dans l'en-tête du panneau. La dérive d'horloge entre cartes son (l'image « penchée » bien connue en SSTV) est compensée en continu sur les impulsions de synchro. **💾 PNG** télécharge l'image reçue (nom horodaté, pour enchaîner les réceptions sans rien écraser), **🗑** efface l'écran.

À droite, le panneau **💬 CHAT MULTI-OP** (visible uniquement en multi-opérateurs) permet de discuter entre postes : messages horodatés avec l'opérateur, badge rouge de messages non lus quand le panneau est replié, Entrée pour envoyer. Si le serveur est injoignable, votre texte est remis dans le champ au lieu d'être perdu.

### 6.8 Le bandeau de score et le compte à rebours

Sous l'en-tête, huit cases donnent l'état du concours d'un coup d'œil (le bandeau entier est masqué en mode LOGBOOK SIMPLE) :

| Case | Contenu |
|---|---|
| **SCORE TOTAL** | Points recalculés en direct selon le barème du concours actif (avec un barème de secours hors ligne : km en VHF, barèmes CQ WW/WPX/ARRL/REF intégrés). |
| **QSO** | En VHF : « QSO 144 / 432 » avec les deux compteurs ; sinon total + les 4 bandes les plus actives. |
| **MEILLEUR DX** | Distance et indicatif du plus long contact. |
| **LOCATORS UNIQUES** | Nombre de carrés travaillés (devient « SECTIONS / MULTS » en HF). |
| **QSO/HEURE · PROJECTION** | Taux sur les 60 dernières minutes + projection du total final (« 24/h · ~350 ») ; vert dès 30/h, jaune dès 15/h. |
| **DOUBLONS** | Compteur en rouge. |
| **⏱ TEMPS RESTANT** | Compte à rebours à 3 phases : **🟢 DÉBUTE DANS** (vert) avant le départ ; **⏱ TEMPS RESTANT** pendant (orange, jaune sous 4 h, rouge sous 1 h) ; **🏁 TERMINÉ** à la fin, avec une notification unique vous rappelant d'exporter votre log. Les horaires viennent de votre config, sinon du calendrier 2026 intégré. |
| **⏲ DERNIER QSO** | Chrono depuis le dernier QSO : vert sous 2 minutes, jaune de 2 à 5, rouge au-delà — votre aiguillon anti-pause. |

Dès qu'il y a des QSO, trois blocs complémentaires apparaissent dessous : le **récap par bande** (QSO, km total, DX max avec l'indicatif et le cardinal), le **classement des opérateurs** (si au moins 2 opérateurs ont loggé, leader marqué 🏆) et le graphe **QSO / HEURE UTC** (barre de l'heure courante en blanc, ligne d'objectif 20/h en pointillés, heure de pointe affichée).

Enfin, l'en-tête de page reste toujours visible : double horloge UTC/locale, identité de la station (indicatif, locator, altitude, département), nom du concours, boutons 🔔 (bip), ☀️/🌙 (thème jour/nuit, synchronisé entre onglets) et **?** (aide). La barre réseau, dessous, indique l'état de la connexion au serveur, le nombre de postes connectés, l'heure du dernier backup, et l'adresse à ouvrir sur les autres PC ou téléphones du même réseau WiFi, avec un bouton **📋 COPIER** pour la partager.

### La barre de statut, présente sur toutes les pages

Une barre commune accompagne toutes les pages du logiciel (logbook, config, cartes, propagation...) avec des outils permanents :

- **☀️ Météo solaire** : le SFI et l'index K sont rappelés en continu, sur toutes les pages — un clic ouvre la page **📶 PROPAG** pour le détail.
- **⚡ Rate meter** : le rythme instantané s'affiche en permanence (`N/h (10min) · N/h (60min)`). Cliquez dessus pour définir votre **objectif de rate** (QSO/h) : la valeur passe au vert au-dessus de l'objectif, au rouge en dessous — un aiguillon discret pendant un concours.
- **🗔 DISPOSITION** : ce menu ouvre ou ferme d'un clic les quatre panneaux flottants (Coach, Cluster/need list, Soleil & ionosphère, Band Map) depuis n'importe quelle page, et permet d'**enregistrer des dispositions nommées** (« 💾 enregistrer l'actuelle », charger, supprimer, tout fermer) — pratique pour basculer entre un agencement « concours » et un agencement « trafic calme ».
- **🌦️ Météo du point haut** (logbook) : température, vent et rafales, pluie à votre QTH, avec avertissement rouge en cas de conditions dangereuses — pensé pour la sécurité du matériel en portable /P. Données open-meteo, sans clé ni compte.

---
