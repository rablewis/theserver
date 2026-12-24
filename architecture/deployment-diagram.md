# Deployment Diagram

How Take-off is deployed in AWS. The service choices are recorded in
[`decisions.md`](decisions.md).

```mermaid
flowchart LR
    user["User's browser<br/>(Take-off SPA)"]
    admin["Administrator (prod)<br/>or takeoff-devops (dev, test)"]
    alarmRecipients["Alarm recipients"]
    github["GitHub Actions<br/>(SPA pipeline, dev only)"]

    subgraph idps["External identity providers"]
        google["Google"]
        facebook["Facebook"]
    end

    subgraph aws["AWS"]
        cf["CloudFront<br/>(HTTPS, signed cookies)"]
        siteKey["Secrets Manager<br/>(site cookie signing key)"]
        siteBucket["S3 bucket<br/>(SPA build output, private)"]
        cognito["Cognito User Pool<br/>(managed login, email accounts)"]
        signIn["Sign-in Lambda<br/>(Python)"]
        usersTable[("DynamoDB users table<br/>(approved addresses,<br/>authorised subs)")]
        apigw["API Gateway HTTP API<br/>(JWT authorizer)"]
        lambda["API Lambda<br/>(Python)"]
        legend["Legend Lambda<br/>(Python, reads legend names)"]
        dataBucket[("S3 data bucket<br/>users/{sub}/…")]
        proc["Processing Lambda<br/>(Python, PDF → SVG + PNG)"]
        failQueue[["SQS queue<br/>(failed processing runs)"]]
        failLambda["Failure-handler Lambda<br/>(Python)"]
        dlq[["SQS dead-letter queue"]]
        ecr["ECR<br/>(processing and legend<br/>Lambda images)"]
        alarms["CloudWatch alarms"]
        sns["SNS alarm topic"]
        route53["Route 53<br/>(test and prod domains)"]
        acm["ACM certificates<br/>(test and prod, us-east-1)"]
        ses["Amazon SES<br/>(test and prod email)"]
        deployRole["TakeoffSiteDeploy-dev role<br/>(GitHub OIDC provider)"]
    end

    user -- "HTTPS: sign-in page (public),<br/>app (signed cookies)" --> cf
    cf -- "Origin Access Control" --> siteBucket
    user -- "sign in (OAuth 2.0 code + PKCE)" --> cognito
    cognito -- "federated sign-in" --> idps
    cognito -- "pre token generation<br/>trigger" --> signIn
    signIn -- "record address and sub,<br/>authorise if approved" --> usersTable
    admin -- "approve / remove<br/>email addresses (scripts)" --> usersTable
    user -- "HTTPS API calls<br/>+ Cognito access token" --> apigw
    apigw -. "validate JWT<br/>(JWKS)" .-> cognito
    apigw --> lambda
    lambda -- "is the caller's sub<br/>authorised?" --> usersTable
    lambda -- "read / write under<br/>caller's sub only" --> dataBucket
    lambda -. "issue presigned<br/>upload / download URLs" .-> user
    lambda -. "issue site cookies<br/>(authorised subs only)" .-> user
    lambda -- "read signing key" --> siteKey
    apigw -- "legend scan" --> legend
    legend -- "is the caller's sub<br/>authorised?" --> usersTable
    legend -- "read PDF and status<br/>under caller's sub only" --> dataBucket
    user -- "PDF upload / SVG and<br/>preview download<br/>(presigned URLs)" --> dataBucket
    dataBucket -- "PDF uploaded event" --> proc
    proc -- "write SVGs, PNG previews<br/>and status.json" --> dataBucket
    proc -. "on failure<br/>(crash / timeout)" .-> failQueue
    failQueue --> failLambda
    failLambda -- "write status.json<br/>(failed)" --> dataBucket
    failQueue -. "after 3 receives" .-> dlq
    ecr -. "container image" .-> proc
    ecr -. "container image" .-> legend
    github -- "assume role (OIDC token<br/>for the main branch)" --> deployRole
    deployRole -- "upload SPA build<br/>and config.json" --> siteBucket
    deployRole -- "invalidate" --> cf
    user -. "DNS lookup" .-> route53
    route53 -. "SPA host" .-> cf
    route53 -. "sign-in host" .-> cognito
    acm -. "TLS certificate" .-> cf
    acm -. "TLS certificate" .-> cognito
    cognito -- "send verification<br/>and reset codes" --> ses
    ses -- "email" --> user
    apigw & lambda & signIn & proc & legend & failLambda & dlq -.-> alarms
    alarms --> sns
    sns -- "email" --> alarmRecipients
```

## Elements

| Element | Responsibility |
| --- | --- |
| CloudFront | Serves the SPA over HTTPS. Serves the sign-in page, `config.json`, `robots.txt` and `_app/version.json` to anyone, and everything else only with valid signed cookies (AD-39). Each app route is its own object, so deep links work. A request it refuses, or for a path that doesn't exist, gets the sign-in page with status 403. Runs no code at the edge. |
| Secrets Manager (site cookie key) | The private key the API Lambda signs the site's cookies with (`takeoff/<env>/site-cookie-key`). The matching public key is in CloudFront's key group. |
| S3 site bucket | Holds the SvelteKit `adapter-static` build. Private; readable only by CloudFront. |
| Cognito User Pool | Stores email accounts, federates to Google and Facebook, and issues ID and access tokens to the SPA. |
| Sign-in Lambda (Python) | Runs each time Cognito issues a user's tokens. Records the user's email address and `sub`, and authorises the `sub` if the address is approved. Catches its own errors so that sign-in continues. Cognito fails the sign-in only if the Lambda crashes, hits its own 4-second timeout, or takes more than Cognito's limit of 5 seconds. |
| DynamoDB users table | Approved email addresses, the map between addresses and `sub`s, and the authorised `sub`s. Layout in [`data-design.md`](data-design.md). |
| API Gateway HTTP API | Public API endpoint. Its JWT authorizer rejects requests without a valid Cognito token (except an OPTIONS request, which does not require authentication). |
| API Lambda (Python) | Manages projects and JSON data, issues presigned URLs for PDF uploads and image downloads, and issues the site's signed cookies, which last an hour (AD-39). Takes the user's identity from the verified `sub` claim, and refuses users whose `sub` isn't authorised in the users table. |
| Legend Lambda (Python) | Not built yet (Stage 18). Reads the names in a drawing's legend while the SPA waits: from the PDF's own text with Poppler, or by OCR with `tesserocr` where there is none (AD-45). Makes the same checks on the caller as the API Lambda, and saves nothing. |
| S3 data bucket | Private, encrypted, versioned storage. Each user's objects live under `users/{sub}/`. Layout in [`data-design.md`](data-design.md). |
| Processing Lambda (Python) | Triggered when a PDF is uploaded. Renders each page with Poppler's `pdftocairo` (AD-41) to a gzipped SVG and a 36 DPI PNG preview (AD-42), and records the PDF's processing status in a `status.json` beside them. Lists each file it writes in the project's `project.json` (AD-43), and finishes the delete of a project it finds deleted. Invoked with no automatic retries. |
| SQS queue | On-failure destination for the processing Lambda. Receives a record of each run that crashed or timed out. |
| Failure-handler Lambda (Python) | Reads the queue and marks the affected PDF `failed` in its `status.json`, so it never stays in `processing`. |
| SQS dead-letter queue | Receives a message from the SQS queue when the failure-handler Lambda hasn't been able to process it after 3 receives. |
| ECR | Holds the container images of the processing Lambda (Python and Poppler) and the legend Lambda (Python, Poppler and Tesseract). |
| CloudWatch alarms | Watch the API's 5xx rate, Lambda errors and throttles, the sign-in Lambda's logged errors and duration, how long processing takes, and messages in the dead-letter queue. |
| SNS alarm topic | Sends alarms by email. |
| GitHub Actions | The SPA repository's pipeline. Tests and builds the SPA, and deploys it to dev only (AD-36). Its runners are outside AWS and the UK, and handle only the SPA's built files and public settings. |
| GitHub OIDC provider and `TakeoffSiteDeploy-dev` role | Give the pipeline short-lived credentials, so GitHub stores no AWS keys. The role can only update dev's site: read stack outputs, upload and delete site files, and invalidate CloudFront. Created by the administrator (AD-17). |
| Route 53 | Hosted zones for the prod domain and the separate non-production domain (test). Points the SPA host to CloudFront and the sign-in host to Cognito. Also holds the `CAA`, certificate validation and email records. dev uses the AWS default domains. |
| ACM certificates | TLS certificates for the custom SPA and sign-in hosts (test and prod). In `us-east-1`, as CloudFront and Cognito require; they hold configuration only (AD-22). |
| Amazon SES | Sends Cognito's sign-up and password-reset emails from our own domains, in test and prod (AD-27). dev uses Cognito's default sender. |
