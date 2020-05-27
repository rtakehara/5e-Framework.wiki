  - [How do I install 5e-Framework?](#how-do-i-install-5e-framework)
  - [Were I can get more Monsters, Spells and Character Options?](#were-i-can-get-more-monsters-spells-and-character-options)
  - [Sometimes when I roll dice the roll works but I get a bunch of text.](#sometimes-when-i-roll-dice-the-roll-works-but-i-get-a-bunch-of-text)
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

### Were I can get more Monsters, Spells and Character Options?

For legal reasons, only SRD content is available, you can create your own and share with your friends on your own, or find a way to import from D&D beyond or some other resource that you own.

To import new content that you got somehow, open the JSON file and copy it's content, then in the framework, open the **DM Menu** (F12) and go to the **Settings**, click Import Compendium and paste that content there. It will merge the current content with the new one, if it find duplicates, the new ones will override the old ones.

### Sometimes when I roll dice the roll works but I get a bunch of text.

That's not a question. If you mean the following:

`« if(matches(text,"Initiative.*")==1,macroLink("[Set initiative]","Set Initiative@Lib:Character","","tokenName="+tokenName+";value="+formulaNormal),"") =  » « if(matches(text,"Initiative.*")==1,macroLink("[Adv]","Set Initiative@Lib:Character","","tokenName="+tokenName+";value="+adv),"") =  » « if(matches(text,"Initiative.*")==1,macroLink("[Dis]","Set Initiative@Lib:Character","","tokenName="+tokenName+";value="+dis),"") =  » « if(matches(text,"Initiative.*")==1 && output!="all"," ","") =  »`

This is a maptool option that expands hidden GM text, go to **Edit>Preferences...** and under **Chat**, check **Use ToolTips for Inline Rolls** to get rid of it.

### How can I Contribute?

Check the [Contributing](https://github.com/rtakehara/5e-Framework/blob/master/CONTRIBUTING.md). Thanks for the interest, by the way!

### Is it available in `insert language here`?

No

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