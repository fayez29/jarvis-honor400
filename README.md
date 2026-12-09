# JARVIS Personal Assistant 2.0

An installable web app prototype with an English interface and Arabic voice input and spoken replies.

## Publish with GitHub Pages

In this repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. When the site is ready, open:

`https://fayez29.github.io/jarvis-honor400/`

## Install on an Android phone

Open the published link in Chrome. Tap **⋮ → Add to Home screen** or **Install app**, then confirm. Open JARVIS from the new home-screen icon, tap **START VOICE**, and allow microphone access.

## Arabic voice

Voice recognition and spoken replies request Egyptian Arabic (`ar-EG`). The app prefers an Arabic voice whose installed voice name identifies it as female, then falls back to another Arabic voice. It raises the speech pitch slightly, but Android and the browser determine which voices are available. To use a specific female voice, install or select one in the phone's text-to-speech settings.

The screen and buttons stay in English. Voice examples include “افتكري إن ...”, “فاكرة إيه؟”, “امسحي ذكرياتي”, and “دوري على ...”.

## Limits and privacy

This is a command-based prototype, not a full AI assistant. It can tell the time and date, open a few services, search the web, and save memories in the browser. The ChatGPT button opens ChatGPT separately; JARVIS cannot read that conversation. Chat history and memories are stored in browser storage. Speech recognition may use the browser's speech service, so do not enter passwords or private information. Always-on hands-free mode is not available.
