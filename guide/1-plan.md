# 1. Plan one building

Use one building for the whole website. Visitors understand each step because they already know the house.

1. Draw a simple plan on a grid. Keep columns on the grid lines.
2. Write the plan as data: walls, openings, columns, rooms. Blender and the website both read this one file, so the drawing always fits the model.
3. List the real building order, then write one short line for each stage.

```text
plan
  grid lines:  A B C D / 1 2 3
  walls:       from, to, thickness, openings
  columns:     grid crossing, size
  rooms:       name, outline

story
  0 finished house at dusk
  1 lines are drawn, walls rise
  2 ground is opened, footings
  3 columns, beams, slabs, taken apart
  4 ten building stages
  5 BIM layers
  6 finished house again
```
