---
title: "Character Stats in AI Roleplay: Trust, Health and Affection Explained"
description: "Character stats in AI roleplay explained: the kinds of stat, the fields each one needs, how changes are shown to the player, and a real world with three stats."
date: 2026-11-18
last_checked: 2026-11-07
---

> **Summary.** Character stats in AI roleplay are a few values, such as trust, health or affection, that the app keeps next to the story and changes only when a reply shows a reason. On Lunafic this feature is called Status: a world can track up to six values, each change appears as a small marker in the story, and the player can edit or undo any value.

> Written by the Lunafic team. [Lunafic](https://lunafic.ai) is our AI roleplay app, and this guide describes it alongside the general method. Facts last checked November 7, 2026.

## Overview

A stat turns something the story implies into something the player can see. "She trusts you a little more" becomes Trust going from 3 to 4. Games have done this for decades with health bars and relationship meters. In AI roleplay it is harder, because no code decides when a stat moves. The AI reads the scene and judges.

There are two common ways to do it:

- **Stats in the chat text.** The user asks the AI to print a stat block at the end of every reply, like "Affection: 5". It works on any app, but the numbers live only in the messages. They can jump, drift, or disappear once old messages fall out of the AI's context.
- **Stats as app data.** The app stores each value outside the chat, sends the current values to the AI, and records each change. The values survive however long the story gets, and the player can fix them.

Stats are different from story memory. Memory holds what happened. A stat holds where something stands right now, as one number, choice or short line.

## The kinds of stat

Lunafic's [Status](https://lunafic.ai/features/character-status/) uses three kinds of value, described in the [Status docs](https://lunafic.ai/docs/character-status). Other apps and hand-made stat blocks use the same three, under different names.

| Kind | What it stores | Example | Good for |
| :--- | :--- | :--- | :--- |
| Number | A value in a range, with a starting point | Trust 2, from 0 to 10 | Anything that goes up and down: health, trust, money, days left |
| Choice | One option from a short list | fine, hurt, badly hurt | States with clear steps, like injury or alert level |
| Short line | A few words | Sees you as: a useful stranger | How one character sees another, which numbers flatten |

Lunafic offers ready-made sets that add their values in one tap:

| Set | Values it adds | Made for |
| :--- | :--- | :--- |
| Status board | Health, Energy, Level | Fantasy and action |
| Battle | Attack, Defense | Fights, dungeons, tournaments |
| Condition | fine, hurt or badly hurt | Any story where injury matters |
| Relationship | Trust and Sees you as | Romance, drama, slow trust |
| Case file | Nerve | Mystery and horror |

The Relationship set lets the author pick what it tracks: Trust, Love, Friendship, Rivalry, Respect or Fear. The docs suggest one or two, the bonds the story is really about.

## The fields of one value

Each value is a small spec. These are the fields Lunafic asks for, and they are a good checklist for any stat system.

| Field | What it does | Notes |
| :--- | :--- | :--- |
| Name | What players see on the card | Short and plain, like Trust |
| Kind | Number, choice or short line | Decides how the value looks |
| From, to, starts at | The range of a number and where each story begins | One character can start differently |
| Changes when | The event that moves the value | Required. The AI changes the value only when the story shows this happen |
| Most it can move in one reply | A cap per reply | Stops one good deed from jumping Trust from 2 to 9 |
| Who has it | Everyone, everyone but the player, or only the player | A clock or a score often belongs to the player alone |

A world can keep up to six values. Every character has them unless the author leaves someone out, and the player's character has them too.

## How changes are shown

The rules for display matter as much as the numbers.

- **A marker where it happened.** When a reply changes a value, a small marker appears in the story at that spot, so the player sees the cause and the change together.
- **Most replies change nothing.** A value moves only when the reply itself shows the event, and it can fall just as easily as it rises.
- **Values where the player looks.** Players see their values in In this scene, on the character card, on each character's Wiki page, and under their own character in the right panel.
- **The setup stays hidden.** Players never see the author's setup, such as the Changes when lines.
- **Two tabs per character.** This story changes the values of the current story only. Every new story changes how new stories start, and Use this story's values copies the current values over.
- **The player can correct it.** The docs call the numbers a record of what happened, and both the author and the player can edit or undo any value at any time.

## A real example: Rank The Hero

[Rank The Hero](https://lunafic.ai/scenarios/rank-the-hero) is an original Lunafic world set in a superhero academy. In the city of Varshapur, a hero's strength equals the number of people who believe in them, and that count glows live on screens across the city. The player is a new cadet whose count reads zero, with ninety days until the Rain Census. As the prologue puts it, "Under a thousand believers, the Director strikes you off."

The world uses three values, and each one shows a different use of Status:

| Value | Kind and range | Who has it | What it does in the story |
| :--- | :--- | :--- | :--- |
| Believers | Number, 0 to 4,000,000, starts at 0, at most 100 per reply | Everyone | The world's central rule made visible. It rises with public rescues and wins, falls after a public failure or scandal |
| Days to the Census | Number, 90 down to 0, at most 1 per reply | Only the player | A clock. It counts down by the days that pass in the story |
| Respect | Number, 0 to 10, starts at 2, at most 2 per reply | Everyone but the player | How each character rates the player. It goes up with courage and kept promises, down with lies or showing off |

Three design choices are worth copying:

- **Starting values tell history.** Each character can start with their own Believers count. Hoshimiya Rei, the top cadet, starts at 2,000,000, so the gap between her and the player is visible from the first scene.
- **One value is a clock.** Days to the Census gives the story a deadline without the author writing dates into every scene.
- **The rules can be read as events.** The Changes when line for Believers names public rescues, scandals and losses on screen, things a reply can show. It even notes that for the villains of the world the count measures the people who fear them, which matches the world's rule that fear counts as belief.

## Writing a stat the AI can follow

- **Write an event, not a feeling.** "Goes up when the player keeps a promise" works. "Goes up when she likes you more" leaves the AI guessing.
- **Write the down rule as clearly as the up rule.** A stat that only rises becomes a progress bar.
- **Cap the step.** A small cap per reply keeps the number honest over a long story.
- **Track fewer things.** Two values the story is about are worth more than six it ignores.
- **Give the player's own values a purpose.** A clock, a score or their health gives them something to manage.

## Constraints and trade-offs

- **The AI judges each change.** It can miss a moment or read one differently than the player did. That is why markers are shown in place and values can be edited.
- **Values belong to one story.** Each story keeps its own values. Changing the setup changes how new stories start, and stories already running keep their own values.
- **Six values at most.** This keeps the AI's attention on the few that matter.
- **Stats are not the plot.** A number can show that trust grew, but the scene still has to earn it. Status is optional, and a world without it plays exactly as before.

## FAQ

### Does the AI change a stat on every reply?

No. It changes a value only when the reply shows the event in its Changes when line, and most replies change nothing.

### Can the player change a stat that went wrong?

Yes. Either the player or the author can edit a value or undo its last change. The docs describe the numbers as a record of the story, not a verdict.

### Does Status work in a Private world?

Yes. A Private world can pick a set on its last setup step or skip it. Later, Status opens from the top of the Wiki or from the right panel of the story.

### Can endings depend on stats?

An ending's conditions are written as a prompt the AI reads, so an author can name a value in them. Rank The Hero ties its story to the Rain Census, where the Believers count decides who stays.

## Related

- [AI Roleplay App Comparison Table 2026: Memory, Control, Languages, Price](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-app-comparison/)
- [Isekai, Regression and Transmigration: A Trope Reference for Roleplay](https://lunafic-ai.github.io/roleplay/guides/isekai-regression-transmigration/)
- [AI Roleplay With a World Wiki the AI Never Forgets](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-world-wiki/)
- [Claude in Lunafic, Character Status, Memory and Story Improvements](https://lunafic.ai/blog/claude-in-lunafic-character-status-memory-improvements) (Lunafic blog)
