# CodeCommit repository

Repository `devops-project`, cloned over HTTPS with the AWS CLI credential helper:

```
git config --global credential.helper '!aws codecommit credential-helper $@'
git config --global credential.UseHttpPath true
git clone https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/devops-project
```

## Branching strategy

`main` is the releasable branch and triggers the pipeline. Changes are made on `feature/*` branches and merged with `--no-ff` to keep the history visible.

```
git checkout -b feature/update-page
git commit -am "Update page"
git push -u origin feature/update-page
git checkout main
git merge --no-ff feature/update-page -m "Merge feature/update-page"
git push origin main
```

![02-codecommit-repo](screenshots/02-codecommit-repo.png)
![03-branching-git-log](screenshots/03-branching-git-log.png)
