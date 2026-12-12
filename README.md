# CICAN LIVE RADIO

**Founder:** CICAN GEORGE ALIN  
**Tagline:** SEE THE WORLD. HEAR THE VOICE.

A mobile-first, GitHub Pages website for a live voice radio station, recorded programmes and listener conversations.

## Current status

- [x] Initial responsive website created.
- [x] Placeholder for the live audio player.
- [ ] Connect a public HTTPS Icecast listen URL.
- [ ] Configure the Pixel 6 broadcasting workflow.
- [ ] Add recorded programme entries and audio hosting.
- [ ] Connect listener chat and guest call-ins.
- [ ] Enable and verify GitHub Pages deployment.

## Important architecture

GitHub Pages hosts the static website only. It does not receive a phone microphone or relay a live broadcast. A separate streaming provider is required.

To connect the listener player, edit `index.html` and set `STREAM_URL` to the public HTTPS listen URL supplied by the radio host. Never put a source password, stream key or private credentials in this public repository.

## Website

https://cicangeorgealin.github.io/cican-live-radio/

## Repository

https://github.com/CicanGeorgeAlin/cican-live-radio

## Setup guide

See [BROADCASTING.md](BROADCASTING.md) for the Pixel 6 + Caster.fm free-plan setup, security notes, and public player configuration.
