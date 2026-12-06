---
title: "Mystery Roleplay: A Clue Table and Fair-Play Rules"
description: "Mystery roleplay that plays fair: rules for hiding a solution, a clue table and a suspect table to copy, and how a real flooded-city murder world is built."
date: 2026-12-16
last_checked: 2026-12-06
---

> **Summary.** A mystery roleplay plays fair when the truth is fixed before the first scene and every clue the player needs to prove it can be found during play. This guide gives the fair-play rules, a clue table and a suspect table to copy, and shows how a published murder mystery world keeps its answer hidden from the player but not from the AI.

> Written by the Lunafic team. [Lunafic](https://lunafic.ai) is our AI roleplay app, and this guide describes it alongside the general method. Facts last checked December 6, 2026.

## Overview

A mystery is a promise: the answer exists, and a careful player can reach it. Roleplay makes that promise harder to keep than a novel does, because nobody knows in advance what the player will look at.

AI roleplay adds one more problem. An AI improvises each reply. If nobody wrote the answer down, the AI has no answer to protect, and the "solution" drifts toward whatever the player guesses. The fix is the same one game masters use at a table: decide the truth first, write it where the storyteller can read it and the player cannot, and plan the clues around it.

## Fair-play rules

Detective fiction has argued about fair play since the 1920s, when writers such as Ronald Knox and S. S. Van Dine published lists of rules for fair detective stories. Some of their rules have aged badly, but the core idea still holds: the reader must have the same chance as the detective. These rules adapt that idea to roleplay.

| Rule | What it means | How to apply it |
| :--- | :--- | :--- |
| Fix the truth first | Who did it, how, when and why is decided before play | Write it in one hidden place the storyteller reads on every reply |
| The culprit appears early | The guilty person is met in the first part of the story | Make them a character the player can talk to, not a name in a file |
| Every proof can be found | Each fact the solution needs sits somewhere the player can reach | List them in a clue table, with where each one is |
| No last-minute strangers | The solution never depends on a character or fact introduced at the end | Everyone in the solution is in the cast list from the start |
| Clues are shown, not hidden in narration | When the detective notices something, the player sees it too | The storyteller describes the clue, even if it does not explain it |
| Red herrings have honest reasons | A false lead is false because of a different, real secret | Give every suspect a secret that is not the murder |
| More than one road to each conclusion | Each key fact can be reached by two or three clues | If the player misses one, another still leads there |
| A wrong answer costs something | Accusing the wrong person has a result in the story | An innocent is punished, the culprit escapes, or the case closes |
| Time presses | The case cannot wait forever | A clock: days left, a tide, a train, a trial |

The "more than one road" rule is often called the three clue rule among game masters: for every conclusion the player must reach, plant at least three clues, because players will miss some.

## The clue table

Fill one row per clue. The columns are what a storyteller, human or AI, needs to place the clue fairly.

| Clue | Where it is found | What it proves | Who knows about it | Can it be missed? | Backup clue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Example: muddy boots by the back door | The kitchen, on the first visit | Someone came in from the garden after the rain | The cook, who will lie about it | Yes, if the player never enters the kitchen | The gardener saw footprints |
| Example: a torn ticket | The victim's coat | The victim met someone at the station | Nobody | No, the coat is searched at the start | The station clerk remembers the time |
| (your clue) | | | | | |

Three habits make the table work:

- **Write "what it proves" as one fact.** "Someone came in from the garden" is a fact. "The gardener is suspicious" is a conclusion the player should draw.
- **Mark who is lying.** A character who knows a clue and hides it gives the player someone to press.
- **Check every proof has a backup.** If a row has no backup and can be missed, the case can become impossible.

## The suspect table

| Suspect | Motive | Means | Opportunity | Alibi | Secret that is not the crime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| (name) | Why they might want it | How they could do it | Where they were, and could they reach the scene | What they claim | What they hide, and why it looks like guilt |

The last column is where red herrings come from. A suspect who lies because of an affair, a debt or an old crime acts guilty for a real reason. When the player uncovers that secret, the lie makes sense and the suspect drops off the list honestly.

## Where the truth lives in AI roleplay

The AI has to know the answer to play the culprit well, and the player must not be able to read it. In Lunafic this maps to tools that exist today:

| Need | Lunafic tool |
| :--- | :--- |
| Hide the truth from the player | [Guarded panels](https://lunafic.ai/docs/the-wiki): when a Playable World is published, the author can mark Wiki panels as Guarded, and players cannot read them. The AI still uses them |
| An answer that changes between stories | A secret in [Design endings](https://lunafic.ai/docs/design-endings): one hidden answer with up to 12 possible answers, and each new story gets one of them |
| Facts only some characters know | /secret in the reply line keeps a fact with the characters who know it ([commands](https://lunafic.ai/docs/story-commands)) |
| A clock | [Status](https://lunafic.ai/docs/character-status): a number that counts down, shown to the player |
| Endings that need proof | Ending conditions are written as what must have happened, and players never see them ([how endings work](https://lunafic.ai/docs/endings-and-finishing)) |
| Testimony the player wants word for word | [Kept moments](https://lunafic.ai/docs/kept-moments): select a line, tap Keep, and the AI does not lose its words |

## A real example: Ombara Noir: High Water

[Ombara Noir: High Water](https://lunafic.ai/scenarios/ombara-noir-high-water) is a published mystery world on Lunafic. Its hook: "a flooded city, seven days, one killer, and every death written down as drowned." The player is a private detective from upriver, hired by the Tide Warden's widow to find who chained the Warden under his own gates. This section describes how the world is built, not who did it.

**The case and its cost.** The player's goal, in the world's own words, is to "Name the Tide Warden's killer, with proof, before the bridges come down." A wrong name hangs an innocent person at the Quay gallows. That is the "wrong answer costs something" rule, stated before the first scene.

**The rules that bend the investigation.** The world's rules shape how clues behave:

- For seven days of High Water the bridges are raised and nobody leaves the city.
- The Dead House writes almost every death that week as drowned, so the official record cannot be trusted.
- After the evening bell, the police shoot anyone on the water without a lamp and a pass.
- The police captain hangs whoever is named for a murder at the next dawn.

**Status as clock and pressure.** The world tracks five values:

| Value | Kind | Role in the mystery |
| :--- | :--- | :--- |
| Days to the Bridges | Number, 7 down to 0, player only | The deadline. It drops as days pass, even when nobody acts |
| Water | Choice, from Ankle to Roofs, player only | How flooded the poor district is, which changes where the player can go |
| Wounds | Choice, from Unhurt to Dying, player only | Danger has a cost that lasts |
| Marked | Number, 0 to 5, player only | How much attention the investigation draws. Asking dangerous questions in public raises it |
| Trust | Number, 0 to 10, every other character | Who will tell the player the truth. Each suspect starts at their own value |

**Where the truth is kept.** Each suspect's Wiki page has a guarded panel for their alibi and secret, so every suspect hides something, as the suspect table above suggests. A separate Game Master page holds an open clock panel and a guarded panel for the clues. The case itself has its own page whose panels are guarded. Players can read each character's personality and background, and the answer stays out of reach.

**Endings that test the solution.** Several of the world's seven endings are ways to fail: the wrong person hangs, the detective dies in the water, or the bridges come down first. The good endings require the right name with proof, so a lucky guess is not enough.

## Playing the detective fairly

- **Keep a notebook.** /note saves a fact, like a time or a name, and the AI keeps it in mind. Saving a note uses no AI usage.
- **Keep the exact words.** When a witness says something precise, keep the line. Exact words are how a contradiction gets caught later.
- **Roll for risky moves.** [Fate](https://lunafic.ai/docs/fate) rolls It works, It works at a cost, or It fails on a move like breaking a lock. A retry keeps the same result.
- **Use OOC for pace, not for answers.** An /ooc note can ask for a slower scene. Asking the storyteller who did it ends the game.

## Limits

- **The AI judges each reply.** A character can say more than they should, or contradict an earlier clue. Retry the reply or edit the line by hand.
- **Guarded hides from players, not from the AI.** That is the point, and it also means a careless reply can leak a hint.
- **No branching inside a story.** A story cannot be rewound to try a different accusation; a new story starts the case again.

## FAQ

### What makes a mystery roleplay fair?

The answer is fixed before play, the culprit appears early, and every fact needed to prove the solution can be found during play. A wrong accusation should have a cost in the story.

### How many clues does a mystery roleplay need?

Plan at least two or three clues for every conclusion the player must reach. Players miss clues, and a single missed clue should not make the case impossible.

### Can an AI keep a mystery's answer secret?

It can, if the answer is written where the AI reads it and the player does not. Lunafic's guarded Wiki panels do this; the AI can still let a hint slip, so the author writes the truth clearly and the player can retry a reply.

## Related

- [Roleplay Terms: OOC, IC, Godmodding and Metagaming Explained](https://lunafic-ai.github.io/roleplay/guides/roleplay-terms-glossary/)
- [How to Write Endings for an Interactive Story](https://lunafic-ai.github.io/roleplay/guides/interactive-story-endings/)
- [Character Stats in AI Roleplay: Trust, Health and Affection Explained](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-character-stats/)
- [AI Roleplay With a World Wiki the AI Never Forgets](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-world-wiki/)
- [The World Bible: An AI Roleplay Wiki the AI Actually Reads](https://lunafic.ai/blog/ai-roleplay-world-bible-wiki) (Lunafic blog)
