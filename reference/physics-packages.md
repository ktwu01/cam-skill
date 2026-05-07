# CAM6 and CAM7 Physics Packages

The CAM physics suite is a stack of parameterizations, each addressing one
physical process: radiation, deep convection, shallow convection, turbulence,
cloud macrophysics, cloud microphysics, aerosols, gravity wave drag, surface
fluxes. This page lists what each package does, what controls it from the
namelist, and where its source lives.

---

## The CAM6 suite at a glance

CAM6 (used in CESM2, scientifically frozen) replaced almost the entire CAM5
parameterization stack. The key changes were the introduction of CLUBB and
the shift to MAM4 aerosols.

| Process | CAM6 package | Source |
|---------|--------------|--------|
| Longwave + shortwave radiation | RRTMG (default) or RRTMGP (opt-in) | `src/physics/rrtmg/`, `src/physics/rrtmgp/` |
| Deep convection | Zhang-McFarlane (ZM) | `src/physics/cam/zm_conv.F90` |
| Shallow convection + boundary-layer turbulence + cloud macrophysics | CLUBB (unified) | `src/physics/clubb/` |
| Cloud microphysics | MG2 (Morrison-Gettelman v2) | `src/physics/cam/micro_mg2_*.F90` |
| Aerosol microphysics + chemistry | MAM4 (4-mode modal) | `src/chemistry/modal_aero/` |
| Gravity wave drag (orographic + non-orographic) | Beljaars-McFarlane + Richter front + convective | `src/physics/cam/gw_*.F90` |
| Cloud satellite simulator | COSP2 | external via `Externals_CAM.cfg` |
| Dry deposition + wet scavenging | aerosol_drydep, sediment, wetdep | `src/chemistry/`, `src/physics/cam/` |

References (cited collectively as the "CESM2 physics" by Danabasoglu et al.
2020, JAMES, doi:10.1029/2019MS001916):

- **CLUBB**: Bogenschutz et al. 2013 J. Climate; Larson 2017 (CLUBB v3); Bogenschutz et al. 2018 JAMES (CESM2-specific tuning)
- **MG2**: Gettelman & Morrison 2015 J. Climate
- **MAM4**: Liu et al. 2016 GMD
- **RRTMG**: Iacono et al. 2008 JGR; Mlawer et al. 1997 JGR
- **RRTMGP**: Pincus et al. 2019 JAMES
- **ZM**: Zhang & McFarlane 1995 Atmos.-Ocean; Neale et al. 2008 J. Climate

---

## CLUBB (the load-bearing change in CAM6)

CLUBB (Cloud Layers Unified By Binormals) replaces three separate CAM5
schemes (UW shallow convection, Bretherton-Park PBL, and the diagnostic
cloud macrophysics) with one prognostic higher-order turbulence closure.

It carries prognostic equations for vertical fluxes of heat, moisture, and
horizontal momentum, plus second- and third-order moments. The closure
assumes the joint subgrid PDF of vertical velocity, total water, and
liquid water potential temperature is a double Gaussian, which gives a
consistent treatment of stratocumulus, shallow cumulus, and the dry PBL.

Controls (in `user_nl_cam`):

```fortran
! Force CAM6 physics package (set automatically by CAM6 compsets)
cam_physpkg = 'cam6'

! CLUBB internal tuning
clubb_C1     = 1.0
clubb_C8     = 5.2
clubb_gamma_coef = 0.32
clubb_use_sgv    = .true.    ! sub-grid vertical advection
```

The CLUBB tuning parameters (`clubb_C*`, `clubb_gamma_coef`,
`clubb_lambda0`, ...) are sensitive to grid resolution and dycore. Do not
change them casually. The CESM2 release values are tuned for FV at f09 and
SE at ne30.

---

## MG2 / MG3 stratiform microphysics

The Morrison-Gettelman two-moment microphysics carries number and mass for:

- cloud liquid water
- cloud ice
- rain
- snow

In CAM7-MT and the development branches, **MG3** adds graupel/hail as a
fourth precipitating species, important for deep convection regimes and for
high resolution.

Controls:

```fortran
micro_mg_version = 2          ! 2 = MG2 (CAM6 default), 3 = MG3
micro_mg_sub_version = 0
micro_do_sb_physics = .true.  ! Seifert-Beheng warm-rain (CAM6+)
microp_aero_npccn_source = 'CCNd'
```

MG2 couples to CLUBB through cloud fraction and to MAM4 through aerosol
activation (Abdul-Razzak & Ghan 2000 / Morales et al. 2018).

---

## ZM deep convection

The Zhang-McFarlane (1995) deep convection scheme is the same family as
used in CAM3 / CAM4 / CAM5, with the Neale et al. 2008 modifications for
convective available potential energy (CAPE) trigger, dilute CAPE, and
convective momentum transport.

Controls:

```fortran
zmconv_c0_lnd = 0.0075          ! land autoconversion (kg/kg/s)
zmconv_c0_ocn = 0.0450          ! ocean autoconversion
zmconv_ke     = 1.0e-6
zmconv_dmpdz  = -0.7e-3
zmconv_tau    = 3600.0          ! adjustment timescale (s)
zmconv_num_cin = 5
zmconv_org    = .true.          ! organized convection (Mapes & Neale 2011)
```

`zmconv_org` enables a memory-tracking enhancement that improves MJO
representation but slightly degrades mean state. CAM6 default is on.

---

## Radiation: RRTMG vs RRTMGP

CAM6 ships RRTMG as default. RRTMGP (next-generation k-distribution
radiation by Pincus et al. 2019) is opt-in and is the CAM7 default.

Controls:

```fortran
! CAM6 default
radiation_scheme = 'rrtmg'     ! or 'rrtmgp'

! Frequency: how often radiation runs relative to physics
iradsw = 1                     ! every physics step (expensive)
iradlw = 1
iradae = 1                     ! aerosol radiative properties

! For computational savings:
iradsw = -1                    ! every model hour
iradlw = -1
```

Negative `iradsw` / `iradlw` are interpreted as hours, positive as physics
steps. Standard CAM6 production runs use `iradsw = -1, iradlw = -1` (every
hour) at f09 / ne30.

The radiative active constituents (which gases and aerosols enter the
radiation calculation) are controlled by the `rad_climate` namelist
variable, with one entry per constituent of the form `'A:name:dataset'`
(advected) or `'N:name:dataset'` (non-advected) or `'M:mode:dataset'`
(modal aerosol).

---

## MAM4 aerosols

MAM4 is the four-mode modal aerosol model (Aitken, accumulation, coarse,
primary carbon). Each mode carries species-specific mass mixing ratios
plus a number mixing ratio. MAM4 handles:

- Primary emission (sea salt, dust, BC, OC, SO2)
- Gas-to-particle conversion (sulfate from H2SO4)
- Coagulation, condensation, water uptake
- Wet and dry deposition
- Cloud activation (links to MG2 droplet number)
- Direct and indirect radiative effects (links to RRTMG/RRTMGP)

Controls (compset-driven; rarely user-edited):

```fortran
! Aerosol model: bulk vs modal
prescribed_aero_model = 'modal'
modal_strat_sulfate = .true.

! Tuning for in-cloud and below-cloud scavenging
sol_facti_cloud_borne = 1.0
sol_factb_interstitial = 0.1
```

For CAM-Chem and WACCM, the chemistry preprocessor (`chem_proc`) generates
the species list and reaction set; MAM4 is one piece of that chemistry.

---

## Gravity wave drag

CAM partitions gravity waves into orographic (mountain wave drag) and
non-orographic (convective and frontal generation) sources, all
parameterized as a spectrum of waves that propagate vertically and break
where their saturation amplitude is exceeded.

| Source | Module |
|--------|--------|
| Orographic | `gw_oro.F90` (Beljaars-McFarlane 2004) |
| Convective | `gw_convect.F90` (Beres et al. 2004) |
| Frontal | `gw_front.F90` (Richter et al. 2010) |

Controls:

```fortran
use_gw_oro     = .true.
use_gw_convect = .true.
use_gw_front   = .true.
gw_qbo_hdepth_scaling = 0.25     ! WACCM tuning for QBO
```

WACCM uses a more complete gravity wave configuration with non-stationary
sources and absorbing top layers; see `chemistry-waccm.md`.

---

## Simplified physics suites

For idealized testing, CAM ships:

| `cam_physpkg` | What it is |
|---------------|------------|
| `held_suarez` | Held & Suarez 1994 dry dynamical core test |
| `kessler` | Kessler warm-rain microphysics on aquaplanet |
| `adiabatic` | No physics, dry adiabatic dycore-only |
| `tj2016` | Thatcher & Jablonowski 2016 moist baroclinic wave |
| `cam6` | Full CAM6 |
| `cam7` | Full CAM7 |

These run fast and are useful for dycore testing, smoke tests, and student
exercises. Compsets like `QPC6` and `QPC7` use them.

---

## COSP satellite simulator

COSP2 (CFMIP Observation Simulator Package) runs as a diagnostic alongside
the radiation. It produces "model-as-the-satellite-sees-it" cloud and
precipitation diagnostics for direct comparison against ISCCP, CALIPSO,
CloudSat, MISR, MODIS.

Controls:

```fortran
docosp = .true.
cosp_lite = .true.            ! reduced sample, much cheaper
cosp_amwg = .true.            ! AMWG diagnostic suite of outputs
```

COSP is expensive (often more than the radiation itself). Use only when
you need the satellite-comparison diagnostics.

---

## How to find which packages are actually called

For a built case:

```bash
cd $CASEROOT
cat CaseDocs/atm_in | grep -E '^(use_|cam_physpkg|cam_chempkg)'
```

For the source code:

```bash
cd $CESMROOT/components/cam
grep -rn 'subroutine tphysbc' src/physics/cam/
# Read the body. Every parameterization called per-step appears here.
```

Each parameterization has at least one `addfld` call for its diagnostic
output, so you can see what it produces with:

```bash
grep -rn "addfld('FOO'" src/physics/    # FOO is the variable name
```

---

## Where to next

- Chemistry-specific (CAM-Chem, WACCM): `chemistry-waccm.md`
- Diagnose what the physics produced: `output-and-history.md`
- Crashes inside a parameterization: `debugging.md`
