# CAM Architecture

The map you need before you edit anything in CAM. Covers the source tree,
the dynamical core (dycore) options, the physics package layer, the
infrastructure shared across both, and how a single physics timestep flows
through the model.

---

## Top-level source layout

```
CAM/
├── bin/
│   └── git-fleximod                       ← external dependency manager
├── bld/
│   ├── build-namelist                     ← perl namelist generator
│   ├── configure                          ← legacy build configurator
│   └── namelist_files/
│       ├── namelist_definition.xml        ← every namelist variable defined here
│       └── namelist_defaults_cam.xml      ← per-compset defaults
├── cime_config/                           ← CIME glue (compset and pe layouts)
├── doc/
│   └── ChangeLog                          ← MUST update on every PR
├── Externals_CAM.cfg                      ← pins atmospheric_physics, MPAS, chem_proc, cosp2
├── src/
│   ├── advection/                         ← passive tracer transport interfaces
│   ├── chemistry/                         ← gas-phase + aerosol chemistry
│   ├── control/                           ← top-level driver, time control, restart
│   ├── cpl/                               ← coupler interface (atm_comp_mct or NUOPC cap)
│   ├── dynamics/                          ← dycores (separate subdir per dycore)
│   │   ├── eul/   ← Eulerian spectral (legacy)
│   │   ├── fv/    ← Finite Volume (lat-lon)
│   │   ├── fv3/   ← GFDL FV3 (cubed sphere)
│   │   ├── mpas/  ← MPAS-Atmosphere (Voronoi)
│   │   ├── se/    ← Spectral Element (cubed sphere; CAM7 default)
│   │   └── sld/   ← Semi-Lagrangian (legacy)
│   ├── infrastructure/                    ← physics_buffer, cam_history, cam_pio, abortutils
│   ├── physics/
│   │   ├── cam/                           ← shared physics: physpkg, tphysbc, diagnostics
│   │   ├── cam7/                          ← CAM7-specific overrides
│   │   ├── clubb/                         ← CLUBB unified turb / shallow conv / cloud macro
│   │   ├── cam_dev/                       ← in-development physics
│   │   ├── carma/                         ← sectional aerosol / cloud
│   │   ├── rrtmg/                         ← RRTMG longwave + shortwave radiation
│   │   ├── rrtmgp/                        ← RRTMGP next-gen radiation (k-distribution)
│   │   └── waccm/                         ← WACCM gravity wave drag, QBO, photolysis lookup
│   └── utils/                             ← string utils, units, file utils
├── test/                                  ← CIME tests + unit tests (pFUnit)
└── tools/                                 ← interpolation, regridding, IC generators
```

If you only remember one thing: **physics, dynamics, and infrastructure are
separate top-level subdirectories under `src/`**. Edits to a parameterization
almost always live under `src/physics/`. Edits to the equations of motion
live under `src/dynamics/<dycore>/`. Things shared by both (history, PIO,
the physics buffer, the time manager) live under `src/infrastructure/`.

---

## Dynamical cores

CAM is one of the few global models that supports multiple dycores under a
single physics layer. Pick by `--res` and (sometimes) compset.

| Dycore | Mesh | When | Status in CAM6 / CAM7 |
|--------|------|------|------------------------|
| **FV** | Lat-lon, finite volume | Standard CAM5 / CAM6 production | CAM6 yes, **CAM7 no** |
| **SE** | Cubed sphere, spectral element (HOMME-based) | Production scaling on > 5k cores; AMIE / nudged runs | CAM6 yes, **CAM7 default** |
| **SE-CSLAM** | SE + Conservative Semi-Lagrangian transport for tracers | Many tracers (chemistry, aerosols) | CAM6 + CAM7 |
| **MPAS** | Unstructured Voronoi, optional regional refinement | Variable resolution, regional studies | CAM6 + CAM7 |
| **FV3** | GFDL cubed sphere, finite volume | Experimental; UFS bridge | CAM6 + CAM7 |
| **EUL / SLD** | Spectral Eulerian / semi-Lagrangian | Legacy; T42, T85 | Maintained but not for science |

The dycore is selected jointly by:
- The atmospheric grid in the resolution name (e.g. `f09` = 0.9-degree FV,
  `ne30pg3` = SE cubed-sphere ne30 with `pg3` physics grid, `mpasa120` = MPAS
  120-km Voronoi)
- The build chooses the source under `src/dynamics/<core>/` accordingly.

---

## The physics layer

Every dycore calls into the same physics interface. Per timestep, after the
dycore has advanced state (T, U, V, Q, tracers) on its native mesh, state is
remapped to the **physics column grid** (the `pcols`-by-`pver` chunked layout,
where `pcols` is the chunk size and `pver` is the number of vertical levels).
The shared physics driver, `physpkg.F90`, then calls a sequence of
parameterizations on each chunk:

```
physpkg / phys_run1 / phys_run2     (driver, in src/physics/cam/)
├── tphysbc       ← "before coupling" physics
│   ├── radiation (RRTMG or RRTMGP)
│   ├── deep convection (Zhang-McFarlane, ZM)
│   ├── shallow convection / turbulence / cloud macrophysics (CLUBB)
│   ├── stratiform microphysics (MG2 or MG3)
│   ├── aerosol microphysics (MAM4) and chemistry
│   ├── gravity wave drag (orographic + non-orographic)
│   └── dry deposition
├── (coupling exchange with land, ocean, ice via cpl)
└── tphysac       ← "after coupling" physics
    ├── surface flux coupling
    ├── PBL diagnostics
    └── output (cam_history)
```

The exact ordering and which packages are called depend on:
- `cam_physpkg` namelist option (e.g. `cam6`, `cam7`, `held_suarez`,
  `kessler`, `adiabatic`)
- `cam_chempkg` (chemistry choice, set by compset)
- The "use_..." switches per package

See `physics-packages.md` for what each parameterization actually does and
how to switch between them.

---

## The physics buffer

`physics_buffer` (in `src/infrastructure/physics_buffer.F90`) is CAM's shared
memory pool for fields that need to live longer than a single subroutine
call but are not part of the formal model state. Examples: cloud fraction
from the previous step, surface roughness, aerosol number concentrations
between aerosol microphysics and radiation.

Pattern:
1. Field name + dimensions registered via `pbuf_add_field` during init.
2. Physics packages get / set buffer slices via `pbuf_get_field`.
3. The buffer persists across timesteps; it is written to and read from
   restart files automatically.

If you add a new parameterization that needs to share data with another, this
is where you put it, not in a module global.

---

## The history infrastructure

`src/infrastructure/cam_history.F90` is the IO subsystem for output. It
defines the `outfld` and `addfld` interfaces:

- `addfld('FOO', dims, avgflag, units, longname)`: registers a field at
  initialization time. Required before the field can ever be written.
- `outfld('FOO', data, length, lchnk)`: writes a chunk of `data` to the
  field `FOO` at runtime. Called inside physics, on the chunked physics grid.

The accumulated tape data is flushed to NetCDF at the namelist-controlled
frequency. See `output-and-history.md` for the full namelist surface.

---

## State, tracers, and the physics state object

The atmospheric state passed between dynamics and physics is the
`physics_state_t` derived type (in `src/physics/cam/physics_types.F90`):

```fortran
type physics_state
  integer  :: ncol                 ! number of active columns in this chunk
  real(r8) :: lat(pcols)           ! column latitudes (radians)
  real(r8) :: lon(pcols)           ! column longitudes
  real(r8) :: ps(pcols)            ! surface pressure
  real(r8) :: t(pcols, pver)       ! temperature
  real(r8) :: u(pcols, pver)       ! zonal wind
  real(r8) :: v(pcols, pver)       ! meridional wind
  real(r8) :: omega(pcols, pver)   ! vertical pressure velocity
  real(r8) :: q(pcols, pver, pcnst)! tracers (water vapor + all advected scalars)
  real(r8) :: pmid(pcols, pver)    ! mid-layer pressure
  real(r8) :: pint(pcols, pver+1)  ! interface pressure
  real(r8) :: pdel(pcols, pver)    ! layer pressure thickness
  real(r8) :: zm(pcols, pver)      ! mid-layer height
  ! ...
end type
```

`pcnst` (number of constituents / tracers) is set by the chemistry choice.
For a no-chem CAM6 run with MAM4 aerosols, `pcnst` is around 30. For a
WACCM-TSMLT1 run, `pcnst` is over 200.

Adding a tracer means: register it via `cnst_add` at init, declare it
advected by the dycore, optionally hook microphysics or chemistry to it, and
allocate restart and history support.

---

## Vertical grid

CAM uses a hybrid sigma-pressure grid. Standard configurations:

| Configuration | Levels | Top |
|---------------|--------|-----|
| CAM6 standard | 32 | ~3 hPa (~40 km) |
| CAM7-LT (low-top) | 58 | ~40 km |
| CAM7-MT (medium-top) | 93 | ~80 km |
| WACCM6 | 70 | ~140 km (~6e-6 hPa) |
| WACCM-X | 130 | ~500-700 km |

Hybrid coefficients live in the IC files and `bnd_topo` topography file.
Switching vertical grids is not a flip of a namelist switch: it requires
matched IC and topography datasets.

---

## Compsets, briefly

A **compset** (component set) is the named recipe of which model components
are active and which "data" or "stub" components stand in for the rest.
CAM-relevant compsets all start with `F` (forced atmosphere over data ocean):

| Compset | Meaning |
|---------|---------|
| `F2000climo` | Year-2000 climatology, CAM6, prescribed SST, active land |
| `FHIST` | Historical (1850-2014), CAM6, prescribed observed SST |
| `FCHIST` | Historical CAM-Chem (chemistry on) |
| `FCnudged` | CAM-Chem nudged to MERRA2 reanalysis |
| `FWHIST` | Historical WACCM6 (high-top + chemistry) |
| `FW2000climo` | Year-2000 WACCM6 |
| `FX2000` | WACCM-X year-2000 |
| `QPC6` | Aquaplanet, simplified physics, fast smoke test |

The full list expands compset aliases into long names like
`HIST_CAM60_CLM50%BGC-CROP_CICE%PRES_DOCN%DOM_MOSART_CISM2%NOEVOLVE_SWAV`.

See `running-cesm-case.md` for choosing a compset, `physics-packages.md` and
`chemistry-waccm.md` for what each implies physics-wise.

---

## Where to next

- Walk through the workflow: `running-cesm-case.md`
- Understand each parameterization: `physics-packages.md`
- Configure the chemistry / high-top variants: `chemistry-waccm.md`
