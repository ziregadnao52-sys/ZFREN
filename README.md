# Z FRIEND

Independent, mobile-first short-drama discovery prototype with a cinematic dark-and-gold interface.

## Run locally
Open index.html in a modern browser. No build step or package installation is required.

## Included
- Home, Discover, Sources, Player detail, Saved, Watch History, and Settings views
- Search and category filters
- Provider directory with ReelFren and Narto network labels
- Local-device guest storage for saved items, watch history, and comments
- Responsive layout and fixed bottom navigation
- External links to provider websites

## Important limitations
Provider names are directory listings, not proof of an official Z FRIEND integration. No provider API credentials, playback permissions, licensed streams, or working episode embeds are configured. Drama titles are demonstration metadata, not real playable episodes. Provider status is Not verified.

## Deployment
Static site: deploy the repository root with Cloudflare Pages, no build command, output directory /. HTTPS is provided by Cloudflare after domain configuration. There is no backend in this prototype, so Render is not required.

## Production work needed
Provider-approved APIs and embeds, licensed metadata and artwork, playback handling, authentication/cloud sync, and moderation/privacy controls.