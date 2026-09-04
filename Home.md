# LogX AI — Wiki

**Le premier logbook de contest radioamateur qui lit un règlement et s'adapte tout seul.**

Un copilote IA en temps réel recommande le prochain meilleur QSO, un moteur de score générique s'auto-configure sur n'importe quel concours, et tout tourne en local — sans cloud obligatoire, sans abonnement.

Ce wiki reprend le [guide utilisateur](https://github.com/sauveteur71/LogX_AI/blob/main/docs/GUIDE_UTILISATEUR.md) du dépôt, découpé en pages pour la navigation — voir la barre latérale à droite. Pour le code, la roadmap et le journal des modifications, direction le [README du dépôt](https://github.com/sauveteur71/LogX_AI#readme).

## Par où commencer ?

| Vous voulez... | Page |
|---|---|
| Installer LogX AI et le lancer pour la première fois | [Installation](Installation) |
| Logger votre premier QSO en 5 minutes | [Prise-en-main](Prise-en-main) |
| Comprendre les 4 modes (simple, concours, expédition, radioclub) | [Modes-utilisation](Modes-utilisation) |
| Régler votre station, radio, ampli, rotor... | [Configuration](Configuration) |
| Utiliser l'écran de saisie au quotidien | [Logbook-quotidien](Logbook-quotidien) |
| Dérouler un concours du début à la fin | [Faire-un-concours](Faire-un-concours) |
| Piloter la radio par CAT/Hamlib/TCI | [Piloter-sa-radio](Piloter-sa-radio) |
| Décoder/émettre en FT8, RTTY ou SSTV sans logiciel tiers | [Modes-Numeriques](Modes-Numeriques) |
| Lire la propagation, chasser le DX, écouter à distance | [Cartes-Propagation-Chasse](Cartes-Propagation-Chasse) |
| Activer un sommet/parc en POTA, SOTA, WWFF, IOTA, WCA | [Portable-POTA-SOTA](Portable-POTA-SOTA) |
| Faire tourner un radioclub ou une expédition à plusieurs postes | [Multi-poste-Expedition-Radioclub](Multi-poste-Expedition-Radioclub) |
| Suivre vos diplômes, QSL et votre historique à vie | [Diplomes-QSL-Historique](Diplomes-QSL-Historique) |
| Comprendre ce que fait le copilote IA | [Copilote-IA](Copilote-IA) |
| Importer/exporter vos données (ADIF, Cabrillo, EDI...) | [Import-Export-Donnees](Import-Export-Donnees) |
| Résoudre un problème courant | [Depannage](Depannage) |
| Savoir ce qu'est LogX AI en deux minutes | [Presentation](Presentation) |

## Fonctionnalités en un coup d'œil

- **41 concours intégrés** (REF, IARU R1, CQ WW/WPX, ARRL DX/FD, SOTA/POTA, WAE, UBA, Russian DX, All Asian, Stew Perry, ARRL 10/160m…) + le calendrier mondial WA7BNM au complet.
- **Copilote IA en session** : recommandation RUN vs Search & Pounce, plan de bande, impact score de chaque spot.
- **FT8, RTTY et SSTV natifs dans le navigateur** : décodage/émission sans logiciel tiers (WSJT-X, MMSSTV…), chacun en fenêtre détachable. SSTV : 23 modes, reconnaissance automatique (VIS).
- **VOACAP point-à-point** : vrai moteur de prévision de propagation (NTIA/ITS) entre votre station et n'importe quel point du globe.
- **Onglet PROPAG** : ouvertures par bande, cluster filtré bande **et** mode, carrés, concours actifs, la bande se choisit à la main ou suit la radio.
- Radio CAT via Hamlib/rigctld, TCI, pont WSJT-X ; pilotage ampli et rotor ; **Wait & Pounce** en FT8/FT4 à quatre niveaux.
- Band map, bandscope, chute d'eau, décodeur CW ; clusters DX multi-sources, RBN, PSK Reporter.
- **Panadapter** : spectre + chute d'eau (audio, CI-V Icom, ou flux TCI).
- Callbook (QRZ/HamQTH/HamDB), historique d'indicatifs, DXCC/pays.
- POTA/SOTA/IOTA/WWFF/WCA, suivi ZONES TRAVAILLÉES (France et hors France), diplômes, satellites.
- Export Cabrillo v3 / ADIF 3 / EDI, upload eQSL/ClubLog/LoTW, scoreboard en direct, **designer de carte QSL imprimable**.
- Annuaire WebSDR vivant (~880 récepteurs, carte cliquable).
- Local-first : serveur local (port 8080), fonctionne hors connexion Internet, multi-poste sur le WiFi local.
- Interface en 8 langues, mode débutant/expert.

## Ressources complémentaires

- [Guide utilisateur complet (Markdown, dans le dépôt)](https://github.com/sauveteur71/LogX_AI/blob/main/docs/GUIDE_UTILISATEUR.md)
- [Journal des modifications](https://github.com/sauveteur71/LogX_AI/blob/main/docs/CHANGELOG.md)
- [PRD / roadmap](https://github.com/sauveteur71/LogX_AI/blob/main/docs/LogX_AI_PRD.md)
- [Guide CAT microHAM](https://github.com/sauveteur71/LogX_AI/blob/main/docs/GUIDE_CAT_MICROHAM.md)
- [Dernière version](https://github.com/sauveteur71/LogX_AI/releases/latest)
- [Signaler un problème](https://github.com/sauveteur71/LogX_AI/issues)
