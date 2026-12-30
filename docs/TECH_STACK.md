# Technology choices

| Layer | Requirement | Options | Choice | Trade-off |
|---|---|---|---|---|
| Frontend | [interaction] | [A vs B] | [choice] | [cost] |
| Backend | [rule] | [A vs B] | [choice] | [cost] |
| Database | [data relationship] | [A vs B] | [choice] | [cost] |
| Additional tools | [specific need] | [include doing without] | [choice or defer] | [cost] |

## Evidence
### Finding planets and the Moon
**Requirement:** F04 has to know where each planet and the Moon was, for one place and time. The position must be within 1 degree of Stellarium (N03), and the first answer must appear within 5 seconds on a 3G network (N09).

**Do we have this problem?** Yes. Jupiter and Venus were reported as spy drones ([problem](REQUIREMENTS.md#problem)), and the [demo](ROADMAP.md#one-minute-demo-script) uses Jupiter.

[Link a source, describe the experiment and record its result. Mark untested assumptions.]

[What would cause you to reconsider? Link the decision record.]
