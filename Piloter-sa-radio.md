# Piloter sa radio et son matériel

LogX AI peut dialoguer avec votre transceiver, votre amplificateur, votre rotor et WSJT-X : la fréquence et le mode se remplissent tout seuls, un clic sur un spot cale la radio dessus, vos macros CW partent au manipulateur de la radio et vos QSO FT8 entrent dans le log sans ressaisie. Tout cela reste **optionnel et désactivé par défaut** : sans aucun câble, l'intégralité du reste du logiciel (saisie, vérification, score, cartes, cluster, IA…) fonctionne normalement — voir la dernière section de ce chapitre.

### 8.1 Pilotage CAT de la radio : quel mode choisir ?

Ouvrez la configuration, popup **📻 5. RADIO (PILOTAGE CAT)**. Passez d'abord **PILOTAGE RADIO** de Désactivé à Activé, puis choisissez le **MODE DE PILOTAGE**. Un bloc dépliable **📖 Quel mode choisir pour ma radio ?** résume les principales possibilités directement dans la page, avec le nombre de modèles couverts. Le menu propose maintenant **sept** modes — les quatre premiers sont documentés et directement utilisables, les trois derniers couvrent des cas plus spécifiques (SO2R, FlexRadio, ou une piste pas encore ouverte) :

| Mode (libellé exact du menu) | Pour qui ? | Logiciel externe requis | Lecture fréquence/mode + QSY | Envoi CW |
|---|---|---|---|---|
| **Natif (recommandé — pas de logiciel externe)** | Icom, Yaesu, Kenwood, Elecraft, Xiegu reliés par un câble série/USB | Aucun | Oui | **Non** |
| **TCI (postes SDR — SunSDR/ExpertSDR3 et compatibles)** | SunSDR2 DX/PRO/QRP, MB1, ColibriDDC/NANO et tout logiciel compatible TCI (ExpertSDR2/3, Log4OM, RUMlogNG, JTDX/WSJT-X « improved », SDC…) | ExpertSDR3 (ou équivalent) avec son serveur TCI activé | Oui (+ PTT, S-mètre et flux I/Q pour le panadapter, section 8.5) | Oui |
| **Hamlib rigctld (avancé — autres marques)** | Tout le reste : Ten-Tec, anciens modèles, toute radio non listée en natif (Hamlib gère plus de 200 modèles) | rigctld (Hamlib) | Oui | Oui |
| **flrig (XML-RPC — fldigi/Linux)** | Alternative à rigctld très répandue chez les utilisateurs fldigi/Linux, souvent plus réactive que Hamlib sur certains transceivers | flrig, avec son serveur XML-RPC activé (Config → Xcvr Setup → XML-RPC Server, port 12345 par défaut) | Oui | **Non** (flrig n'expose pas de commande CW fiable en XML-RPC) |

Le PTT est disponible dans **tous les modes actifs** (y compris flrig) — c'est ce qu'utilise le keyer vocal (section 8.7).

#### Trois autres entrées du menu, pour des cas plus spécifiques

- **OmniRig (composant COM Windows, avancé)** : LogX AI se connecte en simple client à un OmniRig déjà lancé et configuré (Rig1/Rig2) — pratique si OmniRig tourne déjà chez vous pour un autre logiciel. Windows uniquement (nécessite le paquet Python `pywin32`). C'est aussi le mode conseillé pour la **radio 2 en SO2R** (section 8.4) : le CAT natif série ne peut piloter qu'une radio à la fois par connexion, OmniRig n'a pas cette limite.
- **FlexRadio SmartSDR (réseau natif — lecture + PTT)** : connexion directe à l'API TCP native SmartSDR (port 4992), sans logiciel intermédiaire. **Lecture fréquence/mode + PTT uniquement** : ni QSY, ni envoi CW (hors du périmètre de ce mode) — basculez en Hamlib rigctld si vous avez besoin d'un QSY piloté depuis LogX AI.
- **Icom réseau IC-705/7610/905 (pas encore disponible)** : visible dans le menu pour préparer une future implémentation, mais **désactivé côté serveur quels que soient les champs saisis** — aucune connexion réseau n'est jamais tentée. Icom n'a jamais publié de documentation officielle pour ce protocole propriétaire (RS-BA1 et successeurs), et la rétro-ingénierie communautaire (wfview, kappanhang) n'a pas permis de reconstituer de façon fiable la table utilisée par l'authentification. En attendant, utilisez le port série CI-V (mode Natif) sur ces mêmes radios.

#### Mode natif : marques et modèles pris en charge

Aucun logiciel tiers : LogX parle directement à la radio sur le port série. Choisissez la **MARQUE**, puis le **MODÈLE** :

| **MARQUE** (libellé du menu) | Modèles proposés | Vitesse préremplie |
|---|---|---|
| **Icom (CI-V)** | IC-705, IC-706MKIIG, IC-7000, IC-7100, IC-718, IC-7200, IC-7300, IC-7410, IC-746, IC-746PRO, IC-756, IC-756PRO, IC-756PROII, IC-756PROIII, IC-7600, IC-7610, IC-7700, IC-7800, IC-7851, IC-905, IC-910H, IC-9100, IC-9700, plus les récepteurs IC-R75 et IC-R8600 | 19200 bauds |
| **Xiegu (CI-V compatible Icom)** | G90, G106, X6100, X5105 | 19200 bauds |
| **Yaesu (CAT)** | FT-891, FT-991, FT-991A, FTDX10, FTDX101D, FTDX101MP ; **+ FT-817, FT-818, FT-857, FT-897 marqués « — via rigctld/Hamlib »** (voir ci-dessous) | 4800 bauds |
| **Kenwood (PC Control)** | TS-480, TS-570, TS-2000, TS-590S, TS-590SG, TS-890S, TS-990S | 9600 bauds |
| **Elecraft (K3/KX)** | K2, K3, K3S, KX2, KX3, K4 | 38400 bauds |

À savoir :

- Pour Icom et Xiegu, le modèle sert surtout à prérégler l'adresse CI-V d'usine (IC-7300 = 94, IC-705 = A4…) ; la note « Adresse CI-V usine : XX (modifiable sur la radio si besoin) » s'affiche. Un Icom ou Xiegu **absent de la liste** fonctionne quand même : indiquez simplement son adresse CI-V.
- Un Yaesu/Kenwood/Elecraft récent absent de la liste fonctionne généralement aussi (même famille de commandes).
- **FT-817/818/857/897 restent dans la liste Yaesu mais ne répondent PAS en mode natif** : ces quatre modèles parlent un CAT binaire à trames de longueur fixe (famille « ancienne » Yaesu), pas le CAT ASCII (`FA;`/`MD;`…) que le pilotage natif sait parler aux autres Yaesu. LogX AI le dit dans le libellé du menu (« — via rigctld/Hamlib ») plutôt que de les retirer silencieusement : choisissez le mode **Hamlib rigctld**, qui les pilote correctement.
- **PORT SÉRIE** : la liste des ports COM détectés se met à jour avec **🔄 Rafraîchir la liste**. **VITESSE (bauds)** est préremplie selon la marque (tableau ci-dessus) — gardez la valeur réglée dans le menu de votre radio.
- **🔌 Tester / auto-détecter** : test éphémère qui ouvre le port, interroge la radio et le referme, sans toucher la connexion en cours. En cas de succès sur Yaesu/Kenwood/Elecraft, le modèle est identifié : « ✅ Radio détectée : FT-991A (14.074 MHz) ». En cas d'échec sur Icom : « Radio muette à cette adresse — vérifie modèle/adresse CI-V/port/vitesse ».
- La connexion se rouvre toute seule si vous changez la configuration ou si le câble USB est débranché puis rebranché.
- **Limite réelle du mode natif** : pas d'envoi CW. Le message est explicite : « Envoi CW non disponible en mode "Natif" — bascule en mode "Hamlib rigctld" ou "TCI" pour le keyer CW ».

#### Mode TCI (postes SDR)

Pas de port série ni de programme à installer : LogX se connecte en réseau au serveur TCI de votre logiciel SDR. Renseignez **ADRESSE TCI** (127.0.0.1 si tout tourne sur le même PC, sinon l'IP du poste SDR) et **PORT TCI** (50001 par défaut avec ExpertSDR3 ; 40001 pour l'ancien ExpertSDR2). Le serveur TCI doit être activé dans ExpertSDR3. La liaison est permanente : fréquence, mode, PTT et S-mètre arrivent en continu, sans interrogation répétée. Le test de configuration affiche « ✅ Serveur TCI joint (host) : <appareil> (xx.xxx MHz) » ; si le logiciel SDR n'a pas fini de démarrer, un message vous invite à vérifier qu'ExpertSDR3 tourne et que son serveur TCI est activé.

#### Mode Hamlib rigctld (toutes les autres radios)

Hamlib est un logiciel libre qui pilote plus de 200 modèles. Sur le PC relié à la radio, lancez `rigctld -m <n°modèle> -r <port COM> -T 0.0.0.0` (le numéro de modèle s'obtient avec `rigctl -l`), puis renseignez **ADRESSE RIGCTLD** et **PORT RIGCTLD** (4532 par défaut). rigctld peut tourner sur un **autre poste du réseau local** que celui qui affiche LogX. Ce mode donne aussi accès à l'envoi CW via le manipulateur interne de la radio.

#### Mode flrig (XML-RPC)

Alternative à rigctld répandue chez les utilisateurs fldigi/Linux, parfois plus réactive que Hamlib sur certains transceivers. Activez le serveur XML-RPC dans flrig (**Config → Xcvr Setup → XML-RPC Server**, port 12345 par défaut), puis renseignez **ADRESSE FLRIG** et **PORT FLRIG** dans LogX AI. Comme pour rigctld, flrig peut tourner sur un autre poste du réseau. **Pas d'envoi CW dans ce mode** : flrig n'expose pas de méthode générique fiable pour manipuler du texte au clavier via son serveur XML-RPC — basculez en TCI ou rigctld si vous avez besoin du keyer CW.

#### Ce que le pilotage débloque dans le logbook

- **Panneau 📻 RADIO** (visible uniquement si le pilotage est activé) : pastille de connexion, fréquence en kHz, mode, et bouton **■ STOP CW** pour interrompre immédiatement un message CW en cours.
- **Suivi en direct** : quand vous changez de bande sur la radio, la bande de saisie bascule automatiquement. Le champ FRÉQUENCE suit la radio, **sauf** si vous l'éditez à la main (split, fréquence annoncée) — votre saisie n'est jamais écrasée. Le bouton **📻 Radio** à côté du champ (« Lire la fréquence de la radio (CAT) ») recolle la fréquence de la radio et réactive le suivi.
- **QSY d'un clic** : dans le band map et le bandscope, cliquer un spot remplit l'indicatif **et** cale la radio sur la fréquence du spot. Le band map affiche aussi un marqueur « ▶ xx.xxx (radio) » à votre fréquence courante.
- **Macros CW** (panneau **MACROS — clic: copier · double-clic: modifier**) : 8 macros par défaut (« CQ RPH », « ÉCHANGE », « TU », « QSY 432? », « LOCATOR », « ? », « AGN? », « 73 »), avec variables {CALL} (votre propre indicatif ici), {LOC} et {NR} remplacées à la volée. Si la radio est en CW et le CAT actif, le texte part directement au manipulateur de la radio (toast « 📻 CW → … ») ; sinon il est copié dans le presse-papier (« 📋 … »). Les macros se déclenchent **au clavier** (touches F1 à F8) comme au clic. Le clavier fonctionne aussi pendant que vous tapez dans un champ : on saisit l'indicatif, on envoie l'échange par F2, on continue de taper sans quitter le clavier. Les touches sont neutralisées tant que la fenêtre de démarrage n'est pas validée, et pendant qu'une fenêtre est ouverte (édition d'un QSO, vérificateur, diplômes) — pour qu'une touche de fonction ne parte jamais en émission au mauvais moment. Le double-clic sur un bouton reste le moyen de modifier une macro, et de lui réaffecter une autre touche : le clavier suit ce qui est écrit sur le bouton.
- **ESM** (« Enter Sends Message », bouton **ESM**) : la touche Entrée enchaîne CQ → échange → mise au log, « à la N1MM ». En CW, la convention est F1 = CQ, F2 = échange, F3 = merci ; en phonie, ce sont les messages vocaux V1/V3/V4 (section 8.7).

### 8.2 Amplificateurs HF

LogX surveille et commande trois familles d'amplis, chacune vérifiée contre la documentation officielle du constructeur, sur un port série **dédié** (indépendant de celui de la radio). Configuration dans le popup **🔋 6. AMPLIFICATEUR HF**, menu **MARQUE** :

| **MARQUE** (libellé du menu) | LogX lit | LogX commande | Vitesse par défaut |
|---|---|---|---|
| **Elecraft (KPA500 / KPA1500)** | Puissance (W), SWR, standby/operate, code défaut, température | Standby↔Operate, acquittement de défaut, changement de bande direct, extinction **et rallumage** à distance | 38400 bauds (série) |
| **Icom (IC-PW2 / PW-1, CI-V)** | Puissance et SWR **en valeurs brutes 0–255** (échelle constructeur, affichées « (brut) »), protection (Température, ALC, Puissance, Bande, Alimentation), standby/operate, statut TX | Standby↔Operate, bande directe 1.8–50 MHz, acquittement de défaut, marche/arrêt à distance | 19200 bauds |
| **SPE / Expert (1.3K-FA / 1.5K-FA / 2K-FA)** | 19 informations : operate, TX, entrée, bande, puissance (W), SWR ATU et antenne, tension/courant du PA, 3 températures, avertissements et alarmes en français (« SWR hors limites », « Surchauffe excessive »…) | Standby↔Operate, bande (pas à pas, géré automatiquement) | 9600 bauds |

Précisions honnêtes :

- **KPA1500 : port série OU réseau Ethernet natif**, au choix dans **CONNEXION** (série / réseau TCP / réseau UDP) — le KPA1500 (pas le KPA500, qui n'a pas de port Ethernet) expose un serveur TCP et un serveur UDP sur son port RJ45, tous deux port 1500 par défaut, qui acceptent exactement le même jeu de commandes que le port série. Renseignez alors **ADRESSE** et **PORT RÉSEAU** au lieu du port série/vitesse.
- **IC-PW2/PW-1** : adresse CI-V d'usine AA (champ **ADRESSE CI-V**, modifiable si vous l'avez changée sur l'ampli). Les valeurs de puissance/SWR sont volontairement affichées brutes : Icom ne publie pas l'échelle de conversion, et LogX n'invente rien. Port série uniquement, pas d'accès réseau documenté.
- **SPE** : le protocole constructeur simule des appuis sur le panneau avant ; il n'offre ni acquittement de défaut ni mise sous tension à distance (messages explicites dans l'interface).
- Marques **non** prises en charge, faute de protocole documenté par le constructeur : ACOM, Ameritron, Yaesu VL-1000, Tokyo Hy-Power (ces amplis suivent la radio par band-data, pas par dialogue série).

Le bouton **🔌 Tester la connexion** répond « ✅ Ampli joint — xxx W, SWR x.x » (ou un message d'échec). Dans le logbook, le panneau **🔋 AMPLI** affiche pastille, puissance, SWR, l'éventuel défaut en rouge (« ⚠ … »), et un bouton **STANDBY**/**OPERATE** qui bascule l'état.

### 8.3 Rotor d'antenne

Le rotor pointe l'antenne d'un clic, sans ressaisir d'azimut. Dans le popup **🧭 7. ROTOR D'ANTENNE**, choisissez d'abord **MARQUE** puis **MODÈLE** dans le catalogue proposé (Yaesu, Kenpro, Hy-Gain, SPID, Pro.Sis.Tel, M2, Alfa Radio…) — le champ **PROTOCOLE** se règle alors automatiquement selon le boîtier reconnu, avec deux options possibles :

- **Hamlib rotctld (universel)** : le compagnon de Hamlib pour rotors (« rotctld est au rotor ce que rigctld est à la radio »), qui pilote la quasi-totalité des marques. Lancez `rotctld -m <n°modèle> -r <port> -T 0.0.0.0` sur le PC relié au boîtier de commande (liste des modèles : `rotctl -l`), puis renseignez **ADRESSE** et **PORT** (4533 par défaut).
- **GS-232 natif (TCP direct)** : LogX AI parle directement le protocole GS-232 (boîtiers Yaesu GS-232A/B, Kenpro, et ce que PstRotator, microHam et la plupart des boîtiers modernes exposent en réseau) sans passer par rotctld — juste une connexion TCP directe vers le boîtier. Renseignez **ADRESSE** et **PORT** (souvent 4001 pour un serveur GS-232 en réseau, comme PstRotator).

Là aussi, le serveur (rotctld ou le boîtier réseau) peut tourner sur un **autre poste du réseau local**. Le catalogue indique aussi, par modèle, s'il gère l'**élévation** (Az+El, utile en satellite/EME) — LogX AI envoie alors la commande adaptée (`W` plutôt que `M`).

Dans le logbook, dès que vous saisissez le locator du correspondant, la boussole affiche cap, cardinal, distance et points ; si le rotor est piloté, un bouton **pointer** apparaît et envoie le cap affiché (« 🧭 Antenne pointée sur xxx° »). L'azimut est borné 0–360°, l'élévation 0–90°. Désactivé par défaut — aucun effet sans rotctld ou boîtier GS-232 configuré.

### 8.4 SO2R : deuxième radio

Le SO2R (Single Operator 2 Radios) consiste à appeler CQ sur une bande pendant qu'on cherche des multiplicateurs sur l'autre — ce qui sépare un score honorable d'un score de podium en HF mono-opérateur. C'est un réglage **avancé** (visible seulement en mode Expert, voir tout en haut de ce chapitre).

**Ce que LogX AI fait, et ce qu'il ne fait pas.** La commutation réelle — quelle radio émet, ce qu'on entend dans quelle oreille, où part le manipulateur — se fait dans un **boîtier matériel** (microHAM MK2R, YCCC SO2R Box, EA4TX ARS…) : aucun logiciel ne peut router de l'audio ou une porteuse à la place d'un relais. Ce que LogX AI fait, c'est **dire** au boîtier quoi commuter, par le protocole OTRSP que tous ces boîtiers comprennent.

Configuration, section **SO2R — DEUXIÈME RADIO** :

- **RADIO 2** : Désactivée/Activée.
- **MODE DE PILOTAGE** de la radio 2 : **Natif (série)** (marque/port/vitesse, mêmes marques que la radio 1) ou **OmniRig** — le mode conseillé ici, puisque le CAT natif série ne peut piloter qu'une radio à la fois par connexion, alors qu'OmniRig gère Rig1 et Rig2 sans ce blocage.
- **PÉRIPHÉRIQUE VOCAL RADIO 2** (optionnel) : le keyer vocal peut sortir sur un périphérique audio différent pour la radio 2 ; laissez vide pour réutiliser celui de la radio 1.
- **BOÎTIER OTRSP** : Aucun/Connecté, avec **PORT DU BOÎTIER** (ex. COM9) et **ÉCOUTE** — Stéréo (une oreille sur chaque radio, le mode de travail habituel en SO2R) ou Mono (l'écoute suit l'émission). Un bouton **Tester le boîtier** envoie une commande inoffensive pour vérifier que le câble répond.

**La bascule se fait au clavier, par Ctrl+Espace**, depuis le logbook — le QSY, les macros CW et le keyer vocal visent alors la radio qui a l'émission. Un indicateur apparaît sur le band map quand une radio est en train d'émettre. L'état de focus est partagé côté serveur : toutes les pages ouvertes (et donc tous les postes, en multi-opérateur) voient la même radio active.

**Un garde-fou tourne en fond, même sans boîtier configuré** : un verrou logiciel empêche d'armer un ordre d'émission (PTT, CW, message vocal) sur une radio pendant que l'autre émet déjà — la plupart des règlements de concours (CQ WW compris) interdisent deux porteuses simultanées. Le verrou se libère tout seul au bout de 2 minutes s'il reste « collé » (radio débranchée en cours d'émission, plantage du keyer) plutôt que de bloquer l'opérateur indéfiniment sur l'autre radio.

**Ce que ce lot ne fait pas encore**, à ne pas croire acquis : pas de « dueling CQ » automatique, pas de scénarios de commutation avancés (mémoires du boîtier), pas de second band map à l'écran. Le SO2R pose les fondations utilisables ; le reste suppose du temps d'antenne pour être réglé correctement.

### 8.5 Panadapter : spectre et chute d'eau

Le panadapter (**🖥️ PANADAPTER** dans la barre de navigation, ou le bouton dédié du band map) ouvre une fenêtre détachable avec spectre et chute d'eau — utile pour voir l'activité autour de sa fréquence sans matériel SDR dédié. Trois sources possibles, sélectionnables dans le panadapter lui-même (**SOURCE**) selon ce que votre installation permet :

- **Audio (universel)** : fonctionne sur **100 % du parc radio**, sans aucun matériel supplémentaire — réutilise exactement le même flux audio que le décodeur CW (section 8.8, câble/interface déjà branché depuis la sortie audio de réception du poste, jamais le micro). Limite assumée, pas un bug : la largeur affichable est celle du filtre audio du poste (typiquement 2,4-3 kHz en SSB étroit, jusqu'à ~12-15 kHz si le poste sort un audio large bande dédié) — pas les centaines de kHz d'un vrai scope radio interne.
- **CI-V natif (Icom, large bande)** : sur les Icom qui publient le scope waveform CI-V (**IC-7300, IC-7610, IC-9700, IC-705, IC-7851**), un vrai panadapter large bande jusqu'à **500 kHz de span**, qui réutilise le port série déjà ouvert pour le CAT — zéro matériel supplémentaire, zéro limite de filtre audio. N'apparaît dans le sélecteur que si le pilotage CAT natif est actif sur un de ces modèles. Le flux ne démarre que si l'écran SCOPE de la radio est actif (aucune commande CI-V « start » dédiée ne l'y force — limite du protocole, pas de LogX AI).
- **TCI** : sur les SDR qui parlent TCI (section 8.1), un flux I/Q brut jusqu'à **384 kHz de span**, dont la FFT est calculée côté serveur. N'apparaît dans le sélecteur que si le pilotage CAT est actif en mode TCI.

### 8.6 Auto-log WSJT-X (FT8/FT4) : plus de ressaisie

Chaque QSO que vous validez dans WSJT-X entre automatiquement dans le logbook, avec la même vérification de doublons et le même calcul de score qu'une saisie manuelle. Dans la section **💻 WSJT-X (FT8/FT4 — auto-log)** de la configuration, activez **AUTO-LOG WSJT-X** et vérifiez le **PORT UDP WSJT-X** (2237). Côté WSJT-X : Réglages → Rapports → UDP Server = l'IP du PC qui fait tourner LogX, port 2237.

Sont repris automatiquement : indicatif, grille (complétée pour le calcul de distance), bande — y compris les bandes WARC 30/17/12 m, correctement identifiées —, mode, rapports envoyé/reçu et heure. Le logbook affiche un widget d'état : **💻 WSJT-X ●** en vert avec la fréquence, le mode et le compteur de QSO auto-loggés quand WSJT-X donne signe de vie (moins de 30 s), **💻 WSJT-X ○ en attente (port 2237)** sinon. Chaque QSO auto-loggé recharge la table et joue un bip.

### 8.7 Keyer vocal : votre indicatif dit automatiquement, 100 % hors-ligne

En phonie, le keyer vocal épargne votre voix : il annonce l'indicatif du correspondant et le report à votre place, en passant la radio en émission tout seul. La synthèse vocale utilise les voix Windows installées sur le PC — **aucune connexion Internet, aucune clé API**.

L'épellation suit les conventions radioamateur : alphabet OACI (« F4GLD/P » → « Foxtrot Four Golf Lima Delta portable »), suffixes /P /M /MM /AM /QRP dits en toutes lettres, reports chiffre par chiffre (« 59 » → « Five Nine », jamais « fifty-nine »).

Configuration, section **🎙️ KEYER VOCAL (phonie — indicatif dit automatiquement)** :

- **KEYER VOCAL** : Désactivé/Activé.
- **PÉRIPHÉRIQUE DE SORTIE** : « Le câble/l'interface relié(e) à l'entrée micro de la radio, PAS tes enceintes » — il vous faut donc un câble audio virtuel (type VB-Audio) ou une interface dédiée. **C'est le seul matériel supplémentaire requis.**
- **VOIX** : les voix Windows installées. **VITESSE (mots/min)** : 175 par défaut (80–300).
- **🔊 Tester (indicatif fictif)** : joue un exemple avec F8TEST.

À l'émission, LogX enclenche le PTT via le CAT (tout mode actif convient, y compris flrig, OmniRig et FlexRadio — voir section 8.1), joue le message, puis relâche le PTT — relâchement **vérifié** avec seconde tentative ; en cas d'échec vous êtes prévenu : « ⚠ ÉCHEC DU RELÂCHEMENT PTT — la radio peut rester en émission ! ». Deux messages ne peuvent jamais se chevaucher.

Dans le logbook (quand le mode n'est pas CW), le panneau **🎙 KEYER VOCAL — clic: jouer · ⏺: enregistrer** propose 4 messages enregistrés à votre micro (V1 « CQ », V2 « RÉPONSE », V3 « REPORT », V4 « MERCI » — conservés dans le navigateur), et le **🤖 CALLBOT — clic: dire · double-clic: modifier** 4 macros dynamiques : B1 « CQ Contest, {MYCALL} », B2 « {CALL} », B3 « {RST_SENT}, {MYCALL} », B4 « Thank you, {MYCALL} ». **Attention à la convention** : dans le CALLBOT, {CALL} désigne le correspondant en cours de saisie — à l'inverse des macros CW, où {CALL} est votre propre indicatif.

### 8.8 Décodeur CW : lire le morse sans logiciel tiers

Le panneau **🔤 DÉCODEUR CW** transcrit en texte le CW reçu, entièrement dans le navigateur — rien à installer. Il écoute l'**audio de réception de la radio** : « Écoute l'audio de réception (câble virtuel ou interface dédiée depuis la radio, PAS le micro du PC) et affiche le CW décodé. Fiable sur signal propre et pas trop rapide — pas un substitut à l'oreille en QRM/pileup serré. »

Mode d'emploi : ouvrez le panneau (en bas à gauche du logbook), choisissez le périphérique d'**entrée** audio (les noms des périphériques n'apparaissent qu'après avoir autorisé le micro dans le navigateur), ajustez au besoin **Ton (Hz)** (650 par défaut, réglable 300–1200, même en cours de décodage), puis **▶ Démarrer**. Le texte défile dans la zone ; **■ Arrêter** stoppe l'écoute, **🗑 Effacer** vide la zone. La vitesse est estimée automatiquement et affichée en direct dans l'en-tête (« xx MPM », plage 4–60 mots/min) ; lettres, chiffres, ponctuation et prosigns (<AR>, <SK>, <BK>…) sont reconnus.

### 8.9 🛰️ Satellites : les deux champs sans lesquels vos QSO ne comptent pas

Si vous trafiquez par satellite, un point est **impératif** : renseignez le satellite dans **CONFIG > 🛰️ Satellite actif**. Ce n'est plus un simple repère informatif — c'est de lui que LogX tire les deux champs ADIF que LoTW exige :

- **`PROP_MODE = SAT`** : c'est ce champ qui range le QSO dans la catégorie satellite, pour le DXCC, le WAS, le VUCC et les mentions associées ;
- **`SAT_NAME`** : le nom du satellite.

**Sans eux, LoTW crédite votre QSO comme un contact terrestre ordinaire.** Le contact est enregistré, il apparaît dans votre carnet, il est confirmé — mais il ne compte pour aucun diplôme satellite.

Trois choses à savoir :

**L'orthographe doit être exacte.** LoTW attend `AO-7`, pas `AO7`. Un seul nom mal orthographié fait **rejeter le fichier entier** au téléversement, pas seulement la ligne fautive. C'est pourquoi le champ est un menu déroulant plutôt qu'une saisie libre. Si vous trafiquez un satellite absent de la liste, LogX vous laisse le saisir mais vous avertit de vérifier son orthographe dans TQSL.

**L'option « Autre » n'est jamais envoyée.** C'est un marqueur du menu, pas un satellite : `SAT_NAME=AUTRE` ferait échouer le téléversement.

**La bande à consigner est la MONTANTE**, celle sur laquelle vous émettez — pas celle que vous entendez. C'est contre-intuitif, et c'est une source d'erreur classique : en liaison croisée, l'ADIF veut la montante dans `BAND`, la descendante allant dans `BAND_RX`.

Un QSO qui porte déjà un satellite — importé depuis un ADIF ou saisi sur un autre poste — n'est jamais écrasé par le réglage global : sa valeur est plus sûre qu'un menu resté sur le satellite de la veille.

> **Ce que LogX ne fait pas encore** : la prédiction de passage (AOS/LOS, azimut, élévation) et le suivi automatique du rotor. Pour cela, la page CONFIG renvoie vers Heavens-Above, N2YO et Gpredict.

### 8.10 🎯 WAIT & POUNCE — appeler automatiquement en FT8/FT4

Le panneau **🎯 WAIT & POUNCE** n'apparaît que si la liaison WSJT-X est active (CONFIG > WSJT-X). Il propose quatre niveaux, **activables séparément**, et il faut bien comprendre qu'ils ne sont pas de même nature.

**Les deux premiers sont des comportements permanents de votre écran**, réglés par deux cases :

| Niveau | Ce qu'il fait |
|---|---|
| **1 · Signaler** | Son et couleur quand un décodage vaut le coup. Décocher n'éteint que le son : la liste reste affichée. |
| **2 · Armer au clic** | Un clic sur un indicatif entendu demande à WSJT-X de **préparer** la réponse — indicatif rempli, décalage audio calé. C'est exactement un double-clic sur la ligne du waterfall. **L'émission reste sous votre doigt** : c'est vous qui appuyez sur Enable TX. |

**Les deux suivants sont une session**, bornée dans le temps, exclusifs l'un de l'autre, et **partagée entre tous vos postes** — indispensable au niveau 4, où vous n'êtes pas devant la radio mais devez pouvoir la surveiller depuis votre téléphone :

| Niveau | Ce qu'il fait |
|---|---|
| **3 · Appeler seul** | Le logiciel déclenche l'appel dès qu'un décodage correspond à vos critères. Vous êtes là. |
| **4 · Sans personne devant la radio** | La même chose, sans surveillance. Armer ce niveau demande une confirmation explicite. |

#### Les critères : ce que LogX sait et que les autres ignorent

Un utilitaire d'appel automatique classique raisonne sur « déjà contacté ou non ». LogX peut faire beaucoup plus fin, parce qu'il connaît votre carnet à vie et vos confirmations :

- **entité jamais travaillée** ;
- **entité non confirmée LoTW sur ce créneau bande × mode précis** — c'est le critère le plus utile pour qui court après le DXCC : une entité confirmée en 20 m CW reste à faire en 20 m numérique ;
- **carré jamais travaillé** (VUCC) ;
- **nouveau multiplicateur** du concours en cours.

Armer **sans cocher aucun critère est refusé** : « appelle ce qui est intéressant » sans dire ce qui l'est reviendrait à appeler tout le monde, et cela ne se verrait qu'une fois la station lancée.

#### Les garde-fous

Ils ne sont pas décoratifs : chacun répond à une façon de mal finir quand personne ne regarde.

- **Durée maximale.** La session s'arrête **toute seule** et coupe l'émission. Sans cela, un lancement du samedi soir émet encore le dimanche midi.
- **Un seul appel en vol.** WSJT-X mène un QSO à la fois ; sans cette règle le logiciel sauterait de station en station sans en terminer aucune.
- **Trois appels maximum par station.** Si elle n'a pas répondu en trois cycles, elle ne vous entend pas — insister encombre la fréquence.
- **Plafond de 30 appels par quart d'heure**, qui **désarme** la session. En FT8 un QSO prend au mieux une minute : au-delà c'est un défaut, pas un bon week-end.
- **Journal de tout ce qui part**, affiché du plus récent au plus ancien. Sans surveillance, c'est la seule façon de savoir après coup ce que votre station a fait en votre nom.
- **La session n'est jamais enregistrée sur disque.** Un redémarrage du serveur ne peut pas relancer l'émission tout seul.

Pendant une session, l'écran affiche la **minuterie qui décompte**, le bouton **⏹ ARRÊTER MAINTENANT**, et **gèle les réglages** — les changer sans désarmer donnerait l'illusion qu'ils s'appliquent, alors que la session tourne sur ceux d'origine.

> **Ce que LogX ne fait jamais.** Il ne fabrique aucun signal radio. Il envoie à WSJT-X le même message qu'un double-clic sur une ligne de décodage ; c'est WSJT-X qui décide de ce qui part sur l'air, selon ses propres réglages. Le niveau 4 reste une décision d'opérateur : votre station émet sous votre indicatif et sous votre responsabilité.

### 8.11 Et sans aucun matériel ?

Tout le reste du logiciel fonctionne à l'identique sans le moindre câble : saisie et vérification des QSO, score, cartes, cluster et spots, statistiques, assistants IA. Les fonctions matérielles se dégradent proprement :

- Les macros CW se **copient dans le presse-papier** au lieu de partir à la radio.
- La fréquence et la bande se saisissent à la main ; le bouton **📻 Radio** répond simplement « Radio non connectée (CAT) — saisis la fréquence à la main. »
- Les panneaux **📻 RADIO**, **🔋 AMPLI** et le bouton **pointer** de la boussole n'apparaissent tout simplement pas tant que le matériel correspondant n'est pas activé.
- Seuls le keyer vocal et le décodeur CW demandent un accessoire audio (câble virtuel ou interface) ; l'auto-log WSJT-X ne demande que WSJT-X lui-même sur le réseau.

---
