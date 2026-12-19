# theserver

Architecture and design for the AWS server-side components of **Take-off**.

Take-off is a web app built as a static single-page application (Svelte 5 + SvelteKit 2,
`adapter-static`). This repository does not contain the front-end code. It holds the
requirements, architecture decisions and designs for everything Take-off needs in AWS:

- **Hosting** the static SPA.
- **Authentication** of users through Google or Facebook accounts, or through
  an email-based account created for Take-off.
- **Authorisation**, so that only approved users can use Take-off. Access is managed by email address.
- **A secured API** the SPA calls to save and retrieve user data.
- **Data storage** where each user can reach only their own data.

## Contents

| Path | Purpose |
| --- | --- |
| [`high-level-requirements.md`](high-level-requirements.md) | What the server side must do, and the constraints it must meet. |
| [`development-plan.md`](development-plan.md) | Build order: scripts, AWS resources and tests for each stage. |
| [`architecture/`](architecture/) | Architecture diagrams and design documents. |
| [`architecture/deployment-diagram.md`](architecture/deployment-diagram.md) | Deployment diagram (Mermaid). |
| [`architecture/decisions.md`](architecture/decisions.md) | Log of architecture decisions. |
| [`architecture/data-design.md`](architecture/data-design.md) | S3 layout, project list format, main flows and API outline. |

## Status

As of 2026-12-19, Stages 0 to 14 of the [development plan](development-plan.md) are complete, and
all but Stage 13 are deployed to the **dev** environment: the API skeleton, site hosting, the data
bucket, sign-in with email accounts, API authentication and authorisation, a pipeline that deploys
the real SPA to dev, sign-in and API calls in the SPA, projects in the API, each user's saved work
kept apart in the browser, saving a project's data files through the API, uploading PDFs, and making
each page's images on the server.

- **Deferred:** Google and Facebook sign-in (Stages 4.1 and 4.2), to be done by Stage 22.
- **Done:** Stage 8.1, a spike that confirmed CloudFront's signed cookies behave as AD-39 assumes;
  Stage 8.2 (2026-12-09), a sign-in page that gets the signed cookies for approved users;
  Stage 8.3 (2026-12-09), which closes the site to everyone without the cookies, so that only
  approved users can download the SPA (AD-39); Stage 9 (2026-12-10), which lets users create,
  list, rename and delete their own projects through the API; Stage 10 (2026-12-10), which keeps
  each user's saved work in the browser apart; Stage 11 (2026-12-10), which saves and returns a
  project's JSON data files through the API; Stage 12 (2026-12-12), which uploads PDFs straight to
  the data bucket through short-lived links; Stage 13 (2026-12-14), a local spike that chose
  Poppler's `pdftocairo` to render pages to SVG (AD-41) and how the SPA shows them (AD-42); and
  Stage 14 (2026-12-19), which turns each uploaded PDF of up to 20 pages into an SVG and a PNG
  preview a page, in the background, with its progress in a status file.
- **Stage 14's open point:** 20 simple pages are ready in about 4–6 seconds, but 20 of the slowest
  real drawings would take about 90–95 seconds rendered one page at a time, more than the 80 allowed.
  Its checks with real drawings are done in Stage 14.1.
- **In progress:** Stage 14.1, rendering pages in parallel with more memory so that real drawings fit
  the 2-minute limit, and removing two ECR permissions Stage 14 found unused (done, 2026-12-19). The
  account's Lambda quota allows at most 3,008 MB for now, so it renders 2 pages at once at 3,008 MB
  instead of 3 at 6 GB, until the quota is raised.
- **test and prod** are set up in Stage 22.

Each stage in the plan shows its own status. Questions that are still open are listed in
[`high-level-requirements.md`](high-level-requirements.md#5-open-questions) and in the plan's
[Decisions still needed](development-plan.md#decisions-still-needed).

## Viewing diagrams

Diagrams use [Mermaid](https://mermaid.js.org/). GitHub, GitLab and VS Code (with a Mermaid
preview extension) render them inline.
