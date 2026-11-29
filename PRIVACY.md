# vgmu Privacy Policy

**Version:** 2.1.0
**Effective date:** 2026-11-29
**Applies to:** vgmu 2.1.0 personal-use binary releases

This policy describes the current vgmu application (the “App”) in plain language. It is an owner-authored privacy notice from vgmu Developer, not legal advice. Privacy questions can be sent to [vgmu.dev@gmail.com](mailto:vgmu.dev@gmail.com), through the [feedback form](https://vgmu.app/feedback/), or by [opening an issue](../../issues/new?template=feedback.md).

## Summary

vgmu is local-first. It does not operate a user-account service, cloud synchronization, advertising service, or analytics service. The App stores its library and preferences on the device. When online features are used, the App makes direct requests to third-party catalog, artwork, audio, lyrics, and optional Discord services from the device.

## Information stored on the device

Depending on the features you use, vgmu stores locally:

- Settings such as appearance, accent, language, screen orientation and zoom, controller button bindings, preferred format, refresh, download-history, and playback preferences.
- Catalog and library metadata, likes, playlists, folders, playback queue, download queue, and download history.
- Cached artwork, user-selected playlist artwork, saved audio, and local-library file references or imported audio.
- Game audio, rip sets, and YouTube imports converted on the device, with their source links, the channel, upload date, and view count of imported videos, and import and set-download history. A copy of the Game rips catalog's public set index is cached for searching.
- A small diagnostic log of app sessions, errors, and connection failures, which never contains passwords or tokens. vgmu does not send it anywhere; it stays on the device until the App is removed.
- If you enable Discord Rich Presence, in secure device storage: a Discord sign-in (iPhone, official connection), a note that the official connection is on (Android), or a Discord account token (manual-token connection).
- If you save an iiDB or SteamGridDB API key for game artwork, that key, in secure device storage.
- The latest release notes and vgmu announcements from the daily update check, and which Inbox notices you have already seen.

The App does not send this local library data to a vgmu account or vgmu-operated cloud service.

## Information sent to third-party services

When you use online catalog features, the selected third-party source may receive the search text, filters, source identifiers, requested metadata, and ordinary network information such as an IP address, timestamp, request headers, and user agent. Artwork and audio requests are made directly from the device to the relevant third-party endpoint, which can see the request and network information needed to serve it.

When you choose Internet Archive in Search, the search text and filters, and the items you open, play, or download, are requested directly from the Internet Archive (archive.org), along with their artwork and audio files. The Internet Archive handles those requests under its own privacy policy.

When you choose Retro or Game rips in Search, the search text and filters, and the albums or sets you open, play, or download, are requested directly from those third-party archives. Game rips keeps a copy of its archive's public set index on the device and checks it for changes at most once a day. Download set fetches the set's archive file only when you tap it; vgmu unpacks and converts it on the device.

Game audio files and rip sets you import from folders or Wi-Fi Transfer are read and converted on the device. Nothing about them is sent anywhere, except an optional iiDB cover lookup described below.

When you use Import from YouTube (Manager), the link you paste is resolved on the device by an extractor built into the App: the video or playlist page, its details (title, channel, description, upload date, view count), thumbnails, and audio streams are requested directly from YouTube and Google's video servers, and the audio is converted on the device. vgmu does not sign in to YouTube and sends nothing from your library. YouTube and Google handle those requests under their own terms and [privacy policy](https://policies.google.com/privacy).

When Find lyrics is on (Settings → Lyrics; on by default), vgmu looks up lyrics for each track as it starts playing by sending a search to LRCLIB (lrclib.net), a free community lyrics database. The search includes the track title and, when known, its album and artist, and the response is matched against the track length. This applies to every track you play, including tracks imported from your own files. Requests carry a vgmu user agent and ordinary network information such as an IP address and timestamp. Lyrics found are kept in memory only while vgmu is open and are not saved. Turning Find lyrics off stops every request to LRCLIB. LRCLIB’s own terms and privacy practices apply to that processing.

Game Artwork validates and stores your own optional iiDB or SteamGridDB key. A gallery lookup sends a game name derived from the album title, or a name you type, directly to the selected provider. Image requests go to its asset host without the key. Local Library and Wi-Fi rip-set imports can ask iiDB for missing covers. Game rips catalog downloads use manual lookup. Remove key deletes that provider’s key on this device. SteamGridDB handles requests under its [privacy policy](https://www.steamgriddb.com/privacy).

Once a day, vgmu checks its public releases page on GitHub for a newer version and reads a short announcements file for Manager → Inbox. These requests go to GitHub (api.github.com and raw.githubusercontent.com), include nothing from your library, and carry ordinary network information such as an IP address and timestamp.

When Discord Rich Presence is enabled, vgmu sends activity to Discord while music plays. The activity can include the current track title, artist, album, playback state, timing, and artwork-related information, including a remote artwork URL for Discord to display. With the official connection, vgmu uses Discord’s Social SDK: on Android it hands the activity to the Discord app on the device; on iPhone you authorize vgmu through Discord’s sign-in and vgmu connects to Discord with that authorization. With the manual-token connection, vgmu sends the supplied token directly to Discord to connect the gateway and publish activity, and may send a remote artwork URL to Discord’s external-asset endpoint so Discord can render the activity image. Discord’s own terms and privacy practices apply to that processing.

vgmu does not intentionally collect device identifiers for its own analytics. That does not prevent operating systems, network providers, or third-party endpoints from processing technical request information under their own policies.

## Permissions and local files

vgmu may ask for access needed for actions you choose, including selecting or saving artwork, importing local audio or folders, sharing files, playing audio in the background, and, on Android, continuing downloads in the background with a Downloading tracks notification while the download queue has work. vgmu does not record or transmit microphone audio. On Android, vgmu reads game-controller button presses on the device to move between controls and run the actions you bind; it does not store or send them. Files selected for import or saving remain under the device’s and operating system’s storage controls.

## Retention and deletion

Local data remains on the device until you remove it through vgmu, clear the relevant history or files, disconnect Discord, uninstall the App, or otherwise manage the device storage. Download history can be configured to be removed immediately or after a selected retention period. Resolved source audio URLs are intended to be short-lived and are not durable library identifiers.

vgmu does not provide an account-based or cloud-synced backup service. It does offer a manual, on-device backup and restore feature (Manager → Backup; Settings → Backup & Restore before version 1.3) that exports your library metadata and settings to a file you choose where to store or share; that file stays under your control and is not sent to vgmu or a vgmu-operated service. Device operating-system backup behavior is controlled by the platform and its provider. vgmu keeps downloaded audio out of iCloud backups and opts out of Android device backups, so those device backups do not carry your vgmu downloads. Third-party services control their own retention of requests and content.

Disconnecting Discord clears the stored Discord sign-in or token from vgmu’s secure storage, and asks Discord to revoke an iPhone sign-in. Removing local audio or artwork does not remove copies or records retained by a third-party service.

## Security

Discord sign-ins and tokens are stored through the platform secure-storage facility. vgmu uses app-managed storage for local metadata and saved media. No storage or transmission method can guarantee absolute security, so keep the device and its operating system protected.

## Changes

vgmu may update this policy when its data practices or release behavior changes. The version and effective date identify the policy intended for a release.
