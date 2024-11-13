You need to create two things for a rollable spell to work.

1) You need to create an "Item" for the spell of type "Spell".

2) You need to create a Rollable Table for the spell results.

You then link the Rollable Table's UUID to the Item so the spell knows what to roll.

To get the Rolltable Table's UUID, drag it into the chat, and copy just the value of the UUID with no @ or () or [] into the "Table" field in the </>Config menu of the Spell Item.