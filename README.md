# payments-api

The application repo. Its CI pipeline releases a new version by writing the commit SHA as the image tag into [`payments-gitops`](https://github.com/richardfan1126-sandbox/payments-gitops). Two workflows do the same job with different credentials: `bump-with-deploy-key.yml` uses a deploy key stored as a secret, and `bump-with-github-app.yml` uses a GitHub App token obtained through a workload federation policy, with no stored secret.
