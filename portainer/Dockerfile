# Build frontend (node:22-slim) & Go binary (GOOS=linux GOARCH=riscv64 CGO_ENABLED=0)
# from https://github.com/portainer/portainer tag 2.45.6, then package into alpine:3.21 riscv64:
FROM alpine:3.21

RUN apk add --no-cache ca-certificates tzdata docker-cli docker-cli-compose

COPY dist/mustache-templates /mustache-templates/
COPY dist/portainer /portainer
COPY dist/public /public/

VOLUME /data
WORKDIR /
EXPOSE 9000 9443 8000

ENTRYPOINT ["/portainer"]
