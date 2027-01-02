---
title: Lidarr Settings
description: >-
  Complete configuration guide for Lidarr settings including media management,
  profiles, quality definitions, and metadata preferences
published: true
date: '2026-12-14T16:03:29.117Z'
tags:
  - lidarr
  - settings
  - configuration
  - quality
  - profiles
  - metadata
  - media
editor: markdown
dateCreated: '2021-06-14T21:36:07.513Z'
---

# Lidarr Settings

This page covers the settings available in Lidarr. For field-level detail on a specific area, jump directly to the relevant section below.

# Media Management

{#media-management}

## Track Naming

### Rename Tracks

When enabled, Lidarr renames imported track files according to the format strings below, and reveals the [Standard Track Format and Multi Disc Track Format](#naming-format) fields. When disabled, Lidarr keeps the original filename (or the release name, when it has one) and places the file directly in the artist folder, without an album folder.

> Renaming files that a torrent client is currently seeding will break seeding unless you are using hardlinks. See [Hardlinks and Completed Downloads](/lidarr/concepts#hardlinks-and-completed-downloads) before enabling this.
{.is-warning}

### Replace Illegal Characters

Replaces characters in filenames that aren't valid on the target filesystem (for example, `: / \ * ? " < > |` on Windows). When disabled, Lidarr removes these characters instead of replacing them.

### Colon Replacement

Shown when **Replace Illegal Characters** is enabled. Sets how Lidarr replaces a colon (`:`) in filenames: **Delete**, **Replace with Dash**, **Replace with Space Dash**, **Replace with Space Dash Space**, or **Smart Replace** (default), which uses a dash or a space dash depending on the name.

## Naming Format

The format strings below use tokens to build file and folder names. For a full token reference, see the [Naming Guide](/lidarr/naming-guide).

> **Standard Track Format** and **Multi Disc Track Format** are hidden until you enable **Rename Tracks** under [Track Naming](#track-naming) above.
{.is-info}

### Standard Track Format

The filename template for regular single-disc track files. Lidarr appends the file extension automatically.

Example: `{Album Title}/{track:00} {Track Title}` → `Blood on the Tracks/01 Tangled Up in Blue.flac`

### Multi Disc Track Format

The filename template for tracks on releases with more than one disc. Use `{medium:00}` to include the disc number.

Example: `{Album Title}/{medium:00}-{track:00} {Track Title}` → `Mellon Collie/01-01 Mellon Collie and the Infinite Sadness.flac`

> Enable **Settings → Show Advanced** to reveal **Artist Folder Format**, and the **Folders**, **Importing**, **File Management**, and **Permissions** settings below.
{.is-info}

### Artist Folder Format

The folder name template for each artist at the root folder level. Only artist-level tokens work here.

Example: `{Artist Name}` → `/music/The Beatles/`

## Folders

| Setting | Default | Description |
|---|---|---|
| **Create Empty Artist Folders** | Off | Lidarr creates missing artist folders during a disk scan. It doesn't create them while **Delete Empty Folders** is on. |
| **Delete Empty Folders** | Off | Lidarr removes empty artist and album folders during a disk scan and when it deletes track files. |

## Importing

| Setting | Default | Description |
|---|---|---|
| **Skip Free Space Check** | Off | Skip the available disk space check before importing. Only enable this if Lidarr can't correctly detect free space (some network shares and unusual storage setups). |
| **Minimum Free Space** | 100 MB | Lidarr will refuse to import if available space in the root folder falls below this value. |
| **Use Hardlinks Instead of Copy** | On | Use hardlinks when the source and destination are on the same filesystem. Hardlinks avoid copying data and allow seeding to continue. Falls back to copy if hardlinks aren't supported. |
| **Import Using Script** | Off | Copy files for import with your own script (for example, to transcode). Enabling it shows **Import Script Path**. |
| **Import Extra Files** | Off | Import sidecar files with the same base name alongside audio files at import time (for example, lyric files, NFO files, cover images). See below. |
| **Extra File Extensions** | `srt` | Comma-separated list of file extensions to import when you enable **Import Extra Files**. The UI labels this text box **Import Extra Files** too. Example: `lrc,nfo,jpg,png`. Don't use `*`; the code treats it as a literal character, not a wildcard, and it matches nothing. |

### How Import Extra Files works

When enabled, Lidarr scans the **same directory as each downloaded track file** immediately after that track imports. It looks for sidecar files: files whose name (without extension) starts with the track's name (without extension). For example, when importing `01 Song.flac`, Lidarr will consider `01 Song.lrc`, `01 Song.nfo`, and `01 Song.jpg` as candidates. Lidarr ignores files like `cover.jpg` or `album.nfo` whose name doesn't start with the track's filename.

Matching files are then filtered against the configured extension list. Files that pass are:

1. Moved into the **library folder** alongside the imported track (or hardlinked/copied if the download is seeding and is read-only).
2. Renamed to match the track filename, preserving the extension.
3. Recorded in Lidarr's database and associated with the track file.

**NFO files:** Lidarr imports only the first matching NFO file for each track. Lidarr skips later matching NFO files to prevent duplicates.

**Lyric files** (`.lrc`, `.txt`, `.utf`, `.utf8`, `.utf-8`): a separate lyric manager handles these with priority over the general extra-file handler. The extension must still be in the extension list. Lidarr imports them with the same base name as the track and renames them alongside it.

**When you move an artist to a new root folder**, all files in the artist directory move together at the filesystem level, including extra files Lidarr isn't tracking. Lidarr tracks extra files relative to the artist folder, so stored paths update correctly during the move.

> The `*` wildcard isn't supported in the extension list. The code matches by `filename.EndsWith(extension)`; a file never literally ends in `*`. List explicit extensions only.
{.is-warning}

## File Management

| Setting | Default | Description |
|---|---|---|
| **Propers and Repacks** | Prefer and Upgrade | How to handle proper/repack releases. **Prefer and Upgrade** grabs and upgrades to propers when found. **Do not Upgrade Automatically** includes them in scores but won't autograb. **Do Not Prefer** treats them as equal to the original release. |
| **Rescan Artist Folder after Refresh** | Always | When to rescan after a metadata refresh. Despite the name, this doesn't scope the rescan to just that artist: refreshing an existing artist rescans every configured root folder, not only the refreshed artist's own folder (a newly-added artist is the one exception, whose first scan is scoped to its own folder). **Always** rescans after a manual refresh, and after a scheduled refresh that changed the artist's information. **After Manual Refresh** only rescans when triggered manually. **Never** disables rescanning. |
| **Watch Root Folders for file changes** | On | Rescan automatically when files change in a root folder (additions, deletions, renames). Disabling this means Lidarr only discovers changes during scheduled rescans. |
| **Allow Fingerprinting** | For new imports only | Use audio fingerprinting to match tracks more accurately. **Always** also fingerprints files already on disk, which slows scans. **Never** turns it off. |
| **(Advanced) AcoustID API Key** | (empty) | Lidarr develop builds after v4.0.0.5292 requires a user key for fingerprint lookups. Select **Show Advanced** and set **Allow Fingerprinting** to an option other than **Never**. Paste your [AcoustID user key](https://acoustid.org/api-key) or select **Connect to AcoustID**. |
| **Change File Date** | None | Set the file date on import and rescan. **Album Release Date** uses the album's release date. |

## Permissions

These settings apply to Linux and macOS only. Leave disabled on Windows.

| Setting | Default | Description |
|---|---|---|
| **Set Permissions** | Off | Set file and folder permissions on imported files. |
| **chmod Folder** | 755 | Octal permission mode applied to folders on import (for example, `755` = rwxr-xr-x). |
| **chown Group** | (empty) | Group to assign to imported files and folders. The Lidarr process user must be a member of this group. |

## Recycling Bin

| Setting | Default | Description |
|---|---|---|
| **Recycling Bin** | (empty) | Path to a recycling bin folder. When Lidarr deletes files, they're moved here rather than permanently deleted. Leave empty to skip the recycle bin. |
| **Recycling Bin Cleanup** | 7 days | Number of days before files in the recycle bin are permanently deleted. Set to `0` to disable automatic cleanup. |

## Root Folders

Root folders are the top-level directories where Lidarr stores your library. Each imported artist gets a subfolder inside a root folder.

Click **Add (+)** to add a root folder. The path must exist and Lidarr must have read and write access to it. A root folder must not overlap with your download client's output directory.

> Don't point a root folder at a cloud storage mount (Dropbox, OneDrive, Google Drive). Lidarr writes audio tags and metadata frequently; cloud storage APIs have rate limits that will cause failures.
{.is-warning}

## Metadata Profiles

{#metadata-profiles}

Metadata profiles control which release types are visible per artist. Lidarr hides releases whose types or status aren't in the assigned profile and won't monitor or search for them.

### Fields

| Field | Description |
|---|---|
| **Name** | Profile name. |
| **Primary Album Types** | Checkboxes for each MusicBrainz primary type. |
| **Secondary Album Types** | Checkboxes for each MusicBrainz secondary type. |
| **Release Statuses** | Checkboxes for **Official**, **Promotion**, **Bootleg**, and **Pseudo-Release**. |

### Primary Album Types

| Type | Description |
|---|---|
| **Album** | Standard studio albums. |
| **Single** | Single releases (one or a few tracks). |
| **EP** | Extended plays, longer than a single but shorter than an album. |
| **Broadcast** | Live broadcasts, radio sessions, and similar. |
| **Other** | Release types not covered by the above categories. |

Secondary types (Studio, Compilation, Soundtrack, Spokenword, Interview, Audiobook, Live, Remix, DJ-mix, Mixtape/Street, Demo, Audio drama) filter on top of the primary type selection. A new install has a **Standard** profile that allows only Album, Studio, and Official, and a **None** profile that allows nothing.

> MusicBrainz determines release types. If a release you expect to see is missing, check its entry on MusicBrainz: the type may be `Unknown`, which Lidarr can't filter on, or the primary type may be one you have unchecked in your profile.
{.is-info}

## Quality Profiles

{#quality-profiles}

Quality profiles set which qualities Lidarr may download for an artist and how it ranks them. Find them under **Settings → Profiles**.

| Field | Description |
|---|---|
| **Name** | Profile name. |
| **Upgrades Allowed** | If disabled, Lidarr doesn't upgrade qualities. |
| **Upgrade Until** | Once this quality is reached, Lidarr no longer downloads the album. Shown when upgrades are allowed. |
| **Minimum Custom Format Score** | Lowest custom format score Lidarr may download. Shown when custom formats exist. |
| **Upgrade Until Custom Format Score** | Once this score is reached, Lidarr no longer grabs album releases. Shown when upgrades are allowed and custom formats exist. |
| **Qualities** | Qualities higher in the list are more preferred. Only checked qualities are wanted. |

## Delay Profiles

{#delay-profiles}

Delay profiles make Lidarr wait before it grabs a release, so that a better one can appear. Each profile sets the protocol order (Usenet, torrent) and a delay for each. **Bypass if Highest Quality** and **Bypass if Above Custom Format Score** skip the delay for the preferred protocol. A search you start yourself ignores the delay. The default profile applies to all artists without a tagged profile.

## Release Profiles

{#release-profiles}

Release profiles filter releases based on their titles. Use them to require certain terms or reject others. To score releases, use [Custom Formats](#custom-formats-2).

### Fields

| Field | Description |
|---|---|
| **Enable Profile** | Turns the profile on or off. |
| **Must Contain** | List of terms (or regex patterns). A release title must include at least one of them, or Lidarr rejects it. |
| **Must Not Contain** | Comma-separated list of terms a release title must not include. Lidarr rejects releases that match any term. |
| **Indexer** | Restrict this profile to one indexer. Leave on **Any** to apply to all indexers. |
| **Tags** | Restrict this profile to artists with matching tags. Leave empty to apply to all artists. |

> Release profiles apply at **grab/download time**: they filter releases from indexers before Lidarr sends anything to a download client. They have no effect on which MusicBrainz release (pressing, edition, format) Lidarr matches your already-downloaded files to during import. See [FAQ → Can Lidarr prefer a specific pressing or format during import?](/lidarr/faq#can-lidarr-prefer-a-specific-pressing-or-format-during-import) for the import side of this.
{.is-info}

## Custom Formats

{#custom-formats-2}

Custom formats score releases based on patterns matched against the release title and indexer flags. Unlike release profiles, which require or reject terms absolutely, custom formats assign a numeric score that accumulates across all matched formats. A quality profile can then set a **Minimum Custom Format Score**. Releases below that threshold aren't grabbed.

Click **Add (+)** to create a format, or **Import** to paste a JSON definition.

> Like release profiles, custom formats apply at **grab/download time**: Lidarr computes scores against indexer release titles before sending anything to a download client. They don't influence which MusicBrainz release Lidarr matches an already-downloaded file to during import.
{.is-info}

### Specifications

Each custom format contains one or more specifications. A specification defines a single matching rule, for example "release title contains `\bFLAC\b`" or "release is larger than 1 GB." Specifications of the same type combine with OR logic. Different types combine with AND logic. A specification marked **Required** must match, and **Negate** inverts a match.

Specification types:

| Specification | Matches against |
|---|---|
| **Release Title** | The full release title string from the indexer. Supports regex. |
| **Release Group** | The release group part of the title, if parseable. |
| **Indexer Flag** | Indexer-specific flags (Freeleech, Halfleech, etc.) where the indexer supports them. |
| **Size** | The release size in GB, between a minimum and a maximum. |

For worked examples and suggested scoring values for a FLAC-focused library, see [Tips and Tricks → Custom Formats](/lidarr/tips-and-tricks#custom-formats).

### Testing release title parsing

Two ways to test how Lidarr will parse a release name before committing to a profile:

**In Lidarr:** Use the **Test Parsing** button on the Settings → Custom Formats page. Enter a release title and Lidarr shows the parsed fields (source, quality, release group, etc.) alongside which custom formats match and their combined score. This is the fastest way to confirm a specification fires as expected.

**Via the Servarr Discord bot:** In the `#bot-spam` channel, run `/parser lidarr <release title>` (for example, `/parser lidarr Artist.Album.2022.FLAC-GROUP`). The bot replies with the same parsed breakdown. Useful for quick spot-checks without opening the UI.

# Quality

{#quality}

The Quality page defines size thresholds for each quality level. Lidarr uses these to check that a release's reported size is consistent with the claimed quality, catching mislabelled releases.

For audio, size limits use **kilobits per second (kbps)**. Lidarr computes a bitrate from the file size and duration and compares it to the configured range.

| Column | Description |
|---|---|
| **Quality** | The quality name (for example, FLAC, MP3-320, MP3-256). |
| **Title** | The display name of the quality. You can edit it. |
| **Min** | Minimum acceptable bitrate in kbps. Lidarr rejects releases below this. Set to `0` to disable the lower bound. |
| **Preferred** | The bitrate Lidarr aims for when scoring releases. Releases at this level receive a higher score than those at the minimum. |
| **Max** | Maximum acceptable bitrate in kbps. Lidarr rejects releases above this. Set to `0` for no upper limit. |

The **Size Limit** column is a slider. Enable **Show Advanced** to type the **Min**, **Preferred**, and **Max** values.

> FLAC is lossless and doesn't have a consistent bitrate; its effective bitrate varies by content. The FLAC entry in quality definitions serves primarily as a file-size sanity check rather than strict bitrate enforcement.
{.is-info}

# Indexers

{#indexer-settings}

> Find information on supported indexers at the [Supported](/lidarr/supported#indexers) page.
{.is-info}

Indexers are the sources Lidarr searches for releases: Usenet indexers (Newznab-compatible) or torrent trackers. Click **Add (+)**, choose an indexer type, and fill in its connection details.

## Common Fields (all indexers)

| Field | Description |
|---|---|
| **Name** | Label for this indexer, shown in activity and logs. |
| **Enable RSS** | Whether Lidarr includes this indexer in periodic RSS sync (the automatic background search for new releases). |
| **Enable Automatic Search** | Whether Lidarr uses this indexer for automatic searches, triggered from the UI or by Lidarr itself (for example, on a missing-album search). |
| **Enable Interactive Search** | Whether this indexer's results appear when you manually search for a release from the UI. |
| **(Advanced) Indexer Priority** | 1 (highest) to 50 (lowest). Default: 25. Used as a tiebreaker when grabbing between otherwise-equal releases from different indexers. All enabled indexers are still used for RSS sync and searching regardless of priority. |
| **(Advanced) Download Client** | Pin this indexer's grabs to a specific download client instead of Lidarr's normal client-selection logic. |
| **Tags** | Restrict this indexer to artists with at least one matching tag. Leave empty to use it for all artists. |

Most Usenet (Newznab-compatible) indexers additionally need a **URL**, **API Path** (advanced, defaults to `/api`), **API Key**, and **Categories**. Torrent indexers vary by type but commonly need a **URL** and either an **API Key** or a cookie/session-based login, plus **Minimum Seeders** and, for private trackers, seed ratio and seed time goals.

## Options

{#indexer-options}

Global settings that apply across all indexers, found under **Settings → Indexers → Options**.

| Setting | Description |
|---|---|
| **Minimum Age** | Usenet only. Minimum age in minutes of an NZB before Lidarr will grab it. Gives new releases time to propagate across Usenet providers. |
| **Maximum Size** | Maximum release size in MB. Lidarr rejects releases larger than this. Set to `0` for unlimited. |
| **Retention** | Usenet only. Set to `0` for unlimited retention. |
| **(Advanced) RSS Sync Interval** | Interval in minutes between automatic RSS syncs. Set to `0` to disable all automatic release grabbing. This applies to every indexer; follow the usage rules each indexer sets for itself. See [FAQ → How does Lidarr work?](/lidarr/faq#how-does-lidarr-work) for how RSS sync fits into Lidarr's overall search cycle. |

# Download Clients

{#download-clients}

> Find information on supported download clients at the [Supported](/lidarr/supported#download-clients) page.
{.is-info}

## Overview

Lidarr sends download requests to a configured client, monitors the client's queue via its API, and imports finished files into the library. The download client and Lidarr must both be able to read and write to the same filesystem path. Mismatched paths are the most common cause of import failures.

## How Downloading Works

### Usenet

1. Lidarr sends a download request to the Usenet client with a configured category label.
2. Lidarr monitors the client's queue via its API for items in that category.
3. When the download completes, Lidarr reads the reported file path, scans it for audio files, and imports them into the library.
4. Lidarr uses atomic moves (instantaneous moves within the same filesystem) by default. If the download folder and library folder are on different filesystems, Lidarr falls back to copy + delete, which uses more I/O and temporary disk space.

### BitTorrent

1. Lidarr sends a download request to the torrent client with a category label.
2. Lidarr monitors the client's queue for items in that category.
3. When the download completes, Lidarr imports the files. If the download folder and library folder are on the same filesystem, Lidarr creates a **hardlink**: the file appears in both locations without using extra disk space, and seeding continues uninterrupted.
4. The torrent client retains the original files so seeding can continue. Lidarr requests removal only after seeding finishes (when you enable **Remove Completed** and the client reaches its seed goal).

> The download folder and library root folder must be on the **same filesystem** for hardlinks to work. In Docker, both must be mounted through the same volume or bind mount. See [Hardlinks and Completed Downloads](/lidarr/concepts#hardlinks-and-completed-downloads) and [TRaSH's Hardlink Guide](https://trash-guides.info/hardlinks) for setup details.
{.is-info}

## Download Client Settings

Click **Add (+)**, choose a client type, and fill in the connection details.

### Common Fields (all clients)

| Field | Description |
|---|---|
| **Name** | Label for this client, shown in activity and logs. |
| **Enable** | Whether Lidarr actively monitors this client. |
| **Host** | Hostname or IP of the download client. |
| **Port** | Port the client's web UI or API listens on. |
| **Use SSL** | Connect to the client over HTTPS. |
| **(Advanced) URL Base** | Path prefix for the client, needed when behind a reverse proxy (for example, `/sabnzbd`). |
| **Username / Password** | Credentials if the client requires authentication. |
| **Category** | Category or label to apply to Lidarr's downloads. Lidarr only monitors items in this category; setting one is strongly recommended to avoid conflicts with other applications sharing the same client. |
| **Recent Priority** | Priority level for recently released music. |
| **Older Priority** | Priority level for back-catalogue music. |
| **(Advanced) Client Priority** | Order among clients of the same type. `1` = highest priority; `50` = lowest. Lidarr uses round-robin among equal-priority clients. |
| **Tags** | Use this client only for artists with at least one matching tag. Leave empty to use it for all artists. |

### API Key Fields

| Field | Description |
|---|---|
| **API Key** | API key to authenticate with the client. SABnzbd and NZBVortex use one. qBittorrent also accepts one. |

### Torrent-Only Fields

| Field | Description |
|---|---|
| **(Advanced) Post-Import Category** | Category to assign after import. Note: setting this disables completed-download removal, since Lidarr can no longer identify the torrent as one it manages. |
| **Initial State** / **Add Paused** | Whether new torrents start paused or downloading immediately. |

### Torrent Client Seed Goal Compatibility

Lidarr can set seed ratio and time goals via the torrent client's API when you add a torrent, but not all clients support this.

| Client | Seed Ratio | Seed Time |
| :---: | :---: | :---: |
| Aria2 | ✗ | ✗ |
| Deluge | ✓ | ✗ |
| Download Station | ✗ | ✗ |
| Flood | ✓ | ✓ |
| Freebox Download | ✓ | ✗ |
| Hadouken | ✗ | ✗ |
| qBittorrent | ✓ | ✓ |
| rTorrent | ✓ | ✓ |
| Torrent Blackhole | ✗ | ✗ |
| Transmission | ✓ | Idle Limit only |
| uTorrent | ✓ | ✓ |
| Vuze | ✓ | ✓ |

## Completed Download Handling

| Setting | Description |
|---|---|
| **Enable** (Advanced, global) | Automatically import completed downloads from the download client. Disabling this means Lidarr will never import anything, so leave it enabled unless you have a specific reason to disable it. |
| **Remove Completed** (per-client) | After import, ask the download client to remove the completed item. For torrents, removal only occurs when the client reports seeding is complete and the torrent is paused/stopped. |

### Failed Download Handling

Failed download handling works with clients that report failed downloads: SABnzbd, NZBGet, NZBVortex, Download Station, and Aria2.

| Setting | Description |
|---|---|
| **(Advanced) Redownload Failed** | When a download fails, automatically search for a replacement. On by default. |
| **(Advanced) Redownload Failed from Interactive Search** | Also search for a replacement when you grabbed the failed release from interactive search. On by default. |
| **Remove Failed** (per-client, Usenet clients) | Remove the failed download from the client when Lidarr detects the failure. |

When Lidarr detects a failure, it logs it, optionally removes the failed item, searches for a replacement, and blocklists the failed release so it isn't grabbed again automatically.

## Remote Path Mappings

You need remote path mappings when Lidarr and the download client see the same files at different paths. This happens when they run on separate machines or in separate Docker containers with different volume mount paths.

A mapping translates a remote path (as reported by the download client) to a local path (as Lidarr accesses it). Add a mapping per client under **Settings → Download Clients → Remote Path Mappings**.

> If both Lidarr and the download client are in Docker containers on the same host with matching volume mounts, a remote path mapping isn't needed. See [TRaSH's Remote Path Mapping guide](https://trash-guides.info/Radarr/Radarr-remote-path-mapping/) for diagnosis and setup.
{.is-info}

# Import Lists

{#import-lists}

Import lists add artists and albums to Lidarr from an outside source. Find them under **Settings → Import Lists**. For the list types, see [Supported → Lists](/lidarr/supported#importlist).

| Field | Description |
|---|---|
| **Name** | Label for this list. |
| **Enable Automatic Add** | Add artists and albums to Lidarr when the list syncs. |
| **Monitor** | **None**, **Specific Album**, or **All Artist Albums**. |
| **Monitor existing albums** | Also monitor albums on the list that are already in Lidarr. |
| **Search for New Items** | Search indexers for newly added items. Use with caution for large lists. |
| **Root Folder**, **Monitor New Albums**, **Quality Profile**, **Metadata Profile**, **Lidarr Tags** | Settings applied to artists the list adds. |

Lidarr sets the refresh interval for each list type. **Import List Exclusions**, at the bottom of the page, holds items that lists must not add again.

# Connect

{#connections}

> Find information on supported connection types at the [Supported](/lidarr/supported#notifications) page.
{.is-info}

Connections send notifications or trigger actions when events occur in Lidarr. Common uses include Discord or Slack notifications on import, Plex library updates, and custom scripts.

Click **Add (+)** and select a connection type. Most connections share these fields:

| Field | Description |
|---|---|
| **Name** | Label for this connection. |
| **On Grab** | Trigger when Lidarr sends a release to a download client. |
| **On Release Import** | Trigger when a downloaded release is successfully imported. |
| **On Upgrade** | Trigger when Lidarr upgrades a file to better quality. |
| **On Download Failure** | Trigger when a download fails. |
| **On Import Failure** | Trigger when an import fails. |
| **On Rename** | Trigger when Lidarr renames files. |
| **On Artist Add** | Trigger when you add an artist to Lidarr. |
| **On Artist Delete** | Trigger when you remove an artist. |
| **On Album Delete** | Trigger when Lidarr deletes an album. |
| **On Track Retag** | Trigger when audio tags are rewritten. |
| **On Health Issue** | Trigger when a health check fails. |
| **On Health Restored** | Trigger when a health check recovers. |
| **On Application Update** | Trigger when Lidarr updates to a new version. |
| **Include Health Warnings** | Include `Warning`-level health issues in health notifications (not just `Error`). |

For **Custom Script** connections, see the [Custom Scripts](/lidarr/custom-scripts) page for the full list of environment variables available per event.

# Metadata

{#metadata}

## Write Metadata to Audio Files

{#write-metadata-to-audio-files}

| Setting | Description |
|---|---|
| **Tag Audio Files with Metadata** | **All files, keep in sync with MusicBrainz**: writes tags on import and rewrites them whenever the MusicBrainz data changes. **All files, initial import only**: writes tags once, on import. **For new downloads only**: tags are written when a file comes in through a download client import or the Manual Import screen; files picked up by Lidarr's library scan are left alone. **Never**: Lidarr never writes audio tags. |
| **Embed Cover Art in Audio Files** | Embeds Lidarr's album art into the audio file itself when writing tags. Only shown when tag writing is enabled. |
| **Scrub Existing Tags** | Removes existing tags from a file before writing, leaving only the tags Lidarr itself adds. |

> Choosing **All files, keep in sync with MusicBrainz** or **All files, initial import only** alters existing files the first time they're imported or re-synced, not just new downloads.
{.is-warning}

> **For new downloads only** is keyed to how a file enters the library, not whether it is actually new. Pointing Lidarr at an existing collection and letting the library scan match it leaves those files untagged. Bringing the same collection in through Manual Import does not: Manual Import always counts as a new download, so those files get tagged even though nothing was downloaded.
{.is-warning}

> **Writing tags has no hardlink protection.** Renaming a file that a torrent client is still seeding is safe with hardlinks (see the warning under [Track Naming](#track-naming) above), because renaming just relinks a path. Writing tags is different: it rewrites the file's actual content in place, which changes the data at every hardlink to that file, including the copy your torrent client is still seeding. If **Tag Audio Files with Metadata** is enabled and a download is still seeding, retagging it can corrupt the seeding copy the same way editing it directly would.
{.is-danger}

See [Audio Tags Reference](/lidarr/lidarr-tag-reference) for the complete list of fields Lidarr writes and where each one is stored per file format.

## Metadata Consumers

Below **Write Metadata to Audio Files**, the Metadata page lists external metadata formats Lidarr can write to disk alongside your music: NFO files and images for Kodi (XBMC), XML files and images for Roksbox, and XML track metadata for WD TV. Enable a consumer and choose which of its metadata and image options it writes. See [Supported → Metadata](/lidarr/supported) for what each consumer generates and which media players read it.

# Tags

{#tags}

Tags link artists to indexers, download clients, connections, import lists, delay profiles, release profiles, and auto tagging rules. A tag on an artist and a matching tag on a delay profile means that delay profile applies to that artist. Without a matching tag, the default (untagged) delay profile applies.

Tags are particularly useful for:

- Assigning a specific indexer to specific artists (for example, a private tracker that only carries jazz: tag it `jazz` and tag the relevant artists `jazz`).
- Assigning a non-default delay profile to a subset of artists.
- Restricting a release profile to certain artists.
- Tracking which import list added an artist.

# Host

{#host}

Host settings live under **Settings → General → Host** and control how the Lidarr web server itself is reachable. Most of these require a restart to take effect.

| Setting | Default | Description |
|---|---|---|
| **(Advanced) Bind Address** | `*` | Network interface to listen on: a specific IP address, `localhost`, or `*` for all interfaces. |
| **Port** | 8686 | The port Lidarr's web server listens on. |
| **URL Base** | (empty) | Path prefix for reverse proxy setups, for example `/lidarr`. Leave empty unless your reverse proxy needs one. |
| **Allowed Hosts** | (empty) | Enter hostnames or IP addresses separated by commas. Use `*.example.com` to allow subdomains. You can leave this blank only when **Authentication Required** is **Enabled**. A blank list or a bare `*` allows any hostname. Lidarr [warns about both](/lidarr/system#allowed-hosts-not-configured) unless **Authentication Required** is **Enabled**. |
| **(Advanced) Instance Name** | Lidarr | Shown in the browser tab and used as the Syslog application name. |
| **(Advanced) Application URL** | (empty) | This instance's full external URL, including scheme, port, and URL base. Used to build links back to Lidarr (for example in notifications). |
| **(Advanced) Enable SSL** | Off | Serve the UI over HTTPS. Requires restarting Lidarr as an administrator to take effect. |
| **(Advanced) SSL Port** | 6868 | Only shown when Enable SSL is on. |
| **(Advanced) SSL Cert Path** | (empty) | Path to a `.pfx` certificate file. Only shown when Enable SSL is on. |
| **(Advanced) SSL Cert Password** | (empty) | Password for the `.pfx` file. Only shown when Enable SSL is on. |
| **Open Browser on Start** | On | Windows only, and not shown when running as a service. Opens Lidarr's homepage in a browser on launch. |

> Lidarr v3.2.1.5196 and v4.0.0.5292 (pre-release) reject `0.0.0.0` and `[::]` when you save **Allowed Hosts**. Lidarr ignores these bind addresses in existing settings. If no entries remain, Lidarr accepts any hostname.
{.is-warning}

# Security

{#security}

Security settings live under **Settings → General → Security**.

| Setting | Default | Description |
|---|---|---|
| **Authentication** | Forms | **Forms** shows a username/password login page. **External** hands authentication to a reverse proxy in front of Lidarr and isn't selectable directly from this dropdown. Lidarr requires authentication to be enabled by default; disabling it entirely isn't offered as a supported option from the UI. |
| **Authentication Required** | Enabled | Only shown once Authentication is on. **Enabled** requires login for every request. **Disabled for Local Addresses** skips login for requests from local/private IP ranges. |
| **Username** / **Password** / **Confirm Password** | | Only shown once Authentication is on. |
| **API Key** | Randomly generated | Read-only. Copy it with the clipboard button, or generate a new one with the reset button, which immediately invalidates the old key everywhere it's used (custom scripts, other *arr apps, third-party tools). Resetting requires a restart to take effect. |
| **Certificate Validation** | Enabled | How strictly Lidarr validates HTTPS certificates on outgoing connections (to indexers, download clients, notifications, etc.). **Disabled for Local Addresses** and **Disabled** exist for troubleshooting self-signed certificates; don't change this unless you understand the risk of doing so. |
| **Trusted Networks** | (empty) | Comma-separated list of IP addresses or CIDR ranges (for example `172.17.0.1`, `10.0.0.0/8`, `fc00::/7`) for reverse proxies that are configured to forward the real client IP. Only add proxies you control and that send the correct headers; adding an untrusted network here lets it spoof the client IP Lidarr sees. Requires a restart to take effect. |

# Proxy

{#proxy}

Proxy settings live under **Settings → General → Proxy** and route Lidarr's own outgoing connections (indexers, download clients, notifications, metadata server) through a proxy. This doesn't affect how clients reach Lidarr's own web UI.

| Setting | Default | Description |
|---|---|---|
| **Use Proxy** | Off | Enables the rest of this section. |
| **Proxy Type** | HTTP(S) | HTTP(S), Socks4, or Socks5 (Socks5 supports routing through Tor). |
| **Hostname** / **Port** | / 8080 | Proxy server address. |
| **Username** / **Password** | (empty) | Only needed if the proxy requires authentication. |
| **Ignored Addresses** | (empty) | Comma-separated hosts that bypass the proxy. `*.` works as a subdomain wildcard. |
| **Bypass Proxy for Local Addresses** | On | Skips the proxy for local/private network destinations. |

# Logging

{#logging}

Logging settings live under **Settings → General → Logging**.

| Setting | Default | Description |
|---|---|---|
| **Log Level** | Debug | `Info`, `Debug`, or `Trace`. Debug and Trace produce substantially more output; use them for diagnosing a specific problem, not as a permanent setting. |
| **(Advanced) Log Size Limit** | 1 MB | Maximum size of a single log file before Lidarr archives it and starts a new one, in MB (1 to 10). |

> Trace logging should only be enabled temporarily. Leaving it on generates large log files and can itself affect performance on slower systems.
{.is-warning}

See [System → Log Files](/lidarr/system#log-files) for where log files live on disk and how log rotation works.

# Analytics

{#analytics}

Analytics settings live under **Settings → General → Analytics**.

| Setting | Default | Description |
|---|---|---|
| **Send Anonymous Usage Data** | On | Sends anonymous usage and error information (browser type, which UI pages you use, error reports, OS and runtime version) to help prioritize features and bug fixes. Requires a restart to take effect. |

# Updates

{#updates}

Update settings live under **Settings → General → Updates**. This entire section is Advanced-only. When Lidarr was installed through Docker or a package manager that manages its own updates, this section still shows, but Branch becomes read-only and Mechanism shows that external mechanism's name in place of Built-In.

| Setting | Default | Description |
|---|---|---|
| **(Advanced) Branch** | master | `master`, `develop`, or `nightly`. Read-only when an external update mechanism (Docker, a package manager) manages updates instead of Lidarr's built-in updater; in that case this only controls which branch's Docker tag or package you should be pulling, not what Lidarr updates itself to. See [FAQ → How do I update Lidarr?](/lidarr/faq#how-do-i-update-lidarr). |
| **(Advanced) Automatic** | On (Windows), Off (other platforms) | Automatically downloads and installs updates. Not functional under the Docker update mechanism, since the container image needs to be updated from outside Lidarr (or via a script); Lidarr warns about this on the setting itself rather than hiding it. You can still update manually from System → Updates regardless of this setting. |
| **(Advanced) Mechanism** | Built-In | **Built-In** uses Lidarr's own updater. **Script** runs a custom script you provide instead. When an external update mechanism manages this install, that mechanism's name shows in place of Built-In. |
| **(Advanced) Script Path** | (empty) | Path to a script that takes an extracted update package and completes the update. Only shown when Mechanism is Script. |

# UI

{#ui}

UI settings live under **Settings → UI**.

| Section | Settings |
|---|---|
| **Calendar** | First Day of Week, Week Column Header. |
| **Dates** | Short Date Format, Long Date Format, Time Format, Show Relative Dates. |
| **Style** | Theme, Enable Color-Impaired Mode, and which release types (albums, EPs, singles, broadcasts, others) are expanded by default on the artist page. |
| **Language** | UI Language. |

# Backup

{#backup}

Backup settings live under **Settings → General → Backup**. This entire section is Advanced-only.

| Setting | Default | Description |
|---|---|---|
| **(Advanced) Folder** | `Backups` | Where scheduled backups are written. A relative path resolves under Lidarr's AppData directory. |
| **(Advanced) Interval** | 7 days | How often Lidarr backs up its database and settings automatically. |
| **(Advanced) Retention** | 28 days | Automatic backups older than this are cleaned up automatically. Manually-triggered backups aren't affected. |
