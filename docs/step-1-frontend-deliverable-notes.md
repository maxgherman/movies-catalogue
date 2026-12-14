# Frontend Deliverables

> The following lists provide you with the deliverables for the frontend application of this project. For more details on how to do each item, please read Step 3: Setup CD Environment and Step 4: Frontend Development Notes. The frontend is a React application written in JavaScript. It is built and tested with Node.js and npm.

## A Continuous Integration workflow file that:

- Is triggered on pull_request events against the main branch,
  - Only when code in the frontend application changes
- Can be run on-demand (i.e., manually without needing to push code)
- Runs the following tasks in parallel:
  - Runs a linting job that fails if the code doesn't adhere to ESLint rules
  - Runs a test job that fails if the test suite doesn't pass
  - Read the development notes to find out how to run the test and linting jobs
- Runs a build job only if the lint and test jobs succeed (use the needs directive).
  - The build job can be done by building the provided Dockerfile in the starter/frontend directory. Read the development notes to get the relevant commands.
  - The build job does not need to run the tests again. The needs directive already ensures it only runs after the test job passes.

## A Continuous Deployment workflow file that:

- Is triggered on push events against the main branch,
  - Only when code in the frontend application changes
- Can be run on-demand (i.e., manually without needing to push code)
- Accomplishes the following tasks:
  - Test
  - Build
    - Run after tests succeed
    - Tag the built Docker image with the git SHA (use the GitHub context)
    - Set REACT_APP_MOVIE_API_URL to the URL of your deployed backend service
  - Deploy to the Kubernetes cluster:
    - Push the image to ECR
    - Apply the Kubernetes manifests using the image tag from build
    - The relevant commands to deploy to Kubernetes are available in the development notes
