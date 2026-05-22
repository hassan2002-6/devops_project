# DevOps Launchpad

A complete DevOps pipeline demonstration project for a single-page static website.

## Architecture

This project consists of a single HTML file (`index.html`) which serves as a modern, responsive landing page. The application is containerized using Docker, allowing us to validate its behavior consistently across different environments. 

The Continuous Integration and Continuous Deployment (CI/CD) pipeline is orchestrated using GitHub Actions. Upon a push to the `main` branch, the pipeline builds the Docker image, runs it, and tests the endpoint to verify that the application functions correctly. Once testing passes, the static content is deployed globally to the edge via Cloudflare Pages.

### Why Containerize a Static Site?

You might wonder why we build a Docker image when Cloudflare Pages ultimately serves the raw static files. The answer lies in **reliable validation**. By containerizing the app, we can spin up a fully isolated web server locally or in our CI pipeline. This allows us to run robust integration and system tests against the exact artifacts before they are shipped. The Docker image acts as an immutable testing artifact, ensuring that what we test is precisely what we intend to deploy, while Cloudflare Pages provides lightning-fast, serverless edge hosting for the final product.

## Local Development

To run this project locally, you will need [Docker](https://www.docker.com/) installed on your machine.

1. **Build the Docker Image:**
   ```bash
   docker build -t devops-launchpad .
   ```

2. **Run the Container:**
   ```bash
   docker run --rm -p 8080:80 devops-launchpad
   ```

3. **View the Site:**
   Open your browser and navigate to `http://localhost:8080`.

## GitHub Actions Pipeline

The CI/CD pipeline (`.github/workflows/deploy.yml`) consists of the following automated steps:
1. **Checkout Code:** Retrieves the latest source code from the repository.
2. **Build Docker Image:** Builds the `nginx:alpine` based image containing our static site.
3. **Run Container:** Starts the container in the background, mapping port 80 to 8080.
4. **Test Local Endpoint:** Uses `curl` to verify that the web server is successfully serving `index.html`.
5. **Stop Container:** Cleans up the running container.
6. **Deploy:** Uses the `cloudflare/wrangler-action@v3` to upload and deploy the directory to Cloudflare Pages.

## Deployment Details

Deployment is handled via Cloudflare Wrangler. We deploy the repository's root folder directly to a Cloudflare Pages project named `devops-launchpad`.

### Required GitHub Secrets

To allow GitHub Actions to authenticate with Cloudflare and deploy the application, you must configure the following Repository Secrets in your GitHub repository settings:

- `CLOUDFLARE_API_TOKEN`: A Cloudflare API token with edit permissions for Cloudflare Pages.
- `CLOUDFLARE_ACCOUNT_ID`: Your Cloudflare Account ID, which can be found in the Cloudflare dashboard URL or on the right sidebar of the dashboard.
