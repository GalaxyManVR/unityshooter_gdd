# Alpha

Heroes first, then the battle royale. Every system is in, even if rough.

Back to the [[Roadmap]].

# A1: Squads and voice

**Done when:** Squads of 3 can find, recognize and talk to each other

> [!todo]- A1.1 Form squads of 3
> - [ ] A1.1a Store squads on the server
> - [ ] A1.1b Fill squads automatically
> - [ ] A1.1c Keep friends together
> - [ ] A1.1d Handle players who leave
> - [ ] A1.1e Handle player counts that don't divide by three

> [!todo]- A1.2 Mark teammates so they are easy to recognize
> - [ ] A1.2a **To decide:** the marker style
> - [ ] A1.2b Show names or markers on teammates
> - [ ] A1.2c **To decide:** Show them through walls, or not?
> - [ ] A1.2d Show teammate health
> - [ ] A1.2e Keep it readable at long range

> [!todo]- A1.3 No damage between teammates
> - [ ] A1.3a Check squads before damage
> - [ ] A1.3b Cover bullets and abilities
> - [ ] A1.3c **To decide:** whether you can hurt yourself
> - [ ] A1.3d Give no hit marker on teammates
> - [ ] A1.3e Automated test

> [!todo]- A1.4 Pings with the off hand's top button
> - [ ] A1.4a Point with the hand
> - [ ] A1.4b Place the ping where it lands
> - [ ] A1.4c Change it for enemies, loot and places
> - [ ] A1.4d Show it to the squad with sound
> - [ ] A1.4e Remove old pings
> - [ ] A1.4f Limit spam

> [!todo]- A1.5 Squad voice
> - [ ] A1.5a Compare voice services and their cost
> - [ ] A1.5b **To decide:** one
> - [ ] A1.5c Ask for microphone permission
> - [ ] A1.5d Connect the squad when the match starts
> - [ ] A1.5e Set volume for each teammate
> - [ ] A1.5f Show who is speaking

> [!todo]- A1.6 Open voice with a button in the match
> - [ ] A1.6a **To decide:** the button and the range
> - [ ] A1.6b Turn open voice on and off
> - [ ] A1.6c Fade it with distance and direction
> - [ ] A1.6d Show clearly that it is on
> - [ ] A1.6e **To decide:** whether it starts off

> [!todo]- A1.7 Mute a player
> - [ ] A1.7a Mute from the squad list
> - [ ] A1.7b Mute a nearby stranger
> - [ ] A1.7c Remember mutes between matches
> - [ ] A1.7d Never tell the muted player

# A2: Hero base

**Done when:** A new ability can be added without changing old ones

> [!todo]- A2.1 One settings file per hero
> - [ ] A2.1a **Designer:** complete the hero template
> - [ ] A2.1b Make the hero settings file
> - [ ] A2.1c Hold play style, model and three abilities
> - [ ] A2.1d Warn when something is missing

> [!todo]- A2.2 Shared base for abilities and cooldowns
> - [ ] A2.2a Define what every ability shares
> - [ ] A2.2b Add ready, active and cooldown states
> - [ ] A2.2c Raise events for visuals and sound
> - [ ] A2.2d Lock abilities until unlocked
> - [ ] A2.2e Build one test ability with it

> [!todo]- A2.3 Ultimate that charges over time
> - [ ] A2.3a **To decide:** what charges it, besides time
> - [ ] A2.3b Store charge on the server
> - [ ] A2.3c Show the charge
> - [ ] A2.3d **To decide:** whether charge is kept after death

> [!todo]- A2.4 Physical ways to use abilities
> - [ ] A2.4a List useful body motions and grabbable tools
> - [ ] A2.4b Build detectors that can be reused
> - [ ] A2.4c Avoid clashes with holsters, pouch and wingsuit
> - [ ] A2.4d Make them work seated
> - [ ] A2.4e Tune against accidental use

> [!todo]- A2.5 The server checks every ability use
> - [ ] A2.5a Send the request with aim and position
> - [ ] A2.5b Check lock, cooldown and state
> - [ ] A2.5c Check distance and obstacles
> - [ ] A2.5d Show it right away on your side, and undo it if refused
> - [ ] A2.5e Log refusals

> [!todo]- A2.6 Automated tests for cooldowns
> - [ ] A2.6a Test each state change
> - [ ] A2.6b Test that cooldowns can't be skipped
> - [ ] A2.6c Test death during an ability
> - [ ] A2.6d Test reconnecting

# A3: XP and unlocks

**Done when:** Abilities unlock in order, and reset every match

> [!todo]- A3.1 XP from damage and knocks
> - [ ] A3.1a Give XP for damage dealt
> - [ ] A3.1b Give XP for a knock
> - [ ] A3.1c **To decide:** whether helpers share it
> - [ ] A3.1d Prevent farming by healing and hurting the same player
> - [ ] A3.1e Read amounts from the settings file

> [!todo]- A3.2 XP from looting and exploring
> - [ ] A3.2a Give XP the first time an item is looted
> - [ ] A3.2b Give XP for opening containers
> - [ ] A3.2c **Designer:** define what exploring means
> - [ ] A3.2d Stop XP from dropping and picking up again

> [!todo]- A3.3 XP from surviving each circle
> - [ ] A3.3a Listen for each circle ending
> - [ ] A3.3b Give XP to living players
> - [ ] A3.3c **To decide:** whether knocked players get it
> - [ ] A3.3d Connect it once the circle exists in A16

> [!todo]- A3.4 XP from roaming AI
> - [ ] A3.4a Add the XP rule
> - [ ] A3.4b **To decide:** whether the squad shares it
> - [ ] A3.4c Connect it once roaming AI exists in A14

> [!todo]- A3.5 Unlock the next ability at each goal
> - [ ] A3.5a Set goals in the settings file
> - [ ] A3.5b Unlock in the set order
> - [ ] A3.5c Handle passing two goals at once
> - [ ] A3.5d **To decide:** Keep unlocks after being brought back, or not?
> - [ ] A3.5e Reset for each match

> [!todo]- A3.6 Show when an ability unlocks
> - [ ] A3.6a Show progress to the next goal
> - [ ] A3.6b Play a sound and vibration
> - [ ] A3.6c Show which ability and how to use it
> - [ ] A3.6d Keep it out of the way in a fight

> [!todo]- A3.7 Automated tests for every XP source
> - [ ] A3.7a Test each source
> - [ ] A3.7b Test each goal
> - [ ] A3.7c Test the reset
> - [ ] A3.7d Compare total XP in a normal match with the spreadsheet

# A4: Fight hero

**Done when:** All three abilities work online

> [!todo]- A4.1 Plan each ability together
> - [ ] A4.1a **Designer:** present the hero and all three abilities
> - [ ] A4.1b Agree how each is physically used
> - [ ] A4.1c Agree what enemies see, hear and can do about it
> - [ ] A4.1d Agree cooldowns and numbers

> [!todo]- A4.2 Ability 1
> - [ ] A4.2a Build the rule on the server
> - [ ] A4.2b Build the physical motion
> - [ ] A4.2c Add simple visuals and sound
> - [ ] A4.2d Test with two players
> - [ ] A4.2e **Designer:** approve how it feels

> [!todo]- A4.3 Ability 2
> - [ ] A4.3a Build the rule on the server
> - [ ] A4.3b Build the physical motion
> - [ ] A4.3c Add simple visuals and sound
> - [ ] A4.3d Test with two players
> - [ ] A4.3e **Designer:** approve how it feels

> [!todo]- A4.4 Ultimate
> - [ ] A4.4a Build the rule on the server
> - [ ] A4.4b Build the physical motion
> - [ ] A4.4c Connect the charge
> - [ ] A4.4d Add a clear warning for enemies
> - [ ] A4.4e **Designer:** approve how it feels

> [!todo]- A4.5 Test against plain players
> - [ ] A4.5a Fight with abilities against without
> - [ ] A4.5b Record the win rate
> - [ ] A4.5c Check time to kill still holds
> - [ ] A4.5d Adjust the numbers together

# A5: Move hero

**Done when:** All three abilities work online and are comfortable

> [!todo]- A5.1 Plan each ability together
> - [ ] A5.1a **Designer:** present the hero and all three abilities
> - [ ] A5.1b Agree how each is physically used
> - [ ] A5.1c Agree the speed and comfort limits
> - [ ] A5.1d Agree cooldowns and numbers

> [!todo]- A5.2 Ability 1
> - [ ] A5.2a Build the rule on the server
> - [ ] A5.2b Build the physical motion
> - [ ] A5.2c Predict the movement so it feels instant
> - [ ] A5.2d Test on a slow connection
> - [ ] A5.2e **Designer:** approve how it feels

> [!todo]- A5.3 Ability 2
> - [ ] A5.3a Build the rule on the server
> - [ ] A5.3b Build the physical motion
> - [ ] A5.3c Predict the movement so it feels instant
> - [ ] A5.3d Test on a slow connection
> - [ ] A5.3e **Designer:** approve how it feels

> [!todo]- A5.4 Ultimate
> - [ ] A5.4a Build the rule on the server
> - [ ] A5.4b Build the physical motion
> - [ ] A5.4c Connect the charge
> - [ ] A5.4e **Designer:** approve how it feels

> [!todo]- A5.5 Motion comfort test
> - [ ] A5.5a Try it with people new to VR
> - [ ] A5.5b Test with the vignette on and off
> - [ ] A5.5c Note who feels ill, and when
> - [ ] A5.5d Adjust speed and acceleration

# A6: Support hero

**Done when:** All three abilities work online

> [!todo]- A6.1 Plan each ability together
> - [ ] A6.1a **Designer:** present the hero and all three abilities
> - [ ] A6.1b Agree how each is physically used
> - [ ] A6.1c Agree limits so fights still end
> - [ ] A6.1d Agree cooldowns and numbers

> [!todo]- A6.2 Ability 1
> - [ ] A6.2a Build the rule on the server
> - [ ] A6.2b Build the physical motion
> - [ ] A6.2c Make it easy to aim at teammates
> - [ ] A6.2d Test with a full squad
> - [ ] A6.2e **Designer:** approve how it feels

> [!todo]- A6.3 Ability 2
> - [ ] A6.3a Build the rule on the server
> - [ ] A6.3b Build the physical motion
> - [ ] A6.3c Make it easy to aim at teammates
> - [ ] A6.3d Test with a full squad
> - [ ] A6.3e **Designer:** approve how it feels

> [!todo]- A6.4 Ultimate
> - [ ] A6.4a Build the rule on the server
> - [ ] A6.4b Build the physical motion
> - [ ] A6.4c Connect the charge
> - [ ] A6.4d Add clear feedback for teammates
> - [ ] A6.4e **Designer:** approve how it feels

> [!todo]- A6.5 Check whether Support earns XP too slowly
> - [ ] A6.5a Compare XP for all three heroes
> - [ ] A6.5b Find where Support falls behind
> - [ ] A6.5c Offer ways to fix it
> - [ ] A6.5d **To decide:** one

# A7: Hero select

**Done when:** Every squad has one of each hero

> [!todo]- A7.1 Hero select screen in VR
> - [ ] A7.1a Show the three heroes at full size
> - [ ] A7.1b Show play style and abilities
> - [ ] A7.1c Pick by hand
> - [ ] A7.1d Show squadmates' choices live
> - [ ] A7.1e Add a timer

> [!todo]- A7.2 Stop two squadmates picking the same hero
> - [ ] A7.2a **To decide:** how clashes are settled
> - [ ] A7.2b Lock a hero for the squad
> - [ ] A7.2c Settle picks made at the same moment on the server
> - [ ] A7.2d Pick for players who don't choose

> [!todo]- A7.3 Show what each ability does
> - [ ] A7.3a Write short descriptions together
> - [ ] A7.3b Show how each motion is done
> - [ ] A7.3c **To decide:** Try abilities in a safe area?

> [!todo]- A7.4 Hero playtest
> - [ ] A7.4a Play three against three
> - [ ] A7.4b Record picks and wins
> - [ ] A7.4c Ask players which hero was unclear
> - [ ] A7.4d **Designer:** approve the heroes for the battle royale

# A8: Wingsuit

**Done when:** Spreading both arms opens it every time

> [!todo]- A8.1 Open by spreading the arms
> - [ ] A8.1a Detect both arms spread while falling
> - [ ] A8.1b Set a minimum height or falling time
> - [ ] A8.1c Ignore spreading arms on the ground or in fights
> - [ ] A8.1d Make it work seated and for different arm lengths
> - [ ] A8.1e Test it 50 times and count failures

> [!todo]- A8.2 Turn by tilting them
> - [ ] A8.2a Read the height difference between the hands
> - [ ] A8.2b Turn smoothly
> - [ ] A8.2c Limit the turning speed for comfort
> - [ ] A8.2d Test it in a long glide

> [!todo]- A8.3 Close by pulling them in
> - [ ] A8.3a Detect the arms pulled in
> - [ ] A8.3b Fall normally afterwards
> - [ ] A8.3c **To decide:** whether it can open again
> - [ ] A8.3d Stop it closing by mistake in a sharp turn

> [!todo]- A8.4 Glide speed and falling speed
> - [ ] A8.4a Set forward and falling speed
> - [ ] A8.4b **To decide:** both after testing
> - [ ] A8.4c **To decide:** Speed up when diving?
> - [ ] A8.4d Keep players inside the map

> [!todo]- A8.5 Land safely
> - [ ] A8.5a Slow down near the ground
> - [ ] A8.5b Move into walking or a slide
> - [ ] A8.5c Handle hitting a wall
> - [ ] A8.5d Handle landing on roofs and slopes

> [!todo]- A8.6 Fall damage without it
> - [ ] A8.6a **To decide:** the safe height and the damage
> - [ ] A8.6b Measure the fall on the server
> - [ ] A8.6c Apply it through the normal damage system
> - [ ] A8.6d Give a warning before landing
> - [ ] A8.6e Automated tests

> [!todo]- A8.7 No shooting while it is open
> - [ ] A8.7a Block shooting on the server
> - [ ] A8.7b **To decide:** whether guns are holstered or just disabled
> - [ ] A8.7c Allow pings
> - [ ] A8.7d Allow shooting again after closing

> [!todo]- A8.8 Comfort settings
> - [ ] A8.8a Add a vignette while gliding
> - [ ] A8.8b Limit tilt of the view to none
> - [ ] A8.8c Add wind sound to support the feeling of speed
> - [ ] A8.8d Test with people new to VR

# A9: Air loop

**Done when:** Most people new to VR can ride it without feeling ill

> [!todo]- A9.1 Build a loop along a path drawn in Unity
> - [ ] A9.1a Draw a path in Unity
> - [ ] A9.1b Close it into a loop
> - [ ] A9.1c Set its width
> - [ ] A9.1d Show moving air so it can be seen from far away

> [!todo]- A9.2 Pull players in when they fly close
> - [ ] A9.2a Detect a player with an open wingsuit nearby
> - [ ] A9.2b Pull more strongly closer in
> - [ ] A9.2c **To decide:** the pull strength
> - [ ] A9.2d Allow flying past without being caught
> - [ ] A9.2e Handle falling in with the wingsuit closed

> [!todo]- A9.3 Push them along at a steady speed
> - [ ] A9.3a Follow the path's direction
> - [ ] A9.3b Speed up gently after entering
> - [ ] A9.3c **To decide:** the speed
> - [ ] A9.3d Never turn the player's view for them

> [!todo]- A9.4 Steer inside, with the left stick for up and down
> - [ ] A9.4a Steer sideways with the arms
> - [ ] A9.4b Move up and down with the left stick
> - [ ] A9.4c Keep players inside until they mean to leave
> - [ ] A9.4d Return the stick to normal outside

> [!todo]- A9.5 Leave anywhere
> - [ ] A9.5a Leave by steering out
> - [ ] A9.5b Keep some speed when leaving
> - [ ] A9.5c Go into a normal glide
> - [ ] A9.5d Avoid being pulled straight back in

> [!todo]- A9.6 Reach it from the ground
> - [ ] A9.6a **To decide:** how, from two or three options
> - [ ] A9.6b Build a test version
> - [ ] A9.6c Place it on the test map
> - [ ] A9.6d Check it isn't an easy spot to ambush

> [!todo]- A9.7 Keep many riders in sync
> - [ ] A9.7a Move riders on the server
> - [ ] A9.7b Predict your own ride
> - [ ] A9.7c Smooth other riders
> - [ ] A9.7d Test with 18 riders

> [!todo]- A9.8 Comfort test with people new to VR
> - [ ] A9.8a Ride for 1, 3 and 5 minutes
> - [ ] A9.8b Note who feels ill, and when
> - [ ] A9.8c Try lower speeds and wider turns
> - [ ] A9.8d **Designer:** approve before the map is built around it

# A10: Hand-held map

**Done when:** A squad can plan a route with it

> [!todo]- A10.1 Pull it from the body
> - [ ] A10.1a **To decide:** its place on the body
> - [ ] A10.1b Grab and open it by hand
> - [ ] A10.1c Put it away when let go
> - [ ] A10.1d Allow it in either hand

> [!todo]- A10.2 Show yourself and your squad
> - [ ] A10.2a Make a map image from the level
> - [ ] A10.2b Place yourself and your direction
> - [ ] A10.2c Place your squad
> - [ ] A10.2d Update it cheaply

> [!todo]- A10.3 Show the circle, air loop and stations
> - [ ] A10.3a Draw the current circle
> - [ ] A10.3b Draw the next one
> - [ ] A10.3c Draw the air loop
> - [ ] A10.3d **To decide:** Add stations and marked containers, or not?

> [!todo]- A10.4 Touch to ping
> - [ ] A10.4a Point at the map with a finger
> - [ ] A10.4b Turn the point into a world position
> - [ ] A10.4c Show it to the squad
> - [ ] A10.4d Remove it with a second touch

# A11: First POI

**Done when:** It holds 120 fps on Quest and is fun to fight in

> [!todo]- A11.1 Plan the layout together
> - [ ] A11.1a **Designer:** share the idea and theme
> - [ ] A11.1b Sketch routes, heights and fight areas
> - [ ] A11.1c Mark loot, stations and AI
> - [ ] A11.1d **Designer:** approve the sketch

> [!todo]- A11.2 Build it from simple shapes
> - [ ] A11.2a Build it at real scale
> - [ ] A11.2b Walk every route in VR
> - [ ] A11.2c Check mantle heights and jumps
> - [ ] A11.2d Check wingsuit landings

> [!todo]- A11.3 Playtest routes and cover
> - [ ] A11.3a Play with squads
> - [ ] A11.3b Record where people fight and die
> - [ ] A11.3c Fix spots that are too strong
> - [ ] A11.3d **Designer:** approve the layout

> [!todo]- A11.4 Set up detail levels and hidden-area culling
> - [ ] A11.4a Make simpler versions for distance
> - [ ] A11.4b Hide what can't be seen
> - [ ] A11.4c Combine objects that share materials
> - [ ] A11.4d Bake lighting

> [!todo]- A11.5 Measure the frame rate with 18 players
> - [ ] A11.5a Measure set spots and the worst views
> - [ ] A11.5b Measure from the air
> - [ ] A11.5c Measure 18 players in one fight
> - [ ] A11.5d Record the results

# A12: Loot world

**Done when:** Loot is random, fair and different every match

> [!todo]- A12.1 Place loot points in Unity
> - [ ] A12.1a Make a loot point tool
> - [ ] A12.1b Show points in the editor
> - [ ] A12.1c Snap them to the ground
> - [ ] A12.1d Warn about unreachable points

> [!todo]- A12.2 Loot lists with chances for each area
> - [ ] A12.2a Make a settings file for each loot list
> - [ ] A12.2b Set chances by item and rarity
> - [ ] A12.2c Roll on the server
> - [ ] A12.2d Give each area a loot level
> - [ ] A12.2e Seed it so a match can be repeated for testing

> [!todo]- A12.3 Rarity levels for all items and guns
> - [ ] A12.3a **To decide:** how many levels and what each improves
> - [ ] A12.3b Apply them to guns and items
> - [ ] A12.3c Show rarity by color and shape
> - [ ] A12.3d Keep time to kill inside the targets

> [!todo]- A12.4 Small boxes opened by hand
> - [ ] A12.4a Make the box
> - [ ] A12.4b Open the lid by hand
> - [ ] A12.4c Show items inside
> - [ ] A12.4d Keep it open for everyone
> - [ ] A12.4e Add sound

> [!todo]- A12.5 Marked containers with stronger loot
> - [ ] A12.5a Make the container stand out
> - [ ] A12.5b Open it by hand
> - [ ] A12.5c Use the stronger loot list
> - [ ] A12.5d **To decide:** Mark it on the map, or not?

> [!todo]- A12.6 Random container places for each match
> - [ ] A12.6a Place several possible spots
> - [ ] A12.6b Pick spots at random on the server
> - [ ] A12.6c **To decide:** how many for each POI size
> - [ ] A12.6d Check they are spread out

> [!todo]- A12.7 Guaranteed containers in chosen POIs
> - [ ] A12.7a Add an "always here" switch
> - [ ] A12.7b **To decide:** which POIs have one
> - [ ] A12.7c Warn when a POI has too few spots

> [!todo]- A12.8 Automated tests for drop chances and time to kill at each rarity
> - [ ] A12.8a Roll thousands of drops and compare
> - [ ] A12.8b Test each gun at every rarity
> - [ ] A12.8c Test container counts
> - [ ] A12.8d Fail when a target is missed

# A13: Match currency

**Done when:** It can't be copied or lost by mistake

> [!todo]- A13.1 Find it around the map
> - [ ] A13.1a **To decide:** its name, look and amounts
> - [ ] A13.1b Add it to loot lists
> - [ ] A13.1c Pick it up by hand
> - [ ] A13.1d **To decide:** Give it to one player or the squad?

> [!todo]- A13.2 Drop it when killed
> - [ ] A13.2a **To decide:** whether all or part of it is dropped
> - [ ] A13.2b Drop it with the other items
> - [ ] A13.2c Merge small piles
> - [ ] A13.2d Let anyone pick it up

> [!todo]- A13.3 Show how much you have
> - [ ] A13.3a Show it on the wrist display
> - [ ] A13.3b Show it at stations
> - [ ] A13.3c Show gains briefly

> [!todo]- A13.4 The server keeps the count
> - [ ] A13.4a Keep one record for each player
> - [ ] A13.4b Check every change
> - [ ] A13.4c Reset for each match
> - [ ] A13.4d Automated tests for copying and losing it

# A14: Roaming AI

**Done when:** They guard loot without hurting the frame rate

> [!todo]- A14.1 Patrol a loot area
> - [ ] A14.1a Set an area and route
> - [ ] A14.1b Walk between points
> - [ ] A14.1c Look around at stops
> - [ ] A14.1d Vary it so it isn't predictable

> [!todo]- A14.2 Notice players by sight and sound
> - [ ] A14.2a Set a view angle and distance
> - [ ] A14.2b Block sight with walls
> - [ ] A14.2c Hear shots and footsteps
> - [ ] A14.2d React after a short delay

> [!todo]- A14.3 Attack, and be weaker than players
> - [ ] A14.3a **To decide:** how they attack
> - [ ] A14.3b Build the attack on the server
> - [ ] A14.3c Set health and damage below a player's
> - [ ] A14.3d Show when an attack is coming
> - [ ] A14.3e Limit how many attack at once

> [!todo]- A14.4 Give XP and loot
> - [ ] A14.4a Give XP to the right players
> - [ ] A14.4b Drop loot from a list
> - [ ] A14.4c **To decide:** the amounts
> - [ ] A14.4d Prevent farming

> [!todo]- A14.5 Return when players leave
> - [ ] A14.5a Give up after a distance or time
> - [ ] A14.5b Walk back
> - [ ] A14.5c **To decide:** Recover health, or not?
> - [ ] A14.5d Return to patrol

> [!todo]- A14.6 Only run fully near players
> - [ ] A14.6a Pause those far from everyone
> - [ ] A14.6b Update distant ones less often
> - [ ] A14.6c Send them only to nearby players
> - [ ] A14.6d Wake them before a player can notice

> [!todo]- A14.7 Measure how many fit on Quest
> - [ ] A14.7a Test 5, 10, 20 and 40
> - [ ] A14.7b Measure frame time and server load
> - [ ] A14.7c **Designer:** agree on the limit
> - [ ] A14.7d Record the results

# A15: Match flow

**Done when:** A match runs from warm-up to winner, then the next one starts

> [!todo]- A15.1 Warm-up on the match map
> - [ ] A15.1a Join the match map early
> - [ ] A15.1b Allow shooting and respawning
> - [ ] A15.1c **To decide:** what is available
> - [ ] A15.1d Show the player count and countdown

> [!todo]- A15.2 Reset everything when the match starts
> - [ ] A15.2a Remove warm-up items and damage
> - [ ] A15.2b Roll new loot
> - [ ] A15.2c Reset XP and currency
> - [ ] A15.2d Move squads to the start
> - [ ] A15.2e Automated test that nothing carries over

> [!todo]- A15.3 Start platform and drop
> - [ ] A15.3a **To decide:** a ship or a platform
> - [ ] A15.3b Build a simple version
> - [ ] A15.3c Jump when ready or after a time limit
> - [ ] A15.3d Let squads drop together
> - [ ] A15.3e Go into the wingsuit

> [!todo]- A15.4 Count squads that are still in
> - [ ] A15.4a Track living, knocked and removed players
> - [ ] A15.4b Count squads left
> - [ ] A15.4c Show the number
> - [ ] A15.4d Handle disconnects

> [!todo]- A15.5 Winner and results
> - [ ] A15.5a Detect the last squad
> - [ ] A15.5b **To decide:** what happens when the last squads die together
> - [ ] A15.5c Show the winner
> - [ ] A15.5d Show each player's results

> [!todo]- A15.6 Start with fewer players when needed
> - [ ] A15.6a **To decide:** the smallest player count and longest wait
> - [ ] A15.6b Start after the wait
> - [ ] A15.6c Scale the circle and loot
> - [ ] A15.6d Tell players what is happening

> [!todo]- A15.7 Go to the next match without a restart
> - [ ] A15.7a Return to the lobby or the next match
> - [ ] A15.7b Offer to stay with the squad
> - [ ] A15.7c Clean up the server
> - [ ] A15.7d Run ten matches in a row without a restart

# A16: Circle

**Done when:** It reacts to players and can't be predicted

> [!todo]- A16.1 Fixed circle in stages first
> - [ ] A16.1a Set stages with size, wait and closing time
> - [ ] A16.1b Close smoothly on the server
> - [ ] A16.1c Draw the wall cheaply
> - [ ] A16.1d Show it from far away

> [!todo]- A16.2 Warnings before it moves
> - [ ] A16.2a Warn before each stage
> - [ ] A16.2b Show time and distance
> - [ ] A16.2c Give a direction to safety
> - [ ] A16.2d Add sound

> [!todo]- A16.3 Damage outside
> - [ ] A16.3a **To decide:** damage for each stage
> - [ ] A16.3b Apply it on the server
> - [ ] A16.3c **To decide:** Skip armor, or not?
> - [ ] A16.3d Make the outside clearly visible and audible

> [!todo]- A16.4 Move toward the crowd, with randomness
> - [ ] A16.4a Find where players are gathered
> - [ ] A16.4b Mix in randomness
> - [ ] A16.4c **To decide:** how strong the pull is
> - [ ] A16.4d Stop squads from controlling it on purpose
> - [ ] A16.4e Show the reasoning in a debug view

> [!todo]- A16.5 Shrink with the number of players left
> - [ ] A16.5a **To decide:** size by players left
> - [ ] A16.5b Shrink only at stage changes
> - [ ] A16.5c Set a smallest size
> - [ ] A16.5d Avoid sudden jumps after a big fight

> [!todo]- A16.6 Never close where players can't reach
> - [ ] A16.6a Mark areas that can't be used
> - [ ] A16.6b Move the center away from them
> - [ ] A16.6c Check there is enough ground inside
> - [ ] A16.6d Check there is a route in

> [!todo]- A16.7 Automated tests with many simulated matches
> - [ ] A16.7a Simulate thousands of matches
> - [ ] A16.7b Check centers are spread out
> - [ ] A16.7c Check it never picks a bad place
> - [ ] A16.7d Check match length against the target

# A17: Knocked and bring-back

**Done when:** Every way to be knocked, revived and brought back works

> [!todo]- A17.1 Knocked state with crawling and pings
> - [ ] A17.1a Enter it when health runs out
> - [ ] A17.1b Lower the view comfortably
> - [ ] A17.1c Crawl slowly
> - [ ] A17.1d Allow pings only
> - [ ] A17.1e **To decide:** Go straight to killed when no teammate can help?

> [!todo]- A17.2 Bleeding out, and being finished off
> - [ ] A17.2a **To decide:** how long it lasts
> - [ ] A17.2b Show the time left
> - [ ] A17.2c Take damage while knocked
> - [ ] A17.2d Credit the right player

> [!todo]- A17.3 Revive by holding a button nearby
> - [ ] A17.3a **To decide:** the button, distance and time
> - [ ] A17.3b Show progress to both
> - [ ] A17.3c **To decide:** Stop when either is hurt or moves away, or not?
> - [ ] A17.3d **To decide:** the health given

> [!todo]- A17.4 Drop a tag when killed
> - [ ] A17.4a Drop it where they fell
> - [ ] A17.4b Mark it for the squad
> - [ ] A17.4c **To decide:** whether it expires
> - [ ] A17.4d Let the player watch their squad

> [!todo]- A17.5 Carry the tag to a station
> - [ ] A17.5a Pick up the tag
> - [ ] A17.5b Store it safely
> - [ ] A17.5c Carry several
> - [ ] A17.5d Drop it again when the carrier is killed

> [!todo]- A17.6 Pay at the station
> - [ ] A17.6a **To decide:** the number of stations and the price
> - [ ] A17.6b Place stations
> - [ ] A17.6c Insert the tag and pay
> - [ ] A17.6d Check it on the server
> - [ ] A17.6e **To decide:** Warn nearby enemies, or not?

> [!todo]- A17.7 Return there, with gear that fits the stage of the match
> - [ ] A17.7a Bring the player back at the station
> - [ ] A17.7b **To decide:** the gear for each part of the match
> - [ ] A17.7c Keep hero and unlocks as chosen in A3.5
> - [ ] A17.7d **To decide:** Give short safety, or not?

> [!todo]- A17.8 Squad is out when everyone is down
> - [ ] A17.8a Detect that nobody can continue
> - [ ] A17.8b Drop their items
> - [ ] A17.8c Show results
> - [ ] A17.8d Allow leaving or spectating
> - [ ] A17.8e Automated tests for every path

# A18: Menus and HUD

**Done when:** A new player finds what they need without help

> [!todo]- A18.1 Main menu
> - [ ] A18.1a **Designer:** agree on the look
> - [ ] A18.1b List the screens needed
> - [ ] A18.1c Build play, heroes, settings and friends
> - [ ] A18.1d Use it by hand or pointer
> - [ ] A18.1e Make text easy to read

> [!todo]- A18.2 Wrist display for health and abilities
> - [ ] A18.2a **To decide:** the wrist and layout
> - [ ] A18.2b Show health and armor
> - [ ] A18.2c Show abilities and charge
> - [ ] A18.2d Show XP and currency
> - [ ] A18.2e Show it only when looked at

> [!todo]- A18.3 Ammo on the gun
> - [ ] A18.3a Show rounds left on the gun
> - [ ] A18.3b Show when it is empty
> - [ ] A18.3c Read it from the real ammo record
> - [ ] A18.3d **To decide:** Allow turning it off, or not?

> [!todo]- A18.4 Floating warnings
> - [ ] A18.4a Show the circle, low health and hits taken
> - [ ] A18.4b Keep them away from the center of view
> - [ ] A18.4c Limit how many show at once
> - [ ] A18.4d Match each with a sound

> [!todo]- A18.5 Settings screen
> - [ ] A18.5a Add comfort, controls, sound and graphics
> - [ ] A18.5b Apply changes right away
> - [ ] A18.5c Open it during a match
> - [ ] A18.5d Save each change

> [!todo]- A18.6 Results screen
> - [ ] A18.6a Show place, knocks, damage and XP
> - [ ] A18.6b Show the squad together
> - [ ] A18.6c Offer play again
> - [ ] A18.6d Keep it short

# A19: Tutorial

**Done when:** A new player can reload and fight afterwards

> [!todo]- A19.1 Moving and turning
> - [ ] A19.1a **Designer:** agree on the full tutorial script
> - [ ] A19.1b Teach walking and turning
> - [ ] A19.1c Set comfort options as part of it
> - [ ] A19.1d Teach jump, crouch, slide and mantle
> - [ ] A19.1e Teach the wingsuit

> [!todo]- A19.2 Shooting and reloading
> - [ ] A19.2a Teach holding and aiming
> - [ ] A19.2b Teach each reload type
> - [ ] A19.2c Teach catching a magazine
> - [ ] A19.2d Wait until the player succeeds

> [!todo]- A19.3 Looting and healing
> - [ ] A19.3a Teach picking up and pulling items
> - [ ] A19.3b Teach holsters and backpack
> - [ ] A19.3c Teach armor and healing
> - [ ] A19.3d Teach attachments

> [!todo]- A19.4 Abilities
> - [ ] A19.4a Explain XP
> - [ ] A19.4b Practice one ability
> - [ ] A19.4c Show how to see cooldowns
> - [ ] A19.4d Explain the ultimate

> [!todo]- A19.5 Reviving
> - [ ] A19.5a Practice reviving a bot
> - [ ] A19.5b Carry a tag to a station
> - [ ] A19.5c Explain the price

> [!todo]- A19.6 Lead into the lobby
> - [ ] A19.6a Finish in the lobby
> - [ ] A19.6b Show the play button
> - [ ] A19.6c Save that it is complete

> [!todo]- A19.7 Skip and replay
> - [ ] A19.7a Skip at any time
> - [ ] A19.7b Start from any chapter
> - [ ] A19.7c Replay it from the menu
> - [ ] A19.7d Test it with someone new to VR

# A20: Accounts and saving

**Done when:** Quest and PC players share a match, and progress is saved

> [!todo]- A20.1 Meta sign-in
> - [ ] A20.1a **Designer:** create the Meta developer account
> - [ ] A20.1b Register the app
> - [ ] A20.1c Sign in without typing
> - [ ] A20.1d Check the sign-in on the server
> - [ ] A20.1e Handle failure

> [!todo]- A20.2 Steam sign-in
> - [ ] A20.2a **Designer:** create the Steam developer account and approve its fee
> - [ ] A20.2b Register the app
> - [ ] A20.2c Sign in through Steam
> - [ ] A20.2d Check the sign-in on the server
> - [ ] A20.2e Handle failure

> [!todo]- A20.3 Choose where player data is stored
> - [ ] A20.3a List what must be stored
> - [ ] A20.3b Compare services, prices and privacy rules
> - [ ] A20.3c **To decide:** one
> - [ ] A20.3d Build saving and loading
> - [ ] A20.3e Plan backups

> [!todo]- A20.4 Save the long-term level and cosmetics
> - [ ] A20.4a Save after each match
> - [ ] A20.4b Never trust amounts from the headset
> - [ ] A20.4c Handle losing connection while saving
> - [ ] A20.4d Automated tests

> [!todo]- A20.5 Link accounts later
> - [ ] A20.5a Give a code on one device
> - [ ] A20.5b Enter it on the other
> - [ ] A20.5c **To decide:** which progress is kept
> - [ ] A20.5d Allow unlinking safely

> [!todo]- A20.6 Friends and party invites
> - [ ] A20.6a Show friends from each store
> - [ ] A20.6b Invite across stores with a code
> - [ ] A20.6c Stay together between matches
> - [ ] A20.6d Handle full squads

# A21: Player safety

**Done when:** Players can deal with abuse during a match

> [!todo]- A21.1 Block
> - [ ] A21.1a Block from any player list
> - [ ] A21.1b Hide voice and invites
> - [ ] A21.1c Avoid matching them together where possible
> - [ ] A21.1d Unblock from a list

> [!todo]- A21.2 Report, with what happened attached
> - [ ] A21.2a Choose a reason
> - [ ] A21.2b Attach match, time and names
> - [ ] A21.2c Send it to a safe place
> - [ ] A21.2d Thank the player
> - [ ] A21.2e Limit false reports

> [!todo]- A21.3 Remove a player from the game
> - [ ] A21.3a **Designer:** write the behavior rules
> - [ ] A21.3c Warn, suspend and ban
> - [ ] A21.3d Record who did what and why

> [!todo]- A21.4 Handle leaving a match early
> - [ ] A21.4a **To decide:** any penalty
> - [ ] A21.4b Tell a crash from quitting
> - [ ] A21.4c Allow rejoining
> - [ ] A21.4d Handle the squad that stays

# A22: Custom lobbies

**Done when:** A small tournament can be run

> [!todo]- A22.1 Room code and password
> - [ ] A22.1a Create a lobby
> - [ ] A22.1b Set the code and password
> - [ ] A22.1c Invite others
> - [ ] A22.1d Remove a player
> - [ ] A22.1e Pass the host role on

> [!todo]- A22.2 Change rules
> - [ ] A22.2a **To decide:** which rules can change
> - [ ] A22.2b Check allowed values
> - [ ] A22.2c Show the rules to everyone
> - [ ] A22.2d Save favorite rules

> [!todo]- A22.3 Spectator camera and player views
> - [ ] A22.3a Fly freely
> - [ ] A22.3b Follow a player
> - [ ] A22.3c Follow a squad
> - [ ] A22.3d Switch quickly
> - [ ] A22.3e Watch on a flat screen, for streaming
> - [ ] A22.3f Send spectators only what they need

> [!todo]- A22.4 Spectators join team voice
> - [ ] A22.4a Ask for permission to join
> - [ ] A22.4b Choose a squad to hear
> - [ ] A22.4c **To decide:** whether spectators can speak
> - [ ] A22.4d Work only in custom lobbies

> [!todo]- A22.5 Tell players when a spectator can hear them
> - [ ] A22.5a Show a clear sign
> - [ ] A22.5b Show how many are listening
> - [ ] A22.5c Play a sound when someone joins
> - [ ] A22.5d Never allow hidden listening

> [!todo]- A22.6 Save match results
> - [ ] A22.6a Save places, knocks and damage
> - [ ] A22.6b Show them after the match
> - [ ] A22.6c Export them to a file
> - [ ] A22.6d **To decide:** Add up points over several matches?

# A23: Long-term level and cosmetics

**Done when:** Rewards are saved and never affect a match

> [!todo]- A23.1 Level gained after each match
> - [ ] A23.1a **To decide:** what gives long-term XP
> - [ ] A23.1b Add it up on the server
> - [ ] A23.1c Set the levels
> - [ ] A23.1d Show progress after a match

> [!todo]- A23.2 Cosmetics for heroes and guns
> - [ ] A23.2a **To decide:** the first cosmetics
> - [ ] A23.2b Make a settings file for each
> - [ ] A23.2c Swap hero looks
> - [ ] A23.2d Swap gun looks
> - [ ] A23.2e Keep silhouettes and hit areas unchanged

> [!todo]- A23.3 Choose what to wear
> - [ ] A23.3a Show owned and locked items
> - [ ] A23.3b Try them on a hero
> - [ ] A23.3c Save the choice
> - [ ] A23.3d Handle removed items

> [!todo]- A23.4 Everyone sees it
> - [ ] A23.4a Send only the item's number
> - [ ] A23.4b Load looks before the match
> - [ ] A23.4c Use a default when one is missing
> - [ ] A23.4d Measure memory with 18 different looks

> [!todo]- A23.5 The server checks what each player owns
> - [ ] A23.5a Store ownership on the server
> - [ ] A23.5b Check it when joining
> - [ ] A23.5c Reject items that aren't owned
> - [ ] A23.5d Automated tests

# A24: Hosted servers

**Done when:** Servers start and stop by themselves, at a known cost

> [!todo]- A24.1 Compare hosting services and prices
> - [ ] A24.1a List what the server needs
> - [ ] A24.1b Compare Quest and PC support, regions and price
> - [ ] A24.1c Estimate cost for 18 and 60 players
> - [ ] A24.1d Include Photon's own cost

> [!todo]- A24.2 Choose one
> - [ ] A24.2a **To decide:** one and approve the budget
> - [ ] A24.2b Create the account

> [!todo]- A24.3 Run one hosted match
> - [ ] A24.3a Package the server
> - [ ] A24.3b Upload and start it
> - [ ] A24.3c Join from Quest and PC
> - [ ] A24.3d Read its logs

> [!todo]- A24.4 Several regions
> - [ ] A24.4a **To decide:** the first regions
> - [ ] A24.4b Start a server in each
> - [ ] A24.4c Measure delay from each
> - [ ] A24.4d Find what must differ between them

> [!todo]- A24.5 Start and stop with demand
> - [ ] A24.5a Start one when a match forms
> - [ ] A24.5b Stop it when the match ends
> - [ ] A24.5c Keep a few ready
> - [ ] A24.5d Limit the highest number
> - [ ] A24.5e Handle a server that crashes

> [!todo]- A24.6 Join the closest region
> - [ ] A24.6a Measure the delay to each region
> - [ ] A24.6b Pick the best
> - [ ] A24.6c Let friends in different regions play together
> - [ ] A24.6d Let players choose

> [!todo]- A24.7 Cost report for each match
> - [ ] A24.7a Record time and players for each match
> - [ ] A24.7b Work out the cost
> - [ ] A24.7c Compare it with the budget
> - [ ] A24.7d Warn when it rises

# A25: Alpha test

**Done when:** 18 people finish a match, with every system in

> [!todo]- A25.1 Full match with 18 people
> - [ ] A25.1a **Designer:** invite the testers
> - [ ] A25.1b Prepare builds and instructions
> - [ ] A25.1c Play a short practice match
> - [ ] A25.1d Play a full match
> - [ ] A25.1e Record it

> [!todo]- A25.2 List and rank problems
> - [ ] A25.2a Collect notes, logs and frame rates
> - [ ] A25.2b Group repeated problems
> - [ ] A25.2c Rank them by harm
> - [ ] A25.2d **Designer:** agree on the order

> [!todo]- A25.3 Fix what stops matches
> - [ ] A25.3b Fix the worst first
> - [ ] A25.3c Test each fix
> - [ ] A25.3d Play another full match

> [!todo]- A25.4 Check frame rates on every headset
> - [ ] A25.4a Test Quest 3 and 3S
> - [ ] A25.4b Test PC VR
> - [ ] A25.4c Test Steam Frame, if available
> - [ ] A25.4d Compare with the targets

> [!todo]- A25.5 Decide together whether to enter beta
> - [ ] A25.5a Check that every system is in
> - [ ] A25.5b Go over what players said
> - [ ] A25.5c **To decide:** beta or more alpha
> - [ ] A25.5d Record the decision
