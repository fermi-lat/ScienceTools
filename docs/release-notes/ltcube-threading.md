# gtltcube: multithreaded livetime cubes

Release notes for the `ltcube-threading` changes (Likelihood, map_tools,
healpix, fermitools-fhelp). Previous release: Fermitools 2.5.3.

## What's new

- **`gtltcube` can use several CPU cores.** A new hidden parameter,
  `nthreads`, sets how many threads compute the livetime cube:

  | `nthreads` | Threads used |
  |---|---|
  | 1 (default) | One thread, as in earlier versions. `OMP_NUM_THREADS` is ignored. |
  | 0 | `OMP_NUM_THREADS` if it is set, otherwise every logical CPU |
  | *n* > 1 | *n* threads |

  Hidden parameters are set on the command line, for example:

  ```
  gtltcube evfile=events.fits scfile=spacecraft.fits outfile=ltcube.fits \
           dcostheta=0.025 binsz=1 nthreads=0
  ```

- **`gtltcube` is faster even with the default single thread**: the
  cube is filled 1.25–3.5× faster than before. The gain is largest
  with `phibins > 0` or 0.5° pixels, and smallest for 1° pixels without
  phi binning.

## Results don't change

- The livetime cube is **bit-for-bit identical for every value of
  `nthreads`**.
- The cubes are identical to those made by Fermitools 2.5.3 on the same
  computer, in every configuration checked, on Linux (x86-64) and macOS
  (Apple silicon).
- As before, cubes made on different platforms can differ in a few bins.
  This doesn't depend on `nthreads` (known issue map_tools-20 in
  `docs/architecture/known-issues.md`).
- Memory use doesn't grow with the number of threads.

## How many threads to use

- **On your own computer, use `nthreads=0`** (every logical CPU,
  counting performance and efficiency cores and hyperthreads). It was
  the fastest setting, or close to it, on every machine where it was
  tried.
- **On a shared machine** (a batch node, a group server), ask for no
  more threads than the cores you have been given.

Measured speed-ups of the cube filling, which is most of `gtltcube`'s
run time:

| Machine | Threads | Over one thread | Over Fermitools 2.5.3 |
|---|---|---|---|
| Apple M4 Pro laptop, 8P+4E cores | 12 | 8.6–8.9× | 12–29× |
| AMD Ryzen 7 3700X desktop, 8 cores + hyperthreads | 16 | 9.5–10.8× | 12–21× |
| Intel i7-11800H laptop, 8 cores | 8 | 4.8–5.9× | 6–14× |
| Intel i7-10750H laptop, 6 cores + hyperthreads | 12 | 5.0–5.4× | 8–15× |
| Intel Core Ultra 7 165U laptop, 12 cores, 15 W | 12 | 3.5–3.9× | 10–12× |

For example, on the Ryzen desktop a one-week cube with 1° pixels and
`phibins=10` takes 41 s with one thread and 5.3 s with 16.

Low-power laptops can't run every core at full speed, so they gain
less than their core count suggests. The ranges cover different pixel
sizes and phi binnings.
