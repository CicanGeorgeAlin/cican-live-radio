# CICAN LIVE RADIO

**Founder:** CICAN GEORGE ALIN  
**Product:** CICAN LIVE RADIO  
**Purpose:** A music-first, self-hosted internet radio platform.

## Product direction

CICAN LIVE RADIO is moving to a self-hosted platform. The selected radio engine is **AzuraCast**, a free/open-source web radio suite that includes music uploads, playlists, AutoDJ, live DJ options, Icecast streaming, public player pages and an API.

CICAN will own the deployment, station configuration, media library, brand and custom mobile-first studio experience. The software is open source; a reliable always-on server, storage, bandwidth and backups are separate costs. No paid infrastructure will be ordered without explicit owner approval.

## What the platform will do

- Upload music from Pixel 6, Chromebook or laptop.
- Organise tracks into playlists and scheduled rotations.
- Run AutoDJ continuously from the server, without keeping the phone connected.
- Provide a simple CICAN public player for listeners.
- Show current track and station status.
- Later: programme archive, recording uploads and optional live microphone input.

The first release is music-first. Listener calls, chat and guest conversations are not part of the initial scope.

## Hosting decision

- Budget: €0/month.
- Preferred location: Europe.
- First candidate: Oracle Cloud Always Free ARM64 compute in a European home region.
- No paid trial, paid upgrade or billable resource without explicit owner approval.
- Oracle free compute has capacity and idle-reclamation limitations; uninterrupted service is not guaranteed.

See [FREE_HOSTING_PLAN.md](FREE_HOSTING_PLAN.md) before account setup or provisioning.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full system diagram, infrastructure requirements, security, music-rights notes and delivery phases.

- GitHub stores source code and project documentation.
- A CICAN-controlled VPS will run AzuraCast, Liquidsoap/AutoDJ and Icecast.
- The CICAN website will be the public listening destination and, in later phases, the custom studio interface.

GitHub Pages alone cannot run an always-on radio server or act as a large audio-media host.

## Current status

- [x] Responsive GitHub Pages website exists.
- [x] GitHub Pages workflow exists.
- [x] Music-first direction selected.
- [x] Self-hosted AzuraCast architecture documented.
- [x] Approve €0/month budget and European location; Oracle Cloud Always Free selected as first candidate.
- [ ] Verify Oracle account eligibility and European home-region availability.
- [ ] Provision the radio server.
- [ ] Install and secure AzuraCast.
- [ ] Test music upload, AutoDJ and public listening end to end.
- [ ] Build CICAN-branded studio controls and archive.

The Caster.fm station was an experiment only. It is not the target production system. Never publish any Caster.fm or future server password, SSH key, stream key or API token in this repository.

## Important music-rights note

The station owner must ensure music is owned, licensed, public domain, or otherwise cleared for the intended online broadcast and territories. AzuraCast does not grant music-broadcast rights. Confirm the applicable Irish/EU licensing obligations before public music broadcasting.

## Links

- Website: https://cicangeorgealin.github.io/cican-live-radio/
- Repository: https://github.com/CicanGeorgeAlin/cican-live-radio
- AzuraCast: https://www.azuracast.com/
- AzuraCast installation: https://www.azuracast.com/docs/getting-started/installation/
