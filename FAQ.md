# <a name="general"></a>General 

## <a name="info"></a>Project Information and Support Links

**web service URL**: [https://OBS.Ninja](https://OBS.Ninja)<br/>
**project development URL**: [https://github.com/steveseguin/obsninja](https://github.com/steveseguin/obsninja)<br/>
**developer/maintainer**: [steve@seguin.email](mailto:steve@seguin.email)<br/>
**donations**: [via GitHub Sponsors](https://github.com/steveseguin/obsninja/wiki/Sponsor-%E2%9D%A4)

###  Community Support

**Discord**: [discord.gg/EksyhGA](https://discord.gg/EksyhGA)<br/>
**Reddit**: [reddit.com/r/obsninja](reddit.com/r/obsninja)

## <a name="whatis"></a>What is OBS.Ninja?
In its simplest form, [OBS.Ninja](https://OBS.Ninja) brings live video from a smartphone, tablet, or remote computer, directly into OBS Studio or other compatible broadcasting software. OBS.Ninja is offered as a free web service, but it's also available as customizable and deployable open-source code. Some have called it the modern Swiss Army knife of audio and video transmission.

## <a name="howdoes"></a>How does it work?
[OBS.Ninja](http://OBS.Ninja) relies heavily on webRTC, a secure peer-to-peer streaming technology that exists in most modern browsers. Most of the OBS.Ninja code runs completely within your browser, although some server-side components are hosted to help facilitate an initial ‘handshake’ between connecting peers. As video data is streamed directly from one peer to the other, server-based solution alternatives simply cannot offer the same low-latency and video quality.

When using the built-in browser plugin of ([OBS Studio](http://obsproject.com)), OBS.Nijna makes it possible for you to bring this low-latency video directly into OBS Studio without any downloads or user accounts. It's possible to start streaming within seconds.

Essentially, there are two URLs. An input and an output. The input URL is visited on the remote device, which obtains the user's permission to use the device's camera and microphone. The resulting output of [OBS.Ninja](https://OBS.Ninja) is another URL, which carries access to the video feed; that URL can be dropped directly into an OBS scene as a browser source element. The video plays automatically once the URL is added to OBS.

## <a name="whywould"></a>Why would you need OBS.Ninja? (use cases)


* To easily allow your mobile device to be used as a wireless remote camera.
* To pull in other peoples video and audio for podcasting/broadcast (guest appearances)
* To stream your gameplay footage from a gaming computer to your OBS broadcast computer (frees up a lot of resources).
* Bring a friend's game stream into OBS, and do side-by-side gaming together, along with their webcam. 
* To allow you to publish to YouTube with your smartphone even though you don't yet have enough followers to broadcast to Youtube with the YT mobile yet.
* To watch movies with friends, via screen sharing, privately, and with low-enough latency to talk on the phone together while watching it.
* For whatever other reason you might come up with.

## <a name="benefits"></a>Why use OBS.Ninja over other solutions?
In some cases, the functionality of [OBS.Ninja](https://OBS.Ninja) may overlap with existing solutions. However, in its primary function as an ultra-low latency peer-to-peer video bridge to OBS, it has many benefits and advantages over other methods:

* 100% free. no downloads; no personal data collection; no sign-in
* Open-sourced, so you can theme it however you want and ensure no personal data is being captured.
* Video data is peer-to-peer, so unlike Skype, your video data does not go thru the NSA's spying servers
* Video can be transferred over a LAN directly, so if using your phone as a webcam, you can crank the bitrates up to 40mbps if you want, and your Internet upload bandwidth won't be affected at all.
* Video does not go thru a server, so there is less latency as there is less distance to travel. I'm talking as low as 40ms, and normally never higher than 500ms.
* There are no downloads -- send the link to a guest and they can run it on any device pretty much, just in a compatible browser. (chrome/safari)
* No plugin needed for OBS -- just drag the selected link into OBS (v25) and it auto generates the Browser Source with the correct resolution.
* QR Code support, for easy ingestion of mobile devices and auto-setup
* Reusable invite links, so OBS Browser sources don't need to be changed once you create on. Just turn your phone on, go to the bookedmark link, and the stream will appear in your OBS.
* Adjustable resolutions and bitrates (1920x1080 @ 30mbps -- or whatever you want to try) I've hit 4K @ 15fps in some testing.
* Browser Source in OBS v25 has its own audio source, so you have better audio routing vs just desktop audio
* The OBS user can mute different audio streams remotely, via a web dashboard in the group chat mode.
* There are no overlays and no windows to crop -- OBS.Ninja auto-fills the window an if there is a black border, it becomes a transparent layer.
* Noise, Echo, Auto-gain auto controls are available, and the OBS user can specify what the settings are for their REMOTE guests.
* In group chat there is an "auto-mix" mode, for many guests, designed to for OBS.
* Those in a group-chat can also be split up into individual streams, so the OBS director has control to treat them like different sources in OBS ,switching and mixing as they want.
* Each guest in an OBS Ninja stream can be 1080p, and not 360p or less
* With little dependence on video servers, at peak usage hours video quality does not suffer.
* The protocol I'm using is open-source, and my own API is very simple, so in theory you can push even from a security camera directly to OBS.Ninja. I have a raspberry pi streaming to it also.

## <a name="support"></a>Where can I get support?
The preferred support mechanism is via [Reddit](https://www.reddit.com/r/obsninja), and development issues get tracked on [Github](https://github.com/steveseguin/obsninja), but there is a [Discord](discord.gg/6RqafB) server as well where community members can assist and learn from each other.

## <a name="reportbug"></a>Where can I report a bug?
It is most helpful to report bugs via the official [Github](https://github.com/steveseguin/obsninja).  While we monitor the [Reddit](https://www.reddit.com/r/obsninja) and [Discord](discord.gg/6RqafB) channels, it is easy to miss issues/details which occur in comments and older threads.

## <a name="justobs"></a>Can I use OBS.Ninja with other broadcast software?
The technologies used in the creation of [OBS.Ninja](https://OBS.Ninja) are application agnostic.  It doesn’t know how the output URL is being used.  To that end, any software that can use a browser based source should be capable of using the output URL provided by OBS.Ninja.  However, [OBS.Ninja](https://OBS.Ninja) is only officially tested using OBS ([obsproject.com](http://obsproject.com)), and functionality developed to address the needs of that user base.

# <a name="groupchat"></a>Group Chat

The ‘Group Chat’ feature creates a virtual room where multiple devices can direct their video, and where a ‘director’ can manage those multiple sources for ultimate use in OBS either as individual sources or as a singular pre-mixed source containing all selected videos. 

## <a name="howgroup"></a>How does Group Chat work?
Group chat is a work in progress, and features are actively being added/updated.  Currently, this is how it is implemented: 

* Guests have their own link to join the chat room. They will be able to see all of those in the chatroom, including themselves.
* The "director" will be able to view the chat room, without joining it themselves, and they will have controls provided that will let them modify aspects of how the room shows up in their OBS. For example, they will be able to mute certain people so they can't be heard or seen in OBS.
* The director will be provided normal direct links to each of those video streams in the chat room, if they wish to manage stream mixing themselves instead of letting OBS.Ninja auto-mix it.
* Can Group Chat guests talk to one another?
* Guest devices present in the Group Chat room will see and hear all other present device video/audio streams.

Using OBS Virtualcam (or the Mac equivalent), you can even let your guests view the live stream with sub-100ms of latency. Ideally, they would want to watch it muted though,as otherwise they would hear themselves.

## <a name="howmanygroup"></a>How many people does the Group chat support?
There is no technical limit restricting the number of ‘people’ in a group chat.  The limitation is more a function of video decoding processor power on the host computer and (to a lesser degree) network bandwidth. 

Currently it is designed to accommodate up to 4 people; it might be able to do more, but the weakest link in the group would likely cause it to fail before then.  If you want a group chat that can handle, (lets say 20 people even), it can be done, but no one has asked for it yet.

Instead, it is generally advised for larger groups that you use regular chatting services, like Google hangouts, and send an [OBS.Ninja](https://OBS.Ninja) invite link to each person individually. This way, you can record the individual streams at a high resolution, manage them in OBS as separate tracks, and if they get disconnected they can just re-use the invite link.

_**Note:**_
* If you used OBS VirtualCam, you can broadcast back into the Google Hangouts the OBS video mixed feed, along with your Local Microphone (selected in OBS Ninja). No one will hear themselves and yet they will be able to see you and the show.
* Guests who have joined a room will be able to refresh their browser to re-connect if disconnected, and yet will still maintain the same 'view=' after reloading. I felt it was important to add this behavior to guests in a room, to make it easier for the director to manage those who have to reconnect for whatever reason.
* Outside of a room, you will need to either use the invite tool or manually add “push=” to create similar result.

# <a name="common"></a>Common Errors and Known Issues

## <a name="greyspin"></a>Grey spinning window
_original issue thread: [Reddit: Grey spinning Window in OBS](https://www.reddit.com/r/OBSNinja/comments/fza9io/grey_spinning_window_in_obs/)_

**_If you are experiencing this issue and you are using [MacOS](#MacOS), please refer to the [MacOS](https://github.com/steveseguin/obsninja/wiki/Common-Errors-and-Known-Issues#MacOS) specific section_**

If this happens, there could be numerous reasons.
 
### Are you using cellular?
If you are on cellular, my TURN server may be down or overloaded. Ask me to check if you suspect so. Or, if you are an advanced user, setting up your own is ideal. I'm working on a better guide, but I have a basic guide out already. See more information below.

### Are you on IPv6? 
I don't quite support this yet, but I will at some point.

### Are you using an iPhone? 

There are numerous issues with iOS devices; see the [iOS help section](https://github.com/steveseguin/obsninja/wiki/FAQ#ios) for more info.

### Are you within a condo building or corporate office?
Firewalls may be setup that block traffic of this type. Talk to your network administrator
Other problems? Check [test.webrtc.org](https://test.webrtc.org/) and see if anything is marked as "RED". You can also try different networks and see if that helps.

In the meantime, [OBS.Ninja/old](https://OBS.Ninja/old) is up, and will remain up until I can resolve all the issues with the new release.  This may solve your issue temporarily.  So if you have this problem , where you see the fullscreen video, but it is just grey and spinning, then it could be a network issue.

## <a name="browserload"></a>Browser source doesn’t load when source is a mobile phone or cellular network
_original issue thread: [Reddit: Report: browser source dont load images from phones](https://www.reddit.com/r/OBSNinja/comments/fyw19c/report_browser_source_dont_load_images_from_phones/)_

This is likely a network firewall issue related to cellular networks. A common solution to this problem is to use a TURN server, which assists in communications of multimedia applications through firewalls.  While a TURN server can sometimes fix this, its implementation is more for advanced users, and it costs money, as well as opens the system up to abuse if made public.  As a result, [OBS.Ninja](https://OBS.Ninja) does not come with one.

However, you can deploy your own TURN server.  A popular one is called Coturn, and it might solve your problems.  Since [OBS.Ninja](https://OBS.Ninja) is open source, it’s easy to download the code, add your TURN server settings, and just host the code on a private website yourself. Perhaps on the same server as your Coturn server.  I’ve included basic instructions on how to deploy a TURN server in the following link:

**Host your own TURN server**<br/>
[https://github.com/steveseguin/obsninja/blob/master/turnserver.conf](https://github.com/steveseguin/obsninja/blob/master/turnserver.conf)

Google Cloud offers a free small server for life, so it’s possible to do this for free, so long as you keep it all private.

The benefits of a turn server also include Increased security, but the downsides include likely added latency and likely lower video quality. As such, I do not recommend using a TURN server unless it is absolutely needed.

If there is some demand, I can provide more support for TURN, but at present it is an edge case.

Another option is to bypass the NAT firewall that your OBS computer uses. You can do this in the network's router settings, normally by setting the DMZ to point to the IP address of your computer. This is dangerous, as it exposes you to the internet.

Another option is to run OBS in the cloud on a virtual workstation.

If it is important, you can also ask me and I can give your temporary access to my personal TURN server. We can debug any issues and get you setup with your own personal and private TURN server for pretty much free.

## <a name="pixelated"></a>Video is pixelated
_original issue thread: [Reddit: Pixelated Video](https://www.reddit.com/r/OBSNinja/comments/fwsro5/pixelated_video/)_

"Pixelation" (as seen here: https://imgur.com/oKEPOvu) is a difficult issue to troubleshoot as there are several potential upstream configurations which can ultimately lead to high packet loss which is the primary cause. Here are some potential fixes and configurations that may assist in lowering packet loss:

* Change the video codec or video encoder used: h264, VP8, and VP9. Or just try Firefox vs Chrome. Each codec fails differently when the connection becomes suddenly unstable, but you may prefer the way one fails better over another. Also, each browser does decoding/encoding differently. VP9 seems to handle packet loss the best within OBS, but it also creates the most CPU load.
* You can lower the video bit-rate to something conservative. If you are pushing the highest resolution and bit-rates possible, sudden impacts to the stream will have bigger effects. Less if more if you want stability and speed.
* You can add a delay buffer to the stream using the "buffer" URL parameter; such as "https://obs.ninja?view=abs&buffer=100".  This only works if using Chrome/Chromium v76 or newer though; OBS v25 currently uses Chromium v75 and so is not yet compatible.
* You connect two peers via TCP, instead of UDP, which will ensure there is no packet loss. This option is for more advanced users and requires a compatible TURN server. 
* You can scale down the video while viewing with "&scale=50" to potentially reduce stutter and reduce the frequency of frame corruption.
* You can add "&privacy" to the view links to improve the connection quality in some rare situations by forcing the TURN server to be used.
* Normally the video should "fix itself" after a moment of so, but if not that is likely a bug in the browser used for decoding. If in OBS you can toggle the visibility of the element to try to trigger a resolution.
* Connect over wired ETHERNET if possible and avoid wireless connections, including WiFi networks. DSL connections are also often quite poor. Do so for both OBS and the video-connected device for optimal results.
* Do not watch a 4K Netflix or Youtube video while streaming; it will increase network congestion and can cause packet loss and buffer-bloat.
* If you have LOW QUALITY video, or low resolution or low bitrates, that perhaps can be adjusted. Please see below re: [bitrates and resolutions](#bnr)
* Using the Electron Capture app or the newest release of Chrome may offer better performance than OBS, which uses a dated version of Chromium.

## <a name="freezes"></a>Video freezes mid-stream
If the stream *freezes* mid-stream (e.g., 15 or 30 minutes) in, that seems to be an issue quite a few people have had. New code has been added in hopes it will reduce how often that happens, but will continue until an auto-reconnecting feature can be implemented.

With the perma-link option, there is a basic auto-reconnect, so maybe that will be enough.

## <a name="down"></a>Is the OBS.Ninja server down?
The "O" in [OBS.Ninja](https://OBS.Ninja),in the top left, will go red as an indication that the client cannot talk to the OBS.Ninja server. It will *NOT* try to reconnect automatically, although that is a coming feature I will add eventually.

If on mobile and you tab away from the site, the server connection may be lost. 

If the O is red, then you will need to REFRESH the page to reconnect. I'll fix this hassle eventually.

However, if the server goes down, the video stream will NOT stop if already start, as the video stream does not go thru the server. If the server goes down it just means that no one new can connect to the stream anymore, but if already connected, you are fine. I may also fix this in the future, but I don't see the urgency for it.

The video stream happens over a direct peer connection. This connection can be pretty unstable as cellular phones are not the most reliable things in the world. If a video stream dies, it is not the server's fault, but a failure of the peers to hold a reliable connection open. 

Auto-reconnecting does depend on the server though.  When connected over a high quality LAN , two devices really shouldn't see their connection fail though, but if it happens often, please let me know.

## <a name="screenshare"></a>Why can’t I screenshare from certain devices?
The Screen sharing feature is highly dependent on the operating system of the device whose screen you are trying to capture.

* Chrome browser used on a PC is most compatible, fully supporting screen sharing with audio.
* Firefox on PC supports screen sharing, but it cannot screen share with audio. 
* Safari on iOS does not yet support it officially, although it does support it with the "technical builds" designed for developers. Until Apple officially supports, there isn't much I can do there easily.
* Android does not support it and it is doubtful that it will in the near future.

In either case, you can use Native mobile apps to solve this problem, but I have not made one yet to do so.  If I do, it won't be anytime soon.

There are existing platform specific solutions solution available which provide this functionality using alternative protocols, (such RTMP), but they come with their own headaches, often with high latency and heavy processing overhead, and are outside the scope of this project.

## <a name="overconstrained"></a>I get “Overconstrained" Camera Error when using OBS.Ninja
If you get an Overconstrained error, it typically means the webcam or camera device has settings that are not compatible with OBS.Ninja code. With every camera being different, and everyone wanting high-quality video, it's a game of whack-a-mole to address each specific instance.  

However, my goal is to be compatible with as many devices as possible.  If you are encountering this error, and would like for it to be addressed, you can help me debug by providing the following information on one the community platforms.

* Does [OBS.Ninja/old](https://OBS.Ninja/old) work for your device?
* Does  work?
* Please go to the following website, run it's test, and share the results with me. https://test.webrtc.org/ 
* I'm interested in the detailed camera results as shown like: [https://imgur.com/POYazSI](https://imgur.com/POYazSI) You will notice that some resolutions are not supported. (Please select the camera you are having problems with from the menu there before running the test. You can also export the results, vs screen capping, but either works)
* What browser are you using? Mobile, MacOS, or PC? What version?
* What camera, webcam, HDMI capture card, or smartphone are you using? Are there any special frame rates resolution set?
* If a smartphone, what orientation and what camera (Front/Rear)?
* Are you using AUDIO or NO AUDIO device? If not using an audio device, perhaps that is causing an issue.

## <a name="lowframerate"></a>I am experiencing low frame rates
_original issue thread: [Reddit: Low Frame Rates](https://www.reddit.com/r/OBSNinja/comments/g0jgqf/low_frame_rates/)_

There are several reasons you may be experiencing low frame rates, including:

* If you are on MacOS using StreamLabs OBS, then the frame rates will be bad because of a bug in StreamLabs for Mac.
* Try switching on "Enable Browser Source Hardware Acceleration" on in Advanced settings of OBS.
* If you are using Cellular / 4G, then the quality of the video may be poor due to the TURN server being in the USA or overloaded.
* If you are using Group Chat and have more than 2 or 3 people in a room than the frame rate may be low due bugs in the Group Chat.
* Lights in your room are too dim
* Resolution is set to high, so selecting a lower resolution might help
* Your Internet may be very slow or unstable.
* The video Codec may be causing issues; H264 vs VP9.

Regardless, putting your own version of the HTML server up will not make it any faster.

To debug what the issue is, determine if it is faster when going from Chrome tab to Chrome tab on the same computer. If not, then it is nothing to do with servers.

If it is fast on your desktop, but slow on with mobile phone, then you can fix it maybe by deploying a TURN server closer to your own location.

If you are using a Mac with StreamLabs, you can try OBS v23 instead, and that should be faster. Sometimes this issue occurs on StreamLabs for Windows even, and I suspect it's a hardware decoder issue. Try on a different computer in this case. https://github.com/obsproject/obs-studio/releases/tag/23.2.1

You can also turn the lights on and lower the resolution of OBS Ninja; 640x360 is a 'fast' resolution.

## <a name="bnr"></a>How do I control bitrate/quality?
You will soon be able to adjust the bitrate of the streams; to some extent at least. For those gaming, around 20-mbps on a local area network should be quite possible, or around 1080p30 for gaming.

I'd recommend people still use the defaults still for gaming, which is set to 720p.
The bitrate controls will be accessible initially by means of a URL parameter, along with width/height. Something like https://OBS.Ninja/beta/?view=yyyyy&bitrate=10000 will let the viewer request different bitrates. Obviously, if you try to force it to go higher than your connection can handle, you'll just see a loss of frame rate or corrupted video.

## <a name="persistent"></a>How do I set up a persistent stream that can be disconnected and reconnected, without generating a new URL?

* If you connect with the "?push=xxxx" URL parameter set, you essentially are telling the system what you want the 'view=' ID to be.
* As long as it is not already in use, you can publish to that 'view=' ID. If the connection fails and does not reconnect automatically, just refresh the page and it will try to connect again.
* A 'push=' ID can be up to around 30-characters in length, so it gives you a way to label the stream for easier reference in OBS later.
* Also there is a hack to create a reusable custom URL. If you open the the Generate Link box and then click on the Invite Link (just above the QR) to open it, you will get a link in the address bar that looks something like this: https://OBS.Ninja/?push=fH6iAk2, you can then manually change the code to something more memorable for you needs, like https://OBS.Ninja/?push=daves_obs_camera_1. Then you can use the custom link to add a camera or screenshare.
* The best part of this is that you can put this custom link in your OBS or OBS Streamlab (the 'view=' version, aka https://OBS.Ninja/?view=daves_obs_camera_1 and reuse it as many times as you like, providing no one else creates the same link while you are not using it. This is very nice for setting up templates in OBS.

## <a name="blackborder"></a>There are black borders around the video in OBS.<br/>
_original issue thread: [Reddit: Advice on adding to OBS](https://www.reddit.com/r/OBSNinja/comments/g1xyoi/advice_on_adding_to_obs/)_

If a black border appears around the video, check that the custom CSS settings in the browser source has not been modified from the default setting:

_body { background-color: rgba(0, 0, 0, 0); margin: 0px auto; overflow: hidden; }_

If you changed the default CSS settings, then you'll need to change them back to get rid of any background.

Also, ideally the width/height in OBS Browser source should be the same aspect ratio as the video. 1280x720 (not 800x600) This will fit the window to the video.


# <a name="platform"></a>Platform Specific Issues

## <a name="MacOS"></a>Mac OS
There are currently several known issues with using [OBS.Ninja](https://OBS.Ninja) on macOS.  Some of these issues are beyond the scope and control of [OBS.Ninja](https://OBS.Ninja) and require changes to be made to macOS or Chromium (CEF) itself.  As described below, there are specific work arounds for some issues, and recent developments in the MacOS which are helping to resolve these issues.  

In the interim, a possible workaround for *some* macOS users is to use OBS v23, rather than the most recent release. 
https://github.com/obsproject/obs-studio/releases/tag/23.2.1

V23 doesn't support native sound capture though, and crashes on newer macOS versions, but you can see the following comment on how to use it still:

(<a href="https://github.com/steveseguin/electroncapture/issues/21"> How to use OBS v23 on macOS /w OBSN </a>)

For the vast majority of macOS users, I do recommend using the Electron Capture app instead: https://github.com/steveseguin/electroncapture

### <a name="macaudio"></a>How to capture audio on Mac?
Everything is being done to provide this capability.  However,  this limitation is a function of how macOS and Chrome cooperate; it is mostly out of my control at this time.

As a workaround, I would suggest macOS users install and use the provided Window-capturing app for this purpose: https://github.com/steveseguin/electroncapture

You can try to use OBS v23, with an audio loop back plugin to capture the audio recording, but it isn't ideal. 

Regardless, you'll still need virtual audio loopback tools, that turn your audio OUTPUT into an audio INPUT for OBS.  Some options include:

* Blackhole (Free) - https://existential.audio/blackhole/
* iShowYou - https://obsproject.com/forum/resources/os-x-capture-audio-with-ishowu-audio-capture.505/
* Soundflower (old) - https://rogueamoeba.com/freebies/soundflower/
* Loopback (fantastic, but $$) - https://rogueamoeba.com/loopback/ or https://rogueamoeba.com/audiohijack/ (untested)

You can track progress on this OBS for macOS issue here:[https://github.com/obsproject/obs-browser/issues/209](https://github.com/obsproject/obs-browser/issues/209).  The Chrome embedded team needs to push a patch, and until they do, OBS on Mac is broken. StreamLabs Beta for MacOS *may* also work, but the video will be choppy on most computers, so it's not a great solution. I assume this is due to the lack of hardware acceleration.

Another solution is to either run Bootcamp on your Apple device, or use the cloud to host OBS remotely. Here is an example of a pay-by-the-hour cloud server you can rent for a few dollars: https://console.cloud.google.com/marketplace/details/nvidia/nvidia-gaming-windows-server-2019  It works great, but takes some time to setup.  You can also use Paperspace or AWS Workstations as a remote Windows options. You'll want a machine with a dozen or more vCPU cores, or a system with an Nvidia GPU.

## <a name="ios"></a>iOS 
iOS users, please upgrade your iOS to at least v13.4.  (There is a bug in 13.3 that can cause the camera to not load sometimes.)

Another issue with iOS is that you need to close ALL OLD browser tabs in iOS Safari that have made use of the camera, including old [OBS.Ninja](https://OBS.Ninja) tabs.  If not, the camera will not load/appear

Only Safari works on iOS. Chrome or other browsers are NOT supported on iOS as Apple has disabled proper video support for those applications.

iOS users will be able to view other guests in the Group Rooms, but they will not publish video to other guests. This is due to limitation of iOS devices.

iOS users can publish video to a maximum of THREE streams, and those are reserved for the Directors control room and for OBS feeds. Beyond three streams, loaded video streams will cut to black or fail altogether.

iOS versions earlier than iOS 11 have no support at all; older iPad devices as a result are not compatible and likely never will be.

External microphones are supported on iOS, however iOS devices can be very finicky as to whether they work or not. A strong signal from your microphone and a proper connector (3.5mm TRRS and/or a legitimate Lightning adapter with microphone support). It should automatically work if it works; there is no drop down option for "external microphone" that you need to select in OBS.Ninja.

If full-screening a video on iOS devices, sometimes that can cause the outbound video to freeze. 

iOS devices support the H264 video codec primarily, but they can also support VP8 codec. H264 is preferable due to it being hardware accelerated.  VP9 is not supported by iOS devices.

The MAXIMUM output resolution of an iOS devices is 1280x720 (720p).  The max frame-rate is 30-fps.  Any higher than that will result in no video.  This is a limitation of iOS devices themselves.

Video out from an iOS device may initially be choppy; this usually smooths out over the course of seconds to a minute.

iOS devices do not support dynamic bitrates; this means that if you wish to record HQ solo track from the control room of an iOS feed, you will need to set the bitrate manually in the control room rather than via the recording popup option window.

Audio quality from an iOS generally is pretty low quality. Disabling audio enhancements, like echo-cancellation and noise-reduction, can often help improve the clarity.  It is recommended that the user be wearing headphones though to avoid any feedback issues.

AirPods can create clicking or distortion if used as a microphone; please ensure they are fully-charged if you intend to use them in a live production. If they are on low-power, they will create audible problems.

## <a name="firefox"></a>Firefox
Firefox is not fully supported, although we try to maintain basic support for remote guest usage. It is recommend that you use:

* Chrome on PC
* Chrome on Android (maybe Opera if issues arise with Chrome)
* Chrome on MacOS
* Safari on iOS

Firefox can sometimes work when Chrome does not. With some video camera devices, Chrome may fail to load a camera device, while Firefox will work.

OBS uses Chromium (CEF v75 currently), so there should be fewest issues if you stick to using Chrome or another Chromium-based browser. Chromium v75 is quite dated, so OBS will not have support for things like video buffers (ie: &buffer=300), while if using Chrome for playback, you will. Firefox is much the same; it has support for some features, but many features that are offered in Chrome are not yet available in Firefox.

Firefox does not support desktop audio sharing when using screensharing. Chrome does support desktop and tab audio sharing.

Firefox may lack support for some features like remote zoom and detailed debug stats.

Firefox supports up to around 2.5-mbps for 720p video and up to around 6-mbps for 1080p.  It offers little control over video bitrates.

Firefox is not treat Stereo audio in the same way that Chrome does. Results using Stereo and Firefox may vary.