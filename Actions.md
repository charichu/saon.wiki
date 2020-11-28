Two different workflows are in use: Deployment and Test

### Test
Every pull request to master triggers new tests. The selection of which tests to run is specififed in the workflow and only trigger when changes in the regarding directory occurs

### Deplyoment
The deployment trigges if a merge request is confirmed. Then k8s file has his own deployment file, which builds and pushes on docker and logins into digital ocean to publish the new deployment.

All login credentials are stored within githubs securty settings for secrets.