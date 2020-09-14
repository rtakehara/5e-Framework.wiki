  - [How do I install 5e-Framework?](#how-do-i-install-5e-framework)
  - [How do I update the Framework?](#how-do-i-update-the-framework)
  - [Were I can get more Monsters, Spells and Character Options?](#were-i-can-get-more-monsters-spells-and-character-options)
  - [I am getting a `"Error executing "switchToken": the token name or id "" is unknown.` message.](#i-am-getting-a-error-executing-switchtoken-the-token-name-or-id--is-unknown-message)
  - [I making changes on my Character Sheet and sometimes rolls back to an older state.](#i-making-changes-on-my-character-sheet-and-sometimes-rolls-back-to-an-older-state)
  - [How can I Contribute?](#how-can-i-contribute)
  - [Is it available in `insert language here`?](#is-it-available-in-insert-language-here)
  - [Can I help translating it to `insert language here`?](#can-i-help-translating-it-to-insert-language-here)
  - [Does it work on Mobile?](#does-it-work-on-mobile)
  - [Does it Support Fog of War/Dynamic Lighting?](#does-it-support-fog-of-wardynamic-lighting)
  - [What are the advantages over Roll20?](#what-are-the-advantages-over-roll20)
  - [Does it have D&D Beyond integration?](#does-it-have-dd-beyond-integration)
  - [Does it support Pathfinder 2?](#does-it-support-pathfinder-2)

### How do I install 5e-Framework?

You don't install it, a framework is just a campaign file for MapTool with a lot of code that makes the interface between an RPG and MapTool easier, like character sheets, dice rolls. you just open it and create your own stuff.

To use it, you just need MapTool installed and open the Framework with it, if you already have content, you can drag and drop images for maps and handouts, and copy and paste text and edit it.

### How do I update the Framework?

Most versions will work fine with the following steps:

1. Open the newest version of the Framework
2. Go to the map "**00.GM**" and export it in **Map>Export Map ...**
3. Open your current campaign and on the **GM Menu**, open the "**Settings**"
4. Go to "**Export Compendium**" and choose a destination path.
5. Remove the current "**00.GM**" on **Map>Delete ...**
6. Import the new "**00.GM**" in **Map>Import Map ...**
7. On the **GM Menu**, open the "**Settings**"
8. Open the Exported Compendium from step 6 and copy all its content with **select all** (Ctrl+A) and **copy** (Ctrl+C)
9. Go to "**Import Compendium**" and **paste** (Ctrl+V) the content from last step

If these steps fail, try the following:

- saving the **Lib:Compendium** on your campaign and replacing it on the "**00:GM**" map
- Export the Campaign and GM macros, and the Campaign Properties
- If it still fails, do the oposite from, **Export** your Compendium, Lib:Compendium and all other maps **except 00.DM**, open the newest Framework version and **import everything**

If nothing works and you think it is a bug, you can report it on [here](https://github.com/rtakehara/5e-Framework/issues/new/choose), explain the steps ou tried and provide the campaign files, be sure not to include sensitive data.

### Were I can get more Monsters, Spells and Character Options?

For legal reasons, only SRD content is available, you can create your own and share with your friends on your own, or find a way to import from D&D beyond or some other resource that you own.

To import new content that you got somehow, open the JSON file and copy it's content, then in the framework, open the **DM Menu** (F12) and go to the **Settings**, click Import Compendium and paste that content there. It will merge the current content with the new one, if it find duplicates, the new ones will override the old ones.

### I am getting a `"Error executing "switchToken": the token name or id "" is unknown.` message.

That's not a question. To use your character sheet, you must be in the same map as it's token, if you opened the character sheet then moved to another map, the sheet will not find the token and will give you this error. You can either move your token with you or go back to the map you was before.

If your character is on the current map and you still experience this problem, be sure the character token's name only contains letters and numbers, and refresh the character sheet and weapons.

On versions 1.5 and newer, player tokens are referenced on a Library token, so this error should not appear on these versions.

### I making changes on my Character Sheet and sometimes rolls back to an older state.

Not a question, if the changes don't take place immediately and you get an error message, be sure your token is present on the current map. Similarly, if the changes happened on another map, it's because the updated token is on that map, and the character sheet takes data from the current map.

On versions 1.5 and newer, player tokens are referenced on a Library token, so this error should not appear on these versions.

### How can I Contribute?

Check the [Contributing](https://github.com/rtakehara/5e-Framework/blob/master/CONTRIBUTING.md). Thanks for the interest, by the way!

### Is it available in `insert language here`?

If it's not English, then no.

### Can I help translating it to `insert language here`?

Not yet, you *could* translate on your own, but updating would be a pain so I do not recommend it, I need to figure out how to centralize all text used in the framework so language would be mostly unaffected by version.

I know it's not the same thing, but you can translate the Monsters, Features and Additional Features, spells and items may break so some testing is required.

### Does it work on Mobile?

No

### Does it Support Fog of War/Dynamic Lighting?

Yes

### What are the advantages over Roll20?

MapTool is free, open source and extremely flexible, It's not browser based so you have to download and install it, but because of that, it doesn't depend on a remote server and you can have really high resolution images. If you don't find a framework for your RPG of choice, you can make your own and share with others.

The 5e Framework is a D&D 5th edition framework, it's easy to edit content and it automates a lot of rolls other gameplay mechanics.

Some of these advantages are subjective to your expectations, use the tool best suited for you.

### Does it have D&D Beyond integration?

No

### Does it support Pathfinder 2?

There are Pathfinder 2 frameworks made by others, 5e Framework doesn't, its a D&D framework.