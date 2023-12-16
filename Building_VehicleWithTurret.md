# Using an image overlay

By using a custom building class and a mod extension, you can make props that display with a static image overlay on them. At the moment this is useful for vehicles, as they have separate graphics for the chassis and the turrets.

With the current system, painting the main prop paints the overlay too.

Things you need to do:

1. Add ```xml <thingClass>VFEProps.Building_VehicleWithTurret</thingClass>``` to your prop ThingDef 
2. Set a designationCategory on your ThingDef
3. Optionally, set a WorkToBuild greater than 0

And then, the game CHEATS by popping the prop in its designationCategory! Oh, then I won't set up a designationCategory , you say, and then the game craps the bed when trying to build the prop... 

So we came up with a new def, HiddenDesignatorsDef, that hides items from architect categories, so they only appear in the Build prop window

# Example

An example HiddenDesignatorsDef. Just make a new defname and change ItemX for your props ThingDefs defnames.

```xml

<VFEProps.HiddenDesignatorsDef>
	<defName>Example_HiddenDesignators</defName>
	<hiddenDesignators>					
		<li>Item1</li>
		<li>Item2</li>
		<li>Item3</li>	
	</hiddenDesignators>							
</VFEProps.HiddenDesignatorsDef>
```

Note that these HiddenDesignatorsDefs would do absolutely nothing for props without useMatsInsteadOfSilver set to true
