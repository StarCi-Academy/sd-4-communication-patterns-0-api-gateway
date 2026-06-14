# Multi-stage build shared by the gateway and the 3 services.
# Pass the target subfolder via the SERVICE build arg (e.g. user-service).
FROM golang:1.21-alpine AS build
WORKDIR /src
COPY go.mod ./
COPY . .
ARG SERVICE
RUN go build -o /app ./${SERVICE}

FROM alpine:3.20
COPY --from=build /app /app
ENTRYPOINT ["/app"]
