FROM docker.berenberg.io/alpine:3.21 AS runtime

RUN --mount=type=secret,id=topsecret_credentials \
    export $(grep -v '^#' /run/secrets/artifactory_credentials | xargs) \
    echo "user=${SECRET_USER}" > /tmp/secret \
    && echo "password=${SECRET_PWD}" >> /tmp/secret

CMD ["/bin/sh"]