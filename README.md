# ChessLab Music — Netlify

## Deploy
1. Extract this ZIP.
2. Upload the folder to a Git repository, then import it in Netlify (recommended), or use Netlify CLI.
3. Build settings: publish directory `.`; functions directory `netlify/functions`.
4. Deploy. Open the site and use **Music**.

## What's included
- Existing ChessLab HTML UI and game features.
- Music search routed through a Netlify Function (`/.netlify/functions/music-search`) to avoid browser-to-YouTube CORS restrictions.
- Create multiple playlists, add the currently selected search result, play playlist tracks, and remove tracks.
- Playlists are stored in the browser's localStorage on that device/browser.
- Music accent colors changed from green to blue.

## Notes
The search uses YouTube Music's unofficial InnerTube interface. It is not a stable public API and may change, rate-limit, or stop responding. The Netlify Function avoids browser CORS for the server-side request, but cannot guarantee the remote service will always accept it. Playback is embedded from YouTube's player and is subject to YouTube's availability and restrictions.
