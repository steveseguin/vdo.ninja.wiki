## GUIDES & HOW-TO's
* [How to turn your mobile phone camera into a webcam with OBS.ninja (Quick Guide)](https://github.com/steveseguin/obsninja/wiki/Guides-and-How-to's#howto_webcam")
* [Passing parameters via the URL to achieve your desired stream settings](https://github.com/steveseguin/obsninja/wiki/Advanced-Settings)
* [Add custom backgrounds and live video effects](https://snapcamera.snapchat.com/)
* [How to capture Game or other App audio](https://docs.google.com/document/d/e/2PACX-1vQWAXQ-xHqU6vSdmavXPmnexZKArlA2RBGWrkfShhZeMyXGSZpxPjbRp9kIXk4nLElPE8uWeyxSQy_g/pub)
* [How to make StageTen.tv act like OBS.Ninja](https://docs.google.com/document/d/e/2PACX-1vS3ol8Tpnu4NrqRrGjzzmcOXxocsQ7pWj3Jrb1x_essbmcC5mxRp1QFCY1LUCoVglIgF0tb2UykbFTO/pub)
* [How to Output from OBS into Stage Ten](https://docs.google.com/document/d/e/2PACX-1vSALGzwYiMqRe1aQ61PClxQSDQFDwW2P_bP2ZWVPwn_1NvJuIDu6Xs08BKSEy9fQB1xUQGNBSh2ezKp/pub)
* [How to send the audio/video output of one OBS to another OBS](https://docs.google.com/document/d/e/2PACX-1vSkVuByTr3mre52L69WEAyH_a76WCmZolyzEAHvA6-yz_U5ToxwEp5r1A0jxdhmz93ptUOrNQqcTs0Z/pub)
* [How to use OBS.Ninja to output to Google Hangouts, Zoom, and more](https://docs.google.com/document/d/e/2PACX-1vSDPs--Oxjc7Omu2gPTrMzmZDrduaYs18kMtvB_HAXRaEBPtlGjVgMXMzvOoLMCtldfFtJzHAZVYHXS/pub)
* [Improving your video quality with some better lighting tricks](https://docs.google.com/document/d/e/2PACX-1vTs0So9I7Gx33IKLgxBlMPBTpvhc5JzLi3iFLxSeHEcGRJeSePkzyrStojFN3lEmlVmuPY9MID5DFbJ/pub)
* [Steve's personal top 3 mic recommendations for podcasting](https://docs.google.com/document/d/e/2PACX-1vSNcKW88bFYg2kNl-3ufrvidhp9z139jH7nR7FC9rsaBRwCStvTJtE9rMa8RrzgTBw8WkAqbaN7o4fb/pub)
* [Slightly out of date guide to Troubleshooting Audio](https://docs.google.com/document/d/e/2PACX-1vSoNdCLYCuJylojEdEAkcMO9r5_c-RUBMl7eMl_dUtvc0-xet4KKD9AB7CcZbd7ISMIhIB3MxqOm9LT/pub)
* [How to let the Director of a room talk to the group](https://github.com/steveseguin/obsninja/wiki/Giving-the-Director-of-a-group-room-a-way-to-speak)
* [How to share a Screen AND a webcam at the SAME time](https://github.com/steveseguin/obsninja/wiki/How-to-share-a-Screen-AND-a-webcam-at-the-SAME-time)

***

## <a name="howto_webcam"></a>How to turn your mobile phone camera into a webcam with OBS.ninja (Quick Guide)

 

These instructions are for mainly for Windows PC users. 

* Linux users can utilize the [v4l2loopback plugin](https://github.com/CatxFish/obs-v4l2sink). Detailed install and usage instructions can be found at [https://github.com/CatxFish/obs-v4l2sink](https://github.com/CatxFish/obs-v4l2sink).

* For Apple users, a macOS version is also available, but it remains in beta: https://github.com/johnboiles/obs-mac-virtualcam

* For a video walk thru, please see: https://www.youtube.com/watch?v=6R_sQKxFAhg&t=1s

To use your smartphone as a PC webcam with OBS.Ninja you'll first need to install and download a plugin for OBS called OBS-VirtualCam. 

Download it from here: [https://obsproject.com/forum/resources/obs-virtualcam.539/](https://obsproject.com/forum/resources/obs-virtualcam.539/)
Once installed, this is how you turn it on:

**How To Use:**

    1. Selecting Tools -> VirtualCam
    2. Press start button and close dialogue
    3. Open your 3rd party program and choose "OBS-Camera" as a Video input

**Use Cases:**

OBS VirtualCam is fully compatible with OBS.Ninja and is useful for connecting MULTIPLE different OBS mixers together remotely, so you can take turn producing a show. You can also use it to turn your smartphone into webcam. You can also share your "live show" with a small group of friends, perhaps those who are also in the show with you, so everyone has a real-time view of the show that is going on.

_**Notes:**_

It's not compatible with MacOS, but there are alternatives for mac users out there. I just haven't been able to figure them out yet. (I'm not a mac user really).

Sometimes you may need to stop/restart the VirtualCam if it starts crashing your computer.
If you see nothing but "GREY", then you need to start it before using it. See "How to use". If you see just black, its probably because you haven't put anything into OBS yet.
