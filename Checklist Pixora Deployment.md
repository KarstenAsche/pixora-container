---
toc_max_heading_level: 4
sidebar_position: 2
tags:
  - project
  - automation
  - pixora
  - deployment
  - checklist
sidebar_label: Description
description: An editable, copyable checklist with all tasks for the Pixora deployment project.
---

# Pixora Deployment - Checklist

Please work through every item before submitting this project. If you added anything beyond these requirements, mention it briefly so your mentor can review it when needed.

The Pixora containerization project must be completed and approved before you begin this checklist. Use the approved `Containerfile` or `Dockerfile` and Compose file from that project.

## 1. Repository

### Workflow files

- [x] A workflow runs tests for pull requests targeting the repository’s default branch.
- [x] The test workflow runs again when a new commit is pushed to the pull request.
- [x] A build workflow builds an image for pull-request updates targeting the default branch.
- [x] A build workflow builds an image when a branch is merged into the default branch.
- [x] A build workflow builds an image when a Git tag is created and pushed.
- [x] Tests run successfully before an image is published.
- [x] Images are published to the GitHub Container Registry (GHCR).
- [x] Every Git tag creates an image tag with the same release version.
- [x] No workflow creates or publishes a `latest` tag.
- [x] Image naming is consistent and documented.

### Deployment workflow

- [x] The deployment workflow is available only for Git-tag releases.
- [x] Deployment must be started manually by a developer.
- [x] The workflow transfers the approved Compose file to your own Cloud Server or Cloud VM.
- [x] The workflow creates the required remote environment file if it does not exist.
- [x] An existing remote environment file is preserved and is not overwritten unintentionally.
- [x] The remote machine authenticates to GHCR with a suitable read-only package credential where possible.
- [x] The workflow pulls the image belonging to the selected Git tag.
- [x] The workflow starts or updates the Compose setup on your own Cloud Server or Cloud VM.
- [x] The workflow fails clearly when transfer, authentication, image pull, or startup fails.
- [x] A post-deployment health check or smoke test is performed.

### Cloud Server or Cloud VM

- [x] Your own Cloud Server or Cloud VM has Docker and Docker Compose installed.
- [x] A dedicated deployment user is available.
- [x] Required firewall rules and application ports are configured.
- [ ] GitHub Actions can reach the machine using the configured SSH address and credentials.
- [x] The deployed service is reachable through the configured address, port, or reverse proxy.
- [x] You know how to roll back by deploying an earlier Git-tagged image.

## 2. Documentation

- [x] The README explains the test, build, publish, and deployment workflows.
- [x] The required GitHub secrets and protected environment settings are documented by name and purpose.
- [x] The image name and tag format are documented.
- [x] The manual deployment procedure is documented step by step.
- [x] The remote environment-file behavior is documented.
- [x] The post-deployment health check is documented.
- [x] The rollback procedure is documented.
- [x] The documentation contains links to useful workflow runs or other evidence.

## 3. Hints

### General hints

- [x] Use the repository’s default branch dynamically where practical, or document the assumption clearly.
- [x] Treat the Git tag as the release identity and pass that exact version through publishing and deployment.
- [x] Test pull-request, merge, tag, and manual deployment behavior separately.
- [x] Keep deployment configuration separate from application secrets.

### Security hints

- [x] Use explicit least-privilege workflow and job permissions.
- [x] Use protected GitHub environments for deployment approvals and secrets.
- [x] Do not print SSH keys, tokens, passwords, or environment-file contents in logs.
- [x] Do not commit private keys, server credentials, or real environment files.
- [x] Review third-party actions and pin them to reviewed versions or commit SHAs where appropriate.
- [x] Handle Git tags and shell variables safely.
- [x] Do not deploy to another student’s Cloud Server or Cloud VM.

### Scope hint

- [x] Do not author the `Containerfile` or `Dockerfile` as part of this project.
- [x] Do not author the Compose file as part of this project.
- [x] Do not publish or deploy a `latest` image tag.

## 4. Testing

Before you submit the project, make sure that:

- [x] A pull request runs the tests successfully.
- [x] Pushing another commit to the pull request starts the checks again.
- [x] Merging into the default branch builds an image successfully.
- [x] Creating and pushing a Git tag publishes the matching versioned image to GHCR.
- [x] The GHCR package contains no `latest` tag.
- [x] The deployment can be started manually for the selected Git tag.
- [x] The selected image is deployed successfully to your own Cloud Server or Cloud VM.
- [x] The remote environment file is created when missing.
- [x] An existing remote environment file remains unchanged.
- [x] The deployed application passes its health check or smoke test.
- [x] A failed check prevents publishing or deployment as intended.

## What is not a TODO here

- [x] Do not repeat the containerization project.
- [x] Do not deploy to another student’s machine.
- [x] Do not store secrets in the repository, workflow files, or container image.

## What you must deliver

- [x] Working GitHub Actions workflows for testing, image building, publishing, and deployment.
- [x] Deployment documentation and safe environment-file examples.
- [x] A short explanation of design decisions and rollback.
- [x] Evidence of the pull-request run, merge build, tagged GHCR image, and successful manual deployment.

## Helpful links

- [GitHub Actions events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
- [GitHub Actions workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Publishing Docker images to GHCR](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images)
- [GitHub Actions secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)
- [Docker Compose environment variables](https://docs.docker.com/compose/how-tos/environment-variables/)

