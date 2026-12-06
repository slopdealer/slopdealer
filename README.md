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

## Space Dealer: Published Astronomy Releases (8 Open-Data Studies)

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
      <a href="https://slopdealer.com/research/papers/as-008/">
        <img src="https://raw.githubusercontent.com/slopdealer/space-dealer-dr4-tess-self-lensing/main/fig1_dr4_tess_census_eb_and_limits.png" alt="AS-008 Gaia DR4 x TESS self-lensing census figure" width="100%" />
      </a>
      <br />
      <b>AS-008:</b> 117-star Gaia DR4 <code>J2017.5</code> ephemeris proof, <code>66-77%</code> luminous-EB contamination in <code>nss_masses</code>, and 375-star PLATO self-lensing catalog
    </td>
    <td width="50%" align="center">
      <a href="https://slopdealer.com/research/papers/as-005/">
        <img src="https://raw.githubusercontent.com/slopdealer/space-dealer-dr4-cold-jupiter-coplanarity/main/fig1_fullsky_coplanarity_and_debiasing.png" alt="AS-005 Gaia DR4 full-sky cold-Jupiter 3D coplanarity figure" width="100%" />
      </a>
      <br />
      <b>AS-005:</b> Full-sky Gaia DR4 3D coplanarity across <code>n = 45</code> substellar hosts (<code>5.96 sigma</code> debiased, <code>80 M_Jup</code> boundary)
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
