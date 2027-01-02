---
title: Sonarr System
description: >-
  System information, logs, scheduled tasks, and status monitoring for Sonarr
  administration and troubleshooting
published: true
date: '2026-12-14T16:18:15.388Z'
tags:
  - sonarr
  - system
  - logs
  - administration
  - tasks
  - status
editor: markdown
dateCreated: '2021-09-08T17:58:43.288Z'
---

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Status](#status)
  - [Health](#health)
    - [System Warnings](#system-warnings)
      - [Invalid API Key](#invalid-api-key)
      - [Package Maintainer Message](#package-maintainer-message)
      - [New update is available](#new-update-is-available)
      - [Cannot install update because startup folder and/or UI folder are not writable by the user](#cannot-install-update-because-startup-folder-andor-ui-folder-are-not-writable-by-the-user)
      - [Cannot install update because startup folder is in an App Translocation folder](#cannot-install-update-because-startup-folder-is-in-an-app-translocation-folder)
      - [Updating will not be possible to prevent deleting AppData on Update](#updating-will-not-be-possible-to-prevent-deleting-appdata-on-update)
      - [Failed to resolve the IP Address for the Configured Proxy Host](#failed-to-resolve-the-ip-address-for-the-configured-proxy-host)
      - [Proxy Failed Test](#proxy-failed-test)
      - [System Time is off by more than 1 day](#system-time-is-off-by-more-than-1-day)
      - [Allowed Hosts Not Configured](#allowed-hosts-not-configured)
      - [OIDC Not Configured](#oidc-not-configured)
      - [OIDC Authority Not Secure](#oidc-authority-not-secure)
      - [OIDC Configuration Unavailable](#oidc-configuration-unavailable)
      - [Password Reset Token](#password-reset-token)
    - [Download Clients](#download-clients)
      - [No download client is available](#no-download-client-is-available)
      - [Unable to communicate with download client](#unable-to-communicate-with-download-client)
      - [Download clients are unavailable due to failures](#download-clients-are-unavailable-due-to-failures)
      - [Enable Completed Download Handling](#enable-completed-download-handling)
      - [Downloading into Root Folder](#downloading-into-root-folder)
      - [Bad Download Client Settings](#bad-download-client-settings)
      - [Bad Remote Path Mapping](#bad-remote-path-mapping)
      - [Docker bad remote path mapping](#docker-bad-remote-path-mapping)
      - [Permissions Error](#permissions-error)
      - [Remote File was removed part way through processing](#remote-file-was-removed-part-way-through-processing)
      - [Remote Path is Used and Import Failed](#remote-path-is-used-and-import-failed)
      - [Completed Download Handling is disabled](#completed-download-handling-is-disabled)
      - [Download Client Removes Completed Downloads](#download-client-removes-completed-downloads)
      - [Download Client Has Sorting Enabled](#download-client-has-sorting-enabled)
    - [Indexers](#indexers)
      - [No indexers available with automatic search enabled, Sonarr will not provide any automatic search results](#no-indexers-available-with-automatic-search-enabled-sonarr-will-not-provide-any-automatic-search-results)
      - [No indexers available with RSS sync enabled, Sonarr will not grab new releases automatically](#no-indexers-available-with-rss-sync-enabled-sonarr-will-not-grab-new-releases-automatically)
      - [No indexers are enabled](#no-indexers-are-enabled)
      - [All search-capable indexers are temporarily unavailable due to recent indexer errors](#all-search-capable-indexers-are-temporarily-unavailable-due-to-recent-indexer-errors)
      - [No indexers available with Interactive Search Enabled](#no-indexers-available-with-interactive-search-enabled)
      - [Indexers are unavailable due to failures](#indexers-are-unavailable-due-to-failures)
      - [Jackett All Endpoint Used](#jackett-all-endpoint-used)
        - [Solutions](#solutions)
      - [Indexer Download Client is Invalid](#indexer-download-client-is-invalid)
    - [Notifications](#notifications)
      - [Notifications are unavailable due to failures](#notifications-are-unavailable-due-to-failures)
    - [Media & Lists](#media--lists)
      - [Series Removed from TheTVDB](#series-removed-from-thetvdb)
      - [Lists are unavailable due to failures](#lists-are-unavailable-due-to-failures)
      - [Import List Missing Root Folder](#import-list-missing-root-folder)
      - [Missing Root Folder](#missing-root-folder)
      - [Empty Root Folder](#empty-root-folder)
      - [Series Path Mount is Read Only](#series-path-mount-is-read-only)
    - [Metadata](#metadata)
      - [Metadata Consumer using deprecated Kometa integration](#metadata-consumer-using-deprecated-kometa-integration)
    - [Other](#other)
      - [Cannot Write to Recycling Bin](#cannot-write-to-recycling-bin)
  - [Disk Space](#disk-space)
  - [About](#about)
  - [More Info](#more-info)
- [Tasks](#tasks)
  - [Scheduled](#scheduled)
  - [Queue](#queue)
- [Backup](#backup)
- [Updates](#updates)
- [Events](#events)
- [Log Files](#log-files)

# Status

## Health

- This page contains a list of health checks errors. These health checks are periodically performed performed by Sonarr and on certain events. The resulting warnings and errors are listed here to give advice on how to resolve them.

### System Warnings

#### Invalid API Key

{#invalid-api-key}

- Your API key is invalid or too short. The API key must be at least 20 characters long. You can update your API key in Settings or the config file.

#### Package Maintainer Message

- Your package maintainer has a message for you. This is controlled by your maintainer and not Sonarr.

#### New update is available

- A newer version of Sonarr is available. This warning fires once your installed build is more than 14 days old and a newer release exists, regardless of whether Auto-Updating is enabled. On a native install, go to System => Updates and press Install. On Docker, do not press Install inside the container; instead pull the new image tag and recreate the container.

> This warning will not appear if your current version is less than 14 days old
{.is-info}

#### Cannot install update because startup folder and/or UI folder are not writable by the user

{#cannot-install-update-because-ui-folder-is-not-writable-by-the-user}

{#cannot-install-update-because-startup-folder-is-not-writable-by-the-user}

This means Sonarr will be unable to update itself. You'll have to update Sonarr manually or set the permissions on Sonarr's Startup directory (the installation directory) to allow Sonarr to update itself.

#### Cannot install update because startup folder is in an App Translocation folder

In macOS Sierra, Apple added a strange security feature called App Translocation (sometimes known as Gatekeeper Path Randomization) which means that after downloading an application, if you do not move the resulting application somewhere (anywhere!), with the Finder (you must use the Finder!), the application will be run as if it is located at a randomly chosen path by the system.

#### Updating will not be possible to prevent deleting AppData on Update

Sonarr detected that AppData folder for your Operating System is located inside the directory that contains the Sonarr binaries. Normally it would be C:\ProgramData for Windows and, ~/.config for linux.

Please look at System => Info to see the current AppData & Startup directories.
This means Sonarr will be unable to update itself without risking data-loss.
If you're on Linux, you will probably have to change the home directory for the user that is running Sonarr and copy the current contents of the ~/.config/Sonarr directory to preserve your database.

#### Failed to resolve the IP Address for the Configured Proxy Host

{#proxy-failed-resolve-ip}

Review your proxy settings and ensure they are accurate
Ensure your proxy is up, running, and accessible

#### Proxy Failed Test

{#proxy-failed-test}

Your configured proxy failed to test successfully, review the HTTP error provided and/or check logs for more details.

#### System Time is off by more than 1 day

{#system-time-off}

System time is off by more than 1 day. Scheduled tasks may not run correctly until the time is corrected
Review your system time and ensure it is synced to an authoritative time server and accurate

#### Allowed Hosts Not Configured

{#allowed-hosts-not-configured}

- Allowed Hosts is not configured, so Sonarr will accept requests for any hostname. Set [Allowed Hosts](/sonarr/settings#host) to a comma-separated list of the hostnames and IP addresses Sonarr should answer to; use `*.` as a wildcard for subdomains (for example `*.example.com`). When Authentication Required is not `Enabled`, at least one host is required and Sonarr rejects a blank value on save; a blank value is accepted only when Authentication Required is `Enabled`.
- This warning only appears when Authentication Required is not set to `Enabled`, because restricting hostnames adds no protection once every request must authenticate. The check runs at startup and whenever the config is saved.

#### OIDC Not Configured

{#oidc-not-configured}

- Added in Sonarr v5.0.0.2569 (pre-release). Authentication is set to OpenID Connect (OIDC), but the Authority, Client ID, Client Secret, User, and Scopes are not all set.
- Fill in every field under [Settings => General => Security](/sonarr/settings#security), or set the `SONARR__AUTH__OIDC*` [environment variables](/sonarr/environment-variables). Until then, signing in with your identity provider will not work.

#### OIDC Authority Not Secure

{#oidc-authority-not-secure}

- Added in Sonarr v5.0.0.2569 (pre-release). The OIDC Authority must start with `https://`.
- Change the Authority to the HTTPS address of your identity provider.

#### OIDC Configuration Unavailable

{#oidc-configuration-unavailable}

- Added in Sonarr v5.0.0.2569 (pre-release). Sonarr could not retrieve the OIDC configuration from the Authority, so signing in with your identity provider fails until it is reachable.
- Check that the Authority address is correct, that Sonarr can reach it (DNS, firewall, proxy), and that its certificate is valid.

#### Password Reset Token

{#password-reset-token}

- Added in Sonarr v5.0.0.2569 (pre-release). A password reset token is set through the `SONARR__AUTH__RESETTOKEN` environment variable. Remove the variable once you no longer need it.
- A token shorter than 20 characters is ignored, and Sonarr shows a warning instead of a notice.

### Download Clients

#### No download client is available

{#no-download-client-is-available}

A properly configured and enabled download client is required for Sonarr to be able to download media. Since Sonarr supports different download clients, you should determine which best matches your requirements. If you already have a download client installed, you should configure Sonarr to use it and create a category. See Settings => Download Client.

#### Unable to communicate with download client

{#unable-to-communicate-with-download-client}

Sonarr was unable to communicate with the configured download client. Please verify if the download client is operational and double check the url. This could also indicate an authentication error.
This is typically due to improperly configured download client. Things you can typically check:
Your download clients IP Address if its on the same bare metal machine this is typically 127.0.0.1
The Port number of that your download client is using these are filled out with the default port number but if you've changed it you will need to have the same one entered into Sonarr.
Ensure SSL encryption is not turned on if you're using both your Sonarr instance and your download client on a local network. See the SSL FAQ entry for more information.

#### Download clients are unavailable due to failures

{#download-clients-are-unavailable-due-to-failures}

One or more of your download clients is not responding to requests made by Sonarr. Therefore Sonarr has decided to temporarily stop querying the download client on it's normal 1 minute cycle, which is normally used to track active downloads and import finished ones. However, Sonarr will continue to attempt to send downloads to the client, but will in all likeliness fail.
You should inspect System => Log Files to see what the reason is for the failures.
If you no longer use this download client, disable it in Sonarr to prevent the errors.

#### Enable Completed Download Handling

- Sonarr requires Completed Download Handling to be able to import files that were downloaded by the download client. It is recommended to enable Completed Download Handling.
(Completed Download Handling is enabled by default...)

#### Docker bad remote path mapping

{#docker-bad-remote-path-mapping}

- This error is typically associated with bad docker paths within either your download client or Sonarr

- An example of this would be:
  - Download client: Download Path: /mnt/user/downloads:/downloads
  - Sonarr: Download Path: /mnt/user/downloads:/data
- Within this example the download client places its downloads into /downloads and therefore tells Sonarr when its complete that the finished episode is in /downloads. Sonarr then comes along and says "Okay, cool, let me check in /downloads" Well, inside Sonarr you did not allocate a /downloads path you allocated a /data path so it throws this error.
- The easiest fix for this is CONSISTENCY if you use one scheme in your download client, use it across the board.

- Team Sonarr is a big fan of simply using /data.
  - Download client: /mnt/user/data/downloads:/data/downloads
  - Sonarr: /mnt/user/data:/data

- Now within the download client you can specify where in /data you'd like to place your downloads, now this varies depending on the client but you should be able to tell it "Yeah download client place my files into." /data/torrents (or usenet)/tv and since you used /data in Sonarr when the download client tells Sonarr it's done Sonarr will come along and say "Sweet, I have a /data and I also can see /torrents (or usenet)/tv all is right in the world."
- There are many great write ups: our wiki [Docker Guide](/docker-guide) and TRaSH's [Hard links and Instant Moves (Atomic-Moves)](https://trash-guides.info/hardlinks/). Now these guides place heavy emphasis on Hard links and Atomic moves, but the general concept of containers and how path mapping works is the core of these discussions.

- See [TRaSH's Remote Path Guide](https://trash-guides.info/Sonarr/Sonarr-remote-path-mapping/) for more information.

#### Downloading into Root Folder

{#downloads-in-root-folder}

- Within the application, a root folder is defined as the configured media library folder. This is not the root folder of a mount. Your download client has an incomplete or complete (or is moving completed downloads) into your root (library) folder.
- This frequently causes issues - including data loss - and should not be done. To fix this change your download client so it is not placing downloads within your root folder. Note that 'placing' also includes if your download client category is set to your root folder or if NZBGet/SABnzbd have sort enabled and are sorting to your root folder.
- Please note that this check looks at all defined/configured root folders added not only root folders currently in use. In other words, the folder your download client downloads into or moves completed downloads to, should not be the same folder you have configured as your root/library/final media destination folder in the *arr application.
- Configured Root Folders (aka Library folders) can be found in [Settings => Media Management => Root Folders](/sonarr/settings/#root-folders)
- One example is if your downloads are going into `/data/downloads` then you have a root folder set as `/data/downloads`.
- It is suggested to use paths like `/data/media/` for your root folder/library and `/data/downloads/` for your downloads.
- Review our [Docker Guide](/docker-guide) and TRaSH's [Hard links and Instant Moves (Atomic-Moves) Guide](https://trash-guides.info/hardlinks/) for more information on the correct and optimal path setup. Note that the concepts apply for docker and non-docker

> Your download folder where your download client places the downloads and your root/library folder MUST be separate. \*Arr will import the file(s) from your download client's folder into your library. The download client should not move anything or download anything to your library.
{.is-warning}

#### Bad Download Client Settings

{#bad-download-client-settings}

- The location your download client is downloading files to is causing problems. Check the logs for further information. This may be permissions or attempting to go from windows to linux or linux to windows without a remote path map.

#### Bad Remote Path Mapping

{#bad-remote-path-mapping}

- The location your download client is downloading files to is causing problems. Check the logs for further information. This may be permissions or attempting to go from windows to linux or linux to windows without a remote path map. See [TRaSH's Remote Path Guide](https://trash-guides.info/Sonarr/Sonarr-remote-path-mapping/) for more information.

#### Permissions Error

{#permissions-error}

- Sonarr or the user sonarr is running as cannot access the location your download client is downloading files to. This is typically a permission issue.

#### Remote File was removed part way through processing

{#remote-path-file-removed}

- A file accessible via a remote path map appears to have been removed prior to processing completing.

#### Remote Path is Used and Import Failed

{#remote-path-import-failed}

- Check your logs for more info; Refer to our Troubleshooting Guides

#### Completed Download Handling is disabled

{#completedfailed-download-handling}

{#completed-download-handling-is-disabled}

- It's required to use Completed Download Handling since it provides better compatibility for the unpacking and post-processing logic of various download clients. With it, Sonarr will only import a download once the download client reports it as ready.
- If completed download handling is disabled:
  - All imports must be handled manually
  - This healthcheck will persist and cannot be dismissed or disabled
  - Episodes will always be missing in Sonarr and eligible to be grabbed in perpetuity
    - Episodes manually moved and renamed by the user into the series' folder in Sonarr's library folder will possibly be picked up by the twice daily rescan if named properly and thus not be missing at that point.
  - The user will need to manually unmonitor or configure an On Grab custom script to unmonitor episodes.
  - FlexGet is likely a better tools for one's usecase if they do not wish to use Sonarr's media library management functionalites and simply require something to parse rss feeds and send releases to the download client

> \* Completed Download Handling only works properly if the download client and Sonarr are on the same machine since it gets the path to be imported directly from the download client otherwise a remote map is needed.
> \* Completed Download Handling requires Sonarr has read and write access to the completed download directory
{.is-warning}

#### Download Client Removes Completed Downloads

{#download-client-removes-completed-downloads}

- It's required that your download client retain its history of completed downloads until Sonarr has imported them. If history retention is disabled then \*Arr may not see the completed download before it is removed from the download client. Your download client should be set to keep (usenet) and pause not remove (torrents) downloads after completion: **either indefinitely or for at least 14 days**.
  - Sabnzbd: Switches => Post Processing => Keep Jobs **must** be set to 14 days or greater OR be set to Keep All History
- Removing completed downloads from your client can be managed by Sonarr and enabled via the download client settings in \*Arr. Thus \*Arr can ensure that your download client history is cleaned up.

#### Download Client Has Sorting Enabled

{#download-folder-and-library-folder-not-different-folders}

- One of your download clients has sorting enabled. This causes Sonarr to be unable to find completed downloads because the files are moved or renamed by the download client before Sonarr can import them. Disable sorting in your download client to resolve this.

### Indexers

#### No indexers available with automatic search enabled, Sonarr will not provide any automatic search results

{#no-indexers-available-with-automatic-search-enabled-sonarr-will-not-provide-any-automatic-search-results}

- Simply put you do not have any of your indexers set to allow automatic searches
Go into Settings > Indexers, select an indexer you'd like to allow Automatic Searches and then click save.

#### No indexers available with RSS sync enabled, Sonarr will not grab new releases automatically

- Sonarr uses the RSS feed to pick up new releases as they come along. [See the FAQ for more information](/sonarr/faq#how-does-sonarr-find-episodes)
- To correct this issue go to Settings > Indexers, select an indexer you have and enable RSS Sync.

#### No indexers are enabled

- Sonarr requires indexers to be able to discover new releases. All your indexers are disabled or you do not have any indexers added.

#### All search-capable indexers are temporarily unavailable due to recent indexer errors

{#all-search-capable-indexers-are-temporarily-unavailable-due-to-recent-indexer-errors}

{#enabled-indexers-do-not-support-searching}

- Every indexer capable of searching has recently failed and is in Sonarr's failure backoff, so no indexer is currently available for a search. This is transient, not a sign that your enabled indexers lack search support. Resolve the underlying indexer errors (check System => Logs and the indexer's status) rather than adding another indexer; once an indexer passes its `Test` or the backoff period elapses, it becomes available again.

#### No indexers available with Interactive Search Enabled

- None of the indexers you have enabled and available support interactive searching. This means the application will only be able to find new releases via the RSS feeds or an automatic search.

#### Indexers are unavailable due to failures

- After repeated failures, Sonarr waits longer between retries, up to 24 hours. In Sonarr v5 (pre-release), if an indexer returns HTTP 429 with a valid, nonzero `Retry-After` delay, Sonarr uses that exact delay. If the header is missing, invalid, or zero, Sonarr uses the usual retry schedule with a minimum wait of one hour.
- A separate health check looks for blocked indexers whose first failure was more than six hours ago. Sonarr reports a warning if this affects some enabled indexers and an error if it affects all of them.
- This mechanism is triggered if Sonarr was unable to get a response from the indexer (could be caused DNS, proxy/vpn connection, authentication, or an indexer issue), or was unable to fetch the nzb/torrent file from the indexer. Please inspect the logs to determine what kind of error caused the problem.
- You can prevent this warning by disabling the affected indexer.
- Run a `Test` on the indexer to force Sonarr to recheck the indexer; please note that the Health Check warning will not always disappear immediately and you may need to run the `Check Health` Task

#### Jackett All Endpoint Used

- The Jackett /all endpoint is convenient, but that is its only benefit. Everything else is potential problems, so adding each tracker individually is now required.
- [Even Jackett's Devs says it should be avoided and should not be used.](https://github.com/Jackett/Jackett#aggregate-indexers)
- Using the /all endpoint has no advantages, only disadvantages:
  - you lose control over indexer specific settings (categories, search modes, etc.)
  - mixing search modes (IMDB, query, etc.) might cause low-quality results
  - indexer specific categories (\>= 100000) cannot be used.
  - slow indexers will slow down the overall result
  - total results are limited to 1000
  - if one of the trackers in /all returns an error, \*Arr will disable it and now you do not get any results.

##### Solutions

- Add each tracker in Jackett manually as an indexer in \*Arr
- Check out [Prowlarr](/prowlarr) which can sync indexers to \*Arr and from the Lidarr/Radarr development team.
- Check out [NZBHydra2](https://github.com/theotherp/nzbhydra2) which can sync indexers to \*Arr. But do not use their single aggregate endpoint and use `multi` if sync will be used.

#### Indexer Download Client is Invalid

{#invalid-indexer-download-client-setting}

- One or more of your indexers has a download client configured that no longer exists or is disabled in Sonarr. Go to Settings => Indexers and select the affected indexer, then update or remove the download client setting.

### Notifications

#### Notifications are unavailable due to failures

{#notifications-are-unavailable-due-to-failures}

- One or more of your notification connections is failing. Sonarr will back off and reduce the frequency of attempts. Review System => Events and check the logs to determine the cause of the failures. If you no longer use this notification, disable it in Sonarr to prevent the errors.

### Media & Lists

#### Series Removed from TheTVDB

- The affected series was/were removed from [The TVDb](https://thetvdb.com). This usually happens because the series is a duplicate or considered part of a different series. Alternatively, TVDb may treat it as a Series; hopefully TMDb does as well so [Radarr](/radarr) can be used instead. To correct this you will need to remove the affected series and add the correct series if applicable.

#### Lists are unavailable due to failures

{#import-lists-are-unavailable-due-to-failures}

- Typically this simply means that Sonarr is no longer able to communicate via API or via logging in to your chosen list provider. Your best bet if the problem persists is to contact them in order to rule them out, as their systems maybe overloaded from time to time.
- Review System => Events filtered for Warning (Warning & Errors) to see the historical failures or check logs for details.

#### Import List Missing Root Folder

{#import-list-missing-root-folder}

- One or more of your import lists are configured to a root folder that is not accessible to Sonarr.
- This may be permissions issues, a missing mount, or simply needing to update the lists after reorganizing your setup.

#### Missing Root Folder

{#missing-root-folder}

- A root folder is added to Sonarr and does not exist or is not accessible.
- This check only evaluates the root folders your existing series use, so it fires when a Series is looking for a root folder but that root folder is no longer available. An import list pointed at a missing root folder is a separate check; see [Import List Missing Root Folder](#import-list-missing-root-folder).
- If you would like to remove this warning simply find the series that is still using the old root folder and edit it to the correct root folder.

- Easiest way to find the problem series is to:

  - Go to the Series page
  - Create a custom filter on `Root Folder Path` with the old root folder path
  - Click `Select Series`, select the series, click `Edit`, choose the new path in the `Root Folder` drop down, and click `Apply Changes`
  - A pop-up asks whether to move the series folders to the new root folder. Moving the files also renames the series folders per the Series Folder Format in settings. Select `No, I'll Move the Files Myself` if you do not want Sonarr to move your files
  - Run the Check Health Task in System => Tasks

#### Empty Root Folder

{#empty-root-folder}

- Added in Sonarr v5.0.0.2569 (pre-release). A root folder that holds series is empty. This usually means the drive or network share is not mounted, so Sonarr sees an empty folder instead of your library.
- Check that the mount is present and readable by the user Sonarr runs as. If the folder is meant to be empty, add series to it or point your series at a different root folder.

#### Series Path Mount is Read Only

{#series-mount-ro}

A mount containing a series path is read only and is not writable by the user Sonarr is running as.

### Metadata

#### Metadata Consumer using deprecated Kometa integration

- A metadata consumer is using the Kometa (formerly Plex Meta Manager) integration which has been deprecated (removed in Sonarr v5.0.0.2569, pre-release). Please remove or reconfigure the Kometa metadata consumer in Settings => Metadata.

### Other

#### Cannot Write to Recycling Bin

{#cannot-write-recycle-bin}

- Sonarr is unable to write to the configured Recycling Bin path. Check that the path exists and that the user Sonarr is running as has write permissions to it.

## Disk Space

- This section will show you available disk space
- In docker this can be tricky as it will typically show you the available space within your Docker image.

## About

- This will tell you about your current install of Sonarr.

## More Info

- Home Page: Sonarr's [home page](https://www.sonarr.tv)
- Wiki: You're here already.
- Reddit: [r/sonarr](https://www.reddit.com/r/sonarr)
- Discord: Join our [discord](https://discord.sonarr.tv/)
- Donations: If you're feeling generous and would like to donate, click [the Sonarr donation page](https://sonarr.tv/donate).
- Source: [GitHub](https://www.github.com/sonarr/sonarr)
- Feature Requests: Got a great idea drop it [on the GitHub issues page](https://www.github.com/sonarr/sonarr/issues).

# Tasks

## Scheduled

- This section lists all scheduled tasks that Sonarr runs

- Application Update Check - This will run every on the displayed schedule in the UI, checking to see if Sonarr is on the most current version. If automatic updates are enabled, or you run the task manually, it then updates Sonarr with the configured update mechanism. Settings => General => Updates

> Note: If on Docker this will not update your container as a new image will need to be downloaded.
{.is-warning}

- Backup - This will run a backup of your Sonarr's database on a set schedule more details on this can be found here. More information about backups can be found System => Backups.
- Check Health - Check Health will run on the displayed schedule in the UI checking the overall health of your Sonarr. To see a list of possible health related issues see the Wiki Entry on Health Checks.
- Clean Up Recycle Bin - The recycling bin will be cleared out on the displayed schedule in the UI. This will only be used if the recycling bin is set in File Management
- Housekeeping - On the displayed schedule in the UI this will dust out all the cobwebs, sweeps and vacuums the floors, mops, shines, and even makes nice neat little folded notes just for you. But does not take out the trash. That it just was not paid enough for.
- Import List Sync - On the displayed schedule in the UI this will run your Lists and import any possible new series. More info about lists can be found Settings => Import Lists.
- Messaging Cleanup - On the displayed schedule in the UI this cleans up those messages that appear in the bottom left corner of Sonarr
- Refresh Monitored Downloads - This goes through and refreshes the downloads queue located under Activity. Essentially pinging your download client to check for finished downloads.
- Refresh Series - This goes through and refreshes all the metadata for all monitored and unmonitored series
- RSS Sync - This will run the RSS Sync. This can be changed in Settings => Indexers => Options. More information on the RSS function can be found on our [FAQ](/sonarr/faq)
- Update Scene Mapping - On the displayed schedule in the UI this downloads the latest scene mappings and series aliases

> All these tasks can be ran manually outside their scheduled times by hitting the icon to the far right of each of the tasks.
{.is-info}

## Queue

The queue will show you running and upcoming tasks as well as a history of recently ran tasks as well as how long those tasks took.

# Backup

> If you're looking for how to back/restore your Sonarr instance click [the Sonarr backup FAQ](/sonarr/faq).
{.is-info}

Within the Backup section you will be presented with previous backups (unless you have a fresh install that hasn't made any backups).

- Backup Now - This option will trigger a manual backup of your Sonarr's database
- Restore Backup - This will open a new screen to restore from a previous backup
  - By selecting Choose File this will prompt your browser to open a dialog box to restore from a Sonarr Zip backup

- If you have any previous backups and would like to download them from Sonarr to be placed in a non standard location you simply can select one of these files to download them
- Off to the right of each of the previous download you have two options.

  - Restore (Clock Icon) - To restore from a previous backup - This will open a new window to confirm you want to restore from this backup
  - Delete (Trashcan) - To delete a previous backup

# Updates

The update screen will show the past 5 updates that have been made as well as the current version you are on.
This page will also display the update notes from the Developers telling you what has been fixed or added to Sonarr (Rejoice!)

> A Maintenance Release contains bug fixes and other various improvements. Take a look at the commit history on Github for specifics.
{.is-info}

# Events

The events tab will show you what has been happening within your Sonarr. This can be used to diagnose some light issues. However, this does not replace Trace Logs discussed in Logging.

> Events are the equivalent of INFO Logs. {.is-info}

- Components - This column will tell you what component within Sonarr has been triggered
- Message - This column will tell you what message as been sent from the component from the previous column.
- Gear Icon - This option will allow you to change how many Components/Messages are displayed per page (Default is 50)
- Options at the top of the page
  - Refresh - This option will refresh the current page, pulling a new events log
  - Clear - This will clear the current events log allowing you to start from fresh

# Log Files

- This page will allow you to download and see what current log files are available for Sonarr.

- On the top row there are several options to allow you to control your log files.

- The top row on the far left there is a dropdown that will allow you to switch from Log files and Updater Log Files
  - Log Files - The bread and butter of any support issue more on log files can be found here.
  - Updater Log Files - This will show the log files associated with Sonarr's updater script

> If you're on docker this will be empty as you should be updating by downloading a new docker image
{.is-info}

- Refresh - This will refresh the current page and display any newly created logs
- Delete - This will clear all logs allowing you to start from fresh
- File Name - This will display the file name associated with the log
- Last Written - This is the local time that this particular log file was written to.
  - By default, Sonarr rotates each log at 1 MB and keeps up to 50 archives plus the active file. Change the size under Settings => General => Logging => Log Size Limit and the archive count with [`SONARR__LOG__ROTATE`](/sonarr/environment-variables).
  - The active log is `sonarr.txt`. The newest archive is `sonarr.0.txt`. Higher numbers indicate older files. This log contains `fatal`, `error`, `warn`, and `info` entries.
  - Debug logging adds `sonarr.debug.txt`, which also includes `debug` entries.
  - Trace logging adds `sonarr.trace.txt`, which also includes `debug` and `trace` entries.
