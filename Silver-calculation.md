# Silver calculation

The mod auto-calculates how much a prop should be worth. This can be overridden by the modder (through using the silverCostOverride tag in [PropDef](https://github.com/Vanilla-Expanded/VanillaFurnitureExpanded-Props/wiki/PropDef)) or by the player via mod options.

Calculations were made considering the hit points (300), cover (55%) and cost (7.5 silver) of a cloth sandbag. 5 is the minimum:

Cost = Math.Max(5, (int)(7.5 * ((float)thingDef.BaseMaxHitPoints / 300) * (thingDef.fillPercent / 0.55f) * (def.Size.x * def.Size.z)));