# Faire un concours de A à Z

Ce chapitre déroule un concours complet avec LogX AI, de la préparation à la soumission du log : le logiciel choisit les dates tout seul, adapte la saisie au règlement, valorise chaque spot en points réels du barème, puis produit le fichier au format exigé par le correcteur. Vous n'avez ni classeur de règlements à relire, ni calculatrice de score à tenir.

### 7.1 AVANT — choisir le concours et se préparer

#### La base de concours suivie

LogX AI connaît les concours à trois niveaux de profondeur. Ordre de grandeur à retenir : **environ 35 concours entièrement « jouables »** (dates automatiques, bandes, modes, échange, barème, format de log, deadline et adresse de soumission) **et environ 360 concours par an visibles au calendrier mondial**.

| Niveau | Contenu | Ce que le logiciel sait en faire |
|---|---|---|
| Base intégrée | ~35 concours définis de bout en bout : REF (Rallye des Points Hauts, National THF — Trophée F3SK, Championnats de France HF phonie et télégraphie, REF 160m, Bol d'Or des QRP…), IARU R1 (145 MHz, UHF/SHF, 50 MHz, Marconi Memorial), CQ WW et CQ WPX, ARRL (DX, Field Day, 10m, 160m), WAE (avec QTC), UBA, European HF Championship, Russian DX, SP DX, HA DX, All Asian, Stew Perry, SOTA, POTA | Tout : score en direct, saisie adaptée, rappel de deadline ; export automatique au bon format pour les concours VHF/UHF (EDI) et pour CQ WW/WPX, ARRL DX, ARRL Field Day, ARRL 10m/160m, championnats de France HF et WAE SSB/RTTY (Cabrillo) — les autres passent par l'archive (Cabrillo générique) ou l'ADIF |
| Barèmes complémentaires | Le calendrier REF complet 2026 (Challenge THF cumulatif, Courtes Distances mensuels dont sessions CW, TVA/ATV, DDFM 50 MHz, F8TD SHF…) et quelques concours français hors REF (F9NL, rencontres UFT) | Score au barème correspondant |
| Calendrier mondial | ~358 concours par an issus du calendrier perpétuel WA7BNM (nom, dates, horaires, lien vers le règlement), rafraîchi automatiquement en tâche de fond | Consultation et préparation ; le badge **⚠ À CONFIRMER** signale qu'il faut faire lire le règlement à l'IA avant de jouer le score |

La page **CALENDRIER** présente tout cela en trois onglets : **⭐ REF / IARU / Internationaux**, **🌍 MONDIAL WA7BNM** et **🏝️ DXPEDITIONS (NG3K)**. Un clic sur **▶ DÉMARRER** (ou **▶ PRÉPARER** pour un concours du calendrier mondial) active le concours ; vous pouvez aussi passer par la page **CONFIG**, section **🏆 3. SÉLECTION DU CONCOURS**, où la fiche choisie s'orne du badge **✓ SÉLECTIONNÉ**. Le bouton **🔄 VÉRIFIER LES RÈGLEMENTS** relance la mise à jour du calendrier à la demande.

#### Les dates se calculent toutes seules

Chaque concours intégré porte une règle de date (« premier samedi de juillet », « dernier week-end complet d'octobre »…) : les dates se recalculent chaque année sans aucune maintenance de votre part. Limite connue et assumée : la grammaire ne connaît que les samedis et dimanches, si bien que l'ARRL 160m, qui démarre en réalité le vendredi à 22h00 UTC, s'affiche à la date du samedi.

#### Ajouter un concours absent : l'analyse de règlement par IA

Pour un concours que la base ne connaît pas, le bouton **🤖 ANALYSER UN RÈGLEMENT (IA)** de la page **CONFIG** lit un règlement (PDF ou adresse web) et en extrait une définition complète — que vous relisez et corrigez avant enregistrement, l'IA ne publie jamais rien sans validation humaine. Le concours ainsi créé rejoint la base et devient un concours comme les autres : calendrier, saisie, score en direct, tout fonctionne sans traitement particulier. Il est impossible d'écraser un concours intégré par ce biais, et seuls les concours personnalisés peuvent être supprimés. Cette fonction nécessite d'avoir configuré la clé API du service d'IA (voir le chapitre CONFIG).

#### Le point essentiel : le barème appliqué est celui du règlement

Le moteur de score ne fait pas d'estimation « à la louche » : chaque QSO et chaque spot sont valorisés selon le barème réel du concours actif — points directs (par bande, par mode, par distance en km, selon le pays ou le continent…) plus l'impact estimé d'un nouveau multiplicateur (locators, grands carrés, zones CQ, préfixes, départements + DXCC, sections ou états nord-américains…). La règle des doublons est la vraie règle des concours : « déjà fait » signifie déjà contacté **sur cette bande précise** — une station travaillée en 144 MHz reste pleinement valable en 432 MHz. L'identification des pays, continents et zones s'appuie sur la référence hors ligne cty.dat (AD1C), la même que N1MM ou DXLog. Et comme l'analyse IA produit exactement les mêmes règles déclaratives que la base intégrée, **un concours ajouté par IA est scoré avec la même rigueur qu'un concours d'origine**.

Par honnêteté, quelques barèmes portent des approximations documentées : le HA DX est marqué « à confirmer via analyse du règlement », les multiplicateurs UBA (provinces belges) sont approchés par zone/DXCC, le Stew Perry classe correctement les spots par distance mais simplifie son barème au point-par-km au stade du spot, et l'état exact d'une station américaine n'est connu qu'au moment de l'échange (avant, il est estimé d'après le préfixe).

#### La check-list de départ

Le bouton **✅ CHECKLIST** du logbook ouvre la liste de préparation, et le coach commence à vous alerter 48 heures avant le départ (matériel, catégorie, dates). Vérifiez aussi à ce stade votre locator et votre département dans **CONFIG** : ils servent au calcul des km et des multiplicateurs.

#### Score à battre : vos éditions précédentes comme repère (mode expert)

Dès que vous sélectionnez un concours dans **CONFIG** et qu'au moins une édition passée en est archivée, un bandeau **Score à battre** s'affiche automatiquement sous sa fiche : meilleur nombre de QSO et meilleur score jamais réalisés pour ce concours, toutes éditions archivées confondues, avec l'année de chaque record (deux années différentes si votre record de QSO et votre record de points n'ont pas été faits la même fois). Ce bandeau vit en mode expert.

Pour alimenter ce repère avec un log qui n'a jamais tourné dans LogX AI, la section **CONFIG « Importer un log existant »** accepte un fichier ADIF (`.adi`/`.adif`) ou Cabrillo (`.cbr`, ou `.log`/`.txt` avec format deviné automatiquement depuis le contenu) : il rejoint l'archive et met aussitôt à jour le score à battre du concours correspondant. Le concours est détecté automatiquement depuis le contenu du fichier quand c'est possible ; sinon, il vous est demandé de le choisir dans une liste avant de relancer l'import.

### 7.2 PENDANT — opérer avec le score en temps réel

#### Une saisie qui s'adapte au règlement

Dès qu'un concours est actif, les champs d'échange du **📋 LOGBOOK** prennent la forme exigée par son règlement — vous n'avez rien à paramétrer :

| Concours | Champs affichés | Particularité |
|---|---|---|
| Concours VHF/HF standard (REF THF, IARU, WPX…) | N° ENVOYÉ / N° REÇU | Numéro de série auto-incrémenté, par bande |
| CQ WW | ZONE ENV / ZONE RCU | Pré-rempli « 14 » (zone de la France) |
| ARRL Field Day | CLASSE ENV / CLASSE RCU | Classe + section (ex. « 2A TN ») ; la valeur envoyée reste en place d'un QSO à l'autre |
| ARRL DX | PUISS. (W) / ÉTAT/PROV | Puissance envoyée (défaut 100), état ou province reçu |
| Championnats de France HF, REF 160m, F9NL, UFT | DEPT ENV / DEPT RCU | Départements (ex. « 43 ») |

Pendant que vous tapez l'indicatif, un badge s'affiche en temps réel : **⚠️ DOUBLON sur cette bande** (rouge), **📈 NOUVEAU MULTIPLICATEUR** (vert, avec le type de multiplicateur), ou « ✔ nouveau » avec les points que rapportera le contact. S'y ajoutent la fiche de la station (annuaire QRZ → HamQTH → HamDB en cascade) et l'historique complet de vos contacts avec elle, tous concours confondus. En station multi-opérateurs, la détection de doublon porte sur le log partagé de toute l'équipe.

#### Need list et carte : les priorités en points réels

La **🎯 CLUSTER — NEED LIST** (page **🎯 CHASSE** et panneau détachable) classe les spots du cluster par valeur réelle au barème du concours : nouveaux multiplicateurs en tête, puis points directs décroissants, avec pour chacun la distance, le cap antenne (degrés + point cardinal) et une explication en clair. Les onglets de chasse ciblée (**🎯 CIBLES — QUI PEUT LES DONNER**) listent, selon le concours, les départements qui vous manquent (toutes bandes confondues) ou les pays qui vous manquent **sur chaque bande**, avec les stations spottées prêtes à être appelées et leur fréquence.

Sur la carte, la couleur et la taille des marqueurs viennent du moteur de score, pas d'une appréciation libre de l'IA : priorités 1 et 2 en surbrillance, stations déjà travaillées grisées. Deux nuances honnêtes : un spot VHF passe en priorité maximale quand une ouverture Sporadique-E, tropo ou aurore est signalée, mais avec la mention explicite qu'il n'y a « pas de garantie sur ce trajet précis » ; et une station vue seulement sur le chat ON4KST est plafonnée en priorité, sa propagation n'étant pas confirmée.

#### Le coach de rythme

Le panneau **🧠 COACH** (carte et panneau détachable) suit votre course en continu, de façon entièrement déterministe — aucun appel IA, donc aucune latence ni coût :
- horloge du concours (avant / en cours / terminé, % accompli, heures restantes) ;
- rythme : QSO/h moyen, cadence des 10 et 60 dernières minutes, minutes depuis le dernier QSO ;
- plan de bande recommandé, pondéré par le barème (exemple : en WAE, les multiplicateurs comptent ×4 sur 80 m — le coach vous y pousse aux bonnes heures) et par la propagation ;
- recommandation **RUN / S&P / changement de bande** selon votre cadence et les multiplicateurs disponibles sur le cluster ;
- alertes : silence radio de plus de 15 minutes, chute de rythme, budget de temps de repos (WAE : 36 h d'opération maximum sur 48, avec plan de pauses), rappel des QTC, et « chasse aux mults » sur les deux dernières heures.

Les textes du coach existent en 8 langues (français, anglais, allemand, espagnol, italien, portugais, néerlandais, polonais).

#### Band map, bandscope et QSY au clic

Le panneau **📻 BAND MAP** affiche les spots de votre bande courante, classés par fréquence, filtrés par la fréquence elle-même (un spot 432 ne peut pas se glisser dans la liste 144, même mal étiqueté à la source). Vert avec ★ = nouveau multiplicateur ; station déjà travaillée barrée ; un marqueur suit la fréquence de votre radio. **Un clic sur un spot remplit l'indicatif dans la saisie et, si le pilotage CAT est configuré, fait directement QSY la radio** sur la fréquence et le mode du spot. Le bandscope au-dessus est un « scope sans SDR » : chaque spot y est une barre placée à sa fréquence, cliquable de la même façon. Les deux se détachent sur un second écran (boutons **🖥️ SCOPE** et **🖥️ MUR**).

#### Modes numériques : FT8 et RTTY en fenêtre détachée

L'onglet **📡 MODE NUMÉRIQUE** de la barre de navigation ouvre un hub d'où FT8 et RTTY se lancent chacun dans sa **propre fenêtre de navigateur**, déplaçable où vous voulez — y compris sur un second écran, comme le panadapter. Le détail de chaque mode fait l'objet de sa propre page : voir [Modes-Numeriques](Modes-Numeriques). Le CW, lui, reste dans **LOGBOOK** (panneau flottant existant, inchangé).

Une nuance à connaître avant de compter dessus en concours : le décodeur/émetteur **FT8 natif** (100% navigateur, aucune dépendance à WSJT-X/JTDX/MSHV) journalise directement chaque QSO — indicatif, bande, mode, date/heure — mais **sans passer par les champs d'échange du concours actif** : pas de numéro de série, pas de badge doublon ni multiplicateur, pas d'intégration au score en temps réel décrit plus haut. C'est aujourd'hui un logging FT8 autonome, pas encore un mode concours à part entière. Le décodeur **RTTY**, à l'inverse, ne loggue rien lui-même : un clic sur un indicatif décodé le renvoie dans **LOGBOOK**, où il rejoint la saisie normale du concours (échange, doublon, multiplicateur, score) — c'est donc RTTY, et non FT8, qui bénéficie aujourd'hui de la pleine intégration au moteur de score du concours.

#### Macros et assistance à l'opérateur (mode expert)

En mode expert, le bandeau bas du logbook propose : les **macros F1–F8** (clic pour copier, double-clic pour modifier), le **🎙 KEYER VOCAL** en phonie (messages enregistrés rejoués avec passage en émission automatique — nécessite le pilotage CAT de la radio), le **🤖 CALLBOT** (l'indicatif tapé et le report épelés par synthèse vocale et émis par la radio) et le **🎧 DÉCODEUR CW** (décodage Morse en direct dans le navigateur, l'audio de la radio devant arriver sur l'entrée micro du PC ; un clic sur un mot décodé le place dans le champ indicatif).

#### Cas particulier : les QTC du WAE

Quand le concours actif comporte un mécanisme QTC (WAE SSB et RTTY), un bouton **✉ QTC** apparaît dans la barre du logbook : vous y saisissez l'indicatif et le nombre de QTC échangés (1 point chacun), le logiciel refusant de dépasser la limite réglementaire de 10 QTC par station et le coach vous rappelant d'y penser. Limite assumée : les QTC ne sont pas intégrés à la valorisation des spots — ils sont comptés séparément, via ce compteur, dans le score final.

### 7.3 APRÈS — vérifier, exporter, soumettre, débriefer

#### 🔍 VÉRIFIER : la relecture du log avant envoi

Le bouton **🔍 VÉRIFIER** passe votre log au crible sans rien modifier, et classe chaque constat en trois niveaux : **erreur** (coûtera des points ou invalidera le QSO), **attention** (suspect, à contrôler) et **info** (mineur). Contrôles effectués :

| Contrôle | Exemple de constat |
|---|---|
| Doublons (règle REF : 1 QSO par station et par bande) | « déjà travaillé sur 144 MHz (QSO n°12) — 0 point » |
| Indicatif plausible (préfixes connus, portables composés type EA/F4GLD/P gérés) | « format inhabituel — busted call probable » |
| Locator (concours THF) | absent (« aucun km »), invalide, ou distance anormale pour la bande — signalée « à vérifier », pas rejetée |
| Département (concours REF HF) | département reçu invalide pour une station française |
| Fenêtre temporelle | QSO hors des dates du concours |
| Divers | bande hors concours, RST manquant |

Chaque constat pointe le QSO concerné et propose **✏️ Corriger** (ouvre l'édition) ou **🗑 Supprimer** (avec confirmation) ; le bouton **🔄 RE-VÉRIFIER** relance le contrôle après vos corrections. Seuls les QSO du concours et de l'édition en cours sont examinés — un log importé ou une édition précédente ne pollue pas le résultat. La liste est plafonnée à 200 constats.

Un second niveau de relecture, à la demande, complète ce contrôle déterministe : le bouton **🤖 AUDIT IA APPROFONDI**, en bas du même panneau (mode expert), envoie le log au crible de l'assistant IA pour repérer ce qu'aucune règle fixe ne code — indicatif busté au vu du contexte, échange incohérent d'un QSO à l'autre pour la même station, série qui casse la progression, multiplicateur compté en double... Les constats renvoyés se présentent exactement comme ceux du contrôle déterministe (mêmes niveaux, mêmes boutons Corriger/Supprimer) et viennent s'ajouter EN DESSOUS des siens plutôt que de les remplacer ; l'audit se lance séparément, jamais automatiquement. Il nécessite la clé API du service d'IA (voir CONFIG) et se limite aux 400 QSO les plus récents du concours, avec mention explicite si le log a dû être tronqué.

#### L'export au bon format, choisi automatiquement

Le bouton **📥 EDI** produit le fichier de soumission : Cabrillo v3 pour les grands concours HF pris en charge par l'export (CQ WW/WPX, ARRL DX, ARRL Field Day, championnats de France HF, WAE SSB/RTTY, ARRL 10m/160m), avec les noms officiels de concours, le score revendiqué et — pour le Field Day — le bloc classe/émetteurs ; EDI (REG1TEST) pour les concours VHF/UHF/SHF, avec l'en-tête complet (locator, section, club, opérateurs, matériel et antenne par bande). Pour les autres concours HF de la base (UBA, European HF Championship, Russian DX, SP DX, HA DX, All Asian, Stew Perry, REF 160m…), ce bouton ne génère pas encore de Cabrillo au nom officiel attendu par le robot : passez par **📦 ARCHIVER**, qui écrit un Cabrillo générique dans le dossier d'archive.

Deux points pratiques pour l'EDI : le règlement impose **un fichier par bande** — LogX AI les génère tous, en espaçant les téléchargements pour contourner le blocage anti-téléchargements-multiples de Chrome ; si vous avez l'impression de « ne recevoir que le 144 », attendez simplement quelques secondes. À la fin, la fenêtre **📤 SOUMISSION DU LOG** vous rappelle l'adresse de dépôt (par défaut le site de dépôt du REF pour les concours THF), le délai réglementaire et le nombre de fichiers attendus. L'adresse et le délai de chaque concours sont aussi rappelés par le coach en fin d'épreuve. Le bouton **📥 ADIF** produit en parallèle un export ADIF rapide (indicatif, bande, mode, RST, locator, date/heure), et **📦 ARCHIVER** range le tout — log, Cabrillo, ADIF, résumé — dans un dossier permanent ; c'est le fichier .adi de l'archive qui contient l'ADIF 3 complet pour eQSL/LoTW (identifiant de concours, opérateur, distances et champs POTA/SOTA/WWFF).

#### Le scoreboard en ligne (pendant le concours)

LogX AI peut publier votre score en direct sur contestonlinescore.com, au format « score dynamique N1MM », pour vous comparer à vos rivaux en temps réel. Tout se règle dans **CONFIG**, section **🏆 13. SCOREBOARD & SOUMISSION** : mise en service (**SCOREBOARD EN DIRECT**), intervalle d'envoi (5 minutes par défaut) et catégorie. Le score publié est filtré sur le concours et l'année en cours — un vieux log importé ne gonflera jamais votre total. À savoir : contestonlinescore.com est un service tiers bénévole ; s'il est indisponible, l'envoi échoue silencieusement sans perturber votre trafic, et reprendra tout seul.

#### Le débrief

Le bouton **🎓 DÉBRIEF** (page carte) analyse le concours écoulé. La partie chiffrée est calculée localement et sans IA : meilleures et pires heures, silences de plus de 30 minutes, ODX par bande, kilomètres cumulés, carrés locator et départements travaillés. Si l'assistant IA est configuré (clé API requise), il produit en plus une analyse structurée imposée : trois points forts, trois axes d'amélioration concrets, et ce qui vous a coûté le plus de points — de quoi préparer la revanche.

---
