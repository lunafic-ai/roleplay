---
title: "How to Write Endings for an Interactive Story"
description: "How to write endings for an interactive story or AI roleplay: kinds of endings, conditions, hints and epilogues, plus how Lunafic endings work, with an example."
date: 2026-11-25
last_checked: 2026-12-06
---

> **Summary.** To write endings for an interactive story, name the question the story asks, then write each ending as a set of facts that must be true when the story stops, plus a short closing scene. On Lunafic, an author adds up to seven endings to a Playable World, and after a minimum number of turns the AI reads each ending's conditions and delivers the one the story earned.

> Written by the Lunafic team. [Lunafic](https://lunafic.ai) is our AI roleplay app, and this guide describes it alongside the general method. Facts last checked December 6, 2026.

## Overview

A book has one ending, written in advance. An interactive story has a player who makes choices the author never saw, so its endings cannot be written as fixed scenes that play at a fixed time. They have to be written as outcomes: what must have happened, who must be there, and what the player did or refused.

Most AI roleplay has no endings at all. The chat goes on until the player stops, and the story fades out instead of finishing. An ending gives choices a weight and the story a last page.

An ending is not branching. The story stays one line of events, and the ending is where that line stops. Trying another path means a new session or a copy of the world, and endings need neither.

## Kinds of endings

A useful set covers both success and failure, so the player feels that losing was possible.

| Kind | What it rewards | Example shape |
| :--- | :--- | :--- |
| Main ending | Finishing the central task | The case is solved, the war ends, the curse breaks |
| Failure ending | Running out of time or making the wrong call | The deadline passes, the wrong person is trusted |
| Bittersweet ending | Winning at a cost | The goal is reached, but something is lost on the way |
| Relationship ending | How the player treated one character | A rival becomes an ally, a guarded character lets someone in |
| Hidden ending | Unusual play, or every condition at once | The player kept every promise, or found the thing nobody looks for |

A failure ending is not a punishment. A good one still closes the story with care.

## A method in six steps

1. **Name the question.** Every story asks one thing: who is the killer, will she say yes, can the town survive the winter. Each ending is one answer to that question.
2. **List the outcomes, not the scenes.** Write two to seven endings as one line each. If two lines would feel the same to the player, merge them.
3. **Write conditions as facts.** "The player told the truth at the trial and the captain was present" can be judged. "The player was brave" cannot.
4. **Set the earliest point.** An ending that fires in the first few exchanges feels cheap. Decide how much story must pass first.
5. **Give each ending a path.** One line that points at the route without spoiling it. A rare ending with no hint is a wall, not a reward.
6. **Write the last image.** A short closing scene of a few sentences, ending on one concrete thing: an object left behind, a sound, a choice the character makes after it is over.

Then try to reach each ending on purpose. If one cannot be reached, its conditions ask for something the story never offers.

## How endings work on Lunafic

On Lunafic, endings belong to Playable Worlds. An author adds them in the world's Endings step, up to seven per world. Each ending has these fields, as described in [Design endings](https://lunafic.ai/docs/design-endings):

| Field | Needed for release | What it does |
| :--- | :--- | :--- |
| Ending name | Yes | Named by feeling, like The sad ending or The true ending |
| For role | No | Any role, or one role. A role ending only reaches players of that role |
| Ending rarity | No | Common, Rare or Legendary. Players see the rarity on found and locked endings |
| Ending available at | Yes, at least 10 | The earliest turn the ending can happen |
| Detailed conditions | Yes | A prompt for the AI: what must have happened, who must be present, what the player did or refused. Up to 2,000 characters |
| Epilogue | No | A short example of the closing scene, so the AI can tailor it. Up to 2,000 characters |
| Ending hint | Yes | One line, up to 200 characters, that points at the path without spoiling it |
| Image | No | Shown full width when the ending is reached |

An ending is Ready when it has a name, conditions, a hint and a turn count of at least 10. Incomplete endings are drafts. They never block a release and never reach players, and one ready ending is enough to release. Under each ending, a strip called The AI will read shows exactly what the AI receives.

During play, as [Endings, and how a story finishes](https://lunafic.ai/docs/endings-and-finishing) describes:

- Once the minimum turn count has passed, the AI checks the conditions against the story so far and judges whether the ending is earned. A single reply can deliver at most one ending.
- The player can reach endings written for their role, plus endings open to any role.
- In the right panel, This world, then Endings shows how many endings the player reached out of how many exist. Reached endings show their name and rarity. An ending not yet found shows as a locked card with its name blurred. The player still sees its rarity and the author's hint, while the conditions and the epilogue stay hidden.
- When an ending arrives, a card shows its name, rarity and artwork. The epilogue written above the card is the real finish. The card asks how the world felt, and Keep this story closes it, so the player can keep playing. Finish this story on the same card ends the story with that epilogue as its last scene, as [Finish a story](https://lunafic.ai/docs/finish-a-story) describes.
- A player who plays as themselves or writes their own hero has no ending to reach. Endings are written for roles.

## Writing conditions the AI can judge

The conditions field is read by the AI, not by a rules engine. It works best when it reads like a short checklist of things a reader could point to in the story text.

- **Name people.** "Mara is locked in the cellar" is clearer than "the right person is caught."
- **Name actions, including refusals.** What the player did, and what they refused to do, are both facts the AI can find.
- **Say what must not have happened.** A line like "the letter was never delivered" separates a failure ending from a win.
- **Keep one ending per outcome.** If two endings can both be true at the same moment, the AI has to pick, and only one arrives per reply.
- **Put the mood in the epilogue, not the conditions.** Conditions decide whether the ending happens. The epilogue shows how it feels.

A hint should point at a habit or a place, not at the answer. "Watch who eats last" tells the player what to notice without saying what they will find.

## Example: Seven at Hollowmere

[Seven at Hollowmere](https://lunafic.ai/scenarios/seven-at-hollowmere) is an original horror mystery on Lunafic, written by our team. After a white-out sends a bus off a mountain pass, six survivors climb to Hollowmere Lodge and find that the old caretaker has laid out seven bowls. Something called the Borrowed wears one of their faces. From the second dusk, the survivors may bar one person in a stone ice house, and at sunrise a borrowed face slips off. The valley plough arrives on the fourth morning, and whatever has not been caught rides down the mountain with everyone.

Its endings follow from one question: who is wearing a stolen face?

- **Seven endings, the maximum.** They run from Common to Legendary, so some finishes are much harder to reach than others.
- **The answer changes per story.** The world's description says every story wears a different face. Most of its endings depend on whose face the Borrowed wears in that particular story, so the same player can replay and reach a different finish.
- **A failure ending is built in.** One ending covers the plough arriving while the Borrowed is still free. The prologue already warns the player about it, so the deadline is felt from the first scene.
- **Any of the seven can be played.** The endings are open to any role, so the player can be the folklore student, the nurse or the priest and still reach them.
- **Short and early.** Each ending can arrive from turn 10, the lowest the app allows, and each epilogue is a few sentences ending on one concrete image.

This guide does not list the ending names, hints or conditions. Players find those by playing.

## Constraints and trade-offs

- **The AI judges, not a script.** Conditions are a prompt. A clear condition is judged well most of the time, and a vague one can fire early, late, or not at all.
- **Hints are public.** A locked ending shows its rarity and the author's hint, so every player reads the hint before reaching the ending. Write it to point at the path, not to give the answer.
- **Endings need a role.** Players who play as themselves or as their own hero cannot reach endings.
- **Reaching an ending does not lock the story.** The player can keep playing after the card, or press Finish this story to end it there.

## FAQ

### How many endings should an interactive story have?

Enough that each one answers the story's question differently. Two to four is common for a short story. Lunafic allows up to seven per Playable World, and one ready ending is enough to release.

### Should an interactive story have a bad ending?

Usually yes. A failure ending makes success feel earned, and it gives players who lose a real finish instead of a story that just stops.

### Do players see the conditions of an ending?

No. An unfound ending shows as a locked card with its name blurred. The player sees its rarity and the author's hint, but the conditions and the epilogue stay hidden.

### Does an ending mean the story branches?

No. A Lunafic story is one line of events, and the ending is where that line stops. Branching inside a story is currently off.

## Related

- [AI App for Writing Long Stories Chapter by Chapter: How It Works](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-chapters/)
- [How to Keep AI Roleplay Consistent After Many Chapters](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-consistency/)
- [Character Stats in AI Roleplay: Trust, Health and Affection Explained](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-character-stats/)
- [An App Where You Control Your Character and the AI Plays Everyone Else](https://lunafic-ai.github.io/roleplay/guides/ai-plays-everyone-else/)
- [An AI App for Writing Long Stories, Chapter by Chapter](https://lunafic.ai/blog/ai-roleplay-long-stories-chapters) (Lunafic blog)
