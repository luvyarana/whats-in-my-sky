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

[Next part of the request path.]

## Data model
| Entity | Primary key | Foreign keys | Constraints |
|---|---|---|---|
| [name] | [key] | [references] | [required or unique fields] |

[Describe one-to-many relationships and simultaneous updates.]
