# Running a CAM Case in CESM

End-to-end recipe: from a fresh CESM checkout to a completed simulation with
output on disk. CAM is run via the **CIME case workflow**: a four-step
sequence (`create_newcase` → `case.setup` → `case.build` → `case.submit`)
where each step writes XML state into a case directory you then iterate on
with `xmlchange`.

---

## The case directory model

Every CAM run lives in two places:

| Path | What it holds | Lifetime |
|------|---------------|----------|
| **`$CASEROOT`** | XML config, namelists, batch scripts, logs of the case lifecycle | Permanent (you keep this) |
| **`$RUNDIR`** | Compiled executable, model output, restart files, atm.log, cesm.log | Scratch (purged regularly on HPC) |

`$CASEROOT` is what you pass to `--case` on `create_newcase`. `$RUNDIR` is
auto-derived from `$CIME_OUTPUT_ROOT/$CASE/run` and is reported by
`./xmlquery RUNDIR`.

**Never edit files in `$RUNDIR` directly.** They are regenerated. Make all
changes in `$CASEROOT` and re-run `case.setup` if needed.

---

## Step 1: create_newcase

```bash
cd $CESMROOT/cime/scripts
./create_newcase \
  --case $CASEROOT \
  --compset COMPSET \
  --res GRID \
  --machine MACHINE \
  [--project PROJECT] \
  [--run-unsupported] \
  [--user-mods-dir DIR]
```

Required arguments:

| Flag | Meaning |
|------|---------|
| `--case` | Path to the case directory to create. Either absolute or relative. |
| `--compset` | Component set (e.g. `F2000climo`, `FHIST`, `FWHIST`). See `query_config --compsets` for the full list. |
| `--res` | Resolution string. Atm grid first. E.g. `f09_f09_mg17` (1-degree FV CAM, 1-degree CLM, gx1v7 ocean), `ne30pg3_ne30pg3_mt232` (1-degree SE for CAM7). |

Optional but commonly required:

| Flag | When |
|------|------|
| `--machine` | Required if `$CIME_MACHINE` is not set. NCAR Derecho: `--machine derecho`. |
| `--project` | NCAR HPC requires a project (account) code. |
| `--run-unsupported` | Required for combos CIME flags as untested. |
| `--user-mods-dir` | Apply a pre-packaged user modifications directory. |

**Concrete example** (1-month CAM6 historical, NCAR Derecho):

```bash
./create_newcase \
  --case /glade/derecho/scratch/$USER/cases/F2000climo.f09.test \
  --compset F2000climo \
  --res f09_f09_mg17 \
  --machine derecho --project P12345678
```

`create_newcase` writes:

```
$CASEROOT/
├── env_case.xml          ← compset, grid, components (frozen after this point)
├── env_mach_pes.xml      ← processor layout (edit BEFORE case.setup)
├── env_mach_specific.xml ← machine-specific modules and env vars
├── env_build.xml         ← debug, threading, build-time options
├── env_run.xml           ← STOP_OPTION, STOP_N, REST_OPTION, archiving
├── env_batch.xml         ← queue, walltime, project
├── env_workflow.xml      ← case.run / case.st_archive job dependencies
├── case.setup            ← scripts called next
├── case.build
├── case.submit
├── xmlchange · xmlquery
├── CaseDocs/             ← namelists generated at setup time
├── SourceMods/           ← drop modified .F90 files here to override repo source
└── user_nl_cam · user_nl_clm · ...   ← user namelist overrides
```

---

## Step 2: edit env_*.xml (especially env_mach_pes.xml)

Before `case.setup`, configure the processor layout. Defaults are sensible
on NCAR but often suboptimal elsewhere.

```bash
cd $CASEROOT
./xmlquery NTASKS                # tasks per component
./xmlchange NTASKS_ATM=576       # 576 MPI tasks for atmosphere
./xmlchange NTHRDS_ATM=1         # OpenMP threads per task

# Processor layout for all components
./xmlchange --subgroup atm NTASKS=576,ROOTPE=0
./xmlchange --subgroup lnd NTASKS=576,ROOTPE=0
# ...
```

**Standard pattern:** all components on the same MPI tasks (concurrent
execution), or atm/lnd/ice concurrent and ocean on separate tasks. CIME
docs explain hybrid layouts in detail.

After PEs are set, run setup:

```bash
./case.setup
```

This generates the actual run scripts and the namelist files in `CaseDocs/`.

---

## Step 3: edit user namelists (`user_nl_*`)

CAM namelist overrides go in `user_nl_cam`. Format is one namelist
variable per line, just `NAME = VALUE`:

```fortran
! user_nl_cam

! Run length and history controls (also via env_run.xml + xmlchange)
nhtfrq = 0, -24, -1            ! h0 monthly, h1 daily, h2 hourly
mfilt  = 1, 30, 24             ! one tape per file, 30 days per file, 24 hours per file
empty_htapes = .true.

! h0 fields
fincl1 = 'T','U','V','Q','PS','PRECT','TS','FLNT','FSNT','TGCLDLWP','TGCLDIWP'

! h1 fields (daily)
fincl2 = 'T','Q','U','V','PS','PRECC','PRECL'

! h2 fields (hourly, 850-hPa for nudging diagnostics)
fincl3 = 'PRECT','U850','V850','T850','Q850'
```

After editing `user_nl_*`, run `./preview_namelists` to render the full
namelist into `CaseDocs/atm_in` and inspect the result. Re-run any time you
change namelist defaults.

For CAM7's `h0i` (instantaneous) vs `h0a` (averaged) split, see
`output-and-history.md`.

---

## Step 4: case.build

```bash
./case.build
```

This compiles all components, links the executable, stages input data into
`$DIN_LOC_ROOT`, and stages the executable into `$EXEROOT`.

**Build hazards:**

- `case.build` uses heavy parallel make. On NCAR run it inside a compute
  request: `qcmd -- ./case.build`. On a login node it can be killed by the
  resource manager.
- If you change a `SourceMods/` file, run `case.build --clean-all` then
  `case.build`. Incremental rebuilds across `SourceMods` edits are not
  always reliable.
- If you change `env_build.xml` (e.g. `DEBUG`), you must clean and rebuild.

**Verify success:**

```bash
./xmlquery EXEROOT            # path to executable
ls -lh $(./xmlquery -value EXEROOT)/cesm.exe
cat CaseStatus | tail -20     # last line should say "case.build success"
```

---

## Step 5: env_run.xml, set the run length

```bash
./xmlquery STOP_OPTION,STOP_N,RESUBMIT,REST_OPTION,REST_N

# 1 month
./xmlchange STOP_OPTION=nmonths,STOP_N=1

# Restart every month, 4 resubmissions = 4 additional months
./xmlchange REST_OPTION=nmonths,REST_N=1,RESUBMIT=4

# Wallclock for the batch job
./xmlchange JOB_WALLCLOCK_TIME=01:00:00

# Disable short-term archiving for fast iteration; turn back on for production
./xmlchange DOUT_S=FALSE
```

Common `STOP_OPTION` values: `ndays`, `nmonths`, `nyears`, `date`,
`nsteps`. Pair with `STOP_N`.

---

## Step 6: case.submit

```bash
./case.submit
```

This submits two batch jobs by default: the `case.run` job (the actual
simulation) and the `case.st_archive` job (short-term archive, dependent on
case.run success). `RESUBMIT > 0` queues additional `case.run` chains.

Watch progress:

```bash
./xmlquery RUNDIR
tail -f $(./xmlquery -value RUNDIR)/atm.log.*
```

Key log files in `$RUNDIR`:
- `atm.log.<jobid>.<host>.<date>`: MPI rank 0 of the atmosphere component
- `cesm.log.<jobid>.<host>.<date>`: coupler + all other ranks
- `lnd.log`, `ocn.log`, `ice.log`, `cpl.log`: per component

---

## Step 7: locate output

```bash
./xmlquery RUNDIR,DOUT_S,DOUT_S_ROOT,CASE
ls $RUNDIR/*.cam.h0.*.nc       # all monthly CAM history files
ls $RUNDIR/*.cam.r.*.nc        # CAM restart files
```

If `DOUT_S=TRUE`, after the run finishes the short-term archiver moves files
out of `$RUNDIR` into `$DOUT_S_ROOT/$CASE/atm/hist/`, leaving the most recent
restart in `$RUNDIR` for resubmission.

---

## Compset and resolution cheat sheet

```bash
# What compsets are available?
./query_config --compsets cam | less
./query_config --compsets cam | grep -i waccm

# What grids?
./query_config --grids | grep ne30
./query_config --grids | grep mpas

# What machines does CIME know about?
./query_config --machines

# Long-form expansion of a compset alias
./query_config --compsets cam | grep F2000climo
```

Common CAM6 / CAM7 combinations:

| Compset | Grid | Description |
|---------|------|-------------|
| `F2000climo` | `f09_f09_mg17` | 1-deg FV CAM6, year-2000 climatology |
| `FHIST` | `f09_f09_mg17` | 1-deg FV CAM6, historical 1850-2014 |
| `FCHIST` | `f09_f09_mg17` | CAM-Chem MOZART-T1, historical |
| `FCnudged` | `f09_f09_mg17` | CAM-Chem nudged to MERRA2 |
| `FWHIST` | `f09_f09_mg17` | WACCM6 historical, TSMLT1 chemistry |
| `FX2000` | `f09_f09_mg17` | WACCM-X year-2000 |
| `FHISTC_LTso` | `ne30pg3_ne30pg3_mt232` | CAM7 low-top historical (SE dycore) |
| `FHISTC_MTso` | `ne30pg3_ne30pg3_mt232` | CAM7 medium-top historical |
| `QPC6` | `T42_T42_mg17` | Aquaplanet smoke test, runs in minutes |

---

## Restart, branch, hybrid

`env_run.xml` exposes three run types:

| `RUN_TYPE` | Behavior |
|------------|----------|
| `startup` | Cold start from initial conditions in the compset |
| `branch` | Continue from a prior run, identical answers |
| `hybrid` | Initial conditions from a prior run but allowed to drift |

A continued run after a normal stop uses `CONTINUE_RUN=TRUE`, no change to
`RUN_TYPE`. CIME picks the latest restart in `$RUNDIR` automatically.

```bash
./xmlchange CONTINUE_RUN=TRUE
./xmlchange RESUBMIT=11             # add 11 more chunks
./case.submit
```

---

## Where to next

- Pick a physics suite: `physics-packages.md`
- Add or filter history fields: `output-and-history.md`
- Build crashes or runtime errors: `debugging.md`
