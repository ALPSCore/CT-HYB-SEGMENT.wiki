Parameters have been changed and is slightly different from the original code documented in `Documentation/hybdoc.tex`.

- Parameters are now grouped in sections, e.g. `cthyb.DELTA` corresponds to parameter `DELTA` under section `[cthyb]`. See [this page](https://github.com/ALPSCore/CT-HYB-SEGMENT/wiki/Example:-vertex-function) for an example of parameter file.
- `N_ORBITALS` changed to `FLAVORS`
- `MU` now defined as shifted at half filling
- `N_TAU` changed to `N`
- `N_MATSUBARA` changed to `NMATSUBARA`
- `MEASURE_freq` is turned on by default now.
- `N_w2` is now defined as one half of the value of previous definition. (Correspond to a range of `-N_w2 ... N_w2-1`)
