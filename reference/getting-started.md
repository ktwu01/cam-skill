# Getting Started with CAM

This guide walks from zero to a working CAM checkout, ready to drive a CESM
case. After this, see `running-cesm-case.md` to actually launch a simulation.

---

## Step 1: Understand what "CAM" actually is

CAM is **the atmospheric component of CESM**, not a stand-alone executable.
You almost never run CAM by itself. You run it inside CESM, which couples it
to land (CLM), ocean (POP or MOM6 or a data ocean DOCN), sea ice (CICE), and
runoff (MOSART). The CIME (Common Infrastructure for Modeling the Earth)
toolchain orchestrates the case build and the run.

Two ways to obtain CAM source:

| Path | When to use | Caveat |
|------|-------------|--------|
| Clone CESM, let `Externals.cfg` pull CAM | Standard. Almost everyone. | One CAM tag pinned per CESM release |
| Clone `ESCOMP/CAM` standalone, attach CESM externals | CAM-only development | Still requires CIME at run time |

This guide covers the standard CESM path. The CAM-standalone path is
documented at https://ncar.github.io/CAM/doc/build/html/users_guide/downloading-cam.html.

---

## Step 2: Pick a release

The `ESCOMP/CAM` repository structure is unusual: the `main` branch is
essentially empty (it contains only a README and Code of Conduct). All real
CAM source lives on long-running branches:

| Branch | What it is |
|--------|------------|
| `cam_development` | Active development. Unsupported, not for science runs. |
| `cam_cesm2_2_rel` | Current CESM2.2 release line. Tagged like `cam_cesm2_2_rel_02`. |
| `cam_cesm2_1_rel` | Current CESM2.1 release line. Tagged like `cam_cesm2_1_rel_41`. |
| `cam6_3_xxx` | Tagged development snapshots between releases. |
| `zz_*` | Special-project branches. Not supported. |

For science work, **use a CESM release**, which pins a stable CAM tag. For
infrastructure development or to test a specific CAM bug fix, use
`cam_development` directly.

---

## Step 3: Clone CESM (recommended path)

```bash
# Clone the CESM release
git clone -b release-cesm2.2.2 https://github.com/ESCOMP/CESM
cd CESM

# Fetch all components (CAM, CLM, CICE, POP, MPAS-Ocean, ...)
./bin/git-fleximod update
# OR for older releases that still ship manage_externals:
./manage_externals/checkout_externals
```

After this you should see:

```
CESM/
├── components/
│   ├── cam/              ← the CAM source you cloned
│   ├── clm/              ← Community Land Model
│   ├── cice/             ← Sea Ice
│   ├── pop/              ← Parallel Ocean Program
│   ├── mosart/           ← runoff
│   └── ...
├── cime/                 ← infrastructure (create_newcase lives here)
└── Externals.cfg
```

Verify CAM was pulled:

```bash
ls components/cam/src/dynamics
# expect: eul/  fv/  fv3/  mpas/  se/  sld/  tests/  utils/
```

---

## Step 4: Clone CAM standalone (only if you must)

```bash
git clone https://github.com/ESCOMP/CAM
cd CAM

# main is empty. Pick a real branch.
git checkout cam_cesm2_2_rel_02
bin/git-fleximod update          # pulls Externals_CAM.cfg components

# Or for active development (unsupported):
git checkout cam_development
bin/git-fleximod update
```

`Externals_CAM.cfg` pulls things like:

- `atmospheric_physics` (the parameterization library being broken out as a separate ESCOMP repo)
- `chem_proc` (chemistry preprocessor)
- `MPAS` (MPAS-Atmosphere dynamical core)
- `cosp2` (satellite simulator)

Even with a standalone CAM clone, you cannot run without CIME. You must point
your case at a CIME checkout.

---

## Step 5: Install prerequisites

CAM is built and run through CIME. CIME prerequisites:

### Required

| Component | Notes |
|-----------|-------|
| Fortran compiler | gfortran ≥ 9, ifort / ifx, NVHPC, Cray. Pinned in CIME machine config. |
| C compiler | gcc, icc / icx, nvc, cc. |
| MPI | OpenMPI, MPICH, Intel MPI, Cray MPICH. CESM is heavily parallel; serial runs of any non-toy resolution are impractical. |
| netCDF + Fortran bindings | Output and input I/O. Versions ≥ 4.x. |
| Parallel netCDF (PnetCDF) | Optional but standard on HPC. |
| Python ≥ 3.7 | CIME drivers, `xmlchange`, `xmlquery`, `case.setup`, etc. |
| Perl ≥ 5.10 | `bld/build-namelist` is Perl. |
| CMake ≥ 3.18 | Build infrastructure. |

### On NCAR Derecho / Casper

Modules are pre-configured in `cime/config/cesm/machines/config_machines.xml`.
Just `module load` what is auto-set when you run on the machine. CIME picks
the Intel + Cray MPICH stack by default.

### On a personal Linux laptop

CIME ships configs for `homebrew`, generic Linux, etc. but expect to spend
a day debugging library paths. Local CESM runs are limited to small grids
(`ne3pg3`, T42 dycore, simple physics).

### On TACC, OLCF, or non-NCAR HPC

CIME has machine entries for Frontera, Stampede3, Frontier, Perlmutter, etc.
Confirm with the maintainers of your site that your machine is current in
`config_machines.xml`. Otherwise, port one yourself by copying the closest
existing entry.

---

## Step 6: Verify the CIME machine port

```bash
cd CESM/cime/scripts
./query_config --machines | head -20
# Should list your machine. If not, port it before going further.

./query_config --compsets cam
# Lists every CAM-related compset (F2000climo, FHIST, FCnudged, FWHIST, ...)

./query_config --grids | grep f09
# Lists grids with 1-degree atmosphere
```

`query_config` is your friend. It prints which compsets, grids, and machines
are valid for the current checkout.

---

## Step 7: Smoke-test with the smallest possible case

Before any science work, verify the toolchain by building a tiny adiabatic
case (no chemistry, no clouds, no land):

```bash
cd CESM/cime/scripts
./create_newcase \
  --case ~/cases/cam_smoke \
  --compset QPC6 \
  --res T42_T42_mg17 \
  --machine $YOUR_MACHINE
cd ~/cases/cam_smoke
./case.setup
./xmlchange STOP_OPTION=ndays,STOP_N=1
./case.build
./case.submit
```

If this fails, the failure is in the toolchain (machine port, libraries, batch
system), not in your science. Fix it before proceeding.

`QPC6` is the "QuickStart Physics CAM6" compset: aquaplanet ocean, simplified
configuration, and runs in minutes on a single node.

---

## Common install pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `components/cam/` empty after clone | Forgot `git-fleximod update` (or `checkout_externals`) | Run the externals tool from the CESM root |
| `bin/git-fleximod: command not found` | You cloned CAM standalone, not CESM, and your CAM tag predates git-fleximod | Use `manage_externals/checkout_externals` instead |
| `ERROR: machine X not found` | Machine not registered in `config_machines.xml` | Either port the machine yourself or pick an existing one |
| `cmake: command not found` | CMake not in `$PATH` | `module load cmake` or install it |
| Build hangs at link step | Wrong netCDF Fortran library version | Verify `nf-config --version` matches what CESM expects (≥ 4.4) |
| `Externals.cfg` pull fails on a private external | One of the linked repos is access-restricted or moved | Check the externals output, contact maintainer |

---

## Where to next

- Run a real CAM case end-to-end: `running-cesm-case.md`
- Understand the source tree before editing: `architecture.md`
- Pick your physics suite: `physics-packages.md`
