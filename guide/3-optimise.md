# 3. Make it small enough for the web

```text
export parts as separate .glb files     ground, structure, walls, services, interior, garden
merge equal meshes                      keep material names and custom properties
compress shapes with Draco
compress textures to KTX2               stays small in the graphics card too
load first:   what the opening view needs
load later:   everything else, while the visitor reads
```

Our models went from 13.7 MB to 2.1 MB.

Two traps we met in glTF Transform:

- `prune` removes texture coordinates when the file has no pictures inside. Turn on `keepAttributes`.
- `dedup` joins materials that look alike in the file, even with different names. Limit it to meshes and accessors.
