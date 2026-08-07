# Installation et premier lancement

Ce chapitre vous amène d'un ordinateur vierge à l'application ouverte dans votre navigateur, et vous indique où vivent vos données — ce qu'il faut savoir avant le premier QSO pour ne jamais rien perdre.

### L'application autonome Windows (recommandée)

Le plus simple est l'exécutable autonome `LogXAI.exe` (environ 35 Mo, dossier `dist`). Il ne nécessite ni Python ni aucune installation préalable. Double-cliquez dessus :

1. Une fenêtre noire s'ouvre : c'est le serveur. **Laissez-la ouverte** pendant toute votre session.
2. Après une à deux secondes, votre navigateur s'ouvre automatiquement sur la page de configuration.
3. Pour arrêter LogX AI : fermez la fenêtre noire, ou tapez Ctrl+C dedans.

Un seul PC de la station lance l'application à la fois (le port 8080 n'accepte qu'une instance).

### L'avertissement Windows SmartScreen

Au tout premier lancement, Windows peut afficher « Windows a protégé votre PC » : l'exécutable n'est pas signé numériquement (la signature commerciale est payante), c'est un avertissement normal. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Windows ne redemandera plus.

### Où sont vos données ?

L'exécutable ne modifie jamais son propre dossier. Au premier lancement, LogX AI crée un dossier de données personnel :

| Système | Emplacement |
|---|---|
| Windows | `C:\Users\VOTRE-NOM\AppData\Roaming\LogXAI\` |
| macOS | `~/Library/Application Support/LogXAI/` |
| Linux | `~/.local/share/LogXAI/` |

Tout y est : votre journal de trafic, votre configuration, la base d'indicatifs, les archives. À retenir :

- **Sauvegarder** = copier ce dossier (sur une clé USB, dans votre cloud personnel...).
- **Repartir de zéro** = supprimer ce dossier ; il sera recréé vide au prochain lancement.
- Le fichier des pays DXCC (`cty.dat`) est mis à jour automatiquement à chaque démarrage dès qu'il a plus de 30 jours. Les bases de références (sommets SOTA, parcs POTA, réserves WWFF, îles IOTA, châteaux WCA) sont de même téléchargées à leur première utilisation puis rafraîchies automatiquement selon la même règle des 30 jours.

### Sur macOS

L'application doit être construite une fois sur un Mac avec le script fourni (voir `INSTALL.md`). Au premier lancement, macOS bloque les applications non signées : faites un clic droit sur l'application puis **Ouvrir** — une seule fois, macOS s'en souviendra.

### Le mode développeur (depuis les sources)

Si Python est installé sur votre poste, vous pouvez lancer LogX AI directement depuis les sources ; la marche à suivre détaillée est dans `INSTALL.md`. Attention à un piège réel : si vous sautez l'installation des dépendances, le programme **démarre normalement** mais perd silencieusement le pilotage radio CAT, le keyer vocal et le calcul EME, sans aucun message d'erreur. Dans ce mode, les données restent dans le dossier du programme (pas dans le dossier de données ci-dessus).

### Ouvrir LogX AI depuis les autres postes du réseau

La fenêtre noire affiche au démarrage toutes les adresses utiles, dont une ligne « Autres postes WiFi » avec l'adresse exacte à saisir (de la forme `http://IP-DU-PC:8080/...`, l'adresse IP de votre PC étant détectée automatiquement). Les autres opérateurs ouvrent simplement cette adresse dans leur navigateur : aucune installation. Le plus pratique : dans le logbook, le bouton **📋 COPIER** copie l'adresse à envoyer aux autres postes.

### Antivirus et lenteur locale

Certains antivirus (Avast avec son « Web Shield », notamment) inspectent même le trafic local et peuvent ajouter jusqu'à 2 secondes par requête. LogX AI mesure lui-même la latence des deux adresses locales possibles et ouvre automatiquement la plus rapide ; au-delà de 400 ms, il affiche un avertissement dans la fenêtre noire. Si vous voyez ce message, reportez-vous au chapitre Dépannage de ce guide.
