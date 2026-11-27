# Dev log

A dated record of what changed each day. The game lives in a Roblox place (the scripts are not in this repo), so this log and the screenshots are the public record of the work.

## 2026-11-27 (overnight run, saved, not published)
- **The most-seen block-built objects are gone.** I audited both venues for every visible object still made of plain blocks (224 groups) and ranked them by how often a player sees them. Then I replaced the ones that matter with Blender kits generated from scripts. The diner's front is now fluted stainless siding over red enamel, with a bullnose parapet, corner drums, a streamlined canopy and rooftop AC units. Also new: glass front doors with push bars (brass at the Lunaire), porthole café doors, a strap-hinged walk-in door, a breaker panel, CCTV cameras, a real broom, wire shelving and frosted sides of beef in the freezer, utility poles and a W-beam guard rail along Route 9. Every replaced block stays in the place, hidden, so no script lookup breaks, and each area can be undone on its own. ![The new diner front](screenshots/moonlite-facade.jpg)
- **Views out of the windows.** The diner's front windows looked onto parked cars and a black void; now an all-night gas station glows across Route 9. Its letters are neon tubes, not a sign texture, because I found that text surfaces don't render through the diner's glass. ![The gas station from the counter](screenshots/moonlite-gas-station.jpg) The Lunaire is on a hotel's top floor, so I built a seeded city for its east windows: 78 towers and about 1,900 lit windows in under 8,000 triangles. On storm nights, rain runs down the glass and lightning flashes behind the skyline. ![The city from the gallery](screenshots/lunaire-skyline.jpg)
- **Eight new anomalies built on the new art,** each with an obvious version for the first two nights and a subtle one after. At the diner: the gas station across the road goes dark, the beef in the freezer starts to swing, the sugar jars fill with something red, and the lamp in the lot leans toward the windows. At the Lunaire: the city blacks out except for one window with someone standing in it, a section of the gallery rail breaks away, the heat lamps over the pass swing and glow red, and the wine casks in the cellar pour onto the floor. The Journal now has 93 pages. ![The heat lamps, wrong](screenshots/heat-lamps-anomaly.jpg)
- **Week 6 (still hidden) got two more scares,** both harmless:
  - On the first night, for a few seconds, every guest and every crew member breathes out cold at once. That sets up a rule the tapes teach later: if you can see your breath, it's close.
  - On night 3, frost handprints with fingers far too long form on the outside of the shut walk-in door, as if pressed from inside. ![Pressed from inside](screenshots/frost-handprints.jpg)
  - Testing caught a bug: particle bursts fired by the server never reach players' screens, so the first version was invisible.
- **Four more Lost & Found items**, modelled from a script, one for each of Weeks 2–5, including Week 4's first Mythic: the rules from the Night Manager's board, orbiting your head.
- **Code health.** I profiled both venues under the automated test load. Server and client both hold a steady 60 fps, worst frames 47 ms and 21 ms. I also calibrated the script profiler against a known 200 ms loop, which showed its per-script numbers can't be trusted at this load. I made two small efficiency fixes anyway (rain on dry nights, mirrors you aren't looking at) and moved the helpers the two venues' anomaly modules had copied into one shared module.
- **Verification:** after every group of changes, the self-test played a full night at both venues, 26 checks (diner 8/8, Lunaire 18/18 across two weeks) with a clean console. Scripts were backed up inside the place before and after.
- **Later the same day:**
  - **Four more anomalies:**
    - At the diner, a security camera in the corner turns to follow whoever is nearest, with a blinking red record light. A thin black figure also clings to the utility pole across the road, outlined by the gas station's lights. ![Something on the pole](screenshots/pole-figure.jpg)
    - At the Lunaire, every table lamp burns icy blue, and frosted footprints walk out of the lift and stop in the middle of the foyer.
    - The Journal now has 97 pages.
  - **Two more Lost & Found Legendaries.** For Week 4, a stovepipe hat far too tall for any doorway. For Week 5, Mr. Grey's unanswered order: a ❓ bubble floating over a ticket spike. ![Too Tall](screenshots/too-tall-hat.jpg)
  - **A bug the new hat exposed:** the "wobble" effect tag had never worked. The importer quietly turned every wobble part into a googly-eye pupil. Now only the googly eyes get that, and wobble parts sway together from the hat's base.
  - **A leftover blockout fix:** the Lunaire's dumbwaiter shaft was still bright magenta from the blockout; it's dark concrete now.
  - **And four more:**
    - At the diner, the ceiling fan that hasn't worked in years spins up hard and rattles. It turns on a physics motor, so it stays smooth on every player's screen.
    - The cash register rings by itself and its drawer bangs open, throwing bills onto the floor. Later in the week, all you get is its NO SALE flag, up when nobody rang. ![No sale](screenshots/register-drawer.jpg)
    - At the Lunaire, the candelabra in private dining burns black and pours dark smoke. ![Black candles](screenshots/black-candles.jpg)
    - The trophy case frosts over from the inside.
    - The Journal now has 102 pages, including one Week 2 page that had been silently missing.
  - **Round five:**
    - At the diner, every ketchup-and-mustard caddy in the place turns up stacked two high on one booth table. ![Condiments](screenshots/condiments.jpg)
    - The Grand Lunaire's tables now carry brass number cards, one to eight. Some nights they all read 13. Later in the week it's only one. ![Table thirteen](screenshots/table-thirteen.jpg)
    - Both new pieces of decor (the table cards and the register's NO SALE flag) were modelled in Blender rather than built from blocks, in a headless script, 280 triangles for the pair.
  - **Small fixes:**
    - Week 5's order pad no longer slides under the answering-machine panel while a tape plays.
    - Sound captions name tonight's new sounds correctly; a reused bell sound would have read "door bell".
  - Self-test after each change: Lunaire 18/18, diner 8/8. The Journal is up to 104 pages.

## 2026-11-26 (overnight run, saved, not published)
- **A self-test for every week.** One debug command now plays a night of every week at the current venue (start, a serve, a report, a strike, a seated party at the Lunaire, the 3 AM hunt, a catch, dawn) and reports pass or fail for each step, plus any console errors. All five diner weeks take about three and a half minutes. I ran it after every group of changes: 40/40 at the diner and 18/18 at the Lunaire by the end.
- **Script backups inside the place file.** Studio can't send scripts out over HTTP, so a helper copies every script's source into the place itself (105 scripts, 1.3 MB). It can diff a backup against the live scripts and restore any one of them.
- **The Moonlite art pass.** The diner was still mostly built from plain blocks. Blender kits modelled earlier were imported and dressed into it one area at a time: a fluted stainless counter with a chrome foot rail, condiment caddies and a cake dome, cast-iron skillets on a pan rail, a 1950s wall clock and records, saucer lamps, basement crates and a coal bin, and an atomic starburst on the pylon sign. Anything a script looks up is hidden rather than removed, and paths were re-checked after each area. ![The new counter](screenshots/moonlite-counter-art.jpg)
- **Week 6 (still hidden):** played through nights 1-4 and fixed what felt unfair. The latch warning now reaches everyone, not just the players near the kitchen, and two heavy thumps from inside the walk-in warn that it's close. Also four authored scares, one a night, that are never dangerous: the door bulging, your own breath fogging in the locker room, a crew member's name in frost on the foyer mirror, and frost footprints that walk out of the walk-in and back. ![A name in frost](screenshots/freezer-frost-name.jpg)
- **Bigger parties** of three or four now take the banquet table in private dining, so one wrong guest can hide in a real group.
- **Content:** eight new anomalies, each with an obvious version for the first nights and a subtle one later. At the diner: the records swing off the wall, the staff photo hangs upside down, the plaque reads "CLOSED 1954", the neon moon spins. At the Lunaire: the specials board lists the staff, a bar stool lies on its side, the lobby roses die, a palm wilts. There are also eight more Lost & Found items for Weeks 2-5 (a painted grin, a little Moony hat, a generator backpack and others).
- **Journal margin notes.** Every one of the 81 journal pages now has a handwritten tip in the margin, as if left by whoever worked the shift before you. ![Margin notes in the journal](screenshots/journal-margin-notes.jpg)
- **The first ten minutes:**
  - On night 1 of every week, a couple of minutes in, the lights stutter. In Weeks 1 and 6, the hunter is standing at the far end of the room you're looking at, lit for less than half a second, and then it's gone. It's purely a scare: it can't catch you and there's nothing to report. ![The first glimpse (held still for the photo)](screenshots/first-glimpse.jpg)
  - A new player's first anomalous customer is now always one you can't miss (headless, a third arm, puppet strings...), and the quiet diner props wait until night 2.
  - The tutorial cards now follow the venue (the bar, the sauté station, the cellar) and were cut down.

## 2026-11-20 (overnight run, saved, not published)
- **An unattended overnight pass** over a queue I wrote beforehand. Highlights:
  - **New anomalies:** a leak spreading across the diner ceiling, handprints on the front window, and a lift indicator at the Lunaire that counts down to a basement that doesn't exist. Each one is obvious on early nights and subtle later. ![Handprints on the front window](screenshots/moonlite-window-hands.jpg)
  - **Lost & Found:** 8 new box items for Weeks 2–5, modelled in Blender from a script, so every week has something to chase. ![The new items on the reference rig](screenshots/lost-found-weeks-2-5.jpg)
  - **Retention:** a crew photo at dawn when a week is beaten, which is saved as a card in the Journal. Also a "Previously:" line on the clock-in card and a completion % per venue. ![The crew photo](screenshots/crew-photo.jpg)
  - **Accessibility:** sound captions with a direction arrow, and a reduce-flashing setting.
  - **Atmosphere:** passing cars (and one that parks and turns its lights off), rain on the glass, a counter radio, and the diner wearing down as the night goes on.
  - **Weeks 7 and 8:** design notes plus hidden skeletons for The Inspector (a rating card) and The Delivery Driver (a working knock system on the loading-dock door).
- **Bug sweep:** a scripted full night of every week at both venues, with 0 errors. Found and fixed along the way: hidden decor parts that sat at the world origin, and an unfinished week that showed on the title screen. The kitchen pans now hang where you can actually see them swing.

## 2026-11-16
- **Table service at the Lunaire (saved, not published).** The fine-dining venue no longer plays like the diner at a fancier bar. Decided today: this comes before the first Lunaire week's hunter.
  - Parties of one or two come up in the hotel lift and queue by the host stand asking to be seated. Hold E on them and they walk to their table and sit down. Wait too long and they leave.
  - Each course goes on the pass as its own ticket on gold paper, apart from the bar's: a main and a dessert on the first nights, then a starter as well from night 3. Guests eat between courses, and their patience pauses while a hunter is out.
  - You can carry two plates now. Serve a guest and they take their own dish off your tray; hand them the wrong one and they tell you so.
  - Pay is per plate, plus a bonus for everyone who served a table that left happy.
  - One guest in a party can be wrong. Report just that one: report a real guest and the whole table storms out.
  - ![A party seated at their table](screenshots/lunaire-table-service.jpg)
  - Bugs found while testing: guests sat about two studs above their chairs (the rig's pivot is near the feet, so they're now placed by the hip), and a party could hold its table forever if the shift ended under it.
  - Checked: the whole loop from the lift to the bill, a wrong guest reported, parties timing out at the stand and at the table (across a blackout), and serving through the real prompts. The diner still runs without any of it, with a clean console.
- **Week 6 story:** the "cold comes off at five" finale is dropped; that night needs a new ending, still to design.

## 2026-11-15
- **Lunaire supplies (saved, not published):** the second venue now has its own things to carry up from the cellar instead of the diner's cardboard boxes. An ice crate of prime cuts, a wine case, a ribboned pastry box and a crate of produce, plus the stock piles you grab them from (a pallet of wine cases, a baker's rack, a stack of produce crates). These were modelled on the evening of the 14th and checked today: I grabbed the produce crate in the cellar, carried it up and restocked the sauté range with it.
- **Art pass, sixth batch: cellar, coat check and back of house.** Eleven props, about 3,600 triangles, built headless from one script again.
  - The cellar's grey slabs are now 34 wine-rack modules full of bottles, with three big casks on cradles beside the stair, tasting barrels with a candle and glasses, caged lamps and pipes along the ceiling. ![The Lunaire cellar](screenshots/lunaire-cellar.jpg)
  - The coat check has brass rails of real coats under a hat shelf. Players can still hide among them, because the old blocks stay as invisible colliders.
  - The service corridor, staff hall, locker room and dock got plaster walls with a green dado, terracotta tile, enamel lamps and pipes, a notice board, a mop bucket, a delivery pallet and a hand truck. The office got the dining room's walnut wainscot. ![The service corridor](screenshots/lunaire-corridor.jpg)
  - Checks: the hunters still reach every room with the new furniture in the way, the 71 glowing parts all go dark in a blackout, and a Moonlite night afterwards ran with a clean console.
- **Small fixes:** two hint lines called the Lunaire "the diner", and the restock hint said "saute station" instead of "SAUTÉ range".
- Found, not fixed: the west hiding nook in the cellar is half blocked by the wine pallet (the smaller hunter size still gets in).
- **Art pass, seventh batch: lobby, foyer and hide-spot props.** Ten props: a deco elevator surround with a floor dial, buttoned velvet benches, brass posts with velvet ropes, a marble console with flowers, a menu easel, an umbrella stand, a bell for the coat check, frames for the dumbwaiter hatches, and a real canvas laundry cart for the hiding spot on the dock (it was a plain box). A burgundy runner now leads from the lift to the dining-room doors. ![The Lunaire lobby](screenshots/lunaire-lobby.jpg)
- **Three dishes got their own minigame** instead of reusing the station's:
  - Champagne foams. The foam hides the level and counts toward spilling, so you pour in bursts and let it settle on the line.
  - Crème brûlée: a torch sweeps across the custard on its own and you choose when it fires. Every part has to go golden and none may burn.
  - Chocolate soufflé: one press to take it out. Too early and it collapses, too late and it burns.
- **Fixed:** Space no longer makes your character jump while a cooking panel is open (it's the minigame key). The patty and soufflé graphic also sat on top of the dish name; the bar moved down.
- **The Lunaire tells its own story now.** Until today the new venue opened with the diner's roadside cinematic and Dolores telling you to keep the coffee hot.
  - Its own cold open: out of the hotel elevator, through the lobby doors, down the dining room to the bar. "The diner is closed for repairs. The owners have another place." Each venue now names the week that opens there, and the cinematic plays on that week's first night. ![The Lunaire cold open](screenshots/lunaire-cold-open.jpg)
  - Five answering-machine tapes for the first Lunaire week (the Freezer Thing): the walk-in stays shut, watch the gauge on the pass, and if you can see your own breath it isn't in the freezer anymore. These are a draft. The hunter isn't built yet, so the tapes will be adjusted to match it.
  - Checked both ways: the Lunaire plays the new opening and tape, and the Moonlite still plays its original ones.
- **Small things:** the stock tags at the Lunaire showed a burger, a coffee cup and a pie (now a steak, a wine glass and a custard), and the copper pans read as bright orange under the warm kitchen lamps, so they're a browner copper now.
- That closes the Lunaire art pass. I checked the last three items on the list before modelling them and none was needed: the office already had furniture, the back rooms already had ceilings, and the dumbwaiter car is sealed inside its shaft where nobody can see it. Next is the first Lunaire week itself.
- A note on process: the lobby batch and the three minigames were built at the end of one session that stopped before writing them up. The next session found them in the saved place, so it tested them before logging them: every new lobby prop is still walkable around for the hunters, all three minigames open and respond, and the console is clean. I haven't won them by hand (the test tools can't hold and release precisely).

## 2026-11-13 – 11-14
- **The Grand Lunaire blockout (saved, not published):** a second venue for weeks 6+. It's a fine-dining restaurant with a lobby, a dining room with a bar, a U-shaped gallery with two grand stairs and a curtained private box, a big kitchen, a locker room, an office, a loading dock and a wine cellar. A dumbwaiter links the kitchen pass, the gallery and the cellar.
  - Every hiding spot, camera and hunter route is set up there too. The game picks the venue from the week, so no gameplay code is duplicated.
- **Tested a full Week 1 night at the Lunaire in Studio:** customers queue at the bar; serving, reporting, the blackout and Walt's catch, hiding, the cameras, the dumbwaiter, the shift report and the crew cinematic all work. Every room is reachable for the hunters. Then I ran Week 1 at the Moonlite again to check nothing broke there (it didn't; the console was clean).
- **UI pass: simpler and calmer.**
  - One rule now clears the screen whenever a panel or cinematic is open: the top-left buttons and the key hints slide away, and during cinematics the clock bar lifts out too.
  - Key hints shrink to the three or four keys that matter right now, and only show while you're still learning.
  - The daily challenge became a small chip next to the other buttons that opens briefly when your progress moves.
  - The "NEXT" objective line fits its text and pops when it changes.
  - UI text uses the venue's name ("Grand Lunaire") instead of always saying Moonlite.
- **Bugs fixed:** player cards on the planning board flickered (they were rebuilt on every refresh); hiding when the shift ended left you stuck in the hide view; the linen cart said "In the dumpster"; the planning-board camera sat behind the wall at the Lunaire; award titles on the shift report were squashed to unreadable.
- **Lunaire art pass, first batch (14 Nov, saved, not published):** modelled a dining-room kit in Blender from a small Python helper library: round table with a draped cloth and candle lamp, upholstered chair, bar stool, brass chandelier with crystal drops, deco wall sconce, bottle rows, marble column, panelled bar front with a foot rail, and a balustrade module. Nine props, about 5,100 triangles, no textures (parts are coloured by name in Studio).
  - A placement script dresses the blockout: it hides the grey-box parts a mesh replaces but keeps them as colliders, so gameplay code is untouched and the whole pass can be undone in one call. Sconces are ray-cast onto the walls, and glowing parts go dark in a blackout like the real lamps.
  - Played a Week 1 shift there to check it: customers at the bar, console clean.
  - Second batch the same day: wood wainscot and a deco frieze tiled along the walls (each tile is ray-checked so doorways are skipped), a sunburst ceiling rose with coffer beams, a brass frame for the back-bar mirror, a host stand, a grand piano with its lid propped open, drapes on the tall windows and potted palms. About 2,500 more triangles. The hunters still reach every part of the room with the new columns and piano in the way.
  - Third batch: stepped glass pendant lamps for the smaller rooms, and a private dining room with a ten-seat banquet table (candelabra, a bowl of roses), emerald chairs, dark green walls and a rug. The foyer and lobby got marble floors and panelling, and the display case now holds trophies and vintage bottles. A blackout test confirmed every glowing part goes dark and comes back with the real lamps.
  - Fourth batch (kitchen, pass and private box): a sauté range with copper pans, a pastry case with a tiered cake, steel pass counters with copper heat lamps, a prep island, a hanging pot rack, wire shelving, a dish sink, green enamel lamps, and velvet armchairs with a champagne table for the private box. Eleven props, about 7,000 triangles. This batch was built by running Blender headless from the command line (build, preview renders and export in one script). The hunters still reach every station around the new furniture. ![The Lunaire kitchen](screenshots/lunaire-kitchen.jpg)
- **Cooking at the Lunaire (14 Nov, saved, not published):** the second venue now has its own menu. Eleven fine-dining dishes (filet mignon, grilled lobster, truffle risotto, champagne, crème brûlée and so on) replace the diner food there, with their own order lines, plate models, ticket text and icons. The menu is picked from the venue in one place, so the rest of the game didn't need to know.
  - **New station: the sauté range**, with a new minigame. Hold for heat, let go to cool, and keep the needle inside a drifting green band until the dish is done. I tuned the numbers by simulating players with different reaction times before trying it by hand: the first version failed an average player more than half the time, the tuned one almost never does but still makes "perfect" hard. It uses fresh produce, restocked from a crate in the cellar. ![The sauté minigame](screenshots/saute-minigame.jpg)
  - Regulars written for the diner order the nearest Lunaire dish when they visit there (Lou's cheeseburger becomes the filet).
  - Checked the Moonlite afterwards: same three stations and menu as before, console clean.
- Still to do: more art batches (back of house, cellar); the sauté success path was only tested by forcing a result, since I can't play a hold-and-release game precisely through the test tools. Tested solo only.

## 2026-11-12
- **Published.** Everything since 8 Nov is now live: the polish and UI passes, the Blender accessories, Lost & Found, and the co-op and retention pass. Before publishing, I ran one night of each week (1–5) and opened a loot box in Studio; the console was clean. One small fix shipped with it: a debug-only crash when an event was forced before the shift had started.
- **Venue layer (published the same afternoon):** groundwork for The Grand Lunaire. Every diner position that was typed into the scripts now lives in one data module. That covers customer and event routes, hunter patrols, hiding and supply spots, the break room, and the cold-open and title-screen camera shots. A second venue can plug in without touching gameplay code.
  - Stations and hiding spots are now found by tag instead of by name. Each week names its venue, and a small service tracks the current one.
  - The five slightly different "which room am I in" checks are now one shared definition. It gives the same answer as the old code at all 62,560 test points.
  - No gameplay change: every script was tested in Studio right after it was switched, then all five weeks were run again at the end.
- Fixed an older bug found while testing: the "something changed" light flicker switched every lamp back on, even mid-blackout or in Week 3's dark rooms. Lamps that have lost power now stay dark. Also fixed the trash prompt sometimes landing on the wrong part of the dumpster.

## 2026-11-11
- **Blender is now wired to Claude Code** (Blender MCP add-on on localhost, plus a small socket client as a fallback). Every model is built from a script, checked from several angles, and exported in one FBX for Roblox.
- **Accessories remodelled in Blender:** 44 items (hats, face, body, waist and back slots), 16.9k triangles in total. They are coloured by part name in Studio, with no textures.
  - New props: the Lost & Found shelf, the four loot boxes, and a new body for the Night Manager.
- **Lost & Found boxes (saved in the place, not published yet):** spend personal pay on four boxes ($150–$2,500) with six rarities.
  - The server rolls. Pity guarantees a good pull every 8–10 boxes, duplicates turn into scrap, and scrap buys anything except Mythics.
  - Each week's items start dropping once the crew reaches that week.
  - The opening screen: the glow climbs through the rarity colours, sometimes fakes you out and then jumps, then the lid pops. Rare pulls get confetti, Mythics get thunder and a red screen. Open 5 saves the best for last. The crew gets a toast when someone pulls something good.
  - A new Back slot in the wardrobe.
- Tested in Roblox Studio: 5,000 simulated opens per box match the odds table, and a real Open 5 charged and saved correctly. Two bugs were found and fixed on the way: good items were unreachable for new players, and pity never reset.

- **Later the same day: the Blender models are in the game.** All 44 accessories, the Lost & Found shelf, the four boxes and the Night Manager's new body were imported and checked on the real character.
  - Fixed a rig quirk on the way: chest items were snapping to a bone inside the torso, so accessories now use their own attachment points.

- **Evening: co-op and retention pass (saved in the place, not published yet):**
  - **Second opinions:** if a crewmate pinged a customer or object before you report it, a right call pays them too, and a wrong one costs only half a strike.
  - **Spectating:** when a hunter catches you and a crewmate is still up, you sit out the hunt on the break-room couch and watch your friends. You can switch between them and shout a warning ("Look behind you!", "Hide!").
  - **Crew-size scaling:** solo shifts are gentler (slower customers, more patience, more time to spot changes) and full crews get a busier diner.
  - **Role abilities, plus a new Host role:** the Cook's food goes bad half as often, the Watcher senses new anomalies, the Janitor moves faster, and the Host seats people faster and keeps them patient.
  - **Named regulars:** Lou the trucker and June the nurse join Mr. Grey, each with a usual order and lines that change night to night. Late in the week, one of them may come in as a copy that gets its line wrong.
  - **Cold open:** the very first shift opens on a short, skippable cinematic of the diner at night.
  - **Daily challenge:** one shared goal a day, with a HUD pill and a reward.
  - **Crew names:** pick one from two word lists at the cork board ("The Greasy Coffee Goblins"). It shows on the clock-in card, the shift report, the tally board and the crew cinematic.
- Wrote a design plan for weeks 6+: a bigger fine-dining venue, The Grand Lunaire.
- Tested solo in Roblox Studio. The multiplayer parts (backed reports, spectating friends) were checked with stand-ins, not with real second players.

![Lost & Found shop](screenshots/lost-and-found-shop.jpg)
![Opening five boxes](screenshots/lost-and-found-open5.jpg)
![Accessories fit check](screenshots/accessories-fit.jpg)
![The Night Manager's new body](screenshots/night-manager-mesh.jpg)
![Cold open](screenshots/cold-open.jpg)
![Named regulars](screenshots/named-regulars.jpg)
![Half strike on the tally board](screenshots/half-strike-tally.jpg)

## 2026-11-09
- **Overnight polish pass (saved in the place, not published yet):**
  - **Goofy body language:** a procedural animation layer on top of the normal animations, for every player and customer.
    - Interactions get a reaction: poke, grab, shove a door, crank a breaker, scrub, dive into a hiding spot, tear a note and more.
    - Outcomes too: a bow on a serve, a chef's kiss on a perfect dish, a facepalm on a wrong report, a cough on a burnt grill, a fist pump on a catch.
    - Carrying poses (hugging a supply box, a careful waiter with a plate), tiptoeing and trembling during blackouts, idle fidgets, and the crew dances when a night is survived.
  - **Emotes:** press B, then 1–6, for wave, point, cheer, shrug, facepalm or dance.
  - **Customers with moods:** they cross their arms and tap a foot when impatient, cheer when served, and huff off ("Rude.") when wrongly reported. Normal customers make small talk.
  - **New anomalies:** The Twist (legs on backwards, moonwalks in), The Copycat (a copy of one of your crew), The Trail (wet red footprints from the door), and Order Up (a ticket on the rail for one of the crew, "medium rare").
  - **Order tickets:** each order hangs on a ticket rail in the kitchen and is stamped PAID, VOID or WALKED when the customer leaves.
  - **Reported anomalies** dissolve into black smoke with a sucked-in whoosh.
  - **Shift report:** prints like a receipt line by line, a grade stamp slams down, and crew awards show who did what (Employee of the Night, Eagle Eye, Head Chef, Lifesaver, Broom Menace, Snack Time).
- Tested in Roblox Studio. Not everything was checked by eye: the PAID/VOID/WALKED drop animation and the longer smoke were not screenshotted.

![Shift report](screenshots/shift-report-receipt.jpg)
![Ticket rail](screenshots/ticket-rail.jpg)
![Customer huff](screenshots/customer-huff.jpg)
![Emote strip](screenshots/emote-strip.jpg)
![Shrug emote](screenshots/shrug-emote.jpg)

## 2026-11-08
- **UI pass (saved in the place, not published yet):**
  - **Shared design system:** a `UIKit` module (colours, fonts, key labels, hover effects, tooltips) used across the HUD.
  - **HUD:**
    - New status bar: night, weekday, clock, strike boxes, shift progress.
    - Messages show as a centred card and queue up.
    - The last strike's reason stays on screen for 12 s.
    - The key-hint row only lists keys that work this week.
    - One button row at the top left: journal, notebook, role, help, settings.
  - **Custom prompt cards:** a key label, a hold-progress fill and a red style for Report. Click or tap to hold also works.
  - **Order bubbles:** they shrink and sit lower when you are at the counter, and the clock bar fades if a bubble is behind it.
  - **Tutorial:** rebuilt as a 7-page card with progress dots and Back/Next (keyboard works too).
  - **Journal:** filter tabs with counts and a progress bar. Caught pages are listed first, and it no longer sits under the HUD.
  - **Settings:** grouped sections and switches, plus a new Objective hints option (Auto / On / Off).
  - **Cooking stations:** dishes customers are waiting on are highlighted with a count, and the panel fits its contents. The pour button no longer covers the hint text.
- **Polish pass:**
  - **Week 5:** fake notes are written in pencil on paler paper, and the tape and cork board hint at it.
  - **Week 5:** Mr. Grey looks visibly worse after each wrong dish.
  - **Week 3:** a 25 s grace period at the start of each night, so idle players aren't grabbed during the intro tape.
  - **Week 4:** the rule notes show their first words when you aim at them.
  - **Clock-in card:** shows the week's goal first.
  - **Regression run:** Week 1 night 1, Week 2 night 3, Weeks 3–5 including the night-5 finales. The console is clean apart from the expected Studio DataStore notice.
- **Known issue:** before a Week 4 shift starts, the rules board shows placeholder text.

## 2026-11-06
- **Week 2 (Moony) redesign:**
  - A "restlessness" meter replaces the old always-watch rule. It fills while nobody looks at him and escalates through turning, a scary face, creaks, moving closer, then a hunt.
  - Scheduled hunts, synced blinks and staring fatigue.
  - Footprints, and a shared Polaroid camera whose flash freezes him.
- **Week 3 "Lights Out" playable:**
  - Diner lighting zones, scheduled outages, and a generator you refuel with carried fuel.
  - Lanterns you carry and place, and a darkness "exposure" meter that grabs players who stay in the dark.
  - A night-5 finale.
- **Week 4 "The Night Manager" playable:**
  - A tall faceless figure walks rounds and checks nine house rules.
  - Some rules on the board are fakes; tear the right one down for a bonus.
  - Surprise inspections, and a night-5 finale.
- **Week 5 "The Regular" playable:**
  - A regular orders "the usual". Clue notes, some of them lies, hide around the diner.
  - Each wrong dish makes him worse; three and he stands up.
- **Shared systems:**
  - Shift lighting acts (colour by hour, dawn birds and bell).
  - A chalk tally board for strikes.
  - Context pings (Q) on customers, props and stations.
  - The break cinematic now plays once per break.
- **Fixes:**
  - Moony could never follow players into the kitchen: his pathfinding height was taller than the doorway.
  - The Union Rep upgrade's fourth strike now works.
  - Leaderstats now appear for players who joined early.
- A checkpoint build was published to Roblox that night.

## 2026-11-04 – 11-05
- Wrote design plans for Week 2 (Moony), Week 3 (Lights Out) and Weeks 4–9, plus a core gameplay and immersion improvement plan with prioritised quick wins.

## 2026-11-03
- **Base game fixes and content:**
  - The front door bar no longer gets stuck.
  - Bad-food streak protection, so you don't get several bad dishes in a row.
  - Food anomalies are clearer.
  - Order icons on customer bubbles.
  - Walt no longer walks through walls (door pathfinding modifiers).
  - The basement stairs are fixed.
- **New customer anomalies:** headless, puppet, black tears, spinning head, glitch, two heads, and others. The existing ones are stronger.
- **Getting caught:** a scream-face close-up and a ragdoll.
- **Cameras:** Walt is seen crossing the parking lot before a blackout, and a radio can lure him away.
- **Hiding spots:** dumpster, phone booth and coal bin.
- **Break room and co-op:**
  - The crew sits down together to pause, with an "assembled" cinematic and custom sitting poses.
  - A shared Crew Fund and a vote-and-raffle for team upgrades, on a cork-board plan screen.
  - Coffee slows the minigame bars down.
  - A secret broom.
- **Weeks as levels:**
  - The week list, a hunter proxy, trophies and the week picker.
  - Week 2 (Moony) built, including the Blender model, the watched check and a sanity meter.
- Moony and an extra-arm anomaly were modelled in Blender.

## 2026-11-02
- Wrote the game design document.
- The core game was already in place by then:
  - Customers and orders, three cooking minigames, anomalies and reporting.
  - Walt and the blackouts, five nights, and story tapes.
  - The journal, the notebook ending, wardrobe cosmetics and the co-op lobby.
