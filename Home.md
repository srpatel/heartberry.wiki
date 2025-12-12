Heartberry is a simple games launcher running on a raspberry pi in my living room. I want to make some simple couch multiplayer games for it, for up to 4 players using Xbox 360 controllers.

<img width="346" height="213" alt="image" src="https://github.com/user-attachments/assets/6de94565-87de-48d6-81d9-a7ddcf69c980" />

In the past, me and some friends did a game jam (called 4pxbcgj) where we created some couch multiplayer games over a weekend, and played them all at the end. Sadly, most of these games are lost to time. I want to run some similar game jams again... but this time keep all the games on my raspberry pi so we can keep playing them.

### Philosophy

The games should be:

* Simple
* Playable by 2-4 players
* Be compatible with Xbox 360 controllers (no mouse/keyboard)
* Lightweight
* Full screen
* Able to run at any screen size (I'm running at a resolution of 1440 x 900)

### Developing

My recommendation for making suitable games is Love2d. You'll be able to develop on your machine and it will run the same on the raspberry pi. 

Examples:
* Pong: https://github.com/srpatel/heartberry-pong
* Test: https://github.com/srpatel/heartberry-test-game

The "game folder" should contain `game.json` plus any executables/assets required to run the game. This is the folder which will be uploaded to the pi.

#### game.json

At the top-left, you must have a `game.json` file which tells the launcher important information.

* name - display name of the game
* author - creator's name
* description - short description of the game (one sentence)
* exec - what command should be executed to run the game, assuming the game folder itself as the working directory
* thumbnail - a png image of dimensions 700 × 500 (path relative to the game folder)

Example:

```json
{
  "name": "Pong",
  "author": "sunil",
  "description": "A simple Pong game.",
  "exec": "love .",
  "thumbnail": "thumbnail.png"
}
```

### Uploading

Once you have a game that's ready to play it can be uploaded... TODO