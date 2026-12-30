---
title: 'Lidarr Plugins: Install and Manage'
description: >-
  How to update Lidarr to a version with plugin support, then install,
  configure, update, and remove community plugins
published: true
date: '2026-11-22T16:00:48.283Z'
tags:
  - lidarr
  - installation
  - plugins
  - configuration
editor: markdown
dateCreated: '2026-10-05T16:28:23.660Z'
---

This guide walks through getting a community plugin running in Lidarr, from updating Lidarr through updating or removing the plugin later. For the list of available plugins and their settings, see [Lidarr Plugins](/lidarr/plugins).

## Before you start

Plugins add indexers, download clients, import lists, and other features that Lidarr doesn't ship with. Community developers write and support them. The Lidarr team doesn't review or endorse any plugin.

Plugin support is in every Lidarr branch starting with `3.1.6.5079`, the first stable (`master`) release to include it. You don't need to switch branches.

Back up Lidarr from **System** > **Backup** before you continue.

## Update Lidarr

Check your version under **System** > **Status**. If it's older than `3.1.6.5079`, update Lidarr.

- **Native installs on Windows, macOS, and Linux:** Go to **System** > **Updates** and install the newest update.
- **Docker:** Pull the image you already use, then recreate the container. Don't update Lidarr from inside a running container.

Some plugin READMEs still tell you to switch to the `develop` or `nightly` branch, or to use the `ghcr.io/hotio/lidarr:pr-plugins` image. You don't need either. The stable images include plugin support.

> If you switched to `develop` or `nightly` earlier only to use plugins, you can switch back to `master` once its version is the same as or newer than the one you run. Switching to an older version still requires restoring a backup made before you switched, because database changes can't be undone. Lidarr fails with errors such as `Error parsing column 10 (Protocol=TorrentDownloadProtocol - String)` if you skip the restore.
{.is-info}

## Install a plugin

1. Go to **System** > **Plugins**.
2. Paste the plugin's GitHub URL, for example `https://github.com/allquiet-hub/Lidarr.Plugin.Slskd`, then select **Install**.
3. Watch the progress in the lower-left corner. Installation takes a few seconds.
4. When Lidarr shows **Restart Required**, restart Lidarr.

Lidarr downloads the newest GitHub release that matches your version of Lidarr. If a release lists a `Minimum Lidarr Version` that's newer than your build, Lidarr skips it and installs an older compatible release instead. If no release is compatible, the install fails. Update Lidarr and try again.

Lidarr stores installed plugins in the `plugins` folder inside your [AppData directory](/lidarr/appdata-directory), sorted by owner and plugin name.

### Install from a specific branch

To install a development or test build, add `/tree/<branch>` to the URL. For example:

```text
https://github.com/TypNull/Tubifarry/tree/develop
```

Lidarr installs the newest release published from that branch.

## Set up the plugin

Most plugins add an indexer, a download client, or both. Each plugin's section on [Lidarr Plugins](/lidarr/plugins) lists the settings it needs. After you add them, finish these steps.

### Enable the protocol in a Delay Profile

Plugins that download music add their own download protocol. Lidarr only grabs releases from protocols turned on in the artist's Delay Profile, so you must do this step.

1. Go to **Settings** > **Profiles** and scroll to **Delay Profiles**.
2. Select the wrench icon on the profile you want to use. Most setups only have the default profile.
3. Turn on the plugin's protocol, then select **Save**.
4. Optionally, drag the protocol higher in the list to prefer it over Usenet and Torrent.

If you skip this step, Interactive Search shows the plugin's releases as rejected with a message like `<Name>DownloadProtocol is not enabled for this artist`.

### Allow the qualities the plugin returns

Go to **Settings** > **Profiles** and edit the Quality Profile your artists use. Allow the formats the plugin returns, such as `FLAC` or `AAC-256`. Otherwise Lidarr rejects the releases for quality.

### Keep lyrics files (optional)

The TrevTV Deezer, Qobuz, and Tidal download clients can save `.lrc` lyrics files next to the audio. To import them:

1. Go to **Settings** > **Media Management**.
2. Turn on **Import Extra Files**.
3. Add `lrc` to the list of extensions, then select **Save Changes**.

## Update a plugin

Lidarr doesn't check for plugin updates in the background or install them on its own. It checks each plugin's GitHub releases when you open **System** > **Plugins**.

1. Go to **System** > **Plugins**. The table shows the installed and available version of each plugin.
2. When an update is available, an update icon appears in the plugin's row. Select it.
3. Restart Lidarr.

## Remove a plugin

1. Go to **System** > **Plugins**.
2. Select the delete icon in the plugin's row.
3. Restart Lidarr.

Remove the plugin's indexers, download clients, and other settings from Lidarr before you uninstall it. Otherwise they stay in your settings and fail health checks.

## Troubleshooting

- **The Plugins menu item is missing:** Your Lidarr version is older than `3.1.6.5079`. Update Lidarr as described above.
- **The plugin doesn't appear after installing:** Restart Lidarr. Plugins load only at startup.
- **"Plugins failed to load" health warning:** A plugin is incompatible with your Lidarr build or failed to load. Check the Lidarr log for the plugin name and error, then update or remove the plugin. See [System](/lidarr/system#plugins-failed-to-load).
- **The install fails with no compatible release:** Your Lidarr build is older than the plugin's `Minimum Lidarr Version`. Update Lidarr.
- **Docker install fails to write files:** The user running Lidarr needs write access to `/config/plugins`. Check the `PUID` and `PGID` values and the permissions on your config volume.
- **Releases show as rejected in Interactive Search:** Turn on the plugin's protocol in your Delay Profile and allow the right qualities in your Quality Profile.

For problems with a specific plugin, open an issue on that plugin's GitHub repository. The Lidarr team can't support third-party plugins.

