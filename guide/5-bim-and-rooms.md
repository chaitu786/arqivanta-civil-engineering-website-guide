# 5. BIM layers and the room walk

**BIM:** give each system its own group and switch.

```text
systems = architecture, structure, electrical, plumbing, HVAC, interior
switch:   show or hide the group
spread:   group height = order x distance
cut:      one cutting plane that moves through the house
```

**Rooms:** a real render looks far better than live 3D on a phone. Render a slow camera move through each room, save every picture and show the picture that fits the scroll position.

```text
frame = scroll progress x number of frames
load every 8th picture first, then fill the gaps
show the nearest picture that has arrived
phones get every second picture at a smaller size
```

![BIM services](../images/tech-services.webp)
