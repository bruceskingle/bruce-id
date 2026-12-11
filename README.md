# bruce-id

Bruce IDs: identifiers which are allocated, not hashed, from a hierarchical address space, as IPv6 addresses are. A
Base ID is 130 bits. It can carry a Suffix, a timestamp to the second or the nanosecond, or a second Base ID, and a
Hash ID holds a digest. Each ID has text forms that sort in the order of its value:

- **Canonical:** fixed width, digits and capital letters only, safe as a file name on a file system which ignores case.
  This is the form a store holds and sorts by.
- **Short:** for people, with leading zeros dropped and hyphens every three characters, e.g. `Z-J70-000-058`. Only a
  Type 0 ID has one.
- **Base64:** the shortest text form, in an alphabet chosen so that it still sorts.

The specification is [docs/bruce-id.md](docs/bruce-id.md), and this crate implements it. The Registry, which allocates
Global Blocks, is run as a Domain of [bruce-db](https://github.com/bruceskingle/bruce-db), the record store which names
everything by Bruce IDs, and is described in its
[docs/registry.md](https://github.com/bruceskingle/bruce-db/blob/main/docs/registry.md). The checks which need a
Registry or a Domain, whether a Node may issue an ID and who owns a Block, are bruce-db's too.

```rust
use bruce_id::BruceId;

let id = BruceId::parse_str("Z-J70-000-058").unwrap();
assert_eq!(id.canonical(), "00000000000000000ZJ70000058");
assert_eq!(id.base64(), "E-------------2wIV---1c");
assert_eq!(id.short().as_deref(), Some("Z-J70-000-058"));
```

`BruceId` implements serde's `Serialize` and `Deserialize`. It reads any of the three forms and always writes the
Canonical one, so that one ID has one spelling in a record.

**Status:** every Type the specification defines, 0 to 8, is implemented and passes its test vectors. The text forms
and the Types are fixed by the specification, but the crate's API may change before 1.0.

Its first users are [bruce-db](https://github.com/bruceskingle/bruce-db) and
[bruce-graphql](https://github.com/bruceskingle/bruce-graphql), whose generated record types hold Bruce IDs.

License
=======

Licensed under either of

* Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
* MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.

Contribution
------------

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in the work by you, as defined in the Apache-2.0
license, shall be dual licensed as above, without any additional terms or
conditions.
