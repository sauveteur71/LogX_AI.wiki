# Le copilote IA

Le copilote transforme le flot brut de spots, de scores et de règlements en conseils exploitables : « qui appeler maintenant, sur quelle fréquence, pour combien de points ». C'est la **seule** fonction du logiciel qui nécessite une clé API auprès d'un fournisseur d'IA — tout le reste (log, score, carte, cluster, QSL, diplômes, exports) fonctionne sans. Le texte d'aide du champ le dit exactement : « Indispensable pour utiliser le copilote IA — reste stockée uniquement sur ton poste, jamais partagée. Sans elle, le logiciel fonctionne normalement, seul le copilote IA est indisponible. »

### 13.1 Choisir son fournisseur

Dans CONFIG, carte **15. ASSISTANT IA**, six fournisseurs sont proposés, chacun avec ses modèles :

| Carte | Modèles proposés |
|---|---|
| 🤖 **Claude** / Anthropic | Claude Sonnet 4.6 (recommandé) · Claude Opus 4.8 (puissant) · Claude Haiku 4.5 (rapide) |
| 💚 **ChatGPT** / OpenAI | GPT-4o (recommandé) · GPT-4o mini (rapide/économique) · o1-mini (raisonnement) |
| 🔵 **Gemini** / Google | Gemini 2.0 Flash (recommandé) · Gemini 2.5 Pro (puissant) · Gemini 1.5 Flash (rapide) |
| 🇫🇷 **Mistral AI** / France | Mistral Large (recommandé) · Mistral Small (rapide/économique) |
| ⚡ **Grok** / xAI | Grok 4.5 (recommandé) · Grok 4.3 (contexte long, 1M tokens) · Grok Build 0.1 (économique) |
| 🐋 **DeepSeek** | DeepSeek V4 Flash (recommandé/rapide) · DeepSeek V4 Pro (puissant) |

Une clé API s'obtient sur le site du fournisseur choisi (compte développeur, souvent payant à l'usage — quelques centimes par analyse en pratique). Collez-la dans le champ **CLÉ API** ; le format attendu s'affiche en exemple (sk-ant-api03-…, sk-…, AIza…, xai-…). La note sous le champ précise : « Stockée localement par fournisseur — jamais partagée ». Chaque fournisseur mémorise **sa** clé : vous pouvez basculer de Claude à Mistral puis revenir sans jamais resaisir. Les appels partent toujours de votre poste, via le serveur local, directement vers le fournisseur choisi — aucun intermédiaire.

### 13.2 Ce que le chat sait déjà tout seul

Dans l'onglet **CARTE IA**, vous posez votre question et c'est tout : le contexte est assemblé automatiquement à chaque analyse, vous n'avez **rien à copier-coller**. L'IA reçoit :

- votre station : indicatif, locator, coordonnées, puissance, QRP/portable, votre record DX réel par bande, la position de la Lune si vous faites de l'EME ;
- le concours actif avec ses règles officielles complètes : dates calculées automatiquement, barème, stratégie (des blocs dédiés existent pour CQ WW, IARU VHF/UHF, Rallye des Points Hauts, ARRL Field Day, CQ WPX, REF HF…) ;
- vos bandes et modes actifs, vos seuils DX par bande ;
- le terrain en temps réel : score et QSO par bande, les 30 derniers QSO du log partagé multi-op, les spots cluster par bande avec le marquage « ✓FAIT » sur ceux déjà travaillés, les mentions ON4KST, les ouvertures de propagation par région, et une vérification croisée des locators (log contre cluster) qui signale les anomalies ;
- un guide d'utilisation du logiciel — vous pouvez donc aussi lui demander « où est le bouton pour… ».

La réponse suit un format imposé : une liste **📡 CONTACTS À FAIRE** classée #1 à #5, deux lignes par station avec la fréquence exacte, les points rapportés, le cap antenne et un niveau de confiance. Des boutons rapides évitent même de taper : **ANALYSER**, **SCORE**, **SPOTS**, **PROP**, **MULTS**, **RÉSUMÉ**.

### 13.3 Le débrief post-concours

Après le concours, cliquez sur **DÉBRIEF** (infobulle : « Analyse du concours écoulé : points forts, axes d'amélioration, ce qui a coûté des points »). Le logiciel calcule d'abord lui-même des statistiques exactes — QSO par heure, répartition par bande, meilleurs DX, kilomètres, périodes de silence — puis les transmet à l'IA qui en fait le récit. Les chiffres viennent donc toujours de vos données, jamais de l'imagination du modèle.

### 13.4 L'analyse de règlement

Fonction précieuse avant un concours inconnu : donnez au copilote le règlement officiel (adresse web, PDF — y compris scanné ou plein de tableaux, envoyé tel quel au modèle chez Anthropic — dans n'importe quelle langue), et il produit une définition de concours en français, prête pour le moteur de score. Le résultat passe par une **passe de vérification adversariale** sur huit pièges classiques des règlements réels : restrictions de participants, périodes off-time, multiplicateurs pondérés par bande, contenu exact de l'échange, dates et week-ends, QTC, date limite et format du log. Vous recevez la proposition accompagnée de citations du texte original et d'avertissements.

**Rien n'est enregistré automatiquement** : la relecture humaine est obligatoire, et c'est vous qui validez l'enregistrement. Une IA peut se tromper sur un règlement ambigu — les citations sont là pour que vous vérifiiez.

### 13.5 L'aide sur la configuration — avec ou sans clé

La page CONFIG offre deux niveaux d'aide :

1. Un **« ? »** à côté de chaque champ connu : explication immédiate tirée d'une base locale d'environ 170 fiches — **sans réseau ni clé API**, dès le premier lancement.
2. Le bouton flottant **Assistant** : un panneau de questions libres. Il cherche d'abord dans la base locale ; si une clé IA est renseignée, il peut poser la question au copilote (réponse courte, limitée aux champs réellement présents dans le formulaire). Sans clé, il vous répond avec la base locale et vous indique, le cas échéant : « …configure une clé API (étape PROPAGATION → COPILOTE IA) pour que je puisse répondre plus librement. »

### 13.6 Le copilote d'émission (FT8, CW, SSB) — sans clé API

À ne pas confondre avec le copilote de chat ci-dessus : le **copilote d'émission** prépare le prochain message à envoyer et **ne nécessite aucune clé API** — c'est de la logique de protocole déterministe, pas un appel à un modèle de langage. Il fonctionne donc dès le premier lancement, hors ligne.

- **En FT8**, sur un décodage « pour moi », il calcule la réponse standard et la propose dans la barre d'émission ; un niveau « Copilote auto » peut émettre après un délai réglable **sauf annulation**. Détails et garde-fous : voir [Modes numériques](Modes-Numeriques).
- **En CW et en SSB**, quand l'indicatif du correspondant est résolu (lookup), il prépare l'échange à envoyer — **proposition seule**, jamais de déclenchement automatique.

Le principe reste le même partout : **l'IA prépare, l'humain valide**. Toute émission déclenchée via le copilote FT8 est en outre inscrite dans un journal d'audit consultable.
