All save files (except for baked stuff) will be exported as a JSON derivative.
This derivative allows for pointers and typed arrays; plus more clarity about the type.

The changes to usual JSON include:

- Property names need to specify the type of data

- All objects need to have the "class" property as their first property, if not already specified

- Objects have an UUID attribute as pointer

- Properties may be pointers to objects; those objects can appear anywhere in the file

## Property Types:

There are more property types than this, with different names.

- b: boolean, true or false
- B: 8 bit, byte
- i: 32 bit, signed
- l: 64 bit, signed
- s: 16 bit, signed
- f: 32 bit float
- d: 64 bit double
- S: String, UTF-8 including Smileys
- SMap: object, a mapping from strings to values

