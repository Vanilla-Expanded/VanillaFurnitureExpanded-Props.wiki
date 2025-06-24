# Use mats instead of silver

If you set the boolean useMatsInsteadOfSilver in your PropDef to true, this will make the prop be placed in the map as any other building, and not cost silver. This also means your colonists will have to build the prop using the appropriate materials.

Besides setting useMatsInsteadOfSilver on the PropDef to true, you **need ** to:

1. Set a costList on your ThingDef. stuffCategories and costStuffCount work too!
2. Set a designationCategory on your ThingDef (I recommend Misc, as we will hide it afterwards. Keep reading)
3. Optionally, set a WorkToBuild greater than 0

And then, the game CHEATS by popping the prop in its designationCategory on the architect menu! Oh, then I won't set up a designationCategory , you say, and then the game craps the bed when trying to build the prop... 

So we came up with a new def, HiddenDesignatorsDef, that hides items from architect categories, so they only appear in the Build prop window

# Example

An example HiddenDesignatorsDef. Just make a new defname and change ItemX for your props ThingDefs defnames that you want to only appear on the Build prop window.

```xml

<VEF.Buildings.HiddenDesignatorsDef>
	<defName>Example_HiddenDesignators</defName>
	<hiddenDesignators>					
		<li>Item1</li>
		<li>Item2</li>
		<li>Item3</li>	
	</hiddenDesignators>							
</VEF.Buildings.HiddenDesignatorsDef>
```

Note that these HiddenDesignatorsDefs would do absolutely nothing for props without useMatsInsteadOfSilver set to true
