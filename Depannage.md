# Dépannage rapide

- **Le navigateur ne s'ouvre pas au démarrage** : ouvrez manuellement l'adresse affichée dans la fenêtre du serveur (`http://127.0.0.1:8080/logx_configuration.html` par défaut).
- **Un autre poste ne voit pas le log partagé** : vérifiez qu'il est sur le **même réseau WiFi**, et utilisez l'adresse IP affichée au démarrage du serveur (« Autres postes WiFi »), pas `127.0.0.1`/`localhost` qui ne désignent que le poste lui-même.
- **Un téléphone/second PC n'arrive pas à se connecter du tout** (la page ne charge jamais) : c'est presque toujours le **pare-feu Windows** du PC serveur — deux réglages à faire **sur le PC qui fait tourner LogX AI** :
  1. Le WiFi doit être en réseau **« Privé »** (pas « Public ») : Paramètres Windows → Réseau et Internet → Wi-Fi → cliquez votre réseau → Type de profil réseau → **Réseau privé**. Sur un réseau « Public », Windows bloque toutes les connexions entrantes.
  2. Au premier lancement de `LogXAI.exe`, quand Windows demande « Autoriser l'accès » : cochez **Réseaux privés** puis **Autoriser l'accès**. Si la fenêtre n'apparaît plus, ajoutez la règle à la main : Sécurité Windows → Pare-feu → Paramètres avancés → Règles de trafic entrant → Nouvelle règle → Port TCP **8080** → Autoriser (profil Privé).
- **Le copilote IA ne répond pas** : vérifiez la clé API en CONFIG (icône **?** à côté du champ pour son explication) ; sans clé, tout le reste du logiciel reste utilisable.
- **Un champ de configuration n'est pas clair** : cliquez l'icône **?** à côté, ou ouvrez l'assistant flottant (voir [§5](#5-configurer-sa-station--le-hub-de-catégories)).
- **Le pilotage radio ne répond pas** : vérifiez le bon port série (Gestionnaire de périphériques Windows) et que la vitesse (bauds) correspond exactement au réglage de la radio.
- **Le chat multi-opérateur n'apparaît pas** : il n'est visible qu'en configuration **multi-opérateur** (plusieurs opérateurs déclarés et section MO*) — en single-op, le panneau est masqué, c'est normal.
- **Un récepteur WebSDR est marqué « injoignable »** : ce sont des services bénévoles tiers, pas hébergés par LogX AI — réessayez plus tard ou choisissez-en un autre dans la liste.
- **Le décodeur CW n'écrit rien** : vérifiez que le navigateur a l'autorisation d'accéder au micro (icône caméra/micro dans la barre d'adresse) et que le bon périphérique d'entrée est choisi dans le panneau.
- **Un bandeau technique « FILES » apparaît en bas ou sur le côté de l'écran, avec une longue liste de requêtes qui défile** : ce n'est pas LogX AI, ce sont les **outils de développement de votre navigateur** (l'onglet « Réseau »/« Network »), ouverts par erreur — souvent en appuyant sans le vouloir sur la touche **F12**. C'est normal de voir beaucoup de lignes défiler : LogX AI interroge régulièrement le serveur en arrière-plan (spots, propagation…), rien d'anormal ni d'inquiétant pour votre sécurité. Pour le refermer, appuyez à nouveau sur **F12**, ou cliquez sur la croix **✕** du panneau.

### Le logiciel répond lentement à chaque clic (antivirus)

LogX AI teste automatiquement, à chaque démarrage, laquelle de ses deux adresses locales (`127.0.0.1` ou `localhost`) répond le plus vite sur votre poste, et utilise la meilleure sans que vous ayez à faire quoi que ce soit. Si malgré ça la fenêtre du serveur affiche un message **« ⚠ Latence locale élevée détectée »**, c'est que votre antivirus inspecte chaque connexion réseau — y compris le trafic purement local entre le logiciel et votre propre navigateur — ce qui ajoute jusqu'à 1 à 2 secondes à chaque action. LogX AI reste utilisable, juste ralenti.

Pour résoudre, ajoutez une exception dans votre antivirus pour l'application ou le port **8080** :

| Antivirus | Où chercher |
|---|---|
| **Avast / AVG** | Menu → Paramètres → Protection → **Exceptions** → ajouter le dossier d'installation ou le port 8080 |
| **Windows Defender** | Sécurité Windows → Protection contre les virus et menaces → Gérer les paramètres → **Exclusions** → ajouter un dossier ou processus |
| **Norton** | Paramètres → Antivirus → Exclusions/Faible risque → **Éléments à exclure des analyses** |
| **Kaspersky** | Paramètres → Protection → **Exclusions et applications de confiance** |
| **Bitdefender** | Protection → Antivirus → Paramètres → **Exclusions** |
| **McAfee** | Paramètres → Pare-feu ou Protection en temps réel → **Exclusions** |

Dans tous les cas, le plus simple et le plus fiable est d'exclure le **dossier d'installation complet** de LogX AI (ou l'exécutable `LogXAI.exe`) plutôt qu'une adresse réseau précise — certains antivirus filtrent les exceptions d'URL par correspondance exacte du texte (une exception pour `127.0.0.1` ne couvre pas forcément `localhost`, et inversement), alors qu'exclure le programme lui-même couvre toutes ses connexions quelle que soit l'adresse utilisée.

### Utilisation sans Internet (terrain /P, zone blanche)

LogX AI est conçu pour rester utilisable même sans aucune connexion Internet — seuls les services EN LIGNE (callbook QRZ/HamQTH/HamDB, clusters DX, propagation, PSK Reporter/RBN, QSL/LoTW, Cloud Sync, spots portables) sont concernés ; le logbook, le scoring, les diplômes, les bases de références déjà téléchargées et tout le reste fonctionnent en local sans aucun impact.

- **Recherche d'indicatif (QRZ/HamQTH/HamDB)** : si aucun des trois services ne répond après quelques indicatifs différents tapés de suite, le logiciel « met en pause » cette recherche pendant environ 1 à 2 minutes plutôt que de rejouer une longue attente à chaque nouvel indicatif — il réessaie ensuite automatiquement. C'est normal en zone blanche et n'affecte ni le log ni le scoring.
- **Envoi vers HRDLog / synchronisation LoTW / Cloud Sync** : ces actions s'arrêtent d'elles-mêmes après quelques échecs consécutifs (plutôt que de rester bloquées plusieurs minutes) et remontent une erreur claire — relancez-les une fois la connexion revenue.
- **Cloud Sync** : configurez le dossier partagé (OneDrive/Synology Drive/Dropbox) en mode **« toujours conserver sur cet appareil »** plutôt qu'en fichiers à la demande — sinon une synchronisation peut ralentir le temps que le fichier distant soit téléchargé.
- **Solaire / MUF / propagation** : ces panneaux affichent la dernière valeur connue (avec un indicateur de donnée non fraîche) plutôt que de geler en attendant une réponse réseau qui ne vient pas.
- **Bases de références (SOTA/POTA/WWFF/IOTA/WCA)** : téléchargées automatiquement au premier usage puis conservées en local ~30 jours — pensez à ouvrir une fois la recherche de référence AVANT de partir en portable, la base restera disponible sur le terrain.

---

*Dernière mise à jour : 12 août 2026 — vérification passée sur le logiciel v1.0 : aucun problème de fond obsolète repéré, correction de deux icônes de champ d'aide décrites comme l'emoji ❓ alors que c'est un simple caractère **?** depuis la conversion des icônes en SVG, et suppression de la mention 🤖 pour le bouton assistant flottant (désormais une icône SVG, plus un emoji).*

*Mise à jour précédente : 25 juillet 2026 — nouvelle page **🎯 CHASSE** : les cinq panneaux de cibles (stations POTA/SOTA/WWFF, châteaux WCA, need list du cluster) ont quitté la page PROPAG. Chapitre 9 : entrée CHASSE ajoutée aux deux listes d'onglets, nouvelle section §9.5, panneaux retirés de la section PROPAG (WEBSDR et CALENDRIER renumérotés §9.6 et §9.7), et chapitre 10 corrigé (les stations en direct sont sur CHASSE).*

*Mise à jour antérieure : 25 juillet 2026 — ajout au chapitre Dépannage : le bandeau « FILES »/liste de requêtes réseau qui inquiète certains utilisateurs est en fait l'onglet Réseau des outils de développement du navigateur (F12), pas un composant de LogX AI.*

*Mise à jour plus ancienne : 22 juillet 2026 — refonte complète du guide : nouveau plan en 15 chapitres reflétant l'état actuel du logiciel (4 modes d'utilisation dont RADIOCLUB, menus déroulants opérateur/bande/mode, ESM, décodeur CW, panneau EME, ouvertures par région, sorties portables POTA/SOTA/WWFF/IOTA/WCA avec bases embarquées, chasse aux DXpéditions, écran mural utilisable dans tous les modes, 6 fournisseurs IA, chat multi-op).*
