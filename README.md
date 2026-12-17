# The Van Der Groen Vault

A walkable 3D prototype of a 60-minute hybrid escape room set inside an old bank vault. Three companions, one jewel, limited air.

The prototype simulates the real room: the safe-deposit wall, the east panel and the story wall stand in for the touch screens; everything else stands in for a physical prop or sensor.

## Run it

The page loads its sounds and images from the `assets/` and `audio/` folders, so it needs a local web server. Double-clicking `index.html` won't play the voices.

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in Chrome or Edge. It needs an internet connection: three.js and the hand-tracking model load from CDNs.

## Controls

- **↑ ↓** walk, **← →** turn, **A / D** step sideways
- **Drag** to look around, **click** to use things
- **Space** asks a crewmate to stand on the floor square you're on
- **Hint** gives a nudge; **GM: jump to…** skips to any step (game-master override)

The labyrinth can be played with your **hand via the webcam** (tilt the board or guide the ball), the **mouse/touch**, or the **keyboard**.

## Puzzle chain

1. Intro: Harold's letter, the walk in, the door slams.
2. Search the desk: photo, cutout card, chessboard (loose knight), pocket watch, key ring by the door, bowler hat on a chair.
3. Safe-deposit wall: open boxes give a receipt and the box register (box 12 is Edmund's).
4. Bell clock: times from the photo (4:45), the watch (9:10) and the receipt (11:20) ring the small, medium and large bells 2, 7 and 5 times. Box 12's code is **275**.
5. Box 12 releases the steel box on the desk: diary, UV torch, coloured page.
6. Lamps: red light hides the red ink (**FIRST 314**), blue hides the blue (**THEN 7208**).
7. Phone: dial **314 7208**. Harold's message ends in Morse; the key is inside the diary's back cover: **B2 D7 F3**.
8. Chess floor: the thunderbolt tile is a1. Three crew stand on B2, D7, F3. Cracked and crumbling tiles cost air.
9. Labyrinth on the east panel.
10. Riddles: one player holds the brass plate; the answers are the key ring, the knight and the bowler hat.
11. Cipher: stack three transparent layers, decode **FALSE FLOOR ROOK**.
12. Desk false bottom: **ROOK** reveals Harold's letter to Edmund.
13. Cutout card over that letter spells **HEART**.
14. The H·v·d·G box takes **HEART**; the deposit-box wall sinks, revealing the jewel.
15. The jewel goes into the door. Escape.
