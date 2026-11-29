# Results

- fork: python/49a344e67cd81fdf5bd1
- version: 3.16.0a2+dev
- config: JIT
- commit hash: [49a344e](https://github.com/python/cpython/commit/49a344e)
- commit date: 2026-11-27T20:15:53-08:00
- commit merge base: [806f101dcfb0721507c87a24d10de742ef19037f](https://github.com/python/cpython/commit/806f101dcfb0721507c87a24d10de742ef19037f)
- ref: 49a344e67cd81fdf5bd1

## linux aarch64 (blueberry)

- [GitHub Action run](https://github.com/savannahostrowski/pyperf_bench/actions/runs/46170401592)
- cpu model: missing
- platform: Linux-6.12.115+rpt-rpi-2712-aarch64-with-glibc2.36
- [raw results](bm-20261127-blueberry-aarch64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e.json)

### vs. base

- Geometric mean: 1.025x faster (HPT: reliability of 92.93%, 1.00x faster at 99th %ile)
- Memory usage: 1.08x
- [🧠memory plot](bm-20261127-blueberry-aarch64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e-vs-base-mem.svg)
- [📄table](bm-20261127-blueberry-aarch64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e-vs-base.md)
- [📈time plot](bm-20261127-blueberry-aarch64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e-vs-base.svg)

## linux x86_64 (ripley)

- [GitHub Action run](https://github.com/savannahostrowski/pyperf_bench/actions/runs/46170401592)
- cpu model: Intel(R) Core(TM) i5-8400 CPU @ 2.80GHz
- platform: Linux-6.8.0-149-generic-x86_64-with-glibc2.39
- [raw results](bm-20261127-ripley-x86_64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e.json)

### vs. base

- Geometric mean: 1.089x faster (HPT: reliability of 100.00%, 1.03x faster at 99th %ile)
- Memory usage: 1.03x
- [🧠memory plot](bm-20261127-ripley-x86_64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e-vs-base-mem.svg)
- [📄table](bm-20261127-ripley-x86_64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e-vs-base.md)
- [📈time plot](bm-20261127-ripley-x86_64-python-49a344e67cd81fdf5bd1-3.16.0a2%2Bdev-49a344e-vs-base.svg)

