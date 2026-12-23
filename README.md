# What's in my sky?

People in villages, small towns and hostels who see a strange light in the sky have no trustworthy way to find out what it was. Today they guess, ask on WhatsApp or search for "bright light in the sky". Rumours fill the gap. Between June and early August 2025, police in UP got [at least 1,300 calls](https://theprint.in/ground-reports/sleepless-in-western-up-everybody-is-panicking-about-drones/2724418) about "drones". Most had no basis, people were beaten and one man was killed.

This web app should give people a clear answer for their own place and time, in Hindi or English, with proof they can forward. It answers five questions:

- What is that light?
- Is this space news real?
- Will I see the moon tonight?
- Where can I see stars?
- How much sun will this flat get?

**Still to verify:** whether a worried person will open this app, or a link to it, before they believe the rumour. The first check is to watch five friends use it.

## Start here

1. Replace bracketed prompts with your own answers. Remove the CampusFix examples before committing.
2. Draft [requirements](docs/REQUIREMENTS.md) and a [roadmap](docs/ROADMAP.md).
3. Compare [technologies](docs/TECH_STACK.md), sketch the [architecture](docs/ARCHITECTURE.md) and agree on [coding practices](docs/BEST_PRACTICES.md).
4. Update [AI context](AI_CONTEXT.md) and [agent instructions](AGENTS.md). Record [decisions](docs/DECISIONS.md) and [progress](docs/PROGRESS.md).
5. In a fresh project folder, review the ten files for private information. Run these commands one at a time. Stop before committing if the staged list differs from what you intended.

```sh
git init
git add README.md AI_CONTEXT.md AGENTS.md docs/*.md
git status
git commit -m "Document project scope and AI instructions"
git log -1 --oneline
```

## Project status

[Describe what actually works. At Step 21 only the documents are ready. Add tested installation and run commands later.]
