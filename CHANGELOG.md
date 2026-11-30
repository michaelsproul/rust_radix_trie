Changelog
====

0.3.1:
    * Add `Trie::get_all_ancestor_values`, which iterates over the values of all stored keys
      that are prefixes of a given key, shortest first (#84)
    * Add `Trie::get_all_ancestor_values_bytes`, a faster version for `Trie<Vec<u8>, V>` that
      allocates less (#84)
    * Remove an unnecessary clone (#81)
    * Released 01/12/2026

0.3.0:
    * Breaking: update `endian-type` to v0.2. `TrieKey` is now implemented for the
      `BigEndian` and `LittleEndian` types from `endian-type` v0.2 instead of v0.1 (#78)
    * Breaking: update to Rust 2024 edition, which requires Rust 1.85 or newer (#78)
    * Implement `TrieKey` for `PathBuf` and `Path` on Windows (#76)
    * Replace Travis CI with GitHub Actions (#66, #77)
    * Released 16/09/2025

0.2.1:
    * Implement `TrieKey` for vectors of integers (#63)
    * Released 22/10/2020

0.2.0:
    * Update `nibble_vec` to v0.1.0: faster and uses less memory!
    * Released 28/06/2020

0.1.6:

* Update to Rust 2018, add benchmarking code (#52)
* Appveyor CI for Windows (#42)
* No API changes or bugfixes

0.1.5:

* Fix another bug related to the removal of non-existent keys (#50)
* Implement `Clone` for `Trie`

0.1.4:

* Fix a panic that occurred when removing non-existent keys (#40)
* Reformat the code using the latest `rustfmt`

0.1.3:

* Add `prefix()` method for fetching the `NibbleVec` of a trie or subtrie
* Update `nibble_vec` to v0.0.4
* Make better use of lifetime elision (type signatures will look different, but are the same)

0.1.2:

* Display README on crates.io (no code changes)
