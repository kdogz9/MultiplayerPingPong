# Multiplayer Ping Pong - Keisha 

## Personal contribution

I originally made assets for this game as we were going to make it inside Unity. After some trouble shooting issues we decided to move to a web browser game instead. I set up the Git repository and created a git pages for this game. The game did have a VIP radar tab for hosting but this didn't work so we decided to take it out and stick to hosting on a website. 

## Networking Implementation
Two devices pair over the network using a 4-letter VIP Room Code (`?room=CODE`). Once connected, Player 1 (Host) runs authoritative ball physics and broadcasts normalized paddle Y-positions, ball coordinates/velocity, rally combos, and match scores at 40Hz, while Player 2 (Guest) streams real-time paddle coordinates back.


## How to Run & Test on Two Devices
1. Open `index.html` (or the hosted GitHub Pages URL) on **Device 1 (PC)** and click **Host** to generate a 4-letter room code.
2. Open the same URL on **Device 2 (Phone or second PC)**, enter the room code, and click **Join**.
3. Move paddles via touch drag, on-screen buttons, mouse, or `W/S` / `↑/↓` keys (first to 7 points wins).

## Declarations 

- Gemini was used to create the code 