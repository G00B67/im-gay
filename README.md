# Chud Fart Online MVP

This is the first online multiplayer version of Chud Fart.

## What works

- Online room code
- Player 1 creates a room
- Player 2 joins the room
- Server-controlled deck, calls, scoring, removed cards
- Capture/block
- Swap after capturing opponent card
- Rank meld: hover called card + press `1` three times
- Meld block: hover Meld Block box + press `1` three times
- Uploaded sound effects from the current build

## How to run locally

1. Install Node.js.
2. Open a terminal in this folder.
3. Run:

```bash
npm install
npm start
```

4. Open:

```text
http://localhost:3000
```

5. Player 1 clicks **Create Room**.
6. Player 2 opens the same address and joins the room code.

## Playing with a friend

If you are on the same Wi-Fi, Player 2 can usually open your computer's local network address, for example:

```text
http://192.168.1.25:3000
```

For real internet play, host this Node app on a server or use a tunnel. This build is meant as the first online prototype, not the final deployed version.

## Notes

The first online version intentionally keeps the rules simple and server-authoritative.
The server decides which action arrives first, so both players' browsers do not get to cheat by deciding results locally.


## v2 room cleanup change

This version fixes stale games when someone closes the tab mid-match:

- active round is canceled on disconnect
- swap phase is canceled on disconnect
- both-player-empty rooms are deleted after 30 seconds
- client has a Leave Room button

Upload/commit these updated files to GitHub, then Render will redeploy automatically if auto-deploy is enabled.


## v3 display / meld organization

- Each player sees their own side at the bottom/front of their screen.
- Cards are auto-organized by rank for meld readability.
- Rank order is A, 2, 3, 4, 5, 6, 7, 8, 9, 10, J, Q, K.
- Within the same rank, suit order is spades, clubs, diamonds, hearts.
- After swaps, both sides reorganize again because ownership changed.
- Captured/removed cards still leave empty spaces instead of sliding the whole board every time.


## v4 troll calls

- 10% of rounds are fake/troll calls.
- Fake calls display either `fat ass chud` or `i love hatsume miku`.
- Fake calls have no target card and auto-end after a short moment.


## v5 memory/reaction change

- Fake/troll calls are now 10% of rounds.
- Fake/troll calls now have staged first/full text.
- Called cards no longer light up. Players must rely on memory and reaction.


## v6 fake call stages

- Fake/troll calls are back to 10% total.
- There are 4 fake calls, so each is roughly 2.5%.
- Fake calls now have a first clue stage and a full text stage:
  - A → fat chud
  - 1 → love hatsume miku
  - 6 → 7
  - ♠ → ♠ of chud


## v7 default card design

- Default online card design is now the dark black square style.
- Card corners are sharper and the card face is darker by default.
