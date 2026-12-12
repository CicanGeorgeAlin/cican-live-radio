# CICAN LIVE RADIO

**Founder:** CICAN GEORGE ALIN  
**Tagline:** SEE THE WORLD. HEAR THE VOICE.

A mobile-first, GitHub Pages website for a live voice radio station, recorded programmes and listener conversations.

## Current status

- [x] Responsive website created.
- [x] GitHub Pages deployment workflow completed successfully.
- [x] Live-player area prepared.
- [x] Create the Caster.fm station (CICAN LIVE RADIO).
- [ ] Complete and verify the Pixel 6 source connection (current app test reports Connection Failed).
- [ ] Add the official Caster.fm listening widget to this website after a successful source connection.
- [ ] Add recorded programme entries and audio hosting.
- [ ] Connect listener chat and guest call-ins.

## Important architecture

GitHub Pages hosts the static website only. It does not receive a phone microphone or relay a live broadcast. A separate streaming provider is required.

The selected provider is Caster.fm Free Cloud. The station has been created and its dashboard has shown the streaming server as Online. The Pixel 6 source-app test is not yet successful. Its published Free plan supports up to 400 listener slots and up to 96 Kbps, but the plan comparison does not include a direct stream link; free listeners use the provider's radio website and embeddable widgets. Therefore, when the station is created, use the official player/widget embed code supplied by Caster.fm in this website rather than assuming a raw audio URL will work.

Never put a source password, API token, stream key or private credentials in this public repository. Only public player/widget embed information belongs on the website.

## Website

https://cicangeorgealin.github.io/cican-live-radio/

## Repository

https://github.com/CicanGeorgeAlin/cican-live-radio

## Setup guide

See [BROADCASTING.md](BROADCASTING.md) for the Pixel 6 + Caster.fm free-plan setup, security notes, and public player configuration.
