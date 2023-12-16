# Mote releaser

The base game has a CompMoteEmitter class, that includes... a bit too much for what we need, so we made a simplified class, CompMoteReleaser

Considerations for making the prop invisible and only show the mote are the same as in [CompAttachEffecter](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki/CompAttachEffecter)

If you want players to be able to paint the motes, you'll also need to add:

```<thingClass>VFEProps.Building_NotifyColorChanged</thingClass>```

to the prop's ThingDef.

# Example

The code that attaches the mote is a comp, so you just add it to the comps tag:

```xml

<comps>
	<li Class="VFEProps.CompProperties_MoteReleaser">
		<moteDef>Mote_RitualTechLineC</moteDef>
	</li>
</comps>
```