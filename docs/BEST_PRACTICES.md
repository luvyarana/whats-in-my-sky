# Engineering practices

- Naming and modules: name each file after what it does. For example, the matching rule goes in its own file called `match`, and uses nothing from Next.js, so it can be tested alone and moved later.
- Validate input and permissions on the server, even if the form has already checked them. The [request path](ARCHITECTURE.md#request-path) lists what it refuses. Keep credentials outside Git (N15).
- Keep every time with its time zone, and run the tests with the server set to UTC. A wrong time zone once named Venus instead of Jupiter.
- Never write a place or a description in the log.
- Every screen handles loading, empty results, errors and retries. The [first screen](ARCHITECTURE.md#the-screen) is the example to follow. Never show "Saved" before the server confirms it.
- Write every message in Hindi and English, and never say that a light is safe (N05, N10).
- For each requirement, test success, invalid input and denied access where relevant. Start with the [acceptance tests](REQUIREMENTS.md#acceptance-tests).
- Review staged changes and explain any AI-generated code before committing.

## Verification
[Record real lint, test and build commands once configured. Until then, check document links, scope and consistency.]
