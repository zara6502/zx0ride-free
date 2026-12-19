[Русская версия](benchmarks-zx0.ru.md)

# Benchmarks

- **Output** is the sum of compressed file sizes, in bytes.
- **Reduction** is the percentage removed from the original input size. Higher is better.
- **Encode rate** is the reported aggregate encoding speed in MiB/s.

## Calgary corpus

18 files; 3,251,493 input bytes.

| Encoder / preset | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX0 Original 2.2 | 1,142,223 | 64.871% | 0.001 | x1.0 |
| ZX0 Quick 2.2 (-q) | 1,343,059 | 58.694% | 0.027 | x27.0 |
| zx0ride **slow** (D2240, 1 thread) | 1,170,273 | 64.008% | 0.523 | x523.0 |
| zx0ride **balanced** (D280, 1 thread) | 1,171,838 | 63.960% | 1.312 | x1312.0 |
| zx0ride **fast** (D140, 1 thread) | 1,174,018 | 63.893% | 1.541 | x1541.0 |

## Retro corpus

30 files; 756,768 input bytes.

| Encoder / preset | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX0 Original 2.2 | 323,460 | 57.258% | 0.002 | x1.0 |
| ZX0 Quick 2.2 (-q) | 340,741 | 54.974% | 0.032 | x16.0 |
| zx0ride **slow** (D2240, 1 thread) | 332,699 | 56.037% | 0.424 | x212.0 |
| zx0ride **balanced** (D280, 1 thread) | 333,236 | 55.966% | 1.275 | x637.5 |
| zx0ride **fast** (D140, 1 thread) | 333,746 | 55.899% | 1.625 | x812.5 |

## ZX-SCR corpus

29 files; 686,343 input bytes.

| Encoder / preset | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX0 Original 2.2 | 205,490 | 70.060% | 0.003 | x1.0 |
| ZX0 Quick 2.2 (-q) | 208,607 | 69.606% | 0.037 | x12.3 |
| zx0ride **slow** (D2240, 1 thread) | 213,104 | 68.951% | 0.260 | x86.7 |
| zx0ride **balanced** (D280, 1 thread) | 213,859 | 68.841% | 0.907 | x302.3 |
| zx0ride **fast** (D140, 1 thread) | 214,598 | 68.733% | 1.250 | x416.7 |

## Music corpus

21 files; 1,007,902 input bytes.

| Encoder / preset | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX0 Original 2.2 | 492,462 | 51.140% | 0.002 | x1.0 |
| ZX0 Quick 2.2 (-q) | 519,376 | 48.470% | 0.029 | x14.5 |
| zx0ride **slow** (D2240, 1 thread) | 509,098 | 49.489% | 0.522 | x261.0 |
| zx0ride **balanced** (D280, 1 thread) | 509,344 | 49.465% | 1.533 | x766.5 |
| zx0ride **fast** (D140, 1 thread) | 509,525 | 49.447% | 1.884 | x942.0 |

## Mixed retro corpus (64K)

78 files; 2,179,494 input bytes. Due to the Quick Packer profile's **65,280-byte per-file input limit**, this was assembled as a mixed retro corpus of small files rather than using the unrestricted Retro corpus. All files fit within the limit, and every encoder validated all 78 files.

| Encoder / profile | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX0 Original Quick 2.2 (-q) | 969,280 | 55.527% | 0.032 | x1.0 |
| zx0ride **qp** (Quick Packer; single-threaded) | 973,969 | 55.312% | 14.023 | x438.2 |
| ZX0 Zara HASH3 D140 + cross-class and existing-offset Last reuse | 962,617 | 55.833% | 1.544 | x48.3 |

**Boost** is the encode-rate multiple relative to ZX0 Original 2.2 (`Encode rate / original Encode rate`). It is calculated from the rounded rates displayed in the tables.
