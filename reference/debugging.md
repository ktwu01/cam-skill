# Debugging CAM and CESM Cases

A field guide to the most common CAM failure modes (compile errors,
namelist errors, runtime crashes, mass conservation violations) and how
to localize them quickly. CAM is large and parallel: getting fast feedback
requires knowing where to look first.

---

## 1. The two log files

Master MPI task (rank 0) of the atmosphere component writes to:

```
$RUNDIR/atm.log.<jobid>.<host>.<date>-<time>(.gz)
```

All other MPI tasks (and the coupler) write to:

```
$RUNDIR/cesm.log.<jobid>.<host>.<date>-<time>(.gz)
```

When the model dies, **read both**. Many fatal errors are printed by the
crashing rank only, never reach rank 0, and are buried in `cesm.log`.
Search both for the word `ERROR`, `endrun`, `aborting`, `forrtl`, or
`Segmentation`.

```bash
cd $(./xmlquery -value RUNDIR)
ls -lt atm.log.* cesm.log.* | head
zgrep -i 'endrun\|ERROR\|forrtl' atm.log.*.gz | head -30
zgrep -i 'endrun\|ERROR\|forrtl' cesm.log.*.gz | head -30
```

Buffered Fortran output may not flush before the process dies. The last
useful line in the log is often a few hundred lines before the actual
fatal point.

---

## 2. Compile failures

### Set DEBUG=TRUE and rebuild

```bash
./xmlchange DEBUG=TRUE
./case.build --clean-all
./case.build
```

This adds `-O0 -g -traceback -check all -fpe0` (Intel) or
`-O0 -g -fcheck=all -fbacktrace -ffpe-trap=invalid,zero,overflow`
(gfortran). Compile time roughly doubles, runtime 2-5x slower, but you
get array-bounds and uninitialized-variable detection.

### Compiler swap

If gfortran can't compile or runs cleanly but Intel hits a stack overflow
(or vice versa), swap compilers:

```bash
./xmlchange COMPILER=gnu          # or intel, nvhpc, nag
./case.build --clean-all
./case.build
```

Different compilers catch different problems.

### Source under SourceMods does not appear in build

```bash
ls SourceMods/src.cam/
# Files here override repo source. Check timestamps:
stat SourceMods/src.cam/your_file.F90
stat $(./xmlquery -value EXEROOT)/cesm.exe
# If exe is newer than your edit, the build is stale: ./case.build --clean-all && ./case.build
```

`SourceMods/src.cam/` is the directory for CAM overrides. Other components
have their own (e.g. `SourceMods/src.clm/`).

### Module dependency error / "ld: symbol(s) not found"

Almost always a typo in a `use` statement, an `only:` import that does not
exist, or an inconsistency between an interface declaration and its
implementation. Search the offending symbol in the source:

```bash
cd $CESMROOT/components/cam
grep -rn 'public *:: *foo_routine' src/
```

### "cannot find -lnetcdff"

Wrong netCDF Fortran library path or wrong library version. Check
`$CIME_ROOT/config/cesm/machines/config_machines.xml` for your machine and
verify the netCDF module is loaded. On NCAR Derecho:

```bash
module list | grep netcdf
nf-config --flibs
```

---

## 3. Namelist errors at runtime

If the build is fine but the run dies in the first second, it is usually
namelist:

```
ERROR: Namelist 'foo_nl' must contain a value for 'foo_var'
```

Or:

```
ERROR: Variable 'bar_var' is not a recognized namelist variable
```

Diagnose:

```bash
cat $RUNDIR/atm.log.* | head -200       # CAM prints the namelist it received
cat CaseDocs/atm_in                     # what build-namelist actually wrote
cat user_nl_cam                         # what you intended
```

`build-namelist` (Perl, in `bld/`) reads `user_nl_cam` and merges with
`namelist_defaults_cam.xml`. If a variable is not in
`namelist_definition.xml`, build-namelist silently drops it. Check:

```bash
grep -n 'name="<your_var>"' $CESMROOT/components/cam/bld/namelist_files/namelist_definition.xml
```

If absent, the variable does not exist in the version of CAM you built.

---

## 4. Runtime crashes

### The endrun trick

Add a `call endrun('msg')` to localize where the model dies:

```fortran
use cam_abortutils, only: endrun
! ...
if (some_condition) call endrun('FOO: condition X violated')
```

The model halts with your message printed prominently. Useful when the
real crash is buried 1000 lines further down a call stack.

### Field dump: cam_pio_dump_field

To inspect a 3-D field at the moment of the crash:

```fortran
use cam_pio_utils, only: cam_pio_dump_field
! ...
call cam_pio_dump_field('CLD', 1, pcols, 1, pver, cld)
! Writes a per-rank NetCDF file with the field, then continues.
```

Each MPI rank writes its own dump file (named to include the rank). After
the run, `ncrcat`/`cdo cat` them together to get a global view, or
`ncdump -h` one to inspect.

### Physics buffer dump: pbuf_dump_pbuf

Same idea but for everything in the physics buffer:

```fortran
use physics_buffer, only: pbuf_dump_pbuf
! ...
call pbuf_dump_pbuf(pbuf2d)
```

Writes one file per pbuf field. Cheap diagnostic for "what was the state
of the model just before the crash."

### CAM snapshot: capture full state before/after a parameterization

```fortran
! In user_nl_cam:
cam_snapshot_before_num = 1
cam_snapshot_after_num  = 1
! Names are the parameterization tags from the snapshot infrastructure,
! e.g. 'cam_diagnostics_calc_after'

! For diagnosing a crash inside microphysics:
nhtfrq = 1     ! every step
mfilt  = 1     ! one step per file
```

The output is on a special history tape with all snapshot fields. Compare
the "before" and "after" files to see what the parameterization did.

### Common runtime errors

| Error message | Likely cause | Fix |
|---------------|--------------|-----|
| `forrtl: severe (174): SIGSEGV` | Null pointer deref or array OOB | Rebuild DEBUG=TRUE, re-run, look at traceback |
| `Floating-point exception (FPE)` | NaN or division by zero | DEBUG=TRUE adds `-fpe0` to trap; backtrace shows offending line |
| `MPI_ABORT was invoked on rank N` | Some rank called `endrun` | `zgrep -n 'endrun\|ERROR' cesm.log.*` for that rank |
| `Invalid argument - setClock timeStep=10800s is not a divisor of runDuration=16200s` | Atmosphere step does not divide a coupling step | Adjust `ATM_NCPL`, `ROF_NCPL`, or `STOP_N` |
| `Illegal value of cam_chempkg in cam_physpkg=X` | Inconsistent physics + chemistry combo | Pick a known compset; do not mix manually |
| `Field 'FOO' not found in initial conditions file` | `ncdata` does not contain a required variable | Use the correct IC file for your physics package |

---

## 5. Mass / energy conservation diagnostics

CAM logs basic conservation diagnostics every step. In `atm.log` look for:

```
NSTEP =     1   nstep, te        =  ...   2.5e+09   ...
```

These are vertical integrals of dry mass, total energy, and water budgets.
If the value drifts steadily over time, your case is leaking mass or
energy. Common causes:

1. **Custom physics that returns NaN** in some columns. The physics buffer
   propagates the NaN, conservation diagnostics blow up.
2. **Tracer added without proper coupling** to dycore mass-fixer.
3. **History file averaging vs instantaneous mismatch** in conservation
   variables.

Per-process tendency diagnostics are written by default; turn on
`history_budget = .true.` to enable additional budget terms on h0.

---

## 6. Fast iteration patterns

When debugging a physics edit, do not run the standard f09 case (1 hour
per simulated month). Use:

```bash
# Aquaplanet, simplified physics, T42 grid
./create_newcase --case test_smoke --compset QPC6 --res T42_T42_mg17 --machine $M
cd test_smoke
./case.setup
./xmlchange STOP_OPTION=ndays,STOP_N=1
./case.build
./case.submit
```

Runs in single-digit minutes on a single node. Iterate physics edits here,
then promote to f09 for science.

For SCAM (Single-Column CAM) iteration: cheaper still, runs in seconds. But
SCAM only exercises column physics (no dycore feedback).

---

## 7. CIME and case-level failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| `case.run` job vanishes from queue but no output | Walltime too short | `./xmlchange JOB_WALLCLOCK_TIME=...; ./case.submit` |
| `CaseStatus` shows `case.run failed` but logs look clean | Coupler died on rank 0 | Read `cpl.log.*` |
| Restart files missing for chained submit | `REST_OPTION` did not match `STOP_OPTION` cleanly | Set `REST_OPTION=$STOP_OPTION, REST_N=$STOP_N` |
| `case.st_archive` failed but `case.run` succeeded | Disk quota in `$DOUT_S_ROOT` | Free space, re-run `./case.st_archive` manually |
| `case.build` says "case has been built", refuses to rebuild | Stale `case.build success` flag in `CaseStatus` | `./case.build --clean-all && ./case.build` |

---

## 8. When all else fails

1. **Cherry-pick to bisect.** If a known-good case from last week now
   crashes, find the source change between then and now. Roll back the
   suspect commit and rebuild.
2. **Run the auxiliary CAM test suite (`aux_cam`)** with your modified
   build. If `aux_cam` fails, your change broke something tracked by
   regression tests.
3. **Post on the [CESM bulletin board](https://bb.cgd.ucar.edu/cesm/)**
   with the case directory contents (`env_*.xml`, `user_nl_*`,
   `CaseDocs/`, `atm.log` and `cesm.log` heads and tails). Do not paste
   100 MB of log; paste the relevant 100 lines.
4. **For a confirmed bug, file an issue** at
   https://github.com/ESCOMP/CAM/issues with reproduction steps.

---

## Where to next

- Avoid namelist mistakes: `running-cesm-case.md`
- Validate your physics edit fits the package conventions: `physics-packages.md`
- Submit the fix: `contributing-pr.md`
