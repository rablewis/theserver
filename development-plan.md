# Take-off: Development Plan (Server Side)

The order in which the server side will be built. Each stage lists the Python files written
or changed, the AWS resources created or configured, and the tests that show the stage is
done. It implements [`high-level-requirements.md`](high-level-requirements.md) and the
decisions in [`architecture/decisions.md`](architecture/decisions.md).

Each stage is deployed to **dev** and its tests pass there before the next stage starts, except
Stages 4.1 and 4.2 (Google and Facebook sign-in), which are deferred and must be done by Stage 24,
and Stage 8.1, a spike that leaves nothing deployed and has no automated tests. Two of Stage 14's
manual checks, the time for 20 real drawings and the images by eye, are done in Stage 14.1, which
fixes that time: no real drawing could be processed until then.
The **test** and **prod** environments are set up in Stage 24 (AD-14: all three live in one
AWS account).

Decisions that must still be made, and the stage each one blocks, are listed in
[Decisions still needed](#decisions-still-needed).

## Assumptions

- **PDF rendering** (confirmed in Stage 13, AD-41 and AD-42): Poppler's `pdftocairo`, called from
  the Python processing Lambda, which runs as a container image, makes each page's SVG and a 36 DPI
  PNG preview. The SPA shows the preview, then the SVG drawn once onto its 288 DPI canvas, with zoom
  and scrolling in CSS. The images are only for display; legends, specifications and (later) symbol
  detection use the PDF, which stays on the server. The options are compared in
  [`.reports/pdf-rendering-options.md`](.reports/pdf-rendering-options.md).
- **Region:** `eu-west-2` for every environment (NF-6, AD-15). Set in
  `infra/takeoff_infra/config.py` and checked by tests.
- **AWS account:** `303770518256`, shared by dev, test and prod (AD-14). Set in
  `infra/takeoff_infra/config.py` and checked by tests.
- **Domain:** until Stage 25, each environment uses its CloudFront default
  domain (`https://dxxxx.cloudfront.net`) and its Cognito managed-login prefix domain.
- **Front end:** the SPA lives in another repository, on GitHub. Until Stage 7 the site is a
  placeholder page. Stage 7 adds a GitHub Actions pipeline that deploys the SPA to dev, and Stage 8 adds
  sign-in, sign-out and API calls to the SPA. Stage 10 keeps the work the SPA saves in the browser
  separate for each user. The SPA's other front-end work isn't covered by this plan.
- **Runtime:** Python 3.13 on arm64 for all zip-packaged Lambdas (AD-37). The processing Lambda is a
  container image, with a Python 3.13 arm64 base image (Stage 14).

## Repository layout

```text
pyproject.toml                    # dependencies (uv), ruff, pytest settings
uv.lock                           # exact versions of every Python package (uv)
.python-version                   # Python 3.13, used by uv
package.json                      # CDK CLI (aws-cdk) as a pinned dev dependency, run with npx cdk
package-lock.json                 # exact CDK CLI version (npm)
justfile                          # project commands (just): setup, check, deploy, test, scripts
infra/
  app.py                          # CDK app: builds the stacks for one environment (-c env=dev|test|prod)
  access_app.py                   # CDK app for the account-wide Takeoff-access stack (takeoff-admin only)
  domain_app.py                   # CDK app for the account-wide Takeoff-domain stack in us-east-1 (takeoff-admin only, Stage 25)
  cdk.json
  site_keys/                      # <env>.pem: public keys for the site's signed cookies (Stage 8.2)
  takeoff_infra/
    config.py                     # per-environment settings
    access.py                     # IAM managed policies only: Takeoff-cf-exec, Takeoff-boundary, takeoff-devops's policies
    domain.py                     # hosted zones, CAA records and us-east-1 certificates (Stage 25)
    stacks/
      site.py                     # S3 site bucket + CloudFront
      data.py                     # S3 data bucket
      users.py                    # DynamoDB users table: approved addresses, authorised subs (Stage 6)
      auth.py                     # Cognito User Pool, IdPs, app clients, sign-in Lambda (Stage 6)
      api.py                      # HTTP API, JWT authorizer, API Lambda
      processing.py               # processing Lambda, SQS queue, failure-handler Lambda
      monitoring.py               # alarms, SNS topic
lambdas/
  common/                         # shared by the Lambdas: S3 key builders, IDs, status model, and
                                  # (from Stage 18) the caller checks, errors and project store
    users.py                      # users table records and transactions, also used by scripts/ops/ (Stage 6)
  api/                            # API Lambda
  sign_in/                        # sign-in Lambda: Cognito's pre token generation trigger (Stage 6)
  processing/                     # processing Lambda + Dockerfile
  legend/                         # legend-scan Lambda + Dockerfile (Stage 18)
  failure_handler/                # failure-handler Lambda
scripts/
  dev/                            # developer scripts: build, deploy, test and tune the application
  ops/                            # operator scripts: tasks done after the application is deployed
.github/
  actions/deploy-site/            # the action the SPA's pipeline uses to upload a build (Stage 7)
tests/
  conftest.py                     # --env option, stack outputs, test users
  infra/                          # CDK template assertions (no AWS needed)
  unit/                           # Lambda code tests with moto / botocore Stubber (no AWS needed)
  integration/                    # tests against a deployed environment
  fixtures/pdfs/                  # generated test PDFs; samples/ holds the owner's drawings
  fixtures/tessdata/              # OCR language data, downloaded by just get-tessdata (Stage 18)
```

## How testing works

There are three layers of automated tests, all in Python with **pytest**:

| Layer | What it checks | Runs against | Tools |
| --- | --- | --- | --- |
| **Infra** | The synthesised CloudFormation template for each stack and each environment has the right resources and settings (encryption, public access blocks, IAM scope, names). | Nothing deployed | `aws_cdk.assertions` |
| **Unit** | Lambda code logic, including error paths that are hard to cause on purpose in AWS. | Nothing deployed | `pytest`, `moto`, `botocore.stub.Stubber` |
| **Integration** | Each deployed resource really behaves as required. | A deployed environment: `just integration dev` | `boto3`, `requests` |

Rules:

- **Every deployed resource has at least one integration test.** `tests/infra/test_resource_coverage.py`
  synthesises every stack and fails if any resource in the template is missing from
  `tests/resource_coverage.py`. That file maps each resource to the integration test that
  covers it. CDK helper resources (such as the auto-delete custom resource) are mapped to
  their parent resource's test.
- Integration tests read resource names and URLs from the CloudFormation **stack outputs**,
  never from hard-coded values.
- Test users are created by a fixture (`admin_create_user`, named `test-<uuid>@example.com`)
  and deleted after the test session, along with their S3 data and (from Stage 6) their approval and
  records in the users table. The start of the next session does the same for test users, and test
  approvals, that a crashed run left behind more than a day ago.
- Tests sign in through a **test-only app client** with `ADMIN_USER_PASSWORD_AUTH`. That
  client exists in dev and test only.
- `conftest.py` **refuses to run the integration suite with `--env prod`**. Prod has its own
  non-destructive smoke tests (`tests/smoke/`, Stage 24).
- **UK residency (NF-6)** is checked at every stage: an infra test fails if any stack is not
  pinned to `eu-west-2`, or if any template names another region (in an ARN, a replication
  rule or a cross-region reference), apart from the global services allowed by AD-22.
- **Least privilege (AD-17)** is checked at every stage: an infra test fails if any IAM role in
  any `Takeoff-<env>-*` template lacks the `Takeoff-boundary` permissions boundary, or sets an
  explicit name that doesn't start with `Takeoff-` (roles without an explicit name get one
  that starts with the stack name, `Takeoff-<env>-…`).
- Every stage also runs `just check` before deploying: `ruff check`, `pytest tests/infra
  tests/unit`, and `just synth <env>` for each environment.

## Deploying

The SPA is deployed by its own pipeline in GitHub Actions (Stage 7). Everything else is deployed
from a developer machine, as follows.

Every deploy goes through `just deploy <env>` (which runs `scripts/dev/deploy.py`), never a bare
`cdk deploy`. For **prod**, the script first shows the AWS account ID, the IAM user and the
stacks it will deploy, and asks you to type `prod` to continue; any other answer, or no
terminal to answer from, cancels the deploy. `infra/app.py` refuses to build prod stacks unless
the script passes `-c prod_confirmed=yes`, so a mistyped `cdk deploy -c env=prod` fails
instead of deploying. dev and test deploy without a prompt.

Environment deploys use the `takeoff` profile (`takeoff-devops`), which can only assume the CDK
roles; CloudFormation then creates resources with the restricted `Takeoff-cf-exec` policy
(AD-17). **When a stage uses an AWS service or action for the first time**, first add it to
`Takeoff-cf-exec` (and to `Takeoff-boundary` if a Lambda needs it, or to
`Takeoff-devops-scripts` if a script or test needs it) in `infra/takeoff_infra/access.py`, and
deploy that with `just deploy-access`. That command uses the `takeoff-admin` profile and asks
for the same typed confirmation as prod. Changing a policy's contents is enough: the
administrator attached it once, and the attachment stays. Keep the policy names unchanged.
If a change needs a **new** policy (for example because `Takeoff-devops-scripts` reaches IAM's
6,144-character limit), deploy it with `just deploy-access`, then ask the administrator to
attach it (AD-17).

---

## Stage 0: Project set-up and account bootstrap

**Status: complete (2026-11-21).** All the Stage 0 manual / sanity checks pass.

**Goal:** a working toolchain and an AWS account ready for CDK deployments (NF-3, NF-5).

**Development environment (AD-21):** WSL with Debian 13 ("trixie") or later, with the
repository cloned into the Linux filesystem. **Tools needed there:** just, uv, Node.js (LTS),
and AWS CLI v2 2.32.0 or later (for `aws login`), with the `takeoff` and `takeoff-admin`
profiles configured inside WSL. Stage 13 adds Poppler (`poppler-utils`).

**Files**

- `justfile` (AD-20): the project's commands. Recipes run in `sh` in WSL (AD-21); for the
  native Windows fallback they run in PowerShell (`set windows-shell := ["pwsh", "-NoLogo", "-NoProfile", "-Command"]`). Stage 0 recipes:

  | Recipe | Runs |
  | --- | --- |
  | `just` | lists the recipes |
  | `just setup` | `uv sync`, `npm ci` |
  | `just lint` | `uv run ruff check` and `ruff format --check` |
  | `just test` | `uv run pytest tests/infra tests/unit` |
  | `just synth <env>` | `uv run python scripts/dev/deploy.py synth <env>` |
  | `just check` | `lint`, `test`, then `synth` for dev, test and prod |
  | `just deploy <env>` | `uv run python scripts/dev/deploy.py deploy <env>` |
  | `just deploy-access` | `uv run python scripts/dev/deploy.py access` |
  | `just bootstrap <profile>` | `npx cdk bootstrap aws://303770518256/eu-west-2 --profile <profile> --cloudformation-execution-policies arn:aws:iam::303770518256:policy/Takeoff-cf-exec`, run by the administrator with its own profile (AD-17) |
  | `just login [profile]` | `aws login --profile <profile>` (default `takeoff`) |
  | `just integration <env>` | `uv run pytest tests/integration --env <env>` |
  | `just outputs <env>` | `uv run python scripts/dev/stack_outputs.py <env>` |

  Recipes only call the scripts; safety checks such as the prod confirmation stay in
  `deploy.py`. Each later stage adds a recipe for every script it adds (for example
  `just make-test-pdfs`, `just upload-site <env> <build dir>`, `just set-idp-secrets <env> <provider>`,
  `just power-tune`, `just smoke <env>`).

- `pyproject.toml`, `uv.lock` and `.python-version` (AD-18): runtime dependencies `aws-cdk-lib`,
  `constructs`, `boto3`; a `dev` dependency group with `pytest`, `moto`, `requests`, `ruff`.
  Created with `uv init`, `uv python pin 3.13` and `uv add`; `uv sync` sets up `.venv`.
- `package.json` and `package-lock.json` (AD-19): `aws-cdk` (the CDK CLI) as an exact-version
  dev dependency, installed with `npm ci`; nothing else. `.gitignore` excludes
  `node_modules/`, `.venv/` and `infra/cdk.out/`.
- `infra/app.py`: reads `-c env=…`, refuses unknown names, sets stack names to `Takeoff-<env>-<Stack>`.
  For `env=prod` it exits with an error unless `-c prod_confirmed=yes` is set (see
  [Deploying](#deploying)). Stacks are built by a function that the infra tests call directly,
  so the tests don't need this flag.
- `scripts/dev/deploy.py`: `synth <env>` and `deploy <env>` run `npx cdk synth` /
  `npx cdk deploy --all` (`npx.cmd` in the native Windows fallback) for one environment with the `takeoff`
  profile, and stops if the profile's account isn't `303770518256`. `deploy prod` asks for
  typed confirmation first; `synth prod` doesn't (it deploys nothing). Both pass `-c prod_confirmed=yes` for prod.
  `access` deploys `infra/access_app.py` with the `takeoff-admin` profile, after the same typed
  confirmation.
- `infra/takeoff_infra/access.py` and `infra/access_app.py`: the `Takeoff-access` stack (AD-17).
  It uses `LegacyStackSynthesizer`, so `takeoff-admin` deploys it with its own
  credentials, it never goes through the CDK roles, and the template is sent inline (no
  upload to the bootstrap bucket). It can therefore be deployed before the CDK bootstrap,
  which needs `Takeoff-cf-exec`. (`CliCredentialsStackSynthesizer` uploads the template to the
  bootstrap bucket and `BootstraplessSynthesizer` uses the bootstrap roles, so neither works.)
  It contains **only customer managed policies, with no users and no attachments** (no
  `Users`, `Groups` or `Roles` on any policy). The `takeoff-devops` user is created, and its
  policies attached, by hand by the administrator (AD-17), so the policy names must never
  change:
  - `Takeoff-cf-exec`: the CloudFormation execution policy. Services used by the stacks only,
    regional actions only in `eu-west-2` (plus the global services AD-22 allows), `iam:CreateRole` only
    for `Takeoff-*` roles with the `Takeoff-boundary` boundary; denies changes to boundaries
    and to the `Takeoff-*` access policies. Stage 0 starts it with what Stage 2 needs;
    later stages add to it.
  - `Takeoff-boundary`: the permissions boundary for every role the CDK app creates.
  - `Takeoff-devops-cdk`: `sts:AssumeRole` on `cdk-hnb659fds-*` roles only.
  - `Takeoff-devops-scripts`: a scoped policy for scripts and tests (CloudFormation describe
    on `Takeoff-*`; later stages add Cognito test users, S3 on the Take-off buckets,
    CloudFront invalidation, `takeoff/*` secrets, Lambda invoke, SQS read, the IAM policy
    simulator and starting the Power Tuning state machine). Stage 0.1 adds a region limit.
- `infra/cdk.json`: runs the app with `uv run python app.py`, and sets
  `@aws-cdk/core:permissionsBoundary` to `Takeoff-boundary`.
- `infra/takeoff_infra/config.py`: an `EnvConfig` dataclass per environment: account
  (`303770518256`), region, name prefix (`takeoff-dev`), removal policy (dev/test destroy, prod retain), allowed CORS origins,
  whether the test app client is created.
- `tests/conftest.py`: `--env` option, prod guard, stack-output fixture.
- `tests/resource_coverage.py`, `tests/infra/test_resource_coverage.py`.
- `scripts/dev/stack_outputs.py`: prints the outputs of every stack for one environment (used by
  scripts and tests).

**AWS resources**

The **administrator** is a separate IAM user that is managed outside this project (AD-17).
The plan assumes it exists. Every step that creates or changes a user, or attaches a policy
to a user or role, is the administrator's.

In this order:

1. **Administrator, by hand:** create the customer managed policy **`TakeoffAppPlatform`** from
   `infra/policies/TakeoffAppPlatform.json`, and the IAM user **`takeoff-admin`** (console
   password, MFA, `SignInLocalDevelopmentAccess` and `TakeoffAppPlatform` attached). AWS CLI
   profile `takeoff-admin`, signed in with `just login takeoff-admin`. `TakeoffAppPlatform`
   allows exactly step 2: the `Takeoff-access` stack and the `Takeoff-*` managed policies
   (create, read, new versions, tags, delete). It allows **nothing** on users or roles, and no
   policy attachment. Its name is deliberately outside `Takeoff-*`, so `takeoff-admin` can't
   edit its own policy. When a later stage adds a resource type to `Takeoff-access`, the
   administrator first adds its permissions to `TakeoffAppPlatform`
   (`tests/infra/test_admin_policy.py` fails until then).
2. **`takeoff-admin`:** deploy the **`Takeoff-access`** stack (`just deploy-access`): the
   `Takeoff-cf-exec`, `Takeoff-boundary`, `Takeoff-devops-cdk` and `Takeoff-devops-scripts`
   policies, none of them attached.
3. **Administrator, by hand (not part of any stack):** create the IAM user
   **`takeoff-devops`** (console password and MFA), and attach exactly
   `SignInLocalDevelopmentAccess`, `Takeoff-devops-cdk` and `Takeoff-devops-scripts`.
4. **Administrator:** **CDK bootstrap** (`CDKToolkit`) in `eu-west-2` only, once for the
   shared account, with `just bootstrap <administrator profile>` (uses the `Takeoff-cf-exec`
   execution policy). The administrator also runs any later bootstrap upgrade.
5. AWS CLI profile **`takeoff`** (region `eu-west-2`) for `takeoff-devops`, signed in with
   `just login`. It is used for every deploy, script and test from here on (AD-16).

**Automated tests**

- Unit: `config.py` gives three environments with different name prefixes, all in account
  `303770518256` and `eu-west-2`; prod retains data;
  only dev and test enable the test app client; unknown environment names are rejected.
- Unit: `app.py` exits with an error for `env=prod` without `prod_confirmed=yes`, and builds
  dev and test without it. `deploy.py deploy prod` cancels on any answer other than `prod`
  and when there is no terminal, and never prompts for dev, test or `synth prod`.
- Infra (`tests/infra/test_access.py`): `Takeoff-cf-exec` has no `"Action": "*"` and no
  `iam:*`; `iam:CreateRole` requires the `Takeoff-boundary` boundary and a `Takeoff-*` name;
  boundary changes and edits to the access policies are denied; regional actions are limited
  to `eu-west-2`. The `takeoff-devops` policies have no `AdministratorAccess`, no IAM write
  actions, and `sts:AssumeRole` only on `cdk-hnb659fds-*`. The `Takeoff-access` template
  contains only `AWS::IAM::ManagedPolicy` resources, none with `Users`, `Groups` or `Roles`.
  `cdk.json` sets the permissions boundary.
- Infra (`tests/infra/test_admin_policy.py`): `TakeoffAppPlatform` is valid and within IAM's
  size limit; it allows no action on `user/*`, `role/*` or `group/*` resources, and none of
  `iam:Attach*Policy`, `iam:Detach*Policy`, `iam:Put*Policy`, `iam:Delete*Policy` (apart from
  `iam:DeletePolicy` itself), `iam:*PermissionsBoundary`, `iam:CreateUser`, `iam:CreateRole`,
  `iam:*LoginProfile`, `iam:*AccessKey` or `iam:*MFADevice`; its name is outside the
  `Takeoff-*` pattern it may edit; it covers every resource type in the `Takeoff-access`
  template.
- Integration: the `CDKToolkit` stack exists in `eu-west-2` and is `CREATE_COMPLETE` or
  `UPDATE_COMPLETE`, and its CloudFormation execution role has `Takeoff-cf-exec`, not
  `AdministratorAccess`.
- Integration (`tests/integration/test_access.py`, run as `takeoff-devops`): `takeoff-devops`
  has exactly `SignInLocalDevelopmentAccess`, `Takeoff-devops-cdk` and `Takeoff-devops-scripts`
  attached and no inline policies (this checks the administrator's manual step;
  `Takeoff-devops-scripts` allows `iam:ListAttachedUserPolicies` and `iam:ListUserPolicies` on
  its own user only). The IAM policy simulator denies `takeoff-devops` `iam:CreateUser`, `iam:AttachUserPolicy` and
  `iam:CreateRole`, and denies `Takeoff-cf-exec` creating a role without the boundary or
  with a non-`Takeoff-*` name.

**Manual / sanity checks**

- `just` lists the recipes; `just setup` runs cleanly; `npx cdk --version` prints the version
  in `package-lock.json`.
- The CDK CLI accepts `aws login` credentials: `just deploy-access` succeeds with the
  `takeoff-admin` profile. If it doesn't, upgrade `aws-cdk`, or have `deploy.py` pass the
  credentials from `aws configure export-credentials --profile <profile> --format env`.
- As `takeoff-admin`, `aws iam create-user --user-name takeoff-x` and
  `aws iam attach-user-policy` (on any user) are denied.
- `aws login --profile takeoff` succeeds, and `aws sts get-caller-identity --profile takeoff`
  shows account `303770518256` and the IAM user `takeoff-devops`.
- `takeoff-admin` and `takeoff-devops` both have MFA and no access keys. `takeoff-admin` has
  only `SignInLocalDevelopmentAccess` and `TakeoffAppPlatform` attached (no `Takeoff-*`
  policy).
- As `takeoff-devops`, `aws iam list-users --profile takeoff` is denied (it has no IAM admin
  rights).
- `just check` runs cleanly (no stacks yet).
- From `infra/` (where `cdk.json` is), `npx cdk synth -c env=prod` (without the script) fails
  with the prod-confirmation error.

---

## Stage 0.1: Region limit on the scripts policy

**Status: complete (2026-11-21).** All the Stage 0.1 automated tests and manual / sanity checks
pass.

**Goal:** scripts and tests run as `takeoff-devops` can't create or reach resources outside
`eu-west-2` (NF-6, AD-15, AD-17). This comes before any stage adds permissions to
`Takeoff-devops-scripts`.

**Python files**

- `infra/takeoff_infra/access.py`: `Takeoff-devops-scripts` ends with a statement that denies
  every action when `aws:RequestedRegion` is not `eu-west-2` (`StringNotEquals`, on
  `NotAction`), except a short, named list of global actions: IAM reads and the policy
  simulator, CloudFront invalidation, STS, and the sign-in actions `aws login` uses. A deny
  in any of the user's policies applies to all of them, so this also covers
  `SignInLocalDevelopmentAccess` and `Takeoff-devops-cdk`.

**AWS resources:** a new version of `Takeoff-devops-scripts`, deployed by `takeoff-admin` with
`just deploy-access`. The policy name is unchanged, so the administrator has nothing to attach.

**Automated tests**

- Infra (`tests/infra/test_access.py`): `Takeoff-devops-scripts` has the region deny; every
  action it exempts is non-regional and either read-only or CloudFront invalidation; no
  `Allow` statement names a region other than `eu-west-2` in a resource ARN.
- Integration (`tests/integration/test_access.py`, run as `takeoff-devops`): with the context
  key `aws:RequestedRegion` set to `us-east-1`, the IAM policy simulator denies
  `takeoff-devops` a sample of the actions its scripts policy allows (for example
  `s3:PutObject` and `s3:GetObject` on a Take-off bucket, `cloudformation:DescribeStacks`,
  `lambda:InvokeFunction`, `secretsmanager:GetSecretValue`), and allows the same actions with
  `eu-west-2`. Each later stage adds the new regional actions it gives the scripts policy to
  this sample.

**Manual / sanity checks**

- `just login` still works, and `aws sts get-caller-identity --profile takeoff` still shows
  `takeoff-devops`.
- `aws cloudformation describe-stacks --stack-name CDKToolkit --profile takeoff --region us-east-1`
  is denied with an explicit deny from `Takeoff-devops-scripts`; the same command with
  `--region eu-west-2` returns the `CDKToolkit` stack. (Without `--stack-name` both are
  denied, because the scripts policy only allows `DescribeStacks` on named stacks.)
- `just check` and the Stage 0 integration tests still pass.

---

## Stage 1: API skeleton

**Status: complete (2026-11-23).** Deployed to dev (`take-off-backend` commit `588724b`); all
the Stage 1 automated tests and manual / sanity checks pass.

**Goal:** a working, unauthenticated API (AD-2), so the API plumbing can be deployed and tested
on its own before anything depends on it. It returns no user data until authentication is
added in Stage 5, and has no data bucket access until Stage 3.

The later stages fill in what this stage can't have yet: Stage 2 adds CORS for the site origin
and `apiOrigin` in `config.json`, Stage 3 gives the Lambda access to the data bucket, and Stage 5
adds the JWT authorizer.

**Site stack switched off (done before this stage).** The SPA hosting code (Stage 2) is
written, but AWS blocks CloudFront until the account is verified, and the first deploy of
`Takeoff-dev-Site` failed and rolled back (it is left in `ROLLBACK_COMPLETE` with no
resources; `stack_outputs.py` ignores it). `SITE_ENABLED = False` in
`infra/takeoff_infra/config.py` (copied in `scripts/dev/upload_site.py`, with a unit test
that keeps the two in step) means:

- `build_stacks` leaves the Site stack out by default, so `just synth` and `just deploy` never
  touch CloudFront;
- `tests/helpers.py` still builds it (`include_site=True`), so its infra, guardrail and
  resource coverage tests keep running in `just test`;
- `tests/integration/test_site.py` is skipped, and `just upload-site` exits with a message.

Stage 2 switches it back on.

**Lambda packaging (AD-23).** The Lambda is a zip asset built by CDK *local bundling*
with uv, with no Docker: the Lambda's packages are exported from `uv.lock` and installed for
Linux arm64 (`uv pip install --target … --python-platform aarch64-manylinux_2_28
--python-version 3.13 --only-binary :all:`), and the contents of `lambdas/` are copied next to
them. boto3 is not bundled; the Lambda runtime provides it. The processing Lambda (Stage 14)
is a container image and is packaged differently.

**Python files**

- `pyproject.toml`: a `lambda` dependency group (`aws-lambda-powertools`), included in
  `[tool.uv] default-groups` so `uv sync` installs it for the unit tests; `lambdas` added to
  pytest's `pythonpath` and `api` and `common` to ruff's `known-first-party` (inside the zip,
  `lambdas/` is the root, so the code imports `api.…` and, from Stage 3, `common.…`).
- `infra/takeoff_infra/bundling.py`: the local bundling (`ILocalBundling`) described above.
  It fails the synth if uv is missing rather than falling back to Docker. The asset uses a
  custom hash computed from the contents of `lambdas/` and `uv.lock`, so a change to the
  locked packages alone still deploys a new zip, and the hash can be checked without running
  the bundling.
- `infra/takeoff_infra/stacks/api.py`:
  - an HTTP API with no authorizer and no CORS, and a single **`$default` route** that sends
    every request to the Lambda, so unknown paths get the Lambda's 404 in the shared error
    shape, not API Gateway's own `{"message":"Not Found"}`;
  - the `$default` stage with throttling of **2 requests per second steady and 10 burst**
    (AD-24) and access logging to an access log group;
  - the API Lambda (Python 3.13, arm64, 512 MB, handler `api.handler.handler`, code from
    `bundling.py`) with no data bucket access, and an explicit log group (so it is part of
    the stack, not created by Lambda on first run);
  - both log groups with the DN-16 default retention (30 days in dev and test, 1 year in
    prod) and the environment's removal policy. Neither log group sets a name, so
    CloudFormation names them after the stack (`Takeoff-<env>-Api-…`), which is what the
    `Takeoff-*` log-group permissions below expect; a name such as `/aws/lambda/…` or
    `/aws/apigateway/…` would fall outside them;
  - outputs `ApiOrigin` (built as `ApiUrl`, with a trailing slash; Stage 5 renames it and removes the
    slash) and `AccessLogGroupName`.
- `infra/takeoff_infra/environment.py`: `build_stacks` adds the Api stack
  (`Takeoff-<env>-Api`).
- `infra/takeoff_infra/access.py`:
  - `Takeoff-cf-exec`: `apigateway:*` on `arn:aws:apigateway:eu-west-2::/apis`,
    `/apis/*` and `/tags/*`; and the actions API Gateway needs to turn on access logging,
    which only work with `Resource: "*"`: `logs:CreateLogDelivery`, `logs:GetLogDelivery`,
    `logs:UpdateLogDelivery`, `logs:DeleteLogDelivery`, `logs:ListLogDeliveries`,
    `logs:PutResourcePolicy`, `logs:DescribeResourcePolicies` and `logs:DescribeLogGroups`
    (all in `eu-west-2`). Lambda, log groups and `iam:PassRole` to Lambda are already
    allowed.
  - `Takeoff-devops-scripts`: `logs:FilterLogEvents` on the `Takeoff-*` API access log
    groups (for the integration test) and `cloudformation:DescribeStackEvents` on
    `Takeoff-*` stacks (to see why a deploy failed). Both actions are added to
    `REGIONAL_ACTION_EXAMPLES` in `tests/integration/test_access.py`.
- `lambdas/api/__init__.py`, `lambdas/api/handler.py`: entry point using AWS Lambda
  Powertools' `APIGatewayHttpResolver`, with structured logging.
- `lambdas/api/errors.py`: error responses in one consistent JSON shape, including the
  resolver's not-found handler.
- `lambdas/api/projects.py`: `GET /v1/projects`, which returns an empty list at this stage.
- `tests/helpers.py`: builds the test app with the `aws:cdk:bundling-stacks` context set to
  `[]`, so the infra tests don't run the bundling.
- `tests/resource_coverage.py`: maps every Api stack resource (API, stage, route,
  integration, Lambda permission, function, role, the role's default policy if CDK adds one,
  both log groups) to its test in `tests/integration/test_api.py`.

**AWS resources**

In this order:

1. `just setup` (installs the new `lambda` dependency group), then `just check`.
2. `takeoff-admin`: `just deploy-access`, which deploys new versions of `Takeoff-cf-exec` and
   `Takeoff-devops-scripts` (names unchanged, so the administrator has nothing to attach).
3. `takeoff-devops`: `just deploy dev` creates the API Gateway HTTP API, its `$default` route,
   integration and stage, the access log group, the API Lambda, its execution role and log
   group, and the permission that lets API Gateway invoke it.
4. `just integration dev`.

**Automated tests**

- Infra (`tests/infra/test_api.py`): the function is Python 3.13, arm64, 512 MB; the only
  route is `$default` and it integrates with the function; the stage throttles at 2 rps and
  10 burst and has access logging on; both log groups have the expected retention per
  environment; the Lambda role has no S3 access; there is no authorizer and no CORS yet.
- Infra (`tests/infra/test_access.py`): the new `Takeoff-cf-exec` statements are limited to
  `eu-west-2`; `Takeoff-devops-scripts` can filter only `Takeoff-*` log groups.
- Unit (`tests/unit/test_bundling.py`): the bundling installs only the `lambda` group, for
  `aarch64-manylinux_2_28`, Python 3.13 and binary packages only, and copies `lambdas/`; the
  custom asset hash changes when `uv.lock` or a file in `lambdas/` changes (computed
  directly, without running the bundling).
- Unit (`tests/unit/test_api_handler.py`): `GET /v1/projects` returns `{"projects": []}`; an
  unknown route returns 404 in the shared error shape.
- Integration (`tests/integration/test_api.py`), sending requests one at a time to stay
  within the throttling limits:
  - `GET /v1/projects` returns 200 and `{"projects": []}` (this also shows the bundled
    packages import on Lambda).
  - An unknown route returns 404 in the shared error shape.
  - A request appears in the access log group (polled for up to a minute, because logs
    arrive late).
- Integration (`tests/integration/test_access.py`): `logs:FilterLogEvents` and
  `cloudformation:DescribeStackEvents` are allowed for `takeoff-devops` in `eu-west-2` and
  denied in `us-east-1`.

**Manual / sanity checks**

- `curl $ApiOrigin/v1/projects` returns `{"projects": []}`.

---

## Stage 2: SPA hosting

**Goal:** HR-1, HR-2.

**Status: complete (2026-11-23).** Deployed to dev (`take-off-backend` commits `732bed9`,
`6e9b5f9` and `6c46c09`); all the Stage 2 automated tests and manual / sanity checks pass.
The `SITE_ENABLED` switch described in Stage 1 has been removed: the Site stack is always
built and deployed.

**Python files**

- `infra/takeoff_infra/stacks/site.py`:
  - a private, encrypted site bucket (`takeoff-<env>-site-<account>`) with all public access
    blocked, and a bucket policy that denies non-TLS requests and allows reads only by the
    distribution;
  - `auto_delete_objects` in dev and test, so the stack can be destroyed while the bucket has
    files in it (prod retains the bucket);
  - a CloudFront distribution with Origin Access Control, HTTP redirected to HTTPS,
    `index.html` as the default root object, and 403/404 mapped to `/index.html` with
    status 200;
  - outputs `SiteBucketName`, `DistributionId`, `SiteUrl`.
- `infra/takeoff_infra/environment.py`: `build_stacks` adds the Site stack
  (`Takeoff-<env>-Site`).
- `scripts/dev/upload_site.py`: uploads a build folder (a SvelteKit build, or
  `site_placeholder/`) to the site bucket, with a long cache for hashed assets and no cache
  for `index.html` and `config.json`; deletes files that are no longer in the build, except
  old files under `_app/immutable/` (a browser with the previous `index.html` still open may
  load them, and they never change); writes
  `config.json` with the settings that exist so far (in Stage 2 `environment`, the environment
  name, and `apiOrigin`, from the Api stack's `ApiOrigin` output (built as
  `apiUrl`; Stage 5 renames it);
  Stage 4 adds the Cognito details);
  and invalidates CloudFront.
- `infra/takeoff_infra/stacks/api.py`: adds CORS on the HTTP API for the site origin (and
  `http://localhost:5173` in dev only), and an `OPTIONS /{proxy+}` route to the same Lambda.
  API Gateway answers preflights itself only when no route matches, so without this route
  they would match `$default` and get the Lambda's 404. The Lambda returns an empty 204 for
  any `OPTIONS` request, and API Gateway adds the CORS headers for allowed origins only.
- `justfile`: `just upload-site <env> <build dir>` runs `upload_site.py`.
- `site_placeholder/index.html`: a placeholder page used until the real SPA is deployed (Stage 7).
- `infra/takeoff_infra/access.py`: `Takeoff-devops-scripts` gets what `upload_site.py` needs:
  `s3:ListBucket` on the site buckets (`arn:aws:s3:::takeoff-*-site-*`), `s3:PutObject` and
  `s3:DeleteObject` on their objects, and `cloudfront:CreateInvalidation` and
  `cloudfront:GetInvalidation` on `arn:aws:cloudfront::303770518256:distribution/*`. The
  CloudFront actions are already exempt from the region deny (Stage 0.1); the S3 actions are
  added to `REGIONAL_ACTION_EXAMPLES` in `tests/integration/test_access.py`.
- `tests/resource_coverage.py`: maps every Site stack resource (bucket, bucket policy,
  distribution, Origin Access Control) to its test in `tests/integration/test_site.py`. The
  auto-delete custom resource, its Lambda and its role map to the bucket's test.
- `tests/infra/test_site.py`, `tests/unit/test_upload_site.py` and
  `tests/integration/test_site.py`: the tests below.

**AWS resources**

In this order:

1. `takeoff-admin`: `just deploy-access`, which deploys a new version of
   `Takeoff-devops-scripts`. The policy name is unchanged, so the administrator has nothing to
   attach.
2. `takeoff-devops`: `just deploy dev` creates the S3 site bucket (`eu-west-2`), its bucket
   policy, the CloudFront distribution, the Origin Access Control, and (dev and test only) the
   auto-delete custom resource with its Lambda and role, and adds CORS to the HTTP API.
3. `just upload-site dev site_placeholder` puts the placeholder page and `config.json` in the
   bucket.
4. `just integration dev`.

CloudFront is a global service: it serves and caches the public SPA files at edge locations,
some outside the UK, which AD-22 allows. API calls and file transfers go straight to
`eu-west-2`. The distribution has no CloudFront Functions or Lambda@Edge (no compute outside
`eu-west-2`).

**Automated tests**

- Infra (`tests/infra/test_site.py`): the bucket blocks public access, is encrypted, and denies
  non-TLS requests; its policy allows reads only by the distribution's service principal;
  auto-delete is on in dev and test and off in prod, where the bucket is retained; the
  distribution redirects HTTP to HTTPS, has `index.html` as its default root object, and maps
  403 and 404 to `/index.html` with status 200.
- Infra (`tests/infra/test_access.py`): `Takeoff-devops-scripts` allows S3 writes only on the
  site buckets, and only the two CloudFront invalidation actions.
- Unit (`tests/unit/test_upload_site.py`, with moto): hashed assets get a long cache;
  `index.html` and `config.json` get no cache; `config.json` holds `environment` (the
  environment name) and `apiOrigin` (from the Api stack's `ApiOrigin` output);
  files that are no longer in the build are deleted, apart from old files under
  `_app/immutable/`, which are kept.
- Integration (`tests/integration/test_access.py`): the new S3 actions are allowed for
  `takeoff-devops` in `eu-west-2` and denied in `us-east-1` (the Stage 0.1 region test, with
  the new `REGIONAL_ACTION_EXAMPLES` entries).
- Integration (`tests/integration/test_site.py`):
  - `GET SiteUrl/` returns 200 with an HTML page. (The test checks the response, not the
    placeholder's text, so it still passes once a real SPA build is uploaded.)
  - `GET SiteUrl/some/deep/link` returns 200 and the same page (SPA fallback).
  - `GET SiteUrl/config.json` returns 200, valid JSON and a no-cache `Cache-Control` header.
  - `http://` is redirected to `https://`.
  - A direct request to the bucket's S3 URL is denied (403).
- Infra (`tests/infra/test_api.py`): the API's CORS origins differ by environment.
- Integration (`tests/integration/test_api.py`): a CORS preflight from the site origin
  succeeds; one from another origin gets no `Access-Control-Allow-Origin` header.

**Manual / sanity checks**

- Open the site URL in a browser; refresh on a deep link.

---

## Stage 3: Data bucket

**Goal:** durable, encrypted, versioned storage (DA-1, NF-1, AD-3, AD-12).

**Status: complete (2026-11-24).** Deployed to dev (`take-off-backend` commit `40a8758`); all
the Stage 3 automated tests and manual / sanity checks pass.

**IDs:** project and file IDs are ULIDs generated with `python-ulid` (AD-25, which resolved
DN-5).

**Python files**

- `infra/takeoff_infra/stacks/data.py`: the `Takeoff-<env>-Data` stack.
  - `data_bucket_name(config)` returns `takeoff-<env>-data-<account>`. `api.py` uses it too,
    so the Api stack refers to the bucket by name, with no CloudFormation export between
    the Data and Api stacks.
  - The data bucket: SSE-S3 encryption, versioning, all public access blocked,
    `BUCKET_OWNER_ENFORCED` object ownership (ACLs off), and a bucket policy that denies
    non-TLS requests (`enforce_ssl`). It has the environment's removal policy, and
    `auto_delete_objects` in dev and test (it deletes every object version, so the stack can
    be destroyed while the bucket has files in it). Prod retains the bucket.
  - One lifecycle rule on the whole bucket (AD-12): noncurrent versions expire 30 days after
    they are replaced or deleted. Delete markers whose versions have all expired are removed
    (`expired_object_delete_marker`), so a deleted project leaves nothing behind. Incomplete
    multipart uploads are aborted after 1 day.
  - CORS for presigned POST and GET: origins are the site origin (from the Site stack, as for
    the API in Stage 2) plus the environment's `cors_origins` (`http://localhost:5173` in dev
    only); methods `GET` and `POST`; headers `*`; max age 1 hour.
  - Output `DataBucketName`.
- `infra/takeoff_infra/environment.py`: `build_stacks` adds the Data stack after Site (it
  takes the site origin) and before Api, and makes Api depend on Data, so the bucket exists
  before the Lambda that uses it is deployed.
- `infra/takeoff_infra/stacks/api.py`: imports the bucket with
  `s3.Bucket.from_bucket_name(…, data_bucket_name(config))`, sets the Lambda environment
  variable `DATA_BUCKET` to its name, and adds policy statements to the Lambda role directly
  with `function.add_to_role_policy(iam.PolicyStatement(…))`, not with the bucket's
  `grant_*` helpers (`grant_read_write` and `grant_delete` add `s3:GetObject*`,
  `s3:GetBucket*`, `s3:List*`, `s3:Abort*`, `s3:DeleteObject*` and more). The role gets
  exactly:
  - `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on
    `arn:aws:s3:::takeoff-<env>-data-<account>/users/*`;
  - `s3:ListBucket` on `arn:aws:s3:::takeoff-<env>-data-<account>`, with the condition
    `StringLike s3:prefix users/*`.

  `ListBucket` is a bucket-level action, so it can't be limited to `users/*` by resource;
  the condition does that. Stage 9 needs it to list a project folder, and S3 only returns
  `NoSuchKey` (not 403) for a missing `projects.json` when the caller may list the bucket.
  Stage 9's integration tests confirm that a new user's `GET /v1/projects` gets an empty
  list; if the prefix condition stops S3 returning `NoSuchKey`, Stage 9 drops the condition
  (see "Check from Stage 3" in Stage 9).
  Update the module docstring (it says the Lambda has no data bucket access).
- `lambdas/common/__init__.py`, `lambdas/common/ids.py`: `new_id()` returns a new ULID
  string; `is_valid_id(value)` accepts only 26-character Crockford base32 ULIDs (upper case)
  whose first character is `0`–`7` (the timestamp is 48 bits, so a higher first character
  overflows it and `python-ulid` rejects it).
- `lambdas/common/keys.py`: one builder for every S3 key in `data-design.md`:
  `user_prefix(sub)`, `projects_json(sub)`, `project_prefix(sub, project_id)`,
  `pdf_key(sub, project_id, file_id)`, `status_key(sub, project_id, file_id)`,
  `image_key(sub, project_id, file_id, page)` and `data_key(sub, project_id, name)`. Each
  one checks its arguments and raises `ValueError` for anything else:
  - `sub`: a lower-case UUID (Cognito's format);
  - `project_id`, `file_id`: valid ULIDs (`ids.is_valid_id`);
  - `page`: an integer from 1 to 20 (DA-6);
  - `name`: 1–64 characters of `a-z`, `0-9` and `-` (without `.json`, which the builder
    adds). DN-11 may change this rule in Stage 11.
- `pyproject.toml`: `python-ulid` added to the `lambda` dependency group (so it is bundled
  with the Lambda), and `uv.lock` updated.
- `infra/takeoff_infra/access.py`: `Takeoff-devops-scripts` gets, on the data buckets
  (`arn:aws:s3:::takeoff-*-data-*`, a new `DATA_BUCKETS` constant like `SITE_BUCKETS`):
  - on the bucket, for the integration tests' checks: `s3:GetBucketVersioning`,
    `s3:GetEncryptionConfiguration`, `s3:GetBucketPublicAccessBlock`,
    `s3:GetLifecycleConfiguration`, `s3:GetBucketCORS`, `s3:GetBucketLocation`,
    `s3:GetReplicationConfiguration` and `s3:ListBucketVersions`;
  - on its objects: `s3:PutObject`, `s3:DeleteObject` and `s3:DeleteObjectVersion`. The
    plain-HTTP and versioning tests write their own keys and delete every version of them
    afterwards, and from Stage 4 the test-user
    fixture deletes each test user's `users/{sub}/` data, every version included.

  The regional actions are added to `REGIONAL_ACTION_EXAMPLES` in
  `tests/integration/test_access.py`. `Takeoff-cf-exec` and `Takeoff-boundary` already allow
  `s3:*` on `takeoff-*` buckets in `eu-west-2`, so they don't change. The `Takeoff-access`
  template gains no new resource type, so the administrator doesn't change
  `TakeoffAppPlatform` (`tests/infra/test_admin_policy.py` still passes).
- `tests/resource_coverage.py`: a `Data` entry, each resource mapped to a test in
  `tests/integration/test_data_bucket.py`:
  - the bucket (`DataBucket/Resource`) to `test_writing_twice_keeps_two_versions`;
  - its policy (`DataBucket/Policy/Resource`) to `test_plain_http_request_refused` (the
    policy's TLS rule is what refuses it);
  - in dev and test, the auto-delete helpers to the bucket's test, as in the Site stack: the
    custom resource (`DataBucket/AutoDeleteObjectsCustomResource/Default`) and the
    provider's role and Lambda (`Custom::S3AutoDeleteObjectsCustomResourceProvider/Role` and
    `/Handler`). The provider is created once per stack, so the Data stack has its own.

  The
  `Api` entry gains `ApiFunction/ServiceRole/DefaultPolicy/Resource` (the Lambda's new S3
  policy), mapped to `test_api.py::test_list_projects_returns_empty_list` for now: no route
  uses S3 until Stage 9. Stage 9 remaps it to a test that reads and writes `projects.json`.
- `tests/infra/test_data.py`, `tests/unit/test_ids.py`, `tests/unit/test_keys.py`,
  `tests/integration/test_data_bucket.py`: the tests below. In `tests/infra/test_api.py`,
  `test_lambda_role_has_no_s3_access` (Stage 1) is replaced by the S3 scope test below. In
  `tests/infra/test_access.py`, `test_devops_scripts_writes_only_site_files_and_invalidations`
  (Stage 2) is replaced by the two S3 tests below.

**AWS resources**

In this order:

1. `just setup` (installs `python-ulid`), then `just check`.
2. `takeoff-admin`: `just deploy-access`, which deploys a new version of
   `Takeoff-devops-scripts`. The policy name is unchanged, so the administrator has nothing to
   attach.
3. `takeoff-devops`: `just deploy dev` creates the `Takeoff-dev-Data` stack: the S3 data
   bucket (`takeoff-dev-data-303770518256`, `eu-west-2`) with its bucket policy, lifecycle
   rule and CORS rules, and the auto-delete custom resource. It then updates the API Lambda's
   role policy and environment.
4. `just integration dev`.

**Automated tests**

- Infra (`tests/infra/test_data.py`): the bucket is named `takeoff-<env>-data-<account>`; it
  is SSE-S3 encrypted and versioned, blocks all public access, has ACLs off, and its policy
  denies requests without TLS; the lifecycle rule expires noncurrent versions after 30 days,
  removes expired delete markers and aborts incomplete multipart uploads after 1 day; CORS
  allows only `GET` and `POST`, from the site origin in every environment and
  `http://localhost:5173` in dev only; auto-delete is on in dev and test and off in prod,
  where the bucket is retained; the stack outputs `DataBucketName`.
- Infra (`tests/infra/test_api.py`): the Lambda has `DATA_BUCKET` set to this environment's
  bucket name; its role's only S3 permissions are the object actions on
  `<this env's bucket>/users/*` and `s3:ListBucket` on this environment's bucket with the
  `users/*` prefix condition (no `*` resource, no other environment's bucket); the Api stack
  depends on the Data stack and imports no export from it.
- Infra (`tests/infra/test_access.py`), replacing
  `test_devops_scripts_writes_only_site_files_and_invalidations`:
  - `test_devops_scripts_s3_only_on_site_and_data_buckets`: every S3 statement in
    `Takeoff-devops-scripts` names only site resources (`arn:aws:s3:::takeoff-*-site-*`
    and `/*`) or data resources (`arn:aws:s3:::takeoff-*-data-*` and `/*`), never both
    and never anything else. Site statements allow only `s3:ListBucket`, `s3:PutObject` and
    `s3:DeleteObject`. Data bucket statements allow only the bucket actions listed above
    (`s3:GetBucketVersioning`, `s3:GetEncryptionConfiguration`,
    `s3:GetBucketPublicAccessBlock`, `s3:GetLifecycleConfiguration`, `s3:GetBucketCORS`,
    `s3:GetBucketLocation`, `s3:GetReplicationConfiguration`, `s3:ListBucketVersions`) on
    the bucket ARN, and `s3:PutObject`, `s3:DeleteObject` and `s3:DeleteObjectVersion` on
    `/*`. Every S3 statement is limited to `eu-west-2`.
  - `test_devops_scripts_cloudfront_only_invalidations`: CloudFront statements allow only
    `cloudfront:CreateInvalidation` and `cloudfront:GetInvalidation`, on
    `arn:aws:cloudfront::303770518256:distribution/*` (unchanged from the old test).
- Unit (`tests/unit/test_ids.py`):
  - `new_id()` gives valid ULIDs that sort in creation order. The test sleeps 2 ms between
    calls (`time.sleep(0.002)`), so each ULID has a different millisecond timestamp:
    `python-ulid` IDs made in the same millisecond are in random order.
  - `is_valid_id` rejects wrong lengths, lower case, a first character above `7`, characters
    outside Crockford base32, `/`, `..` and the empty string.
- Unit (`tests/unit/test_keys.py`): each builder produces exactly the key in
  `data-design.md`; each rejects a `sub`, ID, page number or data name that breaks its rule,
  including values containing `/`, `..`, whitespace or `%`.
- Integration (`tests/integration/test_access.py`): the new S3 actions are allowed for
  `takeoff-devops` in `eu-west-2` and denied in `us-east-1` (the new
  `REGIONAL_ACTION_EXAMPLES` entries).
- Integration (`tests/integration/test_data_bucket.py`), with the bucket name from the
  `DataBucketName` output:
  - `get_bucket_versioning`, `get_bucket_encryption`, `get_public_access_block`,
    `get_bucket_lifecycle_configuration` and `get_bucket_cors` match the design.
  - `test_plain_http_request_refused`: a `PutObject` over plain HTTP (an S3 client with
    `use_ssl=False`) is refused with 403, and the same request over HTTPS succeeds, so the
    refusal comes from the TLS rule, not a missing permission. The test uses its own key
    (`integration-tests/<uuid>.txt`) and, in a `finally` block, deletes every version of it
    (`list_object_versions` then `delete_object` with each `VersionId`), so nothing is left
    even if an assertion fails.
  - `test_writing_twice_keeps_two_versions`: writing an object twice keeps two versions
    (`list_object_versions`). The test uses its own key outside `users/`
    (`integration-tests/<uuid>.txt`) and, in a `finally` block, deletes every version of it
    (`list_object_versions` then `delete_object` with each `VersionId`), so nothing is left
    even if an assertion fails.
  - `get_bucket_location` is `eu-west-2`, and `get_bucket_replication` fails with
    `ReplicationConfigurationNotFoundError` (NF-6).

**Manual / sanity checks**

- **Administrator:** in the S3 console, the data bucket shows "Bucket and objects not
  public". (`takeoff-devops` can't do this: the console needs `s3:ListAllMyBuckets`,
  `s3:GetBucketPolicyStatus` and other permissions it doesn't have.)
- `curl $ApiOrigin/v1/projects` still returns `{"projects": []}`: the API still works after
  the Lambda's bundle and role changed. Nothing in `lambdas/api/` imports `common` or
  `ulid` yet, so this doesn't show they load on Lambda; Stage 9 is the first stage that
  runs them there.

---

## Stage 4: Authentication (Cognito, email accounts)

**Status: complete (2026-11-29).** Deployed to dev (`take-off-backend` commit `ab2d50d`); all the Stage 4
automated tests and manual / sanity checks pass.

**Goal:** AU-1, AU-4, AU-5 and AU-6 (AD-5), with the pool settings in AD-26 to AD-28, AD-30 and
AD-31. Sign-in has three providers, each set up, deployed and tested on its own:

| Stage | Provider | Requirement | Set-up outside AWS |
| --- | --- | --- | --- |
| 4 | Cognito, with the user's email address and a password | AU-4 | None |
| 4.1 | Google | AU-2 | Google Cloud project and OAuth client |
| 4.2 | Facebook | AU-3 | Meta app and test app |

Stages 4.1 and 4.2 update the User Pool and the SPA app client in place. They don't replace them,
so users created in Stage 4 are kept.

Stages 4, 4.1 and 4.2 create the sign-in service only: the API stays unauthenticated until
Stage 5, and AU-1 (nothing but the sign-in page without signing in) is enforced by the SPA. The
placeholder page gets a minimal sign-in and sign-out so the browser checks below can be done
before the real SPA can sign users in (Stage 8).

These stages decide who a user **is** (authentication). Anyone can sign up and sign in. Who may
**use** Take-off (authorisation) is decided separately, in Stage 6.

**Setting up email sign-in.** There is nothing to register and no secret to store: Cognito
holds the accounts and sends the emails, and all its settings are in
`infra/takeoff_infra/stacks/auth.py`. It works as follows:

1. The user chooses *Sign up* on the managed login page and enters an email address and a
   password (AD-28).
2. Cognito emails a verification code, from `no-reply@verificationemail.com` (AD-27). Entering
   it confirms the account and marks the address as verified.
3. The user signs in with the email address and password. *Forgot password* emails a reset code.

The same set-up applies to test and prod (Stage 24); Stage 25 changes the sender to SES (AD-27).

**Python files**

- `infra/takeoff_infra/stacks/auth.py`: the `Takeoff-<env>-Auth` stack.
  - **User Pool**, with the environment's removal policy (`RETAIN` in prod) and deletion
    protection on in prod (a pool can't be restored from a backup, DN-17), tagged
    `takeoff:env=<env>` (used by the IAM deny below). Settings:
    - **Feature plan** Essentials (`feature_plan=FeaturePlan.ESSENTIALS`) (AD-26).
    - **Self sign-up on** (`self_sign_up_enabled=True`; CDK's default is off, which would
      break AU-4), with email addresses auto-verified (`auto_verify=AutoVerifiedAttrs(email=True)`).
    - **Email** from Cognito's default sender (`UserPoolEmail.with_cognito()`) in every
      environment until Stage 25 (AD-27). Email addresses are verified with a **code**
      (`VerificationEmailStyle.CODE`), and password reset is by email only
      (`AccountRecovery.EMAIL_ONLY`). The default sender allows about 50 emails a day for the
      whole account, so manual sign-up tests should use only a few addresses.
    - **Passwords** at least 12 characters, with upper case, lower case, digits and symbols
      all *not* required, and the last 5 passwords can't be reused
      (`password_history_size=5`); temporary passwords last the default 7 days (AD-28).
    - **MFA** off (`Mfa.OFF`) (AD-28). With MFA off and no phone sign-in, CDK creates no SMS
      role, so the stack has **no IAM role**.
    - **Sign-in name and attributes** (AD-30; these can't be changed once the pool exists):
      email is the username (`sign_in_aliases=SignInAliases(email=True)`), sign-in ignores
      case (`sign_in_case_sensitive=False`), and no standard attribute is required: `email`
      is optional and mutable (`StandardAttribute(required=False, mutable=True)`).
  - **Domain**: a Cognito prefix domain `pf-takeoff-<env>` (AD-31), set per environment in
    `config.py` (`cognito_domain_prefix`), with managed login version 2
    (`managed_login_version=ManagedLoginVersion.NEWER_MANAGED_LOGIN`, AD-26). Version 2 shows nothing until the app client has a
    **managed login branding** (`CfnManagedLoginBranding` with
    `use_cognito_provided_values=True`), which the stack creates for the SPA client.
  - **Identity providers:** Cognito only in this stage. `PROVIDERS` in
    `infra/takeoff_infra/idp_secrets.py` (and its copy `IDP_PROVIDERS` in
    `scripts/dev/deploy.py`) lists the external providers that are switched on, in every
    environment: `()` in this stage, `("google",)` from Stage 4.1 and `("google", "facebook")`
    from Stage 4.2. The stack creates only the providers listed, and `deploy.py` needs stored
    secrets only for those, so with none listed it deploys without any.
  - **SPA app client**: no secret; the authorization-code grant with PKCE only; scopes
    `openid email profile`; identity providers Cognito plus those in `PROVIDERS`; no account
    linking (AU-6). Callback URL `<site origin>/auth/callback` and sign-out URL
    `<site origin>/`, plus the same paths on `http://localhost:5173` in dev only. Confirm
    the two paths with the front-end team before deploying: Cognito matches them exactly.
    Default token lifetimes (ID and access tokens 1 hour, refresh token 30 days), token
    revocation on, and `prevent_user_existence_errors=True`. The only direct sign-in flow
    (`ExplicitAuthFlows`) is `ALLOW_REFRESH_TOKEN_AUTH`; sign-in itself goes through managed
    login. The manual sign-in check confirms managed login works with this; if it doesn't, add
    `ALLOW_USER_SRP_AUTH` and update the infra test.
  - **Test app client** (dev and test only, `config.create_test_client`): no secret,
    `ADMIN_USER_PASSWORD_AUTH` (and refresh) only, Cognito users only, OAuth turned off
    (`disable_o_auth=True`), `prevent_user_existence_errors=True`.
  - Outputs `UserPoolId`, `SpaClientId`, `TestClientId` (dev and test only) and `LoginDomain`
    (the full host name, `pf-takeoff-<env>.auth.eu-west-2.amazoncognito.com`).
- `infra/takeoff_infra/config.py`: `cognito_domain_prefix` for each environment
  (`pf-takeoff-<env>`, AD-31).
- `infra/takeoff_infra/environment.py`: `build_stacks` adds the Auth stack after Site (the
  callback URLs take the site origin, a cross-stack reference as for Data and Api). Nothing
  depends on Auth yet; Stage 5 makes Api depend on it.
- `infra/takeoff_infra/access.py`:
  - `Takeoff-cf-exec`, limited to `eu-west-2`:
    - `cognito-idp:*` on `arn:aws:cognito-idp:eu-west-2:303770518256:userpool/*`;
    - the Cognito actions that have no resource ARN when they are called (at least
      `cognito-idp:CreateUserPool`, and `cognito-idp:DescribeUserPoolDomain`, which takes a
      domain name) on `Resource: "*"`. Check the list against the Service Authorization
      Reference when writing it; the first deploy confirms it (`cloudformation:DescribeStackEvents`
      shows any refusal);
    - `secretsmanager:GetSecretValue` and `secretsmanager:DescribeSecret` on
      `arn:aws:secretsmanager:eu-west-2:303770518256:secret:takeoff/*`, so CloudFormation can
      resolve the identity providers' secret references (used from Stage 4.1; granted here so
      that Stages 4.1 and 4.2 need no `just deploy-access`).
  - `Takeoff-boundary`: unchanged (no Lambda or role uses Cognito or Secrets Manager).
  - `Takeoff-devops-scripts`, limited to `eu-west-2`, above the region deny:
    - for the test-user fixture and the integration tests, on
      `arn:aws:cognito-idp:eu-west-2:303770518256:userpool/*`: `cognito-idp:AdminCreateUser`,
      `AdminSetUserPassword`, `AdminInitiateAuth`, `AdminDeleteUser`, `ListUsers`,
      `DescribeUserPool` and `DescribeUserPoolClient`;
    - a **deny** of `AdminCreateUser`, `AdminSetUserPassword`, `AdminInitiateAuth`,
      `AdminDeleteUser` and `ListUsers` on pools tagged `takeoff:env=prod`
      (`StringEquals aws:ResourceTag/takeoff:env prod`), so tests and scripts can't create,
      sign in as or delete prod users, or list them (their email addresses and names are
      personal data). Pool ARNs contain a random ID, so they can't be told apart by name.
      Stage 24's smoke tests show the deny works on the real prod pool;
    - for `set_idp_secrets.py` (Stage 4.1), on `arn:aws:secretsmanager:eu-west-2:303770518256:secret:takeoff/*`:
      `secretsmanager:CreateSecret`, `secretsmanager:PutSecretValue` and
      `secretsmanager:DescribeSecret`. Not `GetSecretValue`: `takeoff-devops` can write the
      secrets but not read them back.

    The allowed actions are added to `REGIONAL_ACTION_EXAMPLES` in
    `tests/integration/test_access.py`. The `Takeoff-access` template gains no new resource
    type, so `TakeoffAppPlatform` doesn't change.
- `scripts/dev/upload_site.py`: adds the sign-in settings to `config.json`, read from the Auth
  stack's outputs: `region` (`eu-west-2`), `userPoolId`, `spaClientId` and `loginDomain` (the
  full host name). It never writes the test client's ID, and fails with a clear message if the
  Auth stack has no outputs yet (as it does for `ApiOrigin`). Run `just upload-site <env> <build
  dir>` again after deploying, so the site's `config.json` gets the new keys.
- `site_placeholder/index.html`: a minimal sign-in for the browser checks, in plain JavaScript
  with no libraries. It reads `config.json`; *Sign in* sends the browser to
  `https://<loginDomain>/oauth2/authorize` with a PKCE code challenge; on `/auth/callback`
  (served by the SPA fallback) it exchanges the code at `/oauth2/token` and shows the ID token's
  claims (`sub`, `email` if present, `name`, `identities`); *Sign out* goes to `/logout` with
  the SPA client ID and the sign-out URL. Tokens are kept in `sessionStorage` only. The real
  SPA replaces it on the site in Stage 7, and has its own sign-in from Stage 8.
- `pyproject.toml`: `PyJWT[crypto]` in the `dev` group, for checking tokens against the pool's
  JWKS in the integration tests; `uv.lock` updated.
- `tests/conftest.py`:
  - `test_user` and `second_test_user` fixtures: each creates `test-<uuid>@example.com` with
    `admin_create_user` and **`MessageAction="SUPPRESS"`** (otherwise Cognito emails an
    invitation, using the shared daily allowance and bouncing off `example.com`), with
    `email_verified=true`; sets a random password with
    `admin_set_user_password(Permanent=True)` (otherwise the user is left in
    `FORCE_CHANGE_PASSWORD`); signs in through the test client with `admin_initiate_auth`;
    and yields the user's `sub`, ID token and access token. Afterwards it deletes the user and
    every object version under `users/{sub}/` in the data bucket (Stage 3's permissions).
  - At the start of each integration session, a sweep deletes users whose email matches
    `test-*@example.com` exactly (the `ListUsers` filter `email ^= "test-"`, then the
    `@example.com` ending checked in the code) and that were created more than a day ago, with
    their data: users left behind by a run that crashed. It never touches real testers'
    accounts, such as `test-anna@gmail.com`.
- `tests/resource_coverage.py`: an `Auth` entry, each resource mapped to a test in
  `tests/integration/test_auth.py` (paths as they appear in the synthesised template):
  - the User Pool to `test_user_pool_settings`;
  - the domain and the managed login branding to `test_managed_login_page_returns_200`;
  - the SPA client to `test_spa_client_settings`;
  - in dev and test, the test client to `test_fixture_user_gets_valid_tokens`.
- `tests/infra/test_auth.py`, `tests/integration/test_auth.py`: the tests below, plus additions to
  `tests/infra/test_access.py`, `tests/unit/test_upload_site.py` and
  `tests/integration/test_access.py`.

**AWS resources**

In this order:

1. `just setup` (installs `PyJWT`), then `just check`.
2. `takeoff-admin`: `just deploy-access`, which deploys new versions of `Takeoff-cf-exec` and
   `Takeoff-devops-scripts`. The policy names are unchanged, so the administrator has nothing
   to attach.
3. `takeoff-devops`: `just deploy dev` creates the `Takeoff-dev-Auth` stack: the User Pool
   (Essentials feature plan), its domain and managed login branding and the two app clients.
   No SES until Stage 25 (AD-27).
4. `just upload-site dev site_placeholder`, so `config.json` gets the sign-in settings and the
   placeholder gets its sign-in.
5. `just integration dev`.
6. The manual / sanity checks below.

**Automated tests**

- Infra (`tests/infra/test_auth.py`):
  - The pool uses the Essentials feature plan and the domain uses managed login version 2,
    with a branding for the SPA client (AD-26); self sign-up is on and email is auto-verified;
    email comes from the Cognito default sender, verification is by code and account recovery
    is by email only (AD-27); the password policy is a minimum of 12 characters, no
    character-type rules, a reuse history of 5 and a 7-day temporary password; MFA is off
    (AD-28).
  - Email is the only sign-in alias and sign-in ignores case; no standard attribute is
    required, and `email` is optional and mutable (AD-30).
  - The domain prefix is `pf-takeoff-<env>` (`cognito_domain_prefix`, AD-31); the pool is tagged
    `takeoff:env=<env>`; it is retained with deletion protection in prod, and destroyed
    without it in dev and test.
  - With `PROVIDERS` empty, the stack has no external identity provider and no Secrets Manager
    reference.
  - The SPA client has no secret, allows only the code grant with the three scopes, and lists
    Cognito only; its only explicit auth flow is `ALLOW_REFRESH_TOKEN_AUTH`;
    its callback and sign-out URLs are the site origin's (plus localhost in dev only);
    `prevent_user_existence_errors` is on.
  - The test client exists only in dev and test, has no secret, allows only
    `ADMIN_USER_PASSWORD_AUTH` and refresh, and has OAuth turned off.
  - The Auth stack has no IAM role.
- Infra (`tests/infra/test_access.py`): the new `Takeoff-cf-exec` statements are limited to
  `eu-west-2`, with `Resource: "*"` only for the named Cognito actions that need it, and
  secret access only on `secret:takeoff/*`; `Takeoff-devops-scripts` allows only the listed
  Cognito actions on user pools, denies the user-changing ones and `ListUsers` on pools
  tagged `takeoff:env=prod`, and allows no `secretsmanager:GetSecretValue`; every `Takeoff-access`
  policy stays within IAM's 6,144-character limit.
- Unit (`tests/unit/test_deploy.py`): with no external providers switched on, `deploy.py`
  deploys an environment that has no entry in `infra/idp_secret_versions.json`.
- Unit (`tests/unit/test_upload_site.py`): `config.json` gets `region`, `userPoolId`,
  `spaClientId` and `loginDomain` from the Auth stack's outputs, and no `TestClientId`; a
  missing Auth stack gives a clear error.
- Integration (`tests/integration/test_access.py`):
  - The new Cognito and Secrets Manager actions are allowed for `takeoff-devops` in
    `eu-west-2` and denied in `us-east-1` (the new `REGIONAL_ACTION_EXAMPLES` entries).
  - The policy simulator, given the context `aws:ResourceTag/takeoff:env=prod`, denies
    `AdminCreateUser`, `AdminDeleteUser` and `ListUsers`, and allows them with
    `takeoff:env=dev`.
- Integration (`tests/integration/test_auth.py`):
  - `test_fixture_user_gets_valid_tokens`: the fixture's ID and access tokens verify against
    the pool's JWKS (`https://cognito-idp.eu-west-2.amazonaws.com/<pool id>/.well-known/jwks.json`),
    have this pool as issuer and the test client as audience (`aud` in the ID token,
    `client_id` in the access token), and contain the user's `sub`.
  - `test_managed_login_page_returns_200`: `/oauth2/authorize` with the SPA client and no
    `identity_provider`, following redirects, ends on the managed login page with 200.
  - `test_user_pool_settings`: `describe_user_pool` shows self sign-up allowed
    (`AllowAdminCreateUserOnly` false), email verification enabled, the Essentials feature
    plan, MFA off, the AD-28 password policy, case-insensitive sign-in with email as the
    username, and `email` neither required nor immutable in the pool's schema (so a change
    made outside CDK is caught).
  - `test_spa_client_settings`: `describe_user_pool_client` for the SPA client shows no
    secret, the code grant only, the expected callback and sign-out URLs, and exactly Cognito
    plus the providers in `PROVIDERS` as its identity providers.

**Manual / sanity checks**

- In a browser, using the placeholder's sign-in: sign up with email, receive the verification
  code (from `no-reply@verificationemail.com`; check the spam folder too), sign in, reset the
  password, sign out. After sign-out, *Sign in* shows the login page again rather than signing
  straight back in (AU-5).
- At sign-up, an 11-character password is refused and a 12-character password with only
  lower-case letters is accepted; at reset, the current password can't be reused (AD-28).
- The managed login pages are the newer (version 2) style (AD-26).
- Sign in with an email account as `Name@example…` after signing up as `name@example…`:
  it is the same account (AD-30).
- The managed login page offers email sign-in only, with no Google or Facebook button.
- `config.json` on the site has the four sign-in keys and no test client ID.

---

## Stage 4.1: Google sign-in

**Status: deferred (2026-11-29)** until after Stage 5 or later; no later stage's code depends on it.
The Google provider, `set_idp_secrets.py` and their tests were written with
Stage 4, with the provider switched off. The only code change left is `PROVIDERS` and
`IDP_PROVIDERS`, below.

**Goal:** AU-2 and AU-6, with the Google settings in AD-29 and AD-30.

**Google set-up for dev (outside AWS).** Done in the
[Google Cloud console](https://console.cloud.google.com) with the organisation account that owns
the project, not a personal one (AD-29). The console's labels may have changed since this was
written. Use these values:

| Setting | Value for dev |
| --- | --- |
| Authorized domain | `amazoncognito.com` |
| Authorized JavaScript origin | `https://pf-takeoff-dev.auth.eu-west-2.amazoncognito.com` |
| Authorized redirect URI | `https://pf-takeoff-dev.auth.eu-west-2.amazoncognito.com/oauth2/idpresponse` |

The redirect URI is Cognito's, not the SPA's `/auth/callback`: Google returns the user to
Cognito, which then returns them to the SPA.

1. **Create the project** `Take-off non-prod`, and add a second admin under *IAM & Admin > IAM*
   (role Owner). The `Take-off` prod project is created in Stage 24.
2. **Register the app:** open *Google Auth Platform* in that project and choose *Get started*.
   Enter the app name, the user support email and a contact email, and choose the audience
   *External*.
3. **Branding:** add `amazoncognito.com` under *Authorized domains*. No logo is needed.
4. **Audience:** leave the publishing status as *Testing*, and add the people who will test
   sign-in under *Test users*.
5. **Data Access:** choose *Add or remove scopes* and select `openid`,
   `…/auth/userinfo.email` and `…/auth/userinfo.profile`, and nothing else.
6. **Clients:** choose *Create client*, type *Web application*, name `Take-off dev`, and enter
   the JavaScript origin and redirect URI from the table.
7. **Keep the client ID and secret.** Google shows the full secret only once, so leave that page
   open until `just set-idp-secrets dev google` (below) has stored it. Don't save it in a file or
   the repository. If it is lost, add a new secret to the client and disable the old one.

Changes to origins and redirect URIs can take from 5 minutes to a few hours to take effect.
Until then Google shows `redirect_uri_mismatch`.

**Python files**

- `infra/takeoff_infra/idp_secrets.py` and `scripts/dev/deploy.py`: `PROVIDERS` and
  `IDP_PROVIDERS` become `("google",)`, so every environment's stack gets Google.
- `infra/takeoff_infra/stacks/auth.py`: the **Google provider** requests `openid email profile`
  and maps `email`, `email_verified` and `name` (AD-30). The SPA client lists it, and is created
  after it. The client ID and secret are read from Secrets Manager at deploy time
  (`SecretValue.secrets_manager("takeoff/<env>/google", json_field=…, version_id=…)`), so the
  template holds only `{{resolve:secretsmanager:…}}` references, never a secret. Each reference
  names a **specific secret version**, from `infra/idp_secret_versions.json`: CloudFormation
  reads a reference only when the resource it is in changes, so a reference to "the current
  version" would leave Cognito with the old secret after a rotation. A new version ID changes
  the template, so the next deploy updates the provider. An environment with no entry yet (test
  and prod before Stage 24) still synthesises, with a placeholder version, but `deploy.py`
  refuses to deploy it. Cognito returns the client secret to anyone allowed
  `DescribeIdentityProvider`; `takeoff-devops` isn't given that action.
- `scripts/ops/set_idp_secrets.py` and a `just set-idp-secrets <env> <provider>` recipe: stores
  one provider's client ID and secret for an environment as JSON
  (`{"client_id": …, "client_secret": …}`) in `takeoff/<env>/<provider>`, creating the secret or
  putting a new value. `<provider>` is `google` or `facebook`. It asks for the values at the
  prompt (secret values hidden, with `getpass`), never takes them as arguments (they would land in the shell
  history) and never prints them. Prod needs the same typed `prod` confirmation as
  `upload_site.py`. After writing, it records the secret's new version ID (from
  `create_secret` or `put_secret_value`) in `infra/idp_secret_versions.json`
  (`{"<env>": {"google": "<version id>", "facebook": "<version id>"}}`), leaving the other
  entries alone. Version IDs aren't sensitive, so the file is committed. Run it once per provider
  before an environment's first deploy with that provider, and again whenever the secret is
  rotated, then commit the file and run `just deploy <env>`. The secrets are created by this
  script, not by a stack, so they aren't in `resource_coverage.py`; the sign-in checks below
  show they hold working values.
- `tests/resource_coverage.py`: the Google provider maps to
  `test_google_sign_in_redirects_to_google`.

**AWS resources**

In this order:

1. The Google set-up for dev, above.
2. `just check`.
3. `takeoff-devops`: `just set-idp-secrets dev google` creates `takeoff/dev/google` in Secrets
   Manager (`eu-west-2`) and records its version ID in `infra/idp_secret_versions.json`; commit
   that file.
4. `takeoff-devops`: `just deploy dev` adds the Google identity provider to the User Pool and to
   the SPA client.
5. `just integration dev`.
6. The manual / sanity checks below.

**Automated tests**

- Infra (`tests/infra/test_auth.py`):
  - The Google provider requests `openid email profile` and maps `email`, `email_verified` and
    `name` (AD-30); the SPA client lists Cognito and Google only, and is created after the
    provider.
  - The provider's `client_id` and `client_secret` are exactly the expected
    `{{resolve:secretsmanager:takeoff/<env>/google:SecretString:<field>::<version id>}}`
    reference: this environment's secret, the right JSON field, and the version ID from
    `infra/idp_secret_versions.json`. Changing a version ID in that file changes the template.
    An environment without an entry still synthesises.
- Unit (`tests/unit/test_set_idp_secrets.py`, with moto): the first run creates the named
  provider's secret with the expected JSON and records its version ID; a second run puts a new
  value and records the new version ID; other providers' secrets and entries, and other
  environments' entries, are unchanged; an unknown provider is rejected; prod needs the typed
  confirmation and no terminal cancels it; the secret values never appear in the output.
- Unit (`tests/unit/test_deploy.py`): `deploy.py` refuses to deploy an environment that has no
  Google entry in `infra/idp_secret_versions.json`, and names the command to run. It doesn't
  need a Facebook entry.
- Integration (`tests/integration/test_auth.py`), `test_google_sign_in_redirects_to_google`:
  `/oauth2/authorize` with the SPA client, its callback URL, a PKCE challenge and
  `identity_provider=Google` redirects (without following the redirect) to
  `accounts.google.com`.

**Manual / sanity checks**

- The managed login page shows a Google button, and email sign-in still works.
- Sign in with Google as a listed test user. The Cognito user has `email` and `name` filled in
  (administrator, in the Cognito console). Sign out; *Sign in* shows the login page again (AU-5).
- Sign in with Google and with an email account that use the same address, and confirm that two
  separate users exist (AU-6).
- An approved Google user is shown as authorised, and one who isn't approved can
  sign in but is shown as not authorised.
- **Check AD-29's assumption about *Testing* mode:** try to sign in to dev with a Google account
  that isn't a test user. AD-29 expects a refusal, but Google's documentation says the test-user
  list isn't needed when an app requests only `openid`, `email` and `profile`, which is all
  Take-off requests, so the sign-in will probably succeed. If it does, the list doesn't keep the
  public out of dev and test. People who aren't approved in that environment
  can sign in but can't use the API, which limits what that exposes. Before Stage 24, either
  accept that and correct AD-29, or restrict sign-in itself (for example with a pre sign-up
  Lambda trigger), and record the decision.

---

## Stage 4.2: Facebook sign-in

**Status: deferred (2026-11-29)** until after Stage 5 or later; no later stage's code depends on it.
The Facebook provider and its tests were written with Stage 4, with the
provider switched off. The code changes left are `PROVIDERS` and `IDP_PROVIDERS`, and the Graph API
version with its test, below.

**Goal:** AU-3 and AU-6, with the Facebook settings in AD-29 and AD-30.

**Facebook set-up for dev (outside AWS).** Done in
[Meta for Developers](https://developers.facebook.com/apps) with the organisation account that
owns the apps, not a personal one (AD-29). Meta changes this dashboard often, so labels may
differ. Use these values:

| Setting | Value for dev |
| --- | --- |
| App Domains (host only) | `pf-takeoff-dev.auth.eu-west-2.amazoncognito.com` |
| Website platform, Site URL | `https://pf-takeoff-dev.auth.eu-west-2.amazoncognito.com/` |
| Valid OAuth Redirect URI | `https://pf-takeoff-dev.auth.eu-west-2.amazoncognito.com/oauth2/idpresponse` |

1. **Create the prod app** `Take-off`: choose *Create App*, enter the name and a contact email,
   and pick the use case *Authenticate and request data from users with Facebook Login*. Choose
   the organisation's business portfolio if it has one. Leave the app in Development mode; Live
   mode, business verification and app review are Stage 24 tasks. Add a second admin under the
   app's roles (in Business Manager if the app is connected to a portfolio).
2. **Create the dev test app:** in the prod app's dashboard, open the app selection menu at the
   top left, choose *Create Test App* and name it `Take-off dev`. It copies the prod app's
   settings and administrators as they are at that moment only, so do the remaining steps **on
   the dev test app itself**.
3. **App settings > Basic:** set *App Domains*, add the *Website* platform with the Site URL
   from the table, and save.
4. **Permissions:** in the Facebook Login use case (*Use cases > Customize*), confirm
   `public_profile` and add `email`, and nothing else.
5. **Redirect URL:** in the Facebook Login *Settings*, under *Client OAuth Settings*, enter the
   redirect URI under *Valid OAuth Redirect URIs* and save.
6. **Testers:** add the people who will test sign-in to the test app's roles as *Tester*, and
   have them accept the invitation if they get one. Test apps always stay in Development mode,
   so only people with a role on the app can sign in.
7. **App ID and app secret:** they are under *App settings > Basic* on the **dev test app** (not
   the prod app), and are entered at `just set-idp-secrets dev facebook` (below). Don't save the
   secret in a file or the repository.

**Python files**

- `infra/takeoff_infra/idp_secrets.py` and `scripts/dev/deploy.py`: `PROVIDERS` and
  `IDP_PROVIDERS` become `("google", "facebook")`.
- `infra/takeoff_infra/stacks/auth.py`: the **Facebook provider** requests
  `public_profile,email` and maps `email` and `name` (AD-30; Facebook sends no
  `email_verified`). Its app ID and secret are versioned references to `takeoff/<env>/facebook`,
  as for Google in Stage 4.1. The SPA client lists it, and is created after it. A Facebook user
  without an email address can still sign in, and the SPA must cope with tokens that have no
  `email` claim (tell the front-end team). No Graph API version is set yet: choose a currently
  supported one, set it with `api_version`, and review it when Meta announces its end date.
- `tests/resource_coverage.py`: the Facebook provider maps to
  `test_facebook_sign_in_redirects_to_facebook`.

**AWS resources**

In this order:

1. The Facebook set-up for dev, above.
2. `just check`.
3. `takeoff-devops`: `just set-idp-secrets dev facebook` creates `takeoff/dev/facebook` in
   Secrets Manager (`eu-west-2`) and records its version ID in
   `infra/idp_secret_versions.json`; commit that file.
4. `takeoff-devops`: `just deploy dev` adds the Facebook identity provider to the User Pool and
   to the SPA client.
5. `just integration dev`.
6. The manual / sanity checks below.

**Automated tests**

- Infra (`tests/infra/test_auth.py`): the Facebook provider requests `public_profile,email`,
  maps `email` and `name` (AD-30) and sets the chosen Graph API version; its `client_id` and
  `client_secret` are the expected references to `takeoff/<env>/facebook`, with the same checks
  as Google's; the SPA client lists Cognito, Google and Facebook, and is created after both
  providers.
- Unit (`tests/unit/test_deploy.py`): `deploy.py` refuses to deploy an environment unless both
  Google and Facebook have an entry in `infra/idp_secret_versions.json`.
- Integration (`tests/integration/test_auth.py`),
  `test_facebook_sign_in_redirects_to_facebook`: as the Google test in Stage 4.1, with
  `identity_provider=Facebook`, redirects to `www.facebook.com`.

**Manual / sanity checks**

- The managed login page shows Google and Facebook buttons, and email and Google sign-in still
  work.
- Sign in with Facebook as a tester. The Cognito user has `email` and `name` filled in
  (administrator, in the Cognito console). Sign out; *Sign in* shows the login page again (AU-5).
- A Facebook account with no role on the dev test app can't sign in to dev (AD-29).
- Sign in with Facebook after unticking the email permission (*Edit access* in the Facebook
  dialog): sign-in succeeds, and the Cognito user has no `email` (AD-30). Authorisation checks keeps that
  sign-in working but refuses the user at the API. If the tester has
  already allowed it, first remove the app in Facebook's *Apps and Websites* settings.
- Sign in with Facebook and with an email account that use the same address, and confirm that
  two separate users exist (AU-6).
- An approved Facebook user is shown as authorised, and one who unticked the
  email permission can sign in but is shown as not authorised.

---

## Stage 5: API authentication

**Status: complete (2026-11-29).** Deployed to dev (`take-off-backend` commit `3e513a5`); all the Stage 5
automated tests and manual / sanity checks pass.

**Goal:** every API route requires a valid access token from this environment's User Pool, and the
caller's identity comes only from that token (AP-3, AD-33).

**Before this stage:** Stage 4 is deployed. Stages 4.1 and 4.2 aren't needed. `Takeoff-cf-exec` already
allows what the authorizer needs, so there is no `just deploy-access`. Tell the front-end team that
the SPA sends its **access token** as the bearer token (AD-33), and that `apiUrl` in `config.json` is
renamed and loses its trailing slash (below).

**API origin.** This stage renames the `ApiUrl` output to `ApiOrigin`, and `apiUrl` in `config.json` to
`apiOrigin`. No copy is kept under the old names. They hold the scheme and host name of the API only,
with **no trailing slash**: `https://<api id>.execute-api.eu-west-2.amazonaws.com`. The API has its
own host name, different from the SPA's. Callers add a path that starts with `/`, meaning from the
root of the API's host: `${apiOrigin}/v1/projects`. An SPA that reads
`apiUrl`, or adds a path without the leading `/`, must change.

**Python files**

- `infra/takeoff_infra/stacks/auth.py`: the test app client becomes an attribute (`test_client`,
  `None` in prod), as `user_pool` and `spa_client` already are.
- `infra/takeoff_infra/environment.py`: passes the User Pool and the app clients to `ApiStack`. Their
  IDs are generated, so unlike the data bucket they can't be referred to by name: CDK adds
  CloudFormation exports to Auth, which Api imports. This also makes Api depend on Auth.
- `infra/takeoff_infra/stacks/api.py`:
  - a JWT authorizer (`HttpUserPoolAuthorizer`, ID `JwtAuthorizer`) on the User Pool, with the SPA client as audience,
    plus the test client in dev and test. API Gateway checks the access token's `client_id` against
    the audience. No scopes are required, because the test client's tokens don't have the SPA's;
  - it is the API's `default_authorizer`, because the `$default` route is made by
    `default_integration` and can't be given an authorizer of its own;
  - the `OPTIONS /{proxy+}` preflight route (Stage 2) would inherit it, so that route sets
    `HttpNoneAuthorizer`: browsers send preflights without a token;
  - the `ApiUrl` output is replaced by `ApiOrigin`, whose value is `http_api.api_endpoint`, which has
    no trailing slash, instead of `stage.url`. No other stack imports it. It is right only for the `$default` stage, which adds no path;
  - the access log gets `"authorizerError": "$context.authorizer.error"`, which shows why a token was
    refused.
- `scripts/dev/upload_site.py`: `config.json` gets `apiOrigin`, from the `ApiOrigin` output, instead of
  `apiUrl`.
- `lambdas/api/auth.py`: `caller_sub(event)` reads `sub` **only** from the authorizer's JWT
  claims. It refuses with 401 (code `unauthorized`, in the shared error shape) if there are no
  claims or no `sub`, or if `token_use` isn't `access` (the authorizer also accepts ID tokens
  from the same client).
- `lambdas/api/handler.py`: a resolver middleware (`app.use`) calls `caller_sub` before any route
  code, for every request except `OPTIONS`. Powertools runs it for unknown paths too, so every path
  is covered without a route's author doing anything. It raises Powertools' `UnauthorizedError`,
  which the handlers in `errors.py` turn into the shared error shape; an error raised outside the
  resolver would miss them. Stage 6 adds its check to the middleware.
- `site_placeholder/index.html`: after sign-in, calls `GET /v1/projects` with the access token and
  shows the status of the response. It uses `${apiOrigin}/v1/projects`. The automated tests sign in
  through the test client, so this is what shows that the SPA client's tokens work.
- `tests/resource_coverage.py`: the authorizer (`HttpApi/JwtAuthorizer/Resource`) maps to
  `test_api_auth.py::test_no_token_is_401`.
- Existing tests that change:
  - `tests/infra/test_api.py`: `test_no_authorizer_yet` is replaced by the authorizer tests below;
  - `tests/infra/test_api.py`: `test_outputs` expects `ApiOrigin`, not `ApiUrl`, and checks that it is the
    API's endpoint, with no trailing slash;
  - `tests/unit/test_upload_site.py` and `tests/integration/test_site.py`: use `ApiOrigin` and
    `apiOrigin`. The sample value has no trailing slash, and `apiUrl` isn't in `config.json`;
  - `tests/infra/test_auth.py`: `test_outputs` requires the named outputs but allows CDK's generated
    exports (`ExportsOutput…`);
  - `tests/unit/test_api_handler.py`: the events carry an access token's claims, apart from the
    `OPTIONS` events;
  - `tests/integration/test_api.py`: the Stage 1 tests and
    `test_simple_request_from_site_origin_gets_cors_header` (Stage 2) send a `test_user` access
    token. Its `api_url` fixture becomes `api_origin`, from the `ApiOrigin` output, and no longer strips
    a slash. Its 429-retry helper moves to a module shared with `test_api_auth.py`, and its
    "unauthenticated skeleton" docstring is updated.

**AWS resources:** a JWT authorizer on the existing HTTP API, and exports on the Auth stack.

In this order:

1. `just check`.
2. `takeoff-devops`: `just deploy dev` adds the exports to Auth, then the authorizer to the API, and
   replaces the `ApiUrl` output with `ApiOrigin`.
3. `just upload-site dev site_placeholder`, so `config.json` gets `apiOrigin`. It must come after the
   deploy, because the script reads the new output. Until it is done,
   `tests/integration/test_site.py` fails.
4. `just integration dev`.
5. The manual / sanity checks below.

**Automated tests**

- Infra (`tests/infra/test_api.py`): the only routes are still `$default` and `OPTIONS /{proxy+}`;
  `$default` has the JWT authorizer, with this environment's User Pool as issuer, the right
  audiences (the SPA client, and the test client in dev and test only) and no scopes;
  `OPTIONS /{proxy+}` has none; Api depends on Auth.
- Unit (`tests/unit/test_api_auth.py`): `caller_sub` uses the JWT claims and ignores any `sub` in
  headers, query or body; it refuses an ID token's claims, claims with no `token_use`, claims with
  no `sub`, and an event with no claims.
- Unit (`tests/unit/test_api_handler.py`): without an access token's claims, every registered route
  and an unknown path give 401 and `unauthorized` in the shared error shape, and no route code
  runs; `OPTIONS` still returns 204.
- Integration (`tests/integration/test_api_auth.py`), retrying on 429 as in Stage 1:
  - `test_no_token_is_401`: no token returns 401.
  - A malformed token returns 401. So does a token with the real claims but signed with another
    key. It keeps the real token's `kid` header: an unknown `kid` could be refused before the
    signature is checked.
  - `test_user`'s **ID token** returns 401, in the shared error shape.
  - `test_user`'s access token returns 200 and `{"projects": []}`, and 404 on an unknown path.
  - A 401 for a request from the site origin has the `Access-Control-Allow-Origin` header. AWS
    doesn't document this for the authorizer's own 401s, but this test confirmed it in dev. Without
    the header, the SPA would see a network error instead of a 401, and couldn't tell that it should
    refresh its token.
  - A CORS preflight from the site origin still succeeds without a token.

**Manual / sanity checks**

- `curl $ApiOrigin/v1/projects` returns 401.
- The site's `config.json` has `apiOrigin`, with no trailing slash, and no `apiUrl`.
- In a browser, sign in on the placeholder page: it shows that the API call returned 200. After
  signing out, the page makes no call.
- **Expired token:** copy the access token from the browser's session storage, and after more than
  an hour send it with `curl -H "Authorization: Bearer <token>"`: it returns 401. (Automated tests
  can't do this: tokens last an hour, and changing the expiry breaks the signature.) Don't keep the
  token anywhere else.

**Known limit:** API Gateway checks a token's signature and claims, not whether it has been revoked,
so an access token can keep working for up to an hour after its user signs out or is deleted.
`revoke-user` (Stage 6) is the immediate control.

---

## Stage 6: Authorisation

**Status: complete (2026-11-29).** Deployed to dev (`take-off-backend` commit `54d7128`); all the Stage 6
automated tests and manual / sanity checks pass.

**Goal:** AZ-1 to AZ-5 (AD-32 to AD-35). Only approved people can use Take-off. Signing in is not
enough: the API refuses an authenticated user who isn't authorised. Authentication doesn't change,
so anyone can still sign up and sign in.

- Access is **managed by email address**, but the API **checks only the `sub`** in the access token.
- People can be approved **before** they first sign in.
- Approving and removing people needs **no deploy**, and removal is **immediate**.

This comes before Stage 9, so that no route that reads or writes user data exists without it.

**Before this stage:** Stage 5 is deployed to dev. Stages 4.1 and 4.2 aren't needed. `takeoff-admin` is
available for step 2. The administrator has nothing to do for dev; their own permissions on prod's
table (below) are needed by Stage 24. Tell the front-end team what a refused user sees (below): the
403 and 503 responses, and that neither may send the user back to sign-in.

**The table.** One per environment, `takeoff-<env>-users`, with string keys `pk` and `sk`:

| Record | `pk` | `sk` | Other attributes | Written by |
| --- | --- | --- | --- | --- |
| **Approved** address | `APPROVED` | address | `added` (UTC time) | Scripts |
| **Address to `sub`** | `EMAIL#<address>` | `sub` | | Sign-in Lambda |
| **`sub` to address** | `SUB#<sub>` | `MAP` | `email` | Sign-in Lambda |
| **Authorised** `sub` | `AUTH#<sub>` | `AUTH` | | Sign-in Lambda, scripts |

Addresses are stored normalised: lower case, with no surrounding spaces. They are compared whole:
there are no wildcards or domain entries, and `name+tag@…` is a different address from `name@…`.
Every read is strongly consistent.

**Which addresses count.** A user's address is used only if it can be trusted:

| Signed in with | Address used |
| --- | --- |
| Email account, Google | If `email_verified` is true |
| Facebook, with an email address | Yes (Facebook sends no `email_verified`) |
| Facebook, without an email address | **None, so never authorised.** Sign-in still works (AD-30) |

- **Facebook risk, accepted (AD-34):** Meta doesn't state that the address is verified, so someone whose
  Facebook profile shows an approved address they don't own could use Take-off. They would get
  their own empty account, never another user's data (AU-6). Review this if approval ever means
  paid access.
- Accounts aren't linked (AU-6), so one approved address can have several `sub`s (for example
  Google and Facebook). All are authorised, each with its own data, and removing the address removes
  them all.

**How it works.** The order of the steps matters: it is what makes them safe when they overlap.

- **Sign-in** (and every token refresh): Cognito runs the sign-in Lambda (its *pre token
  generation* trigger). It doesn't change the tokens.
  1. If the user's address has changed, or they no longer have one that counts, one transaction
     deletes their old map records and their authorised record.
  2. It writes both map records, in one transaction, if they aren't already there.
  3. It then reads the approved record. If there is one, a transaction writes the authorised record
     **on condition that** the approved record and the map records still exist. If there isn't, a
     transaction deletes any authorised record on condition that the address is still not approved.

  Nothing is written when nothing has changed.
- **`allow-user`:** writes the approved record, **then** queries the `sub`s mapped to the address,
  and authorises each with the same conditional transaction. If there are none yet, the user is
  authorised at first sign-in.
- **`revoke-user`:** deletes the approved record, **then** queries the `sub`s mapped to the
  address, and deletes each authorised record on condition that the `sub` is still mapped to that
  address. It does every step even if the address isn't approved, so it can be run again after a
  failure. The map records are kept. The removal is complete when the script finishes.
- **API request:** reads `AUTH#<sub>`. No record means 403.

**Transaction conflicts.** A transaction can be cancelled because a condition failed, or because
another write to the same record was in progress (the cancellation reason `TransactionConflict`; a
single write gets `TransactionConflictException`). They must be told apart. A failed condition is an
answer: the approval or the map has changed, so there is nothing to write. A conflict is not: if any
cancellation reason is a conflict, the transaction is tried again. Scripts retry with backoff, and if
conflicts persist they stop with an error that says the command must be run again. `revoke-user` never
reports success, or leaves a `sub` out, because of a conflict. The sign-in Lambda retries while it has
time (below). Any other cancellation reason is an error.

**Immediate removal.** The API keeps nothing between requests, so the first request after
`revoke-user` finishes is refused, even with a valid token. What removal doesn't stop: a request
already in progress, data already in the browser, and a presigned URL already issued, until it
expires (PDF upload and image links last 5 minutes, AD-40; Stages 12 and 16).
Removing someone doesn't delete their Cognito user or their data. If they are approved again, they
see the same data as before.

**If the sign-in Lambda fails.** Cognito fails the sign-in if the trigger returns an error or takes
more than 5 seconds. So the Lambda catches every error, logs it with the `sub` only, and returns the
event unchanged: the user is signed in, and their records are put right the next time they sign in
or refresh. A failure never authorises anyone, but it can delay a change of address taking effect.

A Lambda timeout can't be caught, so the Lambda must finish before one:

- The Lambda's timeout is set to **4 seconds** (CDK's default is 3). Cognito's 5 seconds also includes
  a cold start, so the module imports little.
- All its DynamoDB calls together have a limit of **2.5 seconds** from the start of the handler, kept
  with a deadline: no call or retry starts unless its longest possible time still fits. When it
  doesn't, the Lambda logs an error and returns the event unchanged.
- Its DynamoDB client has a connect timeout and a read timeout of 0.5 seconds each, and no SDK
  retries. The Lambda's own code does any retry, so that the deadline covers it.
- The client is created while Lambda starts, when there is more CPU, so that it doesn't use up the 2.5
  seconds. An error there is caught, and the handler tries again. The settings are read inside the code
  that catches errors.

**A changed address** takes effect when Cognito next issues tokens, so within about an hour for
someone using the app (access tokens last 1 hour).

**What a refused user sees.** Every route returns **403** with the code `access_denied`, in the
shared error shape, which the SPA can tell apart from 401 (sign in again). The SPA shows a message
that the account has no access, and a sign-out button (tell the front-end team). It must not send
the user back to sign-in, which would loop. If the table can't be read, nobody is let in, and routes
return **503** with the code `service_unavailable`, so that a fault isn't shown as "no access". The
API's DynamoDB client has a connect timeout and a read timeout of 1 second each, and one retry.
With botocore's defaults (60 seconds) a table that doesn't respond would run into the API Lambda's
10-second timeout, and the caller would get API Gateway's own 5xx instead.

**Python files**

- `infra/takeoff_infra/stacks/users.py`: the `Takeoff-<env>-Users` stack: the table, on-demand,
  with point-in-time recovery, the environment's removal policy, and deletion protection
  in prod. It is a `dynamodb.Table` (`AWS::DynamoDB::Table`), not a `TableV2`, which makes a
  `GlobalTable` and needs other permissions. It is encrypted at rest (NF-1) with DynamoDB's default
  key, owned by AWS (`TableEncryption.DEFAULT`), so no policy needs KMS permissions.
  `users_table_name(config)` returns its name, which Auth and Api use, so there is no
  CloudFormation export (as for the data bucket, Stage 3). Output `UsersTableName`.
- `infra/takeoff_infra/environment.py`: `build_stacks` adds the Users stack, and makes Auth and Api
  depend on it.
- `infra/takeoff_infra/stacks/auth.py`: the sign-in Lambda (Python 3.13, arm64, 512 MB, a 4-second
  timeout, code from `bundling.py`, an explicit log group as in Stage 1, and `USERS_TABLE`,
  `TAKEOFF_ENV` and `POWERTOOLS_SERVICE_NAME` in its environment), set as the pool's pre token
  generation trigger. Its role gets `dynamodb:GetItem`, `PutItem`, `DeleteItem` and
  `ConditionCheckItem` on this environment's table only. Adding the trigger updates the pool in
  place. The stack now has one IAM role, so the Stage 4 test that it has none changes, and so does
  the module's docstring.
- `infra/takeoff_infra/stacks/api.py`: the API Lambda gets `USERS_TABLE`, and `dynamodb:GetItem` on
  this environment's table, limited to keys starting `AUTH#` (`dynamodb:LeadingKeys`). It can't
  read any email address or change who is authorised.
- `lambdas/common/users.py`: `normalise(email)`, the table's keys, and the transactions above, with
  their handling of conflicts, shared by the sign-in Lambda and the script. The caller passes in the
  DynamoDB client and the retry limit, which differ between the two; `forget_user(sub)` deletes
  all of one user's records except the approval (for the tests now, and account deletion later,
  DN-18).
- `lambdas/sign_in/handler.py`: the sign-in Lambda. It uses only the trigger event. AWS doesn't
  document that `sub` and `email_verified` are always in the event, so a missing one counts as
  untrusted, and the integration tests and browser checks confirm they are there.
  - A Facebook user is one whose `userName` starts with `facebook_`, ignoring case (the pool
    ignores case, AD-30). Users can't choose this: an email account's username is an ID made by
    Cognito.
  - `email_verified` is read as true only for `true` or the string `"true"`.
- `lambdas/api/authorization.py`: checks the caller's `sub` (from `caller_sub`) with a strongly
  consistent read, using a client with the short timeouts above. It raises Powertools'
  `ForbiddenError` if there is no authorised record, and `ServiceUnavailableError` if the read fails.
- `lambdas/api/handler.py`: the Stage 5 middleware checks authorisation straight after
  `caller_sub`, before any route code, for every request except `OPTIONS` (preflights carry no token and get an empty
  response). A new route is therefore covered without its author doing anything, and unknown paths
  get 403, not 404, for an unauthorised caller. Each refusal is logged with the caller's `sub`.
- `lambdas/api/errors.py`: the code for 403 changes from `forbidden` to `access_denied` (no route
  returns 403 for any other reason), and 503 gets the code `service_unavailable`.
- `scripts/ops/authorised_users.py` and the recipes `just allow-user <env> <email> [profile]`,
  `just revoke-user <env> <email> [profile]` and `just list-users <env> [profile]` (the profile
  defaults to `takeoff`):
  - `list-users` shows each approved address and its `sub`s, and whether each is authorised.
    `allow-user` and `revoke-user` say how many `sub`s they changed;
  - it stops if the profile's account isn't the Take-off account (as `deploy.py` does), and rejects
    anything that doesn't look like one email address;
  - it adds `lambdas/` to `sys.path`, as well as the repository root, before importing
    `common.users`. pytest adds both itself, so only `tests/unit/test_scripts_run.py`, which runs each
    script as a file, would notice this missing;
  - **prod** needs the typed `prod` confirmation for changes, and refuses the `takeoff` profile:
    the administrator runs it with their own profile. `list-users` needs no confirmation.
- `infra/takeoff_infra/access.py`, all limited to `eu-west-2`:
  - `Takeoff-cf-exec`, on `table/takeoff-*`: `dynamodb:CreateTable`, `UpdateTable`, `DeleteTable`,
    `DescribeTable`, `TagResource`, `UntagResource`, `ListTagsOfResource`,
    `UpdateContinuousBackups`, `DescribeContinuousBackups`, and the other actions that
    CloudFormation's read handler for `AWS::DynamoDB::Table` lists: `DescribeTimeToLive`,
    `DescribeContributorInsights`, `DescribeKinesisStreamingDestination` and `GetResourcePolicy`. No
    item actions: the resource type's schema also lists some, with KMS, Kinesis and S3 actions, for
    features that aren't used here. The first deploy confirms the list
    (`cloudformation:DescribeStackEvents` shows any refusal);
  - `Takeoff-boundary`: the item actions above on `table/takeoff-*`;
  - `Takeoff-devops-scripts`: `dynamodb:GetItem`, `PutItem`, `DeleteItem`, `ConditionCheckItem`,
    `Query`, `DescribeTable` and `DescribeContinuousBackups` on `table/takeoff-dev-users` and
    `table/takeoff-test-users` only, so `takeoff-devops` can't read or change prod's. This stops
    direct access, not a deploy: whoever deploys prod controls its code, which is why prod deploys
    need confirmation. The actions are added to `REGIONAL_ACTION_EXAMPLES` in
    `tests/integration/test_access.py`.

  The `Takeoff-access` template gains no new resource type, so `TakeoffAppPlatform` doesn't change.
  The administrator's own permissions, managed outside this project (AD-17), must include the item
  actions and `Query` on prod's table. `takeoff-admin` gets no access.
- `site_placeholder/index.html`: shows whether the account is authorised, from the API call added in
  Stage 5 (403 and `access_denied` means not), so the browser checks can be done.
- `tests/cognito_users.py` and `tests/conftest.py`: `test_user` and `second_test_user` are approved
  before they sign in, with the script's own functions, so the tests in later stages don't change.
  Two fixtures are added: `unlisted_test_user`, and `unverified_test_user` (approved address, with
  `email_verified=false`). Each fixture removes its approval and calls `forget_user` afterwards. The
  sweep at the start of a session does the same for the stale users it deletes, and removes
  approvals matching `test-<uuid>@example.com` that are more than a day old.
- Existing tests that change, apart from those in *Automated tests* below:
  - `tests/unit/test_app.py`: `test_builds_site_auth_data_then_api_stack` expects the Users stack too,
    and is renamed;
  - `tests/unit/test_api_handler.py`: the tests with an access token's claims use a moto table in which
    that `sub` is authorised, including `test_route_code_runs_only_with_an_access_token`;
  - `tests/unit/test_cognito_users.py`: has a moto users table, and checks that the fixtures approve,
    remove the approval and forget the user, and that the sweep removes only stale test approvals;
  - `tests/infra/test_auth.py`: `_build` uses the app from `tests/helpers.py` (its `_app` made public),
    not a bare `App()`. Otherwise the new Lambda makes these tests bundle with uv.
- `README.md` (in `take-off-backend`): the Users stack, the sign-in Lambda, `authorised_users.py` and
  its three recipes.
- `tests/resource_coverage.py`: the table maps to `test_users_table_settings`; the sign-in Lambda,
  its role, policy, log group and invoke permission to
  `test_approved_user_is_authorised_at_sign_in`; and the API Lambda's policy to
  `test_approved_user_is_authorised_at_sign_in` (until Stage 9 remaps it).
- `tests/infra/test_users.py`, `tests/unit/test_users.py`, `tests/unit/test_sign_in.py`,
  `tests/unit/test_authorization.py`, `tests/unit/test_authorised_users.py` and
  `tests/integration/test_api_authorization.py`: the tests below.

**AWS resources:** the `Takeoff-<env>-Users` stack (one DynamoDB table); the sign-in Lambda with its
role and log group, and the pool's trigger.

In this order:

1. `just setup`, then `just check`.
2. `takeoff-admin`: `just deploy-access`, which deploys new versions of `Takeoff-cf-exec`,
   `Takeoff-boundary` and `Takeoff-devops-scripts`. The policy names are unchanged, so the
   administrator has nothing to attach.
3. `takeoff-devops`, from `infra/`: `npx cdk diff Takeoff-dev-Auth -c env=dev --profile takeoff`. The
   User Pool must be shown as modified, **not** replaced: replacing it would delete every dev user.
   Stop if it isn't.
4. `takeoff-devops`: `just deploy dev`. Nobody is authorised until the next step.
5. `takeoff-devops`: `just allow-user dev <email>` for each dev tester, leaving one off for the
   manual checks. Testers who signed up before this stage must sign in again (or refresh) once.
6. `just upload-site dev site_placeholder`.
7. `just integration dev`.
8. The manual / sanity checks below.

**Automated tests**

- Infra (`tests/infra/test_users.py`): the table's type, name, keys, on-demand billing, default
  encryption (no KMS key) and point-in-time recovery; it is retained with deletion protection in
  prod and destroyed in dev and test.
- Infra (`tests/infra/test_auth.py`): the pool's only trigger is the sign-in Lambda; only this pool
  may invoke it; the stack's only role is the Lambda's, with exactly the four item actions on this
  environment's table; the Lambda's timeout is 4 seconds and it has `USERS_TABLE`. The pool's logical
  ID is still the one deployed in Stage 4 (written in the test): a new ID would replace the pool.
  Step 3 checks the rest, because a template alone doesn't show replacement.
- Infra (`tests/infra/test_api.py`): the API role's only DynamoDB permission is `GetItem` on this
  environment's table, for `AUTH#` keys; its S3 permissions are unchanged.
- Infra (`tests/infra/test_access.py`): `Takeoff-cf-exec` has no DynamoDB item actions;
  `Takeoff-devops-scripts` names only the dev and test tables; every new statement is limited to
  `eu-west-2`; every policy stays within IAM's 6,144-character limit.
- Unit (`tests/unit/test_users.py`, with moto): approve before and after first sign-in; remove; approve
  again; several `sub`s on one address; repeats change nothing; case and surrounding spaces are
  ignored; `+tag` and same-domain addresses aren't matched. **Overlaps**, by running one operation
  between the steps of the other: sign-in with `revoke-user` never leaves the `sub` authorised, and
  sign-in with `allow-user` always ends with it authorised. **Conflicts**, with `Stubber`: a
  `TransactionConflict` (alone, or together with a failed condition) and a
  `TransactionConflictException` are retried; persistent ones raise an error; a failed condition alone
  isn't retried.
- Unit (`tests/unit/test_sign_in.py`, with moto):
  - Verified email and Google users are mapped, and authorised if approved. Unverified ones, and
    those with a missing or `"false"` `email_verified`, aren't.
  - A Facebook user with an address is mapped, and authorised if approved. One with no `email`, or
    an empty one, gets no records.
  - A changed address moves the map, and is authorised only if the new address is approved. A
    removed address loses its authorisation.
  - The event is returned unchanged, including when DynamoDB fails or the event is malformed. Logs
    have no email address. Nothing is written when nothing has changed.
  - No DynamoDB call or retry starts if it might not finish by the deadline, and the event is still
    returned. The client has the timeouts above and no SDK retries. A missing `USERS_TABLE` doesn't
    fail sign-in.
- Unit (`tests/unit/test_authorization.py`, with moto): only a `sub` with an authorised record is let
  in; map records alone aren't enough; a change applies to the very next call in the same Lambda
  instance; a read failure and a timeout give 503; the client's timeouts and retries keep the longest
  possible wait well under the API Lambda's 10 seconds; a `sub` in headers, query or body is ignored.
- Unit (`tests/unit/test_authorised_users.py`, with moto): the three commands; `revoke-user` can be run
  again after failing part way, and exits with an error if conflicts persist; invalid addresses
  are refused; prod needs the typed confirmation, refuses the `takeoff` profile, and no terminal
  cancels it.
- Unit (`tests/unit/test_api_handler.py`): an unauthorised caller gets 403 and `access_denied`
  on every registered route and on an unknown path, and no route code runs; `OPTIONS` still
  returns 204.
- Integration (`tests/integration/test_access.py`): the new DynamoDB actions are allowed for
  `takeoff-devops` on dev's table in `eu-west-2`, and denied in `us-east-1` and on prod's table.
- Integration (`tests/integration/test_api_authorization.py`):
  - `test_users_table_settings`: the table's point-in-time recovery and billing mode, and its
    encryption: `DescribeTable` returns no `SSEDescription`, which means the default key, owned by AWS.
  - `test_approved_user_is_authorised_at_sign_in`: `test_user`, approved before signing in, gets 200
    and `{"projects": []}`.
  - `unlisted_test_user` signs in successfully, and gets 403 and `access_denied`.
  - **No deploy, immediate:** with the same access token throughout, `unlisted_test_user` gets 200
    straight after `allow-user`, and 403 straight after `revoke-user`.
  - `unverified_test_user` gets 403.

**Manual / sanity checks**

- In a browser, an approved email account is shown as authorised. (Google and Facebook are checked
  in Stages 4.1 and 4.2, whichever is done later.)
- Someone who isn't approved can sign in, is shown as not authorised, and can sign out.
- Approve an address that has never signed up, then sign up with it: it is authorised at first
  sign-in.
- Remove a tester while they are signed in: their next request is refused, with no deploy. Approve
  them again, and they see the same data as before.
- `just list-users dev` shows the expected people.

---

## Stage 7: SPA deployment pipeline

**Status: complete (2026-12-03).** Deployed to dev (`take-off-backend` commit `579a5dd`; `Take-off`
commit `2d49e6f`, pull request 296, the pipeline's first deploy); all the Stage 7 automated tests and
manual / sanity checks pass.

**Goal:** HR-1 and HR-2 for the real SPA. The real Take-off SPA replaces the placeholder in dev's site
bucket, behind CloudFront. A CI/CD pipeline in **GitHub Actions** tests and builds it, and deploys it to
dev on **every commit to `main`**, with no manual step.

This stage changes how the SPA is built and hosted, not what it does. Stage 8 connects it to sign-in
and the API.

**Scope.** The pipeline deploys the SPA only, and only to dev (AD-36). How the SPA reaches test and
prod is decided for Stage 24 (DN-27). The server side is still deployed with `just deploy` (DN-19).

**Until Stage 8 is done:**

- The SPA on dev's site has no Take-off sign-in. **Anyone who knows dev's URL can open it** and use
  whatever works without the server. AU-1 isn't met for the SPA until Stage 8. The API still refuses
  everyone who isn't authorised, so no data on the server is exposed. `noindex` keeps the site out of
  search engines.
- The placeholder's sign-in isn't on the site. For a browser check that needs it (for example in Stages
  4.1 and 4.2), run `just upload-site dev site_placeholder`, then run the workflow by hand to put the SPA
  back. A commit to `main` also puts it back. Use a private window: a browser that has opened the SPA
  keeps showing it from its service worker's cache.

**The repositories (AD-36).** The SPA is `PentlandForge/Take-off`. It and
`PentlandForge/take-off-backend` are private, and the organisation is on GitHub's Free plan. Three
accounts can push to `Take-off` (two people's, and `pforge-admin`), and all may deploy to dev. On Free,
GitHub can't protect `main`. This is accepted for now, with no security settings beyond those GitHub
already enforces (decided on 2026-11-30).

**The SPA repository** (reviewed on 2026-11-29, at commit `e097dde`):

| Item | What was found |
| --- | --- |
| Default branch | `main` |
| GitHub IDs | Owner (`PentlandForge`) `314939196`; repository `1158733288` |
| OIDC `sub` | The format with IDs is on (`use_immutable_subject`), and the claim isn't customised |
| Packages and Node.js | npm, with `package-lock.json`. Node.js 24 in the workflows, 24.13.1 locally. `.npmrc` sets `engine-strict` |
| Scripts | `check` (types, with svelte-check), `test` (Vitest), `test:e2e` (Playwright), `build` |
| State of `main` | `npm ci`, `check` and `build` succeed. All 1,702 unit tests pass, in about 70 seconds |
| Build | `build/`: 3.3 MB, 37 files under `_app/immutable/`, and one page, `index.html`. No environment variables are needed |
| SvelteKit | `adapter-static` with `fallback: 'index.html'` and no base path, as needed. `ssr` and `version.name` aren't set |
| Routes | `/`, `/table`, `/annotation`, `/specification` |
| Service worker | Yes: the app works offline (below) |
| Workflows | `unit-tests.yml` (every push) and `e2e-tests.yml` (pull requests). `unit-tests.yml` is on; `e2e-tests.yml` is switched off (checked on 2026-11-30) |
| Existing hosting | None: no GitHub Pages or other host's settings |
| `robots.txt` | Allows everything; no `noindex` |
| Actions settings | Actions is enabled and runs: `unit-tests.yml` passed on `main` on 2026-11-30. All actions allowed; `GITHUB_TOKEN` is read-only by default |
| `main` protection | Not available on this plan (GitHub refuses the request) |

**Before this stage:** Stage 6 is deployed to dev. The administrator is available for step 4. Claude has
read and write access to the SPA repository.

**How it fits together**

| Part | Where | What it does |
| --- | --- | --- |
| Workflow | SPA repository, `.github/workflows/` | Checks every change; builds and deploys `main` |
| `deploy-site` action | `take-off-backend`, `.github/actions/deploy-site/` | Runs `upload_site.py` on a build; outputs the site's URL |
| GitHub OIDC provider | AWS account, created by the administrator | Lets AWS trust GitHub's tokens, so **no AWS keys are stored in GitHub** |
| `TakeoffSiteDeploy-dev` role | AWS account, created by the administrator | What the pipeline may do: update dev's site and nothing else |

The upload logic stays in one place, `upload_site.py`, so a pipeline deploy and a manual
`just upload-site` do the same thing. The build holds no environment settings: `upload_site.py` writes
them to `config.json`, which the SPA reads from Stage 8. The same build can therefore be deployed to any
environment.

**Pipeline**

| Event | Jobs |
| --- | --- |
| Pull request | `check` |
| Push to `main` (a merge or a direct commit) | `check`, then `deploy-dev` |
| Run by hand (`workflow_dispatch`) on `main` | `check`, then `deploy-dev`. Use it to rewrite `config.json` after a server-side deploy changes a setting in it |

- **`check`** installs the exact locked packages (`npm ci`), then type-checks (`npm run check`), runs the
  unit tests (`npm run test`) and builds (`npm run build`). It uploads `build/` as an
  artifact. It has no AWS access, because it runs third-party package code.
- **`deploy-dev`** downloads that artifact, so what was tested is what is deployed. It installs no npm
  packages and runs no SPA code. It gets short-lived credentials for `TakeoffSiteDeploy-dev` with
  `aws-actions/configure-aws-credentials` (region `eu-west-2`), runs the `deploy-site` action, then
  a step in `deploy.yml` checks the live site (below), at the `site-url` that the action outputs.
  If `check` fails, nothing is deployed. It runs only when the ref is `refs/heads/main`, so running the
  workflow by hand on another branch doesn't deploy.
- Only `deploy-dev` has `id-token: write`. Every other permission is `contents: read`.
- **One run at a time on `main`.** A `concurrency` group covers the whole run, not just the deploy job,
  and doesn't cancel a run in progress, so two deploys can't overlap. Commits pushed together, or while
  a run is in progress, are deployed together as the newest of them: GitHub keeps only the newest
  waiting run.
- Every action is pinned to a full commit SHA, including `deploy-site`. Node.js is pinned to 24.13.1, and
  the runner to `ubuntu-24.04` (GitHub is moving `ubuntu-latest` to a newer version). A later change to `upload_site.py` reaches the pipeline only when its pin is updated.
- No job names a GitHub environment: that would change `sub`, and AWS would refuse the deploy. The
  Actions run history is the deployment history.
- **Rollback:** revert the commit on `main`, which deploys the previous version. If GitHub Actions is
  unavailable, `just upload-site dev <build dir>` still works for `takeoff-devops`.

**AWS access for the pipeline**

- The **administrator** creates the OIDC provider (`https://token.actions.githubusercontent.com`,
  audience `sts.amazonaws.com`), the role, and the policy's attachment to it (AD-17). The CDK app
  creates none of them.
- The role is `TakeoffSiteDeploy-dev`. The name is deliberately outside `Takeoff-*`: otherwise a
  deploy could change its trust policy or delete it through `Takeoff-cf-exec`.
- **Trust policy:** `sts:AssumeRoleWithWebIdentity` by the provider only, with `StringEquals` on all
  of these, and no wildcards:
  - `aud`: `sts.amazonaws.com`;
  - `sub`: `repo:PentlandForge@314939196/Take-off@1158733288:ref:refs/heads/main`. This is GitHub's newer
    format, with the owner's and repository's IDs. GitHub's API gives the part before `:ref:`
    (`actions/oidc/customization/sub`). A setting can change it, so check it again before step 4. AWS
    requires a `sub` condition;
  - `repository_id`: `1158733288`, the repository's numeric ID, which doesn't change if it is renamed and
    can't be reused;
  - `ref`: `refs/heads/main`. With `sub`, this means no other branch or pull request can deploy,
    whatever its workflow file says. Neither depends on the GitHub plan.

  Don't rename or transfer the repository without checking `sub` again.
- **Permissions policy** `Takeoff-site-deploy-dev`, in the `Takeoff-access` stack:
  - `cloudformation:DescribeStacks` on `Takeoff-dev-Site`, `-Api` and `-Auth`;
  - `s3:ListBucket` on dev's site bucket, and `s3:PutObject` and `s3:DeleteObject` on its objects;
  - `cloudfront:CreateInvalidation` and `cloudfront:GetInvalidation` on distributions tagged
    `takeoff:env=dev`;
  - the regional actions only in `eu-west-2`. It has no access to user data, Cognito, DynamoDB,
    Lambda or IAM.
- **Accepted risk (AD-36).** Anyone who can push to the SPA repository's `main` can change the code that
  dev users run, including (from Stage 8) code that handles their tokens, and can edit the workflow to
  skip `check`. On Free, GitHub can't prevent this, so changes go through a pull request with a passing
  `check` by agreement. The role limits the effect to dev's site.

**Residency (NF-6).** GitHub's runners are outside the UK. They handle only the SPA's public files and
the public settings in `config.json`, never user data, and no part of Take-off is served from them.
No test user, token or other credential is put in GitHub.

**SPA changes** (in the SPA repository)

- **Workflows:** a new `.github/workflows/deploy.yml`, as above.
  - `unit-tests.yml` is **deleted**: `check` does the same on pull requests and on `main`. It also ran on
    every push to every branch, about 2 minutes each time (83 runs in October 2026), and Free includes a
    limited number of minutes a month for private repositories.
  - `e2e-tests.yml` is **kept, switched off**, and isn't part of the pipeline. It can take up to an hour
    and uses the development server, not the built site. Run `npm run test:e2e` locally before merging.
- **Build settings:**
  - `svelte.config.js`: `kit.version.name` is `process.env.GITHUB_SHA`, or the time of the build when that
    isn't set, so `_app/version.json` shows which commit is live. The service worker's cache name uses
    it too;
  - a new `src/routes/+layout.ts` with `export const ssr = false` (client-side rendering only);
  - `src/app.html`: `<meta name="robots" content="noindex">`, as on the placeholder, until Stage 25.
    `robots.txt` stays as it is: crawlers must be able to read the page to see `noindex`;
  - the adapter, its fallback and the base path are already right.

  These were tried on a copy of `main`: it builds and type-checks, and `version.json` has the commit.
- The app's features don't change. There is no existing hosting to replace.
- **Service worker (no change in this stage).** `src/service-worker.ts` saves every file of the site in
  the browser and uses the saved copy first. So after a deploy, a browser that has used the site may show
  the **previous version once**, and the new one after a reload. `upload_site.py` already suits it:
  `service-worker.js` is uploaded with `no-cache`, and old `_app/immutable/` files are kept.
- **Outside services.** Legend scanning (Tesseract.js) downloads its code and its language data
  from a public CDN (`cdn.jsdelivr.net`) in the user's browser. The drawing itself isn't sent. This isn't
  changed here, but affects working offline and a future Content Security Policy.

**Python files** (in `take-off-backend`)

- `scripts/dev/upload_site.py` and `stack_outputs.py`:
  - `--ambient-credentials` uses the credentials in the environment instead of a profile (for GitHub
    Actions). It is refused for prod, which asks for a typed confirmation;
  - only the Site, Api and Auth stacks are read, by name, so the pipeline needs no permission to list
    stacks. CloudFormation returns an error for a stack that doesn't exist: the script gives its usual
    "not deployed" message instead;
  - after a successful upload, if `GITHUB_OUTPUT` is set, `site-url` (the Site stack's `SiteUrl`) is
    written to that file.
- `.github/actions/deploy-site/action.yml`: a composite action that installs uv, installs only the locked
  main packages (`uv sync --locked --no-default-groups`, so no dev tools or Lambda packages), and runs
  `upload_site.py <env> <build dir> --ambient-credentials` from its own commit with `uv run --no-sync`
  (a plain `uv run` would install the other groups). Its output is `site-url`.
  `take-off-backend`'s Actions settings must allow access from the organisation's repositories. That
  works because both are private with the same owner, and it lets the workflows of every private
  repository in `PentlandForge` read `take-off-backend`.
- `infra/takeoff_infra/stacks/site.py`: the distribution is tagged `takeoff:env=<env>`.
- `infra/takeoff_infra/access.py`:
  - the new policy `Takeoff-site-deploy-dev` (above);
  - `Takeoff-devops-scripts` gets read access for the integration tests: `iam:GetRole`,
    `iam:ListAttachedRolePolicies`, `iam:ListRolePolicies` and `iam:SimulatePrincipalPolicy` on
    `role/TakeoffSiteDeploy-*`, and `iam:GetOpenIDConnectProvider` on the provider. New global actions
    are added to `DEVOPS_GLOBAL_EXEMPT_ACTIONS`. If the policy reaches IAM's size limit, see
    [Deploying](#deploying).
- `infra/policies/TakeoffSiteDeploy-dev-trust.json`: the trust policy, kept for the administrator and
  the tests. It holds no secrets.
- `tests/integration/test_site.py`: the test below. The docstring, which says the checks pass with the
  placeholder, is updated: the new test needs the SPA.

**AWS resources:** the GitHub OIDC provider and the `TakeoffSiteDeploy-dev` role (by the
administrator); the `Takeoff-site-deploy-dev` policy; a tag on the distribution.

In this order:

1. **Review the SPA repository.** Done on 2026-11-29 (above). Agree this stage before any code is
   written. If `main` has changed much by then, check the table again.
2. Write the `take-off-backend` changes; `just check`; commit and push, so that what is deployed is in
   the history.
3. `takeoff-admin`: `just deploy-access`. `takeoff-devops`: `just deploy dev` (tags the distribution).
4. Check `sub` again (above); if it has changed, update the trust policy file first.
   **Administrator:** create the OIDC provider and the `TakeoffSiteDeploy-dev` role with the trust
   policy from step 2, and attach `Takeoff-site-deploy-dev` as its only policy. Maximum session
   1 hour.
5. In `take-off-backend`'s Settings → Actions → General → Access, allow repositories in the
   organisation. (It allows none at present.)
6. In the SPA repository, on a branch: change the build settings, add `deploy.yml` and delete
   `unit-tests.yml`. The pull request runs `check` only.
7. Agree with the other people who can push: changes to `main` go through a pull request with a passing
   `check`, with no force pushes.
8. Merge. The push to `main` deploys the SPA to dev. Ask the authors of open pull requests (8 on
   2026-11-30) to merge `main` into their branches: until they do, each push to one still runs
   `unit-tests.yml`.
9. `just integration dev`, then the manual / sanity checks below.

From here on, don't run `just upload-site` for dev in routine work: the pipeline deploys the SPA. After
a server-side deploy that changes a setting in `config.json`, run the workflow by hand. The placeholder
stays in the repository until the end of Stage 8, which uses it as a reference.

**Automated tests**

- SPA: `check` runs its existing unit tests (Vitest).
- Unit (`tests/unit/test_upload_site.py`): `--ambient-credentials` uses no profile and is refused for
  prod; only the three stacks are read; a stack that doesn't exist gives the "not deployed" message
  before any upload; `site-url` is written only when `GITHUB_OUTPUT` is set.
- Infra (`tests/infra/test_access.py`): `Takeoff-site-deploy-dev` allows exactly the actions above, on
  dev's resources only; every policy stays within IAM's size limit and the template within
  CloudFormation's; the trust policy file has exact `aud`, `sub`, `repository_id` and `ref` values and
  no wildcards; no name or ARN that `Takeoff-cf-exec` may manage matches `TakeoffSiteDeploy-dev`.
- Infra (`tests/infra/test_site.py`): the distribution has the tag.
- Pipeline, after each deploy (a step in `deploy.yml`, using `site-url`): the site returns 200;
  `_app/version.json` has the deployed commit; `config.json` is for dev and has `apiOrigin`.
- Integration (`tests/integration/test_site.py`): the page's `_app/immutable/` files return 200 with
  their own content type (not the fallback HTML) and a one-year cache. This needs the SPA: it fails, with
  a message that says so, if the page refers to no such files (for example, the placeholder).
- Integration (`tests/integration/test_access.py`):
  - The deployed role's trust policy matches the file, and `Takeoff-site-deploy-dev` is its only policy.
  - The OIDC provider's only audience is `sts.amazonaws.com`.
  - In the policy simulator, the role may write to dev's site bucket, and is refused dev's data bucket,
    test's and prod's site buckets, `lambda:UpdateFunctionCode`, `dynamodb:GetItem` and
    `iam:PassRole`.

**Manual / sanity checks**

- In a browser, the dev site shows the real SPA. `/table`, `/annotation` and `/specification` work as deep
  links and when refreshed (HR-2).
- The SPA's existing features still work on the dev site:
  - load a PDF with several pages; scan a legend (OCR); add count marks, a room annotation, a distance and
    an area;
  - the Quote (`/table`) shows the items, and a price can be found in a catalogue;
  - the annotations report and the specification reader work;
  - download the marked-up PDF and the counts CSV;
  - close and reopen the browser: the project is still there;
  - the browser offers to install the app. Load the site twice (the service worker doesn't save the page
    itself on the first visit), then switch the network off: it still loads.
- A change merged to `main` is live in dev with no manual step, and a page already open still works. A
  browser that has used the site shows the change after a reload (service worker, above).
- A pull request runs `check` and doesn't deploy. A failing test stops a deploy.
- **The trust policy holds:** on another branch, a temporary workflow that tries to assume the role is
  refused (`AccessDenied`). Delete the branch afterwards.
- Revert a commit on `main`: the previous version returns.
- GitHub has no AWS keys in its secrets.

---

## Stage 8: SPA sign-in and API integration

**Status: complete (2026-12-08).** Deployed to dev (`take-off-backend` commit `9e63f16`;
`Take-off` commit `ab4e1a8`, pull request 297); all the Stage 8 automated tests and manual / sanity
checks pass. `site_placeholder/` was deleted in `take-off-backend` commit `79e283d`.

**Goal:** AU-1, AU-5, AP-1, AP-3 and AZ-1 in the real SPA. The SPA uses the authentication services and
API already deployed: users sign in and out with Cognito (Stage 4), and the SPA calls the API with their
access token (Stage 5) and handles users who aren't authorised (Stage 6).

Stages 9 to 24 can then be tried in the real SPA as their API routes are added.

**Before this stage:** Stage 7 is done, so merging to the SPA's `main` deploys it to dev. No
administrator, `just deploy-access` or `just deploy` is needed. Stages 4.1 and 4.2 aren't needed: managed
login shows the Google and Facebook buttons once they are switched on.

The manual checks need two email accounts in dev's User Pool: one approved with `just allow-user dev
<email>`, and one that isn't approved. Each tester signs in in their own browser profile.

**Working offline is not possible from this stage until Stage 26 (AD-38).** Since Stage 7 the SPA
has worked offline, but from this stage it needs the network to start and to stay signed in. This is
accepted; Stage 26 explains why and brings offline use back.

**The SPA repository** (checked again on 2026-12-03, at `main` commit `2d49e6f`; Stage 7 has the full
review):

| Item | What was found |
| --- | --- |
| Routes | `/`, `/table`, `/annotation`, `/specification`. This stage adds `/auth/callback` |
| Sign-in and server calls | None. Its only network use is Tesseract.js's code and language data from `cdn.jsdelivr.net`, and a link that opens a Gmail draft |
| Saved work | In the browser, in `localStorage` and IndexedDB (listed in Stage 10), shared by everyone who uses that browser |
| Unit tests | Vitest with jsdom (`npm run test`), run by `check` |
| Local server | `npm run dev`, on Vite's default port 5173; `strictPort` isn't set |

**How the SPA saves its work in the browser doesn't change in this stage.** Stage 10 keeps it separate
for each user.

**Until Stage 10 is done:** anyone who signs in on a browser sees the work saved there by whoever used
it before, whatever account they used. In dev, each tester uses their own browser profile.

**SPA changes** (in the SPA repository)

The placeholder's JavaScript (`site_placeholder/index.html`) is the working reference. Its sign-in,
sign-out and API call are moved into TypeScript modules (names and folders follow the repository):

- **Settings:** load `/config.json` once at startup, before anything else. If it is missing or has no
  `apiOrigin`, `spaClientId` or `loginDomain`, show an error page. On the site, a missing file returns
  the SPA's page with status 200 (CloudFront's fallback for deep links), so a reply that isn't a JSON
  object counts as missing.
- **Sign-in:** authorization-code grant with PKCE and `state`, as in the placeholder, with scopes
  `openid email profile`. The callback route is exactly `/auth/callback`, with no trailing slash, which
  must match the SPA app client's setting. It removes the code from the address bar, checks `state`,
  exchanges the code, and returns the user to the page they first asked for. Only a path on this site is
  accepted.
- **Tokens:** kept in `sessionStorage` only. Never in `localStorage`, cookies, URLs or logs. So each
  tab signs in separately: a new tab, including a deep link opened in one, goes through sign-in, which
  Cognito usually completes without asking again while its own session lasts.
- **Sign-out:** revokes the refresh token at `/oauth2/revoke` (revocation is on for the SPA client), so
  it can't be used again. If that fails, for example offline, sign-out carries on. It then removes the
  tokens and goes to `/logout` with the SPA client ID and the sign-out URL `<site origin>/`. It leaves
  the work saved in the browser, and the SVG cache (AD-13), alone.
- **Token refresh** (new; the placeholder has none): access tokens last an hour, so the SPA exchanges
  the refresh token at `/oauth2/token` shortly before expiry, or once after a 401 and then retries the
  call. Calls made at the same time share one refresh. If it fails, the user signs in again.
- **API client:** one module makes every API call. It adds a path starting with `/` to `apiOrigin`, and
  sends the **access token** (AD-33) to that origin only. It handles:

  | Response | What the SPA does |
  | --- | --- |
  | 401 | Refresh once and retry, then ask the user to sign in |
  | 403, code `access_denied` | Show "your account has no access", with *Sign out* (AZ-1) |
  | 429, 503 | Retry a few times, waiting longer each time, then show an error |
  | Other errors | Show an error, using `error.message` from the shared shape |
  | No response | Show a connection error |

- **Route guard:** every page except sign-in, the callback and error pages needs a signed-in,
  authorised user (AU-1). After sign-in the SPA calls `GET /v1/projects`: 200 means authorised. The
  guard is for the user's benefit; the API is what protects data.
- **Who is signed in:** name or email address from the ID token, for display only. Neither may be
  assumed to be there (AD-30).
- **Service worker:** `src/service-worker.ts` doesn't handle requests for `/config.json` or
  `/auth/callback` (whatever the query string): they go straight to the network, and are never read from
  or written to its cache. At present it saves every successful same-origin `GET`, so old settings could
  be used, and sign-in codes would be kept in the browser's cache. It also leaves `/config.json` out of
  the files it saves when it is installed: `files` from `$service-worker` lists everything in
  `static/`, which includes a local `static/config.json`. Both rules (which requests it handles, and
  which files it saves when installed) are plain functions in their own module, which doesn't import
  `$service-worker`, so unit tests call them directly. `src/service-worker.ts` only calls them.
- **Local development:** `http://localhost:5173` is already allowed in dev, by CORS and by Cognito.
  `just site-config dev <file>` writes the settings to `static/config.json` in the SPA repository,
  which `.gitignore` gets a new entry for. `upload_site.py` ignores any `config.json` in a build.
  `vite.config.ts` sets `server.strictPort: true`, so the development server fails rather than moving
  to another port, where Cognito and CORS would refuse sign-in.
- **`deploy.yml`:** the `deploy-site` pin is updated to the `take-off-backend` commit from step 1, so
  the pipeline writes the smaller `config.json`. The *Check the live site* step also checks that
  `spaClientId` and `loginDomain` in the live `config.json` are non-empty strings, since without them
  the SPA shows its error page.

Merge these changes as **one pull request**, so that dev never has only part of them.

**Python files** (in `take-off-backend`)

- `scripts/dev/upload_site.py`:
  - `--config-only <file>` writes `config.json` to a file and uploads nothing. `build_dir` becomes
    optional: it is required without `--config-only`, and not allowed with it. The settings come from
    the stack outputs, so it still needs AWS credentials (`just login`). It reads only the Api and Auth
    stacks' outputs, so a missing Site stack doesn't stop it, and it doesn't write the site URL output;
  - `config.json` no longer has `userPoolId` or `region` (added in Stage 4). The SPA doesn't use them:
    its sign-in needs only `loginDomain` and `spaClientId`, and it doesn't check tokens itself. It keeps
    `environment`, `apiOrigin`, `spaClientId` and `loginDomain`. A missing `UserPoolId` output no
    longer stops an upload. Any of them can be added back when the SPA needs it.
- `justfile`: `just site-config <env> <file>`, which runs `upload_site.py <env> --config-only <file>`.
  Run `just login` first.
- `tests/unit/test_upload_site.py` and `tests/integration/test_site.py`: the tests below.
- `site_placeholder/` and what refers to it in `README.md` are deleted at the end of the stage, once
  the checks pass, so that it can't be uploaded over the SPA by mistake. From then on, the browser
  checks in earlier stages that use the placeholder (for example its sign-in, in Stages 4 to 7, and
  in the deferred Stages 4.1 and 4.2) no longer work as written.

**AWS resources:** none.

In this order:

1. Write the `take-off-backend` changes; `just check`; commit and push.
2. In the SPA repository, on a branch: write the SPA changes and their tests, and try them locally with
   `just site-config dev <SPA repository>/static/config.json`.
3. Open a pull request, which runs `check`. Merge it when `check` passes. The push to `main` deploys the
   SPA to dev.
4. `just integration dev`, then the manual / sanity checks below.
5. Delete `site_placeholder/`.

**Automated tests**

- SPA unit tests (Vitest, run by `check`, with no AWS access):
  - sign-in: the authorize URL has the PKCE challenge, `state` and exact redirect URI; a wrong or
    missing `state` is refused; an error from Cognito is shown; the return path can't lead to another
    site;
  - sign-out revokes the refresh token, still signs out if that fails, removes the tokens and uses the
    exact sign-out URL;
  - refresh: before expiry, once after a 401, once for simultaneous calls, and sign-in again if it
    fails;
  - API client: the URL is `apiOrigin` plus the path; the access token, not the ID token, is sent, and
    never to another origin; each response in the table above;
  - route guard: signed out, signed in, and signed in without access; an ID token with no `email`;
  - a missing or incomplete `config.json`, or a reply that isn't JSON (the site's fallback page), shows
    the error page;
  - the service worker's rules, called directly: it neither answers nor saves `/config.json` or
    `/auth/callback?code=…`, doesn't save `/config.json` when it is installed even if `static/` has
    one, and still handles the site's other files.
- Unit (`tests/unit/test_upload_site.py`):
  - `--config-only` writes the same `config.json`, uploads nothing and writes no site URL output;
  - with `--config-only`, a missing Site stack is no error;
  - `build_dir` is refused with `--config-only` and required without it;
  - `config.json` has exactly `environment`, `apiOrigin`, `spaClientId` and `loginDomain`;
  - `UserPoolId` is dropped from the missing-output test.
- Integration (`tests/integration/test_site.py`): `/auth/callback` returns the SPA page; the checks of
  `userPoolId` and `region` in the live `config.json` are removed.

**Manual / sanity checks**

- In a browser, on the dev site:
  - Signed out, any page leads to sign-in, and a deep link is returned to after sign-in. A page refresh
    stays signed in.
  - An approved user reaches the app. In the browser's network panel, `GET /v1/projects` goes to
    `apiOrigin` and returns 200.
  - A user who isn't approved is shown that the account has no access, and can sign out.
  - After sign-in and a reload, the browser's cache storage has no `/config.json` or `/auth/callback`
    entry.
  - After sign-out, the tokens are gone from session storage, and *Back* leads to sign-in, not to the
    app. (The work saved in the browser is still there for whoever signs in next, until Stage 10.)
  - A new tab opened on a deep link goes through sign-in, usually without asking again, and reaches
    that page.
  - Remove a signed-in tester with `just revoke-user`: their next API call shows no access. Approve them
    again.
  - Leave the app open for more than an hour, then use it: it refreshes and the call succeeds.
- The SPA's existing features still work for a signed-in user (the list in Stage 7's checks, apart
  from working offline, which waits for Stage 26).

---

## Stage 8.1: CloudFront signed-cookie spike

**Status: complete (2026-12-08).** The scratch app was on the `take-off-backend` branch
`spike/signed-cookies` (`spike/`), never committed. Its helper, `spike/spike.py`, made the key and the
cookies with Python's `cryptography` instead of `openssl`, uploaded the test files with boto3 instead
of `aws s3 cp`, and ran every check below, plus one for an expired cookie. The stack and its bucket
have been destroyed, and the branch, the scratch files and the key deleted.

**Results (2026-12-08): all 10 checks pass**, so CloudFront behaves as AD-39 assumes and Stages 8.2
and 8.3 need no change:

- without cookies, `/` and an `_app/` file get 403 with the `/signin` page, so the error responses
  apply to CloudFront's own 403, and the error page is fetched through the public `/signin*`
  behaviour;
- `/signin` gets 200 without cookies;
- with the cookie, `/`, the route object `table` and the `_app/` file are served;
- with the cookie, a missing key gets 403 with the `/signin` page;
- a policy for another resource, or with a later expiry, sent with the original signature gets 403,
  and so does an expired cookie.

**Goal:** confirm that CloudFront behaves as AD-39 assumes, before any code for it is written. Stages
8.2 and 8.3 depend on these results.

**Before this stage:** Stage 8 is complete. The spike uses only the access already set up in Stages
0 and 0.1: `takeoff-devops` can deploy `Takeoff-*` stacks through the CDK bootstrap roles, and
`Takeoff-cf-exec` allows `cloudfront:*`. The administrator has nothing to do.

**What it builds.** A scratch copy of the Site stack in dev, with a key group on the default
behaviour, the public `/signin*` behaviour of Stage 8.2, and Stage 8.3's error responses (403 and 404
serve `/signin` with status 403 and a zero TTL), and a signed cookie made by hand.

- `deploy.py` accepts only `dev`, `test` and `prod`, and a copy under dev's names would clash with the
  real Site stack. So the spike is a small scratch CDK app on a branch of `take-off-backend`, deployed
  by `takeoff-devops` with `npx cdk deploy` and destroyed with `npx cdk destroy`. Its names must fit
  what the IAM policies allow: the stack `Takeoff-spike-Site`, and the bucket
  `takeoff-spike-site-<account>`, which `Takeoff-devops-scripts` may write to (`takeoff-*-site-*`). It
  reuses `SiteStack`'s code where it can, with a key made by `openssl genrsa` that never leaves the
  machine.
- Upload `index.html`, `signin` and `table` (any small HTML pages that can be told apart) and one file
  under `_app/` with `aws s3 cp`, as `text/html` or its own type.
- Make the cookie by hand: a custom policy for `https://<distribution domain>/*` an hour ahead, signed
  with `openssl dgst -sha1 -sign`, then encoded as CloudFront expects (Base64 with `+`, `=` and `/`
  replaced by `-`, `_` and `~`). Send it with `curl -b`.

The branch is never merged: it is deleted when the stage is done, with the key.

**Python files:** none in `main`. **AWS resources:** none left behind.

In this order:

1. Write the scratch app on a branch, and make the key.
2. `takeoff-devops`: `npx cdk deploy` the scratch app, then upload the files above.
3. The checks below.
4. `takeoff-devops`: `npx cdk destroy`. Check that the stack and the bucket are gone. Delete the
   branch and the key.
5. Write the results in this stage's status. If anything differed, change Stages 8.2 and 8.3 (and
   AD-39 if needed) before either is started.

**Automated tests:** none. The spike leaves no code behind.

**Manual / sanity checks** (with `curl`)

- Without cookies, `/` and the `_app/` file return 403 with the `/signin` page, so the error responses
  apply to CloudFront's own 403.
- The error page is served through the public `/signin*` behaviour: `/signin` returns 200 without
  cookies.
- With the cookie, `/` and the route object (key `table`) return their pages.
- With the cookie, a missing key returns 403 with the `/signin` page.
- A changed `CloudFront-Policy` (another resource, or a later expiry) with the same signature gets 403.

---

## Stage 8.2: Sign-in page and site cookies

**Status: complete (2026-12-09).** Deployed to dev (`take-off-backend` commits `7e8f579`, `ec91248`
for dev's key, and `9d248a6`, which removed `/auth/callback`; the SPA's pull request #298).
`just integration dev` passes, and so do the manual / sanity checks.

**Goal:** the first half of HR-3 (AD-39). The API issues CloudFront signed cookies to approved users,
and sign-in moves to a small sign-in page that gets them. The site stays public in this stage: only a
small check path needs the cookies, to show that CloudFront accepts them. Stage 8.3 then closes the
site.

**Before this stage:** Stage 8.1 is complete: the spike has confirmed how CloudFront behaves, and this
stage and Stage 8.3 have been corrected for anything it found. Stage 8 is complete, including its
manual checks and the deletion of `site_placeholder/`. `takeoff-admin` is available for `just deploy-access`. The administrator has
nothing to do. Claude has read and write access to the SPA repository.

**What changes for visitors**

| Visitor | Before | After |
| --- | --- | --- |
| Not signed in | Downloads the SPA, which sends them to sign in | Downloads the SPA, which sends them to the sign-in page, which sends them to sign in |
| Signed in, not approved | Downloads the SPA, which shows that the account has no access | Downloads the SPA, which sends them to the sign-in page. After sign-in, it shows that the account has no access, with *Sign out* |
| Signed in and approved | Downloads the SPA | Downloads the SPA, and also has the signed cookies |

**How it works**

- **The distribution.**

  | Paths | Signed cookies needed |
  | --- | --- |
  | `/signin` and `/signin/*` (one behaviour, pattern `/signin*`): the sign-in page and its files | No |
  | `/config.json`, `/robots.txt`, `/_app/version.json`, `/manifest.webmanifest`, `/icons/*` | No |
  | `/_check/*` (this stage only): one small file that shows the cookies work | Yes |
  | Everything else (the default behaviour): `/`, `index.html`, the route pages, `_app/*`, `service-worker.js` | Not yet: yes from Stage 8.3 |

  The public behaviours are added now, so that Stage 8.3 only has to put the key group on the default
  behaviour. The key group, with one public key, is on `/_check/*` only. `_app/version.json` stays
  public so the pipeline can check which commit is live; it holds only the commit ID. The manifest and
  its icons are public because browsers fetch the manifest without cookies, and they hold nothing that
  needs protecting. The error responses don't change in this stage: 403 and 404 still serve
  `/index.html` with status 200.
- **The check file.** `upload_site.py` writes `_check/ok.txt`, a short fixed text, with `no-cache`, on
  every upload, as it writes `config.json`. With valid cookies, `/_check/ok.txt` returns that text.
  Without them, CloudFront refuses the request with 403 itself, before anything is read from S3, and
  the response never holds the text (in this stage the error responses turn the 403 into the SPA's
  page). Stage 8.3 removes the behaviour and the file.
- **Deep links.** From Stage 8.3 a missing key leads to the sign-in page, so each app route needs its
  own object. The SPA prerenders its routes (`table.html` for `/table`, and so on), and
  `upload_site.py` also uploads each top-level `<name>.html` other than `index.html` and the SPA's
  fallback page as the key `<name>`, as `text/html` with `no-cache`. `/`, `/table`, `/annotation` and
  `/specification` then work as deep links. The sign-in page's own `signin.html` becomes the key
  `signin` by the same rule, which is how `/signin`, Cognito's callback URL, is served. Route objects
  count as part of the build, so the next
  upload doesn't delete them, and the object of a route that has been removed is deleted. **A future
  route with a parameter in its path** (for example a project ID) can't be uploaded this way: give it a
  query string instead, or revisit this when one is added.
- **The fallback page.** With `prerender = true`, adapter-static writes the prerendered `/` as
  `index.html`, which is also the name of the Stage 8 fallback page, and the two clash. The fallback is
  therefore `200.html` (it is used only by `npm run preview`). Every page also refers to the app's files
  from the site's root (`paths.relative: false`), so a page still works when it is served at a nested
  path.
- **The sign-in page** is small and built separately from the app: `signin.html`, with its files under
  `signin/`, including its own copy of the favicon. It refers only to `/signin/…` (absolute paths) and
  `/config.json`, because from Stage 8.3 it is also served at other paths as the error page. It reuses
  the Stage 8 sign-in modules (`src/lib/auth/`, which import nothing from SvelteKit), and takes over the
  app's sign-in:
  1. It loads `/config.json`, and shows the error page if it is missing or incomplete (as in Stage 8).
  2. The **return path** is the `return` query parameter if the page is served at `/signin` and has
     one, otherwise the path and query string the page was served at (at any other path, `return` is
     part of that query string, not read). Only a path on this site is accepted (as in Stage 8). The
     query string is kept, so that routes given a query string instead of a path parameter come back
     intact.
  3. If the tab has no tokens, it starts sign-in (PKCE and `state`, as in Stage 8). Cognito's
     callback URL becomes **`<site origin>/signin`** (it was `/auth/callback`).
  4. On `/signin?code=…` it checks `state`, exchanges the code, removes it from the address bar, and
     keeps the tokens in `sessionStorage`, as in Stage 8.
  5. It calls `POST /v1/site-cookies` with the access token:

     | Response | What the page does |
     | --- | --- |
     | 200 | Sets the cookies (below), then `location.replace(<return path>)` |
     | 403, code `access_denied` | Shows that the account has no access, with *Sign out* (AZ-1) |
     | 401 | Refreshes once and retries, then signs in again |
     | 429, 503, other errors, no response | As Stage 8's API client |

  6. **Loop guard.** If it is reached at the same return path again within a minute of setting the
     cookies, that path isn't a page of the app: it shows "page not found", with a link to `/`. When it
     sets the cookies, it keeps the return path and the time in `sessionStorage`, so the guard never
     needs to read the cookies. The loop can only happen from Stage 8.3, when the page is also the
     error page, but the guard is built and tested with the rest of the page.
- **`POST /v1/site-cookies`** (the API Lambda). The JWT authorizer and the Stage 6 authorisation
  middleware run first, so only an authorised `sub` reaches it. It builds a CloudFront custom policy
  for `https://<site host>/*` with `DateLessThan` one hour ahead, signs it with the private key (RSA
  with SHA-1, which CloudFront requires), and returns, with `Cache-Control: no-store`:

  ```json
  {"cookies": {"CloudFront-Policy": "…", "CloudFront-Signature": "…", "CloudFront-Key-Pair-Id": "…"},
   "expires": 1765200000}
  ```

  It logs the `sub`, never the cookie values. The site host comes from the Api stack's `site_origin`,
  already passed in for CORS. The key pair ID is the public key's ID, from the Site stack.
- **The cookies** are set by the sign-in page with `document.cookie`: `Secure; SameSite=Lax; Path=/`,
  with `Max-Age` up to `expires` and no `Domain` (host-only). They can't be `HttpOnly`: the API is on
  its own origin, so it can't set a cookie for the site (AD-39). `Lax`, not `Strict`, so that a deep
  link opened from an email or another site still sends them. They aren't Cognito tokens, which stay in
  `sessionStorage` only, as Stage 8 requires. Renewing them, and deleting them at sign-out, come in
  Stage 8.3, when they start to matter.
- **The route guard.** A tab without tokens is sent to `/signin?return=<path and query>`, instead of
  starting sign-in itself, with `location.replace`, so the app's page isn't left in the tab's history.
  A new tab on a deep link therefore goes through the sign-in page, and
  Cognito usually completes sign-in without asking again, as in Stage 8. Cognito's sign-out URL stays
  `<site origin>/`.
- **Service worker.** It doesn't handle `/signin` or `/signin/*` requests (they go to the network and
  are never cached; this replaces the Stage 8 rule for `/auth/callback`), and doesn't save them when it
  is installed.
- **The signing key** is RSA 2048, one per environment. `just set-site-key <env>` makes it: the private
  key goes to Secrets Manager as `takeoff/<env>/site-cookie-key`, and the public key to
  `infra/site_keys/<env>.pem`, which is committed (it isn't secret). The private key is never written
  to disk or printed. The API Lambda reads it once per cold start.
  - **`--replace`** is for a lost or leaked key. Between putting the new private key in the secret and
    deploying the new public key, new cookies are signed with a key CloudFront doesn't know, so they
    are refused: run `just deploy <env>` straight after. The deploy also ends every cookie issued with
    the old key.
  - **Rotation** isn't built in this stage. It must switch the private key and the key pair ID the API
    uses at the same time, and keep the old public key in the key group for an hour after. The Api
    stack imports the key pair ID from the Site stack, and CloudFormation won't change or remove an
    export while another stack uses it, so rotation needs one deploy that keeps the old export (CDK's
    `export_value`). Plan it when it is needed.
- **Local development.** `npm run dev` has no CloudFront, so the cookies aren't needed there. The
  sign-in page still asks for them, which checks approval. SvelteKit's dev server handles every path
  itself, so a small Vite plugin in `vite.config.ts` serves the sign-in page at `/signin` before
  SvelteKit's router does. `http://localhost:5173/signin` replaces `/auth/callback` in dev's callback
  URLs (from `cors_origins`, as now).

**Residency (NF-6, AD-22).** No code runs at the edge: CloudFront checks the cookies itself. The key
and the Lambda that signs with it are in `eu-west-2`. CloudFront still caches the SPA's files at edge
locations.

**SPA changes** (in the SPA repository)

- **The sign-in page** (`src/signin/` or similar, following the repository): as above. SvelteKit owns
  the inputs of its own build, so the page is built by a second `vite build` with its own config (for
  example `vite.signin.config.ts`), which `npm run build` runs after SvelteKit's build. It writes
  `build/signin.html` and `build/signin/assets/`, and must not empty `build/` (`emptyOutDir: false`).
  It imports the Stage 8 sign-in modules, not the app. The Vite plugin that serves it in `npm run dev`,
  as above.
- `src/routes/+layout.ts`: `export const prerender = true`, with `ssr = false` as now, so the build
  has a page for each route. `svelte.config.js`: the fallback `200.html` and `paths.relative: false`,
  as above.
- The `/auth/callback` route is removed, and `CALLBACK_PATH` in `src/lib/auth/auth.ts` becomes
  `/signin`. The route guard sends a tab without tokens to `/signin?return=<path and query>`, replacing
  the page in the tab's history.
- `src/lib/service-worker-rules.ts`: the `/signin` rules above, replacing the `/auth/callback` rule.
- `deploy.yml`: the `deploy-site` pin is updated to the step 1 commit. *Check the live site* also
  checks that `/signin` returns 200 and HTML. `/` still returns 200 in this stage.

**Python files** (in `take-off-backend`)

- `infra/takeoff_infra/stacks/site.py`:
  - a CloudFront public key from `infra/site_keys/<env>.pem` (`site_keys.py`: a placeholder if the
    file is missing, which `deploy.py` refuses to deploy, with a message saying to run
    `just set-site-key <env>`, so that `just check` still works for an environment without a key),
    named with a hash of the key (a new key replaces the resource), and a key group holding it;
  - the public behaviours (`PUBLIC_PATHS`, as in the table above), with the same S3 origin and no
    key group;
  - the `/_check/*` behaviour, with the same S3 origin and the key group (`CHECK_PATH`, removed in
    Stage 8.3);
  - the default behaviour and the error responses unchanged;
  - output `SiteKeyPairId`; the module's docstring.
- `infra/takeoff_infra/environment.py`: the Api stack gets the key pair ID from the Site stack.
- `infra/takeoff_infra/stacks/api.py`: the API Lambda gets `SITE_ORIGIN`, `SITE_KEY_PAIR_ID` and
  `SITE_COOKIE_KEY_SECRET`, and `secretsmanager:GetSecretValue` on this environment's key secret only.
- `infra/takeoff_infra/stacks/auth.py`: `CALLBACK_PATH` becomes `/signin`. In step 1 the SPA client
  has both callback URLs, so the deployed SPA keeps working; step 5 removes `/auth/callback`.
- `lambdas/api/cloudfront_cookies.py`: builds and signs the policy, and encodes it the way CloudFront
  expects (Base64 with `+`, `=` and `/` replaced by `-`, `_` and `~`). Uses `cryptography`.
- `lambdas/api/site_cookies.py`: the `POST /v1/site-cookies` route, included in `lambdas/api/handler.py`.
  If the key can't be read, it returns 503 with the code `service_unavailable`.
- `pyproject.toml`: `cryptography` in the `lambda` dependency group (AD-23; it publishes Linux arm64
  wheels).
- `scripts/ops/set_site_key.py` and `just set-site-key <env>`: makes the key pair as above. It stops if
  the secret already exists, unless `--replace`. Account check and prod confirmation as in
  `set_idp_secrets.py`.
- `scripts/dev/upload_site.py`: uploads the route objects, and counts them as part of the build; the
  sign-in page's hashed files under `signin/assets/` get the long cache, and old ones are kept, as for
  `_app/immutable/`; writes `_check/ok.txt`.
- `infra/takeoff_infra/access.py`: `Takeoff-boundary` gets `secretsmanager:GetSecretValue` on
  `secret:takeoff/*/site-cookie-key-*`, in `eu-west-2`. `Takeoff-devops-scripts` may run the policy
  simulator on the Api stack's roles (`role/Takeoff-*-Api-*`), for the integration test of the API
  Lambda's access. `Takeoff-cf-exec` already allows
  `cloudfront:*`, and `Takeoff-devops-scripts` already allows creating and writing secrets under
  `takeoff/*`.
- `README.md` (in `take-off-backend`): the signing key, `set_site_key.py` and its recipe.
- `tests/resource_coverage.py`: the public key and key group map to the cookie check test in
  `tests/integration/test_site.py`. Whatever maps to `test_sign_in_callback_returns_spa`, which is
  replaced, maps to its replacement.

**AWS resources:** a CloudFront public key and key group; the distribution's new behaviours; the
`takeoff/dev/site-cookie-key` secret; the API Lambda's new permission.

In this order:

1. Write the `take-off-backend` changes, with both callback URLs; `just check`; commit and push.
2. `takeoff-devops`: `just set-site-key dev`; commit `infra/site_keys/dev.pem`. `takeoff-admin`:
   `just deploy-access`. `takeoff-devops`: `just deploy dev`. The SPA still works as before.
3. In the SPA repository, on a branch: the SPA changes and their tests. Open a pull request, which
   runs `check`, and merge it when it passes. The push to `main` deploys the sign-in page, the route
   objects and the check file.
4. Check in a browser that sign-in through `/signin` works and `POST /v1/site-cookies` returns 200.
5. `take-off-backend`: remove `/auth/callback` from the callback URLs; `just check`; commit and push;
   `just deploy dev`.
6. `just integration dev`, then the manual / sanity checks below.

**Automated tests**

- SPA unit tests (Vitest, run by `check`):
  - the sign-in page: each response in the table above; the return path is the `return` parameter
    (at `/signin` only) or the page's own path and query string, and can't lead to another site; the
    loop guard, which uses the path and time kept in `sessionStorage`, not the cookies; it never loads
    anything under `_app/`;
  - the cookies are set with exactly `Secure; SameSite=Lax; Path=/` and the right `Max-Age`, with no
    `Domain`;
  - the route guard sends a tab without tokens to `/signin?return=<path and query>`;
  - the service worker's rules: `/signin` and `/signin/*` are neither answered nor saved.
- Infra (`tests/infra/test_site.py`): the public key comes from the environment's `.pem` file, or is
  the placeholder if there is none, and its name holds a hash of the key; the
  public behaviours are exactly those in the table, with no key group; `/_check/*` has the key group;
  the default behaviour has no key group yet, and the error responses are unchanged; no behaviour has
  CloudFront Functions or Lambda@Edge.
- Infra (`tests/infra/test_api.py`): the API Lambda has the three settings and may read only its own
  environment's key secret.
- Infra (`tests/infra/test_auth.py`): the SPA client's callback URLs end in `/signin` only (in step 1,
  in `/signin` or `/auth/callback`).
- Infra (`tests/infra/test_access.py`): the new boundary statement, limited to `eu-west-2`.
- Unit (`tests/unit/test_cloudfront_cookies.py`): the policy names exactly `https://<site host>/*` and
  an expiry one hour ahead; the encoding; the signature verifies with the public key; the key is read
  once per cold start.
- Unit (`tests/unit/test_api_handler.py`): an unauthorised caller gets 403 and `access_denied` from
  `POST /v1/site-cookies`, and no cookie is made; an unreadable key gives 503; the response has
  `no-store`; the logs have no cookie values.
- Unit (`tests/unit/test_set_site_key.py`, with moto): the secret and the `.pem` file are written; the
  private key isn't on disk or in the output; an existing secret stops it without `--replace`; prod
  needs the typed confirmation.
- Unit (`tests/unit/test_upload_site.py`): route objects are uploaded as `text/html` with `no-cache`;
  `signin.html` is uploaded as the key `signin`; `index.html` and the fallback page get no route
  object; a route object isn't deleted by the next
  upload, and a removed route's object is; `signin/assets/` files get the long cache and old ones are
  kept; `_check/ok.txt` is written.
- Integration (`tests/integration/test_site.py`):
  - `/signin` returns 200 and the sign-in page; `/table` returns the SPA's page; `/config.json`,
    `/_app/version.json` and `/manifest.webmanifest` return 200;
  - `test_user` gets cookies from `POST /v1/site-cookies`, expiring in about an hour. With them,
    `/_check/ok.txt` returns its text; without them, the response never holds it;
  - a changed `CloudFront-Policy` (another resource, or a later expiry) with the same signature never
    gets the text;
  - `unlisted_test_user` gets 403 and `access_denied`, and no cookies.
- Integration (`tests/integration/test_access.py`): in the policy simulator, the API Lambda's role may
  read dev's key secret, and is refused test's and prod's.

**Manual / sanity checks**

- In a private window, signed out, open a deep link: the SPA sends you to `/signin`, then to sign in,
  and you reach the deep link. The three cookies are there, with the attributes above.
- With `curl` and the three cookie values copied from the browser's developer tools,
  `/_check/ok.txt` returns its text; without them, or with one value changed, it doesn't. Use `curl`,
  not the browser: the service worker saves every successful `GET`, so a browser would go on showing
  the text from its cache after the cookies had expired.
- A user who isn't approved signs in, is shown that the account has no access by the sign-in page, and
  can sign out.
- A new tab opened on a deep link while signed in elsewhere goes through `/signin`, usually without
  asking again, and reaches that page.
- `npm run dev`, with `config.json` from `just site-config dev`: sign-in through
  `http://localhost:5173/signin` works.
- The SPA's existing features still work for a signed-in user (the list in Stage 7's checks, apart
  from working offline, which waits for Stage 26).

---

## Stage 8.3: Only approved users can download the SPA

**Status: complete (2026-12-09).** Deployed to dev (`take-off-backend` commit `e4ce265`; the SPA's
pull requests #299, the renewal and sign-out changes, and #301, the `deploy.yml` change).
`just integration dev` passes, and so do the manual / sanity checks.

**Goal:** HR-3 (AD-39). Only a signed-in, approved user can download the SPA's files. Anyone else gets
only the small public sign-in page. Until now the whole SPA is public: anyone who knows the URL
downloads it, and signs in only afterwards.

**Before this stage:** Stage 8.2 is complete, including its manual checks: the API issues the
cookies, and `/_check/ok.txt` shows that CloudFront accepts them. `Takeoff-access` doesn't change. The
administrator has nothing to do. Claude has read and write access to the SPA repository.

**What changes for visitors**

| Visitor | Before | After |
| --- | --- | --- |
| Not signed in | Downloads the SPA, which sends them to the sign-in page | Gets only the sign-in page, which sends them to sign in |
| Signed in, not approved | Downloads the SPA; the sign-in page shows that the account has no access | The sign-in page shows that the account has no access, with *Sign out*. The SPA is never downloaded |
| Signed in and approved | Downloads the SPA | Downloads the SPA |

**How it works**

- **The distribution.** The default behaviour gets the key group, so everything but the public paths
  of Stage 8.2 needs the cookies: `/`, `index.html`, the route pages, `_app/*` and
  `service-worker.js`. CloudFront refuses a request without valid cookies with 403 itself, before
  anything is read from S3. The `/_check/*` behaviour is removed.
- **Error responses.** Until now 403 and 404 serve `/index.html` with status 200 (deep links), which
  would now give the SPA's page to anyone. Instead, both serve **`/signin` with status 403**, with a
  zero TTL. The status stays 403 so that the service worker, which saves every successful `GET`, never
  saves the sign-in page under the name of an app file whose cookies had expired. Deep links work
  through the route objects of Stage 8.2.
- **Renewal.** The app renews the cookies on a timer, 5 minutes before `expires`, and when the tab
  becomes visible again after that time has passed (timers don't run while the computer is asleep).
  Stage 8 refreshes the tokens only when an API call needs one, so renewal can't wait for a refresh:
  it gets an access token (refreshed first if it expires soon, as in Stage 8), then calls
  `POST /v1/site-cookies`. Every renewal checks the users table again.
  - **When the cookies expire.** The app can't read it from the cookies' attributes, so the sign-in
    page also keeps `expires` in `sessionStorage` when it sets them, and so does each renewal. When
    the app doesn't know it (a tab signed in through the Stage 8.2 page), it renews at once.
  - **Responses.** 200: sets the cookies and keeps the new `expires`. 403 with `access_denied`: as for
    a removed user, below. 401 that a refresh can't fix: the tab goes to the sign-in page, as the route
    guard does. No response, 429 or 503 after the API client's retries, or another error: tries again
    every minute until it works; the cookies keep working until they expire.
- **A file that fails to load.** The app can't see why a module didn't load: a failed import gives no
  status. So on any failure to load a module (Vite's `vite:preloadError` event, or a route's code
  that fails to load), the app renews the cookies and reloads once. A second failure within a minute
  shows the error page instead of reloading again.
- **A removed user** (`revoke-user`): the API refuses their next request at once (Stage 6). Their
  cookies work until they expire, within an hour, and renewing them gets 403. The app then shows that
  the account has no access, deletes its service worker's caches and unregisters it. It does the same
  when the API refuses the account as the app starts (for example, when a removed user reloads the
  page). Copies already downloaded elsewhere can't be recalled.
- **Sign-out**, from the app or from the sign-in page's no-access screen, deletes the three cookies
  (`Max-Age=0`), deletes the service worker's caches and unregisters it, so the app isn't left in the
  browser for the next person, then does what Stage 8 does. Cognito's sign-out URL is `<site origin>/`, which now serves the sign-in page. Work saved in
  the browser (drafts, cost tables, price lists) is still left in place. Only the service worker's
  own caches (named `takeoff-v<version>`) are deleted, here and for a removed user, never every
  cache: the cache of generated SVGs (AD-13) is kept across sign-out.
- **Service worker.** Its own script, `service-worker.js`, needs the cookies. When they have expired,
  the browser's update check fails and the installed worker keeps running until a later check
  succeeds.

**What this doesn't do.** An approved user can still save the files they download. The API is still
what protects data. Tesseract.js's code and language data still come from `cdn.jsdelivr.net`.

**SPA changes** (in the SPA repository)

- Sign-in modules: renew the cookies on the timer and when the tab becomes visible, with the
  responses above; when renewal gets 403, or the API refuses the account as the app starts, show that
  the account has no access, delete the service worker's caches and unregister it; renew and reload
  once when a module fails to load; at sign-out, delete the cookies and the service worker's caches,
  and unregister it.
- The sign-in page: also keeps `expires` in `sessionStorage` when it sets the cookies, and its
  *Sign out* does the same as the app's.
- `deploy.yml` (step 3, a separate pull request): the `deploy-site` pin is updated to the step 2
  commit. *Check the live site* checks that `/` without cookies returns 403 and the sign-in page, and,
  as now, `/signin`, `_app/version.json` and `config.json`. The comment about a missing file returning
  the app's page with status 200 is updated.

**Python files** (in `take-off-backend`)

- `infra/takeoff_infra/stacks/site.py`: the default behaviour's trusted key group; the `/_check/*`
  behaviour removed; the new error responses; the module's docstring.
- `scripts/dev/upload_site.py`: stops writing `_check/ok.txt`, and takes it out of the files every
  upload keeps (`CHECK_KEY` goes), so the next upload deletes it, as it isn't in the build.
- `tests/resource_coverage.py`: the key group maps to the integration test that loads the site
  without cookies, and the public key to a test that loads it with cookies (both mapped to
  `test_check_file_needs_the_cookies` until now). `Distribution/Resource`, `SiteBucket/Policy/Resource`
  and the origin access control map to the tests that load the site with cookies, as
  `test_site_root_returns_html`, `test_deep_link_returns_spa`, `test_immutable_files` and
  `test_route_pages_are_uploaded`, which load it without cookies, are replaced.

**AWS resources:** the distribution's default behaviour and error responses change, and its
`/_check/*` behaviour is removed.

In this order:

1. In the SPA repository, on a branch: the sign-in module changes and their tests. Open a pull
   request, which runs `check`, and merge it when it passes. The site is still public. Each tester
   then reloads the dev site once, so that the new app, which renews the cookies, replaces the one
   their service worker has cached: the old app never renews them, so it would stop loading files
   within an hour of step 2.
2. `take-off-backend`: the changes above; `just check`; commit and push; `just deploy dev`. The site
   is now closed to everyone without cookies. Merge no other SPA change until step 3: the pipeline's
   old check expects `/` to return 200.
3. In the SPA repository: the `deploy.yml` change, in its own pull request. Merging it deploys with the
   new pin, which deletes the check file, and runs the new check.
4. `just integration dev`, then the manual / sanity checks below.

**Automated tests**

- SPA unit tests (Vitest, run by `check`):
  - renewal 5 minutes before `expires`, and when the tab becomes visible after that time; at once
    when `expires` isn't known; each response above (403 shows no access, deletes the caches and
    unregisters the worker; 401 goes to the sign-in page; no response or an error tries again a
    minute later); the new `expires` is kept;
  - the sign-in page keeps `expires` with the cookies;
  - a module that fails to load renews and reloads once, not more;
  - at sign-out, from the app or the sign-in page, the cookies and the service worker's caches are
    deleted and the worker is unregistered; only the worker's own caches (`takeoff-v*`) are deleted.
- Infra (`tests/infra/test_site.py`): the default behaviour has the key group; the public behaviours
  are exactly those in Stage 8.2's table, with no key group; there is no `/_check/*` behaviour; 403 and
  404 serve `/signin` with 403 and a zero TTL; no behaviour has CloudFront Functions or Lambda@Edge.
- Unit (`tests/unit/test_upload_site.py`): no `_check/` file is written, and an old `_check/ok.txt` in
  the bucket is deleted.
- Integration (`tests/integration/test_site.py`), replacing the Stage 2, 7, 8 and 8.2 checks that load
  the SPA without cookies, and the `/_check/` checks:
  - without cookies: `/`, `/table`, `/index.html`, an `_app/immutable/` file and `service-worker.js`
    return 403 with the sign-in page, never the SPA; `/signin` returns 200; `/config.json`,
    `/_app/version.json` and `/manifest.webmanifest` return 200;
  - with `test_user`'s cookies: `/` and `/table` return the SPA's page, an `_app/immutable/` file
    returns 200 with its own content type and a one-year cache, and a path that isn't a page returns
    403 with the sign-in page;
  - a changed `CloudFront-Policy` (another resource, or a later expiry) with the same signature gets
    403 on `/`.

**Manual / sanity checks**

- In a private window, signed out: the dev site and a deep link show sign-in, and the browser's network
  panel shows no `_app/` request before sign-in. The manifest loads.
- An approved user signs in and reaches the deep link they asked for.
- A user who isn't approved signs in, is shown that the account has no access, makes no `_app/`
  request, and can sign out.
- Leave the app open for more than an hour without using anything that calls the API: the cookies
  are renewed, and moving between pages works.
- Put the computer to sleep for more than an hour with the app open, then wake it: the cookies are
  renewed, and moving between pages works.
- Remove a signed-in tester with `just revoke-user`. The app calls the API only when it starts and
  when it renews the cookies, so:
  - in one tab, reload the page: it shows no access at once, and the service worker is unregistered;
  - in another tab, left open: within an hour renewal is refused, it shows no access, and the
    service worker is unregistered and its caches are empty.

  Approve them again.
- Sign out: the cookies are gone, the service worker is unregistered and its caches are empty, and `/`
  shows sign-in.
- A new tab opened on a deep link while signed in elsewhere goes through sign-in, usually without
  asking again, and reaches that page.
- The SPA's existing features still work for a signed-in user (the list in Stage 7's checks, apart
  from working offline, which waits for Stage 26).

---

## Stage 9: Projects

**Status: complete (2026-12-10).** Deployed to dev (`take-off-backend` commit `4c786dd`).
`just integration dev` passes.

**Goal:** users can create, list, rename and delete their own projects through the API (DA-3, DA-5,
DA-2). Each user's project list is one JSON file in S3, safe against simultaneous saves (AD-6).

**Python files**

- `lambdas/api/project_store.py`: reads and writes `projects.json` with `If-Match` on the ETag
  and retries on HTTP 412; creates the file on first use (`If-None-Match: *`). After 10 tries
  the route returns 503.
- `lambdas/api/projects.py`: `GET`/`POST /v1/projects`, `GET`/`PATCH`/`DELETE /v1/projects/{id}`.
  Delete removes the list entry first, then every object under the project folder.
  `GET /v1/projects/{id}` lists the folder and reads `status.json` files (empty at this stage). The
  response (`data-design.md`) has values that can be put straight into the API's paths: data file
  names without `.json`, and images as page numbers in numeric order (S3 lists `10.svg` before
  `2.svg`).
- `lambdas/api/validation.py`: a project name is 1–100 characters once spaces are trimmed from
  both ends, with no control characters (line breaks, tabs and the like).
- `tests/resource_coverage.py`: `ApiFunction/ServiceRole/DefaultPolicy/Resource` (the API
  Lambda's policy, with its S3 permissions from Stage 3, mapped to
  `test_approved_user_is_authorised_at_sign_in` since Stage 6) is remapped to the full-lifecycle
  test in `tests/integration/test_projects.py`, which reads, writes, lists and deletes under `users/{sub}/`.
- `infra/takeoff_infra/access.py`: `Takeoff-devops-scripts` gets read access to the data
  buckets (`DATA_BUCKETS`, Stage 3), so the integration tests can check what the API wrote:
  `s3:ListBucket` on `arn:aws:s3:::takeoff-*-data-*` and `s3:GetObject` on
  `arn:aws:s3:::takeoff-*-data-*/*`, both limited to `eu-west-2`. Both actions are added to
  `REGIONAL_ACTION_EXAMPLES` in `tests/integration/test_access.py`.
- `infra/takeoff_infra/stacks/api.py`: the API Lambda's `s3:ListBucket` loses the Stage 3
  condition `s3:prefix` `users/*`. S3 answers a read of a missing key with `NoSuchKey` only to a
  caller allowed to list the bucket, and a read carries no `s3:prefix` to match the condition, so
  a new user's missing `projects.json` would give 403. The object actions stay limited to
  `users/*`, and the code lists only the caller's own folder. The Stage 3 infra test in
  `tests/infra/test_api.py` now checks that `ListBucket` has no condition.

**AWS resources:** Lambda routes added (API Gateway keeps just its `$default` and preflight
routes); no new resources.

In this order:

1. `just check`.
2. `takeoff-admin`: `just deploy-access`, which deploys a new version of
   `Takeoff-devops-scripts`. The policy name is unchanged, so the administrator has nothing to
   attach.
3. `takeoff-devops`: `just deploy dev` updates the API Lambda's code.
4. `just integration dev`.

**Automated tests**

- Infra (`tests/infra/test_access.py`): `Takeoff-devops-scripts` allows `s3:GetObject` only on
  data bucket objects and `s3:ListBucket` only on the site and data buckets, and the data
  bucket statements are limited to `eu-west-2`.
- Integration (`tests/integration/test_access.py`): `s3:ListBucket` and `s3:GetObject` on a
  data bucket are allowed for `takeoff-devops` in `eu-west-2` and denied in `us-east-1`.
- Unit:
  - Create, rename, delete and list with moto.
  - The 412 retry path, using `Stubber` to return 412 once.
  - Unknown project ID gives 404; invalid names give 400.
  - Delete removes every object under the prefix.
  - Project details, with objects put in the folder by the test: data file names have no `.json` and
    are accepted by `data_key`; 12 images are returned as the numbers 1 to 12, in order, without
    `status.json`.
- Integration (`tests/integration/test_projects.py`), with its own new test users, so that
  `test_user`'s list stays empty for `tests/integration/test_api.py`:
  - A new user's `GET /v1/projects` returns 200 and `{"projects": []}`.
  - Full lifecycle: create, list, rename, get, delete, list.
  - An empty name gives 400.
  - 10 parallel creates for one user all appear in the list (conditional writes work). This
    uses the whole 10-request burst (AD-24), so the requests retry on 429 with backoff.
  - **Isolation (DA-2):** `second_test_user` gets 404 on `GET`, `PATCH` and `DELETE` of the first
    user's project, and the first user's list is unchanged.
  - Objects land under `users/{sub}/` for the caller's real `sub`: the test lists the
    caller's prefix and reads `projects.json` directly from the data bucket as
    `takeoff-devops`, and checks it matches the API's responses.

**Manual / sanity checks**

- None. The test users' files are deleted after each run, so `projects.json` can't be inspected in
  the S3 console; the integration tests read it straight from the data bucket and check it matches
  `data-design.md`.

---

## Stage 10: Segregate user data in browser storage

**Status: complete (2026-12-10).** Deployed to dev (SPA PR #302, `main` commit `ecf7177`). All the
automated tests and manual / sanity checks pass.

**Goal:** the work the SPA saves in the browser is kept apart for each user, so someone signing in on
a shared browser sees only their own work (DA-2). This changes only the SPA.

**Before this stage:** Stage 8 is done, so the SPA knows who is signed in. Stage 9 is done. No
administrator, `just deploy-access` or `just deploy` is needed.

**What the SPA saves in the browser** (checked against the SPA's `main` at commit `89dd581`):

| Where | Name | What it holds |
| --- | --- | --- |
| IndexedDB | `takeoff_db` (store `drafts`) | Saved drawings and their markup |
| IndexedDB | `takeoff_catalogue_db` (store `imported_catalogues`) | Imported price catalogues |
| IndexedDB | `takeoff_supplied_item_types_db` (store `user_supplied_item_types`) | The user's own item types |
| `localStorage` | `takeoff_state_v2` | The current drawings, marks and view |
| `localStorage` | `takeoff_table_v1` | The Quote (`/table`) |
| `localStorage` | `takeoff_current_doc` | Which drawing was open last |
| `localStorage` | `takeoff_price_lists_v1`, `takeoff_active_price_list_id` | Price lists, and which one is in use |
| `localStorage` | `takeoff_price_memory_v1`, `takeoff_memory_enabled` | Remembered prices, and whether that is on |
| `localStorage` | `takeoff_catalogue_selection_history_v1` | Recently chosen catalogue items |
| `localStorage` | `takeoff_consumer_unit_component_prices_v1` | Consumer unit component prices |

Not affected:

- `sessionStorage`: the tokens (Stage 8), per tab and removed at sign-out.
- `window.__takeoffLiveSessionV1`: held in memory only, and lost when sign-out leaves the page.
- The service worker's cache: the site's own files, the same for every user.

**SPA changes** (in the SPA repository)

- **One storage module.** Every read and write of `localStorage` and IndexedDB goes through one module,
  which names each key and database for the signed-in user: `takeoff.<sub>.<name>`, for example
  `takeoff.<sub>.takeoff_state_v2` and `takeoff.<sub>.takeoff_db`. The existing modules (`persist.ts`,
  `price-lists.ts`, `price-memory.ts`, the catalogue and pricing stores, the session store, and the
  pages that read `takeoff_state_v2` and `takeoff_table_v1` directly) use it instead of the browser's
  own objects.
- **The `sub`** comes from the ID token, once the route guard (Stage 8) has found the user authorised.
  Until then, nothing is read or saved: the module refuses, rather than falling back to a shared name.
  A `sub` is a random ID, not personal data, so it may appear in names.
- **Changing user in a tab.** When the signed-in user changes, the module closes the previous user's
  IndexedDB connections and the page reloads, so nothing the app held in memory for the previous user
  is shown to the new one.
- **Sign-out** leaves the user's saved work in the browser, as before, so it is there when they sign in
  again. Nothing of theirs is shown to the next user.
- **Work saved before this stage**, under the old names in the table above, isn't owned by any user, so
  it is **deleted**, not given to anyone. Each time the SPA starts, before anything is read or shown,
  it removes the old `localStorage` keys and deletes the old IndexedDB databases. When there is nothing
  left to delete, this does nothing. A database that another tab still has open (one running the
  previous version) can't be deleted then, so it is deleted on a later start, once that tab is closed.
  Only dev testers have used the SPA, and they are told before the deploy (step 3).
- **Later stages** that save anything in the browser, including the SVG cache (AD-13), use the same
  module.

**What this doesn't do.** The saved work isn't encrypted. Anyone who can use the browser's profile can
still read every user's work with the browser's developer tools. This stage keeps users apart in the
app; it doesn't protect a shared computer. A user who is removed with `revoke-user` keeps their saved
work in that browser, but the API refuses them (Stage 6).

**Python files:** none. **AWS resources:** none.

In this order:

1. Check the table above against the SPA's `main`, and add anything new: anything left out of it isn't
   deleted. Agree this stage before any code is written.
2. In the SPA repository, on a branch: write the storage module, move every store to it, and add the
   deletion of the old names, with their tests.
3. Open a pull request, which runs `check`. Tell the dev testers that the deploy deletes the work saved
   in their browsers, so they can download anything they want to keep (the marked-up PDF and the counts
   CSV) first. Merge it when `check` passes. The push to `main` deploys the SPA to dev.
4. The manual / sanity checks below.

**Automated tests** (SPA unit tests, Vitest, run by `check`)

- Every key and database name has the signed-in user's `sub`. Two users' saved work, in `localStorage`
  and in IndexedDB, can't be seen by each other.
- Before sign-in, or with no `sub`, nothing is read or saved.
- No code outside the storage module uses `localStorage` or `indexedDB` directly (a test that searches
  `src/`).
- Changing user in a tab closes the previous user's database connections and shows none of their work.
- Deleting old work: at start-up, every old `localStorage` key and IndexedDB database in the table is
  removed before anything is read, and no user is given any of it; a second start with nothing left
  does nothing; a database that is blocked by another tab is deleted on the next start; data already
  under a user's `sub` is never touched.
- The existing tests of each store still pass, with a signed-in user.
- The IndexedDB tests use a small stand-in for IndexedDB written in the test file, so no test library
  is added.

**Manual / sanity checks**

- On the dev site, in one browser profile:
  - User A opens a drawing, adds marks and a price list, and signs out. User B signs in: the workspace
    is empty. B saves some work and signs out. A signs in again: A's work is all there, and none of B's.
  - In the browser's developer tools, every Take-off key and database has a `sub` in its name, and none
    is left under the old names.
- A browser that used the SPA before this stage: after the deploy, the earlier work is gone. No user
  sees it after signing in, and the developer tools show none of the old keys or databases.
- Two tabs, signed in as A and B (sign in as A in one tab, then in a second tab sign out and sign in as
  B; the first tab keeps A's tokens): each shows only its own user's work.
- The SPA's existing features still work for a signed-in user (the list in Stage 7's checks, apart
  from working offline, which waits for Stage 26).

---

## Stage 11: JSON data files

**Status: complete (2026-12-10).** Deployed to dev (`take-off-backend` commit `c1d91d3`).
`just integration dev` passes.

**Goal:** the API saves and returns a project's JSON data files, checking them and refusing any over
1 MB (AP-1, AP-2, DA-4, AD-11).

**Python files**

- `lambdas/api/data_files.py`: `GET` and `PUT /v1/projects/{id}/data/{name}`.
  - The allowed names are those with a schema: `takeoff` and `quote` (the files Stage 21 uses). Any
    other name, including one such as `../x`, gives 400.
  - A body over 1 MB (1,048,576 bytes) gives 413. A body that isn't JSON, or isn't a JSON object,
    gives 400.
  - A project not in the caller's own list gives 404, and so does a file not saved yet.
  - `PUT` saves the body exactly as sent and returns 204 with the new `ETag`. `GET` returns it with
    its `ETag` and `Cache-Control: no-store`.
- `lambdas/api/schemas/`: one JSON Schema per data file name. The schemas come from the front-end
  team; until then each only requires a JSON object. The loader accepts only the keywords that
  check needs, and refuses a schema with any other, so a real schema can't be silently ignored. The
  `jsonschema` library is added with the first real schema.
- `lambdas/api/errors.py`: `not_found()`, so a route's 404 keeps its own message ("No such project")
  instead of the "No route" handler's.

**AWS resources:** Lambda routes added (API Gateway keeps just its `$default` and preflight routes).

**Automated tests**

- Unit: valid save and load; exactly 1 MB is saved and 1 MB + 1 byte gives 413; invalid JSON,
  invalid UTF-8 and a body that isn't an object give 400; an unknown name gives 400; a
  path-traversal name (`../x`) gives 400; an unknown or another user's project gives 404; a schema
  with keywords the loader doesn't check is refused.
- Integration (`tests/integration/test_data_files.py`):
  - Save and reload a 50 KB file; the content is identical.
  - Saving twice keeps the previous S3 version (DA-1, AD-12).
  - Oversized body gives 413.
  - The second test user cannot read or write the first user's data (404).

**Manual / sanity checks:** none beyond the automated tests.

---

## Stage 12: PDF upload

**Status: complete (2026-12-12).** Deployed to dev (`take-off-backend` commit `c072ff8`); `just check`,
`just integration dev` and the manual / sanity checks pass.

**Goal:** users can add PDFs of up to 20 MB to a project, sent by the browser straight to S3 with a
link from the API (DA-4, DA-6, AD-8).

**Before this stage:** Stages 3, 9 and 11 are done. The data bucket's CORS already allows `POST` from
the site and `http://localhost:5173` in dev, the API Lambda's role already has `s3:PutObject` on
`users/*`, and `keys.pdf_key` already builds the PDF's key (Stage 3). `GET /v1/projects/{id}` already
lists PDFs with their file names and statuses (Stage 9). No administrator or `just deploy-access` is
needed.

**Link lifetime (AD-40):** the upload link (presigned POST) lasts 5 minutes, as image download links
do (Stage 16). A user who is removed can use a link they already have only until it expires (AZ-4).
S3 checks the expiry when the upload starts, so an upload that starts in time finishes even on a slow
connection.

**Size limit:** 20 MB is 20,971,520 bytes (20 × 1,048,576, as Stage 11's 1 MB is 1,048,576 bytes).
The same figure is used by the fixtures and in Stage 14.

**Python files**

- `scripts/dev/make_test_pdfs.py`, with the recipe `just make-test-pdfs`: generates the fixtures in
  `tests/fixtures/pdfs/`: 1, 4, 20 and 21 pages; one a little under 20 MB and one a little over
  (pages with incompressible content, so the size is what is wanted); an empty file; a corrupt
  file; a non-PDF renamed `.pdf`; and a password-protected PDF. It uses `reportlab` (pages that look
  like drawings, with lines and text) and `pypdf` (the password), added to the `dev` group.
  - The fixtures are generated, not committed: `tests/fixtures/pdfs/` is added to `.gitignore`, and
    the tests that use them (here, and in Stages 13 and 14) make any that are missing, through a
    session fixture that calls the generator.
  - Real sample drawings from the owner are kept beside them, also not committed.
- `lambdas/api/validation.py`: `file_name()`: a PDF's file name is 1–150 characters once spaces
  are trimmed from both ends, with no control characters. It may contain any other characters.
- `lambdas/api/pdfs.py`: `POST /v1/projects/{id}/pdfs`, with the body `{"fileName": "..."}`.
  - A project not in the caller's own list gives 404; a body that isn't a JSON object, or an
    invalid `fileName`, gives 400.
  - It makes a new `fileId` (`ids.new_id`) and returns 201 with
    `{"fileId": "...", "url": "...", "fields": {...}, "expiresIn": 300}`. The browser sends a
    `multipart/form-data` POST to `url` with every field in `fields`, then the file last.
  - The presigned POST (`generate_presigned_post`, `ExpiresIn` 300) has exactly these conditions:
    the bucket; the key `pdf/{fileId}.pdf` in the project's folder (exact); `Content-Type`
    `application/pdf` (exact); `x-amz-meta-filename` (exact, the encoded name below); and
    `content-length-range` from 1 to 20,971,520 bytes, so an empty file is refused. Each value
    with an exact condition is also in `fields`.
  - **The file name is stored percent-encoded** (`urllib.parse.quote` with no safe characters).
    S3 keeps metadata in US-ASCII and returns any other characters encoded (RFC 2047), so a name
    such as `Façade.pdf` would otherwise come back as `=?UTF-8?…?=`. All of an object's
    metadata must fit in 2 KB: 150 characters encode to at most 1,800 bytes.
  - **The link uses S3's regional address**, `https://<bucket>.s3.eu-west-2.amazonaws.com/`. The
    presigning S3 client uses virtual-hosted addressing (`Config(s3={"addressing_style":
    "virtual"})`) in the Lambda's region; boto3's default gives the global address
    (`s3.amazonaws.com`). A link to the global address can be answered with a redirect, which the
    browser's upload doesn't follow across origins, so the upload fails with a CORS error.
  - The link is signed with the Lambda's own credentials, so `fields` includes their session token
    (`x-amz-security-token`).
- `lambdas/api/handler.py`: includes the `pdfs` router.
- `lambdas/api/project_store.py`: `details()` decodes the stored file name (`urllib.parse.unquote`).
  A name stored without encoding, such as Stage 9's unit-test files, is returned unchanged. A PDF
  with no status file is reported as `pending`, as `data-design.md` says (`DEFAULT_STATUS` was
  `processing` in Stage 9; its unit test changes with it).

**AWS resources:** Lambda route added; no new resources or permissions. The API Lambda's role already has
`s3:PutObject` on `users/*` (Stage 3), which the presigned POST uses.

**PDFs before Stage 14.** Nothing processes an uploaded PDF until Stage 14, so its status stays
`pending`. Stage 14's upload event is only for new uploads: PDFs uploaded to dev before it stay
`pending`.

In this order:

1. `just setup` (installs `reportlab` and `pypdf`), `just make-test-pdfs`, then `just check`.
2. `takeoff-devops`: `just deploy dev` updates the API Lambda's code.
3. `just integration dev`.
4. The manual / sanity checks below, with the console snippet `tmp/upload-check.js` in
   `take-off-backend` (not committed).
5. Delete `tmp/upload-check.js` from `take-off-backend`, and the "Upload check" projects the checks
   made (the snippet prints the command for each).

**Automated tests**

- Unit:
  - `fileName`: 1 and 150 characters are accepted; empty, only spaces, 151 characters and control
    characters give 400; a missing `fileName`, or a body that isn't a JSON object, gives 400.
  - The presigned POST: its conditions are exactly those listed (decoded from the `Policy` field);
    the link expires after 300 seconds; the URL is
    `https://<bucket>.s3.eu-west-2.amazonaws.com/`; `fileId` is a valid ULID and is in the key.
  - A name with characters outside ASCII (`Façade – plan.pdf`) is stored encoded, and
    `GET /v1/projects/{id}` returns it as it was given.
  - An unknown project, or one belonging to someone else, gives 404.
- Integration (`tests/integration/test_pdf_upload.py`), each upload sent as the browser sends it
  (`requests`, `multipart/form-data`, the fields then the file):
  - Upload the 4-page fixture; it appears in `GET /v1/projects/{id}` with its original name and
    status `pending`.
  - A name with characters outside ASCII comes back unchanged.
  - The file a little over 20 MB, and the empty file, are refused by S3.
  - Changing the key, the content type or the file name in the form is refused by S3.
  - `second_test_user` gets 404 asking for an upload link for the first user's project.
  - An invalid `fileName` gives 400.
  - **S3 refuses an expired link.** Waiting 5 minutes for the API's link would slow every run, so
    the test makes its own link as `takeoff-devops` (`s3:PutObject` on the data buckets, Stage 3),
    with the same function and conditions as the API but `ExpiresIn` 5 seconds, waits 10 seconds,
    and checks the upload is refused. The unit test checks that the API's links last 300 seconds.

**Manual / sanity checks**

Both checks use `take-off-backend/tmp/upload-check.js`. Run the SPA on `localhost:5173` against dev,
sign in, and paste the file into the browser's console. It defines `uploadCheck(delayMs)`, which adds
a "Choose a PDF" button at the top left of the page, then creates an "Upload check" project, asks for
an upload link, waits `delayMs`, and sends the file with `fetch` and `FormData` (the fields, then the
file), logging each step and the project's details.

- **CORS for the upload.** Run `uploadCheck()` and choose `tests/fixtures/pdfs/pages-4.pdf`. The
  upload gives 204 with no CORS error, and the PDF appears in the project's details with its name and
  status `pending`.
- **An upload that starts before the link expires and finishes after it is accepted.** Slow the
  browser's network (developer tools; about 1.5 Mbit/s upload) so `under-20mb.pdf` takes about 2
  minutes. Run `uploadCheck(240000)` and choose that file: the upload starts 4 minutes after the link
  was issued, finishes after it expires, and gives 204.

---

## Stage 13: PDF-to-SVG rendering spike (local only)

**Status: complete** (2026-12-14).

- **Done:** the prerequisites (Docker with arm64 emulation, `npm ci` in the SPA, the licensing
  answer, the `.gitignore` entries, `just make-test-pdfs`); step 2 (`take-off-backend` `1eb7aae`,
  with the sample drawings moved to `tests/fixtures/pdfs/samples/`); step 3 (*Found in step 3*,
  below); in step 4, the stand-in scans, a 20-page file of the slowest real pages, the spike runs in
  WSL and the container, the SVG size against the crop box, the quality check by eye, the overlay
  on pdf.js, the legend reading, the browser drawing check, and what the sizes mean for storage,
  downloads and the browser cache (*Found in step 4*, below). Step 4 is done.
- **Decided:** the time is **left to Stage 14**; there is no Graviton run (*Found in step 4*). The
  legend reading from the SVG **passes** without trying other renderer settings (*Found in step 4*).
  **Display (2026-12-13): way (c)**, a 36 DPI preview made on the server, replaced by the page's
  SVG drawn once onto the 288 DPI canvas, with zoom and scrolling in CSS; limits 1 and 2 were changed
  to fit it (*Drawing in the browser*, below; *Found in step 4*).
- **Step 5** (2026-12-14): the results are recorded (AD-41, AD-42; DN-3 and DN-12 removed) and
  Stages 14, 16, 17 and 18 updated; the scratch files deleted. **Stage 13 is complete.**
- **No longer expected** (2026-12-17): further sample drawings with a crop box, rotated pages or
  scans (step 1). The PDFs that the unit tests generate are enough for crop boxes and rotation. Scans
  aren't expected to be common, and the quality of their SVGs is a low priority, so the stand-in scans
  measured here are enough.

**Goal:** choose the PDF-to-SVG renderer and measure the average SVG size before the processing
code is built (P-2, DN-3, DN-12), and decide how the SPA displays drawings: from SVGs, or from
raster images if the browser draws large SVGs too slowly. Nothing is deployed. The options and the
first measurements are in [`.reports/pdf-rendering-options.md`](.reports/pdf-rendering-options.md).

**What the images are for.** The SVGs are only for display. Everything else is taken from the PDF,
which stays on the server: legend reading (Stage 18), reading specifications (Stage
19), and symbol detection when it is added. (The marked-up PDF is exported from the images, Stage
17.)

**Before this stage:** Stage 12 is complete, so the test PDFs can be made (`just make-test-pdfs`).
Also needed (all in place as of 2026-12-13):

- **Real sample drawings from the owner**, kept in `tests/fixtures/pdfs/samples/` (not committed,
  Stage 12), apart from the generated fixtures, which can be remade. Six are there: 14 pages in
  all, the longest 5 pages and the largest 2.5 MB. All six have real text (81 to 3,135 words on
  page 1), legends included. One (`10939-…Electrical and Drainage Layout.pdf`) has a media box
  whose origin isn't 0,0
  (`-1191.96 -841.86 1191.96 841.86`). None has a crop box different from its media box or a
  `/Rotate`. Note which have a legend and which are scans (raster images): every page of all six
  has a legend or key heading (`LEGEND`, `Electrical Legend`, `ELECTRICAL KEY`, …), and none is a
  scan, though each holds some raster images (1 to 42 a file). No further drawings with a crop box,
  rotated pages or scans are expected (2026-12-17): crop boxes and rotation rest on the generated
  unit tests, and the spike uses stand-in scans (below), since no unit test makes a scan.
- **Stand-in scans**, as no scanned drawings are expected, so that the size, time, browser and
  legend checks cover a page that is one large image with no text layer. Make two in WSL, from page
  1 of `2403-12-C…` (the most complex) and of one typical sheet with a legend: render the page with
  `pdftocairo -jpeg -r 200 -singlefile` (200 DPI, a common scanning resolution), then wrap the
  image in a one-page PDF of the same page size in points with `reportlab`, drawn to fill the page.
  The script goes in `take-off-backend/tmp/`; the PDFs go in `tests/fixtures/pdfs/samples/` (not
  committed, since they hold the owner's drawings) as `stand-in-scan-<source name>.pdf`, so
  `spike_render.py` and the container pick them up with the rest. Check that `pdftotext` finds no
  words in them. A stand-in is cleaner than a real scan
  (no noise, skew, uneven contrast or repeated JPEG compression), so OCR reads it better than it
  would a real one, and a real scan may compress differently; the results say the scan figures come
  from stand-ins.
  **Made** (2026-12-13, with `take-off-backend/tmp/make_stand_in_scans.py`), as no scans had come
  from the owner: `stand-in-scan-2403-12-C …` (A1, a 6623 × 4678 RGB JPEG, 3.5 MB) and
  `stand-in-scan-MORNINGSIDE GALLERY … REV C` (A3, its page 1, the typical sheet with a `LEGEND`;
  3308 × 2339, 0.85 MB). Each page is its source's crop box size, the JPEG is embedded unchanged,
  and `pdftotext` finds no words. A first render in WSL: `pdftocairo` keeps the image as a JPEG at
  full size, but re-compresses it (about 2.7 MB in the A1 SVG against 3.4 MB in the PDF), so the
  SVGs are 3.58 MB and 0.87 MB, and gzip only takes them to 64% and 60%.
- **The SPA repository**, cloned beside `take-off-backend` (`~/dev/projects/Take-off`), for the legend
  check: it uses `renderRegionForOcr` in `src/lib/pdf/render.ts` and `ocrLegendLines` in
  `src/lib/legend/ocr.ts`. Run `npm ci` in it, so its dev server and `tesseract.js` are installed.
  **Done** (2026-12-13): `npm ci` run; `tesseract.js` is installed.
- **Licensing:** whoever owns licensing confirms that running Poppler (GPL) as a separate program
  inside a hosted-only service is acceptable (DN-3). Ask at the start, so the answer is back by the end
  of the stage. Give them DN-3's summary of the licence and when its duties would apply.
  **Done** (2026-12-13): confirmed that running Poppler as a separate program in a hosted-only
  service is acceptable. Record this with P-2 in `decisions.md` at the end of the stage.

**Tools needed:**

- Poppler, installed in WSL with `sudo apt install poppler-utils` (AD-21); 25.03.0 is installed.
- Docker in WSL, to run the spike in the Lambda's base image (below), with arm64 emulation: Docker
  Desktop with WSL integration (which includes QEMU), or Docker Engine plus
  `docker run --privileged --rm tonistiigi/binfmt --install arm64`. **Done** (2026-12-13): the check
  below prints `aarch64`. Check
  with `docker run --rm --platform linux/arm64 --entrypoint python
  public.ecr.aws/lambda/python:3.13-arm64 -c "import platform; print(platform.machine())"`, which
  prints `aarch64`. The image's own entrypoint (`/lambda-entrypoint.sh`) starts the Lambda runtime
  and takes its argument as a handler name, so every command run in it, the spike's included, needs
  `--entrypoint`.
- `tmp/` added to `take-off-backend`'s `.gitignore`, and `src/routes/tmp-*` and `static/tmp-*` to
  the SPA's, so the scratch files can't be committed. **Done** (2026-12-13).

**Which Poppler.** The spike must measure the Poppler that Stage 14 will ship, not only the one in WSL.
The processing Lambda uses the AWS Python 3.13 **arm64** base image (Amazon Linux 2023), whose
Poppler, if its packages have it at all, may be a different and older version, and whose CPU is
slower than a developer machine. So this stage:

- finds out how Poppler gets into that image (the distribution's package, or built from source in a
  multi-stage Dockerfile), and which version that gives;
- installs only Poppler's programs and the libraries they need, **without `poppler-data`** (its
  encoding data for Chinese, Japanese and Korean text, which English drawings don't need). That
  package includes one file under the AGPL-3+ (`Identity-UTF16-H`, from Ghostscript), and leaving it
  out keeps every part of Poppler in the image under the GPL (DN-3). With `dnf`, use
  `--setopt=install_weak_deps=0` (the image's `dnf` is microdnf, which refuses `False`); with a
  build from source, don't install the data. Check the
  image afterwards (no `/usr/share/poppler/`), and note in the results that it is left out;
- writes a scratch Dockerfile in `tmp/` (not committed) from that base image with that Poppler, and
  runs the spike inside it as well as in WSL. arm64 can run under emulation (`docker run --platform
  linux/arm64`, with QEMU), which is slower than Graviton, so emulated times are an upper bound; WSL
  times on x86 are a lower bound. If the two bounds don't settle whether 20 pages fit in 80
  seconds, run the timings on a Graviton machine (for example a short-lived arm64 EC2 instance or
  CodeBuild) or leave the answer to Stage 14's measurements, saying so in the results. (They didn't
  settle it, and it is left to Stage 14: *Found in step 4*.)
- takes the **peak memory** from WSL (no Graviton run was made), not from the emulated container. Under
  QEMU `ru_maxrss` is the emulator's, which is larger than `pdftocairo`'s own. The container gives
  the Lambda's Poppler version, its output, and the upper bound on time.

**Found in step 3** (2026-12-13, image `public.ecr.aws/lambda/python:3.13-arm64`, Amazon Linux
2023.12.20261109):

- Amazon Linux 2023 packages Poppler: `poppler-utils` 24.08.0 (`24.08.0-1.amzn2023.0.1`), and
  22.08.0. So no build from source is needed. 24.08.0 is older than WSL's 25.03.0, and its SVGs of
  the generated fixtures are a little larger (about 50 KB a page against 30–40 KB). For the real
  drawings the two versions' SVGs are the same size (*Found in step 4*).
- `poppler` **requires** `poppler-data` (not a weak dependency), so `install_weak_deps=0` doesn't
  leave it out. The scratch Dockerfile installs `poppler-utils`, then removes it with
  `rpm -e --nodeps poppler-data`. Afterwards `/usr/share/poppler/` doesn't exist, and both
  programs run.
- Amazon Linux's `poppler-data` is 0.4.9. Its licence is "BSD and GPLv2" (licence files `COPYING`,
  `COPYING.adobe`, `COPYING.gpl2`), and it has no `Identity-UTF16-H`, the AGPL-3+ file. Leaving it
  out is still right, because English drawings don't need it, but keeping it would raise no AGPL
  question.
- The install also adds Cairo, FreeType, fontconfig, a Noto Sans font, NSS and gpgme++ (for
  Poppler's signature support), and the system Python 3.9 (needed by `crypto-policies-scripts`,
  through NSS). The image is 948 MB against the base image's 824 MB.
- The spike runs in the container. An emulated first try: `10939-…` took 7.12 s for its one page,
  against 0.49 s in WSL. That is about 15 times longer, so the two bounds are far apart, and
  step 4's times may not settle the 80 seconds without Graviton. (They didn't.)

The scratch Dockerfile (`take-off-backend/tmp/Dockerfile`):

```dockerfile
FROM public.ecr.aws/lambda/python:3.13-arm64
RUN dnf install -y --setopt=install_weak_deps=0 poppler-utils \
    && rpm -e --nodeps poppler-data \
    && dnf clean all \
    && rm -rf /var/cache/dnf
```

**Found in step 4** (2026-12-13). WSL: Poppler 25.03.0, Intel Core i5-8300H (x86_64). Container:
Poppler 24.08.0, arm64 under QEMU on the same machine. Outputs in `take-off-backend/tmp/results-*.txt`
(not committed). Figures are for the 14 real pages and the 2 stand-in scans; the generated fixtures
say little.

| | WSL (lower bound) | Container, emulated (upper bound) |
| --- | --- | --- |
| Real pages: time a page, average / slowest | 1.28 s / 2.11 s (`Spyglass Books …`) | 12.9 s / 21.7 s (same page) |
| Stand-in scans: time a page, largest | 0.31 s | 5.67 s |
| Slowest real file, total | 8.0 s (`Sheila Fleet …`, 5 pages) | 77.2 s |
| 20 slowest pages in one file (`composite-20-slowest-pages.pdf`, 6.4 MB) | **39.3 s** | **374 s** |
| Peak memory of one `pdftocairo` | 322 MB (`Spyglass Books …`) | 342 MB (the emulator's; not used) |

- **SVG output is the same in both versions.** Page by page the SVG sizes match to within
  0.02 MB, and gzipped to within 0.001 MB. So WSL's SVGs can stand in for the Lambda's in the
  quality, legend and browser checks.
- **SVG size.** Real vector pages: 2.68 MB a page on average, 13.02 MB the largest (`2403-12-C…`);
  gzipped 0.44 MB on average, 1.06 MB the largest (8% to 34% of the SVG, 16% on average). Stand-in
  scans: 3.58 MB and 0.87 MB, gzipped 2.29 MB and 0.52 MB (about 60%). Against the PDFs: a vector
  page's gzipped SVG is a little smaller than its share of the PDF (0.44 MB against 0.53 MB a page); a
  scan's gzipped SVG is about two-thirds of its PDF.
- **The 20-page file.** No real drawing has more than 5 pages, so
  `samples/composite-20-slowest-pages.pdf` (not committed) is the five slowest real pages in WSL
  (`Spyglass Books …` p1, `2403-12-C…` p1, `MORNINGSIDE…` p1, `Sheila Fleet …` p3 and p1), four
  times over, made with `pypdf` by `take-off-backend/tmp/make_20_pages.py`. One reader per source
  file, so the copies share their fonts and images: 6.4 MB, under the 20 MB upload limit, so Stage 14
  can upload it. (A first version that opened the sources again for each copy was 29.7 MB, and took
  the same time.) It is kept in `samples/`, not deleted with `tmp/` in step 5, for Stage 14.
- **Time.** The bounds don't settle it: the 20-page file takes 39 s in WSL, inside the 80 seconds,
  but 374 s emulated. Emulation is about 10 times slower than WSL for vector pages and 18 times for
  the scans, which says more about QEMU than about Graviton. Each page's run reads the whole PDF
  again: `MORNINGSIDE…`'s pages 2 to 5 use the same 235 MB as page 1, and the 20-page file's pages
  take 1.97 s each on average, against 1.75 s for the same five pages in their own files.
  - **Decision (2026-12-13): left to Stage 14.** No Graviton run: `takeoff-devops` has no EC2 or
    CodeBuild permissions (Stage 0), so it would need the administrator by hand, or new stack
    resources and policies. Stage 14 measures the real Lambda instead, which is the only figure
    that counts (Lambda's CPU share depends on its memory, so even Graviton EC2 would be an
    estimate). WSL's 39 s suggests 20 pages fit, but if they don't, Stage 14's time table and
    design change while it is being built. Stage 14's *Check the time estimates* uploads
    `composite-20-slowest-pages.pdf` as well as the 20-page fixture for this.
- **Memory** fits the planned 2 GB with room: 322 MB at most, one page at a time.
- **Page size.** Every real and stand-in page's SVG is its crop box in points, to within 0.1 point,
  in both versions (`10939-…`, whose box is centred on 0,0, included). pdf.js's page size
  (`getViewport({ scale: 1 })`) is the same on all 16 pages.
- **Overlay on pdf.js** (2026-12-13, with a scratch SPA route, `tmp-overlay-check`, not committed).
  Each page drawn by pdf.js at 2 times, and its SVG drawn at its own size at the same scale. The two
  were compared as ink (pixels darker than 160 of 255), counting a pixel as matched if the other has
  ink within 1 pixel, and the SVG was shifted up to 4 pixels each way to find where it lines up best.
  - **They line up:** the best shift is 0, 0 on every page, `10939-…` and the stand-in scans
    included.
  - **The SVG adds nothing:** 98–100% of its ink is in pdf.js's page.
  - **pdf.js shows more ink on some pages:** 96–98% of its ink is in the SVG on the busiest pages,
    but 81–87% on `10939-…` and MORNINGSIDE pages 2, 4 and 5, and 56% on `Electrical Plan - 13 East
    London Street`. The stand-in scans match 100% both ways. On East London Street the difference
    is mainly the edges of grey areas, with almost nothing only in the SVG. Those areas are tiled
    pattern fills, which Poppler writes into the SVG as `<pattern>`s of small bitmap tiles, where
    pdf.js draws the pattern itself. So they are drawn a little differently at their edges; nothing
    is missing, and the check by eye found no difference that matters. The browser drawing check
    should look at these fills when zoomed in, because bitmap tiles can blur.
- **Quality.** Checked by eye against the PDFs in a browser: the SVGs look good, with no
  differences that matter for take-off work.
- **Legend reading** (2026-12-13, with a scratch SPA route, `tmp-legend-check`, not committed). 14
  legends: those of the six vector drawings (MORNINGSIDE on pages 1 and 2, with page 2's two, and
  Sheila Fleet on all five), and both stand-in scans with their original's box. Instead of
  copying `textRect` from the SPA with a breakpoint, the names column's box was drawn on the
  scratch page, and the pdf.js reading called the SPA's own `renderRegionForOcr` and
  `ocrLegendLines`, so it is the SPA's reading, of the same region as the SVG's. The text layer was
  read by `take-off-backend/tmp/legend_text.mjs` (not committed), taking the words whose box's
  centre is inside the column.
  - **SVG against pdf.js:** the same on `2403-…`, East London Street, Spyglass, MORNINGSIDE page 2's
    second legend and the `2403-…` stand-in. Elsewhere one label differs each way: the SVG reads
    "Meated towel rail" on `10939-…` (pdf.js: "heated") and "1-Gang 183A" on Sheila Fleet's five
    pages (pdf.js: "13A"), but "15l/s … 60l/s" correctly on Sheila Fleet where pdf.js reads "151/s
    … 60I/s". On MORNINGSIDE both misread "15l/s" ("151/s", "15I/s"), and on its stand-in ("15//s",
    "15/s"). Counted as labels with a misread, the SVG is one worse on `10939-…` and equal on the
    rest: small text ("13A", "l/s") is where both go wrong. **Decision (2026-12-13): it passes**,
    without trying other renderer settings: `pdftocairo -svg` has none that change how text is
    drawn (the browser draws the SVG), Stage 18 reads vector legends from the text layer, and a
    scan reads the same from either, being one image.
  - **Text layer:** every vector legend has one, with no misreading, and it keeps what OCR or the
    line cleaning loses ("Heated", "level)" where the box cut the word, "15l/s Bathroom, 60l/s
    Kitchen", "Distribution Board & Circuit Breaker": `cleanLegendLine` drops the "&" and ","). The
    stand-in scans have none, as expected. `pdftotext` gives a legend's lines in the order they were
    drawn, not top to bottom (`2403-…`, `10939-…`, Sheila Fleet pages 1 and 2), so Stage 18 sorts
    them by position. (Elsewhere, MORNINGSIDE's notes, not its legend, come out with a space after
    each letter, as "M a i n g a l l e r y".)
  - **Page segmentation:** mode 6, set with `worker.setParameters`, reads the same as the default
    on all 14 legends, from pdf.js and from the SVG. So the mode doesn't matter here; the default,
    3, is kept. `ocrLegendLines` still asks for mode 6 in a way tesseract.js 7 ignores, which is for
    the SPA repository.
- **Drawing in the browser** (2026-12-13, with a scratch SPA route, `tmp-draw-check`, not
  committed). Run in **Firefox 162 on Windows**, not Chrome as planned, at device pixel ratios 1.62
  and 2.5 for pdf.js, (a) and (b), and 1.25 for (c), not 1 and 2. Times exclude downloading. Pages:
  `2403-12-C…` (A1), Sheila Fleet page 1 (A3, a typical sheet) and the `2403-12-C…` stand-in scan.
  Nothing failed to draw in any run.
  - **pdf.js, as the SPA now:** preview 1.2–1.9 s, sharp (144 DPI) 2.6–6.7 s (`2403-12-C…`
    5.3–6.7 s). Zoom and scrolling smooth. Memory 165–280 MB.
  - **(a) `<img>` fails** on `2403-12-C…`: each zoom step froze the page for 0.9–2.2 s and was
    sharp later still, and it used 776–823 MB (3.3 times pdf.js). On Sheila Fleet, zoom steps took
    over 1 s from zoom 2.5. The scan took 2.4–2.6 s to open.
  - **(b) visible-area canvas fails:** fast at low zoom (0.24–0.32 s a step on `2403-12-C…`), but at
    ratio 2.5 its redraws reached 1.1–1.9 s from zoom 2.5 on Sheila Fleet, 2.1 s on the scan and
    5.3 s at zoom 4 on `2403-12-C…`, where scrolling at ratio 1.62 also dropped frames (each redraw
    0.12–0.15 s); 790–817 MB on `2403-12-C…` (3.4 times pdf.js). A tiled version might do better.
  - **(c) preview, then SVG at 288 DPI:** the preview (`pdftocairo -png -r 36 -cropbox`) showed in
    0.03–0.07 s. Reading the SVG took 1.4–2.0 s on `2403-12-C…` and 0.3 s on Sheila Fleet; drawing
    it onto the 9,536 × 6,736 (A1) or 4,762 × 3,368 (A3) canvas took 2.7–3.6 s and 0.6–0.7 s. So the
    sharp page showed at **4.6–5.0 s** on `2403-12-C…` and **0.9–1.0 s** on Sheila Fleet. While
    `2403-12-C…` was drawn the page froze (one frame of 2.8 s): an SVG is drawn on the page's own
    thread. Zoom steps took 5–24 ms (CSS) and scrolling was smooth. Memory after drawing, with the
    SVG released: 185 MB and 190 MB. The canvas doesn't depend on the screen, so these times hold at
    any ratio; it is sharp up to zoom 4 divided by the ratio. Not measured: the scan, and the peak
    memory while drawing.
  - **The previews** (WSL, Poppler 25.03.0): 1,192 × 842 for A1, 596 × 421 for A3; 10–480 KB, 156–480
    KB for A1; 0.1–1.7 s a page, about 1 s on average, 15.6 s for all 16 pages. The time is Poppler
    working through the page, not the pixels: all pages in one run take as long as one run each.
    One run can't make both the SVG and the PNG.
  - **Decision (2026-12-13): way (c)**, with limits 1 and 2 changed to fit it (*Drawing in the
    browser*, below). On every measure it is better than the SPA now: a picture at once instead of
    after 1.2–1.9 s, a sharp page sooner (4.6–5.0 s against 5.3–6.7 s on `2403-12-C…`) at twice the
    resolution, and less memory. Accepted: on the most complex sheets the sharp page takes about
    5 s, with the page frozen while it is drawn; and the server makes a second file a page (about
    1 s more processing a page, which Stage 14 measures on the Lambda). The raster fallback was not
    chosen: it would be no sharper than today.
- **What the sizes mean for storage and downloads** (2026-12-14), at the expected usage (40,000
  pages a month, 2.5 MB PDFs of 4 pages: high-level requirements §4), with way (c)'s two files a
  page. Each page's SVG saved gzipped (0.44 MB on average for vector pages) and its 36 DPI PNG
  preview (80 KB on average for vector pages; a PNG gains nothing from gzip).
  - **Storage:** about 0.52 MB a page, so about 21 GB of images a month and about 250 GB after a year
    if nothing is deleted, against 25 GB and 300 GB of PDFs: the images add a little less than the
    PDFs themselves. In S3 Standard in `eu-west-2` (about $0.024 a GB-month) that is about $6 a month
    by the end of the first year, about $40 over the year. Unzipped (2.68 MB a page) it would be
    about 107 GB a month, five times as much, so saving the SVGs gzipped (Stage 14) matters.
  - **Scans cost about three times as much:** the stand-ins' SVGs were 0.52 and 2.29 MB gzipped and
    their previews 130 and 480 KB, about 1.7 MB a page. A month in which a tenth of the pages were
    scans would need about 27 GB instead of 21.
  - **Downloads:** a page's first view downloads about 0.52 MB, a little less than its share of the
    PDF (0.625 MB). AD-13's browser cache means each page is downloaded about once per user and
    browser. If each page were downloaded twice a month on average, that is about 42 GB a month,
    inside AWS's 100 GB a month of free data transfer out; beyond it, about $0.09 a GB (AD-13), so
    about $9 for each further 100 GB. Unzipped it would be about 220 GB a month.
  - **Download time** adds to the browser drawing times, which left it out. The preview comes first:
    `2403-12-C…`'s 385 KB preview takes about 0.15 s at 20 Mbit/s and 0.6 s at 5 Mbit/s, so the
    1-second picture holds on most connections; its SVG (about 1.1 MB gzipped, the largest vector page) adds about
    0.4 s and 1.7 s to the sharp page.
  - **The averages rest on 14 real pages and 2 stand-in scans** from six drawings. Stage 14's run
    with real uploads should check them (AD-41).
- **What the sizes mean for the browser cache** (AD-13, 2026-12-14). With way (c) the cache holds
  each page's SVG and its preview.
  - **Unzipped in the cache.** The browser unzips an SVG saved with `Content-Encoding: gzip` as it
    downloads it, and what the SPA reads, and so caches (a Cache API response or an IndexedDB
    blob), is the unzipped SVG: 2.68 MB a page on average for vector pages, 13 MB for
    `2403-12-C…`, against 0.44 MB downloaded. With its preview, about 2.8 MB a page.
  - **For one user**, at the expected usage (10 PDFs of 4 pages a month), that is about 110 MB a
    month and about 1.3 GB after a year if nothing is removed; a project of 20 pages is about 55 MB.
    Several users of one browser each have their own entries.
  - **Room enough.** A browser gives a site a share of the disk's free space, typically several GB
    or more on a laptop, so a year's drawings fit; AD-13's removal of the oldest entries handles the
    rest. A site's storage is "best effort" unless it asks for persistent storage
    (`navigator.storage.persist()`), and best-effort storage can be cleared all at once when the
    disk is short of space; the drawings are then downloaded again, which costs time, not data.
    Stage 22 decides whether to ask.
  - **Keeping it zipped** would cut the cache to about a sixth: the SVG saved as a gzip file
    without `Content-Encoding`, so the browser keeps it as downloaded, and unzipped by the SPA
    (`DecompressionStream`) each time it is drawn. That costs a little time on every open, and
    isn't needed at these sizes.
  - **The cache saves downloading, not drawing.** A page opened from the cache is still read and
    drawn at 288 DPI each time (4.6–5.0 s on `2403-12-C…`, *Drawing in the browser*, above). Keeping
    every drawn canvas instead would be about 260 MB a page for A1, too large. (Changed 2026-12-23:
    the most recent are kept in memory, up to 500 MB: AD-44.)
  - **So AD-13's cache is enough** (DN-12): downloads are already cheap (above), and the cache
    mostly saves waiting on slow connections.

Note the Poppler version (`pdftocairo -v`) and the CPU with every result, because SVG output and speed
can change between Poppler versions.

**Page box and size.** pdf.js, which the SPA uses now, sizes a page from its **crop box**
(`page.getViewport`), and the SPA's markup is stored in that page's canvas pixels. `pdftocairo -svg`
uses the crop box too, and applies `/Rotate`. (Its `-cropbox` option is for the image formats only:
with `-svg` it exits with an error. Checked with Poppler 25.03.0 on 2026-12-12: a page cropped to
100,100–600,400 gives a 500 × 300 SVG, shifted to match; a `/Rotate 90` page gives width and height
swapped; `10939-…` gives 2383.92 × 1683.72.) So `render_page` calls plain `pdftocairo -svg`, and the
checks below confirm that each SVG's width and height, in points, are pdf.js's page size, including
pages with `/Rotate` and pages whose box doesn't start at 0,0, and that the drawing is in the same
place. Stage 17 depends on this: it takes the page size from the SVG and keeps the
markup's coordinates.

**Python files**

- `lambdas/processing/__init__.py` (empty), and `processing` added to ruff's `known-first-party` in
  `pyproject.toml`.
- `lambdas/processing/render.py`:
  - `count_pages(pdf_path, timeout)` runs Poppler's `pdfinfo` and reads its `Pages:` line (`pypdf` is
    in the `dev` group only, so it isn't in the Lambda).
  - `svg_command(pdf_path, page, out_path)` returns the command: `pdftocairo -svg -f n -l n`, with
    the two paths.
  - `render_page(pdf_path, page, out_path, timeout)` runs `svg_command`'s command.
  - Both stop the program and raise `RenderTimeout` if it takes longer than `timeout` seconds
    (`subprocess.run(..., timeout=...)`, which kills it). Both raise `InvalidPdf` with Poppler's message
    when Poppler can't read the file: corrupt, empty, not a PDF, or password-protected. (Poppler exits
    with 1 and a message for each of these four fixtures, from `pdfinfo` and from `pdftocairo`.)
- `scripts/dev/spike_render.py`: renders every fixture, then every real sample drawing
  (`samples/`), in WSL or in the scratch container (or only the PDFs named on its command line).
  With no PDFs named it first makes any missing fixtures (`make_test_pdfs()`, as the tests'
  `test_pdfs` fixture does), importing
  it only then: it needs `reportlab`, which is in the `dev` group and not in the container, so there
  the import fails, the script says so and goes on, and the fixtures are made in WSL (step 1) before
  the container runs. It writes the SVGs to `tmp/svg-<machine>/<PDF name>/page-n.svg`, so the WSL
  (`x86_64`) and container (`aarch64`) runs don't overwrite each other, and prints the Poppler
  version and CPU first. In the container the repository is mounted and the script run with
  `docker run --rm --platform linux/arm64 --user "$(id -u):$(id -g)" -v "$PWD":/work -w /work -e
  PYTHONPATH=lambdas:. --entrypoint python <image> scripts/dev/spike_render.py`, so
  `processing.render` imports as in the tests, and the SVGs are written as the WSL user, not root
  (so step 5 can delete them without `sudo`). It uses only the standard library and `render.py`.
  - It prints for each file its size and page count, and for each page the time, the SVG size
    (gzipped and not) and the peak memory, then the average and largest over all pages. It also
    prints each file's total time, including `count_pages` and each page's separate run of
    `pdftocairo`, which reads the PDF again every time.
  - Peak memory is that of each `pdftocairo` process, not that of Python. `render_page` uses
    `subprocess.run`, which discards the child's resource use, so for each page the script runs
    `svg_command`'s command itself, the same command the Lambda runs: it starts it with
    `subprocess.Popen` and waits with `os.wait4(pid, 0)`, whose `ru_maxrss` (KB on Linux) is that one
    process's, and times it. (`getrusage(RUSAGE_CHILDREN)` won't do: it gives the largest of all
    children so far, so every page after the largest would show the same figure. Nor is
    `/usr/bin/time` a shortcut: it isn't installed in WSL, and may not be in the image.)

**Bundling.** The API Lambda's zip copies all of `lambdas/` (`infra/takeoff_infra/bundling.py`), so
`processing/` goes into it too, and its asset hash changes, so the next `just deploy dev` updates the
API Lambda's code. This is harmless. Stage 14 leaves `processing/` out of the API's zip.

**AWS resources:** none.

In this order:

1. Ask for the licensing answer (DN-3).
   Install Docker with arm64 emulation; `npm ci` in the SPA repository; the `.gitignore`
   entries in both repositories (*Tools needed*); `just make-test-pdfs`. (**Done**, 2026-12-13. Further
   sample drawings are no longer expected, 2026-12-17.)
2. `render.py`, `spike_render.py` and the unit tests; `just check`; commit and push. (**Done**,
   2026-12-13.)
3. Find out how Poppler goes into the Lambda base image; write the scratch Dockerfile. (**Done**,
   2026-12-13.)
4. Make the stand-in scans (above), in WSL. Run the spike in WSL
   and in the container. Do the manual / sanity checks below. (2026-12-13: stand-ins, spike runs,
   time, SVG size, quality, the overlay, the legend reading, the browser drawing check, and storage,
   downloads and the browser cache done. **Done**, 2026-12-14.)
5. Record the results and update the plan (the last check below). Delete the scratch files in
   `take-off-backend/tmp/`, the stand-in scans, and the SPA's scratch routes (`src/routes/tmp-*`)
   and files (`static/tmp-*`). Keep
   `samples/composite-20-slowest-pages.pdf` for Stage 14. (2026-12-14: results recorded and the
   plan updated; the scratch files deleted. **Done**.)

**Automated tests**

- Unit (`tests/unit/test_render.py`). These need Poppler. If `pdftocairo` or `pdfinfo` isn't on the
  `PATH` they **fail** with a message saying to install `poppler-utils`, because WSL is the supported
  set-up (AD-21). They aren't skipped, which would let `just check` pass without them.
  - `count_pages` gives 1, 4, 20 and 21 for the page fixtures.
  - Each page of `pages-4.pdf` gives a well-formed SVG (it parses as XML, and its root is `<svg>`).
  - The SVG's width and height are the page's crop box, in points. Three generated cases check this:
    a page whose crop box is smaller than its media box, a page with `/Rotate 90` (width and height
    swapped), and a page whose media box doesn't start at 0,0 (as one real drawing's does). All are
    made in the test from a one-page PDF with a single line at a known point (`reportlab`), its
    boxes and `/Rotate` set with `pypdf`. For each, and for the plain page, the test also checks that
    the line is at the expected place in the SVG (from its `<path>` and `matrix` transforms).
  - `corrupt.pdf`, `empty.pdf`, `not-a-pdf.pdf` and `password.pdf` each raise `InvalidPdf`, from
    `count_pages` and from `render_page`.
  - A run that takes longer than its timeout is stopped and raises `RenderTimeout`: `render_page` on
    `pages-4.pdf` with a timeout of 0.001 seconds. The test also checks that no `pdftocairo` process is
    left running.

**Manual / sanity checks**

- **Quality.** Compare each real sample drawing's SVG pages by eye with the PDF in a browser. Look at
  fine lines, hatching, small text, and any raster images. Note any differences, and whether they
  matter for take-off work. (**Done**, 2026-12-13: they look good, *Found in step 4*.)
- **Page size and position.** For each real sample drawing, compare each SVG's width and height with
  pdf.js's page size (`page.getViewport({ scale: 1 })` in the SPA). (Against the crop box from
  `pdfinfo -box`, which pdf.js uses: **done**, all match, *Found in step 4*.) Overlay the SVG on the pdf.js
  rendering at the same scale and check that they line up. Drawings with a crop box, rotation or a
  box that doesn't start at 0,0 (`10939-…`) matter most. (**Done**, 2026-12-13: sizes match and
  every page lines up, *Found in step 4*.)
- **Legend reading.** From Stage 17 the SPA reads legends from the SVG instead of the PDF, so check
  it now, with a scratch page in the SPA: a SvelteKit route, `src/routes/tmp-legend-check/+page.svelte`
  (not committed), served by its dev server (`npm run dev`), so it can import `tesseract.js` and
  `pdfjs-dist` as the SPA does. Copy the SVGs and PDFs into its `static/tmp-svg/` (not committed).
  The root layout shows no page until the user is signed in, so run the SPA on `localhost:5173`
  against dev and sign in, as in Stage 12's checks.
  - For each real sample drawing with a legend, read the legend in the current SPA (pdf.js) and note
    the labels and the region (`rect`, in 288 DPI canvas pixels). To read `rect`, set a breakpoint at
    the `renderRegionForOcr` call in `src/routes/+page.svelte` (the legend scan) and copy `textRect`.
  - In the scratch page, draw the same region from that page's SVG as `renderRegionForOcr` does: a
    canvas the region's size, translated by `-rect.x, -rect.y`, with the SVG drawn as an image at 4
    times its size in points (288 DPI). Read it with Tesseract.js exactly as `ocrLegendLines` does,
    including its line cleaning.
  - The labels should be as good: no more misread or missing labels. If small text comes out worse,
    try the renderer's options before moving on, because Stage 17 depends on it.
  - **Text layer.** Also read each legend's names column from the PDF's own text, in WSL:
    `pdftotext -cropbox -bbox-layout -f n -l n` gives each word with its box, in points from the crop
    box's top left, and the words whose boxes fall inside the column (its `rect` divided by 4) are
    its lines. (`pdftotext` doesn't apply `/Rotate`; none of the samples is rotated.) Compare them
    with both OCR readings. Stage 18 reads the text layer first and uses OCR only where the column
    has no text, so note any legend where the text layer is missing or worse (text drawn as
    outlines, or a scan). For a scan (or stand-in) the text layer should be empty, so the OCR
    readings are the only ones; compare them with the labels read from the original vector page.
  - **Page segmentation.** `ocrLegendLines` passes `tessedit_pageseg_mode: "6"` in the third argument
    of `Tesseract.recognize`. In tesseract.js 7 (the SPA has `^7.0.0`) that argument is passed to
    `createWorker` as worker options, and the worker's Tesseract parameters start empty, so mode 6 is
    ignored and Tesseract's default, mode 3 (automatic), is used. Run both readings a second time with
    mode 6 in effect: `createWorker("eng")`, then `worker.setParameters({ tessedit_pageseg_mode: "6"
    })` before `worker.recognize` (the `recognize` shortcut can't set it). Note whether it reads
    better, and raise it in the SPA repository. Stage 18 then uses whichever mode reads better, and
    says so.
  - (**Done**, 2026-12-13: passes; mode 6 reads the same; *Found in step 4*.)
  - **Rotation** needs no separate check. `renderRegionForOcr` calls `getViewport({ scale })`
    without a rotation, but pdf.js then uses the page's own `/Rotate`, the same one that
    `renderPdfPageToCanvas` passes, and the SPA has no rotation of its own. So the region read is the
    one drawn. The *Page size and position* check covers `/Rotate` for the SVG.
- **Time.** Compare each file's total time with the 80 seconds the Lambda has in Stage 14 (an
  average of 4 seconds a page, including reading the PDF and saving the images). Use the real sample
  drawings, not only the fixtures: the fixtures are simple, so their times say little about real
  drawings. Note the slowest page, and the time per page and per MB. If no real drawing has close to
  20 pages, make one from the most complex real pages (`pypdf`, in `tmp/`) and time it. Decide as in
  *Which Poppler*: the container's emulated times are the upper bound and WSL's the lower; if they
  don't settle it, use Graviton or leave it to Stage 14. **Done** (2026-12-13): not settled, left
  to Stage 14 (*Found in step 4*).
- **SVG size.** Note the average and largest SVG size per page, separately for vector drawings and
  for scans or drawings with large raster images (which go into the SVG as base64; use the stand-in
  scans). Compare each with its PDF's size per page. **Measured**
  (2026-12-13, *Found in step 4*); what the sizes mean for storage, downloads and the browser cache
  is noted (2026-12-14, *Found in step 4*). A first try (2026-12-12) gave 6.8 MB
  for the one page of `10939-…`, a
  527 KB PDF; gzipped it was 558 KB, about 8%. Note each SVG's gzipped size too.
  - S3 doesn't compress, and Stage 16's image links go straight to S3, so CloudFront's automatic
    compression doesn't apply. The SVGs are smaller to store and download only if the processing
    Lambda saves each one gzipped, with `Content-Encoding: gzip` (and `Content-Type: image/svg+xml`);
    the browser then unzips it as it downloads, with no change to the SPA's code.
  - Note what the sizes mean for storage, downloads and the browser cache (AD-13, DN-12). Stage 14
    saves the SVGs gzipped, and Stage 16's browser check confirms the SPA shows them.
- **Drawing in the browser.** This check decides whether the SPA displays drawings from SVGs.
  - **How the SPA draws now** (SPA `main` at `ecf7177`): pdf.js renders a 36 DPI preview, then a
    final pass at 144 DPI, stretched onto a canvas of 4 pixels per point (288 DPI), which is the
    markup's coordinate space. Zoom (0.5× to 4×, in steps of 0.25) only scales that canvas with CSS,
    so the drawing is sharp up to about zoom 2 on a normal screen and zoom 1 on a high-DPI (2×)
    screen, and stretched beyond.
  - **Ways to draw the SVG.** (a) and (b) keep it sharp at every zoom, which is its advantage over a
    raster; (c) was added after both failed. Try them in the scratch page:
    - **(a)** the SVG as an `<img>` sized by CSS behind the markup, which the browser redraws at each
      zoom. At zoom 4 on a 2× screen `2403-12-C…` is about 19,000 × 13,500 device pixels.
    - **(b)** a canvas the size of the visible area, redrawn from the SVG at the current zoom and
      device pixel ratio after each zoom step or scroll.
    - **(c)** a 36 DPI preview made on the server (`pdftocairo -png -r 36 -cropbox`), shown at once
      and replaced by the SVG drawn once onto the SPA's 288 DPI canvas; zoom and scrolling scale and
      move that canvas with CSS, as now. Sharp up to zoom 4 divided by the device pixel ratio.
  - **Measure**, for `2403-12-C…` (130,533 elements, the most complex) and one typical sheet, in
    Chrome on an ordinary laptop, at device pixel ratio 1 and 2: the time to a first view at zoom 1;
    the time to a sharp view after a zoom step, up to zoom 4; scrolling at zoom 4; and the memory
    used (the browser's task manager); and the same for one scan (or stand-in) at zoom 1 and 4. Do
    the same for pdf.js drawing the same pages as the SPA does now, for comparison.
  - **The limits** (agreed 2026-12-13, before measuring). Each way of drawing must meet all five, on
    each page measured, at device pixel ratio 1 and 2:
    1. **First view:** the whole page shown, sharp, at zoom 1, within 2 seconds of opening it.
       **Changed (2026-12-13), for (c):** a picture of the whole page within 1 second of opening it,
       and the sharp page within 2 seconds on typical sheets (the most complex take longer).
    2. **Zoom:** a sharp view within 1 second of each zoom step, up to zoom 4. **Changed
       (2026-12-13), for (c):** each zoom step shown within 1 second, sharp up to zoom 4 divided by
       the device pixel ratio.
    3. **Nothing fails:** no blank or missing parts and no crashed tab, at any zoom.
    4. **Scrolling** at zoom 4 stays smooth, and any area it brings into view is sharp within
       1 second.
    5. **Memory:** the tab stays under about 1.5 GB, and uses no more than twice what pdf.js uses on
       the same page.

    pdf.js is measured for comparison, not held to the limits. Its first view has two times, its
    36 DPI preview and its sharp 144 DPI pass; note both. The SVG has no preview pass, so only a
    sharp first view counts for it.
  - If either way meets the limits, Stage 17 uses it. If neither does, the SPA displays **raster
    images made on the server** instead (below). **Result (2026-12-13):** neither (a) nor (b) met
    them; (c) was measured and chosen, with limits 1 and 2 changed (*Found in step 4*).
- **Fallback: raster images.** (Not chosen: way (c) was, *Found in step 4*.) If the SVGs fail the
  check above (the licensing answer was yes),
  measure raster images made on the server, one per page, at **144 DPI**, which matches today's
  display quality: their size per page (PNG and WebP), the time to make them, and the time to show
  one in the browser.
  - Use Poppler (`pdftocairo -png -r 144`) if the licensing answer is yes. If it is no, use
    `pypdfium2` (PDFium, Chrome's PDF engine; Apache 2.0 / BSD), added to the `dev` group for the
    spike, which also gives text with positions for Stage 18.
  - A first try (2026-12-12, Poppler, WSL): 0.54 MB a page on average, 0.4–3.1 s a page, so 20 of
    the slowest pages would take about 62 of the 80 seconds.
  - Note what a raster gives up: the drawing is no sharper than today when zoomed. Sharper zoom
    would need higher resolutions or tiles, which take longer to make.
- **Record the results and update the plan.** Record quality, page size, legend reading, time per
  page, peak memory, SVG size, the browser drawing times and the Poppler versions in `decisions.md`.
  Move P-2 to a confirmed decision or to the fallback, with the licensing answer. **Done**
  (2026-12-14): AD-41 (Poppler, with the licensing answer and the measurements) and AD-42 (the
  display); AD-13 updated for the previews; P-2 removed; DN-3 and DN-12 removed; the assumption, Stages
  14, 16, 17 and 18, `data-design.md` and DA-4 and DA-7 updated. Every sample legend's names were in
  its text layer; only scans need OCR (*Found in step 4*). The times and memory are checked on the
  Lambda in Stage 14.
  - Record the **display decision**: SVGs drawn by way (a) or (b), or raster images (with the
    renderer and format). Update Stage 17's *Showing a page*, and, for raster images, Stage 14's
    renderer and file format, Stage 16's tests and Stage 17's image cache. (Way (c) was chosen: Stage
    14 also makes a 36 DPI PNG preview a page, Stage 16 serves and tests it, and Stage 17 shows it
    first, then draws the SVG once onto its canvas, and caches both.)
  - Record which legends the text layer read, and which needed OCR, for Stage 18.
  - Remove DN-3 and DN-12 from [Decisions still needed](#decisions-still-needed), and update the
    *PDF rendering* assumption at the top of this plan.
  - Update Stage 14's Dockerfile line with how Poppler is installed, and its version, without
    `poppler-data`.
  - If the times or memory don't fit, change Stage 14's time table, P-4 and `data-design.md`.

---

## Stage 14: Image generation

**Status: complete** (2026-12-19), apart from two manual checks moved to Stage 14.1: the time for
20 real drawings, and the images by eye (no real drawing could be processed in time here). Both
were done there (2026-12-20).
Deployed to dev (`take-off-backend` commit `633ad46`).

- **Done:** steps 1–4, in `take-off-backend` `633ad46`.
  `just check` passes: lint, 1,345 infra and unit tests, and the synth of dev, test and prod.
- **Step 2:** the base image is pinned to
  `sha256:bc74e739465b977231c66258f8ee4f5ae6f70ec3c07572d18e0ead49f2c06296`. That tag is a single
  `linux/arm64` manifest, not an image index, so this is the manifest's digest. The local build
  (226 MB) has no `/usr/share/poppler`, and `pdftocairo` is 24.08.0. Its boto3 is 1.43.127, and
  the check prints `True`, so the fallback isn't needed. Inside the image, the handler imports and
  `render.py` counts, renders and previews `pages-4.pdf`. Two builds first failed when the Amazon
  Linux package mirror timed out from WSL; a retry worked.
- **Found in steps 1–4:**
  - The notification's invoke permission has an ID with the environment name and a hash in it
    (`AllowBucketNotificationsToTakeoff<env>ProcessingProcessingFunction<hash>`), so a
    `tests/resource_coverage.py` key may now be a glob pattern.
  - The Lambda logs in plain text (`LoggingFormat.TEXT`, not JSON as the Api stack does), so the
    `REPORT` line's `Init Duration` reads as Lambda writes it. The stack outputs
    `ProcessingLogGroupName` as well as `ProcessingFunctionName`.
  - `ReadProcessingLogs` also names the groups' log streams (`…:log-stream:*`), which
    `logs:GetLogEvents` needs.
  - `tests/unit/test_app.py` lists the stacks by name, so it lists the Processing stack too.
  - The README has a *Processing image* section: Docker and arm64 emulation for deploying, the
    local build and checks, and how to update the base image digest with the boto3 check.
- **Steps 5 and 6 done** (2026-12-19): the administrator ran `just deploy-access`, and
  `takeoff-devops` deployed dev from `633ad46`. `just integration dev` passed apart from
  `test_access.py`, whose cases IAM throttled (`SimulatePrincipalPolicy`, "Rate exceeded"); its IAM
  client now retries in adaptive mode (`5acaa9e`), and the file passes. `just integration` also
  takes file names now (`just integration dev test_access.py`, `f2e4b32`), and the CDK CLI is
  2.1151.0 (`82ff259`).
- **Measured** (2026-12-19), with a scratch upload script in `take-off-backend/tmp/` that reads the
  Lambda's log:
  - `pages-20.pdf`, 3 cold uploads: event delivery 1.2–1.4 s, cold start (`Init Duration`)
    0.31–0.61 s, run 3.5–3.7 s, `ready` 4.8–5.5 s after the upload. 3 warm uploads: event delivery
    0.7–0.8 s, run 3.2–3.5 s, `ready` 3.9–4.2 s after the upload. One log line per page; at most
    125 MB used. (Lambda sometimes started a new instance only a minute after the last run.)
  - `composite-20-slowest-pages.pdf`, warm: **`failed` with "took too long"** after 17 pages, at
    80.6 s. The pages took 42.4 s for SVGs and 31.8 s for previews, about 4.4 s a page (2.5 s SVG,
    1.9 s preview; 5.65 s at most); at most 446 MB used. All 20 pages would need about 90–95 s of
    run time against 80. The SVGs are about as fast as in WSL; the previews take about twice
    Stage 13's estimate. **Stage 14.1** renders pages in parallel to fix this, and the composite
    PDF's time check moves there. So does checking the images by eye, since no real drawing was
    processed here.
- **Step 7 done** (2026-12-19): `poppler-data` isn't in the image, the log has one line per page,
  the time table is updated with the measurements (here and in `data-design.md`), and the ECR check
  found two of the four actions unused (below); Stage 14.1 removes them.
- **Next:** Stage 14.1.

**Goal:** each page of an uploaded PDF of up to 20 pages becomes an SVG image and a 36 DPI PNG
preview within 2 minutes, made in the background with its progress in a status file (DA-6, DA-7,
NF-4, AD-7, AD-41, P-4). A PDF that can't be processed shows as `failed`, with its file name.

**Before this stage:** Stages 12 and 13 are complete. PDFs are uploaded to `pdf/{fileId}.pdf` with
their file name, percent-encoded, in `x-amz-meta-filename` (Stage 12). `render.py` renders a page to
SVG, and `tests/fixtures/pdfs/samples/composite-20-slowest-pages.pdf` is there for the time check
(Stage 13). Also needed:

- **Docker with arm64 emulation** (Stage 13, *Tools needed*): from this stage `just deploy dev`
  builds the processing Lambda's arm64 image. The emulation's registration
  (`tonistiigi/binfmt --install arm64`) is lost when WSL restarts, so check it before deploying with
  Stage 13's command (it prints `aarch64`), and install it again if needed.
- **No further sample drawings.** Crop boxes, `/Rotate` and boxes that don't start at 0,0 are covered
  by the PDFs that `test_render.py` generates. Scans aren't expected to be common, and the quality of
  their SVGs is a low priority, so none are needed.

**Time limit (NF-4).** The 2 minutes run from the upload completing to the images being ready, so they
cover the whole system, not just the Lambda:

| Step | Estimate | Measured (2026-12-19; Stage 14.1: 2026-12-20) | Allowance |
| --- | --- | --- | --- |
| S3 delivers the upload event and Lambda starts the run | 1–5 seconds | 0.7–0.8 s warm, 1.2–1.4 s cold | 15 seconds |
| Cold start (container image with Python and Poppler); none if the Lambda is warm | 2–5 seconds | 0.31–0.61 s; Stage 14.1: 0.29 s and 1.10 s | 10 seconds |
| The run itself: the Lambda's **timeout** | Bounded in Stage 13 (SVGs of 20 real pages: 39–374 s; previews add about 1 s a page in WSL); measured here | One page at a time at 2 GB: `pages-20.pdf` 3.2–3.5 s warm, 3.5–3.7 s cold; 20 real drawings about 90–95 s (stopped at 80.6 s after 17 pages). Stage 14.1, 2 pages at once at 3,008 MB: `pages-20.pdf` 4.7–5.3 s warm, 4.7 s cold; 20 real drawings **51.4–51.7 s warm, 52.6 s cold** | **90 seconds** |
| Margin | | | 5 seconds |
| **Total** | | `pages-20.pdf`: 3.9–4.2 s warm, 4.8–5.5 s cold; Stage 14.1: 5.8–6.0 s warm, 6.6 s cold. 20 real drawings (Stage 14.1): 52.0–52.8 s warm, 54.4 s cold | **120 seconds** |

- The estimates were for planning. The measurements are from 3 warm and 3 cold uploads of
  `pages-20.pdf` (generated, simple pages) and one warm upload of `composite-20-slowest-pages.pdf`;
  Stage 14.1 measured both again, rendering 2 pages at once, with 3 warm uploads and 1 cold upload
  of each (its status has the runs).
- **Event delivery:** AWS says notifications usually arrive in seconds but "can sometimes take a minute
  or longer", and gives no maximum. If delivery takes more than its allowance, a long run can miss NF-4,
  whatever the timeout is. The total time is logged, and Stage 23 adds an alarm.
- **Cold start:** Lambda limits starting a function (its *init* phase) to 10 seconds, and the function's
  timeout doesn't include it. A start that takes longer is tried again inside the 90 seconds.
- **The run:** the handler stops when **10 seconds** are left before the timeout, to write
  `status: failed` and then delete the images, so a run stopped part-way still leaves a status. It
  uses the context's remaining time, not its own clock, so a start that was tried again is counted.
  That leaves up to 80 seconds to read the PDF, render and save.
- If the measurements don't fit, change the allowances here, in `data-design.md` and in P-4, keeping the
  total at 120 seconds or less.

**A PDF that fails is still listed.** For a PDF of over 20 pages, or one Poppler can't read, the
handler deletes the PDF and writes `status: failed` (`data-design.md`, *Page limit*). Until now
`GET /v1/projects/{id}` listed only files whose PDF exists, so such a file would vanish instead of
showing as failed. So `status.json` keeps the file's name (`fileName`, percent-encoded as in the
PDF's metadata), and `details()` also lists a file ID that has a status file but no PDF, with the
name, status and `error` from that file and no images. `GET /v1/projects/{id}` also returns `error`
for every `failed` file, so the SPA can show the reason (Stage 17).

**More than one run for one PDF.** An upload link can be used again in its 5 minutes, and S3 can
deliver an event more than once, so two runs can work on the same `fileId`. Each event carries the
upload's `versionId` (the bucket is versioned) and a `sequencer`, S3's order of the writes to one key:
of two events for the same key, the one with the larger `sequencer` is the later upload (to compare
them, pad the shorter on the left with zeros, then compare as strings, as AWS documents). **The
later upload always wins.** So:

- `status.json` records the run's `sequencer` and the PDF's `versionId` (`pdfVersion`).
- **Taking the status file.** At the start the handler reads `status.json` and keeps its ETag.
  - If it holds a `sequencer` equal to or later than the event's, the event is a repeat, or another
    run has the later upload, and the handler logs it and does nothing.
  - Otherwise (no status file, or an earlier `sequencer`) it writes `processing`, conditional on what
    it read: `IfNoneMatch="*"` if there was no status file, `IfMatch` with the ETag if there was. On
    a 412 another run wrote the file in between: the handler reads it again and decides again by the
    same rule, until it has written the file or found a run with an equal or later `sequencer`.
- **Every later write of `status.json`** (`ready` or `failed`) is conditional on the ETag the run
  last wrote (`IfMatch`). A 412 means a later run has taken the file over: this run stops at once,
  writing and deleting nothing, because the later run makes every page again and cleans up (below).
- **Before saving each page's images**, the handler checks the status file is still its own
  (`head_object` with `IfMatch` set to its ETag) and stops in the same way if not. A later run writes
  `processing` before it renders anything, and rendering a page takes longer than saving one, so an
  earlier run can't overwrite a page the later run has saved.
- **Pages left by an earlier upload.** An earlier upload to the same key may have made more pages, or
  a run may have stopped part-way. So on `ready` the run lists `images/{fileId}/` and deletes every
  page's images above `pages`, and on `failed` it deletes every page's images listed there. It keeps
  `status.json`.
- The handler reads the PDF **by `versionId`**, so each run renders its own upload, and deletes an
  invalid PDF by `versionId`, so it never deletes a later upload. If the deleted version was the
  current one and an earlier upload to the same key exists, that one becomes current again, and the
  file is listed with its PDF and `failed`; the user uploads it again. This happens only when a link
  is used twice.

**A file or project deleted while it is processed.** Deleting a project (Stage 9), or one file
(not built yet: *Not covered by this plan*), deletes its PDF, its images and its `status.json`. A run working on it must not leave images
behind or bring the file back. The bucket is versioned, so a deleted PDF's version can still be read
by its `versionId`: what shows the file was deleted is that **the key's current version is no longer
the event's** (`head_object` on the key without a version gives 404, a delete marker, or another
`versionId`). So:

- **At the start**, before taking the status file, the handler checks the event's version is the
  current one. If it isn't, the file was deleted, or a later upload replaced it (whose own event
  makes the images): the handler logs it and does nothing.
- **Just after taking the status file** it checks again, because a delete can land between the first
  check and the `processing` write, which would otherwise bring the file back. If the key has **no
  current version** (404 or a delete marker), the file was deleted: it deletes the status file it
  wrote and stops. If the key has **another current version**, a later upload replaced it: it stops
  and leaves the status file, which the later run takes over (this run's `sequencer` is earlier).
  Deleting it then could remove a status file the later run has already written.
- **If the status file is gone** at a later check or write (404 from `head_object` or from the
  conditional write), the file was deleted while the run worked: the handler deletes every page's
  images listed under `images/{fileId}/`, writes no status, and stops.
- A page saved between the delete and the run's next check or write is deleted then, so nothing is
  left behind, unless the run is stopped by its timeout in between: Stage 15 writes no status for a
  deleted file, and the page is left (Stage 23 can report such images, which have no status file).
- A delete of one file, when it is built, removes the PDF first, then the status file, then the images (those
  `project.json` lists), so a run that saves a page after that list is read always finds the
  status file gone afterwards. A project delete removes all of them at once, which the checks above
  also cover.

**Python files**

- `lambdas/common/ids.py`: imports `ulid` only inside `new_id`, so `is_valid_id`, and with it
  `keys.py`, needs nothing outside the standard library, and the processing Lambda needs no
  `python-ulid`.
- `lambdas/common/keys.py`:
  - `preview_key(sub, project_id, file_id, page)`: `images/{fileId}/{n}.png` (Stage 16 uses it too).
  - `parse_pdf_key(key)`: `(sub, project_id, file_id)` for a key of the form
    `users/{sub}/projects/{id}/pdf/{fileId}.pdf` with valid parts, otherwise `None`.
  - The layout in the module's docstring adds `images/{fileId}/{n}.png`.
- `lambdas/common/status.py`: the `status.json` model and its reads and writes.
  - Fields: `status` (`processing`, `ready` or `failed`), `pages` (when `ready`), `error` (when
    `failed`), `updatedAt`, `fileName`, `sequencer` and `pdfVersion` (`data-design.md`).
  - `read(s3, bucket, key)` gives the status and its ETag, or `None` if there is no file.
  - `write(s3, bucket, key, status, etag)` writes it with `IfNoneMatch="*"` if `etag` is `None`,
    otherwise with `IfMatch`, and gives the new ETag. A 412 raises `StatusChanged`; a 404 (the file
    was deleted) raises `StatusGone`.
  - `check(s3, bucket, key, etag)`: `head_object` with `IfMatch`, raising the same errors.
  - `is_later(a, b)`: compares two sequencers as above.
- `lambdas/processing/render.py` (Stage 13) is used as it is: `count_pages` and `render_page`
  (plain `pdftocairo -svg`, which uses the crop box), `InvalidPdf` and `RenderTimeout`. Add
  `render_preview(pdf_path, page, out_path, timeout)`: `pdftocairo -png -r 36 -cropbox -singlefile
  -f n -l n`, for one page, with the same timeout and errors. `pdftocairo` adds `.png` to the name
  it is given, so the function passes `out_path` without its suffix, and `out_path` must end in
  `.png`. Add unit tests like `render_page`'s: the PNG's size is the crop box at half a pixel a
  point, to within 1 pixel each way (`pdftocairo` may round the size up rather than to the nearest
  pixel).
- `lambdas/processing/handler.py`: handles the S3 `ObjectCreated` event, for each record:
  - Decodes the key (`urllib.parse.unquote_plus`: keys in S3 events are URL-encoded) and checks it
    with `keys.parse_pdf_key`. Any other key is logged and ignored.
  - Logs the time from the event's `eventTime` (when S3 finished the upload) to the handler starting.
  - Reads `status.json`, and does nothing for a repeat event or one that a later run has
    (*More than one run*, above).
  - Checks the event's version is the PDF's current one, and does nothing if not (*A file or project
    deleted*, above). Reads that version (`versionId`) and its file name into `/tmp`, then takes the
    status file, writing `status: processing` with `fileName`, `sequencer` and `pdfVersion`, and
    checks the version is still current (deleted: delete the status file and stop; replaced: stop).
  - Checks the page count (`count_pages`, with the time left, less 10 seconds, as its timeout, as
    for the rendering). Over 20 pages, or `InvalidPdf`: writes `status: failed`
    with the reason as `error`, then deletes that version of the PDF and any page images an earlier
    upload left. No images are made.
  - Renders one page at a time. Before rendering each page it checks the time left (stopping at 10
    seconds) and that the status file is still its own. It runs `render_page` and then
    `render_preview`, each with the time left, less 10 seconds, as its timeout. Just before saving
    that page's images it checks the status file again (*More than one run*, above): a later run
    can take the file over while a page renders.
  - Saves each SVG **gzipped**, as `images/{fileId}/{n}.svg` with `Content-Encoding: gzip` and
    `Content-Type: image/svg+xml` (Stage 13 measured SVGs at about 5 times their PDF's size, and
    gzip at about a sixth of that). Then it saves the page's preview as `images/{fileId}/{n}.png`
    with `Content-Type: image/png` (not gzipped; AD-42).
  - Deletes each page's files from `/tmp` once saved, and its local copy of the PDF at the end (also
    when it fails; the uploaded PDF in S3 is deleted only as the steps above say),
    so `/tmp` (512 MB, the default) holds the PDF (up to 20 MB) and one page's files (SVGs up to
    about 13 MB) at most.
  - Logs one line per page: the page number, the SVG's and the preview's time, and their sizes (the
    SVG before and after gzip).
  - When 10 seconds are left, or on `RenderTimeout`: writes `status: failed` with "took too long",
    then deletes every page's images listed under `images/{fileId}/`.
  - Every clean-up of page images (on `ready`, `failed`, or a deleted file) is one listing of
    `images/{fileId}/` and one `delete_objects` call (up to 40 keys, under its limit of 1,000), not
    one call per object, so it fits in the 10 seconds left.
  - Finally writes `status: ready` with `pages`, deletes any page's images above `pages`, and logs
    the time from `eventTime` to the status being written.
  - On `StatusChanged` it stops as *More than one run* says, and on `StatusGone` as *A file or
    project deleted* says.
  - Unexpected errors (for example a malformed event) are **not** caught, so they reach the failure
    path in Stage 15. Until Stage 15 is deployed, a run that crashes leaves its status at
    `processing`.
  - Uses only the standard library, boto3 and `common` (`keys`, `ids`, `status`), with plain
    `logging`.
- `lambdas/processing/Dockerfile`: the AWS Python 3.13 arm64 base image, pinned by digest (updated by
  hand), plus Poppler, as Stage 13's scratch Dockerfile (*Found in step 3*): `dnf install -y
  --setopt=install_weak_deps=0 poppler-utils` (Amazon Linux 2023's 24.08.0, the version Stage 13
  measured), then `rpm -e --nodeps poppler-data`, because `poppler` requires it (AD-41); a manual
  check below confirms it is gone. It then copies `common/` and `processing/` into
  `${LAMBDA_TASK_ROOT}`, with `CMD ["processing.handler.handler"]`.
  - **No Python packages are installed**, and there is no `requirements.txt`: the base image
    provides boto3 (step 2 checks it is new enough for conditional writes). A unit test checks
    that every import in `processing/` and in the `common` modules it uses is from the standard
    library, boto3 or botocore, or `common` or `processing`, so a new dependency can't be added
    without the test, and this plan, changing.
  - The build context is `lambdas/` (the handler imports `common`), with the Dockerfile given as
    `processing/Dockerfile`. The asset's `exclude` list leaves out everything but `common/` and
    `processing/` (and `__pycache__`), so a change to the API's code doesn't change the image's hash
    or rebuild it.
- `infra/takeoff_infra/bundling.py`: **the API Lambda's zip leaves out `processing/`**, which the API
  never imports, from what it copies and from `lambda_asset_hash`, so a change to the processing
  code doesn't redeploy the API Lambda. Unit tests (`tests/unit/test_bundling.py`): the zip has no
  `processing/`, and a change to a file in `processing/` doesn't change the hash.
- `lambdas/api/project_store.py`: `details()` lists a file ID with a status file and no PDF (a valid
  ID only), with `fileName` (decoded), `status` and `error` from `status.json` and `images: []`. For
  a file with its PDF, the name still comes from the PDF's metadata. Every `failed` file has its
  `error` in the response (other files have no `error`). `_status` returns the status record, not
  only its `status`.
- `scripts/ops/user_projects.py`: prints a failed file's `error` after its status. It uses
  `details()`, so it lists files with only a status file without other changes.
- `tests/integration/test_pdf_upload.py`: `test_upload_the_4_page_pdf` (Stage 12) asserts the new
  file's status is `pending`, which races with processing from this stage. It accepts `pending`,
  `processing` or `ready` instead, and the other fields as before.
- `infra/takeoff_infra/stacks/processing.py`: the `Takeoff-<env>-Processing` stack.
  - The processing Lambda from the container image (`DockerImageFunction`, arm64, 2 GB, 90-second
    timeout). The image asset is built for arm64 (`platform=Platform.LINUX_ARM64` on
    `DockerImageCode.from_image_asset`), to match the function's architecture. An event invoke
    config with `retry_attempts=0` (AD-10), and its log group as the Api stack's.
  - The data bucket is referred to by name (`s3.Bucket.from_bucket_name` with `data_bucket_name`),
    as the Api stack does, not passed from the Data stack: a notification on the Data stack's own
    bucket would make the two stacks depend on each other. `add_event_notification` for
    `OBJECT_CREATED` with the filter prefix `users/` and suffix `.pdf` puts CDK's notifications
    custom resource (`Custom::S3BucketNotifications`, with its handler Lambda and role) and the
    Lambda's invoke permission in this stack. That handler keeps any notifications that this stack
    didn't make.
  - The processing Lambda's role, scoped to this environment's bucket: `s3:GetObject` and
    `s3:GetObjectVersion` on `users/*/projects/*/pdf/*`, and `s3:DeleteObjectVersion` there (to
    delete an invalid upload's version); `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on
    `users/*/projects/*/images/*`; and `s3:ListBucket` on the bucket with the prefix `users/`, so a
    missing `status.json` gives 404 rather than 403.
- `infra/takeoff_infra/environment.py`: adds the Processing stack, after the Data stack
  (`processing.add_stack_dependency(data)`), to the stacks it returns.
- `infra/takeoff_infra/access.py`, **`Takeoff-cf-exec`** (`cf_exec_statements()`): a
  `TakeoffContainerImages` statement allowing `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`,
  `ecr:GetRepositoryPolicy` and `ecr:SetRepositoryPolicy` on the CDK container-assets repository
  (`arn:aws:ecr:eu-west-2:303770518256:repository/cdk-<qualifier>-container-assets-303770518256-eu-west-2`),
  in `eu-west-2`. Lambda needs whoever creates or updates a function from an image to be able to read
  the image, and to read and set the repository's policy if that policy doesn't let Lambda pull the
  image. The bootstrap's repository may already have such a policy: if the first deploy shows an
  action isn't needed, remove it; if the deploy is refused for another, add that, as earlier stages
  did. Its docstring adds the container image.
- `infra/takeoff_infra/access.py`, **`Takeoff-devops-scripts`**: a `ReadProcessingLogs` statement
  allowing `logs:FilterLogEvents`, `logs:GetLogEvents` and `logs:DescribeLogStreams` on
  `arn:aws:logs:eu-west-2:303770518256:log-group:Takeoff-*-Processing-*` (and its streams), in
  `eu-west-2`. The Processing stack's log groups are unnamed, so CloudFormation names them
  `Takeoff-<env>-Processing-...`, as with the Api stack's (`API_LOG_GROUPS`). The manual checks read
  the processing Lambda's log lines and `REPORT` lines with it, and Stage 15's check reads the failure
  handler's. A test in `tests/infra/test_access.py` checks the statement, and one in
  `tests/integration/test_access.py` (the policy simulator) that it allows reading a Processing log
  group but not another `Takeoff-*` one.
- No other policy changes:
  - `Takeoff-boundary` already allows `s3:*` on the Take-off buckets and writing logs, which is all
    the processing Lambda and the notifications handler do.
  - `Takeoff-devops-cdk` already assumes every `cdk-<qualifier>-*` role, the image-publishing role
    included.
  - `Takeoff-devops-scripts` already lists the data buckets and reads their objects, which is all the
    integration tests do outside the API; it needs only the log statement above.
- `tests/resource_coverage.py`: a `Processing` entry for every resource in the stack: the function,
  its role and policy, its event invoke config, its log group, its invoke permission, and the
  notifications custom resource with its handler and role. Each maps to a test in
  `tests/integration/test_processing.py`.

**AWS resources**

- `Takeoff-<env>-Processing` stack: ECR image asset, processing Lambda and log group, event invoke
  config, S3 event notification (custom resource, its handler Lambda and role), the Lambda's invoke
  permission, its IAM role.
- `Takeoff-cf-exec`: the ECR statement, and `Takeoff-devops-scripts`: the log statement (`just
  deploy-access`, by the administrator).

In this order:

1. `ids.py`, `keys.py`, `status.py`, `render_preview`, `handler.py`, `project_store.py`,
   `user_projects.py` and `bundling.py`, with their unit tests, and the change to
   `test_pdf_upload.py`; `just check`.
2. The Dockerfile, with the base image pinned to its current digest (`docker buildx imagetools
   inspect public.ecr.aws/lambda/python:3.13-arm64` gives it; use the digest of the image index or
   of its `linux/arm64` manifest, and note which). Build it locally (`docker build --platform
   linux/arm64 -f lambdas/processing/Dockerfile lambdas`) and check `poppler-data` is gone (manual
   checks, below). Then check the image's boto3 supports S3's conditional writes, which the
   status file depends on: the unit tests use the newer boto3 from `uv.lock`, so they can't show it.
   Run this with `docker run --rm --entrypoint python <image> -c "..."`; it must print `True`:

   ```python
   import boto3
   print({"IfMatch", "IfNoneMatch"} <= set(
       boto3.client("s3", region_name="eu-west-2")
       .meta.service_model.operation_model("PutObject").input_shape.members))
   ```

   If it prints `False`, pin a newer digest. Only if no published image is new enough, install
   `boto3` in the image after all, the one exception to *No Python packages are installed*, and say
   so there. `boto3` isn't in the `lambda` dependency group (the Lambda runtime provides it), so add
   a `processing` group to `pyproject.toml` holding only `boto3`, run `uv lock`, and commit
   `lambdas/processing/requirements.txt` from `uv export --frozen --only-group processing
   --no-emit-project` (uv isn't in the image), with a unit test that it matches `uv.lock`. The
   Dockerfile installs it with `pip install -r requirements.txt --target ${LAMBDA_TASK_ROOT}`, and
   the import check then allows that group's packages too.
3. The `Takeoff-cf-exec` and `Takeoff-devops-scripts` changes and their tests; `just check`; commit
   and push. The administrator runs `just deploy-access`.
4. The Processing stack, `environment.py`, the infra tests and `tests/resource_coverage.py`;
   `just check`; commit and push.
5. Check the arm64 emulation is registered (*Before this stage*). `takeoff-devops`: `just deploy dev`,
   which builds and pushes the image, creates the Processing stack, and updates the API Lambda (its
   zip no longer has `processing/`).
6. `just integration dev`.
7. The manual / sanity checks below; update the time table here, in `data-design.md` and P-4 if the
   measurements need it.

**Automated tests**

- Infra (`tests/infra/test_processing.py`): the function is an arm64 container image with 2048 MB
  and a 90-second timeout, and the image asset's platform is `linux/arm64`; `retry_attempts` is 0;
  the notification is for `ObjectCreated` with the prefix `users/` and the suffix `.pdf`; the role
  has exactly the S3 access above, in this environment's bucket only; every role carries
  `Takeoff-boundary`; the Processing stack depends on the Data stack and the Data stack has no
  notification of its own. `test_access.py`: `Takeoff-cf-exec` allows the four ECR actions on the
  container-assets repository only, and `Takeoff-devops-scripts` allows reading only the
  Processing log groups (with the three log actions above).
- Unit (with moto and a fake clock; if moto doesn't honour `IfMatch` and `IfNoneMatch`, the tests
  that need them wrap its client in a small stand-in that does):
  - A 4-page PDF writes 4 SVGs, 4 PNG previews and `ready` with `pages: 4`, `fileName`, `sequencer`
    and `pdfVersion`. Each SVG is saved gzipped, with `Content-Encoding: gzip` and
    `Content-Type: image/svg+xml`, and unzips to a well-formed SVG; each preview is a PNG with
    `Content-Type: image/png`. `/tmp` holds none of the run's files afterwards.
  - 21 pages, corrupt, non-PDF or password-protected: `failed` with `fileName` and `error`, the PDF's
    version deleted, no images.
  - 10 seconds left after page 2, or reached while page 3's SVG or preview is being made: `failed`
    with "took too long", and no page images left.
  - The times from `eventTime` are logged, and one line for each page.
  - Keys outside the expected pattern are ignored; a URL-encoded key in the event is decoded.
  - **More than one run:**
    - An event whose `sequencer` is equal to or earlier than the status file's changes nothing.
    - An event whose `sequencer` is later than the status file's takes it over (`IfMatch` with its
      ETag), and on a 412 reads it again and decides again: it writes over an earlier run's file
      that appeared in between, and stops for a later or equal one.
    - A later run that takes the status file while an earlier one is working (between pages,
      while a page renders, and between the `processing` write and the page count) makes the
      earlier run stop without saving that page, writing or deleting anything, and the later run
      ends `ready`.
    - A 3-page upload after a 5-page one ends with `images: [1, 2, 3]`; a failed upload after a
      ready one leaves no page images.
    - `is_later` gives the right order for sequencers of different lengths.
  - **Deleted while processed:** a PDF whose current version isn't the event's at the start (deleted,
    or replaced) changes nothing and writes no status; one deleted just after the `processing` write
    makes the run delete its status file and stop; one replaced by a later upload just after it
    makes the run stop and leave the status file, which the later run then takes over and ends
    `ready`; a status file deleted between pages, or before the `ready` write, makes the run
    delete every page's images and write no status.
  - `status.write` uses `IfNoneMatch="*"` with no ETag and `IfMatch` with one, and raises
    `StatusChanged` on a 412 and `StatusGone` on a 404; `status.check` raises the same.
  - `keys.preview_key` and `keys.parse_pdf_key` (valid keys, and keys with a wrong part, an extra
    folder, or another suffix). `ids.is_valid_id` works without importing `ulid`.
  - The import check for the processing code (above).
  - `details()`: a file ID with only a status file is listed with the name, status and `error` from
    it and no images; one with neither is not listed; an invalid ID is not listed; a `failed` file
    with its PDF has its `error`, and a `ready` one has none.
  - `user_projects.py` prints a failed file's error.
- Integration (`tests/integration/test_processing.py`):
  - Upload the 4-page fixture; `GET /v1/projects/{id}` shows it `ready` with `images: [1, 2, 3, 4]`,
    and 4 SVGs and 4 previews exist.
  - Upload the 20-page fixture; `ready` **within 120 seconds** of upload (NF-4).
  - Upload the 21-page and corrupt fixtures; `GET /v1/projects/{id}` shows each `failed`, with its
    file name and `error`, and its PDF is gone.
  - Upload the 20-page fixture and delete its project as soon as its status is `processing`; 2
    minutes later nothing is left under the project's folder (no status file and no images; only
    noncurrent versions, which the lifecycle rule removes).
  - `test_pdf_upload.py`'s upload test passes whether or not processing has started (above).

**Manual / sanity checks**

- **The images by eye: moved to Stage 14.1** (2026-12-19; done there 2026-12-20), because no
  real drawing was processed here: the composite PDF failed and its images were deleted, and
  `pages-20.pdf` has only generated pages. (It was: open a few SVGs and previews from the S3
  console and compare with the PDF.)
- Build the image locally and check `poppler-data` isn't in it: `docker run --rm --entrypoint ls
  <image> /usr/share/poppler` fails with "No such file or directory" (AD-41). **Done** (2026-12-19):
  built from `5acaa9e`, it fails as expected, and `rpm -q` reports `poppler-data` not installed
  and `poppler-utils` 24.08.0.
- Check the processing Lambda's logs show one line per page with timing.
- **Check the time estimates.** Upload the 20-page fixture straight after a deploy (a cold start), then
  several more times. Compare the logged times with the table: event delivery (the time from
  `eventTime` to the handler starting, less any cold start), the cold start (`Init Duration` in the log's
  `REPORT` line), the run, and the total. Update the estimates here and in `data-design.md`.
  - **The run with real drawings: moved to Stage 14.1** (2026-12-19; done there 2026-12-20),
    because the warm run took too long (*Status*, above). Stage 13 left this to here: its bounds
    were 39 s (WSL, x86) to 374 s (arm64 emulated) for 20 pages. The fixture's pages are simple, so also upload
    `tests/fixtures/pdfs/samples/composite-20-slowest-pages.pdf` (20 of the slowest real pages,
    6.4 MB; not committed), warm and cold. Its previews add to the time: in WSL about 1 s a page
    (Stage 13), so its run there might take 60–65 s. It must reach `ready` within the 80 seconds
    of run time, with the time per page logged. If it doesn't, change the allowances above, P-4 and
    `data-design.md` (for example more memory, which gives Lambda more CPU, or rendering pages in
    parallel), before going on.
- **The ECR actions** (the administrator: `takeoff-devops` has no CloudTrail access). After the first
  deploy, check in CloudTrail which of the four ECR actions it used, and remove any it didn't.
  **Done** (2026-12-19): the CloudFormation role called `BatchGetImage` and
  `GetDownloadUrlForLayer`, but not `GetRepositoryPolicy` or `SetRepositoryPolicy`, and the
  repository's policy is the CDK bootstrap's own. Stage 14.1 removes the two policy actions.

---

## Stage 14.1: Render pages in parallel

**Status: complete** (2026-12-20). 20 real drawings are `ready` in about 52 s of run time, warm
and cold, inside the 80 seconds. Step 1 is done (`just deploy-access`, 2026-12-19). Step 3's first
`just deploy dev` (2026-12-19) failed and rolled back: the account's Lambda quota allows at most
**3,008 MB** of memory for now (AWS gives new accounts lower memory and concurrency quotas and raises
them with use; above that only through an AWS Support case). So this stage uses **3,008 MB and 2
pages at once** instead of 6,144 MB and 3. The intention is to move to 6,144 MB and 3 pages at once
as soon as the quota is raised. `just integration dev` passes, and step 3's deploy shows the two
remaining ECR actions are enough.

**The run with real drawings** (2026-12-20, `composite-20-slowest-pages.pdf`, 3,008 MB, 2 pages at
once): all four runs reached `ready`, with about 27 seconds of the 80 to spare.

| Run (UTC) | Start | Run (`Duration`) | `ready` after the upload | Most memory used | Slowest page |
|---|---|---|---|---|---|
| 17:55:01 | cold (`Init Duration` 1.10 s) | 52.6 s | 54.4 s | 599 MB | page 1, 6.40 s |
| 17:58:57 | warm | 51.7 s | 52.7 s | 599 MB | page 1, 6.67 s |
| 18:00:15 | warm | 51.6 s | 52.8 s | 605 MB | page 11, 5.68 s |
| 18:01:34 | warm | 51.4 s | 52.0 s | 609 MB | page 6, 6.43 s |

Each run's pages took 48.6–49.5 s of SVG rendering and 40.9–41.6 s of previews in all, about 90 s
of work done in about 52 s: about 1.75 times as fast as one page at a time (Stage 14 stopped after
17 pages at 80.6 s), close to the 1.7 vCPUs. The estimate was roughly 55 s. The most memory used
(599–609 MB, against Stage 14's 446 MB at one page at a time) is about a fifth of the 3,008 MB.

**`pages-20.pdf`** (2026-12-20, 3,008 MB, 2 pages at once): all four runs reached `ready`.

| Run (UTC) | Start | Run (`Duration`) | `ready` after the upload | Most memory used |
|---|---|---|---|---|
| 20:35:55 | cold (`Init Duration` 0.29 s) | 4.7 s | 6.6 s | 126 MB |
| 20:37:18 | warm | 4.7 s | 5.8 s | 129 MB |
| 20:37:31 | warm | 4.8 s | 5.9 s | 132 MB |
| 20:37:44 | warm | 5.3 s | 6.0 s | 132 MB |

The runs are about 1.3 s longer than Stage 14's (3.2–3.5 s warm, 3.5–3.7 s cold), though the
rendering took less time (0.4 s of SVGs and 0.6 s of previews in all, against 0.4 s and 0.9 s), so
the extra time is spent elsewhere in the run; not yet looked into. It is far inside the 80 seconds.
The most memory used is about the same as Stage 14's 125 MB.

**The images by eye** (2026-12-20): the composite PDF's SVGs and previews look as the PDF does,
including the slowest pages and those with large raster images. Rendering in parallel changed
nothing in them.

**Step 5 done** (2026-12-20): the times are in Stage 14's time table, `data-design.md` (*Time
limit*) and P-4.

- **Next:** Stage 15.

**Goal:** a PDF of 20 real drawings is `ready` within the 80 seconds of run time (NF-4, P-4), warm and
cold, with a clear margin. Stage 14 rendered `composite-20-slowest-pages.pdf` one page at a time and
stopped after 17 pages at 80.6 s (about 4.4 s a page: 2.5 s SVG, 1.9 s preview).

**Before this stage:** Stage 14 is deployed to dev, its automated tests pass, and its other manual
checks are done. The scratch upload script (`take-off-backend/tmp/upload_check.py`) uploads a PDF
through the API, waits for it, and records the times from the Lambda's log.

**Why parallel, and why more memory.** Lambda's CPU grows with its memory: about 1 vCPU at 1,769 MB,
up to 6 at 10,240 MB. `pdftocairo` uses one core, so at 2,048 MB the pages are rendered one after
another on about one CPU, and more memory alone gains little (why P-4 first chose 2 GB). Rendering
**2 pages at once** at **3,008 MB** (about 1.7 vCPUs, the most the account's quota allows for now)
should bring the composite PDF's run from about 90–95 s to roughly 55 s: inside the 80 s, but with
less to spare than the plan's first choice, **3 pages at once at 6,144 MB** (about 3.5 vCPUs, about
30–35 s), which is used once the quota is raised. Memory isn't the limit: one page used at most
322 MB in Stage 13 and the whole run at most 446 MB in Stage 14, so 3 pages at once need well under
2 GB. Lambda bills memory × time, so a run three times as fast at three times the memory costs about
the same. **Finding the cheapest memory and number of pages at once is left to Stage 23** (Power
Tuning); this stage only makes the time fit.

**How the pages are rendered**

- The handler renders up to **N pages at once** in a thread pool (`concurrent.futures
  .ThreadPoolExecutor`). Threads are enough: each render is a separate `pdftocairo` process, and the
  thread only waits for it. N comes from the environment variable `PAGES_AT_ONCE`, set by the stack
  (2, or 3 once the quota is raised); a missing or invalid value means 1, Stage 14's behaviour.
  The boto3 S3 client is shared by the threads (clients are thread-safe; sessions aren't).
- Each page does what it does in Stage 14, in the same order: check the time left and the status
  file, `render_page`, then `render_preview` (each with the time left less 10 seconds as its
  timeout), check the status file again, save the SVG gzipped and the preview, delete its local
  files, and log its line. Pages may finish out of order; the log lines say which page each is.
- **Stopping.** The first page to raise (`RenderTimeout`, `StatusChanged`, `StatusGone`, or 10
  seconds left) sets a stop flag: no further page starts, and a page already rendering checks the
  flag before saving and stops without saving. Saves are made one page at a time, and the flag is
  set between them, so no page saves after the first error. No render needs to be killed: each
  one's timeout ends no later than the stop point, and `subprocess.run` kills the program on its
  timeout. The run waits for every page to end, then does what Stage 14 does for that error (write
  `failed` and delete the images, or stop writing and deleting nothing after a takeover). So the
  clean-up listing of `images/{fileId}/` always comes after the last save.
- `ready` is written only after every page is saved, as now. The start line also logs N.
- `/tmp` holds the PDF (up to 20 MB) and up to N pages' files (SVGs up to about 13 MB each), so
  about 60 MB at N = 3, inside the 512 MB default. A page's local files are deleted however it
  ends.

**Two ECR permissions removed from `Takeoff-cf-exec`.** Stage 14 gave it four ECR actions on the
CDK container-assets repository, so that CloudFormation could create the processing Lambda from its
image: `BatchGetImage` and `GetDownloadUrlForLayer`, and `GetRepositoryPolicy` and
`SetRepositoryPolicy` in case Lambda had to give itself access to the repository. Stage 14's ECR
check (2026-12-19, in CloudTrail, for the first deploy) found that the CloudFormation role
(`cdk-hnb659fds-cfn-exec-role-…`) called `BatchGetImage` and `GetDownloadUrlForLayer`, but neither
policy action. The repository's policy is exactly the one the CDK bootstrap stack gives it
(`LambdaECRImageRetrievalPolicy`, which lets `lambda.amazonaws.com` pull images for any function in
the account, and `EmrServerlessImageRetrievalPolicy`), so Lambda never needed to change it. Only
`BatchGetImage` and `GetDownloadUrlForLayer` stay. (A `BatchGetImage` by
`cdk-hnb659fds-image-publishing-role-…` is CDK pushing the image, and doesn't use `Takeoff-cf-exec`.)

**Python files**

- `lambdas/processing/handler.py`: the thread pool and stop flag above; `PAGES_AT_ONCE` read once.
- `infra/takeoff_infra/stacks/processing.py`: `PROCESSING_MEMORY_MB` 3008, and `PAGES_AT_ONCE=2` in
  the function's environment, with a comment that they are to become 6144 and 3 once the quota is
  raised.
- `infra/takeoff_infra/access.py`: `CONTAINER_IMAGE_ACTIONS` keeps only `ecr:BatchGetImage` and
  `ecr:GetDownloadUrlForLayer`; its comment says the bootstrap's repository policy already lets
  Lambda pull images.

**AWS resources:** the processing Lambda's memory and environment change, and `Takeoff-cf-exec`
loses `ecr:GetRepositoryPolicy` and `ecr:SetRepositoryPolicy`. Nothing new.

In this order:

1. The `access.py` change and its infra test; `just check`; commit and push. The administrator
   runs `just deploy-access`. This comes first, so that step 3's deploy, which updates the
   function's image, shows the two remaining actions are enough.
2. `handler.py` and its unit tests, the stack and its infra tests; `just check`; commit and push.
3. Check the arm64 emulation is registered (Stage 14, *Before this stage*). `takeoff-devops`:
   `just deploy dev`.
4. `just integration dev`.
5. The manual / sanity checks below. Record the times in this stage's status, and update Stage 14's
   time table, `data-design.md` (*Time limit*) and P-4.

**Automated tests**

- Infra (`tests/infra/test_processing.py`): the function has 3008 MB and `PAGES_AT_ONCE` 2 (Stage
  14's test of 2048 MB changes).
- Infra (`tests/infra/test_access.py`): `Takeoff-cf-exec`'s ECR statement allows exactly
  `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer`, on the container-assets repository only
  (Stage 14's test of four actions changes, and its name no longer says it sets the policy).
- Unit (`tests/unit/test_processing_handler.py`, with a stand-in render that records how many pages
  are rendering at once):
  - With `PAGES_AT_ONCE` 3, `pages-20.pdf` has 3 pages rendering at once at most and at least once,
    and ends `ready` with 20 SVGs and 20 previews; with it unset or invalid, 1 at most. (The renders
    are stand-ins, so the 20 pages cost no time.)
  - A page that raises `RenderTimeout` while others are rendering: no further page starts, no page
    saves after it, the status is `failed` with "took too long", and no page images are left.
  - 10 seconds left while pages are rendering: the same.
  - A later run that takes the status file while pages are rendering: no page of the earlier run is
    saved after that, and the earlier run writes and deletes nothing.
  - The status file deleted while pages are rendering: every page's images are deleted and no
    status is written.
  - One log line per page, whatever order the pages finish in.
  - Stage 14's tests still pass; those that depend on page order run with `PAGES_AT_ONCE` 1.
- Integration: unchanged. Stage 14's tests already check `ready`, `failed` and the 2 minutes.

**Manual / sanity checks** (with the upload script)

- Step 3's `just deploy dev` succeeds after `just deploy-access`: CloudFormation updates the
  function's image with only the two remaining ECR actions.

- **The run with real drawings** (moved from Stage 14): upload
  `tests/fixtures/pdfs/samples/composite-20-slowest-pages.pdf` warm, several times, and cold (straight
  after a deploy, or after the Lambda has been idle for a while; a run was cold if its `REPORT` line
  has an `Init Duration`). Each must reach `ready` within the 80 seconds of run time, with time
  to spare. If it doesn't, the 3,008 MB quota leaves no room to raise the memory: record the
  times, and choose between waiting for the quota to be raised and splitting a PDF's pages across
  several Lambda runs. The cheapest setting will be determined in Stage 23 (Monitoring, limits and tuning).
- `pages-20.pdf` warm and cold: compare with Stage 14's times.
- The most memory used (the `REPORT` line's `Max Memory Used`) stays well under 3,008 MB.
- **The images by eye** (moved from Stage 14, where no real drawing was processed): once the
  composite PDF is `ready`, open several of its SVGs and previews from the S3 console (the upload
  script prints the folder) and compare them with the PDF, including the slowest pages and a scan if
  it has one. They should look as the PDF does, as in Stage 13, and rendering in parallel should
  change nothing in them.

---

## Stage 15: Processing failure handling

**Status: complete** (2026-12-21). Deployed to dev (`take-off-backend` commits `2031d72` and
`f9aeadc`); `just integration dev` and the manual / sanity check pass.

**Goal:** a PDF never stays in `processing`: if making its images crashes or times out, its status
becomes `failed` (AD-10).

**Before this stage:** Stages 14 and 14.1 are complete, and `project.json` (AD-43) is deployed to
dev with `just integration dev` passing. Docker's arm64 emulation is registered (Stage 14, *Before
this stage*), since `just deploy dev` still builds the processing Lambda's image.
`common.status.is_later` pads the shorter `sequencer` on the left, as AWS documents (fixed
2026-12-20, after Stage 14.1; Stage 14, *More than one run*): commit it before step 1, since the
failure handler reuses it; it reaches dev with step 3's deploy, if not before.

**How it is triggered.** S3 invokes the processing Lambda asynchronously with no retries
(`retry_attempts=0`, Stage 14). A run that raises or times out (not one that stops itself and
writes `failed`) is sent at once to its on-failure destination, the failure queue, as a record whose
`requestPayload` is the S3 event. The queue's event source invokes the failure handler; a record it
fails on 3 times goes to the dead-letter queue.

**Python files**

- `lambdas/failure_handler/handler.py`: reads on-failure destination records from SQS, one at a
  time (batch size 1). For each record in `requestPayload.Records` it takes the S3 key (decoded
  with `unquote_plus`, as the processing Lambda does), `sequencer` and, if it has one, `versionId`,
  and writes `status: failed` with the error "Preparing the drawing failed." (a constant, as the
  processing Lambda's messages are; the SPA shows it), by Stage 14's rule that the later upload
  wins (*More than one run*). It reads `status.json` first (`common.status`, Stage 14), then:
  - **a later `sequencer`** than the record's: a later run has the file, so it changes nothing;
  - **the same `sequencer`**: changes nothing if the status is `ready` or `failed` (the run finished),
    and writes `failed` if it is still `processing`;
  - **an earlier `sequencer`**: the crashed run was for a later upload, which is now the file, so it
    writes `failed`, even over a `ready` from the earlier upload;
  - **no status file**: writes `failed` if that version is still the PDF's current one (or, with no
    `versionId`, if the PDF exists), and otherwise changes nothing, because the file or its project
    was deleted (Stage 14, *A file or project deleted*).

  The `failed` status records the **crashed run's** `sequencer`, and its `versionId` as
  `pdfVersion` (none if the record has none), so later comparisons see the upload that now has the
  file: if it kept an earlier upload's `sequencer`, a second delivery of the crashed upload's event
  would count as later and render a version that has already failed. Its `fileName` comes from the
  current PDF's metadata in every case (an earlier upload's status may have another name), or, if
  the PDF has gone, from the status it replaces.

  **A known limit:** S3 can deliver one event twice. The second run normally stops at once (*the
  same upload has the status file*), but if it crashes before that, the failure handler sees the
  same `sequencer` with `processing` and writes `failed` over the first run, which is still working
  and then stops. This is rare (a crash in a run that does almost nothing), so it is accepted
  rather than guarded with timing checks.

  Each write is conditional on the ETag it read (`IfNoneMatch="*"` if there was no status file); on
  a 412 it reads the status again and decides again, and on a 404 (deleted in between) it stops.
  After writing `failed` it deletes every page's images listed under `images/{fileId}/`, as the
  processing Lambda does on `failed`.
  It follows the project's `project.json` rules (AD-43, `common.project_file`), as the processing
  Lambda does: the status file is added as `pending` before it is written and set to `ready` after,
  and the images it deletes have their entries removed; a project it finds `deleted` has its delete
  finished, and then it stops. A run that ended in `ProjectBusy` or `ConflictingUpdate` reaches it
  as any other crash does.

  **A crashed run's `pending` entries.** A crashed run can leave entries `pending` that no writer
  will finish: they would block every later write of those files (`add_pending` raises
  `ConflictingUpdate`), including the failure handler's own write of the status file, and keep a
  deleted project's `project.json` (`delete_project` stops while any entry is `pending`). `forget`
  removes only `ready` entries, and a page saved as `pending` but never written has no object to
  list. So once the failure handler has decided to write `failed`, it owns the file and takes its
  entries over (`ProjectFile.take_over`, below): first the PDF's and the status file's, before it
  adds the status file as `pending`; then, after writing `failed`, every entry under
  `images/{fileId}/`, before it deletes the images. Each `pending` entry taken over is set to
  `ready` if its object exists and removed if not, so the usual steps (`forget`, `delete_project`)
  then work. When it decides to change nothing, it takes nothing over (a later run owns the
  entries), unless a 412 changes its decision: by then it has taken over the PDF's and the status
  file's entries. That is usually harmless (a later run's `pending` status entry becomes `ready`),
  but if the later run was writing the file's first status file, the entry is removed because the
  object doesn't exist yet, and that status file is then not listed, so a project delete leaves it.
  The window is a few milliseconds between two writes, so this is a known limit too.
- `lambdas/common/project_file.py`: `take_over(paths, exists)` sets each of `paths` that is
  `pending` to `ready` if `exists(path)` and removes its entry if not, in one conditional write
  (retried as other changes are); `ready` entries and paths with no entry are left alone. A project
  found `deleted` has its delete finished, and `ProjectDeleted` is raised, as `add_pending` does.
  With `paths` given as a folder (`images/{fileId}/`), every entry under it is taken over.
  **Whether an object exists** is the caller's to say. The failure handler's role may read only the
  status files and PDFs, so it uses a `HeadObject` only for the PDF and the status file; for the
  images it uses one listing of `images/{fileId}/` (`s3:ListBucket`), the same listing its image
  clean-up makes, and no `HeadObject` on an SVG or preview, which would be refused (403).
- `infra/takeoff_infra/stacks/processing.py`: SQS queue as the processing Lambda's on-failure
  destination (added to the event invoke config that `retry_attempts=0` already makes), encrypted
  with SQS-managed keys (SSE-SQS, so no KMS key or permissions); a dead-letter queue for the failure
  queue (after 3 receives), keeping messages for **14 days** (the most SQS allows; the default
  4 days could lose a record over a long weekend before Stage 23's alarm exists). The queues are
  named `takeoff-<env>-processing-failures` and `takeoff-<env>-processing-failures-dlq`, so the
  policies below can name them. Stack outputs `FailureQueueUrl` and `FailureDlqUrl`, for the
  integration test (`ProcessingFunctionName` is already output, from Stage 14).
  - **The failure-handler Lambda:** a zip function on arm64 from the shared bundle
    (`lambda_code()`, which has `common/`), 256 MB, **30-second timeout**, with an SQS event source
    of **batch size 1**, so a record that fails is retried, and goes to the DLQ, on its own. The
    failure queue's **visibility timeout is 180 seconds** (six times the function's timeout, as AWS
    advises for SQS event sources; it must be at least the timeout, or the event source mapping is
    refused). Its log group is in this stack with no name set, so it is named
    `Takeoff-<env>-Processing-…`, which Stage 14's `ReadProcessingLogs` statement already covers.
  - **Its role**, in this environment's bucket only: read and write `images/*/status.json` and
    `project.json`; read the PDFs, by version too, and their metadata (`s3:GetObject`,
    `s3:GetObjectVersion` on `pdf/*`); delete under `images/`; and, to finish a project's delete
    (`delete_project` deletes every file the project lists), delete PDFs, data files and
    `project.json`, as the processing Lambda's role may. `s3:ListBucket` on the bucket with **no
    prefix condition**, as the processing Lambda's: a read carries no `s3:prefix`, so with one a
    missing status file would give 403, not 404 (Stage 14).
- `infra/takeoff_infra/access.py`. There is no SQS in any policy yet, and the event source mapping
  isn't a `function:` resource, so:
  - **`Takeoff-cf-exec`**: `sqs:*` on `arn:aws:sqs:eu-west-2:303770518256:takeoff-*`; the event source
    mapping actions (`lambda:CreateEventSourceMapping`, `GetEventSourceMapping`,
    `UpdateEventSourceMapping`, `DeleteEventSourceMapping`, `ListEventSourceMappings`,
    `TagResource`), which take `event-source-mapping:*` or `*` as their resource, in `eu-west-2`.
  - **`Takeoff-boundary`**: `sqs:SendMessage` (the processing Lambda's destination) and
    `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes`, `sqs:ChangeMessageVisibility`
    (the failure handler's event source), and `sqs:GetQueueUrl` (CDK's grants give it to both roles),
    on the `takeoff-*` queues; each role's own policy is narrower.
  - **`Takeoff-devops-scripts`**: `lambda:InvokeFunction` on the dev and test processing Lambdas only
    (`function:Takeoff-dev-Processing-*` and `function:Takeoff-test-Processing-*`; integration tests
    never run against prod), and `sqs:GetQueueAttributes` on the `takeoff-*` queues, to check they
    are empty. The pattern also matches the failure handler, which is in the same stack; invoking
    it by hand is harmless, so the pattern isn't narrowed.
  - Tests in `tests/infra/test_access.py` for each, and `tests/integration/test_access.py` that
    `takeoff-devops` can't invoke a prod function (the policy simulator).
- `tests/resource_coverage.py`: the queues, the failure handler with its role, policy, log group and
  event source mapping, and the processing Lambda's destination, each mapped to a test in
  `tests/integration/test_processing_failure.py`. CDK grants the queue actions through the roles'
  own policies, so there should be no `AWS::SQS::QueuePolicy`; list one only if the synth has it.

**AWS resources**

- SQS failure queue, SQS dead-letter queue, failure-handler Lambda, its log group, IAM role and
  event source mapping. The processing Lambda's event invoke config (from Stage 14) gains the
  on-failure destination.
- `Takeoff-cf-exec`, `Takeoff-boundary` and `Takeoff-devops-scripts` changes (`just deploy-access`, by
  the administrator, before `just deploy dev`).

In this order:

1. `ProjectFile.take_over`, `failure_handler/handler.py` and their unit tests; `just check`.
2. The `access.py` changes and their tests; `just check`; commit and push. The administrator runs
   `just deploy-access`.
3. The stack changes, the infra tests and `tests/resource_coverage.py`; `just check`; commit and push;
   `just deploy dev`.
4. `just integration dev`, then the manual / sanity checks.

**Automated tests**

- Infra: the processing Lambda's on-failure destination is the queue, and it still has no retries;
  the failure queue has a DLQ (after 3 receives), which keeps messages for 14 days, and a
  180-second visibility timeout; the failure handler is arm64, 256 MB, with a 30-second timeout
  and an event source of batch size 1; the stack
  has the four outputs (`ProcessingFunctionName`, `ProcessingLogGroupName`, `FailureQueueUrl`
  and `FailureDlqUrl`); `Takeoff-cf-exec`, `Takeoff-boundary` and `Takeoff-devops-scripts` have
  exactly the new statements above; the failure-handler role has exactly the access above: read
  and write only `images/*/status.json` and `project.json`, read only the PDFs and their versions
  and metadata, delete only under `images/`, the PDFs, the data files and `project.json`, and
  `s3:ListBucket` on the bucket with no condition.
- Unit: a sample destination record gives the right `status.json` (`failed`, with the record's
  `sequencer`, its `versionId` as `pdfVersion` and the current PDF's `fileName`, even over an
  earlier upload's status with another name; the fixed error message), and no
  page images are left; after it, the crashed upload's event delivered again does nothing; each
  case of the rule above (a later `sequencer`; the same with `ready`, `failed` and `processing`; an
  earlier one over `ready`, and over `processing`, after which the earlier run, still going, saves
  and writes nothing more; no status file with the PDF there and with it gone); a status written
  between the read and the write (a 412) is read again, and one deleted (a 404) stops it; a record
  with no key or no `sequencer` raises (so it goes to the DLQ); a key with percent-encoding is
  decoded.
- Unit, `project.json`: after `failed` is written, the status file is `ready` in it and the deleted
  images' entries are gone; a project found `deleted` is deleted completely, PDFs and data files
  too.
- Unit, a crashed run's `pending` entries: with the status file, the PDF and some pages' images
  left `pending` (some written, some not), the failure handler writes `failed`, the PDF's entry is
  `ready`, no image entries or images are left, and a later upload of the file is then processed
  (no `ConflictingUpdate`); in a project being deleted, its delete then finishes and `project.json`
  is gone. When it changes nothing (a later `sequencer`), the entries are left `pending`.
- Unit, `take_over`: a `pending` entry whose object exists becomes `ready`, one whose object doesn't
  is removed, `ready` entries and missing paths are unchanged, a folder takes over every entry
  under it, and a `deleted` project is deleted and raises `ProjectDeleted`. The failure handler's
  take-over runs against a stand-in S3 that refuses a `HeadObject` on an image (as its role
  would), and still finds which images exist.
- Integration (`tests/integration/test_processing_failure.py`):
  - Upload the 4-page fixture and wait for `ready`. Invoke the processing Lambda (its name from the
    `ProcessingFunctionName` output) **asynchronously** (`InvocationType="Event"`) with an event for
    that PDF's key with a later `sequencer` (the one in its `status.json` plus 1, as hex of the
    same length, so it is later however it is padded) and no `versionId`. The Lambda crashes, and
    within 2 minutes `GET /v1/projects/{id}` shows the file `failed`, with its name, and no images.
    (An event for a PDF that doesn't exist no longer makes the Lambda crash: since Stage 14 it is
    logged and ignored.)
  - The failure queue and DLQ are empty afterwards (`ApproximateNumberOfMessages` and
    `ApproximateNumberOfMessagesNotVisible` are 0, from the `FailureQueueUrl` and `FailureDlqUrl`
    outputs).

**Manual / sanity checks**

- Check the failure-handler's log line for the test record (`takeoff-devops` reads it with Stage 14's
  `ReadProcessingLogs` statement).

---

## Stage 16: Image download

**Status: complete** (2026-12-21). Deployed to dev (`take-off-backend` commit `113fbd7`);
`just check`, `just integration dev` and the manual / sanity check pass.

**Goal:** only a project's owner can download its images, through short-lived links from the API
(DA-8, AD-9).

**Before this stage:** Stages 9, 12, 14, 14.1 and 15 are complete, so projects, uploads and each
page's images are on dev. The API Lambda's role already has `s3:GetObject` on `users/*`, which the
links use, and `s3:ListBucket`, so a missing image gives 404, not 403 (Stage 3). The data bucket's
CORS already allows `GET` from the site and `http://localhost:5173` in dev. The SVGs are saved with
`Content-Encoding: gzip` and `Content-Type: image/svg+xml`, and the previews with
`Content-Type: image/png` (Stage 14). No administrator or `just deploy-access` is needed.

**Python files**

- `lambdas/api/images.py`: `GET /v1/projects/{id}/images/{fileId}/{n}` returns 200 with two presigned
  GET URLs, one for the page's SVG and one for its preview (AD-42):
  `{ "svg": "…", "preview": "…", "expiresIn": 300 }`. One call gives both, because the SPA always
  needs both.
  - **404** if the project isn't in the caller's list; if `fileId` isn't a valid ID; if `n` isn't a
    page number from 1 to 20, written in ASCII digits with no leading zero; or if either image is
    missing. The path is checked before a key is built: `keys.image_key` and `keys.preview_key`
    raise `ValueError` for an invalid ID or page, which would otherwise be a 500.
  - **Both images must exist.** The processing Lambda saves the SVG, then the preview, so a request
    while the file is processed can find only the SVG. Each is checked with `HeadObject`, whose error
    code for a missing key is `404` (not `NoSuchKey`, as `GetObject` gives); any other error is
    raised.
  - **The links are signed with `pdfs.presigner()`**, which gives the bucket's regional address,
    `https://<bucket>.s3.eu-west-2.amazonaws.com/`. boto3's default client gives the global address,
    which S3 can answer with a redirect (Stage 12).
  - **They last 300 seconds** (AD-40), and the response has `Cache-Control: no-store`, so a browser
    never reuses a response whose links have expired.
- `lambdas/api/handler.py`: includes the new router.

**AWS resources:** none new, and no new permissions. The API's `$default` route already sends every
path to the Lambda, so only its code changes.

In this order:

1. `images.py`, the router in `handler.py` and the unit tests; `just check`; commit and push.
2. `just deploy dev`.
3. `tests/integration/test_image_download.py` with the rest of `just integration dev`.
4. The manual / sanity check below, with the console snippet `tmp/upload-check.js` in
   `take-off-backend` (not committed), extended as described there.
5. Delete the "Upload check" project the check made.

**Automated tests**

- Unit:
  - The response has `svg`, `preview` and `expiresIn` 300, and `Cache-Control: no-store`; each URL is
    for the right key, at `https://<bucket>.s3.eu-west-2.amazonaws.com/`, with `X-Amz-Expires=300`.
  - An unknown project, or one belonging to someone else, gives 404.
  - An invalid `fileId`, and the pages `0`, `21`, `01`, `-1`, `abc` and a digit outside ASCII, give 404.
  - 404 for a page with no images, with only its SVG, and with only its preview. An S3 error other
    than a missing key is not a 404.
- Integration (`tests/integration/test_image_download.py`):
  - After processing the 4-page fixture, each page's `svg` URL downloads a valid SVG, served with
    `Content-Encoding: gzip` and `Content-Type: image/svg+xml`, and its `preview` URL a PNG,
    served with `Content-Type: image/png`.
  - Page 5 of that file gives 404.
  - The second test user gets 404 for the first user's images.
  - A direct, unsigned S3 request for the image is denied.
  - **S3 refuses an expired link.** As in Stage 12, the test doesn't wait 5 minutes for the API's
    link: it makes its own as `takeoff-devops` (`s3:GetObject` on the data buckets, Stage 3), with the
    same function as the API but lasting 5 seconds, waits 10 seconds, and checks the download is
    refused. The unit test checks that the API's links last 300 seconds.

**Manual / sanity checks**

- **CORS for the download, and unzipping, in a real browser** (`requests`, in the integration tests,
  ignores CORS). The SPA doesn't ask for images until Stage 17, so this uses
  `take-off-backend/tmp/upload-check.js`, which already uploads a PDF and waits until it is `ready`.
  Extend it to then ask for page 1's links, download both with `fetch`, log each one's status and
  type and the start of the SVG's text, and show both images on the page (from `blob:` URLs). Run the
  SPA on `localhost:5173` against dev, sign in, paste the file into the browser's console, run
  `uploadCheck()` and choose `tests/fixtures/pdfs/pages-4.pdf`. There is no CORS error, the SVG's
  body is its text (the browser has unzipped it), and both images look like the PDF's page.

---

## Stage 17: Stop rendering PDFs in SPA

**Status: complete** (2026-12-23). Deployed to dev (`take-off-backend` commit `0ea9f51`; SPA pull
request #303, merged as `9aedcfc`); `just integration dev`, the SPA's `check` and the manual / sanity
checks pass, and every project on dev has its `pdfs` list. The migration script has been removed from
`take-off-backend` (step 6, commit `d810922`). Still to remove, once no old drafts are left and before
Stage 24: `src/lib/projects/migrate-dev-drafts.ts` in the SPA (*Temporary: drafts saved during
development*).

**Added after the stage** (2026-12-23; SPA pull request #304, merged as `24e2e4c`): recently drawn pages
are kept in memory, so returning to one shows it at once, with no preview (AD-44; *Showing a page*,
below).

**Goal:** the SPA uploads every drawing PDF to the server and shows the images the server made from
it. No drawing PDF is opened or kept in the browser (DA-4, DA-7, DA-8).

**The SPA changes only as far as this needs** (decided 2026-12-22). Where it now saves a drawing's PDF
in the browser, it uploads it to a project instead. Where it now deletes a saved PDF, it deletes the
project instead. Where it now draws from the PDF, it draws from the server's images. As now, a user
has one drawing PDF open at a time, so the SPA uses one project at a time, with one PDF. Working with
several projects is Stage 22.

**Specifications are Stage 19.** Until then `/specification` works as now: it opens a file chosen on
the user's computer and reads its text with pdf.js, in the browser. That is the only exception to
this goal, and the only use of pdf.js left after this stage.

**Before this stage:** Stages 10 to 16 are complete: the SPA's browser storage is kept per user, and
the API can create projects, take PDF uploads, make their images and hand out download links. Claude
has read and write access to the SPA repository.

**What the SPA does with PDFs now** (at `main` commit `ecf7177`; check it again in step 1):

| Use | How | Code |
| --- | --- | --- |
| Show a drawing | pdf.js draws each page onto a canvas of 4 pixels per PDF point (288 DPI), where markup coordinates are stored: a 36 DPI preview, then a 144 DPI final pass stretched onto that canvas. Zoom (0.5× to 4×) scales the canvas with CSS and draws nothing again | `src/lib/pdf/render.ts`, `src/routes/+page.svelte`, `src/lib/zoom.ts` |
| Read a legend | pdf.js renders the selected region at 288 DPI for Tesseract.js | `renderRegionForOcr`, `src/lib/legend/ocr.ts` |
| Export the marked-up PDF | pdf.js renders each page with its count marks and annotations onto a canvas of 4 pixels per point (288 DPI, the markup's coordinates), which is saved as a JPEG; pdf-lib puts the JPEGs into a new PDF, one page each. `/table` and `/annotation` export too, from the PDF in the saved draft (`downloadPdfFromStorage`) | `src/lib/pdf/exportPdf.ts` |
| Save the drawing | The draft in IndexedDB holds the PDF's bytes with its markup, under an ID made from the file's name, size and date (`saveDraft`) | `src/lib/persist.ts`, `src/routes/+page.svelte` |
| Delete the drawing | `deleteDraft`, called in two places: *Clear Draft*, and choosing a different PDF, after the "Discard the existing draft?" prompt | `src/routes/+page.svelte` |
| Read a specification | Not changed by this stage (Stage 19) | `src/lib/pdf/extract-text.ts`, `/specification` |

**What changes for users**

| | Before | After |
| --- | --- | --- |
| Uploading a drawing | Any PDF opens at once, rendered in the browser | The PDF is uploaded, and shown when the server has made its images, normally within 2 minutes. Over 20 MB or 20 pages, or not a valid PDF, it is refused with the reason |
| Reopening a drawing | From the PDF kept in the browser | From the server's images: from the browser's cache, or downloaded once |
| *Clear Draft*, or choosing a different PDF | Deletes the PDF and markup from the browser | Also deletes the project, with its PDF and images, from the server |
| Job name | Kept in the browser; any length | The same as the project's name on the server; at most 100 characters |

**How it works in the SPA**

- **Selecting a drawing PDF.** The SPA checks the size first, so a file over 20 MB is refused before
  anything else happens. It then creates a project with the job name (`POST /v1/projects`), saves the
  draft with the project's ID, asks for an upload link (`POST /v1/projects/{id}/pdfs`), and sends the
  file straight to S3 (Stage 12). The API allows 150 characters in a file's name, so a longer one is
  shortened, keeping its `.pdf` (*Names the API accepts*, below). The draft is saved before the upload
  so that, if the tab is closed part way, the project isn't lost track of: *Clear Draft* can still
  delete it.
- **Selecting a different PDF** keeps today's "Discard the existing draft?" prompt. On yes, the SPA
  deletes the old project on the server, then the old draft, then uploads the new file.
- **Selecting the same PDF again** restores its draft, as now, with no second upload, unless its
  project has no PDF because the upload never finished: then it is uploaded to that project.
- **Names the API accepts.** The API refuses names with control or invisible formatting characters
  (Unicode category C, such as soft hyphens and the joiners in some emoji), and counts whole
  characters (code points). So the SPA removes those characters from the project's name and the file's
  name, trims the ends, then shortens by whole characters, never cutting an emoji in half.
- **Waiting for the images.** The SPA shows "Preparing the drawing", and polls `GET /v1/projects/{id}`
  (every 2 seconds, then less often) until the PDF's status is `ready` or `failed`. It stops after 3
  minutes with a message; a reload, or leaving the workspace and returning, starts it again.
- **Opening a project.** One function, `openProject(projectId)`, is used after an upload, on a reload,
  and on returning to the workspace before the drawing was opened (the live session has a project but no
  page count; today `onMount` restores a live session and assumes the page was drawn). It calls
  `GET /v1/projects/{id}` once, then:
  - `ready`: shows the page at once;
  - `pending` or `processing`: shows "Preparing the drawing" and polls, with a new 3-minute limit;
  - `failed`, or 404: see *Failures*;
  - no PDF, and its upload is still running in this tab: shows "Uploading the drawing", and carries on
    when the upload ends;
  - no PDF, and no upload running (the tab was closed or reloaded part way): says the upload didn't
    finish and asks for the same file again. *Clear Draft* works too;
  - any other error (no connection, a 500, or a 429 or 503 that outlasts the API client's retries):
    shows the error with *Try again*. The project and the draft are never deleted because of it.
- **An error while polling** doesn't stop it: the SPA asks again at the next interval, until the
  3-minute limit. The exceptions are 404 (*Failures*), and having to sign in again or having no access,
  which stop it and are shown as for any other API call.
- **Leaving the workspace during an upload or the wait.** Polling stops with the page. The upload
  carries on, because it is kept in a module in `src/lib/projects/`, not in the page's component; only
  a reload or closing the tab stops it.
- **Late replies are ignored.** Each open or upload gets a number, as `renderRequestId` gives each
  render now. Leaving, *Clear Draft* and choosing a different PDF change the number the page expects, so
  a reply to an earlier one changes nothing on the page, and two polls never run at once. *Clear Draft*
  and choosing a different PDF also cancel a running upload.
- **Which PDF.** The first one in the response's `pdfs`; any others are ignored. Once it is `ready`,
  its `images` list holds every page number, so its length is the page count. Until then the list can
  be incomplete, so the SPA doesn't use it.
- **Showing a page** (AD-42). The SPA gets the page's preview and SVG from its cache (below), or asks
  the API for their links (Stage 16) and downloads them. The preview is shown at once, stretched to
  the page. The SVG is then drawn once onto the page's canvas, replacing the preview, and released.
  - **The canvas is filled white before the SVG is drawn**, on screen and for the export: Poppler's SVGs
    have no background. Without it, blank parts of the page would be black in the exported JPEGs, and
    see-through on screen and in the images given to Tesseract.js.
  - Markup keeps its coordinate space, 4 canvas pixels per PDF point, so existing markup and tools
    keep working. Zoom and scrolling work as now, in CSS only.
  - The SVG's own size, in points, is the page's crop box, as pdf.js uses (Stage 13), and gives the
    page size for page size detection. Until the SVG arrives, the canvas takes its size from the
    preview (8 canvas pixels to each of its pixels). Its size is rounded up to whole pixels, so it can be
    up to 2 points larger than the page (1.45 measured on A3), inside page size detection's 3 points.
  - If a page can't be loaded, the page shows an error with *Try again*.
  - **Drawn pages are kept in memory** (AD-44, added 2026-12-23), up to 500 MB, dropping the least
    recently used first (`src/lib/pdf/drawn-pages.ts`). Returning to one shows it at once, without its
    preview. They stay while the user is on `/table`, `/annotation` or `/specification`, and are freed
    by *Clear Draft*, by choosing a different PDF, and when the tab is reloaded or closed.
- **The API's limit** (AD-24: 2 requests per second and 10 burst, shared by everyone using the
  environment). A page's links are asked for only when the page is shown or an export reaches it, one
  page at a time, and the API client already retries a 429, so no request queue is needed.
- **Leaving the workspace before the SVG is drawn.** The live session (`takeoff-session.ts`) records
  whether the SVG was drawn. If it wasn't, the page is loaded again on return. Without this the page
  would stay on its preview, as it can today, and a legend scan would wait for ever.
- **Reading a legend.** The region is cut from the page's 288 DPI canvas, instead of being rendered by
  `renderRegionForOcr`, and given to Tesseract.js as before. A scan waits until the SVG is drawn, and
  all its regions are cut before the user can move to another page. If the SVG can't be loaded, the scan
  stops with an error, and can be started again once *Try again* has loaded the page.
- **Exporting the marked-up PDF** works as now, from the workspace, `/table` and `/annotation`, with
  each page drawn from its SVG, one page at a time. The scale stays at 4, because the marks are drawn
  in the markup's coordinates. If a page can't be downloaded, an error is shown and nothing is saved.
  - It first gets the project (`GET /v1/projects/{id}`), and goes on only if the PDF's status is
    `ready`, taking the page count from its `images`. Otherwise it says the drawing isn't ready and
    saves nothing: `/table` and `/annotation` can start an export while the images are still being
    made, when the list of pages can be incomplete.
  - `downloadPdfFromStorage` shows its own errors, with an alert as for its existing messages, because
    `/table` and `/annotation` don't catch them. The workspace's `downloadPdf` shows them too.
- **The draft** holds the project's ID instead of the PDF's bytes. Its key, its markup,
  `takeoff_state_v2`, `takeoff_table_v1` and `takeoff_current_doc` stay as they are.
- **Clear Draft** deletes the project on the server (`DELETE /v1/projects/{id}`), then the draft, as
  now. It still doesn't ask first, and still leaves the Quote.
- **The job name is always the project's name.**
  - A new project is named after the PDF's file name without its extension, cut to the API's 100
    characters (*Names the API accepts*), or "Untitled Project" if that is empty. The SPA shows the
    name the API returns.
  - Renaming the job renames the project first (`PATCH /v1/projects/{id}`), and the new name is shown
    only once that succeeds. If it fails, the old name stays and an error is shown. The name field
    takes at most 100 characters.
  - Confirming a blank name still goes back to the file name, and renames the project to it.
  - When the project is opened, the server's name replaces the draft's, in case it was changed
    elsewhere. The copies in the draft and `takeoff_state_v2` stay, because `/table` and the CSV file
    names read them.
- **Failures**
  - The upload fails, or the PDF's status is `failed`: the SPA shows the reason (for `failed`, the
    file's `error`), and deletes the project and the draft, so the user can choose another file.
  - A project can't be deleted: the SPA shows an error, and keeps the draft and the project. A 404
    counts as deleted.
  - The draft's project no longer exists (404 when it is opened): the SPA says so, and *Clear Draft*
    removes the draft.
- **pdf.js and pdf-lib.** After this stage only the specification page uses pdf.js, so the workspace
  no longer preloads it (`preloadPdfJs`). pdf-lib stays, for the export.

**The image cache** (AD-13), for one project:

- A separate IndexedDB database, `takeoff_images_db`, opened through the storage module's
  `openUserDatabase`, so it is kept per user. The browser's Cache API can't be used: at each release
  the service worker deletes every cache but its own.
- One record per page, keyed by project ID, file ID and page number, holding the SVG and the preview.
  A record is saved only once both have downloaded. A file's images don't change once it is `ready`,
  so records never go stale.
- The cache is emptied wherever the SPA deletes a project, and when it creates one, so it holds at
  most one project: about 55 MB for 20 average pages, and about 260 MB for 20 of the most complex.
- A cache error is treated as "not cached". If a draft can't be saved because the browser's storage is
  full, the SPA empties the cache and tries again, because the markup matters more.
- It is kept across sign-out. The oldest entries aren't removed one by one; Stage 22 adds that.

**Temporary: drafts saved during development.** Drafts saved before this stage hold a PDF and no
project. When one is opened, the SPA uploads its PDF as if it had just been selected, gives the
project the draft's job name, and keeps the markup.

- The project's ID is saved in the draft at once, so a reload doesn't upload the PDF again, unless the
  project has no PDF: then the draft's bytes are uploaded to it, without asking for the file. The bytes
  are removed only when the PDF is `ready`. If the upload or the processing fails, the reason is shown
  and the new project is deleted, but the draft keeps its markup and its bytes, unlike a newly
  selected PDF's.
- The code is only for data saved during development. It is in its own file,
  `src/lib/projects/migrate-dev-drafts.ts`, with its own test file and a single call from
  `src/routes/+page.svelte`. The file and the call have the same comment, so that a search finds both:
  `TEMPORARY: migrates drafts saved during development, which hold PDF bytes. Remove once no such
  drafts are left.`
- **Follow-up:** remove the file, its tests and the call once no such drafts are left, and before Stage
  24 sets up test and prod, whose users never have any.

**The `pdfs` list in `project.json`**

- `project.json` gains `"pdfs": ["<fileId>", …]`, in the order the uploads arrived. A new project
  starts with `[]`. File IDs can't give this order: they are made when the upload link is issued, and
  aren't guaranteed to be in creation order.
- When a PDF's entry in `files` becomes `ready`, its ID is added to `pdfs` in the same conditional
  write, unless it is already there. That includes the failure handler's `take_over`, which sets the
  entry of a PDF whose run crashed before doing so. When a PDF's entry becomes `deleted`, its ID is
  removed in the same write (today only a project delete does this).
- **A failed PDF stays listed.** Over 20 pages or unreadable, the PDF and its `files` entry are
  removed, but its status file stays, and the SPA needs its ID to show the reason.
- `GET /v1/projects/{id}` returns the PDFs in this order, then, in ID order, any whose upload event
  hasn't been handled yet. An ID with neither a PDF nor a status file in the folder is left out. The
  response's shape doesn't change.
- **No `pdfs` list gives 500**, in the shared error shape, and the project's ID is logged. There is no
  other order to fall back on. Nothing but the migration script adds a missing list: a list started by
  the API or a Lambda would be incomplete, and the script would then skip the project.

**What this doesn't do.** The markup (legend, marks, measurements, areas, annotations and the Quote)
is still kept only in the browser: Stage 21 saves it to the server. Legend scanning still runs in the
browser until Stage 18. Working offline still waits for Stage 26. One PDF can't be deleted without its
project (*Not covered by this plan*).

**SPA changes** (in the SPA repository)

- `src/lib/projects/` (new): the API calls, the upload, polling, and downloading and caching images;
  `migrate-dev-drafts.ts` (temporary).
- `src/lib/pdf/render.ts`: draws a page from its preview and SVG instead of with pdf.js;
  `renderRegionForOcr` and `preloadPdfJs` removed.
- `src/lib/pdf/exportPdf.ts`: each page drawn from its SVG, and `downloadPdfFromStorage` uses the
  draft's project.
- `src/lib/persist.ts` and `src/lib/session/takeoff-session.ts`: the project's ID instead of the PDF's
  bytes, and whether the SVG was drawn.
- `src/routes/+page.svelte`: the changes above, and the waiting and failure states.
- `docs/requirements.md` (Loading a PDF, Job Name, Page Size Detection, Saving, *Clear Draft*),
  `docs/validation-rules.md` (Loading a PDF, Job Name, and *Save PDF*'s alerts), `README.md` and
  `CLAUDE.md` (Rendering Pipeline, Persistence, PDF Export).

**Python files** (in `take-off-backend`)

- `lambdas/common/project_file.py`: the `pdfs` list, in `new_document`, `mark_ready`, `take_over`
  and the project delete. `read` doesn't add a missing list.
- `lambdas/api/project_store.py`: `details()` takes the order from `project.json`. If there is no
  `project.json`, the project has been deleted, so it gives 404.
- `scripts/ops/add_pdf_lists.py`, run with
  `just add-pdf-lists <env> [--dry-run] [--profile <profile>]`: a one-time migration, modelled on
  `add_project_files.py` (in git before commit `1583311`), with the same account and profile checks.
  - It adds `pdfs` to every `project.json` that has none, and leaves the rest alone, so it is safe to
    run again. Projects marked `deleted` are skipped and reported.
  - It lists each file with a `ready` PDF entry or a status file entry, so failed PDFs are included, in
    order of first appearance in `files`. For the oldest projects the original order was never
    recorded.
  - Each write is conditional on the ETag, and made again on a fresh copy after a conflict, so it is
    safe while the API and Lambdas are running.
- `scripts/ops/user_projects.py` needs no change, but `just list-project-files` reports an error for a
  project that hasn't been migrated.

**AWS resources:** none new, and no new permissions. The data bucket's CORS already allows the site's
origin for uploads and downloads (Stages 12 and 16).

In this order:

1. Check the table of PDF uses against the SPA's `main`.
2. `take-off-backend`: the `pdfs` list and the migration script, with their tests, its recipe and its
   line in `README.md`'s table of scripts; `just check`; commit and push.
3. `just deploy dev`, then straight away `just add-pdf-lists dev --dry-run` and `just add-pdf-lists
   dev`: until it finishes, existing projects give 500. Not before the deploy: the old code wouldn't
   add new uploads to the list. Run it a second time to check it changes nothing. Then
   `just integration dev`.
4. In the SPA repository, on a branch: the changes above and their tests, and the existing unit tests
   that rely on pdf.js or the PDF's bytes (listed under *Automated tests*). Open a pull request, which
   runs `check`. **Before merging**, save a draft with markup and a changed job name on dev, for the
   old-draft check in step 5. Merge when `check` passes: the push to `main` deploys the SPA to dev.
5. The manual / sanity checks below.
6. Remove the migration script, its recipe, its tests and its line in `README.md` from
   `take-off-backend`.

**Automated tests**

- Existing SPA unit tests: 12 files use the pdf.js rendering functions or the PDF's bytes, and are
  changed to use a project and its images where they need it, keeping what each one checks:
  `src/lib/pdf/render.test.ts`, and in `src/routes/__tests__/`, `category-label-saving`,
  `clear-draft-view-reset`, `escape-key`, `export-drawing-scoped`, `legend-drawing-scoped`,
  `legend-label-edit-cancel`, `legend-multibox`, `legend-scan-error-per-drawing`,
  `new-pdf-area-reset`, `project-name-display` and `reupload-same-pdf`.
- New SPA unit tests (Vitest, run by `check`), with the API, S3 and image downloads stubbed:
  - selecting a PDF creates a project, saves its ID in the draft, and uploads the file; the draft holds
    no PDF bytes; a file over 20 MB is refused without a request;
  - polling: `processing` then `ready` shows the first page; it stops after 3 minutes; only the first
    PDF listed is used;
  - a failed upload and a `failed` PDF each show the reason and delete the project and the draft;
  - *Clear Draft*, and choosing a different PDF after agreeing to the prompt, delete the project and
    then the draft; refusing the prompt deletes nothing; a delete that fails keeps both; a 404 counts
    as deleted; choosing the same PDF again uploads nothing;
  - opening a project: each result listed in *Opening a project*; an interrupted upload asks for the
    file, and choosing it uploads it to the same project;
  - errors: one while polling is followed by another try, up to the limit; one when opening shows *Try
    again*, which works, and deletes nothing;
  - leaving during an upload and returning: one upload only, then polling starts; leaving while waiting
    and returning polls again with a new limit; a late reply after *Clear Draft*, or after choosing a
    different PDF, changes nothing;
  - names: control and formatting characters are removed, and an emoji at the 100 or 150 character limit
    isn't cut in half;
  - the job name: a new project's name, one over 100 characters, renaming, a blank name, a failed
    rename, and a server name that differs from the draft's;
  - the canvas is filled white before the SVG is drawn, on screen and in the export;
  - a page shows its preview, then its SVG on a canvas of 4 pixels per point; a mark is drawn at the
    same place as before; the page size comes from the SVG; zoom draws nothing;
  - leaving the workspace while only the preview is shown, and returning, loads the SVG;
  - legend OCR gets a 288 DPI image of the region, including on a page with `/Rotate`; a scan started
    while only the preview is shown waits for the SVG, and stops with an error if it can't be loaded;
  - export gives one PDF page per drawing page, with its marks in the right places, from the workspace,
    `/table` and `/annotation`; one that can't get a page, or whose PDF isn't `ready`, saves nothing and
    shows why, from all three;
  - the image cache: a cached page makes no request; a half-downloaded page isn't saved; another
    user's or file's pages are never used; deleting and creating a project empty it; a cache error
    still shows the page; when storage is full the draft is still saved;
  - old drafts: the PDF is uploaded once, the markup and job name are kept, and the bytes go when it is
    `ready`; a failure keeps the markup and the bytes; an interrupted upload is made again from the bytes;
  - only the specification reader imports `pdfjs-dist`.
- Unit (`take-off-backend`):
  - `pdfs`: empty in a new project; a PDF is added when it becomes `ready`, once only, in arrival order;
    a data file or image isn't added; a failed PDF stays; a project delete removes the IDs; a missing
    list isn't created; `take_over` adds a PDF it sets to `ready`, but not one that is gone;
  - `GET /v1/projects/{id}`: the list's order, when it differs from ID order; a PDF not yet in the list
    comes last; no list gives 500, and an empty one 200;
  - the migration script: adds a missing list in `files` order; keeps an existing list, even an empty
    one; includes a failed PDF; leaves out an upload that never arrived; skips a deleted project;
    `--dry-run` writes nothing; a conflicting write is made again.
- Integration (`take-off-backend`): two PDFs uploaded one after the other to a project are listed in
  that order.

**Manual / sanity checks**

- Upload the 4-page and 20-page fixtures from `tests/fixtures/pdfs/`: each shows "Preparing the
  drawing", then its pages, within 2 minutes. The 21-page fixture and a non-PDF are refused with the
  reason, and leave no project (`just list-projects dev <address>`).
- Mark up a drawing and reload: the markup is in the same places, and the network panel shows no image
  downloads for pages already seen.
- Open `2403-12-C…` and a typical sample sheet, and zoom to 4 on a high-DPI screen and on a normal one,
  within Stage 13's changed limits (AD-42): the preview within 1 second of opening a page, the sharp
  page within 2 seconds on the typical sheet (about 5 seconds on `2403-12-C…`), each zoom step within 1
  second, and sharp up to zoom 4 divided by the device pixel ratio.
- Close the tab during an upload (slowed in the browser's developer tools) and open the site again: it
  says the upload didn't finish, and choosing the same file uploads it. Go to `/table` while a drawing
  is being uploaded or prepared, and return: it carries on, and the drawing is shown. An export from
  `/table` in the meantime says the drawing isn't ready.
- Go offline in the developer tools for a few seconds while a drawing is being prepared: it is still
  shown when it is ready.
- Read a legend from an uploaded drawing: the labels are as good as before.
- Export a 20-page drawing none of whose pages is cached, from the workspace, `/table` and
  `/annotation`: every page is there, on a white background, with its marks as before. If the network
  panel shows any 429, check that it was retried: the browser must be able to read API Gateway's 429
  (it needs the CORS headers), or the API client sees a lost connection, which it doesn't retry.
- Rename the job: `just list-projects` shows the new name, and it is still there after a reload, on
  `/table` and in the CSV file's name.
- *Clear Draft*, and choosing a different PDF: the old project is gone from `just list-projects`.
- Open the draft saved on dev before the merge (step 4): its PDF is uploaded, and its markup and job
  name are kept.
- The specification page still opens and reads a PDF from the computer, as before.
- Sign in as another user in the same browser: they don't see the first user's drawing.
- The SPA's existing features still work for a signed-in user (the list in Stage 7's checks, apart
  from working offline, which waits for Stage 26).

---

## Stage 18: Move legend scanning to server

**Status: complete** (2026-12-25). Deployed to dev (`take-off-backend` commits `7bd4cbd` and `99340f1`;
SPA pull request #305, merged as `52210c5`); `just integration dev` and the SPA's `check` pass, and all
the manual / sanity checks are complete. A scan of 5 boxes read by OCR took 3.3 seconds on
dev.

**Goal:** the names in a legend are read on the server, from the uploaded PDF, instead of in the
browser. The OCR code and Tesseract.js are removed from the SPA. The SPA still cuts out the symbols,
from the page it has drawn.

**Before this stage:** Stage 17 is complete: every drawing is an uploaded PDF in a project, so the
server has the PDF the user is marking up.

**How a scan works now** (SPA `main` at commit `24e2e4c`; check it again in step 1):

- The user draws one or more boxes around the legend, and moves each box's split line between the
  symbol column on the left and the names on the right. They can also adjust the rows.
- The scan waits until the page's SVG is drawn on its 288 DPI canvas. The names column of each box is
  cut from that canvas as a PNG, and Tesseract.js reads it in the browser (`src/lib/legend/ocr.ts`),
  with page segmentation mode 3. (The code asks for mode 6 in a way tesseract.js 7 ignores; Stage 13
  found that both read the same.) Each line is cleaned of symbol artefacts, short and number-only
  lines are dropped, and repeated names within a box are removed. If nothing is left, or OCR fails,
  the names are "Item 1" to "Item 4", and a notice says so.
- The symbol column is divided into one row per name. Rows the user adjusted are used instead if there
  are as many of them as names; if not, they are discarded, and a notice says so. Each row's symbol is
  cut from the canvas as a PNG data URL (`symbolDataUrl`), saved in the legend item with the row's
  rectangle (`rowRect`).
- The SPA then numbers repeated names, matches each name to an item type, and works out which
  existing items a re-scan keeps, warning before any count marks are deleted (`src/lib/legend/rescan.ts`).
- Tesseract.js downloads its code and language data from `cdn.jsdelivr.net`: the SPA's only outside
  network use.

**How it works after this stage**

On the server:

- **One API call per scan.** `POST /v1/projects/{id}/files/{fileId}/legend-scan` takes the page number
  and the rectangle of each box's names column:
  `{ "page": 1, "boxes": [{ "x": …, "y": …, "width": …, "height": … }] }`. They are in PDF points (the
  SPA divides its canvas pixels by 4), on the page as the SPA draws it: from its crop box, with its
  `/Rotate` applied. It returns each box's names, in order, and where they came from:
  `{ "boxes": [{ "names": ["…"], "source": "text" }] }`, with `source` `text` or `ocr`. A box with no
  names gives an empty list.
- **It saves nothing.** The scan only reads, so one that is cancelled, lost or crashes leaves nothing
  behind, and nothing is added to `project.json` or the S3 layout.
- **The PDF's text first.** Most drawings hold their legend as real text (all six sample drawings do,
  Stage 13), which gives the names exactly, with no misreading. Poppler's `pdftotext -cropbox
  -bbox-layout` lists the page's words with their boxes, in points from the crop box's top left, with
  `/Rotate` applied. So they are in the SPA's coordinates, and the rectangle needs no turning (checked
  on 2026-12-24 with a cropped page at 0, 90, 180 and 270 degrees with Poppler 25.03.0, and at 90 with
  the Lambda's 24.08.0). The width and height it gives for the page itself are **not** turned, so the
  page's size must not be taken from them. The words whose centre is inside the column are grouped
  into lines by their position, in reading order (`pdftotext` lists lines in the order they were
  drawn, not top to bottom: Stage 13).
- **OCR where there is no text.** If the names column holds no text (a scan, or text drawn as
  outlines), `pdftocairo -png -r 288 -cropbox`, with a crop (`-x`, `-y`, `-W`, `-H`, in pixels of the
  turned page), renders it from the uploaded PDF, and **`tesserocr`** reads it, in English, with page
  segmentation mode 3.
- **`tesserocr`** is a Python package from PyPI that includes Tesseract itself: 2.13.0 has a build for
  Python 3.13 on arm64 with Tesseract 5.5.4. Amazon Linux 2023's standard packages have no OCR
  software. The English language data (`eng.traineddata`) isn't in the package: the image downloads it
  at build time, from a pinned version of `tessdata_best` (15 MB), with a checksum. That is the closest
  to what the SPA uses now, Tesseract.js's compressed form of it (`4.0.0_best_int`). `tesserocr` is MIT, and
  Tesseract is Apache 2.0.
- **Cleaning the names.** Names read by OCR are cleaned as in the SPA now, with its code and unit test
  cases moved to Python. Names from the PDF's text keep all their characters, such as "&", "," and a
  number at the start ("2 Gang socket"), which that cleaning drops: only their spaces are tidied.
  Either way, very short and number-only lines are dropped, and repeated names within a box removed.
- **A separate Lambda.** Poppler is a program, so scans run in a new container-image Lambda
  (`legend`), like the processing Lambda, not in the API Lambda's zip. The route reaches it through the
  same API and JWT authoriser, and it makes the same checks as the API's other routes: the caller is an
  approved user, and the project and file belong to that user (404 otherwise). A file whose status
  isn't `ready` gives 409, with the code `data_conflict`. A page the drawing doesn't have gives 404.
- **An invalid request gives 400**, before the PDF is read: a body that isn't the JSON above; a page that
  isn't a whole number from 1; no boxes, or more than 5; or a box with a missing value, one that isn't a
  finite number, or a width or height of zero or less.
- **A box past the page's edge gives 400**, if any part of it is outside the page, measured on the page
  as the SPA draws it (crop box, with `/Rotate` applied). The SPA clips boxes first (below), so this
  only catches a mistake. Up to 0.1 point over is allowed, and treated as the edge, because the SPA
  takes the page's size from its SVG, which can differ from the PDF's by that much (Stage 13).
- **The call waits for the result.** A scan reads a few small regions, one box after another, so it
  should take a few seconds. The slowest box measured on a PC took 1.7 seconds to render and OCR of a
  real legend about 1 second (2026-12-24), so 5 such boxes take about 14 seconds.
  API Gateway allows 30 seconds, so the Lambda's timeout is 25 seconds. If scans are measured to take too
  long, the scan runs in the background with a status file instead, like the images (AD-45).
- **A slow scan stops after 20 seconds** and gives 504 with the code `timeout`, instead of being cut off
  by the Lambda's timeout. Each Poppler run and each OCR read (`tesserocr`'s `Recognize` takes a timeout)
  gets only the time that is left. It isn't a 503, because the SPA's API client retries those up to three
  times, which would repeat the whole scan. The 503 for a users table that can't be read stays, as it
  comes before any work.

In the SPA:

- **What stays:** drawing the boxes, the split line and adjusting rows; dividing the symbol column into
  rows, with the notice when adjusted rows are discarded; numbering repeated names; and matching item
  types.
- **No text gives no items.** The names "Item 1" to "Item 4" are no longer used.
  - If the scan finds no names in any box, it adds no items, and a message says that no legend text was
    found and to draw a tighter box around it. On a re-scan, all of the drawing's scanned items and their
    count marks are still removed, as for any re-scan (below); manual items are kept.
  - If only some boxes have no names, the others give their items, and a notice says which boxes had no
    text.
- **At most 5 boxes on a drawing.** Drawing a sixth does nothing but show a message giving the limit. A
  drawing saved with more keeps them, but *Scan legend* shows an error asking the user to remove some,
  and sends no request.
- **Boxes are clipped to the page before the request.** The user can drag a box past the page's edge, so
  the SPA first cuts each box back to the page's canvas, then divides it at its split line and sends the
  names column.
  - The symbol column and any adjusted rows are clipped too, so the symbols match the names. If that
    leaves an adjusted row with nothing, the box's adjusted rows are discarded, with the usual notice.
  - A box whose names column is wholly off the page isn't sent, and counts as a box with no names. If
    no box is left to send, no request is made, and the result is the same as a scan that finds no names.
  - The clipped boxes replace those on the drawing when the results arrive, so the user sees what was
    scanned. A failed scan leaves the boxes as they were.
- **A failed scan** (the API can't be reached, or gives an error, including when OCR fails or takes too
  long) shows an error and changes nothing, on a re-scan too: scanning again may well work. Only a scan
  that succeeds, with names or without, removes the items from the last one.
- **No count marks can be added while a scan is running.** Clicks on the drawing in Count mode do
  nothing, and the "Scanning legend…" message shows why. Otherwise a mark placed on a scanned item
  after the warning would be deleted without one. Marks can be added again when the scan ends, fails
  or is abandoned.
- **No box can be changed while a scan is running**, so the results always belong to the boxes on the
  drawing. Drawing, resizing and removing a box (the button, `Backspace` and `Delete`), moving a split
  line, adjusting rows and *Clear Legend* are all blocked, and the buttons for them disabled, until the
  scan ends, fails or is abandoned. Switching to another drawing or page still abandons the scan, as now.
- **Symbols are cut from the page's canvas, and never saved.** A legend item keeps its row's rectangle
  (`rowRect`), as now, but no `symbolDataUrl`. A page's image never changes, so the same symbol can be
  cut again at any time, in any browser.
  - They are cut once the page's SVG is drawn, never from the blurred preview, for each of the page's
    legend items that has a `rowRect`: after a scan, and when a page is opened.
  - They are cut from the item's own `rowRect`, not from the row boxes on the drawing, which the user
    may have adjusted since the scan.
  - They are kept in memory until the tab is reloaded or closed, or the drawing is cleared or
    replaced, so returning to a page shows them at once.
  - Until the page is drawn (about 1 second for a typical page, up to 5 for the most complex, AD-42),
    its legend items show without symbols. Names and counts don't wait.
- **A scan still waits for the page's SVG to be drawn**, as now, because the boxes are clipped to its
  canvas. The preview's canvas can be up to 2 points larger than the page, so a box clipped to that
  could be refused.
- **A re-scan replaces every scanned item.** The SPA no longer works out which items are unchanged.
  - **The warning comes first.** If any of the drawing's scanned legend items (those whose `origin`
    isn't `manual`) has count marks, the SPA asks before it calls the API, saying that re-scanning
    will remove the previously scanned legend items, with their count marks and prices. If the user
    cancels, no request is sent and nothing changes. With no such marks, the scan starts without
    asking.
  - **Items are removed when the results arrive**, not before: all of the drawing's scanned items and
    their count marks are then replaced by the new items, with no second warning. If there are no new
    items, because no text was found, they are just removed.
  - Items added with *Add Item* (`origin: "manual"`) are always kept, with their marks and prices.
- **Items saved before this stage**, with a `symbolDataUrl`, still show it; a re-scan replaces them.

**Python files** (in `take-off-backend`)

- `lambdas/legend/handler.py`: the route; checks the caller, project, file and request; reads each
  box's names from the text or by OCR, and returns them.
- `lambdas/legend/text.py`: runs `pdftotext -cropbox -bbox-layout` on the page and returns the lines
  inside a rectangle, or none.
- `lambdas/legend/ocr.py`: reads a PNG with `tesserocr`, for a column with no text.
- `lambdas/legend/clean.py`: cleans and filters the lines from either (moved from the SPA's
  `cleanLegendLine` and its filters), and only tidies the spaces of those from the text.
- `lambdas/legend/render.py`: the page's size (`pdfinfo -box`, with `/Rotate` applied), and a region of
  a page as a PNG at 288 DPI (`pdftocairo`).
- **Shared modules**, moved from `lambdas/api/` to `lambdas/common/`, so both Lambdas use one copy, with
  their imports and tests updated (also in `scripts/ops/user_projects.py`):
  - `authorization.py`: also gains the approved-user check that runs before every route
    (`require_authorised_user`, now in `api/handler.py`);
  - `auth.py`, which it uses for the caller's `sub`;
  - `errors.py`: gains the codes `data_conflict` for 409 and `timeout` for 504;
  - `project_store.py`.
- `lambdas/common/poppler.py`: running a Poppler program with a timeout, and its errors, moved from
  `lambdas/processing/render.py`, which keeps the rest. It needs only the standard library, as the
  processing image has no Python packages.
- `lambdas/legend/Dockerfile`: the processing Lambda's base image and Poppler, without `poppler-data`
  (AD-41). It follows the processing image's pattern:
  - **Base image:** the same one, pinned by the same digest; both are updated together.
  - **Folders:** the build context is `lambdas/`, and the asset's exclude list leaves out everything but
    `common/` and `legend/`, which are copied to the task root.
  - **Python packages:** the processing image installs none, so this follows the API's zip: exact versions
    from `uv.lock`, with hashes, wheels only. `uv.lock` is outside the build context, so
    `just legend-requirements` exports the `legend` group to `lambdas/legend/requirements.txt`, which is
    committed, and the Dockerfile installs it with `pip install --require-hashes --only-binary :all:`.
    A unit test fails if the file doesn't match `uv.lock`. boto3 comes from the base image.
  - **Language data:** `ADD --checksum` downloads `eng.traineddata` from its pinned URL, and the
    Dockerfile sets `TESSDATA_PREFIX` to its folder. `ADD` saves the file so that only root can read it,
    and Lambda runs the code as another user, so a separate `RUN chmod` then makes the folder 755 and
    the file 644. (`ADD --chmod=644` doesn't work: it also gives the new folder 644, so it can't be
    opened. Both were tried on 2026-12-24.)
- `scripts/dev/get_tessdata.py`, run by `just get-tessdata`: downloads `eng.traineddata` for the tests to
  `tests/fixtures/tessdata/` (ignored by git), if it is missing or its checksum is wrong. `just test`, and
  so `just check`, runs it first. The tests set `TESSDATA_PREFIX` to that folder. If the file is missing
  when pytest is run directly, the OCR tests fail with a message naming the recipe. The file is
  `tessdata_best` 4.1.0:
  `https://github.com/tesseract-ocr/tessdata_best/raw/4.1.0/eng.traineddata`, SHA-256
  `8280aed0782fe27257a68ea10fe7ef324ca0f8d85bd2fd145d1c2b560bcb66ba`. A unit test checks that the script
  and the Dockerfile have the same URL and checksum.
- `pyproject.toml`: a new `legend` dependency group with the image's packages, `aws-lambda-powertools` and
  `tesserocr`. It is added to uv's `default-groups`, so `uv sync` installs it for the unit tests, and
  `legend` to ruff's `known-first-party`. `tesserocr` isn't in the `lambda` group, which goes into the
  API's zip.
- `infra/takeoff_infra/bundling.py`: leaves `legend/` out of the zip and its hash, as it does
  `processing/` (`EXCLUDED_PACKAGES`).
- `scripts/dev/make_test_pdfs.py`: legend fixtures: one with its legend as text, one as an image, and
  one as text on a cropped page with `/Rotate 90`.
- `README.md`: the new files in *Layout*, the two new recipes, and the legend image beside *Processing
  image* (building it, updating its base image and its packages).

**AWS resources**, in the `Api` stack, whose name the log permission of `Takeoff-devops-scripts`
already covers:

- the `legend` Lambda (container image, arm64, 3,008 MB of memory, 25-second timeout) and its log group.
  The memory is the account's limit for now, and also sets the CPU. 1,769 MB (one full vCPU) was tried on
  dev on 2026-12-24: the integration test's scan of 5 boxes read by OCR took 4.8 seconds, against 3.3 at
  3,008 MB, and would cost only about 14% less, so it was put back;
- the Lambda's environment variables:
  - `POWERTOOLS_SERVICE_NAME`: `takeoff-legend`, the service name in its logs;
  - `TAKEOFF_ENV`: the environment's name;
  - `DATA_BUCKET`: the data bucket's name, by name and not through an export, as the API Lambda has it;
  - `USERS_TABLE`: the users table's name, for the approved-user check;
- the route `POST /v1/projects/{id}/files/{fileId}/legend-scan`, with the JWT authoriser;
- the Lambda's role, in this environment only, which can write nothing but its logs: `s3:GetObject` on
  `projects.json`, the PDFs and the status files; `s3:ListBucket`, so that a missing file gives 404, not
  403 (Stage 3); and `dynamodb:GetItem` on the users table's authorised records, as the API Lambda has.

No `just deploy-access` should be needed: `Takeoff-cf-exec` already covers container images, Lambdas and
HTTP APIs, and `Takeoff-boundary` the reads. Each new resource is added to `tests/resource_coverage.py`.

**SPA changes** (in the SPA repository)

- *Scan legend* clips the boxes to the page (a new function in `src/lib/legend/mode.ts`), sends the
  names columns to the API, and makes legend items from the names it returns. Cutting the names
  column from the canvas for OCR (Stage 17) is removed.
- Symbols are cut from the canvas from each item's `rowRect` and kept in memory (above).
  `cropCanvasToDataUrl` stays, for this. `LegendPanel.svelte` takes each item's symbol from there, or
  from an older item's `symbolDataUrl`.
- `src/lib/legend/rescan.ts`: matching scanned rows to existing items is removed. The warning is shown
  before the API call, and the results replace all of the drawing's scanned items.
- No count mark is placed, and no box changed, while a scan is running. A drawing takes at most 5 boxes.
- `src/lib/legend/ocr.ts`, its tests (`ocr-fallback.test.ts` and those of `cleanLegendLine`) and the
  `tesseract.js` dependency are removed, and so are the "Item 1" to "Item 4" names and their notice
  (`usesFallbackLegendLabels` and `LEGEND_FALLBACK_NOTICE` in `mode.ts`). The SPA no longer uses
  `cdn.jsdelivr.net`.
- `docs/requirements.md` (the re-scan rules, what happens when no text is found, and where names are
  read), `docs/validation-rules.md`,
  `docs/end-to-end-tests.md`, `README.md` and `CLAUDE.md`. The end-to-end tests themselves are changed in
  Stage 20.

**In this order:**

1. Check "How a scan works now" against the SPA's `main`. Agree this stage before any code is written.
2. In `take-off-backend`: move the shared modules, with no change in what the API does, and check that
   the existing tests pass. Then build the image and check that `tesserocr` loads and reads a legend in
   it, run as a user other than root (`docker run --user`), as Lambda does, before the rest is written.
3. In `take-off-backend`: the `legend` Lambda, its route and permissions, with their tests. Update
   `tests/infra/test_api.py`, which expects the `Api` stack to have one Lambda and two log groups. You run
   `just check`, `just deploy dev` and `just integration dev`.
4. In the SPA repository, on a branch from an up-to-date `main`: call the API, cut the symbols as
   above, and remove the OCR code and Tesseract.js, with their tests. Open a pull request; merge it
   when `check` passes, which deploys the SPA to dev.
5. The manual / sanity checks below.

**Automated tests**

- Unit (`take-off-backend`): a column with text gives its lines in order from the text layer, without
  OCR, including on a page with a crop box and on one with `/Rotate`; a column with no text (the image
  fixture) is read by OCR; words just outside the column are left out; the cleaning of OCR's
  lines gives the same results as the SPA's test cases, and names from the text keep "&", "," and a
  number at the start; a column with nothing to read gives an empty list; points are
  converted to pixels at 288 DPI, from the crop box; a missing or another user's project or file gives
  404, and a caller who isn't approved 403; a file that isn't `ready` gives 409 with
  the code `data_conflict`; 5 boxes are read, and 6 give 400, as does each other invalid request above; a
  page past the drawing's last gives 404; a scan that runs out of time, in Poppler or in OCR, gives 504
  with the code `timeout`, and leaves no files in `/tmp`. A box wholly
  outside the page, or partly over any one of its four edges, gives 400, measured on the turned page; a
  box exactly on the edges, or up to 0.1 point over, is read.
  The API's own tests pass with the shared modules moved. `lambdas/legend/requirements.txt` matches
  `uv.lock`, and the script's URL and checksum for `eng.traineddata` match the Dockerfile's.
- Infra: the `legend` Lambda is an arm64 container image with a 25-second timeout and the environment
  variables above; its build context holds only `common/` and `legend/`; the route uses the JWT
  authoriser; the role can't write to the bucket or the table; the API's zip has no `legend/`.
- Integration (`tests/integration/test_legend_scan.py`), with the legend fixtures:
  - The text fixture's names come back in order, with `source` `text`, and so do the turned page's.
    The image fixture's come back with `source` `ocr`.
  - A scan of two boxes gives each box's names.
  - The second test user gets 404 for the first user's file.
  - After a scan, the project's folder and `project.json` are unchanged.
  - A scan of 5 boxes on the image fixture, all read by OCR, finishes within 25 seconds, and its time is
    logged.
- SPA unit:
  - *Scan legend* sends the names columns in PDF points and makes items from the reply; a 504 isn't
    retried; an API error
    shows the scan error and changes nothing, on a first scan and on a re-scan; adjusted rows are kept or
    discarded, with the notice, as now.
  - A first scan with no names in any box adds no items and shows the message. A re-scan with none removes
    all of the drawing's scanned items and their marks, and keeps manual items, their marks and other
    drawings' items. With names in only some boxes, only those give items, and the notice names the
    others. No item is ever called "Item 1" to "Item 4" by a scan that didn't read that name.
  - A box over each edge of the page is clipped before it is sent, and its symbol column and adjusted
    rows with it; a box inside the page is sent unchanged; one with its names column off the page isn't
    sent, and the other boxes still get their own names; with no box left, no request is made. The
    clipped boxes are kept after a scan, but not after a failed one. A scan started on the preview waits
    for the page to be drawn.
  - With count marks on a scanned item, the warning is shown before any request, and cancelling sends
    none and changes nothing; with marks only on manual items, or none, there is no warning; the
    results replace all of the drawing's scanned items and their marks, and keep manual items, their
    marks and other drawings' items.
  - A click in Count mode places no mark while a scan is running, and places one once it has ended,
    failed or been abandoned.
  - While a scan is running, no box can be drawn, resized or removed (by button or key), no split line or
    row moved, and *Clear Legend* does nothing; each works again once it has ended, failed or been
    abandoned.
  - A sixth box isn't added, and the message shows; a saved drawing with 6 boxes shows an error on
    *Scan legend*, and sends no request.
  - A new item is saved with its `rowRect` and no image. Symbols are cut once the page is drawn, not
    from the preview; from the item's own `rowRect`, after the row boxes are adjusted; and not again on
    returning to the page. An older item's `symbolDataUrl` is still shown.
  - No code imports `tesseract.js`, and `package.json` doesn't list it.

**Manual / sanity checks**

- For each real sample drawing with a legend, scan it on dev and compare the names with those the SPA
  read before this stage (Stage 13's legend check): they are as good or better, and those from the
  text layer match the drawing exactly. Do the same with Stage 13's two stand-in scans, which use OCR.
- Note the time and memory of a scan of one box and of several, both when the Lambda has just started
  and after, and reduce the Lambda's memory if they allow.
- Each item shows the right symbol, as sharp as before. Reload the tab: the symbols come back once the
  page is drawn. Switch to another page and back: they show at once.
- Draw a legend box past the edge of the page and scan it: the scan works, and the box is cut back to
  the page.
- The browser's network panel shows no request to `cdn.jsdelivr.net`.
- A re-scan of a legend with counted items warns before it starts. Cancelling changes nothing;
  accepting replaces every scanned item and keeps those added with *Add Item*, with their counts.
- Scan a box over a blank area of the drawing: no items are added, and the message shows. Do it again as
  a re-scan of a legend with counted items: the warning shows first, then the scanned items and their
  counts are removed, and those added with *Add Item* stay.
- Legend items saved before this stage still show their symbols.

---

## Stage 19: Read specifications on server

**Status: complete** (2026-12-29). Deployed to dev (`take-off-backend` commit `2c100c0`; SPA pull request
#306, merged as `3c8e69c`); `just integration dev`, the SPA's `check` and the manual / sanity checks pass.

**Added after the stage** (2026-12-29; SPA pull request #307, merged as `194dd07`): the specification's text
is cached in the browser, so it is downloaded once, not on every visit to the page (AD-13; *Showing it*,
below).

**Goal:** specification PDFs are uploaded to the project and their text is read on the server, so no
PDF is opened in the browser at all, and pdf.js is removed from the SPA.

**Before this stage:** Stages 17 and 18 are complete: the SPA uploads a drawing to a project, and
polls for its status. Claude has read and write access to the SPA repository.

**How it works now** (SPA `main` at `52210c5`; check it again in step 1): `/specification` opens a PDF
from the user's computer, pdf.js extracts each page's text (`src/lib/pdf/extract-text.ts`), and the
page shows it for searching and highlighting. The text of a page is one line, its pieces joined with
spaces. Nothing is saved: a reload empties the page. There is no page limit.

**How it works after this stage**

- **Two folders and two lists** (decided 2026-12-28). A project's PDFs are kept apart by what they hold,
  and the folder is what says which kind a PDF is:

  | | Drawings | Specifications |
  | --- | --- | --- |
  | Folder in the project | `drawing-pdf/{fileId}.pdf` | `specification-pdf/{fileId}.pdf` |
  | List of file IDs in `project.json` | `drawing-pdfs` | `specification-pdfs` |
  | Get the list | `GET /v1/projects/{id}/drawing-pdfs` | `GET /v1/projects/{id}/specification-pdfs` |
  | Get an upload link | `POST /v1/projects/{id}/drawing-pdfs` | `POST /v1/projects/{id}/specification-pdfs` |

  - They replace the `pdf/` folder, the `pdfs` list and `POST /v1/projects/{id}/pdfs`. Each list works as
    `pdfs` does now (Stage 17): IDs in the order the uploads arrived, a failed PDF's ID kept, and 500 if
    the list is missing. A new project starts with both empty.
  - Each `GET` returns `{"pdfs": [...]}`, with each file's ID, name, status and, if it failed, `error`; a
    drawing also has its `images`. A PDF whose upload event hasn't been handled yet comes last.
  - `GET /v1/projects/{id}` no longer lists PDFs. It still returns the project's name, times and data files.
  - **The kind is also recorded in the PDF's S3 metadata**, as `x-amz-meta-kind`: `drawing` or
    `specification` (decided 2026-12-28). The upload route sets it, and the presigned POST fixes it, as it
    does the file name. It is a record only: the code goes by the folder, so the two can't disagree about
    how a PDF is handled.
  - **Existing projects on dev are deleted**, not moved to the new layout (decided 2026-12-28), so there is
    no migration script. Test and prod don't exist yet.
  - Both kinds keep their status in `images/{fileId}/status.json`, as now. A failed PDF that was deleted is
    still known by the list its ID is in.
- **Upload.** A specification is uploaded to the open project as a drawing is (Stage 12), with a link from
  its own route. The SPA polls its list for its status, as for a drawing (Stage 17).
  - **An upload is followed by its file ID**, which comes with its upload link, not by its place in the
    list. A new file isn't in the list until S3 has it, so until then the last one is an older file, which
    may have failed or be `ready`. This applies to drawings and specifications. A file ID that isn't in the
    list yet is still being uploaded or waiting for its event.
  - A drawing's file ID is saved in its draft before the file is sent, so a reload doesn't show an older
    drawing's failure. If that file isn't in the list after a reload, its upload didn't finish, and the
    user is asked for the same file again, as now.
  - With no upload running, the specification page goes by the list, as below.
  - **Limits** (decided 2026-12-28): at most 50 pages and 20 MB. A drawing's stay at 20 pages and 20 MB.
  - **It needn't wait for the drawing** (decided 2026-12-28): it can be uploaded while the project's drawing
    is still being uploaded or prepared. Neither upload stops the other.
- **One specification for each project** (decided 2026-12-28). Uploading another replaces the one before.
  - **The old one goes only when the new one is `ready`.** Until then both exist, and the page still offers
    the old one. If the new one fails, in its upload or in processing, the old one stays as it was.
  - **The server does the replacing**, so it finishes even if the tab is closed. After a specification's run
    writes `ready`, it finds the last `ready` one in `specification-pdfs`, and deletes every one before it
    that isn't still being processed, including any that failed: its PDF, status file and text, then its
    entries and its ID in `project.json`. If two are uploaded at once, the later upload is kept, whichever
    finishes first.
  - If a run crashes while deleting, the old one can be left behind. The page still shows the new one,
    because it uses the last `ready` one, and the next replacement or the project's delete removes the rest.
  - A replaced one's upload link, used again, can't replace the newer one (*A link used again*, below).
  - The page's upload control is disabled while a specification is being uploaded or prepared, and enabled
    again when it is `ready` or has failed, or the wait ends (3 minutes, as for a drawing).
- **A specification can come first** (decided 2026-12-28). If no project is open, uploading one creates a
  project named after the specification's file, without its extension (*Names the API accepts*, Stage 17).
  - The open project's ID is kept in a new per-user entry in the browser, `takeoff_current_project`,
    because there is no draft until there is a drawing. It is saved whenever a project is created, by a
    drawing or a specification, before the upload starts. It is removed whenever the SPA deletes the project
    (*Clear Draft*, a failure or a different drawing), and kept when a failed drawing's project is kept.
  - The workspace then shows the project's name and asks for a drawing. The drawing chosen goes into that
    project, with no "Discard the existing draft?" prompt, and the project keeps its name. The user can
    rename it.
  - If a drawing's project is still being created, the specification waits for it and doesn't create a second.
  - A project with no drawing isn't an upload that didn't finish, unless it has a drawing's draft.
- **Choosing a different drawing** still deletes the old project (Stage 17), and so its specification too,
  until Stage 22. The prompt says so if the project has one.
- ***Clear Draft* on the specification page does the same as in the workspace** (decided 2026-12-28). On
  either page it deletes the project on the server, with its drawing and its specification, then the
  draft with its markup, and stops any upload still running. That is accepted until Stage 22, from when
  *Clear Draft* keeps the project and its PDFs. The specification page's button is enabled whenever a
  project is open, not only when a specification is shown.
- **Reading the text.** The processing Lambda extracts the text with Poppler's `pdftotext -raw`
  instead of making images, and saves it as `text/{fileId}.json`: a JSON list with one string per page.
  Line breaks and repeated spaces become single spaces, so a search still finds phrases that were on two
  lines.
  - **Why `-raw`:** without it, `pdftotext` drops a hyphen at the end of a line and joins the two parts,
    so "low-" and "voltage" become "lowvoltage" (checked on 2026-12-28 with Poppler 25.03.0). With it,
    the hyphen is kept ("low- voltage"). It also gives the text in the order the PDF holds it.
- **Time limit: 1 minute** from the upload completing to `ready` or `failed` (NF-7, decided 2026-12-28). It is
  shared out as a drawing's 2 minutes are (NF-4): 15 seconds for S3 to deliver the event, 10 for a cold
  start, 5 of margin, and **30 for the run**. The Lambda's timeout stays at 90 seconds, because drawings use the
  same Lambda, so the code limits a specification's run itself: it stops reading 20 seconds after the run
  starts, which leaves 10 to write `failed` and clean up. On a PC, `pdftotext -raw` read the 20 most
  complex sample drawings in 0.6 seconds (2026-12-28), so this should be plenty; the integration test
  checks it on dev.
- **Failure messages** name the right kind of file: "Preparing the specification failed." and "Preparing
  the specification took too long." A drawing's messages don't change.
- **When a PDF fails** (decided 2026-12-28), in its upload or in processing, the reason is shown. Its
  project is kept only if it has something else to keep. A PDF that failed doesn't count below; one still
  being uploaded or prepared does.
  - **A drawing, in a project with a specification:** the project and its specification are kept. The
    drawing's draft is deleted, and the user can choose another drawing, which goes into the same project.
    The failed one stays in `drawing-pdfs`, so the workspace shows the drawing whose file ID is in the draft, not
    the project's first.
  - **A drawing, in a project with no specification:** the project is deleted, as now (Stage 17).
  - **A first specification, in a project with a drawing:** the project is kept.
  - **A first specification, in a project with nothing else:** the project is deleted.
  - **Any later specification:** once one has been `ready`, the project is never deleted because another
    fails, and the one before stays. The SPA gets the project's list before it deletes a project for a
    failed specification. If it can't get the list, it deletes nothing.
  - **The reason a specification failed** is shown on the specification page, after a reload too, until
    another is uploaded or the project is deleted, with the working one still shown if there is one. It
    needs nothing saved: the page shows the reason if the last file in `specification-pdfs` has failed. A
    reason for an upload that never reached S3 isn't kept after a reload.
  - **The server deletes the failed PDF**, of either kind, whatever the reason. Now it keeps one whose run
    crashed or ran out of time. Nothing reads it again: there is no retry, and its name and the reason are
    in `status.json`. Only the version that failed is deleted, never a newer upload to the same key, and it
    can't be recovered.
- **A link used again** (decided 2026-12-28). A PDF of either kind that arrives with no entry in
  `project.json` was sent with the upload link of one that failed or, for a specification, was replaced. The
  run deletes it and stops, and the status file and its reason stay as they were. Otherwise the PDF would be
  left behind when the project is deleted, as a delete goes by the entries. So the SPA asks for a new link
  for every upload, a retry included.
- **Showing it.** The SPA gets a short-lived link to the text from the API and downloads it.
  - **It is downloaded once** (added after the stage). It is cached in IndexedDB with the page images
    (`takeoff_images_db`, now version 2, in a new `texts` store), keyed by project and file ID, so
    returning to the page or reloading it doesn't download it again. The page still asks for the list of
    specifications each time, so that it notices a replacement or a failure.
  - Only one text is kept: a new specification's replaces it. It is removed with the page images: when a
    project is created or deleted, or if the browser's storage is full when a draft is saved. A cache
    error is treated as "not cached".

  The page
  opens the project's specification by itself, without another upload. A
  specification with no text (a scan) shows the same message as now. Search, highlights and zoom are
  unchanged, and highlights are still not saved.
- **Drawings and specifications are kept apart:** a specification is never offered as a drawing in the
  workspace, nor a drawing on the specification page. The workspace asks only for the drawings, and uses
  the one in the draft; the specification page asks only for the specifications.
- **A specification can't be scanned for a legend.** The legend scan route (Stage 18) looks only in
  `drawing-pdf/`, so it gives 404 for one, before it renders anything. The SPA never asks for
  this, because the workspace shows only drawings.

**Python files** (in `take-off-backend`)

- `lambdas/common/keys.py`: `text_key(sub, project_id, file_id)`; `drawing_pdf_key` and
  `specification_pdf_key` in place of `pdf_key`; `parse_pdf_key` accepts either folder, and also gives the
  kind.
- `lambdas/common/project_file.py`: the two lists in place of `pdfs`, each kept as `pdfs` is now. A PDF's
  folder decides which list its ID goes in.
  It also gains a way to remove a replaced PDF: its entries and its ID, in one write.
- `lambdas/common/project_store.py`: the list of each kind of PDF, and the project's details without
  them. Deleting a project needs no change: it deletes every file `project.json` lists.
- `lambdas/api/pdfs.py`: the two upload routes and the two list routes, in place of the one upload route.
  Each upload route puts its `kind` in the presigned POST's fields and conditions.
  `lambdas/api/projects.py`: `GET /v1/projects/{id}` without the PDFs.
- `scripts/ops/user_projects.py`: shows drawings and specifications separately.
- `lambdas/api/texts.py`: `GET /v1/projects/{id}/text/{fileId}` returns a 5-minute link to the text, as
  `images.py` does for images (Stage 16), with `Cache-Control: no-store`. 404 for another user's
  project, an invalid `fileId`, or no text file.
- `lambdas/processing/render.py`: `extract_text(pdf, timeout)`, which runs `pdftotext -raw` and returns one
  string per page. `lambdas/processing/handler.py`: for a specification (known from the
  key's folder), checks its page limit (50; a drawing's stays 20), extracts
  and saves the text, then writes `ready` with the page count, or `failed` with a specification's
  message if it is still reading 20 seconds after the run started. A PDF of either kind that runs out of time is
  deleted, as an unreadable one is now. After `ready`, it deletes the specifications this one replaces. The text file is added to `project.json`
  as `pending` before it is written and set to `ready` after, as the images are. On `failed`, or if the
  file was deleted meanwhile, the text and its entry are removed.
- `lambdas/failure_handler/handler.py`: writes the message for the PDF's kind, known from its
  key's folder, and takes over
  and deletes the text file as it does the images. Whether the text exists comes from a listing, as for
  images. After writing `failed`, it also deletes the crashed run's version of the PDF, and removes the PDF
  from `files` in `project.json` if no newer version is there. If the record names no version, it leaves
  the PDF.
- `lambdas/legend/handler.py` (Stage 18): always checks that the PDF is in `drawing-pdf/`, and gives 404 if
  not. Now it checks only when there is no status file.
- `scripts/dev/make_test_pdfs.py`: a specification fixture, longer than 20 pages, with known text on
  each page. One page has a word split by a hyphen at the end of a line ("low-" then "voltage"). Also
  one of 50 pages and one of 51.

**AWS resources:** none new, but three roles change, in this environment's bucket only:

- the processing Lambda (`stacks/processing.py`) may write and delete `users/*/projects/*/text/*`;
- the failure handler (`stacks/processing.py`) may delete it;
- the failure handler may also delete a version of a PDF (`s3:DeleteObjectVersion`), as the processing
  Lambda already can;
- both have their access to `pdf/*` replaced by the same access to `drawing-pdf/*` and
  `specification-pdf/*`;
- the legend Lambda (`stacks/api.py`) has its read of `pdf/*` replaced by a read of `drawing-pdf/*`.

The upload event needs no change: it matches any key under `users/` that ends in `.pdf`.

The first two need the delete, because either can finish a project's delete (AD-43). The API Lambda's access to
`users/*` already covers it.

**SPA changes** (in the SPA repository)

- `/specification`: uploads to the project, shows the waiting and failure states, and shows the text of
  the project's specification from the server.
- The projects module (`src/lib/projects/`): the two lists, the two upload links, and the text link.
- `src/lib/projects/upload.ts`: a drawing's upload and a specification's can run at once. Now there is one
  upload at a time, tied to the drawing's draft, and starting another cancels it. Every upload, a
  retry included, asks for a new link (*A link used again*, above).
- A PDF that fails (*When a PDF fails*, above): `giveUpDrawing` in the workspace's `+page.svelte` keeps a
  project that has a specification, and the specification page keeps one that has a drawing
  or an earlier specification that is `ready`.
- *Clear Draft*: its code moves from the workspace's `+page.svelte` to a module that both pages use. It must
  work for a project with no drawing: now the workspace's button is disabled without a drawing, and its
  code does nothing without a drawing's draft. On both pages the button is enabled whenever a project is open.
- `src/lib/persist.ts`: the drawing's file ID in the draft, and the new `takeoff_current_project` entry, in
  the per-user storage.
- `open-project.ts`, `migrate-dev-drafts.ts` and `src/lib/pdf/exportPdf.ts`: use the project's list of
  drawings, and the one with the draft's file ID. Opening a project also gets the project itself, for its name; polling asks only for the
  drawings.
- `src/lib/pdf/extract-text.ts`: `extractPdfText` removed; `hasExtractableText` stays.
- `package.json`: `pdfjs-dist` removed.
- `docs/requirements.md` and `docs/validation-rules.md` (Specification Page), `README.md` and
  `CLAUDE.md` (pdf.js no longer used).

In this order:

1. Check *How it works now* against the SPA's `main`. Agree this stage before any code is written.
2. `take-off-backend`: the changes above with their tests; `just check`; commit and push;
   `just deploy dev`. In `theserver`, update `architecture/data-design.md` (the `text/` folder, the two PDF
   folders and lists, the PDFs' `kind` metadata, the page limits, the 1-minute
   time limit and the routes), AD-43 (the two lists) and P-4 (a
   specification's time limit) in `architecture/decisions.md` and, in `high-level-requirements.md`, DA-4 (at most one
   specification in a project) and DA-6 (50 pages for a specification).
   - **Then delete every project on dev**, for all its users, straight after the deploy. Look at what would
     go first, by adding `--dryrun`:
     `aws s3 rm s3://takeoff-dev-data-303770518256/users/ --recursive --profile takeoff`. Users' accounts
     and approvals aren't in this bucket, so they stay. Work saved in a browser for a deleted project can't
     be used again: the SPA says the project no longer exists, and *Clear Draft* removes the draft.
   - Until step 3 is merged, the SPA on dev can't open or upload drawings, so have step 3's pull request
     ready first.
   - **Then `just integration dev`**, before step 3's pull request is merged, so that a fault in the back end
     is found first.
3. In the SPA repository, on a branch: the changes above and their tests. Open a pull request, which
   runs `check`, and merge it when it passes. The push to `main` deploys the SPA to dev.
4. The manual / sanity checks below.

**Automated tests**

- **Existing tests that use the old folder, list or routes** are changed with the code:
  - in `take-off-backend`, unit: `test_keys.py`, `test_project_file.py`, `test_projects.py`, `test_pdfs.py`,
    `test_data_files.py`, `test_processing_handler.py`, `test_failure_handler.py`, `test_legend_handler.py`
    and `test_user_projects.py`, and the infra tests of the three roles;
  - integration: `test_pdf_upload.py`, `test_processing.py`, `test_processing_failure.py`, and any other that
    uses their helpers;
  - in the SPA: `src/lib/projects/testing.ts` (the stub of the API and S3 that the tests share),
    `upload.test.ts`, and `specification-loading.test.ts`, which now stubs `extractPdfText`.
- SPA unit tests (Vitest, run by `check`), with the API and S3 stubbed: a specification is uploaded with
  a link from its own route, and its text shown when `ready`; `failed` shows its reason; a specification
  with no text shows the message; specifications aren't offered as drawings, nor drawings as specifications; a
  specification uploaded while the drawing is uploading cancels nothing, and both finish; with no project
  open, a specification creates one with its name, which is still open after a reload, and a drawing chosen
  next goes into it without a prompt; one uploaded while the drawing's project is being created uses that
  project; a failed drawing keeps a project with a specification, whose next drawing is then the one shown,
  and deletes one without; a failed specification keeps a project with a drawing or an earlier
  specification, or whose list can't be read, and its reason shows after
  a reload and goes when another is uploaded; an earlier
  specification is still shown when a later one fails, and is replaced when one is `ready`; one in a project with nothing else deletes the project; a PDF
  that failed doesn't keep a project; *Clear Draft* on
  either page deletes the project and the draft, and stops both uploads, and works on both for a project
  with only a specification; a drawing or specification uploaded after one that failed, or a specification
  after one that is `ready`, isn't taken for the older one while it is being sent, or, for a drawing, after a reload; a
  project kept after its drawing failed is still open after a reload. An existing test
  is removed: "only the specification reader imports pdfjs-dist", in `src/lib/pdf/render.test.ts`. No test
  checks that pdf.js is absent.
- Unit (`take-off-backend`): each upload route's link is for its own folder, and fixes its own `kind`
  in the metadata; each PDF's ID goes in its
  own list, in arrival order, and each list route returns only its own kind, including a failed PDF that
  was deleted; a missing list gives 500; the
  processing Lambda writes a specification's text, one string per page
  (an empty one for a page with no text), and no images; a hyphen at the end of a line is kept; a
  specification still being read 20 seconds after its run started is stopped and fails, though the Lambda
  has time left, and a drawing isn't stopped then; a
  specification that runs out of time, or whose run crashes, gets a specification's message, and a
  drawing keeps its own; a drawing still gets images and no text; the
  page limit of each kind (a specification of 50 pages is accepted and one of 51 fails, with the reason); a crashed run leaves no text or entry; a run
  that crashes or runs out of time leaves no PDF, but a newer upload to the same key is kept; a
  specification that is `ready` removes the one before and any that failed, with their IDs, entries and
  files, and leaves the drawing alone; one that fails or crashes removes nothing else; of two processed at
  once, the later upload is kept in either order; an upload with a replaced one's link is deleted, and so is one
  with the link of a failed PDF of either kind, whose reason stays; the text route's link and its 404s;
  deleting its project deletes its text; a legend scan of a specification gives 404,
  and one of a drawing still works.
- Infra: the three roles have exactly the access above.
- Integration (`take-off-backend`, `tests/integration/test_specification.py`): the 50-page fixture is
  `ready` within 60 seconds of its upload (NF-7), and its time is logged. Upload the specification
  fixture; it reaches `ready`, and its text link returns each page's text, from the site's origin too;
  the page with the split word has "low- voltage", not "lowvoltage", which checks the deployed Lambda's
  own Poppler (24.08.0), as the unit tests use the developer machine's;
  the second test user gets 404; deleting the project leaves nothing under its
  `drawing-pdf/`, `specification-pdf/`, `images/` and `text/` keys. With a drawing in the same project,
  each list route returns only its own file, and each PDF's metadata has its `kind`. An upload with the
  `kind` changed is refused by S3. A second specification replaces the first, and leaves none of its files;
  a third, over 50 pages, fails and the second's text can still be downloaded.

**Manual / sanity checks**

- Open a real specification and compare it with the version before this stage: the words are the same,
  in much the same order (Poppler and pdf.js can order columns and tables differently), and a search
  finds the same phrases.
- The browser's network panel shows no PDF downloaded.
- Clear the draft, upload a specification, then a drawing: both are in one project, named after the
  specification.
- Reload: the specification opens again, without another upload. Upload another: it replaces the first.
  Then upload a file that isn't a real PDF: the reason shows, and the second is still there.
- After the deletion on dev, `just list-projects` shows no projects for a user who had some, and a new
  project's PDFs are in `drawing-pdf/` and `specification-pdf/`.

---

## Stage 20: Update end-to-end tests

**Status: in progress** (2027-01-01). SPA pull request #352 was merged on 2026-12-31 (`main` commit
`6f560eb`), and `e2e-tests.yml` is switched on. Its first scheduled run on `main`, on 2026-12-31, passed
522 of 523 tests in 39 minutes. The one failure was the known fault below. Still to do:

- fix SPA issue #293 (test LIT-12). The proposed fix is in SPA pull request #357 (branch
  `prototype/fixed-hint-bar`), which isn't merged yet;
- check that the workflow goes on running once a day (step 5): there has been one scheduled run so far.

**Goal:** the SPA's end-to-end tests pass again with sign-in and the other changes since Stage 4, and
run in GitHub Actions every day against `main`.

**What has changed since Stage 4**, when the tests were last changed:

| Stage | What changed for the tests |
| --- | --- |
| 7 | `e2e-tests.yml` is switched off (disabled in the repository's Actions settings): the tests run only locally, against `npm run dev` |
| 8 | Every page needs a signed-in, approved user: the app loads `/config.json`, needs tokens in `sessionStorage`, and asks the API (`GET /v1/projects`) before it shows any page. Working offline is switched off until Stage 26 |
| 8.2 | A tab without tokens goes to the sign-in page at `/signin`, which signs in with Cognito, comes back to `/signin`, and gets the site's cookies from `POST /v1/site-cookies`. `npm run dev` serves the sign-in page through a Vite plugin |
| 8.3 | The app renews the cookies while it is open; sign-out deletes them and the service worker; an account without access also loses the service worker |
| 10 | Every `localStorage` key and IndexedDB database has the user's `sub` in its name, and old names are deleted at start-up |
| 17 | *Upload PDF* creates a project and uploads the file to S3; the drawing is shown from SVG images that the server makes and the SPA downloads, once the PDF's status is `ready`. Drafts hold the project's ID instead of the PDF. *Clear Draft*, and choosing a different PDF, delete the project. Renaming the job renames the project |
| 18 | *Scan legend* sends the legend boxes to the API, which returns each box's names; Tesseract.js is gone. The SPA still cuts the symbols from the drawn page. A re-scan replaces every scanned item, and its warning comes before the scan |
| 19 | A specification is uploaded to the project, replacing any it has, and its text comes from the server. Drawings and specifications have separate list and upload routes. pdf.js is gone |

So `01-loading.test.ts` checks that the workspace is "reachable without signing in", and every other
test that opens a page reaches only the sign-in page, or the error page when there is no
`static/config.json`. Tests that read or write browser storage directly (in `01`, `03`, `12`, `13`
and `22` when this stage was written) use names that Stage 10 changed. Every test that loads a PDF
(`loadPdf`) expects it to be rendered in the browser, which Stage 17 stopped. `14-offline.test.ts`
expects the app to work offline.

**Before this stage:** Stages 17 to 19 are complete. Nothing in AWS changes, and the
administrator has nothing to do. Claude has read and write access to the SPA repository.

**How it works**

- **No AWS in the tests.** The tests stub Cognito and the API with Playwright's `page.route`, as the
  unit tests stub `fetch`. They need no credentials, network access to AWS or test users, and no
  `static/config.json`, so they run the same on any machine, and would run in GitHub without any
  credential in it (as Stage 7 requires). The integration tests in `take-off-backend` already test
  the real sign-in, API and site.
- **A fake server** (`tests/e2e/fake-server.ts`) stands in for everything the app reaches over the
  network apart from its own files. Any other request is refused. It has:
  - `/config.json`: test settings, with an API origin and login domain that are never real hosts
    (`https://api.take-off.test` and `login.take-off.test`);
  - Cognito: `/oauth2/authorize` shows a page with *Sign in* and *Cancel* buttons, which go back to
    `/signin` with a code or an error, and the `state` it was given; `/oauth2/token` returns tokens (an
    unsigned JWT with a test user's `sub` and name) for a code or a refresh token; `/oauth2/revoke`
    returns 200; `/logout` redirects to its `logout_uri`;
  - the API: `POST /v1/site-cookies` returns three cookies and an `expires` an hour ahead;
  - projects and PDFs (Stage 17), kept in memory for the test: the project routes; the presigned
    POST, and the S3 upload itself; the PDF's status, which is `ready` at once unless a test holds it
    at `pending` or asks for `failed`; and image links that serve an SVG and a preview of each page;
  - legend scans (Stage 18): the names are the words of the test PDF inside each box, so no test
    needs the server's OCR;
  - specifications (Stage 19): the text is the words on the test PDF's pages, unless a test sets it.

  A test can hold up, refuse or cut off any kind of request, and make an account have no access.
- **The test PDFs** are described in `tests/e2e/fixture-pdfs.ts`: each page's size, colour and words.
  `global-setup.ts` writes the PDFs from it, and the fake server draws the matching SVGs and previews
  from it, so no test needs the server's renderer.
- **A shared `test`** (`tests/e2e/test.ts`), which every test file imports, with `expect`, in place of
  `@playwright/test`:
  - each test has its own fake server, as `server`;
  - the user is **signed in** by default: tokens are put in `sessionStorage` before the page loads.
    Tests that need to start signed out use `test.use({ signedIn: false })`, and sign in through the
    sign-in page.
- **Service workers** are blocked in `playwright.config.ts` (`serviceWorkers: 'block'`), apart from the
  tests that are about the service worker, because Playwright doesn't see requests that a service
  worker answers.
- **Browser storage.** Tests that put saved work in place first, or read what was saved, name keys and
  databases with `storagePrefix` in `fake-server.ts`, which follows the app's storage module (Stage 10).
- **Test definitions.** `docs/end-to-end-tests.md` follows the headings of `docs/requirements.md`. Each
  definition has an ID (such as `LBX-6`) and one Playwright test, with the ID in a comment.
- **Working offline** waits for Stage 26. The test *App loads and is usable when offline* is removed
  until then, and Stage 26 restores it. In its place, *Open work carries on when the connection is
  lost* (GLO-5) checks that a user can go on marking a drawing that is already open. The offline badge
  and banner tests stay.
- **In GitHub Actions.** `e2e-tests.yml` runs the suite on `main` once a day, against `npm run dev` on
  the runner. It can also be run by hand on any branch, with `workflow_dispatch`:
  - it has only `contents: read`, no AWS role and no secrets: the fake server makes the tests need
    none, so nothing changes for residency (the runner handles the SPA's code and the generated test
    PDFs, never user data);
  - it doesn't run on pull requests or on pushes to `main`, to save Actions minutes (below);
  - its `quick` job (type-check and unit tests) is removed, because `deploy.yml`'s `check` does the
    same on every pull request; the `e2e` job runs on its own;
  - its actions are pinned to full commit SHAs with the version in a comment, and Node to the same
    version, as in `deploy.yml`; `playwright install --with-deps chromium` installs the browser;
  - on failure it uploads the Playwright report and traces, kept for 7 days.

  GitHub runs a schedule only from the workflow file on `main`, so it starts once the pull request is
  merged and the workflow is switched on again (`gh workflow enable`).
- **Run time and minutes.** A run of the full suite takes about 40 minutes, both locally (confirmed by a
  full local run) and in GitHub. GitHub Free includes a limited number of Actions minutes a month for
  private repositories, so the tests run once a day instead of on every pull request. That is about
  1,200 minutes a month. So a fault that only these tests find can be merged, and deployed to dev,
  before the next daily run finds it. Before merging a change that could affect them, run the related
  tests locally, or run the workflow by hand on the branch. The updated suite is run in full locally only
  once for this stage (step 3).

**SPA changes** (in the SPA repository, pull request #352)

- `tests/e2e/fake-server.ts`, `tests/e2e/fixture-pdfs.ts` and `tests/e2e/test.ts` (new), as above.
- `tests/e2e/global-setup.ts`: writes the PDFs described in `fixture-pdfs.ts`.
- `tests/e2e/helpers.ts`: `loadPdf` and the other helpers work with a drawing shown from the server's
  images.
- Every `tests/e2e/*.test.ts` imports `test` and `expect` from `test.ts`, and is brought into line with
  its test definitions.
- `01-loading.test.ts`: *Main workspace is reachable without signing in* is removed. The sign-in tests
  replace it.
- `06-legend.test.ts`: scans use the fake server's scan route instead of Tesseract.js in the browser.
- `12`, `13` and `22`: `storagePrefix` in place of the old key names.
- `14-offline.test.ts`: as above.
- New test files: `23-sign-in.test.ts` (signing in and out, and access), `24-server-projects.test.ts`
  (uploading, preparing, replacing and deleting) and `25-drawings.test.ts` (selecting and renaming
  drawings).
- `playwright.config.ts`: blocks service workers. It still runs `npm run dev`.
- `.github/workflows/e2e-tests.yml`: as above. Running the tests against the built site instead of
  `npm run dev` is a separate decision.
- `docs/requirements.md`, `docs/validation-rules.md` and `docs/end-to-end-tests.md`: brought into line
  with the app and with each other. `tools/renumber_e2e_tests.py` is removed, because the definitions
  have IDs instead of numbers.
- `CLAUDE.md`: how the end-to-end tests sign in, that they need no `static/config.json`, and when they
  run.

**Python files:** none. **AWS resources:** none.

In this order:

1. In the SPA repository, on a branch: run `npm run test:e2e` as it is, and keep the list of
   failures and the run time, to compare with at the end. Check the Stage 10 table of storage names
   against the app again.
2. Write the fake server and the shared `test`; move every test file to them; change `01` and `14` as
   above; add the sign-in tests; change `e2e-tests.yml` as above.
3. Run the full updated suite locally once, with `npm run test:e2e` (about 40 minutes; already done,
   before pull request #352 was opened). After that, run only the tests related to a change. Any test
   that fails for a reason other than sign-in, storage names, PDFs shown from the server's images or
   working offline is a real change in the app: fix the test if the app is right, or list it in the
   pull request if it isn't, rather than changing the test to match a fault.
4. Open a pull request, which runs `check`, and merge it when that passes and the only end-to-end tests
   that fail are those listed in it. The push to `main` deploys the SPA to dev, but the app is
   unchanged, apart from comments in its code.
5. Switch the workflow on (`gh workflow enable e2e-tests.yml`). Check that it runs once a day, and how
   long it takes.

**Automated tests** (Playwright: `npm run test:e2e` locally, and `e2e-tests.yml` every day)

- Every existing test passes as a signed-in user, apart from the one that needs working offline.
- Sign-in, through the sign-in page with the fake Cognito and API:
  - a tab without tokens, opened on a deep link (`/table`), goes to `/signin`, signs in, and
    reaches the deep link;
  - an account without access is shown that it has no access, with *Sign out*, and never loads the
    workspace;
  - the API unreachable: the connection message, with *Try again*;
  - a path that isn't a page of the app: "Page not found", with a link to `/`.
- Sign-out from the navigation bar: the browser goes to Cognito's sign-out, then back to the sign-in
  page, and opening the app again needs sign-in.
- Saved work is kept for the signed-in `sub`, and a second user (a second `sub`) doesn't see it.
- Uploading a PDF: the drawing is shown as being prepared, then its pages; a `failed` status shows
  its reason.

**Manual / sanity checks**

- The tests pass on a machine without `static/config.json` and without AWS credentials, apart from any
  known fault. A run in GitHub checks this, so it needs no other full local run.
- Compare the failures from step 1 with the result: each one is fixed, or listed in the pull
  request.
- In GitHub: *E2E tests* shows as active in the Actions settings; it runs on `main` once a day,
  and passes apart from any known fault; a pull request doesn't run it; the workflow has no AWS role
  or secrets; a failing run uploads the Playwright report.

---

## Stage 21: Store user data on the server

**Status: in progress** (2027-01-02). The code is finished and on dev. Only the manual / sanity checks
(step 4) are still to do. Done:

- **Step 1:** the data files' names and schemas are decided (AD-46 and AD-47).
- **Step 2:** the backend is deployed to dev (`take-off-backend` commit `a78cfc9`). `just check` passes.
- **Step 3:** the SPA's changes are merged to `main` and deployed to dev: pull requests #360 (storage formats)
  and #362 (saving on the server). The unit tests, type check and build pass in the pipeline, and the 338
  end-to-end tests in the 17 related files passed before the merge. Pull request #357 wasn't merged first,
  and is still open.
- **Step 4, integration tests:** they pass against dev. They were run after step 2, and the API hasn't
  changed since. One of them, for a crashed processing run, failed once because it didn't wait for the page
  images to be deleted; commit `7961650` fixes the test.
- **Step 5:** `architecture/data-design.md` and AD-43 describe the data files as they are now.

**Goal:** everything a user enters for a project (legend, counts, measurements, areas, annotations,
prices and the Quote) is saved on the server as the project's JSON data files, so it no longer
depends on the browser's copy (AP-1, AP-2, DA-4). Opening a project on another browser waits for
Stage 22's project list (decided 2026-12-28). The user's own data (price
lists, remembered prices, consumer unit component prices, item types and recently chosen catalogue items)
is also kept both on the server and in the browser (AD-46), so it is the same on any browser
the user signs in on.

**Before this stage:** Stages 17 to 19 are complete, and Stage 20's end-to-end tests and their workflow are
on the SPA's `main` (they are, since 2026-12-31). The rest of Stage 20 can carry on alongside, but SPA pull
request #357 should be merged before step 3, as it changes the workspace and the test helpers. Stage 11's API saves and returns a project's data files.
The SPA still uses one project at a time, and deletes it, with its data files, when its draft is
cleared or replaced (Stage 17); Stage 22 changes that. Claude has read and write access to the SPA
repository.

**SPA pull request #233** (price lists, remembered prices and component prices) stays open until this stage
is complete (decided 2027-01-01). So this stage and its schemas follow the SPA's `main`, and this stage makes
its own change to stop `/table` applying the price list on every load, which #233 also does. Afterwards
#233 must be brought up to date with `main`: its prices are then saved through the user's own files and
`quote`. The fields it adds can be optional ones, which the loose schemas allow. It also stops
reading component prices saved under the old keys, which by then are on the server.

**Where each kind of data is kept.** Each kind of data the SPA saves is kept in one of three ways:

- **Browser only:** never sent to the server; lost if the browser's data is cleared, and not on
  other devices.
- **Server and browser:** the server's copy is the real one, and the browser keeps a copy too: to
  show it quickly, to keep changes that haven't been saved yet, or for working offline later
  (Stage 26).
- **Server only:** read from the server each time; the browser holds it only in memory.

What the SPA keeps in the browser (checked against its `main` at commit `4be8312` on 2027-01-01), and where each is kept from this stage (decided 2027-01-01, AD-46):

| Data | Belongs to | Where it is kept |
| --- | --- | --- |
| Drawings (names, scales), legend items and categories, marks, measurements, areas, annotations (the draft and `takeoff_state_v2`) | A project | Server and browser |
| The Quote: cost rows, labour and material rates (`takeoff_table_v1`) | A project | Server and browser |
| Which drawing is active, the page shown, the mode, the selected item, zoom and other view settings | A browser tab | Browser only |
| The project's name | A project | On the server already, with the project: not in the `takeoff` file |
| Page images and specification text (`takeoff_images_db`) | A project | Browser only: copies of the server's files |
| Which project was open last | A browser | Browser only |
| Price lists; remembered prices | The user, across projects | Server and browser, in `price-lists` and `prices` |
| Which price list is in use | A project | Server and browser, as a project setting in the `quote` file |
| The default price list, used for new projects | The user, across projects | Server and browser, in `settings` |
| Whether remembering prices is on | The user, across projects | Server and browser, in `settings` |
| Consumer unit component prices | The user, across projects | Server and browser, in `prices` |
| Recently chosen catalogue items | The user, across projects | Server and browser, in `item-types` |
| The user's own item types | The user, across projects | Server and browser, in `item-types` |
| Imported supplier catalogues (read-only, `takeoff_catalogue_db`) | The browser | Browser only: no change for now |

Anything kept in the browser, either way, is still kept per user (Stage 10).

**How it works**

- **The files** (decided 2027-01-01, AD-47). A project has:
  - `takeoff`: the list of drawings, with their names and scales, and the ID of the drawing PDF;
  - `drawing-1` to `drawing-20`: one for each page of the PDF, by page number, with that drawing's legend
    items and categories, marks, measurements, areas, annotations and legend boxes. A drawing with no
    markup yet has no file;
  - `quote`: the Quote, for all the drawings, and the price list in use.

  A user has, outside any project:
  - `settings`: the default price list, and whether remembering prices is on;
  - `price-lists`: the price lists;
  - `prices`: remembered prices and consumer unit component prices;
  - `item-types`: the user's own item types, and recently chosen catalogue items.

  Their schemas are written, in `lambdas/api/schemas/project/` (with one, `drawing`, for all the drawings'
  files) and `lambdas/api/schemas/user/`, but the API doesn't use them until step 2, which also removes the
  two placeholder schemas beside those folders.
- **Several files in one answer** look like this, with a project's drawings in page order. A file that is only
  named has no `etag` or `content`:
  `{"files": [{"name": "drawing-1", "etag": "\"…\"", "content": {…}}, {"name": "drawing-2"}]}`
- **Sizes** (measured in step 1 with made-up projects in the SPA's own format; the owner's sample drawings have
  roughly 100 to 130 symbols to count on a sheet). A drawing's file is 49 KB with 130 marks, and 74 KB with
  300. `takeoff` is at most 4 KB, and `quote` is 9 KB for 1 sheet and 170 KB for 20. For a user with 40
  price lists of 150 items and 1,000 item types, `price-lists` is 692 KB, `item-types` 407 KB and `prices`
  152 KB. So every file is within AD-11's 1 MB limit, which stays. (With a project's markup in one file,
  20 sheets took 1.1 to 1.8 MB.)
- **Loading many files.** A project can have 22 files, and the API's throttling (AD-24) allows a burst of 10
  requests and then 2 a second, for all users together. So two new routes return several files in one
  answer, each with its name, ETag and contents: `GET /v1/projects/{id}/data` for a project, and
  `GET /v1/data` for the user. A Lambda's answer can be at most 6 MB, so once 4 MB of files are in the
  answer, the rest are only named, and the SPA gets each with its own `GET`.
- **Files that belong together.** Each file is saved on its own. `takeoff` is saved before the first save of
  any drawing's file, and each drawing's file holds its drawing's ID, so the SPA can tell if the two don't
  match.
- **The schemas are loose.** They are there to stop a fault in the SPA replacing good data with a broken
  file, and to record the format, not to check every detail. Each one checks:
  - that the main parts are there (`version`, and the main lists and objects);
  - their types, and the types of the fields the SPA can't work without, such as IDs and coordinates.

  Fields a schema doesn't name are allowed, at every level, so a small addition to the format isn't
  refused and needs no change to the API. Schemas don't check whether values make sense together, such as
  a mark whose legend item was deleted: the SPA must cope with that.
- **View settings stay out of the files.** Today the active drawing, page number, mode and selected item
  are saved with the markup. They move to a browser-only entry, so that switching drawing doesn't save
  the project or conflict with another tab. `takeoff` also holds the ID of the project's drawing
  PDF, which is now only in the draft, so a project can be opened without a draft.
- **Changes of format.** Each file has a `version` number. It goes up only for a change that older code
  can't read, not for a new optional field. The API accepts the current version and the one
  before, as a tab opened before a deploy still saves the old one. The API is always deployed first. The
  SPA converts an older file when it reads it, and asks the user to reload the page if a file is newer
  than it knows.
- **The user's own files** are `users/{sub}/data/{name}.json`, read and saved with `GET` and
  `PUT /v1/data/{name}`. They have the same checks as a project's data files: a schema, at most 1 MB, and the
  conflict check below. The SPA loads them after sign-in, before any page that uses item types is shown
  (from the browser copy if the API can't be reached), and saves each in the same way as a project's files.
  Deleting a project, *Clear Draft* and choosing a different PDF don't change them.
- **Which price list is in use** is a setting of the project, not of the user as now. The `quote` file
  holds the price list's ID; the list itself stays in `price-lists`. If the list has since been
  deleted, the project is treated as having none in use, and the rates already in its Quote don't change.
  *Clear Draft*, and choosing a different PDF, remove the setting with the Quote.
- **Opening `/table` no longer applies the price list again.** Today it does on every load, overwriting
  rates the user has edited, so opening a project would change its Quote. From this stage a list is applied
  to the whole table only when the user chooses it, and otherwise only to rows that have never had rates.
- **A Quote with no project.** `/table` can be used before anything is uploaded. Until a project is open, the
  Quote and its price list are kept only in the browser. The first project created takes them, and they
  are saved to the server then.
- **The default price list** is a setting of the user: the ID of the price list a new project starts with.
  - Whenever the user changes a project's price list, the default changes to the same one. That includes
    *Save as New List*, which puts the new list in use, and choosing no price list, which leaves no
    default.
  - A new project copies the default when it is created. Changing the default later doesn't change any
    other project.
  - Opening a project doesn't change the default. Nor do *Clear Draft* and choosing a different PDF, so
    the next project starts with the same price list.
  - Deleting the default price list leaves no default, and new projects start with none in use.
- **Saving.** The SPA saves a file a few seconds after the last change to it (it already saves to the
  browser after 2 seconds), and when the tab is hidden or closed. Saves stay well within the API's
  throttling (AD-24), only files that changed are sent, and a file is never sent while an earlier save of
  it is still running. The browser keeps the latest copy, marked as saved or not, with the ETag of the
  server's file it came from, so nothing is lost if a save fails.
- **Closing the tab.** Browsers refuse a `keepalive` request with more than about 64 KB in its body (in
  all such requests together), and a file can be up to 1 MB. So `keepalive` is used only for files that
  fit. A larger one is sent without it, and may not arrive; the browser's unsaved copy is then sent
  the next time the app is opened in that browser.
- **Signing out.** *Sign out* sends any unsaved changes first, while the user's tokens still work, and waits
  up to 5 seconds for them. If they can't be saved, the SPA says so, and the user chooses to sign out
  anyway or stay. The browser's unsaved copy is kept either way, and is sent the next time the same user
  opens the app in that browser.
- **When the session ends by itself** (the user must sign in again, or has lost access), nothing can be
  sent, as the API would refuse it. The latest changes are saved in the browser, as now
  (`session/unsaved-work.ts`), from `/table` and `/annotation` too, and marked as unsaved. They are sent
  after the next sign-in.
- **When a save fails.** The SPA shows that changes aren't saved yet, and tries again (every 30
  seconds, and when the connection returns). 413 (too large) and 400 (refused by the schema) aren't
  retried: they show an error, and the browser copy is kept. 503 (`project.json` is busy on a
  file's first save, or two saves reached S3 at once) is retried like any failed save. A
  refused account (403) is handled as in Stage 8.3.
- **Two tabs or computers.** Two places editing the same project could overwrite each other's work. So
  (AD-46) the API's `PUT` takes `If-Match` with the file's ETag, as `projects.json` does (AD-6), and
  answers 412 if the file has changed or is gone. The first save of a file sends `If-None-Match: *`
  instead, and gets 412 if the file exists, so two tabs can't both create it. A `PUT` with neither is
  refused with 428. Every save is also kept as an S3 version (AD-12).
- **After a 412** (decided 2027-01-01), the SPA reads the file again:
  - the same as what it sent: an earlier try was saved, but its answer was lost. It counts as saved;
  - no file (404): it is created again, unless the project is gone;
  - a project's file that differs: the SPA says the project was changed elsewhere, and saves nothing more
    to that file until the user chooses. It offers both *Use the other version*, which loads the
    server's, and *Keep this version*, which overwrites it. Reloading alone would lose the unsaved work.
    For a drawing's file, the message names the drawing, and the choice is for that drawing only;
  - one of the user's own files: the SPA applies its own unsaved changes to the new copy and
    saves again, without asking, because item types and recent choices are saved as the user works. So for
    these files the browser keeps the unsaved changes themselves (what was set or deleted), not only the
    result.
- **Data files no longer use `pending`** (decided 2027-01-01). Today `PUT` sets the file's entry in
  `project.json` to `pending` before writing and `ready` after (AD-43), so a save that stops part way blocks
  every later save of that file, and stops a project delete from finishing. The conditions above now deal
  with two saves at once, so for a project's data files `PUT` does this instead:
  1. if the file has no entry in `project.json`, adds one as `ready`, before writing the file. Later saves
     don't change `project.json`. A project that is deleted, or has no `project.json`, gives 404;
  2. writes the file, with its condition;
  3. reads `project.json` again. If the project is now deleted or gone, it deletes the file it wrote and
     answers 404.

  No file is missed: a project delete marks the project `deleted` before it deletes anything, so either the
  delete removes the new file, or step 3 finds the mark and removes it. An entry whose first save failed
  is harmless: reading the file gives 404, and deleting it does nothing. A data file's entry left `pending`
  from before this stage is treated as `ready`. PDFs, images, texts and status files still use `pending`.
  Accepted: if the Lambda stops between steps 2 and 3 while the project is being deleted, the file is left
  behind.
- **Opening a project** loads its files from the API. If the browser has unsaved changes (made while the
  API couldn't be reached, or as the tab closed), they are sent first, with the ETag their copy came from.
  If the server's file has changed since, this gives a 412, handled as above: neither version is
  dropped without asking.
- **Moving existing work.** The first time a project is opened after this stage, its markup and Quote
  from the browser are saved to the server, then used from there. Drafts
  saved before Stage 17 were moved to projects then.
- **Moving the user's existing data.** The first time a browser loads the user's own files after this
  stage, what it holds is added to the server's, as each browser may hold different data. This is done once
  per browser, so something deleted later doesn't come back. The rules (decided 2027-01-01):
  - price lists: keep them all (each has its own ID);
  - remembered prices, component prices, and whether remembering prices is on: where both have a value,
    keep the server's;
  - item types: names must be unique, but each browser gave its own ID to the same name. Keep the server's,
    and change the other ID to it in the browser's markup and recent choices before they are saved to
    the server;
  - recently chosen catalogue items: where both have the same item, add the counts and keep the later
    date.
- **The price list in use** in the browser becomes the setting of the project open at the time, when that
  project's Quote is moved. It also becomes the default price list, unless the server already has one.
- **Deleting a project** already deletes its data files (Stage 9), and the SPA removes its browser
  copy.
- ***Clear Draft*, and choosing a different PDF, also remove the Quote** (decided 2026-12-28), in the
  browser and on the server, so it can't be saved to the next project. Most of this is done already: each
  deletes the project on the server (Stage 17), which deletes its data files too, and then
  `clear-draft.ts` removes `takeoff_table_v1` from the browser. If the project can't be deleted, an error is
  shown and everything is kept. This stage adds that any save still waiting is cancelled first, one
  already running is waited for, and the browser's new copies are removed.

**What this doesn't do.** Another browser can't open the project until Stage 22. Working offline still
waits for Stage 26: the browser copy covers a short loss of connection, not working offline. Data that stays in the browser
isn't backed up.

**SPA changes** (in the SPA repository)

- A project data module: loads and saves the data files through the API client, with the browser
  copy, its ETag, the saved and unsaved state, retries, and what happens after a 412.
- Sign-out (`signOut` in `+layout.svelte`) saves to the server before `signOutOfSite` is called, and asks if
  that fails. `/table` and `/annotation` register with `onStorageClosing`, as the workspace does.
- The API client (`src/lib/auth/api.ts`) already retries 429 and 503, and gives a 412 as an `ApiError` with
  its status. Saves go through it.
- The workspace, `/table` and `/annotation`: read and write project data through it, not
  `localStorage` or the draft directly; show when changes aren't saved. So do `exportPdf.ts` and
  `shared-drawing-selection.ts`, which read `takeoff_state_v2`.
- View settings move out of the markup to a browser-only entry.
- A count mark's position is a `point` (`x` and `y`), not a `rect` whose width and height are always 0
  (decided 2027-01-01). `Mark` in `types.ts` changes, with the code that makes, draws, exports and counts
  marks. Marks already in the browser are converted when they are loaded, to the centre of their `rect`.
- `/table` no longer applies the price list on every load.
- A project can be opened with no draft in the browser, from `takeoff_current_project` and its data files.
- The markup, held in flat lists for all the drawings, is split by drawing when it is saved (by `drawingId`
  for legend items and categories, and by page number for the rest) and joined when it is loaded. In a
  drawing's file, its items have no `pageNumber` or `drawingId` of their own (decided 2027-01-01), so the file
  can't contradict itself: they are left out when it is saved, and added when it is loaded, from the file's
  name and its `drawingId`. The rest of the SPA's code still uses them.
- In the same way, a measurement's `pixelDistance` and an area's `pixelArea` are not in the file (decided
  2027-01-01). They are calculated from the points when it is loaded, with the same functions as when the
  line or area is drawn.
- Rates (`labour`, `material` and `rateOverride`) are numbers in `prices`, `price-lists` and `quote`, or
  `null` if none was entered (decided 2027-01-01). So are a Quote row's `materialMarkup` and a manual row's
  `qty`. `null` and 0 differ: a rate override of 0 makes the row free. The SPA holds them all as the text
  typed, so it converts them when it saves and loads these files, and when it moves the browser's existing
  data. Blank text, or text that isn't a number, becomes `null`. So `12.50` is shown as `12.5` after a reload,
  unless the input boxes are changed to show two decimal places.
- *Clear Draft*, and choosing a different PDF, cancel waiting saves and remove the new browser copies. The
  "Discard the existing draft?" prompt says that the Quote is deleted too.
- `price-lists.ts`, `price-memory.ts`, `componentPriceCatalogue.ts`, `suppliedItemTypes.ts` and
  `catalogueSelectionHistory.ts`: read and write the user's own files through the same module, with
  the browser copy, and move the browser's existing data to the server once.
- Which price list is in use is read and saved with the project's Quote instead of
  `takeoff_active_price_list_id`. Changing it also saves the default price list in `settings`, and a new project starts with the default.
- The end-to-end tests' fake server (Stage 20): stubs the data file routes, the user's
  own and the two that return several files included, kept in memory per test, with ETags, 412 and 428.
- `docs/requirements.md` (Saving, *Clear Draft*, and what is kept where) and `CLAUDE.md` (Persistence).

**Python files** (in `take-off-backend`)

- `lambdas/api/schemas/`: a schema for each data file, including the user's own, for each version accepted.
- The `jsonschema` library, added to the API Lambda's packages, as `load_schema` refuses any schema that
  asks for more than a JSON object. The schemas don't use `additionalProperties: false`. Time the check on a 1 MB file.
- `lambdas/api/data_files.py`: `If-Match`, `If-None-Match`, 412 and 428, passed to S3 as conditions of the
  write itself, so nothing can change between a check and the write. S3's 412, and its 404 for a file
  that is gone, give 412; its 409 (two writes at once) gives 503. `PUT` already returns the new `ETag`.
- `lambdas/api/data_files.py` and `lambdas/common/project_file.py`: a project's data files are saved without
  `pending`, as above, and a project delete treats a data file's old `pending` entry as `ready`. The
  processing and failure-handler Lambdas use `project_file.py` too, so they are deployed again.
- `lambdas/common/keys.py`: the keys of the user's own files.
- Any new kind of file in a project, other than a data file, is added to its `project.json` as `pending` before it is written
  and set to `ready` after (AD-43), and its writer handles `ProjectDeleted` (404), `ProjectBusy` and
  `ConflictingUpdate` (503). The user's own files are outside any project, so this doesn't apply
  to them.
- `GET` and `PUT` routes for the user's own files. The names allowed for them are separate from those for a
  project's files.
- The names `drawing-1` to `drawing-20`, all checked against the `drawing` schema; `drawing-0`, `drawing-01`
  and `drawing-21` are refused (400).
- `GET /v1/projects/{id}/data` and `GET /v1/data`, which read the files from S3 in parallel.

**AWS resources:** no new ones, but the API's CORS settings change (`infra/takeoff_infra/stacks/api.py`):
`if-match` and `if-none-match` are added to the allowed request headers, and `etag` is exposed. Without
them the browser blocks the saves and the SPA can't read the ETag, as the API is on another origin. The
user's own files are objects under `users/{sub}/`, which the API Lambda can already write.

In this order:

1. Before writing code:
   - Check the table above against the SPA's `main`. Done 2027-01-01.
   - Fix the data file names, their schemas and their versions, and measure the files. Done 2027-01-01
     (AD-47, which settles DN-11).
2. `take-off-backend`: the schemas, the conditional saves without `pending`, the user-level
   routes, the routes that return several files and the CORS settings; `just check`; commit and push; `just deploy dev`.
3. In the SPA repository, on a branch: the changes above and their tests, including the end-to-end
   tests. Run only the end-to-end tests related to the changes locally; to run the full suite, run the
   workflow by hand on the branch (Stage 20). Open a pull request, which runs `check`, and merge it when
   `check` and the end-to-end tests that were run pass. The push to `main` deploys the SPA to dev.
4. `just integration dev`, then the manual / sanity checks below.
5. In `theserver`: update `architecture/data-design.md` (the files, their versions, the routes and
   `project.json`) and AD-43 (data files don't use `pending`).

**Automated tests**

- Unit (`take-off-backend`): each schema accepts a real file from the SPA, and one with extra fields, and
  refuses one with a main part missing or of the wrong type;
  `If-Match` with an old ETag, or for a missing file, gives 412, as does `If-None-Match: *` for a file that
  exists; neither header gives 428; after a 412 or an S3 error the next save works and the project can be
  deleted; only a file's first save changes `project.json`; a project deleted before, during or just after a save
  leaves no file behind, and the save gives 404; an old `pending` entry of a data file blocks neither a
  save nor a delete; other files still use `pending`; the previous version of each file is accepted; only page
  numbers 1 to 20 are accepted in a drawing's file name; the routes that return several files give each one's
  ETag, and only name those past 4 MB.
- Infrastructure: the API's CORS settings allow `if-match` and `if-none-match`, and expose `etag`.
- Integration: save and reload each data file for a project; a stale `If-Match` gives 412, and
  the next save with the new ETag works; a preflight from the site's origin allows the new headers; the
  second test user can't read or write them (as Stage 11). The user's own files are
  saved and reloaded, one by one and together, and the second test user gets their own, not the first user's. Stage 11's tests send
  the new headers.
- SPA unit tests: changes are saved after the delay and when the tab is hidden; only changed files are sent; a
  failed save keeps the browser copy, shows "not saved" and retries; 413 and 400 aren't retried; a 412 whose
  file is the same as was sent counts as saved, and any other offers both versions; opening a project sends
  unsaved changes first, and asks if the server's file has changed since; `keepalive` is used only for files
  that fit; switching drawing, page or mode saves nothing to the server; loading `/table` doesn't change
  edited rates; a Quote made with no project is saved to the first project created; an older file is
  converted, and a newer one asks for a reload; signing out sends unsaved changes first, and asks if they
  can't be saved in time; when the session ends, each page's latest changes are kept in the browser as
  unsaved, and sent after the next sign-in; existing browser work is moved to the server once; *Clear Draft*,
  and choosing a different PDF, remove the Quote and cancel a waiting save, and keep everything if the project
  can't be deleted; they leave the user's own data alone; a browser's existing user data is added to the
  server's once, and an item type with the same name as one on the server takes the server's ID wherever it is
  used; the price list in use is saved with the project, and a deleted list counts as none; changing it, to
  none too, changes the default, but not other projects; opening a project doesn't change the default; a new
  project starts with the default, or none if that was deleted; a 412 on one of the user's own files keeps
  both changes; marking up one drawing saves only that drawing's file; markup split by drawing and joined
  again is unchanged, though the files have no `pageNumber`, `drawingId`, `pixelDistance` or `pixelArea` on
  their items; a mark saved with a `rect` gets its `point`; rates, markups and quantities are saved as
  numbers, with a blank one as `null` and a 0 kept as 0; a conflict on one drawing leaves the others alone.
- End-to-end: with the browser's copy of the markup and Quote removed, reloading the project shows them
  from the server; after *Clear Draft*, or choosing a different PDF, the new project starts with an empty Quote; a failed save
  shows "not saved", and the change is saved when the API answers again; a change made just before *Sign out*
  is on the server; with the browser's copy removed, the
  user's own data is loaded from the server, and the project's price list is still in use; after *Clear Draft*, the new project
  starts with the same price list.

**Manual / sanity checks**

- Save a price list, a remembered price and a component price, turn off remembering prices, add an item
  with a new name and choose a catalogue item, then sign in on another browser: all are there. They
  are still there after *Clear Draft*.
- Choose a price list, then *Clear Draft* and upload a drawing: the new project has that price list in use.
- Mark up a drawing and fill in the Quote: both are in the project's data files in S3,
  with a file for each drawing marked up. *Clear Draft*
  removes them, and the next project's Quote is empty. The same goes for choosing a different PDF.
- Make changes, stop the connection (developer tools, offline), make more, reconnect: they are saved
  without anything lost.
- Edit the same drawing in two tabs: the second save is refused, and the tab offers both versions. Edit
  different drawings in two tabs: both are saved.
- Make a change to a large project and close the tab at once: after opening the app again in that browser,
  the change is there and is saved.
- Make a change and sign out at once: it is in the project's data file in S3. Do it again with the connection
  stopped: the SPA warns that the change isn't saved.
- Edit a rate filled in by a price list, then reload `/table`: the edited rate is kept.
- In S3, the project's data files match `data-design.md`, and earlier saves are kept as versions.
- The SPA's existing features still work for a signed-in user (the list in Stage 7's checks, apart
  from working offline, which waits for Stage 26).

---

## Stage 22: Several projects in the SPA

**Status: not started.** Moved out of Stage 17 on 2026-12-22, to keep that stage's changes to the SPA
small, and after Stage 21 on 2026-12-28.

**Goal:** a user can keep several projects, each with its own drawing, markup and Quote, and open any
of them.

**Before this stage:** Stages 17 to 21 are complete: the SPA uploads drawings and specifications to
one project at a time, saves the project's markup and Quote on the server, and deletes that project
when its draft is cleared or replaced.

**How it works after this stage**

- **A project list** (`GET /v1/projects`) lets the user open one of their projects. The workspace shows
  which is open, and the last one opened is remembered per user, through the storage module. If it no
  longer exists (404), it is forgotten and the list is shown.
- **Other browsers** (decided 2026-12-28): the list shows the user's projects on any browser they sign in
  on, and opening one loads its images, markup and Quote from the server.
- **Uploading a drawing** creates a new project, and leaves the others alone, unless the open project has no
  drawing yet: then it goes into that one (Stage 19). A specification goes into the open project,
  replacing any it has, or a new one if none is open. So the "Discard the
  existing draft?" prompt goes. Choosing the same drawing again also creates a new project.
- **Clear Draft**, in the workspace and on the specification page (decided 2026-12-22 and 2026-12-28), deletes the open project's markup and its Quote,
  both in the browser and on the server, and closes the project. The project, its
  name, its PDFs (its specification too) and its images stay on the server, so opening it again, on any browser, shows
  the drawing with no markup and an empty Quote.
  - The server's copy is cleared first, by saving empty `takeoff`, `quote` and drawings'
    files (Stage 21), up to 22 of them. Step 1 decides whether to do this with the existing `PUT`, which the
    API's throttling makes slow, or to add a route that clears them all. If that fails, an error is shown and the browser's copy is kept.
    Any save still waiting is cancelled first. Earlier saves stay as S3 versions (AD-12).
- **Drafts** are keyed by project ID instead of the file's name, size and date.
- **The other saved state.** Three `localStorage` entries hold one copy per user, so one project's work
  could be shown in another. They change with the drafts:
  - `takeoff_state_v2` (the open project's markup, also read by `/table` and `/annotation`) stays a
    single copy, labelled with its project's ID, and is ignored if that isn't the open project. The
    open project's draft is saved before another project is opened. One copy per project would fill
    `localStorage` (about 5 MB for the site), because markup saved before
    Stage 18 holds each legend symbol as a PNG;
  - `takeoff_table_v1` (the Quote) is kept per project, like its data file on the server
    (Stage 21);
  - `takeoff_current_doc` is replaced by `takeoff_current_project` (Stage 19), which holds the open project.
  - `/table` keeps saving to the project it opened with, even if another tab opens a different one.
  - Price lists, price memory, component prices, item types and recently chosen catalogue items stay per user. Which price list is in use is kept per project,
    in its Quote, and a new project starts with the user's default price list (Stage 21).
- **The cache of images and text** (AD-13) keeps several projects' page images, and each one's specification
  text (one text in all until this stage). A text is removed when its specification is replaced. The
  cache is no longer emptied when a project is
  created. The oldest entries are removed if the browser runs short of space, and a project's entries
  when it is deleted. Legend symbols aren't in it: they are cut from the drawn page (Stage 18), and the
  copies in memory are kept by project and drawing.
- **The drawn pages kept in memory** (AD-44) are kept by project, so one project's page can't be shown
  in another. Now they are all freed when the drawing is cleared or replaced; step 1 decides whether
  to free them when another project is opened, or leave that to the 500 MB limit.
- **Existing work:** the draft, Quote and images of the project open before this stage are kept, under
  its project ID.

**Decisions for step 1** (record them in this stage before writing code):

- **Deleting a project.** *Clear Draft* no longer does it, so without an option in the project list a
  user couldn't delete a project at all. Recommended: add one, which asks first, because it deletes the
  markup and Quote from the server too, and also removes the project's draft, Quote and cached images.
- **Persistent storage** (left open by Stage 13): whether to call `navigator.storage.persist()`.
  Recommended: no. Images can be downloaded again, and the markup is saved on
  the server (Stage 21).

**Python files:** none. **AWS resources:** none.

The order of work, tests and checks are still to be written, before the stage starts. They must cover:
two projects each showing only their own markup and Quote, in the workspace, `/table` and
`/annotation`; a change made just before switching project still being there on switching back; and
each project's legend items showing their own symbols after switching between projects; a project marked up in one browser
opening in a second with its markup and Quote; and a project cleared with *Clear Draft* opening with
neither, in both browsers. The end-to-end tests and their fake server (Stage 20) must be updated for the
project list, the new *Clear Draft* and the removed "Discard the existing draft?" prompt.

---

## Stage 23: Monitoring, limits and tuning

**Goal:** alarms report when something goes wrong, and limits stop the environments in the shared
AWS account affecting each other (AD-14).

**Python files**

- `infra/takeoff_infra/stacks/monitoring.py`: SNS alarm topic with an email subscription; alarms
  for API 5xx rate, Lambda errors and throttles, processing Lambda duration close to 80 seconds (when
  it stops, Stage 14), total time from upload to status over 2 minutes for a drawing (NF-4) or 1 minute for a specification (NF-7; a metric filter on the
  processing Lambda's log), messages in the failure queue's DLQ; a daily check (a scheduled Lambda
  or a metric) for `project.json` entries left `pending` (AD-43), which block later writes of that
  file and keep a deleted project's `project.json` (decide then whether to expire them); log
  retention on every log group (for example 30 days in dev and test, 1 year in prod); reserved
  concurrency for dev and test Lambdas so they can't use up prod's capacity; an AWS Budgets alert.
- `infra/takeoff_infra/stacks/api.py`: review the API throttling limits (AD-24) against the
  expected prod load before prod opens to users, and set them per environment if prod
  needs more.
- **The sign-in Lambda (Stage 6).** It catches its own errors so that sign-in continues, so its
  Lambda errors alarm misses them: add a metric filter and alarm on its logged errors. An alarm on
  its duration warns before Cognito's 5-second limit. Any reserved concurrency must leave it enough
  (DN-14), because a throttled trigger fails sign-in.
- **Sign-up abuse (review before prod opens, from Stage 4).** Self sign-up is open, and
  Cognito's default sender allows about 50 emails a day for the whole account (AD-27), so a
  person or bot repeatedly signing up on any environment's login page could use up the
  allowance and block sign-ups and password resets in every environment. SES (Stage 25) raises
  the limit but doesn't stop the abuse. Decide whether prod needs AWS WAF on the User Pool
  (rate-based rules, regional, extra cost and `wafv2` permissions in `Takeoff-cf-exec`) or the
  Plus feature plan's threat protection (AD-26), and record the decision.
- `scripts/dev/power_tune.py`: runs AWS Lambda Power Tuning against the processing Lambda
  using the fixture PDFs and `composite-20-slowest-pages.pdf`, and prints the recommended memory
  size (P-4). The memory and the number of pages rendered at once (`PAGES_AT_ONCE`, Stage 14.1) are
  tuned together: for each N tried (for example 2, 3 and 4), Power Tuning finds the cheapest memory
  that keeps the composite PDF within the 80 seconds of run time, with a margin.
  Review the processing Lambda's waits for a `pending` entry (`PENDING_ATTEMPTS` and
  `PENDING_WAIT_SECONDS`) with the same runs. The Power Tuning state machine is deployed by CDK in
  a dev-only stack, so its roles follow AD-17 (named `Takeoff-*`, with `Takeoff-boundary`). Add
  Step Functions to `Takeoff-cf-exec` and `Takeoff-boundary` first.

**AWS resources**

- SNS topic and subscription, CloudWatch alarms, log retention settings, reserved concurrency
  (dev and test), budget alert. Power Tuning state machine (temporary, dev only).

**Automated tests**

- Infra: every log group has a retention period; every Lambda has an errors alarm; dev and
  test Lambdas have reserved concurrency, prod's do not.
- Integration (`tests/integration/test_monitoring.py`):
  - All expected alarms exist and are in `OK` or `INSUFFICIENT_DATA`.
  - `set_alarm_state` on one alarm to `ALARM` delivers a message to the SNS topic (checked
    via a test SQS subscription created and removed by the test).

**Manual / sanity checks**

- Confirm the alarm email subscription.
- Run `just power-tune`, update the memory settings (and `PAGES_AT_ONCE`), and record the result
  in `decisions.md` (confirms P-4).

---

## Stage 24: test and prod environments

**Goal:** the test and prod environments are set up alongside dev, each separate from the others
(NF-5).

**Python files**

- `tests/smoke/test_prod_smoke.py`: non-destructive checks only: `/signin` returns 200, and the
  site and a deep link return 403 with the sign-in page without cookies (Stage 8.3); the API returns 401 without a token; the managed login page and JWKS respond; all
  alarms are not in `ALARM`; and `takeoff-devops` is refused `ListUsers` and
  `AdminCreateUser` on the real prod User Pool (the Stage 4 deny on pools tagged
  `takeoff:env=prod`; both calls are refused, so nothing is read or changed).
- **SPA deployment to test and prod (Stage 7, DN-27).** The plan assumes that the pipeline may deploy
  to test, and that **prod is released by hand**. Anyone who can push to the SPA's `main` could use a
  prod role (AD-36), so there isn't one.
  - test: `Takeoff-site-deploy-test` in `infra/takeoff_infra/access.py`, limited to test, with its trust
    policy file. The administrator creates the `TakeoffSiteDeploy-test` role and attaches it. The SPA's
    workflow gets a `deploy-test` job, run by hand on `main`, which deploys a build already deployed to
    dev. Stage 7's infra, integration and pipeline tests cover both roles, and each is refused the
    other environments' buckets.
  - prod: download the build that was tested in test (`gh run download`), then
    `just upload-site prod <build dir>`, with its typed confirmation and the owner's own credentials.
    `upload_site.py --ambient-credentials` stays refused for prod.
- **Sign-ups in prod before launch (from Stage 8).** The SPA has a working sign-in and sign-up, so
  deploying it to prod lets anyone who finds the URL create a prod account before launch. Decide
  whether to accept this until Stage 25, deleting any unexpected accounts before launch, or to deploy
  the SPA to prod only for the checks. Either way, Stage 6 means such accounts can't use the API
  unless their address is approved in prod.
- **Authorised users (Stage 6).** After each environment's first deploy, approve its users: test's
  with `just allow-user test <email>`; prod's by the administrator, with
  `just allow-user prod <email> <administrator profile>`, including the people who do the manual
  checks below. The smoke tests also check that `takeoff-devops` is refused `GetItem` on prod's
  users table.
- `tests/integration/test_environment_isolation.py`: compares the stack outputs of all
  environments and checks that no bucket, table, User Pool, API or Lambda is shared, and that each
  Lambda role cannot reach another environment's bucket (IAM policy simulator). It also checks that
  an access token from test's User Pool gets 401 from dev's API, and the other way round (Stage 5
  couldn't, with only dev deployed).
- `scripts/dev/smoke_test.py`: runs the right suite for an environment (integration for dev and
  test, smoke for prod).
- `infra/takeoff_infra/config.py`: final settings for test and prod (retain policies, no test
  client in prod). Custom domains and SES email come in Stage 25.
- **`project.json`** (AD-43): projects in test and prod are created with one, and with its two
  lists of PDFs (Stage 19), so no migration is needed there.
- **Temporary draft migration:** before the SPA is released to test or prod,
  `src/lib/projects/migrate-dev-drafts.ts` and its call have been removed (Stage 17's follow-up).

**AWS resources**

- Every stack from Stages 1–23 deployed as `Takeoff-test-*` and `Takeoff-prod-*`, using
  `scripts/dev/deploy.py` (prod asks for confirmation).
- Google and Facebook set-up for test and prod, following Stages 4.1 and 4.2 with each
  environment's own domain prefix (`pf-takeoff-test`, `pf-takeoff-prod`) and the AD-29 split:
  test gets an OAuth client in `Take-off non-prod` and its own Facebook test app; prod gets the
  `Take-off` Google project (*In production*) and the `Take-off` Facebook app (Live). Store the
  values with `just set-idp-secrets <env> <provider>`, commit the version IDs, then deploy.
- The site's signing key for test and prod (Stage 8.2): `just set-site-key <env>` before each
  environment's first deploy (prod with its typed confirmation), and commit `infra/site_keys/<env>.pem`.
- No SES yet: until Stage 25, prod uses Cognito's default email sender, which has a low daily
  limit. Don't open prod to users before Stage 25 is done.

**Automated tests**

- Run the full integration suite against **test**.
- Run the smoke suite against **prod**.
- Run `test_environment_isolation.py`.
- Run `tests/integration/test_residency.py` (all environments): every `Takeoff-*` stack is in
  `eu-west-2`; every log group, bucket, table, queue and User Pool is in `eu-west-2`.
- Infra: prod buckets and User Pool have `RETAIN` removal policies; prod has no test app client.

**Manual / sanity checks**

- In prod, sign in with each method (email, Google, Facebook), create a project, upload a
  PDF, see the images, save and reload JSON data, delete the project. Then delete the account.
- Check that the prod buckets and User Pool have deletion protection or `RETAIN` in the console.

---

## Stage 25: Custom domain

**Goal:** prod's site and sign-in pages use the project's own domain, and test uses a separate
non-production domain, so every setting is tried there first (DN-4). dev keeps the default domains.

Open prod to users **after** this stage, not after Stage 24. The site's origin changes here,
and browsers keep sign-in state and the SVG cache (AD-13) per origin, so users who started on
the `cloudfront.net` domain would lose both and would have to update their bookmarks.

**Domain pattern**

Two registrable domains, each in its own Route 53 hosted zone: the **prod domain** (written
`<domain>` below) and a separate **non-production domain** (`<nonprod-domain>`, for example
the prod name with a `-nonprod` suffix, under a cheap TLD).

| Environment | SPA | Sign-in (Cognito managed login) | API |
| --- | --- | --- | --- |
| prod | `https://<domain>` | `https://auth.<domain>` | `execute-api` default URL |
| test | `https://test.<nonprod-domain>` | `https://auth.test.<nonprod-domain>` | `execute-api` default URL |
| dev | CloudFront default domain | Cognito prefix domain `pf-takeoff-dev` | `execute-api` default URL |

If `<domain>` already hosts another site (for example a company site), use `app.<domain>`
for the SPA instead. `<domain>` must then still have an `A` record, because Cognito requires
the parent of a custom domain to resolve.

Why dev and test don't use subdomains of the prod domain:

- **Cookies and same-site rules.** A page on `dev.<domain>` can set cookies for `<domain>`
  that prod then reads (cookie tossing), and browsers treat all subdomains as the same site
  for `SameSite` cookies. A separate registrable domain removes that path from a less-reviewed
  dev or test build to prod.
- **Allow-lists.** CORS origins, Cognito callback URLs and a future Content Security Policy are
  exact host lists. With one domain, a suffix match such as `*.<domain>` would silently
  include dev and test.
- **Separate DNS.** Each hosted zone holds only one kind of environment, so a mistake in test's
  DNS records can't change prod's. (`Takeoff-cf-exec` is shared by all environments (AD-16),
  so IAM can't keep test out of the prod zone; the infra tests below check it instead.)
- **Brand and search.** Test builds aren't published under the prod brand, and the non-prod
  domain can be kept out of search engines as a whole (`robots.txt`).

dev stays on the default domains: dev stacks are torn down and rebuilt often, and the default
domains need no certificates or DNS. dev can be moved to `dev.<nonprod-domain>` later by
setting its domain settings in `config.py`; no other code changes.

What is deliberately left out, to keep the stage simple (AD-22):

- **No API custom domain.** The SPA reads the API origin from `config.json`, so users never see
  it, and CORS depends on the site's origin, not the API's. An `api.<domain>` host (a
  regional API Gateway custom domain with an `eu-west-2` certificate) can be added later
  without users noticing.
- **No `www` host and no redirects at the edge.** Redirecting `www.<domain>` or the
  `dxxxx.cloudfront.net` domain needs a CloudFront Function, which is code running at edge
  locations (AD-22 allows none). The default `cloudfront.net` domain still serves the SPA, but
  sign-in fails there, because Cognito's callback URLs and the API's CORS origins list only the
  custom domain.

  **Possible later addition (after Stage 25):** a CloudFront Function on the distribution's
  viewer requests could return a 301 from `www.<domain>` and from the `cloudfront.net` address
  to the SPA host, keeping the path and query string. It would be about 15 lines of
  JavaScript, deployed with the `Site` stack from `eu-west-2` (no `us-east-1` bootstrap, no
  IAM role, covered by the existing `cloudfront:*` permission), with no `console.log`, so it
  writes no logs (function logs go to CloudWatch Logs in `us-east-1`). `www` would also need
  adding to the prod certificate, the CloudFront aliases and DNS. AD-22 and NF-6 would first
  have to allow redirect-only CloudFront Functions.

How each host is served:

- **SPA:** an alternate domain name on the existing CloudFront distribution, with an ACM
  certificate in `us-east-1` (CloudFront accepts no other region) and the `TLSv1.2_2021`
  security policy.
- **Sign-in:** a Cognito managed-login custom domain with a certificate in `us-east-1`. Cognito
  serves it through CloudFront, which AD-22 allows (access through edge locations; the User
  Pool and its data stay in `eu-west-2`). Google and Facebook redirect to
  `https://auth.<domain>/oauth2/idpresponse`.
- **DNS:** alias `A` and `AAAA` records for each host. `CAA` records allow only Amazon
  (`amazon.com`) to issue certificates for either domain.
- **Email (AD-27):** an Amazon SES domain identity for `<domain>` in `eu-west-2`, with DKIM,
  a custom MAIL FROM domain (SPF) and DMARC records, used as Cognito's sender
  (`no-reply@<domain>`) in prod. Test uses `<nonprod-domain>` the same way, so the email
  set-up is tried before prod. **Request SES production access for `eu-west-2` well before this stage**
  (AD-27). AWS takes time to approve it, so if it isn't requested well in advance, using the custom domain
  for emails could be delayed. Until it is granted, SES sends only to verified addresses, so test and prod
  keep Cognito's default sender. The site and sign-in domains don't depend on it and can go ahead, but
  this stage isn't done, and prod doesn't open to users, until the email works.

**Where each resource is managed**

- **Account-wide, rarely changed (new `Takeoff-domain` stack):** both hosted zones (`RETAIN`;
  deleting a zone would take the site offline and lose its delegation), the `CAA` records, and
  the `us-east-1` certificates (one per environment, covering its SPA and sign-in hosts,
  validated by DNS). Certificates are configuration, not storage or compute, so AD-22 allows
  them in `us-east-1`. Like `Takeoff-access`, the stack uses `LegacyStackSynthesizer` and is
  deployed by `takeoff-admin` with its own credentials, so `us-east-1` needs **no CDK
  bootstrap** (no CDK roles or asset bucket outside the UK), and `takeoff-devops` stays limited
  to `eu-west-2`. The stack is in `us-east-1` because its certificates must be.
- **Per environment (existing stacks, `eu-west-2`):** the CloudFront alternate domain (`Site`),
  the Cognito custom domain and the SES identity (`Auth`), and each environment's DNS records.

**Python files**

- `infra/domain_app.py` and `infra/takeoff_infra/domain.py`: the `Takeoff-domain` stack, as
  described above. Outputs the hosted zone IDs and each certificate's ARN.
- `infra/takeoff_infra/config.py`: an optional `DomainConfig` per environment (hosted zone
  name and ID, SPA and sign-in hosts, and the `us-east-1` certificate ARN, copied from the
  `Takeoff-domain` outputs after its first deploy). Set for prod and test, `None` for dev.
  With a domain set, the site origin used for CORS and Cognito callback URLs is the custom SPA
  host only.
- `infra/takeoff_infra/stacks/site.py` and `auth.py`: the per-environment resources above,
  created only when the environment has a `DomainConfig`.
- `infra/takeoff_infra/access.py`: `Takeoff-cf-exec` gets:
  - `cognito-idp` user pool domain actions;
  - `ses` identity actions (in `eu-west-2` only);
  - `route53:ChangeResourceRecordSets` on the two hosted zones, limited to `A`, `AAAA`,
    `CNAME` and `TXT` records (no `NS`, `SOA` or `CAA` changes, and no zone creation or
    deletion), plus `route53:GetChange`, `route53:GetHostedZone` and
    `route53:ListResourceRecordSets`.

  Route 53 is a global service, so these are named exceptions, like CloudFront.
  `Takeoff-devops-scripts` gets `ses:GetEmailIdentity` for the SES integration test.
- `infra/policies/TakeoffAppPlatform.json`: the administrator adds the `Takeoff-domain` stack
  in `us-east-1`, ACM certificate actions in `us-east-1` only, and Route 53 hosted zone
  creation, reading, tagging and record changes. It gets no zone deletion and no domain
  registration (`route53domains:*`).
- `scripts/dev/deploy.py`: a `domain` command, run by `takeoff-admin` after the same typed
  confirmation as `access`. Plus a `just deploy-domain` recipe.
- `tests/integration/test_domain.py` and additions to `tests/smoke/test_prod_smoke.py`.

**AWS resources**

- **Administrator, by hand (before the first deploy):** register both domains, with Route 53
  Domains or another registrar. Add the `Takeoff-domain` permissions to `TakeoffAppPlatform`.
  If the registrar isn't Route 53, set the domains' name servers to the hosted zones' name
  servers after step 1 below.
- **In this order:**
  1. `takeoff-admin`: `just deploy-access` (the new `Takeoff-cf-exec` permissions), then
     `just deploy-domain`. CloudFormation waits until DNS validation issues the
     certificates; this only finishes once the name servers point to the hosted zones.
  2. Copy the zone IDs and certificate ARNs into `config.py`.
  3. `just deploy test`, `just integration test`; then `just deploy prod`, `just smoke prod`. (Each test run
     follows step 4 for that environment.)
  4. Deploy the SPA again to test and to prod (as in Stage 24), after each `just deploy`, so
     `config.json` gets the new `loginDomain`. Sign-in doesn't work in between. Decide whether prod
     should still send `noindex`.
  5. Update the Google and Facebook apps (test and prod) with the new redirect URL and, for
     Facebook, the app domain.
- **Cost:** about $0.50 a month per hosted zone, plus each domain's yearly registration. ACM
  public certificates are free.

**Automated tests**

- Infra:
  - prod and test have a `DomainConfig` and dev has none;
  - no host in test (or dev) is in the prod domain, and no prod host is in the non-prod
    domain;
  - CloudFront aliases match the configured SPA host, with the `us-east-1` certificate and
    `TLSv1.2_2021`;
  - no stack has a CloudFront Function or Lambda@Edge function (AD-22);
  - Cognito callback and sign-out URLs and CORS origins list only the custom SPA host (plus
    `localhost` in dev);
  - the hosted zones are `RETAIN`;
  - `Takeoff-cf-exec` can't change `NS`, `SOA` or `CAA` records or delete a zone.
  - The UK-residency guardrail allows `us-east-1` only in ACM certificate ARNs, and only in the
    `Takeoff-domain` stack and the CloudFront and Cognito domain settings that use them.
- Integration (`tests/integration/test_domain.py`, against test) and smoke (prod):
  - The SPA host returns 200 over HTTPS with a certificate valid for that host; `http://`
    redirects to `https://`; a deep link returns the SPA.
  - The sign-in host's managed login page returns 200, and
    `/oauth2/authorize?identity_provider=Google…` redirects to Google with the custom
    domain's `idpresponse` URL.
  - A CORS preflight to the API from the custom SPA origin succeeds; one from the
    `cloudfront.net` origin gets no `Access-Control-Allow-Origin` header.
  - Every certificate is valid for more than 30 days (catches a renewal that is stuck because
    a validation record was removed).
  - The `CAA` records exist (`dnspython`, added as a dev dependency).
  - The SES identity is verified with DKIM `SUCCESS`.
  - `tests/integration/test_residency.py` accepts `Takeoff-domain` in `us-east-1`, and no
    other stack outside `eu-west-2`.

**Manual / sanity checks**

- In a browser, on the prod domain: sign in with each method (email, Google, Facebook), open a
  project, sign out.
- A sign-up or password-reset email arrives from `no-reply@<domain>`, and its headers show DKIM,
  SPF and DMARC passing.
- An SSL Labs test of the SPA and sign-in hosts grades A or better.

---

## Stage 26: Enable SPA offline use

**Goal:** a user can go on working in the SPA without a network connection.

**Starting point.** Until Stage 8 the SPA worked offline: its service worker keeps every file of the
site, and everything the user does is saved in the browser. Stage 8 ended that (AD-38). Before the SPA
shows the app, it needs four things, and each needs the network:

1. **The settings.** `/config.json` is loaded first, and without it the SPA shows the error page. The
   service worker never stores it, and it is uploaded with `no-cache`, so offline the request fails.
   This alone stops every offline start: a reload, a new tab or the installed app.
2. **Tokens.** They are kept in `sessionStorage`, which a new tab or a restarted browser doesn't
   have. Signing in again needs Cognito's login pages.
3. **The route guard.** It lets the user in only after `GET /v1/projects` returns 200. Offline it gets
   no response, and shows a connection error.
4. **Token refresh.** Access tokens last an hour, and refreshing needs Cognito's token endpoint. When
   a refresh fails, the user is sent to sign in. So a user who loses the network in a tab that is
   already open can work on for up to an hour, then is taken out of the app, although their work
   needs no server.

From Stage 8.3 the site's files also need signed cookies (AD-39), which last an hour and need the
network to renew. Offline, the app's files can come only from the service worker's cache, so this
stage must keep them there and must not depend on the cookies.

**What this stage does:**

- The `sub` of the last user to sign in is stored in browser storage.
- While offline, the user can work on the projects saved in browser storage by the last user
  to sign in.
- When the network connection comes back, the user is given the option to sign in.
- The end-to-end test *App loads and is usable when offline*, removed in Stage 20, is restored in the
  SPA's `tests/e2e/14-offline.test.ts`, with a definition in `docs/end-to-end-tests.md`. It opens the app
  once online, goes offline, opens it again, and checks that the workspace is shown and usable. The old
  version is in the SPA's git history, before pull request #352. It needs the service worker, which the
  tests block by default.

Detailed steps are still to be written.

---
## Decisions still needed

Each decision must be made before the stage shown. Where the plan already assumes an answer,
the assumption is given; confirm it, or change the plan. When a decision is made, record it in
[`architecture/decisions.md`](architecture/decisions.md) and remove it here.

| # | Decision | Needed by | Current assumption / options | Notes |
| --- | --- | --- | --- | --- |
| DN-4 | **Domain names**: the prod domain, and a separate non-production domain for test (and later, if wanted, dev) | Stage 25 (register both before it starts) | Stages 1–24 use the CloudFront and Cognito default domains; Stage 25 adds `<domain>` for prod and `<nonprod-domain>` for test, as in its domain pattern. | Affects CORS origins, Cognito callback URLs, Google/Facebook redirect URLs, and SES (AD-27). Prod should open to users only after Stage 25, because the site origin changes. |
| DN-10 | **Project name rules** and **maximum projects per user** | Stage 9 | 1–100 characters, any printable characters; no project limit. | A limit keeps `projects.json` small and fast to rewrite. |
| DN-13 | **Lambda memory sizes** (P-4) | Stage 23 | 3,008 MB processing, rendering 2 pages at once (Stage 14.1; 2 GB until then), to become 6 GB and 3 pages at once when the account's Lambda memory quota (3,008 MB for now) is raised, 512 MB API, 256 MB failure handler, 3,008 MB legend scan (Stage 18; 1,769 MB was tried, and was about 45% slower for about 14% less cost). | Set from Power Tuning results; for the processing Lambda, the memory and the number of pages at once are tuned together. |
| DN-14 | **Reserved concurrency** for dev and test | Stage 23 | e.g. 10 per Lambda in dev and test. | Protects prod in the shared account (AD-14). Too low a value makes integration tests slow or flaky. |
| DN-15 | **Cost targets**, **budget alert amount** and **alarm recipients** | Stage 23 | None yet. | Cost targets are an open question in the requirements. |
| DN-16 | **Log retention** periods | Stage 1 (review in Stage 23) | 30 days in dev and test, 1 year in prod; applied to the API log groups from Stage 1. | May be driven by compliance needs (DN-18). |
| DN-17 | **Availability targets, backup and retention** beyond 30-day S3 versioning and the users table's point-in-time recovery | Stage 24 | 30-day S3 versioning, and point-in-time recovery of the users table (Stage 6; up to 35 days, the default); no cross-region copy; no Cognito backup. | Cognito user pools can't be restored from a backup, so losing the prod pool means users must sign up again. `RETAIN` and deletion protection lower that risk. |
| DN-18 | **Compliance**: GDPR data export, account deletion, privacy notice | Before prod launch | Not built. | Account deletion would delete the Cognito user, everything under `users/{sub}/`, the user's records in the users table and any approval of their address (Stage 6). That's a new API route and stage. |
| DN-19 | **Release process for the server side**: manual `just deploy` or a CI/CD pipeline, and how changes are promoted dev → test → prod. (The SPA has a pipeline from Stage 7; see DN-27.) | Stage 24 | Manual deploys from a developer machine. | A pipeline would run the infra and unit tests on every change and the integration suite before promotion. It would need far wider AWS permissions than the SPA's. |
| DN-24 | **Prod access at launch**: invitation-only or open to anyone who signs up | Before prod launch | Invitation-only, with users approved by the administrator (Stage 6). | If many people are added, or by people without AWS access, an admin page would replace the script. |
| DN-27 | **SPA releases to test and prod**: what starts them, and who approves prod | Stage 24 | test: by the pipeline, run by hand, promoting a build already deployed to dev. prod: by hand, with `just upload-site prod`. | On the Free plan a prod role would let anyone who can push to the SPA's `main` deploy to prod (AD-36). The Team plan could enforce approval on `main`, so two people agree to everything released from it. Required reviewers on an environment need a public repository on Free, Pro and Team. Reconsider before launch. |

---

## Not covered by this plan

- A CI/CD pipeline for the server side (DN-19). It is deployed with `scripts/dev/deploy.py` from a
  developer machine. Only the SPA has a pipeline (Stage 7).
- **Automatic detection of symbols** in drawings, to be added later. It runs on the server from the
  uploaded PDF (its vector paths, or a raster made from it at a known DPI), not from the display
  images, so the display format doesn't limit it. The legend symbols would be its templates, cut
  from the PDF with the row rectangles saved in the legend items (Stage 18).
- **Deleting one PDF** from a project, in the API and the SPA (moved out of Stage 17 on 2026-12-22).
  Until then only a whole project can be deleted. When `DELETE /v1/projects/{id}/drawing-pdfs/{fileId}`
  (and the same for `specification-pdfs`, Stage 19) is built, it must handle:
  - **An upload link used again** in its 5 minutes after the PDF is deleted, and an upload whose event
    arrives after the delete. Today the processing Lambda would process the first, and set the PDF's
    entry back to `ready` for both. Recommended: mark the PDF's entry in `project.json` `deleted` before
    deleting anything, and keep it; a run that finds it deletes that upload and stops. This changes
    `common/project_file.py`, the processing Lambda and the failure handler.
  - **A delete that stopped part way.** With the PDF and status file gone but images left, the file is no
    longer listed, so trying again must not give 404 while `project.json` still has entries for it. If
    S3 refuses a delete, the route returns an error, not 204.
  - **A run that crashes after its PDF was deleted.** The failure handler now changes nothing, so the
    run's images and `pending` entries would stay, and stop a later project delete from finishing. It
    must take the entries over and delete the images.
  - **The order of deletes:** the PDF, then the status file, then the images (Stage 14), then any text
    (Stage 19).
- An export that keeps the original PDF's vectors, with the markup laid on top on the server. The
  export stays as today's: a JPEG of each page with its marks (Stage 17).
- The SPA's own features, apart from sign-in, sign-out and API calls (Stage 8). Each later stage's
  front-end work, such as projects and uploads, is planned in the SPA repository.
- GDPR export and account deletion (DN-18), and backups beyond 30-day S3 versioning and the users
  table's point-in-time recovery (DN-17). These depend on open questions in
  `high-level-requirements.md`. (Data residency is settled, and is covered by this plan: NF-6, AD-22.)
