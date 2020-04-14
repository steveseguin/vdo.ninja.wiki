## <a name="info"></a>Where can I get more information and support?

**Web service URL:** [https://obs.ninja](https://obs.ninja)<br/>
**Project development URL**: [https://github.com/steveseguin/obsninja](https://github.com/steveseguin/obsninja)<br/>
**developer/maintainer**: [steve@seguin.email](mailto:steve@seguin.email)

_**Community Support**_<br/>
**Discord:** [discord.gg/6RqafB](discord.gg/6RqafB)<br/>
**Reddit:** [reddit.com/r/obsninja](reddit.com/r/obsninja)

## <a name="whatis"></a>What is obs.ninja?
In its’ simplest form, obs.ninja brings video from a smartphone, tablet, laptop or computer, directly into your OBS video stream, over the internet.  

## <a name="howdoes"></a>How does it work?
obs.ninja is currently offered as a free web service, as well as deployable open source codebase.  It relies on the browser based open standard webRTC found in most modern devices to access a devices audio and video, as well as server side technologies to facilitate a ‘handshake’ between the remote device and a local instance of OBS (obsproject.com). 

Essentially, there are two URLs.  An input and an output. The input URL is visited by the remote device, which requests the use of the devices camera/audio/screen capture*.  The resulting output of obs.ninja is a URL which carries the video feed and can be dropped directly into an OBS scene as a browser source. 

## <a name="whywould"></a>Why would you need obs.ninja? (use cases)

* To easily allow your mobile device to be used as a wireless remote camera.
* To pull in other peoples video and audio for podcasting/broadcast (guest appearances)
* To stream your gameplay footage from a gaming computer to your OBS broadcast computer (frees up a lot of resources).
* Bring a friend's game stream into OBS, and do side-by-side gaming together, along with their webcam. 
* To allow you to publish to YouTube with your smartphone even though you don't yet have enough followers to broadcast to Youtube with the YT mobile yet.
* To watch movies with friends, via screen sharing, privately, and with low-enough latency to talk on the phone together while watching it.
* For whatever other reason you might come up with.

## <a name="benefits"></a>Why use obs.ninja over other solutions?
In some cases, the functionality of obs.ninja may overlap with existing solutions. However, in its primary function as an ultra-low latency peer-to-peer video bridge to OBS, it has many benefits and advantages over other methods:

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
* There are no overlays and no windows to crop -- OBS.ninja auto-fills the window an if there is a black border, it becomes a transparent layer.
* Noise, Echo, Auto-gain auto controls are available, and the OBS user can specify what the settings are for their REMOTE guests.
* In group chat there is an "auto-mix" mode, for many guests, designed to for OBS.
* Those in a group-chat can also be split up into individual streams, so the OBS director has control to treat them like different sources in OBS ,switching and mixing as they want.
* Each guest in an OBS Ninja stream can be 1080p, and not 360p or less
* The protocol I'm using is open-source, and my own API is very simple, so in theory you can push even from a security camera directly to obs.ninja. I have a raspberry pi streaming to it also.

## <a name="support"></a>Where can I get support?
The preferred support mechanism is via [Reddit](https://www.reddit.com/r/obsninja), and development issues get tracked on [Github](https://github.com/steveseguin/obsninja), but there is a [Discord](discord.gg/6RqafB) server as well where community members can assist and learn from each other.

## <a name="reportbug"></a>Where can I report a bug?
It is most helpful to report bugs via the official [Github](https://github.com/steveseguin/obsninja).  While we monitor the [Reddit](https://www.reddit.com/r/obsninja) and [Discord](discord.gg/6RqafB) channels, it is easy to miss issues/details which occur in comments and older threads.

## <a name="justobs"></a>Can I use obs.ninja with other broadcast software?
The technologies used in the creation of obs.ninja are application agnostic.  It doesn’t know how the output URL is being used.  To that end, any software that can use a browser based source should be capable of using the output URL provided by obs.ninja.  However, obs.ninja is only officially tested using OBS ([obsproject.com](http://obsproject.com)), and functionality developed to address the needs of that user base.
