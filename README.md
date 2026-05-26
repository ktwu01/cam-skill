# CAM Skill

A progressive-disclosure skill for the [Community Atmosphere
Model](https://github.com/ESCOMP/CAM) (CAM), the atmospheric component of the
Community Earth System Model (CESM).

> **Maintainer of CAM:** NSF NCAR Atmosphere Model Working Group (AMWG) and the CESM Atmospheric Modeling team
> **Skill author:** Koutian Wu (ktwu01@gmail.com)
> **Skill version:** 0.1.0

> ⚠️ **Disclaimer — please read before using this skill.**
> This skill is **not a gold-standard reference**. It is a helper that lowers
> the barrier for new users to **get their hands dirty** with the model. AI
> agents (and the humans drafting this material) make mistakes; commands, file
> paths, namelist options, and physics explanations here can be wrong,
> incomplete, or out of date. **Always cross-check with the official model
> documentation, the source code, and a human expert before trusting any
> output for research, publication, or operational use.**

## What This Is

A self-contained knowledge package that teaches AI agents (and humans) how to
**download, build, configure, run, customize, debug, and contribute to** CAM
inside the CESM modeling framework. Covers the standard CAM6 / CAM7 climate
configurations, the CAM-Chem chemistry variant, and the WACCM whole-atmosphere
variant.

The skill captures the procedural knowledge that is normally only transmitted
by working alongside an experienced CESM developer: which branch to actually
check out (the `main` branch is essentially empty), why every PR needs a
`doc/ChangeLog` entry, where to look when MPI rank 0 prints a useful message
but the crash trace is on rank 47, and how the CAM7 history file split between
`h0i` (instantaneous) and `h0a` (averaged) changes how you write namelists.

**Progressive disclosure:**
- `SKILL.md` is the routing hub: decision tree, repo layout, quick start, critical rules
- `reference/*.md` are deep-dive docs loaded on demand

## Contents

| Document | What's inside |
|----------|---------------|
| `SKILL.md` | Entry point: decision tree, repo layout, quick start, critical rules |
| `reference/getting-started.md` | CESM vs CAM-standalone, ESCOMP branches, git-fleximod, prerequisites |
| `reference/architecture.md` | Source tree, dycores (FV / SE / SE-CSLAM / MPAS / FV3), physics package layer, infrastructure |
| `reference/running-cesm-case.md` | End-to-end CESM workflow: create_newcase, case.setup, case.build, case.submit, xmlchange |
| `reference/physics-packages.md` | CAM6 / CAM7 physics suite (CLUBB, MG2, MG3, ZM, RRTMG, RRTMGP, MAM4, GW drag, COSP) |
| `reference/chemistry-waccm.md` | CAM-Chem (MOZART-T1 / TS1), WACCM6 (high-top), WACCM-X (ionosphere) |
| `reference/output-and-history.md` | h0/h1/... tapes, CAM7 i/a split, fincl/fexcl, mfilt, nhtfrq, addfld/outfld, IOPs |
| `reference/debugging.md` | Compile and runtime diagnosis, atm.log vs cesm.log, snapshots, timing, mass conservation |
| `reference/contributing-pr.md` | Fork, cam_development branch, ChangeLog, Externals_CAM.cfg, code review committee, aux_cam |

## Sources

This skill is grounded in:

1. `ESCOMP/CAM` GitHub repository README and wiki (https://github.com/ESCOMP/CAM/wiki)
2. CAM7.0 / CAM6.3 / CAM6 User's Guides at https://ncar.github.io/CAM/doc/build/html/
3. CESM2 description paper: Danabasoglu et al. 2020, JAMES, doi:10.1029/2019MS001916
4. CAM6 namelist reference: https://docs.cesm.ucar.edu/models/cesm2/settings/current/cam_nml.html
5. CESM Quickstart: https://escomp.github.io/CESM/release-cesm2/
6. CAM Coding Standards and CAM Debugging Techniques wiki pages

## Install

Same layout as [laps-skill](https://github.com/huangzesen/laps-skill) and the
sibling `noahmp-skill`:

```
cam-skill/
├── SKILL.md              ← routing hub (read first)
├── README.md             ← this file
└── reference/            ← deep-dive docs
```

To use with a Claude Code, LingTai, or similar agent, drop the directory into
your skills library and refresh.

## License

MIT (see `LICENSE`). CAM itself is governed by the
[CESM developers' agreement](https://www.cgd.ucar.edu/sections/cseg/policies)
and the ESCOMP/CAM repository license.
