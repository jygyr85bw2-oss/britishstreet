# Average British Street

A first-person open-world gladiator game in a drizzly British seaside town: awkward Half Sword style sword fights, cars, fighter jets from six countries, warships and a carrier, a six-star wanted level, a pier casino, an AI Lab and locals with minds of their own.

**Play it:** once GitHub Pages is switched on (below), the game lives at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

The game is `index.html` plus folders of pictures, models, sounds and speech recognition: `people`, `mats`, `mdl`, `snd` and `ear`. There is nothing to install or build: host it anywhere that serves static files. (Opened straight from a folder on your computer it still plays, but browsers stop it reading the folders next to it, so you get the older drawn look.)

## Put it on GitHub Pages

1. On github.com, create a new **public** repository (for example `average-british-street`).
2. Upload `index.html`, `version.json`, the `people`, `mats`, `mdl`, `snd` and `ear` folders, `.nojekyll` and this `README.md` to it (Add file → Upload files → Commit changes).
3. Open the repository's **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, pick the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the page shows your site's address. Share that link.

To update the game later, upload the new `index.html` and `version.json` over the old ones. Anyone with the page open is told there's a newer version.

What changed and when: [CHANGELOG.md](CHANGELOG.md), or **Update log** on the game's menu.

## What's in it

- An open seaside town with terraced streets, shops, a pier casino, a park, an RAF base and a naval dock.
- Fights with deliberately awkward Half Sword style sword controls, limb removal and upgrade cards, plus guns.
- Drivable cars, jets with missiles and complicated start-ups, boats from jet skis to warships.
- 21 guns with moving parts and real sights: hold right click (or tap Aim) to look down them, press R to reload by hand or clear a jam, and mind your spare ammo. Settings has Simple gun handling if you'd rather not.
- Fighter jets from the UK, USA (F-22, F-35, F-16), Russia (Su-57, MiG-29), France (Rafale), Sweden (Gripen) and China (J-20, J-10) parked on the RAF apron.
- Warships at the naval dock: a British destroyer and aircraft carrier, a US destroyer, a Russian cruiser and a Chinese destroyer. Most have a working deck gun.
- People who swear at you, each other and the traffic, out loud, with the strongest word bleeped. Settings has Loads, Some and Off.
- Wounds, cut ends and blood modelled in Blender, with a Blood setting for how much, what colour, or none.
- No background tune: you hear the town. Stereo recordings of streets, crowds, parks, the sea and industry mix by where you are, the time of day and the weather, with sirens, cars and planes going by out of sight. There's a City ambience volume in Sound Lab, and a slot for your own music if you want some.
- Your own music on the car radio: any recording or song pack you add to Street Piano becomes a station called Your songs, with a presenter between tracks. It stays in your browser.
- Talking to people with your own voice, or by typing: hold N and speak. A small speech recogniser runs in your browser, so your voice never leaves your device. They answer, and they act on it: hands up, follow me, where's the pub, call an ambulance, look behind you, I give up. Whispers stay private and shouts don't.
- Voice chat in rooms (this version only): friends' voices come from where they're standing, muffled by walls, or over the radio to everyone. Straight from player to player.
- Police who do more than chase you: stop and search, traffic stops with a breathalyser, speed traps, parking tickets and clamps, dogs, a negotiator called Sue, and thieves you can help them catch.
- People who react to what you're driving: the police run from a tank, and the army goes for its thin rear armour, its tracks and its engine. So can you.
- 29 more vehicles (light tanks to a Mark IV, a rocket launcher, an anti-aircraft tank, a jump jet, a stealth bomber, a monster truck, a hearse, go-karts) and 19 more weapons (launchers that lock on, a minigun, mines, petrol bombs, a katana, a halberd, a leg of lamb).
- A 1 to 6 star wanted level with police, armed police, SWAT, soldiers and jets. Lose them and it becomes a manhunt that doesn't end until you're caught, cleared or hand yourself in: search teams, detectives outside your house, posters with your face on, and neighbours who ring it in. They treat you differently depending on your record.
- White Cell, the last resort: roof snipers, breachers on both doors at once, men on ropes from a helicopter and suppressed rifles.
- A house you can walk into, bar the doors of and be raided in, sometimes because of a hoax call.
- Court after an arrest: magistrates or a jury of twelve, seven levels of lawyer, sentences, a prison and a wall to dig through.
- A phone (O): calls, texts, maps, cabs, takeaways, a bank, news, a camera whose pictures you can sell, and flight mode for when they're tracing it.
- Gawp, the town's own social network, on your phone. People post photos and short videos of what really happened, drawn from where they were standing. Stop them before it goes up, reply, get it taken down, or post your own. Big ones reach the Gazette, the police and the courtroom.
- Protests with signs, chants and a megaphone, which can stay cheerful or turn into a riot with a shield line, thrown bottles, bin fires and broken windows. Join in, lead the chants (out loud if you like), calm them down, wind them up, or call your own.
- A check for newer versions (this version only): if the site has been updated since you loaded the page, the game says so and offers a Refresh button. It reads `version.json`, which sits next to `index.html`, so upload both together.
- Locals with their own personalities: they walk at their own pace, give way, look both ways, go home, knock on doors, window shop, gather round fights, fight dirty or surrender. Press E to chat to anyone.
- A life to run: food, sleep and weekly rent; shift work with promotions; houses and businesses to buy.
- Deeper fights and crime: parries, weapon wear, bandages, two estate gangs, evidence and police appeals, burglary, roadblocks with stingers.
- Faster cars with very little grip: wheelspin, slides, handbrake turns, brakes that lock in the rain, and a manual gearbox in every car but one, with an H-pattern stick and a clutch (stall it, crunch it, bounce it off the limiter). Plus petrol and parts that break.
- A Porsche 919 Evo on the RAF apron: the only automatic in town, in its white, black and red colours. Twelve made-up supercars and hypercars in traffic and on Dave's lot, main battle tanks with turning turrets and main guns, and a proper sense of speed (wider view, blur, streaks and wind noise).
- Sound that behaves like sound: engines built from each cylinder's exhaust pulses in its real firing order, sounds placed in the world (stereo, travel time, air muffling far sounds, more echo with distance, walls in between), Doppler on passing cars and sirens, bullet cracks, echoing streets, waves on the beach and birds by day.
- Recorded sound effects from freely licensed recordings, and about 1,700 lines spoken by British voices: footsteps on every surface, weapons, guns, crashes, doors, rain, sea and birdsong, and people who say what's in their speech bubbles. `snd/CREDITS.md` says where each one came from. Settings has a switch back to the sounds the game makes itself.
- Smooth, more realistic car bodies (proper wheel arches, glasshouse, lamps, bumpers, UK plates, alloy wheels) and soft-body crashes like BeamNG: a node-and-beam frame in each car that bends for good, crumpled and scraped panels, and bumpers, bonnets, doors, glass and wheels that work loose, swing, drag and come off as solid objects, with an engine and chassis underneath. Radiators, oil, fuel, brakes and airbags go too, cars roll over in full 3D, and aircraft, boats and bikes break into pieces.
- Military and street models reworked from real reference: the RAF's Typhoon (canards, chin intake, wingtip pods) and Red Arrows Hawk, tanks with real tracks, paired road wheels, skirts, stowage and sights, a Type 45 destroyer with its tall SAMPSON mast, a proper jet ski and speedboat, and a Royal Mail pillar box and modern bus shelter.
- Hits land on a real body: rounds and blades are followed through the organs and bones they pass. Brain, heart, the neck's arteries and the spinal cord kill outright; lungs, liver, kidneys and guts bleed; a cut femoral artery bleeds out; a shattered femur hobbles. Fatal shots play an X-ray kill cam, and the death screen shows your own X-ray.
- Wounds you can see: entry holes and ragged exit wounds, stab slits, slashes, burns and shrapnel; vehicles get bullet holes, cracked glass and torn, scorched metal from RPGs.
- Muddleton Moor Speed Strip: a two-kilometre straight with start lights, timing (0-60, 0-100, quarter mile, kilometre, mile, top speed) and personal bests for every vehicle.
- Type your own name on the main menu.
- Cloth and physics: clothes, hair, washing, flags, awnings and bunting that move in the wind and get knocked about, and about 1,700 street objects you can topple, stack, kick, shoot or drive through.
- 131 cars, lorries, tanks, bikes, aircraft, boats and warships modelled in Blender to real measurements, with separate doors and panels, lamps, see-through glass and fitted cabins; aircraft control surfaces, landing gear, propellers and rudders that move; and no maker's badges.
- A phone with a web browser on it (news, used cars, videos, jobs, forms), tax bills and tax dodges, police who can be bent and reported, and a war to join between two countries that don't exist.
- Jump, vault, climb, roll, dodge and slide; swing, block and parry with warnings you can read; and people who block, and follow you over walls.
- Settings for slower devices: a memory limit with a running total, picture detail, a sharpness limit, and how many cars, people and sounds are kept. If the browser shuts the page down, your game's saved and it starts again a step lighter.
- Movement, destruction and effects made in Blender: 241 motion-captured moves for the town's people; houses with walls you can hole, rooms behind them, and collapses worked out with rigid-body physics; fluid-simulated explosions, fire, smoke, dust and blood; new bodies for the bus, cars, cab and police cars.
- People who walk and run like people, with planted feet, and streets with weathered walls, cracked tarmac, reflecting puddles, rooms behind the windows and telegraph wires.
- People, streets and trees that look real: 69 different adults with proper faces, hair and clothes, photographed brick, slate, tarmac and paving, leafy trees and grass blades, and modern cars and vans with number plates.
- A better-looking town: real sun shadows (buildings shade the street, cars and people sit on their shadows), a colour grade, wet roads that shine, and fixed cockpit views: car cabins now have a headlining, door cards and a floor, sports cars sit you back from the dials, jets have a proper cockpit and HUD, and looking back leans you round your seat.
- Throats: a blade across the neck opens the carotid and they bleed out in seconds, hands to the throat. Come up behind someone with a blade and press E to cut their throat quietly, or without one to put them in a chokehold and out cold.
- The whole planet at its real size: fly (or sail) out of Muddleton and you're over the real Earth, with real borders, coastlines, lakes, rivers, towns and airports (Natural Earth data) and real relief and colour (NASA imagery). Land anywhere and the ground is built round you; people speak 58 local languages with English subtitles; a spinning globe, an autopilot that lands, time warp and plane tickets.
- Abroad, the streets below load when you're under 300 m and unload above it (they're built while you descend, so they're ready on the way down).
- Proper lighting: street lamps and headlights that light the street, windows and paintwork that reflect, contact shading, glow, sun shafts, leafy trees and a moon. Settings > Performance > Lighting effects turns it down for slower devices.
- Travel is built to stay smooth: plane tickets land behind an arrivals screen while the streets unpack a slice at a time, time warp skips the heavy map work, and the detailed ground is rebuilt around you without dropping your car through the road.
- Controls you can grab: a steering wheel and pedals, handlebars, a flight stick or yoke and throttle, a helicopter's cyclic and collective, a boat's helm; the cockpit ones move in 3D too. A Performance setting (presets plus resolution, view distance, far ground, crowds, frame cap and an FPS readout).
- Blood that pools: the bleeding leave drip trails, bodies drain into spreading pools that run downhill, darken and dry, and you leave bloody footprints if you walk through it.
- First responders: someone rings 999, a passer-by presses on the wound and a crowd gathers to stare and film. An ambulance comes on blue lights through traffic that pulls over for it; paramedics treat the living and stretcher them off, and cover the dead. Burning wrecks bring a fire engine and a crew with hoses.
- People who react like people: at gunfire they bolt, drop flat, freeze or get behind a parked car, and panic spreads through a crowd. Police use real tactics: TPAC (the PIT on your rear quarter) in a chase, boxing you in when you slow, and armed officers shout a challenge first.
- Police, SWAT and street fighters that learned their jobs by deep reinforcement learning. Each side is a small neural network trained with PPO, by playing against scripted people and against a second network learning to beat it, in a fast C copy of this game's own rules. Police: 90 million decisions. In 3,000 test cases under the same rules, the old scripted police arrested 53% and killed 22%; these arrest 87% and kill 2%, and they shout a warning first. SWAT: 59 million decisions, 92% arrested, 0.1% killed. In 32 test arrests in the game itself, the new police caught 31 and killed nobody; the old ones caught 13 and killed 4. Street fighters: 110 million decisions of self-play in fights of up to ten people. In 3,000 test fights each against a scripted player, two of them win 81% of the time and three win 96%; the old hand-written ones managed 25% and 37%. In the game, with five on you, two or more are mid-blow 23% of the time they're close (it was 8%) and they cover nearly three times as much of the circle round you. Three can swing at once unless you change it in Settings. The shield line in a riot uses the same network.
- A second network walks everybody about: 170 million decisions of getting past each other on pavements, round parked cars, out of the road and away from trouble. In the game, 14 people on one stretch of pavement now spend a quarter as long overlapping as they did.
- Police who police: shouted warnings, hands on, pepper spray, Tasers, rugby tackles, handcuffs and the caution, more of it the more stars you have. Put your hands up (H) and you're cuffed without a scratch and fined half. Wriggle free while they're holding you. Sit in a stopped car and they'll have the window in and drag you out. Patient, realistic or heavy-handed in Settings.
- Bodycams on every officer. When you're arrested the picture cuts to the arresting officer's camera and plays the whole thing back from the start, with captions, a scrubber, speeds and the other officers' cameras. If he turned up late, it starts on the car he came in or on a colleague who was there first, and says so.
- SWAT: an armoured truck, a five-strong team with a ballistic shield, ram, stun grenades and Tasers, a cordon round the outside and a loudhailer. There's a derelict print works where you can bar the doors. They stack up along the wall, take the door off, put a flashbang through it and go in behind the shield, room by room. The truck, the cordon and the way in are written by hand; once they're in contact, who moves where and who does what is the trained network's choice.
- Fire that spreads: grass, gardens, hedges and trees burn cell by cell, faster downwind and in a heatwave, with embers jumping ahead in a wind. Houses catch, burn out through the windows and spread along a terrace through the roof space; cars in it go up; people catch fire, run, and stop, drop and roll. Fire engines come and hose it down.
- Gas: leaks you can smell (the rotten-egg smell is told to you), a meter to turn off and 0800 111 999 to ring. Ignore it and a spark sets the house off like the terraced-house explosions in the news: the front blown into the street, bricks everywhere, neighbours damaged, then fire. Gas emergency engineers come in amber-lit vans; a gas main hit by roadworks burns as a jet of flame if it's lit.
- Disasters modelled on real British ones: a 1987-style storm (trees down across roads, cars crushed, a power cut, lightning), a July 2022-style heatwave grass fire that reaches the houses, a Boscastle-style flash flood (brown water through the streets, cars carried towards the sea), and a Market Rasen-style earthquake (chimneys and bricks down, car alarms). They happen now and then (Settings: Disasters), and the sandbox toybox can start any of them.
- A nuclear power station you can run or wreck: Muddleton Power Station, a pressurised water reactor like Sizewell B with a walk-in containment, fuel building, turbine hall, control room, diesels, switchyard and cooling towers. Sign in at the gate, take the desk and keep it at power (grid control asks for loads; you get paid), or bypass the trips, wedge the relief valve, pull the centre rod by hand, lift spent fuel out of the pool, put new fuel in the cask pit, drain the pool, jam the turbine governor or blow a transformer. A real-time simulation behind it melts the core, blows the dome off with hydrogen, bursts the turbine or flashes blue with a criticality, and the fallout drifts on the wind.
- About 30 more vehicles built at their real sizes: pickups, 4x4s, a people carrier, a stretch limo, a vintage tourer, an 18-tonne lorry, a bin lorry, a coach, a motorhome, an army 6x6 and an 8x8, motorbikes that lean into corners (and throw you off), a moped, a quad bike, a mobility scooter; a club monoplane, a narrow-body airliner, a four-engine airlifter, a wartime fighter, police, air-ambulance, army and attack helicopters (and a police helicopter that hunts you at three stars); a fishing trawler, a lifeboat, a sailing yacht that goes where the wind lets it, a canal narrowboat, swan pedalos, rowing boats, a hovercraft and an island car ferry. Airliners and light aircraft pass over the town.
- 22 more weapons: pistol, pump-action and sawn-off shotguns, a light machine gun, bolt- and lever-action rifles, a grenade launcher, a flare gun, a crossbow and longbow, a stun gun, a nail gun, a flamethrower, a speargun, a machete, fire axe, sledgehammer, crowbar, baseball bat, chainsaw, hockey stick and pickaxe.
- Getting drunk: pints, shots and cans, double vision, staggering, being sick, drinking contests, drink-driving, blackouts and hangovers.
- Gambling: roulette, fruit machine, blackjack, video poker, Crown and Anchor, Higher or Lower, greyhound racing at the bookies, scratchcards and Find the Lady.
- Random street encounters: muggings, pickpockets, stabbings, bag snatches, drunks, hustlers and the odd lucky find.
- Street Piano: a painted upright in Market Square (or straight from the menu) and a Piano Tiles style game with four lanes. 45 songs on four levels, from the Moonlight Sonata, Für Elise and Clair de Lune to the Ride of the Valkyries, Beethoven's Pathétique at drum-and-bass speed and two new ones, Blisters and Bin Day, played note by note, so a missed tile is a missing note. Pick what you play from 23 instruments (piano to bagpipes to rubber duck) and a band turns up to play the rest, every stroke and bow in time with its own notes. Tiles can follow your part or every instrument in the band, each with its own colour and picture; miss one and it drops out. The crowd dances to suit the song, holds up phones, starts a conga, throws coins or throws tomatoes. Practice, endless, one miss, jam and listen modes, and your own MP3 or MIDI files: small neural networks in the browser hear the notes and the drums in a recording and work out who is playing what, so the voice, bass, chords, kick, snare and hats all get tiles. You can add several songs at once, or a song pack: one MP3 that holds a set of songs with their tiles ready made. They stay in your own browser.
- Playing with friends (this version only): open a room with a name and a code, send the link, and up to eight of you share the town. See below.
- Extra modes: a sandbox with infinite money and no quests, a two-player side-on duel, an AI Lab where a neural network learns to fight from scratch, spinny wheels and games where you lose all your money, a model garage and a Sound Lab.

## Controls (keyboard and mouse)

WASD to move, the mouse to swing the sword (left button to grip, wheel for reach), E to talk or use, F to get in a car, M for the map, J for the journal, O for the phone, N to say something, G for a smoke grenade, Esc to pause. On phones and tablets the game shows touch controls. In a room, Y opens the chat, L the room, and hold N to talk once voice chat is on.

Street Piano: D F J K (or 1 2 3 4, or the arrow keys), one for each lane; on a phone, tap the lanes.

Saves, your trained AI, your songs and imported models are kept in your own browser on your own device.

## Playing with friends

On the main menu (or from the pause menu) choose **Play with friends**.

- **Open a room**: give it a name, choose how many can play (2 to 8), free roam or knockouts (first to 5, 10 or 20), and whether players can hurt each other. You get a six-character code and a link to send.
- **Join a room**: type the code or open the link.
- In town you see each other with names over your heads and on the map. You can fight side by side or each other, get in a friend's car as a passenger, take over a car they've left, and pick up a weapon they've dropped. People, traffic and police made by one player's game are there for everyone nearby, and time and weather follow the host.
- The room lists who's in and what they're up to: go to someone, mute them, or (the host) remove them, lock the room and change the rules. If the host leaves, whoever has been there longest takes over.
- Everyone keeps their own save, money, quests, shops and wanted level. Fires, gas leaks, disasters, the power station and the print works doors are worked out in each player's own game, so they aren't shared. Players only see each other in Muddleton, not abroad or in the piano, duel, casino and AI screens.

GitHub Pages can't run a game server, so there isn't one. Players find each other through two free public message servers on port 443 (mqtt.eclipseprojects.io and public.cloud.shiftr.io) and then connect straight to each other with WebRTC, using Google's and Cloudflare's STUN servers to find a way through home routers. Everything sent through the message servers is encrypted with a key made from the room code. If two players can't connect directly, the host passes their messages on; if that isn't possible either, they go through the message servers, which is jerkier. Those servers are run for free by other people and can be busy or down.

Because players connect directly, people in your room could work out your IP address. Tick **Hide my internet address** to send everything through the message servers instead. Only give a code to people you know.

**Voice chat** is off until you turn it on in the room: hold N to talk, or leave it on. Sound goes straight between players' browsers over the same private link, so there's no voice between two players who can't connect directly (their words still show up as writing if they've switched speech recognition on).

If you host your own copy and have a TURN server, add it to `ice` in `MP_CFG` in `index.html`.

## Hearing your own songs

Recordings are transcribed on your device by a C and WebAssembly rewrite of [Basic Pitch](https://github.com/spotify/basic-pitch) (Spotify, Apache License 2.0; the weights are Spotify's, stored as half floats), followed by small networks trained for this game on 1,215 made-up band recordings: two pick out the tune, two work out which kind of instrument played each note, and six find the kick, snare, hats, cymbals and toms. On seven songs held back from training (two mixes of each), 94 to 100% of tiles landed on a real note and about nine in ten were the right kind of instrument. Telling one tuned instrument from another is the weak spot: it can call a guitar keys. Nothing is uploaded.

## Understanding what you say

- Speech recognition runs in your browser, in `ear/ear.bin` (7 MB, fetched only when you switch voice on). Nothing you say is recorded or sent anywhere.
- The model is a 3.3-million-parameter Zipformer trained on GigaSpeech, from the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project (Apache License 2.0), run by [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT). The decoder that steers it towards the things people say in this game was written for it. Licences: `ear/LICENCES.txt`.
- Browsers only give a page the microphone over https (or on your own computer).

## People and surfaces

- People: adults from the [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), copyright (c) 2020 Microsoft, MIT Licence (`people/LICENSE.txt`), simplified and repacked.
- Brick, stone, roofs, roads, grass and leaves: photographs from [ambientCG](https://ambientcg.com) and [Poly Haven](https://polyhaven.com), CC0.
- How people walk, run, stand about and talk: motion capture from the same Rocketbox library (`mdl/moves.json`, MIT Licence, `mdl/LICENSE.txt`), turned into this game's own format in Blender.
- Explosions, fire, smoke, dust, blood splashes, vehicle bodies, shading and falling houses (the rest of `mdl`): simulated, modelled and baked in [Blender](https://www.blender.org) for this game.
- If the `people`, `mats` or `mdl` folder is missing, the game still runs, with its older drawn look.

## Sounds in Street Piano

- Piano: *Salamander Grand Piano* by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), trimmed and re-encoded.
- Drums, strings, brass, woodwind and percussion: *Virtuosity Drums* and *VSCO 2 Community Edition* by Versilian Studios, CC0.
- Harpsichord, music box, electric guitar, banjo, steel drum, accordion, bagpipes, choir, theremin, kazoo and duck: made from sine waves in the browser.
- Many of the scores come from public domain (CC0) editions at the [Mutopia Project](https://www.mutopiaproject.org/). The arrangements were made for this game.
