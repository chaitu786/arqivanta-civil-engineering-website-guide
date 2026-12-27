# Prompts

Change the words in brackets.

**Plan**
> Design one [two-floor villa] on a simple column grid. Write the plan as one JSON file with grid lines, walls, openings, columns and rooms. Mark every size as illustrative.

**Blender**
> Write Blender Python that builds this plan in separate groups: ground, structure, walls, facade, services, interior and garden. Name every object by system and floor, and store its building stage as a custom property. Render a 40% test before anything else.

**Export**
> Export each group as its own .glb. Compress shapes with Draco and textures to KTX2. Keep names, custom properties and texture coordinates. Report the size before and after.

**Scroll story**
> Build a Next.js page with a fixed React Three Fiber scene. Keep all animation values in one state object, driven by one paused GSAP timeline that follows the scroll. Building order: [excavation, footings, columns, slabs, walls, services, finishes]. Scrolling back must undo each step.

**Phone**
> Give phones their own camera distance, put the building in the upper half and the text below. Add a still-picture version for browsers without WebGL.

**Review**
> Test every control at 390, 820 and 1280 pixels wide. List what is broken, fix it and test again.

**Cost estimator**
> Add a building cost estimator: city, plot or built-up area, floors and quality. Use only published rates, name each source with the date it was checked, and keep the figures in one file. Always show a range, the split by stage and what is not included. Say clearly that it is not a quotation.
