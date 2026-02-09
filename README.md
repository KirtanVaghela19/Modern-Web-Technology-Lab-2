# Lab 2 – Document Intake Web Application (Core Node.js)

Run:

```bash
npm install
node src/server.js
```

Open: `http://localhost:3000`

## What the app does
- Create a document (metadata + content)
- View/search/filter documents
- View a single document + its stored content
- Update metadata and/or replace content
- Update workflow status with valid transitions
- **Purge delete**: permanent deletion is allowed **only** when a document is already **REJECTED**
- Generate a daily export report file

## REST endpoints
- `POST /api/documents` – create
- `GET /api/documents?status=&docType=&clientRef=` – list (filtering supported)
- `GET /api/documents/{id}` – single metadata
- `GET /api/documents/{id}/content` – content
- `PUT /api/documents/{id}` – update metadata (+ optional `contentBase64`)
- `PATCH /api/documents/{id}/status` – status change
- `DELETE /api/documents/{id}` – **PURGE** (only if status is `REJECTED`)
- `GET /api/exports/daily` – daily export report

## File-system persistence
- `data/documents.json` – metadata index
- `data/blobs/{id}.txt` – document content
- `data/audit.log` – JSON-line audit log
- `data/exports/*.json` – daily export files

## Asynchronous behavior (non-blocking)
- File operations use async `fs/promises` APIs.
- Request bodies are read using a stream-based parser (`src/utils/bodyParser.js`).
- Demo endpoints:
  - `GET /demo/nonblocking` waits 2 seconds using `setTimeout` wrapped in a Promise.
  - `GET /demo/quick` responds immediately (use two browser tabs to see concurrent handling).

## Modern ECMAScript features used (examples)
- Arrow functions: callbacks throughout (e.g., `Array.filter`, event handlers).
- Destructuring: `const { status, docType, clientRef } = filters ?? {};` (documentService).
- Spread operator: creating updated objects `{ ...doc, ...updates }`.
- Template literals: building paths and UI strings.
- Optional chaining + nullish coalescing: `body?.reason ?? null`.
- Functional array methods: `map`, `filter`, `find`, `findIndex`.

## Microservice reflection
A microservice is a small, independently deployable service that owns a specific business capability and communicates with others over APIs.
This project could be deployed as a standalone **document-intake microservice** behind an API gateway, with a persistent storage volume for the `data/` folder.
Other services in a bigger system could include (1) Authentication/Authorization and (2) Notifications.
A scalability benefit is independent horizontal scaling of only the intake service during peak load.

## Extra deliverables
- `Lab2_Report.pdf` – detailed explanation of project files, functions, workflows, and 5 flowcharts (Create/Read/Update/Delete/Filtering).
