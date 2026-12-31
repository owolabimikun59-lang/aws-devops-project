# CodePipeline

Pipeline `devops-pipeline`:

1. **Source:** CodeCommit `devops-project`, branch `main`
2. **Build:** CodeBuild `devops-build`
3. **Deploy:** extract the build artifact to the S3 bucket `devops-project-deploy-owolabi-2026`

## Automatic trigger

An EventBridge rule detects changes to `main` and starts the pipeline. The run for "Merge feature/update-page" was started by that rule, not by hand.

![06-pipeline-success](screenshots/06-pipeline-success.png)
![07-automatic-trigger](screenshots/07-automatic-trigger.png)
![09-s3-deploy](screenshots/09-s3-deploy.png)
