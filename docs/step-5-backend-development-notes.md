Just as before, the following notes were made by the development team as a documentation of their backend application

Your task is to take out only the relevant commands to be placed in your workflow YAML files.

## Running tests

While in the backend directory, perform the following steps:

```bash
# Install dependencies
pipenv install

# Run the tests
pipenv run test

# Expected output
================================================================== test session starts ==================================================================
platform linux -- Python 3.10.6, pytest-7.2.1, pluggy-1.0.0 -- /home/kirby/.local/share/virtualenvs/backend-AXGg_iGk/bin/python
cachedir: .pytest_cache
rootdir: /home/kirby/udacity/cd12354-build-ci-cd-pipelines-monitoring-and-logging/project/solution/backend
collected 3 items

test_app.py::test_movies_endpoint_returns_200 PASSED                                                                                              [ 33%]
test_app.py::test_movies_endpoint_returns_json PASSED                                                                                             [ 66%]
test_app.py::test_movies_endpoint_returns_valid_data PASSED
```

## Running linter

When there are no linting errors, there won't be any output.

```bash
pipenv run lint
# No output
```

## Build and run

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
docker stop
```

## Deploy Kubernetes Manifests

In order to build the Kubernetes manifests correctly, the team uses kustomize in the following way:

```bash
cd starter/backend/k8s

/# Make sure you're kubeconfig is configured for the EKS cluster, i.e.
/# aws eks update-kubeconfig`

/# Set the image tag to the newer version
/# ℹ️ Don't commit any changes to the manifests that this command introduces

kustomize edit set image backend=<ECR_REPO_URL>:<NEW_TAG_HERE>

/# Apply the manifests to the cluster
kustomize build | kubectl apply -f -
```

## Troubleshooting Tip: EKS Worker Node Not Joining the Cluster

Symptom: kubectl get nodes returns "No resources found", even though your EKS cluster and node group show as Active in AWS, the node group reports no health issues, and the EC2 instance is running and passing its status checks.

Why this happens: When your lab session expires, the lab stops the node's EC2 instance and the node group's Auto Scaling group launches a replacement. If the replacement starts while the session is still expired, the lab's permissions block it from calling ec2:DescribeInstances, which the node needs to configure itself. The node retries for about 10 minutes, then gives up permanently. It will not retry on its own after you start a new session, and nothing in the console reports it as unhealthy.

Confirm the cause: Find the node's instance ID, then check its boot log:

```bash
aws ec2 describe-instances --filters "Name=tag:eks:nodegroup-name,Values=udacity" "Name=instance-state-name,Values=running" --query "Reservations[].Instances[].InstanceId" --output text aws ec2 get-console-output --instance-id <INSTANCE_ID> --latest --output text ​
```

If the output contains

```bash
not authorized to perform: ec2:DescribeInstances with an explicit deny in a service control policy
```
, this tip applies.

To fix it: With your lab session active, terminate the stuck instance:

`aws ec2 terminate-instances --instance-ids <INSTANCE_ID> ​`

The node group automatically launches a new instance, which configures itself during the active session. After about 2 to 3 minutes, run kubectl get nodes again. The new node should show as Ready. You do not need to delete or recreate the node group.

To avoid it going forward: Complete the EKS portions of the project within a single lab session, and check the remaining session time before running terraform apply. If a session does expire while your cluster exists, check kubectl get nodes first thing after starting a new session, and apply the fix above if needed.

## IMPORTANT NOTE

To avoid depleting your AWS credits, tear down your AWS resources after implementing your project.

- Delete the resources manually if you created them directly from AWS console.
- If you created these resources via Terraform, run the following code from the setup/terraform directory:
- `terraform destroy`
