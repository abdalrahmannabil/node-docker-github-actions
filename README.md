# Node.js + Docker + GitHub Actions

A small Node.js application packaged with Docker. Every push to the `main` branch triggers GitHub Actions to build the Docker image and push it to Docker Hub.

## Files

- `index.js`: application code.
- `package.json`: Node.js project metadata and start command.
- `Dockerfile`: instructions to build the image.
- `.github/workflows/main.yml`: GitHub Actions workflow.

## Run locally with Node.js

```bash
npm start
```

## Build and run with Docker

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/node-docker-github-actions:latest .
docker run --rm YOUR_DOCKERHUB_USERNAME/node-docker-github-actions:latest
```

## Automatic publishing

1. Create a Docker Hub access token.
2. In GitHub, open the repository's **Settings > Secrets and variables > Actions**.
3. Add these repository secrets:
   - `DOCKERHUB_USERNAME`: your Docker Hub username.
   - `DOCKERHUB_TOKEN`: your Docker Hub access token.
4. Push the project to the `main` branch.
5. Open the **Actions** tab in GitHub and confirm the workflow succeeds.
6. Check your Docker Hub repository for the `latest` image.

The workflow publishes to:

`YOUR_DOCKERHUB_USERNAME/node-docker-github-actions:latest`
