## <a name="greyspin"></a>Grey spinning window
_If you are experiencing this issue and you are using [MacOS](#MacOS), please refer to the MacOS specific section_

If this happens, there could be numerous reasons.
 
### Are you using cellular?
If you are on cellular, my TURN server may be down or overloaded. Ask me to check if you suspect so. Or, if you are an advanced user, setting up your own is ideal. I'm working on a better guide, but I have a basic guide out already. See more information below.

### Are you on IPv6? 
I don't quite support this yet, but I will at some point.

### Are you using an iPhone? 
If the resolution is not supported by both parties, no error will be thrown. Try setting the width/height to something like 640x360.

### Are you within a condo building or corporate office?
Firewalls may be setup that block traffic of this type. Talk to your network administrator
Other problems? Check test.webrtc.org and see if anything is marked as "RED". You can also try different networks and see if that helps.

In the meantime, obs.ninja/old is up, and will remain up until I can resolve all the issues with the new release.  This may solve your issue temporarily.  So if you have this problem , where you see the fullscreen video, but it is just grey and spinning, then it could be a network issue.

## <a name="browserload"></a>Browser source doesn’t load when source is a mobile phone or cellular network
This is likely a network firewall issue related to cellular networks. A common solution to this problem is to use a TURN server, which assists in communications of multimedia applications through firewalls.  While a TURN server can sometimes fix this, its implementation is more for advanced users, and it costs money, as well as opens the system up to abuse if made public.  As a result, obs.ninja does not come with one.

However, you can deploy your own TURN server.  A popular one is called Coturn, and it might solve your problems.  Since obs.ninja is open source, it’s easy to download the code, add your TURN server settings, and just host the code on a private website yourself. Perhaps on the same server as your Coturn server.  I’ve included basic instructions on how to deploy a TURN server in the following link:

**Host your own TURN server**<br/>
[https://github.com/steveseguin/obsninja/blob/master/turnserver.conf](https://github.com/steveseguin/obsninja/blob/master/turnserver.conf)

Google Cloud offers a free small server for life, so it’s possible to do this for free, so long as you keep it all private.

The benefits of a turn server also include Increased security, but the downsides include likely added latency and likely lower video quality. As such, I do not recommend using a TURN server unless it is absolutely needed.

If there is some demand, I can provide more support for TURN, but at present it’s an edge case.

Another option is to bypass the NAT firewall that your OBS computer uses. You can do this in the network's router settings, normally by setting the DMZ to point to the IP address of your computer. This is dangerous, as it exposes you to the internet.

Another option is to run OBS in the cloud on a virtual workstation.

If it is important, you can also ask me and I can give your temporary access to my personal TURN server. We can debug any issues and get you setup with your own personal and private TURN server for pretty much free.

## <a name="pixelated"></a>Video is pixelated
"Pixelation" (as seen here: https://imgur.com/oKEPOvu) is a difficult issue to troubleshoot as there are several potential upstream configurations which can ultimately lead to high packet loss which is the primary cause. Here are some potential fixes and configurations that may assist in lowering packet loss:

* Change the video codec or video encoder used: h264, VP8, and VP9. Or just try Firefox vs Chrome.  Each codec fails differently when the connection becomes suddenly unstable, but you may prefer the way one fails better over another. Also, each browser does encoding differently.
* You can lower the video bit rate to something conservative. If you are pushing the highest resolution and bitrates possible, sudden impacts to the stream will have bigger effects. Less if more if you want stability and speed.
* You add a "delay" to the stream (this is something I would need to code in), but by having a Larger buffer, the stream is more stable. I haven't ever tried doing this before, but I can do so, and in theory, it should work in some cases.
* You connect via TCP, instead of UDP, which is a more stable connection, but it can cause added latency and delay. This is also something I would need to code in as it currently happens automatically.
* Normally the video should "fix itself" after a moment of so, but if it persists for long is unusual.  It might be possible to have it "fix" itself faster with adding code, but this also might be a browser-related issue.
* Connect over ETHERNET and avoid DSL connections. This lowers the packet loss. Do so for both OBS and the video-connected device.
* Do not watch a 4K netflix video while streaming; it will increase network congestion and can cause packet loss/bufferbloat.
* If you have LOW QUALITY video, or low resolution or low bitrates, that perhaps can be adjusted. Please see below re: [bitrates and resolutions](#bnr)

## <a name="freezes"></a>Video freezes mid-stream
If the stream *freezes* mid-stream (e.g., 15 or 30 minutes) in, that seems to be an issue quite a few people have had. New code has been added in hopes it will reduce how often that happens, but will continue until an auto-reconnecting feature can be implemented.

With the perma-link option, there is a basic auto-reconnect, so maybe that will be enough.

## <a name="down"></a>Is the OBS.ninja server down?
The "O" in OBS.ninja,in the top left (https://imgur.com/Alox9I5), will go red as an indication that the client cannot talk to the OBS.ninja server. It will *NOT* try to reconnect automatically, although that is a coming feature I will add eventually.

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
If you get an Overconstrained error, it typically means the webcam or camera device has settings that are not compatible with obs.ninja code. With every camera being different, and everyone wanting high-quality video, it's a game of whack-a-mole to address each specific instance.  

However, my goal is to be compatible with as many devices as possible.  If you are encountering this error, and would like for it to be addressed, you can help me debug by providing the following information on one the community platforms.

* Does https://obs.ninja/old/ work for your device?
* Does https://obs.ninja/ work?
* Please go to the following website, run it's test, and share the results with me. https://test.webrtc.org/ 
* I'm interested in the detailed camera results as shown like: https://imgur.com/POYazSI You will notice that some resolutions are not supported. (Please select the camera you are having problems with from the menu there before running the test. You can also export the results, vs screen capping, but either works)
* What browser are you using? Mobile, MacOS, or PC? What version?
* What camera, webcam, HDMI capture card, or smartphone are you using? Are there any special frame rates resolution set?
* If a smartphone, what orientation and what camera (Front/Rear)?
* Are you using AUDIO or NO AUDIO device? If not using an audio device, perhaps that is causing an issue.
 
## <a name="bnr"></a>How do I control bitrate/quality?
You will soon be able to adjust the bitrate of the streams; to some extent at least. For those gaming, around 20-mbps on a local area network should be quite possible, or around 1080p30 for gaming.

I'd recommend people still use the defaults still for gaming, which is set to 720p.
The bitrate controls will be accessible initially by means of a URL parameter, along with width/height. Something like https://obs.ninja/beta/?streamid=yyyyy&bitrate=10000 will let the viewer request different bitrates. Obviously, if you try to force it to go higher than your connection can handle, you'll just see a loss of frame rate or corrupted video.

## <a name="persistent"></a>How do I set up a persistent stream that can be disconnected and reconnected, without generating a new URL?

* If you connect with the "?permaid=xxxx" URL parameter set, you essentially are telling the system what you want the streamID to be.
* As long as it is not already in use, you can publish to that streamID. If the connection fails and does not reconnect automatically, just refresh the page and it will try to connect again.
* A permaID can be up to around 30-characters in length, so it gives you a way to label the stream for easier reference in OBS later.
* Also there is a hack to create a reusable custom URL. If you open the the Generate Link box and then click on the Invite Link (just above the QR) to open it, you will get a link in the address bar that looks something like this: https://obs.ninja/?permaid=fH6iAk2, you can then manually change the code to something more memorable for you needs, like https://obs.ninja/?permaid=daves_obs_camera_1. Then you can use the custom link to add a camera or screenshare.
* The best part of this is that you can put this custom link in your OBS or OBS Streamlab (the 'streamid' version, aka https://obs.ninja/?streamid=daves_obs_camera_1 and reuse it as many times as you like, providing no one else creates the same link while you are not using it. This is very nice for setting up templates in OBS.

# <a name="platform"></a>Platform Specific Issues

## <a name="MacOS"></a>Mac OS
There are currently several known issues with MacOS and obs.ninja.  Some of these issues are beyond the scope and control of obs.ninja and require changes to be made to the Mac operating system itself.  As described below, there are specific work arounds for some issues, and recent developments in the MacOS which are helping to resolve these issues.  

In the interim, a general workaround which provides the most compatibility is to use OBS v23, rather than the most recent release.  The most recent Beta release of StreamLabs OBS seems also to be addressing some of these issues.

### <a name="macaudio"></a>How to capture audio on Mac?
Everything is being done to provide this capability.  However,  this limitation is a function of how MacOS and Chrome cooperate and is mostly out of my control.

As a workaround, I would suggest you install OBS v23 and use an audio loop back plugin to capture the audio recording.  Alternatively, you can try a screen-capture using OBS v23 with the playback happening in Chrome.

You can track progress on this issue here:[https://github.com/obsproject/obs-browser/issues/209](https://github.com/obsproject/obs-browser/issues/209).  The Chrome embedded team needs to push a patch, and until they do, OBS on Mac is broken. StreamLabs Beta for MacOS will also work, but the video will be choppy on most computers, so it's not a great solution. I assume this is due to the lack of hardware acceleration.

## <a name="ios"></a>iOS 
iOS users, please upgrade your iOS to v13.4 (from 13.3)
There is a bug in 13.3 that can cause the camera to not load sometimes.

Another issue with iOS is that you need to close ALL OLD browser tabs in iOS Safari that have made use of the camera, including old OBS.ninja tabs.  If not, the camera will not load/appear

## <a name="firefox"></a>Firefox
Firefox is not fully supported yet, though is functional intermittendly.  It is recommend that you use:

* Chrome on PC
* Chrome on Android (maybe Opera if issues arise with Chrome)
* Chrome on MacOS
* Safari on iOS

OBS uses Chrome (CEF), so there should be fewest issues if you stick to using Chrome.
Firefox will be supported when I have time, but it remains a low-priority considering the more critical issues that exist.
