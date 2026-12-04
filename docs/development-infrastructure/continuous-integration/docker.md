---
id: docker
title: Docker Build and Publish
description: "Docker build and publish for FINOS: secure container image pipelines, registries, and best practices for projects shipping services and tools as containers."
---

## Why Docker?

Many organizations require obtaining and deploying software packages from an image for ease of deployment. Furthermore, there can be strict requirements for those images to be signed or provide provenance attestations, as well as come from a trusted source such as Docker Hub or GitHub Container Registry.

[Publishing to Docker Hub](https://hub.docker.com/r/finos/) and verifying provenance allows FINOS projects to increase adoption by making deployments easy, consistent and trusted - something especially important for enterprise users.

## Getting started

In order to start publishing your image to Docker Hub, you'll first need to create a `Dockerfile` to define what the runtime environment should look like, install dependencies and build the project.

Then, you'll need a GitHub workflow `.github/workflows/docker-publish.yml` to check out the repository, and then build and publish the Docker image. 

Optionally, a `docker-compose.yml` can be created for ease of local development and testing. This is not needed when publishing to Docker Hub, which only requires a Dockerfile.

### `Dockerfile`

Your Dockerfile will vary wildly depending on which dependencies you need to build the project, your project's runtime environment(s), etc. A guide on [how to write a basic Dockerfile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/) is available in the Docker documentation.

Even if there isn't a one-size-fits-all solution, there are general best practices that are good to follow when writing a Dockerfile.

Here's a [sample Dockerfile from GitProxy](https://github.com/finos/git-proxy/blob/main/Dockerfile):

```Dockerfile
FROM node:24@sha256:5a593d74b632d1c6f816457477b6819760e13624455d587eef0fa418c8d0777b AS builder

USER root

WORKDIR /out

COPY package*.json ./
COPY tsconfig.json tsconfig.publish.json proxy.config.json config.schema.json test-e2e.proxy.config.json vite.config.ts index.html index.ts ./

RUN npm pkg delete scripts.prepare && npm ci --include=dev

COPY src/ /out/src/
COPY public/ /out/public/

RUN npm run build-ui \
  && npx tsc --project tsconfig.publish.json \
  && cp config.schema.json dist/ \
  && npm prune --omit=dev

FROM node:24@sha256:5a593d74b632d1c6f816457477b6819760e13624455d587eef0fa418c8d0777b AS production

COPY --from=builder /out/package*.json ./
COPY --from=builder /out/node_modules/ /app/node_modules/
COPY --from=builder /out/dist/ /app/dist/
COPY --from=builder /out/build /app/dist/build/
COPY proxy.config.json config.schema.json ./
COPY docker-entrypoint.sh /docker-entrypoint.sh

USER root

RUN apt-get update && apt-get install -y \
    git tini \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /app/.data /app/.tmp /app/.remote \
    && chown -R 1000:1000 /app

USER 1000

WORKDIR /app

EXPOSE 8080 8000

ENTRYPOINT ["tini", "--", "/docker-entrypoint.sh"]
CMD ["node", "--enable-source-maps", "dist/index.js"]
```

This file is specific to GitProxy, but it showcases elements that are good to have in any `Dockerfile`:

- **Multi-stage builds**: We divide the work into a `builder` stage that compiles/installs everything, and a `production` stage that copies over the final artifacts. This keeps image sizes small and prevents shipping dev tooling into production
- **Pinning images to SHA digests**: Notice that image versions include a SHA. This is needed because tags are mutable. Pinning to a specific SHA guarantees the environment is properly replicated
- **Running as non-root**: Setting `USER 1000` allows minimizing privileges before initializing the app
- **Tini entrypoint**: Sets the entrypoint to Tini, which allows reaping zombie processes and forwarding signals from Docker to the app

### `docker-publish.yml`

This file should be created in your `.github/workflows` directory to automate the build and publish process. In this file, we can detail *when* and *how* we want to publish to Docker Hub, for example:

- Publish a `my-project:main` tag every time something gets pushed to `main`
- Publish a tag named after the release, for example `my-project:v1.2.3`, plus `my-project:latest`, whenever a new version of our software is published

Here's an example based on the [`docker-publish.yml` workflow from GitProxy](https://github.com/finos/git-proxy/blob/main/.github/workflows/docker-publish.yml):

```yml
name: Build and Publish Docker Image

on:
  push:
    branches: [main]
  release:
    types: [published]

permissions:
  contents: read

jobs:
  docker-build-publish:
    name: Build and Publish Docker Image
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - name: Checkout Repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1

      - name: Log in to Docker Hub
        if: github.repository_owner == 'finos'
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          username: finos
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Set Docker Image Tags
        id: meta
        uses: docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302 # v6.2.0
        with:
          images: ${{ github.repository }}
          tags: |
            type=ref,event=branch
            type=ref,event=tag

      - name: Build and Publish Docker Image
        if: github.repository_owner == 'finos'
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          context: .
          file: Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          provenance: true
```

You can tweak when to run the workflow as follows:

```yml
on:
  push:
    branches: [main] # Run when pushing to main
  release:
    types: [published] # Run when publishing a release (via GitHub)
```

The `permissions:` block gives the workflow's `GITHUB_TOKEN` read-only access to the repository, which is all this workflow needs. Without it, the token gets the repository or organization default, which can be read-write. See [Using the `GITHUB_TOKEN`](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token).

Each action is pinned to a full commit SHA, with its full version in a comment. Use Dependabot to keep these pins up to date; see the [hardening checklist](/docs/development-infrastructure/continuous-integration/intro#hardening-checklist).

Note that the following section requires a `DOCKER_PASSWORD` repository secret to log into the `finos` Docker Hub account. Despite its name, the secret holds a Docker Hub [access token](https://docs.docker.com/security/access-tokens/), not the account password. Please contact [help@finos.org](mailto:help@finos.org) to set it up:

```yml
      - name: Log in to Docker Hub
        if: github.repository_owner == 'finos' # Only allow workflow to run from upstream repository
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          username: finos
          password: ${{ secrets.DOCKER_PASSWORD }}
```

The following step uses [`docker/metadata-action`](https://docs.docker.com/build/ci/github-actions/manage-tags-labels/) to work out the image tags from what triggered the workflow. A push to `main` produces the `main` tag. A release produces a tag named after the release tag (for example `v1.2.3`), and `latest`:

```yml
      - name: Set Docker Image Tags
        id: meta
        uses: docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302 # v6.2.0
        with:
          images: ${{ github.repository }}
          tags: |
            type=ref,event=branch
            type=ref,event=tag
```

The action also lowercases the image name. This matters because Docker image names must be lowercase, while `github.repository` keeps the repository's own capitalization (for example `finos/FDC3`). If you compute tags in a `run:` script instead, pass values such as `${{ github.ref_name }}` to the script through `env:` rather than writing them inline, as recommended in GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use).

Finally, the image gets published to Docker Hub using the tags determined earlier. The `provenance: true` flag includes a [provenance attestation](https://docs.docker.com/build/metadata/attestations/slsa-provenance/), often used for security and auditing purposes. You can also add `sbom: true` to attach an [SBOM attestation](https://docs.docker.com/build/metadata/attestations/sbom/) that lists the packages in the image:

```yml
      - name: Build and Publish Docker Image
        if: github.repository_owner == 'finos'
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          context: .
          file: Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          provenance: true
```

### docker-compose.yml

A `docker-compose.yml` can be optionally used for using images locally and testing. This isn't required for deploying to Docker Hub.

Here's an [example `docker-compose.yml` from GitProxy](https://github.com/finos/git-proxy/blob/main/test/e2e/docker-compose.yml) for reference.

## Verification

If everything is working as expected, you should find your published image in the [Docker Hub FINOS profile](https://hub.docker.com/r/finos/) after successfully running the `docker-publish.yml` workflow.

If it doesn't show up, there was likely an error in the workflow itself, or during the `Dockerfile` build process. For more details on why the flow failed, check out the **Actions** tab on your repository and look for the **Build and Publish Docker Image** action to see the workflow execution output along with the reason for failure. You may also want to verify that the `Dockerfile` build works locally before running it in your project's CI pipeline.

## Publishing to GitHub Container Registry

Instead of Docker Hub, you can publish images to the [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) (GHCR), under `ghcr.io/finos/<repository>`. The workflow logs in with its own `GITHUB_TOKEN`, so no Docker Hub secret is needed. The job that pushes the image needs `packages: write`:

```yml
jobs:
  docker-build-publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      # ... checkout and Buildx steps as above ...

      - name: Set the image name
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV" # lowercase owner/repository

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Set Docker Image Tags
        id: meta
        uses: docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302 # v6.2.0
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=ref,event=branch
            type=ref,event=tag

      - name: Build and Publish Docker Image
        id: push
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          provenance: true
          sbom: true
```

[5-spot](https://github.com/finos/5-spot/blob/main/.github/workflows/build.yaml) is a FINOS project that publishes to GHCR this way. It keeps the workflow-level `permissions:` read-only and grants `packages: write` only to the jobs that push.

## Attestations

[Artifact attestations](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations) let users check that an image was built by your workflow, from your repository. Add [`actions/attest-build-provenance`](https://github.com/actions/attest-build-provenance) after the build step of the GHCR example above, and grant the job `id-token: write` and `attestations: write` in addition to `packages: write`:

```yml
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write

    steps:
      # ... steps from the GHCR example above ...

      - name: Attest build provenance
        uses: actions/attest-build-provenance@4d101475d8b20a2381f78447822ac1eab6504dd8 # v4.2.2
        with:
          subject-name: ${{ env.IMAGE }}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```

Users can then verify the image with the GitHub CLI, for example `gh attestation verify oci://ghcr.io/finos/<repository>:<tag> --owner finos`. 5-spot's `attest` job ([build.yaml](https://github.com/finos/5-spot/blob/main/.github/workflows/build.yaml)) uses this action, together with `sbom: true` on the build.

## Signing images

You can also sign the image with [cosign](https://docs.sigstore.dev/cosign/signing/signing_with_containers/). In keyless mode, cosign uses the workflow's OIDC token to get a short-lived signing certificate, so there is no signing key to store as a secret. The job needs `id-token: write`. Install cosign with [`sigstore/cosign-installer`](https://github.com/sigstore/cosign-installer), then sign by digest, so the signature covers exactly the image that was pushed:

```yml
      - name: Install cosign
        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4

      - name: Sign the image
        env:
          DIGEST: ${{ steps.push.outputs.digest }}
        run: cosign sign --yes "${IMAGE}@${DIGEST}"
```

Users verify the signature against the workflow identity, for example:

```bash
cosign verify ghcr.io/finos/<repository>:<tag> \
  --certificate-identity-regexp '^https://github.com/finos/<repository>/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

5-spot's `docker` job ([build.yaml](https://github.com/finos/5-spot/blob/main/.github/workflows/build.yaml)) signs its images this way on pushes to `main` and on releases, and skips signing for pull requests.

## Helm charts

Helm charts can be published as OCI artifacts to GHCR, next to the images they deploy; see the Helm documentation on [registries](https://helm.sh/docs/topics/registries/). [open-resource-broker](https://github.com/finos/open-resource-broker/blob/main/.github/workflows/helm-chart-publish.yml) does this when a release is published. The job needs `packages: write`, logs in with the `GITHUB_TOKEN`, and pushes the packaged chart:

```yml
      - name: Install Helm
        uses: azure/setup-helm@2f5e7bc67f1f9972ab16657bb795f36d8f04de0e # v5.1.0

      - name: Package the chart
        run: helm package path/to/chart --destination "$RUNNER_TEMP/chart"

      - name: Log in to GitHub Container Registry
        env:
          REGISTRY_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          printf '%s' "$REGISTRY_TOKEN" | helm registry login ghcr.io \
            --username "$GITHUB_ACTOR" --password-stdin

      - name: Push the chart
        run: helm push "$RUNNER_TEMP"/chart/*.tgz "oci://ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/charts"
```
