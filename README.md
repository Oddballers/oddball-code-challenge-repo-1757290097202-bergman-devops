# oddball-code-challenge-repo-1757290097202-bergman-devops

# Coding Challenge

## Problem Description
Welcome, Josh! In this coding challenge, you will be tasked with creating a small DevOps project that simulates the deployment of a web application using CI/CD practices. The challenge will focus on your ability to work with GitHub Actions, Docker, and Terraform, while also ensuring best practices are followed throughout the process.

You will create a GitHub repository that contains the necessary CI/CD pipeline files and an infrastructure setup using Terraform. The goal is to deploy a simple web application that runs in a Docker container and is hosted in an AWS environment. 

## Requirements
1. **GitHub Actions**:
   - Create a GitHub Actions workflow to build a Docker image from a provided Dockerfile and push it to Docker Hub.
   - The workflow should also deploy the Docker image to an AWS ECS cluster.

2. **Docker**:
   - Write a Dockerfile to containerize a simple Node.js web application.
   - Ensure the application runs successfully in the container.

3. **Terraform**:
   - Write Terraform scripts to provision the necessary AWS resources:
     - An ECS cluster
     - An RDS instance (MySQL)
     - An S3 bucket for static file storage
   - Include proper IAM roles and security groups.

4. **Documentation**:
   - Document your CI/CD pipeline and infrastructure setup in a README file within the repository.
   - Provide clear instructions on how to set up and run the project.

## Technical Specifications
- **Languages/Technologies**: 
  - Node.js for the web application
  - Docker for containerization
  - GitHub Actions for CI/CD 
  - Terraform for infrastructure as code
  - AWS (ECS, RDS, S3)
  
- **Repository Structure**:
  ```
  ├── .github
  │   └── workflows
  │       └── ci-cd.yml
  ├── Dockerfile
  ├── app.js
  ├── package.json
  ├── terraform
  │   ├── main.tf
  │   └── variables.tf
  └── README.md
  ```

## Evaluation Criteria
- **Functionality**: 
  - The Docker image builds and runs successfully.
  - The GitHub Actions workflow executes without errors.
  - The Terraform scripts provision the AWS resources correctly.

- **Code Quality**: 
  - Proper use of comments and documentation.
  - Clean and organized code structure.

- **Documentation**: 
  - Clarity and completeness of the README file.

- **Best Practices**: 
  - Following DevOps best practices in CI/CD and infrastructure provisioning.

## Submission Instructions
1. Fork the provided template repository (link will be provided) to your own GitHub account.
2. Complete the challenge by implementing the requirements above.
3. Commit and push your changes to the main branch of your repository.
4. Submit the link to your GitHub repository along with a brief explanation of your approach and any challenges faced during the implementation.

## Starter Code Files

### Dockerfile
```dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and install dependencies
COPY package.json ./
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the application port
EXPOSE 8080

# Command to run the application
CMD [ "node", "app.js" ]
```

### app.js
```javascript
const express = require('express');
const app = express();
const port = process.env.PORT || 8080;

app.get('/', (req, res) => {
    res.send('Hello World!');
});

app.listen(port, () => {
    console.log(`App running at http://localhost:${port}`);
});
```

### ci-cd.yml (GitHub Actions workflow)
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
      - name: Checkout code
        uses: actions/checkout@v2
        
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1
        
      - name: Build and push Docker image
        uses: docker/build-push-action@v2
        with:
          context: .
          push: true
          tags: your-dockerhub-username/your-app:latest

      - name: Deploy to AWS ECS
        run: |
          aws ecs update-service --cluster your-cluster-name --service your-service-name --force-new-deployment
```

### main.tf (Terraform configuration)
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "app-cluster"
}

resource "aws_rds_instance" "app_db" {
  allocated_storage    = 20
  engine             = "mysql"
  engine_version     = "8.0"
  instance_class     = "db.t2.micro"
  name               = "appdb"
  username           = "admin"
  password           = "password123"
  db_subnet_group_name = aws_db_subnet_group.default.name
  vpc_security_group_ids = [aws_security_group.default.id]
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-app-bucket-${uniqid()}"
}
```

### variables.tf
```hcl
variable "app_name" {
  description = "The name of the application"
  type        = string
  default     = "my_app"
}
```

---

Feel free to reach out if you have any questions during the challenge, and good luck!