# General

### Close Shared Frame

Closes the Shared frame on all players.

### About

Open the about window, displaying current MapTool and Framework versions, as well as links to links to the framework's latest versions and bug report page.

### Currency Value

Sets currency values for conversion. All values are fractions of a Gold Piece, even thought you can change the value of the GP itself. It also includes the weight of an individual coin, defaults to 0.02 lb. but can be set to zero or any other value.

### Starting Map

Sets the starting map to display when the campaign loads.

### Rules URL

Sets the URL for the rules link that the player can use to lookup outside of the framework.

### Welcome Message

Sets the default Welcome message to display when campaign loads.

### Gameplay Settings

Sets options that changes how the game works.

**Auto Set Initiative:** When checked, initiative roll results are automatically applied to the initiative tracker.  
**Use Dexterity to break ties:** When checked, places the dexterity value as a decimal value in the initiative tracker so if two characters have the same initiative value, the one with more dexterity goes first.  
**Re-Roll Initiative every Round:** Rerolls initiative to all combatents once a new round starts, going back to previous rounds will not undo the reroll.  
**Default to keep players on initiative tracker:** will keep the players on the initiative tracker when you clear the initiative.  
**Roll NPC HP**: Rolls NPC hit die to make them with random HP.  
**Interaction Distance:** define the distance the interact feature works, in feet.

### Display Settings

Changes interface settings.

**Initiative token size:** Sets the size of tokens in the Initiative Overlay in pixels, values between 30 and 100 may break the interface but you can set any value above 0.  
**Elevation Bar scale (in feet):** Sets the size in feet of the elevation bar, defaults to 60.  
**Dark Mode:** change the theme of some interface elements from light to dark.  
**Automatically replace dice formulas:** search any markdown text for dice roll formulas and make them clickable.  
**Automatically link NPC spell lists:** search spell lists in spell caster NPCs and make them clickable.  
**Hide new NPCs from players:** New NPCs are set to hidden when created.  
**Hidden opacity:** sets the hidden token opacity, defaults to 40.  
**Statblock Frames:** switch statblocks to open all on the same frame, players on one frame and NPCs on a different frame or open every token on it's own frame


# Compendium

### Export Compendium

Exports content loaded into the compendium. Currently it exports **Equipments**, **Spells**, **NPCs**, **Feats**, **Additional Feats**, **Classes**, **Subclasses**, **Races**, **Backgrounds**, **Languages**, **Weapon Lists**, **Feat Lists** and **Class Spell Lists**.

### Import Compendium

Imports the exported content created with the **Export Compendium** option, currently you have to open the JSON exported file, copy the content and paste it on the Import Field.

Imported content will not remove existing content, but duplicate items will be replaced by the new ones.

### Remove Content

Removes content filtered by Source, you can use this to export only some sources to share online.

### Equipment

Display all content in the Equipment category, as well as options to export and import only Equipment, create and remove items.

### Feats

Display all content in the Feats category, as well as options to export and import only Feats, create and remove items.

### Additional Feats

Display all content in the Additional Feats category, as well as options to export and import only Additional Feats, create and remove items.

### Manage Spells

Display all content in the Spells category, as well as options to export and import only Spells, create and remove items.

### Bestiary

Display all content in the Bestiary category, as well as options to export and import only Monsters and NPCs, create and remove creatures.

# Character Sheet

### Attributes

Changes the default attributes, some features may break if an attribute is missing, but you can add new attributes like Madness and Honor as you wish.

### Skills

Changes the default skills and attributes associated with them, some features may break if an skill is missing, but you can add new skills as you wish.

### Passive Checks

Changes which passive checks to include in the character sheet.

### Feat Options

Changes the list of feats to include as an option on the Character Creation Wizard and to display at the Compendium.

### Languages

Changes the list of languages to include as an option on the Character Creation Wizard.

### Races

Changes the list of Races to include as an option on the Character Creation Wizard and to display at the Compendium.

### Backgrounds

Changes the list of Backgrounds to include as an option on the Character Creation Wizard and to display at the Compendium.

### Classes

Changes and sets up Class Features, Hit Points, Spell Lists, Spellcasting Attribute, Subclasses and Subclass Features.

### Equipment Lists

Changes the list of Equipment to include as an option on the Character Creation Wizard.

### Spell Lists

Sets which spell lists to display at the Compendium.

### Spells

Sets up spell lists for each displayed Class.

# Player Permissions

### Roll Output

Sets the output for dice rolls from Players and GMs

### Audio Output

Sets the output of dice audio clips to play when Player and GM make dice rolls.

### Dice Audio Clips

Sets a list of URL to dice audio clips to load, as well as if the audio clips should be loaded when campaign loads or when the dice is rolled. Loading on startup will have a slower startup load but will play every dice sound instantly.

### Player Permissions

Changes various player permissions across the framework.

**Edit Comendium:** Allows players to change Items on the compendium, such as spells, equipment and features.  
**Open Shared Window:** Allows players to open the Shared frame to any or all players.  
**Close Shared Window:** Allows players to close the Shared frame to any or all players.  
**Access to Bestiary:** Allows players to open and see creatures loaded on the bestiary.  
**Identify Equipment:** Allows players to set equipment as identified or unidentified.

### Table Blacklist

Defines a list of tables that shouldn't show up on the Compendium Tables, such as weather effects, dice images, other system related tables.