# Les quatre modes d'utilisation

Le mode d'utilisation adapte toute l'interface à ce que vous faites réellement : un chasseur de DX n'a pas besoin d'un numéro de série, un radioclub a besoin de 40 boutons d'opérateurs. Vous le choisissez en tête de la page **⚙ CONFIG**, sélecteur **MODE D'UTILISATION**, et vous pouvez en changer à tout moment.

### Les quatre modes

| Mode (libellé exact) | Pour quoi faire | Concours | Opérateurs | Ce que ça change |
|---|---|---|---|---|
| **📋 LOGBOOK SIMPLE — chasse DX / trafic courant, sans concours** | Le trafic de tous les jours | Aucun | 1 | Tout ce qui est lié au score disparaît (bannière score, numéro de série, récap par bande, classement, bouton d'archivage). Bandes et modes librement réglables. Le journal affiché est votre journal personnel **complet**. Un doublon (même indicatif, même bande) n'est ni bloqué ni signalé — recontacter une station au fil des années est normal ; le panneau « Déjà contacté » affiche de toute façon votre historique avec cette station. Suffixes acceptés dans l'indicatif : /P, /M, /MM, /AM, ou préfixe pays (ex. EA/F4GLD). |
| **🏆 CONCOURS — règlement, échange, scoring, multiplicateurs** | Participer à un concours (mode par défaut) | Obligatoire | Jusqu'à 5 | Toutes les fonctions de rythme et de score sont actives. Le logbook n'affiche que les QSO de l'édition en cours du concours (voir la portée ci-dessous). |
| **📡 EXPÉDITION / PORTABLE — pile-up, multi-poste** | POTA, SOTA, IOTA, WWFF, phares, châteaux, ou toute sortie portable | Optionnel | Jusqu'à 5 | Saisie simplifiée « juste indicatif + RST » pré-activée. La catégorie **🏝️ 14. Expédition / Portable** permet de choisir le **PROGRAMME** (POTA, SOTA, IOTA, WWFF, ARLHS, WCA — chacun avec son minimum de QSO pour valider) et **MA RÉFÉRENCE**, avec vérification du format et, pour POTA, SOTA, WWFF, IOTA et WCA, contrôle de l'existence de la référence dans la vraie base du programme (ARLHS : vérification du format uniquement, sans base embarquée). Le logbook affiche une barre de progression vers la validation et un compteur de contacts parc-à-parc. |
| **🏛️ RADIOCLUB — plusieurs postes, jusqu'à 40 opérateurs** | Concours de club, opérateurs qui se relaient | Obligatoire | Jusqu'à 40 | Section **POSTES RADIO** visible (déclarez les postes physiques du club). Le logbook affiche un bouton par opérateur réel, généré depuis la configuration. |

Deux précisions honnêtes :

- **Passer en 📋 LOGBOOK SIMPLE décoche toutes les bandes et tous les modes.** C'est volontaire, et cela ne se produit qu'au moment du changement : le but est de repartir d'une page blanche plutôt que d'hériter des bandes imposées par votre dernier concours. Recochez ce que vous pratiquez à l'étape des filtres.
- Ce réglage fait partie de la **configuration de la station** : il est partagé par tous les postes du réseau. À l'inverse, le thème jour/nuit et le mode débutant/expert sont des préférences propres à chaque navigateur.

### La portée « concours + année » : une vue filtrée, jamais une perte

C'est le point le plus important à comprendre : **il n'y a qu'un seul journal de trafic**. Chaque QSO logué pendant un concours porte une étiquette invisible « tel concours, telle année ».

- En mode **🏆 CONCOURS**, le logbook n'affiche que les QSO de l'édition active (le même concours l'an dernier est une édition distincte — les scores ne se mélangent pas d'une année sur l'autre).
- Un QSO sans étiquette — import ADIF d'un ancien log, trafic WSJT-X hors concours, votre journal personnel — **ne compte jamais** dans un concours : la carte des multiplicateurs ne sera pas faussement « déjà travaillée » avant votre premier QSO.
- Vos QSO personnels ne sont **pas perdus** quand vous passez en mode concours : ils sont simplement filtrés à l'affichage. Repassez en **📋 LOGBOOK SIMPLE** et le journal complet réapparaît, concours compris.

La barre de statut, sous la navigation, indique en permanence dans quelle vue vous êtes : le nom du concours actif, « aucun concours », ou « logbook simple ».

### Ne pas confondre avec le mode 🎚 DÉBUTANT / EXPERT

C'est un réglage différent, purement d'affichage. Le bouton **🎚 EXPERT** / **🎚 DÉBUTANT** dans l'en-tête de la page **⚙ CONFIG** masque ou révèle les réglages avancés (assistant IA, propagation, clusters, alertes, champs d'export EDI comme le responsable du log ou la section). En mode débutant, ces réglages gardent leurs valeurs par défaut en arrière-plan — rien n'est désactivé, seulement caché. Un court écran d'accueil à la toute première visite de CONFIG permet de choisir directement (habitué à un logiciel de log/concours → expert, nouveau venu → débutant) ; si vous cliquez « Passer », LogX AI choisit débutant si aucun indicatif n'est encore configuré, expert sinon — comme avant. Exception utile : la catégorie **📡 EXPÉDITION / PORTABLE** n'est jamais masquée en affichage débutant, quel que soit le mode d'utilisation actif — pas besoin de repasser en expert pour y accéder.

---
