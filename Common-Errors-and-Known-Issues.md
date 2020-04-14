## Grey spinning window
_If you are experiencing this issue and you are using [MacOS](#MacOS), please refer to the MacOS specific section_

If this happens, there could be numerous reasons.
 
## Are you using cellular?
If you are on cellular, my TURN server may be down or overloaded. Ask me to check if you suspect so. Or, if you are an advanced user, setting up your own is ideal. I'm working on a better guide, but I have a basic guide out already. See more information below.

### Are you on IPv6? 
I don't quite support this yet, but I will at some point.

### Are you using an iPhone? 
If the resolution is not supported by both parties, no error will be thrown. Try setting the width/height to something like 640x360.

### Are you within a Condo building or corporate office?
Firewalls may be setup that block traffic of this type. Talk to your network administrator
Other problems? Check test.webrtc.org and see if anything is marked as "RED". You can also try different networks and see if that helps.

In the meantime, obs.ninja/old is up, and will remain up until I can resolve all the issues with the new release.  This may solve your issue temporarily.  So if you have this problem , where you see the fullscreen video, but it is just grey and spinning, then it could be a network issue.

## Browser source doesn’t load when source is a mobile phone or cellular network
This is likely a network firewall issue related to cellular networks. A common solution to this problem is to use a TURN server, which assists in communications of multimedia applications through firewalls.  While a TURN server can sometimes fix this, its implementation is more for advanced users, and it costs money, as well as opens the system up to abuse if made public.  As a result, obs.ninja does not come with one.

However, you can deploy your own TURN server.  A popular one is called Coturn, and it might solve your problems.  Since obs.ninja is open source, it’s easy to download the code, add your TURN server settings, and just host the code on a private website yourself. Perhaps on the same server as your Coturn server.  I’ve included basic instructions on how to deploy a TURN server in the following link:

Host your own TURN server<br/>
[https://github.com/steveseguin/obsninja/blob/master/turnserver.conf](https://github.com/steveseguin/obsninja/blob/master/turnserver.conf)

Google Cloud offers a free small server for life, so it’s possible to do this for free, so long as you keep it all private.

The benefits of a turn server also include Increased security, but the downsides include likely added latency and likely lower video quality. As such, I do not recommend using a TURN server unless it is absolutely needed.

If there is some demand, I can provide more support for TURN, but at present it’s an edge case.

Another option is to bypass the NAT firewall that your OBS computer uses. You can do this in the network's router settings, normally by setting the DMZ to point to the IP address of your computer. This is dangerous, as it exposes you to the internet.

Another option is to run OBS in the cloud on a virtual workstation.

If it is important, you can also ask me and I can give your temporary access to my personal TURN server. We can debug any issues and get you setup with your own personal and private TURN server for pretty much free.

## Video is pixelated
"Pixelation" (as seen here: https://imgur.com/oKEPOvu) is a difficult issue to troubleshoot as there are several potential upstream configurations which can ultimately lead to high packet loss which is the primary cause. Here are some potential fixes and configurations that may assist in lowering packet loss:

* Change the video codec or video encoder used: h264, VP8, and VP9. Or just try Firefox vs Chrome.  Each codec fails differently when the connection becomes suddenly unstable, but you may prefer the way one fails better over another. Also, each browser does encoding differently.
* You can lower the video bit rate to something conservative. If you are pushing the highest resolution and bitrates possible, sudden impacts to the stream will have bigger effects. Less if more if you want stability and speed.
* You add a "delay" to the stream (this is something I would need to code in), but by having a Larger buffer, the stream is more stable. I haven't ever tried doing this before, but I can do so, and in theory, it should work in some cases.
* You connect via TCP, instead of UDP, which is a more stable connection, but it can cause added latency and delay. This is also something I would need to code in as it currently happens automatically.
* Normally the video should "fix itself" after a moment of so, but if it persists for long is unusual.  It might be possible to have it "fix" itself faster with adding code, but this also might be a browser-related issue.
* Connect over ETHERNET and avoid DSL connections. This lowers the packet loss. Do so for both OBS and the video-connected device.
* Do not watch a 4K netflix video while streaming; it will increase network congestion and can cause packet loss/bufferbloat.
* If you have LOW QUALITY video, or low resolution or low bitrates, that perhaps can be adjusted. Please see below re: bitrates and resolutions

## Video freezes mid-stream
If the stream *freezes* mid-stream (e.g., 15 or 30 minutes) in, that seems to be an issue quite a few people have had. New code has been added in hopes it will reduce how often that happens, but will continue until an auto-reconnecting feature can be implemented.

With the perma-link option, there is a basic auto-reconnect, so maybe that will be enough.

## How do I set up a persistent stream that can be disconnected and reconnected, without generating a new URL. 
* If you connect with the "?permaid=xxxx" URL parameter set, you essentially are telling the system what you want the streamID to be.
* As long as it is not already in use, you can publish to that streamID. If the connection fails and does not reconnect automatically, just refresh the page and it will try to connect again.
* A permaID can be up to around 30-characters in length, so it gives you a way to label the stream for easier reference in OBS later.
* Also there is a hack to create a reusable custom URL. If you open the the Generate Link box and then click on the Invite Link (just above the QR) to open it, you will get a link in the address bar that looks something like this: https://obs.ninja/?permaid=fH6iAk2, you can then manually change the code to something more memorable for you needs, like https://obs.ninja/?permaid=daves_obs_camera_1. Then you can use the custom link to add a camera or screenshare.
* The best part of this is that you can put this custom link in your OBS or OBS Streamlab (the 'streamid' version, aka https://obs.ninja/?streamid=daves_obs_camera_1 and reuse it as many times as you like, providing no one else creates the same link while you are not using it. This is very nice for setting up templates in OBS.

# Platform Specific Issues

## <a name="MacOS"></a>Mac OS
There are currently several known issues with MacOS and obs.ninja.  Some of these issues are beyond the scope and control of obs.ninja and require changes to be made to the Mac operating system itself.  As described below, there are specific work arounds for some issues, and recent developments in the MacOS which are helping to resolve these issues.  

In the interim, a general workaround which provides the most compatibility is to use OBS v23, rather than the most recent release.  The most recent Beta release of StreamLabs OBS seems also to be addressing some of these issues.

### How to capture audio on Mac?
Everything is being done to provide this capability.  However,  this limitation is a function of how MacOS and Chrome cooperate and is mostly out of my control.

As a workaround, I would suggest you install OBS v23 and use an audio loop back plugin to capture the audio recording.  Alternatively, you can try a screen-capture using OBS v23 with the playback happening in Chrome.

You can track progress on this issue here:[https://github.com/obsproject/obs-browser/issues/209](https://github.com/obsproject/obs-browser/issues/209).  The Chrome embedded team needs to push a patch, and until they do, OBS on Mac is broken. StreamLabs Beta for MacOS will also work, but the video will be choppy on most computers, so it's not a great solution. I assume this is due to the lack of hardware acceleration.

## iOS 
iOS users, please upgrade your iOS to v13.4 (from 13.3)
There is a bug in 13.3 that can cause the camera to not load sometimes.

Another issue with iOS is that you need to close ALL OLD browser tabs in iOS Safari that have made use of the camera, including old OBS.ninja tabs.  If not, the camera will not load/appear