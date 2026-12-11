---
title: "This week on Slop: a computer that guesses your next button, a one-switch shape-door game, a meeting cost meter and AI Gomoku"
description: Two small experimental games that went up on Slop in the second week of December, plus the meeting cost meter and Gomoku game that currently have the most gem votes.
project: slop
ref: slop-weekly-random-button-one-switch-door
kind: weekly
image: https://slop.ai.kr/og.png
---

Not many new posts went up on [Slop](https://slop.ai.kr/) this week. The two that did are both small games about how people press buttons, so they read well side by side. I added the two posts that currently have the most gem votes.

## Can you be random?

[This experiment](https://slop.ai.kr/p/f42ffacd-6d4b-4189-ba61-f2ad814406f2/) asks you to press ◀ or ▶ 100 times, as randomly as you can. Before every press the computer quietly guesses which one you'll pick and shows how often it's right. Pure luck would land at 50%.

The predictor is very simple. It just counts what you tended to press after your last 1 to 5 choices. Even so, the post says people trying to be random tend to build habits like alternating sides, which often pushes the computer past 60%. The poster is upfront about the weak spots too: for the first 20 or so presses the predictor is still learning, and the 70% threshold is just a number they picked.

It takes about a minute, so trying it is the quickest way to get it. What I liked is how it makes "the AI can read you" something you feel, using a rule that fits in a few lines.

## A shape door you open with one switch

[This game](https://slop.ai.kr/p/1630e67c-103e-4d70-9fd8-0b1299c024c3/) (Korean only for now) was made by PlayDrop Team with help from Claude Sonnet 5.5. A highlight moves across three doors in turn. When the door with the same shape as the sample at the top lights up, press Space or tap the screen once. That's the only input.

It's tagged #accessibility and #one-button. With a single input the pace matters a lot, and you can pick either a 1.5-second or a 2.5-second interval with that same input. I liked that the post lists what was actually tested: both intervals cleared with a keyboard and on a phone-sized touch screen. It ends with a concrete question, whether it was easy to tell when the highlight would move on at the slower interval, which makes it easy to leave a useful answer.

## Top gems right now: a meeting cost meter and Gomoku

The [top of the best list](https://slop.ai.kr/best/) is the [live meeting cost meter](https://slop.ai.kr/p/c249efbc-755d-431d-9f13-c8203fb34827/) (▲6 ▼3 as of today). Enter the number of attendees and an average salary, and the cost ticks up every second, along with how many coffees that adds up to. The poster points out up front that it only counts salary, not benefits or other employer costs. It also has three slop votes, so I'd love to see comments on what felt missing.

Second is [Gomoku](https://slop.ai.kr/p/f2cb378b-fb51-4732-83a8-ff6e518f729d/) (▲4 ▼2), the five-in-a-row board game. The AI scores every open point by adding an attack score and a defense score, then plays the highest one. Like the button guesser above, it's an opponent built from simple rules rather than a complex model. The post asks you to brag if you beat it on Hard, so if you do, say so in the comments.

## Please judge them

The two new posts have barely any votes yet. Try them and mark each one ▲ gem or ▼ slop [here](https://slop.ai.kr/#/judge). And if you play the button guesser, I'd be curious what percentage you got.
