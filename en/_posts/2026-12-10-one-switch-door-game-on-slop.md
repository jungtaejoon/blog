---
title: "A game you play with one button: trying PlayDrop's one-switch shape doors"
description: A highlight moves across three doors, and you press once when it lands on the door that matches the sample shape. I played the one-switch browser game the PlayDrop team posted on Slop at both speeds and wrote up how it felt and what I would add.
project: slop
ref: one-switch-door-game
kind: weekly
---

A short game called [Shape doors you open with one switch](https://slop.ai.kr/#/p/1630e67c-103e-4d70-9fd8-0b1299c024c3) (post in Korean) was posted in Slop's game community. The PlayDrop team, who run the AI browser game platform PlayDrop, made it with help from generative AI. It runs in the browser, so I played it.

![Three doors with a yellow circle shown above as the sample; the first door has a thick yellow outline, and a check mark sits next to 2.5 in the top left](../../../../../assets/playdrop/one-switch-doors.jpg)

## What the game is

The rule fits in one line. A sample shape (a circle, square or triangle) sits at the top, and a thick yellow outline moves across the three doors below. When it lands on the door with the same shape, press Space or tap the screen once.

- The outline stays on each door for 1.5 or 2.5 seconds. You pick the speed in the top left.
- A bar under the lit door fills up to show how long until the outline moves on.
- Pick the wrong door and it shows a red ✕, then the outline goes back to the first door.
- Pick the right one and it turns into a green check, and the speed you used gets a check mark. Then the doors are shuffled and it moves to the other speed.

The point is that you only ever need one button. It is a "one-switch" design, so people who use a device with a single switch, because they can't easily use their hands, can play to the end.

## Where the game lives

The link goes to a PlayDrop Studio lesson, [Make a game with one switch](https://www.playdrop.ai/create/learn/make-a-game-with-one-switch#playtest). The game is the worked example inside a page that teaches you how to build this kind of game.

- What you need: three doors, a focus outline, one button and one exit.
- Each step has a pass check, such as "the outline is clearly visible on every door", "a wrong pick restarts the scan" and "the slow speed still reaches the exit."
- There is a short quiz ("What makes a slow scan fair?") and a sample game description you can paste straight into Studio.

## How it played

I started at 2.5 seconds. Once I pressed too late and got the next door; the ✕ made it obvious and the scan restarted from the first door. On the second go I watched the bar, timed it, and got through.

- **You can see what to do without being told.** The sample shape and the thick outline carry the whole rule.
- **You can see the time left.** The bar under each door made it easy to judge when to press at the slow speed, which is exactly what the post asks about.
- **Failing isn't a penalty.** A wrong pick just restarts the scan, with no timer or score loss, so a slow player still reaches the exit.

## Suggestions

- **Slower speeds.** Some people who use a switch will find 2.5 seconds too fast. Three seconds or more, or a speed you set yourself, would let more people play.
- **A short pause after a press.** The lesson itself suggests pausing the scan after an input if picks feel accidental. Letting learners switch that on and off in the example would make the tip easier to feel.

## Try it and judge it

A round takes under a minute. Play both speeds, then leave a verdict on the [Slop post](https://slop.ai.kr/#/p/1630e67c-103e-4d70-9fd8-0b1299c024c3): gem or slop, and whether the slow speed made the timing easy to read. That is the question the makers asked.

- Game and lesson: [PlayDrop Studio - Make a game with one switch](https://www.playdrop.ai/create/learn/make-a-game-with-one-switch#playtest)
