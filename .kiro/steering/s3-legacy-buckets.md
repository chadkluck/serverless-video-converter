---
inclusion: fileMatch
fileMatchPattern: '**/{template,cfn}*.{yml,yaml}'
---
# S3 Buckets - Legacy Names in This Repository

This file is specific to this repository. For S3 bucket names in this stack, it takes priority over the S3 rules in `naming-conventions-cloudformation-atlantis.md` and `AGENTS.md`.

`AGENTS.md` shows the regional pattern as `<Prefix>-<ProjectId>-<StageId>-<AccountId>-<Region>-an`, without a `<ResourceId>`. Its wording is kept until the migration in #2. Where it differs from the Atlantis pattern, follow the "New buckets" section below.

## Legacy bucket

`VideoSourceBucket` in `application-infrastructure/template.yml` was created in the S3 **global** namespace with this pattern:

```
[<S3BucketNameOrgPrefix>-]<Prefix>-<ProjectId>-<StageId>-<Region>-<AccountId>-src
```

This is an allowed legacy pattern for now. It does not match the Atlantis patterns, and that is expected.

## Rules

- Do not change the name, name pattern, or namespace of `VideoSourceBucket`. Do not add `BucketNamespace` or `BucketNamePrefix` to it. Changing `BucketName` makes CloudFormation replace the bucket. Replacement fails when the bucket holds objects, and the old bucket keeps originals that move to Glacier after 30 days.
- Moving this bucket to the account-regional namespace is a planned migration tracked in [#2](https://github.com/chadkluck/serverless-video-converter/issues/2). Do not do it as part of another change. If a task seems to need it, stop and tell the user.
- The legacy name is built in four places. If any of them must change for another reason, change all four together and keep them identical:
  - `VideoSourceBucket` `BucketName`
  - `LambdaExecutionRole` policy statement `S3ReadObjectTags` (`Resource`)
  - `S3LambdaPermission` `SourceArn`
  - `S3LambdaPermissionLive` `SourceArn`
- `VideoOutputBucket` is a parameter that names buckets owned outside this stack. Do not create, rename, or validate its naming here.

## New buckets

- New buckets use the account-regional namespace: set `BucketNamespace: account-regional` and end the name with `-<AccountId>-<Region>-an`, following `naming-conventions-cloudformation-atlantis.md`.
- The `-<AccountId>-<Region>-an` suffix counts toward the 63-character limit. Check the longest expected name, including `S3BucketNameOrgPrefix`.
- If a new bucket needs to match the legacy pattern instead, ask the user first.
