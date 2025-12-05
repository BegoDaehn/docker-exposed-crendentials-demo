# Exposed Credentials Demo

This project demonstrates best practices for handling secrets in Docker images. It compares two approaches: one that securely injects secrets at build time using Docker BuildKit, and another that exposes secrets through build arguments, highlighting the risks and recommended solutions for secret management in containerized environments.

This repository shows two Docker images with different approaches to handling secrets:

- `docker.berenberg.io/exposed-credentials/fix:local`
- `docker.berenberg.io/exposed-credentials/issue:local`

## Images Overview

### `fix:local`
- Uses Docker BuildKit secrets mount.
- Secrets are injected at build time using `RUN --mount=type=secret,id=topsecret_credentials ...`.
- Credentials are not hardcoded in the Dockerfile.
- **Important note:** In a real repository, you should never commit the `.topsecret_credentials` file. Always keep sensitive credentials out of version control and create them dynamically in your CI/CD pipeline.

![Image: fix image layer without exposed credentials](fix/image_layer_without_exposed_credentials.png)

### `issue:local`
- Credentials are passed as build arguments (`ARG SECRET_USER`, `ARG SECRET_PWD`).
- Secrets are exposed in the image history and layers.

![Image: issue image layer with exposed credentials](issue/image_layer_with_exposed_credential.png)

**Note:** The screenshots above show the problem: in the `issue:local` image, you can see the secret values directly in the image layer history. This means anyone with access to the image can easily extract these credentials. In contrast, the `fix:local` image does not expose secrets in the image layers, making it much more secure.

## Security Comparison

| Image         | Secret Handling         | Exposure Risk         |
|---------------|------------------------|-----------------------|
| fix:local     | BuildKit secret mount  | Low (not in layers)   |
| issue:local   | Build args             | High (in layers)      |

## Usage

### Building with BuildKit Secrets

```sh
DOCKER_BUILDKIT=1 docker build --secret id=topsecret_credentials,src=./fix/.topsecret_credentials -t docker.berenberg.io/exposed-credentials/fix:local -f ./fix/Dockerfile .
```

### Building with Build Args (Not Recommended)

```sh
docker build --build-arg SECRET_USER=topsecretuser --build-arg SECRET_PWD=topsecretpassword -t docker.berenberg.io/exposed-credentials/issue:local -f ./issue/Dockerfile .
```