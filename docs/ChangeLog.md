# ChangeLog

# Release 0.1.0

The first release, moved out of bruce-graphql, where Bruce IDs began, so that bruce-graphql and bruce-db can share them.

## New

- **The specification,** [bruce-id.md](bruce-id.md): Bruce IDs, identifiers which are allocated from a hierarchical
  address space, as IPv6 addresses are, rather than random or hashed, with their text forms, Types, address space,
  Registry, and how they are issued and checked, and test vectors.
- **`BruceId`,** an ID of each Type the specification defines:
  - Type 0, a 130-bit Base ID, `BaseId`;
  - Type 1, a Base ID with a Suffix, for Versions and Sequences;
  - Types 2 and 3, a Base ID timestamped to the second or to the nanosecond;
  - Types 4 to 7, Hash IDs holding a SHA-256, SHA-512, SHA3-256 or SHA3-512 digest;
  - Type 8, a Compound ID: two Base IDs naming a thing identified by the pair, such as a membership by its group and
    its member, in that order.
- **Three text forms,** each sorting in the order of the ID's value, as `BruceId`'s own ordering does: `canonical()`,
  fixed width, digits and capital letters, safe as a file name where case is ignored; `short()`, for people, e.g.
  `Z-J70-000-058`, for a Type 0 ID only; and `base64()`, the shortest.
- **Strict parsing** of any form, `BruceId::parse_str` or `str::parse`, which refuses anything not exactly as the
  specification writes it, saying why with a `ParseError`; `BruceId::from_literal` for IDs written in code, so that one
  mistyped in a `const` stops the build.
- **serde support:** an ID is read in any form and always written in the Canonical one, so that one ID has one spelling
  in a record.
