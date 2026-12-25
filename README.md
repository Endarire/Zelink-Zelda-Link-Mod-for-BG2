# Zelink: Zelda & Link Mod for BG2, BG2EE, and EET
![image](https://github.com/Endarire/Zelink-Zelda-Link-Mod-for-BG2/assets/10439725/d182ee3e-63cd-477e-a4a2-886d49456b9e)

Smiling Imp's recruitable Zelda &amp; Link mod for BGII, BG2EE, and EET.  Rescued from TeamBG.com's file storage area after its forum went down in 2022.  Updated with EE/EET compatibility by Austin.

Preserved on GitHub for posterity.  Bug fixed by Claude.

# Zelink change log

## 1.8.0 (2026-12-24, maintenance update)
- Component 9215 (random treasure) no longer adds the Magic Half Plate Armor (+2 luck).
- New optional component 9218: adds the Magic Half Plate Armor (+2 luck) to random treasure (BG2:EE and EET). It works with or without 9215, 9216 and 9217, in any order. The shop sells the armor as before.
- The original BG2 and BGT skip 9218, as they do 9216 and 9217.
- Install-tested (WeiDU, 2026-12-24) on BG2:EE and EET: 9216, 9217 and 9218 alone, before and after 9215, and taken out again in different orders; the odds of every treasure table add up, and uninstalling restores every file. The full set was installed on BG2:EE, EET, the original BG2 and BGT. Not played.

## 1.7.9 (2026-12-24, maintenance update)
- Component 9215 (random treasure) no longer adds the Magical Golden Horseshoe (+7 luck) and the Shadow Dragon Ninja Armor (+4 luck).
- New optional component 9216: adds the Magical Golden Horseshoe (+7 luck) to random treasure (BG2:EE and EET).
- New optional component 9217: adds the Shadow Dragon Ninja Armor (+4 luck) to random treasure (BG2:EE and EET).
- 9216 and 9217 work with or without 9215 and with each other, in any order. The shops sell both items as before.
- The original BG2 and BGT skip 9216 and 9217, because these games have no RNDTRES.2DA. 9215 adds only scrolls and potions there, as before.
- Install-tested (WeiDU, 2026-12-24) on BG2:EE and EET: 9216 and 9217 alone, before and after 9215, and taken out again in different orders; the odds of every treasure table add up, and uninstalling restores every file. The full set was installed on BG2:EE, EET, the original BG2 and BGT. Not played.

## 1.7.8 (2026-12-24, maintenance update)
- Component 9215 (random treasure) now uses the code shared by all mods maintained together. New rows in RNDTRES.2DA give the new items a share of the chances of similar treasure (same spell level, or same item type at about the same price). Before, an item needed a free or repeated place in the game's tables, and most tables had none.
- New in random treasure: 17 kinds of items the mod sells in numbers or gives to many creatures: Leiomano, Bomb, Nymph Lute, Frog Venom Arrow, Sectaur Arrows, Rupee, Magical Golden Horseshoe, Ring of Blurring, Patched Wolf Leather Jerkin, Hydra Leather Armor, Magic Half Plate Armor, Shadow Dragon Ninja Armor, Resplendent Ring Mail Armor and Hawkmail; on EET also the Ring of Slytherin, the Enchanted Traveler's Ring and the Magi Ring of Defense.
- Left out: unique items (1 to 3 copies), quest items, items without a price, items for which the game has no random treasure of the same type and price, and the Rapier of the Four Musketeers (four named owners).
- The name of the component says that it adds other items too.
- Install 9215 after mods that change random treasure: what a mod writes into the game's tables later stays hidden until a component of this kind is installed again.
- On the original BG2 and BGT, new rows of RNDSCROL.2DA now also hold a scroll that finds no free place in the game's table.
- Install-tested (WeiDU, 2026-12-24): 9215 in a run of its own on BG2:EE and EET without errors; the odds of every treasure table add up; uninstalling restores every file. Not played.

## 1.7.7 (2026-12-23, maintenance update)
- Fixed on the original BG2 and BGT: their GTIMES.IDS has no THREE_ROUNDS, so a timer was compiled with the value 0. The name is now added there.
- Install-tested (WeiDU, 2026-12-23), one choice per option group, without errors: BG2:ToB (22 of 24 components, 2 skipped with a message); BGT (22 of 24 components, 2 skipped with a message); BG2:EE (24 of 24). Uninstalled afterwards. Not play-tested.

## Version 1.7.6 (maintenance update, 2026-12-19)
- Throne of Bhaal: when the wand left with Tracy is handed over, the line "Tracy's courier finds you: your wand is recharged." appears over Player1's head and in the message log (new `tra/english/zltracy.tra` @1, written by Claude). In all 14 blocks of `scripts/zltracy.baf`, DisplayStringNoName puts it in the log; over the head it is DisplayStringHeadNoLog on the Enhanced Editions, so the log gets it once, and DisplayStringHead on the original BG2, which lacks that action and may log the line twice, depending on its baldur.ini settings.
- Text: Nabooru's line @4 in `tra/english/zlink29.tra` said Vextar was in the docks district, but he is reached through the Five Flagons (AR0509 to AR0511). It now reads "You can find Vextar at the Five Flagons in the Bridge District. Destroy him and bring back what is mine." English is the mod's only language, so there are no other translations to update.
- Decided, no change: Prince Myer keeps the catch-up experience of 1.7.5 when component 2 (his old level 0) is installed; the catch-up rule covers every recruitable character.
- Tested: see TESTING.txt (Zelink 1.7.6).

## Version 1.7.5 (maintenance update, 2026-12-19)
- Fix (GitHub issue 1, original BG2): the Fate Spirit's script for summoning Link, Zelda and Prince Myer in Throne of Bhaal (`scripts/zl4500.baf`) gave directions as names (`S`), which only the Enhanced Editions know (DIR.IDS). On the original BG2 the install stopped with "Type mismatch in Face argument of CreateCreature" and was rolled back. The three CreateCreature and three Face actions now use the number 0 (south), which every version reads the same way.
- Fix: Big Jim's sewer ending (after Veran's death) had no check on the quest stage, so it came back every time you spoke to him and the King Moblin ending (stage 5) could never start. The sewer ending now needs JIM below 3 and the King Moblin ending JIM 3 or 4; after King Moblin he has his finished line (`dlg/zlink75.d`).
- Fix: Link's line "Wow you look different!" to Aerie came while she still had her ogre form in the circus (her dialogue state 0). It now comes after she is restored (state 3, "My hands... my skin, it's real again!"). Reported on baldurs-gate.de.
- Throne of Bhaal: a wand left with Tracy (Waukeen's Promenade) to be recharged could not be fetched once Throne of Bhaal began. New `scripts/zltracy.baf`, added to the top of BALDUR.BCS and BALDUR25.BCS: when the ToB chapter starts, Player1 gets the wand with the charges Tracy would have given; it runs once.
- Catch-up experience (Enhanced Editions): Link, Zelda and Prince Myer get the shared es_catchup library (`lib/es_catchup.tpa`, variable ZL_CATCHUP), in their SoA scripts and in the ToB scripts ZLINK25, ZLZA25 and ZMYER25 that PDIALOG.2DA names (these did not exist before). Zelda's creature files ZLINK7 and ZLINK7T had no override script; they now get ZLZAMK, the name component 34 already uses for her. On the original BG2 the library prints a line and does nothing.
- The LANGUAGE line names the folder `english` in lower case, as it is on disk.
- Checked, no change: no other mod in the collection uses Zelink's short global names (CHECK, ITEMS, TRACY and others); the six dream scripts named in PDIALOG.2DA never existed, which only means no dream talks; the `!Exists()` names in the one-time spawn blocks of AR001Z, AR002Z and AR005Z are harmless; the Moblins and Goriyas are Fighters (a 2021 report said Paladins); the AR0020 script is extended, not replaced. Not checked: whether the Stalfos Knights in AR0603 still fight The Darkest Day's neutral ettin (they start neutral since 1.2).
- Tested: install and uninstall of components 0 and 34 on BG2:EE and EET with the final files, every check of zl175_test.py passing (on EET after narrowing one check that also counted other mods' Face lines in AR4500); the full component set (24 components) on BG2:EE and on EET, run before the Aerie and Water Weird changes, which the focused test covers.

## Version 1.7.4 (maintenance update, 2026-12-15)
- Fix: on BG2:EE and EET the English item descriptions in tra/english/setup.tra (17 lines with curly quotes, dashes and accented names such as Draupnir's "Þ") showed garbled characters. An earlier maintenance update had saved the file as UTF-8, but the installer converts the English folder from Windows-1252, so these characters were converted twice. The file is Windows-1252 again, with the same characters as Zelink 1.2; one apostrophe that had become a control character ("Aegis’") is restored. Checked with the mod's own iconv.

## Version 1.7.3 (maintenance update, 2026-12-12)
- Parties of more than six (SadoEE's big party, Player7 to Player32): the cutscenes ZLINK1 and ZLINK3-ZLINK7, their ESC skip (ZLCSKIP) and the Master Sword beam's global-script blocks (component 19) now also cover members 7 and up, who get Player6's block and spot (`lib/es_big_party.tpa`). When Zelink is installed first, SadoEE's own extender copies the ESC-skip lines but not the cutscene blocks or the beam blocks (tested). Install Zelink after SadoEE: installed before it, members 7 and up are left out of the cutscenes and never get the beam (nothing breaks; a reinstall of Zelink after SadoEE adds them). New zelink.ini with After = SadoEE for install tools.
- Lichdom: when Lichdom is installed first, Zelink's areas AR000Z-AR010Z get its "Player1 death does not end the game" flag (ARE 0x14 bit 4); when Lichdom comes later, its own area pass sets it.
- New component 35: Evasion applies to the area blasts of three items: Aladdin's Ring (Agannazar's Scorcher projectile), Dumbledore's Wand (Lightning Bolt) and Lucifer's Wings (Delayed Blast Fireball). Opcode 324 (SPLPROT row 63) first in those abilities, as Icewind Dale: Enhanced Edition does. New strings @9295-@9296.
- Checked, no change: Teleport without Error already blocks all eleven areas; Zelink has no familiar abilities; the purple markers of component 34 use only names both EEex and IEX provide.

## Version 1.7.2 (maintenance update, 2026-12-10)
- Fix: Vaati's quest (ZLINK28) used the global SALVATORE1, which BG1 NPCs in BG2 also uses for its quest with 7XCRE36 (values 3-22), so each quest could move the other. Zelink now uses ZLSALVA1 (all 73 uses in `dlg/zlink28.d`).
- Old saves: `scripts/zlsalva.baf` copies SALVATORE1 into ZLSALVA1 once (values 3-22, one-time flag ZLSALVMG set by `scripts/zlsalvb.baf`), added to the top of BALDUR.BCS (and BALDUR25.BCS where it exists). It is left out when BG1 NPCs in BG2 is installed (7XCRE36.CRE in the game), since the old value may then be BG1 NPCs' own.
- Tested on a clean BG2:EE copy: ZLINK28.DLG has 73 ZLSALVA1 and no SALVATORE1, the 20 copy blocks and the flag are in BALDUR.BCS and BALDUR25.BCS, uninstall identical. Not tested in a running game.

## Version 1.7.1 (maintenance update, 2026-12-10)
- Docs: README walkthrough has a Reputation section (six dialogue gains, +11 in all, no losses; three helmets give +10 while worn) and a Spells section (no new learnable spells; six items teach game spells).

## Version 1.7.0 (maintenance update, 2026-12-05)
- Fix: saving could be refused ("in dialog") near Zelink creatures that kept trying to start a conversation they could not reach, such as Impa next to Rielev's cell and the creatures near Minsc in Irenicus's dungeon. Zelink creatures that used the game's INITDLG, INITDLG2 or SHOUTDLG scripts now use Zelink copies (ZLINIT, ZLINIT2, ZLSHOUT) that try once, give up after three rounds, try again only after the party has left their sight, and never try while hostile (`lib/zl_fixes17.tpa`, `scripts/zlinit*.baf`, `scripts/zlshout.baf`).
- Fix: the "ocarina" in Link's Bag of Holding showed a line of dialogue as its name and description. It was TTPOT, a base-game test potion whose strings point at dialogue; Link now carries the same number of Potions of Extra Healing (POTN52), which heal the same 27 hit points.
- Fix: charged items in Zelink's creatures and shops that were stored with 0 charges (the Triforce of Courage, Navi, Miff and others) now start with the item's full charges, so the charges show without resting first.
- Fix: a dropped Sword of Wonders, Caliburn, Heart Container or Pet Slime was invisible on the ground (missing ground icon); they now use the game's long sword and miscellaneous ground icons.
- Fix: the Blue Sword's Draw Upon Holy Might, Caliburn's killing blow and the Kobold Arrows showed unrelated base-game lines (a reply of a joinable NPC, a Watcher's Keep journal entry, a dialogue question); they now show their own text (@9357-@9359).
- Fix: talking to Navi no longer plays Link's "Excuse me, princess" (`zlinkf.tra`); Aryll's line no longer plays it either (`zlink66.tra` @4).
- Fix: the Funny Looking Hat can be worn by Link as a Bard (no kit, Blade, Jester or Skald).
- Fix: Link's joinable-character map marker in the walkthrough marker components (29, 30) is purple instead of yellow, like component 34's markers.
- Link's voiced lines are now in the text: 60 dialogue lines that play one of his voice clips start with the words he says (for example his first meeting: "I am Link, professional zapper of dragons and rescuer of fair maidens."), and his sound set has text for the 24 spoken clips (@9370-@9393). Screams, music and non-speech clips are left without text. The words come from a speech-recognition transcript checked by hand (`tools/voice_text.py` in the work folder).
- New Triforce icons: the Triforces of Courage, Wisdom and Power (ZLINK3, ZLINK5, ZLINK9 BAMs) now show the full Triforce with their own piece in gold, on a transparent background, in the same 64x64 and 32x32 frames.
- Link's small portrait (Enhanced Editions) is now 108x168, made from the large portrait, so Infinity UI's dialogue portrait (106x167) is no longer a stretched 54x84 picture. The default UI scales it down.
- Descriptions: the Triforces of Courage, Wisdom and Power, Navi, Miff and the Funny Looking Hat now have STATISTICS sections listing their abilities, charges and weights; the hat has its own description (@9356) instead of repeating its name.
- New: with Golem Construction installed before Zelink, Doof sells his Helper Golem for the 1,000,000 gold he asks. It is Golem Construction's Perfect Clay Golem, summoned the way that mod summons a finished golem, and counts against its golem limit (`dlg/zl_doof_a7.d`, @9360-@9363).
- New: AR001Z has an entrance point at the spot the mod's cutscene uses, so the console warp C:MoveToArea("AR001Z") has somewhere to put the party. The readme lists the warp command for all eleven areas.
- New file Zelink-Items.md: what each of the 420 Zelink items does (type, weight, price, equipped effects and each ability with its charges), generated from the installed game files by `tools/items_reference.py` in the work folder.
- With Golem Construction installed, Doof's plain "Yes" only shows when the party cannot pay (`dlg/zl_doof_a7_yes.d`, ALTER_TRANS).
- Spelling and grammar pass over all 3,766 English strings with LanguageTool, checked by hand: "THACO" is now "THAC0" in 41 places (`setup.tra`), and 9 errors in banter are fixed ("their is", "laying around", "all of the sudden" three times, "eye sight", "hard working", "down time"; `bzlink.tra`, `zlink30.tra`). The other hits were names (Hyrule, Kafei, weapon names from myth), dialect and slang ("Mah Boi", "goin", "oughta") or missing commas in casual speech, which were left as written.
- Checked for the newer rules: the English text files are Windows-1252, which the installer converts to UTF-8 on the Enhanced Editions (HANDLE_CHARSETS), so no text needed repair; no 9023 option was added because the spell icons already have no grey background (README, components).
- Version 1.7.0: new Golem Construction compatibility, so the minor number goes up. Tested: install and uninstall on a plain BG2:EE game (main component and 17 others, no warnings; override and WeiDU.log back to their earlier state afterwards; dialog.tlk kept the added strings and was put back from a backup), and the main component over Golem Construction 6.4 (Doof's dialogue compiled with the purchase replies). Not played in a game: TESTING.txt section 1.7.0 lists the checks.

## Version 1.6.2 (maintenance update, 2026-11-29)
- Fix: the Postman's Box of Mushrooms errand can now be finished. Koume's first line (ZLINK49, state Talk1) needed the variable KOUME at 3, which only her own last line sets, so she never spoke; it now starts while KOUME is 3 or lower, the same way her sister Kotake's first line does (`dlg/zlink49.d`, main component).
- Walkthrough (README.md and the journal walkthrough of components 26 and 27, `tra/english/zlwalk.tra` @2 and @120): the errand is now step 7 of Kafei and Anju, with the Postman's 1,000 gold and Koume's +1 reputation counted. Kafei and Anju pays 1,550 gold; the quests pay 27,653 gold in all (27,628 with Maple's 50).
- The known issue about the errand is removed from README.md.
- Changed strings: `zlwalk.tra` @2 and @120 (English only; Zelink has no other language).
- Not tested in a game: no install was run for this version; TESTING.txt item G lists the check.

## Version 1.6.1 (maintenance update, 2026-11-29)
- Quest walkthroughs (README.md and the journal walkthroughs of components 26 and 27, `tra/english/zlwalk.tra` @1-@10): each quest's EXP section now also has a Gold line (gold paid by dialogues and scripts, Rupees dropped by the named enemies, costs) and a Rewards line (items, reputation, recruitable NPCs, quest items taken back), all read from the mod's .d, .baf, .cre, .are and .itm files.
- Gold in all: 26,653 gold paid by the quests (26,628 if you take Maple's 50 instead of 75) and 200 Rupees from the named enemies (base price 15,000 gp). Gold that creature files list as carried (Veran 100, King Moblin 10, Rubas 7,500) is not counted, because it was not confirmed that the game drops it. The total is in the readme's new TOTALS part and in `zlwalk.tra` @120 next to the EXP total.
- README.md now shows the EXP line of each quest too (until now only the journal text had it) and Ezlo's optional step in Zelda and the Wind Mage.
- Fix (text): Dampe and the Crypt Creeps said to give the mask to Dampe; he only checks that you carry it and does not take it.
- Known issue found, not fixed: the Postman's Box of Mushrooms errand cannot be finished, because Koume's dialogue (ZLINK49) only starts when the variable KOUME is 3 and nothing in the mod sets it, so his 1,000 gold and Koume's +1 reputation cannot be reached.
- Changed strings: `zlwalk.tra` @1-@10 and @120 (English only; Zelink has no other language).
- Not tested in a game: no install was run for this version; TESTING.txt item F lists the journal check.

## Version 1.6.0 (maintenance update, 2026-11-28)
- New stock group 9225-9228 for Zelink's two unique wands, Dumbledore's Wand (ZLIN166, 120,000 gp) and the Wand of Gamelon (ZLINK55, 275,000 gp). Each has 1 to 3 copies in the game, and Sleezenose's Bargain Emporium (ZLINK1) sells one of each, so under the 2026-11-28 rule (1-3 copies = unique) they get their own question: 9225 Infinite Stock, 9226 Minimum 1, 9227 Small Number (10 of each), 9228 Enter a number. Not installing the group keeps one of each.
- The potion and wand group (21, 9205-9208) now leaves those two wands alone: `lib/zl_shops.tpa` `zl_shop_infinite` takes `STR_VAR exclude`, and 9205-9208 pass the same list to the library.
- New strings @9280-@9281 (English only).
- `zelink/es_maint/es_maint.tpa` replaced with the 2026-11-28 (b) master (unique-stock group, wands in shop placement, `only` for esm_shop_stock).
- Tested on BG2:EE: 0 9225 (both wands infinite at ZLINK1) and 0 21 9228 typed 5 (5 each; 21 left them alone); uninstall identical both times.

## Version 1.5.0 (maintenance update, 2026-11-28)
- Component 21 (potions and wands in Zelink's shops) is now the Infinite Stock choice of a group of five: 9205 Mod Default, 9206 Mod Default, Minimum 1, 9207 Small Number (10 of each), 9208 Enter a number (asks again until it gets a whole number from 1 to 9999). Only one can be installed; to change it, uninstall the old choice first.
- Component 22 (Dimension Door scroll and Loo Roll of Wisdom at the game's scroll sellers) is now the Infinite Stock choice of the same five choices: 9200-9203 set those two scrolls at Thalantyr, Sorcerous Sundries, Belegarm, Lady Yuth, Sister Garlena, the Arcana Archives and the drow scroll merchant, and the scrolls in Zelink's own shops, to the chosen amount.
- New component 9210: Zelink's shop potions (Lon Lon Milk, Rainbow Swirl Potion, Devil's Blood, Green Tea, the two Mana Potions) and its two spell scrolls are also sold in stores that sell scrolls of the same level and potions within 1.5 times the price, unless an Infinite choice is installed. Zelink's own shops are left out. The readme lists the stores from the test game.
- New component 9215: the same items go into the random treasure tables (RNDTRES rows, RNDSCROL 1st); the readme lists the rows from the test game.
- `zelink/es_maint/es_maint.tpa` (the shared 2026-11-28 library) is new in this mod; Zelink's own `lib/zl_shops.tpa` still does components 20, 21 and 22.
- New strings @9270-@9279 (English only).
- Teleporting: the eleven Zelink areas are listed for Teleport without Error as BLOCK (other realms and Prince Myer's dream; the NPCs who take the party there also bring it back). The game has no area flag that stops teleporting, so the areas themselves are unchanged.
- Checked: no new creature models; component 34's moving marker is already installed only when EEex or IEX is installed first.
- Tested on a plain BG2:EE copy: 0 9206 9201 9210 9215 (stores and tables checked as files: 251 store additions; Rainbow Swirl Potion, Devil's Blood, Green Tea and the Dimension Door scroll in the tables), and 0 21 22 9210 (placement added nothing, as it should); both installed and uninstalled with identical game files afterwards. 9205, 9207, 9208, 9200, 9202 and 9203 were not installed in this test.

## Version 1.4.2 (maintenance update, 2026-11-26)
- Documentation: `README.md` at the package root, a Markdown copy of `zelink/zelinkreadme.rtf` with real section headings (the RTF readme stays).
- Documentation: one change log, `zelink/CHANGELOG.md`, one block per version without sub-headings. `Release-notes-2026-11-26.md` (a summary of 1.4.1 and the 1.4 block) was removed; versions 1.0, 1.2 and 1.3 were copied in from the readme's update history.
- No game files changed.

## Version 1.4.1 (maintenance update, 2026-11-26)
- **Sword of Truth (`ZLIN328.itm`):** its description promises "an extra 10 damage to ALL Evil", but the item applied a missing `EVILDAM.EFF` to its wielder, so nothing happened. It now hits evil targets for 10 extra damage (`ZLEVLDAM.EFF`, made at install from the game's `EVILDAM2.EFF`, on the melee attack with an ALIGN.IDS MASK_EVIL filter, the way the game's Daystar does it). The 1.4 note that the description does not say what the file should do was wrong.
- **Great Fairy's Sword (`ZLIN386.itm`):** `EVILDAM2.EFF` (2 extra damage) was an equipped effect on the wielder with an "anyone" filter, so equipping the sword hurt the wielder by 2. It is now applied on hit to evil targets, as on the game's Daystar (`SW1H31.ITM`), whose other effects this sword copies.
- Readme: the names of Link, Princess Zelda and Prince Myer in the list of joinable characters are now in bold.
- Tested: Install on a plain BG2:EE copy (no EET), which also covers the `WOLFVA` -> `WOLFVA01` change from 1.4.

## Version 1.4 (maintenance update, 2026-11-26)
- **Component 34 (Enhanced Editions):** purple map markers on Link, Zelda and Prince Myer while they are out of the party, after you have talked to them or had them in the party once. Without EEex or IEX: markers where they wait in Waukeen's Promenade (Shadows of Amn) or the Pocket Plane (Throne of Bhaal), shown only while the character is really in that area (`AreaCheckObject`). With EEex or IEX (found by `EEex_LuaAction` in `ACTION.IDS`): a marker that follows the character wherever they wait; Zelda, who had no override script, gets `ZLZAMK` for this (`lib/zl_npcmark.tpa`).
- `ZLIN190.itm` (Amulet of Vampire Wolf Summoning) summons `WOLFVA`, a Baldur's Gate 1 creature. EET brings it over, but BG2:EE alone does not have it, so the amulet summoned nothing there. On games without `WOLFVA.cre` it now summons BG2:EE's own `WOLFVA01`, which has the same statistics. This runs before the summon statistics are written, so the description matches.
- Spell icon option names changed to the standard wording: Normal Icons (Vanilla Style); Remastered BG Style (Red: Offense/Summons, Blue: Defensive/Restorative, White: Utility); Remastered IWD Style (Green: Summons, Red: Offense, Blue: Defensive/Restorative, White: Utility).
- Quest walkthroughs (`tra/english/zlwalk.tra`, journal components 26/27 and the readme): each ends with its EXP, quest EXP and the kill EXP of its named enemies, read from the mod's dialogue, script and creature files. Total: 48,010 quest EXP and 283,271 kill EXP for the quests' named enemies (about 331,281). Zelda and the Wind Mage now mentions the optional Funny Looking Hat (500 gold from Tingle), which calls Ezlo once for 5,000 EXP.
- Readme: 1.4 section, component 34 in the component list.
- Checked, no change: Every creature, item and spell the mod refers to exists in BG2:EE's own files or is made by the installer, except `WOLFVA` (fixed above) and `EVILDAM.EFF` (known issue: the Sword of Truth's equipped effect file exists in no game; its description does not say what it should do, so it is left as it is). Checked with `_tools/chitin_refs.py` against BG2:EE's `chitin.key`.
- Checked, no change: The scroll sellers' scrolls teach the game's own spells (Dimension Door and others), so no Class Spell Tool support is needed.
- Checked, no change: Voice check of all 234 voiced lines (faster-whisper): the mod plays short Zelda cartoon catchphrases ("Well, excuse me, Princess!", "Listen!", "Hey!") as flavour on many different lines, so nearly every line differs from its sound on purpose. Left as it is; no line plays a wrong file by mistake that could be found.
- Checked, no change: Forums: the Spanish Clandlan thread is gone; no other Zelink thread was found (it is only named in passing in the Spellhold Studios thread on BG1 NPCs for SoA/ToB). No GitHub repository.

## Version 1.3 (maintenance update)
- Dampe's reward could never be collected, because his dialogue waited for a quest variable that nothing set. Fixed.
- Throne of Bhaal: Link, Zelda and Myer now have "removed from party" dialogues (wait here, or go to the pocket plane). These dialogues were named in the game files but did not exist.
- Prince Myer's "removed from party" dialogue was installed under a different name from the one the game looks for. Fixed.
- The Fate Spirit can summon Link, Zelda and Myer. If it has to create them (a new Throne of Bhaal game, or a character you never recruited), they arrive with Throne of Bhaal values like the game's own companions of the same class: 2,500,000 XP to level up with, 94 HP, THAC0 9, matching saving throws, and weapon proficiencies at Throne of Bhaal totals. Link also arrives with the Master Sword, which Impa normally hands over in Irenicus's dungeon.
- New journal entries for Dampe, Kafei and Anju, Majora's Mask, Midna and the Sacred Realm, and Prince Myer's dream. Every journal entry now starts with a quest title.
- Princess Zelda was set to Lawful Evil. She is now Lawful Good.
- The main component has a fixed number (0) and label. New optional component 1 adds "ITEM SOURCE: Zelink" / "SPELL SOURCE: Zelink" to item and spell descriptions.
- Prince Myer had level 0, 0 XP and 7 HP, although his THAC0 and saving throws are those of a level 7 fighter. He is now a level 7 fighter with 90,000 XP and 50 HP, like Link. Optional component 2 keeps the old values.
- The Master Sword is +4 again (an earlier 1.3 build made it +5); Cromwell or Cespenar now upgrade it to +5 and +6. Its description had a typo (THACO) and listed half-elves, who could not actually use it; both fixed.
- New optional component group 3/4, who can wield the Master Sword: any non-evil character whose class can use bastard swords (component 3), or only Link and Princess Zelda (component 4, Enhanced Editions; on the original BG2 the sword keeps its original restriction to non-chaotic, non-evil elves). Without either component the original restriction applies.
- Prince Myer has weapon proficiencies: Short Sword 4 and Long Bow 2 (Throne of Bhaal version: Short Sword 5, Long Bow 3).
- Princess Zelda is now a Ranger with the Archer kit, with the Archer abilities for her level. Weapon proficiencies: Long Bow 4, Bastard Sword 1, Long Sword 1, Two-Weapon style 2 (Throne of Bhaal version: Long Bow 5, Bastard Sword 1, Long Sword 1, Two-Weapon style 3). She now starts with a Longbow +2 instead of her Shortbow +2.
- The Master Sword could be missed: if you told Impa "Sorry, but I have my own problems", she left without giving it. She now hands it over on that path too.
- New optional component 5: Zelda carries the Master Sword instead of Impa and gives it to you when you rescue her. A Throne of Bhaal Zelda created by the Fate Spirit brings it with her. Because Zelda carries it, it is dropped if she dies and cannot be lost.
- New item: Zelda's Bow of Light +5 (long bow). It fires its own +5 arrows of light without ammunition (normal arrows also work), each hit deals 1 extra fire and 1 extra magic damage, and it protects its wielder from blindness and cures it. Vaati carries it and drops it when he dies; a Throne of Bhaal Zelda created by the Fate Spirit brings it with her. Who can use it follows the Master Sword options (component 3: any non-evil character who can use long bows; component 4: Zelda only). Like the Sling of Everard, it fires its own ammunition by default but can also fire any arrows you load into it. Its icons and arrow graphics are original art in the mod's style. Optional component group 6/7/8 picks its look: glowing with animated arrows (default), solid bright colors, or no glow.
- Vaati had no death variable, so Impa never recognized his death and the Knights of the Triforce ceremony could not happen. Fixed.
- New optional component 9 (choose it instead of component 5): Sahasrahla carries the Master Sword instead of Impa and gives it to you after the first part of his history lesson in Waukeen's Promenade. Impa tells you where to find him.
- Readme: pictures of the Master Sword and Bow of Light graphics.
- Readme: list of joinable characters.
- Master Sword: +4, upgradable to +5 and +6 by Cromwell or Cespenar (Green Fairy plus a Star Sapphire or Diamond, plus gold). Sets Bastard Sword proficiency to 4 (5 when upgraded) while equipped. Its energy blast is now a sword beam that deals melee damage at long-bow range; the description said 1d4 damage but it did 1.
- New component 10: sepia-sketch description pictures for all Zelink items that used the mod's own art.
- New components 11 to 14: Link as a Bard (Blade, no kit, Jester or Skald). New components 15 and 16: Link's look (fighter or bard animation).
- Master Sword: the proficiency raise no longer lowers a higher proficiency. Its description now says that only its second melee attack mode dispels magic. Sister Garlena sells Green Fairies. Bard Link has Intelligence 13. New component 17 refreshes Bard Link's spells after later spell mods.
- New components 18 and 19: Master Sword beam at any time, or only at full hit points (no EEex needed).
- Intelligence: Link 17 (was 7), Prince Myer 13 (was 4); Zelda keeps 17. Bard Link no longer changes it.
- New components 20 to 24: unlimited ammunition, unlimited potions and wands, unlimited Zelink scrolls at the game's scroll sellers, vendor list in the journal, green vendor map markers. Summoned-creature statistics in item descriptions. Readme: install components, mod areas, vendors (and Zelink-Vendors.txt), summoned creatures, cutscenes, re-recruiting.
- Bug fixes: Dampe and the Crypt Creeps and Big Jim's second job could never be finished, because Master Stalfos and King Moblin had the wrong death variables. If you turned down Zelda's offer to join, King Harkinian never gave his reward (the dialogue set a local variable instead of the global one). Mikau, the spirit in AR2300, had no reachable dialogue. One of Pierre's dialogue conditions used an invalid variable scope.
- New: quest walkthrough section; components 25 to 30 (walkthrough journal entries and yellow quest map markers).
- New components 31 to 33: icons for the mod's spells. Blizzard's higher-level abilities used an icon that does not exist (SPWIx07B); they now use the Ice Storm icon.
- Readme: exact positions of Link, Zelda and Myer (a Gibberlings3 forum user could not find Zelda and Link). With component 29 or 30, a yellow map marker shows Link in Irenicus's dungeon until he joins.
- Enhanced Editions: Zelink's cutscenes can be skipped with ESC; skipping still moves the whole party.

## Version 1.2 (maintenance update)
- Monsters the mod places in Irenicus's dungeon start neutral and turn hostile when they see the party, so they no longer block resting from behind walls
- Fixed the Umar Hills invasion spawning a creature that does not exist (ICG0B02 instead of ICGOB02)
- Removed corrupted item entries from several creature files
- Corrected about 150 spelling errors and doubled words in the game text and this readme
- Full English spelling and grammar pass over all game text (about 620 more corrections), plus three lines that showed the wrong text: Zelda said "IMOEN2J" instead of Imoen saying "Yeah Zelda?", and two characters (Sahasrahla's history lesson and one of Ganon's minions) showed a different, out-of-place line to female player characters
- EE: small dialogue portraits are now 54x84
- The installer now also works on macOS and Linux (lower-case file names, forward slashes)

## Version 1.0 (14.04.2021)
- Added EE-EET compatibility
- Texts have been moved to tra files
- Organized folder structure
- Updated portraits of Link and Zelda to a variant with improved quality
