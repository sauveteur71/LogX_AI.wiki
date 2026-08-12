# Diplômes, QSL et historique à vie — le carnet permanent

Le score d'un concours s'arrête à la fin du concours ; vos diplômes, eux, se construisent sur toute une vie de trafic. LogX AI tient donc, en parallèle du log actif, un **carnet permanent** : tous vos QSO — concours en cours, concours archivés, imports d'anciens logs — sont fusionnés, dédupliqués et enrichis (pays DXCC, continent, zone CQ, département français) pour vous dire à tout instant ce qui vous manque encore. Tout ce calcul est fait localement, sans aucune connexion Internet.

### 12.1 Le modal Diplômes

**L'accès a changé depuis la création de cette page.** Dans la barre du **📋 LOGBOOK**, ouvrez le menu **☰ DÉBUT / FIN ▾** (regroupe tout ce qui encadre une session : import, stats, contrôle, exports, archivage, diplômes), section **SUIVI**, puis cliquez sur **🏅 DIPLÔMES & QSL**. La fenêtre s'ouvre et présente, de haut en bas :

| Section | Ce qu'elle affiche |
|---|---|
| **📊 CARNET PERMANENT** | Le nombre total de QSO à vie (log actif + toutes les archives) |
| **🌍 DXCC (pays)** | « X travaillés · Y confirmés » |
| **🇫🇷 Départements métropole** | « X/96 · Y conf. » avec barre de progression, plus **🏝️ Outre-mer** si vous en avez, et la liste « Départements manquants » (40 affichés au maximum) |
| **🗺️ Continents** | Les continents travaillés, avec le détail par bande (par ex. « 144 MHz : N QSO / M DXCC ») |
| **🏅 DIPLÔMES** (classiques) | Sept diplômes calculés rétroactivement sur tout le carnet : **WAZ** (40 zones CQ), **Zones ITU/RSGB** (90 zones — un découpage différent du WAZ, à ne pas confondre), **WAC** (6 continents, IARU — l'Antarctique ne compte pas), **WAS** (50 états US, ARRL — DC ne compte pas séparément ; nécessite que l'état soit renseigné, par saisie manuelle ou import LoTW/ClubLog, sinon la case reste « état non renseigné »), **DXCC Challenge** (ARRL — une case par couple entité × bande), **VUCC** (carrés QRA/Maidenhead 4 caractères, avec détail par bande) et **CQ DX Field** (champs QRA 2 caractères) |
| **🧮 WORKED MATRIX — bande × mode** | Une grille bande × CW / PHONE / DIGITAL. SSB, USB, LSB, AM et FM comptent en PHONE ; FT8, FT4, RTTY, PSK, JS8, etc. en DIGITAL. Chaque case indique les QSO travaillés et, en vert, les confirmés — c'est l'outil idéal pour repérer les cases vides à remplir pour le DXCC ou le WAS |
| **🏆 RECORDS DX** | Le tableau complet des plus grandes distances par bande (voir §12.2), directement dans le modal — plus besoin d'aller le chercher dans CONFIG |
| **📅 ACTIVITÉ** | Un petit graphique du nombre de QSO par jour sur les 21 derniers jours |
| **📮 QSL** | Le nombre de QSO confirmés, et les boutons d'envoi/synchro décrits au §12.4 |

**Travaillé ou confirmé ?** Le « travaillé » est calculé à partir de vos propres QSO. Le « confirmé » vient exclusivement des confirmations importées depuis LoTW (voir §12.4). Tant que vous n'avez jamais lancé cette synchro, tout le carnet fonctionne normalement mais les compteurs « confirmés » restent à zéro — le modal l'indique clairement : « Aucune confirmation importée — synchronise LoTW ci-dessous pour voir le “confirmé”. »

### 12.1 bis « ZONES TRAVAILLÉES » — la carte séparée de suivi géographique

Ne confondez pas le modal ci-dessus (carnet complet, tous diplômes) avec la page **ZONES TRAVAILLÉES** de la barre de navigation principale (anciennement « DÉPARTEMENTS » — renommée car son usage dépasse désormais la France). Elle affiche une vraie carte (Leaflet) + un tableau de chasse, avec un sélecteur d'**ÉCHELLE** :

- **🇫🇷 France (départements)** — le mode d'origine : grille des 96 départements métropole + Outre-mer, carte colorée, objectif « verdir toute la France » ;
- **🇪🇺 Europe**, **🌍 Un continent** (au choix) ou **🌐 Monde (tous les pays)** — le même principe de carte + tableau de chasse, mais appliqué aux pays DXCC plutôt qu'aux départements.

Chaque échelle affiche aussi un panneau « CIBLES — qui peut les donner », pour savoir quelles stations apporteraient une case encore vide.

### 12.2 Records DX par bande

LogX AI calcule votre plus grande distance travaillée **pour chaque bande**, à partir du vrai locator de chaque QSO — jamais d'une valeur déclarée à la main. Les distances invraisemblables pour la bande (locator erroné, contact EME mal étiqueté) sont filtrées automatiquement. Le record apparaît dans le RÉSUMÉ de la page CONFIG (« Record DX : X km ») et le copilote IA le connaît aussi : il en tient compte quand il évalue vos chances sur un spot lointain.

### 12.3 « New one » signalé pendant la saisie

C'est là que le carnet permanent devient un réflexe de trafic. Dès que vous tapez un indicatif dans le **📋 LOGBOOK**, le panneau « déjà contacté » interroge tout votre historique et affiche :

- 🌟 « NOUVEAU PAYS : X (jamais contacté) » — ou « X nouveau sur 144 MHz » si le pays est déjà travaillé mais pas sur cette bande ;
- 🌟 « NOUVEAU DÉPARTEMENT : 15 Cantal » ;
- votre historique complet avec cette station : « N QSO sur 144/432 MHz · 2 confirmés · dernier JJ/MM/AAAA », plus les 3 QSO les plus récents (date, bande, mode, concours, ✅ si confirmé) — ou « jamais contacté ».

Le tout porte sur votre vie entière de trafic, tous concours et archives confondus, à la manière des fiches « previous contacts » de Log4OM ou HRD.

En complément, le coach surveille les stations actuellement spottées sur le cluster : celles qui vous apporteraient un pays DXCC ou un département **jamais travaillé à vie** vous sont poussées automatiquement (8 au maximum), sans aucune action de votre part. Ne les confondez pas avec les cibles pays/départements du concours en cours, qui ne concernent que le concours actif.

### 12.4 QSL : cinq services, un clic chacun

Les identifiants se configurent une fois pour toutes dans CONFIG, popup **📮 12. QSL & DIPLÔMES**. Les boutons d'action, eux, sont dans le modal **🏅 DIPLÔMES & QSL** :

| Service | Sens | Bouton | À savoir |
|---|---|---|---|
| eQSL | Envoi du log | **⬆ eQSL** | Identifiant + mot de passe eqsl.cc, envoi du log complet en ADIF |
| ClubLog | Envoi du log | **⬆ ClubLog** | Email + indicatif + mot de passe + clé API (à créer sur clublog.org, Settings → API keys) |
| QRZCQ | Envoi du log | **⬆ QRZCQ** | Indicatif + clé API (qrzcq.com → Développeurs) |
| HRDLog | Envoi du log | **⬆ HRDLog** | Envoi QSO par QSO (le service n'accepte pas les lots) : « peut être lent sur un gros log ». Résultat affiché « X/N QSO envoyés » ; l'envoi s'arrête de lui-même après 5 échecs consécutifs pour ne pas geler le logiciel hors réseau |
| LoTW | **Import des confirmations uniquement** | **⬇ Confirmations LoTW** | Télécharge votre rapport de confirmations avec vos identifiants LoTW — **sans installer TQSL**. En revanche, l'envoi de votre log VERS LoTW n'est pas géré : il exige la signature par certificat, gardez TQSL pour publier (la note sous le champ LoTW en CONFIG le rappelle : « Import des confirmations (pas d'upload : garde TQSL pour publier) ») |

Points importants :

- **Portée de l'envoi** : les boutons d'upload envoient les QSO du **concours actif** (concours + année en cours). S'il n'y a rien à envoyer, le logiciel refuse avec le message « Aucun QSO à envoyer ».
- **Effet de l'import LoTW** : les confirmations téléchargées sont fusionnées avec les existantes (rien n'est perdu), puis le carnet permanent se recalcule — le « confirmé » apparaît dans le modal environ une seconde après.
- **Mode expédition** : l'option **ClubLog Live Stream** pousse chaque QSO en temps réel vers ClubLog, pour que les chasseurs suivent votre expédition en direct. La sauvegarde de la CONFIG est bloquée si vous activez le Live Stream sans avoir renseigné les 4 identifiants ClubLog.
- **Sécurité** : tous les identifiants QSL sont « Stockés côté serveur uniquement — jamais renvoyé au navigateur ni à l'IA ». Le modal affiche la date de la dernière synchro de chaque service (« eQSL envoyé le … · LoTW synchro le … »), ou « aucune synchro encore ».

Ces services sont pour la plupart gérés par des bénévoles ou de petites équipes : une indisponibilité ponctuelle de leur côté n'est pas un dysfonctionnement de LogX AI — réessayez simplement plus tard.

### 12.5 Designer de carte QSL imprimable (nouveau)

En plus des QSL électroniques (§12.4), LogX AI sait maintenant générer une **vraie carte QSL papier**, prête à imprimer ou à envoyer en pièce jointe — un outil que Wavelog, Log4OM et GridTracker2 proposaient déjà et qui manquait jusqu'ici.

**Accès** : menu **☰ DÉBUT / FIN ▾** du LOGBOOK, section **APRÈS LA SESSION**, **🖼️ CARTE QSL — designer imprimable**. Disponible dans tous les modes d'utilisation (y compris le mode simple/expédition) : envoyer une carte QSL est une pratique courante, pas un outil réservé aux experts.

**Fonctionnement** — tout se fait localement dans le navigateur, sans nouvel appel serveur :

- **Choix du QSO** : liste déroulante (le plus récent en premier), avec un champ de recherche par indicatif pour retrouver un QSO précis dans un gros log.
- **Deux gabarits** : *Classique* (cartouche complet avec cadre double filet et tableau détaillé DATE/HEURE/BANDE/MODE/RST/LOCATOR) et *Épuré* (mise en page minimaliste alignée à gauche).
- **Personnalisation** :
  - un message libre, avec le raccourci `{MYCALL}` remplacé automatiquement par votre indicatif ;
  - une **image de fond optionnelle** (upload depuis votre PC), affichée en mode « cover » (recadrée pour remplir le cadre) sous un voile crème translucide qui garde le texte lisible quelle que soit la photo choisie ; un bouton retire l'image à tout moment.
  - l'indicatif et le locator affichés sont ceux **réellement utilisés pendant ce QSO précis** (utile si vous changez d'indicatif portable, ex. F4GLD/P, en cours de journée), avec repli sur votre indicatif/locator courant si le QSO n'en précise pas.
- **Rendu** : un aperçu direct dans un canvas HD (1500 × 1000 px, format « carte postale »), qui imite une vraie carte imprimée sur papier (fond crème, filet cuivre) — volontairement différent du thème sombre du reste de l'interface.
- **Export** : deux boutons de téléchargement, **PNG** (qualité maximale) ou **JPG** (compressé), avec un nom de fichier automatique `QSL_INDICATIF_CORRESPONDANT_DATE.ext`. Aucun envoi automatique — à vous d'imprimer le fichier ou de le joindre à un e-mail/courrier.

Aucun identifiant, aucune connexion à un service tiers n'est nécessaire : c'est un outil 100 % local, indépendant des synchros eQSL/ClubLog/LoTW du §12.4.
