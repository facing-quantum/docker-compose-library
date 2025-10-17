# Build Stage
FROM alpine:latest AS build

ARG BUILDOS
ARG BUILDARCH

ADD https://github.com/slackhq/nebula/releases/latest/download/nebula-$BUILDOS-$BUILDARCH.tar.gz /
RUN tar -zxf /nebula-$BUILDOS-$BUILDARCH.tar.gz

# Final Stage
FROM alpine:latest

COPY --from=build /nebula /nebula-cert /

ENV LIGHTHOUSE=10.0.0.1

HEALTHCHECK \
  --interval=10s \
  --timeout=5s \
  --start-period=3s \
  --retries=3 \
  CMD ping -c1 -W1 ${LIGHTHOUSE} || exit 1

VOLUME ["/config"]

ENTRYPOINT ["/nebula"]
# Allow users to override the args passed to nebula
CMD ["-config", "/config/config.yml"]
