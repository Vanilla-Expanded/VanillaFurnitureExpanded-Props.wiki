# Using an image overlay

By using a custom building class and a mod extension, you can make props that display with a static image overlay on them. At the moment this is useful for vehicles, as they have separate graphics for the chassis and the turrets.

With the current system, painting the main prop paints the overlay too.

Things you need to do:

1. Add ```<thingClass>VFEProps.Building_VehicleWithTurret</thingClass>``` to your prop ThingDef 
2. Add ```<drawerType>RealtimeOnly</drawerType>``` to your prop ThingDef 
3. Add ```<tickerType>Normal</tickerType>``` to your prop ThingDef 
4. Add the mod extension to your prop ThingDef, as seen below

# Example

besides setting the three XML fields described above, you need to add the mod extension that actually tells the class what graphic data to load and how:

```xml
<modExtensions>
	<li Class="VFEProps.DrawTurretExtension">
		<turretToDraw>Things/Vehicles/Tier1/Tier1_FlamerTank/Tier1_FlamerTank_CannonTop</turretToDraw>
		<drawSize>(3,3)</drawSize>
		<offset>
			<north>(-0.05, 0.2)</north>
			<south>(-0.02, 0.2)</south>
			<east>(-0.02, 0.4)</east>
			<west>(0.02, 0.4)</west>
		</offset>
	</li>
</modExtensions>
```

Note that these HiddenDesignatorsDefs would do absolutely nothing for props without useMatsInsteadOfSilver set to true
