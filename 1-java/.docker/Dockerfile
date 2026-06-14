# Multi-stage build shared by the gateway and the 3 services.
# The build stage compiles the whole Maven reactor once (cached across services);
# pass the target module via the SERVICE build arg (e.g. user-service).
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
RUN mvn -q -B -DskipTests package

FROM eclipse-temurin:21-jre
ARG SERVICE
WORKDIR /app
COPY --from=build /src/${SERVICE}/target/${SERVICE}-1.0.0.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
