# CICAN LIVE RADIO — Self-Hosted Architecture

**Project owner:** CICAN GEORGE ALIN  
**Product:** CICAN LIVE RADIO  
**Goal:** A simple, mobile-first radio studio and public listening service owned and operated by CICAN.

## Product decision

The project is moving away from Caster.fm as its permanent streaming provider. The target is a self-hosted radio system under CICAN's control.

We will use **AzuraCast as the self-hosted radio engine** and build the CICAN-branded website and mobile-first control experience around it. AzuraCast is free/open-source software; the server, storage, network traffic, domain (if used), and backups are separate infrastructure costs.

This is a deliberate engineering choice: do not write a new audio encoder, scheduler, streaming server, and media manager from scratch when a mature open-source radio stack already provides those components. CICAN will own the deployment, station configuration, media, brand, and custom user experience.

## Target architecture

```
Pixel 6 / Chromebook / laptop
          |
          | CICAN Studio (mobile-first web interface)
          | - upload audio
          | - organise playlists
          | - start/stop or schedule station
          | - monitor current track and status
          v
CICAN-controlled VPS
  AzuraCast
   - Media Manager
   - Playlists and AutoDJ (Liquidsoap)
   - Icecast-KH streaming server
   - Web DJ / live source option
   - Public player and now-playing API
   - station management API
          |
          v
Listeners — CICAN public website / embedded player
```

GitHub Pages remains suitable for source code, project documentation, and optionally the public static site. It cannot itself run the always-on audio server or store/serve an unlimited music library. The radio engine and media storage need a separate always-on server.

## Main user experience

The primary use case is **music broadcasting**, not listener call-ins.

1. Open CICAN Studio on the Pixel 6.
2. Upload music from the phone or choose music already in the library.
3. Add tracks to a playlist or scheduled rotation.
4. Start the station / enable AutoDJ.
5. Listeners open the CICAN website and press Play.
6. The station can continue playing scheduled music even when the phone is closed or offline, provided the server is running.

Optional later feature: browser-based live DJ/microphone input. This is not required for the first music-only release.

## Why this solves the current limitations

- No dependency on Caster.fm Free Plan's lack of AutoDJ or direct stream link.
- No need to keep BroadcastMySelf running just to play uploaded music.
- Media uploads and playlists are managed from a web browser.
- AutoDJ can play scheduled playlists continuously from the server.
- Public player and now-playing data can be integrated into the CICAN website.

## Infrastructure requirements and costs

**Approved budget: €0/month. Preferred location: Europe.** First candidate: Oracle Cloud Infrastructure (OCI) Always Free ARM64 Ampere A1 compute in a European home region. Oracle's current published allowance includes up to 2 OCPUs, 12 GB RAM, 200 GB combined block-volume storage and 10 TB/month outbound transfer, subject to quotas and terms. Free compute must be created in the tenancy's home region. Capacity may be unavailable, and qualifying idle instances may be reclaimed. This is a free pilot candidate, not guaranteed uninterrupted production hosting.

AzuraCast officially supports ARM64. Its published minimum is 2 GB RAM and 20 GB storage; recommended hobby resources are 4 CPU cores, 4 GB RAM and 40 GB storage. See:
- https://www.azuracast.com/docs/getting-started/requirements/
- https://www.azuracast.com/docs/getting-started/installation/
- https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm

No paid VPS, trial, upgrade or billable resource may be selected without explicit owner approval. Before provisioning, every selected resource must be labelled Always Free in the Oracle console. See [FREE_HOSTING_PLAN.md](FREE_HOSTING_PLAN.md) for limitations and the deployment gate.

## Security and operations

- Never commit passwords, SSH private keys, API keys, or stream credentials to GitHub.
- Use HTTPS, strong unique credentials, firewall rules and regular security updates.
- Restrict station administration to the owner.
- Back up station configuration and uploaded media to a second location.
- Monitor disk use, memory, CPU, bandwidth and stream health.
- Keep the radio server and the public website as separate deployable services.

## Copyright and music rights

The station owner is responsible for ensuring that uploaded and broadcast music is owned, licensed, public domain, or otherwise cleared for the intended online broadcast and territories. Installing AzuraCast does not provide music rights. Confirm the relevant Irish/EU licensing obligations before public music broadcasting.

## Delivery phases

### Phase 0 — Architecture and repository preparation
- [x] Confirm music-first product direction.
- [x] Select a self-hosted architecture based on AzuraCast.
- [x] Approve €0/month budget and European location; Oracle Cloud Always Free selected as first candidate.
- [ ] Verify Oracle account eligibility and European home-region availability.
- [ ] Provision an owner-controlled VPS.

### Phase 1 — Private radio engine
- [ ] Install AzuraCast on a fresh supported Linux server.
- [ ] Configure CICAN LIVE RADIO station.
- [ ] Set up HTTPS, admin account, firewall and backups.
- [ ] Test private stream from Pixel 6 and another device.

### Phase 2 — Music automation
- [ ] Upload a small test collection of cleared audio.
- [ ] Create rotation and scheduled playlists.
- [ ] Verify AutoDJ continues when the phone is offline.
- [ ] Verify metadata and now-playing updates.

### Phase 3 — CICAN Studio and public player
- [ ] Build a mobile-first CICAN control interface.
- [ ] Connect authenticated media-management and station APIs securely.
- [ ] Add a public listening player and now-playing display.
- [ ] Keep administrative credentials on the server; never expose them in browser code.

### Phase 4 — Archive and reliability
- [ ] Add recorded programme archive and upload workflow.
- [ ] Configure storage limits and backups.
- [ ] Test reconnects, device changes and listener concurrency.
- [ ] Publish only after end-to-end testing.

## Current status

The existing Caster.fm account is a temporary experiment and is not the target production architecture. Do not publish its password or use it as the permanent CICAN stream. The BroadcastMySelf app is no longer a required component of the planned music-only system; it may remain available as a temporary test tool until the self-hosted studio is working.
