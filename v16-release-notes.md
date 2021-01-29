# WIP
# New features at a glance

* [New Queuing System](#new-queueing-system)
* [Global Hotkey Support via MIDI controllers](#global-hotkey-support-via-midi-controllers)
* [Screen Sharing Updates](#screen-sharing-updates)
* [UI/UX updates](#ui-ux)
* [Optimizations](#optimizations)
* [New parameters](#new-parameters)

## New Queuing System
Made a feature for Queuing up users in a green room. Makes the process easy and relatively more secure than how I see others currently doing it. 

Activate it by adding &queue to the URL for both the director and the guests. 

Such as, 
https://obs.ninja?director=xxxx&queue  and   https://obs.ninja/?room=xxxx&queue 

There will be a new button added to the director's view, which when pressed, loads a guest into the director's room. The guest will be able to see the director and only the director then. The director can add more guests this way, kicking out those they don't want, and continue to cycle thru the queue of guests as they join the room. The director can then Transfer the guest(s) to another room, and when transferred, the guests are no longer considered in 'a queue' and will be able to see everyone in that new room, and vice versa.

## Global Hotkey Support via MIDI controllers

Added Global hotkey support via MIDI input. This is an experimental first draft of the hotkey specification and will see continued development and tweaking.

You can enable the midi hotkey support by adding &midi to the URL. For different key layouts, you can pass 1 or 2 or 3 (etc) as a value to the &midi parameter. 

For reference at this time, available sets are:

### midi=1

| Midi message 	| Function
|--------------	|----------	
| Note G3 	| Toggle Chat	
| Note A3       | Toggle Mute        	
| Note B3       | Toggle Video Output      	
| Note C4       | Toggle Screen Share      	
| Note D4       | Hang up      	
| Note E4       | Raise Hand Toggle      	
| Note F4       | Record Local Video Toggle      	
| Note G4       | Enable the Director’s audio [director only]      	
| Note A4       | Stop the Director’s Audio [director only]      	


### midi=2

| Midi message 	| Function
|--------------	|----------	
| Note G1 	| Toggle Chat	
| Note A1       | Toggle Mute        	
| Note B1       | Toggle Video Output      	
| Note C2       | Toggle Screen Share      	
| Note D2       | Hang up      	
| Note E2       | Raise Hand Toggle      	
| Note F2       | Record Local Video Toggle      	
| Note G2       | Enable the Director’s audio [director only]      	
| Note A2       | Stop the Director’s Audio [director only]    

### midi=3

| Midi message 	| Function
|--------------	|----------	
| Note C1 + Velocity 0 	| Toggle Chat	
| Note C1 + Velocity 1  | Toggle Mute        	
| Note C1 + Velocity 2  | Toggle Video Output      	
| Note C1 + Velocity 3  | Toggle Screen Share      	
| Note C1 + Velocity 4  | Hang up      	
| Note C1 + Velocity 5  | Raise Hand Toggle      	
| Note C1 + Velocity 6  | Record Local Video Toggle      	
| Note C1 + Velocity 7  | Enable the Director’s audio [director only]      	
| Note C1 + Velocity 8  | Stop the Director’s Audio [director only]   

### midi=4, control change-based

| Midi message   	| Function
|---------------------	|----------	
| Command = 110	        | with values accepted from 0 to 8 for local toggle options.	
| Command = 110+N       | where N is the guest’s order in the control room.        	

In this case, for hotkeying remote guests as a director:

| Midi message   | Function
|--------------- |----------	
| Value 0        | Opens the Transfer Popup	
| Value 1        | Add/remove from scene        	
| Value 2        | Mute guest in scene	
| Value 3        | Mute guest everyone    
| Value 4        | Hangup the guest
| Value 5        | Toggle Solo Chat with this guest    

All the above hotkey mappings are purely experimental at this time and will change based on user feedback. These mappings should allow a user to use a StreamDeck with OBS.Ninja.


## Transcription

## UI/UX

## Director page

## Other New parameters

## More device data available


