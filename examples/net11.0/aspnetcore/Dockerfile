FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:11.0.101@sha256:2a660309f71c98a08ed4f643fa97af262918c1ceb692121c05b08ad9b5e36e01 AS build
ARG TARGETARCH
ARG CONFIGURATION="Release"
ARG DOTNET_PUBLISH_ARGS=""

COPY . /source
WORKDIR /source

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish "examples/net11.0/aspnetcore/aspnetcore.csproj" --arch "${TARGETARCH}" --configuration "${CONFIGURATION}" --output /app ${DOTNET_PUBLISH_ARGS}

FROM mcr.microsoft.com/dotnet/aspnet:11.0.1-resolute-chiseled-extra@sha256:62902a8f21a98ade71a906ba685357939da9c385528ca7b36a3708f04e676e7f AS final
WORKDIR /app
EXPOSE 8080

COPY --from=build /app .
ENTRYPOINT ["dotnet", "aspnetcore.dll"]
