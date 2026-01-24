Heartberry is a simple games launcher running on a raspberry pi in my living room. I want to make some simple couch multiplayer games for it, for up to 4 players using Xbox 360 controllers.

<img width="346" height="213" alt="image" src="https://github.com/user-attachments/assets/6de94565-87de-48d6-81d9-a7ddcf69c980" />

In the past, me and some friends did a game jam (called 4pxbcgj) where we created some couch multiplayer games over a weekend, and played them all at the end. Sadly, most of these games are lost to time. I want to make some similar games again... but this time keep all the games on my raspberry pi so we can keep playing them.

## Philosophy

The games should be:

* Simple
* Playable by 2-4 players
* Be compatible with Xbox 360 controllers (no mouse/keyboard)
* Lightweight (under 50MB)
* Full screen and able to run at any screen size (aim for a resolution of 1440 x 900)

## Developing

My recommendation for making suitable games is Love2d. You'll be able to develop on your machine and it will run the same on the raspberry pi. 

Examples:
* Pong: https://github.com/srpatel/heartberry-pong
* Test: https://github.com/srpatel/heartberry-test-game

### game.json

At the top-left, you must have a `game.json` file which tells the launcher important information.

* name - display name of the game
* version - used to check if the game has updated or not
* author - your name
* description - short description of the game (one sentence)
* exec - what command should be executed to run the game, assuming the game folder itself as the working directory
* thumbnail - a png image of dimensions 700 × 500 (path relative to the game folder)

Example:

```json
{
  "name": "Pong",
  "version": "1.0.0",
  "author": "sunil",
  "description": "A simple Pong game.",
  "exec": "love .",
  "thumbnail": "thumbnail.png"
}
```

### Controllers

If you are using love2d, you can use the [Gamepad interface](https://love2d.org/wiki/GamepadButton) which attempts to map any controller to the Xbox 360 buttons. This means you can test the game at home with another controller, and expect similar behaviour with Xbox 360 controllers.

I can't find a good virtual controller emulator, so if you have no controllers at all I recommend getting one!

### Suspending

The guide button (the one with the xbox logo) shouldn't be used by your game, it is reserved for returning to the game launcher.

When it is pressed, the game is suspended and can be resumed from the launcher.

The game won't keep running, but on resume the `update()` method will be called with a large time delta, potentially causing unusual effects.

To mitigate against this, you can:
* impose a limit on dt in the update method
* add special logic to handle suspend and resume

### Runtime configurations

If you want your game to behave differently on the console than on your computer, then you can add runtime arguments to the exec param of the json.

For example, if you want the game to run fullscreen on the pi (but in a window locally), in the json put `"exec": "love . --heartberry"`

And then:
```
function love.load(arg)
    if #arg > 0 and arg[1] == '--heartberry' then
        love.window.setFullscreen(true)
        love.mouse.setVisible(false)
    end
    ...
end
```

There is love installed on the console, so you can just put "love" in the exec value. However, if you need to be sure of the version of love used then either love needs to be bundled with the game when distributed to the console, or put details of the version of love needed in a README file and I'll download the specific version.

## Ideas

Simple is best! If you want to make a game, but don't know what to make... how about taking a pre-existing game and adding a twist to it?

- remaking one of the [slime sports games](https://oneslime.net/) from the 2000s
- multiplayer snake and/or tron
- multiplayer tetris-like

## Uploading to console

You should keep your game in a git repo and give access to:
* my user account (srpatel) if it's on GitHub
* the heartberry's public ssh key otherwise

I will then add the game to the console. Once it's there, the console itself will take care of updating the games via git. Try not to make the repos too big!