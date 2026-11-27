# Multiplayer Pong

## Networking
The game uses PeerJS, a WebRTC library, to connect two browsers directly. The host gets a 4-letter room code and the other player types it in, or opens the invite link. The host runs the ball and sends the ball position and speed, left paddle, rally and scores 40 times a second. The guest sends the right paddle position back.

## How to run and test
1. Open https://kdogz9.github.io/MultiplayerPingPong/ on two devices.
2. On device 1, click Host and note the code.
3. On device 2, type the code and click Join.
4. Move your paddle with W/S, arrow keys, mouse or touch.
5. Both screens should show the same ball and score.

If it will not connect, try a phone hotspot.

## Contribution

For this game I helped troubleshoot the multiplayer on both unreal and web the web version was the final game.

## Declarations
Claude AI and Gemini was used to troubleshoot and help write the code
