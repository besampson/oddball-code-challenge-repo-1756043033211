# oddball-code-challenge-repo-1756043033211

# Coding Challenge

## Problem Description
Hello, candidate! As a DevOps Engineer at Oddball, you will be expected to contribute to CI/CD pipelines, automate infrastructure provisioning, and ensure high-quality deployment processes. In this challenge, you will build a simple CI/CD pipeline using GitHub Actions, Docker, and Terraform to deploy a sample application to an AWS environment. Your task is to identify and fix issues in the provided starter code files, implement necessary features, and ensure that the pipeline runs smoothly.

## Requirements
1. Fix the bugs in the provided starter files.
2. Implement a GitHub Actions workflow that builds a Docker image for the sample application and deploys it to AWS using Terraform.
3. Ensure that the pipeline is able to run successfully on push to the main branch.
4. Document your process and any assumptions you made during the implementation.

## Technical Specifications
- Use the provided Dockerfile to containerize a simple Node.js application.
- Create a `main.tf` file to define the AWS infrastructure with Terraform, including an ECS service and a related task definition.
- Implement a GitHub Actions workflow in `.github/workflows/ci-cd.yml` to automate the build and deployment process.
- Ensure that your code follows best practices for CI/CD and infrastructure as code.

## Evaluation Criteria
- Correctness: The pipeline must run successfully and deploy the application to AWS.
- Code Quality: The code should be clean, well-organized, and follow best practices.
- Documentation: Clear and concise documentation of your process and decisions made.
- Bug Fixing: Ability to identify and correct issues in the starter files.

## Submission Instructions
1. Fork the provided repository to your own GitHub account.
2. Make your changes and commit them to your fork.
3. Create a pull request to submit your solution.
4. Include a README file in your submission that details your approach and any challenges faced.

## Starter Code Files

### Dockerfile
```dockerfile
# Use Node.js as the base image
FROM node:14

# Set the working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package.json ./
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the application on port 3000
EXPOSE 3000

# Start the application
CMD ["node", "server.js"]
```

### main.tf
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  network_mode            = "bridge"
  requires_compatibilities = ["EC2"]

  container_definitions = <<DEFINITION
[
  {
    "name": "my-app",
    "image": "my-docker-image:latest",
    "memory": 512,
    "cpu": 256,
    "essential": true,
    "portMappings": [
      {
        "containerPort": 3000,
        "hostPort": 3000
      }
    ]
  }
]
DEFINITION
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.arn
  desired_count   = 1
  launch_type     = "EC2"
}
```

### .github/workflows/ci-cd.yml
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Check out code
        uses: actions/checkout@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Build Docker image
        run: |
          docker build -t my-docker-image:latest .

      - name: Push Docker image to AWS ECR
        run: |
          # Login to AWS ECR (make sure to set AWS credentials in GitHub Secrets)
          aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin <your_account_id>.dkr.ecr.us-west-2.amazonaws.com
          docker tag my-docker-image:latest <your_account_id>.dkr.ecr.us-west-2.amazonaws.com/my-docker-image:latest
          docker push <your_account_id>.dkr.ecr.us-west-2.amazonaws.com/my-docker-image:latest

      - name: Deploy to AWS
        run: |
          cd terraform
          terraform init
          terraform apply -auto-approve
```

Good luck, and happy coding!