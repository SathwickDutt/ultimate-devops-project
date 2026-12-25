# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0

FROM eclipse-temurin:21-jdk AS builder

WORKDIR /app

# Copy build configuration first so dependency downloads remain cached when
# application source changes.
COPY src/ad/gradlew src/ad/settings.gradle src/ad/build.gradle ./
COPY src/ad/gradle ./gradle
COPY pb ./proto
RUN chmod 0755 gradlew && ./gradlew --no-daemon downloadRepos -PprotoSourceDir=./proto

COPY src/ad/src ./src
RUN ./gradlew --no-daemon installDist -PprotoSourceDir=./proto

FROM eclipse-temurin:21-jre

WORKDIR /app
ENV AD_PORT=9099
EXPOSE 9099

COPY --from=builder --chown=10001:10001 \
    /app/build/install/opentelemetry-demo-ad/ ./
USER 10001:10001

ENTRYPOINT ["/app/bin/Ad"]
