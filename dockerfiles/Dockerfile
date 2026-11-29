ARG TARGETPLATFORM
ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT
ARG WATCHTOWER_VERSION=unknown

FROM --platform=$BUILDPLATFORM golang:1.27.4-alpine AS build
WORKDIR /src

RUN apk add --no-cache git

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 \
    GOOS=$TARGETOS \
    GOARCH=$TARGETARCH \
    GOARM="$( [ "$TARGETARCH" = "arm" ] && echo "${TARGETVARIANT#v}" )" \
    go build -trimpath -ldflags "-s -w -X github.com/containrrr/watchtower/internal/meta.Version=${WATCHTOWER_VERSION}" -o /out/watchtower .

FROM --platform=$BUILDPLATFORM alpine:3.24.4 as alpine

RUN apk add --no-cache \
    ca-certificates \
    tzdata

FROM scratch
LABEL "com.centurylinklabs.watchtower"="true"

COPY --from=alpine \
    /etc/ssl/certs/ca-certificates.crt \
    /etc/ssl/certs/ca-certificates.crt
COPY --from=alpine \
    /usr/share/zoneinfo \
    /usr/share/zoneinfo

EXPOSE 8080

COPY --from=build /out/watchtower /

HEALTHCHECK CMD [ "/watchtower", "--health-check"]

ENTRYPOINT ["/watchtower"]
