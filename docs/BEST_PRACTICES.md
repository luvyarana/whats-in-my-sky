# Engineering practices

- Naming and modules: name each file after what it does. For example, the matching rule goes in its own file called `match`, and uses nothing from Next.js, so it can be tested alone and moved later.
- Validate input and permissions on the server. Keep credentials outside Git.
- Define how the interface handles loading, empty results, errors and retries.
- For each requirement, test success, invalid input and denied access where relevant.
- Review staged changes and explain any AI-generated code before committing.

## Verification
[Record real lint, test and build commands once configured. Until then, check document links, scope and consistency.]
