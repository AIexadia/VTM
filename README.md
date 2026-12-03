V1.0
-First version of the Web App

V1.1
-Added Damage section
-Implemented safety net
-Made all extra modules (Probability, Damage, and future ones), work off of a "Tabs" system.

V1.2
-Changed preset list to be scrollable, default showing 3 items, with the ability to change how many are shown.
-Made it possible to rearrange presets, or have them rearrange themselves based on how most recently used.

V1.2.1
-Added a "Mod" input for Dice Pools that can be toggled on and off.

V1.2.2
-Added modifier input for Difficulty (from -8 to 8, but difficulty clamps between 2 and 10)

V1.3
-Added Settings menu (top right)
-Added "Rules" Settings Subsection
-Added M20 Thresholds Toggle, this implements a ruling from WoD Mage The Ascention ruling for difficulties higher than 9.
-Added "UI Options" Settings Subsection
-Added "Botch Toggle", hides the botch toggles in the rollers.
-Added "Instant Results", skips rolling animation.
-Added "Cookie Refresh", everytime the page is loaded, all stores cookies are refreshed.
-Added "Appearance" Settings Subsection
-Added Accent color, and background tint options. Along with a Reset colors button.
-Added "Danger Zone" Settings Subsection, along with a button to clear all saved data.
V1.3.1
-Added Average Damage expected on damage roller

V1.3.2
-Added "Wide Aspect" toggle in the settings menu, under "UI Options".
-Added Single Roll button, to roll a single D10 (and a toggle for it in settings).
-Changed M20 Thresholds to start at a 10 or higher.

V1.4
-Changed all toggles to be the same style (buttons with an icon)
-Added a new setting under "Appearance" called "Toggle Style" which changes all toggle buttons to words rather than symbols.
-Added a "Single Roll" button, which rolls a single D10.
-Added Average Successes Expected for the main roller, and a toggle to hide Averages (both for Main and Damage rollers)
-Changed the M20 Thresholds to have a maximum difficulty of 10 before needing more successes.
-Added the ability for a custom background tint color.
-Adjusted how the page resizes itself to account for Wide Aspect mode.
-Added a toggle to let presets load the Mods that they were saved with.

V1.4.1
-Preset Changes:
-Changed Presets so they show on 2 separate columns.
-Saved presets no longer show all their info on the button, only the amount of dice, and the difficulty. The text on presets is now centered.
-If a preset was saved with MODS, it shows a + or - (depending if the mod in memory is positive or negative).
-If a preset was saved with Specialty enabled, it shows the dice pool part of the info in Bold.
-When a preset button is hovered over, it shows the full info saved to the preset.
-Added the ability to right click a preset, opening a context menu which replaces the previous delete button.
-Context menu has the option to delete a preset.
-Presets can now be renamed in the context menu. A new preset being saved with the same name as another will give an error.
-Shift-Clicking a preset forces a quick roll with MODS enabled on the preset.
-Removed the drag handle in place of a Drag-n-Hold system to rearrange presets.
V1.4.2
-Fixed an error that didn't update AVG damage expected when toggling Specialty or Botch.

V1.5
-Added changelog button.
-Added the ability to shift+click/right-click the "Single Roll" button, and have it add/remove 1 dice to the last roll, which is accounted for in results.
-Added a new Module "Initiative", this functions as an Initiative Tracker.
-It is possible to "Host" an initiative tracker, so that those that join with the code get to see the tracker as well.
-Added a new subsection to the settings menu called "Modules", which enables and disables modules.
-Added "Main Roller" toggle in the settings menu, under "UI Options". This turns off the main roller, which in turn lets users enable the new "Simple Roller" toggle. It also hides the Probability module, and when both the main roller and simple roller are off, the extra modules treat the "Wide Aspect" toggle as always off.

V1.5.1
-Added README.md file
-Added "Fresh Initiative" toggle to the Initiative Tracker. When enabled, a new D10 roll for initiative is done at the start of each round.
-Dice rolling SFX plays each time a new round begins when this option is turned on.
-When at least 1 turn has passed on the first round, the "Roll Initiative" button grays out, and pressing it shows a confirm message to reset rounds, should it be pressed again within 4 seconds.
-Changelog now automatically updates from the repo.

V1.5.2
-Initiative Tracker Changes:
-Added the ability to have the actor whose turn is active, delay their turn by holding click on them and dragging them to the desired position
-Added an "Undo" button, which can undo almost any action taken in the tracker
V1.5.3
-Initiative Tracker Changes:
-Added Celerity Turns tracking, right clicking an actor let's the user designate them as a "Celerity User", which shows a Celerity field with - and + buttons. These can only be set before the first actor delays, or takes their turn. After which, they become locked until the next round. Once a round would normally end, it wraps back around through all Celerity Users, until they have no celerity turns left. After which, the round ends.
-Added the "Actor List" and the ability to save actors as presets. The list can be searched, sorted, and updated. Adding any duplicate actors marks them as such between brackets. Saving a preset of an actor already on the list asks the user to confirm, and then replaces the actor preset.
-Changed a lot of button labels. Mainly, the "Roll Inititative" button now starts the encounter (or ends it), and the "Next Round" button now reads "Start Round" at first. Rounds no longer start automatically, and the start round button must be clicked before locking in data (like celerity uses, and initiative).
-Added a new Actor toggle for revealing an actor's name. This saves to an actor's preset.
-Made it so that remote clients can't see an unrevealed actor's name, and instead show as "Enemy [X]", the X being number of enemy.
-Moved all tag related actor toggles to their own submenu within the context menu.
-Added an Auto Update option to the tracker, when enabled, it automatically updates presets with changes on the tracker (but not if they're duplicates of actors).

V1.5.4
-Initiative Tracker Changes:
-Added 2 more Actor Tags.
-Player: Always revealed, doesn't store nor show the Reveal tag.
-Enemy: Always hidden, doesn't store the reveal tag, but can be manually revealed mid-encounter.
-Persistent tag moved out of the submenu, and made back into it's own button on the normal context menu.
-Hidden Actor Names are numbered in order accounting for revealed actors.
-Fixed some "Hover over" text.

V1.6
-Added "Rule Book" button to the top right of the page. This let's you load the core rule book PDF for VTM v20, and it acts as a PDF Viewer of it, with built-in indexes for ease of search.

V2.0
-General Changes:
All numbered input fields now select the whole input when clicked.
-Rule Book Changes:
-Added a new "Exact" search button to look for exact words and sentences within the PDF.
-Made it possible to select text within the PDF (consequently allowing to copy said selection).
-Main Roller Changes:
-Added an "Action" input field to the roller. This one represents a given action's number in a chain of multiple actions. The final dice pool is divided by this number, rounded down. If the dice pool would be 0 due to this, the action cannot be performed.
-Added Character Manager:
-An entire manager for character sheets that includes everything in the Sheet Template from the book, and more.
-This addition hooks directly into the main roller, including rolls, and even initiative.
-Added a new Module called "Character" which let's the user have easy access to a chosen character for the sake of playing and rolling using their attributes.
-Implemented Account Sign-in and remote data storage. With an account signed in, all settings and data are now stored in server, rather than just your browser/cookies.

V2.0.1
-Character Managed Changes:
-Added the ability to share and sync characters with other users by using a code.

V2.1
-General Changes:
-The Initiative Tracker, Character module, and Character Manager now require being signed in.
-Initiative Tracker Changes:
-Removed the "Add new actor" button.
-Added a "Rolls" section, letting the host call for rolls and see their results.
-Added a roll "History" for the host.
-Character Manager Changes:
-Characters are now shared by Player ID instead of codes.
-Users can share up to 3 characters at a time.
-Hosts can now edit a joiner's character if it's already shared with them.
-Out-of-clan Disciplines added during character creation now count as clan Disciplines (except for Caitiff).
-Disciplines can be marked as clan (or out-of-clan) in Free-form edit and XP mode.
-Fixed Celerity Actions not showing on an actor's initiative mod.

V2.2
-Settings Changes:
-Account options moved into their own "Account…" overlay, with a cleaner Player ID display.
-Character Manager Changes:
-Merits & Flaws can be picked from the book's list, filling in their cost.
-Right-clicking a trait, Background, Merit, Flaw, Clan, Nature, Demeanor, or the Health / Blood Pool / Willpower labels opens a menu linking to its page in the Rule Book.
-Added the Random Character Generator as a new character option (pick a clan or random, a name, and XP to spend).

V2.3
-Character Manager Changes:
-Replaced the character dropdown with a character browser: character cards with key stats, folders, search and sorting. Synced characters show up there too.
-Folders sync between devices with your account.
-Random Character Generator:
-Its options now use toggles like the Settings menu.
-Added Merits & Flaws options: max cost and target points for each.
-Added a "Carried equipment" option: up to 3 weapons (including Feral Claws) and armor, when they fit the character.
-Feral Claws and other natural weapons attack with Dexterity + Brawl.
-Hovering a Background, Merit or Flaw shows a short summary (also shown in its right-click menu).
-Disciplines and Backgrounds can be rolled. The Quick Roller's "Other" tab is now "Virtues", and a new "Other" tab holds Disciplines and Backgrounds.
-Added a "Defensive Maneuver" button (Block, Dodge, Parry). It and the Soak button now sit under Health.
-Initiative Tracker Changes:
-Celerity actions cost one blood point each (not limited by Generation), and you can't take more than your blood allows.
-Right-clicking an actor lets the host call for a roll from them, even when it isn't their turn.
-The Start round / Next turn / End round button fills the rest of its row.
-The dice sound plays when someone else's rolled result comes in.

V2.4
-Character Manager Changes:
-Renamed "Defensive Maneuver" to "Defend". Soak and Defend now share their own row under the damage/heal buttons.
-Blood Pool (Spend, Feed, Boost) and Willpower (Spend, Regain) buttons use the same even row design.
-Folders in the character browser are full width on phones.
-Folder names save with Enter, the ✓ button, or tapping elsewhere (✕ or Esc cancels).
-Random Character Generator:
-Added a Class option (Bruiser, Gunner, Mage, Charmer, Controller, Rogue) that steers the character and concept toward a theme.
-Names now fit the character's nationality and repeat far less.
-Initiative Tracker Changes:
-Players hear a notification sound when the host calls a roll from them.
-A player's characters already in the tracker are recognized when they rejoin (any room, any device signed into their account), so they don't need to be re-added.
-Fixed typing in names and other fields on phones getting cut off by background updates.

V2.4.1
-Sync Changes:
-Syncs only when something really changed, and an edit counts once it's confirmed (Enter, Tab or clicking elsewhere). Changes from other devices are checked every 30 seconds.
-Fixed adding a Discipline or Background sometimes doing nothing when a sync or tracker update arrived while typing its name.
-Fixed dropdowns and expanded sections (like "V20 experience costs") closing or resetting every few seconds while signed in.

V2.5
-Renamed the app to "VTM Player Companion". The subtitle changes between the Roller and Characters views.
-Added a notifications center (bell next to Settings) for things like characters shared with you, access changes and settings changed on another device. Clear them one by one or all at once.
-Settings Changes:
-The Account overlay lists the characters you're sharing, each with a shortcut to its share menu.
-Character Manager Changes:
-Added Stored Equipment next to Carried Equipment in Details > Possessions. Drag weapons and armor between them (or use Store / Carry). Stored items aren't usable in play.
-Reordered the character buttons: Export sits next to Import, then Share; Delete (or Remove) is at the far end.
-Fixed the "Synced" label and the share access dropdown text not being centered.

V2.6
-Added Friends (button next to Notifications): add players by their player ID, accept or decline requests from the notification or the Friends panel, and share sheets straight to a friend. Needs the updated sync server.
-Added Usernames: everyone signed in picks one, and it's the only name other players see (sharing, friends, XP stamps). Your Google name and email stay private. Change it in Settings > Account.
-Character Manager Changes:
-Experience flags use the Settings-style toggles, on one row when there's room.
-XP awards show who added them, and who last edited them and when.
-Backstory and Other Facts have a text editor: bold, italic, underline, strikethrough, headings, lists, quotes and text colours.
-Other Facts can be shown in up to 3 columns, with optional column breaks.
-Initiative Tracker Changes:
-Joiners hear the dice sound when a new round starts.
-Fixed the Details tab not showing for characters.
-Fixed Celerity actions planned between rounds changing initiative before the next round starts.
-Fixed Merits and Flaws added in Free-form edit not filling in their cost from the book.

V2.7
-Friends hosting a room now send you a notification with a Join button, and the Friends panel shows a Join room button while they host. No code needed. Needs the updated sync server.
-Notifications play the dice-call sound.
-Added character portraits: add a square image in Free-form edit (with a crop overlay), shown on the Sheet tab, the character bar and the character browser. Portraits sync and share separately from the sheet, so editing a sheet never re-sends the picture. Needs the updated sync server.
-Added the Thin Blood template (5/3/1 Attributes, 11/6/3 Abilities, 3 Virtue dots, no freebie points). Always Caitiff, never takes the Generation or Status Backgrounds, and always has the Fourteenth Generation and Thin Blood Flaws, or the Fifteenth Generation Flaw, picked in Finishing touches or by the Random Character Generator.
-Fourteenth Generation, Fifteenth Generation and Thin Blood Flaws now apply: Spend, Boost and Celerity cost double blood, Fourteenth Generation can't use its last 2 blood for them, and Fifteenth Generation keeps Disciplines at 3 or less.
-Removed the Ghoul and Mortal templates until they're implemented.
-Initiative Tracker Changes:
-Removed Call Roll: every roll made in a room now goes to the room's roll history. The host's show as the Storyteller, a joiner's as their character in the tracker (the one active in the Characters module if they have several).
-Joiners can open the roll history and see each outcome; the host also sees each die (hover when there are too many to list).
-Added Hide Roll (next to the roll buttons while in a room): rolls made with it on stay private. It turns off when you leave the room.
-Character Manager Changes:
-Added Show Progression (Sheet tab, next to Play and Free-form edit): colours each dot by how it was gained, Base, Freebies or XP.
-Backgrounds, Merits and Flaws that aren't in the book can have their own hover text, set in their note dialog and kept separate from the note.
-The XP log can be collapsed, and shows the latest 10 entries with pages for older ones.
-Added Deterioration (third mode next to Play and Free-form edit): lower a trait after story events, at no cost. It's noted in the XP log, and Show Progression shows how many dots each trait lost.
-Added Planning (next to Spend XP): plan raises on the sheet in the accent colour without changing anything, then review, reorder and confirm them one dot at a time in XP Plan, with the total XP needed and how much is missing.
-The sheet always goes back to Play when you leave the Sheet tab, and Free-form edit is never saved or synced.
-Every section of the Details tab can be collapsed, and so can each Expanded Background; hovering a collapsed one shows the start of its details.
-Added Derangements to the Details tab: pick one from the book (its text is read from the rulebook, with a page reference) or write your own with its own hover text. Each one collapses, showing a summary on hover.

V3.0
-Added Goon HP to the New Character overlay: the character only has 4 Health Levels (Hurt -1, Wounded -3, Crippled -5, Incapacitated). The Aggravated Penalties setting still applies.
-Added a Dossier tab to characters (between Story Progression and Tracker), where you can create a Note Board: a corkboard of pinned notes you can drag around, tie together with red string, give shapes and colours, and collapse to their title.
-Containers hold other notes, and collapsing one hides everything inside it.
-Strings come in several colours (new strings take the last colour used). They run over the notes they cross, and fade over whatever you hover.
-Text can be written straight on the board, then moved, resized and turned, in the titles or details font.
-Right-click the board (or press and hold) to add things, and right-click anything on it for its shape, colour, font, strings and so on; double-click anything to edit its text.
-The board syncs on its own, apart from the rest of the character, with room for a couple of thousand notes.
-Strings can carry a label (double-click a string, or right-click it).
-Notes can be stamped Final Death, Torpor, Missing, Diablerized, Blood Bound, Ally, Enemy or Suspect.
-Search the board: everything else dims, and Enter zooms to what's found (Ctrl+F).
-Select several things with Shift-click, Shift-drag a box or Ctrl+A, then move, recolour, reshape, stamp, collapse or delete them together.
-Undo and redo (Ctrl+Z / Ctrl+Y, or the arrows by the zoom).
-Added Privacy to shared characters: once a character is shared with a Viewer, everything on it is private to view-only people until you choose what they see. People who can edit always see everything.
-The Privacy button (next to Sharing) has presets: Name only, Identity, At the table, Character sheet and Everything.
-Or pick on the sheet itself: tabs, sections, subsections, single fields and board notes can each be made visible or private; making something private takes back what was picked inside it.
-View-only people get the sheet with the private parts taken out, and they stay off the character's card too (clan, generation, blood, willpower, humanity, XP...).
-A room's host still sees the whole sheet of a character added to the encounter.
-Needs the updated sync server.
-Added account tiers: Guest, Player and Storyteller, shown as a badge next to usernames.
-New accounts start as Guests: they get the Roller and Rule Book (saved on their device) and can request access, with an optional note, from Characters or Initiative. Accounts made before this are Players.
-Storytellers can share up to 50 characters; Players can share 10.
-Rooms need an account with access, and the host sees each watcher's tier.
-A banned account only shows that it's banned (and why) until it signs out.
-Needs the updated sync server and its database update.
-Settings > Account has Sign out everywhere, which signs the account out on every device and closes its open shared sheets and rooms.
-Rooms are now by invitation, with no codes to type: hosting opens a Room window to invite friends, and Invite friends adds more later.
-Invited friends get a notification with Join, and can join from the Friends menu for as long as the room is open (after losing the connection too). Nobody else can join.
-Friends no longer get a notification whenever someone they know hosts a room.
-An account can be in one room at a time: joining from another device takes it out of the room on the first one.
-Everyone in a room can see who's in it.
-Players can use one of their characters' pictures as their profile picture (Settings > Account). It shows next to their name for friends and other players.
-Added the Skirmish Map to the Initiative Tracker: a live, rough picture of where everyone stands in the encounter, shared with the whole room. Open it with the Skirmish Map button next to Actors list; it takes the Actors list's spot.
-Each character is a token about 1 yard/metre across, showing their portrait or initials. Enemies that haven't been revealed show as E1, E2 and so on. Hover a token for its name and details.
-Drag a token to move it; everyone sees it move, and who's moving it. Watchers can move their own characters, and the host can move anything (or let watchers move any token).
-While you drag, rings show your running speed and half of it (to move and still attack).
-Moves leave a faint line for the round; hover one to see it and its distance. Small corrections (within 1 yard/metre) redo the last move instead of adding one, and clicking a line lets you undo that move and any after it.
-Tokens close enough to touch within 1 yard/metre are linked as engaged in melee, and dragging shows when you'd be engaging or leaving melee.
-Tokens that have lost half or more of their health show claw marks and blood.
-Click a token, then a spot or another token, to measure the distance for everyone.
-Hover a token for its health (and blood and willpower for the host). Watchers see speeds for player characters, and only a rough wound state for others.
-Speeds on the hover card follow wounds: Wounded can only walk, Mauled can hobble 3, Crippled can crawl 1, and Incapacitated is Downed.
-The cog has the map's settings: the host picks Metric or Imperial for the room (1 yard = 1 metre = 3 feet), and everyone can turn the grid off or change how strong it is.
-Everyone can also pick their own background: Grimy tabletop, Aged parchment, Night street or Elysium marble, or let it match light/dark mode.
-Right-click a token (or press and hold it) to give it an Area of Effect (watchers can only use their own characters, unless the host lets them move any token): a radius from the token's edge, a description, a colour, and whether everyone sees it or only you and the host. It moves with the token, stays faint until you hover it (then shows its description), and areas can overlap.
-Needs the updated sync server for watchers to see portraits.
-Fourteenth and Fifteenth Generation blood is no longer locked: past their threshold (the last 2 blood for Fourteenth, the last 4 for Fifteenth, so Fifteenth only has 6 usable) the boxes turn gold with a note on what it can't power, but it can still be spent.
-Fourteenth Generation keeps Disciplines at 4 or less.
-The Random Character Generator no longer equips the weapons it gives; armor still starts equipped.
-Initiative Tracker Changes:
-Removed the Neither option for Actor Type: leaving both Player and Enemy unticked means no Actor Type.
-The Actors list is now the Character Browser itself, in the same spot, with Original and Duplicate buttons on each character (Add to encounter when joining a room).
-Hide Roll is now a thinner eye button.
-Hovering "X watching" while hosting shows who is watching. Needs the updated sync server.
-Starting or ending an encounter clears the roll history for everyone in the room.
-Character Manager Changes:
-The character browser's ⋯ menu can add, change or remove a character's picture.
-Sections of the Details tab can be moved up and down in edit mode.
-XP Plan keeps a trait's raises in order: a lower raise can't go below a higher one of the same trait, moving one brings the others along.
-A portrait can be added in the first step of Guided creation.
-Each Discipline on the Disciplines tab can be collapsed.
-The Quick Reference shows movement per turn (walking, jogging and running in metres/yards, with Celerity), slowed by wounds.
-Export can save several characters at once (tick the ones you want), and Import shows what's in the file first: untick any to skip, and for one you already have, choose to overwrite it or add it as a new [Copy].
-The Rule Book's search settings use toggle switches like the main settings.
-Each version in the Changelog can be folded open and closed; only the newest starts open.

V3.1
-Skirmish Map Changes:
-Tokens are engaged in melee when their edges are within 1 yard/metre of touching.
-Tokens can't overlap: at most their edges touch.
-Measuring from a token starts at its centre and ends at the other token's nearest edge (or the spot picked), and snaps to the token under the pointer.
-During an encounter, moves count against a token's speed for the round. The rings show what's left (running speed, and half of it), dragging stops at the limit, a token with nothing left can't move, and "Over Half" shows once it passes half its running speed.
-A token's first move of a round that's shorter than 1 yard/metre (and doesn't engage anyone) is undone instead of counting.
-Before an encounter starts, moving tokens leaves no path and has no speed limit.
-Hurt tokens only show blood along their bottom edge (no more tint or claw marks), so the portrait stays clear.
-Labels no longer cover each other or the token being moved; the distance being moved gets out of the way.
-Dragging a token past the edge of the map moves the view along with it.
-Added a Full screen button.
-The mouse wheel zooms the map.
-Escape while dragging a token puts it back.
-Initiative Tracker Changes:
-Each actor's wound state (Unhurt, Hurt, Injured and so on) shows next to their name for everyone in the room; the host also sees their health levels left.
-Character Manager Changes:
-Dossier: the note being edited shows above everything else on the board.
-Dossier: new notes use the shape and colour you last picked for a note (remembered on each device).
-Dossier: a note's title is optional; a note without one shows just its details.
-Dossier: a collapsed note leaves room for its stamp.
-Dossier: containers are picked up by their title; dragging anywhere else inside one moves the board.
-Dossier: when a selection is dragged and the note you're holding lands in a container, everything selected goes into it.
-Dossier: searching marks the matching words inside the notes.
-Dossier: containers size themselves to fit what's in them, growing and shrinking as notes go in, come out or change size (an empty container keeps its size and can still be resized by hand).
-Dossier: a note stays in its container until its middle is dragged out twice the note's width away from it; closer than that, the container stretches to follow it. Dropped into a different container, it goes straight in. While dragging, the container it would go into glows and the one it would leave fades.
-Dossier: notes and containers no longer stack: dropping one on another pushes the one underneath out of the way, a container that grows pushes its neighbours, and a new note finds a free spot.
-Dossier: Ctrl+click (Cmd+click on a Mac) a note or container to fit it on screen (zooming in up to 125%); Ctrl+click an empty spot to fit the whole board.
-Dossier: string labels run along their string, on its upper side (the right side for upright strings), and never upside down.
-Dossier: text can be resized by dragging its corner down as well as sideways.
-Dossier: diamond and hexagon notes only react to the pointer inside their shape, so you can grab what's behind their corners.
-Dossier: the right-click menu has a Size row with − and + buttons (the menu stays open while you click them): notes and containers go from 50% to 200%, text changes letter size. Works on several selected things at once.
-Fixed duplicates in the Initiative tracker losing their sheets, and health changes not sticking, when the page was closed (or a phone switched away) right after a change. A duplicate whose sheet is missing is now made again from its original.

V3.1.1
-Skirmish Map Changes:
-Bashing damage no longer sets a character's wound state on the map: speed limits and the wound marks only count lethal and aggravated damage (bashing counts once it spills over into lethal on a full health track).
-Map settings have a Background marks switch and a Marks opacity slider, to fade or hide the stains and marks on the background without changing its colour (your own view only).
-Initiative Tracker Changes:
-The wound word, and the health left shown to the host, only count lethal and aggravated damage.

V3.1.2
-Character Manager Changes:
-New Rage button under the Blood Pool on Active Play: spend 1 blood (2 for thin blood, still 1 towards the turn's limit) to ignore wound penalties, both dice and movement speed, for the rest of that round. It only works during an encounter in the Initiative tracker, once per round.
-Quick rolls of a Virtue, Willpower or Humanity/Path no longer take wound penalties (soak never did).
-Skirmish Map Changes:
-A raging character moves at full speed this round, for everyone in the room; the hover card says so.

V3.1.3
-Fixed Thaumaturgy and Necromancy paths (the primary path's name and secondary paths) being wiped on shared sheets, and on the host's copy of a joiner's sheet in a room.

V3.1.4
-Character Manager Changes:
-Dossier: text can be attached to a note or container (right-click the text, Attach to…, then click the note or container). There's no string: the text keeps its place next to it, moving with it and hiding when it's inside a collapsed container. Detach it from the same menu; deleting the note leaves the text loose. A selected text shows what it's attached to with a dashed outline.
-Dossier: a container's title and details are never covered. Notes and containers inside it move down below them, including when the details get longer, and the container sizes itself around them.
-Dossier: containers no longer have a size limit; they grow as far as what's inside them needs.
-Dossier: dragging a text's corner now resizes its text box (width and height) without changing the letter size; letter size is set with the Size row in its right-click menu.
V3.1.5
-Character Manager Changes:
-New CQM button on Active Play, left of Soak and Defend: Close Combat Maneuvers (Bite, Claw, Clinch, Disarm, Hold, Kick, Strike, Sweep, Tackle). Each shows its traits, difficulty and damage; picking one rolls the attack in the main roller and readies its damage in the Damage module.
-Low Generations raise the trait maximum past 5, while a character is being made too: 7th Generation up to 6, 6th up to 7, 5th up to 8, 4th up to 9, and 3rd (now selectable) up to 10.

V3.1.6
-Character Manager Changes:
-Randomly generated fighters (Bruiser, Gunner) always have at least 2 dots in the skill for what they fight with: Brawl for claws or fists, Melee for blades and clubs, Firearms for guns.
-Randomly generated characters start with a full blood pool and full Willpower.
-The Soak window has a "Wear armor for this soak" box: untick it to leave your armor out of that one roll (it's ticked again next time).
-Dossier: Shift-dragging a box adds what it catches to the selection; if everything it caught was already selected, it deselects them instead. Shift-click still adds or removes one at a time.
-Initiative Tracker Changes:
-Incapacitated characters don't roll initiative and are skipped by Next turn; they're listed at the bottom and roll again at the start of the next round once they're back up.
-New "Show on map" in each actor's right-click menu: opens the Skirmish Map centred on that actor.
-Skirmish Map Changes:
-Fit leaves out Incapacitated tokens (unless everyone's down).
-Fixed tier badges being squished or cut off next to long names in Friends and the Share window.

V3.1.7
-Character Manager Changes:
-The Soak window's "Wear armor for this soak" option is now a switch, like the ones in Settings.
-Fixed syncs interrupting you: changes arriving from another device, a shared sheet or a room now wait while you're typing, pressing or dragging, or have a menu open, and show up as soon as you're done. This covers the Dossier (dragging the board or notes, editing, menus), character sheets, the Initiative tracker's rows and menus, Friends, and Settings > Account.

V3.1.8
-Character Manager Changes:
-New Temp Mod button on Active Play (far right, level with CQM, Soak and Defend): give a character temporary bonuses or penalties to any Attribute, with an optional short note. They count right away in every roll, soak, damage, movement and initiative that uses the Attribute, show on the button (with how many are in effect) and next to the Attribute on the sheet, and stay until you remove them with the X in the list.
-CQM, Soak and Defend now fit on one line.
-Initiative Tracker Changes:
-A blood boost or Temp Mod to Dexterity or Wits during a round applies to everything at once, but only moves the character in the initiative order when the next round starts.
-Boosted dots above your Generation's limit (6 for 8th Generation and above, up to 10 for 4th and lower) last 3 rounds from the round they're bought, each purchase on its own clock; dots up to the limit last the whole encounter.

V3.1.9
-Skirmish Map Changes:
-Right-clicking a token (or pressing and holding it) now opens a token menu instead of going straight to areas of effect; pick "Areas of effect…" there. More options will join it.
-Everyone can see a character's equipped weapons and worn armor when hovering over its token.
-New "Pop out" button (not on phones): the map becomes a floating window you can drag by its title bar anywhere in the browser and resize from its corner; "Dock" puts it back. Its spot and size are remembered on each device.
-New "Detach" button (Supported browsers on a computer): the map moves into its own window that stays on top of everything, even other apps, and can go anywhere, another screen included. "Reattach" (or closing that window) puts it back; its size is remembered.
-A popped-out map stays on screen while you switch to Damage, Probability or the Characters view; before, it hid until you came back to the tracker.
-Pop out, Dock, Detach and Reattach are now icon buttons like the settings gear (hover one for its name). A popped-out or detached map leaves out the Full screen button and the instructions under the map.

V3.1.10
-Skirmish Map Changes:
-Fixed the detached map's buttons only reacting along their bottom edge in Opera.
-Opening the Actors list no longer closes the map. A docked map steps aside while the list is open and comes back, as you left it, when the list closes (or press Skirmish Map); a popped-out or detached map stays put.

V3.2
-Character Manager Changes:
-Dossier: new Edit switch at the top of the board. A new board starts with it on; whenever you leave the Dossier (another tab, another character or the Roller) it goes back to off. With Edit off nothing on the board can be added, moved, resized, changed or deleted, and right-clicking does nothing, so it's safe to browse; dragging the board, zooming, search, collapsing and expanding containers and Ctrl+click to fit still work.
-Dossier: when something is dropped on a group of things sitting close together, the group moves out of the way together, keeping its layout, instead of being scattered (unless that would mean a much longer move).
-Dossier: string labels no longer cover each other; one that would slides along its own string until it's clear.
-Dossier: strings bend around notes, containers and other strings in their way when a modest curve does it.

V3.2.1
-Character Manager Changes:
-Dossier: strings can now weave between notes and containers in their way, leaving a note from whichever side suits and snaking around what's in the way. A gentle bend is still used whenever that's enough; the weaving path is only for when it isn't.
-Dossier: something dropped between other things now gets room of its own: each thing it lands on makes way on its own side, and whatever sits close to that thing moves with it, keeping its place, while everything else stays put. Before, everything nearby moved off together as one block.
-Fixed a Dossier element taken out of the selection with Shift-click staying highlighted until something else was Shift-clicked.

V3.3
-Skirmish Map Changes:
-New "Hide" in a token's menu (right-click it, or press and hold). The host can hide any token; someone who joined can hide their own. A hidden token, along with its moves, measurements to and from it, and the areas of effect following it, is only shown to the host and the token's owner. "Unhide" shows it to everyone again.
-"Visible to…" (under Hide) picks who else in the room can see a hidden token; nobody else by default.
-Those who can see a hidden token see it faded, with a dashed ring and a small crossed-out eye; its hover card says who can see it.
-New "Add hidden" switch in the host's Actors list: actors added while it's on (from the list, the tracker's Add button or a preset) start hidden on the Skirmish Map, so they can join an encounter already under way without anyone else seeing them.
-A dragged token passes over hidden tokens (which still stop it at visible ones); dropped on a hidden token, it's nudged to the nearest free spot, but never further than the movement it has left.
-Character Manager Changes:
-Dossier: with Edit off, the board can be dragged from anywhere, notes, containers and strings included (a click without dragging still selects what's under it).
-Fixed Dossier strings sometimes hooking or looping back as they reached a note: they now come straight in to the nearest point of its edge, and can slip through narrower gaps between notes instead of going the long way around.
-Initiative Tracker Changes:
-People who joined only see player characters until an encounter starts; everyone else (in the tracker and on the Skirmish Map) appears once it does.
-Actors hidden on the Skirmish Map also stay out of the tracker for those who can't see them, until someone who joined has seen them; from then on they stay in the tracker, even if hidden again.
-"Enemy [n]" numbers are handed out in the order enemies are first seen by those who joined, so a hidden enemy leaves no gap in the numbering.

V3.4
-Chronicles (Storytellers and Admins):
-New "Chronicles" tab, next to Roller and Characters: your chronicles as cards (title and description). Make new ones; rename them; deleting one asks twice.
-Players: invite friends to a chronicle. They get a notification and accept or decline it; once in, they put their own characters in from the sheet. Each player shows with their characters; you can remove a player, or take a character out.
-Characters in a chronicle are shared with its Storyteller automatically, as an editor. Automatic shares don't count towards the player's sharing limit.
-Right-click a character there (or use ⋯) to mark it Missing, Unavailable or Final Death, or clear the mark.
-"Your characters here": add your own characters (or ones shared with you) to a chronicle's Players tab.
-Notable NPCs: sections you make, rename, reorder and delete, each holding your own characters (or ones shared with you), with the same marks.
-Grand Dossier: a Dossier board for the whole chronicle, holding about 2.5 times as much, with character cards (portrait and name) that open the sheet (right-click the board, Add a character…).
-Character Manager Changes:
-The sheet's Chronicle field: in a chronicle you've joined, "Assign…" puts the character in it. While it's in one the field shows the chronicle's title, locked (it follows renames); in several it shows "N Chronicles", listing them on hover. Taking it out unlocks the field, keeping the last title, and ends the automatic share.

V3.4.1
-Chronicles Changes:
-A character is either in the Players tab or a Notable NPC, not both: each list's "Add a character" leaves out the other's.
-"Add a character" in the Players tab and Notable NPC sections opens the character browser, with an Add button on each card; characters already in the chronicle say so instead.
-The Grand Dossier's "Add a character…" lists only the chronicle's own characters (players' characters, yours in it, and the Notable NPCs, by section), with a search.
-Fixed the Grand Dossier: turning Edit on or off could leave the board unresponsive (no dragging, the browser's own right-click menu, a switch that wouldn't turn off), and Edit could turn itself off after a while.

V3.5
-Skirmish Map Changes:
-New "Draw" button (a pencil) in the map's header, with a drawing toolbar: free-hand, line (Shift: steps of 45°), rectangle (Shift: square), circle (Shift: perfect circle), path (click each point; double-click or Enter finishes) and erase (click a shape, or drag over several). Six colours and three thicknesses. The hand tool goes back to moving the map and tokens.
-The toolbar is one row: the tools, then the pen button (colour, thickness, and the "Sizes" switch, which shows lengths and sizes while drawing and resizing) and ⋯ (Copy, Paste, Delete, Presets… and Maps…).
-Select tool: click a shape (Shift-click for more, or drag a box); drag to move, the corner handle to resize. Copy, Paste and Delete (also Ctrl+C, Ctrl+V, Delete; Ctrl+A selects everything). Picking a colour or thickness changes the selected shapes.
-Presets…: save selected shapes to use again, and place them in the middle of the view. Maps… (host): save the whole drawing, and load it back (it replaces what's drawn, after a second click). Presets and maps are saved to your account.
-Only the host draws, unless they turn on "Watchers can draw" in the map's settings. Everyone in the room sees the drawing, including people who join later.

V3.5.1
-Skirmish Map Changes:
-Undo and Redo (buttons, or Ctrl+Z and Ctrl+Y): your own drawing changes, including placed presets and loaded maps.
-Select tool: right-click for Copy, Paste, Delete and Presets….
-Placing a preset: it follows the pointer and is only put down where you click (Escape or a right-click cancels).
-The middle mouse button always drags the map, whatever tool is on. The pointer shows the tool in use.
-The browser's own handling of presses on the map (selecting text, dragging the picture, middle-button scrolling) is off.
-Imperial units: Feet and Yards switches (side by side, under it). With both on, sizes show as before (feet, with yards beside them); with one, only that unit.
-Fixed Delete not removing selected shapes until you'd right-clicked the map first.

V3.6
-Skirmish Map Changes:
-Shift-click keeps a preset on the pointer after putting it down, so you can place several; letting go of Shift stops.
-Paste now works like a preset: the copy follows the pointer until you click to put it down (Shift-click for several).
-Path tool: Shift keeps each new segment to steps of 45°, like the Line tool.
-Ctrl snaps lines, rectangles, circles and path points to other shapes near the pointer: ends of lines and paths and the corners of rectangles first, then anywhere along a shape. It works for a shape's starting point and while you draw it; a small ring shows where it will snap.
-Select tool: the right-click menu has colour and thickness choices for the selected shapes (it stays open, so you can change both; the pen keeps its own).
-Alt snaps to the grid: line, rectangle, circle, path and text points land on the nearest grid corner, and moving shapes or placing a preset puts their corner on one.
-Fills: rectangles, circles and closed paths can be filled with a see-through version of their colour (the Fill switch in the pen, or for selected shapes in the right-click menu).
-Line styles: solid, dashed or dotted, in the pen and in the right-click menu.
-Hidden shapes: the host can hide shapes from players (the Hidden switch in the right-click menu), or turn on "Draw hidden" in the pen for new ones. Hidden shapes show faded for the host, and players never get them until they're shown.
-Text tool: click to write a label on the map (Enter keeps it, Escape cancels); the thickness picks its size. Click a text with the Text tool, double-click it with Select, or use "Change text…" to change it.
-Select tool: the right-click menu can rotate the selection a quarter turn either way, or flip it left to right or top to bottom.
-Ctrl+D duplicates the selection (the same as Copy then Paste); also in the right-click menu and More.
-Path tool: clicking the first point again closes the path into a shape (the point turns green when you're on it).
-Fixed Escape in the right-click menu clearing the selection instead of closing the menu.
-Walls: any shape but a text can be a wall (the Wall choice in the pen, or for selected shapes in the right-click menu): Solid, Half, Window or Door, each with its own look.
-Solid walls block sight and movement. Doors do too, until opened. Windows block movement but not sight, until broken. Half walls block neither, but a measurement across one turns orange past it and says "cover"; across a wall that blocks sight it turns red and says "no line of sight".
-Anyone can right-click a door to open or close it, or a window to break or mend it.
-A wall drawn on top of part of another takes over just that part: a door drawn over a stretch of a solid wall makes only that stretch a door.
-Tokens can't be dragged through walls that block movement; they slide along them instead.
-Players only see the tokens their own tokens can see, with a fog over the rest of the map. The host sees everything.
-Hidden walls only count for the host, so a hidden door drawn over a wall stays a plain wall for players until it's shown.

V3.6.1
-Skirmish Map Changes:
-A move's line follows the way the token actually went, pulled tight around walls that block movement: it bends at the corner nearest to where it has to (a token's width clear of it), and its length is the distance moved (and what counts against the token's speed).
-Fixed a token being dragged when the window lost focus (the Windows key, Alt+Tab) or the mouse button was let go outside it: the move wasn't kept, and the token's new spot became where its movement started from. The drag now ends there as a normal drop.

V3.6.2
-Skirmish Map Changes:
-Fixed a move's bends making it impossible to go back: dragging the token back near the last bend now takes that bend away.
-The speed rings while dragging follow a move's bends: they're centred on the last bend, smaller by the distance it took to get there, so they show how far the token can really still go.

V3.6.3
-Skirmish Map Changes:
-A move's bends now go away as soon as they're no longer needed (when the way straight past a bend crosses no wall), not only when the token is dragged back near them.

V3.6.4
-Skirmish Map Changes:
-Fixed a move's line cutting through a corner where two walls meet (dropping a bend it still needed, like one through a broken window): a bend now only goes when every wall at the corners either side of it still lies inside the line's turn.

V3.6.5
-Skirmish Map Changes:
-Fixed a move's bends not going away at some corners (like after going round a building's corner and back): a move's line is now pulled tight like a string around the walls, a token's width clear of them, so it's the shortest way that still goes round each wall on the side the token did. Rounding a corner shows as a few short bends hugging it.

V3.7
-Skirmish Map Changes:
-Pings: press Tab with the pointer over the map to ping that spot. Everyone sees a pulse with your name and hears the notification sound, a little faster (even with the app's sounds off; muting the browser tab silences it). Tab works as usual anywhere else, or while typing.
-Fog of war: players now see nothing of the map their tokens can't see (shapes, walls, areas, measurements, everything), not just the tokens. What they've seen before stays, dimmed (also after a reload).
-Last known position: when a token goes out of a player's sight, or is hidden in front of them, a faint marker stays where they last saw it. It goes when they see the token again, when they look at that spot again after looking away, when the encounter ends, or when they right-click it and choose Forget.
-Settings (host): "Players forget the map" clears what every player (and every token) remembers seeing, and their last known positions.
-Token view (host): the eye button, or Space with the pointer over the map, shows the map as one token sees it: the last token you picked up, or a player's token someone else just moved (named in the map's corner). It has the same fog, remembered parts and last known positions a player gets. Every token keeps its own memory all along, so turning Token view off (to see everything) and back on finds it as it was.
-Friends Changes:
-The friends list is split into Online and Offline (online friends get a green dot). A friend counts as online while they have the app open.

V3.7.1
-Skirmish Map Changes:
-What a token learns while it's dragged (parts of the map seen, last known positions made or cleared) only counts once the move is dropped. Cancelling the drag, or undoing the move later, forgets it (and brings back any marker it cleared).
-Token view: clicking tokens to measure doesn't change whose eyes you're using; only moving one does.

V3.7.2
-Skirmish Map Changes:
-A move only teaches a token what it sees where it's dropped: whatever it glimpsed on the way (parts of the map, tokens) is forgotten, so dragging out and back reveals nothing.
-Last known positions about a token being moved wait for its drop too, and undoing a move takes back what it changed for everyone watching it.
-Fixed last known positions staying after a move was undone.
-Token view (host): every token stays visible, but those the chosen token can't see are dimmed. Clicking a token sees through it (except the click that finishes a measurement).
-Tokens can't be engaged through a solid wall, an intact window or a closed door.

V3.7.3
-Room Changes:
-Fixed rooms closing when the host reloaded the page: the page tried to take its room back before the account had signed in, so it was refused and gave the room up.
-The room now waits two minutes for a host who lost the connection or reloaded (watchers are told the host is away, instead of being dropped), and the host's page keeps trying to reconnect.
-Watchers who lose the connection rejoin by themselves, and a reload takes them back into the room.
-A heartbeat notices a connection that quietly stopped working, and reconnects right away instead of waiting for the browser to notice.
-Rejoin room: when the connection to a room is lost for good, a Rejoin button (for the host, if the room is still open; for a watcher, if it still exists) takes them back in.

V3.7.4a
-Skirmish Map Changes:
-Once a move is dropped, the token learns from its whole path (the move's line, bends and all), not only where it ended: what's seen from along it is remembered, and tokens it saw on the way get a last known position if they're out of sight from where it stopped. Undoing the move takes it all back.
-Fixed a player keeping a new last known position for a token whose move was undone: if a token behind a wall moved into sight and the move was undone, the player kept a marker where it had briefly been, instead of the one behind the wall they knew of before.
-Fixed undone moves not taking back what they revealed (remembered map, last known positions) after the page had been reloaded: everything a token knows, and which move taught it, is now kept past a reload.
-Token view (host): the token you were seeing through is kept past a reload.
-Fixed a player's token keeping what it saw during a move the host made for it (remembered map, last known positions) after the host undid that move: a move the host (or anyone else) makes with a player's token is now taken back like the player's own, it learns from the path it was moved along, and a move the host picks up and cancels teaches nothing.
-Fixed undone moves sometimes keeping what they revealed (remembered map, last known positions), seemingly at random: a token moved while another had just been nudged (or put back) could have its discoveries counted toward the wrong move and kept for good; an undo made right after a player dropped their token was missed while their page still showed it where they dropped it; and a second move made quickly after the first could go unrecorded.
-What changes about a token that just moved (it comes into sight, or its last known position is cleared) now always belongs to that token's move, so undoing that move takes it back, whoever is watching.
-Smaller initials on tokens (and on last known positions), so they fit inside the token; three-letter ones are smaller still.
-General Changes:
-Fixed friends not changing between Online and Offline: closing the app now shows you offline to friends right away (instead of minutes later), coming back to the tab shows you online again, and the Friends list looks again every 15 seconds while it's open.
-Chronicles Changes:
-Fixed a player who accepted a chronicle invitation still showing as "invited, hasn't answered yet", and their characters not showing in it, until the page was reloaded: an open chronicle now picks up answers and characters put in (or taken out) within seconds.

V3.7.5
-Skirmish Map Changes:
-Fixed the Skirmish Map going dark and showing nothing in Firefox once walls that block sight were placed: the fog now only covers what's in view, instead of a huge area Firefox couldn't draw.

V3.8
-Dossier Changes (Character Dossiers and the Chronicles' Grand Dossier):
-Images: notes can now hold an image. Right-click the board and choose Add image…, paste an image onto the board, or drop an image file on it; right-click a note to add, change or remove its image.
-Images are shrunk before uploading (at most 1600 px; a photo's location data is dropped) and kept on the server, so they don't make the Dossier bigger. Once seen, they're kept on the device and show without a connection.
-Who sees them: on a Character Dossier, whoever can see that character (its owner and the people it's shared with); on a Grand Dossier, its Storyteller.
-Each account has room for 50 MB of images (Storytellers: 250 MB). An image no Dossier uses any more is deleted a week later, so undoing its removal still brings it back.
-Duplicating a character keeps its Dossier's images; deleting a character or a chronicle lets go of them.
-Images need you to be signed in. Rulebook pages don't belong here: images are synced.
-Fixed undo and redo on a Grand Dossier not being saved to the chronicle.

V3.8.1
-Dossier Changes:
-Cropping images: adding an image (from the menu, pasting or dropping it, or changing a note's image) now opens a crop window. Drag the corners or edges to crop it to any shape, drag inside to move the crop or outside it to draw a new one (arrow keys move it, Shift + arrow keys resize it), or use the whole image.
-Image position: right-click a note with an image, then Image position, to put the image above the text (as before), to its left or to its right. Beside the text, the note widens to make room.
-Fixed some messages saying "picture" instead of "image", and "a image".
-General Changes:
-Fixed windows closing when a drag that started inside them (selecting text, cropping) ended outside them.

V3.9
-General Changes:
-Stats: while you're signed in, the app now keeps count of how you use it. Open them from your Account (See your stats). Counting starts with this version. The window shows your headline numbers (rolls, successes, botches, days) and a tab for each section: Dice, Streaks, Characters, Health & pools, Combat & maps, Dossiers and Days.
-Dice: rolls, dice rolled, most dice in one roll, successes, most successes in one roll, rolls with successes, failures, botches, 10s, 1s and Specialty 10s; the kinds of roll and the difficulties you roll at; the longest runs of successes, failures and botches.
-Characters: made from scratch, at random, imported, duplicated, deleted, shared and put into chronicles; damage taken (bashing, lethal, aggravated), blood and Willpower spent.
-Combat and maps: rooms hosted and joined, encounters, rounds, initiative rolls, token moves and the distance moved, pings, shapes drawn, walls placed and moves undone.
-Dossiers and chronicles: notes, containers, text labels, strings and images added; chronicles made and players invited. Also the days you've used the app and your longest run of days.
-Per character: rolls made from a character's sheet, damage it took and what it spent are also kept for that character; pick it from Show in the Stats window. Deleted characters stay listed, marked as deleted.
-Friends can see your stats: the new Stats button on a friend in the Friends list opens theirs.
-Reset my stats (in the Stats window) sets everything back to zero, after two confirmations.
-Dossier Changes:
-Crop shapes: the crop window has a Shape list: Free (as before), Original (the image's own shape), Square (1:1), 4:3, 3:4, 3:2, 2:3, 16:9, 9:16, 5:4 and 4:5. With a shape picked, dragging corners or edges, drawing a new crop and Shift + arrow keys all keep that shape. The last shape you used is remembered.
-Image position is remembered: adding an image to a note that didn't have one puts it where you last chose with Image position (above, left or right). Changing a note's image keeps its position, and an image added straight onto the board always starts above.
-Skirmish Map Changes:
-Fill colour and opacity: filled shapes (rectangles, circles and closed paths) can now have their own fill colour (any pen colour, or the same as the line, as before) and opacity (10% to 100%; 30% as before). Set them for new shapes in the pen's options, or for selected shapes from their right-click menu. Picking a fill colour or opacity turns the fill on.

V3.9.1
-General Changes:
-Stats has its own button now, left of Settings (shown while you're signed in), instead of being inside Account.
-Stats count the characters you have now (your own, not ones shared with you), in the Characters tab, and the Show list has all your characters, even ones with nothing counted yet.
-New Limits tab in Stats (only you see it): how much of your allowances you've used: Dossier images, shared characters, chronicles (Storytellers) and friends and requests. Bars turn gold near the limit and red at it.
-A character's stats open straight from its sheet (the new Stats button next to Import) or from its menu in the character browser.
-Encounter duplicates ("Name [1]", "Name [2]"…) now count for the character they were copied from. In that character's stats, an "Include encounter duplicates" switch adds them in or leaves them out; it only shows once one of its duplicates has rolled, taken damage or spent something.
-Skirmish Map Changes:
-"Players forget the map" (in the map's settings) now works without hosting a room too, so you can try things out in Token view first: it clears what Token view remembers.
-Next to it, a "Shortcut on the map" toggle puts the same button in the bottom-left corner of the map itself. It takes two quick clicks (the first turns it into "Click again to forget" for 3 seconds), so a stray click doesn't wipe anything. The toggle is remembered on this device.

V3.9.2
-Character Changes:
-Fixed close combat maneuvers (CQM) always taking the worn armor's penalty: they're attacks, so it now follows Armor Penalty on Attacks like weapon attacks do.

V3.9.3
-Dossier Changes:
-Notes have no width limit any more (they used to stop at 480): drag a note's corner to make it as wide as you like, like containers.

V3.9.4
-Skirmish Map Changes:
-Fixed last known positions of tokens that moved out of sight: they were left where the token started, even when it was seen walking part of the way. Now it's the last spot along its path that could be seen, both for players and in the host's Token view (and undoing the move still puts it back).

V3.9.5
-Skirmish Map Changes:
-The map stays smooth with lots of shapes: the drawing is only redrawn when it changes (not every time a token moves), and walls are looked up by area instead of one by one, so line of sight, fog of war, sliding along walls and paths around them are much faster on big maps.
-Circle and free-hand walls are cut into fewer straight pieces (still within a fraction of a pixel of what's drawn), which also speeds up everything that checks walls.

V3.10
-General:
--Additions:
---New setting under UI Options: Skirmish Shortcut (on by default). While you're in or hosting a room, a Skirmish Map button sits at the top of every view; it opens the room's map from anywhere.
--Changes:
---Notifications arrive within a second or so: friend requests and answers, room invitations (and rooms closing), sheets shared with you or changed, chronicle invitations, announcements, and being given access. The app keeps a live connection for them (the slower regular checks stay on in case it drops).
---Joining a room clears its invitation notification, on every device you're signed in on.
---The Action number on the roller goes back to 1 after every roll (from the roller, a sheet, or a quick roll).
-Character Manager:
--Fixes:
---Fixed Story Progression jumping back to the first entry whenever the page redrew it (opening an entry to edit, leaving a field, or a sync), which could leave the entry you were writing out of view.
--Additions:
---Combination Disciplines (Lore of the Clans): they're listed under Disciplines on the Sheet tab. With Spend XP on, "Learn a combination" lists them all (your clan's first, searchable), with what each needs and its cost from the book, and buys one once your Disciplines are high enough. It goes in the XP log, and Undo refunds it. In Free-form edit, "Add combination" adds any of them, or a homebrew one by name, and × removes it.
---Combinations can be planned too: with Planning on, "Plan a combination" puts one in the XP plan once your Disciplines, with what's planned for them, reach what it needs. In the plan it stays after the Discipline steps it needs, can't be confirmed before them, and goes when they're taken out of the plan.
---The Disciplines tab shows each combination you know, with its text and system read from your own copy of Lore of the Clans (downloaded once, shared with the Rule Book), and a link to its page in the Rule Book.
---Lore of the Clans and Rites of the Blood are used across the Character Manager too:
----Merits and Flaws: the clan Merits and Flaws from Lore of the Clans (and Mark of Caine from Rites of the Blood) are in the suggestions, after the core book's, with their clan, cost and book; picking one fills in its cost.
----Humanity or Path: the Paths of Enlightenment from Lore of the Clans (Entelechy, Ecstasy, the Warrior and the Paths of Paradox) are in the suggestions.
----Thaumaturgy: the secondary paths from Rites of the Blood (Mastery of the Mortal Shell, the Focused Mind, the Levinbolt, Spirit Manipulation, and the Dur-An-Ki and Dark Thaumaturgy paths) are in the suggestions, and so are the new Thaumaturgy and Necromancy rituals from both books, with their level and book.
----Disciplines tab: those paths show their powers up to your rating, and those rituals their text, read from your own copy of the book (downloaded once, shared with the Rule Book). It also shows the elder powers from Lore of the Clans for a Discipline once your rating reaches them (or with Show higher levels on), and Assamites see their caste's own Quietus powers.
----Right-click look-ups also open the other books: a clan's chapter in Lore of the Clans, its Merits and Flaws, its elder powers, the new Paths and secondary paths, and Combination Disciplines.
--Changes:
---Story Progression entries are edited one at a time: press Edit on an entry (or double-click it) to open it, and Done to close it. Opening another closes the first. The entry being edited widens while it's open.
---Story Progression can be ordered Oldest first or Newest first. The choice is kept for each character.
---Close Combat Maneuvers have an Action field, like the main roller's: the Nth action divides each maneuver's pool by N. It goes back to 1 after the roll.
---XP planning for Thaumaturgy (and other sorcery) secondary paths now counts the planned dots of the Discipline: a secondary path can be planned as high as the primary path will be. In the plan, each secondary path step stays after the Discipline step it needs (moving one moves the other along), it can't be confirmed before that step is, and taking a Discipline step out of the plan takes out the secondary path steps that needed it.
-Dossier:
--Additions:
---Containers have an Auto-shrink switch in their right-click menu (on by default). Turned off, a container still grows to fit what's put in it, but never shrinks.
-Initiative Tracker:
--Fixes:
---Fixed changing an initiative by hand (double-click) skipping the turns of everyone it moved past: the tracker now keeps track of who has acted this round, so actors who haven't gone yet still get their turn, wherever they end up in the order.
---Fixed the joiners' tracker being laid out wrong (the rows squeezed to one side) when the NPCs section showed.
--Additions:
---Non-combatants: right-click an actor and choose Mark as Non-combatant (and Mark as Combatant to undo it). Non-combatants never roll initiative and have no turn, but stay on the Skirmish Map, where they move within their speed each round once the encounter has started. They're listed in their own NPCs section at the bottom of the tracker. Marking the actor whose turn it is passes the turn on; marking someone a Combatant again mid-encounter rolls their initiative straight away, and they act this round if their place hasn't come yet.
---Joiners see Non-combatants as "NPC [n]" (and N1, N2... on the map). Before the encounter starts, everyone who isn't a player character shows that way too, in the NPCs section, so joiners can't tell who is going to fight. Once the encounter starts, the ones who fight become "Enemy [n]"; an NPC who joins the fight later gets the next Enemy number.
--Changes:
---Joiners don't see an enemy's Celerity until that enemy has used it in the encounter.
-Rule Book:
--Additions:
---The Rule Book now has a tab for each book: Core Rulebook, Lore of the Clans and Rites of the Blood. Each has its own headings index (Lore of the Clans also lists what each combination needs and costs, so searching "Celerity 2" finds them), page numbers, full-text search and PDF, downloaded the first time its tab is opened and kept on the device. The last tab used and each book's page are remembered.
-Skirmish Map:
--Fixes:
---Fixed a token pressed against a wall or door frame showing to players as if seen from another floor (with a gold outline) when only a sliver of it was in sight; it now shows as itself. Players and the host's Token view now always agree on whether a token is in sight.
---Seeing tokens on another floor now matches the fog: a token shows only where the fog shows its floor, instead of its head sometimes being seen over the edge of a floor whose surface is still hidden.
---Fixed the More menu in the drawing toolbar staying open over the Presets and Maps windows.
--Additions:
---Maps can have more than one floor. Each page looks at one floor at a time: switch with the floor buttons in the map's bottom-right corner, or Shift + mouse wheel (this only changes what you're looking at, never a token). A player's view starts on their token's floor.
---New Ceiling tool: click inside an area closed in by walls or shapes (one shape, or several lines, squares and paths together) to put a ceiling over it; rectangles, circles and closed paths can also be switched to Ceiling in their right-click menu. There can only be one ceiling per room. The floor above exists only over ceilings, and while drawing it shows the floor below faintly to help line things up. While playing, an upper floor shows only its own edge, and past it, the floors below as they'd be seen from above.
---New Stairs tool: drag from where the stairs start to where they arrive, and choose whether they go up or down. Taking them costs as much movement as their length, unless a set amount is chosen instead (in the toolbar, or later in their right-click menu). A token dropped on either end of the stairs goes to the other end; while it's held over one, it shows which floor it would go to and what the stairs cost. With Alt held, stairs snap to the nearest grid corner or middle of a square's side (shown while you point).
---New Ladder tool: click where a ladder goes. It reaches the floor above, and can be extended a floor at a time from its right-click menu, where you can also pick the square next to it where it's stepped on and off on each floor (for climbing up the side of a building, say). A token dropped there gets a small menu to climb up or down a floor (or use its right-click menu); each floor climbed costs the same movement. A token that reaches a floor with no floor at that spot (the top of a ladder in mid-air) can't walk there: it can only climb on, or jump off.
---The edge of an upper floor stops tokens (rooms with ceilings side by side make one floor: the walls between them below don't get in the way up there). Right-click just past the edge, close to a token, to drop it down to the floor below (not through a solid wall or a closed door).
---The host can also move a token up or down a floor from its right-click menu.
---Tokens can see between floors: from an upper floor out of a window (the closer to the edge, the more of the ground below shows; the floor itself hides what's under it), and from below up into a higher floor a little way past a window. The fog of war lifts on whatever a player's tokens can see of other floors, and it's remembered like the rest. Tokens seen on another floor also show on every other floor, marked with the floor they're on. The host's Token view follows the same rules.
---Measuring works between floors: click a token, switch floors, then click a token or spot there. The distance counts the height between the floors, and it says whether there's a line of sight.
---New Vehicles button (host): make vehicles with a name, size, Safe Speed and Max Speed (in km/h, or mph when the map is in feet), place them on the map, and keep them in your own vehicle list to place again in later scenes.
---Drop a token on a vehicle to Get in or Hang on. Tokens inside are hidden from the map; tokens hanging on stay visible where they hold on. Moving the vehicle carries everyone with it without using up their own movement.
---Click a vehicle for its menu: turn it 45°, edit, save it to your vehicle list, or delete it. Passengers… opens a small window listing everyone in or on it (who's driving, inside or hanging on), with what each of yours can do: drive, get out, climb in, let go, or let nobody drive.
---During an encounter the driver moves it on their own turn (the host can always move it), up to its Max Speed per turn (3 seconds); while it's dragged, rings show the Safe and Max distances left (for players too) and going past Safe Speed is marked Over Safe Speed.
---A vehicle's moves this round are drawn like a token's: hover one to see how far it went, click it to undo it (and the moves after it). The number of passengers on it always stays upright.
---Getting out puts a ghost of the token on your cursor: click any square next to the vehicle to set it down there.
--Changes:
---Joiners only learn about an enemy (or anyone else who isn't a player character) once one of the players' tokens has had it in line of sight, whether or not the encounter has started. Until then it doesn't exist for them, on the map or in the Initiative tracker. After that it works as before (it shows while in sight, with its last known position when it isn't). Who has been seen carries from setting up the scene into the encounter, and is forgotten when the encounter ends. Hidden tokens work as before. With no player tokens on the map at all, enemies show once the encounter starts, as before.
---The fog of war joiners have uncovered is kept for the scene instead of the room: closing the room and opening a new one keeps it, and so does the encounter starting. Ending the encounter starts the next scene with fresh fog (and the host's fog reset still clears it).
---The fog of war is now drawn as one image, so it stays smooth however much of the map has been explored.
---Only tokens on the same floor engage or get in the way of each other. Move lines, undo, measurements, pings, fog of war and last known positions are kept per floor.
---Copies of the same character show their number on their token (E[1], E[2]) instead of a cut-off initial.
---The browser's own right-click menu no longer opens on the Skirmish Map (text boxes on it keep theirs).

V3.10.1
-Character Manager:
--Fixes:
---Merits and Flaws from Lore of the Clans and Rites of the Blood now show a short summary on hover, like the core book's.
-Initiative Tracker:
--Changes:
---Start round asks first: click it again within a few seconds to start the round.
-Skirmish Map:
--Additions:
---New Starting Zone tool (host): drag a rectangle where player characters start when they're added to the encounter. There's one zone; it can go on any floor but not in mid-air, only the host sees it, and saved maps keep theirs.
---Clear map (host, in the map's settings, with or without a room): after its own confirmation, takes every token off the map and out of the Initiative tracker, along with all shapes, vehicles, the Starting Zone and what players have seen, for a fresh start.
---Presets and Maps open in an explorer like the Character Browser: tabs for Presets and Maps, folders (in a side tree, as tiles and in the breadcrumbs), search, sorting by name, newest or size, and cards with a small picture of what's drawn. Drag presets, maps and folders into folders, or use ⋯ to rename, move or delete them. New presets and maps are saved into the folder you're in.
--Changes:
---Loading a map takes the player characters off the map and out of the Initiative tracker, so they come back in at its Starting Zone when added again.
---A map with no tokens on it still shows its drawing.
---Black lines and shapes have a pale edge, so they stand out on every map background (not just parchment).
---Putting a token down on stairs no longer takes them straight away: a menu asks whether to go up (or down) them, with what it costs, or stay where it is, like a ladder's.

V3.11
-General:
--Additions:
---New Rules setting, Discipline Homebrew (on by default): levels 1 to 5 of those Disciplines follow the table's homebrew. The Disciplines tab shows the homebrew powers (book powers from level 6 stay), and the app applies it where it already handles them: Celerity always adds to Dexterity rolls and initiative, Celerity actions are one at level 3 and two at level 6 (Fleetness), running on the Skirmish Map is multiplied by Celerity, Fortitude lowers wound penalties by its rating (a penalty lowered to 0 doesn't slow movement either), adds to other Stamina rolls at level 4, and at level 5 lets an Incapacitated character act at −3 and adds Stamina to aggravated soak.
---Automatic successes in the main roller and the Damage module: the ✓ button beside Options shows an Auto number. They're added after the dice, ones can't cancel them, and a roll with any can't botch. Averages, the Probability module and the host's roll history count them.
---Discipline Homebrew also handles:
----Vigor (Potence 3): Strength rolls and Strength-based damage (quick rolls, Close Combat Maneuvers, attacks) come with a Vigor switch. With it on, the Potence dice become automatic successes and 1 blood is spent when the roll is made.
----Vigor and Resilience count toward the Generation's blood-per-turn limit: once it's reached, the roll isn't made and nothing is spent until the next turn. (Aegis and Celerity ignore the limit.)
----Puissance: the first Vigor each round of an encounter is free (outside an encounter it's always free).
----Resilience (Fortitude 3): the Soak window has a Resilience switch that turns the Fortitude dice into automatic successes for 1 blood.
----Aegis: the Soak window's Aegis button (2 blood, 1 Willpower, ignoring the Generation limit) makes Resilience free on every soak for the rest of the round. An Incapacitated character with Aegis moves at full speed on the Skirmish Map, and Rage clears the −3.
----Flow Like Blood: in Defend, dodges ignore the full-defense penalty, "Avoiding a grapple" turns the Celerity dice into automatic successes.
-Character Manager:
--Fixes:
---Fixed typing in Story Progression (or any other field on a sheet) every so often being thrown out of the text box and back to the top: a background account check redrew the sheet. The field being typed in now keeps its place, caret and scroll through any redraw.
--Additions:
---Hovering a learned Discipline dot shows a short summary of that level (homebrew levels when Discipline Homebrew is on); clicking it opens the Disciplines tab at that level.
---Hovering any dot of an Attribute, Ability, Background, Virtue, Humanity or Willpower shows what the character's current rating means, following the rulebook's description for that rating (Resources also shows the lower ratings its description refers to).
---Hovering Nature or Demeanor shows a summary of the archetype and how it regains Willpower; hovering Clan shows its weakness; hovering Generation shows the blood pool maximum and blood per turn.
---Close Combat Maneuvers have a Specialty switch (it shows the character's Strength, Dexterity, Brawl and Melee specialties): tens count as two successes on the maneuver's roll.
--Changes:
---Leaving the Story Progression tab (another tab, another character or the Roller) ends editing an entry.
---Rage costs 1 Willpower instead of 1 blood, and its button moved to the Willpower row.
-Dossier:
--Additions:
---Pins: add one from the board's right-click menu (Add pin), then drag a string onto it to run the string through it on its way between the two notes. A string can go through several pins (in the order that fits best), and a pin can hold several strings. Pins can be dragged around; right-click a pin to take its strings off or remove it, or a string to take it off one of its pins.
-Skirmish Map:
--Fixes:
---Fixed the map showing floors that don't exist (and opening slowly, on the wrong floor) when a new token took the number of an old one that had been on an upper floor. Tokens are never on a floor the drawing doesn't have.
--Additions:
---Presets and maps can be exported to a file and imported again: Export all (in the explorer's top bar), or Export / Export folder from a card's or folder's ⋯ menu; Import… adds a file's presets or maps to the folder you're in, with the folders they were in. Maps keep their Starting Zone.
--Changes:
---Players only see the map once one of their characters is on it; until then it tells them to add one.
---Players can only add a character to the encounter once the host has set a Starting Zone (the Actors list says so until then).

V3.11.1
-Dossier:
--Fixes:
---Fixed pins, and the strings running through them, disappearing when the sheet was reloaded.
---Strings through pins now find their way around notes and other strings between each pair of stops, like strings without pins.
--Additions:
---Strings can end at pins: drag a note's tack onto a pin, or right-click a pin and choose "Tie a string from this pin", then click a note, container or another pin. Removing a pin removes the strings tied to it.
---Pins have colours (the same ones as strings): right-click a pin and choose Colour.
---Several strings and pins can be coloured at once: Shift-click them to pick them, then right-click one of them and choose Colour (or remove the picked strings together).
--Changes:
---Fit (for the whole board) takes in the pins too.

V3.11.2
-Dossier:
--Additions:
---Subcontainers: a container that always shows only its title on the board. Its corner button (or Open in its menu) opens it in a window over the board, without changing the board; click outside the window or press Escape to close it again.
----Anything can go inside one, other subcontainers included: drop things on it, or add them while it's open. "Take out of" puts something back beside it.
----Strings can tie to a subcontainer, but not to anything inside it (strings to something that's put inside it move to the subcontainer).
----Its title and details are edited like a container's (double-click them on the board, or in the window's header).
----The window fits what's inside it, and can be resized by its corner (it keeps that size).
----Deleting a subcontainer deletes what's inside it too (Ctrl+Z brings it back).
---Pins can go inside containers: they move with the container, hide when it's collapsed, and the container fits around them.
--Changes:
---Scarlet strings and pins are now an orange-red, so they're easy to tell apart from Red.

V3.11.3a
-General:
--Additions:
---New "Hide Chronicles" setting under UI Options (for Storytellers) hides the Chronicles tab.
-Dossier:
--Fixes:
---Fixed a subcontainer stretching and moving on the board when things were added inside it (one already stretched comes back to a usable width; drag it back to its place).
--Additions:
---The board's colour can be changed in the board's settings (Cork, Walnut, Oxblood, Plum, Slate, Forest, Felt, Charcoal, Parchment, or any other colour). It's saved with the board.
---A character's Dossier and a chronicle's Grand Dossier can be popped out (a floating board you can move and resize) or detached into its own window that stays on top of everything (Chrome and Edge on desktop), with the buttons beside Full screen. It stays up while you go anywhere else in the app (other tabs, other characters, the Roller, the Chronicles) until it's docked again; meanwhile the Dossier tab says where it is, and can dock it or show that board there instead. Closing the detached window docks it.
---The Dossier and the Grand Dossier have a settings button (the gear beside Undo and Redo, while Edit is on), with the board's colour and the grid and overlapping options below.
---The Dossier has a grid (turned on in the board's settings, with a slider for how strong its lines show; all the way down hides them, and things still snap). It only shows while Edit is on. While it's on, notes, containers, text and pins you move snap to it, and line up with what's around them: a guide line shows when an edge or middle meets another's, and they snap there. Resizing snaps to it too.
---Notes, containers and text can be allowed to overlap one another (Overlapping, in the board's settings; saved with the board). Turned off, things make way for each other again the next time something is moved.
--Changes:
---The board zooms out as far as it needs to for everything on it to fit in view (it used to stop at 25%). Zooming out all the way shows the whole board.
---Subcontainers can be resized on the board by their corner, like notes (their width; the title sets the height).

V3.11.4a
-General:
--Changes:
---Sliders across the app (like the Skirmish Map's settings) have a new look that matches the app: a rounded track that fills in the accent colour up to a round handle.
-Dossier:
--Additions:
---New "Fade strings on hover" setting in the board's settings (on this device): turned off, strings stay as they are when you hover a note or container under them.
---Three more colours for notes, containers and text (Moss, Tide, Copper), and three more for strings and pins (Teal, Blue, Rose).
---A string can be marked as free (right-click it, Free string; or several selected strings at once): it goes straight to where it's tied, over whatever's in the way, instead of around things. It can still run through pins.
---Colour presets: pick any colour from a colour wheel and name it ("New colour…" at the end of any Colour menu, or New preset in the board's settings). Presets are saved to your account and show in every Colour menu (notes, containers, text, strings and pins) on all your boards. Remove one from the board's settings: things in that colour can keep it, or go back to the default colour on all your boards.
--Changes:
---The switches in the board's settings show their explanation when hovered, instead of under each one.

V3.11.5a
-Character Manager:
--Additions:
---Guided creation: hovering any dot of a trait (Attributes, Abilities, Backgrounds, Disciplines, Virtues and more) shows what that rating means, for the dots you have and the ones you don't, so you can see what raising it would get you.
---New "Story Given" button beside Planning and Spend XP: gives the character something the story granted, for free. Raise any trait (Backgrounds too), add a Background, Discipline or path, learn a combination, or give a Merit or Flaw. Each gift asks what happened (optional), is noted in the XP log (the last one can be undone) and spends no XP. Show Progression gives Story Given dots their own colour, and marks Merits and Flaws given that way.
---Specialties for Attributes and Abilities offer the book's suggested specialties to pick from (or type your own).
---A field's note can be set from its right-click menu (a trait's name or dots, a specialty, a Merit or Flaw, the name and other details), in any mode, instead of only in Free-form edit: "Add a note" (or "Edit note") is the first option of the menu, above "Look up…".
---A character's picture can be added, changed or removed on their sheet in Play mode too, not only in Free-form edit.
-Rule Book:
--Additions:
---Ctrl + scroll wheel zooms in and out.
---Shift + scroll wheel turns pages (the scroll wheel alone still just scrolls the page).
---A section picked from the index, or from a sheet's right-click menu, is highlighted on the page (briefly pulsing), and the page scrolls to it. A text search highlights every match on the page.
---With Discipline Homebrew on, the core rulebook's System text for Potence, Celerity and Fortitude (the rules for levels 1 to 5 that the homebrew replaces) is covered, and so is their "6+" text about the generic progression the homebrew drops (also where it carries over to the next page). A button shows the homebrew levels in a pop-up over the page, which closes with a click outside it or Escape, and can also show the book's own text on that page.
-Skirmish Map:
--Fixes:
---Fog of war no longer gets slower and slower as tokens explore a map with many floors: opening doors, going up and down floors and dropping tokens stay quick however much has been seen. What's been seen is painted onto the fog only as it's new (instead of all of it again each time), and the last few floors looked at are kept ready.
---"Show on map" in the tracker now switches to the floor the actor's token is on.
---Measurements are drawn over the fog of war (players' fog and the host's Token view), so their line and label can be read the whole way, also where they cross unseen parts of the map.
--Changes:
---Measurements stay readable however far the map is zoomed out: their line and label grow so they keep a usable size on screen.
---With Token view on, the host's click on another token only switches the view to it; a second click starts a measurement.

V3.11.6a
-Character Manager:
--Fixes:
---Active Play's Quick reference no longer squeezes its labels into many short lines: labels use most of the width, their notes sit on a line of their own, and Movement's speeds go under its label.
--Changes:
---The blood pool's Boost button becomes "Ability" when the character has other blood powers to use (homebrew Might, Intensity, Swiftness and Endurance): it opens a window to pick Boost or one of them, like Soak or Close Combat. Each one is marked Reflexive or Action, so the table knows what it takes (Might and Swiftness take an action, the rest are reflexive). A power that's on shows as a tag under the blood pool and can be ended from the same window. With only Boost, it stays as it was.
---Discipline Homebrew updated to the table's new rules for Potence, Celerity and Fortitude (Disciplines tab, dot hover notes and the Rule Book's homebrew pop-up):
----Potence: Might now costs 1 Blood Point to jump for the scene (pick it from the Ability button; the sheet shows how far), and 1 Blood Point doubles Potence for one Lifting/Breaking; Intensity now costs 1 Blood Point, reflexively, for one round (pick it from the Ability button: while it's on, unarmed attacks and bashing Strength-based weapons are marked lethal on the sheet, Close Combat Maneuvers and the Damage module), and no longer ignores armor; Puissance now keeps the Might bonus on Lifting/Breaking always on for free (no more free Vigor, and no more aggravated damage).
----Celerity: Swiftness now costs 1 Blood Point and lasts a scene: pick Swiftness from the blood pool's Ability button to turn it on (it ends with the encounter it began in, or from the same window), and only then is running speed multiplied by Celerity on the sheet and the Skirmish Map. Flow Like Blood still allows the Rapidity action. Split Second now lets the Rapidity action be taken at any point in the turn.
----Fortitude: Mettle no longer raises the difficulty of mind-affecting Disciplines; Endurance now costs 1 Blood Point, reflexively, for one round (pick it from the Ability button): only while it's on are wound penalties lowered by Fortitude, and a penalty it cancels doesn't slow movement; Aegis keeps acting while Incapacitated at -3 (moving at full speed only with Endurance on), but no longer lets Stamina soak aggravated damage, and its 2 Blood Point and 1 Willpower all-round Resilience is gone (so is the Soak window's Aegis button).
-Initiative Tracker:
--Fixes:
---With Discipline Homebrew on, Celerity actions now take their blood when the round starts (1 per extra action, still outside the Generation's limit per turn); before, they were free.
-Skirmish Map:
--Fixes:
---Starting Zone:
----Setting or removing the Starting Zone now reaches joiners at once: they no longer have to reload before they can add a character (their Actors list unlocks or locks by itself, even if it was opened before the room's map came in).
----A joiner's character always starts in the Starting Zone: one whose sheet is shared with the host (so the host uses their own copy) used to come in as a non-player and land in the row of new tokens instead, and so could a new character given the number of one removed earlier (after a reload).
----A Starting Zone whose floor is taken out of the drawing stops counting until the floor is back, so characters can't start on a floor that isn't there; and a full zone now places extra characters over its floor rather than anywhere in it.
----If a joiner adds a character just as the host removes the zone, their list now updates to say there's no zone instead of nothing happening.
--Changes:
---Movement lines and their distance labels (moves made this round and the one being dragged) now stay readable however far the map is zoomed out, like measurements, and the distance labels are drawn over the fog.

V3.11.7
-Character Manager:
--Fixes:
---The Defend window (Active Play) has a Specialty switch, like Close Combat: tens count as two successes when a Dexterity, Brawl, Athletics or Melee specialty applies (the ones the character has are listed on it).
--Additions:
---Mortal template: a new character can be a Mortal (6/4/3 Attributes, 11/7/4 Abilities, 5 Backgrounds, 7 Virtue dots, 15 freebie points, with Flaws giving up to 7 more). Guided creation follows the same steps without a clan, Disciplines or blood pool; Humanity is Conscience + Self-Control and Willpower is Courage, as usual.
----Kindred Backgrounds (Generation, Herd, Status, Domain, Rituals, Black Hand Membership) and Kindred-only Merits and Flaws (feeding, the Sire, sects, clan ones and the like) aren't offered to mortals, and are flagged if added.
----A mortal's sheet has no Disciplines tab, blood pool, Generation or clan. Their soak is Stamina (+ armor) against bashing only; lethal and aggravated damage are soaked with armor alone.
----A mortal never falls below Humanity 1: losing the last point keeps them at 1 and adds a Derangement (picked in the Deterioration window).
----Hover summaries explain how mortals use Self-Control (shock), Courage (terror) and Conscience, how rare high Willpower is among them, and what some Backgrounds look like for a mortal.
----The Random Character Generator still makes Kindred only.
---Hunter template: a mortal who hunts the Kindred, made like a Mortal but with 13/9/5 Abilities, who can learn Numina (The Hunters Hunted II).
---Becoming a Hunter: a mortal's Active Play has a Become a Hunter button, a short guided step giving +2 Primary, +2 Secondary and +1 Tertiary Ability dots; from then on they're a hunter. A hunter who is later Embraced gets no Ability dots at the Embrace (they already had them). It can be cancelled until it's finished.
---Numina: three kinds (Hedge Magic, including Theurgy and Alchemy; Psychic Phenomena; True Faith), each working like its own Discipline. In a Numina column on the Sheet, and a Numina tab (instead of Disciplines) with each path's text and system from your copy of the book.
----On the Numina tab, each path is split into its five levels like a Discipline's powers (not-yet-learned ones greyed), after its description and system; clicking a learned Numina dot on the sheet opens that level there.
----Hedge Magic and Psychic Phenomena work like Thaumaturgy: the kind's rating is its primary path's, and it can have secondary paths (from rating 2, kept one below the primary until it reaches 5). True Faith is a single chain, with no paths.
----Costs: 7 freebie points a dot (kind or path). With XP, a new kind is 10 and then rating × 6 (like a Caitiff's Discipline); a secondary path is 7 new and then rating × 4.
----Only hunters learn Numina, at most two kinds, and each new kind asks for the Storyteller's permission first.
----Anti-Psi: a psychic with it can have no other Psychic Numina, so it can't be added alongside other psychic paths, and none can be added after it.
----The True Faith Merit gives anyone (mortal, hunter or Kindred) 1 dot of True Faith Numina; raising it with freebie points or XP asks for the Storyteller's permission. On a Kindred sheet it shows under Disciplines, and on the Disciplines tab.
----True Faith needs the path of Humanity at 9 or higher (7 or higher for mortals and hunters): the Merit (or a hunter's True Faith Numina) can't be taken otherwise, and taking it asks for the Storyteller's permission too. If Humanity later drops below that, or the character follows another path, True Faith is grayed out and inactive (marked Inactive, and it can't be raised) until it's back.
----Each dot of (active) True Faith adds a Willpower point, which can go past 10. They show as blue dots and boxes: after the normal Willpower dots, or, past 10 in all, in place of the first ones (the normal rating doesn't change).
----The Embrace takes a hunter's Numina away, except True Faith with the True Faith Merit (cancelling the Embrace gives them back).
---The Hunters Hunted II's Backgrounds (Armory, Base of Operations, Guide, Mob, Reliquary, Rank, Requisition, Artifact, Library) and its Merits and Flaws are in the lists for everyone, with their Rule Book pages. On a Kindred sheet, the ones meant for hunters (an organization's own, or ones that need Numina) get a Hunter tag and a reminder to check with the Storyteller.
----They all have short hover summaries written for the app, and the Backgrounds describe each dot, as do every Numina path's levels (hovering a dot shows what that level does). A hunter's Status is read as the Society of Leopold's ranks, and hunters can take it.
---The Embrace: a mortal's Active Play has an Embrace button that turns them into a Kindred through a guided step: clan and sire, +1 dot to a Primary and a Secondary Attribute, 2/2/1 Ability dots, 3 clan Discipline dots, the starting blood pool, an optional permanent Willpower dot, and any freebie points left from their mortal creation (now at Kindred prices). It can be cancelled until it's finished, putting the mortal back as they were.
---Specialties can be added without Free-form edit: a trait that can have one but doesn't shows a "+ Specialty" link on the Sheet (pick a book suggestion or type your own). Changing one later is still done in Free-form edit.
-Dossier:
--Additions:
---Colour presets can be edited: click one's swatch or name in the Dossier's settings to change its name or colour. Changing the colour can also recolour everything already in the old one (on all your boards), with a switch to leave them as they are.
-Rule Book:
--Fixes:
---Text read from Lore of the Clans, Rites of the Blood and The Hunters Hunted II (on the Disciplines and Numina tabs) no longer runs words together; it's read again once.
--Additions:
---The Hunters Hunted II has its own tab, with its index (including each new Background, Theurgy's paths and the government's Psychic Numina). Like the other books, it downloads once and stays on this device.
