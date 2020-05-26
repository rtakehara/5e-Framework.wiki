Many aspects of the framework use a modified [Markdown](https://www.markdownguide.org) syntax, here I will cover the default and custom syntax.

## Default Syntax

The syntax outlined in John Gruber’s original [design document](https://daringfireball.net/projects/markdown/) are supported by most markdown editors, this notebook supports most of them, detailed below.

##### Heading

To create a heading, use a \# Sign in the beginning of the line, and the entire line will be converted to a heading, you can add as many as 6, each one making the header 1 level smaller, and the heading line should be separated from the rest of the content by one blank line.

For example this:

```code
# Heading 1

## Heading 2

### Heading 3
```

Becomes this:

# Heading 1

## Heading 2

### Heading 3

##### Paragraph

To create a paragraph, separate a block of text from another with a blank line, so this is a paragraph.

And this is a new paragraph.

##### Line Breaks

To create a line break, finish a line with two spaces and press return, this will create a line break.  
Like this one.

##### Emphasis

You can make a text *Italic* by surrounding a word or more with \* signs. And **Bold** by adding two \*\*. You can add tree \*\*\* to ***Combine*** them.

##### Blockquotes

To create a blockquote, start a line with a > sign, a space and add your text, you can even have blank lines and other elements inside it.

For example this:

```code
> ##### Blockquote heading 5
> 
> Blank line, **Bold**
```

Becomes this:

> ##### Blockquote heading 5
> 
> Blank line, **Bold**

##### Lists

To create unordered lists by starting a line with a - sign and a space and text, alternatively you can use an \* or a + sign, and you can make an indented item adding a tab.

To create ordered lists, use a number (any number) and a . followed by space and text. ordered lists also accept indented items.

Example:

```code
- item a
- item b
	- item b1
	- item b2
- item c

1. item 1
1. item 2
	1. item a
	1. item b
1. item 3
```

Becomes:

- item a
- item b
	- item b1
	- item b2
- item c

1. item 1
1. item 2
	1. item a
	1. item b
1. item 3

##### Horizontal Rulers

to create an horizontal ruler, add at least tree ---, but you can have as many as you want.

Example:

```code
---

------------------------

```

Becomes this:

---

------------------------

##### Links

To make a link, enclose the link text in \[\] followed by the URL enclosed by \(\), for example:

```code
[Duck](https://duckduckgo.com)
```

Becomes:

 [Duck](https://duckduckgo.com)

You can format links with bold and italic as well.

##### Images

Similar to links, add a ! before the alt text enclosed with brackets and followed by the image url enclosed in parentheses to place an image. You can also add an = sign followed by a number after the URL to set a custom image size.

Example:

```code
![alt text](https://i.imgur.com/jwPj9LV.png)

![alt text](https://i.imgur.com/jwPj9LV.png=75)
```

becomes:

![alt text](https://i.imgur.com/jwPj9LV.png)

![alt text](https://i.imgur.com/jwPj9LV.png=75)

##### Escaping Characters

You can add a backlash before a character to escape the following:

|Character|Name|
|---|---|
|\\|Backlash|
|\#|Pound Sign|
|\_|Underscore|
|\{  \}|curly braces|
|\[  \]|brackets|
|\(  \)|parentheses|
|.|dot|
|\||pipe|
|\!|exclamation mark|
|\+|plus sign|
|\-|minus sign or hyphen|

## Extended Syntax

Besides the default syntax, this notebook accepts some of the aditional elements, detailed below.

##### Tables

To create a table, separate each cell with \|, each row with a new line, and the header from the body with --- for each cell, as the example:

```code
|number   |name    |
|---------|--------|
|1        |one     |
|2        |two     |
|3        |three   |
```

Will show as:

|number   |name    |
|---------|--------|
|1        |one     |
|2        |two     |
|3        |three   |

you can also use : at the header separator to change table alignment, and spaces to format the raw table to look nice. as the example.

```code
|left|center|right|
|:---|:---:|---:|
|1|one|first|
|2|two|second|
|3|three|third|
```

Will show as:

|left|center|right|
|:---|:---:|---:|
|1|one|first|
|2|two|second|
|3|three|third|

There are tools like this [Tables Generator](https://www.tablesgenerator.com/markdown_tables) to aid you to create tables, you can even import from a spreadsheet software.

##### Striketrough and Underline

Similar to **Bold** and *Italic*, you can use two ~ to ~~striketrough~~ or a single \_ to _underline_.

##### Task lists

To create task lists, add a - followed by brackets with a space between to make a blank checkbox, or an x instead of a space to make a checked checkbox, like the following:

```code
- [ ] unchecked
- [x] checked
```

Becomes this:

- [ ] unchecked
- [x] checked

Checking the checkbox will not change it permanently, you have to edit the markdown to make the changes permanent.

## Modified Syntax

This notebook also accepts unique elements made to interact with maptools and this framework, detailed below.

##### Custom Codeblocks

This is similar to the normal codeblock most markdown editors use, but here they are used to display text boxes, as the example:

```code

```
##### Codeblock heading

body with elements like:

- lists
- *Bold* text
- ~~striketrough~~ text

```
```


becomes:

```
##### Codeblock heading

body with elements like:

- lists
- *Bold* text
- ~~striketrough~~ text
```

Also unedited text can be added by using `code` after the tree ticks in the beginning of the codeblock.

##### Share Images

In MapTool, tokens named "image:(name)" are shortcuts to it's URI, so you can add images using that shortcut. But you can also create an image link to share to other players like an image link, but enclose the word share in parentheses, if you want the target to have an specific size, add an = sign followed by a number.

Example:

```code
[![](image:D&D=300)](share=500)
```

Becomes:

[![](image:D&D=300)](share=500)


##### Dice Roll Links

To create a link to a dice roll, add the text in brackets like a link, then add the text roll followed by a space and the dice roll between quotes. the dice roll accepts attributes, class levels, and flat numbers as well as dices, see the examples:

```code
[1d8+1](roll "1d8+1")

[greatsword](roll "2d6+str")

[life domain healing word](roll "1d4+spell+cleric")
```

Becomes:

[1d8+1](roll "1d8+1")

[greatsword](roll "2d6+str")

[life domain healing word](roll "1d4+spell+cleric")

Notice that the attributes are not rolled, that's because these rolls are coming from a notebook without stats, if they are used in an item, spell or in the character sheet, the bonus will be applied.

Similar to dice rolls, you can make attack rolls replacing the roll text with to hit text, as the exemple:

```code
[weapon melee attack](to hit "4")
```

Becomes:

[weapon melee attack](to hit "4")

##### Database Links

To add a link to data inside this framework's database with the following syntax:

```code
[spell](spell "Fireball")
[Greatsword](equipment)
[yip yip](npc "Kobold")
[the first page of this notebook](note "1. Getting Started@Welcome")
```

Becomes:

[spell](spell "Fireball")
[Greatsword](equipment)
[yip yip](npc "Kobold")
[the first page of this notebook](note "1. Getting Started@Welcome")

Notice that if the words in brackets are exactly the same as the name of the item, there is no need to add the name in quotes.

The key words can be:

|Data|Key|
|---|---|
|**spell**|cantrip, spell (plural or singular)|
|**equipment**|equipment or item|
|**features** and **traits**|feats|
|**additional features**|additionalfeats|
|**npc**|npc, monster, bestiary or statblock|
|**token**|token, pin|

For these types of link, the name must match capitalization or it may not find the link destination correctly.

Also note that to link a **note**, the quoted text bust be "Name of the chapter" @ "Name of the Notebook", as seen in te exemple. And you can also link to a pin with a similar format: "Name of the Token" @ "Name of the map"

##### Functions

You can include macro functions, for example getPlayerName, if and isGM can display [r:getPlayerName()] [r:if(isGM()==1,"is the GM","is not the GM")].