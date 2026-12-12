[Русская версия](benchmarks-zx02.ru.md)

# ZX02 Benchmarks

- **Output** is the sum of compressed file sizes, in bytes.
- **Reduction** is the percentage removed from the original input size. Higher is better.
- **Encode rate** is the reported aggregate encoding speed in MiB/s.
- **Boost** is the encoding-speed multiple relative to ZX02 Original, calculated from the rounded rates shown in the tables.

The comparison covers four encoder profiles:

| Encoder | Profile |
|---|---|
| ZX02 Original | Full original search; maximum offset 32,640 bytes |
| ZX02 Original Quick | Original quick profile; maximum offset 2,176 bytes |
| ZX02 Zara Fast | Zara profile; search depth D1024 |
| ZX02 Zara Slow | Zara profile; search depth D2176 |

## Retro corpus

30 files; 756,768 input bytes.

| Encoder | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX02 Original | 323,656 | 57.232% | 0.003 | x1.0 |
| ZX02 Original Quick | 340,883 | 54.955% | 0.033 | x11.0 |
| ZX02 Zara Fast (D1024) | 354,150 | 53.202% | 0.135 | x45.0 |
| ZX02 Zara Slow (D2176) | 340,859 | 54.959% | 0.065 | x21.7 |

## Music corpus

21 files; 1,007,902 input bytes.

| Encoder | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX02 Original | 493,669 | 51.020% | 0.003 | x1.0 |
| ZX02 Original Quick | 520,071 | 48.401% | 0.033 | x11.0 |
| ZX02 Zara Fast (D1024) | 530,427 | 47.373% | 0.145 | x48.3 |
| ZX02 Zara Slow (D2176) | 520,056 | 48.402% | 0.069 | x23.0 |

## ZX-SCR corpus

29 files; 686,343 input bytes.

| Encoder | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX02 Original | 205,689 | 70.031% | 0.004 | x1.0 |
| ZX02 Original Quick | 208,802 | 69.578% | 0.035 | x8.8 |
| ZX02 Zara Fast (D1024) | 211,896 | 69.127% | 0.120 | x30.0 |
| ZX02 Zara Slow (D2176) | 208,796 | 69.578% | 0.058 | x14.5 |

## Calgary corpus

18 files; 3,251,493 input bytes.

| Encoder | Output (bytes) | Reduction | Encode rate (MiB/s) | Boost |
|---|---:|---:|---:|---:|
| ZX02 Original | 1,143,936 | 64.818% | 0.002 | x1.0 |
| ZX02 Original Quick | 1,344,669 | 58.645% | 0.028 | x14.0 |
| ZX02 Zara Fast (D1024) | 1,462,495 | 55.021% | 0.143 | x71.5 |
| ZX02 Zara Slow (D2176) | 1,344,599 | 58.647% | 0.067 | x33.5 |

