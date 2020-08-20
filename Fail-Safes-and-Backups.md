Low-latency Live streaming is inherently challenging, and as more remote streams that are added to a live production, the more likely a problem will occur.

OBS.Ninja acknowledges these risks and attempts to mitigate them when possible. Some things OBS.Ninja provides to ensure reliabily:

* If the main website goes down, https://backup.obs.ninja is a backup deployment of OBS.Ninja. It is fully-independent of the main service, so if the main site is down for whatever reason, the backup site should still be up.

* OBS.Ninja does update the application code every few weeks, and with new code comes potentially new bugs and/or feature changes. To mitigate any surprises, past versions of the app remain hosted long after a new release. For example, version 9 can be found at https://obs.ninja/v9, with **the current previous version being listed on the main site**. Most new releases become bug-free within a few days of their release, thanks to prompt user bug reports.

* There are two (2) premium TURN servers, which help support guests that are unable to connect directly via P2P. These are hosted within the US West and US Central regions, but are performant enough to support connections internationally. If one fails, there is a backup. 

* Speedtests and Debug tools are provided, either via the LeftClick+CTRL option or at https://obs.ninja/speedtest .  These can be useful to diagnose problems, such as whether Packet Loss is a culprit to low-quality video, and remotely determining who is at fault.

* There is typically active support on the DISCORD channel https://discord.gg/sk4caKg and limited support via email: steve@seguin.email

* On the main website, currently known issues will be listed, often with links to solutions.

As a side note, most issues are the fault of guests being connected over WiFi, instead of being connected via wired Ethernet. WiFi has horrible packet loss issues, and Packet Loss can kill the quality of live streams. Considering switching to Ethernet if possible, and if using OBS, perhaps consider VP9 as a codec.

Always prep and practice ahead of live-streams, and make sure to have practiced game-plans and backup solutions for every possible outcome. It will reduce stress and ensure a calm and collected response to issues that inevitably happen.