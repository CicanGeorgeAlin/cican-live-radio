# CICAN LIVE RADIO — Pixel 6 broadcasting setup

This guide keeps the station free while the first live-audio test is prepared.

## 1. Hosting and stream roles

- GitHub Pages serves the CICAN website.
- Caster.fm Free Cloud provides the Icecast streaming server and a public radio website/player.
- An Android Icecast source app sends microphone audio from the Pixel 6 to Caster.fm.
- Listeners can listen through Caster.fm's public radio page or its official embeddable player widget on the CICAN website.

The website and radio server are separate. GitHub Pages cannot accept or relay a live microphone stream.

## 2. Create the free Caster.fm station

1. The **CICAN LIVE RADIO** Free Cloud station has been created.
2. The dashboard showed the streaming server as Online.
3. The Pixel 6 source-app test currently reports **Connection Failed**; a successful broadcast has not yet been confirmed.
4. The dashboard connection details visible so far are host `morcast.caster.fm`, port `15093`, username `source`, and the channel-specific mount point shown in the dashboard.
5. The broadcast password was visible in a screenshot. Treat it as compromised: regenerate it in Caster.fm and enter the new source password only in the broadcaster app.
6. Keep the source password and API token private. Never commit them to this repository, send them in chat, or put them in website JavaScript.
7. Review current plan limits: https://www.caster.fm/compare/

Caster.fm currently lists Free Cloud as free, with up to 400 listener slots and up to 96 Kbps. Its plan comparison says Free listeners use the provider's radio website and widgets; the direct-stream-link feature is not included on Free. This means we should use Caster.fm's official embed widget on the CICAN website, not assume a raw Icecast URL can be used in a normal HTML audio player.

Free Cloud does not include AutoDJ, so it will not automatically play a programme library while the broadcaster is offline.

## 3. Pixel 6 source app

Caster.fm's help centre lists Cool Mic and BroadcastMySelf among Android source clients compatible with its Icecast-based service:
https://www.caster.fm/help/cloud/broadcasting-tutorials/other-broadcast-software/

Cool Mic is open source and available through F-Droid:
https://f-droid.org/packages/cc.echonet.coolmicapp/

Important: the F-Droid listing shows an older app release. Check compatibility and permissions on the Pixel 6 before relying on it for a public broadcast. Do not install APKs from unofficial download mirrors.

In the source app, select Icecast and enter the connection values supplied by the Caster.fm dashboard: host, source port, exact mount point, username `source`, and the regenerated broadcast/source password. Keep the bitrate at or below 96 Kbps for the Free plan. Caster.fm supports Opus, Ogg, MP3, AAC and AAC+. Do not assume a server status of Online means audio is connected: Caster.fm says the broadcast status changes to On Air only after broadcaster software successfully sends a stream.

## 4. Pixel 6 preparation

- Grant microphone permission to the broadcaster app.
- Use reliable Wi-Fi for the first test.
- Disable Battery Saver during the test and allow the broadcaster app unrestricted battery use if Android offers that setting.
- Enable Do Not Disturb to avoid incoming calls interrupting a broadcast.
- Keep the phone powered and monitor audio levels with headphones.
- Test privately before sharing the public listening link.

A wired headset with a microphone may be used if Android selects it as the input. Bluetooth audio routing can vary; test before going live.

## 5. Connect the CICAN website player

After the station is created, copy the official public player/widget embed code from the Caster.fm dashboard. We will add that exact provider-generated widget to index.html and publish an updated website.

Do not substitute the private source credentials or API token into the website. Do not publish private dashboard URLs. If Caster.fm provides a separate public radio-page URL, that can also be linked as a fallback.

## 6. Recorded programmes and listener conversations

The first website version reserves space for the programme archive and listener chat. These are not yet connected.

- Publish recordings as individual audio files with title, date, description and permission/rights confirmation.
- Do not use the GitHub repository as an unlimited audio file host.
- Add a chat provider only after reviewing its free-plan limits and privacy settings.
- Guest call-ins require a separate two-way audio service; ordinary radio streaming is one-way.

## 7. Free-plan reality

A free live station can be tested without a monthly subscription, but free tiers have limits. Caster.fm Free Cloud does not provide AutoDJ for unattended 24/7 playback. Its Free plan uses the provider's radio website and widgets rather than a direct stream link. A phone-based broadcast also depends on the phone, network and source app staying connected.

## 8. Current troubleshooting checkpoint

Caster.fm's FAQ distinguishes the streaming server being Online from the broadcast being On Air. The source app must establish a source connection. If the test still says only “Connection Failed”, first rotate the exposed broadcast password and enter the new password, verify the host and source port, and verify the exact channel mount point. Do not publish credentials or include them in GitHub issues. If the app gives no detailed server error, contact Caster.fm support with the non-secret host, port, mount point, app name/version, Android version, and exact generic error text. Never send the password.
