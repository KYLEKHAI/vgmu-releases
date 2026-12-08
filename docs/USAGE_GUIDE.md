# Usage guide

A complete reference for everything vgmu can do.

> **Tip:** You can also find a quick in-app reference anytime under **Settings → Help**.

## Contents

- [Navigation](#navigation)
- [Landscape, zoom, and controllers](#landscape-zoom-and-controllers)
- [Home](#home)
- [Browse](#browse)
- [Search](#search)
- [Library](#library)
- [Album pages](#album-pages)
- [iiSU and iiDB](#iisu-and-iidb)
- [SteamGridDB](#steamgriddb)
- [Playback](#playback)
- [Lyrics](#lyrics)
- [Sound Lab](#sound-lab)
- [Listening stats](#listening-stats)
- [Likes](#likes)
- [Manager](#manager)
- [Downloads](#downloads)
- [Sharing playlists and folders](#sharing-playlists-and-folders)
- [Transfer Hub](#transfer-hub)
- [Local Library import](#local-library-import)
- [Import from YouTube](#import-from-youtube)
- [Backup & Restore](#backup--restore)
- [Settings](#settings)
- [Interface styles](#interface-styles)
- [Themes](#themes)
- [Discord Rich Presence](#discord-rich-presence)
- [Offline and errors](#offline-and-errors)

---

## Navigation

vgmu has four tabs (**Home**, **Search**, **Library**, and **Manager**) plus a **Settings** button in the header of every screen (a gear, or sliders in PictoChat). There is no account or sign-in; everything works locally on your device from the moment you install the app.

A **mini-player** appears above the tab bar whenever a track is loaded, showing artwork, title/artist, transport controls, and a compact progress bar. Tap it to open the full-screen **Now Playing** player.

Tap the tab you're already on to return to its first page.

Settings and Help are long pages. In portrait, a chip at the bottom names the section you're in; tap it for a list of every section and jump straight to one. In landscape, every section is listed down the left side with the current one lit.

## Landscape, zoom, and controllers

- **Orientation**: **Settings → Display → Orientation** chooses **Portrait**, **Rotate** (follow how the device is held, the default), or **Landscape** (always sideways, for handhelds).
- **The landscape dock**: in landscape, the four tabs and what's playing share one floating dock at the bottom. The current tab widens into a pill with its name, and the dock holds the cover, title, and Previous, Play, and Next. Now Playing lays out side by side, and the album gallery fits the shorter screen.
- **Zoom**: choose **70%, 80%, 90%, or 100%** to fit more on screen. The zoom you pick stays the same when you turn the device.
- **Cover size**: **Settings → Display → Cover size** fits more or fewer album covers across Home, Search, Browse, and your Library: **Large covers** (the default, 3 across on a phone), **Medium covers** (4 across), or **Small covers** (5 across). Headers, the mini-player, and the tabs keep their size, and zooming out adds more columns on top.
- **Player cards in landscape** (on by default, under **Settings → Now Playing**): sideways, Now Playing puts the title and the controls into cards so they stay readable over any background: frosted glass in Console, plain panels in Clean, and messages in PictoChat. **Title and controls in one card** (on by default) keeps them together; turn it off for two cards. Open lyrics get a card of their own.
- **Game controllers (Android)**: on Android handhelds or with a connected controller, the D-pad or stick moves a highlight ring between controls and **A** presses the one selected. **LB** and **RB** switch tabs, and the dock shows their hints while a controller is around. **Settings → Controls** binds Previous tab, Next tab, Play or pause, Previous track, Next track, Open Now Playing, Open Settings, and Open playback queue (the last two start unassigned) to the other buttons, including Start, Select, the stick clicks (**L3** and **R3**), and **Home** where the controller hands it to apps: select an action, then press the button you want. A or B cancels, a button can only do one thing, and **Reset to defaults** restores the original bindings. Pressing Open Now Playing, Open Settings, or Open playback queue again closes it, and Open Now Playing never opens a second player. Triggers that only report how far they're pulled (analog trigger mode on some handhelds) count as an **L2** or **R2** press once pulled past halfway. In an album's [artwork card](#album-pages) and its full-screen view, **LB** and **RB** flip to the previous or next image, and the right stick moves around a zoomed image.
- **Moving around with a controller**: the highlight lands only on things you can press (never titles, dates, loading spinners, empty lists, or scrolling track names), works in sheets such as the playback queue, a track's menu, and the collection editor, and is thicker on accent-colored buttons. Left and right stop at the ends of a sideways row, the right stick scrolls the page like a mouse wheel, and left and right on Now Playing's seek bar skip 5 seconds (hold to sweep). In landscape, press a queue track's reorder button to pick it up and another track's to move it there. **B** goes back and returns the highlight to the item you opened; on a tab's first page it stays in vgmu instead of closing it.
- **Controller keyboard (Android)**: Android's own keyboards can't be used with a controller, so pressing **A** on a text field such as Search opens vgmu's on-screen keyboard. Move across the keys and press A to type; **⇧** capitalizes the next letter, **#+=** switches to numbers and symbols such as ★, ♪, and ’ (**abc** switches back), **Space** adds a space, **⌫** deletes, and **Done** closes it. What you type shows above the keys. Tapping a text field with your finger still opens the phone's keyboard.

## Home

Home starts with rows built from your own listening, each of which you can turn on or off under **Settings → Interface style → Home**:

- **Greeting**: a short hello for the time of day on the first visit after vgmu opens, which then rolls into the date
- **Continue listening**: the track you paused, with time left, where it plays from, the next three tracks, and a Resume button
- **Jump back in**: the collections you played most recently
- **New in your Library**: albums you saved and playlists you made recently
- **Your Liked Tracks**: your latest likes
- **Re-discover**: liked tracks you haven't played in two weeks
- **Because you played**: more from the series of an album you played recently
- **Trending now**: what people are viewing on the catalog

Below those, Home shows three sections pulled live from the online catalog, which you can turn off in the same place:

- **Latest**: recently added soundtracks
- **Top 40**: currently popular albums
- **Most Favorites**: all-time favorite albums

Each card shows the album title and a subtitle (type and year, when known). Pull down to refresh manually at any time.

**Queue from Home**: press and hold a track, album, or playlist on any Home row to add it to the playback queue. vgmu asks first, then shows a notice once it's added.

**Automatic refresh** is Wi-Fi-first by default. Home only refreshes itself over cellular data if you enable **Settings → Catalog Source → Refresh Home on cellular**. If a refresh fails, Home keeps showing your last successful data along with an "Updated {time}" note so you're never left with a blank screen.

Tap **Browse** in the header to jump to more discovery options, or the **chart** button to see your [Listening stats](#listening-stats).

## Browse

Browse offers on-demand preset lists that load only when you pick one:

- **All-Time Top 100**
- **Last 6 Months Top 100**
- **Top 100 Newly Added**
- **Currently Viewed**: albums other listeners are currently browsing

There are also two quick-discovery shortcuts:

- **Random Album**: jumps straight to a random album page
- **Random Song**: jumps straight to a random track

If a preset can't load, Browse says there was a problem loading it, and that it may have changed or been removed from the catalog. Your Library isn't affected.

## Search

Search looks up **albums and soundtracks**, not individual track titles, because track-level results from the catalog aren't reliable enough to show. Type at least 2 characters; results load automatically about 300ms after you stop typing.

**Filters** (tap a chip to open its picker):

- **Sort**
- **Album type**
- **Year**
- **Platform**

Filters appear once you've typed a search, and their options are populated from whatever the catalog actually offers for it, so they may vary. Curly quotes search like straight ones, and a title whose words are joined by symbols still turns up ("popn cooking" finds "pop'n☆cooking"). Use the **Reset filters** chip to clear them all. Results load more as you scroll (with a manual "Load more" button as a fallback), and a result count is always shown.

**Internet Archive**: the **Main catalog** and **Internet Archive** chips under the search box switch which catalog you search, and **Can't find it? Try other sources.** below your results does the same. The Internet Archive holds soundtrack uploads from its community, often in lossless FLAC. Its filters are **Sort** (Most downloaded, Recently added, Newest or Oldest releases, Title A–Z), **Year** (by decade), and **Quality** (Any or Lossless FLAC). Archive albums play, save to your Library, download, and share like any other album; each upload is one album, its images fill the gallery, and folders inside it show as discs. Home and Browse stay on the main catalog.

**Retro**: older and retro game soundtracks. Retro albums stream, save, and download like the main catalog. Some only offer their original files; when vgmu can import those, the album opens as a set page (below), and otherwise **Download original files** opens them in your browser.

**Game rips**: an archive of ripped game audio sets, the original files from the game, often in game formats. Search it like the others, with a **Platform** filter. Game rips tracks can't stream: open a set to see its tracks, file count, and size, then tap **Download set** to bring it into your Library.

- **Playback filter**: on Retro and Game rips, **Supported** keeps only what vgmu can play, and **Unsupported** shows the rest with a red badge. Every set can still be downloaded in your browser with **Download original files**.
- **Download set** checks free space first and asks before using mobile data or downloading more than 300 MB. A banner above the mini-player shows progress and **Stop** while you keep browsing, and a stopped download resumes where it left off. When it finishes, vgmu unpacks the set, converts its tracks on your phone, and adds it as one album under **Albums** in Library, with its tracks in **Offline Library**. **Open in Library** goes straight to it.

Every filter menu lists only what your results contain, and curly quotes typed on iPhone match straight ones.

## Library

Library is your personal collection. It's organized into a few kinds of entries:

### Built-in collections (always present)

- **Liked Tracks**: every track you've hearted
- **Offline Library**: every track that's been downloaded and verified for offline playback
- **Local Library**: audio files you've imported from your device (see [Local Library import](#local-library-import))

These three can't be deleted, since they represent live state rather than something you created.

### Things you create

- **Playlists**: tap **Create (+) → Create Playlist**, give it a name, and optionally a description and cover photo. Add tracks from any album page, search result, or the player's queue menu. Playlist names must be unique, and vgmu warns you if the name is already taken.
- **Folders**: tap **Create (+) → Create Folder** to group playlists, saved albums, and single tracks under one name, description, and cover photo. Pick which albums and playlists belong to it using a searchable picker with A-Z section headers, artwork thumbnails, and filter chips for Albums, Playlists, and Downloaded. To add one track, use **Add to folder** in its menu (Console and PictoChat) or its folder icon (Clean). A folder page lists its playlists, albums, and tracks in labeled sections, with filter chips for All, Playlists, Albums, Tracks, and Downloaded, and its search covers all three. Deleting a folder never deletes what's inside it. Folder names must also be unique.
- **Saved Albums**: any album with at least one track saved to your library appears here automatically.

### Organizing your Library

- **Filter chips**: All / Playlists / Albums / Folders / Downloaded
- **Search within your library**
- **Sort**: Recently Played or Title. Playing a collection inside a folder updates the timestamp for both the collection and the parent folder
- **View**: list or grid
- **Pin**: long-press a collection → **Collection options → Pin**, to keep up to 8 favorites at the top of the tab
- **Delete/Unsave**: long-press → Delete (for playlists/folders) or Unsave (for albums). Deleting a playlist or folder removes only the organizational grouping, never the underlying tracks, your likes, or any downloaded files.
- **Shared with You**: the **people** button beside the list and grid toggle opens what friends have sent you (see [Sharing playlists and folders](#sharing-playlists-and-folders)). The **Shared** filter chip lists the playlists you've added from them.
- **Album headers in playlists**: off by default (**Settings → Library**), it groups the tracks in your playlists and Liked Tracks under a header for each album, with Other Tracks last. Chips choose which details the headers show (Artist, Publisher, Year, and Platforms; the album title always shows). Under Title sort the albums run A to Z, and playing keeps that grouped order.
- **Album headers in Local and Offline Library**: on by default (**Settings → Library**), it groups Local Library and Offline Library under a header for each rip set or album, and every other local file under the folder it's in. It works on its own, whatever the playlist setting is.
- **Go to album**: in a playlist, Liked Tracks, Offline Library, or another Library collection, a track from the online catalog can open its album with that track highlighted: **Go to album** in its ⋯ menu (Console and PictoChat) or its disc icon (Clean).
- **Hide items already in a folder**: on by default (**Settings → Library**), it removes albums and playlists from the main Library list once they belong to a folder, so they only show up inside that folder.

### Editing playlists and folders

Open a playlist or folder and tap **Edit** to change its name, description, and cover photo, or to delete it. Tracks are one step further in, under **Edit tracks** in the Tracks section, so Edit opens right away however long the list is. Renaming to a name already used by another playlist or folder isn't allowed. Tap a custom cover on its page to see it full size, then hold it to save it to Photos or Files; this also works for Liked, Offline, and Local Library.

- **Playlists**: tap **Add tracks** inside the editor to search your library and select tracks to add. To take one track out, open its menu inside the playlist and choose **Remove from playlist** (Console and PictoChat). In the playlist and folder pickers, anything that already holds the track says **Already added** and has a **Remove** button.
- **Folders**: tap **Add items** inside the editor to open the same searchable, filterable, A-Z-sectioned picker used at creation time, and choose which albums and playlists belong to the folder. The **Tracks** chip lists your Library tracks so you can add single tracks too. A track kept directly in a folder has **Remove from folder** in its menu.

- **Edit tracks**: reorder with the up and down controls and take tracks out with the remove button, in playlists, Liked Tracks, Offline Library, and Local Library. Each change shows a notice and waits for **Save**, which applies it (unliking, deleting the download, or removing the imported track).

Closing an editor with unsaved changes asks whether to keep editing or discard them. Nothing is saved until you tap **Save**.

### Editing a track

**Edit details** in a track's ⋯ menu (in Clean, also the pencil on Now Playing) changes any Library track's title and artist, or gives it its own cover. The pencil fills in for a track you've edited, and **Reset to original** brings back the source's name and cover. The new name shows right away, even on the playing track, and lyrics are looked up by the new name first, then the original.

## Album pages

Every album page offers:

- **Play album**: starts playback from the first track. Press and hold **Play** to add every track to the playback queue instead; a confirmation appears when adding 100 or more tracks. The same long-press works on playlists, folders, and Local Library pages.
- **Save album**: bookmarks it into your Library
- **Download album**: queues every track for offline saving
- Per-track rows, each with its own **play**, **like**, **add to queue**, **add to playlist**, **add to folder**, and **download** actions
- A **track search** that filters the list, ignoring capitals, accents, and symbols ("pokemon" finds "Pokémon"), like the Library search and the add pickers. While a search is active, playback follows it: tapping a track, or **Play album**, plays just the matching tracks, and Next Up holds those results instead of the whole album. The same applies to playlist and folder pages.
- A gallery of alternate cover art, when the catalog provides more than one image. With an iiDB key saved, the gallery can also add the game's own artwork (see [iiSU and iiDB](#iisu-and-iidb)).

**Album artwork**: the gallery always starts with **Current artwork**. For a saved or downloaded album, tap its cover on the Library page to add a photo, change it, or **Reset to default**, or set any gallery image as the cover. Custom playlists work the same way and can find game artwork by the playlist's name. Crops can zoom out to fit a whole wide image. vgmu keeps the whole photo behind a custom cover, so tapping the current artwork (**Tap to crop.** sits under it) crops again from the full image, and the gallery keeps showing the whole photo.

**The artwork card**: tap the cover to open the gallery, then tap any image to open it in a card. Use the arrows or swipe the image to flip through the gallery, and the round buttons to save it to Photos, share it, or (for an album in your Library) set it as the album artwork. vgmu asks before replacing the cover. Saved and shared images are named after the album or game and the image's number, like `Okami - 3.jpg`. Tap the image in the card to see it full screen: pinch or double-tap to zoom, drag to look around, and swipe sideways at normal size for the next image. The title and buttons fade after a few seconds; a tap brings them back. Pressing and holding an image in the gallery still opens the same choices as a menu.
- An "album information" panel with additional metadata
- The album's description. In Console and PictoChat it shows right on the page; in Clean, tap the album's title area to reveal it

## iiSU and iiDB

iiDB is a community game database. With your own free iiDB key, vgmu can add a game's box art, logos, icons, and banners to the gallery of an online album from that game.

- **Get a key:** sign in to your iiSU account and copy the iiDB API key from your profile. It's free.
- **Save it:** paste it under **Settings → Game Artwork**. Until a key is saved, the end of every album gallery reminds you, and **Connect iiDB in Settings** takes you straight there.
- **Find game artwork:** open an online album's gallery and tap **Find game artwork**. vgmu searches iiDB for the album's game and adds its artwork under the game's name. When the title could be more than one game, pick it from the list; **Not the right game?** or **Search iiDB by game name** finds another.
- **Large artwork:** turn on **Large artwork** under **Settings → Game Artwork** to also add the game's heroes and screenshots. They're several MB each, so it's off by default.
- **Use the artwork:** tap an image to open it in the artwork card, or press and hold it, to save it or set it as the album artwork.
- **Rescan album** runs the match again.
- **Theater:** artwork found this way joins that album's [Theater](#theater) slideshow until you close vgmu.
- **Privacy:** nothing is sent to iiDB until you tap. Then vgmu sends the album's title, platform, and year. Game artwork belongs to its publishers and artists.

## SteamGridDB

[SteamGridDB](https://www.steamgriddb.com) is a community artwork site. With your own free SteamGridDB API key, the gallery can find a game's grids, logos, and icons there too (heroes with **Large artwork** on).

- **Get a key:** sign in at steamgriddb.com and create an API key in your profile's preferences.
- **Save it:** paste it under **Settings → Game Artwork**, next to iiDB. You can save either key, or both.
- **Find game artwork:** in an album's gallery, switch between **iiDB** and **SteamGridDB** to compare their results, pick a different game, or search by name. **View all artwork on SteamGridDB** opens the game's page.
- **Privacy:** nothing is sent until you tap. Then vgmu sends a game name taken from the album's title, or the name you type, with your key. Images load without the key. Artwork belongs to its creators and rights holders.

## Playback

### Mini-player and full player

The mini-player (bottom of screen) gives you play/pause, previous/next, and a compact seek bar. Tap it to open the full **Now Playing** screen, which adds:

- Large artwork with swipeable transitions between tracks
- A full seek bar
- **Like** (heart): a quick tap likes the track; **press and hold** the heart to add the current track to a playlist instead (the heart pulses to confirm), then pick an existing playlist, a folder (listed under the playlists), or create a new one
- **Shuffle** toggle
- **Repeat**, which cycles Off → Repeat All → Repeat One (a small "1" badge shows when repeat-one is active)
- **Queue** button, opening the full queue view
- **Sliders** button, opening the [Sound Lab](#sound-lab)
- **Lyrics** button (a speech bubble), shown when vgmu finds lyrics for the track. See [Lyrics](#lyrics)
- Swipe the screen down to dismiss it back to the mini-player
- Tapping the title/artist jumps you to the album, playlist, or folder the current track is playing from, scrolling straight to that track and highlighting it. When you're playing a whole folder, it opens the album that holds the track inside that folder.

### Queue and Next Up

vgmu keeps two separate lists:

- **Queue**: tracks you've manually added; these always play first
- **Next Up**: the rest of the current context (the album, playlist, or search results you were browsing), playing automatically after the Queue is empty

Both lists load in batches of 100 tracks at a time to keep the queue responsive, even with very large collections. Section headers show the total count (e.g. "Queue (350)"), and a "+N more tracks" indicator appears when additional tracks are waiting to load. The next batch loads automatically as you play through them.

From the queue view you can reorder tracks, remove them, clear the queue, or promote an upcoming "Next Up" track into your manual queue. When tracks are still pending beyond the loaded batch, the clear button offers a choice between clearing the loaded tracks or the entire queue including all pending tracks.

**Shuffle** reshuffles the Next Up list; turning shuffle back off restores the original order. Shuffling a folder that holds several albums mixes all of their tracks together, the very first track included, rather than shuffling one album at a time.

### Background and lock-screen playback

Playback continues when you close or minimize vgmu, and when your device is locked. Your device's lock screen and notification shade show the current track's title, artist, album, and artwork, with working play/pause and next/previous controls. (Seek-forward/seek-backward buttons are intentionally not shown on the lock screen.) Bluetooth and wired headset media buttons work the same way, including while vgmu is in the background. On Android, double-press a wired headset's button to skip to the next track or triple-press it to go back; a single press pauses and resumes. The Android media notification shows vgmu's track title and artist.

Your queue, current track, and playback position are saved automatically and restored the next time you open the app.

## Lyrics

As each song starts, vgmu looks for its lyrics. When it finds them, Now Playing shows a **lyrics** button (a speech bubble) in its bottom row: tap it to swap the cover for the lyrics, and again to bring the cover back. Lyrics stay open for the rest of the session, even if you close and reopen Now Playing.

- **Synced lyrics** follow the song. The line being sung is bright and held a third of the way down, the rest are dim, and opening lyrics mid-song jumps straight to the current line. Tap any synced line to jump the song to it.
- **Unsynced lyrics** have no timing, so every line is equally bright and none is highlighted. You scroll them yourself by default (swipe down from the top of the lyrics, or anywhere else, to close Now Playing), or choose to have them move evenly through the song. That's only an estimate, so it can run ahead or behind.
- A **Synced** or **Unsynced** badge above the lyrics tells you which you're looking at.

vgmu looks up lyrics as each song starts and shows the lyrics button when it finds some. Lyrics come from [LRCLIB](https://lrclib.net), a free community lyrics database, and always show in the song's own language. Most game music is instrumental, so many tracks have no lyrics: vgmu only shows lyrics it's confident belong to the track, and never looks up titles marked instrumental, karaoke, or off vocal. If the lyrics service is busy, vgmu tries again the next time the track plays.

**Settings → Lyrics** has:

- **Unsynced lyrics** (on by default): also shows lyrics without timing.
- **Scroll unsynced lyrics myself** (the default) or **Scroll unsynced lyrics automatically**.

### Full-screen lyric styles

Cinematic and Freestyle work with **every Now Playing background** in landscape: Console's Notes, Rings, XMB, Theater, and None; PictoChat's Squares, Chat, Theater, and None; and Clean.

**Cover and controls** in **Settings → Now Playing** is **Fade away** by default (set it there if you changed it); **Settings → Lyrics** then shows **Lyrics when the controls fade**. Open lyrics using the speech-bubble button in Now Playing. In landscape, after about four seconds without a touch, the controls fade and your selected presentation appears. Tap anywhere to bring the player back; that first tap does not press a hidden playback button.

- **Fade too**: lyrics fade with the controls.
- **Keep showing**: lyrics stay where they are while the controls fade.
- **Full screen**: lyrics fill the screen and scroll automatically, including unsynced lyrics.
- **Cinematic** (the default choice when fading is enabled): synced lyrics play a line at a time, rising in, drifting, and lifting away, with the next line faint below. **Cinematic card** chooses whether the sung line sits **In a card** (default) or has **No card**.
- **Freestyle**: synced lines use varied entrances for whole lines, words, or letters, with no repeated entrance on consecutive lines. Some lines sway, float, pulse, or ripple while sung; the exit changes too. The lyrics color stays the same. **Freestyle card** works the same way, with the words centered in the card.

Cinematic and Freestyle fall back to automatically scrolling full-screen lyrics when a song has no lyric timing. **Full-screen lyrics** chooses **In a card** (default) or **No card** for that view. Reduce motion changes Cinematic and Freestyle lines in place without animation.

**Always show** is the default for Cover and controls: lyrics keep their ordinary scrolling view and playback controls stay visible. Fade and lyric-style choices are shared across backgrounds and interface styles. Existing saved choices carry over.

## Sound Lab

The Sound Lab changes how every track sounds. Open it from the **sliders** button in Now Playing, or from the **Sound Lab** tile in **Manager**, and turn it on.

- **Presets**: **Slowed + Reverb** (0.8× speed with a 30% reverb mix) or **Nightcore** (1.25× speed), one tap each. **Off** resets speed, pitch, and reverb.
- **Speed**: from 0.5× to 1.5×.
- **Pitch**: **Linked** pitch follows speed like a record player; **Independent** sets pitch on its own, up to 12 semitones up or down.
- **Reverb**: a Mix slider that adds space to the sound.
- **Equalizer**: Bass, Mid, and Treble, each up to 12 dB up or down, with a Reset button.

Effects work on downloaded and streamed tracks, and stay on for every track until you turn the Sound Lab off. Your settings are remembered for next time and included in backups. While it's on, a streamed track downloads whole before it plays, so it can take a moment longer to start. Reverb fades in a moment after a track starts; the Sound Lab shows **Adding reverb…** meanwhile. Tracks longer than 10 minutes play without effects.

## Listening stats

Tap the **chart** button at the top of **Home** to open Stats. Pick **Week**, **Month**, **Year**, or **All time** for a short recap you tap through: time listened, your top games and tracks, your busiest day, longest streak, peak hour, and new games. Tap **Skip** to go straight to the summary, where you can open a top game or play one of your top ten tracks. Its **Listening time** chart shows the time above each bar; in **Month**, tap a bar to see that day's time.

A track counts as played once you've listened for 30 seconds, or half of a shorter track. Your play history stays on your device and is included in backups.

### Share your recap

In Stats, tap **Share** to make a story-sized card in your interface style. Choose what it shows (highlights, up to five top games, top tracks, and a listening chart), and add up to three photo or GIF stickers you can drag, pinch, and turn. Then tap **Share image**, or **Share GIF** for an animated card. The preview shows progress while the card is made (closing the sheet cancels it), and a notice confirms when it's shared or saved to Photos. The file is named `vgmu_stats` with the date.

## Likes

Tap the **heart icon** on any track row or in the full player to like it. Liking a track also saves its parent album to your Library if it isn't already saved. Liked tracks show up in **Library → Liked Tracks**; tap the heart again to remove one.

## Manager

The **Manager** tab holds the tools that look after your music: **Import from YouTube** (see [Import from YouTube](#import-from-youtube)), then four tiles:

- **Sound Lab**: speed, pitch, reverb, and the equalizer (see [Sound Lab](#sound-lab))
- **Transfer Hub**: move music to and from a computer (see [Transfer Hub](#transfer-hub))
- **Backup**: save or restore your Library (see [Backup & Restore](#backup--restore))
- **Downloads**: the download queue and history (see [Downloads](#downloads)). The tile shows a count while downloads are in progress.

Manager's tab icon shows a live badge count of active, pending, and in-progress downloads, plus running set downloads and YouTube videos still to import.

The **bell** in Manager's header opens the **Inbox**: an available update with its release notes, announcements about vgmu, and failed downloads, each with how long ago it arrived; some announcements carry a picture. While something there is new, a dot sits on the **Manager** tab and the bell rings (it stays still with Reduce motion); opening the Inbox clears them. Pull down or tap **Refresh** to check for an update and new announcements right away, and tap the **X** on an announcement to dismiss it. A tip about using vgmu sits at the bottom; **Next tip** shows another.

## Downloads

**Manager → Downloads** tracks everything you're saving for offline playback: Active, Pending, Needs Attention, and Completed. The clock button opens your Download History.

### How the queue works

Only **one download runs at a time**, even if you've queued an entire album or playlist. Everything else waits its turn and shows a numbered position in the "Pending" list. Bulk album/playlist downloads are grouped together with an aggregate progress indicator.

### Formats and quality

vgmu supports whatever formats the catalog offers per track: **FLAC, M4A, MP3, and OGG**. Set your preference in **Settings → Downloads → Download Quality**:

- **Best Available**: automatically picks the highest-quality option actually offered for each track (FLAC → M4A → MP3 → OGG)
- **FLAC Only**, **M4A/AAC**, **MP3**, or **OGG**: force a specific format

### Failures, retries, and rate limits

Recoverable errors (network hiccups, temporary source unavailability, timeouts, and rate limits) are retried automatically up to 3 times. If the source specifically rate-limits a request, vgmu shows a **live countdown** next to the job ("Waiting to retry · Ns") and holds the whole queue until the countdown reaches zero, so waiting tracks don't use up their retries and even very long albums finish.

Downloads that fail for other reasons (like a chosen format no longer being available) can be retried manually, with a prompt to pick a different format if needed. Failed jobs can be cleared individually or all at once.

### Downloading in the background

On Android, downloads keep going when you lock the phone or switch apps. A quiet **Downloading tracks** notification shows while the queue has work and goes away when it's done.

### Pausing and cancelling

You can pause and resume the active download, or cancel just the current track vs. the entire remaining batch.

### Completion and history

Finished downloads appear in a "Completed" section. Tap a batch to see its tracks, then play one or check its format, size, and when it finished. Tap **Done** to acknowledge them, after which they move into a **Download History** you can review later. You control how long history entries stick around in **Settings → Downloads → History retention**. Every file is checksum-verified before it's counted as successfully saved.

### Sets and YouTube imports

Set downloads and YouTube imports show under **Active** while they run and **Completed** once they finish, and a link at the top of Downloads opens the set or the YouTube import. Finished sets stay listed after you restart vgmu.

### Removing downloads

In **Offline Library**, the trash button in the action row removes every downloaded file at once. vgmu asks first, telling you how many tracks and how much space it frees. The tracks stay in your Library, playlists, and likes; they just stream again instead of playing offline. To remove one track, use its delete action in Offline Library.

## Sharing playlists and folders

Send a playlist or a whole folder to a friend. Only the list of tracks travels, never audio: whoever opens it streams the tracks from the catalog, or downloads them as usual.

- **Share**: open one of your playlists or folders and tap the **Share** button. Add your name if you like, then pick **Share link** to send a link by Messages, email, or anything else, or **Share file** to send a small **.txt** file, which Discord and other chat apps can preview. **Include the cover** adds the playlist's or folder's custom cover to the file (links can't carry it). A link is sent with a line naming what it is, like *Check out my vgmu playlist "Road Trip"*.
- **Tracks from your own files** can't be shared and are left out; the sheet says how many. A playlist made only of your own files points you to **Transfer Hub** to send the music itself.
- **Opening a link** shows a page with the playlist or folder and an **Open in vgmu** button. Without vgmu, that page offers the download instead.
- **Opening a file**: open a shared .txt file from Files, Messages, or a chat app and choose vgmu, or use **Open a shared file…** in Shared with You. It's plain text, so without vgmu it still shows the track list. Older .vgmu and .vgmu.txt files still open, and a .vgmu file opens straight away when you tap it in Files. vgmu now appears under Open with for text files; any other text file just gets a message saying it isn't a shared collection.
- **Shared with You**: everything sent to you lands here as a card, kept apart from your own playlists until you add it. Open it from the **people** button in Library; its badge counts what you haven't added yet. **Open a shared file…** reads a shared file saved in Files.
- **Adding it**: a shared playlist page shows who sent it, its tracks, and how many are already in your Library. **Play** streams it straight away, **Add as a new playlist** keeps it, and **Add tracks…** merges it into one of your playlists without repeating tracks. A shared folder offers **Add as a new folder**, which makes the folder and its playlists and saves its albums. If every track is already in your Library, vgmu asks before adding it.
- **Deleting**: the trash button on a card, or **Delete** on its page, removes it along with the playlist or folder you made from it. Saved albums, likes, and downloads stay, and a playlist you merged it into is never deleted.

## Transfer Hub

**Manager → Transfer Hub** gathers every way music moves between this phone and a computer.

### Wi-Fi Transfer

1. Tap **Start**. vgmu shows an address and a four-digit code.
2. On a computer on the same Wi-Fi, open the address in a web browser and enter the code.
3. **Send to your phone**: drop music files or whole folders onto the page, or use **Choose files** / **Choose a folder**. Music files, game audio files, and .7z or .zip rip sets go into **Library → Local Library** under "Wi-Fi Transfer", with their tags and covers; each rip set becomes one album. A file vgmu can't read is listed in the log with the reason.
4. **Get from your phone**: every downloaded album and playlist is listed. Use **Download all**, open one to download single tracks, or tick tracks for **Download selected**. With **Save as one .zip** ticked, you get one download that opens into a folder named after the album or playlist; untick it for separate files.

You can keep using vgmu while Wi-Fi Transfer runs: a banner above the mini-player shows the code and has **Stop**. The screen stays on, and transfer stops when you leave vgmu. Ten wrong codes stop it, and you start again for a new code. Some school, office, and hotel networks keep devices from reaching each other; if the page won't load, try a home network or your phone's hotspot.

**Faster by cable**: plug the phone into the computer with a cable, and a second address appears, **By cable · faster**, which skips the router. If it doesn't, turn on Personal Hotspot (iPhone) or USB tethering (Android) with the cable plugged in.

### Export albums or playlists

**Export** copies downloaded albums and playlists into a folder you choose (Files, a drive, or a shared folder), one folder per album or playlist. Files are named "01 - Title" or by title alone. **Write tags** and **Embed cover art** rewrite MP3 and FLAC tags so a computer's music player shows the right title, album, track number, and cover; M4A and Ogg files keep the tags they came with.

### Import a folder and back up

**Import a folder** brings in files you copied by USB, AirDrop, or iCloud, through Local Library (see [Local Library import](#local-library-import)). **Back up your Library** opens [Backup & Restore](#backup--restore).

## Local Library import

Beyond downloading from the catalog, you can import audio files already on your device. Imported tracks appear in **Library → Local Library**, separate from catalog downloads. Enable **Settings → Library → Scan nested folders** if your music is organized into subfolders.

Use **Refresh** on an imported path to pick up new files. Refresh keeps working after vgmu is closed and reopened, and tells you when it found files but couldn't import any. On iPhone, folders added before version 1.0.7 need to be added again once with **Add path**; your imported tracks stay.

**What it reads**: MP3, FLAC, M4A, Ogg, AAC, Opus, M4B, ALAC (saved as FLAC), and tri-Ace .laac, plus many game formats: streams and banks such as ADX, HCA, ACB/AWB, BRSTM, BCSTM, BFSTM, FSB, WEM, AT9, XMA, and NUS3AUDIO, PSF and PSF2, GSF, SPC, GBS, NSF, VGM/VGZ, MOD/XM/IT/S3M and AHX tracker modules, MIDI, and .txtp. vgmu converts game audio once, on your phone, when it's imported, so it plays like any other track; a bank with several songs becomes one track per song, grouped under the file's name. Formats that need companion files (like miniPSF libraries) need them in the same folder or set. Ogg files on iPhone are converted to M4A so they play.

**Rip sets**: a .7z or .zip set in an imported folder becomes one album. vgmu reads the game, year, and platform from the set's name, follows its playlists for track order, turns subfolders into discs, and uses a cover from the set, or the game's iiDB cover with an iiDB key saved. Sets show under **Albums** in Library, and each set is only unpacked once.

**Finding things**: Local Library groups tracks under a header for each set and each folder (turn it off with **Album headers in Local and Offline Library**). Tap imported paths, or their chips, to show only what came from them; pick several at once, and **Reset filters** clears them. **Remove from Local Library** in a track's ⋯ menu removes one track.

## Import from YouTube

**Manager → Import from YouTube** turns a YouTube video or playlist link into tracks in your Library. Everything runs on your phone, without signing in.

1. Paste a video or playlist link and tap **Preview**. For a playlist, pick the videos you want (**Select all** and **Clear selection** help); each shows its channel, upload date, and views.
2. Choose an **Audio format**: **Original audio** keeps YouTube's stream without re-encoding it, while **M4A (AAC)**, **MP3**, **FLAC**, and **WAV** convert it.
3. Choose where the tracks go: **Local Library only**, a new playlist, or an existing playlist.
4. Edit each track's title, artist, description, and cover (the video thumbnail, a photo, or none). Crops can zoom out to fit the whole thumbnail. A new playlist gets the playlist's thumbnail as its cover unless you pick another.
5. Videos you've already imported are grouped under **Duplicates found**: choose **Keep all**, **Replace all**, or per video.

A banner above the mini-player shows the current track and progress while you keep using vgmu. **Cancel this track** skips the one in progress, **Cancel remaining** stops the rest. A failed video shows why it failed on its row and under **Needs Attention** in **Manager → Downloads**, and **Retry failed** tries again, in another format if you like. An unfinished import can be resumed.

Imported tracks live in **Local Library** under a **YouTube** source: tap its chip to show only them, and the trash button on its row under Imported paths removes every YouTube import. Only import videos you have the right to save; YouTube's terms apply.

## Backup & Restore

**Manager → Backup** lets you move your library to a new install or keep a personal copy.

- **Export** saves a backup file containing your playlists, folders, liked and saved tracks, custom cover art, listening history, and all settings and themes. Share or store it wherever you like (Files, AirDrop, cloud storage, and so on). vgmu doesn't upload it anywhere on its own. A confirmation appears once the export has finished.
- **Import** restores a backup file onto the current install. This **replaces** everything currently in your library and settings with the backup's contents, so it asks for confirmation before proceeding.
- **Auto Backup** saves a backup inside vgmu on a schedule you choose, from every time you open vgmu to monthly. The last five are kept, and a scheduled backup that matches the newest one isn't saved again. Use **Restore from auto-backup** to bring one back.
- **Older versions**: backups made with vgmu 1.2 or later can't be imported into older versions.
- **What isn't included**: downloaded audio files and folders imported from your device aren't part of the backup, since they stay tied to the install that made them. After importing, saved tracks re-download when opened and album covers refresh automatically; local-import tracks reappear in playlists but need to be re-imported to play. Music already downloaded on the phone you restore onto stays available.
- **Device backups**: downloaded music stays out of iCloud backups, because it can be downloaded again. After restoring an iPhone from iCloud, those tracks stream until you download them again, while Local Library imports come back with it. Android device backups don't include vgmu at all, so keep your own backup file.

## Settings

Reached from the settings button on any screen.

| Section                   | What it does |
| ------------------------- | ------------ |
| **General**               | **App language** (System default, English, Español, Français, Deutsch, Português, Русский, 日本語, 简体中文, or 한국어; translations are in beta and machine-made, and Help, Legal & Safety, the license and privacy policy, release notes, and the vgmu website and guides stay in English), **Open on startup** (Library, Home, Search, or Manager), **Haptics**, and **Reduce motion** |
| **Catalog Source**        | Toggle the live online catalog on or off (off restricts vgmu to your offline Library), and **Refresh Home on cellular** (off = Wi-Fi first) |
| **Interface style**       | Clean, Console, or PictoChat, and the Home rows. See [Interface styles](#interface-styles) below |
| **Colors / Look / Themes** | Each style's color settings: Console's Colors, PictoChat's Look, or Clean's Themes (see [Themes](#themes) below) |
| **Display**               | Orientation (Portrait, Rotate, or Landscape), zoom (70% to 100%, the same in both orientations), Cover size (Large, Medium, or Small covers), Crop artwork to fill, Rounded artwork, and Marquee Scroll Speed. See [Landscape, zoom, and controllers](#landscape-zoom-and-controllers) |
| **Now Playing**           | The Now Playing background and its [Theater](#theater) options (Console and PictoChat), **Cover and controls** (Always show or Fade away), and Player cards in landscape |
| **Lyrics**                | Unsynced lyrics and scrolling, lyrics color, and what lyrics do when the controls fade: Fade too, Keep showing, Full screen, Cinematic, or Freestyle. See [Lyrics](#lyrics) |
| **Controls (Android)**    | Bind controller buttons, including L3, R3, and Home, to tab switching, playback, Open Now Playing, Open Settings, and Open playback queue |
| **Library**               | Hide items already in a folder, Album headers in playlists, Album headers in Local and Offline Library, playlist artwork for missing or all track art, Apply playlist track edits globally, Scan nested folders for Local Library imports, and Always ask before saving |
| **Downloads**             | Download Quality (Best Available, FLAC Only, M4A/AAC, MP3, or OGG), Always ask before downloading files, and History retention for finished downloads |
| **Storage**               | Breakdown of space used: downloaded tracks, local imports, artwork, the online artwork cache, backups and temporary files, and total. **Clear online artwork cache** frees cached online covers, which download again when shown. On iPhone, **Maximum artwork storage** limits that cache, from 100 MB to 5 GB (500 MB by default), and the oldest covers go the next time you leave the app |
| **Discord Rich Presence** | See [Discord Rich Presence](#discord-rich-presence) below                                                                                                                                                         |
| **Game Artwork**          | Save your own free iiDB and SteamGridDB keys so an album's gallery can find its game's box art, grids, logos, icons, and banners, and turn on Large artwork |
| **Help**                  | Quick in-app usage reference                                                                                                                                                                                      |
| **About**                 | App version, credits, and links to the vgmu website, releases page, Discord, YouTube, TikTok, Instagram, and Ko-fi                                                                                                                                             |
| **Legal & Safety**        | Links to the Privacy Policy, EULA, and License                                                                                                                                                                    |

## Interface styles

vgmu has three interface styles. They share one Library, one set of downloads, and every other setting, so you can switch anytime under **Settings → Interface style** without losing anything. New installs start in Console; people updating from 1.0 keep Clean. See the [Gallery](../GALLERY.md) for every screen in all three.

- **Console**: a home-menu look after the Wii, Wii U, and 3DS system menus: covers in white bezels on a dotted shell, one accent color, rounded type, and gentle motion. **Settings → Colors** has Appearance (System, Light, or Dark), fourteen accent colors (pink by default) plus any custom color, and a Background slider from darker to brighter. **Colorful tab icons** (off by default) gives Home, Search, Library, and Manager each their own color. **Settings → Now Playing → Now Playing background** picks what moves behind the player while music plays: floating music notes (the upright default), XMB's layered ribbons and drifting particles (turn on **Thin XMB** for the original thin wave), drifting Wii Menu style rings, [Theater](#theater) (the album's art gallery, the landscape default), or nothing. Track rows keep the heart inline and put Add to playlist, Add to folder, Add to queue, and Download in a ⋯ sheet. Inside your own playlist, that sheet also has Remove from playlist.
- **PictoChat**: the Nintendo DS chat app: pixel-cornered messages with name tabs, DS buttons that press in, DS ON/OFF switches, and pixel icons. **Settings → Look** has Appearance, your DS color (Console's pink by default, fifteen of the DS's user colors, or any custom color), the Background (the DS menu **Grid**, with a Grid size slider, or **Paper lines** ruled in your color), the Font (**NDS12**, the DS's own pixel font; **DotGothic16**, a finer pixel font that is easier to read; or **M PLUS 1p**, a plain sans), and **Pixelate artwork**, which draws album covers in square pixels with a Pixel size slider. **Colorful tab icons** (off by default) gives each tab its own DS color. Its Now Playing background (**Settings → Now Playing**) is the DS boot screen's **Squares** (default), a faint **Chat** room of people typing and drawing, [Theater](#theater), or nothing.
- **Clean**: the original, restrained vgmu look, with the color themes below and nothing animating.

In every style, **Settings → General** has **Haptics**, which turns tap feedback on or off, and **Reduce motion**, which turns off animations, page transitions, moving backgrounds, and the launch animation (it's also on whenever your device's own reduce-motion setting is), and **Settings → Display → Crop artwork to fill** (on by default) fills each cover frame; turn it off to see covers that aren't square whole. The launch splash plays in every style.

### Theater

Theater is a Now Playing background for Console and PictoChat, and the default in landscape. Turn the phone sideways and the album's art gallery fills the screen behind the player, fading from one image to the next; an album without a gallery shows its cover. Upright, Now Playing keeps the background you picked there. With Theater chosen, its options appear under the background picker in **Settings → Now Playing**:

- **Change image every**: 5, 10, 15 (default), or 30 seconds, or 1 minute
- **Order**: Gallery order, or **Shuffle**, which shows every image once before any repeats
- **Motion**: **Still** (default), or **Zoom in** / **Zoom out**, each image slowly zooming one way while it shows
- **Image fill**: **Fill the screen** (default, cropping the edges) or **Whole image**
- **Image opacity**: how strongly the art shows behind the player, 20% to 80%
- **Cover and controls** (**Fade away** by default, or **Always show**) sits just below, under **Settings → Now Playing**, shows only while the phone is sideways, and applies to every background; the lyric presentations are under **Settings → Lyrics**. See [Full-screen lyric styles](#full-screen-lyric-styles).
- **Image while faded** (shown with **Fade away**): **Keep opacity** (default) or **Full opacity** once the player has faded. This option affects only Theater's gallery.

Each image loads just before it shows, and the next fade waits until it has, so a slow connection holds the current image longer instead of fading to a blank one. Reduce motion holds Theater on one image.

## Themes

Themes apply to the Clean interface style. vgmu ships with dozens of built-in themes across several categories, previewed live before you apply them:

- **Baseline (Simple UI)**: follows your device's system light/dark setting, with a selectable accent color. The theme picker's preview swatch reflects your chosen accent and light/dark mode
- **Light & Classic**, **Dark & Classic**
- **Warm**, **Nature**, **Atmospheric**
- **Gaming**: including console- and platform-inspired palettes

Popular presets include Dracula, Nord, Tokyo Night, Catppuccin (Latte/Mocha), Gruvbox, Solarized (Light/Dark), Rosé Pine, Monokai, One Dark Pro, Everforest, Material, and more. Pick one, preview it, and tap **Apply theme** to confirm.

## Discord Rich Presence

An optional feature that shows what you're listening to on your Discord profile as a "Listening to" activity, including track title, artist, album, a live progress bar, and artwork. It is off by default.

Open **Settings → Discord Rich Presence** and tap **Connect Discord**. This uses Discord's official connection:

- **Android:** vgmu shows your track through the Discord app on your phone. Install Discord and sign in first; you don't enter a password or token in vgmu. If the status says vgmu can't reach the Discord app, open Discord, check you're signed in, and play a track again.
- **iPhone:** vgmu opens a Discord sign-in (in the Discord app if it's installed, otherwise a Discord web page) where you allow vgmu. vgmu keeps that sign-in in secure device storage, never your password. If the status says the sign-in expired, tap **Connect Discord** again.

A short Discord outage or lost connection doesn't sign you out: vgmu retries by itself. If Discord really does need a new sign-in, a small banner above the player says so, with **Reconnect** and a way to dismiss it.

**Use manual token (advanced)** is the older method: you paste your own Discord account token into Settings, and vgmu connects as your account over a method Discord does not officially support for this kind of use. It carries a real risk of action against your Discord account and is entirely at your own risk. If you were already connected this way, it keeps working; tapping **Connect Discord** switches you to the official connection and removes the saved token.

**Show small badge** (on by default) puts the vgmu logo in the corner of the album cover on your Discord status; turn it off to show the cover alone.

Presence is only shown while a track is playing or loading. Pausing, going idle, or hitting an error clears it immediately, so it never shows a stale "frozen" card. **Disconnect** stops it and removes the saved connection from your device. See [PRIVACY.md](../PRIVACY.md) for exactly what data this feature transmits.

## Offline and errors

vgmu keeps your Library usable even when the online catalog isn't reachable:

- **No connection**: Home, Search, and Browse show a clear "connect to Wi-Fi or cellular data and try again" message; your Library stays fully available offline.
- **Catalog temporarily disabled**: shown if you've turned off **Settings → Catalog Source**; again, your Library remains available.
- **Rate limited**: any rate-limited request shows a live retry countdown rather than a generic error.
- **Catalog changes**: if something can't load, vgmu says there was a problem loading it, that it may have changed or been removed from the catalog, and to try again later or check for an app update. Your Library is unaffected.

In all of these cases, whatever you've already saved to your device keeps working normally.

### Why do I sometimes see "rate limited" messages?

vgmu doesn't run its own music servers. It reads directly from a third-party online catalog, the same way your device would if you visited it in a browser. That catalog limits how many requests it will accept from a single device in a short period of time, mainly to keep its service stable and fair for everyone using it.

If you search, browse, or download a lot in quick succession (especially downloading a large album all at once), you may occasionally hit that limit. That's expected, not a bug. vgmu detects it automatically and shows a live countdown ("Waiting to retry · Ns") until it's safe to try again, then resumes on its own. You don't need to do anything; just let the countdown finish.

If rate limiting happens often, spacing out large downloads (rather than queuing many albums back-to-back) can help.

---

For setup help, see the [installation guide](INSTALLATION.md). For problems not covered here, see [Support](../SUPPORT.md), use the [feedback form](https://vgmu.app/feedback/), or [open an issue](../../issues/new?template=bug_report.md).
