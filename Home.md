Welcome to the Vanilla Furniture Expanded - Props and Decorations wiki!

![](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/blob/main/About/Preview.png)

It is very simple to add props to this mod, as most of it is defined via XML

# How do I add a prop?

First of all, you'll need to add this mod as a dependency to yours. You do this by adding this to your mod's about.xml file:

```xml
<modDependencies>
  <li>
    <packageId>VanillaExpanded.VFEPropsandDecor</packageId>
    <displayName>Vanilla Furniture Expanded - Props and Decor</displayName>  
    <downloadUrl>https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/releases</downloadUrl>
  </li>
</modDependencies>
```

It is also recommended that you add it in Steam workshop to your list of Required Items.

# That's obvious! What then?

Well, then you need to understand how the props are structured. Basically, you'll have three things:

- A prop category, PropCategoryDef. The mod includes 36 categories, and those with no active props don't show up on the categories lists, but you can add your own
- XML for the prop itself (a ThingDef)
- A PropDef custom XML that links the ThingDef and the category

# Step by step

1- First of all, you will need to create the category, a PropCategoryDef, where the props will appear. [This](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki/PropCategoryDef) shows you all the fields your XML will need.

2- Second, you will need to create a ThingDef for your prop. There are a few things you'll need to consider when making a prop, and we go over the details [here](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki//ThingDef).

3- Finally, you'll need to make a PropDef, which links the ThingDef with the PropCategoryDef, as well as adds a few useful fields to organize the props and give some more functionality. All its details are [here](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki//PropDef).

# Other things

1- There is some extra functionality you can add to your props [here](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki/Other-things)

