# Sorties en portable POTA, SOTA, WWFF, IOTA, WCA

Que vous opériez depuis un parc, un sommet ou un château, LogX AI intègre les bases officielles de référence et compte vos QSO en temps réel : vous savez à tout moment si votre sortie est validée, sans pointage manuel ni tableur à côté. Le logiciel vous montre aussi les autres stations actuellement en l'air, pour la chasse.

### Les cinq programmes avec base intégrée

Les bases officielles sont téléchargées automatiquement en arrière-plan, conservées localement et rafraîchies au bout de 30 jours. Au tout premier lancement, l'interface affiche « Chargement de la base (peut prendre jusqu'à une minute la première fois)… » — rien n'est bloqué pendant ce temps, et la saisie manuelle d'une référence reste toujours possible.

| Programme | Base intégrée (source officielle) | Spots en direct | Minimum de QSO |
|---|---|---|---|
| **POTA** — Parks on the Air | ~93 600 parcs (actifs et inactifs), base officielle pota.app | Oui, actualisés toutes les 2 min | 10 |
| **SOTA** — Summits on the Air | ~181 000 sommets, liste officielle sota.org.uk | Oui (3 dernières heures, même source que SOTAwatch), actualisés toutes les 1 min | 4 |
| **WWFF** — Flora & Fauna | ~68 400 réserves, répertoire officiel wwff.co | Oui, via le « Spotline » officiel WWFF, actualisés toutes les 1 min | 44 |
| **IOTA** — Islands on the Air | ~1 180 groupes d'îles + ~13 000 noms d'îles (la recherche « Agalega » trouve bien AF-001) | Non — aucune source de spots officielle et fiable n'existe pour IOTA ; plutôt que d'afficher des données douteuses, LogX n'en affiche pas | 1 |
| **WCA** — World Castles Award | ~71 300 châteaux, classeur officiel wcagroup.org (201 pays). La source ne fournit aucune coordonnée GPS | Pas de spots temps réel — LogX affiche à la place les **annonces** de sorties planifiées publiées par le WCA, actualisées toutes les 15 min (flux RSS de blog, pas un flux temps réel) et clairement étiquetées comme telles | 50 |

Deux points d'honnêteté : ces bases et spots proviennent de services bénévoles tiers (POTA, SOTA, WWFF, IOTA, WCA) ; si l'un d'eux est momentanément indisponible, LogX affiche le dernier résultat connu plutôt qu'une liste vide. Et LogX est en lecture seule : il ne publie jamais de spot POTA à votre place.

### Et ARLHS ? Sélectionnable, mais sans base intégrée

Le programme des phares **ARLHS — Lighthouses (2 QSO)** est bien proposé dans la liste, mais volontairement **sans** base de références téléchargée : la liste officielle des phares n'est pas librement réutilisable, et la permission écrite nécessaire n'a pas été obtenue. LogX respecte cette règle plutôt que de la contourner. Concrètement : vous saisissez votre référence à la main, LogX vérifie seulement son format (XXX-NNN, ex. FRA-113, ou USA-129H pour un phare historique), et il n'y a ni auto-complétion ni recherche à proximité pour ce programme. Le minimum de 2 QSO vient du règlement officiel (« Two stations must be worked from each light activated »).

### Déclarer votre sortie

Tout se passe dans CONFIG, carte **14. EXPÉDITION / PORTABLE**, section **TRAFIC EN PORTABLE (POTA / SOTA / IOTA / WWFF / ARLHS / WCA)** :

1. **PROGRAMME** : choisissez votre programme dans la liste (« POTA — Parks on the Air (10 QSO) », « SOTA — Summits on the Air (4 QSO) », etc.), ou laissez « Désactivé (concours normal) » hors sortie portable.
2. **MA RÉFÉRENCE** : tapez le code (ex. FR-0123) **ou le nom** du lieu — l'auto-complétion interroge la base intégrée, sans tenir compte des accents, dès 2 caractères. La validité du format s'affiche sous le champ, avec un rappel des formats attendus : « POTA : XX-NNNN · SOTA : XX/RR-NNN · IOTA : CC-NNN · WWFF : XXFF-NNNN · ARLHS : XXX-NNN · WCA : X-NNNNN ».

### Les références à proximité (dont les sommets SOTA)

Sous la référence, un bloc « À PROXIMITÉ » vous évite de chercher le bon code sur une carte : cliquez **Chercher autour de moi** et LogX liste les références situées autour de votre locator, avec distance et point cardinal, dans un rayon réglable (60 km par défaut, de 5 à 500 km). Un clic sur un résultat remplit directement le champ de référence. Pour SOTA, c'est l'équivalent du « Range Calculator » de sotamaps.org — mais calculé localement, sur la base déjà chargée, sans aucun service tiers ; idéal pour planifier une sortie ou trouver un second sommet à enchaîner.

Deux exceptions, affichées honnêtement dans l'interface : pour WCA, le bloc indique « Non disponible pour ce programme : la base officielle ne fournit aucune coordonnée GPS par référence, impossible de calculer une distance. » (la recherche par nom reste disponible juste au-dessus, dans MA RÉFÉRENCE) ; et pour ARLHS, ni suggestion ni proximité (pas de base, voir plus haut).

### La barre de progression et le P2P dans le logbook

Dès qu'un programme et une référence sont configurés, une barre de trafic portable apparaît dans le logbook. Elle affiche : le programme, votre référence (en rouge si le format est invalide), la progression « x/N » en gros et en vert (N étant le minimum du programme), une barre de progression, puis **✅ VALIDÉE** une fois le seuil atteint — ou « encore N » en jaune tant qu'il manque des QSO. Elle se met à jour toutes les 15 secondes. Seuls comptent les QSO portant **votre** référence : les QSO d'un autre concours ou d'une autre sortie ne polluent jamais le compteur.

À droite de la barre, un compteur dédié suit vos contacts avec d'autres stations en portable, sous le nom consacré par chaque programme : « Park-to-Park », « Summit-to-Summit », « Island-to-Island », « Flora-to-Flora », « Light-to-Light » ou « Castle-to-Castle ». Pour l'alimenter, un champ de saisie supplémentaire apparaît en mode portable : **RÉF. CORRESPONDANT (P2P / S2S)** (« si le correspondant active aussi (ex: DL-0042) »). Ces informations sont écrites dans l'export ADIF dans les champs standard (SIG / MY_SIG) lus par les sites d'upload POTA, SOTA et WWFF — votre fichier est donc directement acceptable pour la validation officielle.

### La chasse : les stations en direct

Sur la page **CHASSE** (onglet à droite de PROPAG, voir §9.5), quatre panneaux montrent qui est actuellement (ou bientôt) en l'air :

- **STATIONS POTA EN DIRECT**
- **STATIONS SOTA EN DIRECT**
- **STATIONS WWFF EN DIRECT**
- **CHÂTEAUX WCA/COTA — ANNONCÉS** (sorties planifiées, annoncées à l'avance — pas des spots temps réel)

C'est l'outil du chasseur : repérez une station, contactez-la, et si vous êtes vous-même en portable, notez sa référence dans **RÉF. CORRESPONDANT (P2P / S2S)** pour marquer le contact programme-à-programme.
