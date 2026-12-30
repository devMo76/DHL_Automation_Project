# DHL Knowledge Base Automation System

**Turn logistics notes and documents into searchable procedures that a team can review and publish.**

When shipment exceptions and handling instructions live in scattered files, teams have to reconstruct the same procedure each time a case comes up. This application extracts the source text, proposes an article with ordered steps and tags, and keeps the original material alongside the draft for review.

_University Web Technology project based on a DHL logistics use case._

![Next.js 16](https://img.shields.io/badge/Next.js-16-222222?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20Storage-16704A?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Relational%20data-4169E1?style=flat-square)

[Watch the workflow](#watch-the-workflow) · [Architecture](#architecture) · [Run locally](#run-locally)

![Dashboard signed in as an administrator, showing article counts by status, recent articles, and status activity](docs/media/dashboard.png)

## Watch the workflow

### From raw shipment notes to a published procedure

![Animated application walkthrough showing the source upload, the resulting draft with numbered steps, and the administrator reviewing and publishing the article](docs/media/document-to-article.gif)

[Open the static walkthrough](docs/media/document-to-article.png)

The recording shows the running application with sample logistics data and a local backend fixture. It uses the built-in draft processor and an administrator session for review and publication. The same upload route can call OpenAI when configured.

### Find articles and inspect automation results

| Workspace | What it helps a team do |
| --- | --- |
| **Dashboard** | See the number of drafts, reviewed and published articles, alongside recent articles and status changes. |
| **Knowledge Articles** | Search by title and filter by status, tag, creator ID, or creation date. Open an article to inspect its source text, version snapshots, and status history. |
| **RPA Extraction Results** | Inspect successful and failed robotic process automation (RPA) extraction records as an administrator. For successful records with extracted text, request or regenerate a Gemini summary. |

<details>
<summary>View the article library and RPA results screens</summary>

![Knowledge Articles listing with title search and filters for status, tag, creator ID, and date](docs/media/article-library.png)

![Administrator RPA results showing extracted text, status indicators, and a Generate Summary action](docs/media/rpa-results.png)

</details>

## Architecture

```mermaid
flowchart LR
    User["Editor or administrator"] --> UI["Next.js dashboard"]
    UI --> Auth["Supabase Auth"]
    UI --> Routes["Next.js route handlers"]
    UI --> DB[("Supabase PostgreSQL")]
    Routes --> Storage["Supabase Storage"]
    Routes --> DB
    Routes --> OpenAI["OpenAI draft generation"]
    Routes --> Gemini["Gemini RPA summaries"]
    RPA["External RPA output"] -.-> DB
```

### Document and approval workflow

```mermaid
flowchart LR
    Input["Pasted notes or file"] --> Extract["Extract and normalize text"]
    Extract --> Drafting["Generate title, summary, steps, and tags"]
    Drafting --> Dedup["Check content hash and title similarity"]
    Dedup --> Draft["Draft"]
    Draft -->|Admin marks reviewed| Reviewed["Reviewed"]
    Reviewed -->|Admin publishes| Published["Published"]
    Reviewed -->|Return for edits| Draft
    Published -->|Unpublish| Draft
```

The upload console accepts pasted notes and TXT, PDF, DOCX, or supported image files up to 10 MB. `pdf-parse` reads embedded PDF text, Mammoth extracts DOCX text, and Tesseract.js applies English OCR to images. The application flags potential duplicates for inspection and creates the article as a draft. The source document stays linked so an editor or administrator can verify the generated instructions in context.

### Engineering decisions

| Decision | How it supports the workflow |
| --- | --- |
| **Next.js App Router, React, and TypeScript** | Server-rendered dashboard and article detail pages share the same project as interactive editing and filtering. Route handlers keep extraction, provider calls, and privileged database operations on the server. TypeScript describes data shapes, and Zod validates article filters and selected API payloads. Tailwind CSS and shadcn-style components provide the UI. |
| **Supabase Auth, Storage, and PostgreSQL** | Supabase connects cookie-based sessions, file storage, and a relational schema. An article points back to its source and creator, while steps, tags, content versions, and status history have their own records. |
| **Separate AI responsibilities** | OpenAI optionally generates article drafts. When the key is absent or a provider call fails, a deterministic processor structures the source text. Gemini serves the separate RPA results workflow and saves its summary against the extraction record. |
| **Human-controlled publication** | The article API lets creators edit their own drafts and gives administrators broader edit access. Status changes require an administrator, follow an explicit transition map, and write a history entry. The schema also defines a `reviewer` role, with transition authority assigned to administrators in this implementation. |

See the [database schema](supabase/schema.sql), [row-level security policies](supabase/policies.sql), [document upload handler](app/api/process-upload/route.ts), and [RPA summary handler](app/api/rpa/summarize/route.ts).

### Database security and prototype scope

Dashboard access requires a Supabase session. PostgreSQL row-level security (RLS) applies to the application tables, with authenticated access to the shared article library and administrator policies on RPA results. Server-side API checks govern privileged actions, and RPA summary and deletion operations use the service role after an application-level admin check.

The checked-in SQL is intended for a demo database. Before using operational data, restrict profile updates to prevent users from changing their own role, narrow write access on related tables, and add the ownership-scoped delete policies needed by article editing. Article deletion also needs database policies and handling for dependent rows. The RPA interface reads extraction records already in the database, with the external bot and ingestion pipeline outside this repository.

## Run locally

Use Node.js 22, npm, and a dedicated Supabase project with sample data.

```bash
git clone https://github.com/devMo76/DHL_Automation_Project.git
cd DHL_Automation_Project
npm ci
```

1. Copy [`.env.example`](.env.example) to `.env.local`. Set `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and the server-only `SUPABASE_SERVICE_ROLE_KEY`. Leave `OPENAI_API_KEY` blank to use deterministic drafting. Set `GEMINI_API_KEY` to enable RPA summaries.
2. Run [`supabase/schema.sql`](supabase/schema.sql) and then [`supabase/policies.sql`](supabase/policies.sql) in the Supabase SQL Editor.
3. Create a confirmed email/password user in Supabase Authentication. Insert a matching row in `public.profiles` using that user's Auth UUID, name, email, and either `editor` or `admin`. Use `admin` to try publication and the RPA results screen.
4. For file uploads, create an `uploads` Storage bucket and apply the policy below. Pasted text can be processed before configuring Storage.
5. Run `npm run dev` and sign in at [localhost:3000](http://localhost:3000). Paste sample shipment notes in **Upload Console** to create a draft. Run `npm run lint` and `npm run build` to check the project.

<details>
<summary>Storage policy and optional sample data</summary>

Create a private `uploads` bucket for local document intake and give signed-in users insert access to their own folder. The upload handler uses a user-scoped object path and extracts text server-side. The logged public URL format requires separate object access if an external RPA setup needs to retrieve the file.

```sql
create policy "Users can upload to their own folder"
on storage.objects for insert to authenticated
with check (
  bucket_id = 'uploads'
  and (storage.foldername(name))[1] = (select auth.uid()::text)
);
```

To load the included sample article, replace the demo profile UUID throughout [`supabase/seed.sql`](supabase/seed.sql) with a real Auth user's UUID before running it. The RPA screen expects sample records in `public.rpa_extracted_documents`.

</details>
