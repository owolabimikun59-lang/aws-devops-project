# CodeBuild project

- Project: `devops-build`
- Environment: on-demand EC2, container, `aws/codebuild/amazonlinux-x86_64-standard:6.0`
- Service role: `codebuild-devops-build-service-role`
- Buildspec: `buildspec.yml` (install, build, post_build) on Node.js 22
- Build phase: syntax check and test
- Artifacts: stored by CodePipeline in the S3 bucket `devops-project-artifacts-owolabi-2026`
- Logs: CloudWatch

## Troubleshooting

The first pipeline run failed at Build because the CodeBuild project had not been saved. I created it, gave its role access to the artifact bucket and retried the stage.

![04-codebuild-history](screenshots/04-codebuild-history.png)
![05-build-log-test-passed](screenshots/05-build-log-test-passed.png)
![08-s3-artifacts](screenshots/08-s3-artifacts.png)
