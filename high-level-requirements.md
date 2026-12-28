# Take-off: High-Level Requirements (Server Side)

## 1. Context

Take-off is a static single-page application (Svelte 5, SvelteKit 2, `adapter-static`).
It runs entirely in the browser and talks to AWS-hosted services for authentication and
data.

Take-off is a **commercial product** that will **only ever run as a hosted service**. It is
never distributed for customers to install (no desktop or on-premises versions). This
constraint affects which third-party software licences are acceptable.

## 2. Functional requirements

### Hosting

- **HR-1** The Take-off SPA (static HTML, JS, CSS and assets) is hosted in AWS and served
  over HTTPS.
- **HR-2** Each of the SPA's routes can be opened directly, so that deep links and page refreshes
  work. A visitor who can't yet download the SPA (HR-3) is sent to sign in first, and then returned to
  the route they asked for.
- **HR-3** Only signed-in, **approved** users (AZ-1, AZ-2) can download the SPA's files. Anyone else
  gets only a small public sign-in page. Removing a user (AZ-4) stops their downloads within an hour. (AD-39 in [`architecture/decisions.md`](architecture/decisions.md).)

### Authentication

- **AU-1** Users must authenticate before using any part of the app beyond the sign-in page.
- **AU-2** Users can sign in with a **Google** account.
- **AU-3** Users can sign in with a **Facebook** account.
- **AU-4** Users can create a Take-off account with an **email address** and sign in with it.
  This includes email verification and password reset.
- **AU-5** Users can sign out.
- **AU-6** Each account has **exactly one sign-in method**. Accounts are not linked: signing in
  with Google and with an email account that use the same email address gives two separate
  accounts with separate data.

### Authorisation

- **AZ-1** Signing in is not enough to use Take-off: only **approved** users can use the API. Any
  other user can still sign in and sign out, and is told that their account has no access.
- **AZ-2** Access is managed by **email address**. Every account with a trusted email address that
  is approved is authorised: for an email or Google account, one that is verified; for a Facebook
  account, the one Facebook supplies. An account with no email address (possible with Facebook) is
  never authorised, but can still sign in.
- **AZ-3** People can be approved **before** they first sign in.
- **AZ-4** Approving and removing people needs no deployment. Removal takes effect **immediately**,
  even for a user who is signed in: every request made after the removal is complete is refused.
  Removal doesn't stop a request already in progress, remove data already in the user's browser, or
  cancel download and upload links already issued, which expire within minutes. It doesn't delete
  the user's account or data: if they are approved again, they see the same data as before.
- **AZ-5** Each environment has its own approved users. Only the administrator manages prod's.

### API

- **AP-1** The SPA saves user data to the server through an API.
- **AP-2** The SPA retrieves the user's previously saved data through the API.
- **AP-3** Every API call is authenticated. Calls without a valid credential are rejected.
  Calls from users who aren't authorised (AZ-1) are refused.

### Data

- **DA-1** Data a user enters is stored durably in AWS and is available to them in later
  sessions and on other devices.
- **DA-2** A user can read and change only their own data. No user can reach another
  user's data, whether through the app or by calling the API directly.
- **DA-3** A user's data is organised into **projects**. Each user keeps a list of their
  projects, each with a user-defined name and a system-generated ID. The ID determines the
  name of the S3 folder containing the files belonging to each project.
- **DA-4** Each project contains:
  - **PDF files** uploaded by the user: **drawings**, normally one or two, though the number isn't limited,
    and **at most one specification**: a new one replaces the one before once it has been processed;
  - **image files** generated on the server: for each page an SVG and a small PNG preview (DA-7);
  - a **text file** generated on the server from a specification PDF (DA-7);
  - two or three **JSON files** of structured data produced by the web app from user input.
- **DA-5** Users can create projects, rename them, delete them (with all their files), and
  view their project list.
- **DA-6** An uploaded PDF is at most **20 MB**. A drawing has at most **20 pages**, and a specification at
  most **50 pages**.
- **DA-7** The server generates files **from each uploaded PDF**:
  - from a **drawing**, image files: each page becomes **one SVG image** and **one PNG preview**
    (AD-41, AD-42);
  - from a **specification**, **one JSON file** holding the text of every page, and no images.
- **DA-8** The web app downloads the generated image and text files using **authenticated access**:
  only the owner of a project can fetch them.

## 3. Non-functional requirements

- **NF-1 Security:** all traffic uses TLS. Data is encrypted at rest. User identity on the
  server comes from a verified token, never from values the client supplies.
- **NF-2 Isolation:** per-user data isolation is enforced on the server side.
- **NF-3 Infrastructure as code:** AWS resources are defined in code (AWS CDK, Python) so environments can be
  reproduced.

  **Exceptions, created by hand by the administrator** (a separate identity, managed outside this
  project):
  - the IAM users `takeoff-admin` and `takeoff-devops`, with their passwords and MFA;
  - the IAM policy `TakeoffAppPlatform`;
  - the attachment of policies to those users and to the pipeline's roles;
  - the GitHub OIDC provider and the SPA pipeline's `TakeoffSiteDeploy-<env>` roles (dev, and test
    from Stage 24 of the development plan);
  - the registration of the two domains.

  **Exceptions, created by a command** rather than by the CDK app: the CDK bootstrap resources
  (`just bootstrap`, run by the administrator), the Google and Facebook client secrets in Secrets
  Manager (`just set-idp-secrets`), and the private key that signs the site's cookies
  (`just set-site-key`, AD-39), because secret values must not be in code.

  The contents of `TakeoffAppPlatform` and of the pipeline roles' trust policies are kept as files in
  `take-off-backend`. (AD-17 in [`architecture/decisions.md`](architecture/decisions.md).)
- **NF-4 Processing time (drawings):** images for an uploaded drawing PDF are generated within **2 minutes**
  of the upload completing.
- **NF-5 Environments:** there are three separate environments: **dev**, **test** and
  **prod**. Each is deployed from the same infrastructure code, and has **separate resources, with
  safeguards against affecting prod**: environments share no data, user accounts or resources (storage,
  databases, user pools, API endpoints), each environment's Lambdas can reach only its own resources,
  deploying to prod needs a typed confirmation, and integration tests refuse to run against prod.

  All three environments share a **single AWS account**, so work in dev or test could still affect prod:
  deployment access, service quotas and, until email uses our own domain, the daily email allowance are
  shared. (AD-14, AD-16, AD-17 and AD-27 in [`architecture/decisions.md`](architecture/decisions.md).)
- **NF-6 UK data residency:** all data (user data, logs and old object versions) is
  stored in **UK data centres**, and every AWS resource that stores data or runs code is in
  the AWS region `eu-west-2`, in every environment. No data is copied or
  replicated outside the UK.

  **Access through AWS edge locations outside the UK is allowed** (allowed, not required):
  - **CloudFront** serves the SPA and caches its files at edge locations. They are the app's code and
    public settings, never user data. Apart from the sign-in page and the settings, they are served only
    to approved users (HR-3);
  - the **Cognito custom sign-in domain** runs through CloudFront, so sign-in traffic passes
    through edge locations, encrypted with TLS.

  **Global services that hold only configuration are allowed:** IAM, Route 53, AWS
  Budgets, CloudFront distribution settings (including the public key that checks the site's signed
  cookies), and the ACM certificates that CloudFront and
  Cognito custom domains must have in `us-east-1`.

  **GitHub Actions runners outside the UK are allowed** for the SPA's pipeline (AD-36), which tests,
  builds and deploys the SPA. They handle only source code, the SPA's built files and the public
  settings in `config.json`, never user data. The only credentials they use are GitHub's own tokens and
  short-lived AWS credentials that can only update the SPA's site; no AWS keys, test users or users'
  tokens are put in GitHub. No part of Take-off is served from the runners.

  **No code of the running service runs in the cloud outside `eu-west-2`:** no CloudFront Functions and
  no Lambda@Edge; CloudFront checks the site's signed cookies itself. User data (accounts, projects, PDFs, images, JSON files, logs) is never stored outside
  `eu-west-2`. (AD-22 and AD-39 in [`architecture/decisions.md`](architecture/decisions.md).)
- **NF-7 Processing time (specifications):** an uploaded specification PDF is processed within **1 minute**
  of the upload completing: its text is ready, or it has failed with a reason.

## 4. Expected usage

Planning assumptions for sizing and cost estimates.

| Measure | Assumption | Derived figure |
| --- | --- | --- |
| Users | **1,000** active users | |
| PDF uploads | **10 PDFs** per user per month | 10,000 PDFs per month (about 330 per day) |
| PDF pages | **4 pages** per PDF on average | 40,000 pages (SVG images) generated per month |
| PDF file size | **2.5 MB** per PDF on average | about 25 GB of new PDFs per month (about 300 GB after a year if nothing is deleted) |
| Editing | **10 hours** per user per week, editing data saved in JSON files | about 43,000 editing hours per month; about 250 users editing at once if editing is spread over a 40-hour working week |
| JSON saves | The web app saves **at most once per minute** while a user is editing | at most about 2.6 million saves per month (about 4 per second on average during a 40-hour working week) |
| JSON file size | about **50 KB** each | up to about 130 GB of saved JSON per month, kept as old versions for 30 days |

## 5. Open questions

The open questions that affect the requirements. The development plan says when each must be
decided, what it assumes until then, and lists the other open decisions: see
[Decisions still needed](development-plan.md#decisions-still-needed). Answers are recorded in
[`architecture/decisions.md`](architecture/decisions.md), and here if they change a requirement.

| Question | Requirement | Plan | Needed by |
| --- | --- | --- | --- |
| Project name rules, and the maximum number of projects per user. | DA-3, DA-5 | DN-10 | Stage 9 |
| Names and schemas of the JSON data files. | DA-4 | DN-11 | Stage 11 |
| Cost targets. | | DN-15 | Stage 23 |
| Log retention periods (the plan's assumption is in use from Stage 1). | NF-6 | DN-16 | Review in Stage 23 |
| Availability targets, and backup and retention beyond 30-day S3 versioning and the users table's point-in-time recovery. | DA-1 | DN-17 | Stage 24 |
| The prod and non-production domain names (the domain pattern is in Stage 25). | HR-1 | DN-4 | Stage 25 |
| Whether prod is invitation-only or open to anyone who signs up. | AZ-1 | DN-24 | Before prod launch |
| Compliance needs: GDPR data export, account deletion and a privacy notice. | | DN-18 | Before prod launch |