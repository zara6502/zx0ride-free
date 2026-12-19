[Русская версия](README.ru.md)

# zx0ride

**zx0ride** is a compression-only command-line tool for two independent formats: forward [**ZX0 v2**](https://github.com/einar-saukas/ZX0) , [**ZX02**](https://github.com/dmsc/zx02) and [**QP**](https://github.com/spectreob/quick-packer).

## Formats and levels

| Format | Level | Search depth / maximum offset | Default |
|---|---|---:|---|
| ZX0 | fast | 140 | |
| ZX0 | balanced | 280 | yes |
| ZX0 | slow | 2,240 | |
| ZX0 | qp | Quick Packer; 1вЂ“65,280 input bytes; single-threaded | |
| ZX02 | fast | 1,024 | yes |
| ZX02 | slow | 2,176 | |

ZX0 keeps its original multithreaded match search. ZX02 uses its separate speed-first encoder and runs single-threaded.

## Usage

ZX0 is the default format; its default level remains balanced:

~~~bash
zx0ride picture.bin
zx0ride --method zx0 --level fast picture.bin
zx0ride --method zx0 --level slow --threads auto picture.bin
~~~

ZX02 defaults to its fast profile:

~~~bash
zx0ride --method zx02 picture.bin
zx0ride --method zx02 --level slow picture.bin
~~~

Use `--output FILE` for an explicit destination and `--force` to replace an existing file. Compression appends `.zx0` or `.zx02` by default. ZX0 alone accepts `--threads auto`, `--threads all`, or a count from 1 to 64.

## Benchmarks

- [ZX0 benchmark results](benchmarks-zx0.md)
- [ZX02 benchmark results](benchmarks-zx02.md)


Input files must be non-empty and no larger than `INT32_MAX` bytes.
