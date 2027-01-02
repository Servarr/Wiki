---
title: Sonarr v5 FAQ
description: Sonarr v5 (pre-release) FAQ covering authentication, password reset, removed features, and new health checks
published: true
date: 2026-12-03T00:00:00.000Z
tags: sonarr, v5, faq, authentication
editor: markdown
dateCreated: 2026-12-03T00:00:00.000Z
---

# Sonarr v5 FAQ

> Sonarr v5 is a pre-release. The first build is v5.0.0.2569, and every v5 build so far is a GitHub pre-release (`5.0.0.x`) from the `develop` branch. Take a backup before you upgrade from v4. For v4 entries, see the [Sonarr v4 FAQ](/sonarr/faq-v4).
{.is-warning}

- [Sonarr v5 FAQ](#sonarr-v5-faq)
  - [How do I get Sonarr v5?](#how-do-i-get-sonarr-v5)
  - [How does authentication work in v5?](#how-does-authentication-work-in-v5)
  - [I forgot my password. How do I reset it?](#i-forgot-my-password-how-do-i-reset-it)
  - [What was removed in v5?](#what-was-removed-in-v5)
  - [What is new in v5?](#what-is-new-in-v5)
  - [How does anime search work in v5?](#how-does-anime-search-work-in-v5)

## How do I get Sonarr v5

- Native installs: set the update branch to `develop` under Settings => General => Updates (show advanced settings first). To upgrade from v4, install the major update manually under System => Updates. See [How do I update Sonarr](/sonarr/faq#how-do-i-update-sonarr).
- Docker installs: use the tag your image maintainer builds from the `develop` branch. See the tag table in [How do I update Sonarr](/sonarr/faq#how-do-i-update-sonarr).
- Check which build `develop` currently serves in the `v5-nightly` entry of the [Sonarr release feed](https://services.sonarr.tv/v1/releases).

## How does authentication work in v5

- Forms (login page) is the default. Sonarr treats `Basic` and `None` in `config.xml` as Forms. The [environment variable](/sonarr/settings#security) also maps `Basic` to Forms but leaves `None` unchanged.
- On a fresh install with Forms authentication, Sonarr creates the first user. If you leave the password blank, Sonarr generates a 20-character password and writes it to the log. Set `SONARR__AUTH__INITIALUSERNAME` and `SONARR__AUTH__INITIALPASSWORD` to choose the credentials yourself.
- OpenID Connect (OIDC) is available as an authentication method. It needs an Authority (`https://` only), Client ID, Client Secret, User identifier, and Scopes. See [Settings => General => Security](/sonarr/settings#security) and the [environment variables](/sonarr/environment-variables).
- Related health checks: [OIDC Not Configured](/sonarr/system#oidc-not-configured), [OIDC Authority Not Secure](/sonarr/system#oidc-authority-not-secure), and [OIDC Configuration Unavailable](/sonarr/system#oidc-configuration-unavailable).

## I forgot my password. How do I reset it

This works only when the authentication method is Forms.

1. On the login page, select "Forgot your password?" and request a token. Sonarr writes it to its log.
1. Find the `Auth-ResetRequested` line in the Sonarr log. It contains the token.
1. Enter the token with your username and a new password on the reset page. The token is valid for 15 minutes and works once.

Alternatively, set `SONARR__AUTH__RESETTOKEN` to a value of at least 20 characters and enter that value as the token. Remove the variable when you are done; Sonarr shows a [Password Reset Token](/sonarr/system#password-reset-token) health message while it is set.

## What was removed in v5

- The Kometa metadata consumer (removed in v5.0.0.2569, pre-release). See [Metadata Consumer using deprecated Kometa integration](/sonarr/system#metadata-consumer-using-deprecated-kometa-integration).
- The IMDb import list (removed in v5.0.0.2569, pre-release). See the [Supported](/sonarr/supported) page.

## What is new in v5

- OIDC sign-in and the first-user and reset-token environment variables above (v5.0.0.2569, pre-release).
- Reject Unaired Releases and Air Date Grace Period on [Release Profiles](/sonarr/settings#release-profiles) (v5.0.0.2569, pre-release).
- The RQBit download client (v5.0.0.2569, pre-release). See [Supported](/sonarr/supported).
- An [Empty Root Folder](/sonarr/system#empty-root-folder) health warning (v5.0.0.2569, pre-release).
- Sonarr v5 is built on .NET 10 (v5.0.0.2569, pre-release).

## How does anime search work in v5

All three changes were added in Sonarr v5.0.0.2569 (pre-release).

- Season search: Sonarr v4 searches an anime season episode by episode. Sonarr v5 does that only for a season that has not fully aired, and uses the season search for an aired season ([Sonarr PR #8833](https://github.com/Sonarr/Sonarr/pull/8833)).
- Season aliases in search: many anime seasons are released under their own title, for example `Anime S2` or `Anime 2nd Season`. Sonarr v5 searches these aliases without adding a season number ([Sonarr PR #8837](https://github.com/Sonarr/Sonarr/pull/8837)).
- Season aliases in parsing: a season pack named only by its season title is matched to the right season ([Sonarr PR #8836](https://github.com/Sonarr/Sonarr/pull/8836)).
