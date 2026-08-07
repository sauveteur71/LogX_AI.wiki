# Cartes, propagation, chasse, EME et écoute à distance

Ce chapitre couvre les six pages qui vous font sortir du logbook : voir où sont les stations à contacter, savoir quelles bandes sont ouvertes et vers où, repérer les stations en portable et les spots qui valent des points, préparer un contact par rebond lunaire, écouter votre propre signal depuis un récepteur distant, et planifier vos concours et chasses aux DXpéditions. Les six pages partagent la même barre d'onglets (**⚙ CONFIG**, **📋 LOGBOOK**, **🗺️ CARTE IA**, **📶 PROPAG**, **🎯 CHASSE**, **🇫🇷 Cartes**, **📅 CALENDRIER**, **📡 WEBSDR**) et le même thème jour/nuit, mémorisé d'une visite à l'autre.

Deux pages voisines à ne pas confondre : **📶 PROPAG** répond à « quelles bandes sont ouvertes, et vers où ? » — on la consulte de temps en temps ; **🎯 CHASSE** répond à « qui est-ce que je contacte maintenant ? » — on la travaille en continu. C'est pourquoi les cinq panneaux de cibles (stations POTA/SOTA/WWFF, châteaux WCA, need list du cluster) vivent sur CHASSE et non sur PROPAG.

| Page | À quoi elle sert |
|---|---|
| **🗺️ CARTE IA** | Carte tactique du concours : stations classées par priorité, anneaux de distance (dont votre record DX réel), ligne grise, chat avec le coach IA |
| **🇫🇷 Cartes** | Tableaux de chasse géographiques : départements français à « verdir » et pays DXCC travaillés, avec les stations qui peuvent vous donner ce qui manque |
| **📶 PROPAG** | Salle de veille : soleil et ionosphère, ouvertures par région, conditions par bande, balises, tropo, météores, EME, qui entend votre signal (PSK/RBN) |
| **🎯 CHASSE** | Les cibles du moment : stations POTA/SOTA/WWFF en direct, châteaux WCA annoncés, et la need list du cluster valorisée pour votre concours |
| **📡 WEBSDR** | Annuaire de récepteurs distants pilotables au navigateur, pour écouter ailleurs qu'à la maison |
| **📅 CALENDRIER** | Dates des concours (REF, IARU, internationaux, calendrier mondial) et DXpéditions annoncées, croisées avec votre log |

**Prérequis commun** : ces pages exigent que le serveur local de LogX AI tourne. Si vous ouvrez un fichier directement et voyez le message « OUVERT EN FILE:// — IMPOSSIBLE », cliquez simplement sur le lien proposé vers l'adresse locale (`http://127.0.0.1:8080/...`) : tout fonctionnera.

### 9.1 🗺️ CARTE IA — la carte tactique du concours

C'est votre poste de commandement visuel pendant un concours : d'un coup d'œil, vous voyez qui appeler en priorité, dans quelle direction tourner l'antenne, et où passe la ligne grise. L'écran est divisé en deux : le chat avec l'IA à gauche, la carte à droite (fond sombre en mode nuit, clair en mode jour). Un bandeau de score sous la navigation affiche **SCORE TOTAL**, « BANDE 1 », « BANDE 2 », « QSO TOTAL », « MEILLEUR DX », « LOCATOR », l'horloge « UTC · local » et le badge du concours actif.

#### Les stations par priorité

La carte affiche jusqu'à 25 stations spottées dont la position est connue (locator ou coordonnées), classées par le moteur du logiciel et rafraîchies chaque minute. Une ligne relie votre QTH à chaque station ; les stations déjà contactées passent en gris pointillé avec le statut « ✓ CONTACT DÉJÀ FAIT ». Un clic sur un marqueur affiche **LOCATOR**, **DISTANCE** (km), **FRÉQUENCE** (MHz), **CAP ANTENNE** (degrés + point cardinal) et **BANDE** — de quoi tourner le rotor sans réfléchir.

| Couleur au clic | Signification |
|---|---|
| « 🌟 DX EXCEPTIONNEL » | La station rare du moment, à tenter en priorité absolue |
| « 🔴 HAUTE » / « 🟡 HAUTE » | Fort intérêt pour votre score |
| « 🟠 MOYENNE » | À prendre si l'occasion se présente |
| « 🟢 BASSE » | Points ordinaires |
| « ✓ FAIT » | Déjà dans le log |

#### Les anneaux de distance et l'anneau ★ record

Par défaut, trois anneaux entourent votre QTH : 500 km, 1000 km, et un troisième anneau au rayon de **votre record DX réel, calculé automatiquement à partir de votre log**, étiqueté « Nkm ★ record ». Chaque fois que vous battez votre record, l'anneau s'élargit — c'est votre horizon personnel, plus aucun réglage manuel n'est nécessaire. (Tant qu'aucun contact ne dépasse 1000 km, l'anneau se place à 1600 km, sans l'étoile.)

En cochant la case **🎯 GREAT CIRCLE** (choix mémorisé), vous passez à quatre anneaux standard 1000 / 2000 / 3000 / 4000 km. Point d'honnêteté : ce sont de vraies distances sur le globe, mais la carte reste en projection classique — n'attendez pas l'aspect déformé d'une carte azimutale centrée sur votre QTH.

#### Ligne grise, vues rapides et surcouche propagation

- **Terminateur jour/nuit** : la zone de nuit est dessinée en semi-transparent avec un liseré jaune, recalculée localement toutes les 5 minutes. Rappel utile affiché par le logiciel : le DX sur bandes basses s'ouvre au lever et au coucher du soleil, le long de cette ligne.
- **Vues rapides** : un bouton en en-tête cycle **🗺️ EUROPE** → **🌍 MONDE** → **🇺🇸 USA** → **🇫🇷 FRANCE**. La vue de départ est choisie automatiquement selon le concours configuré (concours HF mondial → monde, ARRL Field Day → USA, REF RPH/QRP → France, sinon Europe).
- **Surcouche 🌍 PROPAGATION** (panneau en haut à droite, activable) : colore le monde selon les chances d'ouverture depuis votre QTH, avec un sélecteur de bande (« Meilleure bande », puis 160 m à 6 m), un curseur horaire de 0 à 24 h (« maintenant » / « +N h ») et un bouton ▶ qui anime les 24 prochaines heures. La légende va de « fermé » à « ouvert » en 5 niveaux.
- **Vos QSO sur la carte** : chaque contact loggé apparaît en marqueur coloré par bande, avec un popup indicatif ✅, locator, bande — mode, distance/points et « 🧭 Cap antenne ».

#### Le chat IA et la veille automatique

Le panneau de gauche donne accès aux boutons rapides **🧠 COACH**, **🎓 DÉBRIEF**, **📡 ANALYSER**, **🏆 SCORE**, **⚡ SPOTS**, **📶 PROP**, **🌍 OUVERTURES**, **🎯 MULTS**, **📋 RÉSUMÉ**. Le panneau **🧠 COACH** (horloge du concours, rythme QSO/h, plan de bande, conseils, recommandation RUN ou S&P) peut être détaché dans une fenêtre séparée pour un deuxième écran. Une analyse lancée continue côté serveur : vous pouvez changer d'onglet et revenir, le résultat vous attendra.

Toutes les 10 minutes, une veille silencieuse tourne en arrière-plan : elle ne vous dérange (bulle « 🤖 VEILLE AUTO », alerte sonore, titre d'onglet clignotant « 🚨 ALERTE DX ! ») que si quelque chose d'urgent apparaît. Vous recevez aussi les alertes « 📈 NOUVEAU MULT spotté », vos règles personnalisées « 🔔 », et les mentions du chat ON4KST (« 💬 ON4KST — X te mentionne »).

### 9.2 🇫🇷 Cartes — départements français et pays DXCC

Cette page transforme votre log en tableau de chasse géographique : verdir les 96 départements français, ou les pays DXCC du monde entier — et surtout savoir **qui peut vous donner ce qui manque, maintenant**.

Le sélecteur **🗺️ ÉCHELLE** propose « 🇫🇷 France (départements) », « 🇪🇺 Europe », « 🌍 Un continent » (avec sous-sélecteur) et « 🌐 Monde (tous les pays) ». L'échelle par défaut suit le type du concours actif (concours départemental → France, concours DXCC → monde) ; si vous choisissez manuellement, votre choix est mémorisé et prime.

#### Vue France

Carte des départements, contactés en vert, volontairement figée (pas de déplacement ni de zoom : c'est un tableau de bord, pas un atlas). Le fond de carte est téléchargé une fois puis disponible hors ligne ; s'il est indisponible, un message le signale et la grille de droite reste utilisable. La barre de progression affiche « N / 96 », le pourcentage, « encore N départements pour verdir la France 🇫🇷 », « + N DOM », et « 🏆 FRANCE ENTIÈREMENT VERTE — bravo ! » à 100 %.

Le panneau de droite contient le « TABLEAU DE CHASSE » (grille des 96), la grille « OUTRE-MER », la légende « Contacté » / « À faire », et surtout « 🎯 CIBLES — QUI PEUT LES DONNER » : pour chaque département manquant, les stations **actuellement spottées sur le cluster** (« ⚡ indicatif + fréquence » = à appeler tout de suite) et les stations connues de votre historique. Comme l'indique la page : « Le département est détecté depuis l'échange reçu, la base d'indicatifs, ou la position du locator (stations françaises). » La progression se rafraîchit toutes les 15 s, les cibles toutes les 60 s.

#### Vues Europe / continent / monde

Carte mondiale des pays DXCC travaillés (en vert) avec compteur « N pays contactés (X%) ». Le panneau latéral liste d'abord « 🎯 NOUVEAUX PAYS SPOTTÉS » (drapeau, indicatif, pays, fréquence, mention « à appeler »), puis tous les pays groupés par continent avec compteur fait/total.

### 9.3 📶 PROPAG — la salle de veille

Cette page rassemble en un seul écran tout ce qui, autrement, vous demanderait dix sites web ouverts : conditions solaires, ouvertures calculées depuis votre QTH, balises, et la preuve que votre propre signal porte. Elle ne traite que de la propagation : les stations en portable et la need list du cluster sont sur la page **🎯 CHASSE** (§9.5). Les panneaux se rafraîchissent seuls (des balises toutes les 5 s à la tropo toutes les 20 min) — laissez la page ouverte sur un coin d'écran.

| Panneau | Ce qu'il apporte |
|---|---|
| « ☀️ SOLEIL & IONOSPHÈRE » (détachable) | 6 tuiles : « SFI », « INDEX K » (verdict « stable » / « agité » / « orage ! »), « INDEX A », « TACHES », « RAYONS X », « AURORE » ; plus l'encart « MUF — FRÉQUENCE MAX UTILISABLE (3000 km) » avec l'ionosonde source |
| « 🧭 OUVERTURES PAR RÉGION » | Tableau par région du monde : cap et distance, meilleure bande avec score, bandes ouvertes, fenêtre horaire UTC. C'est un vrai calcul depuis **votre** QTH (élévation solaire aux deux bouts du trajet, MUF/SFI/K, bonus grey-line), pas une lecture de spots ; score ≥ 62 = bon, ≥ 38 = possible |
| « 📶 CONDITIONS PAR BANDE » | Verdict MUF bande par bande (« ● OUVERTE (MUF) » / « ○ fermée (MUF) » de 160 m à 10 m) et conditions jour ☀️ / nuit 🌙 (source N0NBH) |
| « 🌍 VHF / SPORADIQUE-E » | État des ouvertures Es en Europe et aurore VHF (« ⚡ » si ouvert) |
| « 📡 BALISES NCDXF/IBP » | Quelle balise du réseau international émet **en ce moment** sur chaque bande (elles tournent toutes les 10 s) : fréquence, indicatif, QTH, cap. Entendre une balise = la bande est ouverte vers sa région |
| « 🌡️ PRÉVISION TROPO (DUCTING) » | Niveau (ducting/super/normal/sous-réfraction), gradient, inversion 🔺, conseil et tendance, pour la VHF/UHF |
| « ☄️ MÉTÉORES (MS 6 m / 2 m) » | Niveau meteor-scatter, meilleur créneau, distance, essaims actifs ou à venir (ZHR) |
| « 🛰️ SATELLITES » | Pas de calcul local : liens directs vers Heavens-Above (prochains passages visibles, ISS…) et l'AMSAT, pré-réglés sur votre locator et altitude. Sans locator configuré, la page vous invite à le renseigner dans **⚙ CONFIG** |
| « 🌐 SIGNAL ENTENDU — PSK » | Où **votre** signal est décodé (PSK Reporter) : récepteur, bande, SNR, cap, distance ; lien « ↗ carte complète » pré-filtré sur votre indicatif |
| « 📻 SIGNAL CW ENTENDU — RBN » | Les skimmers CW qui vous reçoivent : spotter, bande, SNR, fréquence, vitesse wpm. Si vide : « Aucun skimmer ne t'entend en CW pour l'instant (transmets en CW). » |
| « 🌙 EME — REBOND LUNAIRE » | Voir la sous-section dédiée ci-dessous |

### 9.4 🌙 EME — rebond lunaire : deux locators suffisent

Le panneau « 🌙 EME — REBOND LUNAIRE » vous donne tout ce qu'il faut pour préparer un QSO par réflexion sur la Lune, sans logiciel d'éphémérides séparé. Point remarquable : il ne demande **que deux locators** — le vôtre (renseigné dans **⚙ CONFIG**, altitude optionnelle) et celui de votre correspondant. Tout le calcul astronomique est fait localement sur votre machine, sans aucune connexion internet. Si le message « Bibliothèque 'ephem' non installée » apparaît, un composant de calcul astronomique manque à votre installation : reportez-vous au chapitre d'installation.

Le panneau affiche en permanence :

- « 🌗 Position : Az X° / El Y° » avec le badge « ● visible » ou « ○ sous l'horizon » — pointez l'antenne sur ces valeurs ;
- « 📏 Distance : N km · Phase : N% » et « 🌅 Lever : HH UTC · 🌇 Coucher : HH UTC » ;
- « 📻 Doppler estimé » sur 144,1 MHz et 432,1 MHz : c'est le décalage **aller-retour** Terre-Lune-Terre (rotation terrestre + mouvement orbital lunaire compris), de l'ordre de quelques centaines de Hz sur 144 MHz — indispensable pour savoir où chercher le signal de retour.

Pour planifier un sked : saisissez le locator de l'autre station dans le champ « Locator correspondant (ex: FN31pr) » puis cliquez **🔍 Fenêtre commune (48h)**. Le logiciel balaie les 48 prochaines heures par pas de 10 minutes et liste les créneaux « 🌙 début → fin UTC » où la Lune est visible **simultanément** des deux QTH — la condition nécessaire à tout QSO EME. Rappel honnête : le panneau vous dit *quand* tenter, pas *si* votre station suffit — l'EME reste exigeant en antennes et en puissance, et le bilan de liaison reste à évaluer de votre côté.

### 9.5 🎯 CHASSE — qui contacter maintenant

Cette page répond à une seule question, celle qu'on se pose en permanence pendant une session : **qui est-ce que je contacte maintenant ?** Elle regroupe les cinq listes de cibles, qui vivaient auparavant au milieu des indices solaires de la page PROPAG.

Sa mise en page est faite pour l'opération : **la page ne défile jamais**. L'écran est découpé une fois pour toutes — une grille 2×2 à gauche pour les quatre programmes portables, la need list du cluster sur toute la hauteur à droite — et c'est chaque liste qui défile dans son propre panneau. Vous pouvez donc la laisser ouverte sur un second écran sans jamais avoir à chercher un panneau.

| Panneau | Ce qu'il apporte | Rafraîchissement |
|---|---|---|
| « 🏞️ STATIONS POTA EN DIRECT » | Spots POTA confirmés sur l'air : indicatif, bande, référence, fréquence, mode, nom du parc | 2 min |
| « 🏔️ STATIONS SOTA EN DIRECT » | Idem pour les sommets SOTA, avec altitude et points du sommet | 1 min |
| « 🌳 STATIONS WWFF EN DIRECT » | Idem pour les réserves naturelles WWFF | 1 min |
| « 🏰 CHÂTEAUX WCA/COTA — ANNONCÉS » | Attention, différent des trois précédents : ce sont des sorties **annoncées à l'avance**, pas des spots confirmés sur l'air | 5 min |
| « 🎯 CLUSTER — NEED LIST » (détachable) | Colonne de droite, pleine hauteur : voir ci-dessous | 1 min |

Le panneau « 🎯 CLUSTER — NEED LIST » présente les spots du cluster valorisés pour **votre** concours, avec les filtres « TOUS » / « 📈 MULTS » / « SANS DUPES ». Chaque spot affiche sa pastille de priorité, la valeur « +N pts » ou « DÉJÀ FAIT », le badge « 📈 NOUVEAU MULT », le cap et la distance — et deux boutons d'action directe si le pilotage matériel est activé dans la configuration : **▶ QSY** règle votre radio sur la fréquence, **🧭 N°** pointe votre rotor. Le bouton **⇱** détache le panneau dans une fenêtre séparée. Tant qu'aucun spot n'est encore arrivé, la page vous le dit : « lance un refresh depuis la CARTE IA (📡 ANALYSER) », ou attendez simplement la veille automatique.

### 9.6 📡 WEBSDR — écouter ailleurs qu'à la maison

Un WebSDR est un récepteur radio installé chez un autre radioamateur ou une association, pilotable depuis votre navigateur. Trois usages concrets : vérifier comment votre propre émission est reçue ailleurs, écouter une bande fermée chez vous mais ouverte là-bas, et repérer une station avant de tenter le contact.

L'annuaire est volontairement **court et vérifié à la main** : chaque récepteur a été confirmé actif au moment de son ajout, ce n'est pas un agrégateur automatique. Sept récepteurs actuellement :

| Récepteur | Lieu | Type / couverture |
|---|---|---|
| SHTSF — Société Havraise de Télégraphie Sans Fil | Le Havre, France | KiwiSDR, HF 10 kHz–30 MHz |
| WebSDR University of Twente | Pays-Bas | « Le tout premier WebSDR au monde (2008) » |
| Northern Utah WebSDR | USA | HF + VHF/UHF |
| MWRS — Manly-Warringah Radio Society | Sydney, Australie | KiwiSDR |
| APPR WebSDR | Brésil | WebSDR |
| VE6JY | Canada | « Station de contest multi-multi bien connue » |
| SDR Hasenberg | Suisse | KiwiSDR |

À l'ouverture de la page, chaque récepteur est testé une seule fois (4 secondes maximum) et reçoit un badge « 🟢 en ligne » ou « 🔴 injoignable ». Prenez ce badge pour ce qu'il est — l'encart « ⚠ Disponibilité non garantie. » le rappelle : ce sont des serveurs **bénévoles**, qui peuvent être saturés ou arrêtés à tout moment. Filtrez par « 🌍 Tous les continents » ou par le champ « Filtrer par nom, pays, bande… », puis cliquez **▶ Ouvrir dans un nouvel onglet** : le récepteur s'ouvre sur son propre site, indépendant de LogX AI.

### 9.7 📅 CALENDRIER — concours et DXpéditions annoncées

Cette page répond à deux questions : « quel concours ce week-end ? » et « quelle expédition rare arrive, et me manque-t-elle ? ». Les dates sont recalculées automatiquement chaque année (sous-titre : « Dates calculées automatiquement · Mise à jour annuelle ») ; la barre d'état affiche la dernière vérification et le bouton **🔄 VÉRIFIER LES RÈGLEMENTS**.

| Onglet | Contenu |
|---|---|
| « ⭐ REF / IARU / Internationaux » (par défaut) | Le calendrier interne, trié à partir d'aujourd'hui et groupé par mois. Chaque concours : compte à rebours (« ⚡ AUJOURD'HUI », « Dans Nj »), badge organisateur, badge « ✓ règlement suivi » (dates et règlement re-vérifiés chaque année), échange, bandes/modes/format de log, et les boutons **▶ DÉMARRER** (ouvre la configuration avec le concours présélectionné) et **📄 Règlement**. Un clic ouvre la fiche détaillée (« DATE », « ÉCHANGE », « SCORING », « MULTIPLICATEUR », « FORMAT LOG », « DÉLAI ENVOI », « SOUMISSION LOG », « NOTES ») avec **▶ DÉMARRER CE CONCOURS** |
| « 🌍 MONDIAL WA7BNM » | Le calendrier mondial de contestcalendar.com, trié par prochaine occurrence. Ces concours ne sont **pas** vérifiés par LogX AI : badge « ⚠ à confirmer », à contrôler manuellement dans la configuration avant usage. Boutons **▶ PRÉPARER** et **📄 Détails** |
| « 🏝️ DXPEDITIONS (NG3K) » | Les expéditions annoncées (flux public NG3K ADXO, mis en cache 1 h). Chaque ligne : dates, « INDICATIF — entité », informations QSL et source. Le logiciel croise automatiquement chaque entité avec **votre log** : badge « 🆕 NOUVEAU PAYS » si l'entité DXCC ne figure pas encore dans votre log, « ✓ déjà travaillé » sinon. Pas de bouton démarrer : ce ne sont pas des concours, c'est votre liste de chasse |

Une rangée de filtres commune complète les onglets : « TOUS », « ⭐ REF », « 🌍 IARU », « 📡 CQ », « 📶 VHF », « 🌐 HF », « 🔜 À VENIR (31 j) » et « 🆕 NOUVEAU PAYS » — ce dernier n'agit que dans l'onglet DXpéditions, où il ne garde que les entités que vous n'avez jamais contactées : l'écran idéal à consulter avant chaque saison DX.

---
