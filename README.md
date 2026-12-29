# hirsel.ai/gltf

Bounded glTF 2.0 and GLB decoding for Hirsel. The package needs no authority. The caller supplies the file and the bytes of any external buffers and images.

```hirsel
let decoder = gltf.decoder(
    gltf.Limits(input_bytes: 16777216, json_memory: 67108864, decoded_bytes: 134217728),
)
for uri in gltf.external(decoder, file)? {
    // Read each URI and add gltf.Resource(uri: .., data: ..) to resources.
}
let document = gltf.decode(decoder, file, resources)?
let rig = gltf.skin_rig(document, 0)
let walk = gltf.clip(document, 0, rig, 8)
```

## What you get

- `decoder` holds the limits and the prepared JSON format. Make one and use it for every file.
- `decode` returns a `Document` of plain values. Every array keeps the file's order, so an index in the file is an index here. Accessors are already read: strides, sparse values and normalized integers are resolved, and every index is in range.
- `skin_rig` turns one skin into an `anim.skeleton` rig, its rest pose and a skin palette. It includes the nodes above the joints. `node_rig` does the same for every node of the document.
- `clip` turns an animation into an `anim.Clip` for a rig. glTF keys translation, rotation and scale separately, so a joint gets a key at every time that any of its channels has one. A cubic spline is cut into the number of straight pieces you ask for.
- Images are returned as PNG or JPEG bytes for `hirsel.ai/image`. The format comes from the signature.
- `hash` is the SHA-256 of a decoded document. The same content has the same hash on every host, whether it came from a `.gltf` or a `.glb`.

## Limits and errors

`Limits` bounds the input, the memory of the parsed JSON, and the total bytes that buffers, images and accessors decode to. The limits are checked before memory is allocated, and the error names the limit that was passed.

A malformed object is refused as `Invalid(section, index, issue)`, which names the JSON array and the object in it. Container, JSON, version and missing resource errors have their own variants.

Every reference, type and size in the meshes is checked before the first vertex is converted. A file with several faults is refused for one of them, and which one is not promised.

## Not supported

- A file that lists anything in `extensionsRequired` is refused with the extension's name. This includes Draco and meshopt compression and quantized meshes. Optional extensions are ignored.
- Cameras and texture samplers are not returned.
- A node matrix with shear or a zero axis is refused, because a `math3d.Transform` cannot hold it.
- Morph weights are not part of a clip. They stay in the document's animation channels.

The tests decode files from the Khronos sample collection. `NOTICES.md` gives their authors and licences.
