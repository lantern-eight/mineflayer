# This Fork

`lantern-eight/mineflayer` is a fork of [PrismarineJS/mineflayer](https://github.com/PrismarineJS/mineflayer)
kept for the [Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a
Minecraft AI player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet:
Minecraft 26.3 and 26.4, Pix3lPirat3's Bedrock Edition adapter, our fixes to that adapter, and a few fixes of our own.
Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `5a252e6` (release 4.39.0 and the fixes after it), because that is where
suisarbre's 26.3 pull request starts, and the Bedrock adapter is merged on top of that. Release 4.39.1
(`34bcfd2`, one team fix) came out after, and is not merged yet. Both editions run on the same code: the
edition picks its plugins (`lib/plugins` for Java, `lib/bedrock_plugins` for Bedrock), and the adapter changes
little on the Java side (it moves chat patterns and skin parsing into shared files).

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from upstream `master`, offered upstream as a pull request |
| `bedrock-fix/<name>` | One fix to Pix3lPirat3's `feat/bedrock-edition-adapter`, cut from it, offered to it as a pull request there. Some build on another (the table says which) |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Minecraft 26.3: the generated protocol update, plus the teleport answer, the stepped entity-move shape, the shifted player-action ids and no doubled position packet on a teleport tick | @suisarbre's PR, head `ad4af12`, which combines `master` with [#4124](https://github.com/PrismarineJS/mineflayer/pull/4124) (the `pc26_3` update), [#4125](https://github.com/PrismarineJS/mineflayer/pull/4125), [#4144](https://github.com/PrismarineJS/mineflayer/pull/4144), [#4146](https://github.com/PrismarineJS/mineflayer/pull/4146) (@DallasCarraher) and [#4194](https://github.com/PrismarineJS/mineflayer/pull/4194) (@GerwinVerkerk), and adds its own punch, wake, teleport and particle fixes | [#4206](https://github.com/PrismarineJS/mineflayer/pull/4206) open; the five it combines are open too | Java | A release has 26.3 |
| Each window keeps its own `stateId`, `closeWindow(null)` does nothing instead of throwing, and a respawn closes the open window, as the vanilla client does | @u9g's PR, three commits (same content as head `2ccfe85`) | [#4103](https://github.com/PrismarineJS/mineflayer/pull/4103) open | both | A release has #4103 |
| A dig finishes when its block turns into water (ice over water, a waterlogged block), not only air, instead of being aborted after five seconds | Our fix `fix/dig-done-when-block-changes`. The code here equals the PR's head `01f2d61`; the PR has since only reworded a comment and made the external test wait for the ice to come back first | [#4257](https://github.com/PrismarineJS/mineflayer/pull/4257) open | Java | A release has #4257 |
| Minecraft 26.4, and what a bot does after login on 26.3 and 26.4: the sign text slot, the explosion's sound, particle and knock-back packets, the camera entity, death location, jukebox windows, clicks that claim slots by hash, world clocks by name. Where it re-does a piece of the 26.3 row above (teleport answer, entity-move steps, swing) the code is this pull request's, with our comments and our wake and effects fixes kept. It also fixes, from 1.21.9 on, entity velocities read 8000 times too small | @NextdoorPsycho's PR, head `9257eb2`, which contains [#4261](https://github.com/PrismarineJS/mineflayer/pull/4261) (`6b9cbb1`, the 26.4 bot). Its `package.json` (tarball pins of the author's library forks) is not taken | [#4263](https://github.com/PrismarineJS/mineflayer/pull/4263) open; #4261 open | Java | A release has 26.4 |
| `entitySwingArm` tells the main hand from the off hand on 26.4, where the protocol data names the hand instead of numbering it | Our fix `fix/264-swing-hand-name`, cut from #4263's head `9257eb2` | Not offered: @VasilisDragon gave the same change in [#4263](https://github.com/PrismarineJS/mineflayer/pull/4263)'s comments | Java | #4263 reads the hand by name, or a release does |
| A player leaving a bed gives one `entityWake` (and one `wake` for the bot), not two: the wake-up animation takes the sleeper off the list the pose change checks | Our fix `fix/264-wake-once`, cut from `integration`: it needs #4206's pose check and #4263's animation ids | Not offered: neither pull request has the double alone on 26.3; older versions with #4206 do, where @rom1504's review of [#4206](https://github.com/PrismarineJS/mineflayer/pull/4206) reports it and @VasilisDragon's [suisarbre/mineflayer#1](https://github.com/suisarbre/mineflayer/pull/1) (open, to #4206's branch) fixes it | Java | #4206 and #4263 are in a release and report one wake |
| The internal tests expect what #4263 does: from 26.3 a teleport answered by `teleport_confirm` alone and no swing after a use, and from 1.21.2 a teleport's velocity applied (the tests now send one) | Our fix `fix/264-internal-tests`, cut from `integration`: #4263 leaves `test/internalTest.js` untouched, and ours has the 26.3 cases | [VolmitSoftware/mineflayer#1](https://github.com/VolmitSoftware/mineflayer/pull/1) open, to the branch of [#4263](https://github.com/PrismarineJS/mineflayer/pull/4263): the same tests cut from its head as `offer/264-internal-tests` | Java | #4263 updates the tests, or a release does |
| A respawn drops the bot's effects; the server sends again only the ones the player keeps | Our fix `fix/effects-end-on-respawn` | [#4262](https://github.com/PrismarineJS/mineflayer/pull/4262) open | both | A release has #4262 |
| Plugins are in place before the server's first packet can be read, so none is lost: a bot whose `login` packet came at once missed it. With it, the internal test of a rotation after a queued teleport counts only the teleport's own answer | @u9g's PRs, head `bc6822f` (#4191, on top of #4177) | [#4177](https://github.com/PrismarineJS/mineflayer/pull/4177) and [#4191](https://github.com/PrismarineJS/mineflayer/pull/4191) open | both | A release has both |
| The packet trace says where it goes on stderr, so the trace test can read its child's stdout | Our fix `fix/trace-test-stdout`, taken by `take/trace-test-stdout` | [#4282](https://github.com/PrismarineJS/mineflayer/pull/4282) open | tests only | A release has it |
| `_syncWindow` stops waiting for a window's contents when that window closes, with an error that says so. A craft whose table was closed partway, to stop it or by a respawn, hung for 20 seconds first. Nor does a craft close a table that is closed already: the second close was sent to the server too, and made the bot forget a window opened since | Our fix `fix/sync-ends-with-window`, taken by `take/sync-ends-with-window` | [#4288](https://github.com/PrismarineJS/mineflayer/pull/4288) open | Java | A release has it |
| A craft whose window closes ends there. It went on clicking, in the player's own inventory, and could loop on the closed window's cursor without ever waiting, until the process was out of memory (a death partway through a craft at a table, once in about 24) | Our fix `fix/clicks-end-with-window`, taken by `take/clicks-end-with-window` | [#4289](https://github.com/PrismarineJS/mineflayer/pull/4289) open | Java | A release has it |
| A look that isn't forced ends once the server has been told the pitch too, not the yaw alone. `bot.look` came back a tick after a turn far up or down, with the server still at the old pitch, and what was placed next was turned by that: a barrel placed looking down faced sideways | Our fix `fix/look-waits-for-pitch`, taken by `take/look-waits-for-pitch` | Not offered yet | Java | A release has it |
| After a respawn the bot holds the first hotbar slot, and tells the server so, as the vanilla client does. The server puts that slot in the hand of a player who died and doesn't say so; the bot kept to the slot it had, and what it placed, used or hit with next came out of the first one | Our fix `fix/first-slot-after-respawn`, taken by `take/first-slot-after-respawn` | [#4301](https://github.com/PrismarineJS/mineflayer/pull/4301) open | Java | A release has it |
| An entity's attributes are kept by their registry name too (`minecraft:movement_speed` beside `generic.movement_speed`), which is what prismarine-physics looks up: until then a player's speed attribute was never found, and Speed, Slowness, Soul Speed and freezing changed nothing | @iiroak's PR, head `b026de38`, and our fix for its crash on joining 1.20.2 to 1.20.4 (`fix/attributes-by-registry-name`), taken by `take/attributes-by-registry-name` | [#3950](https://github.com/PrismarineJS/mineflayer/pull/3950) open. Our fix to it is not offered: @VasilisDragon gave the same change in its comments | Java | A release has both |
| The Bedrock Edition adapter: `createBot({ edition: 'bedrock' })` runs the same bot API over bedrock-protocol | Pix3lPirat3's `feat/bedrock-edition-adapter`, merged at its head `b24015a` | Not a pull request yet: [#4145](https://github.com/PrismarineJS/mineflayer/issues/4145) (issue, open) plans it in slices | Bedrock | mineflayer releases the adapter |
| Our fixes to the adapter, #1 to #47 | `bedrock-fix/*`, table below | Pull requests to Pix3lPirat3's branch, all open | Bedrock | Each is merged into the adapter, and the adapter into a release |

Not here, on purpose: our [#4231](https://github.com/PrismarineJS/mineflayer/pull/4231) (`_syncWindow` waits
for its own answer, `fix/sync-window-last-copy`) and [#4232](https://github.com/PrismarineJS/mineflayer/pull/4232)
(`moveSlotItem` checks the open window's cursor, `fix/move-slot-item-cursor`), both open. Mindcraft's chest
sorting works around both itself, so neither has been needed on a pin. Also not here:
[#4259](https://github.com/PrismarineJS/mineflayer/pull/4259) (`fix/example-op-on-retry`, open), which only
lets a retried external test pass, and changes nothing the bot runs.

Mindcraft also patches this library at install (`patches/mineflayer+4.39.0.patch`). Those hunks are
Mindcraft-CE's, made for its own use, and stay there.

### Fixes to the Bedrock Adapter

Pull requests to [Pix3lPirat3/mineflayer](https://github.com/Pix3lPirat3/mineflayer) `feat/bedrock-edition-adapter`,
each from its own `bedrock-fix/*` branch here. All are open but the last two, which wait. #1 to #31 were
committed onto the old `bedrock-combined` line with the same change as their branch; #32 came in by merge, with #27 to
#29 under it.

| PR | Branch | Fix |
|---|---|---|
| [#1](https://github.com/Pix3lPirat3/mineflayer/pull/1) | `crafted-stack-id` | `bot.craft` keeps the server's stack id on the crafted item |
| [#2](https://github.com/Pix3lPirat3/mineflayer/pull/2) | `withdrawn-stack-id` | `bot.withdraw` keeps the server's stack id on an item taken into an empty slot |
| [#3](https://github.com/Pix3lPirat3/mineflayer/pull/3) | `click-current-block` | Clicks use the block the world holds now, not the caller's stale copy |
| [#4](https://github.com/Pix3lPirat3/mineflayer/pull/4) | `dig-lets-go` | `bot.dig` lets go of a block once it's broken |
| [#5](https://github.com/Pix3lPirat3/mineflayer/pull/5) | `correction-when-still` | A bot that isn't steering takes the server's corrections to its position |
| [#6](https://github.com/Pix3lPirat3/mineflayer/pull/6) | `bucket-on-block` | A bucket clicks the liquid or block in view, not the air |
| [#7](https://github.com/Pix3lPirat3/mineflayer/pull/7) | `catch-up-after-stall` | At most two ticks of movement made up after the bot stalls (replaced by #23) |
| [#8](https://github.com/Pix3lPirat3/mineflayer/pull/8) | `barrel-slot-names` | A barrel's and a shulker box's slots are named by their own container id |
| [#9](https://github.com/Pix3lPirat3/mineflayer/pull/9) | `barrel-reopen` | A barrel reopened just after closing waits until it shows shut |
| [#10](https://github.com/Pix3lPirat3/mineflayer/pull/10) | `move-every-tick` | `move` fires every tick the bot moved or turned |
| [#11](https://github.com/Pix3lPirat3/mineflayer/pull/11) | `trade-window` | `openVillager` never hands back an earlier villager's trade window, and its `close()` works |
| [#12](https://github.com/Pix3lPirat3/mineflayer/pull/12) | `results-deprecated-byte` | Trading and the work stations send the result type their game version expects |
| [#13](https://github.com/Pix3lPirat3/mineflayer/pull/13) | `move-across-stacks` | `withdraw` and `deposit` move an amount across stacks, as on Java |
| [#14](https://github.com/Pix3lPirat3/mineflayer/pull/14) | `load-biomes` | A chunk's biomes are read when its blocks come by subchunk request |
| [#15](https://github.com/Pix3lPirat3/mineflayer/pull/15) | `loom-one-dye` | A loom puts in only the one dye a pattern uses |
| [#16](https://github.com/Pix3lPirat3/mineflayer/pull/16) | `consume-like-client` | `consume()` eats the way the game's client does |
| [#17](https://github.com/Pix3lPirat3/mineflayer/pull/17) | `clear-keys-through-setter` | `clearControlStates()` lets go of each key through `setControlState()`, as on Java |
| [#18](https://github.com/Pix3lPirat3/mineflayer/pull/18) | `toss-from-main-inventory` | A drop from the main inventory opens the inventory screen for it, so an item just taken out of a chest can be thrown |
| [#19](https://github.com/Pix3lPirat3/mineflayer/pull/19) | `recipes-count-every-ingredient` | `recipesFor` counts every ingredient against what the bot holds |
| [#20](https://github.com/Pix3lPirat3/mineflayer/pull/20) | `craft-closes-screen` | `craft` closes the screen it opened |
| [#21](https://github.com/Pix3lPirat3/mineflayer/pull/21) | `click-moves-name-barrel-slots` | A whole stack clicked into or out of a barrel or a shulker box names their slots as #8 does |
| [#22](https://github.com/Pix3lPirat3/mineflayer/pull/22) | `blast-furnace-smoker` | A blast furnace and a smoker get the furnace window calls, with their own name for the input slot |
| [#23](https://github.com/Pix3lPirat3/mineflayer/pull/23) | `one-input-per-tick` | One input per tick, and a server correction replayed from its tick instead of setting the bot back to it. Builds on #7 |
| [#24](https://github.com/Pix3lPirat3/mineflayer/pull/24) | `respawn-when-asked` | Says ready to respawn when the server searches for a spawn point, not only at the moment of death, which could leave the bot dead |
| [#25](https://github.com/Pix3lPirat3/mineflayer/pull/25) | `dig-done-when-block-changes` | A dig is done when its block turns into water, not only air |
| [#26](https://github.com/Pix3lPirat3/mineflayer/pull/26) | `stale-hotbar-answer` | A late answer naming the hotbar slot the bot has just left doesn't move it back there |
| [#27](https://github.com/Pix3lPirat3/mineflayer/pull/27) | `stopped-dig-does-nothing-more` | A dig that was stopped does nothing more and leaves the next dig alone. Builds on #4 and #25 |
| [#28](https://github.com/Pix3lPirat3/mineflayer/pull/28) | `stopped-dig-says-so` | A dig that is stopped says so at once, as on Java. Builds on #27 |
| [#29](https://github.com/Pix3lPirat3/mineflayer/pull/29) | `dig-without-look` | `dig` asked for with `'ignore'` doesn't turn to the block first, as on Java. Builds on #28 |
| [#30](https://github.com/Pix3lPirat3/mineflayer/pull/30) | `sprint-ends-with-forward` | Letting go of sprint while walking on ends the sprint on the server, by letting go of forward for one tick, as a player does. Builds on #23 |
| [#31](https://github.com/Pix3lPirat3/mineflayer/pull/31) | `drop-chunks-outside-publisher` | Chunks outside the server's publisher area are unloaded, so a place the bot comes back to isn't read as it was left |
| [#32](https://github.com/Pix3lPirat3/mineflayer/pull/32) | `dig-pace-per-tick` | A dig counts its break a tick at a time, at the speed the bot has in each tick, as the game's client does. Builds on #29. Until this fork's first tag, Mindcraft carried it in its patch |
| [#34](https://github.com/Pix3lPirat3/mineflayer/pull/34) | `place-again-as-stack-changes` | A placement the server refuses while a pickup is changing the held stack (its count sent with the click was behind the server's) is clicked again, once the stack has stood still and the body is clear of the cell, twice at most. A new plugin of the adapter's, `bedrock_plugins/place_again.js`, over the shared `placeBlock`; Java's placement only gains a `refused` mark on its error. Came in by merge |
| [#33](https://github.com/Pix3lPirat3/mineflayer/pull/33) | `position-while-sneaking` | A sneaking player's position is read from a packet, and sent in one, at the feet + 1.62, as the server has it, not at the 1.27 its eyes come down to. The bot was lifted 0.35 by each of the server's answers, about one every 16 ticks of sneaking, and walked off the edges it sneaked at. Builds on #30 |
| [#35](https://github.com/Pix3lPirat3/mineflayer/pull/35) | `armor-over-armor` | `equip` puts armor on over the piece worn, as a swap: a place onto a taken slot was refused and taken for done. A refused change of what is worn is an error, and the inventory screen that `equip` and `unequip` open for a move is closed after it. Came in by merge |
| [#36](https://github.com/Pix3lPirat3/mineflayer/pull/36) | `find-blocks-by-section` | `findBlocks` goes by the palettes of the chunk sections, as on Java: it made every block of a cube round the bot, a million within 64 blocks, and held the bot still for 7 to 25 seconds. Came in by merge |
| [#37](https://github.com/Pix3lPirat3/mineflayer/pull/37) | `tests-follow-the-code` | A bot emits `connect` once its connection stands, as on Java. And three test files follow what the plugins do now: eight tests failed on any machine, and four lint errors. Came in by merge |
| [#39](https://github.com/Pix3lPirat3/mineflayer/pull/39) | `open-failure-heard` | `craft`, `smelt`, `openStation` and `openBlock` wait for `openContainer`, so a block that doesn't open fails the call with the reason. Left alone, it was an unhandled rejection, which ended the process. Came in by merge |
| [#38](https://github.com/Pix3lPirat3/mineflayer/pull/38) | `throw-out-of-window` | `transfer` and `moveSlotItem` to slot `-999`, and a click outside the window, throw the items on the ground, as on Java: from the bag, from what the bot wears and holds in the off-hand, and from the open container. The adapter sent the move to slot -999, which threw. `tossStack` waits for the server's answer, and a refused drop is an error. Builds on #18 and #35. Came in by merge |
| [#40](https://github.com/Pix3lPirat3/mineflayer/pull/40) | `tag-by-its-list` | A recipe's tag that the registry lists takes its members only. By the word in the name alone, a cake's `egg` was filled with leggings. Came in by merge |
| [#41](https://github.com/Pix3lPirat3/mineflayer/pull/41) | `craft-every-result` | A recipe with more than one result (a cake and its three buckets, a honey block and its four bottles) is crafted: each result is asked for by its number and taken. The server refused the craft with status 49. Holds #1. Came in by merge |
| [#42](https://github.com/Pix3lPirat3/mineflayer/pull/42) | `unequip-off-hand` | `unequip` empties the off-hand: the request names slot 1, as the server numbers it, where it named slot 0 and was refused. Came in by merge |
| [#43](https://github.com/Pix3lPirat3/mineflayer/pull/43) | `place-once-clear` | `placeBlock` under a bot that jumps clicks once the body is clear of the cell. The turn to look down outlasted the jump, and the server refused the first block of every pillar. Came in by merge |
| [#45](https://github.com/Pix3lPirat3/mineflayer/pull/45) | `craft-empties-grid` | A craft leaves nothing in the crafting grid, and one begins by taking back what is there. The server keeps a grid's contents when its screen closes and when the player dies, so a craft that failed after placing its ingredients (no slot for the result, a screen closed partway, a death) had every later craft in that grid refused with status 50 until the bot joined again. The room for the result is checked before anything is placed, a result joins a stack of its kind that has room, and a craft the server never answers fails instead of hanging. Builds on #20, #39, #40 and #41. Came in by merge |
| [#44](https://github.com/Pix3lPirat3/mineflayer/pull/44) | `dimension-change-ack` | The server is told when the bot is there after a dimension change, once the column it is put in has come. Never told, it corrected the bot no more, which fell on through the world for good, in the Nether and back home alike. Came in by merge |
| [#46](https://github.com/Pix3lPirat3/mineflayer/pull/46) | `bed-refusal-heard` | `sleep` starts its wait for the server after the click on the bed. A click that failed left the wait to fail with nobody listening: an unhandled rejection, which ended the process. Came in by merge |
| [#47](https://github.com/Pix3lPirat3/mineflayer/pull/47) | `dig-speed-by-the-eyes` | Water slows a dig only with the eyes under it, as on Java. A bot afloat with its head out took a dig for five times as long as the server did, and dug on at nothing once the block was broken. Came in by merge |
| Not offered yet: it waits for [#30](https://github.com/Pix3lPirat3/mineflayer/pull/30), which it builds on, and for `bedrock-fix/stand-up-then-sprint` of our prismarine-physics | `stands-up-a-tick-late` | The bot's own step for the tick it stands up on carries `standsUp`, which prismarine-physics reads: the server moves the player at sneaking speed for that tick, and the bot got a tenth of a block ahead of it each time. Goes with prismarine-physics `v1.11.1-int.7`. Builds on #30. Came in by merge |
| Not offered yet: it waits for [#30](https://github.com/Pix3lPirat3/mineflayer/pull/30), which it builds on, and for `bedrock-fix/stand-up-then-sprint` of our prismarine-physics | `sprint-after-setting-off` | A sprint from a standstill is asked for on the tick after the bot sets off. The server starts one a tick late when the player hardly moved on the tick before, which the bot can't know, and a jump on that tick came down a third of a block short. What counts as a standstill is `sprintStartSpeed` of prismarine-physics `v1.11.1-int.7`. Builds on #30. Came in by merge |

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v4.39.0-int.1` | 2026-12-20 | First tag of `integration`: replaces `pc26_3-combined` (Java, `5195f6a`) and `bedrock-combined` (Bedrock, `27682eb`) in one, and takes in #32 from Mindcraft's patch. Java gains the adapter (Bedrock-only code); Bedrock gains #4257 and #4262 |
| `v4.39.0-int.2` | 2026-12-21 | Bedrock placement clicked again when a pickup changes the held stack (`bedrock-fix/place-again-as-stack-changes`). Nothing else: cut from `v4.39.0-int.1`, before the 26.4 work |
| `v4.39.0-int.3` | 2026-12-21 | Minecraft 26.4: #4263 (which holds #4261) and our three fixes on it, `fix/264-swing-hand-name`, `fix/264-wake-once` and `fix/264-internal-tests`, on top of `v4.39.0-int.2`. It changes 26.3 too: a hit's knock-back is applied (velocities were read 8000 times too small), a teleport is answered by `teleport_confirm` alone, and a use or a placement is not followed by a swing |
| `v4.39.0-int.4` | 2026-12-21 | A sneaking Bedrock player is where the server has it (`bedrock-fix/position-while-sneaking`): it no longer rises 0.35 and walks off the edge it sneaks at. Nothing else: cut from `v4.39.0-int.2`, without the 26.4 work of `v4.39.0-int.3` |
| `v4.39.0-int.5` | 2026-12-21 | The sneaking fix of `v4.39.0-int.4` on the 26.4 line, `v4.39.0-int.3`. Nothing else |
| `v4.39.0-int.6` | 2026-12-22 | On Bedrock, armor goes on over armor (`bedrock-fix/armor-over-armor`): the server refused the move, and the bot took it as done with the inventory screen left open. Nothing else |
| `v4.39.0-int.7` | 2026-12-22 | On Bedrock, `findBlocks` searches by chunk section (`bedrock-fix/find-blocks-by-section`): it held the bot still for seconds, and the server then broke nothing it dug. Nothing else |
| `v4.39.0-int.8` | 2026-12-22 | No packet is lost as a bot connects (#4177), and a Bedrock bot emits `connect`. The rest is tests, all of which pass now, and lint |
| `v4.39.0-int.9` | 2026-12-23 | On Bedrock, a table, furnace or chest that doesn't open fails the call that wanted it (`bedrock-fix/open-failure-heard`): it was an unhandled rejection, which ended the process. Nothing else |
| `v4.39.0-int.10` | 2026-12-23 | On Bedrock, items moved or clicked out of a window (slot `-999`) are thrown on the ground, worn ones and those in an open chest too, and a drop the server refuses is an error (`bedrock-fix/throw-out-of-window`). Nothing else |
| `v4.39.0-int.11` | 2026-12-24 | On Bedrock: a listed tag takes its members only, a recipe with two results is crafted, `unequip` empties the off-hand, and a pillar's first block goes in. Nothing else |
| `v4.39.0-int.12` | 2026-12-24 | A player's speed attribute is found by the physics (#3950). Goes with prismarine-physics `v1.11.1-int.5`, without which a sprint's modifier counts twice. Nothing else |
| `v4.39.0-int.13` | 2026-12-25 | On Bedrock, a craft that fails or is stopped leaves nothing in the crafting grid, and the next one takes back what is there (`bedrock-fix/craft-empties-grid`): one craft with a full inventory had every later one refused. On Java, a craft whose table closes ends at once, not after 20 seconds (`fix/sync-ends-with-window`). Nothing else |
| `v4.39.0-int.14` | 2026-12-25 | On Java, a craft whose window closes ends there (`fix/clicks-end-with-window`): it could loop until the process was out of memory. Nothing else |
| `v4.39.0-int.15` | 2026-12-25 | On Bedrock, a bot that changes dimension tells the server when it is there (`bedrock-fix/dimension-change-ack`), and no longer falls through the world, in the Nether or back home. Nothing else |
| `v4.39.0-int.16` | 2026-12-27 | On Java, a craft whose table is closed already doesn't close it again (`fix/sync-ends-with-window`): the second close made the bot forget a window opened since. Nothing else |
| `v4.39.0-int.17` | 2026-12-29 | On Java, a look ends once the pitch is sent too (`fix/look-waits-for-pitch`): a block turned by how far up or down the bot looks came out sideways. Nothing else |
| `v4.39.0-int.18` | 2026-12-31 | On Bedrock, a bed that can't be clicked fails `sleep` with the reason (`bedrock-fix/bed-refusal-heard`): it ended the process three seconds later. Nothing else |
| `v4.39.0-int.19` | 2027-01-02 | On Java, the bot holds the first hotbar slot after a respawn, and says so (`fix/first-slot-after-respawn`): what it used next after a death came out of another slot than the one it believed in. On Bedrock, a dig with the eyes over the water goes at full speed (`bedrock-fix/dig-speed-by-the-eyes`), the step a bot stands up on is a slow one (`bedrock-fix/stands-up-a-tick-late`), and a sprint from a standstill starts a tick after the bot sets off (`bedrock-fix/sprint-after-setting-off`); the last two need prismarine-physics `v1.11.1-int.7`. Nothing else |

## Working Here

- **Remotes:** `origin` is this fork, `upstream` is PrismarineJS/mineflayer, `pix` is Pix3lPirat3/mineflayer
  (the adapter's branch, `feat/bedrock-edition-adapter`).
- **Upstream moved:** `git fetch upstream`, `git push origin upstream/master:master`, then merge `master` (or the
  new release tag) into `integration`. A row upstream has merged is marked "merged upstream" and taken out at the
  next tag.
- **The adapter moved:** `git fetch pix`, then merge `pix/feat/bedrock-edition-adapter` into `integration`, and
  update its head in the row.
- **A new fix:** branch `fix/<name>` from `upstream/master` with a test, then `git merge --no-ff fix/<name>` into
  `integration` and add its row here in the same merge. Offer it upstream once a Mindcraft release has it. A fix
  to the adapter goes the same way on `bedrock-fix/<name>` from `pix/feat/bedrock-edition-adapter`, offered to
  Pix3lPirat3/mineflayer.
- **Someone else's pull request:** `git fetch upstream pull/<n>/head:pr/<n>`, merge `pr/<n>` into `integration`,
  add a row naming the head commit taken. If the pull request moves on, merge its new head.
- **Release:** tag the `integration` tip `v<package version>-int.<n>` (annotated, never moved; `<n>` starts at 1 for each upstream version and counts up), add a row
  under Releases, push the branch and the tag, then point Mindcraft's `package.json` at the tag.
- **Testing:** no minecraft-data release has 26.3, so install with Mindcraft's `bedrock` pins as `overrides`
  (minecraft-data, minecraft-protocol, prismarine-chunk, -physics, -registry, -block, bedrock-protocol), and
  `--engine-strict=false` (bedrock-protocol asks for Node 24; Mindcraft runs Node 22). Then
  `npx mocha --exit test/internalTest.js test/diggingDeathTest.js test/traceTest.js` (the fake-server tests, all
  versions), `npx mocha --exit $(ls test/bedrock/*.test.js | grep -v lifecycle)` (`lifecycle.test.js` downloads
  and starts a Bedrock server), and `npx standard`. `test/externalTest.js` needs real servers. Its
  installs build native code: use a machine with CMake and a compiler, or a `node:22` container with them. At
  `v4.39.0-int.9`, all of it passes: 2165 offline (206 pending; `test/gameplay26Test.js` among them), 2 of 2 in
  `lifecycle`, and no lint errors; `externalTest` was last run at `v4.39.0-int.8`, 56 of 56 on 26.4 and on 1.21.11. `v4.39.0-int.10` adds the 12 of `test/bedrock/throw_out.test.js`. At `v4.39.0-int.12`: 2192 offline (206 pending), and no lint errors. At `v4.39.0-int.13`: 2231 offline (215 pending), 2 of 2 in `lifecycle`, `externalTest` 56 of 56 on 26.4 and on 1.21.11, and no lint errors. `v4.39.0-int.14`, tested the same way: 2282 offline (224 pending), and the rest as before it. `v4.39.0-int.15`: 2288 offline (224 pending), 2 of 2 in `lifecycle`, and no lint errors; `externalTest`, which plays Java alone, was not run for it. `v4.39.0-int.16`: 2309 offline (233 pending), 2 of 2 in `lifecycle`, `externalTest` 56 of 56 on 26.4 and on 1.21.11, and no lint errors. `v4.39.0-int.17`: 2339 offline (233 pending), `externalTest` 56 of 56 on 26.4 and on 1.21.11, and no lint errors; `lifecycle`, which plays Bedrock alone, was not run for it. `v4.39.0-int.18`: 2347 offline (233 pending), 2 of 2 in `lifecycle`, and no lint errors; `externalTest`, which plays Java alone, was not run for it. `v4.39.0-int.19`, with prismarine-physics `v1.11.1-int.7`: 2413 offline (233 pending), 2 of 2 in `lifecycle`, `externalTest` 57 of 57 on 26.4 and on 1.21.11 (`heldItemAfterRespawn` is new), and no lint errors. Until then 20 or so failed, each for a reason of the test's own or
  for the race #4177 fixes. `externalTest`'s `trade` failed once in four runs, on which villager it met.

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
