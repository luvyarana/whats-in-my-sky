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

[Next part of the request path.]

## Data model
| Entity | Primary key | Foreign keys | Constraints |
|---|---|---|---|
| [name] | [key] | [references] | [required or unique fields] |

[Describe one-to-many relationships and simultaneous updates.]
