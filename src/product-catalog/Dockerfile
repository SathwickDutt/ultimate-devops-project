# syntax=docker/dockerfile:1.7

FROM --platform=$BUILDPLATFORM golang:1.26-alpine AS build

WORKDIR /src

ARG TARGETOS
ARG TARGETARCH

COPY src/product-catalog/go.mod src/product-catalog/go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod,sharing=locked \
    go mod download

COPY src/product-catalog/ ./
RUN --mount=type=cache,target=/go/pkg/mod,sharing=locked \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} \
    go build -trimpath -buildvcs=false -ldflags="-s -w" -o /product-catalog .

FROM gcr.io/distroless/static-debian12:nonroot AS release

WORKDIR /usr/src/app

COPY --from=build --chown=nonroot:nonroot /product-catalog ./product-catalog
COPY --chown=nonroot:nonroot src/product-catalog/products/ ./products/

ENV PRODUCT_CATALOG_PORT=8088
EXPOSE 8088
USER nonroot:nonroot

ENTRYPOINT ["/usr/src/app/product-catalog"]
