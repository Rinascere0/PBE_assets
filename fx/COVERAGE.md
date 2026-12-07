# Coverage: the moves of Pokemon_Battle_Env and the clips in `fx/`

Written by `tools/anim_import.py` of [Pokemon_Battle_Env](https://github.com/Rinascere0/Pokemon_Battle_Env) with `index.json`: a report of that run, of the engine's move table as the tool read it.

**Clips.** 1167: 790 moves (296 of them also with the animation made for the other side) and 81 common ones.

**The moves of the engine.** It has 860; 790 of them (91.9 %) have a clip here; the page shows the other 70 itself, as a lunge and an impact in the move's type's colour:

`10000000voltthunderbolt` (10,000,000 Volt Thunderbolt) `ConfusionHit` (ConfusionHit) `baddybad` (Baddy Bad) `bouncybubble` (Bouncy Bubble) `buzzybuzz` (Buzzy Buzz) `conversion2` (Conversion ex) `floatyfall` (Floaty Fall) `freezyfrost` (Freezy Frost) `glitzyglow` (Glitzy Glow) `gmaxbefuddle` (G-Max Befuddle) `gmaxcannonade` (G-Max Cannonade) `gmaxcentiferno` (G-Max Centiferno) `gmaxchistrike` (G-Max Chi Strike) `gmaxcuddle` (G-Max Cuddle) `gmaxdepletion` (G-Max Depletion) `gmaxdrumsolo` (G-Max Drum Solo) `gmaxfinale` (G-Max Finale) `gmaxfireball` (G-Max Fireball) `gmaxfoamburst` (G-Max Foam Burst) `gmaxgoldrush` (G-Max Gold Rush) `gmaxgravitas` (G-Max Gravitas) `gmaxhydrosnipe` (G-Max Hydrosnipe) `gmaxmalodor` (G-Max Malodor) `gmaxmeltdown` (G-Max Meltdown) `gmaxoneblow` (G-Max One Blow) `gmaxrapidflow` (G-Max Rapid Flow) `gmaxreplenish` (G-Max Replenish) `gmaxresonance` (G-Max Resonance) `gmaxsandblast` (G-Max Sandblast) `gmaxsmite` (G-Max Smite) `gmaxsnooze` (G-Max Snooze) `gmaxsteelsurge` (G-Max Steelsurge) `gmaxstonesurge` (G-Max Stonesurge) `gmaxstunshock` (G-Max Stun Shock) `gmaxsweetness` (G-Max Sweetness) `gmaxtartness` (G-Max Tartness) `gmaxterror` (G-Max Terror) `gmaxvinelash` (G-Max Vine Lash) `gmaxvolcalith` (G-Max Volcalith) `gmaxvoltcrash` (G-Max Volt Crash) `gmaxwildfire` (G-Max Wildfire) `gmaxwindrage` (G-Max Wind Rage) `maxairstream` (Max Airstream) `maxdarkness` (Max Darkness) `maxflare` (Max Flare) `maxflutterby` (Max Flutterby) `maxgeyser` (Max Geyser) `maxguard` (Max Guard) `maxhailstorm` (Max Hailstorm) `maxknuckle` (Max Knuckle) `maxlightning` (Max Lightning) `maxmindstorm` (Max Mindstorm) `maxooze` (Max Ooze) `maxovergrowth` (Max Overgrowth) `maxphantasm` (Max Phantasm) `maxquake` (Max Quake) `maxrockfall` (Max Rockfall) `maxstarfall` (Max Starfall) `maxsteelspike` (Max Steelspike) `maxstrike` (Max Strike) `maxwyrmwind` (Max Wyrmwind) `paleowave` (Paleo Wave) `pikapapow` (Pika Papow) `sappyseed` (Sappy Seed) `shadowstrike` (Shadow Strike) `sizzlyslide` (Sizzly Slide) `sparklyswirl` (Sparkly Swirl) `splishysplash` (Splishy Splash) `veeveevolley` (Veevee Volley) `zippyzap` (Zippy Zap).

**The preset teams.** The 500 teams of `team/` carry 292 ways of writing a move (a Hidden Power by its type is one each); 292 of them (100.0 %) have a clip here.

**The common animations**, the events of the engine that play them (`main/beats.py`: a status as `status: burned`, a stat change as `+1`; an event the engine does not have is not listed), and how one that is a weather or a terrain stays on the field while it lasts:

| clip | frames | lands on | played by | stays on the field |
|---|---|---|---|---|
| `common:attract` | 18 | 9 | -- | -- |
| `common:banefulbunker` | 32 | 12 | -- | -- |
| `common:bide` | 24 | 15 | -- | -- |
| `common:bind` | 17 | 3 | `+partiallytrapped` | -- |
| `common:burn` | 7 | 3 | `status: burned`, `+brn`, `flameorb` | -- |
| `common:clamp` | 15 | 5 | -- | -- |
| `common:confusion` | 17 | 8 | `confusion` | -- |
| `common:covet` | 19 | 9 | -- | -- |
| `common:craftyshield` | 22 | 11 | `+craftyshield` | -- |
| `common:curse` | 30 | 10 | -- | -- |
| `common:cursenoghost` | 31 | 29 | -- | -- |
| `common:digcharging` | 23 | 22 | -- | -- |
| `common:divecharging` | 18 | 6 | -- | -- |
| `common:drowsy` | 18 | 9 | -- | -- |
| `common:eatberry` | 22 | 4 | `use_item` | -- |
| `common:electricterrain` | 25 | 19 | `electricterrain` | frames 3 to 23 over and over; the planes of frame 13 kept at 20 % |
| `common:fadein` | 10 | 1 | -- | -- |
| `common:fadeout` | 10 | 1 | -- | -- |
| `common:firespin` | 40 | 2 | -- | -- |
| `common:focuspunch` | 32 | 3 | -- | -- |
| `common:frostbite` | 8 | 4 | -- | -- |
| `common:frozen` | 8 | 4 | `status: frozen` | -- |
| `common:glitcht` | 40 | 21 | -- | -- |
| `common:grassyterrain` | 43 | 6 | `grassyterrain` | frames 9 to 31 over and over; the planes of frame 25 kept at 22 % |
| `common:hail` | 30 | 5 | `hail` | frames 4 to 27 over and over; the planes of frame 10 kept at 35 % |
| `common:harshsun` | 34 | 15 | -- | -- |
| `common:healingwish` | 23 | 20 | `+healingwish` | -- |
| `common:healthdown` | 8 | 2 | `+hail`, `+Sandstorm`, `-blacksludge`, `-dryskin`, `solarpower`, `+nightmare`, `+confusion`, `+roughskin`, `+ironbarbs`, `rockyhelmet`, `recoil` | -- |
| `common:healthup` | 10 | 2 | `heal`, `+wish`, `+blacksludge`, `+raindish`, `+icebody`, `+dryskin`, `+grassyterrain`, `leftovers`, `shellbell` | -- |
| `common:heavyrain` | 35 | 1 | -- | -- |
| `common:illusion` | 21 | 1 | -- | -- |
| `common:infestation` | 17 | 8 | -- | -- |
| `common:kingsshield` | 21 | 20 | -- | -- |
| `common:leechseed` | 17 | 1 | `+leechseed` | -- |
| `common:levelup` | 9 | 7 | -- | -- |
| `common:lunardance` | 20 | 18 | `+lunardance` | -- |
| `common:magmastorm` | 24 | 7 | -- | -- |
| `common:megaevolution` | 43 | 7 | `mega` | -- |
| `common:megaevolution2` | 24 | 23 | -- | -- |
| `common:mistyterrain` | 30 | 28 | `mistyterrain` | the planes of frame 20 kept at 25 % |
| `common:obstruct` | 15 | 7 | -- | -- |
| `common:octolock` | 12 | 1 | -- | -- |
| `common:paralysis` | 13 | 1 | `status: paralysed` | -- |
| `common:parentalbound` | 7 | 1 | -- | -- |
| `common:poison` | 20 | 1 | `status: poisoned`, `+psn` | -- |
| `common:powder` | 21 | 4 | -- | -- |
| `common:primalgroudon` | 43 | 7 | -- | -- |
| `common:primalgroudon2` | 24 | 23 | -- | -- |
| `common:primalkyogre` | 43 | 7 | -- | -- |
| `common:primalkyogre2` | 24 | 23 | -- | -- |
| `common:protect` | 17 | 8 | `+protect`, `zprotect`, `protect` | -- |
| `common:psychicterrain` | 43 | 4 | `psychicterrain` | frames 29 to 34 over and over; the planes of frame 33 kept at 25 % |
| `common:pulseevolution` | 43 | 7 | -- | -- |
| `common:quickguard` | 23 | 11 | `+quickguard` | -- |
| `common:rain` | 30 | 3 | `RainDance` | frames 0 to 30 over and over; a tint |
| `common:rainbowt` | 20 | 10 | -- | -- |
| `common:saltcure` | 10 | 5 | -- | -- |
| `common:sandstorm` | 20 | 10 | `Sandstorm` | the planes of frame 10 kept; the plane blown 25 pixels a frame |
| `common:sandtomb` | 24 | 12 | -- | -- |
| `common:shelltrap` | 17 | 1 | -- | -- |
| `common:shiny` | 11 | 1 | -- | -- |
| `common:skydropcharging` | 24 | 13 | -- | -- |
| `common:sleep` | 18 | 9 | `status: asleep` | -- |
| `common:snaptrap` | 10 | 9 | -- | -- |
| `common:snow` | 30 | 5 | -- | -- |
| `common:spikyshield` | 15 | 14 | -- | -- |
| `common:statdown` | 20 | 10 | `-1`, `-2`, `-3` | -- |
| `common:statup` | 20 | 10 | `+1`, `+2`, `+3`, `+6` | -- |
| `common:strongwinds` | 70 | 9 | -- | -- |
| `common:sun` | 15 | 7 | `sunnyday` | the planes of frame 8 kept at 35 % |
| `common:supremeoverlord` | 15 | 7 | -- | -- |
| `common:thundercage` | 16 | 7 | -- | -- |
| `common:toxic` | 16 | 15 | `status: badly poisoned`, `toxicorb` | -- |
| `common:ultraburst` | 43 | 7 | -- | -- |
| `common:ultraburst2` | 24 | 23 | -- | -- |
| `common:useitem` | 24 | 12 | `knockoff`, `trick`, `burn_item` | -- |
| `common:whirlpool` | 17 | 1 | -- | -- |
| `common:wideguard` | 12 | 12 | -- | -- |
| `common:wind` | 40 | 20 | -- | -- |
| `common:wrap` | 17 | 3 | -- | -- |
| `common:zpower` | 37 | 34 | `zmove` | -- |
