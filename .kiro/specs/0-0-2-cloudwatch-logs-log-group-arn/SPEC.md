# Update CloudWatch Logs permissions for the log group ARN change

## Background

AWS is changing how Amazon CloudWatch Logs authorizes IAM actions. Starting April 26, 2027, IAM statements that authorize log group actions must use a log group ARN (`arn:aws:logs:<region>:<account-id>:log-group:<name>`). Today a log stream ARN (ending in `:*` or `:log-stream:<name>`) also grants log group actions. After the change it will not.

Only four actions stay scoped to log streams: `logs:PutLogEvents`, `logs:GetLogEvents`, `logs:CreateLogStream`, and `logs:DeleteLogStream`. `logs:CreateLogGroup` is a log group action.

`Fn::GetAtt <LogGroup>.Arn` on an `AWS::Logs::LogGroup` returns the log stream form (ending in `:*`). `Ref <LogGroup>` returns the log group name.

Reference: CloudWatch Logs identity-based policy examples (Example 3c) in the AWS documentation.

## Context

- Upstream issue: [63Klabs/atlantis-starter-01-basic-apigw-lambda-py#7](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py/issues/7), "CloudWatch Logs IAM action changes from AWS".
- Related: 63Klabs/atlantis-sam-templates#12 (developer advisory planned at `docs/end-user/cloudwatch-logs-log-group-arn-change.md`) and 63Klabs/atlantis-starter-02-apigw-lambda-cache-data-nodejs#15 (same change for starter 02).
- Reference implementation: `application-infrastructure/template.yml` on `main` of [atlantis-starter-01-basic-apigw-lambda-py](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py/blob/main/application-infrastructure/template.yml), `LambdaExecutionRole`, which already contains the fix.

## Affected statement

`application-infrastructure/template.yml`, `LambdaExecutionRole` (around line 342) grants a log group action on a log stream ARN:

```yaml
- Sid: LambdaAccessToWriteLogs
  Action:
  - logs:CreateLogGroup
  - logs:CreateLogStream
  - logs:PutLogEvents
  Effect: Allow
  Resource: !GetAtt AppLogGroup.Arn
```

`!GetAtt AppLogGroup.Arn` ends in `:*`, so after the change `logs:CreateLogGroup` is no longer granted.

## Requirements

1. Split the statement into two statements, matching the Starter 01 reference implementation, including its explanatory comment:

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

2. Check every other IAM statement in `application-infrastructure/template.yml` (including `MediaConvertRole`) for CloudWatch Logs log group actions scoped to a log stream ARN, and apply the same pattern where found.
3. Keep least privilege. Do not broaden actions or resources beyond what the current statement grants.
4. Do not modify upstream Atlantis platform templates.

## Acceptance criteria

- The template passes `sam validate --lint` (or the repository's existing template checks).
- The updated policy grants only `logs:CreateLogStream` and `logs:PutLogEvents` on the log stream ARN, and only `logs:CreateLogGroup` on the log group ARN.
- After deployment through the pipeline to the test stage, `SubmitJobFunction` still writes logs to `AppLogGroup`.
- `CHANGELOG.md` has an entry under `v0.0.2 (unreleased)`, and other documentation listed in `AGENTS.md` section 9 is updated where it describes these permissions.
