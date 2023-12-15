# ThingDef

You will need to create a ThingDef for the object itself. We recommend making objects that don't have much of a gameplay impact, though some of it is unavoidable and you should warn your mod users that cheesing the game by using props is mostly unavoidable.

Though this mod itself doesn't use them, we have added options to add props that have to be built by the colonists using real materials instead of silver (similar to how the mod worked before) as well as for adding props that need a research project to be finished. You also have a comp for spawning an overlay in the prop, as well as making mote and effecter spawners. All those are explained in this section [here](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki/Other-things).

# Example

This is a large hay bale prop (as well as it's XML base, which assigns the class that makes the prop remove silver from the player's stockpiles):

```xml

<ThingDef Name="VFEPD_NonColourableFurnitureBase" ParentName="BuildingBase" Abstract="True">
	<thingClass>VFEProps.Building_SubstractsSilver</thingClass>
	<leaveResourcesWhenKilled>false</leaveResourcesWhenKilled>
</ThingDef>

<ThingDef ParentName="VFEPD_NonColourableFurnitureBase">
	<defName>VFEPD_HayBaleLarge</defName>
	<label>large hay bale</label>
	<description>A large roll of hay.</description>
	<graphicData>
		<texPath>Things/Building/FarmProps/HayBaleLarge/HayBaleLarge</texPath>
		<graphicClass>Graphic_Multi</graphicClass>
		<drawSize>(2,2)</drawSize>
		<shadowData>
			<volume>(1.5,0.5,0.3)</volume>
			<offset>(0,0,-0.2</offset>
		</shadowData>
	</graphicData>
	<pathCost>42</pathCost>
	<defaultPlacingRot>South</defaultPlacingRot>
	<altitudeLayer>Building</altitudeLayer>
	<passability>PassThroughOnly</passability>
	<fillPercent>0.3</fillPercent>
	<statBases>
		<MaxHitPoints>150</MaxHitPoints>
		<WorkToBuild>0</WorkToBuild>
		<Mass>10</Mass>
		<Flammability>1</Flammability>
	</statBases>
	<size>(2,2)</size>
	<uiIconScale>1</uiIconScale>
	<building>
		<isInert>true</isInert>
	</building>
</ThingDef>
```

Note several things:

* No costList. The prop should have no costList
* No designationCategory.
* ```<WorkToBuild>0</WorkToBuild>``` **THIS IS CRITICAL**, you'll get errors otherwise
* No researchPrerequisites.

All these four things can be changed if you want them to, but you need to also add a couple of things, explained [here](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki//Other-things)