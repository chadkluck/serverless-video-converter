# Tasks: Update CloudWatch Logs permissions for the log group ARN change

> **Spec**: [SPEC.md](SPEC.md)
> **Plan**: [PLAN.md](PLAN.md) (locked 2026-12-28)
> **Requirements**: [requirements.md](requirements.md)
> **Design**: [design.md](design.md)
> **Version**: v0.0.2 (unreleased)

Record command output, exit codes, and verification results in [Notes](#notes) at the end of this file. Do not write account IDs, profile names, or email addresses anywhere in this file.

## Tasks

- [ ] 1. Capture the pre-change lint baseline
  - [ ] 1.1 Install the pinned linter in a local virtual environment outside the repository (or in an ignored directory): `pip install cfn-lint==1.48.1`. Confirm with `cfn-lint --version`.
    - _Requirements: 7.1_
  - [ ] 1.2 Save the current template: `git show HEAD:application-infrastructure/template.yml > /tmp/template-before.yml`.
    - _Requirements: 7.4_
  - [ ] 1.3 Run `cfn-lint /tmp/template-before.yml` and `sam validate --lint --template-file /tmp/template-before.yml`. If `sam validate` asks for a region, add `--region` and `--profile` with the profile resolved from `../.gitconfig`. Record each command, exit code, and findings under Notes > Baseline.
    - _Requirements: 7.3, 7.4_

- [ ] 2. Split the logging statement in `application-infrastructure/template.yml`
  - [ ] 2.1 In `LambdaExecutionRole`, policy `${Prefix}-${ProjectId}-${StageId}-ExecutionPolicy`, replace the `LambdaAccessToWriteLogs` statement in place with the three-line comment and the `LambdaAccessToWriteLogStreams` and `LambdaAccessToCreateLogGroup` statements from design section 2.2. Copy the text from SPEC.md Requirement 1 character for character and adjust only the leading indentation (10 spaces before `-`). Keep the blank line before `- Sid: PassMediaConvertRole`.
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_
  - [ ] 2.2 Do not edit any other statement, `MediaConvertRole`, `SubmitJobFunction`, `AppLogGroup`, or any role property outside the policy document. Do not add a `Condition` or `!If`.
    - _Requirements: 2.1, 2.2, 2.3, 4.1, 4.2_
  - [ ] 2.3 Check the diff by hand:
    - `git diff application-infrastructure/template.yml` shows only the replaced statement and the added comment.
    - `grep -n 'logs:' application-infrastructure/template.yml` lists exactly `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents`, each once.
    - `grep -nw 'LambdaAccessToWriteLogs' application-infrastructure/template.yml` finds nothing.
    - Both log resources refer to `AppLogGroup` only.
    - _Requirements: 1.1, 2.1, 3.1, 3.2, 3.3_

- [ ] 3. Fix the build-script requirements path and add the lint gate
  - [ ] 3.1 Create `application-infrastructure/build-scripts/requirements.txt` containing the single line `cfn-lint==1.48.1` and a trailing newline.
    - _Requirements: 5.1_
  - [ ] 3.2 In the `install` phase of `application-infrastructure/buildspec.yml`, replace the block that checks `build-scripts/requirements.txt` with the block from design section 3.2. The comment, existence check, `pip install` path, and both `echo` messages name `application-infrastructure/build-scripts/requirements.txt`. Keep the `else` branch that skips and continues.
    - _Requirements: 5.2, 5.3, 5.4_
  - [ ] 3.3 In the `build` phase, insert the two comment lines and `cfn-lint --non-zero-exit-code error template.yml` from design section 3.3 after `python3 ./build-scripts/update_template_configuration.py template-configuration.json` and before `aws cloudformation package`. Do not install the SAM CLI and do not change any other phase.
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 4.3_
  - [ ] 3.4 Confirm `buildspec.yml` still parses as YAML (for example `python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" application-infrastructure/buildspec.yml`) and that the build-phase order matches design section 3.3.
    - _Requirements: 6.1_

- [ ] 4. Validate the template locally
  - [ ] 4.1 From the repository root, run the three commands in design section 6.1 against `application-infrastructure/template.yml` with `cfn-lint==1.48.1`:
    - `cfn-lint --non-zero-exit-code error application-infrastructure/template.yml` must exit 0.
    - `cfn-lint application-infrastructure/template.yml`
    - `sam validate --lint --template-file application-infrastructure/template.yml` (add `--region` and `--profile` if needed; never write the profile into a file)
    - _Requirements: 7.1, 7.2_
  - [ ] 4.2 Compare the plain `cfn-lint` and `sam validate --lint` findings with the baseline from task 1.3. Fix any new finding, or stop and report it to the owner before continuing.
    - _Requirements: 7.4_
  - [ ] 4.3 Record each command, exit code, and findings under Notes > Local validation.
    - _Requirements: 7.3_

- [ ] 5. Write the architecture and deployment pages
  - [ ] 5.1 Before writing, re-read `application-infrastructure/template.yml`, `application-infrastructure/buildspec.yml`, the two build scripts, and `README.md`, so the pages describe only what they show.
    - _Requirements: 9.7_
  - [ ] 5.2 Create `ARCHITECTURE.md` at the repository root with the sections in design section 4.2: overview, event flow (including the `s3:ObjectCreated:*`, `uploads/`, `.mp4` filter and the `VideoOutputBucket` object tag), resources table, IAM statements by Sid with the two-ARN-form explanation, naming (legacy source bucket name and a link to issue #2 as planned work), and related links.
    - _Requirements: 9.1, 9.6, 9.7, 9.9_
  - [ ] 5.3 Create `DEPLOYMENT.md` at the repository root with the sections in design section 4.3: deployment through the Atlantis pipeline (pointing to the README "Deployment Using 63Klabs Atlantis" section), branch-to-stage mapping and merge order, build phases including the lint gate and the deliberate pin upgrade, stage differences from `IsProduction`, `CreateAlarms`, and `IsNotDevelopment`, and rollback by revert. Do not copy the README "Deployment Without 63Klabs Atlantis" section or any console steps.
    - _Requirements: 9.2, 9.7, 9.8, 9.9_

- [ ] 6. Write the audience pages
  - [ ] 6.1 Create `docs/admin-ops/README.md` with the content in design section 4.4: roles and permissions summary (linking to `ARCHITECTURE.md`), `AppLogGroup` naming and retention parameters with their defaults and deletion policies, the April 26, 2027 change and the in-place update, the permissions boundary note, and the production alarm with the email confirmation note.
    - _Requirements: 9.3, 9.7, 9.8, 9.9_
  - [ ] 6.2 Create `docs/developer/README.md` with the content in design section 4.5: repository layout, what each build script does, running the pinned `cfn-lint` locally (with `sam validate --lint` as an optional second check), the spec-driven process with links to `CONTRIBUTING.md` and `AGENTS.md`, and links to `docs/README-Ideas-For-Extending.md` and `docs/README-Watermarking.md`.
    - _Requirements: 9.4, 9.6, 9.7, 9.9_
  - [ ] 6.3 Read the README "Configuration" and "Handle Multiple VideoOutputBuckets" sections, then create `docs/end-user/README.md` with the content in design section 4.6: submitting a video with placeholder commands, choosing an output bucket with the `VideoOutputBucket` tag, where output is written, the one-sentence cost note, and a link to `docs/README-Watermarking.md`.
    - _Requirements: 9.5, 9.6, 9.7, 9.9_
  - [ ] 6.4 Review all five new pages:
    - Every relative link resolves to an existing file.
    - `docs/README-Watermarking.md` and `docs/README-Ideas-For-Extending.md` were not moved or edited.
    - `grep -nE '[0-9]{12}|@[A-Za-z0-9.-]+\.[a-z]{2,}|--profile [^<]'` on the new files finds no account IDs, email addresses, or real profile names.
    - No claim goes beyond the template, buildspec, build scripts, or README.
    - _Requirements: 9.6, 9.7, 9.8, 9.9_

- [ ] 7. Verify logging in the test stage
  - [ ] 7.1 Hand off to the owner: the owner merges to `test` and uploads a short `.mp4` to the `uploads/` prefix of the test source bucket. The agent does not merge, push, upload, invoke the function, or start MediaConvert jobs. Wait for the owner to confirm both steps.
    - _Requirements: 8.1_
  - [ ] 7.2 Confirm the test-stage build passed and its log shows the `cfn-lint` command ran with exit 0, from the owner's report or read-only `aws codebuild list-builds-for-project` and `aws codebuild batch-get-builds`.
    - _Requirements: 8.2_
  - [ ] 7.3 Get the completion time of the test stack update, from the owner or read-only `aws cloudformation describe-stack-events`.
    - _Requirements: 8.4_
  - [ ] 7.4 Run read-only `aws logs describe-log-streams --log-group-name /aws/lambda/<Prefix>-<ProjectId>-test-SubmitJobFunction --order-by LastEventTime --descending --max-items 5` and `aws logs filter-log-events --log-group-name <same> --start-time <deploy time in ms>`. The check passes only when a log stream has events timestamped after the deploy time.
    - _Requirements: 8.3, 8.4_
  - [ ] 7.5 Every AWS CLI command in tasks 7.2 to 7.4 includes `--profile` with the profile resolved from `../.gitconfig` (and `--region` if needed). If the SSO session has expired, ask the owner to run `aws sso login` and wait. Record the result under Notes > Test-stage verification without account IDs or profile names.
    - _Requirements: 8.5, 8.6_

- [ ] 8. Update `CHANGELOG.md`
  - [ ] 8.1 Repeat the version lookup from `.kiro/steering/changelog-convention-application.md`. If the newest heading is no longer `## v0.0.2 (unreleased)`, or there is more than one `(unreleased)` heading, stop and ask the owner.
    - _Requirements: 10.1_
  - [ ] 8.2 Under `## v0.0.2 (unreleased)`, leave the two existing uncategorized bullets as they are. Below them, add `### Fixed` with the `template.yml` entry and `### Added` with the lint gate and documentation entries, using the drafts in design section 5. Do not edit `v0.0.1 (2025-11-25)`, write a date, or add intro text.
    - _Requirements: 10.2, 10.3, 10.4, 10.6_
  - [ ] 8.3 Check the entries against the convention's "Before finishing" checklist. Confirm the spec link points to `.kiro/specs/0-0-2-cloudwatch-logs-log-group-arn/` and the issue link is `63Klabs/atlantis-starter-01-basic-apigw-lambda-py#7`.
    - _Requirements: 10.5_

## Notes

### Baseline (task 1.3)

| Command | Exit code | Findings |
|---------|-----------|----------|
| `cfn-lint /tmp/template-before.yml` | | |
| `sam validate --lint --template-file /tmp/template-before.yml` | | |

### Local validation (task 4.3)

| Command | Exit code | Findings | New vs baseline |
|---------|-----------|----------|-----------------|
| `cfn-lint --non-zero-exit-code error application-infrastructure/template.yml` | | | |
| `cfn-lint application-infrastructure/template.yml` | | | |
| `sam validate --lint --template-file application-infrastructure/template.yml` | | | |

### Test-stage verification (task 7.5)

| Check | Result |
|-------|--------|
| Test build succeeded, `cfn-lint` step exit 0 | |
| Test stack update completed at (UTC) | |
| Log stream with events after deploy time | |
