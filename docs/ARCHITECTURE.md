# Architecture and data

## User journey
A visitor wants to know what a strange light was → sets the place, time and direction → sees the most likely match with the reason, or "no match found" → from version 2, a member saves the answer and later marks it right or wrong

## Request path
**What each part does:**

| Part | Its job |
|---|---|
| Phone | Shows the form and the answer, catches missing fields early, and keeps what the person typed. |
| Server | Checks every field again, checks who is asking, and works out the match. Only the server talks to the database and the outside services. |
| Database, from version 2 | Keeps places and answers. It refuses broken links and second copies. |
| Outside services | CelesTrak gives satellite data. OpenStreetMap finds places. |

**What moves between them:**

| From | To | What is sent |
|---|---|---|
| Phone | Server | Place, time, direction and the other details. From version 2, also the login and a request ID. |
| Server | Phone | Up to three matches with reasons, the age of the data, and any source that is missing |
| Server | Database | The member, the place, the report and its matches |
| Server | OpenStreetMap | Only the words typed in the place search |
| Server | CelesTrak | Nothing about the person. It only asks for the newest satellite list. |

### Version 1: find the light
1. Client: The form takes the place, time and direction. The other details are optional. While it waits, it shows "Checking the sky". If something fails, it keeps everything the person typed.
2. API: `POST /api/matches`. No login is needed. The server refuses a missing place or direction, a time in the future, and a time with no time zone. With POST, the place stays out of the page address.
3. Storage: Nothing about the person is saved. The server only reads the saved satellite data, and gets a new copy at most once every 2 hours.
4. Response: Success returns the matches, or "no match found". A wrong field returns its name. If one data source fails, the answer comes from the rest and names the missing one (N11).

If the reply is lost, the person can simply ask again. Nothing was saved, so nothing is saved twice.

### The screen
**One screen in four states:** "What is that light?"

```text
 EMPTY                   LOADING                 SUCCESS                 FAILURE
+---------------------+ +---------------------+ +---------------------+ +---------------------+
| What is that light? | | What is that light? | | Most likely:        | | No answer yet       |
|                     | |                     | | JUPITER             | | The network dropped.|
| Place   [ choose  ] | | Place   Bengaluru   | | East, 15 degrees up | | Your details are    |
| Time    [ now     ] | | Time    10:30 PM    | |                     | | still here.         |
| Side    [ choose  ] | | Side    East        | | Why: very bright,   | |                     |
| Bright? [ skip    ] | |                     | | not moving, same    | | Place   Bengaluru   |
|                     | | Checking the sky... | | side of the sky     | | Time    10:30 PM    |
| [ Find it ]         | | [ Find it ] (off)   | | [ Ask about another]| | [ Try again ]       |
+---------------------+ +---------------------+ +---------------------+ +---------------------+
```

| State | What the app must do |
|---|---|
| Empty | Say which fields are needed: place, time and direction. If one is missing, show the error beside it and search nothing (F03). |
| Loading | Keep what the person typed, and ignore a second tap. |
| Success | Show up to three matches with reasons (F04) and the age of the data (N04). "No match found" is also an answer, not a failure (F05). |
| Failure | Keep every field and offer "Try again". Asking twice does no harm, because version 1 saves nothing. If only one data source fails, answer from the rest and name what is missing (N11). |

### The matching rule
The server names an object only if it was above the horizon, and within 30 degrees of the reported direction, at that moment. If nothing fits, it answers "no match found" (F05, N05). It checks the planets, the Moon, bright stars and satellites.

If more than one object fits, the one whose brightness fits the report best comes first. At the demo time Mars is also in the east, but it is dimmer and only 2 degrees up, so Jupiter must come first.

How the light moved also matters. Planets, stars and the Moon seem to stand still, so they are left out if the person says it moved. Satellites cross the sky in a steady line, so they are left out if it turned or went in circles.

The 30 degrees is our first guess. Check it by asking five friends to point out where Jupiter was.

### Version 2: save the answer
This request goes all the way to the database and back (F18). `POST /api/answers`

**On the way in:**

| Stage | What happens | If it fails here |
|---|---|---|
| 1. Phone | The member taps "Save". The phone makes one request ID for this answer, and sends it with the report. | The answer stays on the screen. |
| 2. Server: who is it? | It checks the login. | 401. "Log in to save this." Nothing is saved. |
| 3. Server: is it complete? | It checks every field again. | 400, with the name of the wrong field. Nothing is saved. |
| 4. Server: what was it? | It works out the match again from the report, so nobody can save a made-up answer. | If a data source is missing, it saves the answer from the rest and names the missing source. |
| 5. Database | It saves the answer and its place together. | 503. Neither one is saved. |

**On the way back:**

| Stage | What happens | If it fails here |
|---|---|---|
| 6. Database to server | It confirms the save and gives the answer its number. | The server can't be sure, so it says "try again". The request ID makes that safe. |
| 7. Server to phone | It returns 201 with the saved answer. | The answer is saved, but the phone doesn't know. |
| 8. Phone | It shows "Saved", and only now. | The member can find the answer in their history. |

### A failed save or a lost reply?
To the member, both look the same: they tapped "Save" and nothing happened. The phone can't tell them apart alone, so it sends the same request ID again. The server's reply then shows which one happened.

- The phone makes the ID once for each answer, and keeps it until a reply comes.
- The database allows each ID only once for each member.
- If the server already has that ID, it returns the saved answer and doesn't save another one.

| What the phone gets | What it means | What the member sees | What they do |
|---|---|---|---|
| 201 | Saved now | "Saved" | Nothing |
| 200 | It was already saved | "Saved" | Nothing |
| 400 or 401 | Not saved | The wrong field, or "Log in to save this" | Fix it, then save again |
| 503 | The save failed, or the server couldn't confirm it | "We couldn't save it. Try again, it won't be saved twice." | Tap "Try again" |
| No reply in 10 seconds | We don't know | "We can't tell if it was saved. Try again, it won't be saved twice." | Tap "Try again" |

The 10 seconds is our first guess. It is twice the 5 seconds allowed for a slow network (N09).

**Planned test:** build a small copy of this request with PostgreSQL, then break it on purpose. Expected: a retry never makes a second answer, and a failed save leaves nothing behind.

**Result on 30 December 2026** (PostgreSQL 16):

| What we broke | Replies | Saved |
|---|---|---|
| Lost the reply, then tried again with the same ID | None, then 200 | 1 answer |
| Lost the reply, then tried again with no ID | None, then 201 | 2 answers, which is the bug we want to avoid |
| Ten taps at the same moment, same ID | One 201 and nine 200 | 1 answer |
| Turned the database off, then on, and tried again | 503, then 201 | 1 answer |
| Saved the place, then the answer failed | 503 | Nothing, because the place was undone too |

The test ran on one computer. A real phone on a weak network is not tested yet.

## Data model
Version 1 saves nothing about a person. Members, places, answers and matches start in version 2, flats in version 4, and claims and verdicts in version 5.

A primary key names one record. A foreign key links it to a record in another table.

| Entity | Primary key | Foreign keys | Constraints |
|---|---|---|---|
| Member | id | None | Required: role (member or reviewer). The email is required and unique while the account is open. |
| Place | id | Member | Required: name, town, latitude and longitude. The numbers must be real map positions. |
| Answer | id | Member and place. The place must belong to the same member, and becomes empty if it is deleted. | Required: town, time, direction from 0 to 359, and request ID. The request ID is unique for each member. Optional: height, brightness, colour, movement, mark (right or wrong) and share code. |
| Match | Answer and rank together | Answer | Required: object name and reason. The rank is 1, 2 or 3. |
| Flat | id | Place | Required: floor, window side and building outline. Optional: height of the building, marked as an estimate if we guessed it. |
| Claim | id | None | Required: text, which is unique, and status (waiting, checked, withdrawn or hidden). |
| Claim report | id | Claim and member | Required: claim and time. Optional: member, because visitors can send claims too. |
| Verdict | Claim and version together | Claim and reviewer | Required: Hindi text, English text and source link. |

**One to many:** one member has many places. One place has many answers, and one answer has up to three matches. One claim has many reports and many verdict versions.

**Two changes at once:** if two reviewers save version 2 of the same verdict, only one is saved. The other reviewer sees the new version first, then tries again.

**Deletion rule:**
- If a member deletes a place, the app asks what to do with its answers. They can delete the answers too, or keep them. If they keep them, the place's name and exact position are deleted, and each answer keeps only the town.
- If a member deletes their account, all their places, answers and matches go too. Claims they sent stay, but no longer name them.
- A reviewer who has published a verdict can't be deleted. We close the account and remove the email, so the history of verdicts stays (N14).

**Privacy rule:** only the member can see the exact position of a place. Reviewers and shared cards get the town, never the position or who asked (N06, N07, F26).

**A change that must succeed as a unit:** when a reviewer publishes a verdict, the new version is saved and the claim's status becomes "checked". Both are saved in one transaction, or neither is. Otherwise a claim could say "checked" with no verdict to show.

**Result on 31 December 2026** (PostgreSQL 16, made-up data):

| What we tried | Result |
|---|---|
| Answer with no brightness | Saved |
| Answer with no direction | Refused |
| Answer that uses another member's place | Refused |
| Verdict with no source | Refused |
| Publish a verdict, but the status change fails | Nothing saved, and the claim is still waiting |
| Two reviewers save version 2 at the same moment | One saved, one refused |
| Delete a place, but keep its answers | Two answers stayed with only the town. The place's name and position were gone. |
| Delete a place and its answers | The place, its answer and its match were gone |
| Delete a member | No places, answers or matches left. Their claim reports stay without a name. |
| Delete a reviewer who published a verdict | Refused. Closing the account worked, and the verdicts stayed. |

Not tested: the flat record, and the privacy rule. The privacy rule needs the real server, with one test account for each role.
