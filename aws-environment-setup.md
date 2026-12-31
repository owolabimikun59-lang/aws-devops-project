# AWS environment setup

I used the IAM user `project-user` with MFA. The AWS CLI was run in AWS CloudShell, so no long-term access keys were created.

```
aws sts get-caller-identity
```

Policies: AmazonEC2FullAccess (used for a separate project), AmazonS3FullAccess, AWSCloudShellFullAccess, AWSCodeBuildAdminAccess, AWSCodeCommitPowerUser, AWSCodePipeline_FullAccess, CloudWatchLogsReadOnlyAccess, IAMFullAccess and IAMUserChangePassword. AWSCodeCommitFullAccess was added afterwards, only to delete the repository.

These are broad for a learning exercise. In production I would use least-privilege policies.

![01-cli-identity](screenshots/01-cli-identity.png)
![10-iam-permissions](screenshots/10-iam-permissions.png)
