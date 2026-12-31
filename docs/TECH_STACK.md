# Technology choices

| Layer | Requirement | Options | Choice | Trade-off |
|---|---|---|---|---|
| Frontend | F01 to F05, F15, N09: a phone form, public answers with a WhatsApp preview, private lists later | HTML and JavaScript vs React with Vite vs Next.js | Next.js | A 143 KB download, and an answer is late if the person taps before the page has loaded |
| Backend | F03 to F05, N02, N05: name only what was in that part of the sky, even if someone skips the form | Next.js server code vs Node.js with Express vs Django | Next.js server code | Login, roles and the review page are left to us in later versions |
| Database | F18, F19, F23, F25: members, places, answers, claims and verdict versions that point to each other | PostgreSQL vs MongoDB | PostgreSQL, from version 2 | We must plan each change to the tables |
| Additional tools: planets and the Moon | F04, N03, N09: positions within 1 degree, first answer within 5 seconds on 3G | astronomy-engine vs Stellarium Web Engine | astronomy-engine to find the match. Stellarium Web Engine stays the plan for the sky view (F06), loaded only when asked. | Two tools instead of one, and a separate list of bright stars |
| Additional tools: Redis, WebSockets, Kafka, Elasticsearch, Docker, microservices, Redux, GraphQL, AI model, vector database | N01, N02, F13: 100 reports in 10 minutes, answers in 2 seconds, and finding a fact check later | Add each one vs do without | None for version 1 | We depend on the host's cache, and must watch the log for the signs listed below |

## Evidence
### Finding planets and the Moon
**Requirement:** F04 has to know where each planet and the Moon was, for one place and time. The position must be within 1 degree of Stellarium (N03), and the first answer must appear within 5 seconds on a 3G network (N09).

**Do we have this problem?** Yes. Jupiter and Venus were reported as spy drones ([problem](REQUIREMENTS.md#problem)), and the [demo](ROADMAP.md#one-minute-demo-script) uses Jupiter.

**Options:**

| Option | What we gain | What we give up |
|---|---|---|
| [Stellarium Web Engine](https://github.com/Stellarium/stellarium-web-engine) | One tool for positions, stars and the sky view (F06) | It is a large download, and compiled code is harder to debug. |
| [astronomy-engine](https://github.com/cosinekitty/astronomy) | A small file in plain JavaScript, under the MIT licence | It draws nothing and has no star list, so bright stars need a list of their own. |

A simpler option is a link to Stellarium's website. It costs nothing, but the person must already know which object to look for, so it doesn't answer F04.

**What the sources say:** astronomy-engine's README says it is accurate to within 1 arcminute, which is about 0.02 degrees. Stellarium Web Engine's README describes a sky renderer for web pages and gives no accuracy figure.

**Planned test:**
1. Work out the positions in 20 Indian cities, each on a different date and time, with both options. Compare the Moon and the five bright planets when they are above the horizon. Expected: less than 1 degree apart.
2. Open a small page for each option in Chrome, on its slow 3G setting, and time the first answer. Do it three times and take the middle value. Expected: under 5 seconds.

**Result on 30 December 2026:**

| Check | Stellarium Web Engine | astronomy-engine | Target |
|---|---|---|---|
| Biggest difference between the two, 40 positions in 20 cities | 0.02 degrees | 0.02 degrees | Under 1 degree |
| Time to work out all six objects | Under 1 millisecond | Under 1 millisecond | None set |
| Download, compressed | 609 KB | 47 KB | None set |
| First answer on slow 3G, middle of three | 18.3 seconds | 4.99 seconds | Under 5 seconds |

Both are accurate enough. Only astronomy-engine meets the 3G target, and it has almost no time to spare. The first page must stay very small, or the server must work out the answer.

**Assumptions, not tested yet:**
- A cheap phone is fast enough. The test ran in Chromium on a Linux computer.
- A real server is as fast as the test. The pages came from the same computer, so a real one will add time.
- Bright stars and satellites can be matched as well as planets. This test left them out.
- Stellarium's web engine gives the same positions as the Stellarium desktop app.

### An answer for each part of the stack
Version 1 is F01 to F05. Each part has a decision, an open question or a reason to wait.

| Part | Status | For version 1 | Reason |
|---|---|---|---|
| Interface | Decision | One web page with a form, made for phones first. The Hindi and English text is part of the app. | People get the link on WhatsApp, so there should be nothing to install. |
| Backend | Decision | One small server application. It gets the satellite data, searches for places and works out the match. If the match ran on the phone, people could skip the rule and the page would be bigger. | The place search allows [one request a second for the whole app](https://operations.osmfoundation.org/policies/nominatim/), so every phone can't call it directly. |
| Database access | Wait until version 2 | No database. Then try "show my saved places" with direct SQL and with an object-relational mapper (ORM), and keep the one that is easier to read and test. | F01 to F05 save nothing about a person. Saved places start with F17. |
| Identity and access | Wait until version 2 | No login. Every visitor can do the same things. Open question for F16: our own passwords, or a sign-in service? | A worried person should not have to register to get an answer. Later the server must check who is asking and whether the item is theirs (N06). |
| Storage and services | Decision | No file uploads. Outside services: CelesTrak for satellites, and OpenStreetMap for place search. Planes come last. | Text and numbers are enough to describe a light. If a service fails, the app answers from the rest (N11). |
| Communication and cache | Decision | The person asks once and gets one answer, with no live updates. The server keeps the satellite data for 2 hours, and keeps place search results. | CelesTrak updates [every 2 hours and asks for one download per update](https://celestrak.org/usage-policy.php). The place search requires saved results. |
| Testing | Decision, tool still open | Test the mistakes that hurt people: a wrong planet (N03), a message that says a light is safe (N05), and a data source that fails (N11). Then test with five friends. | A wrong answer can feed a rumour, so these come before testing how the page looks. |
| Deployment | Open question | Free hosting (N12) that doesn't sleep. First candidate: Vercel's free plan. Put the first page there and time it on slow 3G. | Render's free plan [sleeps after 15 minutes and takes about a minute to wake](https://render.com/articles/do-render-apps-sleep-or-have-cold-starts), which breaks N09. Vercel's free plan runs [scheduled jobs only once a day](https://vercel.com/docs/cron-jobs/usage-and-pricing), so satellite data must be refreshed when someone asks. |
| Monitoring | Decision | Log each error, each data source that fails, and how many answers are "no match found". Never log the place or the description. Check the log once a day while friends test. | The count checks an assumption in the [problem](REQUIREMENTS.md#problem), and a log without places protects people's privacy. |

**Which choices depend on each other:**
- The page and the server depend only on the request and the answer they agree on. The page sends place, time, direction and the other details. The server returns up to three matches with reasons, or "no match found". Either side can be replaced if this stays the same.
- Hosting and cache do depend on each other, because the host decides where saved data can be kept.
- The database and login depend on version 2. Adding them should not change the page for F01 to F05.

### The frontend
**How people will use it:**
- Most people open one form, get one answer and share it. They come from a WhatsApp link, so a mobile browser is enough. A native app would help mainly with reminders (F21), and those come after the camp.
- Shared answers and fact checks are public. Search engines matter a little for fact checks, but the WhatsApp preview matters more.
- Saved places, history and the review page are private, and their lists change often. They start in version 2.

**Options:**

| Option | What we gain | What we give up |
|---|---|---|
| HTML and JavaScript | The smallest page, with no build step | We update every part of the screen ourselves, which gets hard with maps, saved lists and flat comparison. |
| React with Vite | React for changing lists and forms | The browser gets an empty page first, so nothing shows until the JavaScript arrives. Shared links need extra work on the server. |
| Next.js | React, and the server sends a ready page. Public and private pages live in one app. | The largest download, and we must decide what runs on the server. |

**What a shared link needs:** WhatsApp fetches the page with [a plain request and reads the title, description and image from its head](https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews/). So the server must send them ready. Next.js can [create them for each answer](https://nextjs.org/docs/app/api-reference/functions/generate-metadata).

**Planned test:** Build the same small form in all three ways, in Hindi and English, with the match worked out on the server. Open each one on Chrome's slow 3G setting, three times, and take the middle value. Expected: an answer within 5 seconds (N09).

**Result on 30 December 2026** (React 19.3, Vite 8.4, Next.js 16.5):

| Check | HTML and JavaScript | React with Vite | Next.js |
|---|---|---|---|
| Download, compressed | 2 KB | 69 KB | 143 KB |
| Form on the screen | 2.0 seconds | 5.4 seconds | 2.1 seconds |
| Answer, if the button is tapped at once | 4.2 seconds | 8.2 seconds | 6.5 seconds |
| Answer, if the button is tapped after the page has fully loaded | 2.1 seconds | 2.3 seconds | 2.1 seconds |
| Shared answer on the screen | 2.0 seconds | Not tested | 2.1 seconds |

**Choice:** Next.js ([scored below](#scoring-the-frontend-choice)). The app mixes public answers with private lists, and both the form and a shared answer show in about 2 seconds.

**Its weak point:** if someone taps the button as soon as the form appears, the answer takes 6.5 seconds and misses N09. We expect people to need longer than that to fill in the form. That is an assumption, so time five friends filling it in.

Plain HTML and JavaScript is the best choice for version 1 alone. We don't choose it because version 2 adds saved lists and version 4 adds a drawing screen, and we would have to rebuild the form.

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

### The backend
**What the server does in version 1:** for each report it checks the details, works out what was in the sky, and answers. Sometimes it must first wait for satellite data or a place search. There is no live communication and no machine learning.

**One server rule:** the server names an object only if it was above the horizon, and within 30 degrees of the reported direction, at that moment. If nothing fits, it answers "no match found" (F05, N05).

**The data it checks:**
- From the person: the place, the time with its time zone, and the direction.
- From the sky: where the planets, the Moon, bright stars and satellites were at that moment.
- The age of the satellite data (N04).

If more than one object fits, the one whose brightness fits the report best comes first. At the demo time Mars is also in the east, but it is dimmer and only 2 degrees up, so Jupiter must come first.

How the light moved also matters. Planets, stars and the Moon seem to stand still, so they are left out if the person says it moved. Satellites cross the sky in a steady line, so they are left out if it turned or went in circles.

The 30 degrees is our first guess. Check it by asking five friends to point out where Jupiter was.

The form checks the details too, but anyone can send a request without the form. So the server refuses a report with no place or direction, with a time in the future, or with a time that has no time zone. It says which field is wrong.

**It can fail in two ways:**

1. **The server reads the time in the wrong time zone.**
   - What we would see: a light seen in the east at 10:30 PM is named Venus instead of Jupiter. This happened in our test when the same clock time was read as UTC, which is 5 hours 30 minutes behind India.
   - How to debug it: send the demo report on our own computer and print the time the server used. 10:30 PM in India must become 5:00 PM UTC. Then check the same place and time in Stellarium.
   - How to prevent it: refuse a time without a time zone, and run the tests with the server set to UTC.

2. **The satellite data is missing or old.**
   - What we would see: "no match found" for a light that was a satellite, because satellites were never checked.
   - How to debug it: look in the log for the failed source and the time of the last download. Then open the CelesTrak link once by hand. An error 403 usually means [we asked too often](https://celestrak.org/usage-policy.php).
   - How to prevent it: name the missing source in the answer (N11), and stop using data older than 24 hours (N04).

**Options:**

| Option | What it gives us | What is left to us |
|---|---|---|
| Next.js server code | One app, one language and one place to host | Login, roles and the review page. Its own guide says it is [not a full backend replacement](https://nextjs.org/docs/app/guides/backend-for-frontend). |
| Node.js with Express | The same language, and full control over long tasks | A second app to host and connect, plus login, roles and the review page |
| Django | Login, roles and an [admin page for trusted staff](https://docs.djangoproject.com/en/6.1/ref/contrib/admin/), which suits reviewers (F23 to F28) | A second app, in a second language |

**Test:** the same rule was written for all three. Each one got the same six reports, then 50 reports at once, ten times. Each report checked six objects and 160 satellites. Expected: the same answers, and 95% of them in under 2 seconds (N02).

**Result on 30 December 2026** (Next.js 16.5, Express 5.3, Django 6.1):

| Check | Next.js | Express | Django |
|---|---|---|---|
| Six reports: Jupiter, no direction, future time, no time zone, wrong time zone, empty sky | Same answers | Same answers | Same answers |
| 50 at once, 95% answered within | 0.11 seconds | 0.05 seconds | 0.06 seconds |

All three are far below 2 seconds, so speed doesn't decide this. The test ran on one computer, with copies of one satellite's data and no downloads. A real host will be slower.

**Choice:** Next.js server code for version 1. It is one app to write, host and debug, and version 1 needs no login or review page. The rule goes in its own file that doesn't use anything from Next.js, so it can move to Express later without being rewritten.

**Cost:** on some hosts, one request [can't share memory with the next](https://nextjs.org/docs/app/guides/backend-for-frontend), so the saved satellite data needs a proper place to live. That depends on the host we pick.

### The database
**When we need it:** from version 2, when members start saving places and answers. Version 1 has no database.

**How the facts are related:**
- One member has many places, and one place has many answers.
- One claim is sent by many people, and its verdict can have many versions.
- These must be unique: a member's email, one mark per member for each answer (F22), and each version number of a verdict.
- The details of an answer will change most often, because each kind of object has different facts.

**Three real queries:**

| Who asks | Question | What it needs |
|---|---|---|
| A member (F18) | What are my last 20 answers, and for which place? | Answers and places |
| A reviewer (F23) | Which claims are waiting, oldest first, and how many people sent each one? | Claims, senders and verdicts |
| A reviewer (F26) | Which lights got "no match found" or were marked wrong, and in which town? Never show who asked. | Answers and places, without the member |

**One rule that must always hold:** two reviewers can never both save the same version of a verdict (F25). Without it, the second save would silently erase the first, and a wrong verdict could stay public.

- In PostgreSQL, the claim and the version number together must be unique. The second save is refused, and that reviewer sees the first one's version.
- In MongoDB, the versions sit inside the claim. The save goes through only if the version number hasn't changed.

**Planned test:** put the same data in both databases: 500 members (N01), 2,500 places, 50,000 answers and 2,000 claims. Then:
1. Run the three queries.
2. Let two reviewers save version 2 of the same verdict at the same moment, 100 times. Expected: 100 saved and 100 refused.
3. Save an answer for a place that doesn't exist. Expected: refused.
4. Delete a member. Expected: none of their places or answers stay behind (F19, N06).

**Result on 30 December 2026** (PostgreSQL 16, MongoDB 9):

| Check | PostgreSQL | MongoDB |
|---|---|---|
| Three queries, middle time | 0.2, 0.6 and 0.2 milliseconds | 1.0, 0.6 and 1.3 milliseconds |
| Two reviewers at the same moment, 100 times | 100 saved, 100 refused | 100 saved, 100 refused |
| Answer for a place that doesn't exist | Refused | Saved |
| Left behind after deleting one member | Nothing | 5 places and 100 answers |

Both are fast enough, and both keep the rule. The difference is in the last two rows. PostgreSQL's [foreign keys](https://www.postgresql.org/docs/current/ddl-constraints.html) stop broken links and delete a member's data with the member. In MongoDB our own code must do that every time.

MongoDB could keep a member's places inside the member's own record, so they would go together. Answers keep growing, so they would still need their own collection.

The test ran on one computer. A hosted database will be slower.

**Choice:** PostgreSQL, from version 2. Our facts point to each other, and forgetting to delete someone's saved places would break their privacy.

**Cost:** we must plan each change to the tables. Details that differ between a planet and a satellite can go in one JSON column, so a new kind of object doesn't need new tables.

**Free hosting (N12):**
- Neon gives PostgreSQL [1 GB for each project, and sleeps after 5 minutes without use](https://neon.com/faqs/free-plan-limits-and-quotas). Our test data took 17 MB.
- MongoDB Atlas gives [0.5 GB, and pauses after 30 days without use](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/).

Not tested yet: how long Neon takes to wake up. It must not slow the light search, which doesn't use the database.

### Extra tools
Each extra tool is one more thing to set up, pay for and repair. So we add one only when we have seen the problem it solves, and a simpler way has failed.

**What we know about our size:**
- 100 people may check the same light within 10 minutes (N01). That is about one report every 6 seconds.
- With 50 people asking at once, 95% of answers take 0.11 seconds or less on our own computer. The target is 2 seconds (N02).
- The database queries for version 2 take less than 1 millisecond on our own computer.

**Speed and communication:**

| Tool | Strongest reason for us | What we do instead | What would make us add it |
|---|---|---|---|
| Redis | All copies of our server could share the satellite data, and one count of place searches. | Use the host's own cache. On Vercel it is [shared between requests, free up to a limit, and holds up to 2 MB for each item](https://vercel.com/docs/runtime-cache). | The log shows more than one satellite download in 2 hours, or OpenStreetMap refuses a search because we asked too often. |
| WebSockets | Showing a satellite move across the sky, live | The person asks once and gets one answer. They ask again if they want a new one. | Friends keep pressing the button to follow a moving light. Reminders (F21) are not a reason, because they must arrive when the page is closed. |
| Kafka | Several services could each read every report. | We have one app. From version 2, a table keeps the answers that reviewers need (F26). | At least three separate services need the same reports, and one of them must read old reports again. |
| Elasticsearch | Finding a fact check when someone pastes a forward in different words (F13) | Search inside PostgreSQL. The test is below. | With the 20 real forwards from the [roadmap](ROADMAP.md#later-versions), the search misses more than 4. |

**Building and running the app:**

| Tool | Strongest reason for us | What we do instead | What would make us add it |
|---|---|---|---|
| Docker | From version 2, everyone would get the same PostgreSQL. | Write the versions and the setup commands in the README. | The setup fails on two computers because their versions are different, or our host asks for it. |
| Microservices | The sunlight sum (F12) may be slow, and could run on its own. | One app, with the matching rule in its own file. | One feature makes strange-light answers slower than 2 seconds (N02), even after we improve it. |
| Redux | The place and the language are used on many screens. | React's own state. The language can also be part of the page address. | Three or more screens change the same data, and we find a bug where they disagree. |
| GraphQL | A phone app and the website may need different parts of an answer. | A few fixed requests: find a place, and get the matches. | One screen needs more than three requests, or a second app starts using our server. |

**AI:**

| Tool | Strongest reason for us | What we do instead | What would make us add it |
|---|---|---|---|
| AI model | People could describe a light in their own words. | A form with choices for direction, height, brightness, colour and movement (F03) | At least two of our five friends can't describe Jupiter with the form. Then test the AI on 20 descriptions, and check that it never says a light is safe (N05). |
| Vector database | Finding forwards that mean the same thing but use different words (F13) | The same PostgreSQL search | The search misses more than 4 of the 20 real forwards, and the missed ones share few words with our fact check. |

An AI model also never decides if space news is true. A reviewer does that, with a source (F24).

**Test of the PostgreSQL search:** store 1,000 made-up fact checks in Hindi and English. Paste 20 forwards that repeat ten of them in other words, some with spelling mistakes. Expected: the right fact check is in the first three results at least 16 times. PostgreSQL compares [groups of three letters](https://www.postgresql.org/docs/18/pgtrgm.html), so a wrong letter does not spoil the match.

**Result on 30 December 2026:**

| Forwards | Fact checks in Hindi and English | Also stored in Hindi with English letters |
|---|---|---|
| English | 5 of 5 | 5 of 5 |
| English with spelling mistakes | 5 of 5 | 5 of 5 |
| Hindi | 5 of 5 | 5 of 5 |
| Hindi in English letters | 3 of 5 | 5 of 5 |
| **Total** | **18 of 20** | **20 of 20** |

The middle search took 12 milliseconds. Five forwards that nobody had checked got a score of 0.19 or less, and every right match got 0.44 or more. So the app can say "not checked yet" instead of showing a wrong fact check.

We wrote these forwards ourselves, so real ones will be harder.

**Choice:** version 1 uses none of these ten tools. When we build F13, a reviewer also stores each claim in Hindi with English letters.

**Not checked yet:** if the full satellite list fits in the 2 MB limit. Vercel may also remove saved data early, so the log must count the downloads.

### Scoring the frontend choice
We scored this choice because it was the closest one. Plain HTML and JavaScript was faster in our test, but we chose Next.js.

**First, remove any option that fails a must-have rule.** A high score can't make up for that.

| Option | First answer within 5 seconds on slow 3G (N09) | Stays in? |
|---|---|---|
| HTML and JavaScript | Yes, 4.2 seconds even if the person taps at once | Yes |
| React with Vite | No. The form itself takes 5.4 seconds to appear, so no answer can come within 5 seconds. | No |
| Next.js | Yes, 2.1 seconds after the page has loaded. It takes 6.5 seconds if the person taps at once. | Yes, with that risk |

**What matters, and how much:**

| Measure | Weight | Why this weight |
|---|---|---|
| Fits later versions | 35% | Versions 2 to 5 add saved lists, a map of dark places, a drawing screen for flats and a review page. |
| Works on a slow network | 25% | Our main users are in villages and small towns (N09). |
| We know how to use it | 15% | There is little time before 22 January 2027. |
| Easy to deploy and look after | 15% | One person looks after the app, on free hosting (N12). |
| Shared answers | 10% | It matters for WhatsApp (F15), but both options can do it. |

**Ratings, from 1 (poor) to 5 (strong):**

| Measure | HTML and JavaScript | Next.js | Evidence |
|---|---|---|---|
| Fits later versions | 2 | 5 | With plain JavaScript we update every part of a changing list ourselves. |
| Works on a slow network | 5 | 3 | Answer after tapping at once: 4.2 and 6.5 seconds. Download: 2 KB and 143 KB. |
| We know how to use it | 4 | 2 | An earlier project used React, but the server part of Next.js is new to us. |
| Easy to deploy and look after | 3 | 4 | Next.js is one app. Plain HTML still needs a separate server for the match. |
| Shared answers | 3 | 5 | Both show in about 2 seconds. Next.js has a built-in way to make the WhatsApp preview. |

**Score:** multiply each rating by its weight, then add.
- HTML and JavaScript: 0.70 + 1.25 + 0.60 + 0.45 + 0.30 = **3.3**
- Next.js: 1.75 + 0.75 + 0.30 + 0.60 + 0.50 = **3.9**

Next.js wins. If any one rating is wrong by one point, it still wins.

**What if our least certain weight is wrong?** That is "Fits later versions", because the project could stop after version 1. Keep the same ratings, and change the weights:

| Measure | Our weights | If we stop after version 1 |
|---|---|---|
| Fits later versions | 35% | 10% |
| Works on a slow network | 25% | 40% |
| We know how to use it | 15% | 20% |
| Easy to deploy and look after | 15% | 20% |
| Shared answers | 10% | 10% |
| **HTML and JavaScript** | **3.3** | **3.9** |
| **Next.js** | **3.9** | **3.4** |

So the choice does not survive if we stop after version 1. Then plain HTML and JavaScript is better.

**Where the winner changes:** Next.js wins as long as "Fits later versions" counts for at least 19%, with the other weights shrinking or growing together. We plan to build versions 2 to 5, so 35% is well above that.

**What we accept:** a bigger download, and a late answer for someone who taps at once. The five friends' test will show how often that happens.

The weights and ratings are our own judgement. The score doesn't prove the choice. It shows what the choice depends on.

### When to reconsider
- Finding planets and the Moon: if the two options differ by more than 1 degree in any test, or if the sky view becomes a must-have and has to load first.
- Frontend: if friends often tap before the page has loaded, or if the project stops at version 1. Then use plain HTML and JavaScript, which wins the [score](#scoring-the-frontend-choice) in that case.
- Backend: move to Express if a task takes too long for the host. Look at Django again before version 5, if building the review page ourselves would take more than a few days.
- Database: look at MongoDB again if most saved data turns out to be separate documents that never point to each other.
- Extra tools: add one only when its sign in the last column of its table appears. Try the simpler way first, and write down the result.

[Reasons to reconsider the other choices. Link the decision record.]
