# Barony with the S.A.M Framework engine hooks

This is Barony 5.0.2 source with the changes the [S.A.M Framework](https://github.com/spider12223/SAM-Framework)
makes to the engine, on top of the original Barony git history.

## Branches and tags

| name | what it is |
|---|---|
| `upstream-base` | upstream Barony commit `962a5ce3`, the point S.A.M forked from (4 commits after `v5.0.2`) |
| `sam-framework` | `upstream-base` plus every S.A.M engine change |
| `sam-v3.20.0` | the tip of `sam-framework`, matching S.A.M Framework v3.20.0 (commit `18643b8`) |
| `sam-v3.19.0` | the engine as of S.A.M Framework v3.19.0 (commit `254ecb4`) |
| `sam-v3.18.0` | the engine as of S.A.M Framework v3.18.0 (commit `d8c4fec`) |
| `sam-v3.17.0` | the engine as of S.A.M Framework v3.17.0 (commit `28d3474`) |
| `sam-v3.16.0` | the engine as of S.A.M Framework v3.16.0 (commit `ec21b8b`) |
| `sam-v3.15.0` | the engine as of S.A.M Framework v3.15.0 (commit `739f540`) |
| `sam-v3.14.1` | the engine as of S.A.M Framework v3.14.1 (commit `8e64e7f`) |
| `sam-v3.14.0` | the engine as of S.A.M Framework v3.14.0 (commit `fa913ac`) |
| `sam-v3.13.0` | the engine as of S.A.M Framework v3.13.0 (commit `9c57276`) |
| `sam-v3.12.2` | the engine as of S.A.M Framework v3.12.2 (commit `a66955b`) |
| `sam-v3.12.1` | the engine as of S.A.M Framework v3.12.1 (commit `4b93e60`) |
| `sam-v3.7.0` | the engine as of S.A.M Framework v3.7.0 (commit `ed748a7`) |
| `sam-v3.4.0` | the engine as of S.A.M Framework v3.4.0 (commit `9c192af`) |

To see exactly what S.A.M changed in the engine:

```
git diff upstream-base sam-framework
```

The first five S.A.M commits (framework v1.2.x) are separate; the rest of the engine work up to
v3.4.0 is one commit, `S.A.M Framework v3.4.0: engine integration`, v3.5.0 to v3.7.0 is one more,
`S.A.M Framework v3.7.0: engine changes from v3.5.0 to v3.7.0`, v3.8.0 to v3.12.1 is one more,
`S.A.M Framework v3.12.1: engine changes from v3.8.0 to v3.12.1`, v3.12.2 is one more,
`S.A.M Framework v3.12.2: engine changes from v3.12.1 to v3.12.2`, v3.13.0 is one more,
`S.A.M Framework v3.13.0: engine changes from v3.12.2 to v3.13.0`, v3.14.0 is RumpleIVSkin's party, lobby
and ally-items branch (pull request #1, merged with its commits) and one more,
`S.A.M Framework v3.14.0: engine changes from v3.13.0 to v3.14.0`, v3.14.1 is one more,
`S.A.M Framework v3.14.1: engine changes from v3.14.0 to v3.14.1`, v3.15.0 is one more,
`S.A.M Framework v3.15.0: engine changes from v3.14.1 to v3.15.0`, v3.16.0 is RumpleIVSkin's companion
tools branch (pull request #2, merged with its commits) and one more,
`S.A.M Framework v3.16.0: engine changes from v3.15.0 to v3.16.0`, v3.17.0 is one more,
`S.A.M Framework v3.17.0: engine changes from v3.16.0 to v3.17.0`, v3.18.0 is one more,
`S.A.M Framework v3.18.0: engine changes from v3.17.0 to v3.18.0`, v3.19.0 is RumpleIVSkin's companion
moves branch (pull request #3, merged with its commits) and one more,
`S.A.M Framework v3.19.0: engine changes from v3.18.0 to v3.19.0`, and v3.20.0 is one more,
`S.A.M Framework v3.20.0: engine changes from v3.19.0 to v3.20.0`. Build a `sam-vX.Y.Z` tag against the
SAM-Framework tag `vX.Y.Z` with the same number.

## Finding the hooks

The framework itself is not in this repo. The engine calls into it, and most call sites carry a
comment starting with `S.A.M`. With no mod loaded each one does nothing, including on the wire, so
a stock 5.0.2 client can still join a game hosted by this build.

## Party members and lobby cards (3.14.0, contributed by RumpleIVSkin)

The engine side of `sam_party_*` and `sam_lobby_*` (see the framework's `docs/party-and-lobby.md`).
Each call site is marked `S.A.M` and does nothing unless a mod uses these features.

| file | call | what it is for |
|---|---|---|
| `entity.cpp` | `SAMParty::allegiance` (in `checkEnemy` and `checkFriend`) | a party member is a friend of players and their followers |
| `entity.cpp` | `SAMParty::balancePlayers`, `levelUpLikePlayer` | the run's party count in the balance loop; a class's level-up |
| `maps.cpp`, `actmonster.cpp` | `SAMParty::balancePlayers`, `runDifficultyCount` | the same count for monster numbers and the Devil |
| `actmonster.cpp` | `SAMParty::onDeath`, `think`, `isMember` | death and respawn before the gear drops; a member walks to an exit; a member is not a recruit |
| `actladder.cpp` | `SAMParty::exitsMayClose`, `exitUser` | an exit waits for the party; a member can take the party through |
| `game.cpp` | `SAMParty::respawnFallen`, `SAMParty::tick` | the fallen come back on a new floor; a carrier that vanished ends the run |
| `interface/interface.cpp`, `actmonster.cpp` | `SAMParty::takesOrdersFreely` | no leadership gate for a member, in the follower menu and when the host takes the order |
| `magic/magic.cpp` | `SAMParty::isMember` | Charm Monster and Dominate cannot take a party member |
| `actplayer.cpp` | `SAMParty::partyCarriesOn`, `samPartyWiped` | with a `carry_on` member standing the save, the game-over music and the ghost rules follow the run; the real end does them once, and fires `game.on_game_end` |
| `ui/MainMenu.cpp` | `SAMParty::partyCarriesOn`, `writeStartTail`, `readStartTail`, `beginRun`, `lobbyOpened` | the game-over window; the party count rides after the start packet's 17 bytes; the lobby hooks |
| `ui/MainMenu.cpp`, `menu.cpp` | `SAMLobby::*` | cards on empty player slots, the `SAML` packet, the client hello after the host's `SAMF`; on a direct connection the hello's real source, noted before `handleSafePacket` |
| `net.cpp` | `SAMParty::readStartTail` | a client reads the party count before any map is built |

The party's net ops are in `SAMNet::Op::PartyFirst` (104..119).

## Building

The build expects the framework as a sibling folder named `SAM-Framework`:

```
workspace/
  Barony/          this repo
  SAM-Framework/   https://github.com/spider12223/SAM-Framework  (tag v3.20.0)
```

`CMakeLists.txt` and `src/CMakeLists.txt` add `../SAM-Framework/framework` to the include path and
compile its sources into the game. Otherwise build as upstream does (see `INSTALL.md`). Game
data, FMOD and the Steamworks SDK are not part of this repo.

## Licence

`LICENSE.txt` is unchanged: the Barony Open Source License (BSD 2-Clause).

## Gear on allies (3.14.0, contributed by RumpleIVSkin)

The engine side of `sam_monster_*`, `sam_give_item_to_ally` and `sam_take_item_from_ally` (see the framework's `docs/ally-items.md`).
The call site is marked `S.A.M` and does nothing unless a mod moves an item.

| file | call | what it is for |
|---|---|---|
| `game.cpp` | `SAMAllyItems::tick` | an item move between a player and an ally waits for the next tick, then finishes and fires its event |
| `menu.cpp` | `SAMAllyItems::onClear` | a new run, a restart in place included, drops the item moves still waiting |

## Claimed use (3.16.0, contributed by RumpleIVSkin)

A mod can claim Use + a modifier key on a creature that follows the player (`sam_claim_use`). Two edits in `actPlayer`, both marked `S.A.M`. With no claim nothing happens: `takeClaimedUse` returns false at once and the companion menu opens as before.

| file | call | what it is for |
|---|---|---|
| `actplayer.cpp` | `s_samUseSelected[PLAYER_NUM] = ...` (right after `entityClicked` in the Use path) | notes that the entity was selected by the Use key, so the Show NPC Commands key, which also fills `selectedEntity`, never counts as a claimed use |
| `actplayer.cpp` | `SAMMpInput::takeClaimedUse` (just before Show NPC Commands) | reads and clears that flag; a claimed use on your own companion fires `player.on_use_entity` and skips the companion menu |

## Escape on a mod's window (3.16.0, contributed by RumpleIVSkin)

A mod's modal panel hears Escape as `ui.on_cancel`, and the mod can close it. One edit in `game.cpp`, marked `S.A.M`. With no modal panel `takeEscape` returns false at once, and with a vanilla GUI open (`gui_mode` is not none) the call is not made: Escape works as before.

| file | call | what it is for |
|---|---|---|
| `game.cpp` | `SAMUi::takeEscape` (the in-game Escape check, before `closeAllGUIs`) | fires `ui.on_cancel` for each modal panel on the player's screen, clears the Escape key and skips closing the GUIs for that press |

## Monster tactics (3.16.0, contributed by RumpleIVSkin)

A mod can tell one creature to keep a distance, walk closer from too far, or retreat when hurt (`sam_set_monster_tactics`). All edits are marked `S.A.M`. A creature no mod named gets `Move::NONE` and takes Barony's own path.

| file | call | what it is for |
|---|---|---|
| `actmonster.cpp` | `SAMMonsters::tacticalMove`, `stepBack` (the attack walk: the chase test, the back-away test and the facing code) | step back, stay or walk closer; it keeps facing its target |
| `actmonster.cpp` | `SAMMonsters::noteOrder` (end of `monsterAllySendCommand`) | remembers wait or move, which both end in the DEFEND state, and an attack order that was taken |
| `entity.cpp` | `SAMMonsters::retreatsNow` (`shouldRetreat`, just before the player-leader check) | `retreat_below`, which also works on a follower |
| `entity.cpp` | `SAMMonsters::forgetTactics` (`~Entity`) | drops what was set for a creature that is gone |

## Items a creature only carries (3.16.0, contributed by RumpleIVSkin)

A mod can mark an item in an ally's pockets as only carried (`sam_monster_keep_item`). The mark is a number no grid slot has in the item's `x` and `y` (`samItemKept`, `items.hpp`), which Barony saves for followers. All edits are marked `S.A.M`. Without a mod no item has it.

| file | call | what it is for |
|---|---|---|
| `items.cpp` | `newItem` sets `x` and `y` to 0 | they were left as the memory was for a creature's item |
| `items.cpp` | `samItemKept` in `itemNodeInInventory`, `spellbookNodeInInventory`, `getRangedWeaponItemNodeInInventory`, `getMeleeWeaponItemNodeInInventory` | the searches every creature uses to pick something from its pockets skip a kept item |
| `monster_automaton.cpp` | `samItemKept` in `automatonRecycleItem` | an automaton does not melt it |
| `entity.cpp` | `samItemKept` in `monsterHasSpellbook` | a kept book is not one it knows |
| `magic/magic.cpp` | `samItemKept` in `spellEffectPolymorph` | a polymorphed ally gets new copies of its items; a kept one stays kept |

## Monster spell casts and healing (3.16.0, contributed by RumpleIVSkin)

Two events for mods, sent by the host only. With no script loaded nothing listens.

| file | call | what it is for |
|---|---|---|
| `magic/castSpell.cpp` | `world.on_monster_spell_cast` (in `castSpell`, once the cast goes out) | a monster casts a spell; a zap from a magic staff in its hand does not fire it |
| `magic/spell.cpp`, `magic/magic.hpp` | `samFireMonsterHealed` | the shared body of `world.on_monster_healed`; nothing for a player, on a client or for 0 HP |
| `magic/castSpell.cpp`, `magic/actmagic.cpp` | `samFireMonsterHealed` (where a healing spell gives a creature HP) | says how much came back and who healed; a creature healing itself counts |
| `actthrown.cpp` | `samFireMonsterHealed` (the two healing potions) | the same for a thrown potion |

## Styled nametags (3.16.0, contributed by RumpleIVSkin)

A mod can give one creature its own nametag (`sam_set_monster_nametag`). The tag is Barony's own sprite, restyled. A creature with no style takes Barony's path.

| file | call | what it is for |
|---|---|---|
| `draw.cpp` | `samDrawStyledNametag` (in `drawEntities3D`) | draws a styled creature's one tag and its motes, by the style's range and Barony's own hide rules |
| `opengl.cpp` | `SAMNametags::styleForTag` (in `glDrawSpriteFromImage`) | the tag's font, a soft pulse when it glows, and the band of light of `glint` |
| `draw.cpp` | `uSamGlint`, `uSamGlintColor` (in `sprite_bright_fragment_glsl`) | draws that band, on the letters only; without a width, which is what every other sprite has, it does nothing |
| `actsprite.cpp` | `SAMNametags::styleForTag`, `tagRemoved` (in `actSpriteNametag`) | the tag's height; a style is dropped with its creature |
| `game.cpp` | `SAMNametags::followerLeaving`, `followerArrived` (the floor change) | a follower keeps its style on the next floor |

## Colour on an entity (3.16.0, contributed by RumpleIVSkin)

A mod can colour an entity's model and its flames (`sam_set_entity_color`). An entity with no colour is drawn as before.

| file | call | what it is for |
|---|---|---|
| `opengl.cpp` | `SAMColors::remapModel` (in `uploadLightUniforms`) | the model, with a creature's limbs and gear |
| `opengl.cpp` | `SAMColors::spriteLook` (in `glDrawSprite`) | washes the flames of a coloured thing toward its colour |
| `magic/actmagic.cpp` | `SAMColors::get`, `fx->parent = my->parent` (in `actParticleAestheticOrbit`) | a flame names what is burning, so its colour can be found; only while a mod colours that thing |

## Party members: own colours, and waiting in the save (3.16.0, contributed by RumpleIVSkin)

| file | call | what it is for |
|---|---|---|
| `opengl.cpp` | `samKeepsOwnColours` (in `uploadLightUniforms`) | a party member skips the ally colour swap and keeps its own colours |
| `scores.cpp` | `SAMParty::waitingFor` (in `populateFromSession`) | members waiting to come back are saved with their leader's followers |
| `menu.cpp` | `SAMParty::keepWaiting` (in `doNewGame`, two places) | on a load, a member with no room beside its leader, or whose leader is not in the game, waits for the next floor |

## Pictures on an ally's bar (3.16.0, contributed by RumpleIVSkin)

| file | call | what it is for |
|---|---|---|
| `ui/GameUI.cpp` | `SAMHud::noteFollowerBar` (in `updateAllyBarFrame`) | where a follower's bar is and how faded, for a picture that rides on it (`sam_hud_follower_image`) |

## Lobby card preview and note (3.16.0, contributed by RumpleIVSkin)

A mod's lobby card can show a character in its slot and a few lines under the card. A card without them looks as before.

| file | call | what it is for |
|---|---|---|
| `ui/MainMenu.cpp` | `samDressSlot` | dresses the empty slot's hidden character for the preview and puts it back afterwards, unless a player took the slot |
| `ui/MainMenu.cpp` | `samDressed` (the slot character's visibility, and a new lobby) | shows the dressed character; a new lobby starts with none |
| `ui/MainMenu.cpp` | `samCard.note` | the strip of lines under the card, which is made wider and taller to fit |

## Start values of a new item (3.16.0, contributed by RumpleIVSkin)

These run with no mod loaded too.

| file | call | what it is for |
|---|---|---|
| `items.cpp`, `items.hpp` | `newItem` sets `forcedPickupByPlayer` to false (`x` and `y`: see "Items a creature only carries") | it was left as the memory was, so a creature could refuse to swap gear |

## Unattended two-machine test (3.16.0)

`-samtest=<mod>` with `-samtesthost=<port>` or `-samtestjoin=<addr:port>` plays a mod's test as a real online game (see the
framework's `sam_test.hpp`). Without those switches nothing runs.

| file | call | what it is for |
|---|---|---|
| `game.cpp` | `MainMenu::samTestLobby` (just before `doMainMenu`) | called only when the command line gave a lobby role |
| `ui/MainMenu.cpp`, `ui/MainMenu.hpp` | `samTestLobby` | hosts or joins through the menu's own LAN path and stands ready |

## Towns, exits and maps that call scripts (3.17.0)

| file | call | what it is for |
|---|---|---|
| `actladder.cpp` | `SAMTravel::useExit` (in `actCustomPortal`) | an exit a script made (`sam_spawn_exit`) leads where the mod said |
| `files.cpp`, `menu.cpp` | `SAMTravel::noteMapLoaded`, `SAMTravel::onNewGame` | which map the party is on by name, for the save |
| `actgeneral.cpp` | `@sam=` (in `handleTextSourceScript`) | a map's Text Source fires `world.on_map_script` |
| `player.cpp` | `SAMTravel::exitLabel` (in `setTooltipActive`) | the words over a script's exit |

`player.on_before_exit` needs no hook of its own: `SAMParty::exitsMayClose` asks it.

## Use on anything, and entries in the item menu (3.17.0)

| file | call | what it is for |
|---|---|---|
| `player.cpp` | `SAMMpInput::usePrompt`, `giveUsePrompts` | the prompt of a thing opened with `sam_set_usable` |
| `interface/playerinventory.cpp`, `interface/interface.hpp`, `ui/GameUI.cpp` | `PROMPT_SAM_ACTION`, `SAMMpInput::itemActionLabel`, `activateItemAction` | a mod's own entry in an item's menu (`sam_set_item_action`) |

## What a mod wrote on one item (3.17.0)

The data is kept outside the item, under an `appearance` number no other item has, so it goes wherever Barony moves the item.

| file | call | what it is for |
|---|---|---|
| `items.cpp` | `SAMItemData::same` (in `itemCompare`), `SAMItemData::has` (in `itemFindUniqueAppearance`) | two piles with different data do not merge, and the number is not replaced |
| `items.cpp`, `magic/magic.cpp`, `interface/playerinventory.cpp` | `SAMItemData::custom` | one item's own name, weight, wear and tooltip lines (`sam_customize_item`) |

## Item, race and class rules (3.17.0)

| file | call | what it is for |
|---|---|---|
| `items.cpp`, `actchest.cpp` | `CANNOT_UNEQUIP` | a worn item stays on, with the game's own message and no curse |
| `actmonster.cpp` | `samHidesIdentity` | shopkeepers do not know the wearer, as with a bandit's mask |
| `items.cpp`, `interface/playerinventory.cpp` | `samGoesInOffhand` | the second of a pair goes in the shield hand (`dual_wield`) |
| `actboulder.cpp` | `SAMRaces::canPushBoulders` | a race that pushes boulders |
| `ui/MainMenu.cpp` | `samPickDefaultRace` | a class brings its race along when it is picked |

## Attack speed, worn weight and body size (3.17.0)

| file | call | what it is for |
|---|---|---|
| `acthudweapon.cpp` | `SAMTuning::swingSteps` (in `actHudWeapon`) | more or fewer steps of a swing in one tick |
| `items.cpp` | `SAMTuning::attackSpeedOf` (in `rangedAttackGetSpeedModifier`) | bows and crossbows draw and reload faster or slower |
| `actplayer.cpp` | `samWeightOf` | what worn gear weighs |
| `opengl.cpp` | `SAMTuning::scaleModel` (in `glDrawVoxel`) | a creature drawn larger or smaller |
| `entity.cpp` | `player.on_before_shot` (in `Entity::attack`) | a script may do something else instead of the shot |

## The interface's own pictures (3.17.0)

| file | call | what it is for |
|---|---|---|
| `ui/Image.cpp` | `SAMUiTheme::find`, `splitPaint`, `paint` | a mod swaps or recolours a picture (`sam_set_ui_image`, `sam_set_ui_color`) |

## Saves and problems (3.17.0)

| file | call | what it is for |
|---|---|---|
| `scores.cpp`, `menu.cpp` | `SAMSaves::resolve`, `addItemData`, `giveBack` | a save keeps its meaning when the mod set changes. The item and race code that was here moved to the framework |
| `ui/MainMenu.cpp` | `samBadgeText`, `samShowLoadProblems`, `SAMSaves::missingMods` | the menu says what went wrong, and asks before a save that needs a missing mod |
| `entity.cpp`, `items.cpp`, `item_tool.cpp`, `magic/castSpell.cpp` | `SamEvent` | an event keeps its own answer when a script fires another one inside it |

## Items in the game's own windows (3.18.0)

| file | call | what it is for |
|---|---|---|
| `interface/playerinventory.cpp` | `SAMPick::dropped`, `SAMPick::click` | an item dropped on a mod's button (`ui.on_item_drop`), and the click that answers `sam_pick_item` |
| `ui/GameUI.cpp` | `SAMPick::fits` (in `updateSlotFrameFromItem`) | what a mod did not ask for is greyed out |
| `interface/playerinventory.cpp` | `SAMItemBox::width`, `rows`, `dress` | the box of an item changed with `sam_customize_item` |
| `interface/playerinventory.cpp`, `ui/GameUI.cpp`, `player.hpp` | `SAMItemData::custom`, `revision` | its picture and badge, and a box that is open while it changes |
| `interface/interface.hpp`, `interface/playerinventory.cpp`, `ui/GameUI.cpp` | `PROMPT_SAM_ACTION` to `PROMPT_SAM_ACTION_4` | up to four entries from mods in an item's menu, with more rows made when they are needed |

## Shots, light and slow motion (3.18.0)

| file | call | what it is for |
|---|---|---|
| `game.cpp` | `SAMShots::tick` | the lights and sparks of `sam_set_glow` |
| `game.cpp` | `SAMSpeed::multiplier` (in `TimerExperiments::integrate`) | below 1x the camera and bodies are pushed more gently, or the view shakes |
| `actmonster.cpp` | `SAMMonsters::shoved` (in `monsterHandleKnockbackVelocity`) | `sam_apply_force` can pull a creature faster than it walks |

## Floor changes that arrive late (3.18.0)

| file | call | what it is for |
|---|---|---|
| `net.cpp` | `SAMTravel::floorNews` (in `LVLC` and `LVLR`), `noteFloor` | a client tells a floor it already has from a trip it missed |
| `net.cpp` | `samNewFloor` (in `changeLevel`) | with scripts running, what belongs to the new floor is not put on the ignore list |
| `net.cpp` | `static_cast<Uint8>` (in `changeLevel`) | a floor past 127 is not read as a negative one |
| `net.cpp` | `SAMParty::followsMe` (in `LEAD`) | a client knows a follower that a script made for it |
| `net.cpp` | `SAMParty::followerNews` (in `LEAD`, `NPCI` and `NPCU`), `followerLeft` (in `LDEL`), `followersNewFloor` (in `changeLevel`) | with scripts running, what the host said of a follower is kept, and handled again once the creature is there or the new floor has loaded |
| `actmonster.cpp` | `SamEvent::anyScripts` (in `summonMonsterClient`) | with scripts running, a late `SUMM` does not make a second creature of one that is there already or gone |
| `game.cpp` | `SAMTravel::currentMap` (in the `LVLC` reminder) | the reminder names the map, when a script chose one |

## Test runs (3.18.0)

`SAMTest::fast`, `film`, `filming`, `filmFrame`, `frameMs` and `fpsCap` (in `game.cpp`, `init.cpp`, `opengl.cpp`,
`actmonster.cpp`, `engine/audio/init_audio.cpp` and `engine/audio/sound.cpp`) act only when the game is started with a
`-samtest` option: a run without a window, faster than real time, or one that is written to a film.

## Creatures that parry (3.19.0, contributed by RumpleIVSkin)

Only players could parry: `Entity::attack` took the pose for a creature, but nothing animated it or ended it.

| file | call | what it is for |
|---|---|---|
| `entity.cpp` | `MONSTER_POSE_PARRY` in `Entity::handleWeaponArmAttack` | the arm of a parrying creature, as a player's, for 35 ticks; then the pose ends |
| `entity.cpp` | `world.on_monster_attack_start` (in `Entity::attack`, where a creature's wind-up begins) | a melee swing begins; host only, nothing for a ranged weapon |

## Creatures that sneak and raise a shield (3.19.0, contributed by RumpleIVSkin)

`Stat::sneaking` is cleared for every creature each tick, and `monsterDefend` was only decided in the middle of an attack.
Both do nothing for a creature no script asked about.

| file | call | what it is for |
|---|---|---|
| `entity.cpp` | `SAMMonsters::sneaks` in `Entity::entityLightAfterReductions` | a creature told to sneak is seen like a sneaking player |
| `actmonster.cpp` | `SAMMonsters::holdShield` in `actMonster` | raises and lowers the shield at the right tick, and tells the clients |
| `actmonster.cpp` | `SAMMonsters::holdsShield` in `actMonster` and `Entity::shouldMonsterDefend` | a held shield stays up outside a fight, and through every decision inside one |

## Name tags with a glint (3.19.0, contributed by RumpleIVSkin)

| file | call | what it is for |
|---|---|---|
| `draw.cpp`, `opengl.cpp` | the glint uniform of the bright sprite shader | a band of light that passes over a name tag; off for every sprite that does not ask for it |

## A mod's own walls, floors and skies (3.19.0)

| file | call | what it is for |
|---|---|---|
| `init.cpp` | `SAMTiles::install` (in `generateTileTextures`) | a mod's tiles are drawn behind the game's own in the same texture |
| `files.cpp` | `SAMTiles::paint` (in `loadMap`) | `paint_maps`: the tiles of one map are changed as it loads |
| `mod_tools.cpp` | `SAMTiles::pending` (in `Mods::loadMods`) | the texture is made again when only a mod's own tiles changed |

## Messages that wait too long (3.19.0)

Both act only while mods are loaded.

| file | call | what it is for |
|---|---|---|
| `net.cpp` | `samRepeat` (in `handleSafePacket`) | a repeated message is answered again, because its receipt was lost |
| `game.cpp` | the second loop over `safePacketsSent` (in `gameLogic`) | besides the two newest messages, the six that waited longest are sent again |

## A player as a creature, and creatures in somebody's hands (3.20.0)

| file | call | what it is for |
|---|---|---|
| `actplayer.cpp` | `SAMForms::watch` (in `actPlayer`) | `player.on_form_changed`, whatever changed the form |
| `opengl.cpp`, `acthudweapon.cpp` | `SAMBodies::isPlayerBody`, `modelForEntity` | the body of `sam_set_player_body` stays level, and its own hands show |
| `actmonster.cpp`, `entity.cpp` | `SAMGrab::act`, `holds` (in `isMobile`) | a carried creature is where the hands are and cannot act; a thrown one flies |
| `game.cpp` | `SAMGrab::lift` (in `updateEntityInterpolationPosition`) | it is drawn at that height |
| `entity.cpp`, `actmonster.cpp` | `SAMMonsters::onlyShown`, `holdsBack` | `sam_show_attack` swings and hits nobody; a creature told not to attack does not |

## Bags, rings and stashes (3.20.0)

Without a mod there are no extra rows, no extra rings, and one void chest.

| file | call | what it is for |
|---|---|---|
| `entity.cpp`, `actmonster.cpp`, `actboulder.cpp`, `interface/drawminimap.cpp`, `ui/GameUI.cpp` | `SAMCarry::ring`, `rings` (where the game asks what the ring slot does) | the ring slot first, then the extra rings a mod allowed |
| `items.cpp`, `interface/interface.cpp` | `SAMCarry::useRing`, `isExtraRing` | putting them on and off, and telling the host about the right one |
| `player.cpp`, `game.cpp`, `interface/playerinventory.cpp`, `ui/GameUI.cpp` | `SAMCarry::rows`, `rowsUnderGrid`, `drawBag`, `MAX_ROWS` | more rows under the backpack |
| `actchest.cpp` | `SAMCarry::stash`, `stashOpenBy` | a void chest with a name has its own contents |

## Items: like one of the game's own, and powers while worn (3.20.0)

| file | call | what it is for |
|---|---|---|
| `acthudweapon.cpp`, `entity.cpp`, `actplayer.cpp` | `SAMItems::likeModel`, `attackModel` | the game knows a held weapon by its model; a mod's weapon with `attack_like` is taken for the one it names |
| `game.cpp`, `entity.cpp` | `SAMWorn::tick`, `addMax` | what `while_worn` gives |
| `mod_tools.hpp` | `SAMItems::itemIdForIdString` | a creature can be given a mod's own item |

## Asked first (3.20.0)

With no script loaded nobody is asked.

| file | call | what it is for |
|---|---|---|
| `actplayer.cpp`, `net.cpp` | `SAMMpInput::playerMayUse` | `player.on_before_use`, on the host for every player |
| `interface/playerinventory.cpp`, `ui/GameUI.cpp` | `SAMMpInput::playerMayDrop` | `player.on_before_item_drop` |
| `shops.cpp` | `SAMMpInput::playerMayTrade` | `player.on_before_item_buy`, `player.on_before_item_sell` |
| `item_usage_funcs.cpp` | `SAMMpInput::playerMayLearn` | `player.on_before_spell_learned` |
| `actgold.cpp` | `player.on_before_gold_collected` | |
| `actarrowtrap.cpp`, `actspeartrap.cpp`, `actmagictrap.cpp`, `actboulder.cpp` | `world.on_trap_triggered`, `world.on_boulder_triggered` | sent before the trap goes off, so a script can stop or change it |
| `items.cpp`, `entity.cpp` | `SAMTuning::price`, `hungerTicks` | shop prices and hunger of one player |

## The game from above (3.20.0)

| file | call | what it is for |
|---|---|---|
| `opengl.cpp` | `SAMView::isFlat`, `projection`, `canvas`, `spread`, `ambient` | a picture without perspective, big pixels, and a least light |
| `draw.cpp` | `SAMView::fade`, `drawOutlines`, `offScreen`, `seesFrom` | what stands in front of the player is drawn thinner, and what is in sight is worked out from the player |
| `draw.cpp`, `game.cpp`, `menu.cpp` | `SAMWorldImages::draw`, `drawWalls`, `clear` | a mod's pictures and shapes in the world |
| `actplayer.cpp`, `player.cpp`, `magic/act_HandMagic.cpp`, `game.cpp` | `SAMView::walk`, `aim`, `pointing`, `pointerDistance`, `drawPointers`, `mouseMoved` | walking on the screen and aiming with a pointer |
| `game.cpp`, `draw.cpp` | `SAMView::place`, `fov`, `hideHud`, `hudHidden` | the camera's place and width, and hidden parts of the HUD |
| `engine/audio/sound.cpp` | `SAMView::ears` | sound is heard from the player, not from the camera |
| `input.cpp`, `input.hpp` | `SAMScriptInput::blocked`, `heldFor` | an action the game does not hear while a script still does |

## A shop that opens empty (3.20.0)

An old bug: the goods (`SHPI`) could arrive before the message that opens the shop (`SHOP`), and were thrown away.

| file | call | what it is for |
|---|---|---|
| `net.cpp` | `samEarlyGoods` (in `SHPI` and `SHOP`) | they wait for the shop, for five seconds at most; only while mods are loaded |

## One event instead of two (3.20.0)

Most places that built the same event once for Lua and once for JavaScript build it once now (`SamEvent`). And Lua is compiled as
C++ (`CMakeLists.txt`), so an error in a script is an exception and everything on the way is cleaned up.
