# Requirements: Update CloudWatch Logs permissions for the log group ARN change

> **Spec**: [SPEC.md](SPEC.md)
> **Plan**: [PLAN.md](PLAN.md) (locked 2026-12-28)
> **Version**: v0.0.2 (unreleased)

## Introduction

Starting April 26, 2027, CloudWatch Logs authorizes log group actions only when the IAM statement uses a log group ARN. The `LambdaExecutionRole` in `application-infrastructure/template.yml` grants `logs:CreateLogGroup` on `!GetAtt AppLogGroup.Arn`, which returns the log stream ARN form (ending in `:*`). After the change, that statement would no longer grant `logs:CreateLogGroup`.

This spec splits the statement into a log stream statement and a log group statement, copied from the Starter 01 reference. It also adds a pinned `cfn-lint` gate to the pipeline build, fixes the build-script requirements path in `buildspec.yml`, and adds the minimal documentation that `AGENTS.md` section 9 requires.

Requirement numbers below map to the plan's locked decisions (D1 to D10) where noted.

## Glossary

- **Log stream ARN**: `arn:aws:logs:<region>:<account-id>:log-group:<name>:*`. Returned by `Fn::GetAtt <LogGroup>.Arn`. Authorizes only the log stream actions `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:GetLogEvents`, and `logs:DeleteLogStream`.
- **Log group ARN**: `arn:aws:logs:<region>:<account-id>:log-group:<name>`, without the trailing `:*`. Required for log group actions such as `logs:CreateLogGroup`.
- **Execution policy**: the inline policy `${Prefix}-${ProjectId}-${StageId}-ExecutionPolicy` on `LambdaExecutionRole`.
- **Starter 01 reference**: `LambdaExecutionRole` in `application-infrastructure/template.yml` on `main` of [63Klabs/atlantis-starter-01-basic-apigw-lambda-py](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py).
- **Lint gate**: the `cfn-lint` command in the `build` phase of `application-infrastructure/buildspec.yml`.
- **Test stage**: the stack deployed by the pipeline from the `test` branch, with `StageId` `test`.

## Requirements

### Requirement 1: Split the logging statement by ARN type (D1, D2)

**User story:** As the application owner, I want the Lambda execution role to scope each CloudWatch Logs action to the ARN type that authorizes it, so that `SubmitJobFunction` keeps its logging permissions after April 26, 2027.

#### Acceptance criteria

1. THE execution policy SHALL NOT contain a statement with Sid `LambdaAccessToWriteLogs`.
2. THE execution policy SHALL contain a statement with Sid `LambdaAccessToWriteLogStreams` that allows exactly `logs:CreateLogStream` and `logs:PutLogEvents` on `!GetAtt AppLogGroup.Arn`.
3. THE execution policy SHALL contain a statement with Sid `LambdaAccessToCreateLogGroup` that allows exactly `logs:CreateLogGroup` on `!Sub 'arn:aws:logs:${AWS::Region}:${AWS::AccountId}:log-group:${AppLogGroup}'`.
4. THE two statements, their inline resource comments, and the three-line explanatory comment above them SHALL match the Starter 01 reference text given in SPEC.md Requirement 1.
5. THE two statements SHALL occupy the position of the removed `LambdaAccessToWriteLogs` statement, so that the order of the other statements in the execution policy is unchanged.

### Requirement 2: Leave other IAM statements unchanged (D3)

**User story:** As the application owner, I want the change limited to the affected statement, so that the review covers only what the CloudWatch Logs change requires.

#### Acceptance criteria

1. THE change SHALL NOT modify any IAM statement in `application-infrastructure/template.yml` other than the one replaced in Requirement 1.
2. THE change SHALL NOT modify `MediaConvertRole`, which grants no CloudWatch Logs actions.
3. THE change SHALL NOT tighten or alter the wildcard resources on `mediaconvert:*`, `s3:GetBucketTagging`, or the `MediaConvertRole` `s3:PutObject` statement. Those are deferred to a separate spec (D8), which this spec does not create.

### Requirement 3: Keep least privilege (SPEC.md Requirement 3)

**User story:** As a security reviewer, I want the new statements to grant no more than the current statement, so that the fix does not widen the role's permissions.

#### Acceptance criteria

1. THE union of CloudWatch Logs actions in the execution policy SHALL be exactly `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents`.
2. EACH CloudWatch Logs resource in the execution policy SHALL refer to `AppLogGroup` only, either as its log stream ARN or as its log group ARN. No wildcard log group name and no other log group SHALL appear.
3. THE change SHALL NOT add AWS managed policies, new IAM roles, or new inline policies.

### Requirement 4: Keep stack updates in place and platform templates untouched (D4)

**User story:** As an operator, I want the change to update existing stacks without replacing resources and without touching shared platform templates, so that deployment through the pipeline carries no migration risk.

#### Acceptance criteria

1. THE change SHALL NOT alter any property of `LambdaExecutionRole`, `SubmitJobFunction`, or `AppLogGroup` that causes CloudFormation to replace the resource.
2. THE change SHALL NOT add CloudFormation conditions. The resulting policy SHALL be the same in the test, beta, and prod stages.
3. THE change SHALL NOT modify, copy, or override any upstream Atlantis platform template or the pipeline template.

### Requirement 5: Fix the build-script requirements path (D9)

**User story:** As a deployer, I want the pipeline's install phase to find the build-script requirements file, so that tools the build depends on are installed.

#### Acceptance criteria

1. THE repository SHALL contain `application-infrastructure/build-scripts/requirements.txt` with the single requirement `cfn-lint==1.48.1`.
2. THE `install` phase of `application-infrastructure/buildspec.yml` SHALL check for and install from `application-infrastructure/build-scripts/requirements.txt`, replacing the current `build-scripts/requirements.txt` path in both the existence check and the `pip install` command.
3. THE install-phase log messages SHALL name the corrected path.
4. WHEN the requirements file is absent, THE install phase SHALL skip the pip install and continue, as it does today.

### Requirement 6: Add a pipeline lint gate (D9)

**User story:** As a deployer, I want the pipeline to validate the template before packaging it, so that template errors stop the build instead of reaching CloudFormation.

#### Acceptance criteria

1. THE `build` phase of `application-infrastructure/buildspec.yml` SHALL run `cfn-lint --non-zero-exit-code error template.yml` after `cd application-infrastructure` and the two `update_template_*` scripts, and before `aws cloudformation package`.
2. WHEN `cfn-lint` reports one or more errors, THE build SHALL fail and the template SHALL NOT be packaged.
3. WHEN `cfn-lint` reports only warnings or informational findings, THE build SHALL print them and continue.
4. THE lint gate SHALL use the `cfn-lint` version pinned in Requirement 5 and SHALL NOT install the SAM CLI.
5. THE change SHALL NOT add AWS resources, pipeline stages, or changes to the pipeline stack.

### Requirement 7: Validate the template locally (D5)

**User story:** As the application owner, I want local validation results recorded before the pipeline runs, so that I know the template is valid before I merge.

#### Acceptance criteria

1. WHEN implementation of Requirements 1 to 6 is complete, THE implementer SHALL run `cfn-lint --non-zero-exit-code error application-infrastructure/template.yml`, plain `cfn-lint application-infrastructure/template.yml`, and `sam validate --lint` against the template.
2. THE `cfn-lint --non-zero-exit-code error` run SHALL exit 0.
3. THE implementer SHALL record the command, exit code, and any findings from each run in the spec's task notes or the implementation summary.
4. IF plain `cfn-lint` or `sam validate --lint` reports a finding that the pre-change template did not report, THEN THE implementer SHALL resolve it or report it to the owner before the work is marked complete.

### Requirement 8: Verify logging in the test stage (D6)

**User story:** As the application owner, I want evidence that `SubmitJobFunction` still writes logs after the pipeline deploys the change to test, so that I can promote the change to beta and main with confidence.

#### Acceptance criteria

1. THE owner SHALL merge the change to the `test` branch and trigger `SubmitJobFunction` with a normal upload. The agent SHALL NOT merge, push, upload objects, invoke the function, or start MediaConvert jobs.
2. WHEN the test-stage CodeBuild run completes, THE agent SHALL confirm that the lint step passed, from the owner's report or from read-only `aws codebuild` queries.
3. WHEN the owner reports that the function was triggered, THE agent SHALL run read-only `aws logs describe-log-streams` and `aws logs filter-log-events` against `/aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction`.
4. THE verification SHALL pass only when a log stream with events timestamped after the test-stage deploy exists in that log group.
5. EVERY AWS CLI command the agent runs SHALL include `--profile` with the profile resolved from `../.gitconfig`, and the profile name SHALL NOT appear in any committed file.
6. THE agent SHALL record the verification result in the spec's task notes or the implementation summary, without account IDs or profile names.

### Requirement 9: Add architecture, deployment, and audience documentation (D10)

**User story:** As a reader of this repository (administrator, developer, or end user), I want documentation that describes the stack as the code defines it, so that I can operate, change, or use the application without reading the template.

#### Acceptance criteria

1. THE repository SHALL contain `ARCHITECTURE.md` at the root, describing the resources in `application-infrastructure/template.yml` (`SubmitJobFunction`, `LambdaExecutionRole`, `MediaConvertRole`, `AppLogGroup`, and the production-only alarm and SNS topic), the event flow, and the IAM roles, including the two logging statements and why they are split.
2. THE repository SHALL contain `DEPLOYMENT.md` at the root, describing deployment through the Atlantis pipeline, the branch-to-stage mapping (`test` to `test`, `beta` to `beta`, `main` to `prod`), the build steps including the lint gate, and the stage differences controlled by the `IsProduction` condition.
3. THE repository SHALL contain `docs/admin-ops/README.md`, covering the IAM roles and permissions, the log groups and their retention, the April 26, 2027 CloudWatch Logs change, and the note that an externally owned permissions boundary must allow `logs:CreateLogGroup` on the log group ARN form.
4. THE repository SHALL contain `docs/developer/README.md`, covering the repository layout, the build scripts, and how to run `cfn-lint` locally.
5. THE repository SHALL contain `docs/end-user/README.md`, covering how to submit a video and where output is written, as the template and `README.md` describe.
6. THE new pages SHALL link to `docs/README-Watermarking.md` and `docs/README-Ideas-For-Extending.md` where relevant. Those existing files SHALL stay where they are.
7. THE documentation SHALL describe only behavior the code and the current `README.md` show.
8. THE documentation SHALL describe deployment only through the pipeline and the Atlantis scripts, and SHALL NOT include manual console deployment steps.
9. THE documentation SHALL NOT contain account IDs, AWS profile names, or email addresses.

### Requirement 10: Record the changes in the changelog (D7)

**User story:** As a deployer, I want the changelog to describe the fix, the new lint gate, and the new documentation, so that I know what changed and that builds can now fail on `cfn-lint` errors.

#### Acceptance criteria

1. BEFORE adding entries, THE implementer SHALL repeat the version lookup from `.kiro/steering/changelog-convention-application.md`, and SHALL stop and ask the owner if the newest heading is no longer `v0.0.2 (unreleased)`.
2. THE `(unreleased)` section SHALL contain a `### Fixed` entry for the `template.yml` IAM change that ends with `[Spec: 0-0-2-cloudwatch-logs-log-group-arn](.kiro/specs/0-0-2-cloudwatch-logs-log-group-arn/)` followed by `addresses [63Klabs/atlantis-starter-01-basic-apigw-lambda-py#7](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py/issues/7)`. The issue lives in the Starter 01 repository, so the link text names that repository rather than a bare `#7`.
3. THE `(unreleased)` section SHALL contain an `### Added` entry for the pipeline lint gate that tells deployers builds now fail on `cfn-lint` errors, and that the pinned version is upgraded deliberately.
4. THE `(unreleased)` section SHALL contain an `### Added` entry for the new documentation pages.
5. THE entries SHALL follow the entry format, category order, and checklist in `.kiro/steering/changelog-convention-application.md`.
6. THE implementer SHALL NOT edit the dated `v0.0.1` section or write a release date.

## Out of scope

- Tightening the wildcard resources listed in Requirement 2.3 (D8).
- Removing `logs:CreateLogGroup` from the policy. The spec keeps it for parity with the starters (D2).
- Editing `SPEC.md`. PLAN.md section 5 notes that SPEC.md does not mention the lint gate or the documentation.
- Changes to the permissions boundary, the pipeline stack, or any upstream Atlantis template.
