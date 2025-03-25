## Saving Throw Spells
Some spells use saving throws to determine if the effects of the spell are partially resisted or fully resisted. When a spell calls for a saving throw it will say which ability score the saving throw is intended for.

**I'm going to use Fireball as our example:**  
From the Firebal description: Each creature in a 20-foot-radius sphere centered on that point must make a Dexterity saving throw.
* Fireball uses a dexterity saving throw
* In the editor find the `core-savingthrow-dex` template and make a duplicate
* Rename the duplicate 'core-savingthrow-dex-fireball'
* Look at the Fireball spell provided.
* From within the fireball spell skill add a Signal Emit mechanic to the `Area Target` and set the signal to: `signalSavingThrow-dex-fireball`
* Inside the 'core-savingthrow-dex-fireball' skill locate the `Saving Throw Value Condition`.
* Under the `Saving Throw Value Condition` as a child component of the `Took Skill Damage Trigger Mechanic` add the Buff Mechanic.
* The Buff Mechanic settings: Set `Immediate: True` and set `Value: .5`
* Fireball gives 50% resistance, but if the saving throw completely blocks the damage, then you would replace the **Buff Mechanic** with the **Cancel Mechanic**.

