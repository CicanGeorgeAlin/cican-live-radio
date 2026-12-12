# CICAN LIVE RADIO — Free European Hosting Plan

**Approved budget:** €0/month  
**Preferred location:** Europe  
**Radio engine:** AzuraCast (open source)  
**Candidate infrastructure:** Oracle Cloud Infrastructure (OCI) Always Free, ARM64

## Decision

Use Oracle Cloud Always Free as the first hosting candidate. Do not select a paid VPS, paid trial, or paid upgrade. Do not enter a paid plan or provision billable resources without explicit owner approval.

Official Oracle Always Free resource documentation:
https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm

Oracle's current Always Free documentation lists:
- Ampere A1 compute allowance equivalent to 2 OCPUs and 12 GB memory (subject to monthly OCPU-hour and memory-hour quotas).
- 200 GB total Always Free block-volume storage in the home region.
- 10 TB/month outbound data transfer.
- Always Free compute must be created in the tenancy's home region.
- Out-of-capacity errors can occur; Oracle recommends trying another availability domain or waiting.
- Idle Always Free compute instances may be reclaimed. For A1, Oracle's documented idle test checks CPU, network and memory utilization over a 7-day period.

These allowances are provider-controlled and can change. Confirm the console labels every selected resource **Always Free** before creating it. Never assume a resource is free based only on its name or shape.

## Why ARM64 A1 is a candidate

AzuraCast officially supports ARM64 Docker installations. Its published minimum is 2 GB RAM and 20 GB disk; recommended hobby resources are 4 CPU cores, 4 GB RAM and 40 GB disk:
https://www.azuracast.com/docs/getting-started/requirements/
https://www.azuracast.com/docs/getting-started/installation/

A 2 OCPU / 12 GB ARM64 A1 allocation appears sufficient for a small single-station pilot, subject to successful provisioning and real load testing. It is not a guarantee of listener capacity or uptime.

## Critical limitations

1. **Home region:** The free compute must be in the Oracle tenancy's selected home region. Select a European home region at account creation if one is offered and suitable. Oracle may not let an existing tenancy change its home region.
2. **Capacity:** Free A1 capacity may be unavailable in the selected region/availability domain.
3. **Idle reclamation:** Oracle can reclaim qualifying idle instances. Continuous AutoDJ playback may not necessarily keep the instance above Oracle's utilization thresholds, especially with few listeners. Monitor this risk; never promise uninterrupted free radio.
4. **Account verification:** Oracle may require identity/payment-card verification to create an account. A card requirement is not permission to spend. Do not proceed if the account setup would authorize charges or if the console requires upgrading to paid resources.
5. **No billing surprises:** Keep to resources explicitly marked Always Free, review usage/limits, set budgets/alerts if available, and do not upgrade to Pay As You Go. Never create paid storage, IP, networking, backup or compute resources.
6. **Backups:** Use the included free allowance only where eligible; also keep an owner-controlled copy of music and configuration outside the server. No backup is guaranteed merely because the VM is free.
7. **Music rights:** The owner must have rights for public online broadcasting in the intended territories. Hosting and AzuraCast do not grant music licences.

## Deployment gate

No server has been created by this project step. The owner must create/verify the Oracle account and select the European home region. After that, we can guide the console configuration and verify every resource is Always Free before provisioning.

## Proposed pilot configuration

- Region: European OCI home region selected by owner.
- Image: supported Ubuntu ARM64 image.
- Shape: VM.Standard.A1.Flex, configured within the Always Free allowance (up to 2 OCPUs and 12 GB RAM total).
- Boot volume: within the combined 200 GB Always Free block-volume allowance.
- Software: AzuraCast Docker installation.
- Security: SSH key authentication, firewall allowlist where practical, HTTPS, strong unique admin credentials, routine patching.
- Initial station: one private test station, low-bitrate stream, limited invited listeners.
- Acceptance tests: upload a rights-cleared audio file, create playlist, enable AutoDJ, disconnect Pixel 6, listen from another device, verify metadata, test reconnect and monitor resource usage.

## If Oracle is unavailable

Remain on the free static website and continue developing/testing CICAN Studio locally or on a computer the owner controls. Do not quietly switch to a paid VPS. A local computer can serve as a temporary test server, but it is not an always-on public radio service unless it remains powered, connected and securely reachable.
