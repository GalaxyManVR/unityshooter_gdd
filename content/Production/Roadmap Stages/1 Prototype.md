# Prototype

A plain multiplayer shooter: move, shoot, reload and loot together.

Back to the [[Roadmap]].

# P0: Project setup

**Done when:** The empty VR scene runs on Quest and PC VR

> [!todo]- P0.1 Create the Unity 6.7 LTS project with URP
> - [ ] P0.1a Check free disk space
> - [ ] P0.1b Create the project with the URP template in 6000.7.1f1
> - [ ] P0.1c Confirm the existing .gitignore covers it
> - [ ] P0.1d Open it once with no console errors

> [!todo]- P0.2 Turn on Git LFS for models, textures and sounds, then back it up
> - [ ] P0.2a List the file types that go to LFS
> - [ ] P0.2b Add them to .gitattributes before the first large file
> - [ ] P0.2c Commit and push
> - [ ] P0.2d Clone to a second folder and check that files arrive whole

> [!todo]- P0.3 Set up folders and code assemblies
> - [ ] P0.3a **Designer:** approve the folder and assembly layout
> - [ ] P0.3b Create the folders
> - [ ] P0.3c Create assemblies for logic, visuals, networking and tests

> [!todo]- P0.4 Add OpenXR and the XR Interaction Toolkit
> - [ ] P0.4a Install OpenXR and the XR Interaction Toolkit
> - [ ] P0.4b Turn on the Quest and PC controller profiles
> - [ ] P0.4c Add the standard VR rig to an empty scene
> - [ ] P0.4d Clear the project validation warnings

> [!todo]- P0.5 Set up the Quest and Windows builds
> - [ ] P0.5a Make a Quest build profile
> - [ ] P0.5b Make a Windows VR build profile
> - [ ] P0.5c Set separate quality settings for each
> - [ ] P0.5d Request 120 Hz on Quest
> - [ ] P0.5e Make a one-click build script for both

> [!todo]- P0.6 Install a test build on Quest and on PC VR
> - [ ] P0.6a Turn on developer mode on the Quest
> - [ ] P0.6b Install and open the Quest build
> - [ ] P0.6c Open the Windows build through a PC VR connection

> [!todo]- P0.7 Show the frame rate inside the headset
> - [ ] P0.7a Show frames per second and frame time in view
> - [ ] P0.7b Show the headset's refresh rate
> - [ ] P0.7c Turn the display on and off with a debug button
> - [ ] P0.7d Leave it out of public builds

> [!todo]- P0.8 Check that Photon Fusion 2 opens in this Unity version, so a version problem shows up now
> - [ ] P0.8a Read Photon's current supported Unity versions
> - [ ] P0.8b Import Fusion 2 into a test branch
> - [ ] P0.8c Build it for Quest and Windows
> - [ ] P0.8d **To decide:** a way forward if it fails

# P1: VR player

**Done when:** You can stand, look, turn and use your hands comfortably

> [!todo]- P1.1 Track the head and both hands
> - [ ] P1.1a Follow the headset position and rotation
> - [ ] P1.1b Follow both controllers
> - [ ] P1.1c Handle a controller losing tracking
> - [ ] P1.1d Recenter the view
> - [ ] P1.1e Check for delay or shaking on both headsets

> [!todo]- P1.2 Read every button through one input layer
> - [ ] P1.2a List every action from the controls table
> - [ ] P1.2b Make one input asset with those actions
> - [ ] P1.2c Bind Quest, Steam Frame and PC controllers
> - [ ] P1.2d Turn inputs into C# events that other systems listen to
> - [ ] P1.2e Set stick dead zones
> - [ ] P1.2f Show live inputs on a debug panel

> [!todo]- P1.3 Mirror the layout for left-handed players
> - [ ] P1.3a Name actions by main hand and off hand, not left and right
> - [ ] P1.3b Mirror the sticks and buttons
> - [ ] P1.3c Switch hands without restarting
> - [ ] P1.3d Test every action in both layouts

> [!todo]- P1.4 Hold or toggle grip setting
> - [ ] P1.4a Hold mode: let go to drop
> - [ ] P1.4b Toggle mode: press again to drop
> - [ ] P1.4c Make hold the default
> - [ ] P1.4d Set how far the grip must be pressed
> - [ ] P1.4e Test on each controller type

> [!todo]- P1.5 Snap turning, with an adjustable angle
> - [ ] P1.5a Turn once for each stick push
> - [ ] P1.5b Offer a few turn angles
> - [ ] P1.5c **To decide:** the default angle
> - [ ] P1.5d Turn around the head, not the play area center
> - [ ] P1.5e Stop up and down pushes from causing turns

> [!todo]- P1.6 Smooth turning, with an adjustable speed
> - [ ] P1.6a Turn at a steady speed
> - [ ] P1.6b Make the speed adjustable
> - [ ] P1.6c **To decide:** the default speed
> - [ ] P1.6d Switch between snap and smooth while playing

> [!todo]- P1.7 Vignette while moving, with a strength setting
> - [ ] P1.7a Darken the edges of view while moving
> - [ ] P1.7b Fade it in and out
> - [ ] P1.7c Add a strength setting, including off
> - [ ] P1.7d **To decide:** the default strength
> - [ ] P1.7e Measure its cost on Quest

> [!todo]- P1.8 Height setting and seated play
> - [ ] P1.8a Measure standing height
> - [ ] P1.8b Add a seated mode that raises the view
> - [ ] P1.8c Add manual height adjustment
> - [ ] P1.8d Recalibrate at any time
> - [ ] P1.8e Reach the floor and body slots while seated

> [!todo]- P1.9 Simple placeholder hands and body
> - [ ] P1.9a Show hands at the controllers
> - [ ] P1.9b Open and close the fingers with grip and trigger
> - [ ] P1.9c Add a simple body under the head
> - [ ] P1.9d Turn the body smoothly to follow the head

> [!todo]- P1.10 Save comfort settings between sessions
> - [ ] P1.10a List every comfort setting
> - [ ] P1.10b Save them on the device
> - [ ] P1.10c Load them at startup
> - [ ] P1.10d Reset to defaults
> - [ ] P1.10e Handle a missing or damaged save file
> - [ ] P1.10f Automated test: save, then load

# P2: Movement

**Done when:** Every shared move works, and its values can be changed in Unity

> [!todo]- P2.1 Walk at 4 m/s, in the direction of the head or the hand
> - [ ] P2.1a Build movement on one capsule body
> - [ ] P2.1b Move in the head's direction
> - [ ] P2.1c Add the hand direction option
> - [ ] P2.1d Keep looking up or down from changing the speed
> - [ ] P2.1e **To decide:** how quickly it starts and stops
> - [ ] P2.1f Put the speed in a settings file

> [!todo]- P2.2 Sprint at 6 m/s by clicking the left stick
> - [ ] P2.2a Start sprinting with a stick click
> - [ ] P2.2b **To decide:** what ends a sprint
> - [ ] P2.2c **To decide:** whether sideways and backward sprinting is allowed
> - [ ] P2.2d Blend between walk and sprint speed
> - [ ] P2.2e Tell other systems when a sprint starts and stops

> [!todo]- P2.3 Gravity, slopes and steps
> - [ ] P2.3a Detect the ground
> - [ ] P2.3b Apply gravity and a top falling speed
> - [ ] P2.3c Set the steepest walkable slope
> - [ ] P2.3d Step over small ledges smoothly
> - [ ] P2.3e Stay on the ground when walking downhill

> [!todo]- P2.4 Jump by pushing the right stick up
> - [ ] P2.4a Jump when the stick is pushed up
> - [ ] P2.4b **To decide:** the jump height
> - [ ] P2.4c Jump only from the ground
> - [ ] P2.4d **To decide:** how much control there is in the air
> - [ ] P2.4e Bump into ceilings correctly
> - [ ] P2.4f Land smoothly for comfort

> [!todo]- P2.5 Smooth crouch by pushing it down, and by really ducking
> - [ ] P2.5a Crouch when the stick is pushed down
> - [ ] P2.5b Lower the view at a comfortable speed
> - [ ] P2.5c Crouch by really ducking
> - [ ] P2.5d Shrink the body collision to match
> - [ ] P2.5e Stay crouched under a low ceiling
> - [ ] P2.5f **To decide:** the crouch speed

> [!todo]- P2.6 Slide when crouching out of a sprint
> - [ ] P2.6a Start a slide from a sprint
> - [ ] P2.6b **To decide:** slide distance and speed
> - [ ] P2.6c Slow down over the slide
> - [ ] P2.6d Go faster or slower on slopes
> - [ ] P2.6e Jump or stand up out of it
> - [ ] P2.6f Check comfort

> [!todo]- P2.7 Mantle over ledges by hand
> - [ ] P2.7a Detect a ledge within reach of the hands
> - [ ] P2.7b Grab the ledge
> - [ ] P2.7c Pull the body up and over
> - [ ] P2.7d Check there is room to stand
> - [ ] P2.7e **To decide:** the highest ledge
> - [ ] P2.7f **To decide:** whether it works while holding a gun

> [!todo]- P2.8 Research how other VR games stop players leaning into walls, then choose together
> - [ ] P2.8a List VR games worth comparing
> - [ ] P2.8b Find how each handles heads in walls and leaning
> - [ ] P2.8c Compare fairness, comfort and difficulty to build
> - [ ] P2.8d **To decide:** one from a recommendation

> [!todo]- P2.9 Build the chosen wall handling
> - [ ] P2.9a Detect the head entering a wall
> - [ ] P2.9b Apply the chosen response
> - [ ] P2.9c Stop hands and guns from being used through walls
> - [ ] P2.9d Handle real steps taken in the room
> - [ ] P2.9e Test corners, doors and moving objects

> [!todo]- P2.10 A small test course for every move
> - [ ] P2.10a Add marked distances for speed
> - [ ] P2.10b Add slopes, steps and gaps
> - [ ] P2.10c Add low ceilings and ledges at several heights
> - [ ] P2.10d Add a thin wall and a corner for leaning tests
> - [ ] P2.10e Show speed and jump height

> [!todo]- P2.11 Automated tests for speed, jump height and slide distance
> - [ ] P2.11a Set up the test project
> - [ ] P2.11b Test walk and sprint speed
> - [ ] P2.11c Test jump height
> - [ ] P2.11d Test slide distance
> - [ ] P2.11e Test that crouch stays on under a ceiling

# P3: Networking

**Done when:** Two people on different connections move around together smoothly

> [!todo]- P3.1 Add Photon Fusion 2 and connect to a room
> - [ ] P3.1c Import Fusion 2
> - [ ] P3.1d Connect to a test room
> - [ ] P3.1e Show the connection state and errors

> [!todo]- P3.2 Start a local dedicated server build
> - [ ] P3.2a Make a server build without graphics
> - [ ] P3.2b Start a room from the command line
> - [ ] P3.2c Join it from Quest and PC on the same network
> - [ ] P3.2d Join it from another internet connection

> [!todo]- P3.3 Sync head, hands and body position
> - [ ] P3.3a Make the networked player object
> - [ ] P3.3b Send head and hand positions
> - [ ] P3.3c Send body position and movement state
> - [ ] P3.3d Shrink the data to what is needed
> - [ ] P3.3e Check two players see each other correctly

> [!todo]- P3.4 Predict your own movement, so it feels instant
> - [ ] P3.4a Send inputs to the server
> - [ ] P3.4b Move right away on your own headset
> - [ ] P3.4c Correct mistakes when the server disagrees
> - [ ] P3.4d Hide small corrections from view
> - [ ] P3.4e Never move the camera against the player's head

> [!todo]- P3.5 Smooth out other players' movement
> - [ ] P3.5a Smooth body movement between updates
> - [ ] P3.5b Smooth heads and hands
> - [ ] P3.5c Fill short gaps when data is late
> - [ ] P3.5d Choose how far behind others are shown
> - [ ] P3.5e Handle teleports and respawns without sliding

> [!todo]- P3.6 The server checks movement speed, to stop cheating
> The details are kept private so they can't help cheaters.

> [!todo]- P3.7 Quick Join
> - [ ] P3.7a Find a room with space
> - [ ] P3.7b Create one when none exists
> - [ ] P3.7c Show progress and allow cancel
> - [ ] P3.7d Handle full rooms and failures
> - [ ] P3.7e Only match players on the same game version

> [!todo]- P3.8 Room codes for private rooms
> - [ ] P3.8a Create a private room
> - [ ] P3.8b Make a short code that is easy to read aloud
> - [ ] P3.8c Enter the code in VR
> - [ ] P3.8d Explain wrong codes and full rooms
> - [ ] P3.8e Keep private rooms out of Quick Join

> [!todo]- P3.9 Handle leaving, losing connection and rejoining
> - [ ] P3.9a Remove players who leave
> - [ ] P3.9b **To decide:** how long a seat is held after a disconnect
> - [ ] P3.9c Reconnect to the same seat
> - [ ] P3.9d Restore health and items once those exist
> - [ ] P3.9e Handle a headset taken off or asleep
> - [ ] P3.9f Handle the server stopping

> [!todo]- P3.10 Test with a slow, unreliable connection
> - [ ] P3.10a Simulate delay
> - [ ] P3.10b Simulate lost data
> - [ ] P3.10c Simulate a short full drop
> - [ ] P3.10d Write down when it starts to feel bad
> - [ ] P3.10e Fix the worst problems

> [!todo]- P3.11 Measure 18 simple moving bodies on Quest, then 60
> - [ ] P3.11a Make simple moving test bodies
> - [ ] P3.11b Measure frame time and network use with 18
> - [ ] P3.11c Repeat with 60
> - [ ] P3.11d Run long enough for the headset to warm up
> - [ ] P3.11e Test Quest 3 and 3S if both are available

> [!todo]- P3.12 Write down the results and what they mean for the player count
> - [ ] P3.12a Put the results in a table
> - [ ] P3.12b Find what limits the frame rate
> - [ ] P3.12c Say what must be simplified, and by how much
> - [ ] P3.12d **Designer:** agree on what it means for the player count

# P4: Health and damage

**Done when:** The server decides every hit and death, and everyone sees the same result

> [!todo]- P4.1 100 health and up to 100 armor, stored on the server
> - [ ] P4.1a Store health and armor on the server
> - [ ] P4.1b Set the starting and highest values in a settings file
> - [ ] P4.1c Send changes to players
> - [ ] P4.1d Raise events for visuals and sound
> - [ ] P4.1e Show both on a debug display

> [!todo]- P4.2 Armor takes damage first
> - [ ] P4.2a Take armor before health
> - [ ] P4.2b Carry leftover damage over to health
> - [ ] P4.2c **To decide:** whether headshots treat armor differently
> - [ ] P4.2d Raise an event when armor breaks

> [!todo]- P4.3 Body and head hit areas
> - [ ] P4.3a Add body and head areas
> - [ ] P4.3b Report which area was hit
> - [ ] P4.3c **To decide:** whether arms and legs count as body
> - [ ] P4.3d Follow the player when crouched or sliding
> - [ ] P4.3e Show the areas in a debug view

> [!todo]- P4.4 Death, and dropping your items
> - [ ] P4.4a Decide death on the server
> - [ ] P4.4b Stop input and movement
> - [ ] P4.4c Drop items, once they exist
> - [ ] P4.4d Tell everyone who caused it
> - [ ] P4.4e Show a comfortable death view

> [!todo]- P4.5 Respawn after 3 seconds at a random point
> - [ ] P4.5a Wait 3 seconds
> - [ ] P4.5b Pick a random free spot
> - [ ] P4.5c Reset health and armor
> - [ ] P4.5d Fade the view while moving
> - [ ] P4.5e **To decide:** whether there is short protection after respawning

> [!todo]- P4.6 Fall damage left out until the wingsuit exists
> - [ ] P4.6a Leave a clear place for fall damage in the damage code
> - [ ] P4.6b Note it on the A8 task
> - [ ] P4.6c Check that high drops do nothing for now

> [!todo]- P4.7 Automated tests for damage, armor and death
> - [ ] P4.7a Test damage to armor and health
> - [ ] P4.7b Test leftover damage
> - [ ] P4.7c Test healing limits
> - [ ] P4.7d Test that a dead player can't be hurt again
> - [ ] P4.7e Test that respawning resets everything

# P5: Guns

**Done when:** All four guns are fun to fire and match the balance spreadsheet

> [!todo]- P5.1 Grab, hold, pass and drop a gun, seen the same by everyone
> - [ ] P5.1a Grab with the main hand at a grip point
> - [ ] P5.1b Give the gun one owner on the server
> - [ ] P5.1c Settle two players grabbing it at once
> - [ ] P5.1d Pass it between hands and players
> - [ ] P5.1e Drop it with physics
> - [ ] P5.1f Show it the same for everyone

> [!todo]- P5.2 One settings file per gun, edited in Unity
> - [ ] P5.2a List every value a gun needs
> - [ ] P5.2b Make the settings file type
> - [ ] P5.2c Fill in four files from the spreadsheet
> - [ ] P5.2d **Designer:** accept the starting gun numbers
> - [ ] P5.2e Warn in Unity when a value is missing or wrong

> [!todo]- P5.3 Steady the gun with the second hand
> - [ ] P5.3a Add a second grip point
> - [ ] P5.3b Aim along both hands
> - [ ] P5.3c Blend in and out of the second hand
> - [ ] P5.3d **To decide:** which guns can be fired with one hand
> - [ ] P5.3e Reduce recoil when steadied

> [!todo]- P5.4 Bullets with travel time and drop
> - [ ] P5.4a Move bullets by speed and drop
> - [ ] P5.4b Check the whole path so fast bullets don't skip targets
> - [ ] P5.4c Fire on your own headset without delay
> - [ ] P5.4d Set the longest distance
> - [ ] P5.4e Leave marks where bullets land

> [!todo]- P5.5 The server checks hits fairly for players with slow connections
> - [ ] P5.5a Record where players were a moment ago
> - [ ] P5.5b Check each shot against that moment
> - [ ] P5.5c Limit how far back it can look
> - [ ] P5.5d Check fire rate, ammo and gun position
> - [ ] P5.5e Handle a shot around a corner fairly
> - [ ] P5.5f Test with added delay

> [!todo]- P5.6 Set recoil pattern for each gun
> - [ ] P5.6a Set the pattern as a list of steps
> - [ ] P5.6b Move the gun, never the camera
> - [ ] P5.6c Reset after a pause in firing
> - [ ] P5.6d Draw the pattern on a wall for tuning
> - [ ] P5.6e **Designer:** approve each gun's pattern

> [!todo]- P5.7 Headshot bonus for each gun
> - [ ] P5.7a Add a bonus value for each gun
> - [ ] P5.7b Apply it on the server
> - [ ] P5.7c Check time to kill in the spreadsheet
> - [ ] P5.7d Give headshots their own feedback

> [!todo]- P5.8 Hit sound, vibration and marker
> - [ ] P5.8a Play a sound for body, head and armor hits
> - [ ] P5.8b Vibrate the hand holding the gun
> - [ ] P5.8c Show a marker at the hit point
> - [ ] P5.8d Show only hits confirmed by the server
> - [ ] P5.8e Add settings for each

> [!todo]- P5.9 Pistol
> - [ ] P5.9a Add the model or simple shape
> - [ ] P5.9b Set grip, muzzle and slide points
> - [ ] P5.9c Add firing, one shot for each trigger pull
> - [ ] P5.9d Tune it in the shooting range
> - [ ] P5.9e **Designer:** approve how it feels

> [!todo]- P5.10 Assault rifle
> - [ ] P5.10a Add the model or simple shape
> - [ ] P5.10b Add automatic fire
> - [ ] P5.10c **To decide:** whether it also has single fire
> - [ ] P5.10d Tune recoil with one and two hands
> - [ ] P5.10e **Designer:** approve how it feels

> [!todo]- P5.11 Pump shotgun
> - [ ] P5.11a Add the model or simple shape
> - [ ] P5.11b Fire several pellets at once
> - [ ] P5.11c Add the pump by hand between shots
> - [ ] P5.11d Tune spread and range
> - [ ] P5.11e Test the 1.5 second time to kill
> - [ ] P5.11f **Designer:** approve how it feels

> [!todo]- P5.12 Sniper rifle, with bolt action
> - [ ] P5.12a Add the model or simple shape
> - [ ] P5.12b Work the bolt by hand between shots
> - [ ] P5.12c Tune speed and drop at long range
> - [ ] P5.12d Test the 1.5 second time to kill
> - [ ] P5.12e **Designer:** approve how it feels

> [!todo]- P5.13 Scope that doesn't break 120 fps on Quest
> - [ ] P5.13a Compare ways to draw a scope in VR
> - [ ] P5.13b Measure each on Quest
> - [ ] P5.13c **To decide:** one
> - [ ] P5.13d Only draw it when held to the eye
> - [ ] P5.13e Line up the view with where bullets go

> [!todo]- P5.14 Reuse bullets and effects instead of creating new ones
> - [ ] P5.14a Pool bullets
> - [ ] P5.14b Pool flashes, marks and shells
> - [ ] P5.14c Set a limit for each
> - [ ] P5.14d Check that firing creates no new memory

> [!todo]- P5.15 Automated tests for time to kill
> - [ ] P5.15a Test each gun against its target time
> - [ ] P5.15b Test headshot damage
> - [ ] P5.15c Test falling bullets at set distances
> - [ ] P5.15d Test fire rate limits

# P6: Magazines and reloading

**Done when:** Reloading can be done under pressure, and ammo is never lost or copied

> [!todo]- P6.1 Four ammo types: Light, Medium, Heavy and Shotgun
> - [ ] P6.1a Make a settings file for each type
> - [ ] P6.1b Match types to guns
> - [ ] P6.1c Give each a clear shape and color
> - [ ] P6.1d **To decide:** the starting and carried amounts

> [!todo]- P6.2 Ammo pouch that gives a filled magazine for the held gun
> - [ ] P6.2a Place the pouch on the body
> - [ ] P6.2b Detect a hand reaching in
> - [ ] P6.2c Take ammo and create a filled magazine
> - [ ] P6.2d Give a partly full one when ammo is low
> - [ ] P6.2e Give feedback when it is empty
> - [ ] P6.2f Mirror it for left-handed players

> [!todo]- P6.3 Release the magazine with the off hand's bottom button
> - [ ] P6.3a Read the off hand's bottom button
> - [ ] P6.3b Drop the magazine out of the gun
> - [ ] P6.3c **To decide:** what happens to rounds left inside
> - [ ] P6.3d Keep the round in the chamber
> - [ ] P6.3e Play sound and vibration

> [!todo]- P6.4 Insert a magazine by hand
> - [ ] P6.4a Guide the magazine in when it is close and lined up
> - [ ] P6.4b Reject the wrong type
> - [ ] P6.4c Click it into place with sound and vibration
> - [ ] P6.4d Update the gun's ammo on the server
> - [ ] P6.4e Test fast and clumsy movements

> [!todo]- P6.5 Pistol slide and rifle charging
> - [ ] P6.5a Grab and pull the pistol slide
> - [ ] P6.5b Lock it back when empty
> - [ ] P6.5c Release it by hand
> - [ ] P6.5d Pull the rifle's charging handle
> - [ ] P6.5e Know when charging is needed and when it isn't

> [!todo]- P6.6 Load shotgun shells one at a time
> - [ ] P6.6a Take one shell from the pouch
> - [ ] P6.6b Push it into the gun
> - [ ] P6.6c Allow stopping partway to shoot
> - [ ] P6.6d Pump when the chamber is empty
> - [ ] P6.6e **To decide:** how many shells it holds

> [!todo]- P6.7 Throw a magazine
> - [ ] P6.7a Measure hand speed when letting go
> - [ ] P6.7b Throw with that speed and spin
> - [ ] P6.7c **To decide:** the throw strength
> - [ ] P6.7d Show the same path to everyone
> - [ ] P6.7e Test on a slow connection

> [!todo]- P6.8 Catch a magazine in the air, whoever it belongs to
> - [ ] P6.8a Make a generous catching area
> - [ ] P6.8b Give it to the first valid catch on the server
> - [ ] P6.8c Give its ammo to the catcher
> - [ ] P6.8d **To decide:** what a catcher with the wrong gun gets
> - [ ] P6.8e Handle two players catching at once

> [!todo]- P6.9 Pull a magazine out of another player's gun, where the gun allows it
> - [ ] P6.9a **To decide:** which guns allow it
> - [ ] P6.9b Let another player's hand grab the magazine
> - [ ] P6.9c Follow the friend and enemy chosen rules
> - [ ] P6.9d Tell the gun's owner with sound and vibration
> - [ ] P6.9e Update both players' ammo

> [!todo]- P6.10 A magazine that lands disappears, and its ammo returns to the owner
> - [ ] P6.10a Detect the ground
> - [ ] P6.10b Remove the magazine for everyone
> - [ ] P6.10c Return its ammo to the owner
> - [ ] P6.10d Handle an owner who left or died
> - [ ] P6.10e Handle magazines that fall out of the map

> [!todo]- P6.11 The server keeps count of all ammo
> - [ ] P6.11a Keep one ammo record for each player
> - [ ] P6.11b Check every change on the server
> - [ ] P6.11c Log changes in test builds
> - [ ] P6.11d Compare total ammo before and after each action

> [!todo]- P6.12 Automated tests for throwing, catching and dropping
> - [ ] P6.12a Test throw and catch
> - [ ] P6.12b Test landing
> - [ ] P6.12c Test two catches at once
> - [ ] P6.12d Test disconnecting with a magazine in the air
> - [ ] P6.12e Test that total ammo never changes by mistake

# P7: Items and inventory

**Done when:** Everything can be found, carried, used and dropped

> [!todo]- P7.1 Pick up by hand
> - [ ] P7.1a Highlight the item in reach
> - [ ] P7.1b Grab the closest one
> - [ ] P7.1c Hold each item at a natural angle
> - [ ] P7.1d Drop and throw
> - [ ] P7.1e Sync it for everyone

> [!todo]- P7.2 Pull items in from about 2 meters
> - [ ] P7.2a Point at an item
> - [ ] P7.2b Show that it can be pulled
> - [ ] P7.2c Bring it to the hand on grip
> - [ ] P7.2d Block pulling through walls
> - [ ] P7.2e Tune the 2 meter distance

> [!todo]- P7.3 Settle it on the server when two players grab the same item
> - [ ] P7.3a Ask the server for each pickup
> - [ ] P7.3b Give it to the first request
> - [ ] P7.3c Tell the other player it is gone
> - [ ] P7.3d Hide it from the loser without a flicker
> - [ ] P7.3e Test with delay

> [!todo]- P7.4 Front holster and hip holster
> - [ ] P7.4a Place both holsters on the body
> - [ ] P7.4b Show when a gun can be stored
> - [ ] P7.4c Store and draw guns
> - [ ] P7.4d Accept any gun in either
> - [ ] P7.4e Adjust their position for body size and seated play

> [!todo]- P7.5 Guns let go away from a holster fall to the ground
> - [ ] P7.5a Detect letting go away from a holster
> - [ ] P7.5b Drop the gun with physics
> - [ ] P7.5c Keep its ammo and attachments
> - [ ] P7.5d Remove old dropped guns after a while in the sandbox
> - [ ] P7.5e Stop guns falling through the floor

> [!todo]- P7.6 Backpack reached over the shoulder, with slots
> - [ ] P7.6a Detect reaching over the shoulder
> - [ ] P7.6b Bring the backpack to the front
> - [ ] P7.6c Show slots with items
> - [ ] P7.6d Put in, take out and swap items
> - [ ] P7.6e **To decide:** Keep other players from reaching in, or not?
> - [ ] P7.6f Close it when let go

> [!todo]- P7.7 Bigger backpacks as loot
> - [ ] P7.7a **To decide:** the starting slots and backpack sizes
> - [ ] P7.7b Make a settings file for each size
> - [ ] P7.7c Change size without losing items
> - [ ] P7.7d Handle swapping to a smaller one
> - [ ] P7.7e Show the size on the player's back

> [!todo]- P7.8 Armor pickups in levels
> - [ ] P7.8a **To decide:** the armor levels
> - [ ] P7.8b Make a settings file for each
> - [ ] P7.8c Put armor on by hand
> - [ ] P7.8d Swap armor and keep its remaining strength
> - [ ] P7.8e Show the level on the player's body

> [!todo]- P7.9 Hands-on health injector
> - [ ] P7.9a Hold the injector
> - [ ] P7.9b Press it against the body
> - [ ] P7.9c **To decide:** the healing amount and time
> - [ ] P7.9d Heal on the server
> - [ ] P7.9e Use one from the stack
> - [ ] P7.9f Show and play feedback

> [!todo]- P7.10 Hands-on armor repair
> - [ ] P7.10a Hold the repair item
> - [ ] P7.10b **To decide:** the hand motion
> - [ ] P7.10c **To decide:** the repair amount and time
> - [ ] P7.10d Repair on the server
> - [ ] P7.10e Block it when armor is full

> [!todo]- P7.11 Interrupt healing when it should stop
> - [ ] P7.11a **To decide:** what interrupts healing
> - [ ] P7.11b Stop the effect cleanly
> - [ ] P7.11c **To decide:** whether the item is used up
> - [ ] P7.11d Tell the player it stopped

> [!todo]- P7.12 Everything reachable for seated players
> - [ ] P7.12a Check pouch, holsters and backpack while seated
> - [ ] P7.12b Check floor items
> - [ ] P7.12c Move slots up or closer in seated mode
> - [ ] P7.12d Test left-handed and right-handed

> [!todo]- P7.13 Automated tests for slots and stacking
> - [ ] P7.13a Test adding, removing and swapping
> - [ ] P7.13b Test stack limits
> - [ ] P7.13c Test a full backpack
> - [ ] P7.13d Test dropping everything on death
> - [ ] P7.13e Test that items are never copied

# P8: Attachments

**Done when:** Parts snap on, change the gun, and are seen by everyone

> [!todo]- P8.1 Attachment points on each gun
> - [ ] P8.1a **Designer:** fill in a table of what fits which gun
> - [ ] P8.1b Add named points to each gun
> - [ ] P8.1c Make a settings file for each attachment
> - [ ] P8.1d Check fit on the server

> [!todo]- P8.2 Snap on by hand
> - [ ] P8.2a Show where a held part fits
> - [ ] P8.2b Snap it on when close
> - [ ] P8.2c Add sound and vibration
> - [ ] P8.2d Swap out a part that is already there

> [!todo]- P8.3 Remove with the main hand's top button
> - [ ] P8.3a Hold the main hand's top button near a part
> - [ ] P8.3b Pull it off with the other hand
> - [ ] P8.3c Stop accidental removals
> - [ ] P8.3d Put it in the backpack or drop it

> [!todo]- P8.4 Sights and scopes
> - [ ] P8.4a Add iron sights as the default
> - [ ] P8.4b Add a simple red dot
> - [ ] P8.4c Add a scope using the method from P5.13
> - [ ] P8.4d Line each up with the bullet path

> [!todo]- P8.5 Bigger magazines
> - [ ] P8.5a **To decide:** the sizes
> - [ ] P8.5b Change how much ammo the pouch gives
> - [ ] P8.5c Handle removing it with extra rounds inside
> - [ ] P8.5d Show the bigger model

> [!todo]- P8.6 Grips and stocks
> - [ ] P8.6a **To decide:** what each one improves
> - [ ] P8.6b Apply it to recoil and steadiness
> - [ ] P8.6c Show the change when picked up
> - [ ] P8.6d Test one and two hands

> [!todo]- P8.7 Barrels and suppressors
> - [ ] P8.7a **To decide:** what barrels improve
> - [ ] P8.7b Make suppressors quieter and hide the flash
> - [ ] P8.7c Change bullet speed if chosen
> - [ ] P8.7d Test how far away it can be heard

> [!todo]- P8.8 Keep attachments on a gun that is dropped
> - [ ] P8.8a Store attachments with the gun
> - [ ] P8.8b Show them on the dropped gun
> - [ ] P8.8c Keep them through death and pickup
> - [ ] P8.8d Test with two players

# P9: Full-body IK

**Done when:** The body looks right to yourself and others, and holds 120 fps

> [!todo]- P9.1 Choose the method together, from the research
> - [ ] P9.1a **Designer:** share the IK research
> - [ ] P9.1b Compare Animation Rigging, Final IK and other options
> - [ ] P9.1c Compare cost, speed on Quest and difficulty
> - [ ] P9.1d **To decide:** one, and approve any price

> [!todo]- P9.2 Test it with the designer's model
> - [ ] P9.2a **Designer:** provide a rigged model
> - [ ] P9.2b Check its bones and scale
> - [ ] P9.2c Set up the IK on it
> - [ ] P9.2d Test extreme poses
> - [ ] P9.2e List what the model needs changed

> [!todo]- P9.3 Arms follow the hands and stay natural on guns
> - [ ] P9.3a Reach the hands without stretching
> - [ ] P9.3b Bend elbows naturally
> - [ ] P9.3c Turn the wrists and forearms
> - [ ] P9.3d Place fingers on each gun and item
> - [ ] P9.3e Handle hands farther away than the arms reach

> [!todo]- P9.4 Head and spine follow the headset
> - [ ] P9.4a Follow the head without a stretched neck
> - [ ] P9.4b Bend the spine when leaning
> - [ ] P9.4c Turn the hips after the head
> - [ ] P9.4d Handle looking straight up and down
> - [ ] P9.4e Test really ducking

> [!todo]- P9.5 Legs walk, sprint, crouch and slide
> - [ ] P9.5a Step in time with movement speed
> - [ ] P9.5b Keep feet on slopes and steps
> - [ ] P9.5c Add crouch and slide poses
> - [ ] P9.5d Add jump and landing
> - [ ] P9.5e Step naturally when turning on the spot

> [!todo]- P9.6 Calibrate for player height and arm length
> - [ ] P9.6a Ask the player to stand in a T-pose
> - [ ] P9.6b Measure height and arm length
> - [ ] P9.6c Scale the body
> - [ ] P9.6d Add a way to redo it
> - [ ] P9.6e **Designer:** agree on limits so body size stays fair

> [!todo]- P9.7 Hide your own head from your view
> - [ ] P9.7a Hide the head only from your own view
> - [ ] P9.7b Keep its shadow
> - [ ] P9.7c Keep it for mirrors and spectators
> - [ ] P9.7d Check nothing clips into view

> [!todo]- P9.8 Simplify bodies that are far away
> - [ ] P9.8a Set distances for full, simple and no IK
> - [ ] P9.8b Update distant bodies less often
> - [ ] P9.8c Hide the change between them
> - [ ] P9.8d Measure the savings

> [!todo]- P9.9 Match hit areas to the body
> - [ ] P9.9a Attach hit areas to the bones
> - [ ] P9.9b Keep head size equal for all
> - [ ] P9.9c Compare the server's body with what players see
> - [ ] P9.9d Test shots at crouched, sliding and leaning players

> [!todo]- P9.10 Measure 18 full bodies on Quest
> - [ ] P9.10a Load 18 bodies with guns
> - [ ] P9.10b Measure frame time on Quest 3 and 3S
> - [ ] P9.10c Find the slowest part
> - [ ] P9.10d Improve and measure again
> - [ ] P9.10e Record the results

# P10: Sandbox map

**Done when:** A group can play for 20 minutes without help

> [!todo]- P10.1 Shooting range with marked distances
> - [ ] P10.1a Place targets at set distances
> - [ ] P10.1b Add moving targets
> - [ ] P10.1c Show damage and time to kill
> - [ ] P10.1d Add a recoil wall
> - [ ] P10.1e Put every gun and ammo type within reach

> [!todo]- P10.2 Movement course
> - [ ] P10.2a Reuse the P2.10 test course
> - [ ] P10.2b Add signs for each move
> - [ ] P10.2c Add a timer
> - [ ] P10.2d Tidy it into the sandbox

> [!todo]- P10.3 Small fight area with cover, about 60 by 60 meters
> - [ ] P10.3a **Designer:** approve a sketch
> - [ ] P10.3b Build it from simple shapes at 60 by 60 meters
> - [ ] P10.3c Check cover at standing and crouched height
> - [ ] P10.3d Play it with two people
> - [ ] P10.3e Adjust and play again

> [!todo]- P10.4 Loot tables that restock on a timer
> - [ ] P10.4a Place the tables
> - [ ] P10.4b Set what each one gives
> - [ ] P10.4c **To decide:** the restock time
> - [ ] P10.4d Restock from the server
> - [ ] P10.4e Stop tables piling up items

> [!todo]- P10.5 Safe, spread-out respawn points
> - [ ] P10.5a Place many points
> - [ ] P10.5b Skip points near other players
> - [ ] P10.5c Skip blocked points
> - [ ] P10.5d Check none face a wall

> [!todo]- P10.6 Check the frame rate everywhere on the map
> - [ ] P10.6a Measure in set spots
> - [ ] P10.6b Find the worst view
> - [ ] P10.6c Reduce what is drawn there
> - [ ] P10.6d Bake the lighting
> - [ ] P10.6e Measure again with 18 bodies

# P11: Basic sound

**Done when:** You can tell where a sound comes from with your eyes closed

> [!todo]- P11.1 3D sound setup for VR
> - [ ] P11.1a Choose the 3D sound tool and test it on Quest
> - [ ] P11.1b Set how sound fades with distance
> - [ ] P11.1c Muffle sound behind walls
> - [ ] P11.1d Check direction with eyes closed

> [!todo]- P11.2 Footsteps for each move
> - [ ] P11.2a Play steps in time with movement
> - [ ] P11.2b Vary them by surface
> - [ ] P11.2c Make crouching quieter and sprinting louder
> - [ ] P11.2d **To decide:** how far each can be heard
> - [ ] P11.2e Send them for other players

> [!todo]- P11.3 Gunshots, near and far
> - [ ] P11.3a Add a near sound for each gun
> - [ ] P11.3b Add a distant version
> - [ ] P11.3c Blend between them
> - [ ] P11.3d **To decide:** Delay sound over distance, or not?

> [!todo]- P11.4 Reload and pickup sounds
> - [ ] P11.4a Add a sound for each reload step
> - [ ] P11.4b Add pickup, drop and holster sounds
> - [ ] P11.4c Add healing and armor sounds
> - [ ] P11.4d Match sounds with vibration

> [!todo]- P11.5 Limit how many sounds play at once
> - [ ] P11.5a Set the highest number at once
> - [ ] P11.5b Give important sounds priority
> - [ ] P11.5c Reuse sound players
> - [ ] P11.5d Measure the cost with 18 players

# P12: Test bots

**Done when:** One person can fill 18 seats

> [!todo]- P12.1 Bots join as normal players
> - [ ] P12.1a Add a bot as a player on the server
> - [ ] P12.1b Drive it through the same inputs as a person
> - [ ] P12.1c Give it a clear test name
> - [ ] P12.1d Remove it cleanly

> [!todo]- P12.2 Walk around and avoid obstacles
> - [ ] P12.2a Bake walkable areas
> - [ ] P12.2b Pick places to walk to
> - [ ] P12.2c Go around obstacles
> - [ ] P12.2d Get unstuck

> [!todo]- P12.3 Aim, shoot and reload in a simple way
> - [ ] P12.3a Find a visible player
> - [ ] P12.3b Aim with a delay and some error
> - [ ] P12.3c Fire in short bursts
> - [ ] P12.3d Reload without hand motions
> - [ ] P12.3e **To decide:** how well they shoot

> [!todo]- P12.4 Set the number of bots from a menu
> - [ ] P12.4a Add a debug menu
> - [ ] P12.4b Add and remove bots while playing
> - [ ] P12.4c Set their skill
> - [ ] P12.4d Fill all 18 seats and measure

> [!todo]- P12.5 Never allowed in public matches
> - [ ] P12.5a Block them in the server settings
> - [ ] P12.5b Leave the menu out of public builds
> - [ ] P12.5c Automated test: a public room refuses bots

# P13: Prototype playtest

**Done when:** The designer decides the shooter is fun enough to build on

> [!todo]- P13.1 Fix anything that stops a session
> - [ ] P13.1a Play every system once from start to finish
> - [ ] P13.1b List what breaks
> - [ ] P13.1d Repeat until 20 minutes pass without a stop

> [!todo]- P13.2 Play with real people
> - [ ] P13.2a **To decide:** who and when
> - [ ] P13.2b Prepare builds and simple instructions
> - [ ] P13.2c Run the session
> - [ ] P13.2d Watch without helping
> - [ ] P13.2e Test on both Quest and PC VR

> [!todo]- P13.3 Write down what they liked and struggled with
> - [ ] P13.3a Ask each person the same few questions
> - [ ] P13.3b Note where they got stuck
> - [ ] P13.3c Note any motion sickness
> - [ ] P13.3d Rank what to change

> [!todo]- P13.4 Record frame rate and network results
> - [ ] P13.4a Save frame rates for each headset
> - [ ] P13.4b Save delay and data use
> - [ ] P13.4c Compare with the targets

> [!todo]- P13.5 Review the plan for alpha together
> - [ ] P13.5a **Designer:** decide whether the shooter is fun enough
> - [ ] P13.5b Update alpha tasks with what was learned
> - [ ] P13.5c Update the design pages
> - [ ] P13.5d Record the decision
