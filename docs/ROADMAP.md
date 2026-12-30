# Roadmap

## Foundation
- [ ] Agree on users, requirements and release boundaries.
- [ ] Review data design and technology trade-offs.
- [ ] Commit all ten Markdown files and verify the commit.

## First release
**Journey:** A person sees a strange light. They set their place, describe the light, and get the most likely match or "no match found", in Hindi or English.

This journey comes first because strange lights caused the most harm in the [problem statement](REQUIREMENTS.md#problem).

### Must have
The journey fails without these.

| Feature | What breaks without it |
|---|---|
| F01 Set a place | The app can't work out what was above the person. |
| F02 Hindi or English | People who don't read English can't use the answer, and the main users are in villages and small towns. |
| F03 Describe the light | There is nothing to compare with the sky. |
| F04 See the likely matches | The person's question stays unanswered. |
| F05 "No match found" | The app would have to force a wrong answer, which could feed a rumour. |

### Should have
Important, but the person has another way.

| Feature | Fallback for now |
|---|---|
| F06 Sky view | The answer gives the direction and height as text. |
| F15 Share on WhatsApp | The person sends a screenshot. |

### Could have
Useful if time remains.

- F07 and F08, "Moon tonight". They reuse the place and the sky calculation from the must-have features. Until then, people can check a calendar and a weather app.

### Won't have this release
These are still planned. See "Later versions" for the order.

- Stars tonight: F09, F10.
- Sun in a flat: F11, F12, F20.
- Space news and its review: F13, F14, F23, F24, F25, F28.
- Accounts, history and feedback: F16, F17, F18, F19, F22, F26, F27.
- Reminders: F21.

### One-minute demo script
It uses only the must-have features. The light is Jupiter, and the date is fixed so the answer is the same every time.

| Time | What I do | What the audience sees |
|---|---|---|
| 0:00 | Say: "Someone in Bengaluru saw a very bright light in the east and thinks it is a drone." | The start page |
| 0:10 | Set the place to Bengaluru (F01). | The place name on the page |
| 0:15 | Enter 30 December 2026, 10:30 PM, east, low in the sky, very bright, not moving (F03). | The filled form |
| 0:30 | Ask for the answer (F04). | Jupiter as the first match, with the reason |
| 0:40 | Switch to Hindi (F02). | The same answer in Hindi |
| 0:45 | Change the report to a very bright light in the north that moves in circles (F05). | "No match found", and what the app can't check |
| 0:55 | Say: "It tells you what it knows, and it never says a light is safe." | The same page |

### Review list
The script works without these, so each one needs a reason to stay in the release.

- F06 and F15: build them after the must-have features work.
- F07 and F08: start them only if the first release is finished early.
- Satellites in F04: keep them, because Starlink satellites were reported as drones in Bihar.
- Planes in F04: add them last. Free live data covers only a light the person can see right now, not one from last night.

### Version 1 is complete when
- [ ] The demo script runs from start to end without help.
- [ ] Five friends say what they think Jupiter is, use the app, then name it again. At least four get it right after using it.
- [ ] A made-up light that fits nothing gives "no match found" in Hindi and English.

## Later versions
In this order. The aim is to have versions 2 to 5 working before the camp's projects close on 22 January 2027.

| Version | Feature | User benefit | Evidence needed first |
|---|---|---|---|
| 2 | Moon tonight, accounts and feedback: F07, F08, F16 to F19, F22, F26, F27 | People know when and where to look for the moon, and can keep their answers. | Version 1 is complete, and moonrise matches a published time for three cities. |
| 3 | Stars tonight: F09, F10 | City people find out what they can see and where to go. | The darkness level looks right for two places I know. |
| 4 | Sun in a flat: F11, F12, F20 | People choosing a flat can compare sunlight before they pay. | The app's hours of sun match one real window on a sunny day. |
| 5 | Space news: F13, F14, F23, F24, F25, F28 | People can check a forward before they share it. | 20 real space forwards are collected, with a count of how many already have a fact check. |
| After the camp | Reminders: F21 | People don't miss a moonrise or a bright satellite. | People come back to the app more than once. |
