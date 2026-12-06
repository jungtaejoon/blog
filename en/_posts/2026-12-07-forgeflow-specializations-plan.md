---
title: "A Tribal leatherworker told to buy Elemental patterns? Skill routes that follow your specialization — ForgeFlow 0.9.16"
description: In ForgeFlow 0.9.16 the skill route only uses recipes your specialization can learn. This post also covers ticking route recipes into the craft plan, and the wheel click that replaces Ctrl+click for map marks.
project: forgeflow
ref: forgeflow-specializations-plan
kind: guide
image: https://jungtaejoon.github.io/blog/assets/img/forgeflow/0916-route.jpg
---

Past 225, a leatherworker learns one of Dragonscale, Elemental or Tribal, and then cannot learn the other two's patterns. The [skill route](/blog/en/2026/11/16/forgeflow-skill-route/) did not know that, so it could suggest a cheap Elemental pattern to a Tribal leatherworker. 0.9.16 fixes that and smooths the way from the route into the craft plan.

![The skill route window: six recipe rows from Leatherworking 231 to 300 with tick boxes, craft counts and costs, a summary saying 45 recipes of another specialization were left out, and the specialization button at the bottom. The screenshot is from the Korean client.](/blog/assets/img/forgeflow/0916-route.jpg)

## Where the specialization comes from

The game client's data says, for each recipe, which specialization is needed to learn it. ForgeFlow already uses LibProfessionDB's Forever data for learn ranks, and now takes this value from it too. 118 recipes belong to one specialization:

- Leatherworking: Dragonscale, Elemental, Tribal
- Blacksmithing: Weaponsmith, Armorsmith, and the master sword-, hammer- and axesmiths (masters keep the Weaponsmith recipes)
- Engineering: Gnomish, Goblin

Which one your character learned is asked from the game, so there is nothing to set up.

## Yours by default, others to compare

The route uses only your specialization's recipes, and the summary says how many others it left out.

Not chosen yet? Each press of the **Specialization** button at the bottom of the route window shows the route as another specialization would see it, recalculating the route and its cost with only the recipes that one can learn. After "no specialization" it goes back to yours.

## From the route into the plan

Every route row now has a tick box. Leave out the recipes you already have materials for, tick the rest and press **add ticked recipes to the plan**: each goes into the craft plan with the route's craft count. The plan then adds up the missing materials to buy from merchants or the auction house.

The plan tab has a search box too. Learned recipes come first, and the one you choose shows as a card with its icon, so it is clear what you are adding.

## Wheel click instead of Ctrl+click

Marking a material's merchants on the map used Ctrl+click, which is the game's appearance preview. Every Ctrl+click in the addon is now a **mouse wheel click**. "Map marking click" at the bottom of the plan tab switches it to mouse button 4 or 5, or off.

## When windows overlap

The profession window, ForgeFlow and the skill route: the one you opened or clicked last is in front, and the route window moves with the profession window.

The first attempt sorted windows by computing their frame levels, but the game changes the profession window's levels by itself on every click, and the order kept slipping. Now ForgeFlow's windows move one layer above or below the game windows. While a game window is in front, ForgeFlow's windows can be drawn behind the action bars; one click on a ForgeFlow window brings it back.

The full list of changes is in the [0.9.16 update notes](/blog/en/forgeflow/updates/0.9.16/).
