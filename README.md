# Z FRIEND

Mobile-first short-drama discovery prototype with a dark-and-gold interface.

## Run locally
Open `index.html` in a modern browser. No build command or package installation is required.

## Current features
- Home, Discover, For You, Saved, drama detail, player, Add a Short Drama, and Settings views
- Search and genre filters
- Official-source links and conditional embedded playback
- Local-device saved items, likes, watch history, comments, and manually added catalog links
- Local video-file preview in the current browser session
- Responsive layout and fixed bottom navigation

## Playback and storage limitations
- A successful deployment confirms that the site files were deployed; it does not verify that every third-party video can play.
- Embedded playback depends on the original platform, video availability, and the uploader's embedding permissions.
- Manually added YouTube catalog links are stored in this browser's local storage and are not shared across devices.
- Uploaded video files are local previews only. They are not uploaded to cloud storage and do not persist as hosted videos after the browser session.
- No provider API, authorized live catalog feed, authentication service, or cloud video storage is configured.
- Catalog entries must not be described as verified in-app playback unless playback has actually been tested.

## Deployment
This is a static site. Deploy the repository root using the Cloudflare project connected to this repository. No build command is needed; the output/root directory is `/`.
