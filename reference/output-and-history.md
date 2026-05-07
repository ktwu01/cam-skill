# CAM Output and History Files

CAM writes its diagnostic output to **history files** (often called
"history tapes" for legacy reasons). The history infrastructure is
configurable enough to be confusing the first time. This page covers:
the tape model, the namelist controls, the CAM7 instantaneous-vs-averaged
split, how to add a new variable to a tape, intensive observation period
(IOP) outputs, and CMIP-style packaging.

---

## The tape model

CAM supports up to **ten parallel history streams** per case, indexed
`h0` through `h9`. Each tape is a separate NetCDF file series with its
own:

- field list (`finclX` / `fexclX`)
- output frequency (`nhtfrq(X)`)
- samples per file (`mfilt(X)`)
- precision (`ndens(X)`: 1 = double, 2 = single)
- averaging flag (`avgflag_pertape(X)`: A = average, I = instantaneous, M = min, X = max, L = local time)

File naming, for case `CASE`, year `YYYY`, month `MM`, day `DD`, second `SSSSS`:

```
CASE.cam.h0.YYYY-MM.nc          ← monthly average (CAM6 default)
CASE.cam.h1.YYYY-MM-DD.nc       ← daily
CASE.cam.h2.YYYY-MM-DD-SSSSS.nc ← hourly or sub-hourly
CASE.cam.h3.YYYY-MM-DD-SSSSS.nc
...
```

In **CAM7**, each tape splits into two physical files because of timestamp
semantics:

```
CASE.cam.h0a.YYYY-MM.nc    ← 'a' = averaged fields (timestamped at interval midpoint)
CASE.cam.h0i.YYYY-MM.nc    ← 'i' = instantaneous fields (timestamped at interval endpoint)
```

If you mix average and instantaneous fields on the same tape in CAM7, the
infrastructure writes both files automatically. In CAM6 they go in the same
file with timestamp `interval midpoint`.

---

## The default h0 tape

Out of the box, CAM6 / CAM7 write a monthly-mean h0 tape with roughly 100
default fields. The complete list lives in `bld/namelist_defaults_cam.xml`,
keyed by the active physics package. Common ones:

| Field | Meaning | Units |
|-------|---------|-------|
| `T` | Temperature | K |
| `Q` | Specific humidity | kg/kg |
| `U`, `V` | Zonal, meridional wind | m/s |
| `OMEGA` | Vertical pressure velocity | Pa/s |
| `PS` | Surface pressure | Pa |
| `PSL` | Sea-level pressure | Pa |
| `TS` | Surface temperature | K |
| `TREFHT` | 2-meter temperature | K |
| `QREFHT` | 2-meter specific humidity | kg/kg |
| `PRECT` | Total surface precipitation rate | m/s |
| `PRECC` | Convective precipitation | m/s |
| `PRECL` | Large-scale (stratiform) precipitation | m/s |
| `CLDLOW`, `CLDMED`, `CLDHGH`, `CLDTOT` | Cloud fraction at low / mid / high / total | fraction |
| `TGCLDLWP` | Grid-box liquid water path | kg/m^2 |
| `TGCLDIWP` | Grid-box ice water path | kg/m^2 |
| `FLNT`, `FSNT` | Net longwave / shortwave at top of model | W/m^2 |
| `FLNS`, `FSNS` | Net longwave / shortwave at surface | W/m^2 |
| `LHFLX`, `SHFLX` | Latent / sensible heat flux | W/m^2 |
| `TAUX`, `TAUY` | Surface stress | N/m^2 |
| `LWCF`, `SWCF` | Longwave / shortwave cloud forcing | W/m^2 |

Run `ncdump -h CASE.cam.h0.YYYY-MM.nc | head -200` on a finished case to see
exactly what was written.

---

## Namelist controls (in `user_nl_cam`)

The four core variables, indexed per tape (h0, h1, h2, h3, ...):

```fortran
nhtfrq = 0, -24, -1, 1
! 0      = monthly mean (h0)
! -24    = every 24 hours (h1: daily)
! -1     = every 1 hour (h2: hourly)
! 1      = every physics step (h3: very fast, only for testing)

mfilt  = 1, 30, 24, 1
! Number of time samples per output file.
! 1 sample/file -> one file per averaging window
! 30 samples/file -> 30 days/file (matches daily nhtfrq=-24)

ndens  = 2, 2, 2, 2          ! single precision (kept small)

empty_htapes = .true.        ! turn OFF defaults; only write what you ask for

fincl1 = 'T','U','V','Q','PS','PRECT','TS','FLNT','FSNT','LWCF','SWCF', \
         'TGCLDLWP','TGCLDIWP'

fincl2 = 'PRECT','PRECC','PRECL','TS','TREFHT','PSL','U10'

fincl3 = 'PRECT','U850','V850','T850','Q850','PSL'
```

To exclude a single default field without setting `empty_htapes`:

```fortran
fexcl1 = 'WSUB','UQ','VQ','UU','VV','OMEGAT','OMEGAU','UQI','VQI'
```

---

## Per-field averaging override

Each field on a tape can have its averaging flag overridden by appending
`:A` (average), `:I` (instantaneous), `:M` (minimum), `:X` (maximum), or
`:L` (local time):

```fortran
fincl1 = 'T:A','PS:A','TREFHT:X','TREFHTMN:M','PRECT:A'
```

Use cases:
- `:X` on `TREFHT` to capture daily maximum near-surface temperature
- `:I` on `TS` to capture the instantaneous value at the end of each
  output interval (for satellite overpass simulators)
- `:L` for local-time subsetting (the field is sampled only at the
  configured local hour)

---

## Adding a new field from source

If a field is not registered in CAM, no namelist switch will make it
appear. Two source-side calls register and write a field:

### 1. Register at init time (called once)

In a parameterization's init subroutine:

```fortran
use cam_history, only: addfld, horiz_only

call addfld('SOIL_RES', (/ 'lev' /), 'A', 'Pa s/m', &
            'Soil aerodynamic resistance')

call addfld('CLOUD_BASE', horiz_only, 'I', 'm', &
            'Lowest cloud base height')
```

Arguments:
1. Field name (≤ 16 characters, all caps by convention)
2. Vertical dimension (`(/ 'lev' /)`, `(/ 'ilev' /)`, or `horiz_only`)
3. Default averaging flag (`A`, `I`, `M`, `X`)
4. Units string
5. Long name for `long_name` attribute

### 2. Write at run time (called every physics step)

In the corresponding run subroutine:

```fortran
use cam_history, only: outfld

call outfld('SOIL_RES', soil_res(:ncol, :), pcols, lchnk)
call outfld('CLOUD_BASE', cloud_base(:ncol), pcols, lchnk)
```

`pcols` is the chunk dimension, `lchnk` is the chunk index. Both come from
the `physics_state` and the calling chunk loop.

After the source edit, rebuild the case (`./case.build`), then add the new
name to the desired `finclX` and resubmit.

---

## Default-on diagnostics

Some packages register a large number of diagnostic fields by default.
Examples:

- `radiation_data`: `FSDS`, `FSNS`, `FSNT`, `FLNS`, `FLNT`, ...
- `clubb_history_budget`: `CLUBB_TKE_GR`, `CLUBB_TKE_BP`, ...
- `microp_aero`: `NUMLIQ`, `NUMICE`, `NUMRAI`, ...
- `chemistry`: `O3_*`, `NOX_*`, ...

These can balloon the h0 tape size. If you do not need them, use
`fexcl1` or set `empty_htapes = .true.` and pick exactly what you want.

---

## Restart files

Restart files are written separately from history tapes:

```
CASE.cam.r.YYYY-MM-DD-SSSSS.nc       ← restart for the atmosphere
CASE.cam.rh0.YYYY-MM-DD-SSSSS.nc     ← any in-flight averaged history
CASE.cam.rs.YYYY-MM-DD-SSSSS.nc      ← namelist + run state snapshot
```

Restart frequency is controlled by `env_run.xml`:

```bash
./xmlchange REST_OPTION=nmonths,REST_N=1
```

Restarts are required for run continuation. Do not delete them between
chained submits.

---

## Initial conditions vs IOPs

Two ways to start a CAM run:

| Mode | What you supply | Compset hint |
|------|-----------------|--------------|
| **Climate / forecast** | A 3D initial state on the model grid | All `F` compsets |
| **IOP single column (SCAM)** | A column of forcing (T, Q, advection tendencies, surface fluxes) over time | `SCAM` and `SCAM6` compsets |

For SCAM (Single-Column CAM):

```fortran
iopfile = '/path/to/iopfile.nc'
single_column = .true.
scmlat = 36.6
scmlon = 262.5
```

IOP files come from observational campaigns (ARM, GoAmazon, MAGIC, etc.)
and are pre-processed into the CAM IOP format.

---

## Volume and runtime cost

Rough cost of history output at f09 (1.9° x 2.5°):

| Tape configuration | Disk per simulated year |
|--------------------|------------------------|
| Default h0 (monthly, ~100 fields) | ~2 GB |
| h0 (monthly) + h1 (daily, 20 fields) | ~10 GB |
| h0 + h1 + h2 (hourly, 10 fields) | ~80 GB |
| h0 + h1 + h2 (3-hourly, 50 fields) | ~120 GB |
| Full COSP at 3-hourly | ~250 GB |

Output I/O is rarely the model's bottleneck except at very high frequencies
or very high resolutions. PIO (Parallel I/O) handles striped writes
automatically.

---

## Debugging output that looks wrong

| Symptom | Cause | Fix |
|---------|-------|-----|
| Field is all zeros | `outfld` never called for that chunk | Check the call site is inside the chunk loop and the field is in `addfld` |
| Field is all `-1e36` | NetCDF fill value, the field was never written | Same as above; field is registered but never `outfld`-ed |
| Field sometimes missing from file | Namelist `fincl` did not include it for that tape | Add to `finclX` |
| Wrong units in file | `addfld` units string mismatch | Edit the `addfld` call and rebuild |
| Monthly file has only one timestep but value looks instantaneous | Forgot to use `:A` or `avgflag_pertape='A'` | Set per-field or per-tape flag |
| CAM7: `h0a` has all the fields, `h0i` is missing | All fields are averaged, no instantaneous requested | Normal behavior; CAM7 only writes both files when both kinds are present |

---

## Where to next

- Configure the run length and case lifecycle: `running-cesm-case.md`
- Add a chemistry diagnostic: `chemistry-waccm.md`
- Output is wrong because the model crashed: `debugging.md`
