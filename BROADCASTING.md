# CICAN LIVE RADIO — Pixel 6 broadcasting setup

This guide keeps the station free while the first live-audio test is prepared.

## 1. Hosting and stream roles

- GitHub Pages serves the CICAN website.
- Caster.fm Free Cloud provides the Icecast streaming server.
- An Android Icecast source app sends microphone audio from the Pixel 6 to Caster.fm.
- Listeners use the public HTTPS listening URL supplied by Caster.fm.

The website and radio server are separate. GitHub Pages cannot accept or relay a live microphone stream.

## 2. Create the free Caster.fm station

1. Open https://cloud.caster.fm/ and register for the Free Cloud plan.
2. In the station control panel, locate the server connection details and the public listener/player URL.
3. Keep the source password and API token private. Never commit them to this repository, send them in chat, or put them in website JavaScript.
4. Confirm the plan's current limits in Caster.fm's plan comparison: https://www.caster.fm/compare/

Current published Free Cloud limits include up to 400 listener slots and up to 96 Kbps. Free Cloud does not include AutoDJ; the stream is live only while a source client is connected.

## 3. Pixel 6 source app

Caster.fm's help centre lists Cool Mic and BroadcastMySelf among Android source clients compatible with its Icecast-based service:
https://www.caster.fm/help/cloud/broadcasting-tutorials/other-broadcast-software/

Cool Mic is open source and available through F-Droid:
https://f-droid.org/packages/cc.echonet.coolmicapp/

Important: the F-Droid listing currently shows an older app release (1.3.0, September 2021). Check compatibility and permissions on the Pixel 6 before relying on it for a public broadcast. Do not install APKs from unofficial download mirrors.

In the source app, enter only the connection values supplied by the Caster.fm dashboard. The exact fields and mount point depend on the station's server configuration; do not guess them. Use the supported codec and bitrate for the Free Cloud plan (no more than 96 Kbps).

## 4. Pixel 6 preparation

- Grant microphone permission to the broadcaster app.
- Use a reliable Wi-Fi connection for the first test.
- Disable Battery Saver during the test and allow the broadcaster app unrestricted battery use if Android offers that setting.
- Enable Do Not Disturb to avoid incoming calls interrupting a broadcast.
- Keep the phone powered and monitor audio levels with headphones.
- Test privately before sharing the public listening link.

A wired headset with a microphone may be used if Android selects it as the input. Bluetooth audio routing can vary; test before going live.

## 5. Connect the public player

After the station is created, obtain the public HTTPS listener URL from Caster.fm. Add that URL to the `STREAM_URL` constant in `index.html`.

Only the public listener URL belongs in the website. Never put source passwords, API tokens, private control-panel links, or credentials in `index.html`.

## 6. Recorded programmes and listener conversations

The first website version reserves space for the programme archive and listener chat. These are not yet connected.

- Publish recordings as individual audio files with title, date, description and permission/rights confirmation.
- Do not use the GitHub repository as an unlimited audio file host.
- Add a chat provider only after reviewing its free-plan limits and privacy settings.
- Guest call-ins require a separate two-way audio service; ordinary radio streaming is one-way.

## 7. Free-plan reality

A free live station can be tested without a monthly subscription, but free tiers have limits. Caster.fm Free Cloud does not provide AutoDJ for unattended 24/7 playback. A phone-based broadcast also depends on the phone, network and source app staying connected.
