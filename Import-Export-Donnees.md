# Import, export et vos données

Un carnet de trafic n'a de valeur que si vous pouvez le soumettre, le réimporter ailleurs et être certain de ne jamais le perdre. Ce chapitre couvre les trois : formats de sortie, import avec filet de sécurité, et tout ce qui protège (ou peut faire sortir) vos données.

### 14.1 Les exports

La barre du **📋 LOGBOOK** propose trois boutons : **📥 EDI**, **📥 ADIF**, **📥 CSV**. Le format Cabrillo, lui, est produit automatiquement à l'archivage (voir §14.5) — le bon format est donc toujours disponible selon le type de concours :

| Format | Usage | Particularités |
|---|---|---|
| **EDI** (REG1TEST) | Soumission des concours VHF/UHF | En-tête complet (indicatif, locator, club, responsable, ville, code postal, altitude, email, champ « REMARQUES EDI (soapbox) »). Une **validation avant export** recense les QSO incomplets (ignorés), les QSO sans locator (0 point) et les doublons, puis demande : « Générer quand même le fichier EDI ? » |
| **Cabrillo v3** | Soumission des concours HF | En-têtes remplis automatiquement : concours, indicatif, catégorie SINGLE-OP ou MULTI-OP déduite du nombre d'opérateurs, puissance, score revendiqué, liste des opérateurs, locator |
| **ADIF 3** | Échange universel (tout logiciel de log, LoTW via TQSL, eQSL…) | Tous les champs standard, y compris les références POTA/SOTA/IOTA/WWFF **des deux côtés du QSO** — vos Park-to-Park et Summit-to-Summit sont conservés |
| **CSV** | Tableur (Excel, LibreOffice) | Colonnes N°, Date, Heure, Indicatif, Bande, Mode, RST env/reçu, N° env/reçu, Locator, Distance_km, Points, Opérateur |

### 14.2 L'import ADIF, avec aperçu avant écriture

Le bouton **📂 IMPORTER** accepte les fichiers .adi/.adif de n'importe quel autre logiciel. La fenêtre **📂 IMPORT ADIF** vous montre d'abord un **aperçu complet, sans rien écrire** :

- le total de QSO dans le fichier, le nombre de nouveaux et le nombre de doublons (comparaison stricte indicatif + bande + mode + date + heure — un import d'historique cohabite donc sans conflit avec le concours en cours) ;
- les enregistrements ignorés (sans indicatif ou sans bande, ou indicatif invalide) ;
- des avertissements pour les modes absents de l'énumération ADIF officielle (importés quand même) ;
- un échantillon de 5 QSO pour vérifier que les champs sont bien lus.

Rien n'est écrit tant que vous n'avez pas cliqué **✅ CONFIRMER L'IMPORT**. La bande est reconnue par le champ bande du fichier ou, à défaut, déduite de la fréquence. Les QSO importés arrivent avec 0 point (ils ne faussent pas le score d'un concours actif) et sont marqués comme provenant d'un import — ils alimentent immédiatement le carnet permanent et les diplômes du chapitre 12.

### 14.3 Où vivent vos données

Avec l'exécutable Windows, toutes vos données sont placées dans un dossier de votre profil : **`%APPDATA%\LogXAI`** (sous macOS : `~/Library/Application Support/LogXAI` ; sous Linux : `~/.local/share/LogXAI`). Vous y trouverez notamment la base de données `logx.db` (la source de vérité), une copie lisible du log en `shared_log.json`, le dossier `archives/` et le fichier des confirmations QSL. Les fichiers de référence (liste des pays, contours des départements…) y sont recopiés au premier lancement. Si vous lancez le programme depuis les sources Python, tout reste dans le dossier du programme.

### 14.4 Sauvegarde automatique et manuelle

La sauvegarde copie régulièrement votre carnet, horodaté, vers un dossier de votre choix. L'astuce : choisissez un dossier déjà synchronisé par Synology Drive, Dropbox ou OneDrive, et vous obtenez une sauvegarde « cloud » **sans aucun service en ligne ni compte supplémentaire** — c'est votre propre outil de synchronisation qui fait le transport.

- Chaque jeu de sauvegarde contient **3 fichiers** : la base `.db`, une copie `.json` lisible, et un `.adi` (ADIF) réimportable dans n'importe quel logiciel — même si vous abandonnez LogX AI un jour, votre log reste exploitable.
- Rétention : les 20 dernières sauvegardes sont conservées. Intervalle réglable (15 minutes par défaut).
- Sauvegarde immédiate : bouton **💾 SAUVEGARDER** du LOGBOOK (infobulle : « Sauvegarde immédiate vers le dossier configuré (Synology/Dropbox…). Sauvegarde aussi automatique si activée dans CONFIG. »). Confirmation affichée : « 💾 Sauvegarde OK → dossier (N fichiers) ».

À ne pas confondre avec le **Cloud Sync multi-postes** : là, plusieurs installations de LogX AI (fixe + portable, plusieurs opérateurs) partagent le **même** dossier synchronisé et fusionnent leurs logs dans les deux sens, toujours sans serveur hébergé. Trois modes : « full » (lit et écrit), « push » (écrit seulement), « off ». Chaque poste n'écrit que son propre fichier ; la fusion se fait à la lecture, avec déduplication — jamais d'écrasement du travail d'un autre poste.

### 14.5 Archiver un concours

En fin de concours, le bouton **📦 ARCHIVER** range tout dans un sous-dossier `archives/` dédié contenant : le log réimportable, le fichier Cabrillo `.cbr` prêt à soumettre, l'ADIF `.adi`, et un `resume.txt` (score, QSO, dates, répartition par bande). Au clic, vous choisissez : « OK = archiver ET vider ce concours du log actif (repartir à neuf) / Annuler = archiver SANS rien effacer ». Dans les deux cas, rien n'est perdu : les archives continuent d'alimenter le carnet permanent et les diplômes à vie du chapitre 12.

### 14.6 Encadré — Confidentialité : ce qui peut sortir de votre poste

> LogX AI est un serveur **local** : il tourne sur votre machine (adresse 127.0.0.1, port 8080), accessible au besoin depuis votre réseau domestique pour le téléphone ou le multi-op. **Par défaut, votre log ne quitte jamais votre poste.** Les fichiers de secrets (identifiants, clé API) sont explicitement exclus du service réseau : même un autre appareil de votre réseau local ne peut pas les lire.
>
> Six choses — et six seulement — peuvent sortir, chacune uniquement si **vous** l'avez configurée ou déclenchée :
>
> 1. **Callbook** (QRZ.com, HamQTH) : l'indicatif que vous tapez est envoyé pour récupérer nom, QTH et locator — seulement si vous avez renseigné des identifiants callbook.
> 2. **Cluster DX / RBN / PSK Reporter / ON4KST / données solaires** : consultation de spots publics. Le SELF-SPOT (publier votre propre indicatif et fréquence) est un bouton explicite, jamais automatique.
> 3. **QSL** : votre log part vers eQSL/ClubLog/QRZCQ/HRDLog, et vos identifiants LoTW vers l'ARRL, uniquement au clic des boutons du modal **🏅 DIPLÔMES & QSL** (ou si vous avez volontairement activé ClubLog Live Stream en expédition).
> 4. **IA** : votre question et son contexte (log, spots, configuration de la station — **jamais vos mots de passe**) partent vers le fournisseur choisi, uniquement si une clé API est saisie.
> 5. **Scoreboard en direct** : envoi périodique de votre score vers contestonlinescore.com, uniquement si vous avez activé **SCOREBOARD EN DIRECT — Activé — publier le score**.
> 6. **Sauvegarde / Cloud Sync** : le programme n'écrit que des fichiers dans un dossier **local** que vous avez choisi ; c'est votre propre outil (Synology, Dropbox, OneDrive…) qui assure éventuellement le transport.

---
