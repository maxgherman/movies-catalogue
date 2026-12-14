The starter code for this project is contained in the following GitHub repository: github.com/udacity/cd12354-Movie-Picture-Pipeline(opens in a new tab)

You will need to fork the project repository to work on the project.

## Dependencies

We highly encourage using the Udacity Project Workspace to complete the final course project; however, if you chose to work locally, the following is a list of required dependencies.

All of the tools below will be available in the workspace

- docker(opens in a new tab) - Used to build the frontend and backend applications
- kubectl(opens in a new tab) - Used to apply the kubernetes manifests
- pipenv(opens in a new tab) - Used for managing Python version and dependencies
- nvm(opens in a new tab) - Used for managing NodeJS versions
- tfswitch(opens in a new tab) Used for managing Terraform versions
- kustomize(opens in a new tab) Used for building the Kubernetes manifests dynamically in the CI environment
- jq(opens in a new tab) for parsing JSON more easily on the command line

Note that local development issues are not supported.

## AWS Permissions

See the following page for instructions

## Build and Run

For local development without docker, the developers use the following commands to build and run the backend application:

```bash
cd starter/backend

# Install dependencies
pipenv install

# Run application
pipenv run serve
```

For production deployments, the team uses the following commands to build and run the Docker image.

```bash
cd starter/backend

# Build the image
docker build --tag mp-backend:latest .

# Run the image
docker run -p 5000:5000 --name mp-backend -d mp-backend

# Check the running application
curl http://localhost:5000/movies

# Review logs
docker logs -f mp-backend

# Expected output
{"movies":[{"id":"123","title":"Top Gun: Maverick"},{"id":"456","title":"Sonic the Hedgehog"},{"id":"789","title":"A Quiet Place"}]}

# Stop the application
docker stop mp-backend
```
