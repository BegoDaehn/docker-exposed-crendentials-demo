FROM docker.berenberg.io/alpine:3.21 AS runtime

ARG SECRET_USER=<user>
ARG SECRET_PWD=<password>


RUN \
    echo "user=${SECRET_USER}" > /tmp/secret \
    && echo "password=${SECRET_PWD}" >> /tmp/secret

CMD ["/bin/sh"]