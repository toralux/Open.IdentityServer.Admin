FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
ENV DOTNET_CLI_TELEMETRY_OPTOUT=1 \
    NUGET_XMLDOC_MODE=skip
WORKDIR /src

# The Admin UI comes from the Toralux.Open.IdentityServer.Admin.UI.Spa package, so the build needs no Node.js
COPY ["src/ToraluxOpen.IdentityServerAdmin.Admin/ToraluxOpen.IdentityServerAdmin.Admin.csproj", "src/ToraluxOpen.IdentityServerAdmin.Admin/"]
COPY ["src/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.Shared/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.Shared.csproj", "src/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.Shared/"]
COPY ["src/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.SqlServer/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.SqlServer.csproj", "src/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.SqlServer/"]
COPY ["src/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.PostgreSQL/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.PostgreSQL.csproj", "src/ToraluxOpen.IdentityServerAdmin.Admin.EntityFramework.PostgreSQL/"]

RUN dotnet restore -a $TARGETARCH "src/ToraluxOpen.IdentityServerAdmin.Admin/ToraluxOpen.IdentityServerAdmin.Admin.csproj"

COPY . .
WORKDIR "/src/src/ToraluxOpen.IdentityServerAdmin.Admin"
RUN dotnet build -a $TARGETARCH "ToraluxOpen.IdentityServerAdmin.Admin.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -a $TARGETARCH "ToraluxOpen.IdentityServerAdmin.Admin.csproj" -c Release --no-restore -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENV ASPNETCORE_FORWARDEDHEADERS_ENABLED=true
ENTRYPOINT ["dotnet", "ToraluxOpen.IdentityServerAdmin.Admin.dll"]
