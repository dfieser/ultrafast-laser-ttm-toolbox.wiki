# Results and Outputs

Every solver returns a results struct and writes a plain-text report. This page explains both.

## The shared result contract

The main solver entry points expose a minimal shared contract, so scripts and automated tools can treat them uniformly. The machine-readable companion is `docs/RESULT_CONTRACT_SCHEMA.json` in the repository.

| Field | Type | Meaning |
| --- | --- | --- |
| `solver` | char | human-readable solver label, e.g. `'SurfacePoint'` |
| `solverId` | char | stable machine-friendly identifier, e.g. `'surface_point'` |
| `contractVersion` | char | contract version, currently `'v1'` |
| `material` | char | active material preset or mode |
| `outputFile` | char | path of the primary text report |
| `outputDir` | char | output folder path |
| `inputConfig` | struct | the config struct the solver was invoked with |

Where physically meaningful, solvers also return `nPulses` and `wallTime_s`.

A quick sanity check after any run:

```matlab
assert(isfield(results, 'solverId'))
assert(exist(results.outputFile, 'file') == 2)
```

## Per-solver result fields

Beyond the contract, each solver returns its own physics payload. The complete lists are in [[Solver Reference]]; the highlights:

- **Surface point:** full surface temperature histories (`time_s`, `Te_C`, `Tl_C`) and per-pulse accumulation arrays (`TeqVals_C`, `TresidVals_C`), plus `projectedSteadyState_C` from a fitted baseline envelope.
- **Depth profile:** per-pulse peak, equilibrated, residual, and base temperatures, plus per-pulse inversion metrics.
- **Radial profile:** `rGrid_um` and `finalRadialProfile_C` for the final residual profile.
- **Single pulse:** peak and final temperatures plus `invDetected` and `maxInv_C`.
- **Inversion quantifier:** inversion statistics across pulses (mean, max, slope per pulse, correlation with base temperature).
- **Scanning beam:** `Tpeak_map`, `Tsurf`, `xGrid`, `yGrid`, and a `.mat` snapshot path in `matPath`.

## Temperature conventions

- Field names ending `_C` are degrees Celsius; `_K` are kelvin. Inversion magnitudes (`invMax*_K`) are temperature differences in kelvin.
- Three recurring per-pulse temperatures describe accumulation:
  - `TePeak`: peak electron temperature during a pulse
  - `Teq`: the common temperature right after electron-lattice equilibration
  - `Tresid`: the surface temperature after inter-pulse diffusion, the starting point of the next pulse

## Text reports

Each run writes a summary report into its output folder. File names encode the run parameters, for example:

```text
TTM_5_MHz_500_fs_10_W_100_um_50p_gaussian.txt
```

that is, repetition rate, pulse width, average power, spot radius, pulse count, and pulse profile. The report repeats the console summary: material properties, fluence bookkeeping, grid settings, peak temperatures, and the projected steady state.

## Figures

With `makePlots = true` (the default), solvers open diagnostic figures. Set `saveFigures = true` to also write them into the output folder as image files. For scripted or batch runs, `makePlots = false` keeps runs headless.

## The outputs folder

All generated artifacts land under `outputs/` at the repository root, in a per-run subfolder you can override with `cfg.outputDir`. The folder is tracked only as a placeholder; its contents stay out of version control by design. Treat everything inside as reproducible and disposable.
