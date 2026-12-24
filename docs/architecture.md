# Architecture of AlexYah Transportation

The long version of the [main page](../README.md): how a request travels, what is stored, how it fails and what I would change. [También en español](arquitectura.md).

## The three parts

| Part | Who uses it | What it does |
|---|---|---|
| Public site and city pages | People looking for a driving job | Shows up in local searches and takes the application |
| Hiring panel | The recruiter, and the owner | Moves candidates through the stages and watches every document |
| Owner's panel | The owner | Cities, legal texts, contact messages, statistics and activity |

One Express server answers all three. There is no framework in the browser and no build step: each page is HTML with its own JavaScript.

## From the application to the decision

```mermaid
flowchart TD
    subgraph Public["Open to anyone"]
        City["City page<br/>written from the list of cities"]
        Form["Application form<br/>fifteen optional files"]
    end

    subgraph Entry["What every application goes through"]
        Limit["Request limit"]
        Files["File check<br/>images and PDF, 10 MB each"]
        Trap["Hidden field<br/>bots get a yes and are dropped"]
    end

    subgraph Disk["Persistent disk"]
        Data[("Candidates<br/>JSON, atomic write")]
        Vault[("Documents<br/>generated names,<br/>outside the public folder")]
    end

    subgraph Panel["With a session"]
        Login["Login<br/>bcrypt and a limit of attempts"]
        Role{"Role"}
        Owner["Owner's panel"]
        Hiring["Hiring panel"]
    end

    Mail["Email<br/>if it fails, nothing is lost"]
    Digest["Daily email<br/>what expires in thirty days"]

    City --> Form --> Limit --> Files --> Trap
    Files --> Vault
    Trap --> Data
    Data -.-> Mail
    Login --> Role
    Role -->|owner| Owner
    Role -->|owner or recruiter| Hiring
    Hiring --> Data
    Hiring --> Vault
    Data --> Digest
```

The application is saved first and the emails go out afterwards, one to the team and one to the candidate.

## The life of a document

A document is never just there or missing. Its state is worked out when someone reads it, from the date it was requested and the date it expires.

```mermaid
stateDiagram-v2
    state "Not requested" as NotRequested
    [*] --> NotRequested: the person applies without it
    [*] --> Received: attached when applying
    NotRequested --> Requested: the recruiter asks for it
    Requested --> Overdue: seven days with no file
    Requested --> Received: it arrives
    Overdue --> Received: it arrives late
    Received --> Expiring: thirty days left
    Expiring --> Expired: the date passes
    Expiring --> Received: a new one is uploaded
    Expired --> Received: a new one is uploaded
```

Eight of the fifteen documents have an expiry date. Those are the ones the daily email watches.

## Sessions and roles

- **Two accounts, no users table.** The passwords live in the server's settings as bcrypt hashes, each with its role. Registration, invitations and password recovery would be three subsystems for two rows.
- **The session travels in the token.** It is a JWT that lasts eight hours and carries the role. The server keeps no session, so there is nothing to store or clean up.
- **Every route declares who may enter.** Checking the token and checking the role are two separate steps, and each route names its own. Hiding a button in the page is a courtesy, never the protection.
- **The login limits attempts** and gives the same answer for an unknown user and a wrong password.

## Documents on disk

- They live outside the public folder. No address serves one without a session and the right role.
- The name on disk is generated. The original name is only a label.
- The extension on disk comes from the accepted type, never from the name that was sent, and the browser is told not to keep a copy.
- Before reading or deleting, the server checks that the path is still inside the documents folder.
- The document asked for is matched against the list of fifteen before touching the disk.
- Uploading a new version of a single-file document deletes the old one, so copies do not pile up.

## What gets validated

Everything on the server, against lists of what is allowed:

- An unknown stage answers 400 and writes nothing.
- An email address with the wrong format is refused before it is stored from the panel or the contact form, and nothing is ever sent to it.
- The list of cities must have the expected shape before it replaces the one in use.
- Text that ends up inside an email is escaped as HTML. Text that ends up in a header has its line breaks removed, because that is how a second header gets injected.
- Both public forms carry a hidden field. A bot that fills it gets a success answer and is dropped: an error would teach it to try something else.

## When something fails

- **Email.** Applications and contact messages are saved before sending. A failed email is logged and the visitor still gets a yes, because what matters did arrive.
- **A crash halfway through a save.** Each save writes a temporary file and renames it over the old one. On the same disk a rename happens whole or not at all.
- **A file that is too big or of the wrong type.** The visitor gets a message they can understand, and the detail stays in the server's log.
- **Two saves at the same instant.** One of them can be lost, because each save rewrites the whole file. With two people it has not happened. The fix is a database, not a lock.

## City pages and search

The owner's list of cities is the only source. From it the server writes a page per city, the sitemap and the data that Google for Jobs reads. It does so when it starts, once a week and every time the list is saved, so a new city needs no deploy.

The publication date of each city stays put. An earlier version renewed it on every deploy, which told search engines that the dates meant nothing.

## Deployment

- A Node.js web service on Render, with no container.
- Data and documents live on a mounted disk. Without it, every deploy would erase them. The first time it starts against an empty disk, the server copies in the default files and touches nothing that already exists.
- The bare domain redirects to `www`, and `/index.html` to `/`.
- The daily email goes out from a timer inside the server, and a protected address lets an outside scheduler ask for it too. The date of the last one is saved, so it is never sent twice in a day.

## Data model

The shape of the data, not the client's real schema.

```mermaid
erDiagram
    CANDIDATE ||--|{ DOCUMENT : "has fifteen"
    DOCUMENT ||--o{ FILE : "keeps"
    CANDIDATE ||--o{ ACTIVITY : "leaves a trail of"

    CANDIDATE {
        string id
        string contact "name, email, phone"
        string place "state and city"
        string stage "new, reviewing, interview, background, approved, rejected"
        date interview "optional"
        string notes
    }
    DOCUMENT {
        string type "one of fifteen"
        boolean received
        date requested "optional"
        date expires "optional, eight of them"
    }
    FILE {
        string stored "generated name"
        string original "only a label"
        date uploaded
    }
    ACTIVITY {
        string what
        string who
        date when
    }
```

The document model arrived when there were already real applications inside. Old records take the new shape when they are read, so both lived together with no migration window and no downtime.

## What I would do differently

1. **SQLite instead of JSON files.** It removes the lost write, gives real queries to the compliance table and is still one file on the same disk. I chose JSON when this was a website with a contact form. The scope changed and the storage did not follow.
2. **Tests.** There are none. The server can already be loaded without starting it, and the first suite would try every protected route with every role and with no session.
3. **Split the server.** Routes, email templates, files and scheduled work share one file of about 1,800 lines. It is ordered, but it should be several.
4. **Object storage with short-lived links.** Documents would stop depending on the machine that runs the server.
5. **Structured logs and error alerts.** Reading the console is enough today, and it stops being enough the day nobody is looking.
