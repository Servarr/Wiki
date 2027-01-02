---
title: Lidarr Appdata Directory
description: >-
  Guide to Lidarr application data directory structure, configuration files, and
  data management
published: true
date: '2026-12-14T15:59:51.143Z'
tags:
  - lidarr
  - appdata
  - configuration
  - directory
  - files
  - data
  - structure
editor: markdown
dateCreated: '2021-06-09T15:53:13.142Z'
---

> Below are the default paths for the application data directory {.is-info}

> All instances of `$USER` are placeholders for the user the application is running under. {.is-warning}

# Windows

`%ProgramData%\Lidarr`

# Linux

Unless otherwise specified Lidarr will store it's application data in the home folder of the user Lidarr is running under `/home/$USER/.config/Lidarr` or `~/.config/Lidarr`

The installation instructions specify `/var/lib/lidarr`

# MacOS (OSX)

{#os-x}

`/Users/$USER/Library/Application Support/Lidarr` or `~/Library/Application Support/Lidarr`

# Synology

DSM 7: `/volume1/@appdata/lidarr/.config/Lidarr`

DSM 6: `/volume1/@appstore/lidarr/var/.config/Lidarr`

# QNAP

`/share/MD0_DATA/homes/admin/.config/Lidarr`

`/share/CACHEDEV1_DATA/Lidarr_CONFIG`

# Docker

`/config`

- This will vary based on where the user maps `/config` to on their host system

# Arguments

The `-data=` argument forces the location of the AppData folder, so your startup command may be forcing a specific location. This is required when running more than one instance. On Windows this would be `/data=`

The `-nobrowser` argument refrains from launching/opening the browser on startup. On Windows this would be `/nobrowser`
