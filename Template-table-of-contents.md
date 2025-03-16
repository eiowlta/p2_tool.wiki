File directory
cpk
    bt_menu.bin$ "combat ui"
        2.gim "Image tile, combat UI, AUTO, RE, PACT, SKIP"
        6.png "Image tile, combat UI, NORMAL SINGLE Pact REAL SIMPLE"
        7.png "Image tile, combat UI, NORMAL SINGLE Pact"
        15.png "Image tile, combat UI, demon mood, Angry Happy Eager Scared"
    ca_cmn.bin$
        1.gim "Image tile, Casino game text"
        6.png "Image tile, playstation button symbols"
    card.bin$
        0.gim "Image, Casino playing card graphic"
    ch_menu.bin$ "ui elements"
        40.png "Image, Combat, Status effect background icon"
        41.png "Image tile, Combat, Status effect text icons"
        42.png "Image tile, Fortune telling effect"
    cm_menu.bin$ "ui elements"
        4.png "Image tile, UI elements, unused, inventory, status, persona"
        5.gim "Image, Key Items, In Lak'ech, graphic of the book and the text description"
        15.gim "Image, UI element, Pact"
        19.png "Image tile, UI elements Shortcut ON Delete Page Test Audio Next Page | Distribute Transform Condition Confirm Display Optimal Assume Execute Persona Details Effect Cancel Delete Switch Nullify Status Space Pact Mode Pause Menu Move Show Reset Input Auto Stule Kana Page View Back Help Next Stop Pass Play Size Fast Run Skill End Eng +-10"
        21.png "Image tile, UI Element, status command battle guard result analysis link skill attack order auto contact persona skill use item event item card equip city map town map shopping mall auto map condition config pact gallery entry system fusion item npc edit event edit tool menu new quest enemy edit phase edit music quest room quest menu strategy"
        24.png "Image tile, UI element, Status screen. sign blood level up bonus sp cost persona arcana level next rank type next exp skill lv. name assumed pact action fusion spell setting skills persona user item own arcana armor attack target legs accessory head body sex st vi dx ag lu lv. cut max demon director title mute admission affinity weapon defense"
        25.png "Image tile, status screen. st vi dx ag lu defense mattack mdefense attack"
        26.png "Image tile, enemy analysis screen. trait. normal drop rare drop 1. 2. 3. 4. 5. profile"
        27.png "image tile, equipment screen. weapon head body legs accessory"
        28.png "image, background for menu screens."
    EVTGB.BNP$ "ending epilogue slides"
        1_0001.png "the spectre has retreated to the deep corners of the subconscious: so too has her love, retreated to a world beyong her reach."
        2_0002.png "the city is showing signs of recovery... but many will never know the truth of what happened."
        3_0003.png "nonetheless, what he has left behind will live on in the hearts of the people."
        4_0004.png "at least, that's what i want to believe... i want to see his fire in their hearts..."
    gallerycg.bin$
        16.png  "gallery ui elements. no. title length play mode music style movie size."
    img_shop.bin$
        2.png "CD titles. erst zweit dritt viert"
        4.png "kuzunoha menu. spread registered solved searching request"
        6.png "special shop menus. type own value amount item amount menu title item amount coin amount price status details card course develop status oil fee material / needed equipped cost name rumor type"
    img_velvet.bin$
        6.png "velvet room menus. arcana own lv. name type needed components card assumed velvet stock party stock all stock rank result result amount"
        7.gim "velvet room cards. tarot card material card skill card incense card"
        8.png "velvet room card inventory. own total."
        10.png "velvet room menu background."
    result.bin$
        4.png "combat results, level up. max hp max sp."
        5.png "combat results. get exp money item lv. next exp:"
    shops
        gatten_sushi.gim "image. gatten sushi sign."
        hiiragi.gim "image. hiiragi psychotherapy sign."
        kuzunoha.png "image. kuzunoha agency sign."
        mu_continent.gim "image. mu sign."
        satomi.gim "image. satomi tadashi sign."
        shiraishi.png "image. izakaya shiraishi sign."
        sumaru_genie.gim "image. sumaru genie sign."
        time_castle.gim "image. time castle sign."
        tominaga.gim "image. tominaga chiropractic sign."
        toua_defense.gim "image. toua defense sign."
        trish.gim "image. trish's spring sign."
    syscg.bin$
        42.png "image tile. Special shop menus. total coin develop value fee."
        48.png "image tile. icon set."
    tilecg.bin$
        7.png "start of the game. disclaimer slide 1."
        13.png "start of the game. disclaimer slide 2."
eboot
    asm "these are scripts that are needed to make the mod work. do not alter them unless you know what you're doing."
        contact_script.js
        iso_loading.js
        locale.js
        misc_data.js
        strings.js "loads the string table."
        subtitles.js "enables the loading of subtitles in the fmv"
        symbols.js
        system.js "makes the playstation recognise that this is an english game."
        vwf.js "variable width font, makes the latin text less space hungry. if your localisation is monospaced, ie chinese or korean then you may need to look at this file."
    obj "you should not make changes to these files."
    strings "tables referenced throughout the game, only edit the msg files. Do not rename files."
        tables
            elevators.json "Select floor prompt for lifts."
        arcana.msg "names of arcana and enemy types."
        aroma.msg "aromatherapy names and descriptions."
        battle.msg "text used in combat to deliver messages and describe the action."
        card.msg "names and descriptions of all cards, tarot cards, skill cards, incense cards, special summoning cards."
        confirmation.msg "a popup message informing the player that they cannot leave the ship until they've finished the double dungeon."
        conv.js "converts the data into the separate demon and persona tables. do not make changes to this file."
        demon.msg "name of demons and their bio"
        dragon.msg "fortune telling effects."
        event.msg "names of locations that appear in events."
        floor_name.msg "names of all areas that you can see in the map."
        food.msg "name of all purchasable food items and the description of their effect. Changing this text description will not change the in-game effect, just the text."
        item.msg "name and descriptions of all consumable items and equipment."
        key_items.msg "name and descriptions of all key items."
        location.msg "rooms available to use in the quest creator, unused in eternal punishment, baggage from innocent sin."
        map_help.msg "the map legend that explains the icons."
        menu.msg "the descriptive text that appears at the top of the screen when you hover over a menu option."
        old_tables.json.txt "old master table, has been split into all the other tables, do not edit"
        party.msg "names and bio of party members. Remember that tatsuya's name is a variable."
        persona.msg "names and descriptions of personas."
        rumor.msg "demon rumors, special skills and legendary weapons."
        search.msg "manhunt quest line, accepted correct answers."
        skill.msg "names and descriptions of combat abilities."
        tmp.msg "contains floor/door names"
    subs "subtitles for the 2 fmvs that have japanese voice acting."
        F0143.srt "video subtitles, tatsuya remembering maya's death on the other side."
        F0154.srt "video subtitles, tatsuya remembering the end of innocent sin, the final goodbye before everyone lost their memories."
font "if you need special characters for your translation you need to add them here. Replace an empty slot."
    font_info_small.json "this maps the contents of the font_small.png, in the correct coordinate (just count, they're in order) declare the symbol that you have drawn in the png file."
    font_info.json "this maps the contents of the font0 and font1 files, one after the after. Type in the symbol in the coordinate that matches the location that you drew your symbol into."
    font_small.png "this is a smaller sized font used in some parts of the game."
    font0.png "these two have the normal sized font used in most parts of the game. Open the font map in an image editing program and draw your special character as a 16x16 unit."
    font1.png
text "the main folder, contains the buld of the text of the game."
    contact
        _enemy.bnp$ "dialogue with demons during contact. Each file here is one enemy, many of them share 'tones' and are very similar, complete duplicates have been merged in this template, that's why file 6-gentleman is not here, since it was a complete copy of another gentleman."
            10, 50, 126, 156, 162, 172, 180 - lunatic tone
            184, 186, 188 - slime tone
            38, 40 - heeho tone
            78, 82, 96, 134, 144, 176 - sacred beast tone
            52, 60, 62, 68, 72, 74, 84, 86, 94, 98, 122, 124, 128, 138, 140, 234, 240, 244, 246 - beast tone
            4, 16, 100, 238 - old man tone
            20, 76, 106, 108, 130, 152, 178, 204, 206, 210, 212 - vamp tone
            8, 14, 56, 66, 70, 80, 110, 112, 116, 118, 142, 154, 158, 160, 164, 174, 182, 192 - suspicious fellow tone
            136, 190, 232, 236, 242 - lady tone
            6, 12, 48, 54, 58, 194, 196, 218, 220, 222, 224, 226, 228, 230 - gentleman tone
            88, 148, 208 - gal tone
            18, 36, 198, 200 - youth tone
            42, 44, 114, 120, 166, 168, 202 - boy tone
            34, 46, 90, 132, 146, 214 - girl tone
        _persona.bnp$ "persona talk, special contact initiated by your equipped persona when they encounter a demon they're connected to."
        _player.bnp£ "dialogue from the party members during contact. The files are in this order: first a party member alone, then all the duos, then all the trio combos."
    dngscn "Text that appears when the player is in a dungeon. Many files are empty, do not modify the empty ones."
        0 extra dungeon final boss
        2 switch message
        3 zodiac password
        4 lab scientist 1
        5 lab scientist 2
        6 door closed
        8 monad crystal
        9 subway switch
        11-14 mu dungeon
        15-21 humgry msg
        22 dragon effect over
        23-34 map complented
        35-42 park flower riddle
        43-47 key card
        48-58 tv station
        59-62 school
        63-84 shelter
        85 lock combination
        86-88 sugimoto
        89-96 aromatherapy ends
        97-112 tv station
        113 sewer
        114-116 smile hirasaka
        117-118 start, school
        119-120 factory
        121 gold
        122 park
        123-125 asylum
        126 underwater ruins
        127 cd shop
        128-131 aerospace museum
        132 zodiac password
        133 factory password
        144 factory conveor belt
        145-153 sumaru castle
        154 nichirinmaru
        155 door
        156-161 monad shortcut
        162-171 ex dungeon heeho
        172 ex dungeon password
        173-177 ex dungeon jizo clues
        178 park
        191-193 cd shop
        194-195 find tatsuya
        196-197 monad mirror match
        198 find tatsuya
        199 ex dungeon
        200 lab fuse box
        201-202 katatsumuri 
        203 school
        204-205 sanitarium
        206 factory conveyor belts
        207 aerospace museum
        208-233 ex dungeon
        234 factory
        235 ex dungeon boss
        236-239 shop closed
        241 path blocked
        242 gym key
        243 ex dungeon password
        244 kasu high
        245-246 school
        249-252 additional scenario1
        255-257 additional scenario2
        266 additional scenario1
    event "two types, the ones related to events that the player can only see once [E], and the ones the player can access while free-roaming and vising various repeatable locations [M]"
        eventfile	location
        E0000	Alaya
        E000a	gameover
        E00a0	amenotorifune
        e00a1	amenotorifune
        e00a2	system messages
        e00a3	amenotorifune
        e00a4	amenotorifune
        e00a5	amenotorifune
        e00a6	amenotorifune
        e00a7	amenotorifune
        e00aa	amenotorifune
        e00ab	amenotorifune
        e00ac	amenotorifune
        e00ad	Alaya
        e00ae	sumaru castle
        e00af	sumaru castle, kegare chamber
        e000b	sevens
        e00b0	sumaru castle, warrior chamber
        e00b1	sumaru castle, princess chamber
        e00b2	sumaru castle
        e00b3	sumaru castle
        e00b4	sumaru castle
        e00b5	sumaru castle
        e00b6	monad
        e00b7	monad flashback
        e00b8	monad
        e00b9	monad flashback
        e00ba	monad
        e00bb	monad
        e00bc	monad
        e00bd	monad flashback
        e00be	monad
        e00bf	monad
        e000c	sevens
        e00c0	monad
        e00c1	monad
        e00c2	monad
        e00c3	monad flashback
        e00c4	monad
        e00c5	monad
        e00c6	epilogue kismet
        e00c7	epilogue graveyard
        e00c8	epilogue p1 squad
        e00c9	epilogue alaya
        e00ca	epilogue beach
        e00cc	elly flashback
        e000d	sevens
        e00d1	gameover
        e000e	sevens
        e00e5	lone shadow1 part A
        e00e6	lone shadow1 part A
        e00e7	lone shadow1 part A complete, start part b, part b complete
        e00e8	lone shadow1, part c start, additional dialogue
        e00e9	lone shadow1, part c
        e00ea	lone shadow1, part c
        e00eb	lone shadow1, part c
        e00ec	lone shadow1, part c
        e00ed	lone shadow1, part d
        e00ee	lone shadow1, part d, part e
        e00ef	lone shadow1, part e complete
        e000f	kuzunoha first scene
        e00f0	lone shadow1, system message?
        e00f1	tatsuya scenario system messages?
        e00f2	loneshadow2, part a complete
        e00f3	lone shadow2, partb complete
        e00f4	lone shadow2, part c
        e00f5	lone shadow2, part c
        e00f6	lone shadow2, part c
        e00f7	lone shadow2, part c
        e00f8	lone shadow2, part c
        e00f9	lone shadow2, part c
        e00fa	lone shadow2, part c
        e00fe	lone shadow2, part c
        e0001	conference room
        e001a	aero museum
        e001c	aero museum
        e001d	aero museum
        e001e	aero museum
        e001f	aero museum
        e0002	kismet intro
        e002a	pd after sevens
        e002b	ulala at gold
        e002c	kismet after sanitarium
        e002d	kismet after aero
        e002e	pd before gold
        e0003	kismet intro
        e003a	before zodiac
        e003b	zodiac
        e003c	zodiac
        e003d	zodiac
        e003e	zodiac
        e003f	after zodiac
        e0004	kismet intro
        e004a	lab
        e004b	lab
        e004c	lab
        e004d	lab
        e004f	lab
        e0005	kismet intro
        e005a	tv
        e005b	tv
        e005c	tv
        e005d	tv
        e005e	tv
        e005f	tv
        e0006	sevens
        e006b	after tv
        e006c	before smile
        e0007	sevens
        e007a	aoba park
        e007b	aoba park
        e007c	before nichirinmaru
        e007d	before nichirinmaru
        e007e	nichirinmaru
        e007f	nichirinmaru
        e0008	sevens
        e008a	alaya flashback
        e008b	alaya flashback
        e008c	alaya flashback
        e008d	alaya cavern
        e008f	alaya cavern nanjo
        e0009	sevens, meeting joker
        e009b	alaya, tatsuya
        e009c	alaya, tatsuya
        e009d	subway
        e009e	subway
        e009f	amenotorifune
        e0010	2x slash first scene
        e010a	dlc3 part a
        e010b	dlc3 part a
        e010c	dlc3 part a
        e010d	dlc3 part a
        e010e	dlc3 part a complete
        e010f	dlc3 part b virochana
        e0011	parabellum first meeting with baofu
        e011a	dlc3 part H Morse old one, need bad end
        e011b	part h bad end result
        e011c	dlc3 part I dagon half of it
        e011d	dlc3 part I dagon second half
        e011e	dlc3 part J cthulhu first half
        e011f	dlc3 part J cthulhu 2nd half
        e0012	first scene in sanitarium
        e012a	dupes of cthulhu part 2
        e012b	dupes of cthulhu part 2
        e012c	dupes of cthulhu part 2
        e012d	dupes of cthulhu part 2
        e012e	dupes of cthulhu part 2
        e012f	dupes of cthulhu part 2
        e0013	sanitarium
        e0014	sanitarium
        e0015	yung pao
        e0016	sanitarium
        e0018	after sanitarium
        e0019	aero museum
        e0020	aero museum
        e0021	aero museum
        e0022	aero museum
        e0023	aero boss
        e0024	aero 
        e0025	after aero
        e0026	kismet lobby
        e0027	kismet
        e0028	kismet
        e0029	baofus lair
        e0030	gold
        e0034	pd
        e0035	pick up makimura
        e0036	gold gym
        e0037	gold gym
        e0038	gold boss
        e0039	gold after boss
        e0040	aoba park sneak
        e0041	kuzunoha branching line
        e0042	bar scene at branch
        e0043	katsu maya at branch
        e0044	bar scene part 2
        e0045	hotel pleiades
        e0046	sewers
        e0047	sewers
        e0048	sewers
        e0049	sewers
        e0050	lab
        e0051	lab
        e0052	lab
        e0053	tv
        e0054	tv
        e0055	tv
        e0056	tv
        e0057	tv
        e0058	tv
        e0059	tv
        e0060	tv
        e0061	tv
        e0062	tv
        e0063	tv
        e0064	tv
        e0065	tv
        e0066	tv
        e0067	tv
        e0068	after tv
        e0070	seminar
        e0071	seminar
        e0072	seminar
        e0073	seminar
        e0074	seminar
        e0075	aoba park sneak 2
        e0076	aoba park sneak 2
        e0077	aoba park sneak 2
        e0078	aoba park sneak 2
        e0079	conference room
        e0080	nichirinmaru
        e0081	nichirinmaru
        e0082	nichirinmaru
        e0083	nichirinmaru
        e0084	undersea
        e0085	undersea
        e0086	undersea
        e0087	undersea kandori
        e0088	finishing undersea
        e0089	before alaya shrine cavern
        e0090	alaya cavern
        e0092	alaya flashback
        e0093	alaya flashback
        e0095	alaya flashback
        e0096	alaya cavern
        e0098	alaya flashback
        e0099	alaya cavern
        e0100	lone shadow2, part c, part d
        e0101	lone shadow2, part d
        e0102	lone shadow2, part d
        e0103	lone shadow2, part d
        e0104	lone shadow2, part d complete, part e
        e0105	loneshadow2 part e
        e0106	loneshadow2 part e
        e0107	loneshadow2 part e complete
        e0110	dlc3 part b virochana, bad end
        e0111	dlc 3 part c sakya, good end
        e0112	dlc 3 part c sakya,  bad end
        e0113	dlc 3 part d azazel
        e0114	dlc 3 part d azazel complete
        e0115	dlc 3 part e izanami good end
        e0116	dlc 3 part e izanami bad end
        e0117	dlc 3 part f angra mainyu, first & 2nd pt good end
        e0118	dlc 3 part f angra mainyu,bad end
        e0119	dlc 3 part g nodens complete
        e0120	dlc 3 part k faceless
        e0121	dlc 3 part k faceless after battle
        e0122	dlc 3 part k hospital complete
        e0123	cthulhu dupes
        e0124	cthulhu dupes
        e0125	loneshadow gameover text
        e0126	cthulhu dupes
        e0127	cthulhu dupes
        e0128	cthulhu dupes
        e0129	cthulhu dupes
        mapfile	location
        m0000	time castle
        m000a	Alaya
        m00a0	kadath satomi
        m000b	Alaya
        m000c	shiraishi
        m000d	shiraishi
        m000e	toa
        m000f	toa
        m0001	time castle
        m001a	bikini line
        m001b	bikini line
        m001c	satomi 7
        m001d	satomi 7
        m001e	mu
        m001f	mu
        m0002	kaori
        m002a	kuzunoha
        m002b	kuzunoha
        m002c	satomi 1
        m002d	satomi 1
        m002e	kismet
        m002f	kismet
        m0003	kaori
        m003a	PD
        m003b	PD
        m003c	clair de lune
        m003d	clair de lune
        m003e	padparacha
        m003f	padparacha
        m0004	gatten
        m004a	sevens
        m004b	sevens
        m004c	sevens
        m004d	sevens
        m0005	gatten
        m005a	mu
        m005b	genie affinity
        m005c	trish
        m005d	mu
        m005e	mu
        m0006	satomi 6
        m006a	system msg
        m006b	menu msg
        m006c	climax theater
        m006d	debug msg
        m006e	debug msg
        m006f	velvet room
        m0007	satomi 6
        m0008	velvet room
        m008f	debug msg
        m0009	velvet room
        m009f	kadath satomi
        m0010	dr tomi
        m0011	dr tomi
        m0012	satomi 5
        m0013	satomi 5
        m0014	sum prison
        m0015	sum prison
        m0016	tony
        m0017	tony
        m0018	peace diner
        m0019	peace diner
        m0022	parabellum
        m0023	parabellum
        m0024	rosa candida
        m0025	rosa candida
        m0026	aether
        m0027	aether
        m0028	2x slash
        m0029	2x slash
        m0030	genie 
        m0031	genie
        m0032	jolly roger
        m0033	jolly roger
        m0034	hiiragi
        m0035	hiiragi
        m0036	satomi 2
        m0037	satomi 2
        m0038	lunar palace
        m0039	lunar palace
        m0040	ebony
        m0041	ebony
        m0042	hotel pleiades
        m0043	kismet
        m0044	baofus lair
        m0045	kismet lobby
        m0046	kismet lobby
        m0047	tv
        m0048	sevens
        m0049	sevens
        m0050	sanitarium
        m0051	gold
        m0052	kasu high
        m0053	kasu high
        m0054	extra dungeon velvet room
        m0055	extra dungeon
        m0056	extra dungeon
        m0058	trish
        m0059	extra dungeon?
        m0064	extra dungeon
        m0065	dlc igor velvet room
        m0068	velvet room
        m0069	velvet room
        249-252 - additional scenario zodiac dungeon text
        255-257 - additional scenario laboratory dungeon text
        266 - additional scenario dungeon text
    f_bw "boss battle dialogue"
        9_0000.msg "boss fight against tatsuya sudou, should match file 108"
        102_0000.msg "final boss fight, transition into phase 2, should match file 111."
        108_0000.msg "boss fight against tatsuya sudou, should match file 9"
        111_0000.msg "final boss fight, transition into phase 2, should match file 102."
    mmap "this contains overworld dialogue with map npcs."
        mmap01.msg "Rengedai overworld banter"
        mmap02.msg "hirasaka overworld banter"
        mmap03.msg "yumezaki overworld banter"
        mmap04.msg "aoba overworld banter"
        mmap05.msg "kounan overworld banter"
        mmap06.msg "narumi overworld banter"
        mmap07.msg "mt katatsumuri banter"
    cdshop.msg "dialogue in the cd shop. this shop is special since it's also a dungeon, that's why it's text is a separate folder."
    pdemo.msg "this is a list of all the summoning messages you hear when you fuse a persona."
mod.json "provide information about your mod here. Declare which game it is for (ep or is), which language you're translating to, which language you're translating from (for ep it is always jp, for innocent sin you can use the EU or NA release of the game as your base). You do not need to change the other values."