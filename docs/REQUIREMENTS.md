# Requirements

## Problem
**User:** People in villages, small towns and hostels who see a strange light and ask about it on WhatsApp. The app also serves families waiting for the moon, city students who want to see stars, people choosing a flat, and anyone who receives a space forward.

**Current workaround:** They guess, ask on WhatsApp or search for "bright light in the sky". The right answers are spread across sky maps, flight trackers, weather sites and fact-check pages, and most of these expect you to know what you are looking for.

**Frequency and impact, with sources:**
- Strange lights: police in UP got [at least 1,300 calls](https://theprint.in/ground-reports/sleepless-in-western-up-everybody-is-panicking-about-drones/2724418) about "drones" between June and early August 2025. Most had no basis, people were beaten and one man was killed.
- Strange lights: in Bihar, reported drones were [Starlink satellites](https://www.tribuneindia.com/news/india/drone-like-objects-seen-in-bihar-turn-out-to-be-starlink-satellites).
- Strange lights: the Indian Army logged [329 sightings](https://www.ibtimes.co.in/mistaken-identity-indian-army-spends-6-months-tracking-039chinese-spy-drones039-but-finds-they-were-planets-495172) of suspected spy drones that were Jupiter and Venus.
- Space news: NASA had to deny a viral claim that [Earth would lose gravity for seven seconds](https://www.yahoo.com/news/articles/fact-check-posts-citing-nasa-110000505.html).
- Moon: on Karwa Chauth 2026, [clouds threatened the moon sighting in Delhi](https://www.oneindia.com/lifestyle/what-to-do-if-the-moon-is-not-visible-due-to-clouds-on-karwa-chauth-2026-8245529.html).
- Stars: only [6 of 50 Indian cities](https://www.newsbytesapp.com/news/india/new-study-6-of-50-indian-cities-see-milky-way/tldr) in a study are dark enough to see the Milky Way.
- Sun in a flat: [Shadowmap](https://shadowmap.org/solutions/shadowmap-home/home-seeker) shows sunlight in flats, but it doesn't list India for its detailed buildings.

**Assumptions, not checked yet:**
- A worried person will open this app or a link to it. Check: watch five friends use it.
- Most strange lights are planets, stars, satellites or planes. Many in the UP cases were kites, lanterns or pigeons. Check: count how often the app says "no match found".
- People can give a rough time and direction. Check: ask five friends to describe Jupiter, then compare with its real position.
- One app can hold five features. Check: build the strange light first, then add the others.
- Free data is good enough for India. Check: measure ten buildings and look at planes over three cities.

## Functional requirements
Copy this block for each action.

A visitor is anyone with the link. A member is signed in. A reviewer checks claims and wrong answers.

### Visitor

- F01: As a visitor, I want to set a place using phone location, search or a map pin so that the answer is for where I was.
- Given the start page, when I pick a place, then its name is shown and every answer uses it.
- Failure case: If phone location is refused or fails, the app asks me to search or drop a pin instead.

- F02: As a visitor, I want to choose Hindi or English so that I can read the answer easily.
- Given any page, when I switch the language, then all text on the page changes and what I typed stays.
- Failure case: If a text has no Hindi version, the app shows it in English and marks it.

- F03: As a visitor, I want to describe a light by time, direction, height in the sky, brightness, colour and movement so that the app can look for it.
- Given a chosen place, when I fill in the time and direction, then the app accepts the report. The other fields are optional.
- Failure case: A missing direction or a time in the future shows an error beside that field, and nothing is searched.

- F04: As a visitor, I want to see the most likely matches so that I know what the light probably was.
- Given a complete report, when I ask for the answer, then I see up to three matches from planets, bright stars, the Moon, satellites and planes, with the reason for each.
- Failure case: If satellite or plane data can't be loaded, the app names the missing source and answers from the rest.

- F05: As a visitor, I want to see "no match found" when nothing fits so that I am not misled.
- Given a report that fits nothing, when the search ends, then the app says "no match found" and lists what it can't check, such as small drones, kites and lanterns.
- Failure case: The app never presents a weak match as certain and never says that a light is safe.

- F06: As a visitor, I want to see the matched object on a sky view so that I can check it myself.
- Given a match, when I open the sky view, then it shows the sky for that place and time with the object marked.
- Failure case: If the phone can't draw the sky view, the app gives the direction and height as text.

- F07: As a visitor, I want to see moonrise, moonset and the direction so that I know when and where to look.
- Given a place and a date, when I open "Moon tonight", then I see the times in local time and the direction.
- Failure case: If the Moon doesn't rise on that date, the app says so and gives the next moonrise.

- F08: As a visitor, I want to see the chance of spotting the moon so that I can plan.
- Given a date within the forecast, when I open "Moon tonight", then I see the cloud forecast around moonrise and when it was updated.
- Failure case: If there is no forecast, the app shows the times and says "cloud forecast not available".

- F09: As a visitor, I want to see how dark the sky is at a place so that I know what I can see there.
- Given a place, when I open "Stars tonight", then I see how dark it is and what I can see tonight without a telescope.
- Failure case: If there is no darkness data for the place, the app says so and lists only the Moon and planets.

- F10: As a visitor, I want to find darker places nearby so that I can go and see stars.
- Given a place, when I choose how far I can travel, then I see darker places with the distance to each.
- Failure case: If nothing within that distance is darker, the app says so and suggests a longer distance.

- F11: As a visitor, I want to pick a building, a floor and the side the windows face so that the sunlight answer is for that flat.
- Given a site plan or map, when I mark the building, the buildings around it, the floor and the window side, then the app shows them in 3D for me to check.
- Failure case: If a building has no height, the app asks for its number of floors and marks the height as an estimate.

- F12: As a visitor, I want to see the hours of direct sun on any date so that I can compare summer with winter.
- Given a marked flat, when I pick a date, then I see the hours of direct sun and when they start and end.
- Failure case: If an outline isn't closed or the scale is missing, the app points to the problem and shows no number.

- F13: As a visitor, I want to paste a space claim or link so that I can see if it has been checked.
- Given a claim, when I search, then I see matching fact checks with the verdict, publisher, date and link.
- Failure case: If the box is empty or the link can't be opened, the app asks me to type the claim.

- F14: As a visitor, I want to send an unchecked claim for review so that someone checks it.
- Given no matching fact check, when the search ends, then the app says "not checked yet" and offers to send the claim for review.
- Failure case: If the same claim is already waiting, the app says so and doesn't add a second copy.

- F15: As a visitor, I want to share an answer on WhatsApp so that others see the proof.
- Given an answer, when I tap share, then the app makes a link and an image with the town, time, answer and source.
- Failure case: If the device can't share directly, the app copies the link.

### Member

- F16: As a member, I want to register, log in and log out so that my saved things stay mine.
- Given a new email and a valid password, when I register, then my account is created and I am logged in.
- Failure case: A wrong email and a wrong password show the same message, so nobody can find out who has an account.

- F17: As a member, I want to save places so that I don't enter them again.
- Given I am logged in, when I save a place with a name, then it appears in my list.
- Failure case: If I am logged out, the app asks me to log in and keeps the place I picked.

- F18: As a member, I want to save answers and see my history so that I can return to them.
- Given an answer, when I save it, then it appears in my history, newest first.
- Failure case: If saving fails, the answer stays on the screen and I can try again.

- F19: As a member, I want to edit or delete my saved places and answers so that I control my data.
- Given something I saved, when I delete it and confirm, then it leaves my list and its shared link stops working.
- Failure case: If I ask for someone else's item, the app says "not found".

- F20: As a member, I want to compare two saved flats so that I can choose the sunnier one.
- Given two saved flats, when I compare them, then I see their hours of sun for the same dates side by side.
- Failure case: If a flat uses an estimated height, the comparison says so.

- F21: As a member, I want a reminder before the moon rises or a bright satellite passes so that I don't miss it.
- Given a saved place, when I turn on a reminder, then I get a notification 15 minutes before.
- Failure case: If notifications are blocked, the app explains how to allow them and keeps the reminder off.

- F22: As a member, I want to mark an answer as right or wrong so that the matching can improve.
- Given an answer, when I mark it, then my mark is saved and I can change it.
- Failure case: A second mark from me replaces the first one instead of counting twice.

### Reviewer

- F23: As a reviewer, I want to see waiting claims, oldest first, so that none is forgotten.
- Given waiting claims, when I open the review page, then I see each claim, when it came and how many people sent it.
- Failure case: A visitor or member who opens this page is refused.

- F24: As a reviewer, I want to publish a verdict in Hindi and English with a source so that people can trust it.
- Given a waiting claim, when I publish a verdict with at least one source link, then people can find it by searching.
- Failure case: If the source or one language is missing, the app doesn't publish and shows what is missing.

- F25: As a reviewer, I want to correct or withdraw a verdict so that mistakes are fixed openly.
- Given a published verdict, when I change it, then the new version is shown and the old one stays in its history.
- Failure case: If another reviewer changed it first, I see their version before I can save mine.

- F26: As a reviewer, I want to see lights that got "no match found" or were marked wrong so that I can improve the matching.
- Given such reports, when I open the list, then I see the town, time, description and the answer given.
- Failure case: The list never shows who sent a report or their exact location.

- F27: As a reviewer, I want to see when each data source was last updated so that I notice old data.
- Given the data page, when I open it, then each source shows its last update and its last error.
- Failure case: A source older than its limit is marked as old, and answers stop using it.

- F28: As a reviewer, I want to hide abusive or personal content so that shared pages stay decent.
- Given a reported item, when I hide it and give a reason, then visitors no longer see it and the action is recorded.
- Failure case: Without a reason, the item isn't hidden.

## Quality and access
The numbers are targets for the first version, not measurements.

- N01: Capacity. 500 registered users in the first month, and 100 people checking the same light within 10 minutes. Test with a script that sends 100 reports in 10 minutes.
- N02: Speed. 95% of strange-light answers in under 2 seconds with 50 people asking at once. Test with a script that sends 50 requests at once.
- N03: Accuracy. Planets and the Moon within 1 degree of Stellarium in 20 cases from different cities and dates. Compare them in an automatic test.
- N04: Freshness. Every answer shows the age of its data, and satellite data is never older than 24 hours. Test by giving the app old data and checking that it stops using it.
- N05: Honesty. No answer says that a light is safe. Test with a report that matches nothing, and read every Hindi and English message before a release.
- N06: Privacy. No member can see another member's places or history. Test every member route with a second account.
- N07: Shared cards. No card shows an exact location. Check the link, the image and the page data of 10 cards.
- N08: Layout. Every page works on phones and laptops, from 360 pixels wide. Check at 360, 768 and 1366 pixels.
- N09: Slow network. The first answer appears within 5 seconds on Chrome's 3G setting, and the sky view loads only when asked. Measure three times and take the middle value.
- N10: Language. Every screen works in Hindi and English. A fluent Hindi reader checks each screen before a release.
- N11: Failure. With any one data source switched off, the app still answers, names what is missing and keeps what was typed. Test by switching off each source in turn.
- N12: Cost. The first version runs on free hosting and free data. Check the hosting bill every month.
- N13: Growth. A new kind of object or a new language needs changes in at most three existing files. Count them when meteor showers are added.
- N14: Verdicts. Only reviewers can publish or change a verdict, and every change is recorded. Test with a visitor, a member and a reviewer.
- N15: Secrets. No plain passwords in the database and no keys in Git. Check both before each release.
- N16: Credits. Every copied project and data source is listed with its licence, and the app's code is public, because the licence of Stellarium's web engine (AGPL v3) requires it. Compare that list with the code before each release.
- N17: Night use. A dark screen with text contrast of at least 4.5 to 1. Measure with Chrome's Lighthouse.
- Access: Visitors can read answers, shared cards and published verdicts. Members can read and change only their own places, flats, answers and marks. Reviewers can read waiting claims and failed matches and publish verdicts, but they can't see saved places. Test each rule by calling the API as a visitor, two different members and a reviewer.

## Acceptance tests
Asha is a made-up person in a hostel in Bengaluru. These tests follow one light that Asha saw on 30 December 2026 at 10:30 PM. Each one passes only if everything in its row is true.

### Normal journey
| Step | What Asha does | What Asha sees | What is stored |
|---|---|---|---|
| 1 | Opens the link and chooses Bengaluru (F01) | The place name on the page | Nothing |
| 2 | Enters the time, east, very bright and not moving (F03) | The filled form | Nothing |
| 3 | Taps "Find it" (F04) | "Checking the sky", then Jupiter as the first match, with the reason and the age of the data | Nothing |

From version 2, the journey goes on:

| Step | What Asha does | What Asha sees | What is stored |
|---|---|---|---|
| 4 | Logs in and taps "Save" (F16, F18) | "Saved", only after the server confirms it | The place, the answer and its matches |
| 5 | Checks Jupiter in another sky app, then marks the answer as right (F22) | The mark beside the answer | The mark on that answer |
| 6 | Opens the history the next day (F18) | The answer at the top, with its date, town and mark | Nothing new |

If Asha misses the "Saved" message, the history is the place to look.

### Recovery paths
**Version 1:**

| Test | What goes wrong | What the app does | What Asha sees |
|---|---|---|---|
| A01 | The direction is empty. | Searches nothing and keeps the form | A message beside the direction field (F03) |
| A02 | The light was in the north and moved in circles, so nothing fits. | Names no object | "No match found", and what the app can't check, such as drones and kites. It never says the light is safe (F05, N05). |
| A03 | The satellite data can't be loaded. | Answers from the planets, the Moon and the stars | Jupiter, with a note that satellites were not checked (F04, N11) |
| A04 | The network drops after "Find it". | Keeps the form. Asking again is safe, because nothing is stored. | "No answer yet" and "Try again", with every field still filled |

**Version 2:**

| Test | What goes wrong | What the app does | What Asha sees |
|---|---|---|---|
| A05 | Asha is logged out and taps "Save". | Saves nothing, and keeps the answer on the phone | "Log in to save this". After login, the same answer is still there to save. |
| A06 | Asha taps "Save" twice, or the reply is lost and the phone tries again. | Uses the same request ID, so only one answer is stored | "Saved", and one answer in the history |
| A07 | The database fails after the place is written, but before the answer is. | Undoes the place, so nothing is stored | "We couldn't save it. Try again, it won't be saved twice." It never says "Saved". |
| A08 | Another member opens the address of Asha's saved answer. | Refuses, without saying that the answer exists | The other member sees "not found" (F19, N06). |
| A09 | Asha deletes the saved place, but keeps its answers. | Deletes the place's name and exact position. The answers keep only the town. | The place is gone, and the answers are still in the history. |

**Status on 31 December 2026:** none of these tests has passed yet, because the app isn't built. A06, A07 and A09 worked in a small trial with only the database and a test server ([results](ARCHITECTURE.md)). They must be run again on the real app.

## Scope
- Required for v1: F01 to F05. F06 and F15 are included if the required ones work. The [roadmap](ROADMAP.md) gives the reasons and the demo script.
- Deferred:
  - F07 and F08, because the first journey works without the moon page. They are first in line if time remains.
  - F09 and F10, because they need sky darkness data.
  - F11, F12 and F20, because they need a screen for marking buildings.
  - F13, F14, F23, F24, F25 and F28, because they need accounts and a reviewer.
  - F16 to F19, F22, F26 and F27, because a visitor gets the answer without an account.
  - F21, because reminders help only people who come back.
