---
title: Sonarr Environment Variables
description: >-
  Complete guide to Sonarr environment variables for configuration management
  including Docker, database, authentication, and server settings
published: true
date: '2026-12-14T16:16:29.506Z'
tags:
  - sonarr
  - docker
  - installation
  - configuration
  - postgres
  - environment-variables
editor: markdown
dateCreated: '2025-09-06T22:34:56.401Z'
---

# Sonarr Environment Variables

Sonarr has the ability to use environment variables to override entries in config.xml. The pattern for variable naming is predictable and can be used to set any config entry. Environment variables are comprised of 3 parts, delimited by two underscores:

`SONARR__CONFIGNAMESPACE__CONFIGITEM`

## Configuration Namespaces

The config namespaces are shared between all Servarr apps and correspond to the option types in the project:

- **APP** - Application-specific settings
- **AUTH** - Authentication settings
- **LOG** - Logging configuration
- **POSTGRES** - PostgreSQL database settings
- **SERVER** - Server and network settings
- **UPDATE** - Update mechanism settings

## Environment Variables Table

| Config Option            | Namespace  | Variable Name        | Full Environment Variable         |
| ------------------------ | ---------- | -------------------- | --------------------------------- |
| `InstanceName`           | `APP`      | `INSTANCENAME`       | `SONARR__APP__INSTANCENAME`       |
| `Theme`                  | `APP`      | `THEME`              | `SONARR__APP__THEME`              |
| `LaunchBrowser`          | `APP`      | `LAUNCHBROWSER`      | `SONARR__APP__LAUNCHBROWSER`      |
| `ProfilerEnabled` | `APP` | `PROFILERENABLED` | `SONARR__APP__PROFILERENABLED` |
| `ProfilerPosition` | `APP` | `PROFILERPOSITION` | `SONARR__APP__PROFILERPOSITION` |
| `ApiKey`                 | `AUTH`     | `APIKEY`             | `SONARR__AUTH__APIKEY`            |
| `AuthenticationEnabled`  | `AUTH`     | `ENABLED`            | `SONARR__AUTH__ENABLED`           |
| `AuthenticationMethod`   | `AUTH`     | `METHOD`             | `SONARR__AUTH__METHOD`            |
| `AuthenticationRequired` | `AUTH`     | `REQUIRED`           | `SONARR__AUTH__REQUIRED`          |
| `TrustCgnatIpAddresses`  | `AUTH`     | `TRUSTCGNATIPADDRESSES` | `SONARR__AUTH__TRUSTCGNATIPADDRESSES` |
| `OidcAuthority` | `AUTH` | `OIDCAUTHORITY` | `SONARR__AUTH__OIDCAUTHORITY` |
| `OidcClientId` | `AUTH` | `OIDCCLIENTID` | `SONARR__AUTH__OIDCCLIENTID` |
| `OidcClientSecret` | `AUTH` | `OIDCCLIENTSECRET` | `SONARR__AUTH__OIDCCLIENTSECRET` |
| `OidcUserIdentifier` | `AUTH` | `OIDCUSERIDENTIFIER` | `SONARR__AUTH__OIDCUSERIDENTIFIER` |
| `OidcScopes` | `AUTH` | `OIDCSCOPES` | `SONARR__AUTH__OIDCSCOPES` |
| `OidcProviderName` | `AUTH` | `OIDCPROVIDERNAME` | `SONARR__AUTH__OIDCPROVIDERNAME` |
| `InitialUsername` | `AUTH` | `INITIALUSERNAME` | `SONARR__AUTH__INITIALUSERNAME` |
| `InitialPassword` | `AUTH` | `INITIALPASSWORD` | `SONARR__AUTH__INITIALPASSWORD` |
| `ResetToken` | `AUTH` | `RESETTOKEN` | `SONARR__AUTH__RESETTOKEN` |
| `LogLevel`               | `LOG`      | `LEVEL`              | `SONARR__LOG__LEVEL`              |
| `FilterSentryEvents`     | `LOG`      | `FILTERSENTRYEVENTS` | `SONARR__LOG__FILTERSENTRYEVENTS` |
| `LogRotate`              | `LOG`      | `ROTATE`             | `SONARR__LOG__ROTATE`             |
| `LogSizeLimit`           | `LOG`      | `SIZELIMIT`          | `SONARR__LOG__SIZELIMIT`          |
| `LogSql`                 | `LOG`      | `SQL`                | `SONARR__LOG__SQL`                |
| `ConsoleLogLevel`        | `LOG`      | `CONSOLELEVEL`       | `SONARR__LOG__CONSOLELEVEL`       |
| `ConsoleLogFormat`       | `LOG`      | `CONSOLEFORMAT`      | `SONARR__LOG__CONSOLEFORMAT`      |
| `AnalyticsEnabled`       | `LOG`      | `ANALYTICSENABLED`   | `SONARR__LOG__ANALYTICSENABLED`   |
| `SyslogServer`           | `LOG`      | `SYSLOGSERVER`       | `SONARR__LOG__SYSLOGSERVER`       |
| `SyslogPort`             | `LOG`      | `SYSLOGPORT`         | `SONARR__LOG__SYSLOGPORT`         |
| `SyslogLevel`            | `LOG`      | `SYSLOGLEVEL`        | `SONARR__LOG__SYSLOGLEVEL`        |
| `LogDbEnabled`           | `LOG`      | `DBENABLED`          | `SONARR__LOG__DBENABLED`          |
| `PostgresHost`           | `POSTGRES` | `HOST`               | `SONARR__POSTGRES__HOST`          |
| `PostgresPort`           | `POSTGRES` | `PORT`               | `SONARR__POSTGRES__PORT`          |
| `PostgresUser`           | `POSTGRES` | `USER`               | `SONARR__POSTGRES__USER`          |
| `PostgresPassword`       | `POSTGRES` | `PASSWORD`           | `SONARR__POSTGRES__PASSWORD`      |
| `PostgresMainDb`         | `POSTGRES` | `MAINDB`             | `SONARR__POSTGRES__MAINDB`        |
| `PostgresLogDb`          | `POSTGRES` | `LOGDB`              | `SONARR__POSTGRES__LOGDB`         |
| `PostgresMainDbConnectionString` | `POSTGRES` | `MAINDBCONNECTIONSTRING` | `SONARR__POSTGRES__MAINDBCONNECTIONSTRING` |
| `PostgresLogDbConnectionString` | `POSTGRES` | `LOGDBCONNECTIONSTRING` | `SONARR__POSTGRES__LOGDBCONNECTIONSTRING` |
| `UrlBase`                | `SERVER`   | `URLBASE`            | `SONARR__SERVER__URLBASE`         |
| `BindAddress`            | `SERVER`   | `BINDADDRESS`        | `SONARR__SERVER__BINDADDRESS`     |
| `AllowedHosts`           | `SERVER`   | `ALLOWEDHOSTS`       | `SONARR__SERVER__ALLOWEDHOSTS`    |
| `Port`                   | `SERVER`   | `PORT`               | `SONARR__SERVER__PORT`            |
| `EnableSsl`              | `SERVER`   | `ENABLESSL`          | `SONARR__SERVER__ENABLESSL`       |
| `SslPort`                | `SERVER`   | `SSLPORT`            | `SONARR__SERVER__SSLPORT`         |
| `SslCertPath`            | `SERVER`   | `SSLCERTPATH`        | `SONARR__SERVER__SSLCERTPATH`     |
| `SslKeyPath` | `SERVER` | `SSLKEYPATH` | `SONARR__SERVER__SSLKEYPATH` |
| `SslCertPassword`        | `SERVER`   | `SSLCERTPASSWORD`    | `SONARR__SERVER__SSLCERTPASSWORD` |
| `TrustedNetworks`        | `SERVER`   | `TRUSTEDNETWORKS`    | `SONARR__SERVER__TRUSTEDNETWORKS` |
| `UpdateMechanism`        | `UPDATE`   | `MECHANISM`          | `SONARR__UPDATE__MECHANISM`       |
| `UpdateAutomatically`    | `UPDATE`   | `AUTOMATICALLY`      | `SONARR__UPDATE__AUTOMATICALLY`   |
| `UpdateScriptPath`       | `UPDATE`   | `SCRIPTPATH`         | `SONARR__UPDATE__SCRIPTPATH`      |
| `Branch`                 | `UPDATE`   | `BRANCH`             | `SONARR__UPDATE__BRANCH`          |

> These variables were added in Sonarr v5.0.0.2569 (pre-release). Sonarr v4 ignores them:
>
> - `OIDCAUTHORITY`, `OIDCCLIENTID`, `OIDCCLIENTSECRET`, `OIDCUSERIDENTIFIER`, and `OIDCSCOPES` configure OpenID Connect sign-in.
> - `OIDCPROVIDERNAME` sets the provider name on the login button. The default is `OpenID Connect`.
> - `INITIALUSERNAME` and `INITIALPASSWORD` set the first user when Sonarr creates it on a fresh install with Forms authentication. When the password is blank, Sonarr generates one and writes it to the log.
> - `RESETTOKEN` sets a password reset token. Remove it once you no longer need it; see [Password Reset Token](/sonarr/system#password-reset-token).
> - `PROFILERENABLED` and `PROFILERPOSITION` control the built-in profiler overlay.
> - `MAINDBCONNECTIONSTRING`, `LOGDBCONNECTIONSTRING`, and `SSLKEYPATH` were also added in Sonarr v5.0.0.2569 (pre-release).
{.is-info}

## Usage Examples

### Docker Compose

```yaml
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    environment:
      - SONARR__SERVER__PORT=8989
      - SONARR__SERVER__URLBASE=/sonarr
      - SONARR__POSTGRES__HOST=postgres
      - SONARR__POSTGRES__USER=sonarr
      - SONARR__POSTGRES__PASSWORD=sonarr_password
      - SONARR__POSTGRES__MAINDB=sonarr
```

### Docker Run

```bash
docker run -d \
  --name sonarr \
  -e SONARR__SERVER__PORT=8989 \
  -e SONARR__SERVER__URLBASE=/sonarr \
  -e SONARR__POSTGRES__HOST=postgres \
  -e SONARR__POSTGRES__USER=sonarr \
  lscr.io/linuxserver/sonarr:latest
```

### System Environment Variables

For native installations, set environment variables using your system's method:

**Linux/macOS:**

```bash
export SONARR__SERVER__PORT=8989
export SONARR__SERVER__URLBASE=/sonarr
export SONARR__POSTGRES__HOST=localhost
```

**Windows:**

```cmd
set SONARR__SERVER__PORT=8989
set SONARR__SERVER__URLBASE=/sonarr
set SONARR__POSTGRES__HOST=localhost
```

## Package Info File

For package maintainers and custom installations, Sonarr supports a `package_info` file to override deployment settings.

### Location

The `package_info` file should be placed in the parent directory of the `bin` folder:

```text
/opt/Sonarr/package_info
/opt/Sonarr/bin/Sonarr
```

### Format

The file uses simple key=value pairs, one per line:

```text
PackageVersion=1.0.0
PackageAuthor=YourName
UpdateMethod=External
Branch=main
```

### Available Keys

| Key | Description | Example |
|-----|-------------|---------|
| `PackageVersion` | Custom package version identifier | `1.0.0-custom` |
| `PackageAuthor` | Package maintainer name | `Community Package` |
| `PackageGlobalMessage` | Message displayed in UI | `Custom build for Debian 11` |
| `UpdateMethod` | How updates are handled (see values below) | `External` |
| `UpdateMethodMessage` | Custom message about update method | `Updates managed by apt` |
| `Branch` | Default branch to use | `main` or `develop` |
| `ReleaseVersion` | Override release version | `4.0.0.0` |

### UpdateMethod Values

| Value | Numeric | Description | Use Case |
|-------|---------|-------------|----------|
| `BuiltIn` | 0 | Default built-in updater | Standard installations |
| `Script` | 1 | Updates via custom script | Advanced custom setups |
| `External` | 10 | Updates managed externally | Package managers, Docker |
| `Apt` | 11 | Debian/Ubuntu package manager | Used by package maintainers |
| `Docker` | 12 | Docker container updates | Used by Docker maintainers |

### Real-World Example

**Arch Linux AUR Package** (from [sonarr AUR](https://aur.archlinux.org/packages/sonarr/)):

```text
# PackageVersion is added by PKGBUILD
PackageAuthor=[sonarr](https://aur.archlinux.org/packages/sonarr/)
UpdateMethod=External
UpdateMethodMessage=flag [sonarr](https://aur.archlinux.org/packages/sonarr/) [out-of-date](https://aur.archlinux.org/pkgbase/sonarr/flag/), use an [aur helper](https://wiki.archlinux.org/index.php/AUR_helpers) or the [manual method](https://wiki.archlinux.org/index.php/Arch_User_Repository#Installing_packages) to update.
Branch=main
```

## Notes

- Environment variables override config.xml entries
- Variable names are not case-sensitive
- Restart Sonarr after changing environment variables
- The `package_info` file is read at startup and overrides built-in update mechanisms
- These variables are particularly useful for Docker deployments and automation
