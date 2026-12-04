# LEGO Harry Potter : Années 1 à 4 — Trainer v1.0.0

Trainer solo externe pour **LEGO Harry Potter : Années 1 à 4** (PC 2010, Steam 21130, build 660).
Un seul exécutable : `dist\LegoHarryPotterAnnees1a4Trainer.exe`. Aucun fichier à importer, aucune installation de Cheat Engine.

## Utilisation

1. Lancez le jeu, ou lancez d'abord le trainer : il détecte le jeu automatiquement.
2. Activez les cheats avec les interrupteurs ou les raccourcis. Les raccourcis se modifient dans l'interface.
3. L'interface affiche en permanence l'indicateur de connexion, le niveau en cours et l'état réel de chaque cheat, relu dans le jeu.

| Raccourci | Cheat |
|---|---|
| Num 1 | Invincibilité |
| Num 2 | Pièces LEGO MAX |
| Num 3 | Élimination en un coup |
| Num 4 | Aimant à pièces |
| Num 5 | Sorcier véritable instantané |
| Num 6 | Protection contre les chutes |
| Num 7 | Magie rapide |
| Num 8 | Excavation rapide |
| Num 9 | Détecteur de briques dorées |
| Num 0 | Détecteur de briques rouges |
| Num + | Détecteur de personnages |
| Num − | Détecteur d'écussons de Poudlard |
| Num . | Tout désactiver |

## Fonctionnement (mécanismes réels du jeu)

Tout est résolu **au lancement, dans le processus du jeu**, à partir de signatures d'instructions. Le code du jeu est chiffré sur disque (SteamStub), il a donc été analysé en mémoire. Aucune adresse n'est codée en dur. Si une signature ne correspond plus (autre version du jeu), le cheat concerné passe en « indisponible » au lieu d'écrire au hasard.

### Bonus natifs (briques rouges)

Le jeu teste ses bonus avec deux fonctions : `IsCheatActive` et le masque `CheatFlags`. Le trainer les redirige vers un petit stub qui ajoute les bonus forcés **sans toucher à la liste des bonus débloqués ni à la sauvegarde**. Ce sont donc les vrais effets du jeu, et ils fonctionnent même si la brique rouge n'a pas été trouvée. À la désactivation, les fonctions d'origine sont remises octet pour octet.

| Cheat | Bonus natif utilisé |
|---|---|
| Invincibilité | « Invincibilité » (`CHEAT_INVINCIBILITY`). Les cœurs ne baissent plus et le maximum n'est pas modifié. |
| Aimant à pièces | « Aimant à Pièces » (`CHEAT_STUD_MAGNET`) |
| Protection contre les chutes | « Rescousse de chute » (`CHEAT_DOOMEDRECOVERY`). Le personnage est récupéré sans perte, avec la réapparition normale du jeu. |
| Magie rapide | « Magie rapide » (`CHEAT_FASTMAGIC`) |
| Excavation rapide | « Creuser Rapidement » (`CHEAT_FASTDIG`) |
| Détecteurs | « Brique Dorée », « Brique Rouge », « Jeton Personnage », « Emblèmes Poudlard » (`*_DETECTOR`) |

### Cheats propres au trainer

| Cheat | Mécanisme |
|---|---|
| Pièces LEGO MAX | Le solde global (sauvegarde, entier 64 bits) est maintenu à **9 223 372 036 854 775 807**. C'est la valeur à laquelle la fonction d'ajout de pièces du jeu sature. Les 6 instructions qui débitent le solde lors d'un achat sont neutralisées pendant l'activation, donc le compteur ne bouge pas pendant un achat. Le compteur propre au niveau (score, Sorcier véritable) n'est pas touché. À la désactivation, le solde d'origine est rendu. |
| Sorcier véritable instantané | Chaque niveau a son propre seuil de Sorcier véritable (Histoire / Jeu libre). Le trainer complète le compteur de pièces **du niveau** jusqu'à ce seuil. Le jeu valide alors lui-même le statut et l'enregistre normalement en fin de niveau. Les niveaux sans jauge sont ignorés. |
| Élimination en un coup | La fonction native qui retire les cœurs reçoit, pour les **ennemis ordinaires** (personnages « baddie » non joueurs), un nombre de coups égal aux cœurs restants. Les animations, les butins et les morts restent ceux du jeu. |

### Boss et phases

- Pendant une phase d'invulnérabilité, le jeu refuse lui-même tout dégât (`SetTakeNoDamage`). Le trainer ne contourne jamais cette protection.
- Les personnages que les scripts protègent de la mort (`PreventKill`, utilisé par les boss) gardent les dégâts normaux du jeu, phase par phase. Aucune phase, transition ou cinématique n'est sautée.
- **Limite connue :** pour ces boss, le trainer n'inflige pas de dégâts supplémentaires dans une phase. Forcer la mort d'un personnage protégé par script risque de bloquer la progression.

### Ce que le trainer ne fait jamais

- Débloquer des personnages, des niveaux ou des sorts.
- Modifier les énigmes ou la progression de l'histoire.
- Écrire la liste des bonus débloqués dans la sauvegarde.

## État de vérification

- ✅ Toutes les signatures ont été résolues sur la build 660 (SHA-256 `6ee3dc4c…4b00`) et recoupées avec le désassemblage.
- ✅ Les tests sur le processus réel ont été faits en niveau (Y1ForestStory) :
  - Pièces MAX : solde relu à 9 223 372 036 854 775 807, 11/11 sites d'achat neutralisés, puis solde d'origine et code d'origine restaurés.
  - Sorcier véritable : 420 → 70 000 / 70 000 pièces de niveau.
  - Élimination en un coup : redirection posée, relue, puis retirée.
  - Bonus natifs : stub installé, relu et relâché sans plantage.
- ⚠️ **Les effets à l'écran n'ont pas encore tous été observés en jouant.** Merci de tester et de signaler tout problème.

## Mises à jour automatiques

- Au démarrage, le trainer vérifie le manifeste et installe seul une nouvelle version. Ensuite, il revérifie toutes les 30 minutes et affiche un bandeau « Installer » si une version est sortie entre-temps.
- Contrôles :
  - Manifeste signé ECDSA P-256, fichier contrôlé par taille et SHA-256.
  - Échange de l'EXE avec contrôle de santé et retour automatique à l'ancienne version si la nouvelle ne démarre pas.
  - Une version qui a échoué, ou qu'on a quittée avec « Restaurer la version précédente », n'est plus réinstallée automatiquement. Le bouton « Vérifier » la propose toujours.
- Canal : `https://github.com/JbOfficiel/LegoHarryPotterAnnees1a4Trainer/releases/latest/download/update.json`.
- Pour publier une version :
  1. `dotnet publish src\LegoHarryPotterAnnees1a4Trainer -c Release -p:Version=X.Y.Z -o dist`
  2. `tools\ReleaseTool sign <clé> dist\LegoHarryPotterAnnees1a4Trainer.exe X.Y.Z <url de l'exe> dist\update.json "notes"`
  3. Mettre l'exe et `update.json` dans une release GitHub `vX.Y.Z`.
- La clé privée est dans `%APPDATA%\LegoHarryPotterAnnees1a4Trainer-Release\keys\`. **Ne jamais la partager.**
- Test de bout en bout : `tools\test-updater.ps1`. Il couvre mise à jour, installateur cassé, version défaillante, retour manuel et redémarrage.

## Fichiers

- `src\Trainer.Core` : accès mémoire, signatures, bonus natifs, données du jeu, cheats.
- `src\LegoHarryPotterAnnees1a4Trainer` : interface WPF, raccourcis, paramètres, mises à jour.
- `tools\` : `ReleaseTool` (signature), `Probe` (tests en direct), scripts d'analyse Python.
- `analysis\` : dump mémoire, chaînes, sauvegarde d'origine (`save-backup-2026-12-04`).
