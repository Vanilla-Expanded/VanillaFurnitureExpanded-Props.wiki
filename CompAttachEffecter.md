# Attached effecters

Effecters are a combination of motes, flecks and sounds. For example, the annoying clink clang sounds and sparks when a pawn is repairing something. You can make props that are invisible (or not) and have an effecter attached to them.

If you want the prop to be invisible, so only the effecter shows, use:
```xml
<graphicData>
	<texPath>Things/Building/ModCompat/Empty</texPath>
	<graphicClass>Graphic_Single</graphicClass>
	<drawSize>(1,1)</drawSize>
</graphicData>
```
... as well as a custom image for uiIconPath, such as:
```xml
<uiIconPath>Things/Mote/Paint</uiIconPath>
```

# Example

The code that attaches the effecter is a comp, so you just add it to the comps tag:

```xml

<comps>
	<li Class="VFEProps.CompProperties_AttachEffecter">
		<effecterDef>Paint</effecterDef>
	</li>
</comps>
```