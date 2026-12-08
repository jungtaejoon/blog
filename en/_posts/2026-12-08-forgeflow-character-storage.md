---
title: "Which alt's bank had that leather? Account-wide character storage — ForgeFlow 0.9.17"
description: ForgeFlow 0.9.17 shows the bags and banks of every character on your account in one bank-style icon grid. How it saves, filters and sorting, holders in tooltips and the craft plan, and the fix for profession windows that looked empty.
project: forgeflow
ref: forgeflow-character-storage
kind: guide
image: https://jungtaejoon.github.io/blog/assets/img/forgeflow/0917-storage.jpg
---

Raise a few alts and your materials end up everywhere. The craft plan says you are 20 Thick Leather short while 40 of them sit in another character's bank. ForgeFlow 0.9.17 adds **Characters & storage** to see it all on one screen.

![The storage page. Characters on the left; on the right, location and kind filters and a sort button above rows of item icons laid out like a bank.](/blog/assets/img/forgeflow/0917-storage.jpg)

## How it saves

Open it from the workshop menu on the left of the ForgeFlow window, or with `/fflow storage`.

- Logging in or opening your bags reads all bags and the reagent bag.
- Opening the bank reads the bank, its bags and the reagent bank. The first time a character does this, chat says so once.
- After that only the bags that change are read again. The bank updates while it is open and keeps its last contents when closed.

Log in once with each character and open their bags and bank, and the list fills up. The record stays in the addon's saved file on this computer and is never sent to the server.

## Like a bank, as icons

It started as a list of names and counts, but icons like a bank are much faster to scan, so it became a grid.

- 15 columns by 10 rows, 150 slots a page. The wheel scrolls a row; Previous and Next turn a page.
- Each slot shows its count, and uncommon or better items get a quality-colored border.
- Hover an icon and its tooltip lists which characters keep how many in their bags and bank.

## Filter and sort

- **Location:** anywhere, bags or bank. With bank, the counts are bank-only too.
- **Kind:** reagents, consumables, gear, recipes or other, following the game's item classes.
- **Sort:** each click cycles kind → name → count → quality. The default, kind, lays things out like a sorted bank: reagents, consumables, gear, with higher quality first within a kind.
- These combine with the name search and with picking a single character on the left.

## In tooltips and the craft plan

You don't need to open the page. Any item tooltip gets a "ForgeFlow holders" section with counts per character and a total. Items only in the current character's bags are left out, since the game already shows those. A checkbox on the storage page turns it off.

Shortage rows in the [craft plan](/blog/en/2026/12/07/forgeflow-specializations-plan/) also show "Other characters N", so you can check whether to mail something over before you buy.

## Profession windows that looked empty

Some players saw the skill bars in the profession window, or the Heritage Challenge content, vanish with ForgeFlow on. ForgeFlow was changing game windows' layer (strata) to order windows, and WoW re-stacks everything inside a window when its layer changes, burying the bars and content behind the background.

ForgeFlow now never touches game windows and moves only its own. Click a ForgeFlow window and it comes in front of HUD addons like unit frames and of the profession book; click a game window and ForgeFlow steps back behind it.

The full list of changes is in the [0.9.17 update note](/blog/en/forgeflow/updates/0.9.17/).
