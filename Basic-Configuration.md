This page shows basic configuration. All of the code shown below should be added to the `OnFishingSetup()` function in `fish_c_config.nss` to have any effect. Refer to the Configuration page for more information.

# Concepts
## Equipment
Fishing equipment is any item that can be used to fish. An example of fishing equipment is a fishing pole. Any item basetype can be used as fishing equipment, provided:
1. It has a Cast Spell: OnActivate item property. Activating the item will cause it to be used.
2. It has a tag of the format `fish_t_equipment_*` where `*` is the type of equipment it is. Alternatively, the tag may be set to `fish_t_equipment` and the resref will be used as the equipment type.

There is no limit to the number of types of equipment you can make.

## Tackle
Tackle is a special type of equipment that is applied to fishing equipment but cannot be used to fish on its own. Examples of tackle include bait, hooks, fishing line, sinks, or floats. Any fishing equipment can be used as tackle by defining it as tackle in `fish_c_config.nss`.

Tackle fits into a defined slot on equipment. This allows you to specify which equipment can use which tackle. These slots may be required (i.e., the PC cannot fish with the equipment unless he has the necessary tackle slot filled) or optional.

Only one type of tackle may occupy a slot at any time. The PC can see which tackle is in use on his equipment by examining it: the item's description will be updated whenever tackle is added or removed.

### Defining Tackle
Tackle is defined using `SetIsFishingTackle()` in `fish_c_config.nss`. The first parameter is a CSV list of tackle types and the second is a slot the tackle will fit into; if the slot parameter is not specified, each tackle type will fit into a slot that matches its name.

You can specify which slots equipment has using `SetFishingTackleSlots()` in `fish_c_config.nss`. The first parameter of the function is a CSV list of the types of equipment you are specifying slots on, the second is a CSV list of required  tackle types, and the third is a CSV list of optional tackle types.

#### Example
In the following example, we define three types of tackle that fit into a "bait" slot. We specify "hook", "line", "sink", and "float" types that each fit into their own slots. We then specify that the equipment type "pole" has required "hook" and "line" slots along with optional "float", "sink", and "bait" slots.

```c#
void OnFishingSetup()
{
    SetIsFishingTackle("worm, minnow, cricket", "bait");
    SetIsFishingTackle("hook, line, float, sink");
    SetFishingTackleSlots("pole", "hook, line", "bait, float, sink");
}
```
We can then create items with the following tags:
- `fish_t_equipment_pole` (fishing pole)
- `fish_t_equipment_worm` (worm tackle item)
- `fish_t_equipment_minnow` (minnow tackle item)
- `fish_t_equipment_cricket` (cricket tackle item)
- `fish_t_equipment_hook` (hook tackle item)
- `fish_t_equipment_line` (line tackle item)
- `fish_t_equipment_float` (float tackle item)
- `fish_t_equipment_sink` (sink tackle item)

Whenever the PC uses any of the items defined as tackle, they will be applied to the PC's currently equipped fishing pole. When the PC uses a fishing pole item, he will attempt to fish. He will be unable to fish, however, unless he has applied hook and line tackle items first.