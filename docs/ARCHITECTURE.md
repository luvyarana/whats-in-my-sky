# Architecture and data

## User journey
[Actor and goal] → [action] → [confirmation] → [later follow-up]

## Request path
1. Client: [screen, inputs, pending and error states]
2. API: [method, path, identity, permissions and validation]
3. Storage: [reads, writes and consistency rules]
4. Response: [success, failure and retry behaviour]

## Data model
| Entity | Primary key | Foreign keys | Constraints |
|---|---|---|---|
| [name] | [key] | [references] | [required or unique fields] |

[Describe one-to-many relationships and simultaneous updates.]
