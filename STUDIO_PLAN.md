# CICAN LIVE RADIO — Studio and Release Plan

## Product boundary
CICAN LIVE RADIO is a music-first internet radio station. The first release is not a listener chat, call-in, or social network product.

## System components
1. **AzuraCast server:** station administration, media library, playlists, AutoDJ/Liquidsoap, Icecast streaming, public player and now-playing data.
2. **CICAN public website:** static GitHub Pages site with a public audio player. It may contain only a public stream URL; never an admin password, source password, private API token or secret.
3. **CICAN Studio:** a mobile-first owner interface. Initially use AzuraCast's own secured administration interface; only build a custom control layer after the server and API workflow are verified.
4. **Owner devices:** Pixel 6, Chromebook and laptop are clients for upload and management, not the always-on broadcast server.

## Security rule for a custom Studio
A browser-only GitHub Pages application cannot safely hold an AzuraCast administrator API key. Any future custom upload/start/stop control must call a small authenticated server-side service or use a properly scoped, supported authentication design. Do not expose admin credentials in HTML, JavaScript, GitHub commits, query strings or screenshots.

## Delivery gates
### Gate 1 — Repository and public website
- [x] Correct public site language to music-first.
- [x] Remove references to the retired Caster.fm experiment from the public listener experience.
- [x] Keep the stream URL unconfigured until a verified public endpoint exists.
- [ ] Verify GitHub Pages deployment.

### Gate 2 — Server provisioning
- [ ] Owner confirms an Oracle Cloud account and European home region.
- [ ] Verify the console marks every selected resource Always Free.
- [ ] Create a fresh supported ARM64 Linux VM only within the approved €0 budget.
- [ ] Configure SSH key access, firewall, updates and HTTPS.
- [ ] No server has been created as part of repository preparation.

### Gate 3 — AzuraCast private pilot
- [ ] Install AzuraCast using its official Docker installer.
- [ ] Create the CICAN LIVE RADIO station and private administrator account.
- [ ] Configure one test playlist with audio the owner is cleared to broadcast.
- [ ] Verify AutoDJ output and current-track metadata.
- [ ] Test listening on the Pixel 6 and a second independent device.
- [ ] Disconnect the phone and verify AutoDJ continues.

### Gate 4 — Public release
- [ ] Confirm the relevant music rights and Irish/EU licensing obligations.
- [ ] Test stream stability, bandwidth, disk use, memory and reconnect behavior.
- [ ] Add the verified public HTTPS stream URL to the public site.
- [ ] Test playback on mobile data and Wi-Fi.
- [ ] Publish only after the end-to-end checks pass.

### Gate 5 — Custom CICAN Studio
- [ ] Define the minimum owner workflows from actual AzuraCast usage.
- [ ] Design a mobile-first CICAN-branded dashboard.
- [ ] Implement authenticated server-side API proxying if required.
- [ ] Test uploads, playlists, AutoDJ controls and status reporting.
- [ ] Keep all private credentials out of the public repository.

## Cost and capacity policy
Approved budget is €0/month. Open-source software is free, but hosting, bandwidth, storage, backups and domain services may incur costs. Do not create or upgrade any billable resource without explicit owner approval. Do not promise 300 simultaneous listeners until measured load tests and bandwidth calculations support that target.

## Acceptance definition: "working"
A station is not considered operational merely because its dashboard opens. It must show the radio server and AutoDJ running, show a current track, deliver audible audio from the public listener endpoint, play successfully on a second device, continue playing with the owner's phone disconnected, and remain stable during a sustained test.
