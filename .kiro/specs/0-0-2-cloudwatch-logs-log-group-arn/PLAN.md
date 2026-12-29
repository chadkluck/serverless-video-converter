# Update CloudWatch Logs permissions for the log group ARN change

> **Status**: Locked, 2026-12-28
> **Spec**: [SPEC.md](SPEC.md)
> **Reviewed against**: `main` at `71dfee1` on 2026-12-28 (working tree has uncommitted edits to `CHANGELOG.md`, `CONTRIBUTING.md`, `README.md`; none touch `template.yml`)

## 1. Summary

The spec asks for a fix to the Lambda execution role so it keeps the `logs:CreateLogGroup` permission after AWS changes CloudWatch Logs authorization on April 26, 2027. The change is in one template, `application-infrastructure/template.yml`. It splits one IAM statement into two: one on the log stream ARN for `logs:CreateLogStream` and `logs:PutLogEvents`, and one on the log group ARN for `logs:CreateLogGroup`. This copies the Starter 01 reference exactly, and each stage's stack is updated in place with nothing replaced. In review, two items were folded in: a pinned `cfn-lint` gate in `buildspec.yml`, which also fixes a broken requirements path, and minimal `ARCHITECTURE.md`, `DEPLOYMENT.md`, and `docs/` audience pages. Verification is a test-stage deploy, checked with read-only commands.

## 2. Assessment of the spec

| ID | Requirement | Verdict | Evidence |
|----|-------------|---------|----------|
| R1 | Split `LambdaAccessToWriteLogs` into `LambdaAccessToWriteLogStreams` (log stream ARN) and `LambdaAccessToCreateLogGroup` (log group ARN), matching Starter 01 including the comment | Clear and feasible | Current statement at `application-infrastructure/template.yml:342-348`. Reference in Starter 01 `main`, `LambdaExecutionRole`. AWS docs Example 3c confirms the two-statement shape ([CloudWatch Logs identity-based policies](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/iam-identity-based-access-control-cwl.html)). `AppLogGroup` exists with that logical ID (`template.yml:413`). |
| R2 | Check every other IAM statement, including `MediaConvertRole`, for log group actions on a log stream ARN | Clear and feasible. No other matches. | Checked: the only `logs:` actions in the template are at `template.yml:344-346`. `MediaConvertRole` (`template.yml:424-470`) grants S3 actions only. `LambdaExecutionRole` is the only other role. |
| R3 | Keep least privilege, do not broaden actions or resources | Clear and feasible | The new log group ARN names one log group (`${AppLogGroup}` resolves to the name). The action set stays the same, and each action moves to the narrower resource type it authorizes on. |
| R4 | Do not modify upstream Atlantis templates | Clear and feasible | The change is limited to this repository's application template. |
| R5 | AC: template passes `sam validate --lint` or existing checks | Incomplete | The repository has no template checks. `application-infrastructure/buildspec.yml` runs only `update_template_timestamp.py`, `update_template_configuration.py`, and `aws cloudformation package`. Locally, `cfn-lint` 1.48.1 passes on the current template (baseline, exit 0). Resolved: local validation (D5) and a pipeline lint gate (D9). |
| R6 | AC: each statement grants only its intended actions | Clear, verifiable by reading the template diff | |
| R7 | AC: after a pipeline deploy to test, `SubmitJobFunction` still writes logs to `AppLogGroup` | Unverifiable by reading | Needs a runtime check after the test pipeline runs: confirm new log streams and events appear in `/aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction` after an invocation. Method decided in D6. |
| R8 | AC: `CHANGELOG.md` entry under `v0.0.2 (unreleased)`, and AGENTS.md section 9 docs updated where they describe these permissions | Incomplete | `CHANGELOG.md:8` has `v0.0.2 (unreleased)`. `ARCHITECTURE.md`, `DEPLOYMENT.md`, `docs/admin-ops`, `docs/developer`, and `docs/end-user` do not exist. No existing doc describes these permissions (checked `README.md`, `SECURITY.md`, `docs/*.md`). Resolved: CHANGELOG (D7) and new docs (D10). |

**Trade-offs the spec makes:**

- **Copying Starter 01 verbatim versus minimizing permissions.** The spec keeps `logs:CreateLogGroup`, which gives up the smallest possible policy. The stack already creates `AppLogGroup` before the function exists (the function depends on the role, and the role references `AppLogGroup`), so Lambda should never need to create the group. The cost of keeping it is one action scoped to one named log group, and keeping it means the template stays consistent with the starters. This is recorded as a given decision (D2), with a note in Section 7.

## 3. Current state

- `SubmitJobFunction` (`template.yml:281`) uses `LambdaExecutionRole` (`template.yml:322`). Its inline policy `${Prefix}-${ProjectId}-${StageId}-ExecutionPolicy` grants `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents` on `!GetAtt AppLogGroup.Arn` (`template.yml:342-348`).
- `AppLogGroup` (`template.yml:413-419`) is named `/aws/lambda/${Prefix}-${ProjectId}-${StageId}-SubmitJobFunction` and is built with `!Sub` rather than by reference to the function, to avoid a circular reference. Retention is set per stage.
- `Fn::GetAtt AppLogGroup.Arn` returns `arn:aws:logs:<region>:<account>:log-group:<name>:*`, which is the log stream form. `Ref AppLogGroup` returns the name.
- This repository was scaffolded from Starter 01, which still has the old single statement. Starter 01 has since fixed it on `main` under upstream issue #7. Git history for `template.yml` gives no deliberate reason for the current form. Most commits are labeled "test" or concern runtime and MediaConvert changes.
- The pipeline runs no lint or tests (`buildspec.yml` build phase).

## 4. Review

### 4.1 Architecture

The application is serverless and event-driven: a Lambda function submits MediaConvert jobs, and the stack is deployed through an Atlantis pipeline (source: `AGENTS.md` sections 1 and 7, `template.yml`). The change adds no resources and alters only the policy document of an existing role, so it fits the architecture. The role and log group belong to this application stack, so the stack boundaries are unaffected.

### 4.2 Security

- Least privilege holds or improves. Today the stream-form ARN covers all three actions. After the change, `logs:CreateLogGroup` is limited to the exact log group ARN, and the stream actions stay on that group's streams only.
- The change neither fails open nor fails closed. If the log group ARN were malformed, the only effect would be that `CreateLogGroup` is denied, and the stack-managed log group makes that action unnecessary at runtime.
- A permissions boundary, when `PermissionsBoundaryArn` is set, must also allow `logs:CreateLogGroup` on the log-group ARN form. That boundary is owned outside this repository, and a mismatch has no runtime effect for the reason above. Note only.

### 4.3 Software engineering

- The change touches YAML only. No Python code changes, and there are no unit tests in the repository to update.
- The Sid changes from `LambdaAccessToWriteLogs` to `LambdaAccessToWriteLogStreams` plus a new `LambdaAccessToCreateLogGroup`. Nothing references Sids (`grep` finds them only in `template.yml`).
- The `!Sub` uses `${AWS::Region}` and `${AWS::AccountId}` with the literal `arn:aws` partition, which matches the existing ARNs in the template (`template.yml:354`). The template does not target GovCloud or China partitions anywhere, so this is consistent.

### 4.4 Cloud engineering

- CloudFormation updates the inline policy on `LambdaExecutionRole` in place. The role, the function, and the log group are not replaced, and `AutoPublishCodeSha256` does not have to change.
- The change behaves the same in test, beta, and prod. There are no conditions.
- It adds no cost and no new quotas.
- Rollback is the CloudFormation stack rollback, or a revert commit through the pipeline.
- Observability: Lambda logs keep flowing because the stream actions are unchanged. The test-stage check in R7 confirms this.

## 5. Gaps and observations

- **Pipeline install path bug (folded in, D9):** the `install` phase of `buildspec.yml` runs from the repository root and checks `build-scripts/requirements.txt`. The scripts live at `application-infrastructure/build-scripts/`, and that directory has no `requirements.txt`, so the pip step never runs today. The lint step depends on this step working.
- **Review of the folded-in lint step (Q6):** a new `cfn-lint` failure blocks every deploy on every branch. This is intended, but a new rule in a future `cfn-lint` release could block a deploy without any template change. Pinning the version (D9) prevents that. `cfn-lint` validates `AWS::Serverless` resources natively, so the build phase needs no SAM CLI. I checked the flag locally: `cfn-lint --non-zero-exit-code error` exits 0 on the current template.
- **Review of the folded-in docs (Q7):** the docs describe the stack as the code shows it. They must follow `AGENTS.md` section 4: deployments go through the pipeline using the Atlantis scripts, with no manual console steps, and the branch-to-stage mapping is `test`, `beta`, `main`. They must not contain account IDs, profile names, or email addresses. The existing `docs/README-Watermarking.md` and `docs/README-Ideas-For-Extending.md` stay where they are, and the new docs link to them.
- The upstream issue lives in the Starter 01 repository, not in `origin`. The CHANGELOG links it by full URL (D7).
- **SPEC.md vs. plan:** SPEC.md does not mention the pipeline lint step (D9) or the new docs (D10). If you want SPEC.md to stay the source of truth, add them there. This plan does not edit SPEC.md.

## 6. Proposed approach

**Template (`application-infrastructure/template.yml`)**

1. Replace the statement at lines 342-348 with the two statements and the three-line comment from SPEC.md Requirement 1, copied exactly from Starter 01 (D1, D2).
2. Leave every other statement unchanged (D3).

**Build (`application-infrastructure/buildspec.yml`, `application-infrastructure/build-scripts/requirements.txt`)**

3. Create `application-infrastructure/build-scripts/requirements.txt` containing `cfn-lint==1.48.1`, the version verified locally (D9).
4. In the `install` phase, change the checked path from `build-scripts/requirements.txt` to `application-infrastructure/build-scripts/requirements.txt` (D9).
5. In the `build` phase, after `cd application-infrastructure` and the two `update_template_*` scripts, and before `aws cloudformation package`, add `cfn-lint --non-zero-exit-code error template.yml`. The build fails on lint errors only. Warnings and informational findings are printed but do not fail the build (D9).

**Validation**

6. Run `cfn-lint --non-zero-exit-code error application-infrastructure/template.yml`, plain `cfn-lint`, and `sam validate --lint` locally, and record the results (D5).

**Documentation (D10)**

7. Create `ARCHITECTURE.md` at the repository root. It covers the resources in `template.yml` (`SubmitJobFunction`, `LambdaExecutionRole`, `MediaConvertRole`, `AppLogGroup`, and the alarm and SNS topic in production), the event flow, and the IAM roles, including the two logging statements and why they are split.
8. Create `DEPLOYMENT.md` at the repository root. It covers deployment through the Atlantis pipeline, the branch-to-stage mapping, the build steps including the new lint gate, and the stage differences that come from `IsProduction`.
9. Create `docs/admin-ops/README.md` (IAM roles and permissions, log groups and retention, the April 26, 2027 CloudWatch Logs change, and the permissions boundary note from 4.2), `docs/developer/README.md` (repository layout, build scripts, running `cfn-lint` locally), and `docs/end-user/README.md` (how to submit a video and where output lands, as the template and README describe). Link the existing `docs/README-*.md` files from the relevant pages. Keep the content to what the code and current README show.

**Changelog and verification**

10. Under `v0.0.2 (unreleased)`, after repeating the version lookup (changelog convention): a `### Fixed` entry for the IAM change with the spec link and the upstream issue by full URL (D7). An `### Added` entry for the pipeline lint gate, telling deployers that builds now fail on `cfn-lint` errors. An `### Added` documentation entry for the new pages.
11. You merge to `test`. The agent confirms that the CodeBuild run passed the lint step, by your report or by read-only `aws codebuild` queries. You trigger `SubmitJobFunction` with a normal upload. The agent runs read-only `aws logs describe-log-streams` and `aws logs filter-log-events` against `/aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction`, using the profile from `../.gitconfig`. A new stream with events after the deploy time confirms R7 (D6).

| Resource | Origin (Spec / Recommended) | Fit | Alternative considered |
|----------|-----------------------------|-----|------------------------|
| `LambdaExecutionRole` inline policy (modified) | Spec | Fits | A separate managed policy, rejected because it adds a resource for a two-statement change and breaks parity with the starters |
| `buildspec.yml` lint step (new) | Q5a, Q6 | Fits. It runs in the existing CodeBuild build phase, with no new AWS resources. | Local-only lint (Q1 B), superseded by Q6 |

## 7. Related improvements

| Item | Class (Include / Spin off / Note) | Rationale | Effort | Risk |
|------|-----------------------------------|-----------|--------|------|
| Add `cfn-lint` to `buildspec.yml` | Include (D9) | The pipeline has no template validation | S | S |
| Fix the `build-scripts/requirements.txt` path in `buildspec.yml` | Include (D9) | The lint step depends on it | S | S |
| Create `ARCHITECTURE.md`, `DEPLOYMENT.md`, and the `docs/` audience folders | Include (D10) | Required by `AGENTS.md` section 9 | M | S |
| Tighten wildcard resources: `mediaconvert:*` on `"*"` (`template.yml:356-362`), `s3:GetBucketTagging` on `arn:aws:s3:::*` (`template.yml:369-373`), `s3:PutObject` on `arn:aws:s3:::*${VideoOutputPrefix}*` (`MediaConvertRole`) | Spin off, confirmed (D8) | These are least-privilege gaps that need their own design | M | M |
| Drop `logs:CreateLogGroup` entirely, since the stack creates the group | Note | Tighter, but the spec chose parity with the starters (D2) | S | S |

## 8. Risks and mitigations

| Risk | Mitigation |
|------|------------|
| Typo in the `!Sub` log group ARN silently denies `CreateLogGroup` | Copy the reference verbatim, run `cfn-lint`, and review the diff. Runtime impact is nil because the stack creates the group. |
| Stream actions accidentally lose coverage and logging stops | Keep `!GetAtt AppLogGroup.Arn` on the stream statement, and verify in test (D6) before merging to beta and main |
| Permissions boundary (external) does not allow the log group ARN form | No runtime impact. Covered in the `docs/admin-ops` note. |
| The lint gate blocks a deploy because of a new rule or a new `cfn-lint` release | Pin `cfn-lint==1.48.1` and fail on errors only (D9). Upgrade the pin deliberately. |
| The install path fix makes the pip step run for the first time and fails the build | The new `requirements.txt` holds only the pinned `cfn-lint`. The test-stage build (D6) confirms the step before beta and main. |
| Docs drift from the template or include sensitive values | Describe only what the code shows. No account IDs, profiles, or emails. Docs are reviewed in the implementation review. |

## 9. Locked decisions

| # | Decision | Source | Rationale |
|---|----------|--------|-----------|
| D1 | Two statements: `LambdaAccessToWriteLogStreams` (`logs:CreateLogStream`, `logs:PutLogEvents` on `!GetAtt AppLogGroup.Arn`) and `LambdaAccessToCreateLogGroup` (`logs:CreateLogGroup` on the `!Sub` log group ARN) | SPEC.md Requirement 1 | Matches AWS Example 3c and Starter 01 |
| D2 | Copy the Starter 01 statements and comment verbatim, keeping `logs:CreateLogGroup` | SPEC.md Requirement 1 | Consistency across the starters |
| D3 | No other statements change. `MediaConvertRole` has no logs actions. | SPEC.md Requirement 2, verified | `template.yml:424-470` |
| D4 | No upstream Atlantis template changes | SPEC.md Requirement 4, AGENTS.md section 2 | Platform guardrail |
| D5 | Also validate locally with `cfn-lint` and `sam validate --lint`, and record the results | Q1 (A) | Satisfies R5 before the pipeline runs |
| D6 | You merge to `test` and trigger the function. The agent verifies the build and the logs with read-only commands using the local SSO profile. | Q2 (A) | Recorded evidence, and the agent sends no traffic and starts no jobs |
| D7 | CHANGELOG: `### Fixed` for the IAM change with the spec link, addressing the upstream issue by full URL. `### Added` entries for the lint gate and the docs. | Q4 (A), extended by D9 and D10 | Deployers need to know that builds can now fail on lint errors |
| D8 | Tightening wildcard resources is a separate spec. It is not created here. | Q5b | Needs its own design |
| D9 | Fold in the pipeline lint step: pinned `cfn-lint==1.48.1` in a new `application-infrastructure/build-scripts/requirements.txt`, a fixed install-phase path, and `cfn-lint --non-zero-exit-code error template.yml` before `aws cloudformation package` | Q5a, Q6 (A). Supersedes the spin-off part of Q1. | Errors-only and the pin follow the Q6 recommendation, to keep deploys from being blocked by warnings or upstream rule changes |
| D10 | Fold in minimal docs: `ARCHITECTURE.md`, `DEPLOYMENT.md`, and `docs/admin-ops/`, `docs/developer/`, `docs/end-user/` READMEs, describing only what the code shows | Q5c, Q7 (A). Supersedes Q3. | Satisfies `AGENTS.md` section 9 without expanding into operating guides |

## 10. Open questions and recommendations

No open questions.
