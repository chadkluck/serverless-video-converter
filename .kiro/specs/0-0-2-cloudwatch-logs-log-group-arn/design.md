# Design: Update CloudWatch Logs permissions for the log group ARN change

> **Spec**: [SPEC.md](SPEC.md)
> **Plan**: [PLAN.md](PLAN.md) (locked 2026-12-28)
> **Requirements**: [requirements.md](requirements.md)
> **Version**: v0.0.2 (unreleased)

## 1. Overview

The change has four parts. All of them stay inside this repository and add no AWS resources.

| Part | Files | Requirements |
|------|-------|--------------|
| IAM fix | `application-infrastructure/template.yml` | 1, 2, 3, 4 |
| Pipeline lint gate and path fix | `application-infrastructure/buildspec.yml`, new `application-infrastructure/build-scripts/requirements.txt` | 5, 6 |
| Documentation | new `ARCHITECTURE.md`, `DEPLOYMENT.md`, `docs/admin-ops/README.md`, `docs/developer/README.md`, `docs/end-user/README.md` | 9 |
| Changelog | `CHANGELOG.md` | 10 |

Validation is local (Requirement 7), then a test-stage check with read-only commands after the owner merges to `test` (Requirement 8).

No Python source changes. `application-infrastructure/src/` is not touched, so no unit tests are added or changed.

## 2. IAM fix in `template.yml`

### 2.1 Current statement

In `LambdaExecutionRole`, policy `${Prefix}-${ProjectId}-${StageId}-ExecutionPolicy`, the first statement is:

```yaml
          - Sid: LambdaAccessToWriteLogs
            Action:
            - logs:CreateLogGroup
            - logs:CreateLogStream
            - logs:PutLogEvents
            Effect: Allow
            Resource: !GetAtt AppLogGroup.Arn
```

### 2.2 Replacement

Replace that statement, in the same position, with the Starter 01 text. The indentation matches the surrounding statements (10 spaces before `-`), and the blank line before `- Sid: PassMediaConvertRole` stays.

```yaml
          # CloudWatch Logs uses two ARN forms. Fn::GetAtt Arn on AWS::Logs::LogGroup returns a Log Stream ARN
          # (it ends in :*), which authorizes only the log stream actions. Log group actions need the plain
          # Log Group ARN. From April 26, 2027 AWS no longer accepts a Log Stream ARN for log group actions.
          - Sid: LambdaAccessToWriteLogStreams
            Action:
            - logs:CreateLogStream
            - logs:PutLogEvents
            Effect: Allow
            Resource: !GetAtt AppLogGroup.Arn # Log Stream ARN (ends in :*)
          - Sid: LambdaAccessToCreateLogGroup
            Action:
            - logs:CreateLogGroup
            Effect: Allow
            Resource: !Sub 'arn:aws:logs:${AWS::Region}:${AWS::AccountId}:log-group:${AppLogGroup}' # Log Group ARN (Ref is the log group name)
```

The comment and statement text are copied character for character from SPEC.md Requirement 1 (Requirement 1.4). Only the leading indentation is adjusted to the template.

### 2.3 How the ARNs resolve

| Expression | Resolves to (stage `test`) | Authorizes |
|------------|---------------------------|------------|
| `!GetAtt AppLogGroup.Arn` | `arn:aws:logs:<region>:<account>:log-group:/aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction:*` | `logs:CreateLogStream`, `logs:PutLogEvents` |
| `!Sub '...:log-group:${AppLogGroup}'` | `arn:aws:logs:<region>:<account>:log-group:/aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction` | `logs:CreateLogGroup` |

Inside `!Sub`, `${AppLogGroup}` is the same as `!Ref AppLogGroup`, which returns the log group name. The literal `arn:aws` partition matches the other ARNs in the template.

### 2.4 Why the update is in place

- Only the `PolicyDocument` of an inline policy on `LambdaExecutionRole` changes. CloudFormation updates inline policies without replacing the role.
- `RoleName`, `Path`, `AssumeRolePolicyDocument`, and `PermissionsBoundary` do not change.
- `SubmitJobFunction` and `AppLogGroup` are not edited. `AutoPublishCodeSha256` stays as it is, because the function code and configuration do not change.
- No `Condition` or `!If` is added, so the policy is identical in test, beta, and prod (Requirement 4.2).

### 2.5 Least-privilege check (Requirement 3)

| Action | Before | After |
|--------|--------|-------|
| `logs:CreateLogGroup` | `AppLogGroup` stream ARN | `AppLogGroup` group ARN only |
| `logs:CreateLogStream` | `AppLogGroup` stream ARN | unchanged |
| `logs:PutLogEvents` | `AppLogGroup` stream ARN | unchanged |

The action set is the same. No wildcard log group, other log group, role, inline policy, or managed policy is added.

### 2.6 Statements that stay unchanged (Requirement 2)

`PassMediaConvertRole`, `MediaConvertService`, `S3ReadObjectTags`, `S3ReadBucketTags`, and all of `MediaConvertRole` stay byte-for-byte the same. The `S3ReadObjectTags` resource is one of the four places that build the legacy `VideoSourceBucket` name (see `.kiro/steering/s3-legacy-buckets.md`), so it must not change. The wildcard resources listed in Requirement 2.3 are deferred (D8).

## 3. Pipeline changes

### 3.1 New `application-infrastructure/build-scripts/requirements.txt`

One line, with a trailing newline:

```text
cfn-lint==1.48.1
```

`cfn-lint` is a build-time tool. It is not packaged with the Lambda function, because `CodeUri` is `src/` and this file is outside it.

### 3.2 Install phase path fix

CodeBuild starts the `install` phase at the repository root. Replace the block that checks `build-scripts/requirements.txt` with:

```yaml
      # Build Environment: Install Python dependencies for Build Scripts if application-infrastructure/build-scripts/requirements.txt exists
      - |
        if [ -f "application-infrastructure/build-scripts/requirements.txt" ]; then
          echo "Installing Python dependencies for build scripts from application-infrastructure/build-scripts/requirements.txt"
          pip install -r application-infrastructure/build-scripts/requirements.txt
        else
          echo "No application-infrastructure/build-scripts/requirements.txt found, skipping pip install"
        fi
```

The existence check, the `pip install` path, and both messages name the corrected path (Requirements 5.2, 5.3). The `else` branch keeps the skip-and-continue behavior (Requirement 5.4). The pip cache setup and `cache.paths` already in the file also cover this install.

### 3.3 Lint gate in the build phase

Insert after the `update_template_configuration.py` command and before `aws cloudformation package`:

```yaml
      # Validate the template. Fails the build on cfn-lint errors only. Warnings and informational findings are printed.
      # cfn-lint version is pinned in build-scripts/requirements.txt. Upgrade it deliberately.
      - cfn-lint --non-zero-exit-code error template.yml
```

Resulting build-phase order:

1. `cd application-infrastructure`
2. `python3 ./build-scripts/update_template_timestamp.py template.yml`
3. `python3 ./build-scripts/update_template_configuration.py template-configuration.json`
4. `cfn-lint --non-zero-exit-code error template.yml` (new)
5. `aws cloudformation package ...`
6. `ls -l -a`

Running after step 2 means the linted file is the one that gets packaged.

Behavior:

- `--non-zero-exit-code error` makes `cfn-lint` exit non-zero only when it reports at least one error. Warnings and informational findings are printed to the build log and the exit code is 0 (Requirements 6.2, 6.3).
- A non-zero exit from a command fails the CodeBuild `build` phase, and the remaining commands in the phase (including `aws cloudformation package`) do not run. No artifact is produced and the deploy stage does not start (Requirement 6.2).
- `cfn-lint` validates `AWS::Serverless` resources by itself, so the SAM CLI is not installed (Requirement 6.4).
- If the install phase ever skipped the pip install, `cfn-lint` would be missing and the command would fail with "command not found". The build fails closed in that case, which is the intended result.

No pipeline stack change, new stage, or new AWS resource is needed (Requirement 6.5). Note: the Atlantis pipeline template's CodeBuild configuration was not re-checked against the Atlantis MCP server during design. The test-stage build (section 6.2) is the check that the install and lint steps work in the pipeline image.

## 4. Documentation

### 4.1 Rules for all pages

- Describe only what `template.yml`, `buildspec.yml`, the build scripts, and the current `README.md` show (Requirement 9.7).
- Describe deployment only through the pipeline and the Atlantis scripts. Do not copy the README's "Deployment Without 63Klabs Atlantis" section or any console deployment steps (Requirement 9.8).
- Use placeholders such as `<Prefix>`, `<ProjectId>`, `<StageId>`, `<region>`, and `<account-id>`. No account IDs, profile names, or email addresses (Requirement 9.9).
- Link to `docs/README-Watermarking.md` and `docs/README-Ideas-For-Extending.md` with relative links. Do not move them (Requirement 9.6).
- Keep each page short. These are reference pages, not operating guides (D10).

### 4.2 `ARCHITECTURE.md` (root)

| Section | Content |
|---------|---------|
| Overview | One paragraph: S3 upload triggers `SubmitJobFunction`, which submits a MediaConvert job. The stack handles processing only, and the output bucket is external. |
| Event flow | The README mermaid diagram (or an equivalent), plus the S3 notification filter: `s3:ObjectCreated:*`, prefix `uploads/`, suffix `.mp4`. The optional `VideoOutputBucket` object tag. |
| Resources | Table of logical ID, type, and purpose for `SubmitJobFunction`, `LambdaExecutionRole`, `MediaConvertRole`, `AppLogGroup`, `VideoSourceBucket`, `VideoSourceBucketPolicy`, `S3LambdaPermission`, `S3LambdaPermissionLive` (production only), `SubmitJobFunctionErrorsAlarm` and `SubmitJobFunctionErrorAlarmNotification` (production only). |
| IAM | Each statement in both roles, by Sid, action, and resource. A short subsection on the two logging statements: the two ARN forms and the April 26, 2027 change. |
| Naming | `<Prefix>-<ProjectId>-<StageId>-<Resource>` for functions and roles. The source bucket uses a legacy global-namespace name. Link to issue #2 for the planned migration, without describing it as done. |
| Related | Links to `DEPLOYMENT.md`, the `docs/` audience pages, and the two existing `docs/README-*.md` files. |

### 4.3 `DEPLOYMENT.md` (root)

| Section | Content |
|---------|---------|
| How deployment works | The stack deploys through an Atlantis CodePipeline created with the organization's SAM config repository scripts. Point to the README "Deployment Using 63Klabs Atlantis" section for the script commands rather than repeating them. |
| Branches and stages | `test` → `test` (TEST), `beta` → `beta` (PROD), `main` → `prod` (PROD). Merge order `dev` → `test` → `beta` → `main`. |
| Build steps | The `install`, `pre_build`, and `build` phases in order, including the lint gate, what fails the build (errors only), and that the `cfn-lint` pin is upgraded deliberately in `build-scripts/requirements.txt`. |
| Stage differences | Values that depend on `IsProduction` (and `CreateAlarms`, which uses the same expression): gradual deployment type, `LOG_LEVEL` `INFO` vs `DEBUG`, log retention parameter, the error alarm and SNS topic, `S3LambdaPermissionLive`. X-Ray tracing is on outside `DEV` (`IsNotDevelopment`). |
| Rollback | Revert the commit and let the pipeline deploy it. CloudFormation rolls back failed updates. |

### 4.4 `docs/admin-ops/README.md`

- IAM roles and permissions: summary table for both roles, linking to `ARCHITECTURE.md` for the full statement list.
- Log groups and retention: `AppLogGroup` name pattern, `LogRetentionInDaysForPROD` (default 90) and `LogRetentionInDaysForDEVTEST` (default 7). `DeletionPolicy: Delete` and `UpdateReplacePolicy: Retain`.
- The April 26, 2027 CloudWatch Logs change: what changed in AWS, what this release changed, and that existing stacks update in place through the pipeline.
- Permissions boundary note: when `PermissionsBoundaryArn` is set, the externally owned boundary must allow `logs:CreateLogGroup` on the log group ARN form (no trailing `:*`). The stack creates the log group, so a mismatch does not stop logging.
- Production alarm: `Errors` sum greater than 1 over 900 seconds, notifying the SNS topic. Subscribers must confirm the email subscription.

### 4.5 `docs/developer/README.md`

- Repository layout: `application-infrastructure/` (`template.yml`, `template-configuration.json`, `buildspec.yml`, `build-scripts/`, `src/`), `docs/`, `.kiro/specs/`.
- Build scripts: what `update_template_timestamp.py` and `update_template_configuration.py` do, based on the buildspec comments and the scripts themselves.
- Running `cfn-lint` locally: install the pinned version from `application-infrastructure/build-scripts/requirements.txt` (for example in a virtual environment), then run `cfn-lint --non-zero-exit-code error application-infrastructure/template.yml`. Mention that `sam validate --lint` is an optional second check.
- Work is spec-driven. Link to `CONTRIBUTING.md` and `AGENTS.md`.
- Links to `docs/README-Ideas-For-Extending.md` and `docs/README-Watermarking.md`.

### 4.6 `docs/end-user/README.md`

- Submitting a video: upload an `.mp4` to the `uploads/` prefix of the source bucket. The two README commands, with placeholders.
- Choosing an output bucket: the optional `VideoOutputBucket` object tag, and that the bucket must be one of those configured in the stack's `VideoOutputBucket` parameter (as the README "Handle Multiple VideoOutputBuckets" section describes).
- Where output is written: the output bucket under `VideoOutputPrefix`. Formats come from `src/job.json`. Link to the README configuration section.
- Cost note from the README, in one sentence.
- Link to `docs/README-Watermarking.md`.

Before writing this page, the implementer reads the README "Configuration" and "Handle Multiple VideoOutputBuckets" sections so the page does not claim more than they say.

## 5. Changelog

The final task repeats the version lookup from `.kiro/steering/changelog-convention-application.md`. If the newest heading is no longer `## v0.0.2 (unreleased)`, or there is more than one `(unreleased)` heading, the implementer stops and asks the owner (Requirement 10.1).

The `v0.0.2 (unreleased)` section currently holds two uncategorized bullets. They are left unchanged, and the new category headings go below them. `v0.0.1 (2025-11-25)` is not touched, and no date is written (Requirement 10.6).

Draft entries, in convention category order (`Fixed` before `Added`):

```markdown
### Fixed

- **`template.yml`: Lambda execution role keeps `logs:CreateLogGroup` after the CloudWatch Logs ARN change** - From April 26, 2027, CloudWatch Logs grants log group actions only on a log group ARN. The `LambdaAccessToWriteLogs` statement granted `logs:CreateLogGroup` on the log stream ARN, so that permission would have stopped working. It is now split into `LambdaAccessToWriteLogStreams` (log stream ARN) and `LambdaAccessToCreateLogGroup` (log group ARN). Logging is unaffected and stacks update in place. Affects v0.0.1. If you set `PermissionsBoundaryArn`, make sure the boundary allows `logs:CreateLogGroup` on the log group ARN. [Spec: 0-0-2-cloudwatch-logs-log-group-arn](.kiro/specs/0-0-2-cloudwatch-logs-log-group-arn/) addresses [63Klabs/atlantis-starter-01-basic-apigw-lambda-py#7](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py/issues/7)

### Added

- **`buildspec.yml`: Template lint gate** - The pipeline build runs `cfn-lint` on `template.yml` before packaging. Builds now fail when `cfn-lint` reports errors. Warnings are printed and do not fail the build. The `cfn-lint` version is pinned in `application-infrastructure/build-scripts/requirements.txt` and is upgraded deliberately. The install phase now reads build-script requirements from that path, which it previously missed. [Spec: 0-0-2-cloudwatch-logs-log-group-arn](.kiro/specs/0-0-2-cloudwatch-logs-log-group-arn/)
- **Documentation: Architecture, deployment, and audience pages** - New `ARCHITECTURE.md`, `DEPLOYMENT.md`, `docs/admin-ops/README.md`, `docs/developer/README.md`, and `docs/end-user/README.md`. [Spec: 0-0-2-cloudwatch-logs-log-group-arn](.kiro/specs/0-0-2-cloudwatch-logs-log-group-arn/)
```

The implementer checks the drafts against the convention's "Before finishing" checklist (Requirement 10.5).

## 6. Validation and verification

### 6.1 Local validation (Requirement 7)

Run from the repository root after sections 2 and 3 are done. Use `cfn-lint==1.48.1`, the pinned version.

| # | Command | Pass condition |
|---|---------|----------------|
| 1 | `cfn-lint --non-zero-exit-code error application-infrastructure/template.yml` | Exit 0 |
| 2 | `cfn-lint application-infrastructure/template.yml` | No finding that the pre-change template did not report |
| 3 | `sam validate --lint --template-file application-infrastructure/template.yml` | No finding that the pre-change template did not report |

To compare against the baseline, run commands 2 and 3 on the pre-change template too (for example `git show HEAD:application-infrastructure/template.yml > /tmp/template-before.yml`). Any new finding is fixed or reported to the owner (Requirement 7.4). Record each command, exit code, and findings in `tasks.md` notes or the implementation summary (Requirement 7.3).

`sam validate` may need a region. If it asks for one, pass `--region` and, per the workstation rule, `--profile` with the profile resolved from `../.gitconfig`. The profile name is not written into any file.

Also check the diff by hand:

- `git diff application-infrastructure/template.yml` shows only the replaced statement and the added comment.
- `grep -n 'logs:' application-infrastructure/template.yml` lists exactly the three actions (Requirement 3.1).
- `grep -n 'LambdaAccessToWriteLogs\b' application-infrastructure/template.yml` finds nothing (Requirement 1.1).

### 6.2 Test-stage verification (Requirement 8)

The owner merges to `test` and uploads a short `.mp4` to `uploads/`. The agent does not merge, push, upload, invoke, or start jobs.

The agent then runs read-only commands, each with `--profile <name>` from `../.gitconfig` (and `--region` if needed):

1. Build check: from the owner's report, or `aws codebuild list-builds-for-project` and `aws codebuild batch-get-builds` for the test project. Pass when the latest build succeeded and its log shows the `cfn-lint` command ran with exit 0.
2. Deploy time: the completion time of the test stack update, from the owner or `aws cloudformation describe-stack-events`.
3. Log streams: `aws logs describe-log-streams --log-group-name /aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction --order-by LastEventTime --descending --max-items 5`.
4. Events: `aws logs filter-log-events --log-group-name <same> --start-time <deploy time in ms>`.

The check passes when a log stream has events timestamped after the deploy time (Requirement 8.4). The result is recorded without account IDs or profile names (Requirement 8.6).

## 7. Risks

| Risk | Mitigation |
|------|------------|
| Indentation or typo breaks the policy YAML | `cfn-lint` locally and in the pipeline, plus diff review |
| Stream actions lose coverage and logging stops | The stream statement keeps `!GetAtt AppLogGroup.Arn`. Section 6.2 confirms logs in test before beta and main. |
| The pip step now runs for the first time and fails in the pipeline image | The requirements file holds only `cfn-lint`. The test-stage build shows it first. |
| A future `cfn-lint` release adds a rule that blocks deploys | The version is pinned and the gate fails on errors only |
| Docs claim behavior the code does not have, or include sensitive values | Section 4.1 rules, and review of the docs against the template and README |

## 8. Traceability

| Requirement | Design section |
|-------------|----------------|
| 1 Split the logging statement | 2.1, 2.2, 2.3 |
| 2 Other statements unchanged | 2.6 |
| 3 Least privilege | 2.5 |
| 4 In-place update, no platform changes | 2.4, 3.3 |
| 5 Requirements path fix | 3.1, 3.2 |
| 6 Lint gate | 3.3 |
| 7 Local validation | 6.1 |
| 8 Test-stage verification | 6.2 |
| 9 Documentation | 4 |
| 10 Changelog | 5 |
