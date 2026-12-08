# LEGO Harry Potter : Années 1 à 4 — Trainer v1.2.0

Trainer solo externe pour **LEGO Harry Potter : Années 1 à 4**, dans ses deux versions PC :

- **LEGO Harry Potter Collection** (Steam 2950340, build 23239106) : `LHPCR\Years 1-4\harry1.exe`, 64 bits.
- **Jeu PC 2010** (Steam 21130, build 660) : `LEGOHarryPotter.exe`, 32 bits.

Le trainer reconnaît automatiquement la version lancée.
Un seul exécutable : `dist\LegoHarryPotterAnnees1a4Trainer.exe`. Aucun fichier à importer, aucune installation de Cheat Engine.

## Utilisation

1. Lancez le jeu (Collection ou 2010), ou lancez d'abord le trainer : il détecte le jeu automatiquement.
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
| Num * | Magie noire pour tous |
| Num / | Super force pour tous |
| Ctrl + Num 1 | Tous les sorts pour tous |
| Ctrl + Num 2 | Bibliothèques pour tous |
| Num . | Tout désactiver |

## Fonctionnement (mécanismes réels du jeu)

Tout est résolu **au lancement, dans le processus du jeu**, à partir de signatures d'instructions. Aucune adresse n'est codée en dur.

- **Collection** : l'exécutable 64 bits est chargé à une adresse différente à chaque lancement (ASLR). Toutes les adresses sont donc calculées depuis la base du module, en décodant les instructions qui les utilisent.
- **2010** : le code est chiffré sur disque (SteamStub), il a donc été analysé en mémoire.

Les mécanismes sont identiques dans les deux versions ; seuls les emplacements et les offsets diffèrent. Si une signature ne correspond plus (autre version du jeu), le cheat concerné passe en « indisponible » au lieu d'écrire au hasard.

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
| Pièces LEGO MAX | Le solde global (sauvegarde, entier 64 bits) est maintenu à la valeur maximale de la fonction d'ajout de pièces du jeu : **9 223 372 036 854 775 807** en 2010, **9 223 372 036 854 775 800** dans la Collection (le jeu y arrondit le solde à la dizaine ; pendant l'activation, son plafond de saturation est aligné sur cette valeur pour que le compteur ne bouge jamais). Les instructions qui débitent le solde lors d'un achat (6 en 2010, 7 dans la Collection) sont neutralisées pendant l'activation, donc le compteur ne bouge pas pendant un achat. Le compteur propre au niveau (score, Sorcier véritable) n'est pas touché. À la désactivation, le solde d'origine est rendu. |
| Sorcier véritable instantané | Chaque niveau a son propre seuil de Sorcier véritable (Histoire / Jeu libre). Le trainer complète le compteur de pièces **du niveau** jusqu'à ce seuil. Le jeu valide alors lui-même le statut et l'enregistre normalement en fin de niveau. Les niveaux sans jauge sont ignorés. |
| Élimination en un coup | Le gestionnaire de coups du jeu calcule « PV restants = PV − dégâts du coup ». S'il obtient 0, il lance lui-même son chemin de mort : tous les cœurs retirés, animation, pièces, mort native. Pour les **ennemis ordinaires** (personnages « baddie » non joueurs) touchés par une attaque qui fait des dégâts, le trainer fait valoir 0 à ce point de décision. Les branches « coup qui blesse » et « coup étourdissant » de la fonction qui retire les cœurs sont traitées de la même façon. Les autres retraits de cœurs (scripts, PV fixés par le jeu) ne sont pas touchés. Les boss sont exclus (voir plus bas). |

### Capacités de personnages

Chaque fiche de personnage du jeu contient un masque de capacités de 64 bits (`fiche+0x90` en 2010, `fiche+0xA8` dans la Collection). Le trainer ajoute à **chaque personnage contrôlé**, y compris après un changement de personnage, les marques que le jeu donne lui-même aux personnages concernés :

| Cheat | Marques ajoutées | Personnages d'origine |
|---|---|---|
| Magie noire pour tous | bit 54 du masque | Rogue, Quirrell, Lucius Malfoy |
| Super force pour tous | bit 44 du masque + drapeau 0x800000 (`fiche+0x84` en 2010, `fiche+0xA0` dans la Collection) (mot-clé `super_strength`) | Hagrid, Crockdur |
| Tous les sorts pour tous | bits 0 à 19, 23, 24 et 26 à 31 du masque : les sorts de la roue, numérotés comme dans la table des sorts du jeu (sorts achetés, sorts de combat, Wingardium Leviosa, Accio, Lumos, le sort contre le Filet du Diable, Immobulus, Riddikulus, Spero Patronum, Reducto). Avada Kedavra, Endoloris (réservés aux méchants), la cape d'invisibilité et l'emplacement inutilisé 20 sont exclus. | Les personnages qui connaissent ces sorts |

La roue des sorts se met à jour quand vous changez de personnage. Les bits ont été identifiés en comparant les fiches chargées en jeu, puis confirmés en jouant. À la désactivation, seules les marques ajoutées par le trainer sont retirées : Rogue garde sa magie noire et Hagrid sa force. La sauvegarde n'est pas modifiée.

### Bibliothèques pour tous

Hermione utilise les bibliothèques parce que sa fiche range l'objet « livre » du jeu parmi ses objets par défaut. Les bibliothèques demandent un objet doté de la capacité 0x800, et seul ce livre l'a. Le trainer utilise deux redirections, construites sur le code du jeu :

- **Objets par défaut :** au chargement d'un niveau ou d'une zone, le jeu donne à chaque personnage les objets des trois emplacements de sa fiche. Le trainer ajoute un emplacement virtuel après ces trois-là. Pour un personnage contrôlé qui n'a pas déjà le livre, le jeu recherche lui-même l'objet « book » par son nom et le donne par son propre chemin, comme un objet par défaut.
- **Rangement automatique :** le jeu range de lui-même un objet tenu depuis environ 15 secondes, ce qui faisait quitter la bibliothèque. Pendant l'action « bibliothèque », ce minuteur est réarmé, comme le jeu le fait déjà dans ses propres cas d'exemption.

Le livre est donc donné au prochain chargement de niveau ou de zone. Les fiches des personnages et la sauvegarde ne sont pas modifiées. À la désactivation, le code du jeu est restauré octet par octet. Un livre déjà en main le reste jusqu'au chargement suivant, comme tout objet par défaut.

### Boss et phases

- Pendant une phase d'invulnérabilité, le jeu refuse lui-même tout dégât (`SetTakeNoDamage`). Le trainer ne contourne jamais cette protection.
- Les personnages que le jeu désigne lui-même comme boss (commande de script `SetBoss`, par exemple le troll de la 1re année) gardent les dégâts normaux du jeu. Il en va de même pour ceux que les scripts protègent de la mort (`PreventKill`). Ils perdent leurs cœurs phase par phase, et aucune phase, transition ou cinématique n'est sautée.
- **Limite connue :** pour ces boss, le trainer n'inflige pas de dégâts supplémentaires dans une phase. Forcer la mort d'un personnage protégé par script risque de bloquer la progression.

### Ce que le trainer ne fait jamais

- Débloquer des personnages ou des niveaux, ou écrire les sorts appris dans la sauvegarde.
- Modifier les énigmes ou la progression de l'histoire.
- Écrire la liste des bonus débloqués dans la sauvegarde.

## État de vérification

- ✅ Toutes les signatures ont été résolues sur la build 660 de 2010 (SHA-256 `6ee3dc4c…4b00`) et sur la build 23239106 de la Collection (SHA-256 `8463776b…bcf1`), puis recoupées avec le désassemblage.
- ✅ Les effets ont été testés en mémoire sur le jeu réel, avec relecture et restauration du code et des valeurs d'origine.
- ✅ **Tous les cheats ont été vérifiés en jouant** : en 2010 (v1.0.1, et v1.1.0 pour la magie noire et la super force), et dans la Collection (v1.2.0, toute la 1re année jouée, combat du troll compris).
- 🔶 **Tous les sorts pour tous** et **Bibliothèques pour tous** : vérifiés en jouant dans la Collection avec la v1.3.0 : rechargement de niveau, sorts dans la roue après un changement de personnage, bibliothèque utilisée par Harry (choix des livres, il reste dedans). En 2010, ils sont construits par analyse statique de la mémoire du jeu : mêmes fonctions et même table des sorts, signatures uniques. Comme le jeu 2010 n'était pas installé, ils n'y ont pas été testés en jouant.
- v1.2.0 ajoute la Collection et exclut les boss marqués par le jeu de l'élimination en un coup : le troll se faisait éliminer d'un coup au lieu de suivre ses phases.
- v1.0.1 corrige l'élimination en un coup : l'ennemi ne mourait qu'à sa prochaine attaque. Le trainer agit maintenant sur la décision « coup mortel » du jeu, qui déclenche alors lui-même son chemin de mort.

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

- `src\Trainer.Core` : accès mémoire, signatures, bonus natifs, données du jeu, cheats (`Game\X64` : version Collection).
- `src\LegoHarryPotterAnnees1a4Trainer` : interface WPF, raccourcis, paramètres, mises à jour.
- `tools\` : `ReleaseTool` (signature), `Probe` (tests en direct, modes `x64…` pour la Collection), scripts d'analyse Python (`lh64.py`, `live64.py`, `chars64.py` pour la Collection).
- `analysis\` : dump mémoire 2010, image de harry1.exe, chaînes, sauvegarde d'origine (`save-backup-2026-12-04`).
