# PropCategoryDef

PropCategoryDefs allow you to create new prop categories. These will get added to the "Build prop" window seamlessly. The fields that can be configured in XML are:

* (string) defName: Like any other def in the game. Recommend using a prefix. For example everything in this mod uses "VFEPD_"+whatever.
* (string) label: Like any other def in the game.
* (string) description: This description will appear when the player mouses over the category's icon. Go wild.
* (float) priority: Order in which categories will be displayed on the window. Lower numbers mean they appear first. It's a float, not an int!
* (string) icon: The location of the category's icon. Recommended 128x128 pixels. This mod's icons are in UI/Categories (inside the Textures folder)

# Example

This is the "Decals" category:

```xml
<VFEProps.PropCategoryDef>
	<defName>VFE_PropCategory_Decals</defName>
	<label>decals</label>
	<description>Decal props that are set on the ground with different informational data.</description>
	<priority>1</priority>
	<icon>UI/Categories/Props_Decals</icon>
</VFEProps.PropCategoryDef>
```