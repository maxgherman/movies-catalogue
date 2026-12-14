# Project Overview

## Design and Implement a CI/CD pipeline using GitHub Actions.

You've been brought on as the DevOps resource for a development team that manages a web application that is a catalog of Movie Picture movies. GitHub Actions will be used to accelerate their release cycle.

## Your Tasks

- Review the team's existing local build process for the frontend and backend applications.
- Create GitHub Actions workflows that perform the necessary Continuous Integration steps on the frontend and backend applications:
  - lint
  - test
  - build (runs only after lint and test succeed)
- Create workflows that deploy the frontend and backend applications to the Amazon EKS cluster you provision in Step 3: Setup CD Environment.
- Verify the deployment by confirming the frontend displays the list of movies from the backend.

## Project Requirements

The pipeline will automate the testing, building, and deployment process for the provided backend and frontend applications. You will need to:

- Define the steps for the pipeline and create the necessary workflows in GitHub Actions.
- Configure each workflow to trigger on the required events: pull requests against the main branch for Continuous Integration, pushes to the main branch for Continuous Deployment, and manual runs for both.
- Define the necessary jobs and steps for each workflow, including:
  - linting and running unit tests,
  - building the application as a Docker image, and
  - deploying to the Kubernetes cluster.
- Ensure the pipeline stops on failure: a failed lint or test job must prevent the build job from running, and a failed build must prevent deployment. Failures are reported through the workflow run status in GitHub Actions.
- Test and make any necessary adjustments to meet the project requirements.

The result will be a fully automated CI/CD pipeline that streamlines the development process and improves the efficiency and reliability of a software application.

Review the project rubric for explicit detail on how your project will be evaluated.
