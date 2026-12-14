Use this project rubric to understand and assess the project criteria.

## Build CI Pipeline for Frontend

### Criteria
Build a Continuous Integration pipeline for the frontend application using GitHub Actions. The pipeline should be configured to meet the team's needs, fulfilling the requirements of linting, testing, and building the application on every pull request against the main branch.

Ensure the workflow is named Frontend Continuous Integration and the file is called frontend-ci.yaml.

## Submission Requirements
There should be a file called .github/workflows/frontend-ci.yaml at the root of the project.

The following jobs should be present:

LINT JOB: There should be a job in the workflow that runs linting. The job should have these steps:

- Checkout code
- Setup Node.js
- Dependency caching before dependency install (either the actions/cache action or the built-in cache option of actions/setup-node is acceptable)
- Install dependencies
- Run the npm run lint command

TEST JOB: There should be a job in the workflow that runs the tests. The job should have these steps:

- Checkout code
- Setup Node.js
- Dependency caching before dependency install (either the actions/cache action or the built-in cache option of actions/setup-node is acceptable)
- Install dependencies
- Run the npm test command

The two jobs above should run in parallel.

BUILD JOB: This job should only run after the lint and test jobs succeed (the student has to use the needs syntax). The job should have these steps:

- Checkout code
- Setup Node.js
- Dependency caching before dependency install (either the actions/cache action or the built-in cache option of actions/setup-node is acceptable)
- Install dependencies
- Build the application using Docker, passing the REACT_APP_MOVIE_API_URL environment variable with --build-arg
- Running the tests again in the build job is optional and not required. The needs dependency on the test job already ensures the build only runs after the tests pass.

Triggers and results:

- The pipeline should be executed automatically on pull_request events against the main branch
- The pipeline should be able to be run manually (workflow_dispatch)
- The pipeline should run without errors, with all tests passing and no failures in any of the steps

## Build CI Pipeline for Backend

### Criteria
Build a Continuous Integration pipeline for the backend application using Github Actions. The pipeline should be configured to meet the team's needs, fulfilling the requirements of linting, testing, and building of the application on every pull request against the main branch.

Ensure the workflow is named "Backend Continuous Integration" and the file should be called "backend-ci.yaml"

## Submission Requirements
- There should be a file called .github/workflows/backend-ci.yaml at the root of the project.
- There should be a job in the workflow that runs linting (pipenv run lint, which runs flake8).
- There should be a job in the workflow that runs the tests (pipenv run test).
- The lint and test jobs should run in parallel.
- The lint and test jobs should both complete successfully before the build job runs (the student has to use the needs syntax).
- There should be a build job that builds the application using Docker.
- Running the tests again in the build job is optional and not required.
- The pipeline should be executed automatically on pull_request events against the main branch.
- The pipeline should also be able to be run manually (workflow_dispatch).
- The pipeline should run without errors, with all tests passing and no failures in any of the steps.

## Build CD Pipeline for Frontend

### Criteria
Build a Continuous Deployment pipeline for the frontend application using Github Actions. The pipeline should be configured to meet the team's needs, fulfilling the requirements of linting, testing, building and deploying of the application on every merge to the main branch.

Ensure the workflow is named "Frontend Continuous Deployment" and the file should be called "frontend-cd.yaml"

###  Submission Requirements
- There should be a file called .github/workflows/frontend-cd.yaml at the root of the project.
- There should be a job in the workflow that runs linting and passes.
- There should be a job in the workflow that runs the tests and passes.
- There should be a job that builds the application using Docker only after linting and testing complete (use the needs directive).
- The build should use --build-arg so the application is built with the REACT_APP_MOVIE_API_URL environment variable, set to the URL of the deployed backend.
- There should be a step that configures AWS credentials from GitHub Secrets (for example, using the aws-actions/configure-aws-credentials action). Credentials must not be hard-coded.
- There should be a step that uses the aws-actions/amazon-ecr-login action to log in to ECR.
- There should be a step that pushes the Docker image to ECR in the AWS account.
- There should be a step that deploys the application to the EKS cluster using kubectl (for example, kustomize build | kubectl apply -f -).
- The pipeline should be executed automatically on pushes to the main branch.
- The pipeline should be able to be run manually (workflow_dispatch) for verification purposes.
- The pipeline should run without errors, with all tests passing and no failures in any of the steps.

Automatic FAIL conditions

- AWS credentials are hard-coded anywhere in any of the pipelines = FAIL
- Any of the pipelines fail to run or have failed steps = FAIL
- Any of the pipelines can pass when there's a test failure (for example, the build or deploy job does not depend on the test job through needs) = FAIL
- The Docker image doesn't get uploaded to ECR = FAIL
- The application isn't successfully running on the cluster = FAIL (the frontend should display the list of movies from the backend, which confirms REACT_APP_MOVIE_API_URL was passed correctly)

Submit a working URL or screenshots showing the frontend application is functioning.

## Build CD Pipeline for Backend

### Criteria
Build a Continuous Deployment pipeline for the backend application using Github Actions. The pipeline should be configured to meet the team's needs, fulfilling the requirements of linting, testing, building and deploying of the application on every merge to the main branch.

Ensure the workflow is named "Backend Continuous Deployment" and the file should be called "backend-cd.yaml"

### Submission Requirements
- There should be a file called .github/workflows/backend-cd.yaml at the root of the project.
- There should be a job in the workflow that runs linting.
- There should be a job in the workflow that runs the tests.
- There should be a job that builds the application using Docker only after linting and testing complete (use the needs directive).
- There should be a step that configures AWS credentials from GitHub Secrets (for example, using the aws-actions/configure-aws-credentials action). Credentials must not be hard-coded.
- There should be a step that uses the aws-actions/amazon-ecr-login action to log in to ECR.
- There should be a step that pushes the Docker image to ECR in the AWS account.
- There should be a step that deploys the application to the Kubernetes cluster using kubectl (for example, `kustomize build | kubectl apply -f -`).
- The pipeline should be executed automatically on pushes to the main branch.
- The pipeline should be able to be run manually (workflow_dispatch) for verification purposes.
- The pipeline should run without errors, with all tests passing and no failures in any of the steps.

Automatic FAIL conditions

- AWS credentials are hard-coded anywhere in any of the pipelines = FAIL
- Any of the pipelines fail to run or have failed steps = FAIL
- Any of the pipelines can pass when there's a test failure (for example, the build or deploy job does not depend on the test job through needs) = FAIL
- The Docker image doesn't get uploaded to ECR = FAIL
- The application isn't successfully running on the cluster = FAIL

Submit a working URL or screenshot showing that the backend API returns the list of movies (for example, http://<backend-load-balancer>/movies).

## Suggestions to Make Your Project Stand Out

- Create a reusable composite action to remove repeated steps. Setting up Node.js, restoring the cache, and installing dependencies is repeated across the lint, test, and build jobs. Move those steps into a composite action (for example, .github/actions/setup-frontend/action.yml) and call it from each job.
- Speed up Docker builds with layer caching. Use docker/setup-buildx-action and docker/build-push-action with the GitHub Actions cache (cache-from: type=gha and cache-to: type=gha,mode=max), so unchanged layers aren't rebuilt on every run.
- Report pipeline results back to the team. For example, post a comment on the pull request with the lint and test results, or send a notification (such as a Slack message) when a deployment succeeds or fails.
- Add a post-deployment smoke test. After deploying, wait for the rollout to finish (kubectl rollout status) and call the application's URL (for example, the backend's /movies endpoint) so the workflow fails if the new version isn't actually serving traffic.
