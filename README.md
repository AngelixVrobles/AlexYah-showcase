<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="AlexYah Transportation. Finds and hires the drivers who take students with special needs to school: a page per city, the application and fifteen documents to keep valid. Built with Node.js, Express, JavaScript and JWT. In the picture, a driver with all fifteen documents is approved from her record and shows up in the approved column of the board."></picture>

A driver with one expired credential cannot take students to school that morning. The company used to hire from a Gmail inbox: applications came in as attachments, and finding out who was missing a TB test meant scrolling.

The site is live at [www.alexyah.com](https://www.alexyah.com). What you see here is the real system with [invented candidates](#my-part-and-the-code). [También en español](README.es.md).

## From the job page to the last document

### Add a city and its page gets written

The owner adds it from the panel and the server writes its job page, with the data Google for Jobs reads. The site has 84 of them, in five states.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-ciudades-movil.svg"><img src="screenshots/escena-ciudades.svg" width="100%" alt="Three phones. The first shows the owner’s panel with the five cities of Nevada. The other two show the pages the server wrote for Las Vegas and Henderson, each with its own title and the button to apply."></picture>

### Applying takes a minute and no documents

A name, a way to reach you and a city are enough. Anyone who already has the fifteen documents can attach them, and the rest are asked for after the interview.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-postular-movil.svg"><img src="screenshots/escena-postular.svg" width="100%" alt="On the phone, the application filled in by an invented candidate, under a note that says it takes about a minute and needs no documents. Beside it, the fifteen optional documents in three groups: driver, vehicle, and training and forms."></picture>

### The list starts with whoever needs something

An overdue document, a voicemail with no reply, an interview at 2:30: every candidate carries one signal. The panel does not let anyone be approved with a document missing.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-candidatos-movil.svg"><img src="screenshots/escena-candidatos.svg" width="100%" alt="The recruiter’s panel: how many people are in each stage, the document alerts, and the list with whoever needs action first. Denise Okafor’s record is open, and her approval is blocked because two documents are pending."></picture>

### Only what is missing gets asked for

The recruiter ticks the documents, and the candidate gets an email with that list and nothing else. The other button opens the phone's messages with the text already written.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-pedir-movil.svg"><img src="screenshots/escena-pedir.svg" width="100%" alt="Denise has thirteen documents on file, one requested and one overdue. The recruiter ticks Safe Ride and W9 and presses send by email. Beside it, the email Denise receives, with those two documents listed."></picture>

### Fifteen documents per driver, in one table

A row for each person and a column for each document. The last row shows which papers are holding the whole group back.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-matriz-movil.svg"><img src="screenshots/escena-matriz.svg" width="100%" alt="The compliance matrix: fourteen people in rows and fifteen documents in columns, each cell received, requested, overdue, expired or about to expire. The last row adds up what share of each document is on file, and Safe Ride and W9 are the lowest."></picture>

### A document knows its own state

Nobody marks anything as overdue. The state comes from two dates each time someone looks, and the team gets one email a day with whatever runs out in the next thirty.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-vence-movil.svg"><img src="screenshots/escena-vence.svg" width="100%" alt="The five states of a document on one line: not requested, requested, overdue after seven days, received, and expiring when thirty days or fewer are left. Below, those states in Denise’s record and the daily email with three credentials that need attention."></picture>

## One server and one disk

A single Node.js process answers the public site and both panels. Data and documents live on a persistent disk that survives every deploy.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-plano-movil.svg"><img src="screenshots/escena-plano.svg" width="100%" alt="At the top, the public site and the two panels. All three talk to one Node.js server, and below it are the data, the protected documents and the email."></picture>

## Technical decisions

<details>
<summary><b>The documents stay, under lock</b></summary>
<br>

The first version emailed each document and then deleted it, so that no personal data stayed behind. It was wrong: weeks later someone had to open one again, and the only copy was in the inbox the system came to replace. Now each file is kept under a generated name, outside the public folder, and only leaves through a route that checks the session and the role.

The cost is having personal data to protect. That is why deleting it is a button of its own and never a side effect.
</details>

<details>
<summary><b>Two accounts and no users table</b></summary>
<br>

Two people use the panels: the owner and a recruiter. Their passwords live in the server's settings as bcrypt hashes, each with its role, and every route says which roles it accepts. The same request from three callers:

```console
$ curl -H "Authorization: Bearer $RECRUITER" /api/admin/messages
403  {"success":false,"error":"Forbidden: insufficient permissions."}

$ curl -H "Authorization: Bearer $OWNER" /api/admin/messages
200  {"success":true,"messages":[ ... ]}

$ curl /api/admin/messages
401  {"success":false,"error":"No token provided."}
```

The cost is that a third person means changing a setting and deploying again. For ten people it would be a table.
</details>

<details>
<summary><b>States are worked out, never stored</b></summary>
<br>

Requested, overdue and expiring come from the date of the request and the expiry date, at the moment of reading. A stored flag would need a job to keep it true, and sooner or later it would contradict its own date.

The cost is that every read goes through all the candidates, which is fine at this size.
</details>

<details>
<summary><b>Email can fail and nobody is lost</b></summary>
<br>

The application is saved before any email goes out. If the mail provider is down, the candidate is already in the panel and the error is in the log.

The cost is that a notice can go missing without anyone noticing, so the team works from the panel and not from the inbox.
</details>

<details>
<summary><b>JSON files instead of a database</b></summary>
<br>

It started as a website with a contact form, and the hiring panel grew on top. Each save writes a new file and swaps it for the old one, so a crash never leaves half a file.

The cost is that two saves at the same instant can lose one. It is the first thing I would change, for SQLite on that same disk.
</details>

## Quality and limits

- There are no automated tests yet. The server can already be loaded without starting it, and the first suite should check each route against each role.
- The recruiter's panel is made for a computer. The public site and the owner's panel also work on a phone.
- Text messages leave from the recruiter's own phone. There is no SMS provider behind the button.
- No document is deleted on its own: someone has to decide it.

## My part and the code

I am its only developer: architecture, server, interface, local SEO, deployment and monthly maintenance. The code is private because it handles real people's identity documents and medical results. The people on this page are invented, with `example.com` emails and 555 phone numbers; the cities are real.

The [technical document](docs/architecture.md) has the full flow, the data model, every validation and what I would do differently.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), full-stack developer in the Dominican Republic.
