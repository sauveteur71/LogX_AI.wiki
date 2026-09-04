# Modes numériques : FT8, RTTY et SSTV natifs

LogX AI décode et émet le **FT8**, le **RTTY** et la **SSTV** directement dans votre navigateur, sans logiciel tiers (WSJT-X, JTDX ou MSHV pour le FT8 ; MMSSTV ou RX-SSTV pour les images) — pas d'installation supplémentaire, pas de câble virtuel VB-CABLE à configurer pour la réception (l'audio de la radio suffit). Chaque mode s'ouvre dans sa **propre fenêtre de navigateur**, déplaçable où vous voulez, y compris sur un second écran.

Le **CW**, lui, reste dans son panneau flottant existant à l'intérieur de LOGBOOK — son fonctionnement (décodage continu, keyer, macros F1-F8) diffère trop d'un mode « cycle strict + décodage indépendant » pour justifier une fenêtre séparée.

## Y accéder

Onglet **MODE NUMÉRIQUE** de la barre de navigation (remplace l'ancien accès direct à FT8) : une page d'accueil liste les modes disponibles (FT8, RTTY, SSTV), chacun avec un bouton **Ouvrir en fenêtre détachée**.

## FT8 natif

Décodeur/émetteur FT8 complet, avec son propre codec (empaquetage, CRC-14, LDPC) et sa propre synthèse/démodulation audio — testés indépendamment, pas une adaptation d'un decodeur tiers.

- **Réception** : choix du périphérique d'entrée — l'**écoute démarre toute seule** dès qu'il est connu (le bouton ne sert plus qu'à couper puis reprendre). L'entrée et la sortie du **même appareil physique** s'appairent automatiquement (fini l'entrée qui tombe sur le micro du PC au lieu du CODEC USB de la radio). Un **vu-mètre de niveau RX** (0-80 dB, repère WSJT-X) aide à régler le volume d'entrée : trop bas (orange) = rien ne décode, saturé (rouge) = décodage dégradé. Chute d'eau (waterfall) + tableau des décodages (heure UTC, fréquence Hz, DT, **SNR en dB**, message). Un cycle dure 15 s comme le standard FT8 ; le calcul peut mettre 1-3 s à s'afficher après la fin du cycle, ce qui est normal.
- **CQ entendus** (colonne de gauche) : liste des indicatifs ayant appelé CQ pendant la session, les plus récents en premier, chacun avec son **SNR** (code couleur par force du signal) — c'est lui qui aide à choisir qui appeler ; cliquer dessus prépare une réponse.
- **Ma station / appel sélectionné** (colonne de droite) : indicatif et locator configurés, bande/fréquence lues depuis le CAT si activé, et pour tout décodage cliqué : distance et cap calculés depuis son locator.
- **Émission** : périphérique de sortie, réglage du ton (Hz, 1500 par défaut), case **Activer l'émission** (doit être cochée pour débloquer le bouton Envoyer), champ de message libre (ex. `CQ F4GLD JN18`). Un message programmé part toujours calé sur le prochain créneau UTC de 15 s, jamais immédiatement.
- **Log automatique** : après un échange RRR/73 détecté, une invite propose d'ajouter le QSO au carnet en un clic, avec les reports **réellement échangés** pendant le QSO. Si ce correspondant vient d'être enregistré depuis cette page, l'invite le dit — elle n'est pas identique à la première. Le journal des QSO de la session reste visible dans la colonne de droite.
### Mode d'envoi : ce qui part sur l'air, et sur quel geste

Le sélecteur **MODE D'ENVOI**, sous le champ de message, décide de la suite. Lisez-le avant votre premier essai en émission.

| Mode | Ce qu'il fait |
|---|---|
| **Manuel** *(par défaut)* | Un message par action. Rien ne s'enchaîne. |
| **Assisté** | Prépare le message juste (grille, report, RRR, 73) et **attend** que vous appuyiez sur Envoyer. |
| **Séquenceur** | Déroule le QSO complet tout seul — appel, grille, reports, RRR, 73 — **relance** tant que la station n'a pas répondu, et enregistre le contact au carnet. |
| **Copilote** | Sur un décodage « pour moi », l'IA calcule la réponse standard (grille → report → R+report → RR73…) et la **propose** dans la barre d'émission ; c'est vous qui appuyez sur ÉMETTRE. **Jamais d'émission spontanée.** Une file d'attente gère le pile-up (priorité : station cliquée > nouveau DXCC > premier arrivé) et oublie les stations qui ne rappellent plus. |
| **Copilote auto** | Comme Copilote, mais **émet après un délai réglable** (3, 5, 8 ou 12 s) **sauf si vous annulez** dans la fenêtre — un décompte reste affiché, STOP TX ou ÉMETTRE reprennent la main. C'est le **seul** mode où l'IA déclenche elle-même l'émission, et il faut l'avoir explicitement choisi. |

> 🧾 **Traçabilité copilote.** Chaque émission déclenchée par le copilote (manuelle ou après délai) est **gravée dans un journal d'audit** côté serveur, tout comme le QSO finalement enregistré — consultable dans le panneau repliable **« Journal d'émission »** de la page FT8, même après avoir fermé le navigateur. Le copilote prépare et, au plus, temporise ; la décision reste tracée et réversible.

> ⚠️ **Le séquenceur émet sans intervention.** Une fois lancé, il transmet de lui-même sur plusieurs créneaux successifs. C'est le but ; encore faut-il le savoir. Ne l'armez pas sur une station que vous ne surveillez pas, et vérifiez que votre indicatif et votre locator sont justes avant de le lancer.

### Sécurité d'émission

**Un seul geste autorise l'émission : cocher « Activer l'émission ».** Tant que la case est décochée, rien ne part sur l'air, quel que soit le mode d'envoi choisi. C'est cette case, et elle seule, qui arme la radio — le mode d'envoi ne décide que de ce qui se passe *ensuite*.

Un message programmé part toujours calé sur le prochain créneau UTC de 15 s, jamais immédiatement : vous avez toujours quelques secondes pour changer d'avis.

**Cinq façons d'arrêter le séquenceur**, toutes équivalentes :

- la touche **Échap** ;
- le bouton **■ STOP SÉQUENCE** ;
- décocher **Activer l'émission** ;
- couper l'écoute ;
- changer de mode d'envoi.

Il s'arrête aussi **de lui-même** dans deux cas : au bout du nombre de relances que vous avez fixé, et si la station appelée répond à quelqu'un d'autre.

### Ton d'émission et propreté du signal

Un ton d'émission **sous 1500 Hz** voit son harmonique 2 tomber dans la passe-bande de la radio et partir sur l'air comme parasite. La page vous prévient et chiffre la fréquence exacte du parasite pour le ton choisi.

L'option **Ton propre (décalage VFO)**, désactivée par défaut, décale la fréquence de la radio pendant l'émission pour que le ton audio reste entre 1500 et 2000 Hz, puis la restaure. La fréquence réellement émise ne change pas. Elle nécessite le pilotage CAT.

## RTTY natif

Décodeur/émetteur RTTY (Baudot/ITA2), câble virtuel ou interface dédiée depuis la radio (jamais le micro du PC).

- **Réception** : périphérique d'entrée, réglage Mark/Shift en Hz (2125/170 par défaut, le standard amateur), bouton **▶ Démarrer**. Rester à moins de 50 Hz du signal, au-delà le décodage se dégrade.
- **Passage rapide vers LOGBOOK** : cliquer un indicatif décodé dans le texte reçu l'envoie directement dans le champ de saisie du carnet — c'est ce geste qui fait la vitesse en RTTY. Le pont technique passe par le même mécanisme que le panadapter (`BroadcastChannel`), donc ça fonctionne même si LOGBOOK est ouvert dans une autre fenêtre.
- **Émission** : périphérique de sortie, case **Activer l'émission**, quatre macros prêtes à l'emploi (CQ, ÉCHANGE = report + numéro de série, TU, AGN?), et un champ de texte libre. `{CALL}`/`{LOC}` dans les macros se remplissent depuis votre configuration ; `{NR}` (numéro de série) reste vide dans cette fenêtre détachée — le taper à la main si besoin, LOGBOOK garde son propre suivi du numéro de série.

## SSTV native

LogX AI **reçoit et émet des images SSTV** dans le navigateur, sans MMSSTV ni RX-SSTV. La page **Décodeur/émetteur SSTV** (depuis MODE NUMÉRIQUE) reconnaît **automatiquement le mode** à la réception grâce à l'en-tête VIS transmis en début d'image — vous n'avez rien à régler pour recevoir.

**23 modes** décodés et encodés, couvrant les familles courantes :

| Famille | Modes |
|---|---|
| **Martin** | M1, M2, M3, M4 |
| **Scottie** | S1, S2, S3, S4, DX |
| **Robot couleur** | 36, 72 |
| **Robot noir & blanc** | 8, 12, 24 |
| **PD** | PD50, PD90, **PD120** (le mode de l'ISS), PD160, PD180, PD240, PD290 |
| **Wraase** | SC2-120, SC2-180 |

- **Réception** : choix du périphérique d'entrée, chute d'eau, et l'image se construit ligne à ligne à mesure qu'elle arrive. Le mode est détecté seul ; la dérive d'horloge entre cartes son (l'image « penchée ») est corrigée en continu.
- **Émission** : choix du mode dans le sélecteur, puis l'image part sur l'air (le PTT dépend de votre configuration radio, comme pour les autres modes numériques).

Les durées de chaque mode sont sourcées sur la spécification de référence N7CXI (« Proposal for SSTV Mode Specifications », Dayton 2000) et recoupées avec plusieurs implémentations indépendantes (MMSSTV, sstv-handbook, pySSTV) — aucune valeur devinée.

## Et le pont WSJT-X existant ?

Le décodeur natif ne remplace pas le pont WSJT-X (ou JTDX/MSHV) déjà existant : si vous préférez continuer à utiliser WSJT-X pour le décodage FT8/FT4 et laisser LogX AI se contenter de logger automatiquement les QSO confirmés, cette intégration reste disponible et inchangée (voir la configuration de la passerelle réseau ADIF dans CONFIG). Les deux approches coexistent : natif pour ne rien installer d'autre, pont WSJT-X pour qui a déjà son propre décodeur réglé à sa convenance.
