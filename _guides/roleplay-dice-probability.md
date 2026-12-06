---
title: "Dice in Roleplay: Probability Table for d6, d20 and Fate Checks"
description: "Dice in roleplay with exact odds: d20 checks with advantage, 2d6 three-result bands, d6 pools and Fate dice, plus how a three-result roll shapes a story."
date: 2026-12-30
last_checked: 2026-12-06
---

> **Summary.** Dice in roleplay turn a risky move into a known chance: a d20 roll of 11 or higher succeeds exactly 50% of the time, and a 2d6 roll read as 10+, 7 to 9, or 6 and under gives 16.7% full success, 41.7% success with a cost and 41.7% failure. This guide lists the exact odds for single d6, d20 with advantage, 2d6 bands, d6 pools and Fate dice, and how a three-result roll works in AI roleplay.

> Written by the Lunafic team. [Lunafic](https://lunafic.ai) is our AI roleplay app, and this guide describes it alongside the general method. Facts last checked December 6, 2026.

## Overview

A die answers one question the storyteller should not answer alone: does this risky move work? In a game with a human game master, the dice keep the game master fair. In AI roleplay they do something else as well. An AI partner tends to let the player succeed, because agreeing is the easy reply. A roll gives the story a failure it did not choose.

Every probability on this page was computed exactly, by listing every possible roll, and rounded to one decimal place. "At least" means the roll or higher.

## Single d6

| Need at least | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Chance | 100% | 83.3% | 66.7% | 50.0% | 33.3% | 16.7% |

One d6 is coarse. Each face moves the chance by 16.7 points, which makes it good for quick yes or no questions and poor for fine skill differences.

## d20 checks, with advantage and disadvantage

The d20 is flat: every number from 1 to 20 has a 5% chance. Advantage means rolling two d20 and keeping the higher, disadvantage means keeping the lower, as in Dungeons and Dragons fifth edition.

| Need at least (DC) | Normal roll | With advantage | With disadvantage |
| :--- | :--- | :--- | :--- |
| 2 | 95.0% | 99.8% | 90.2% |
| 5 | 80.0% | 96.0% | 64.0% |
| 8 | 65.0% | 87.8% | 42.2% |
| 10 | 55.0% | 79.8% | 30.2% |
| 11 | 50.0% | 75.0% | 25.0% |
| 12 | 45.0% | 69.8% | 20.2% |
| 13 | 40.0% | 64.0% | 16.0% |
| 15 | 30.0% | 51.0% | 9.0% |
| 18 | 15.0% | 27.8% | 2.2% |
| 20 | 5.0% | 9.8% | 0.2% |

A natural 20 comes up 5.0% of the time on one die and 9.8% with advantage. Advantage helps most in the middle: at DC 11 it adds 25 points, at DC 20 it adds under 5.

## 2d6 sums

Two d6 added together make a curve. Middle results are common and the extremes are rare, so a modifier of +1 matters more near 7 than near 12.

| Sum | Exactly this | At least this |
| :--- | :--- | :--- |
| 2 | 2.8% | 100% |
| 3 | 5.6% | 97.2% |
| 4 | 8.3% | 91.7% |
| 5 | 11.1% | 83.3% |
| 6 | 13.9% | 72.2% |
| 7 | 16.7% | 58.3% |
| 8 | 13.9% | 41.7% |
| 9 | 11.1% | 27.8% |
| 10 | 8.3% | 16.7% |
| 11 | 5.6% | 8.3% |
| 12 | 2.8% | 2.8% |

## Three results from 2d6

Games in the Powered by the Apocalypse family read 2d6 plus a modifier as three bands: 10 or more is a full success, 7 to 9 is a success with a cost or a hard choice, and 6 or less is a miss.

| Modifier | Full success (10+) | Success with a cost (7 to 9) | Miss (6 or less) |
| :--- | :--- | :--- | :--- |
| -1 | 8.3% | 33.3% | 58.3% |
| 0 | 16.7% | 41.7% | 41.7% |
| +1 | 27.8% | 44.4% | 27.8% |
| +2 | 41.7% | 41.7% | 16.7% |
| +3 | 58.3% | 33.3% | 8.3% |

The middle band is the point of the design. At +0 to +2, a cost or a hard choice is one of the two most likely results. Stories move because success often comes with a new problem.

## d6 pools

Blades in the Dark style pools roll several d6 and read the highest die: a 6 is a full success, two or more 6s is a critical, 4 or 5 is a partial success, and 1 to 3 is a failure. With zero dice, the player rolls two and keeps the lower, and cannot get a critical.

| Dice in pool | Critical | Full success | Partial | Failure |
| :--- | :--- | :--- | :--- | :--- |
| 0 (two, keep lower) | 0% | 2.8% | 22.2% | 75.0% |
| 1 | 0% | 16.7% | 33.3% | 50.0% |
| 2 | 2.8% | 27.8% | 44.4% | 25.0% |
| 3 | 7.4% | 34.7% | 45.4% | 12.5% |
| 4 | 13.2% | 38.6% | 42.0% | 6.2% |

Each extra die cuts the failure chance roughly in half.

## Fate dice (4dF)

Fate dice have two plus sides, two minus sides and two blank sides. Four of them are rolled and added, giving a result from -4 to +4 with 0 the most common.

| Result | Exactly this | At least this |
| :--- | :--- | :--- |
| -4 | 1.2% | 100% |
| -3 | 4.9% | 98.8% |
| -2 | 12.3% | 93.8% |
| -1 | 19.8% | 81.5% |
| 0 | 23.5% | 61.7% |
| +1 | 19.8% | 38.3% |
| +2 | 12.3% | 18.5% |
| +3 | 4.9% | 6.2% |
| +4 | 1.2% | 1.2% |

The roll is added to a skill. Because 0 comes up most often, skill decides most outcomes and the dice nudge them, by one step 39.5% of the time.

## Streaks: why a good chance still fails

A long story asks for many rolls. The chance that every one of them succeeds drops fast.

| Chance per roll | All 3 succeed | All 5 succeed | All 10 succeed |
| :--- | :--- | :--- | :--- |
| 50% | 12.5% | 3.1% | 0.1% |
| 65% | 27.5% | 11.6% | 1.3% |
| 80% | 51.2% | 32.8% | 10.7% |
| 90% | 72.9% | 59.0% | 34.9% |

Even at 80% per roll, a character who rolls ten times fails at least once in about 9 stories out of 10. That is useful: a failure the player saw coming is easier to accept than one the AI invents.

## Fate on Lunafic

Lunafic has a die of its own, described on the [Fate docs page](https://lunafic.ai/docs/fate). It does not use numbers. It lands on one of three stamps:

| Stamp | What the docs say it means |
| :--- | :--- |
| It works | The character succeeds |
| It works, at a cost | The character succeeds, and it costs something real: time, trust, a wound, a secret or a new problem |
| It fails | The character does not succeed. The failure opens a new problem or another way forward |

The rules of the roll, from the same page:

- **Where it is.** In [MC Mode](https://lunafic.ai/features/mc-mode/) the die sits beside Send. It is hidden in Author Mode and while a reply is being written.
- **How it works.** The player writes a move, taps the die, and the stamp shows in the reply line. The words can still change after the roll. The stamp goes out with the move and shows on it in the story, and the AI writes what happens.
- **One roll per move.** There is no second roll. A reload keeps the stamp, and a retry of the reply keeps the same result.
- **Always optional.** A small cross beside the stamp sends the move without the roll. A move without a roll is written the usual way.
- **Off for one story.** Fate can be set to Off under How the story plays, in the Writing tab of [Narrative Settings](https://lunafic.ai/docs/narrative-settings).

The docs do not publish how often each stamp comes up, so this page gives no odds for it. Its three results follow the same shape as the 2d6 bands above: yes, yes with a cost, no.

## Example: Bought by the Undefeated

[Bought by the Undefeated](https://lunafic.ai/scenarios/bought-by-the-undefeated) is an original Lunafic world set in Big Harbour, a port city where rich families settle quarrels with licensed fights between hired fighters, and the result is law. The player is a pit fighter whose contract was just bought by Mo Qinglan, the city's undefeated champion. The only way out of the contract is to beat her.

The world's rules give a roll real stakes:

- **The Hundred List.** A fighter may challenge someone at most five places above them, and the winner takes the loser's place. Every fight moves the player up or down a ladder.
- **Aura burns.** Aura makes a fighter stronger and faster. Pushed too far, it burns: the hair goes ash grey, and a burned-out fighter can never draw it again.

Those two rules give each stamp an obvious shape. Suppose the player's move is to push aura for one more exchange in a ranked fight. It works: the strike lands. It works, at a cost: the strike lands and the burn has started, which fits the docs' list of costs as a wound or a new problem. It fails: the opponent keeps the place on the List, and the story moves on from a loss. A world with a clear price for power gives the AI an honest cost to write.

## Choosing a dice system for AI roleplay

| System | Results | Good for | Watch out for |
| :--- | :--- | :--- | :--- |
| Single d6 | Yes or no | Quick questions, luck | Big steps between faces |
| d20 against a number | Yes or no, with a margin | Skill checks, games with many modifiers | A flat line: a weak and a strong character feel close |
| 2d6 bands | Yes, yes with a cost, no | Story-first play, drama | Needs someone to invent good costs |
| d6 pool | Four results | Heists, planned risks | More bookkeeping |
| 4dF | -4 to +4 added to a skill | Skill-heavy characters | Dice rarely swing the result |
| Lunafic Fate | Three stamps | MC Mode stories in Lunafic | Odds are not published |

## Constraints and trade-offs

- **A roll decides, the writer still writes.** A die says the move fails. The AI or the game master still chooses how, and a weak description can make a failure feel like nothing happened.
- **Costs need material.** "It works, at a cost" is only as good as the costs the world offers. Worlds with clear prices, like a power that burns, make it easier.
- **Too many rolls flatten a story.** Rolling for every door makes chance the main character. Rolls work best on moves where both results are interesting.
- **Probabilities are per roll.** The tables assume fair dice and one roll at a time. House rules, rerolls and bonuses change them.

## FAQ

### What are the odds of rolling a natural 20?

5.0% on one d20. With advantage, rolling two and keeping the higher, it is 9.8%.

### What is the most common result on 2d6?

7, at 16.7%. A sum of 7 or more comes up 58.3% of the time.

### Can a Lunafic Fate roll be thrown again?

No. Each move gets one roll, and a reload or a retry of the reply keeps the same stamp. The player can send the move without the roll by tapping the cross beside the stamp.

### Does the Fate die work in Author Mode?

No. The docs say the die is shown only in MC Mode and is hidden in Author Mode.

## Related

- [Character Stats in AI Roleplay: Trust, Health and Affection Explained](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-character-stats/)
- [Mystery Roleplay: A Clue Table and Fair-Play Rules](https://lunafic-ai.github.io/roleplay/guides/mystery-roleplay-clues/)
- [AI Roleplay Where You Play Your Own Character: How It Works](https://lunafic-ai.github.io/roleplay/guides/play-your-own-character/)
- [Play as Your Own Character Without the AI Writing Your Lines (MC Mode)](https://lunafic.ai/blog/mc-mode-play-as-your-own-character) (Lunafic blog)
