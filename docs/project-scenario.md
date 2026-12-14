# Movie Picture Pipeline

You are the DevOps engineer for a development team that manages a web application that is a catalog of Movie Picture movies. The team needs to automate its development workflows to accelerate its release cycle. You will use GitHub Actions to automate testing, building, and deploying the applications to an Amazon EKS Kubernetes cluster that you create in Step 3: Setup CD Environment.

The team's project consists of 2 applications:

- A frontend UI written in JavaScript, using the React framework.
- A backend API written in Python, using the Flask framework.

Within the starter directory in the Project Workspace page, you'll find two folders, one named frontend and one named backend, where each application's source code is maintained.

Use the team's Deliverable Notes (Steps 1 & 2) and the information contained on the following pages to create CI/CD pipelines that meet the team's needs.

Instructions are also contained in the README found in Project Workspace.

The starter code for this project is contained in the Project Workspace.

To work on the project, you will need to:

- Create a new public GitHub repository under your own account. Leave it empty (no README, .gitignore, or license). You will submit this repository's URL for review.
- Initialize a Git repository in the Project Workspace using workspace as the root directory, and name the default branch main, since the workflows are triggered by pull requests and pushes to main: git init -b main If the workspace is already a Git repository, run git remote -v first. If origin points to a repository you don't own, point it to yours with git remote set-url origin <YOUR_REPO_URL>.
  - Add a .gitignore file at the repository root before your first commit, so Terraform working files and state are never pushed:
  `.terraform/ *.tfstate *.tfstate.* node_modules/`

The .terraform/ folder contains the AWS provider binary (several hundred MB), which GitHub rejects, and state files contain details of your AWS resources.

- Add the workspace files to your new GitHub repository. Use the previous lessons as a guide, or follow these GitHub directions(opens in a new tab).
- Create a CloudFormation template to create the necessary resources, or use the provided Terraform manifest. The Terraform files are provided in the Project Workspace setup directory.

## After implementing your project, tear down your AWS resources

- First, delete the Kubernetes services so the load balancers they created are removed: kubectl delete svc frontend backend If you skip this step, the load balancers can block the deletion of the VPC.
- Then remove the remaining resources:
  - From the AWS console, if you used CloudFormation.
  - From the setup/terraform directory, run terraform destroy, if you used Terraform.
