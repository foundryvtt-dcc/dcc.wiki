# Creating a player character

To create a character, log into FoundryVTT. 
 
Click the **Actors** Directory icon in the top right, it looks like a person.

Click **Create Actor**.

Name your character, make sure **Player** is selected as **Type**, and click **Create New Actor**.

<img width="351" alt="image" src="https://github.com/user-attachments/assets/1e216dba-15d5-441f-954b-7c506eb4d492">

Click **Sheet**. Choose your class from the drop down. I chose Wizard.


<img width="532" alt="image" src="https://github.com/user-attachments/assets/d868db73-af24-4125-bc44-5735a25643a7">

Now you can start entering stats into the boxes. The **Character** tab is fairly straightforward. Each stat has a box for the current and maximum (or initial) value to allow tracking stat loss, spellburn, luck spend, etc.

Some boxes, such as attack bonuses, are calculated values that you can't change directly.

You can use the tabs along the top to add equipment, spells, or to adjust class-specific abilities.

## Equipment

In **Equipment**, you can create weapons, armor, etc., or you can drag them from your compendium.

## Weapons
Click **Add** to add a Melee Weapon. In here you can name the weapon, add the to hit, modifier, the damage it does, and any notes for your weapon.

[[/images/new_weapon.png|New Weapon]]

The pencil icon gives you some more details.


You can mark a weapon as **Two-Handed** with the relevant check box. Weapons that apply a higher damage during a **Backstab** should have the Backstab box checked and the backstab damage entered in the relevant box. Thieves (or character sheets with Backstab enabled) are given an extra button next to their weapons for backstabs, which use the extra backstab damage if enabled and automatically roll a crit.

Unchecking the **Melee** checkbox indicates **Ranged** weapon which will be sorted sorted into its own section of the inventory, and range field will be shown instead of the notes summary.

Fields are provided to set the value of the weapon in Platinum, Electrum, Gold, Silver, and Copper pieces.

The config option at the top of the sheet provides access to further customization overriding the action die and crit range used for this weapon. By default the owner’s action die and crit range are used.


For a Warrior you can also set some options in the class tab. **Critical Threat Range** will make you crit on 19s, or 18s, or whatever you set it to. **Lucky Weapon** is not automated, it’s just a notes field.



## Armor
[[/images/new_armor.png|New Armor]]

**Armor** can be entered the same way. You can click the pencil next to it to enter the details. 

The checkbox next to an armor item can be unticked to unequip it. This will remove it from consideration for AC and fumble calculations if they are enabled.