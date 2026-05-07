# Contributing to CAM via Pull Request

CAM is a community model maintained by NSF NCAR's Atmosphere Model Working
Group (AMWG) and the CESM Atmospheric Modeling team. New parameterizations,
bug fixes, and infrastructure changes flow through GitHub pull requests
reviewed by the CAM Code Review Committee. This guide walks through the
standard contribution flow.

Sources for this guide:
- https://github.com/ESCOMP/CAM/wiki
- CAM Development Workflow in GitHub:
  https://github.com/ESCOMP/CAM/wiki/CAM-Development-Workflow-in-GitHub
- CAM Coding Standards (Fortran):
  https://github.com/ESCOMP/CAM/wiki/CAM-Coding-Standards
- CAM Testing:
  https://github.com/ESCOMP/CAM/wiki/CAM-Testing

---

## Before you start

1. **Confirm there is a GitHub issue** describing the bug or feature.
   Every PR must reference an open issue. If there is none, open one
   yourself and discuss the approach before writing code.

2. **Decide the target branch.** Almost always `cam_development`. Release
   branches (`cam_cesm2_2_rel`, `cam_cesm2_1_rel`) only accept
   release-critical bug fixes.

3. **Check for related work in `Externals_CAM.cfg`.** Many parameterizations
   are being broken out into the `ESCOMP/atmospheric_physics` repository.
   Your change may belong there rather than in CAM proper. The CCPP-style
   physics interfaces (`init`, `timestep_init`, `run`, `timestep_final`,
   `final`) live in `atmospheric_physics`.

---

## Step 1: Fork ESCOMP/CAM

On the GitHub web UI, visit https://github.com/ESCOMP/CAM and click **Fork**.
The fork lands at `https://github.com/<you>/CAM`.

If you also need to modify an external (e.g. `atmospheric_physics`,
`chem_proc`), fork that repo as well. You will submit one PR per repository.

---

## Step 2: Clone CESM and point CAM at your fork

The recommended workflow is to clone CESM (so you have the full coupled
model for testing), then redirect the CAM external to your fork.

```bash
git clone -b release-cesm2.2.2 https://github.com/ESCOMP/CESM
cd CESM
./bin/git-fleximod update

cd components/cam
git remote add myfork https://github.com/<you>/CAM
git fetch myfork
git checkout cam_development                  # base for new dev work
git pull origin cam_development               # make sure you are current
```

Confirm:

```bash
git remote -v
# origin   https://github.com/ESCOMP/CAM (fetch)
# origin   https://github.com/ESCOMP/CAM (push)
# myfork   https://github.com/<you>/CAM (fetch)
# myfork   https://github.com/<you>/CAM (push)
```

---

## Step 3: Create a feature branch

Branch off `cam_development` with a descriptive name. The CAM convention
includes a feature word and your initials, but follow the issue style if
the issue says otherwise:

```bash
git checkout -b feature/clubb_xyz_fix cam_development
# or
git checkout -b kwu/issue1234-mg2-segfault cam_development
```

---

## Step 4: Make changes

Follow the CAM Coding Standards (selected, see wiki for the complete list):

| Standard | Detail |
|----------|--------|
| Indentation | 3 spaces minimum, follows scope |
| Line length | ≤ 133 characters |
| `implicit none` | Required in every module preamble |
| Variable kinds | All real literals tagged: `1.5_r8`, never `1.5` |
| `intent(...)` on dummy arguments | Required (except pointers) |
| Module privacy | Default `private`, explicit `public` interfaces |
| Module name = file name | `foo_bar.F90` contains `module foo_bar` |
| No naked `use` | Always `use mod, only: routine` |
| Nullify pointers before use | `nullify(ptr)` first |
| Initialize vars at executable start | Not in declaration |
| Symbolic comparison | `==`, `/=`, never `.eq.`, `.ne.` |
| Namelist defaults | `-HUGE(1)` (integer), `NaN` (real), `'UNSET'` (character) |

For new namelist variables, **add an entry to**:

```
bld/namelist_files/namelist_definition.xml
bld/namelist_files/namelist_defaults_cam.xml
```

`build-namelist` will silently drop variables that are not in
`namelist_definition.xml`.

---

## Step 5: Update doc/ChangeLog

**Mandatory.** Edit `doc/ChangeLog` and add a new entry at the top in the
existing format:

```
===============================================================
Tag name: <will be filled by integrator at merge time>
Originator(s): <Your Name (firstname lastname)>
Date: 2026-05-07
One-line Summary: Fix segfault in MG2 ice nucleation when num concentrations are zero

Purpose of changes (include the issue number(s) if relevant):
  Resolves issue #1234. The MG2 ice nucleation routine divided by NUMICE
  without checking for zero, causing FPE on cold (T < 200 K) columns
  with cleared ice during sponge-layer relaxation.

Describe any changes made to build system:
  None.

Describe any changes made to the namelist:
  None.

List any changes to the defaults for the boundary datasets:
  None.

Describe any substantial timing or memory changes:
  None.

Code reviewed by: <waiting for committee>

List all files eliminated:
  None.

List all files added and what they do:
  None.

List all existing files that have been modified, and describe the changes:
  src/physics/cam/micro_mg2_acme_v1beta.F90
  - guard NUMICE divide with where(NUMICE > 0)

If there were any failures reported from running test_driver.sh on any test
platform, and any of the failures were significant, describe them here:
  None. aux_cam passes on derecho/intel and izumi/gnu.

Summarize any changes to answers, i.e.,
   - what code configurations:
   - what platforms/compilers:
   - nature of change (roundoff; larger than roundoff but same climate; new climate):

   None. Bit-for-bit identical for cases where T > 200 K everywhere.

===============================================================
```

The integrator will fill in the **Tag name** field at merge time. The
template also lives at the top of the existing ChangeLog as a model.

---

## Step 6: Run the tests

CAM has a multi-platform automated test suite (`aux_cam`) used by the
integration team. Before submitting, run a relevant subset locally:

```bash
cd $CESMROOT/cime/scripts
./create_test SMS.f09_f09_mg17.F2000climo.derecho_intel \
  --test-id $USER.test1 \
  --testroot $SCRATCH/tests
```

Common test types:

| Type | Purpose |
|------|---------|
| `SMS` | Smoke test: build + run a few days |
| `ERS` | Exact-restart: run, restart from middle, compare to straight run |
| `ERP` | Exact-restart with PE-layout change |
| `PEM` | Performance: change PEs, expect identical answers |
| `NCK` | Multi-instance test |

For full `aux_cam` coverage, the integrator runs the test list. For your
PR, run at least:
- `SMS_P32x1_Lh1.f09_f09_mg17.F2000climo`
- `ERS.f09_f09_mg17.F2000climo`
- One test exercising your changed code path (e.g. for chemistry, an `FCHIST` test)

---

## Step 7: Push and open the PR

```bash
git add src/physics/cam/micro_mg2_acme_v1beta.F90 doc/ChangeLog
git commit -m "Fix MG2 ice nucleation divide-by-zero (#1234)"
git push myfork feature/clubb_xyz_fix
```

On GitHub:

1. Visit your fork.
2. GitHub will offer "Compare & pull request": click it.
3. Set base: `ESCOMP/CAM:cam_development`, compare: `<you>:feature/branch`.
4. PR title: action verb, references issue: e.g. `Fix MG2 ice nucleation
   divide-by-zero (#1234)`.
5. PR description: explain the symptom, the root cause, the fix, and the
   test results. Reference the issue.
6. Add labels (`bug`, `physics`, `cam7`, etc. as relevant).
7. Request review. The standard reviewers list is on the wiki; for
   physics PRs the CAM Software Engineers (SE team) are the first stop.

---

## Step 8: Iterate during review

The Code Review Committee will:

1. **Inspect physics correctness.** New physics needs a peer-reviewed
   reference; bug fixes need a regression test or before/after comparison.
2. **Run `aux_cam`.** A test failure halts the merge.
3. **Comment on coding standards.** Lines over 133 chars, missing
   `implicit none`, missing `_r8` on real literals are common comments.
4. **Check answer changes.** If your PR changes climate or even roundoff,
   you must declare it in the ChangeLog and the integration team will
   create new baselines.

Push additional commits to your branch to address review:

```bash
git add path/to/fixed_file.F90
git commit -m "Address review: tighten the where() guard"
git push myfork feature/clubb_xyz_fix
```

The PR auto-updates. Re-request review (the circular arrows icon).

---

## Step 9: Merge and tag

When approved, an integrator merges into `cam_development` and assigns the
new CAM tag (e.g. `cam6_3_163`). The tag is added to the ChangeLog entry
you wrote.

For science releases (CESM2.x.y), a separate cycle merges
`cam_development` content (filtered for science readiness) into the release
branch.

---

## Common contribution pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| PR sits without review for weeks | No GitHub issue referenced; no ChangeLog entry | Open the issue, add the ChangeLog, ping in PR comments |
| Reviewer says "Please update doc/ChangeLog" | You forgot or used the wrong format | Use the template from the existing ChangeLog top entry |
| `aux_cam` shows DIFF in baselines on tests you did not change | Your change reaches further than you thought | Investigate; declare answer changes in ChangeLog |
| Build error after `git pull origin cam_development` | Externals_CAM.cfg updated; need to rerun externals | `cd $CESMROOT && bin/git-fleximod update` |
| Modified an external (atmospheric_physics) but only PR'd CAM | One change, two repos | Open a parallel PR on the external; reference each from the other |
| `namelist_definition.xml` validation error | Missing or malformed entry | Run `bld/build-namelist` locally and inspect error |
| Uses `print *, ...` for debug | Not allowed in committed code | Replace with logger or `cam_log_messages` calls |

---

## License + contributor expectations

CAM is governed by the [CESM developers'
agreement](https://www.cgd.ucar.edu/sections/cseg/policies). The Code
Review Committee expects:

- New physics options come with a peer-reviewed reference in the PR description.
- Bug fixes come with a regression test or before/after comparison in the ChangeLog.
- New parameters added to namelist files are documented in
  `namelist_definition.xml` with descriptions and units.
- New physics is **off by default** (gated by a new namelist option),
  preserving bit-identical reproduction of prior behavior unless an
  intentional, documented climate change is the goal.
- New code follows the CAM Coding Standards (Fortran).

---

## Where to next

- Understand what package your change belongs in: `architecture.md`
- Pick the right parameterization to extend: `physics-packages.md`
- Diagnose test failures from `aux_cam`: `debugging.md`
