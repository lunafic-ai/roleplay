---
title: "Export and Import Roleplay Chats: Formats by App"
description: "Export and import roleplay chats by app: official export options and formats for Character.AI, SillyTavern, Janitor AI, Chub, Kindroid, NovelAI and Lunafic."
date: 2026-11-21
last_checked: 2026-11-07
---

> **Summary.** To export and import roleplay chats between apps, check two things: whether the first app has an official export, and whether the second app reads that file format. SillyTavern's .jsonl chat file is the closest thing to a shared format, Chub and Lunafic read or write it, Character.AI and Kindroid export account data by email, and Janitor AI has no official chat export as of November 7, 2026.

> Written by the Lunafic team. [Lunafic](https://lunafic.ai) is our AI roleplay app, and this guide describes it alongside the general method. Facts last checked November 7, 2026.

## Overview

A roleplay chat is more than text. It has speakers, the order of turns, and often a character card, a persona and a lorebook behind it. An export can keep all of that, or only the words. Which one an app gives decides what can be done with the file later.

Three kinds of export exist:

- **Account data export.** Everything tied to the account, sent as an archive, usually by email after a wait. Good for keeping a record, not always easy to reuse.
- **Chat file export.** One conversation as a structured file, such as SillyTavern's .jsonl. Good for moving a chat to another app.
- **Readable export.** Plain text, a document or an image. Good for reading and posting, and usually not re-importable.

## Export and import table

Checked November 7, 2026.

| App | Official chat export | Format | Where to find it | Imports outside chats |
| :--- | :--- | :--- | :--- | :--- |
| Character.AI | Yes, as an account data export | A ZIP of JSON files, by an emailed link, per guides checked in November 2026 | Profile Settings, Account, Manage Account and Data, Export data | Not stated |
| SillyTavern | Yes, per chat | .jsonl (re-importable) or .txt (not re-importable) | Manage chat files, export button | Yes: TavernAI, Text Generation WebUI, Agnai, KoboldAI Lite, RisuAI, and Character.AI through the CAI Tools browser extension |
| Janitor AI | No official export found | Community browser extensions save TXT or JSONL | Not in the app | No chat history import, per guides checked in November 2026 |
| Chub | Yes, per chat | JSONL (SillyTavern), PNG or Text | Chat Settings | Its docs mention importing chats from other services without describing how |
| Kindroid | Yes, as an account data export | One .jsonl file with Kindroids, chat history, journal entries and more, by an emailed link | Profile, Preferences, Account privacy, Export | Not stated |
| NovelAI | Yes, per story and for all stories | .story, .scenario, .txt, clipboard, image; all stories as a .zip | Story Options, Export Story; User Settings, Account, Download All Stories | .scenario files |
| Lunafic | Yes, per chapter | DOCX, HTML, or a copy with formatting | Right panel, Tools, Export | Yes: a pasted chat log or a SillyTavern .jsonl file |

## Notes per app

### Character.AI

Character.AI's help center lists the steps: Profile, Profile Settings, Account, Manage Account and Data, Export data, or the same option in the mobile app's settings. Guides checked in November 2026 report that the download link arrives by email, stays valid for 7 days, and that an export can take 3 to 4 weeks. Recent exports are described as a ZIP with JSON files for the user, the characters and the messages. This matters more than usual: Character.AI has been in a Chapter 11 sale since October 12, 2026, with an auction set for December 1, so users who want their chats should ask for the export early.

### SillyTavern

Every chat in SillyTavern's chat manager has an export button. The .jsonl file "can be re-imported as is" and keeps the chat's metadata, but not images or attachments. The plain text download is for reading only, because it loses the metadata. SillyTavern can also import chats from several other tools, listed above.

### Janitor AI

No official chat export was found in Janitor AI's help center as of November 7, 2026. Its help pages warn that chats lost in server migrations cannot be restored. Community-made browser extensions and userscripts can save chats as TXT or JSONL. They are not made by Janitor AI, so users should read what each one asks permission for before installing it.

### Chub

Chub's docs say a chat can be exported from Chat Settings as JSONL in SillyTavern's format, as a PNG, or as text. The JSONL option makes Chub chats one of the easiest to move.

### Kindroid

Kindroid's FAQ describes an account export from Profile, Preferences, Export under Account privacy. A download link arrives by email, it expires after 7 days, and one export can be requested every 30 days. The export is a single .jsonl file with the user's Kindroids, chat history, journal entries, selfies, avatars and custom voices, with photos and videos as links. The file follows Kindroid's own layout, and Kindroid does not describe it as a SillyTavern chat file. Free accounts that have used up their message preview can still export.

### NovelAI

NovelAI's Export Story menu has five options. "To File" saves a .story file with every branch and the full history. "As Scenario" saves a .scenario file for sharing a starting point. "As Plaintext" saves only the text as .txt. There is also a copy to the clipboard and an image export that cannot be imported. User Settings has a button to download all stories at once as a .zip.

### Lunafic

Lunafic is our app. [Export](https://lunafic.ai/docs/search-and-export) is in the right panel under Tools, in a Private world and in a Playable World, on every plan. It exports the chapter the user is in, as a DOCX file, an HTML file, or a copy to the clipboard with formatting, and the speakers, languages and scene breaks come along. In a Playable World, only the user's own story is exported, and the world, its characters and its Wiki remain the author's.

[Move your chats](https://lunafic.ai/docs/import-your-chats) takes a pasted log or a SillyTavern .jsonl file. The import first asks Who is who and matches each line to its speaker, then asks where the story goes: a world or one of the user's own stories. Very long imports are folded into recaps the same way long stories are, and the story keeps the full text.

Honest limits:

- **Export is one chapter at a time.** There is no single file for a whole story.
- **No .jsonl export is listed.** The docs name DOCX, HTML and a formatted copy only.
- **Import reads two formats.** A pasted log or a SillyTavern .jsonl file. Other formats need to be pasted as text.

## Moving a chat: common paths

| From | To | Path |
| :--- | :--- | :--- |
| SillyTavern | Lunafic | Export the chat as .jsonl and upload it in Move your chats |
| Chub | SillyTavern or Lunafic | Export as JSONL (SillyTavern) from Chat Settings, then import the file |
| Character.AI | SillyTavern | Import through the CAI Tools browser extension, as SillyTavern's docs describe |
| Character.AI | Lunafic | Request the data export to keep a full record. To continue a story, copy the chat text and paste it into Move your chats |
| Janitor AI | Any app | Copy the chat text by hand, or use a community extension, then paste or import |
| Kindroid | Any app | Request the account export to keep a record, then paste the part of the chat to continue |
| NovelAI | Any app | Export As Plaintext and paste the text |

## A checklist before leaving an app

1. **Request the export first.** Some exports take weeks, and links expire after about 7 days.
2. **Keep two copies.** One structured file for re-importing, one readable file for reading and posting.
3. **Save the characters separately.** Chat files hold the conversation, not always the character card or lorebook.
4. **Check what is missing.** SillyTavern's .jsonl leaves out images, and Kindroid's export lists photos as links.
5. **Clean the log before pasting.** A log where each line starts with the speaker's name is easiest for an import to sort.

## FAQ

### Can Character.AI chats be moved to another app?

Yes, with some work. The official export gives an archive of JSON files. SillyTavern can import Character.AI chats through the CAI Tools extension, and Lunafic can continue a chat from a pasted log.

### What is a .jsonl chat file?

It is a text file with one JSON record per line. SillyTavern saves a chat this way, with each message and its speaker on its own line, and other apps such as Chub and Lunafic read or write that layout.

### Does Janitor AI have an export button?

Not as of November 7, 2026. Users rely on copying the text or on community browser extensions.

### Does Lunafic export a whole story at once?

No. Export works per chapter, as DOCX, HTML or a formatted copy, on every plan.

## Related

- [AI Roleplay App Comparison Table 2026: Memory, Control, Languages, Price](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-app-comparison/)
- [Character Stats in AI Roleplay: Trust, Health and Affection Explained](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-character-stats/)
- [AI App for Writing Long Stories Chapter by Chapter: How It Works](https://lunafic-ai.github.io/roleplay/guides/ai-roleplay-chapters/)
- [Character.AI filed for bankruptcy, and how I think the AI roleplay economy looks from here](https://lunafic.ai/blog/character-ai-bankruptcy-ai-roleplay-economy) (Lunafic blog)
- [The Best Character.AI Alternatives in 2026, An Honest Comparison](https://lunafic.ai/blog/best-character-ai-alternatives-2026) (Lunafic blog)
