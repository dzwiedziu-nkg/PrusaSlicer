# Prusa Slicer Plugin API

This is first version of Slice Plugin API, providing minimal operations to create new objects in Slicer project. 
This document should provide basic information on how plugin works in Prusa Slicer and how to create one.

## Getting started

To quickly create a hello world plugin, the Prusa Slicer CLI provides `plugin init` subcommand, so you can do 
something like this in your terminal:

```bash
cd <your_plugin_workspace>
/Applications/PrusaSlicer.app/Contents/MacOS/PrusaSlicer plugin init com.example.my-plugin 
```

Note: the snippet above is from macos and PrusaSlicer installed as ` /Applications/PrusaSlicer.app`, you may need
to provide path to you installation `PrusaSlicer` executable.

This command above will start interactive CLI wizard asking info about your new plugin and will create single lua file
with hello world like plugin in `com.example.my-plugin`. The info you entered can be changed in `manifest.json` file. 
Tip: for license field you can use Tab key to complete (or list known license identifiers).

To run the plugin in PrusaSlicer you will need to symlink (or copy) the `com.example.my-plugin` 
to `<config_dir>/lua/com.example.my-plugin` and run Plugins -> Rescan menu item command in Prusa Slicer. 


## Plugin anatomy

- Plugins are grouped into _plugin bundles_ (a directory, e.g. `com.prusa3d.slicer.calibratuin`)
- Plugin bundles contains `manifest.json` metadata file and one or more plugins
- Each plugin is single .lua file located under specific directory (e.g. `(datadir)/lua` or `(configdir)/lua`).
- Plugin file has to define `info` variable with description of the plugin.
- Plugin file has to define the entry point function of its type, that runs the plugin logic
  (`execute` for `project.plugin`, see [Plugin types](#plugin-types)).

### Plugin Bundle Metadata `manifest.json`

The `manifest.json` file describes the plugin bundle.

Here is an example of bundled plugin manifest:

```
{
	"id": "com.prusa3d.slicer.calibration",
	"name": "Calibration patterns",
	"license": "AGPL-3.0-only",
	"min_slicer_version": "3.0.0",
	"version": "1.0.0",
	"author": "prusa3d",
	"description": "Calibration patterns",
	"required_apis": {
		"project.plugin": "1.0.0"
	}
}
```

The recognized `required_apis` keys are `project.plugin`, `slicing.island_order`,
`slicing.island_sequence`, `slicing.extrusion_filter`, `slicing.fill_planner`,
`slicing.layer_planner`, `slicing.loop_direction`, `slicing.pass_planner`,
`slicing.perimeter_planner`, `slicing.resume_planner`, `slicing.slice_planner` and
`slicing.object_labels`.

This is list of recognized `manifest.json` fields. 

| Key                  | Required | Description                                                                         |
|:---------------------|:---------|:------------------------------------------------------------------------------------|
| `id`                 | Yes      | Unique identifer of plugin bundle in reverse DNS form  e.g. `com.example.my-plugin` |
| `name`               | Yes      | Human readable name of plugin bundle                                                |
| `license`            | Yes      | [SPDX identifier](https://spdx.org/licenses/) of license                            |
| `min_slicer_version` | Yes      | Minimal version of Prusa Slicer (e.g. `3.0.0`)                                      |
| `version`            | Yes      | Version of the plugin bundle                                                        |
| `author`             | Yes      | Unique author identifier (e.g. Prusa Account handle)                                |
| `description`        | No       | Description of the plugin bundle                                                    |
| `required_apis`      | Yes      | Map of Plugin APIs (key) and its required minimal version (value)                   |
| `category`           | No       | Category identifier                                                                 |
| `web`                | No       | Plugin bundle hompage web URL                                                       |
| `repo`               | No       | Plugin bundle source code repository URL                                            |                


### Plugin Metadata `info` structure

The table `info` describes plugin with following keys:
- `id` (string) plugin unique identifier, recommended is reverse domain name like notation
- `type` (string) type of plugin, allowed values are `'project.plugin'`,
  `'slicing.island_order'`, `'slicing.island_sequence'`, `'slicing.extrusion_filter'`,
  `'slicing.fill_planner'`, `'slicing.layer_planner'`, `'slicing.loop_direction'`,
  `'slicing.pass_planner'`,
  `'slicing.perimeter_planner'`, `'slicing.resume_planner'`, `'slicing.slice_planner'` and
  `'slicing.object_labels'`.
- `title` (string) displayed plugin name
- `menu` (string) menu item path to register the plugin under _Plugins_ menu item (e.g. `Calibration/My cool pattern`).
  Only used by `project.plugin`.
- `params` (array) list of parameter descriptions with following keys:
  - `name` (string) name of key in table as first argument passed to the `execute()` function.
  - `label` (string) displayed name in UI 
  - `type` (string) type of value / UI control, allowed values are:
    - `float` (UI: number input)
    - `int` (UI: number input)
    - `bool` (UI: checkbox)
    - `combox` (UI: combo box)
    - `font` (UI: combo box with fill)
  - `default` (number or string) default value, only for `type` in one of `float`, `int` or `bool`
  - `allowed_values` (array of strings) list of items to choose from, only for `type="combobox"`

### Plugin `execute` function

The function `execute(params)` takes single argument,a table based upon description in the `info.params`. 
Values was filled prior calling the function, by user in UI constructed according the same description.


### Complete minimal example

This is the legendary hello world as a Slicer Plugin:

```lua
info = {
    id = "com.prusa3d.slicer.hello_world",
    type = "project.plugin",
    title = "Hello world",
    menu = "Minimal/Hello world",
    params = {
        {name = "num", label = "Your lucky number", type = "int", default = 42}
    }
}

function execute(params) 
    print("Hello no " .. params.num .. "!")
end
```

Once scanned, it should appear in the main menu under _Plugins_ → _Minimal_ → _Hello world_. 
After activation a simple UI will appear, with single input item of given label, so the user can pass an integer number.
The number can be than read by script as `params.num` in the `print` statement.

### Security model

The plugin runtime is *intentionally limited and sandboxed*. 

There are two main restrictions to be aware of:
- no standard `os` and `io` modules are available,
- plugin can access (via `emboss_svg`, `load_stl` and `require`) only files that are in the same directory 
  as the plugin .lua file itself. 

## Plugin types

### `project.plugin`

Runs on demand from the _Plugins_ menu and builds on the project: it can add objects,
insert custom G-code on a layer and so on. Its entry point is `execute(params)`, described
above.

### `slicing.island_order`

Hooks into slicing rather than into the GUI: it decides the order in which the disjoint
islands of a layer are printed. A layer of an object may fall apart into several separate
regions — think of a model that splits into towers above a common base. By default their
order is chained once, at slicing time, before it is known where the print head will be
when the layer starts, so the head tends to return to the same island at the beginning of
every layer. A plugin of this type is asked during G-code export instead, where the head
position is known, and can order the islands to shorten the travels between them.

The plugin has to define `order_islands(islands, ctx)`:

```lua
info = {
    id = "island_order",
    type = "slicing.island_order",
    title = "Shortest travel island order"
}

function order_islands(islands, ctx)
    -- islands[i] = {
    --     centroid = {x = <mm>, y = <mm>},
    --     bbox = {min_x = <mm>, min_y = <mm>, max_x = <mm>, max_y = <mm>}
    -- }
    -- ctx = {
    --     layer_id    = <integer>,
    --     print_z     = <mm>,
    --     extruder_id = <integer>,
    --     head        = {x = <mm>, y = <mm>}   -- nil before anything has been extruded
    -- }
    local order = {}
    for i = 1, #islands do
        order[i] = i
    end
    return order    -- the stock order
end
```

Coordinates are in millimetres, in the same frame as `ctx.head`, so a plugin does not need
to know about object instance offsets.

The return value is an array of **positions into `islands`**, 1-based, each appearing
exactly once — a permutation of `1..#islands`, not a set of slicer island identifiers.
Anything else is rejected and the stock order is used instead. An error raised by the
plugin is reported once and the stock order is used for the rest of the export, so a
broken plugin can never fail a slice.

`order_islands` is called once per layer and per object instance, and only for layers that
hold at least two islands. Calls belonging to one print arrive serialized and in layer
order. Two beds may be sliced at the same time, but each of them gets its own Lua state,
so a plugin never has to think about concurrency.

At most one `slicing.island_order` plugin is used at a time. If several are installed, the
first by plugin id wins and the others are ignored with a warning in the log.

### `slicing.island_sequence`

Builds a cross-layer schedule for connected islands of one object. It is intended for
parts which share a base and later split into independent branches. Its entry point is
`plan_islands(layers, ctx)`:

```lua
info = {
    id = "island_sequence",
    type = "slicing.island_sequence",
    title = "Sequential upper islands"
}

function plan_islands(layers, ctx)
    -- layers[i] = {
    --   layer_id = <integer>, print_z = <mm>, height = <mm>,
    --   islands = {{
    --     centroid = {x = <mm>, y = <mm>},
    --     bbox = {min_x = <mm>, min_y = <mm>, max_x = <mm>, max_y = <mm>},
    --     overlaps_below = {<1-based island positions on layer i-1>},
    --     overlaps_above = {<1-based island positions on layer i+1>}
    --   }, ...}
    -- }
    -- ctx = {
    --   printer_model = <string>,
    --   extruder_clearance_radius = <mm>,
    --   extruder_clearance_height = <mm>,
    --   collision_model = "coreone_fallback_v1" or "unchecked"
    -- }
    return {
        steps = {
            {layer = 1, islands = {1}},
            {layer = 2, islands = {1}},
            {layer = 2, islands = {2}}
        },
        wipe_distance = 2.0, -- mm, allowed range 0..20
        z_clearance = 0.6    -- mm, allowed range 0..10
    }
end
```

`layer` and every item in `islands` are 1-based positions into the supplied arrays. A
valid schedule emits every island exactly once. Before an island is emitted, all its
`overlaps_below` dependencies must already have been emitted. Invalid plans and `nil`
both preserve normal layer-by-layer printing; a Lua error disables the plugin for that
export.

The 1.0.0 engine intentionally applies a plan only to one object with one instance and no
supports, wipe tower, infinite skirt, spiral vase, ordinary complete-objects mode, or
height-based custom G-code. A branch change is performed by retracting with a capped
wipe on the last extrusion, raising Z, moving XY above the next branch, and only then
descending. The first island step after a downward move emits infill before perimeters,
using that hidden extrusion as a longer model-contained wipe.

For `printer_model == "COREONE"`, the engine checks the returned schedule with the same
three-slice fallback geometry as PrusaSlicer's sequential-object arranger: a 10 x 10 mm
nozzle footprint at 0 mm, the configured clearance-radius square at 1 mm, and an X gantry
at the configured clearance height. A colliding plan is rejected. Other printers still
receive `collision_model = "unchecked"`, and an accepted plan adds a high-severity warning
because the ordinary complete-objects checker does not model islands starting above the
bed.

At most one `slicing.island_sequence` plugin is used at a time. It may coexist with a
`slicing.island_order` plugin; the latter sees only the islands selected for the current
schedule step.

### `slicing.extrusion_filter`

Decides whether a single extrusion is printed at all.

A fill pattern clipped against a contour leaves stubs behind: an infill line that
survives only a millimetre in a corner, an internal perimeter reduced to a sliver. The
stub itself is nothing, but the head still has to travel to it, retract, extrude, retract
again and travel away. On a tall part with four such corners that repeats on every layer.

The plugin has to define `keep_extrusion(path)`:

```lua
info = {
    id = "short_extrusion",
    type = "slicing.extrusion_filter",
    title = "Drop short extrusions"
}

function keep_extrusion(path)
    -- path = {
    --     role        = <string>,    -- see the list below
    --     length      = <mm>,        -- along the path's own geometry
    --     layer_id    = <integer>,
    --     print_z     = <mm>,
    --     extruder_id = <integer>
    -- }
    if path.role == "ExternalPerimeter" or path.role == "TopSolidInfill" then
        return true
    end
    return path.length >= 2.0
end
```

Return `true` to print the path, `false` to drop it. Anything that is not a boolean is
reported once and every extrusion is kept for the rest of the export, as is an error
raised by the plugin, so a broken plugin can never fail a slice.

`role` is one of `Perimeter`, `ExternalPerimeter`, `OverhangPerimeter`, `InternalInfill`,
`SolidInfill`, `TopSolidInfill`, `Ironing`, `BridgeInfill`, `GapFill`, `Skirt`,
`SupportMaterial`, `SupportMaterialInterface`, `WipeTower`, `Custom`. These are stable
identifiers, not the translated names the UI shows.

The plugin is asked about every perimeter and infill path as the extrusions of a layer
are collected, *before* travels and seams are decided, so a rejected path disappears
together with the movement that would have reached it, and the paths that remain are
routed as if it had never existed. Calls belonging to one print arrive serialized and in
layer order; concurrently exported beds each get their own Lua state.

Note that this is called once per extrusion path rather than once per layer, which is a
few thousand calls on a typical print. Keep the function cheap.

### `slicing.fill_planner`

Generates the fill paths of one surface in place of the stock pattern.

The stock patterns run straight lines in a single direction chosen per surface, which is
wrong for some regions. A bridge over an annular gap is the motivating case: filled with
parallel lines the lines nearest the inner island become long chords spanning the whole
opening, while the same area covered by spokes has no unsupported run longer than the gap.

The plugin has to define `plan_fill(surface)`:

```lua
info = {
    id = "radial_bridge",
    type = "slicing.fill_planner",
    title = "Radial bridges"
}

function plan_fill(surface)
    -- surface = {
    --     role           = <string>,   -- as for slicing.extrusion_filter
    --     layer_id       = <integer>,
    --     print_z        = <mm>,
    --     extruder_id    = <integer>,
    --     spacing        = <mm>,       -- width of the bead the flow was worked out for
    --     density        = <0..1>,     -- how much of the surface the fill covers
    --     mm3_per_mm     = <mm^3>,     -- what a millimetre of path carries
    --     external       = <boolean>,  -- a bridge over open air rather than over infill
    --     variable_width = <boolean>,  -- see below: paths are dropped for these
    --     bridge_angle   = <radians>,  -- the direction the slicer chose, -1 if not a bridge
    --     contour        = {{x = <mm>, y = <mm>}, ...},              -- outer boundary
    --     holes          = {{{x = <mm>, y = <mm>}, ...}, ...}        -- inner boundaries
    -- }
    -- return a list of paths, {{{x, y}, ...}, ...}, or nil
end
```

**`spacing` is the width of the bead, not the gap between the stock pattern's lines.** The gap is
`spacing / density`, and on sparse infill the two are far apart - at 15 % density they differ by
nearly seven times. They coincide on a solid, top or bridge surface, where `density` is 1, which
is where the first planner on this hook happened to work; a planner laying its own lines on
sparse infill has to divide, or it will fill the part solid.

Return `nil` to keep the paths the slicer generated; that is also what happens when the
plugin raises or answers with something that is not a list of paths, so a broken plugin
can never fail a slice. Returned paths are clipped to the surface, and a plugin whose
paths clip away to nothing has the stock paths used instead.

A plugin that lays its paths out at some other line spacing than the slicer assumed can
say so, by answering with a table instead of a bare list:

```lua
    return {
        paths      = {{{x = 1.0, y = 1.0}, {x = 9.0, y = 9.0}}},
        flow_ratio = 0.9   -- optional, 1.0 by default
    }
```

**An answer may carry no paths at all.** A table naming a `flow_ratio` or a `speed` and no
`paths` keeps the lines the slicer was going to lay and changes only how they are printed:

```lua
    return {flow_ratio = 0.95, speed = 25.0}   -- your lines, thinner and slower
```

That is what a strategy wanting the slicer's own geometry needs, and it is worth preferring: a
planner that lays its own lines loses the links between them, which is about a sixth of the
material in travel on a sparse fill.

`flow_ratio` multiplies the extrusion the slicer computed for the surface, the way
`bridge_flow_ratio` does for the stock pattern: the cross section follows the ratio, and
the width follows its square root for a bridge and the ratio itself otherwise. It exists
because the flow follows from the spacing - the slicer works out how much plastic a
millimetre of path has to carry to cover the surface at `surface.spacing`, and a fan of
spokes has no single spacing at all. Values outside 0.05 to 5.0 are clamped, and a
`flow_ratio` that is not a number is refused along with the rest of the answer.

`speed` is a print speed in mm/s for the surface's paths, in place of the one their role would
get - both kinds of bridge share `bridge_speed`, and a planner may want them apart. The slicer
still caps it the way it caps its own speeds: by the filament's
`filament_max_volumetric_speed`, by `over_bridge_speed` where a path runs over a bridge and by
`over_support_interface_speed` over a support interface. The print setting
`max_volumetric_speed` used to cap it as well; `3.0.0-beta1` removed that setting, so a
profile that relied on it now caps nothing until the limit is put on the filament.

The region is given already grown over its anchors, so for a bridge the paths may and
should reach out to its edge.

**`variable_width` marks a surface this contract cannot describe.** PrusaSlicer fills solid
infill with the Arachne-based pattern, whose lines carry a width per point rather than one width
for the whole path. Those surfaces **are** offered to the planner, because a flow ratio and a
speed apply to them perfectly well, but **paths returned for one are dropped** - there is no way
in this contract to say what such a line says. Check the field and answer with flow and speed
only.

**This hook is called concurrently.** Unlike the other slicing hooks, which run in the
serialized G-code stage, `plan_fill()` is reached from the slicer's parallel infill stage,
once per surface across all layers at once. Calls are serialized on the way into Lua, so a
plugin does not have to be thread safe, but a plugin that answers for every surface of a
large print will hold that stage up. Claim only the surfaces you can improve.

### `slicing.layer_planner`

Given the groups of extrusion a layer falls into, decide the order they are printed in.

A layer is printed island by island, and each island's walls and fill in the order one print
setting - `infill_first` - names for the whole object. The case that motivated the hook is the
Benchy hull line: Prusa found by hand in the G-code that **printing the deck before the rest of
the layer** helps, because the wall running past it is then laid at a distance in time from the
mass of solid beside it. There was no way to ask for that.

```lua
info = {
    id = "hull_line_order",
    type = "slicing.layer_planner"
}

function plan_layer(layer)
    -- layer = {
    --     layer_id    = <integer>,
    --     print_z     = <mm>,
    --     extruder_id = <integer>,
    --     groups = {
    --         {
    --             island = <integer>,   -- 1-based, in the order the islands are printed
    --             kind   = <string>,    -- "perimeters" or "fill"
    --             role   = <string>,    -- the role carrying most of the group's length
    --             length = <mm>,
    --             volume = <mm3>,
    --             bbox   = {min_x = <mm>, min_y = <mm>, max_x = <mm>, max_y = <mm>},
    --             roles  = {[<role>] = {length = <mm>, volume = <mm3>}, ...}
    --         }, ...
    --     }
    -- }
    -- return a list of positions into layer.groups, 1-based, or nil
end
```

A **group** is the wall loops of one island, or one run of its fill - a run being the part of it
that belongs to one region. The engine can print those in any order, including a group of one
island between two groups of another, because each becomes its own entry in what the G-code
writer is handed.

The answer is a permutation of `1..#groups`, each position exactly once, or `nil` to keep the
order the slicer chose. Anything else is refused and the stock order is used for that layer, so a
broken plugin can never lose an extrusion. **Answering with the stock order is the same as
declining**, and takes the same code path, so a plugin that only acts on some layers leaves the
others bit for bit as they were.

Two things to know about a group's `role`. A group may carry more than one, and then `role` is
the one with the most length: `roles` is the whole answer, keyed by role name, and a role the
group has none of is simply absent. **This matters more than it sounds.** Where a deck starts
inside a part, its solid infill and the sparse infill round it belong to one region and therefore
to one run, and the sparse is the longer of them - so a plugin reading only `role` sees no solid
infill at all on the very layer where it appears. The second thing is that the walls of an island
are one group: the external and the internal perimeters are not separable here, because the
slicer prints them as a stack and the seam of each is chosen against the last.

`plan_layer()` is asked once per island cluster of a layer - a layer that falls into disjoint
pieces has each piece planned separately, since the order of the pieces themselves is
`slicing.island_order`'s question.

Called from the serialized G-code stage, in layer order, so a strategy here needs no lock of its
own **and may carry state from one layer to the next** - which is the only way to notice that
this layer is where the part changes. The fill planner cannot: it is asked about every layer at
once.

### `slicing.loop_direction`

Given a closed wall loop about to be written to G-code, decide which way round it is walked.

Every perimeter is a closed loop and the nozzle has to go round it one way or the other. The
slicer walks all of them the same way - counter clockwise seen from above, or clockwise for the
whole print when the printer's `prefer_clockwise_movements` is set - and that is the only
control there is over it.

Which way round is not always a matter of indifference. The case that motivated the hook is
OrcaSlicer's `overhang_reverse`: on a wall laid over air, alternating the direction every other
layer leaves consecutive layers pulling against each other as they cool rather than all the same
way, which improves steep overhangs and takes stress out of a warping part.

```lua
info = {
    id = "reverse_on_even",
    type = "slicing.loop_direction"
}

function plan_direction(loop)
    -- loop = {
    --     layer_id          = <integer>,
    --     print_z           = <mm>,
    --     extruder_id       = <integer>,
    --     role              = <string>,   -- "ExternalPerimeter" or "Perimeter"
    --     perimeter_index   = <integer>,  -- 0 is the outermost, -1 if the slicer recorded none
    --     is_hole           = <boolean>,  -- the loop runs round a hole, not round the outside
    --     length            = <mm>,
    --     overhang_length   = <mm>,       -- of this loop, laid over air
    --     island_overhang   = <mm>,       -- summed over every loop of this island
    --     default_direction = <string>    -- "cw" or "ccw", what the slicer would do
    -- }
    if loop.layer_id % 2 == 1 and loop.island_overhang > 0.0 then
        return loop.default_direction == "ccw" and "cw" or "ccw"
    end
    return nil                             -- walk it the way the slicer chose
end
```

The answer is `"cw"`, `"ccw"`, a table naming `direction`, or `nil`. **Answering with
`default_direction` is the same as declining.** Anything else is refused, reported once, and the
stock direction is used for the rest of the export.

This is the direction the nozzle travels, not the orientation the loop is stored with: the
engine reverses the stored loop when the two disagree, exactly as it already does for
`prefer_clockwise_movements`, so the seam, the wipe and the smoothed path all follow. Nothing is
added or removed by an answer here - the same loop is printed with the same material, in the
opposite order of points.

`overhang_length` is how much of the loop lies outside the outline of the layer below, measured
against that outline as it is and with no allowance for the width of the bead. That is the same
test OrcaSlicer's `overhang_reverse` makes at its default threshold, where their
`threshold − ½ line width` works out to exactly zero.

It is deliberately **not** the slicer's own overhang perimeter marking, which compares the loop
against the layer below grown by half a nozzle and therefore says no on any slope the nozzle
still partly overlaps — on a 31° wall at 0.2 mm layers, nothing is ever marked although
OrcaSlicer reverses every layer of it. It also does not depend on `overhangs` being enabled in
the print settings, which that marking does.

**It is a length, not a depth.** A plugin wanting OrcaSlicer's non-default thresholds, which
move the outline the loop is compared against rather than the amount required, cannot have them
through this field.

`island_overhang` is offered because the decision is usually about the island rather than the
loop: a wall stack whose outermost loop hangs over air wants all of its loops turned together,
and a plugin asked one loop at a time could not otherwise know.

Called from the serialized G-code stage, one loop at a time and in layer order, so unlike the
fill, pass and perimeter planners a strategy here needs no lock of its own - and may carry state
from one layer to the next.

### `slicing.perimeter_planner`

Given a layer and the region about to have its perimeters generated, decide how many there
will be.

The wall count is a print setting, one number for the whole object, and that is the wrong shape
for several things people want. The case that motivated the hook is OrcaSlicer's
`alternate_extra_wall`: one extra wall on every other layer, so the innermost wall alternates
between two radii and the infill ends up wedged vertically between walls rather than meeting
one continuous face all the way up the part.

```lua
info = {
    id = "alternate_extra_wall",
    type = "slicing.perimeter_planner"
}

function plan_perimeters(region)
    if region.layer_id % 2 == 1 then
        return region.perimeters + 1
    end
    return nil                      -- use the count the settings ask for
end
```

`region` carries `layer_id`, `print_z`, `layer_height`, `extruder_id`, `perimeters` - the count
the settings ask for here - and `perimeter_width`, `perimeter_spacing` and `nozzle_diameter`.

The answer is a wall count, or a table naming `perimeters`, or `nil` to leave the settings'
count alone. Answering with the count it was handed, and nothing else, is the same as declining.
A count outside 0 to 100 is clamped; the upper bound is not a physical limit but a guard, since
a count that runs away fills the part with wall and takes the slice with it.

#### The part of a region that hangs over air

The slicer walls a region whether or not the layer below holds it up. Where a hole narrows - a
counterbore is the case - the ring of material left round the smaller hole is walled in mid-air,
both loops of it, going round nothing, although the ring itself is bridged. A plugin may ask for
that part to be left to the fill stage instead:

```lua
function plan_perimeters(region)
    return {
        unsupported = "fill_holes",   -- or "fill_all", or "wall" (the default)
        unsupported_anchor = 0.0,     -- mm, 0 asks the slicer for one perimeter spacing
        min_unsupported = 0.0         -- mm, 0 asks the slicer for one perimeter spacing
    }
end
```

- **`"wall"`** is the stock slicer: wall it like anything else.
- **`"fill_holes"`** cuts out the unsupported material that touches a hole of the region, along
  with a band of held-up material beside it, and hands both to the fill stage. The wall then
  runs round the outside of that band, on material the layer below holds up, and the bridge has
  ends to rest on. This is OrcaSlicer's `counterbore_hole_bridging` in its partially bridged
  mode.
- **`"fill_all"`** does the same wherever a region hangs over air, hole or no hole. That is a
  much bigger change of behaviour and is the setting to reach for last.

The area handed over keeps the surface type its slice already carries, so over air it is filled
as a bridge and the slicer's own bridge anchoring applies to it. `min_unsupported` drops slivers
- without it every sloping face in the part would have one cut out of its wall. If the cut would
take the whole region, nothing is cut and it is walled as usual.

A table naming `unsupported` but not `perimeters` keeps the settings' count, which is not the
same as declining.

Zero is allowed and means a layer with no wall, which the slicer already supports. A region the
settings gave no wall at all is one the slicer is treating specially - spiral vase, or a
surface that is all infill - and a plugin is better off leaving those alone.

Called from the parallel stage that generates perimeters, so a strategy here is entered from
several threads at once and must be thread safe - the Lua bridge serializes itself with a
mutex, as the fill and pass planners do.

### `slicing.slice_planner`

Given a layer as it comes off the mesh, decide how far its outline may reach past the layer
below - and, where it reaches too far, whether to cut it off or to hold it up.

Every layer is an outline cut from the mesh at one height, and the slicer prints it whether or
not the printer can hold it up. Where the mesh juts sideways the result is a 90 degree overhang
- a bead laid onto air, which curls, drags on the nozzle and generally needs support under it.

Given an angle in the convention `support_material_threshold` uses - 90 degrees is vertical and
the number is the most horizontal slope printable without support - one layer's outline may sit
at most `layer_height / tan(theta)` outside the one below it, and a run of layers held to that
is a slope of exactly that angle.

```lua
info = {
    id = "overhang_chamfer",
    type = "slicing.slice_planner"
}

function plan_slice(layer)
    return {
        max_overhang = layer.layer_height / math.tan(math.rad(35)),
        max_overhang_width = 2.0,
        remedy = "clip"                 -- or "fill", or "cap"
    }
end
```

`layer` carries `layer_id`, `print_z`, `slice_z`, `layer_height`, `object_height`, `area` - the
area of the outline in mm2 - and `islands`, how many separate pieces it falls into.

The answer is a distance in mm, or a table naming `max_overhang` and optionally
`max_overhang_width` and `remedy`, or `nil` to print the outline the mesh gives. **A table that
does not name `max_overhang` is the same as `nil`**: the hook rewrites geometry, so it acts only
when a plugin asks for it in so many words. Zero is a real answer and a very different one - the
outline may not widen at all. Distances outside 0 to 1000 mm are clamped and a distance that is
not a finite number is refused, both of which are guards rather than physical limits.

### The four remedies

`remedy` says what to do about material that falls outside the bound, and defaults to `"clip"`
so that a bare number, or a table from before the field existed, still means what it meant.

- **`"clip"`** takes the offending material off the *upper* layer, walking upward. The overhang
  is chamfered away and the part comes out a little smaller. Two things are never clipped: the
  bottom layer, which has nothing under it to be measured against, and an island with nothing at
  all under it, which is a feature starting at that height rather than a ledge on one already
  being printed - trimming that would delete geometry instead of chamfering it.
- **`"fill"`** puts material under it instead, walking downward, so each layer is made to cover
  at least the layer above shrunk by `max_overhang`. The overhang is carried on a cone of new
  material down to whatever holds it up, the part comes out larger and nothing of the mesh is
  lost. This is what OrcaSlicer calls `make_overhang_printable`. On a multi-material print the
  new material belongs to whichever region of the layer above sits over it.
- **`"cap"`** closes the opening the overhang hangs over, on that one layer. A hole whose rim
  hangs over air - the band just outside it, `max_overhang` wide, mostly over nothing - is
  filled in, so the opening is bridged in one span with nothing suspended in it, and the layer
  above keeps its hole because this layer is now solid under it. A counterbore is the case:
  without it the slicer draws the narrow hole's own wall in mid-air. This is OrcaSlicer's
  `counterbore_hole_bridging` in `sacrificiallayer` mode, and like theirs it leaves material
  that has to be drilled out.
- **`"trim"`** takes off the part of the overhang that no straight line can cross with an anchor
  at each end. A ring of material round a hole is the case: the lines beside the hole span it,
  the lines that would pass through it are cut in half and each half stops in mid-air. Taking
  that part off the outline is how the part stops claiming material it is not going to print,
  which matters to the layer above — the outline is what tells it whether it has anything to
  rest on, and left in place it lays solid infill over the gap believing it solid. Two things
  are never taken: an island with nothing at all under it, and a piece too big to fit a disc of
  `max_overhang_width` in.

`max_overhang_width` bounds how much may be cut away, added or closed, measured as the largest
disc that fits inside the piece in question; an overhang too big to fit under it is left alone in one
piece. Under `"clip"` that is what keeps it to the edges - chamfering only the outer rim of a big
ledge would reshape the part *and* still leave an overhang needing support - and it is also what
bounds a slope shallower than the angle asked for, since each layer is measured against the
outline the layer below was *left* with, so the shortfall accumulates until it no longer fits and
the layer is handed back in full. Under `"fill"` it bounds the cone, and 0 - no limit - is the
ordinary setting there, because the point is usually to carry an overhang of any size and a cone
cannot run away in any case: it terminates where it meets the part or the bed. Under the cap it
is the largest opening that may be closed, and 0 is the wrong answer there: a sacrificial layer
over a 30 mm bore is a disc somebody has to cut out.

### Asking for both at once

A layer may answer with a **list** of tables instead of one, and then it gets both passes:

```lua
function plan_slice(layer)
    local reach = layer.layer_height / math.tan(math.rad(35))
    return {
        {max_overhang = reach, max_overhang_width = 2.0, remedy = "clip"},
        {max_overhang = reach, max_overhang_width = 0.0, remedy = "fill"}
    }   -- and "cap" or "trim" alongside them, at most one plan per remedy
end
```

That is how a plugin says *cut the small overhangs off and carry whatever is left*. The size
bounds do the choosing: the clip is told to leave alone anything wider than 2 mm, so it takes
only the small ledges on the way up, and the fill then carries what the clip left on the way
down. At most one plan per remedy - two `"clip"` entries for the same layer is refused, and so
are two `"cap"` entries.

Called once per layer during slicing, before anything is changed, so a plugin always sees the
outlines the mesh gave. The answers are then applied as four passes: every clip bottom up, then
every fill top down, then every cap and every trim bottom up. Each layer is measured against the outline its
neighbour was left with, which is what makes a run of them a slope rather than a staircase. The
cap and the trim run after the fill on purpose - a fill pass that saw a capped hole would build
a cone under it, and one that saw a piece about to be taken off would hold it up, which is the
opposite of the point in both cases. The trim measures each layer against the outline the mesh
gave rather than the one it has just trimmed, so that it cannot chase its own tail up the part.

The layers of one object arrive in order and one at a time. **The objects of a plate are sliced
in parallel**, though, so a plugin is entered from several threads at once whenever the plate
holds more than one object. The Lua bridge serializes itself with a mutex, as the fill, pass and
perimeter planners do; a plugin does not have to be thread safe, but it is a serialization
point.

### `slicing.resume_planner`

Given an interruption in the print and the layer it resumes on, plan what puts the nozzle back
into a known state before the layer's own work starts.

A print can be stopped in the middle by things the slicer puts there on purpose: a pause to
drop a nut into a pocket, a colour change, a tool change. While it is stopped the nozzle is hot
and still, and it drips. What comes back is a melt of unknown temperature, pressure and volume,
and the slicer's own answer to that is the prime in `color_change_gcode` - 0.3 mm of filament,
0.72 mm3, against a melt zone of fifteen to forty.

```lua
info = {
    id = "purge_after_pause",
    type = "slicing.resume_planner"
}

function plan_resume(resume)
    if resume.kind == "Pause" and resume.spare_volume > 5.0 then
        return math.min(25.0, resume.spare_volume)   -- mm3
    end
    return nil                                        -- resume as the slicer would
end
```

`resume` carries `kind` (one of `"Pause"`, `"ColorChange"`, `"ToolChange"`, `"Template"`,
`"Custom"`), `layer_id`, `print_z`, `extruder_id`, `layer_height`, `nozzle_diameter`, and two
measurements of the room the layer's own sparse infill leaves: `spare_area` in mm2 and
`spare_volume` in mm3 at the layer's own flow. The second is there so that asking for "a melt
zone, if there is room" does not need the plugin to know the flow.

The answer is a number of mm3 to purge, or a table naming `purge_volume`, or `nil` to resume
exactly as the stock slicer would. Anything that is not a non-negative quantity is refused, and
asking for zero is the same as declining - a caller then has one thing to check rather than
two. Asking for more than the layer has room for gives what it has, and the log says how much
less that was.

**The purge is made the layer's first extrusion, and that is the point of it.** The slicer
emits a deferred interruption *after* the travel, at the first extrusion point, which is why
the drip normally lands on a perimeter: the perimeter is simply the first thing the nozzle
touches. Put the purge first and the printer comes back onto the purge patch instead. This also
changes when a `PausePrint` is emitted - stock it goes out at the layer change and the head
travels away from it dripping, and with a purge planned it waits for the first extrusion the
way a `ColorChange` already does. With no planner installed nothing is deferred and nothing is
added.

The purge goes in the room between the layer's own sparse infill lines: inside the part, at the
layer's own Z so nothing stands proud for the next layer's nozzle, needing no wipe tower and no
space on the bed. What it costs is filament, and that stays in the object as extra material.

Called from G-code generation, which is single threaded, so a strategy here needs no lock of
its own - unlike the fill and pass planners.

### `slicing.pass_planner`

Runs an extra pass over an area the slicer has just covered, at the same height, once the
covering extrusions are down.

Some surfaces are worth going over a second time with the nozzle barely extruding, to melt
the ridges between the extrusions flat. The slicer already does this for the top of an
object, where it is called ironing. The case that motivated the hook is the other one: the
top of a support interface, which is the mould the underside of the overhang above it is
cast in, so every ridge in it is copied into the finished part.

The plugin has to define `plan_pass(surface)`:

```lua
info = {
    id = "support_ironing",
    type = "slicing.pass_planner",
    title = "Support interface ironing"
}

function plan_pass(surface)
    -- surface = {
    --     role            = <string>,   -- as for slicing.extrusion_filter: what covered it
    --     layer_id        = <integer>,
    --     print_z         = <mm>,
    --     extruder_id     = <integer>,
    --     spacing         = <mm>,       -- between two adjacent covering extrusions
    --     extrusion_width = <mm>,       -- width of the covering extrusions
    --     angle           = <radians>,  -- the direction they run in
    --     layer_height    = <mm>,
    --     nozzle_diameter = <mm>,
    --     pass_speed      = <mm/s>,     -- how fast the pass itself will be printed
    --     object_above    = <boolean>,  -- something will be printed directly onto this
    --     contour         = {{x = <mm>, y = <mm>}, ...},              -- outer boundary
    --     holes           = {{{x = <mm>, y = <mm>}, ...}, ...}        -- inner boundaries
    -- }
    -- return a list of paths, {{{x, y}, ...}, ...}, or nil
end
```

Return `nil` to run no extra pass over this area, which is also what happens when the
plugin raises or answers with something that is not a list of paths, so a broken plugin can
never fail a slice. Paths are clipped to the area, and a plugin whose paths clip away to
nothing gets no pass rather than an empty one.

The paths come back as `Ironing` extrusions, so they print at `ironing_speed` and are
coloured as ironing in the preview, and they are kept in the same unsortable group as the
extrusions they go over - the exporter cannot reorder a pass to before the surface it is
meant to smooth.

How much plastic the pass lays down follows from how far apart its lines are, which only
the plugin knows, so a plugin that does not simply retrace the covering extrusions should
say:

```lua
    return {
        paths        = {{{x = 1.0, y = 1.0}, {x = 9.0, y = 9.0}}},
        spacing      = 0.1,   -- optional, mm; surface.spacing by default
        flow_ratio   = 0.15,  -- optional, 0.15 by default
        max_run_time = 60.0,  -- optional, seconds; 0 (unbroken) by default
        purge_volume = 30.0   -- optional, mm3 per break; 0 (none) by default
    }
```

`flow_ratio` is the same quantity as the print profile's `ironing_flowrate`: the fraction
of a full layer of material to put down, so `1.0` deposits as much as a normal extrusion at
`spacing` would, which over material that is already there doubles it. Values outside 0.0
to 1.0 are clamped, `0.0` is a pass that only reheats, and a `spacing` or `flow_ratio` that
is not a number is refused along with the rest of the answer.

`pass_speed` is there because what a pass costs the extruder is a rate, not a quantity. The
flow it runs at is

```
mm3/s = flow_ratio x surface.layer_height x spacing x surface.pass_speed
```

and at the slicer's own ironing defaults that comes to around 0.07 mm3/s - a hundredth of
ordinary printing - held for as long as the pass lasts. A pass that holds a flow that low for
minutes is how an ironing pass clogs a nozzle, so a strategy that lets its spacing or its flow
ratio be configured should check the product rather than the parts. The pass is also left with
a retraction for the same reason: after it, the melt is de-pressurised and the next extrusion
would otherwise start starved.

`max_run_time` is the other half of that, and the half a large surface cannot escape by
choosing its flow. A pass takes `area / (spacing x pass_speed)`, so holding a fine spacing
over a big interface is minutes however the flow is set - and what starves an extruder is a
low flow held for a long time, because the melt stops turning over and the filament above
the heat break stops carrying heat away. Measured at 225 C on a 1352 mm2 interface, 226 s
unbroken clogged the nozzle while 63 s at the same flow did not. A plan that names a
`max_run_time` is broken into runs no longer than that, and one of the instance's other
slices is printed in each gap, at its own ordinary flow. Nothing is added to the print and
nothing is wasted; only the order changes, and each run is left with the same retraction a
whole pass is. A layer with no other slices to spend, or a plan that says nothing, runs
unbroken - the pass never simply pauses over the surface it is smoothing. A value that is
not a non-negative number of seconds is refused along with the rest of the answer.

`purge_volume` is what makes those breaks work on a layer that has little of its own to give.
A break is only useful if something goes through the nozzle while it lasts, and one island is
one break; a pass needing seven has nowhere else to go. So the slicer lays plain extrusion in
the room the object's own sparse infill leaves on this layer and spends this much of it at
each break. It is inside the part and at the same Z, so nothing stands proud for the next
layer's nozzle to hit, and it needs neither a wipe tower nor space on the bed - the cost is
the filament, which stays in the object as extra material. A melt zone is 15-40 mm3, which is
the scale at which a break turns it over. Room is finite: the slicer lays what it finds space
for and logs how much less that was. This is only possible because `posInfill` runs before
`posSupportMaterial`, so the object's own extrusions for the layer already exist when a pass
is planned.

`object_above` is what separates a mould from a finish. It is true for the top of a support
interface, which the object is printed against, and false for a surface with only more
support coming on top of it. The area is given already inset by half a nozzle diameter, so a
pass may run right along its boundary without hanging off the edge of what it is smoothing.

Only support interface surfaces are offered at the moment, from both the grid and the
organic support generators; raft layers and the support base are not. With
`support_material_interface_layers` set to `0` there are no interface surfaces at all - the
contact layer is filled as plain support - and nothing is offered.

**This hook is called concurrently.** Like `plan_fill()` and unlike the other slicing hooks,
`plan_pass()` is reached from a parallel stage of slicing, once per surface across all
support layers at once. Calls are serialized on the way into Lua, so a plugin does not have
to be thread safe, but a plugin that answers for every surface of a large print will hold
that stage up.

### `slicing.object_labels`

Names the parts of a print that are not model objects, so the printer can cancel them
during a print the way it cancels an object.

Firmware that can cancel an object mid print - `M486` on Marlin and Prusa Buddy,
`EXCLUDE_OBJECT` on Klipper, `; printing object` comments for OctoPrint - works from a
list the slicer writes into the G-code, and that list holds model objects only. Whatever
else the printer lays down belongs to no object and cannot be cancelled. The wipe tower is
the case that motivated this: cancel the last object that needed a second filament and the
tower carries on being built, by itself, for however long the print had left.

The plugin has to define `label_region(region)`:

```lua
info = {
    id = "wipe_tower_cancel",
    type = "slicing.object_labels",
    title = "Cancellable wipe tower"
}

function label_region(region)
    -- region = {
    --     kind         = <string>,   -- "wipe_tower" is the only kind so far
    --     default_name = <string>,   -- what the slicer calls it
    --     outline      = {{x = <mm>, y = <mm>}, ...}   -- its footprint on the bed
    -- }
    -- return the name to list it under, or nil to leave it unlabelled
end
```

`label_region()` is called once per region per export, before any layer is generated.
Return `nil` to leave that part of the print as the stock slicer writes it; that is also
what happens when the plugin raises, answers with something that is not a string, or
answers with a name that is nothing but spaces.

The engine owns the syntax. A named region is defined in the same header, in the same
dialect and with an identifier that runs on from the objects', and its label is opened and
closed around its extrusions - so the objects keep the numbers they would have had, and a
plugin does not have to know one firmware's dialect from another's. What the plugin
chooses is which parts get a label and what it says. The name reaches the printer, and
Klipper's restrictions on it are applied by the engine.

Around the wipe tower the boundaries are drawn deliberately: the travel to the tower, the
acceleration around it and, above all, the tool change spliced into the middle of it stay
**outside** the label. A firmware skipping a cancelled tower therefore never skips a `T`
command, and never leaves the printer at the tower's acceleration for the object that
follows.

What a cancelled tower does skip is the ramming and the purge, and that is not a detail:
the purge is where the previous filament leaves the nozzle, so a tower cancelled with tool
changes still to come pushes the old colour out **on the object instead**, over a long
stretch of extrusion. Naming the wipe tower therefore raises a `WipeTowerCancellable`
slicing warning on every export, because the choice is made on the printer hours later,
where there is nothing left to warn anyone.

This hook does nothing unless object labelling is switched on: Print Settings >
**Precision & Slicing** > *Resolution & G-code Data* > Label objects
(`gcode_label_objects`), which is where the object list itself comes from. It is where the
option lives in 3.x; in 2.x it was under Output options.

## Plugin API

Plugin API reference is located [here](https://prusa.io/ps-plugins/)

## Plugin distribution

At the moment plugins can be distributed as signed zip files. The plugin author needs to generate her public and private 
RSA keys to create the plugin distribution zip. There is `PrusaSlicer plugin keygen` utility (or you can use `openssl` 
CLI tools). Generating keys is one-time action, you don't need to do again for another plugin bundle. You will need to 
distribute your *public* key named as `<author>.pem`, where `<author>` is value of `author` field in `manifest.json` file.
The *public key* file distribution is again a one-time action.

Following command generates for you private key (the one to **keep secret**) in file `the.author.private.pem`, 
and public key (the one to *distribute*) in file `the.author.public.pem`:

```
<path to you installation>/PrusaSlicer plugin keygen -P the.author.private.pem -p the.author.public.pem
```

Finally, to create sign zip file to distribute the plugin to users, you can run following command (assuming the files 
are named same as in the example commands above):

```
<path to you installation>/PrusaSlicer plugin sign -P the.author.private.pem com.example.my-plugin
```

The output of this command is `com.example.my-plugin.zip` file to distribute.
