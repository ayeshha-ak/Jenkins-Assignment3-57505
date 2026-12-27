# Jenkins-Assignment3-57505

Single-page website for a fictional company, NovaSoft Solutions. It is deployed to a local Nginx container by a Jenkins Pipeline.

## Files

- `index.html`: the website, with embedded CSS and a visible release label
- `README.md`: this file

## Prerequisites

- Docker Desktop in Linux-container mode
- A Jenkins container with the Pipeline and Git plugins, on port 8080
- An Nginx container on port 9090
- A GitHub account and internet access

## Deployment method

1. Jenkins checks out the `main` branch.
2. Jenkins checks that `index.html` exists, is not empty and contains the heading `NovaSoft Solutions`.
3. Jenkins copies `index.html` to `/var/jenkins_home/assignment3-site` using a temporary file and a rename.
4. Nginx serves that folder through a read-only volume mount.

If verification fails, nothing is deployed and the previous page stays online.

## Expected local URL

http://localhost:9090
