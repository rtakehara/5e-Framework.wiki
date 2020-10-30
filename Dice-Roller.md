The Dice Roller displays the silhouette of the rolled dice with a white result, or red if the result is a 1, or green if the result is the maxium value for that dice, they also include any flat number value in gray and below it, the final result in red and the dice formula used. 

There are various kinds of dice rolls color coded as the example below:

[![screenshot](https://github.com/rtakehara/5e-Framework/blob/master/Resources/Wiki/Dice_Roll_Results.png)](https://raw.githubusercontent.com/rtakehara/5e-Framework/master/Resources/Wiki/Dice_Roll_Results.png)

# D20 Rolls

D20 rolls are Ability Checks, Saving Throws and Attacks, they roll a d20 plus any modifier, bonus or penalty, they also roll an extra d20 in case of advantage or disadvantage and display the result in gray on the side.

## Initiative Rolls

**Initiative Rolls** are **blue** use the Dexterity modifier, they can also use half proficiency in case of a Bard's **Jack of all Trades** or a Champion's **Remarkable Athlete** and a character that has a token on the map that makes an initiative roll will be automatically added to the initiative tracker using the result without advantage or disadvantage, this can be changed in the Framework Settings, or Setting manually on the character's own Initiative field in case of a Barbarian's **Feral Instincts**.

## Ability Checks

**Ability Checks** are **cyan** and use the ability modifier, they can also use half proficiency, but will not display it on the character sheet, only on the dice rolls.

## Saving Throws

**Saving Throws** are **orange** and they use the ability modifier, they can also use proficiency. If a character is concentrating on a spell and takes damage, the game will request a constitution saving throw.

## Skill Checks

**Skill Checks** are **cyan** just like Ability Checks, they use the ability modifier and can use proficiency, double proficiency, half proficiency rounded down and half proficiency rounded up, in case of Bard's **Jack of all Trades** or a Champion's **Remarkable Athlete**.

## Spell Attacks

**Spell Attacks** are **purple** and use the character's spellcasting ability modifier.

## Weapon Attacks

**Weapon Attacks** are **red** and use the strenght modifier, or dexterity modifier in case of ranged and finesse weapons, or custom attacks that say otherwise.

# Other Dice Rolls

Other dice rolls use any given dice formula or flat number value.

## Normal Dice Rolls

**Normal Rolls** are **black** and show the sum of all dice rolled. They also display a link to roll a critical dice roll.

## Critical Dice Rolls

**Critical Rolls** are **golden** and roll just the dices from the previous dice roll, ignoring bonuses, and display the sum of the critical dice rolls plus the sum of the previous roll.