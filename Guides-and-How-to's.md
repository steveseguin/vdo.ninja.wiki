# GUIDES & HOW-TO's
* ## [How to turn your mobile phone camera into a webcam with OBS.ninja](#howto_webcam)
* ## [Passing parameters via the URL to achieve your desired stream settings](#urlparameters)


***

## <a name="howto_webcam"></a>How to turn your mobile phone camera into a webcam with OBS.ninja (Quick Guide)

_These instructions are for Windows PC users.  Linux users can utilize the [v4l2loopback plugin](https://github.com/CatxFish/obs-v4l2sink).  Detailed install and usage instructions can be found at [https://github.com/CatxFish/obs-v4l2sink](https://github.com/CatxFish/obs-v4l2sink).There is currently no MacOS version of this plugin._

To use your smartphone as a PC webcam with obs.ninja you'll first need to install and download a plugin for OBS call VirtualCam. 

Download it from here: [https://obsproject.com/forum/resources/obs-virtualcam.539/](https://obsproject.com/forum/resources/obs-virtualcam.539/)
Once installed, this is how you turn it on:

**How To Use:**

    1. Selecting Tools -> VirtualCam
    2. Press start button and close dialogue
    3. Open your 3rd party program and choose "OBS-Camera" as a Video input

**Use Cases:**

OBS VirtualCam is fully compatible with OBS.ninja and is useful for connecting MULTIPLE different OBS mixers together remotely, so you can take turn producing a show. You can also use it to turn your smartphone into webcam. You can also share your "live show" with a small group of friends, perhaps those who are also in the show with you, so everyone has a real-time view of the show that is going on.

_**Notes:**_

It's not compatible with MacOS, but there are alternatives for mac users out there. I just haven't been able to figure them out yet. (I'm not a mac user really).

Sometimes you may need to stop/restart the VirtualCam if it starts crashing your computer.
If you see nothing but "GREY", then you need to start it before using it. See "How to use". If you see just black, its probably because you haven't put anything into OBS yet.


***

## <a name="urlparameters"></a> Passing parameters via the URL to achieve your desired stream settings

Customizing the stream to be used by OBS can be directly achieved by passing parameters appended onto the URL provided by OBS.Ninja. 

For example, https://obs.ninja/?view=xxxxxxx, could be amended to https://obs.ninja/?view=xxxxxxx&bitrate=500 to limit the bitrate to 500kbps.

Multiple parameters can be appended with the use of the separating charater "&".<br/>
_example: http://obs.ninja/?view=xxxxxxx&bitrate=500&stereo=1_

While this is happening to some degree for every stream created, most of this functionality is based on defaults and is transparent to the casual user, as it is handled by the interface.  The casual user is only exposed to the resulting link which can copied to, or dragged into OBS.  However, advanced users may find it useful to manipulate the URL directly for testing purposes or to achieve specific complex results.  

OBS.Ninja is a tool that can be seen as a mediator, negotiating a connection between a remote device and the host device (where OBS resides) which will ultimately use the resulting link.  Each side of the equation plays a role in determining the qualities of the stream, so likewise each side has its own set of parameters available to it.  The following guide details the options, syntax, values, and general use of available and planned parameters, organized into two section based on the relevant side of the equation.

### _**The url parameters 'streamid' and 'permid' have been deprecated in favour of the the terms 'view' and 'push'.**_  'streamid=' is now ''view=', and 'permid=' is now 'push='.  For the time being, both versions will continue to work.  Legacy terms may be phased out in future releases.

**Camera or Screen-share options:**
_These options are what you'd add to the URL if pushing a stream, such as to the end of an iPhone invite URL._

**&view={value1,value2,value3}** <br/>
"streamid" is a deprecated alias of "view=" and may be phased out in future releases.

* optional if you are publishing a stream
* if the 'view=' parameter is not added, the default behaviour will occur
* if the 'view=' parameter is provided, it will try to play any stream listed
* If the 'view=' parameter is provided, but no values are provided, no streams will play.
* This is useful is you wish to publish a video into a group chat room, but do not wish to load the videos from any of the participants. This is a way to reduce CPU and bandwidth load for everyone in the room.

**&push={value}** <br/>
"permid=" is a deprecated alias of "push=" and may be phased out in future releases.

* If set, the stream ID that you are publishing with will be the defined value.
* If the stream ID is already in active use, things will not work.
* If the parameter is not provided, a randomly generated stream ID will be used instead.
* This is a useful parameter if you wish to reuse an invite link or if you refresh the page often.

**&noaudio&novideo** <br/>
_prevents guest room member from seeing or hearing other member's audio or video feeds. Useful for audio-only group chats when network or CPU performance is proving to be limited

**&noaudio** <br/>
_delivers a video only stream_

**&novideo** <br>
_delivers an audio only stream_

**&secure=true** <br/>
Adds additional security by disconnecting communication with the handshake server and providing verbose feedback.

example usage: _https://obs.ninja/alpha/?push=xxxxxxx&secure=true_

* It is currently deployed only on the /alpha version of OBS.Ninja, but it should be available on beta or production shortly.
* The enhanced security parameter will auto-disconnects you from the handshake-server after the first peer connection is established (Publishers only are disconnected; not viewers). In effect, this makes it impossible for the server to request future handshakes from you, and hence no more future peer connections.
* The feature also makes the connection activity verbose, letting you know when someone starts watching your stream and when that viewer disconnects.
* The security mode also limits the max number of viewers to just one viewer, and if they do disconnect, they cannot reconnect. No one can actually; you will have to re-setup via a page refresh to let someone try connecting again.
* Until a password based system can be implemented, this solution should be sufficient for those concerned about security. While the system is pretty secure already, enhanced security should prevent someone from destroying a live stream due to accidentally screen sharing the streamID to the public.

* The technical benefits of this include:
  * The handshake server has no way of talking to the publisher after the stream starts. Fully decentralized once initialized.
  * The publisher cannot be spammed by "Watch Stream" requests if the invite link gets shared accidentally
  * The publisher can clearly see when someone has joined and when someone has disconnected
  * Increased security and privacy, with just some minor added inconveniences.

**&height={value}** <br/>
_Sets the maximum height of the video allowed_

* This assumes if in landscape aspect ratio
* Actual height may be less based on network quality
* If the camera cannot support the height, it will fail.
* Limiting the height can force the camera to use higher frame rates
* Limiting the height can reduce the CPU load

**&width={value}** <br/>
_Sets the maximum width of the video allowed_

_This assumes if in landscape aspect ratio_
_Actual width may be less based on network quality_
_If the camera cannot support the width, it will fail._
_Limiting the width can force the camera to use higher frame rates_
_Limiting the width can reduce the CPU load_

**&framerate={frame rate}** <br/>
_Sets the maximum frame rate of the video_

* Actual frame rate could be less
* If the camera cannot support this frame rate, it will fail
* Limiting the frame rate can reduce the CPU load
* Limiting the frame rate can make the video look less jittery
* Limiting the frame rate can reduce bandwidth

**&stereo={0,1,2,3}** <br/>
_Sets the audio mode to stereo_

* **0** disables stereo,
* **1** enables it for both push and view (if used on both links),
* **2** enables it just for viewing requests and not publishing requests.
* **3** enables it for just publishing requests and not viewing requests.
* If stereo is enabled, just by passing a 1 to it, it disables all audio enhancements and effects.
* Turns off audio normalization (default it is on)
* Turns off cancellation (default it is on)
* Turns off cancellation (default it is on)
* Enables the option for higher audio quality (up to 256kbps)
* Stereo audio capture is "allowed", but not enabled
* Stereo cannot be enabled if echo-cancellation is turned on
* The viewer of the video needs to also turn on Stereo to enable it

**&ln={language code}** <br/>
_Sets the language specific interface_

* Languages currently available are <br/>
** English (default) = en <br/>
** Russian = ru <br/>
** French = fr <br/>

## Viewer's (OBS Link) options
_These options are what you'd add to the URL if pulling or viewing a stream, such as on the end of the links you are adding to an OBS Browser Source._

**&codec={vp8 or vp9 or h264}** <br/>
_Sets the codec to encode the video_

* vp8 is the default
* h264 may offer hardware encoding for better battery life on mobile devices
* vp9 is the most advanced codec, but also the most CPU-intensive to use.
* Changing codecs can help debug performance or video issues.

**&bitrate={bitrate in kbps}** <br/>
_Sets the "maximum allowed" bitrate in kbps_

* &videobitrate= is an alias and can be used interchangeably.
* value is an integer reflecting kilobits per second
* Default is around 2400 (or around 100 if in a chat room)
* maximum is around 40000
* minimum is round 50
* Lower bitrates can reduce CPU load and bandwidth issues

**&audiobitrate={bitrate in kbps}** <br/>
_Manually sets the audio bitrate in kbps_

* default is 256kbs.

**&quality={0,1,2}** <br/>
_a single easy value that is less strict than resolution and bitrates_

* **0** is about 1080p.
* **1** is about 720p.
* **2** is about 360p.

**&buffer={video and audio buffer in milliseconds}** <br/>
_Sets the video buffer_

* &buffer=0 will force the audio to be in sync with the video
* This will only work if playing the video in Chrome
* OBS will support the buffer command in the future, but current does not
* Adding a buffer will add a time delay to the video
* Adding a buffer can help reduce video problems, such as frame jitter

**&scale={percent value}** <br/>
_Scales the video resolution of the inbound video_

* Intended for use by the viewer of inbound video
* Example: If the video inbound has a resolution of 1920x1080, a &scale=50 would limit it to 960x540 instead. The nice thing about this is that it doesn't matter which resolution their camera supports; the scale is software based and doesn't care about resolutions or aspect ratios. This can help a viewer reduce frame stuttering, cpu load, and improve frame rates, without having to have the guest rejoin the stream.

**&mirror** <br/>
_Flips the video so it is the mirror reflection_

**&obsoff** <br/>
_Disables tally lights for everyone

* "tally lights" are added to the Solo-link video sender pages. This is based on whether OBS tells OBS.Ninja if a scene is active or not. Red = visible. Doesn't work until the first scene change, but useful for knowing when you are moved on or off air.  This parameter will turn them off.

**&optimize** <br/>
_bitrate reduced to 600kpbs when not visable/active in OBS.

* set as a viewer parameter
* this is mainly there to help with reducing computer load.
* this does not apply to iPhone users.

**&privacy** <br/>
_Forces the TURN server into use._

* Has the advantage of hiding your IP address from peers.
* In some cases it can greatly improve video quality and reliability.
* Please note that I'd recommend you deploy your own TURN server onto Google's Cloud platform if you intend to make use of this feature. Instructions are [here](https://github.com/steveseguin/obsninja/blob/master/turnserver.conf). The default settings will use my publicly offered servers if &privacy is enabled.

**&turn={username;password;turnserveraddress} or {off}** <br/>
_passes details on related to the TURN server (if in use)_

* &turn=false disables the use of turn server
* Default TURN server address is turn:turn.obs.ninja:443
* There is a TURN server provided by default, provided by Steve for free, for now.
* Using your own TURN server can improve video quality for some users
* About 1 in 10 users need a TURN server to use OBS Ninja
* Using a TURN server can hide your IP address

**&roomid={value}** <br/>
_Sets a room id_

* Useful for the auto-mixing videos in OBS

**&scene={value}** <br/>
_Sets a scene, used by 'director'_

* It's like a room, but the director of that scene can control what videos appear and what video gets muted.
* This is generally used for group auto-mixing or solo views the director creates.

**&stereo={0,1,2,3}** <br/>
_Sets the audio mode to stereo_

* **0** disables stereo,
* **1** enables it for both push and view (if used on both links),
* **2** enables it just for viewing requests and not publishing requests.
* **3** enables it for just publishing requests and not viewing requests.
* The publisher needs to have this enabled also to enable stereo
* Enables the option for higher audio quality (up to 256kbps)

**&label={somename}** <br/>
_Sets a label_

* This is not really doing anything right now, but it is designed to provide a name to invites and links generated.
* It might have a use in labelling people who join a video group chat

**&remote={ourpasscode}** <br/>
_allows remote operation of the zoom feature on Android devices_

* Android devices only
* Must be enabled by both the sender and viewer with identical passcodes in order to work.  This is security precaution
* Use the mouse wheel over the video you wish to zoom in or out of
* Remote focus MAY also work as well by holding CTRL (or Command) while using the mouse wheel

## Future options that I intend to add

**&sync** <br/>
_adjust audio/video de-sync_

