### master
  * **Potentially breaking:** use the full 64-bit seed in `XXhash.xxh64`, `XXhash.xxh64_stream` and `Digest::XXHash64`.
    Seeds were truncated to 32 bits, so seeds `>= 2**32` produced the same hash as `seed % 2**32`. Hash values change for
    seeds `>= 2**32` and for negative seeds (e.g. `-1` is now treated as `2**64 - 1`, not `2**32 - 1`); if you persist
    these hashes, recompute them after upgrading. Results now match the reference xxHash implementation and
    `XXhash.xxh64_file`. Hashes computed with seeds in `0...2**32` are unchanged. (by [@bardrop](https://github.com/bardrop))
  * Accept seeds `>= 2**31` in `XXhash.xxh32_file` and `XXhash.xxh64_file` (previously raised `RangeError`). (by [@bardrop](https://github.com/bardrop))
  * Drop EOL Rubies (3.1, 3.2). Support only MRI 3.3+, enforced via `required_ruby_version`. Test against 3.3, 3.4 and 4.0.

### 0.7.0 (August 11, 2025)
  * Make it compatible with gcc 15 (by [@lemmuh](https://github.com/lemmuh))
    
### 0.6.0 (December 19, 2024)
  * Update libxxhash to 0.8.1
  * Drop old Rubies. Support only MRI 3.1+
  * Modernize Ruby C API ussage, fix related warnings. (by [@casperisfine](https://github.com/casperisfine) and [@byroot](https://github.com/byroot))

### 0.5.0 (July 28, 2022)
  * Mark extension as Ractor-safe (by [@kreynolds](https://github.com/kreynolds))
  * Add ability to hash files by path directly with `XXhash.xxh32_file` and `XXhash.xxh64_file` (by [@kreynolds](https://github.com/kreynolds))

### 0.4.0 (December 11, 2016)
  * Add xxHash to `Digest` module and make it more compatieble
    with another hash functions from `Digest`. (by [@justinwsmith](https://github.com/justinwsmith))
  * Add a `StreamingHash` class that's externally instantiatable. (by [@justinwsmith](https://github.com/justinwsmith))
  * Fix segfault when nil is passed as param (https://github.com/nashby/xxhash/issues/13) (by [@justinwsmith](https://github.com/justinwsmith))
  * Update libxxhash to 0.6.2.

### 0.3.0 (January 18, 2015)
  * make seed param optional (by [@weakish](https://github.com/weakish))
  * add 64-bit xxhash function (by [@justinwsmith](https://github.com/justinwsmith))

### 0.2.0 (September 4, 2013)
  * xxHash updated to [r32](https://code.google.com/p/xxhash/source/detail?r=32)
  * add `XXhash.xxh32_stream` method (by [@maltoe](https://github.com/maltoe))

### 0.1.1 (June 4, 2013)
  * remove .bundle from gem

### 0.1.0 (May 16, 2013)
  * xxHash updated to [r29](https://code.google.com/p/xxhash/source/detail?r=29)
