# Territoires

[English](README.md) · **Français**

Un jeu de stratégie de territoires au tour par tour, de 2 à 4 joueurs. Posez des blocs, recrutez une armée, ouvrez des coffres pour gagner des canons et prenez la Capitale de vos adversaires. Le jeu fonctionne dans le navigateur à partir d'un **seul fichier HTML** : pas de serveur, pas d'installation, aucune dépendance.

> **Avertissement : prototype.** Ce jeu est un prototype expérimental réalisé par *vibe coding*, c'est-à-dire en dialoguant avec une IA. Les règles évoluent encore, le code n'a pas été relu ni testé comme un logiciel de production, et des bugs sont à prévoir.

Les règles sont issues d'un jeu inventé par des enfants, librement inspiré des jeux de pose de blocs de type Blokus.

![Fin de partie sur un plateau 30×30 avec une Capitale prise](docs/screenshots/end-of-game-2p-30x30.png)

## Jouer

- **En ligne :** si vous activez GitHub Pages sur ce dépôt (Settings → Pages → déploiement depuis la branche `main`, dossier racine), le jeu est servi depuis `index.html`.
- **En local :** téléchargez le dépôt et ouvrez `index.html` dans un navigateur récent. Rien d'autre n'est nécessaire.

## Fonctionnalités

- Trois tailles de plateau pour des parties courtes, moyennes ou longues : **20×20**, **30×30** et **60×60**
- De 2 à 4 joueurs, à tour de rôle sur le même écran, ou contre l'**ordinateur** (niveau facile ou moyen)
- Des blocs de tailles variées (1×1, 2×2, 3×3, 2×4), chacun valant sa surface en points
- Deux coffres par joueur, chacun cachant un **canon**
- Une armée de **soldats**, **villageois**, **archers** et **cavaliers**
- Des **canons** et des **Forteresses** qui tirent à distance, et des cavaliers qui chargent
- Des combats résolus en comparant attaque et défense, avec un **lancer de dé** en cas d'égalité
- Une **Capitale** à défendre : si elle tombe, vous êtes éliminé
- Aperçu de la pose (vert = possible, rouge = impossible), sons, journal de partie et chronomètre
- Jouable sur mobile (un toucher pour l'aperçu, un second pour poser)

![Écran de résultats d'une partie à 3 joueurs](docs/screenshots/results-3-players.png)

## Les règles en bref

1. **Départ.** Votre première pièce est obligatoirement un Village 3×3 sur votre coin de départ. C'est votre **Capitale** (marquée d'une étoile).
2. **Poser des blocs.** Chaque nouvelle pièce doit toucher l'un de vos blocs, par un côté ou par un coin. Les pièces ne se chevauchent jamais.
3. **Combattre.** Poser un bloc contre un bloc adverse déclenche un **combat** : votre *attaque* contre sa *défense*. Le plus fort gagne. En cas d'égalité, chacun lance un dé. Le vainqueur prend les blocs concernés, qui changent de couleur.
4. **Lever une armée.** Tous les 3 tours, vous recrutez un **soldat** (+1 attaque, +1 défense) ou un **villageois** (+2 défense, et permet d'agrandir vos blocs). Chaque **Forteresse** possédée ajoute un **archer** (+1 attaque). Tous les 6 tours, vous recevez un **cavalier** (+1 attaque).
5. **Ouvrir vos coffres.** Touchez vos coffres avec l'un de vos blocs pour gagner un **canon**. Canons et Forteresses peuvent tirer sur les blocs à portée, une fois par tour.
6. **Prendre les Capitales.** Un joueur dont la Capitale est prise est éliminé. Passer 3 tours de suite sans poser de pièce entraîne aussi l'élimination.
7. **Gagner.** Le dernier joueur en lice l'emporte. Sinon, le meilleur score gagne (la valeur totale des blocs que vous possédez).

![Une Capitale prise en fin de partie](docs/screenshots/capital-captured.png)

Les règles complètes, avec tous les chiffres et les cas particuliers, sont dans **[docs/RULES.fr.md](docs/RULES.fr.md)** (français) et **[docs/RULES.md](docs/RULES.md)** (anglais).

## Commandes

| Action | Souris / tactile | Clavier |
|---|---|---|
| Choisir un bloc | boutons du panneau | `1` Bloc · `2` Base · `3` Village · `4` Forteresse · `5` Canon |
| Pivoter | bouton « Pivoter » ou clic droit | `R` |
| Agrandir (villageois) | menu « Taille des blocs » | `D` |
| Tirer (canon, Forteresse) | bouton « Tirer » | `T` |
| Cavalier | bouton « Cavalier » | `C` |
| Annuler un mode | clic droit | `Échap` |

## Structure du projet

```
index.html            le jeu complet (HTML, CSS et JavaScript dans un seul fichier)
docs/RULES.md         règles complètes (anglais)
docs/RULES.fr.md      règles complètes (français)
docs/screenshots/     captures d'écran utilisées dans les README
```

## Régler le jeu

Toutes les valeurs d'équilibrage (rythme de recrutement, force des unités, portée des canons, fréquence des cavaliers, contenu des coffres…) sont regroupées dans l'objet `CONFIG`, en haut du script de `index.html`. Modifiez une valeur et rechargez la page pour tester un autre équilibre.

## État et suite

C'est un prototype, et plusieurs points restent en observation :

- la protection de la Capitale (pour l'instant, seuls les canons sont interdits à sa portée)
- le poids des archers et des cavaliers, qui avantagent celui qui prend de l'avance
- la fréquence des lancers de dé en début de partie
- un niveau d'ordinateur « difficile », prévu plus tard

Les retours et signalements de bugs sont les bienvenus, idéalement avec la taille du plateau, le nombre de joueurs, le numéro du tour et une capture d'écran.

## Licence

Aucune licence n'a encore été choisie. Ajoutez un fichier `LICENSE` avant de diffuser plus largement le projet.
