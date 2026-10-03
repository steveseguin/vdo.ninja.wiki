# VDO.Ninja FAQ

**The official documentation is [docs.vdo.ninja](https://docs.vdo.ninja/).** Start there for current guides, settings, and troubleshooting. For community support, use **[discord.vdo.ninja](https://discord.vdo.ninja)**.

VDO.Ninja was formerly called OBS.Ninja. This page now provides a short introduction and routes older FAQ links to the maintained documentation. Other legacy wiki guides are marked as archives.

# <a name="general"></a>General

## <a name="info"></a>Project Information and Support Links

- **Use VDO.Ninja:** [vdo.ninja](https://vdo.ninja/)
- **Official documentation:** [docs.vdo.ninja](https://docs.vdo.ninja/)
- **Source code:** [steveseguin/vdo.ninja](https://github.com/steveseguin/vdo.ninja)
- **Developer:** [steve@seguin.email](mailto:steve@seguin.email)
- **Support the project:** [Sponsorship and donations](https://docs.vdo.ninja/sponsor)

### Community Support

- **Discord:** [discord.vdo.ninja](https://discord.vdo.ninja)
- **Reddit:** [r/vdoninja](https://www.reddit.com/r/vdoninja/)

<a name="what-is-obsninja"></a>

## <a name="whatis"></a>What is VDO.Ninja?

VDO.Ninja brings live video and audio from remote guests, phones, webcams, and screen shares into OBS Studio, a browser, or other compatible production software. The basic browser workflow is free and requires no account or guest installation. See [the introduction](https://docs.vdo.ninja/).

## <a name="howdoes"></a>How does it work?

VDO.Ninja uses WebRTC. A signaling service helps participants connect; media normally travels directly between peers, with an encrypted TURN relay path available when a direct connection cannot be established. Optional server-based workflows have different routing requirements.

For a first stream:

1. Open [VDO.Ninja](https://vdo.ninja/) on the sending device.
2. Choose **Add your Camera to OBS** or **Share your Screen**, grant permissions, and start publishing.
3. Copy the generated **view link** into an OBS **Browser Source**, or open it on the receiving device.

Keep the sending page open. See the [getting-started guide](https://docs.vdo.ninja/getting-started) for the complete walkthrough.

<a name="why-would-you-need-obsninja-use-cases"></a>

## <a name="whywould"></a>Why would you need VDO.Ninja? (use cases)

Common uses include remote interviews, phone cameras, guest feeds for live production, screen sharing, audio links, and program returns. Browse the [workflow guides](https://docs.vdo.ninja/guides) for examples.

<a name="why-use-obsninja-over-other-solutions"></a>

## <a name="benefits"></a>Why use VDO.Ninja over other solutions?

VDO.Ninja offers individual guest feeds, reusable links, a director control room, and configurable video/audio settings. Its code is available for customization and self-hosting. Latency, resolution, and room capacity depend on the devices, network, and workflow; there is no single guaranteed performance figure.

## <a name="support"></a>Where can I get support?

**Join [Discord at discord.vdo.ninja](https://discord.vdo.ninja)** for community help, or post in [r/vdoninja](https://www.reddit.com/r/vdoninja/). The **[official documentation](https://docs.vdo.ninja/)** is the first stop for setup instructions, URL parameters, and troubleshooting.

When asking for help, include your OS, browser/app and OBS versions, what you expected, and what happened. Remove private room names, passwords, stream IDs, and access tokens from public screenshots or links. For urgent or business inquiries, [email Steve](mailto:steve@seguin.email).

## <a name="reportbug"></a>Where can I report a bug?

Use the [GitHub issue tracker](https://github.com/steveseguin/vdo.ninja/issues). Search existing issues first, then provide reproduction steps, relevant versions, and error text. Mention whether you use the main site, alpha, or a self-hosted version. For setup questions, start with [Discord](https://discord.vdo.ninja).

<a name="can-i-use-obsninja-with-other-broadcast-software"></a>

## <a name="justobs"></a>Can I use VDO.Ninja with other broadcast software?

Yes. Other software with a compatible browser source or capture workflow can receive VDO.Ninja, including vMix. Audio routing and embedded-browser capabilities vary. See [capturing without browser sources](https://docs.vdo.ninja/guides/capturing-without-browser-sources) for alternatives, including Electron Capture.

# <a name="groupchat"></a>Group Chat (aka, a room)

## <a name="howgroup"></a>How does Group Chat work?

Create a room, keep the director link for the operator, and send guest invite links to participants. The director can copy individual solo links or combined scene links into OBS. Guests normally see and hear one another, but room modes can change this. Start with [Rooms](https://docs.vdo.ninja/getting-started/rooms) and [common room questions](https://docs.vdo.ninja/guides/how-does-group-chat-work).

## <a name="howmanygroup"></a>How many people can a room support?

Capacity depends on participants, viewers, device performance, and bandwidth. More peer-to-peer connections mean more upload and encoding/decoding work. For larger shows, reduce unnecessary guest-to-guest video or use a suitable server-assisted workflow. See [large production rooms](https://docs.vdo.ninja/guides/large-production-rooms-with-isolated-guest-feeds); test your actual setup before an event.

# <a name="common"></a>Common Errors and Known Issues

Use the [current troubleshooting index](https://docs.vdo.ninja/common-errors-and-known-issues) and [stats panel guide](https://docs.vdo.ninja/guides/stats-menu). The links below replace the old version-specific advice on this page.

## <a name="greyspin"></a>Grey spinning window

Check that the sender is publishing, that OBS has the **view** link, and that passwords and access settings match. Compare the view link in a current desktop browser and OBS to help locate the failure. See [nothing shows up in OBS](https://docs.vdo.ninja/common-errors-and-known-issues/nothing-shows-up-in-obs-or-it-is-choppy).

### Are you using cellular?

Compare with another network if possible. Signal, congestion, carrier routing, and switching between Wi-Fi and cellular can affect a live connection. See [mobile connection troubleshooting](https://docs.vdo.ninja/common-errors-and-known-issues/works-on-wifi-but-not-on-4g).

### Are you on IPv6?

For a custom TURN deployment, check address-family support and reachability from both ends. A webpage loading does not establish that its media path can connect. See the [TURN setup guide](https://github.com/steveseguin/vdo.ninja/blob/develop/turnserver.md).

### Are you using an iPhone?

See the [iOS section](#ios) and its current device guidance.

### Are you within a condo building or corporate office?

Managed networks may restrict media connections. Ask the administrator to review the [enterprise firewall checklist](https://docs.vdo.ninja/common-errors-and-known-issues/enterprise-firewall-checklist). Use supported network or relay configuration instead of disabling security software or putting your computer in a router DMZ.

## <a name="delayedAudio"></a>Audio is delayed in OBS

Check whether delay appears at the source or only in OBS, and avoid capturing audio twice through monitoring and desktop capture. Where configurable, use a consistent **48 kHz (48,000 Hz)** sample rate. See [audio delay troubleshooting](https://docs.vdo.ninja/common-errors-and-known-issues/audio-is-delayed-in-obs).

## <a name="audioclicking"></a>Audio Clicking / Popping

Check the local microphone signal, sample-rate settings, processing load, and network conditions. See [audio clicking, popping, and distortion](https://docs.vdo.ninja/common-errors-and-known-issues/audio-clicking-popping-distortion).

## <a name="packetloss"></a>Packet Loss

Prefer Ethernet where practical, reduce competing traffic, and leave upload headroom. Raising bitrate can make congestion worse. See the [packet-loss guide](https://docs.vdo.ninja/common-errors-and-known-issues/packet-loss) for diagnosis and options.

## <a name="pixelated"></a>Video is pixelated

Distinguish low resolution from corruption or packet loss. Check capture quality, received bitrate, and receiver load. See [video corruption troubleshooting](https://docs.vdo.ninja/common-errors-and-known-issues/video-is-pixelated) and [quality controls](#bnr).

## <a name="freezes"></a>Video freezes mid-stream

Check the sender preview, heat, power saving, and network changes. Keep mobile publishing active and reduce load where needed. See [freeze troubleshooting](https://docs.vdo.ninja/common-errors-and-known-issues/video-freezes-mid-stream).

<a name="is-the-obsninja-server-down"></a>

## <a name="down"></a>Is the VDO.Ninja server down?

A failed connection alone does not establish a service outage. Check local connectivity and whether other participants are affected. VDO.Ninja has reconnection handling, but recovery depends on the connection state and settings.

An established direct media connection can survive a signaling interruption; new connections or reconnects may be affected. Relay-dependent streams also need their relay. The [backup deployment](https://backup.vdo.ninja/) is available if the main site is unreachable. Coordinate a move with participants and update the relevant links.

<a name="hosted-your-own-turn-server-"></a>

## Hosted your own TURN server?

TURN relays media when peers cannot connect directly. Hosting the frontend alone does not deploy signaling or TURN, remove all external dependencies, or automatically improve quality. See the [TURN guide](https://github.com/steveseguin/vdo.ninja/blob/develop/turnserver.md) and [self-hosting guide](https://github.com/steveseguin/vdo.ninja/blob/develop/install.md).

## <a name="screenshare"></a>Why can’t I screen-share from certain devices?

Capture support depends on the OS, browser, permissions, and capture surface. Native mobile apps offer options that mobile browsers may not provide. See [mobile apps](https://docs.vdo.ninja/steves-helper-apps/native-mobile-app-versions) and [iPhone/iPad screen sharing](https://docs.vdo.ninja/guides/screen-share-your-iphone-ipad).

## <a name="screenshare-audio"></a>Why can't I capture an application's audio when screen-sharing?

Screen sharing does not automatically include audio. Select share-audio when available; tabs, windows, and whole-screen capture have different support. See [application audio capture](https://docs.vdo.ninja/guides/audio) for supported capture and virtual-audio-device workflows.

<a name="i-get-overconstrained-camera-error-when-using-obsninja"></a>

## <a name="overconstrained"></a>I get an "Overconstrained" camera error

The requested settings may not be available on the camera. Remove forced resolution/frame-rate options, try defaults, and close competing camera apps. See [camera constraint troubleshooting](https://docs.vdo.ninja/common-errors-and-known-issues/getting-overconstrained-camera-error).

## <a name="lowframerate"></a>I am experiencing low frame rates

Check lighting, camera capability, processing load, temperature, and network capacity. See [low-frame-rate troubleshooting](https://docs.vdo.ninja/common-errors-and-known-issues/low-frame-rates).

<a name="autoplay-doesnt-work-in-chrome-or-vmix-v77"></a>

## <a name="autoplay-not-working"></a>Autoplay does not work

Browsers may require a click or tap before audio plays. Embedded browsers have their own policies, so test in the actual receiving application. See the [autoplay guide](https://docs.vdo.ninja/common-errors-and-known-issues/autoplay-doesnt-work-in-chrome-or-vmix-v77).

## <a name="bnr"></a>How do I control bitrate/quality?

URL options control capture resolution, frame rate, bitrate, and audio processing. Defaults vary by mode and device; increasing bitrate does not raise the camera capture resolution. Use the [quality guide](https://docs.vdo.ninja/guides/how-do-i-control-bitrate-quality), [defaults by mode](https://docs.vdo.ninja/guides/default-resolution-and-bitrate), and [parameter reference](https://docs.vdo.ninja/advanced-settings).

## <a name="persistent"></a>How do I set up a persistent stream that can be disconnected and reconnected, without generating a new URL?

Reuse a publisher link with `?push=YOUR_UNIQUE_STREAM_ID` and its matching viewer link with `?view=YOUR_UNIQUE_STREAM_ID`. Choose your own hard-to-guess ID, use a different ID per publisher, and preserve matching passwords and access settings. See [permanent links](https://docs.vdo.ninja/guides/how-to-get-permanent-links) for guest invites and scene workflows.

<a name="there-are-black-borders-around-the-video-in-obs"></a>

## <a name="blackborder"></a>There are black borders around the video in OBS.

Match Browser Source dimensions to the intended aspect ratio, then check OBS transforms, crop settings, and custom CSS. A transparent webpage background cannot remove borders embedded in the video itself.

# <a name="platform"></a>Platform Specific Issues

Browser, OS, and app capabilities change. Use the [current platform notes](https://docs.vdo.ninja/platform-specific-issues) and test the actual devices intended for your production.

## <a name="Android"></a>Android

Camera selection, external audio, heat, and background restrictions depend on the device and software. See [Android notes](https://docs.vdo.ninja/platform-specific-issues/android) and [native mobile apps](https://docs.vdo.ninja/steves-helper-apps/native-mobile-app-versions).

## <a name="MacOS"></a>Mac OS

Current OBS Studio supports Browser Sources on macOS. Check camera, microphone, and screen-capture permissions for the application doing the capture. See [macOS notes](https://docs.vdo.ninja/platform-specific-issues/macos).

### <a name="macaudio"></a>How to capture audio on Mac?

Receiving a VDO.Ninja Browser Source in OBS and sending another application's audio into VDO.Ninja are different tasks. Check OBS audio controls for the former; see the [audio capture guide](https://docs.vdo.ninja/guides/audio) for the latter.

### <a name="safari"></a>Safari on macOS

Safari can handle basic workflows, but capture features, codecs, and advanced controls differ between browsers. Consult the [macOS notes](https://docs.vdo.ninja/platform-specific-issues/macos) and compare with another current browser when diagnosing a problem.

## <a name="ios"></a>iOS

The old universal three-viewer and 720p limits are not reliable guidance for current devices. Capabilities depend on hardware, browser engine, codec, and workload. See the [iPhone/iPad notes](https://docs.vdo.ninja/platform-specific-issues/ios) and [native mobile apps](https://docs.vdo.ninja/steves-helper-apps/native-mobile-app-versions) for current capture options.

## <a name="firefox"></a>Firefox

Firefox can handle basic guest workflows, while advanced capture, codec, and quality controls may differ from Chromium. See the [Firefox notes](https://docs.vdo.ninja/platform-specific-issues/untitled-2).

## <a name="privacy"></a>Privacy, Policies, and Data-collection

Treat participant, director, and stream links as sensitive. Direct peer connections can reveal network addresses to other peers. For current details, read the [privacy and security documentation](https://docs.vdo.ninja/help/privacy-and-security-details), [Privacy Policy](https://docs.vdo.ninja/help/privacy-and-security-details/vdo.ninja-privacy-policy), and [Terms of Service](https://docs.vdo.ninja/help/privacy-and-security-details/vdo.ninja-terms-of-service).
