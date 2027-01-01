# Blood RGB Cipher

An experimental [Blood](https://github.com/anomalyco/blood) library for encrypting and decrypting interleaved RGB8 frames. Callers supply the masks, permutation and substitution tables. The library generates no keys.

This research implementation has no authentication or integrity check. Do not use it to protect sensitive data.

## Benchmarks

Single-threaded time per frame in **milliseconds** on an Apple M5 running macOS arm64 with Blood 0.0.28 and native CPU optimizations.

| Image size | Encrypt median | Encrypt p95 | Decrypt median | Decrypt p95 |
|---|---:|---:|---:|---:|
| 256 × 256 | 0.198 | 0.202 | 0.112 | 0.115 |
| 512 × 512 | 0.892 | 0.915 | 0.470 | 0.481 |
| 1024 × 1024 | 4.085 | 4.327 | 2.444 | 2.527 |

The [benchmark](benchmarks.blood) uses deterministic synthetic RGB data and a nonsequential byte permutation. It prepares the plan and allocates the buffers before timing. Each iteration processes one frame and reads one output byte into a checksum. The harness reported zero heap allocations per iteration. It verifies every recovered byte after timing.

Blood collected 31 batches per case. The median and 95th percentile summarize the average time per frame within each batch. File I/O, image conversion, plan preparation and key generation are outside these measurements.

### Reproduce

From the repository root with Blood 0.0.28 on your path, run

```sh
blood check
blood test --release
BLOOD_CPU=native blood bench --samples 31 --json
```

Divide `median_ns_per_iter` and `p95_ns_per_iter` by 1,000,000 to get milliseconds.

## Using the library

The [frame API](frame.blood) accepts a whole number of 65,536-pixel blocks. For an image of width *w* and height *h*, each RGB buffer holds `n = 3 * w * h` bytes.

1. Call `prepare(a, b, perm, channels, final_mask)` once for a given set of inputs. Each substitution table is a permutation of 0–255. The byte permutation contains every index from 0 through `n - 1` exactly once. Both masks contain `n` bytes.
2. Allocate separate scratch and output buffers of `n` bytes each. Supply another `n`-byte mask for chaining.
3. Use the same plan and chaining mask for the corresponding decryption.

```blood
let plan = prepare(a[..], b[..], perm[..], channels[..], final_mask[..])
encrypt(plan, plain[..], mask[..], mut scratch[..], mut cipher[..])
decrypt(plan, cipher[..], mask[..], mut scratch[..], mut recovered[..])
```

The plan combines the byte permutation and two substitution passes into one lookup per output position. Each substitution pass preserves the block number so positions remain unique beyond 256 × 256. The [frame test](frame.blood) checks exact recovery at all three benchmark sizes and compares the first 12 ciphertext bytes at 256 × 256 with an independently computed result.
