# Multi-poste, expédition, radioclub et écran mural

Un seul PC fait tourner LogX AI ; tous les autres postes — ordinateurs, téléphones, tablettes — s'y connectent par simple navigateur sur le même WiFi et loggent dans le même log commun, sans rien installer. Ce chapitre couvre aussi la saisie rapide de pile-up, l'écran mural pour projecteur, le mode radioclub, le SO2R (un opérateur, deux radios) et la cohabitation avec N1MM ou DXLog.

### Le log partagé en WiFi, sans configuration

Lancez LogX AI sur un seul PC. Sur les autres postes, ouvrez simplement le logbook dans un navigateur : le bandeau réseau du logbook affiche « Connecté au serveur », le nombre de « Postes connectés », et surtout la ligne « Autres postes (même WiFi) : » avec l'adresse exacte à utiliser et un bouton **COPIER** — l'adresse est copiée dans le presse-papier avec le message « Colle-la dans le navigateur des autres postes (même WiFi). » (si le navigateur refuse l'accès au presse-papier, l'adresse s'affiche pour copie manuelle). En cas de coupure, le bandeau passe à « Hors ligne — log local uniquement » : les QSO saisis sont mis en file d'attente puis resynchronisés automatiquement au retour du réseau.

### Sur téléphone ou tablette

Dans CONFIG, carte **14. EXPÉDITION / PORTABLE**, le bloc **CONNECTER UN TÉLÉPHONE / TABLETTE** liste les adresses détectées sur votre réseau local, avec cette consigne : « Sur le même WiFi, ouvre cette adresse sur ton téléphone, puis « Ajouter à l'écran d'accueil » : l'appli s'installe et tourne en plein écran (PWA) ». Il existe en outre une page « Mobile Terrain (/P) » spécialement pensée pour le portable VHF/UHF (144/432 MHz) sur le terrain.

### Le chat entre opérateurs

En multi-opérateur, un panneau **CHAT MULTI-OP** est fixé en bas à droite du logbook : repliable, avec un badge rouge pour les messages non lus. Chaque message est horodaté (HH:MM UTC) et signé de l'opérateur et de l'indicatif ; les messages font 500 caractères maximum et les 200 derniers sont conservés. Pratique pour « QSY 20 m ? » sans crier à travers la pièce. Le panneau est masqué quand vous opérez seul.

Vue **Partner** : même panneau replié, une ligne discrète affiche en direct ce que les autres opérateurs sont en train de taper dans le champ indicatif (lecture seule, jamais enregistré) — utile pour voir un collègue engager un pile-up avant même qu'il ait loggué le QSO.

### La saisie simplifiée d'expédition

Dans la carte 14, section **MODE EXPÉDITION** : plusieurs postes sur le même site (un par bande, voire trois par bande en CW/SSB/FT8) loggent dans le même log commun, chacun depuis son navigateur avec son opérateur sélectionné.

Le réglage **MODE EXPÉDITION** → « Activé — juste indicatif + RST envoyé/reçu » allège la saisie pour le pile-up : « pas de n° de série ni locator, seulement l'indicatif et les reports (59, 55, 44…) », et plus d'avertissement de locator vide. Le réglage est partagé par le serveur : tous les postes l'héritent automatiquement, même sans avoir ouvert la page CONFIG.

Garde-fou important : si un **vrai concours** est sélectionné (sans programme portable), la saisie simplifiée ne s'applique pas — le numéro de série et le locator restent affichés, car le règlement en a besoin pour le score (ex. les concours REF comptés en km × locators). Impossible donc de saboter son score de concours par un réglage d'expédition oublié.

Deux options d'expédition complètent la section, toutes deux facultatives :

- **CLUB LOG LIVE STREAM** → « Activé — pousser chaque QSO en temps réel » : chaque QSO ajouté est envoyé à Club Log immédiatement, en arrière-plan (aucune latence ajoutée à la saisie). Nécessite vos identifiants Club Log dans la section QSL (email, indicatif, mot de passe et clé API — service tiers gratuit mais compte requis).
- **AUTO-SPOT DX CLUSTER** → « Activé — bouton 📡 SELF-SPOT dans le logbook » : publie votre indicatif et votre fréquence sur le cluster, et attend la confirmation du nœud (résultat « confirmé », « envoyé mais non confirmé » ou refus). Le champ **NŒUD CLUSTER (host : port)** est prérempli avec VE7CC, qui « accepte le spot avec le seul indicatif. D'autres nœuds exigent une inscription. » Attention affichée dans l'interface : « Interdit par certains règlements en single-op. »

### L'écran mural

L'écran mural transforme n'importe quel écran ou projecteur en tableau de bord temps réel de la station — et il « marche dans n'importe quel mode d'utilisation (concours, expédition, radioclub, ou même seul) — utile pour suivre les QSO depuis une autre pièce ». Ouvrez-le par le bouton **OUVRIR L'ÉCRAN MURAL** de CONFIG (carte 14. EXPÉDITION / PORTABLE), ou par **Écran mural → ouvrir** dans le menu **DISPOSITION** de la barre de statut partagée — ce menu est présent sur toutes les pages (logbook, propagation, carte…), donc l'écran mural peut se lancer depuis n'importe où, pas seulement le logbook. Puis F11 pour le plein écran. Il doit être ouvert via le serveur (les boutons s'en chargent) et ne dépend d'aucun service en ligne.

Contenu :

- **En-tête** : indicatif de la station en très gros, concours en cours, horloge UTC.
- **Quatre compteurs** : « QSO » (total), « QSO / H » (dernière heure glissante), « STATIONS » (indicatifs uniques), « ODX (KM) » avec l'indicatif du meilleur DX.
- **Flux central DERNIERS QSO — LOG COMMUN** : les 25 derniers QSO, avec un flash sur chaque nouveau et le rythme instantané (« ~N/h sur 10 min »).
- **Colonne de droite** : **📊 PAR BANDE** (barres), **🎙 PAR MODE** et **👤 PAR OPÉRATEUR** (pastilles, jusqu'à ~40 en radioclub) — et, si des créneaux sont déclarés (voir planning ci-dessous), un bloc **ROULEMENT** qui montre qui est censé être au poste.

L'affichage se rafraîchit toutes les 3 secondes, suit le thème jour/nuit de la page principale, et montre l'intégralité du log commun — sur une expédition, le mur affiche tout, sans dépendre du concours sélectionné. Les colonnes du flux se personnalisent dans CONFIG (« ÉCRAN MURAL — CHAMPS À AFFICHER ») : Heure, Drapeau, Pays, Prénom, Bande, Fréquence, Mode, Report (RST), Opérateur — « L'indicatif est toujours affiché. Le prénom n'apparaît que pour les indicatifs déjà consultés via QRZ. »

### Le planning de roulement des opérateurs

Dans CONFIG, carte **2. OPÉRATEURS**, la section **PLANNING (roulement des opérateurs)** permet de déclarer qui est censé être au poste et à quelle heure (opérateur, créneau début/fin, mode optionnel, note libre type « pile-up EU ») — affiché sur l'écran mural pour que toute l'équipe sache qui prend la suite. Purement informatif : aucun verrou, un opérateur peut toujours logguer en dehors de son créneau déclaré.

### Le mode RADIOCLUB

Le nombre d'opérateurs dépend du mode d'utilisation choisi :

| Mode d'utilisation | Opérateurs maximum |
|---|---|
| LOGBOOK SIMPLE | 1 (pas de multi-op) |
| CONCOURS / EXPÉDITION / **🏛️ RADIOCLUB — plusieurs postes radio, opérateurs qui se relaient** | 40 |

L'ancienne limite à 5 opérateurs en CONCOURS/EXPÉDITION a été supprimée : ce n'était pas une contrainte technique (juste un alignement historique sur les 2 emplacements MOpe1/MOpe2 de l'export EDI), et des effectifs réels — DXpédition à 10 opérateurs, équipe de 9 en contest IOTA — s'y heurtaient sans recours. Tous les modes multi-opérateur partagent donc désormais le même plafond de 40. Au-delà des 2 emplacements MOpe1/MOpe2 nommés dans l'en-tête EDI, la liste complète des opérateurs est de toute façon rappelée dans les Remarks, que vous soyez 6 ou 30.

Chaque opérateur a sa couleur dans le logbook et l'écran mural. Le mode RADIOCLUB ajoute la section **POSTES RADIO** (jusqu'à 20) : « Les positions physiques du club (ex. HF1, VHF, Salle jeunes) — repère informatif affiché à la saisie QSO. » Idéal pour savoir qui logge depuis quel poste un jour d'activité du club.

### Synchro LAN directe : deux installations LogX qui se trouvent toutes seules

À ne pas confondre avec « Le log partagé en WiFi » ci-dessus (un seul serveur, les autres postes sont de simples navigateurs) : la **SYNCHRO LAN DIRECTE** (CONFIG carte **8. MULTI-POSTE & CLOUD SYNC**) s'adresse au cas où **plusieurs installations LogX AI distinctes** (chacune son propre serveur, ex. deux PC portables amenés séparément) tournent sur le même réseau local. Une fois activée, les postes se découvrent automatiquement et échangent leurs QSO directement — sans dossier partagé, sans rien saisir. Un poste voisin apparaît en 15 à 25 secondes (le temps d'un cycle de découverte). Indépendant du Cloud Sync ci-dessous : vous pouvez activer l'un, l'autre, ou les deux à la fois.

Réglages : **SYNCHRO LAN** (Désactivée / Activée), la liste des **POSTES DÉTECTÉS**, et un **JETON D'ÉQUIPE** optionnel (vide = ouvert à tout le réseau local ; réglé, seuls les postes qui le connaissent sont acceptés dans l'échange — utile sur un WiFi partagé avec des visiteurs, par exemple un radioclub ouvert au public).

### Cloud Sync : relier des sites distants par un dossier synchronisé

Le WiFi partagé couvre un même lieu ; pour combiner les QSO avec un **autre** poste distant, CONFIG carte **8. MULTI-POSTE & CLOUD SYNC**, section **CLOUD SYNC (multi-poste, via un dossier partagé Dropbox/Synology…)**. Le principe : chaque poste pointe vers le **même** dossier déjà synchronisé par votre outil habituel (Synology Drive, Dropbox, OneDrive…) et voit les QSO des autres — aucun compte à créer, aucun service LogX en ligne. À ne pas confondre avec la SAUVEGARDE, qui fait des instantanés à sens unique.

Réglages : **MODE** (« Désactivé », « Synchronisation complète (lit + écrit) », ou « Envoi seul (écrit, ne récupère rien) » pour un poste isolé qui alimente sans rien récupérer), **DOSSIER PARTAGÉ** (vide = même dossier que la sauvegarde ; il doit être identique sur tous les postes ; conseil de l'interface : réglez ce dossier en « toujours conserver sur cet appareil » dans votre outil de synchronisation, pour éviter les fichiers-placeholder téléchargés à la demande), **INTERVALLE (min)** (1 à 60, 3 par défaut), **JETON D'ÉQUIPE** (optionnel — vide = fichiers non signés ; une fois réglé, identique sur tous les postes de l'équipe, les fichiers échangés sont signés et vérifiés en HMAC, pour qu'un tiers ayant accès au dossier partagé ne puisse pas en falsifier le contenu), et un bouton **SYNCHRONISER MAINTENANT** pour forcer un passage.

### MySQL partagé : la même chose, plus rapide, pour un radioclub

Juste en dessous dans la même carte, la section **expert** **MYSQL PARTAGÉ (radio-club, quasi temps réel)** (`concours/logx_mysql_sync.py`) offre la même idée que Cloud Sync ci-dessus, mais via une vraie base MySQL/MariaDB partagée plutôt qu'un dossier de fichiers : synchronisation toutes les 30 secondes (contre 1-60 min pour Cloud Sync) et sans les limites d'un dossier cloud (fichiers-placeholder, latence de propagation). Pensé pour un radioclub (plusieurs opérateurs, un log de concours partagé), mais fonctionne aussi bien pour deux postes d'un même radioamateur. Nécessite le paquet Python optionnel `pymysql` et un serveur MySQL/MariaDB déjà en place — la table est créée automatiquement au premier essai.

Réglages : **MODE** (« Désactivé » par défaut, « Synchronisation complète (lit + écrit) », « Envoi seul »), **ADRESSE DU SERVEUR**, **PORT** (3306 par défaut), **UTILISATEUR**, **MOT DE PASSE**, **BASE DE DONNÉES** (identique sur tous les postes). Deux boutons : **Tester la connexion** et **SYNCHRONISER MAINTENANT**.

### SO2R : un seul opérateur, deux radios

Le SO2R (`concours/logx_so2r.py`) n'est pas du multi-poste — c'est un seul opérateur qui appelle CQ sur une bande pendant qu'il cherche des multiplicateurs sur l'autre, ce qui sépare un score honorable d'un score de podium en HF mono-opérateur. Réglages dans CONFIG, carte **5. RADIO (PILOTAGE CAT)**, section **expert** **SO2R — DEUXIÈME RADIO**.

Ce que fait réellement le logiciel : la commutation physique — quelle radio émet, ce qu'on entend dans quelle oreille, où part le manipulateur — se fait dans un **boîtier matériel** (microHAM MK2R, YCCC SO2R Box, EA4TX ARS…) via le protocole **OTRSP**, qu'ils comprennent tous. LogX AI ne fait que DIRE au boîtier quoi commuter, et suit l'état de FOCUS (quelle radio est en émission) côté serveur pour que toutes les pages ouvertes (band map compris) le voient. Sans boîtier OTRSP, la bascule reste logicielle et vous rebranchez le casque à la main.

Réglages : **RADIO 2** (Activée/Désactivée), **MODE DE PILOTAGE** (Natif série, ou **OmniRig** — recommandé pour la radio 2 tant qu'aucun boîtier OTRSP n'impose le CAT natif double, car le CAT série ne peut piloter qu'une radio à la fois par connexion), marque/port/vitesse en natif ou numéro de Rig en OmniRig, **PÉRIPHÉRIQUE VOCAL RADIO 2** (le keyer vocal peut sortir sur une interface audio différente pour chaque radio), et **BOÎTIER OTRSP** (port série, écoute Stéréo — une oreille sur chaque radio — ou Mono qui suit l'émission), avec un bouton **Tester le boîtier**.

Côté logbook, la bascule entre les deux radios se fait au clavier par **Ctrl+Espace** ; le QSY, les macros et le manipulateur visent alors la radio qui a l'émission. Un second panneau décodeur CW peut tourner en parallèle du premier, propre à l'audio de la radio 2, visible dès qu'une radio 2 est déclarée. Ce que le SO2R ne fait PAS (encore) : le « dueling CQ » automatique, les scénarios de commutation avancés du boîtier, et un second band map à l'écran — ces fondations restent à construire au-dessus.

### Cohabiter avec N1MM ou DXLog

Si une partie de l'équipe logge sous N1MM+ ou DXLog, la section **RÉSEAU ADIF (N1MM / DXLog / loggers tiers)** (même carte 8) fait dialoguer les deux mondes en temps réel via le format de diffusion réseau de N1MM (UDP, port 12060 par défaut). Quatre modes : « Désactivé », « Réception seule (importer leurs QSO) », « Émission seule (leur envoyer nos QSO) », « Réception + émission » ; le champ **IP CIBLE (émission)** vise par défaut tout le réseau local, ou une IP précise.

L'interface affiche la marche à suivre côté logiciels tiers : dans N1MM, « Config → Config Ports → Broadcast Data → cocher « Contact », IP de ce PC, port 12060 » ; dans DXLog, « Options → Broadcast → QSOs (format « N1MM-like ») ». Les QSO reçus passent par la même déduplication que la saisie manuelle (pas de doublons), et chaque QSO saisi dans LogX est rediffusé aux autres loggers.

---
