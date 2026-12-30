# Architecture and data

## User journey
A visitor wants to know what a strange light was → sets the place, time and direction → sees the most likely match with the reason, or "no match found" → from version 2, a member saves the answer and later marks it right or wrong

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
