# Multi-stage build shared by the gateway and the 3 services.
# Pass the target project folder via the SERVICE build arg (e.g. user-service).
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
ARG SERVICE
COPY ${SERVICE}/ ./${SERVICE}/
RUN dotnet publish ${SERVICE}/${SERVICE}.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app ./
ARG SERVICE
ENV SERVICE_DLL=${SERVICE}.dll
ENTRYPOINT ["sh", "-c", "dotnet $SERVICE_DLL"]
