# Frequently Asked Questions

### How do I install 5e-Framework?

You don't install it, a framework is just a campaign file for MapTool with a lot of code that makes the interface between an RPG and MapTool easier, like character sheets, dice rolls. you just open it and create your own stuff.

To use it, you just need MapTool installed and open the Framework with it, if you already have content, you can drag and drop images for maps and handouts, and copy and paste text and edit it.

### Were I can get more Monsters, Spells and Character Options?

For legal reasons, only SRD content is available, you can create your own and share with your friends on your own, or find a way to import from D&D beyond or some other resource that you own.

### Sometimes when I roll dice the roll works but I get a bunch of text.

That's not a question. If you mean the following:

`« if(matches(text,"Initiative.*")==1,macroLink("[Set initiative]","Set Initiative@Lib:Character","","tokenName="+tokenName+";value="+formulaNormal),"") =  » « if(matches(text,"Initiative.*")==1,macroLink("[Adv]","Set Initiative@Lib:Character","","tokenName="+tokenName+";value="+adv),"") =  » « if(matches(text,"Initiative.*")==1,macroLink("[Dis]","Set Initiative@Lib:Character","","tokenName="+tokenName+";value="+dis),"") =  » « if(matches(text,"Initiative.*")==1 && output!="all"," ","") =  »`

This is a maptool option that expands hidden GM text, go to Edit>Preferences... and under "Chat", check "Use ToolTips for Inline Rolls" to get rid of it.
