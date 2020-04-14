The ‘Group Chat’ feature creates a virtual room where multiple devices can direct their video, and where a ‘director’ can manage those multiple sources for ultimate use in OBS either as individual sources or as a singular pre-mixed source containing all selected videos. 

## <a name="howgroup"></a>How does Group Chat work?
Group chat is a work in progress, and features are actively being added/updated.  Currently, this is how it is implemented: 

* Guests have their own link to join the chat room. They will be able to see all of those in the chatroom, including themselves.
* The "director" will be able to view the chat room, without joining it themselves, and they will have controls provided that will let them modify aspects of how the room shows up in their OBS. For example, they will be able to mute certain people so they can't be heard or seen in OBS.
* The director will be provided normal direct links to each of those video streams in the chat room, if they wish to manage stream mixing themselves instead of letting obs.ninja auto-mix it.
* Can Group Chat guests talk to one another?
* Guest devices present in the Group Chat room will see and hear all other present device video/audio streams.

Using OBS Virtualcam (or the Mac equivalent), you can even let your guests view the live stream with sub-100ms of latency. Ideally, they would want to watch it muted though,as otherwise they would hear themselves.

## <a name="howmanygroup"></a>How many people does the Group chat support?
There is no technical limit restricting the number of ‘people’ in a group chat.  The limititation is more a function of video decoding processor power on the host computer and (to a lesser degree) network bandwidth. 

Currently it is designed to accommodate up to 4 people; it might be able to do more, but the weakest link in the group would likely cause it to fail before then.  If you want a group chat that can handle, (lets say 20 people even), it can be done, but no one has asked for it yet.

Instead, it is generally advised for larger groups that you use regular chatting services, like Google hangouts, and send an obs.ninja invite link to each person individually. This way, you can record the individual streams at a high resolution, manage them in OBS as separate tracks, and if they get disconnected they can just re-use the invite link.

_**Note:**_
* If you used OBS VirtualCam, you can broadcast back into the Google Hangouts the OBS video mixed feed, along with your Local Microphone (selected in OBS Ninja). No one will hear themselves and yet they will be able to see you and the show.
* Guests who have joined a room will be able to refresh their browser to re-connect if disconnected, and yet will still maintain the same streamID after reloading. I felt it was important to add this behavior to guests in a room, to make it easier for the director to manage those who have to reconnect for whatever reason.
* Outside of a room, you will need to either use the invite tool or manually add “permaid=” to create similar result.