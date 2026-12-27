# 2. Model it with scripts

Ask Claude to write Blender Python instead of clicking. A change to the plan then rebuilds everything.

```text
for each floor:
    slab, columns, beams            name them  STR_*
    brick walls with openings       name them  WALL_*
    windows, doors, cladding        name them  ARC_*
    pipes, cables, ducts            name them  MEP_*
    furniture                       name them  INT_*
```

- **Names matter.** The website finds parts by name and by building stage.
- Store the stage and floor as custom properties and export them with the model.
- Make repeating textures once and use them on every surface at real size.
- Two faces at exactly the same height turn black in Cycles. Move one by a millimetre or two.
- Render small tests first: 40% size and few samples show every mistake.

Make separate scenes for the plan, foundation, structure, construction, BIM, exploded view, rooms and hero. All of them load the same house.

![Foundation model](../images/tech-foundation.webp)
