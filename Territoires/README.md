# Territoires

**English** · [Français](README.fr.md)

A turn-based territory strategy game for 2 to 4 players. Place blocks, recruit an army, open chests to win cannons, and capture your opponents' Capitals. It runs in the browser from a **single HTML file**: no server, no install, no dependencies.

> **Prototype notice.** This is an experimental prototype built through *vibe coding*, in a conversational, AI-assisted workflow. The rules are still evolving, the code has not been reviewed or tested the way production software would be, and bugs are expected. The game interface is in French.

The rules come from a game invented by kids, loosely inspired by Blokus-style block placement.

![A 30×30 game ending with a Capital captured](docs/screenshots/end-of-game-2p-30x30.png)

## Play

- **Online:** if you enable GitHub Pages on this repository (Settings → Pages → deploy from the `main` branch, root folder), the game is served from `index.html`.
- **Locally:** download the repository and open `index.html` in a modern browser. Nothing else is needed.

## Features

- Three board sizes for short, medium and long games: **20×20**, **30×30** and **60×60**
- 2 to 4 players, hot-seat on one screen, or against the **computer** (easy or medium level)
- Blocks of different sizes (1×1, 2×2, 3×3, 2×4), each worth its area in points
- Two chests per player, each hiding a **cannon**
- An army of **soldiers**, **villagers**, **archers** and **cavalry**
- **Cannons** and **fortresses** that shoot at a distance, and cavalry that charges
- Combat resolved by comparing attack and defense, with a **dice roll** to break ties
- A **Capital** to defend: lose it and you are out
- Placement preview (green = valid, red = invalid), sounds, a game log and a game timer
- Works on mobile (tap once to preview, tap again to place)

![Result screen of a 3-player game](docs/screenshots/results-3-players.png)

## The rules in a nutshell

1. **Start.** Your first piece must be a 3×3 Village on your starting corner. It is your **Capital** (marked with a star).
2. **Place blocks.** Each new piece must touch one of your own blocks, by a side or a corner. Pieces never overlap.
3. **Fight.** Placing a block against an opponent's block starts a **combat**: your *attack* against their *defense*. The higher value wins. On a tie, both players roll a die. The winner takes the block(s) involved, which change color.
4. **Build an army.** Every 3 turns you recruit a **soldier** (+1 attack, +1 defense) or a **villager** (+2 defense, and lets you enlarge your blocks). Every **Fortress** you own adds an **archer** (+1 attack). Every 6 turns you receive a **cavalry** unit (+1 attack).
5. **Open your chests.** Touch your chests with one of your blocks to win a **cannon**. Cannons and fortresses can shoot at blocks within range once per turn.
6. **Capture Capitals.** A player whose Capital is taken is eliminated. Three turns in a row without placing a piece also eliminates you.
7. **Win.** The last player standing wins. Otherwise the highest score wins (the total value of the blocks you own).

![A Capital captured at the end of a game](docs/screenshots/capital-captured.png)

The complete rules, with every number and edge case, are in **[docs/RULES.md](docs/RULES.md)** (English) and **[docs/RULES.fr.md](docs/RULES.fr.md)** (French).

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Choose a block | panel buttons | `1` Block · `2` Base · `3` Village · `4` Fortress · `5` Cannon |
| Rotate | "Pivoter" button or right click | `R` |
| Enlarge (villagers) | "Taille des blocs" menu | `D` |
| Shoot (cannon, fortress) | "Tirer" button | `T` |
| Cavalry | "Cavalier" button | `C` |
| Cancel a mode | right click | `Esc` |

## Project structure

```
index.html            the whole game (HTML, CSS and JavaScript in one file)
docs/RULES.md         full rules (English)
docs/RULES.fr.md      full rules (French)
docs/screenshots/     screenshots used in this README
```

## Tuning the game

All the balance values (recruitment rhythm, unit strengths, cannon range, cavalry timing, chest contents…) are grouped in the `CONFIG` object at the top of the script in `index.html`. Change a value and reload the page to try a new balance.

## Status and roadmap

This is a prototype, and several points are still under observation:

- protection of the Capital (only cannons are banned near it for now)
- the weight of archers and cavalry, which favor the player who gets ahead
- how often dice rolls happen early in the game
- a "hard" computer level, planned for later

Feedback and bug reports are welcome, ideally with the board size, the number of players, the turn number and a screenshot.

## License

No license has been chosen yet. Add a `LICENSE` file before sharing the project more widely.
