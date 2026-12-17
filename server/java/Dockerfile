# syntax=docker/dockerfile:1

FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN apt-get update \
  && apt-get install -y --no-install-recommends maven \
  && rm -rf /var/lib/apt/lists/* \
  && mvn -q package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /app/target/java-sidecar-1.0.0.jar /app/sidecar.jar
RUN useradd --uid 10001 --no-create-home sidecar
USER sidecar
ENV PORT=3025
ENV HOST=0.0.0.0
EXPOSE 3025
CMD ["java", "-jar", "/app/sidecar.jar"]
