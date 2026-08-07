# Configurer sa station : le hub de catégories

La page **⚙ CONFIG** rassemble tout le paramétrage de LogX AI en un seul écran : un « hub » de 15 cartes cliquables, regroupées en 7 sections thématiques. Vous ouvrez les cartes dans l'ordre que vous voulez, vous ne remplissez que ce qui vous concerne, et des badges d'état vous montrent d'un coup d'œil ce qui est prêt, incomplet ou simplement laissé de côté — la grande majorité des catégories étant optionnelles.

### 5.1 Vue d'ensemble de la page

En haut de page, vous retrouvez :

- le bouton **💾 SAUVEGARDER** : enregistrement immédiat et « permissif » — il n'exige rien, vous pouvez sauvegarder une configuration à moitié remplie et y revenir plus tard. Un message **✅ ENREGISTRÉ** s'affiche brièvement en confirmation ;
- le bouton **🎚 EXPERT** / **🎚 DÉBUTANT** : en mode débutant, les champs avancés sont masqués pour alléger l'écran. À la première visite, si aucun indicatif n'est encore configuré, la page démarre automatiquement en mode débutant ;
- le bouton de thème **☀️** / **🌙** (jour/nuit), synchronisé entre tous les onglets ouverts du logiciel ;
- la barre de navigation vers les autres pages : **📋 LOGBOOK**, **🗺️ CARTE IA**, **📶 PROPAG**, **🎯 CHASSE**, **🇫🇷 Cartes**, **📅 CALENDRIER**, **📡 WEBSDR**, avec le nom du concours actif rappelé à droite.

Juste en dessous, la barre **MODE D'UTILISATION** conditionne toute la suite : **📋 LOGBOOK SIMPLE** (chasse DX, trafic courant, sans concours), **🏆 CONCOURS** (le mode par défaut), **📡 EXPÉDITION / PORTABLE** (pile-up, multi-poste) ou **🏛️ RADIOCLUB** (plusieurs postes, jusqu'à 40 opérateurs). Une note contextuelle explique les conséquences du mode choisi. Deux effets à connaître : passer en EXPÉDITION pré-coche la saisie simplifiée, et passer en LOGBOOK SIMPLE décoche toutes les bandes et tous les modes (vous repartez d'une page blanche à régler librement à l'étape FILTRES). En modes SIMPLE et EXPÉDITION, le choix d'un concours est facultatif.

En tête du hub, le bouton **📊 Résumé ▸** ouvre le récapitulatif **📊 RÉSUMÉ DE LA SESSION** : l'état de votre configuration en une page, avec en mode expert la zone **PROMPT SYSTÈME GÉNÉRÉ** (le contexte que l'assistant IA recevra), les boutons **📋 COPIER LE PROMPT** et **💾 SAUVEGARDER CONFIG**, et deux raccourcis : **🚀 COMMENCER À LOGGER** et **🗺️ Ouvrir la carte IA**. Tout en bas du hub, le bouton **🚀 TOUT EST BON — LOGGER** effectue une sauvegarde stricte (voir §5.8) puis vous emmène directement dans le logbook.

Chaque carte ouvre une fenêtre de réglages avec deux boutons : **💾 Enregistrer** (sauvegarde et ferme) et **✕ Fermer** (ferme sans enregistrer, les badges sont alors recalculés).

### 5.2 Les 15 cartes et leurs badges

| Section | Carte | Ce qu'on y règle |
|---|---|---|
| **MA STATION** | **📛 1. Identité** | Indicatif, locator, antennes... |
| | **🧑‍🤝‍🧑 2. Opérateurs** | Multi-op, responsable log |
| **CONCOURS** | **🏆 3. Sélection** | Le concours choisi (ou « Aucun concours choisi » / « Non requis dans ce mode ») |
| | **📅 4. Dates & filtres** | Dates, bandes, modes |
| **MATÉRIEL** | **📻 5. Radio (CAT)** | Natif / TCI / rigctld |
| | **🔋 6. Amplificateur** | Pilotage ampli linéaire |
| | **🧭 7. Rotor** | Pointage d'antenne |
| **RÉSEAU & SAUVEGARDE** | **☁️ 8. Multi-poste & Cloud** | Cloud Sync, réseau ADIF |
| | **💾 9. Sauvegarde auto** | Dossier, intervalle |
| **PROPAGATION & ALERTES** | **📡 10. Sources** | Cluster, RBN, ON4KST... |
| | **🔔 11. Alertes** | DX, spotter, règles perso |
| **APRÈS LE CONCOURS** | **📮 12. QSL & diplômes** | QRZ, eQSL, LoTW, ClubLog... |
| | **🏆 13. Scoreboard & soumission** | Score en direct, envoi du log |
| **SPÉCIAL** | **🏝️ 14. Expédition / Portable** | POTA, SOTA, IOTA, WWFF... |
| | **🤖 15. Assistant IA** | Fournisseur, clé API |

Chaque carte porte un badge d'état :

| Badge | Signification |
|---|---|
| ✅ | Catégorie correctement configurée (ex. Identité : indicatif + locator valide ; Radio/Ampli/Rotor : pilotage « Activé ») |
| ⚠️ | Catégorie remplie mais invalide ou incomplète (ex. indicatif saisi mais locator manquant ou mal formé) |
| ○ | Catégorie non configurée — souvent parfaitement normal, la plupart sont optionnelles |

Quelques particularités : la carte **📡 10. Sources** reste toujours en ○ (elle contient de nombreux interrupteurs indépendants, sans « état unique ») ; **🏆 13. Scoreboard & soumission** aussi (purement optionnelle) ; **🏆 3. Sélection** passe en ✅ dès qu'un concours est choisi *ou* que le mode d'utilisation n'en exige pas ; **📅 4. Dates & filtres** est toujours ✅ en mode simple ; **📮 12. QSL & diplômes** affiche ✅ par défaut, même sans aucun identifiant saisi (elle ne passe en ⚠️ que si CLUB LOG LIVE STREAM est activé avec des identifiants ClubLog incomplets) ; **🏝️ 14. Expédition** n'est évaluée qu'en mode expédition (✅ si un programme est choisi, ⚠️ sinon).

### 5.3 Le détail des réglages, section par section

#### MA STATION

**📛 1. IDENTITÉ DE LA STATION** — Le champ **INDICATIF** est le point de départ : il pré-remplit automatiquement l'indicatif concours, l'opérateur OP1 et le pays. En mode simple, les suffixes /P, /M, /MM, /AM et les préfixes de pays (ex. EA/F4GLD) sont acceptés. **INDICATIF CONCOURS (si différent)** est masqué en mode LOGBOOK SIMPLE et visible dans les trois autres modes (concours, expédition, radioclub). Le **LOCATOR MAIDENHEAD** se saisit à la main ou via le bouton **📍 Sur la carte** (voir §5.5), avec validation en direct du format. Suivent **VILLE / QTH**, puis en mode expert : **ALTITUDE (m)**, **NOM RESPONSABLE LOG**, **INDICATIF RESPONSABLE**, **CLUB / ASSOCIATION**, **CODE POSTAL**, **EMAIL RESPONSABLE** et **SECTION CONCOURS** (SOMB/SOSB/MOMB/MOSB, repris dans l'export EDI). La partie **STATION RADIO** regroupe **PUISSANCE (WATTS)**, **CLASSE PUISSANCE** (QRP, QRP 10W, QRP 15W, LP, HP), **RECORD DX (auto)** (calculé depuis votre log, aucune saisie), **LOG EXTERNE (PONT RÉSEAU)** en mode expert (Net-TEST THF, N1MM Logger+, Log4OM, HamRS, VQLog), **TRANSCEIVER** et **PAYS (code 3 lettres)** (déduit de l'indicatif). La partie **ANTENNES** décrit vos aériens **HF**, **144 MHz**, **432 MHz** et **UHF/SHF**.

**🧑‍🤝‍🧑 2. OPÉRATEURS** — Un tableau POSTE / INDICATIF / PRÉNOM, avec OP1 fixe et les boutons **+ Ajouter un opérateur** / **－ Retirer le dernier**. Le plafond dépend du mode : 1 opérateur en simple, 5 en concours ou expédition, 40 en radioclub. En mode radioclub uniquement, la section **POSTES RADIO** décrit les positions physiques du club (**+ Ajouter un poste** / **－ Retirer le dernier**).

#### CONCOURS

**🏆 3. SÉLECTION DU CONCOURS** est traitée en détail au §5.6.

**📅 4. DATES & BANDES/MODES** — La partie **DATES DU CONCOURS (EXPORT EDI)** contient **DATE DÉBUT (auto ou manuel)**, **DATE FIN** et **HEURE FIN UTC** (qui alimente le compte à rebours du logbook). **MODES** : SSB (activé par défaut), CW, FT8, FT4, JS8, RTTY, PSK, AM, FM, D-STAR. **OPTIONS SPÉCIALES** : QRP, IOTA, SOTA, POTA, PORTABLE /P, MOBILE /M, BEACON, EME, Meteor Scatter, NO-DIGI. Les bandes couvrent tout le spectre : **BANDES VLF / HF** (VLF, 1.8 à 28 MHz, plus le 40 MHz/8 m) et **BANDES VHF / UHF / SHF** (50, 70, 144 et 220 MHz ; 432 MHz à 2.4 GHz ; 3.4 à 47 GHz ; **QO-100** et **Autres SAT**). Le dépliant **🛰️ Satellite actif & liens de suivi** permet de noter le **SATELLITE ACTIF (repère informatif)** (QO-100, ISS, SO-50, AO-91, RS-44…) avec des liens vers AMSAT, Heavens-Above, N2YO et Gpredict.

#### MATÉRIEL

**📻 5. RADIO (PILOTAGE CAT)** — Activez le **PILOTAGE RADIO** puis choisissez le **MODE DE PILOTAGE** : **Natif (recommandé — pas de logiciel externe)**, **TCI (postes SDR — SunSDR/ExpertSDR3 et compatibles)** ou **Hamlib rigctld (avancé — autres marques)**. Le dépliant **📖 Quel mode choisir pour ma radio ?** vous guide : CI-V pour Icom et Xiegu, protocole ASCII pour Yaesu/Kenwood/Elecraft, TCI pour les SDR, rigctld pour les plus de 200 modèles couverts par Hamlib. En natif : **MARQUE** (Icom, Yaesu, Kenwood, Elecraft, Xiegu), **MODÈLE**, **PORT SÉRIE** avec **🔄 Rafraîchir la liste**, **VITESSE (bauds)** et le bouton **🔌 Tester / auto-détecter**. En TCI : **ADRESSE TCI** et **PORT TCI** (50001 par défaut, 40001 pour ExpertSDR2). En rigctld : **ADRESSE RIGCTLD** et **PORT RIGCTLD** (4532). La section **💻 WSJT-X (FT8/FT4 — auto-log)** enregistre automatiquement vos QSO numériques (**AUTO-LOG WSJT-X**, **PORT UDP WSJT-X**, 2237 par défaut). Enfin, la section **🎙️ KEYER VOCAL (phonie — indicatif dit automatiquement)** fait annoncer votre indicatif par une voix de synthèse entièrement hors-ligne, avec passage en émission automatique : choisissez le **PÉRIPHÉRIQUE DE SORTIE** — un câble audio virtuel relié à la radio, « PAS tes enceintes » —, la **VOIX**, la **VITESSE (mots/min)**, et validez avec **🔊 Tester (indicatif fictif)**. Le keyer vocal nécessite que le pilotage radio soit actif.

Le **manipulateur WinKeyer (K1EL)** — section dédiée dans la carte Radio — est la solution complète : branché sur son propre port série, il prend la main sur l'envoi CW **quelle que soit la marque de radio**, y compris Icom et Yaesu qui n'ont aucune manipulation native. La vitesse se règle dans LogX AI et non sur la radio. Le bouton **🔌 Tester le WinKeyer** ouvre une session avec le boîtier et affiche la version de son micrologiciel : c'est la seule preuve qu'un manipulateur est bien au bout du câble, un simple adaptateur USB répondrait sinon « port ouvert » sans jamais manipuler. Le WinKeyer a son propre processeur, donc une cadence qui ne dépend pas du trafic CAT — c'est pourquoi N1MM, Win-Test et DXLog le recommandent tous.

La **manipulation CW en mode Natif** fonctionne pour **Kenwood et Elecraft** (commande `KY` : le texte part au keyer interne de la radio, à la vitesse réglée sur le poste). Elle reste indisponible pour **Icom** — le protocole CI-V ne publie aucune commande d'envoi de texte CW — et pour **Yaesu**, dont la commande équivalente n'a pas la même signification selon les modèles : l'envoyer à l'aveugle mettrait n'importe quoi sur l'air. Dans ces deux cas, le message vous indique d'utiliser rigctld ou TCI, qui savent manipuler sur toute la gamme.

Les **messages enregistrés avec votre propre voix** (panneau MESSAGES VOCAUX du LOGBOOK, §6.4) empruntent exactement le même chemin : le serveur lève le PTT, joue le message par le périphérique de sortie choisi ci-dessus, puis relâche le PTT en vérifiant qu'il est bien retombé. Ils sont **enregistrés sur le serveur, pas dans le navigateur** : vous les retrouvez donc à l'identique depuis n'importe quel poste du réseau, et ils survivent au vidage du cache. Si vous aviez déjà enregistré des messages dans une version précédente, ils sont repris automatiquement au premier lancement.

La section **🎚️ SO2R — DEUXIÈME RADIO** ne concerne que les stations à **deux radios**, où l'on appelle CQ sur une bande pendant qu'on cherche des multiplicateurs sur l'autre. Déclarez la seconde radio (marque, port, vitesse) : le QSY, les macros et le manipulateur visent alors **la radio qui a l'émission**, et la bascule se fait au clavier par **Ctrl+Espace**. Un indicateur `🎚 TX R1` apparaît en tête du band map — uniquement si une seconde radio est déclarée.

La commutation **réelle** (quelle radio émet, ce que vous entendez dans quelle oreille) se fait dans un **boîtier matériel** : aucun logiciel ne route de l'audio à la place d'un relais. LogX AI lui dit quoi commuter via le protocole **OTRSP**, que comprennent les boîtiers microHAM, YCCC et EA4TX. En écoute **stéréo** — le mode de travail habituel — vous gardez une oreille sur la radio qui appelle pendant que vous cherchez de l'autre. Sans boîtier, la bascule reste logicielle : le pilotage suit la bonne radio, mais c'est à vous de rebrancher le casque.

Ce qui **n'est pas** fait : le « dueling CQ » automatique, les scénarios de commutation avancés et le second band map à l'écran.

La section **📡 TRANSVERTERS (hyperfréquences)** ne concerne que le trafic au-dessus de 1296 MHz. Sur ces bandes, la radio n'émet pas directement : un transverter convertit une bande intermédiaire (**FI**, généralement 144 ou 432 MHz) vers la bande réelle. La radio affiche donc 144,100 MHz pendant que vous trafiquez à 1296,100 — et sans cette déclaration, la bande déduite, le QSO enregistré, le filtre du band map, le QSY au clic sur un spot et le fichier EDI seraient tous faux **au même moment, sans le moindre message d'erreur**. Déclarez une ligne par transverter : **FI (radio)**, **BANDE RÉELLE**, et éventuellement l'**OSCILLATEUR** si votre montage ne fait pas correspondre les fréquences nominales (laissé vide, il se déduit : un 144 → 1296 donne 1152 MHz). Un seul transverter par bande FI peut être actif à la fois — deux montages sur la même FI rendraient la fréquence lue ambiguë (144,100 signifierait 1296,100 *ou* 2320,100), et la sauvegarde est refusée dans ce cas. Vous pouvez en revanche conserver la configuration de plusieurs transverters et n'en activer qu'un, sans avoir à la ressaisir à chaque changement de bande.

**🔋 6. AMPLIFICATEUR HF** — **PILOTAGE AMPLI**, **MARQUE** (**Elecraft (KPA500 / KPA1500)**, **Icom (IC-PW2 / PW-1, CI-V)**, **SPE / Expert (1.3K-FA / 1.5K-FA / 2K-FA)**), **PORT SÉRIE** (indépendant de celui de la radio) avec **🔄 Rafraîchir la liste**, **VITESSE (bauds)** (« 9600 à 38400 selon marque »), **ADRESSE CI-V** (Icom uniquement, AA en sortie d'usine) et **🔌 Tester la connexion**. Une fois configuré, puissance, ROS et défauts de l'ampli s'affichent dans le logbook.

**🧭 7. ROTOR D'ANTENNE** — Le pilotage passe par le logiciel rotctld (Hamlib), qui doit tourner sur votre machine : sans lui, l'option n'a aucun effet (**PILOTAGE ROTOR** est d'ailleurs « Désactivé par défaut »). Renseignez **ADRESSE ROTCTLD** et **PORT ROTCTLD** (4533).

#### RÉSEAU & SAUVEGARDE

**☁️ 8. MULTI-POSTE & CLOUD SYNC** — Deux mécanismes distincts. Le **🌐 RÉSEAU ADIF (N1MM / DXLog / loggers tiers)** échange les QSO en direct avec d'autres logiciels de log sur le réseau local : **MODE** (Désactivé, **Réception seule (importer leurs QSO)**, **Émission seule (leur envoyer nos QSO)**, **Réception + émission**), **PORT UDP** (12060) et **IP CIBLE (émission)**. Le **☁️ CLOUD SYNC (multi-poste, sans compte ni service en ligne)** synchronise plusieurs postes LogX AI via un simple **DOSSIER PARTAGÉ** (Dropbox, Drive, NAS… le même chemin sur tous les postes ; pensez à régler le dossier en « toujours conserver sur cet appareil »), avec **MODE** (**Synchronisation complète (lit + écrit)** ou **Envoi seul (écrit, ne récupère rien)**), **INTERVALLE (min)** et le bouton **☁️ SYNCHRONISER MAINTENANT**. Ne confondez pas avec la sauvegarde : ici les QSO des différents postes se combinent réellement en un seul log.

**💾 9. SAUVEGARDE AUTOMATIQUE** — **DOSSIER DE SAUVEGARDE** (« Copie horodatée (.db + .json + ADIF) ; vide = désactivé ») et **SAUVEGARDE — INTERVALLE (min)** (de 5 à 120 minutes, 15 par défaut).

#### PROPAGATION & ALERTES

**📡 10. SOURCES DE PROPAGATION** — 13 interrupteurs indépendants :

| Source | Par défaut |
|---|---|
| **Cluster F5LEN**, **DXSummit**, **DXWatch**, **Tropo F5LEN**, **DXMaps**, **HamQTH spots (VHF)**, **HamSpirit (VHF)**, **Telnet DX Spider (HF)** | Activés |
| **ON4KST Chat** | Activé |
| **VOACAP (HF)**, **PSK Reporter**, **Cycle solaire**, **NOAA K-index** | Désactivés |

La section **COMPTE ON4KST CHAT (optionnel)** accueille votre **INDICATIF ON4KST** et **MOT DE PASSE ON4KST** (« Stocké en local uniquement — jamais transmis à l'IA »). L'option **RBN CW (où mon signal est entendu)** est activée par défaut. Ces sources sont des services bénévoles tiers : leur disponibilité ne dépend pas de LogX AI.

**🔔 11. ALERTES PERSONNALISÉES** — Choisissez les **MODES DE PROPAGATION À SURVEILLER** : Troposphérique, Sporadique-E et F2 (ionosphérique) activés par défaut ; Aurore, Meteor Scatter, EME et Ducting maritime au choix. Les **PARAMÈTRES D'ALERTE** règlent **DISTANCE ALERTE DX (KM) — repli** (1200 — c'est un seuil de repli, le logiciel l'ajuste déjà automatiquement par bande), **DISTANCE PROBABLE SPOTTER (KM) — repli** (600), **SON DES ALERTES**, **VOLUME ALERTES (%)**, **RAFRAÎCHISSEMENT AUTO (MIN)**, **PRIORITÉ PRINCIPALE** (Distance (pts/km), Département manquant, DXCC manquant ou Zone manquante) et **FILTRE PRÉFIXE SPOTS**. La zone **🔔 RÈGLES D'ALERTE PERSONNALISÉES** vous permet de créer vos propres déclencheurs — en plus des alertes toujours actives (nouveau multiplicateur, mention de votre indicatif sur ON4KST) : **NOM DE LA RÈGLE**, **PRÉFIXE INDICATIF**, **CONTINENT**, **ZONE CQ**, **BANDE (MHz)**, **STATUT** (Indifférent / Nouveau multiplicateur / Déjà travaillé), **COMMENTAIRE DE SPOT CONTIENT**, puis **➕ AJOUTER LA RÈGLE**. Chaque règle peut être activée ou désactivée individuellement ; elles sont évaluées par le serveur LogX AI lui-même, pas seulement par la page.

#### APRÈS LE CONCOURS

**📮 12. QSL & DIPLÔMES** — Le **🌐 COMPTE QRZ.com** (**IDENTIFIANT QRZ**, **MOT DE PASSE QRZ**) enrichit vos QSO ; le mot de passe est « Stocké côté serveur uniquement — jamais renvoyé au navigateur ni à l'IA ». Limite honnête : les informations détaillées (nom, adresse…) exigent un abonnement XML payant chez QRZ ; sans abonnement, vous obtenez au moins le pays. La partie **📮 QSL & DIPLÔMES (services en ligne)** regroupe les identifiants **eQSL** (envoi ADIF), **LoTW** (« Import des confirmations (pas d'upload : garde TQSL pour publier) » — LogX AI ne remplace pas TQSL), **ClubLog** (email, indicatif, mot de passe, clé API), **QRZCQ** (indicatif, clé API) et **HRDLog** (indicatif, code d'upload — envoi QSO par QSO, qui peut être lent). Les boutons d'action correspondants se trouvent dans le logbook, rubrique **🏅 DIPLÔMES**.

**🏆 13. SCOREBOARD & SOUMISSION** — **SCOREBOARD EN DIRECT** (« Activé — publier le score ») envoie périodiquement votre score au site contestonlinescore.com (**SCOREBOARD — INTERVALLE (min)**, 5 par défaut). La partie **SOUMISSION DU LOG** mémorise l'**URL SOUMISSION LOG** et le **DÉLAI SOUMISSION** (purement informatif : c'est un pense-bête, pas un envoi automatique).

#### SPÉCIAL

**🏝️ 14. EXPÉDITION / PORTABLE** — La section **🏕️ TRAFIC EN PORTABLE (POTA / SOTA / IOTA / WWFF / ARLHS / WCA)** transforme LogX AI en journal de trafic portable :

| **PROGRAMME** | Minimum de QSO |
|---|---|
| **POTA — Parks on the Air** | 10 |
| **SOTA — Summits on the Air** | 4 |
| **IOTA — Islands on the Air** | 1 |
| **WWFF — Flora & Fauna** | 44 |
| **ARLHS — Lighthouses** | 2 |
| **WCA — World Castles Award** | 50 |

Le champ **MA RÉFÉRENCE** propose autocomplétion et validation du format (« POTA : XX-NNNN · SOTA : XX/RR-NNN · IOTA : CC-NNN · WWFF : XXFF-NNNN · ARLHS : XXX-NNN · WCA : X-NNNNN »). Le bloc **🗺️ RÉFÉRENCES À PROXIMITÉ** (**🔍 Chercher autour de moi**, rayon 60 km par défaut) liste les références proches calculées depuis votre locator, sur la base embarquée du logiciel — aucun service tiers n'est consulté. Limite : le message **⚠️ Non disponible pour ce programme** apparaît quand la base ne contient pas de coordonnées GPS, ce qui est le cas du WCA. Pendant la sortie, le logbook affiche votre avancement (X QSO sur le minimum requis), détecte les liaisons Park-to-Park / Summit-to-Summit, et l'export ADIF inclut les champs officiels du programme. La section **🏝️ MODE EXPÉDITION** ajoute : **MODE EXPÉDITION** (« Activé — juste indicatif + RST envoyé/reçu » : saisie ultra-rapide pour le pile-up), **CLUB LOG LIVE STREAM** (« Activé — pousser chaque QSO en temps réel », nécessite vos identifiants ClubLog complets), **AUTO-SPOT DX CLUSTER** (ajoute un bouton **📡 SELF-SPOT** dans le logbook — attention : « ⚠️ Interdit par certains règlements en single-op »), **NŒUD CLUSTER (host : port)** (dxc.ve7cc.net:7300 par défaut), le lien **🖥️ OUVRIR L'ÉCRAN MURAL** (grand écran d'affichage des derniers QSO, utilisable dans tous les modes, avec **ÉCRAN MURAL — CHAMPS À AFFICHER** : Heure, 🏴 Drapeau, Pays, Prénom, Bande, Fréquence, Mode, Report (RST), Opérateur — l'indicatif est toujours affiché) et **📱 CONNECTER UN TÉLÉPHONE / TABLETTE** (adresses du réseau local détectées automatiquement, installation en application via « Ajouter à l'écran d'accueil »).

**🤖 15. ASSISTANT IA** — Choisissez votre **FOURNISSEUR** parmi six : **Claude / Anthropic**, **ChatGPT / OpenAI**, **Gemini / Google**, **Mistral AI / France**, **Grok / xAI**, **DeepSeek** ; puis le **MODÈLE** et votre **CLÉ API** (« 🔒 Stockée localement par fournisseur — jamais partagée » : une clé est mémorisée par fournisseur et restaurée quand vous rebasculez). Point important : sans clé API, tout le logiciel fonctionne normalement — seul le copilote IA est indisponible. La clé s'obtient (souvent moyennant paiement à l'usage) directement chez le fournisseur choisi.

### 5.4 Les profils nommés

La barre **PROFIL** en haut de page permet de mémoriser plusieurs configurations complètes — par exemple « F6KQJ RPH 2026 », « Club 144 » et « Home HF » — et de basculer de l'une à l'autre en deux clics. **💾 Sauvegarder** demande un nom puis capture l'intégralité du formulaire (confirmation **✅ Profil "X" sauvegardé.**) ; **📂 Charger** réapplique tout d'un coup ; **🗑️ Supprimer** demande confirmation. Les profils sont triés alphabétiquement et stockés uniquement dans le navigateur de ce poste : ils ne sont ni synchronisés ni envoyés nulle part — pensez-y si vous changez d'ordinateur.

### 5.5 Le sélecteur de locator sur carte

Si vous ne connaissez pas votre locator Maidenhead, le bouton **📍 Sur la carte** (carte Identité) ouvre l'overlay **📍 Locator sur la carte** : cliquez sur votre emplacement et le locator 6 caractères s'affiche instantanément — le calcul est fait localement, sans aucun service externe. Seul l'affichage du fond de carte (OpenStreetMap) nécessite Internet : hors connexion, un message vous invite à saisir le locator à la main, et une bannière **⚠️ Tuiles de carte indisponibles (openstreetmap.org bloqué ?)** signale le cas où seules les tuiles échouent. Pour vous repérer : le champ « Ville / adresse… » avec **🔍 Chercher** (géocodage OpenStreetMap) ou **🛰️ Ma position** (géolocalisation du navigateur). **✓ Utiliser** reporte le locator dans le formulaire et, si le champ VILLE est vide, tente de le remplir automatiquement. Bonus pratique : la barre **📏 Comparer à un locator distant :** calcule distance en km, azimut en degrés et direction cardinale vers n'importe quel locator, avec le tracé sur la carte — les mêmes formules que celles du logbook. À la saisie manuelle, le champ **LOCATOR MAIDENHEAD** est validé en direct : « 📍 Locator XXnnXX détecté — coordonnées calculées automatiquement » ou « ⚠️ Locator invalide — format attendu : 2 lettres (A-R) + 2 chiffres + 2 lettres optionnelles (A-X), ex. JN15XC ».

### 5.6 Choisir son concours

La carte **🏆 3. SÉLECTION DU CONCOURS** vous évite de configurer bandes, modes et dates à la main : choisir un concours applique automatiquement son règlement.

**Rechercher et choisir.** Le champ **🔍 Rechercher : Field Day, VHF, RPH, CQ WW…** filtre en direct sur le nom, l'organisateur, les bandes, les modes et le barème. Les concours sont groupés dans l'ordre : **REF** (marqués **⭐** et « — Calendrier 2026 officiel »), **Autre FR**, **International**, **Mondial (WA7BNM)** (issu du calendrier mondial externe WA7BNM) et **Autre**. Chaque carte de concours porte un badge de confiance : **✓ RÈGLEMENT SUIVI** (base intégrée, dates et règlement re-vérifiés chaque année), **🤖 IA + RELECTURE** (règlement extrait par l'IA puis validé par relecture humaine) ou **⚠ À CONFIRMER** (concours WA7BNM non vérifié — faites lire le règlement par l'IA avant de vous y fier). Un lien **📄 RÈGLEMENT** ouvre le texte officiel quand il est disponible. À la sélection, bandes et modes sont cochés automatiquement et les dates calculées quand la règle est connue (une bannière les affiche : « Début : … · Fin : … UTC — Modifie manuellement si besoin » ; sinon, on vous invite à les saisir). Attention : changer de concours alors qu'un autre est déjà actif réinitialise bandes, modes et dates — une confirmation explicite vous prévient que vos personnalisations seront perdues.

**Le bouton ✕ Aucun concours** vous ramène à un fonctionnement « sans concours » sans toucher aux bandes et modes déjà cochés — typiquement utile en mode EXPÉDITION/PORTABLE quand vous ne participez pas (ou plus) à un concours.

**Depuis le calendrier.** Si vous arrivez depuis la page **📅 CALENDRIER** avec un concours pré-choisi, la bannière **🧭 ASSISTANT NOUVEAU CONCOURS** affiche une check-list : concours sélectionné, station configurée (avec lien vers l'étape 1 sinon), dates calculées ou à saisir, et pour un concours WA7BNM un avertissement de contrôle du règlement officiel. Le mode d'utilisation bascule automatiquement de simple vers concours si nécessaire.

**Analyser un règlement par l'IA.** La section **🤖 ANALYSER UN RÈGLEMENT (IA)** ajoute à la base n'importe quel concours absent : collez l'URL du règlement (PDF ou HTML), un nom optionnel, puis **🤖 ANALYSER**. Après 30 à 90 secondes d'analyse, le modal **🤖 PROPOSITION IA — RELECTURE OBLIGATOIRE** s'ouvre — et son titre est à prendre au pied de la lettre : « Rien n'est enregistré tant que tu n'as pas validé. » Vous y trouvez le niveau de confiance de l'IA (HIGH/MEDIUM/LOW), une passe de vérification automatique (restrictions de participation, off-time, multiplicateurs pondérés, QTC, échange, dates, deadline), les avertissements, et chaque champ éditable (nom, organisateur, règle de date, durée, bandes, modes, échange, format de log, deadline, barème…) accompagné de sa citation extraite du règlement — ou du signal « ⚠ aucune citation source — vérifie dans le règlement ». Un aperçu **📅** montre la prochaine occurrence calculée. Validez avec **✓ J'AI RELU — ENREGISTRER LE CONCOURS** (le serveur re-vérifie la définition), ou **✕ Annuler** ; **📄 Ouvrir le règlement** garde le texte source sous les yeux. Une fois validé, le concours rejoint la base et resservira chaque année. Cette fonction nécessite une clé API (carte 15).

**Partager entre stations.** **📤 Exporter mes concours validés** télécharge vos définitions dans un fichier à transmettre à un autre utilisateur ; **📥 Importer un fichier partagé** les intègre après validation, avec un compte rendu détaillé (importés, mis à jour, déjà présents, refusés).

### 5.7 L'aide intégrée : les « ? » et l'assistant 🤖

Plus de 90 champs de la page portent une icône **?** à côté de leur libellé : un clic ouvre une bulle d'explication en français. Ces fiches sont embarquées dans le logiciel — elles fonctionnent 100 % hors-ligne, sans réseau ni clé API.

Pour les questions plus ouvertes, le bouton rond **🤖** en bas à droite ouvre le panneau **🤖 ASSISTANT CONFIGURATION**, avec six questions fréquentes cliquables (différence INDICATIF / INDICATIF CONCOURS, choix du mode d'utilisation, trouver son locator, CAT/TCI/rigctld, Cloud Sync, besoin d'une clé API) et un champ libre « Ta question… ». Son comportement dépend de votre configuration : sans clé API, il répond uniquement à partir des fiches locales (recherche par mots-clés, insensible aux accents) ; avec une clé API, votre question est envoyée au fournisseur d'IA configuré, avec pour consigne de répondre en 2 à 5 phrases maximum, dans un vocabulaire accessible, et sans jamais inventer de champ qui n'existe pas. En cas de panne réseau, il se rabat automatiquement sur les fiches locales.

### 5.8 Les garde-fous : impossible de partir avec une config bancale

LogX AI distingue deux niveaux de sauvegarde. La sauvegarde **silencieuse** (**💾 SAUVEGARDER** en en-tête, **💾 Enregistrer** dans les popups) est volontairement permissive : elle ne bloque jamais votre saisie progressive, vous pouvez enregistrer un travail en cours. La sauvegarde **explicite** (**💾 SAUVEGARDER CONFIG** du Résumé, **🚀 TOUT EST BON — LOGGER**, **🚀 COMMENCER À LOGGER**), elle, effectue une validation complète et refuse de continuer si un élément essentiel manque, avec l'alerte « ⚠️ Configuration incomplète — merci de compléter avant de continuer : » suivie de la liste précise :

| Contrôle bloquant | Condition |
|---|---|
| « INDICATIF (étape MA STATION) » | Toujours exigé |
| « LOCATOR MAIDENHEAD valide, ex. JN15XC (étape MA STATION) » | Toujours exigé (format vérifié) |
| « un CONCOURS sélectionné (étape CONCOURS) » | Seulement si le mode l'exige — pas en LOGBOOK SIMPLE ni en EXPÉDITION |
| « DATE FIN doit être postérieure ou égale à DATE DÉBUT (étape CONCOURS) » | Cohérence des dates |
| « au moins une BANDE active (étape FILTRES) » | Toujours exigé |
| « au moins un MODE actif (étape FILTRES) » | Toujours exigé |

Un contrôle supplémentaire vise le temps réel : si **CLUB LOG LIVE STREAM** est activé alors que vos identifiants ClubLog (email, indicatif, mot de passe, clé API) sont incomplets, la sauvegarde explicite est refusée avec une alerte dédiée — mieux vaut le découvrir avant le concours que pendant.

Enfin, quelques filets de sécurité s'appliquent à chaque sauvegarde : les valeurs numériques aberrantes sont ramenées dans leurs bornes (puissance, intervalles de sauvegarde, de synchronisation et de scoreboard), la liste d'opérateurs est plafonnée selon le mode (1, 5 ou 40), et la configuration est à la fois conservée dans le navigateur et transmise au serveur local. Et si la sauvegarde stricte échoue au moment de cliquer **🚀 TOUT EST BON — LOGGER**, vous restez sur la page CONFIG : le logbook ne s'ouvre jamais sur une configuration invalide.

---
