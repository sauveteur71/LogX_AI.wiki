# Modes numériques : FT8 et RTTY natifs

Depuis le 11/08/2026, LogX AI décode et émet le **FT8** et le **RTTY** directement dans votre navigateur, sans WSJT-X, JTDX, MSHV ni aucun logiciel tiers — pas d'installation supplémentaire, pas de câble virtuel VB-CABLE à configurer pour la réception (l'audio de la radio suffit). Chaque mode s'ouvre dans sa **propre fenêtre de navigateur**, déplaçable où vous voulez, y compris sur un second écran.

Le **CW**, lui, reste dans son panneau flottant existant à l'intérieur de LOGBOOK — son fonctionnement (décodage continu, keyer, macros F1-F8) diffère trop d'un mode « cycle strict + décodage indépendant » pour justifier une fenêtre séparée.

## Y accéder

Onglet **MODE NUMÉRIQUE** de la barre de navigation (remplace l'ancien accès direct à FT8) : une page d'accueil liste les deux modes disponibles, chacun avec un bouton **Ouvrir en fenêtre détachée**.

## FT8 natif

Décodeur/émetteur FT8 complet, avec son propre codec (empaquetage, CRC-14, LDPC) et sa propre synthèse/démodulation audio — testés indépendamment, pas une adaptation d'un decodeur tiers.

- **Réception** : choix du périphérique d'entrée, bouton **▶ Écouter**, chute d'eau (waterfall) + tableau des décodages (heure UTC, fréquence Hz, score, message). Un cycle dure 15 s comme le standard FT8 ; le calcul peut mettre 1-3 s à s'afficher après la fin du cycle, ce qui est normal.
- **CQ entendus** (colonne de gauche) : liste des indicatifs ayant appelé CQ pendant la session, les plus récents en premier — cliquer dessus prépare une réponse.
- **Ma station / appel sélectionné** (colonne de droite) : indicatif et locator configurés, bande/fréquence lues depuis le CAT si activé, et pour tout décodage cliqué : distance et cap calculés depuis son locator.
- **Émission** : périphérique de sortie, réglage du ton (Hz, 1500 par défaut), case **Activer l'émission** (doit être cochée pour débloquer le bouton Envoyer), champ de message libre (ex. `CQ F4GLD JN18`). Un message programmé part toujours calé sur le prochain créneau UTC de 15 s, jamais immédiatement.
- **Log automatique** : après un échange RRR/73 détecté, une invite propose d'ajouter le QSO au carnet en un clic ; le journal des QSO de la session reste visible dans la colonne de droite.
- **Sécurité** : aucune émission automatique sans confirmation humaine. Chaque transmission part d'un clic explicite sur Envoyer — pas de séquenceur qui boucle seul.

## RTTY natif

Décodeur/émetteur RTTY (Baudot/ITA2), câble virtuel ou interface dédiée depuis la radio (jamais le micro du PC).

- **Réception** : périphérique d'entrée, réglage Mark/Shift en Hz (2125/170 par défaut, le standard amateur), bouton **▶ Démarrer**. Rester à moins de 50 Hz du signal, au-delà le décodage se dégrade.
- **Passage rapide vers LOGBOOK** : cliquer un indicatif décodé dans le texte reçu l'envoie directement dans le champ de saisie du carnet — c'est ce geste qui fait la vitesse en RTTY. Le pont technique passe par le même mécanisme que le panadapter (`BroadcastChannel`), donc ça fonctionne même si LOGBOOK est ouvert dans une autre fenêtre.
- **Émission** : périphérique de sortie, case **Activer l'émission**, quatre macros prêtes à l'emploi (CQ, ÉCHANGE = report + numéro de série, TU, AGN?), et un champ de texte libre. `{CALL}`/`{LOC}` dans les macros se remplissent depuis votre configuration ; `{NR}` (numéro de série) reste vide dans cette fenêtre détachée — le taper à la main si besoin, LOGBOOK garde son propre suivi du numéro de série.

## Et le pont WSJT-X existant ?

Le décodeur natif ne remplace pas le pont WSJT-X (ou JTDX/MSHV) déjà existant : si vous préférez continuer à utiliser WSJT-X pour le décodage FT8/FT4 et laisser LogX AI se contenter de logger automatiquement les QSO confirmés, cette intégration reste disponible et inchangée (voir la configuration de la passerelle réseau ADIF dans CONFIG). Les deux approches coexistent : natif pour ne rien installer d'autre, pont WSJT-X pour qui a déjà son propre décodeur réglé à sa convenance.
