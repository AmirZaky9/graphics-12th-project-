# BUCKSHOT - 3D Table Showdown

A 3D table-top shotgun roulette game for 2 to 4 players, offline or online. Be the last player standing.



## Install and run

You need Python 3.

```
pip install pygame PyOpenGL
python buckshot.py
```

On Linux you may also need the GLU library (`sudo apt install libglu1-mesa`).

## How to play

1. Each round the shotgun is loaded with 2 to 8 shells, with at least one live and one blank. They are shown **once**, so remember the count. No counter stays on screen.
2. On your turn, aim at a rival or at yourself, then fire.
3. A live shell takes 1 life from the target.
4. If you shoot **yourself** with a blank, you shoot again. Otherwise the turn passes.
5. When the shells run out, the gun is reloaded and everyone is dealt more item dice.

You have **15 seconds** for each shot. The bar turns yellow, then red, and ticks for the last 5 seconds. When time runs out, the gun fires at whoever you are aiming at.

## Items

You can hold up to 6 dice. Using an item does not end your turn.

| Item | What it does |
|---|---|
| PEEK | Shows you the next shell |
| RACK | Ejects the next shell |
| CUFF | A rival skips their next turn |
| HEAL | Restores 1 life |
| SWAP | Reverses the turn order (appears only with 3 or more players alive) |
| STEAL | Pick one die from a rival and take it |
| INVERT | Turns a live shell blank, or a blank shell live |
| DOLL | Voodoo doll: aim at a rival, then use it. The next live shell that would hit you hits them instead |

**Voodoo doll rules**

- You are never dealt a second doll while you hold one. The only way to hold two is to steal it.
- A player is never dealt a second doll while holding one. The only way to hold two is to steal one.
- You can have one doll active at a time. A small doll sits beside your seat and its collar shows the rival's colour. The player cards show "DOLL > name".
- It only takes **live** shells. If you shoot yourself with a blank, the doll stays and you still get your extra turn.
- The doll is used up the moment it takes a live shell. If it is never shot, it disappears at the next reload.
- It also disappears if you or the rival are eliminated.
- If the doll holder is shot, the rival loses the life, even if the shooter was the rival.
- Dice are 3D objects on the table (an eye, a shell, handcuffs, a medkit, a signpost, a glove, an hourglass and a doll), not cubes.

To steal, aim at a rival and use the STEAL die. Their dice appear in your item bar. Pick one, or cancel and keep your STEAL die.

## Controls

| Action | Keyboard | Mouse | Controller (Xbox layout) |
|---|---|---|---|
| Aim | Left / Right or A / D | Wheel | D-pad or left stick |
| Fire | Enter, Space or F | Left click | A |
| Use an item | 1 to 6 | Click the die | LB / RB to choose, X to use |
| Cancel a steal | Esc | Right click | B |
| Leave a match | Esc | | Back |
| Move in menus | Arrows or W / S | Click | D-pad or left stick |
| Fullscreen | F11 | | |

In an online match, press leave twice to confirm.

## Offline

Choose **Play Offline**, then set:

- 2 to 4 players, each seat HUMAN or BOT
- 2 to 6 lives
- a chair and shotgun for each seat

Human players share one screen and take turns ("PASS TO PLAYER 2").

## Online

Everyone needs the same `buckshot.py`. Online matches always use 4 lives.

**To host**

1. Choose **Play Online**, then **Host a Game**.
2. Set the table size (2 to 4) and whether bots fill the empty seats.
3. Choose **Start Match**.

**To join**

- On the same network: choose **Find Games on My Network**.
- Otherwise: enter the host's **Host Address**, then choose **Join That Address**.

Other players see your name, chair and shotgun. If someone leaves during a match, a bot takes their seat.

**Connection problems**

- Allow Python through the firewall. The game uses TCP port 47600, and UDP port 47601 to find games.
- To play over the internet, the host forwards TCP 47600 on their router, or everyone joins one virtual network such as Tailscale or Radmin VPN.

## Chairs and shotguns

All are unlocked.

| Rarity | Chair | Shotgun |
|---|---|---|
| Common | Pine Chair | Old Pump |
| Rare | Cobalt Steel | Blue Frost |
| Epic | Velvet Lounge | Violet Fang |
| Legendary | Golden Throne | Gilded Dragon |
| Mythic | Void Throne | Singularity |

The shotgun on the table takes the skin of whoever is holding it.

## Settings

- Turn time: change `TURN_TIME = 15.0` near the top of `buckshot.py`.
- Your name, skins and last host address are saved in `.buckshot_profile.json` in your user folder.
