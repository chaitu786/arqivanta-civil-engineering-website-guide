# 4. Tie the building to the scroll

Keep one object with plain numbers. One paused timeline changes the numbers. The scroll position moves the timeline. The 3D scene only reads the numbers.

```text
state = { dig: 0, footings: 0, columns: 0, slabs: 0, walls: 0, finish: 0, camera... }

timeline (paused)
    chapter 2:  dig 0 to 1, then footings 0 to 1
    chapter 3:  columns 0 to 1, then slabs 0 to 1
    ...

on every frame
    target = scroll position in chapters
    now    = move a little towards target
    timeline.time = now
    for each part:  show it as far as its number says
    draw only if something changed
```

- Scrolling back must undo everything. Test it.
- Grow columns from the bottom with a cutting plane, not by stretching them.
- Phones need their own camera distance. Put the building in the upper half and the words below.
- Without WebGL show still pictures in the same order. With "reduce motion" stop the animation.

![Exploded frame](../images/tech-exploded.webp)
