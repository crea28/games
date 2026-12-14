# Territoires — Game Rules

[Français](RULES.fr.md) · **English** · [Back to README](../README.md)

A turn-based board game for 2 to 4 players on a single screen (players take turns at the same mouse). Each color can be played by a human or by the computer. The game interface is in French; this document uses the English translation of its terms.

> Prototype version: values in parentheses are the current settings. They can be changed in the game's code (the `CONFIG` object).

---

## 1. Goal

Expand your territory by placing blocks, open your chests to get cannons, build an army and **capture your opponents' Capitals**.

A player is **eliminated** when their Capital is captured (see §6). The game ends when only one player remains in play (see §10).

---

## 2. Setup

### Board (chosen at launch)

| Size | Length | Note |
|---|---|---|
| 20 × 20 | short game | |
| 30 × 30 | medium game | |
| 60 × 60 | long game | best with 4 players |

### Players

- 2 to 4 players, each with a color: **Orange**, **Blue**, **Purple**, **Yellow**.
- Each player can be given a first name (optional). Without one, the color is used as the name.
- Each color is played by a **Human**, a **Computer (easy)** or a **Computer (medium)**.
- The first player is **drawn at random**.

### Starting corners

| Color | Corner |
|---|---|
| Orange | top-left |
| Blue | bottom-right |
| Purple | top-right |
| Yellow | bottom-left |

With 2 players, Orange and Blue (opposite corners) are used.

### Chests

- Each player has **2 chests**, drawn in their color and placed randomly on the board.
- They are placed away from the starting corners (at least 40% of the board size) and away from each other (at least 20%).
- Each chest contains **1 cannon**, and nothing else.
- A chest occupies one cell and **blocks everyone**: nothing can be placed on it.
- All chests look the same, so you cannot see what is inside.

---

## 3. Blocks

A block's value is **its area** (width × height).

| Block | Size | Points |
|---|---|---|
| **Block** | 1 × 1 | 1 |
| **Base** | 2 × 2 | 4 |
| **Village** | 3 × 3 | 9 |
| **Fortress** | 2 × 4 (rotatable to 4 × 2) | 8 |
| **Cannon** | 1 × 1 | 1 |

- The **Fortress** only appears from **turn 15**: as soon as a player starts their 15th turn, it becomes available to everyone.
- Blocks are unlimited.
- Non-square blocks can be rotated (**R** key or right click).

### First piece: the Capital

- Each player's **first piece** must be a **3 × 3 Village** placed on their **starting corner**.
- This first Village is the player's **Capital**. It is marked with a **golden star** at its center.
- This first Village cannot be enlarged (no villagers at that stage).

### Placement rule

- A piece **cannot** be placed on an occupied cell (block or chest) or outside the board.
- A piece must **touch one of your own blocks**, by a **side or a corner**.
- Help dots in the player's color show where you can place a piece (they can be turned off). A piece hovering over the board turns **green** if the placement is valid and **red** otherwise, with the reason displayed.

### The Cannon (special case)

- A cannon is a 1 × 1 piece that you place **anywhere you like**, **without touching your other blocks**.
- **Forbidden:** placing a cannon within range of the Capital of an opponent still in the game. The forbidden zone is the cannon's firing zone, drawn as a dotted red line when the cannon is selected.
- A placed cannon counts as one of the player's blocks: other blocks can then be placed against it.

---

## 4. The army

### Recruitment

- At the **start of their 4th turn** (after 3 turns played), then **every 3 turns** (turns 4, 7, 10, 13…), each player recruits one character.
- They choose between a **Soldier** and a **Villager**.

### Characters

| Character | Attack | Defense | Special |
|---|---|---|---|
| **Soldier** | +1 | +1 | Chosen at recruitment |
| **Villager** | 0 | **+2** | Lets you enlarge one side of your blocks (see below) |
| **Archer** | +1 | 0 | 1 archer for every **Fortress** owned |
| **Cavalier** | +1 | 0 | Given every 6 turns; moves and attacks (see §7) |

### Strength

- A player's **attack strength** = soldiers + archers + cavaliers.
- A player's **defense** = soldiers + (2 × villagers).

These values are shown for each player in the right-hand panel (for example "Att 4 · Def 7").

### Enlarging blocks with villagers

Each villager lets you **enlarge one side** of the blocks you place. With *v* villagers, you can choose a multiplier from 1 (normal size) up to **1 + v**. The multiplier applies to the shortest side (the height side if the block is square).

| Block | 1 villager (×2) | 2 villagers (×3) | 3 villagers (×4) |
|---|---|---|---|
| Block 1 × 1 | 1 × 2 | 1 × 3 | 1 × 4 |
| Base 2 × 2 | 2 × 4 | 2 × 6 | 2 × 8 |
| Village 3 × 3 | 3 × 6 | 3 × 9 | 3 × 12 |
| Fortress 2 × 4 | 4 × 4 | 6 × 4 | 8 × 4 |

- Villagers are **not consumed**: you keep them for all following turns.
- You may choose a smaller multiplier than the maximum. The choice goes back to "Normal" every turn.
- An enlarged block is still worth its area (for example 3 × 6 = 18 points).

---

## 5. Chests and cannons

- A chest **opens** when one of its owner's blocks touches it, **by a side or a corner**, including after capturing a neighboring block.
- When it opens, a window announces the reward: **+1 cannon**, which the player places whenever they like (it is a piece to place, like blocks).
- Opponents can **block access** to a chest by occupying the cells around it.
- Chests of an eliminated player no longer open.

### Firing a cannon

- Once per turn, each cannon can **fire** at an enemy block ("Fire" button or **T** key).
- The **target cell** must be inside the **range square** centered on the cannon:

| Board | Cannon firing zone |
|---|---|
| 20 × 20 | 5 × 5 cells |
| 30 × 30 | 7 × 7 cells |
| 60 × 60 | 13 × 13 cells |

- A shot is a **combat** (see §6). If the shooter wins, they take **the whole targeted block**. If they lose, **they lose nothing**.
- Firing does not end the turn: you can still place a piece afterwards.

### The Fortress also fires

- Each Fortress can fire **like a cannon**, with the same range, measured from the edges of the Fortress, once per turn.

### Cannon placed against the enemy

- If you place a cannon against enemy blocks, it **attacks** them (normal combat). If it loses, **it is not lost**: an attacking cannon stays with its owner.
- If an opponent places a block against a cannon, the cannon **defends** like other blocks; if it loses, the opponent takes it.

---

## 6. Combat

### When does a combat happen?

When a player **places a block that touches** (by a side or a corner) **an enemy block**. A combat takes place against **each opponent touched**.

### Resolution

- The **attack strength** of the player placing the piece is compared to the opponent's **defense**.
- The higher value wins.
- **Tie: each player rolls a die** (one "Roll" button per player, with a short animation). The higher number wins. On a new tie, roll again.
- When a human faces the computer, the computer rolls its die on its own.

### Consequences

- **The attacker wins:** they take all of that opponent's blocks that touch the placed piece. Those blocks change color.
- **The defender wins:** they take the block the attacker has just placed, which changes color. (Exception: a placed cannon stays with its owner.)
- Combats won are counted for each player.

### The Capital

- If the **Capital** (the first Village, marked with a star) is captured by an opponent, **its owner is eliminated**.
- A warning appears when a Capital is at stake (in the hover help and the combat window).
- With 2 players, capturing the Capital **ends the game**.

### Captured Fortress

- When a Fortress changes hands by capture, it becomes a **plain block** in the winner's color: only its points count.
- It **loses its archer and its ability to fire**, and its former owner loses the archer.
- If the player who built it **retakes** it, it **becomes a Fortress again** (archer and firing restored).

---

## 7. The cavalier

- Each player **automatically receives a cavalier every 6 turns** (turns 6, 12, 18…). A window announces that a player has a cavalier.
- The cavalier brings **+1 attack**.
- It **starts at the center of the Capital** (or on the nearest cell if that one is occupied).
- It acts with the "Cavalier" button (**C** key): click the cavalier first, then a green cell or a target.

### Movement

- Up to **3 steps** (8 directions, diagonals included).
- It only passes through and stops on **cells of the player's own color**.
- It cannot stop on another cavalier.

### Attack

- It can attack an enemy block whose **targeted cell is at most 3 cells away** (a 7 × 7 square around it).
- This is a normal combat. If it loses, it loses nothing.

### Limits

- **One action per turn** per cavalier: move **or** attack.
- If the **cell where a cavalier stands is captured** by an opponent, the cavalier is **lost**.

---

## 8. Turn sequence

1. Possible **information windows**: recruitment (on the scheduled turns), cavalier granted, chest opened.
2. **Shots** (optional): cannons and Fortresses, once each.
3. **Cavaliers** (optional): move or attack, one action each.
4. **Placing a piece**: a block or a cannon. If a combat is triggered, it is resolved before the end of the turn.
5. Or **pass the turn** (with confirmation).

Chests touched by one of their owner's blocks open at the end of the action.

---

## 9. Passing, being stuck, eliminations

### Passing

- If a player places **no piece** for **3 turns in a row** (by passing), they are **eliminated**.
- Placing a piece resets the counter. The panel shows a warning from the first passed turn.

### Stuck player

- A player is **stuck** when they can no longer place anything (no free cell next to their blocks, and no cannon in reserve).
- A window offers them to **leave the game** (eliminated immediately) or to **pass** their turn (counted as a passed turn). If they can still fire or move a cavalier, they can play their turn.
- **With 2 players, if one of them is stuck, the game stops** (see §10).

### Eliminations

A player is eliminated in three cases:
1. Their **Capital** is captured.
2. They pass **3 turns in a row**.
3. They **leave** the game.

An eliminated player:
- no longer plays (their turn is skipped);
- keeps their blocks on the board, **darkened**;
- has their blocks **taken without combat** by any player who places a block against them;
- loses their cavaliers; their chests no longer open.

---

## 10. End of the game

The game stops when:
- **only one player** remains in play (the others are eliminated); or
- **fewer than two players** can still play (for example, only one player can still place a piece); or
- the players choose to **end the game** (button, with confirmation).

### Score

- A player's **score** is the **value of the blocks they own** (areas, plus 1 point per placed cannon).
- A block taken from an opponent brings its points to its new owner.
- Chests give no points: they give cannons.

### Ranking and victory

- If only one player remains in play, **they win**.
- Otherwise, the winner is the player in play with the **most points**. In case of a tie, the victory is shared.
- Eliminated players are ranked after the others; the last one eliminated ranks best.

The end screen shows, for each player: points, blocks, chests opened, combats won, turns played, soldiers, villagers, archers, cavaliers, cannons, combats won by cannon, and the **game duration**.

---

## 11. Playing against the computer

Each color can be given to the computer, at two levels.

| Level | Behavior |
|---|---|
| **Easy** | Places more randomly, ignores most combats, fires one time out of two, does not move its cavaliers |
| **Medium** | Looks for winning captures, avoids hopeless combats, goes for its chests, places Fortresses as soon as they are available, charges with its cavaliers, moves toward the enemy Capital, recruits more villagers when its defense is outmatched |

Details:
- It plays with a short pause between actions.
- During its turn, human controls are disabled.
- It rolls its own dice on ties.
- A stuck computer leaves the game when it can do nothing more.
- A "hard" level is planned for later.

---

## 12. Controls

| Action | Mouse / touch screen | Keyboard |
|---|---|---|
| Choose a block | panel buttons | **1** Block · **2** Base · **3** Village · **4** Fortress · **5** Cannon |
| Rotate | "Pivoter" button or right click | **R** |
| Enlarge (villagers) | "Taille des blocs" menu | **D** |
| Fire (cannon, Fortress) | "Tirer" button | **T** |
| Cavalier | "Cavalier" button | **C** |
| Cancel a mode | right click | **Esc** |
| Place | click | — |

On **mobile**: a first tap places the preview, a second tap at the same spot places the piece.

The side panel shows: the active player, their turn number, the next recruitment, the play time, each player's strength, armies, cannons, combats won and an event log. An option hides the help dots and the sounds.

---

## 13. Main settings

| Setting | Current value |
|---|---|
| Chests per player | 2 (1 cannon each) |
| First recruitment | turn 4 |
| Recruitment frequency | every 3 turns |
| Soldier strength | attack +1, defense +1 |
| Villager strength | defense +2 |
| Archer strength | attack +1 |
| Cavalier strength | attack +1 |
| Cavalier granted | every 6 turns |
| Cavalier movement | 3 steps, on own cells |
| Cavalier attack range | 3 cells |
| Cannon range | 5 × 5 / 7 × 7 / 13 × 13 zone (depending on the board) |
| Value of a placed cannon | 1 point |
| Fortress unlocked | turn 15 |
| Turns passed before elimination | 3 |
| Tie-break die | 6 sides |

---

## 14. Points under observation

These points are not fixed and will be adjusted through play:

- **Capital protection:** only cannons are forbidden within its range. Cavaliers, Fortresses and adjacent placements can all target it.
- **Weight of archers and cavaliers:** they give a significant advantage to whoever gets ahead on Fortresses.
- **Frequency of dice rolls:** frequent while armies are small.
- **"Hard" computer level**, to be added later.
