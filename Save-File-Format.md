All save files (except for baked stuff) will be exported as a JSON derivative.
This derivative allows for pointers and typed arrays; plus more clarity about the type.

The changes to usual JSON include:

- All objects need to have the "class" property as their first property, if not already specified

- Property names other than "class" need to specify the type of data, in the format type:name

- Objects have an UUID attribute as pointer

- Properties may be pointers to objects; those objects can appear anywhere in the file

## Example:

```json
[
   {
      "class":"SMap",
      "l:uuid":1,
      "S:notice":"#thisIsJSON",
      "S:ffmpegPath":"ffmpeg\\bin\\ffmpeg.exe",
      "S:style":"dark"
   }
]
```

## Property Types:

| Type               |  Meaning                                   |
|:------------------:|--------------------------------------------|
| b                  | boolean, true or false
| B                  | 8 bit int, byte
| s                  | 16 bit int, short
| i                  | 32 bit int, int
| l, u64             | 64 bit int, long
| f                  | 32 bit float, float
| d                  | 64 bit float, double
| S                  | String, UTF-8, including Smileys
| v2, v3, v4         | Vectors with float coordinates
| SMap               | Mapping from Strings to anything
| Keyframe           | A keyframe, contains a time (float) and a value (any)
| Transform          | 3D folder, base class for all 3D objects
| Text               | 3D Text element
| Circle             | 3D Circle element
| Polygon            | 3D Polygon element
| Image              | 3D Image element
| Audio              | 3D Audio element
| Video              | 3D Video element, inherits from Audio
| Cubemap            | Cubemap element
| Mesh               | Mesh element
| MaskLayer          | Masked element with special shaders
| GFXArray           | Array element, copying its children
| Timer              | Timer element

There probably are more types than this; the properties and the name will give you insights about their meaning :).
If there are important types to be known, and not included here, write me, and I'll add them.

## Implementation

The IO is implemented in me.anno.io in Saveable.kt, base.BaseReader.kt, text.TextReader.kt and text.TextWriter.kt .
All objects, which want to be serialized, need to inherit from the interface ISaveable.kt, but I recomment to implement from the class Saveable.

When a property is read, readTYPE(name, value) is called (read in past tense).
When reading starts, onReadingStarted() is called, onReadingEnded() at the end.

The method save(writer: BaseWriter) is for serialization. When serializing an object, the caller must be specified (or null), to hint the size of objects to avoid deeply nested objects.

String getClassName() must return the unique class name. Your module needs to register in BaseReader, if it has custom object data types. Custom data types should contain your prefix to avoid ambiguity.

int getApproxSize() should be static for a class; having the same or lower score than the predecessor prevents deep nesting.

## Future Perspectives

If save files grow very large, I might implement an option to save with a binary format, which is 1:1 compatible with this JSON derivative. This would be used for baked stuff, too.
At this point in time, there is no need for it.
