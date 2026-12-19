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

Directory examples:

~~~bash
./build/zx0ride assets
./build/zx0ride --method zx02 --output packed assets
~~~

For a file input, `--output PATH` selects the output file. For a directory input, it selects the output root directory. Without an explicit output, a directory named `INPUT.zx0` or `INPUT.zx02` is created. Each regular file is compressed separately, its relative directory structure is preserved, and `.zx0` or `.zx02` is appended to its filename. Empty directories are preserved; symbolic links are skipped. This is not an archive/container format. `--force` replaces existing output files. `-q` / `--quiet` suppresses successful compression messages, skip notices, and the directory summary; errors are still written to standard error. ZX0 `fast`, `balanced`, and `slow` accept `--threads auto`, `--threads all`, or a count from 1 to 64. The `qp` profile emits a standard ZX0 v2 stream, does not accept `--threads`, and always runs single-threaded. QP input is checked against its 65,280-byte limit before the input buffer is allocated. Larger files are rejected with an error; they are never truncated.

When compressing a directory, files are processed independently. Existing output files are skipped by default; use `--force` to replace them. An individual failure is reported and does not stop the remaining files. The process returns a non-zero exit code if any file fails. Input files must be non-empty and no larger than `INT32_MAX` bytes for the regular profiles. The QP profile has the stricter 65,280-byte maximum.

## Incremental directory compression

Incremental caching is optional and is enabled with `--incremental`:

~~~bash
./build/zx0ride --incremental assets
./build/zx0ride --incremental --force assets
./build/zx0ride --incremental --cache-file D:/cache/assets.zx0cache --output packed assets
~~~

By default, the cache is stored as `.zx0ride-cache` in the output directory. Use `--cache-file PATH` to store it elsewhere; this option requires `--incremental`. Incremental mode is available only for directory input.

The cache stores SHA-256 hashes of both source files and compressed outputs, along with the relative file path and compression configuration. A file is skipped only when its source hash, output hash, and cache configuration all match. Changed sources, missing or modified outputs, and changes to the zx0ride version, method, level, or thread setting cause recompression.

A valid cache hit is skipped even when `--force` is specified. `--force` still replaces existing output files that are not tracked by the cache. When a previously tracked file needs recompression, its old output is replaced automatically. Entries for removed source files are removed from the cache, but their compressed outputs are left untouched.

The cache is written to a temporary file and then atomically replaced. Without `--incremental`, directory processing behaves as before and no cache is read or written.

During incremental processing, `Cache hit` messages are printed as files are checked. Successfully recompressed files are collected and shown together in a final `Compressed:` section immediately before the summary, so they remain easy to identify. Use `--quiet-cache` to suppress only cache-hit messages while keeping the recompression list and final statistics. `-q` / `--quiet` still suppresses all non-error output.

## Benchmarks

- [ZX0 benchmark results](benchmarks-zx0.md)
- [ZX02 benchmark results](benchmarks-zx02.md)


Input files must be non-empty and no larger than `INT32_MAX` bytes.
