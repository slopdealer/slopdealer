# Space Dealer · Slop Dealer Research Institute

[![Website](https://img.shields.io/badge/Website-slopdealer.com-111827?style=flat-square)](https://slopdealer.com)
[![Space Dealer Astronomy](https://img.shields.io/badge/Program-Space%20Dealer%20Astronomy-0f4c81?style=flat-square)](https://slopdealer.com/research/programs/astronomy/)
[![Location](https://img.shields.io/badge/Location-Perth%2C%20WA%2C%20Australia-374151?style=flat-square)](https://slopdealer.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a?style=flat-square)](https://opensource.org/licenses/MIT)

Independent open-science and high-performance systems lab led by **Sean Russell** in Perth, Western Australia.

- **Space Dealer** mines public space-telescope and multi-wavelength archives (NASA TESS, ESA Gaia DR4, Legacy Surveys DR10, eROSITA eRASS1, ZTF, ExoFOP, DEBCat, APOGEE, HARPS) for uncatalogued exoplanets, compact remnants, gravitational lenses, empirical catalog calibrations, and multi-instrument anomalies.
- **Slop Dealer** builds drop-in faster, lower-memory open-source systems tools backed by reproducible benchmarks and bit-exact verification.

Every release ships with a **zero-dependency standalone verification script**, exact input provenance manifests, and explicit scientific limits.

---

## Space Dealer: Published Astronomy Releases (18 Open-Data Studies)

| ID | Release & Headline Finding | Permanent DOI / Paper | Repository |
| --- | --- | --- | --- |
| **`AS-001`** | **Uncatalogued Inner Super-Earth Candidate `TOI-4647 c`** (`1.51 +/- 0.12 R_Earth`, `P = 3.293 d`, `FPP = 0.26%`, `12,752:1` 2D pixel odds, blind Sector 70 recovery) orbiting a bright `V = 10.07` solar-type star 381 ly away | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24887360-blue?style=flat-square)](https://zenodo.org/records/24887360) [Read Paper](https://slopdealer.com/research/papers/as-001/) | [space-dealer-toi4647-c](https://github.com/slopdealer/space-dealer-toi4647-c) |
| **`AS-002`** | **Gaia DR4 `SB2` x TESS Dynamical Masses & Short-Period (`P <= 5.2 d`) Bias:** Sub-`0.3%` model-independent masses on `AL Dor` at `P >= 10 d`, plus a `5/6` (`p = 0.0152`) systematic `sin^3 i > 1.02` line-blending bias below `5.2 d` (up to `+10.1%` on `EK Cep`) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24887362-blue?style=flat-square)](https://zenodo.org/records/24887362) [Read Paper](https://slopdealer.com/research/papers/as-002/) | [space-dealer-dr4-sb2-bias](https://github.com/slopdealer/space-dealer-dr4-sb2-bias) |
| **`AS-003`** | **Independent 6-Sector TESS & Gemini-South Zorro Validation of `TOI-6284.03`** (crediting prior discovery `Tschudi 2026`): adds Sectors 62 & 90 + live 8 m Zorro limits (`FPP = 0.0342%`, `1.96e10:1` pixel odds, `10^5`-orbit stability) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24890374-blue?style=flat-square)](https://zenodo.org/records/24890374) [Read Paper](https://slopdealer.com/research/papers/as-003/) | [space-dealer-toi6284-03](https://github.com/slopdealer/space-dealer-toi6284-03) |
| **`AS-004`** | **Cross-Domain Contradiction Audit of `4,828` TESS Planet Candidates vs Gaia DR4:** `51` clean multi-instrument contradictions across 9 domains; `7/15` top finalists resolved by live 66-month Gaia DR4 orbits/accelerations, leaving `8` open observational mysteries | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24890376-blue?style=flat-square)](https://zenodo.org/records/24890376) [Read Paper](https://slopdealer.com/research/papers/as-004/) | [space-dealer-tess-dr4-audit](https://github.com/slopdealer/space-dealer-tess-dr4-audit) |
| **`AS-005`** | **Gaia DR4 Full-Sky Cold-Jupiter & Brown-Dwarf 3D Coplanarity (`n = 45`):** `28/45` (`62.2%`) within `10 deg` of edge-on (`5.96 sigma` after `10,000`-orbit 1D along-scan debiasing; confirmed-only `sigma_3D = 12.5 deg`), in-plane eccentricity heating (`p = 0.0230`), sharp `80 M_Jup` mass boundary (`p = 5.54e-04`), plus `131` bright edge-on TESS analog targets | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24890378-blue?style=flat-square)](https://zenodo.org/records/24890378) [Read Paper](https://slopdealer.com/research/papers/as-005/) | [space-dealer-dr4-cold-jupiter-coplanarity](https://github.com/slopdealer/space-dealer-dr4-cold-jupiter-coplanarity) |
| **`AS-006`** | **15 Uncatalogued Gaia DR4 Dormant Neutron-Star & Lower-Mass-Gap Binary Candidates:** `3` heavy-NS/mass-gap (`2.10-2.27 M_sun`, led by halo `J1959-1211`) + `12` canonical NS (`1.37-1.68 M_sun`), `0/15` X-ray/radio hits (`eRASS1-DE`/`ROSAT`), `15/15` clean WISE photospheres, independent DR4 `rvs_two_body_orbit` confirmation on `#04 J1414-3447` (`0.8%` period match), and `Gaia BH1/BH2/BH3` `spurious_signal` benchmark | [Read Paper](https://slopdealer.com/research/papers/as-006/) *(Zenodo sync pending)* | [space-dealer-dr4-dormant-ns-catalog](https://github.com/slopdealer/space-dealer-dr4-dormant-ns-catalog) |
| **`AS-007`** | **Priority-1 Uncatalogued Lensed Quasar Candidate `DR4Gaia_J1008+1944` & Exact-`int64` Gaia DR4 GravLens Audit:** Eliminates nullable `float64` ID-truncation trap hiding `38-104 sigma` stellar interlopers, blindly recovers `FBQ 0951+2635` & `SDSS J1001+5027`, and isolates `J1008+1944` (`1.270"`, `PSF+PSF` + `+4.39 sigma` red `z`-band lens residual, `1,162`-epoch ZTF AGN variability, WISE AGN color, `eRASS1` match) | [Read Paper](https://slopdealer.com/research/papers/as-007/) *(Zenodo sync pending)* | [space-dealer-dr4-lensed-quasar-j1008](https://github.com/slopdealer/space-dealer-dr4-lensed-quasar-j1008) |
| **`AS-008`** | **All-Sky Gaia DR4 x 8-Year TESS Self-Lensing Census & `nss_masses` EB Audit:** Honest null on TESS self-lensing (`0/21` survived 7-check WCS TPF gauntlet; `f_SL,95 < 66.7%`), live 117-star DR4 `J2017.5` ephemeris proof (`med |dt| = 0.823 d`, `97.4%` within `2 sigma`), `66-77%` unflagged luminous-EB contamination in `nss_masses` `fluxratio <= 0.05` (`114/117` missed by `vari_eclipsing_binary`), and `375`-star `2027-2030` PLATO catalog | [Read Paper](https://slopdealer.com/research/papers/as-008/) *(Zenodo sync pending)* | [space-dealer-dr4-tess-self-lensing](https://github.com/slopdealer/space-dealer-dr4-tess-self-lensing) |
| **`AS-009`** | **Gaia DR4 x 8-Year TESS Transit Audit, `60.2%` Period-Alias Discovery & 4 Platinum GPU-SMC Candidates:** `133/221` (`60.2%`) confirmed planets in `vari_planetary_transit` carry non-harmonic period aliases; kills `84/91` bright uncatalogued TESS dips as EBs/pixel blends; validates 4 Platinum bright giant-planet candidates (`FPP_95 <= 5.2e-4`, `NFPP_95 = 0`), including pulsating `delta Scuti` host `DR4 2925716127016976000` (`0.6"` WCS) and `nss_acceleration_astro` host `DR4 5391265502266355328` (`71` quiet Gaia RVs) | [Read Paper](https://slopdealer.com/research/papers/as-009/) *(Zenodo sync pending)* | [space-dealer-dr4-tess-transit-discovery](https://github.com/slopdealer/space-dealer-dr4-tess-transit-discovery) |
| **`AS-010`** | **Gaia DR4 Binary Asteroid Retrograde Spin-Pole Sign-Flip Bug & `718`-Body Characterization:** Exposes omitted minus sign on `130/242` Gaia-imported retrograde poles in `astrometric_satellite_phys_model` (`0/55,539` `sso_source` latitudes are negative), collapsing an artificial `76.0%` prograde excess (`p = 7.5e-32`) to `49.5%` (`p = 0.857`), plus `1:10` `H`-matched shape/pole/family physics | [Read Paper](https://slopdealer.com/research/papers/as-010/) *(Zenodo sync pending)* | [space-dealer-dr4-binary-asteroid-poles](https://github.com/slopdealer/space-dealer-dr4-binary-asteroid-poles) |
| **`AS-011`** | **Day-4 Gaia DR4 Pipeline Traps & `60,000`-Quasar Parallax Zero-Point Map:** `119/4,495` (`2.65%`, `153` planets) confirmed exoplanet hosts lost DR3 `source_id` in DR4 (`116` re-resolved); `gaia_source.ruwe IS NULL` deletes `75%-100%` of NSS solutions (`100%` recoverable in `all_source_astrometry`); `tentative_parallax_bias` leaves `-27.2 +/- 8.4 uas` at `G >= 20.5` and `-75.0 +/- 14.4 uas` (`5.23 sigma`) at `BP-RP >= 1.4` | [Read Paper](https://slopdealer.com/research/papers/as-011/) *(Zenodo sync pending)* | [space-dealer-dr4-pipeline-traps-zp](https://github.com/slopdealer/space-dealer-dr4-pipeline-traps-zp) |
| **`AS-012`** | **Gaia DR4 `nss_masses` White-Dwarf Trap & 649 Detached Cooling-Track Orbits:** Documents `649/649` (`100%`) `m2 = NULL` & hardcoded `m1 = 0.65 M_sun` trap (`54` massive WDs suppressed by `>= +0.20 M_sun`, `77.7%` `ruwe = NULL`), blindly recovers `Gaia BH21` (`10.37 M_sun`, `70 sigma`), isolates `3` uncatalogued super-Chandrasekhar detached `WD + NS` candidates (`1.49-1.53 M_sun`, `0/18` X-ray/radio/pulsar), and finds an honest eccentricity null across `288` Gold dark orbits (`p = 0.174`) | [Read Paper](https://slopdealer.com/research/papers/as-012/) | [space-dealer-dr4-wd-compact-binaries](https://github.com/slopdealer/space-dealer-dr4-wd-compact-binaries) |
| **`AS-013`** | **Gaia DR4 `vari_microlensing` Dual Uncertainty Traps, 105 Clean Deflections & 2 NSS Lensing Ghosts:** Audits all `1,359` rows + `9.27M` NSS solutions; exposes unrescaled `theta_E` errors (`84` bogus `>15 mas` claims; `38.5%` of raw `>=5 sigma` collapse `<3 sigma`) and IEEE-754 machine-epsilon `pi_E` error pegging (`86.02%` = `1,169/1,359`, `0/2,718` in `(1e-12, 1e-4]`, hitting `Izanamisia` & `Niflysia`); delivers `105` clean both-branch deflections, `25` honest 2D-parallax lens masses (`Donnisia` + isolated WD/BD dark lenses), and both NSS lensing ghosts (`DR4 5935651468861977344`, `Event #0059`) | [Read Paper](https://slopdealer.com/research/papers/as-013/) | [space-dealer-dr4-astrometric-microlensing-audit](https://github.com/slopdealer/space-dealer-dr4-astrometric-microlensing-audit) |
| **`AS-014`** | **Gaia DR4 `nss_masses` Hot Subdwarf Omission Blind Spot, `P ~ 91 d` Alias Trap & `5.2x` Eccentricity Dichotomy:** Audits all `4.32M` `nss_masses` rows (`87.08%` `m2 = NULL`, `0` `sdB` classes), `126` `bh_two_body_orbit` rows, and `36,464` high-`f_M` orbits; exposes `97.4%` (`38/39`) omission of blue hot subdwarfs (deleting `Gaia BH10` & `BPS BS 16981-0016`) and the `P ~ 91 d` (`30-205 d`) `bad bootstrap` scan-law alias trap (`p = 1.93e-12`); delivers clean long-period dark `sdB+NS`, M-dwarf lower-mass-gap (`2.87 M_sun` `DR4 3529448096281322368`), FGK mass-gap, and halo binaries (`WD 0252-350`, `V_gc = -354 km/s`), proving a `5.2x` eccentricity dichotomy (`e = 0.572` vs `0.110`, `p = 6.24e-6`) | [Read Paper](https://slopdealer.com/research/papers/as-014/) | [space-dealer-dr4-sdb-and-mass-gap-binaries](https://github.com/slopdealer/space-dealer-dr4-sdb-and-mass-gap-binaries) |
| **`AS-015`** | **Gaia DR4 `vari_short_timescale` Continued-Fraction Basic-Angle Spin Harmonics & 100%-Pure 44-Second X-Ray Compact-Binary Detector:** Audits all `8,386,659` `vari_short_timescale` rows; proves `52.23%` (`4.38M`) pile up on 6.00-hr spin harmonics `4k d^-1` governed by continued-fraction convergents of `106.5/360 = 71/240` (`Spearman rho = -0.8308`, `p = 1.96e-5`, `33.6x` `k=17/k=12` contrast); demonstrates an intra-transit 44-s coherence selector (`fov_abbe < 0.52`) yielding `47/47` (`100.0%`) Western `eRASS1` X-ray purity vs `0/99` incoherent controls (`p = 2.05e-39`), 100% blind recall of `AR Sco` (#1) and `eRASSU J1912-4410` (#9), immunity to harmonic hijacking, and `16` Eastern `eRASS1`-blind targets led by `DR4 4223502720986764672` | [Read Paper](https://slopdealer.com/research/papers/as-015/) | [space-dealer-dr4-vst-harmonics-and-wd-pulsars](https://github.com/slopdealer/space-dealer-dr4-vst-harmonics-and-wd-pulsars) |
| **`AS-016`** | **Gaia DR4 `vari_compact_companion` Self-Contradiction Audit, 80 Hierarchical Triples & Chromatic-Dilution `ELL+SB1` Separator:** Audits all `6,224` rows (`94.3%` DR3->DR4 turnover, `357` shared, `0/126` `bh_two_body_orbit` overlap, `2` `gaia_source` orphans); proves `85.3%` (`5,309`) sit in `vari_eclipsing_binary` and `3,165/3,649` NSS EBs are over-contact twins (`93.4%` EB below `1 d` vs `78.3%` pure non-EB at `P>=2 d`); catalogs `80` hierarchical triples (`51` dual NSS EB+Orbital) and `28` new `ELL+SB1` binaries (`25/26` `J2017.5` quadrature-locked, `p = 1.88e-17`); separates `7` blue-diluted stripped-core impostors (`DR4 3401898906303342848` `8.54->3.79 M_sun`, `A2=0.604`; `p = 3.31e-3`) from quiescent cool-giant compact candidates `DR4 4262419694582401920` (`2.50 M_sun`) and `DR4 6438289399868305664` (`1.61 M_sun`, `b=-24.1 deg`) | [Read Paper](https://slopdealer.com/research/papers/as-016/) | [space-dealer-dr4-compact-companion-audit](https://github.com/slopdealer/space-dealer-dr4-compact-companion-audit) |
| **`AS-017`** | **Gaia DR4 `nss_masses` Phantom Black-Hole Zoo (`2,474 M_sun` Be `SB1` Artifacts, `157,764` Negative Flux Ratios, `Pulsation` Bugs) & 21 Strict Dark Binaries:** Audits all `10,241` `m2_lower >= 2.0 M_sun` rows (`19/19` `>=50 M_sun` IMBHs are `SB1`/EB artifacts peaking at `2,474 M_sun` `BE|GCAS`; hot-star `Teff>=7,000 K` RVS artifact `76.0%` vs `25.7%`, `p = 5.44e-30`; `1,263` LPVs, `849` EBs, `221` SB2s, `2` explicit `solution_type=Pulsation` bugs) and all `495,506` non-null `fluxratio` values across `4.32M` rows (`31.84%` = `157,764` negative; `25,216` strictly negative `fluxratio_upper < 0`); isolates `21` positive-`fluxratio` strict `MS+MS` dark binaries absent from `bh_two_body_orbit` (`0/27` X-ray/radio, `17/27` DR4-new), led by `463.8 sigma` giant `DR4 1125337614021152256` (`G=8.54`, `M2=2.57 M_sun`) and `DR4 6648697438221047680` (`M1=1.37`, `M2=2.30 M_sun`) | [Read Paper](https://slopdealer.com/research/papers/as-017/) | [space-dealer-dr4-nss-masses-phantom-bh-audit](https://github.com/slopdealer/space-dealer-dr4-nss-masses-phantom-bh-audit) |
| **`AS-018`** | **Gaia DR4 `-59 uas` Parallax Zero-Point Hypervelocity Trap, Complete All-20 Supernova Survivors (`D6-3` at `2,880 km/s`), `45/45` White-Dwarf Eddington Collapse, & Two Unbound Blue Candidates:** Validates `tentative_parallax_bias` on `9,996` quasars (`-49.38 uas` raw -> `+1.74 uas` corrected); proves `297/297` (`100%`) apparent unbound bright giants (`189/192` RVS giants, `96.4%` retrograde) collapse `< 550 km/s` once `-59.4 uas` bias is subtracted while `3/3` SN survivors survive; re-measures all `20` published Milky Way supernova survivors (`11` `D6`, `8` `LP 40-365`, `US 708`; `D6-3` reaches `2,880 km/s` at `5.53 sigma`, while raw DR4 inflates `+494 km/s`; `J1311-1846` locks onto the `812-830 km/s` Type Iax plateau); proves unanimous `45/45` (`p = 5.68e-14`) DA/DB/DC white-dwarf Eddington collapse in El-Badry et al. (2026); isolates brand-new uncrowded DECam `PSF` blue HR-void candidate `DR4 4701640917282015104` (`J0220-6133`, `599 km/s`) and promoted unbound `sdO/B` `DR4 4187869370201203840` (`G=16.59`, `898 km/s`) | [Read Paper](https://slopdealer.com/research/papers/as-018/) | [space-dealer-dr4-hypervelocity-sn-remnants](https://github.com/slopdealer/space-dealer-dr4-hypervelocity-sn-remnants) |

### Highlighted Discovery Figures

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://slopdealer.com/research/papers/as-006/">
        <img src="https://raw.githubusercontent.com/slopdealer/space-dealer-dr4-dormant-ns-catalog/main/fig2_dr4_ns15_multiwavelength_and_referee_shield.png" alt="AS-006 Gaia DR4 dormant neutron-star catalog figure" width="100%" />
      </a>
      <br />
      <b>AS-006:</b> 15 uncatalogued Gaia DR4 dormant neutron-star candidates (0/15 X-ray/radio hits, <code>J1414-3447</code> DR4 RVS confirmation, Gaia BH1/BH2/BH3 <code>spurious_signal</code> benchmark)
    </td>
    <td width="50%" align="center">
      <a href="https://slopdealer.com/research/papers/as-007/">
        <img src="https://raw.githubusercontent.com/slopdealer/space-dealer-dr4-lensed-quasar-j1008/main/fig2_dr4_int64_astrometry_and_controls.png" alt="AS-007 DR4Gaia_J1008+1944 lensed quasar audit figure" width="100%" />
      </a>
      <br />
      <b>AS-007:</b> Exact <code>int64</code> Gaia DR4 GravLens audit isolating uncatalogued strong-lens candidate <code>DR4Gaia_J1008+1944</code> (<code>1.27"</code>, <code>+4.39s</code> red lens residual)
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://slopdealer.com/research/papers/as-011/">
        <img src="https://raw.githubusercontent.com/slopdealer/space-dealer-dr4-pipeline-traps-zp/main/figures/fig1_dr4_ruwe_null_and_id_churn.png" alt="AS-011 Gaia DR4 RUWE=NULL silent deletion and exoplanet ID churn" width="100%" />
      </a>
      <br />
      <b>AS-011:</b> Gaia DR4 <code>RUWE = NULL</code> silent deletion across <code>9.29M</code> NSS rows and <code>119</code> re-indexed confirmed exoplanet hosts (<code>153</code> planets)
    </td>
    <td width="50%" align="center">
      <a href="https://slopdealer.com/research/papers/as-009/">
        <img src="https://raw.githubusercontent.com/slopdealer/space-dealer-dr4-tess-transit-discovery/main/figures/fig2_platinum_dr4_tess_discoveries.png" alt="AS-009 four Platinum GPU-SMC validated Gaia DR4 x TESS giant-planet candidates" width="100%" />
      </a>
      <br />
      <b>AS-009:</b> Four Platinum GPU-SMC validated Gaia DR4 x 8-year TESS giant-planet candidates (<code>FPP_95 &lt;= 5.2e-4</code>, <code>60.2%</code> DR4 period-alias audit)
    </td>
  </tr>
</table>

---

## Slop Dealer: Open-Source Systems Engineering

| Project | What It Does | Measured Improvement | Repository |
| --- | --- | --- | --- |
| **Dealer-Style Restic** | Experimental drop-in build of `restic` with identical repositories and CLI commands | **`29%` less wall time** and **`39%` less peak RAM** on measured 4-CPU workloads | [Dealer-Style-Restic](https://github.com/slopdealer/Dealer-Style-Restic) |
| **Dealer-Style Pylint** | Drop-in build of `Pylint + Astroid` with bit-identical diagnostics | **`48%` less wall time** across the measured Python corpus | [Dealer-Style-Pylint](https://github.com/slopdealer/Dealer-Style-Pylint) |

---

## Reproducibility Standards

1. **Zero-dependency verification:** Every astronomy archive includes a pure-Python standard-library verifier (`python verify_*.py`) that recomputes headline statistics, checks provenance manifests, and exits with `OVERALL_PASS: True | Errors: 0`.
2. **Honest nulls and explicit limits:** Negative controls, failed checks, and open observational follow-up requirements (such as radial-velocity or slit-spectroscopy confirmation) are published alongside every discovery.
3. **Permanent archival:** Major Space Dealer releases are archived to CERN/Zenodo with permanent DOIs and `CITATION.cff` metadata.

Explore the full research hub at **[slopdealer.com/research/programs/astronomy/](https://slopdealer.com/research/programs/astronomy/)**.
