# PropDef

PropDefs link everything together. The fields that can be configured in XML are:

* (string) defName: Like any other def in the game. Recommend using a prefix. For example everything in this mod uses "VFEPD_"+whatever.
* (string) shortLabel: By default, the label in the ThingDef is what would display, but you can change it with shortLabel. So a prop called "this is my wardrobe it is very pretty and shiny and you can store junk in it" can be shortened to "wardrobe"
* (float) priority: Order in which props will be displayed on the "Build prop" window. Lower numbers mean they appear first. It's a float, not an int!
* (PropCategoryDef) category: The [PropCategoryDef](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki/PropCategoryDef) this PropDef is assigned to 
* (List PropCategoryDef) categories: Alternatively, it can have several categories.
* (ThingDef, actually BuildableDef) prop: the [ThingDef](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki//ThingDef) created for this prop
* (int) silverCostOverride: in case you want this prop to cost a fixed value. For example all "decal" props cost 0 silver. They are always free.
* (bool) useMatsInsteadOfSilver: If this is set, the prop will not cost silver, and instead the colonists need to build it using materials, as any other building
* (bool) dontPopUpStupidGraphicErrors: Use this if you make filth props that use Graphic_Cluster or the game craps the bed.

# Example

This is one of the large decals, and its XML base

```xml
<VFEProps.PropDef Abstract="true" Name="VFE_DecalPropBase">
	<silverCostOverride>0</silverCostOverride>
</VFEProps.PropDef>

<VFEProps.PropDef ParentName="VFE_DecalPropBase">
	<defName>VFE_Prop_LargeDecals_3</defName>
	<category>VFE_PropCategory_LargeDecals</category>
	<priority>3</priority>
	<prop>VFEPD_LargeDecalArrowWide</prop>
	<shortLabel>large arrow wide</shortLabel>
</VFEProps.PropDef>
```