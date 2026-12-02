# bipm

Use this package when you write a Swift package for a BIPM publication and need the shared `BIPM` namespace to put it in. The `BIPM` product declares one empty enum, `BIPM`, and nothing else. Each publication's package extends it, as bipm-international-system-of-units does, so code from different BIPM packages meets under one name.

## Laws

- `BIPM` is an enum with no cases and no members. It cannot be made into a value; it only names a place for other packages' types.
- The package has no dependencies.
