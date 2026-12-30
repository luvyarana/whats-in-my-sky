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

[Requirement IDs and demonstration that proves it works.]

## Later versions
[Feature, user benefit and evidence needed to prioritise it.]
