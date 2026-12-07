# RomanArtifactLens

RomanArtifactLens builds a **candidate-level evidence packet** for one position in a Roman Wide Field Instrument image. Given a calibrated L2 exposure, or a clearly marked synthetic test image, plus a catalogue of positions, it reports the data-quality bits under that position, the local background, and what cannot be concluded.

It does not decide that a source is real, instrumental, cosmic-ray, extragalactic, or new. A DQ flag records a pipeline or reference-file condition. A pixel with no flag is not automatically clean.

The click-by-click path for the first public commissioning files is [Analysing the first Roman data](#analysing-the-first-roman-data).

## Five-minute tutorial

Python 3.11 or 3.12. No account, API key, or network is required for the synthetic demo.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

romanartifactlens demo --out build/demo
romanartifactlens inspect examples/synthetic_image.npz
romanartifactlens flags examples/synthetic_image.npz --x 62 --y 41
romanartifactlens analyze examples/synthetic_image.npz \
  --catalog examples/candidates.csv --radius-px 12 --out reports/demo
romanartifactlens report reports/demo --format html
romanartifactlens doctor
```

`build/demo/reports/index.html` and `examples/review/index.html` are the same kind of packet. Both are **SYNTHETIC_TEST** scenes generated with seed `20261016`. They are not Roman observations.

Open `examples/review/index.html`. The four candidates are:

| Candidate | Fixture label | Review status | What the packet actually shows |
| --- | --- | --- | --- |
| `clean-01` | clean point source | `NO_FLAGGED_CONCERNS_IN_AVAILABLE_CHECKS` | No DQ bits in the aperture. PSF comparison is `NOT_EVALUATED`. This is not a confirmation that the source is astrophysical. |
| `jump-01` | jump-flag overlap | `REVIEW_RECOMMENDED` | `JUMP_DET` covers about 2.9% of the aperture pixel centers. The flag does not prove a cosmic ray. `DO_NOT_USE` is absent on this source. |
| `edge-01` | edge and invalid mask | `REVIEW_RECOMMENDED` | Part of the aperture is off the image. `DO_NOT_USE` covers about 15% of the on-image aperture. |
| `spike-01` | single-pixel spike, no jump flag | `REVIEW_RECOMMENDED` | Morphology heuristic `RAL-MORPH-010`. There is no `JUMP_DET` bit. The program does not call it a cosmic ray. |

Pixel `(x=62, y=41)` is not one of those sources. Its DQ value is `1031`, which is `DO_NOT_USE | SATURATED | JUMP_DET | DEAD`.

## Install

```bash
pip install -e ".[dev]"      # synthetic NPZ, tests, ruff
pip install -e ".[roman]"    # roman_datamodels, asdf, gwcs
pip install -e ".[psf]"      # optional STPSF; not used unless --psf stpsf
```

Core libraries are NumPy, SciPy, Astropy, Matplotlib, and Photutils. The synthetic path does not import `roman_datamodels`.

## Commands and exit codes

| Code | Meaning |
| --- | --- |
| 0 | The command finished and wrote its outputs. Individual checks may still be `NOT_EVALUATED`. |
| 1 | Unexpected internal failure. |
| 2 | Invalid inputs: missing coordinates, bad shapes, synthetic units that pretend to be calibrated. |
| 3 | Unsupported datamodel or a requested data level that does not match the file. |
| 4 | A requested optional reader is not installed (`--require roman`, `--psf stpsf` with metadata present but no STPSF). |
| 5 | `--strict`, and a candidate is `INSUFFICIENT_EVIDENCE`, DQ is missing, or a requested PSF adapter did not measure a model. |

An unrequested PSF check stays `NOT_EVALUATED` and does not by itself change the exit code. `--strict` does not treat that gap as a failure.

`inspect` prints shapes, dtypes, level, units, WCS presence, and the DQ dictionary source. It does not print the science array.

## What a packet contains

For each candidate:

* science cutout in the file's numeric values (`cutout_science.npy` and `.csv`) and a separate asinh display
* DQ overlay (red `DO_NOT_USE`, orange `JUMP_DET`, gold `SATURATED`, purple any other set bit)
* uncertainty cutout when an error array exists
* an evidence list whose `kind` is one of `OBSERVED_FLAG`, `DERIVED_METRIC`, `HEURISTIC_WARNING`, `SIMULATED_EXPECTATION`, `NOT_EVALUATED`, `UNAVAILABLE`
* overall status `NO_FLAGGED_CONCERNS_IN_AVAILABLE_CHECKS`, `REVIEW_RECOMMENDED`, or `INSUFFICIENT_EVIDENCE`

There is no `artifact_probability`. The statuses `CONFIRMED_REAL` and `CONFIRMED_ARTIFACT` are not used.

The manifest records input SHA-256 hashes, software versions, the flag dictionary, the coordinate convention, and the analysis settings.

## Data that v0.1 will read

* A `.npz` whose `declaration` is exactly `SYNTHETIC_TEST`, with a `synthetic_*` or `dimensionless` unit string.
* A Roman ASDF file that `roman_datamodels` opens as an `ImageModel` (L2) or a `MosaicModel` (L3, DQ not treated as L2).

Generic ASDF is rejected. L1 ramps are rejected. An L3 mosaic without a DQ array is `INSUFFICIENT_EVIDENCE`, not a clean image.

Catalogue columns may be `candidate_id` / `label` / `id` and `x`,`y` or `x_centroid`,`y_centroid`, or `ra`,`dec` when a WCS exists. Pixel coordinates are **0-based pixel centers**, `x` = column, `y` = row.

NGRST-style `anomaly_score` is stored and not interpreted. The private NGRST-Discovery-Toolkit repository was not readable here, so that alias list is unverified. See [docs/prior-art-audit.md](docs/prior-art-audit.md).

## Roman L2 status

The reader was exercised on `roman_datamodels` 1.2.0 and on the STScI SOC **simulation** tutorial file `r0003201001001001004_0001_wfi01_f106_cal.asdf` (not an observatory exposure). The science array did not carry a single unit, so the tool does not label it DN/s or MJy/sr. Details and the memory measurement are in [docs/roman-integration.md](docs/roman-integration.md).

```bash
romanartifactlens analyze data/roman_l2.asdf \
  --catalog data/candidates.csv --data-level L2 --out reports/roman
```

Use that command only with a file you actually have. This repository does not ship Roman data.

## Analysing the first Roman data

Checked on 7 December 2026. The commands in this section were run on Linux with CPython 3.12.3, from this repository at `89b55c2`, with the `dev` and `roman` extras installed. That environment resolved `roman_datamodels` 1.2.0, `asdf` 6.0.0, `gwcs` 1.0.3, and `rad` 1.2.1. Windows 11 was not used. The PowerShell lines are the same program with the Windows virtual-environment path.

Use a separate virtual environment for this repository, for [NGRST-Discovery-Toolkit](https://github.com/Plygonality/NGRST-Discovery-Toolkit), and for [RomanRecover](https://github.com/Plygonality/RomanRecover). `ngrst` 0.2.0 pins `roman-datamodels==1.1.0`. This package's `roman` extra requires `roman_datamodels>=1.2.0,<1.3`. On 7 December 2026 the ecosystem audit recorded `ResolutionImpossible` for a joint install of `ngrst==0.2.0` and `romanartifactlens[roman]==0.1.0`. PyPI's current `roman-datamodels` release that day was 1.2.0 (15 October 2026). This session installed this package's `roman` extra, which resolved `roman_datamodels` 1.2.0, and then `astroquery` 0.4.12 in that same environment. It did not install `ngrst`.

### What is trustworthy today

On a file this program can open, the following behaviour is what the code and the checks below actually do:

* A synthetic `.npz` is accepted only when `declaration` is the string `SYNTHETIC_TEST`. The demo below is that kind of file, seed `20261016`. It is a software test.
* `roman_datamodels` 1.2.0 opens an `ImageModel` as L2 and a `MosaicModel` as L3. A generic ASDF tree and an L1 ramp are rejected (exit 3). A missing DQ array is left missing. An L3 file without DQ is `INSUFFICIENT_EVIDENCE`. It is not filled with zeros.
* With the `roman` extra installed, DQ names come from `roman_datamodels.dqflags.pixel`. `doctor` reported a snapshot match and 31 flags.
* Science units are taken from an attached array unit. On `ImageModel.create_fake_data` (32 by 32, 11,523 bytes) the unit was null. The schema allows `DN / s` or `MJy / sr`. The program did not stamp either one onto the array. `observatory_product` was false. That fake is a library fixture. Its metadata can say `origin` `STSCI/SOC` because the library writes that field. It is not an observatory exposure.
* The packet does not contain `CONFIRMED_REAL`, `CONFIRMED_ARTIFACT`, or an artefact probability. `REVIEW_RECOMMENDED` asks a person to look at the checks that fired.

These results are not a measurement of Roman commissioning data:

* No MAST file was opened. The search in the astroquery section returned HTTP 401. No on-orbit exposure has been opened by this repository. The only full-size Roman-format file previously opened here is the STScI SOC simulation named in [docs/roman-integration.md](docs/roman-integration.md), and this session did not download it again.
* `RAL-MORPH-010` flags a one-pixel segment. On an undersampled image, an ordinary star can be one pixel. The warning is a review flag. The text from `explain-diagnostic` is quoted below. Fixes A1 to A4 and B2 do not change this rule.
* A catalogue written by current `ngrst-discover` is not a reliable source list on a Roman file until fixes A1 to A4 merge. On toolkit `main` as read on 7 December 2026, `src/ngrst/io.py` still does all of the following: a failed `roman_datamodels.open` falls through to a generic ASDF reader; a missing DQ array is replaced with zeros; every nonzero DQ bit is masked; the `err` array is loaded and is not the uncertainty used for the catalogue SNR; the run record stores no SHA-256, product level, or units. There was no open pull request for A1 to A4 on that repository.
* `romanrecoverer run --detector ngrst-discover` on a toolkit NPZ still fails on RomanRecover `main` (`22d764d`). See the handoff section. There was no open pull request for fix B2.

The `romanartifactlens` command lines in this guide are the ones on this repository's `main`. A1 to A4 and B2 do not add or remove those flags. After B2 merges, the `romanrecoverer run` command below is intended to write `metrics.json` for a toolkit NPZ instead of exiting 2. After A1 to A4 merge, `ngrst-discover` will change its reader and its DQ mask. Those new flags are not on toolkit `main` today, so this guide does not name them. Run `ngrst-discover --help` again after that merge.

### Install on Windows 11

1. Open <https://www.python.org/downloads/windows/>. This repository's CI runs on Python 3.11 and 3.12. Install the 64-bit Windows installer for Python 3.12.
2. Run the installer. On the first screen, check "Add python.exe to PATH", then choose "Install Now".
3. Close and reopen PowerShell. `py -3.12 --version` should print a 3.12 version.
4. Install Git for Windows from <https://git-scm.com/download/win> if `git` is not already a command. Close and reopen PowerShell after that installer.
5. In PowerShell, create a folder that is only for this repository and clone it. The prompt below is PowerShell, and the current directory is that folder:

```powershell
cd $HOME\src
git clone https://github.com/Plygonality/RomanArtifactLens.git
cd RomanArtifactLens
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -U pip
python -m pip install -e ".[dev,roman]"
```

If PowerShell refuses `Activate.ps1`, run this in the same window and then run the activate line again. It applies only to that window:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Pip is finished when it prints `Successfully installed` and the list includes `romanartifactlens` and `roman_datamodels`. In this session those versions were `romanartifactlens-0.1.0` and `roman_datamodels-1.2.0`.

Stay in this folder, with `(.venv)` visible, for every later command. `astroquery` is not a dependency of this package. Install it in this same environment only when you reach the MAST script:

```powershell
python -m pip install "astroquery==0.4.12"
```

Do not install `ngrst` or `romanrecoverer` into this environment.

### macOS and Linux

The same steps, from the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -e ".[dev,roman]"
python -m pip install "astroquery==0.4.12"
```

`python3` must be 3.11 or 3.12. This session used 3.12.3.

### Check the install

Run this from the repository root:

```bash
romanartifactlens doctor
```

With the `roman` extra installed, this session printed:

```text
romanartifactlens 0.1.0 on Python 3.12.3
synthetic_npz: available. Core reader. Requires declaration SYNTHETIC_TEST.
roman_asdf: available. ImageModel is L2. MosaicModel is L3 and is not treated as L2. Generic ASDF is rejected.
stpsf: not installed. Used only with --psf stpsf and filter/detector metadata. Failures are NOT_EVALUATED.
romancal: not installed. Not required. This package does not run the calibration pipeline.
romanisim: not installed. Not required. Synthetic NPZ fixtures are not romanisim products.
DQ dictionary: roman_datamodels.dqflags.pixel (snapshot match: True, 31 flags)
Plygonality/NGRST-Discovery-Toolkit was not accessible (HTTP 404 for this credential). Catalogue aliases for label, x_centroid, and y_centroid are implemented and unverified against the live package.
doctor does not download MAST, CRDS, or STPSF data files.
```

The HTTP 404 sentence is what the program prints. The toolkit repository was readable from GitHub on 7 December 2026, and its column names are quoted in the handoff section. The printed sentence has not been updated. `doctor` does not download MAST or CRDS files. Exit code 0 means the report was printed. `roman_asdf: not installed` means the `roman` extra is missing. Install it before opening an ASDF file.

### Practice on the file this repository ships

This path needs no network and no MAST file. Run it from the repository root. It writes under `build/demo` and `reports/demo`, which are gitignored.

```bash
romanartifactlens demo --out build/demo
```

Printed here:

```text
SYNTHETIC_TEST demo written to build/demo
image: build/demo/synthetic_image.npz
catalog: build/demo/candidates.csv
report: build/demo/reports/index.html
This scene is not a Roman observation.
```

```bash
romanartifactlens inspect examples/synthetic_image.npz
```

Printed here, with `roman_datamodels` 1.2.0 installed. `inspect` does not print the science array. A machine without the `roman` extra reports `flag_dictionary.source` as `documented_snapshot`, `package_version` as null, and `snapshot_matches_installed` as null. The rest of this object stays the same.

```text
{
  "data_level": "SYNTHETIC",
  "dataset_kind": "SYNTHETIC_TEST",
  "declaration": "SYNTHETIC_TEST",
  "dq2_present": false,
  "dq_present": true,
  "err_present": true,
  "flag_dictionary": {
    "n_flags": 31,
    "package_version": "1.2.0",
    "snapshot_matches_installed": true,
    "source": "roman_datamodels.dqflags.pixel"
  },
  "meta": {
    "arrays": {
      "data_level": {
        "dtype": "<U9",
        "shape": []
      },
      "declaration": {
        "dtype": "<U14",
        "shape": []
      },
      "dq": {
        "dtype": "uint32",
        "shape": [
          128,
          128
        ]
      },
      "err": {
        "dtype": "float32",
        "shape": [
          128,
          128
        ]
      },
      "notes": {
        "dtype": "<U113",
        "shape": []
      },
      "science": {
        "dtype": "float32",
        "shape": [
          128,
          128
        ]
      },
      "seed": {
        "dtype": "int64",
        "shape": []
      },
      "uncertainty_model": {
        "dtype": "<U24",
        "shape": []
      },
      "units": {
        "dtype": "<U16",
        "shape": []
      },
      "wcs_cd": {
        "dtype": "float64",
        "shape": [
          2,
          2
        ]
      },
      "wcs_crpix": {
        "dtype": "float64",
        "shape": [
          2
        ]
      },
      "wcs_crval": {
        "dtype": "float64",
        "shape": [
          2
        ]
      }
    },
    "format": "npz",
    "notes": "SYNTHETIC_TEST generated by romanartifactlens.fixtures. Not a Roman exposure. Not a calibrated detector artefact.",
    "roman_validation": "not_applicable_synthetic_test",
    "seed": 20261016
  },
  "note": "inspect does not print the science array.",
  "path": "examples/synthetic_image.npz",
  "shape": [
    128,
    128
  ],
  "uncertainty_model": "synthetic_gaussian_sigma",
  "units": "synthetic_counts",
  "units_note": "Units come from the synthetic file. They are not Roman-calibrated units.",
  "var_flat_present": false,
  "var_poisson_present": false,
  "var_rnoise_present": false,
  "wcs": true
}
```

Pixel `(62, 41)` is not one of the four catalogue rows. Its DQ value is 1031.

```bash
romanartifactlens flags examples/synthetic_image.npz --x 62 --y 41
```

```text
{
  "central_pixel": {
    "x": 62,
    "y": 41
  },
  "components": [
    {
      "bit": 0,
      "name": "DO_NOT_USE",
      "policy": "EXCLUSION",
      "value": 1
    },
    {
      "bit": 1,
      "name": "SATURATED",
      "policy": "EXPOSURE_CONDITION",
      "value": 2
    },
    {
      "bit": 2,
      "name": "JUMP_DET",
      "policy": "EXPOSURE_CONDITION",
      "value": 4
    },
    {
      "bit": 10,
      "name": "DEAD",
      "policy": "DETECTOR_REFERENCE",
      "value": 1024
    }
  ],
  "flag_dictionary_source": "roman_datamodels.dqflags.pixel",
  "flags": [
    "DO_NOT_USE",
    "SATURATED",
    "JUMP_DET",
    "DEAD"
  ],
  "raw_dq": 1031,
  "science": 10.090099334716797,
  "unknown_bits": [],
  "x": 62.0,
  "y": 41.0
}
```

```bash
romanartifactlens analyze examples/synthetic_image.npz \
  --catalog examples/candidates.csv --radius-px 12 --out reports/demo
romanartifactlens report reports/demo --format html
```

Each command printed `Wrote reports/demo/index.html` and exited 0. `report` rebuilds the HTML from the directory `analyze` already wrote. `reports/demo/evidence_table.csv` was:

```text
candidate_id,x,y,ra_deg,dec_deg,overall_review_status,central_flags,do_not_use_fraction,background,background_status,significance,significance_status,isolated_pixel_heuristic,href
clean-01,40.0,64.0,10.0007641387,-19.9999847206,NO_FLAGGED_CONCERNS_IN_AVAILABLE_CHECKS,,0.0,10.016925811767578,MEASURED,187.7917786271605,MEASURED,False,candidates/clean-01/review.html
jump-01,96.0,40.0,9.9989432075,-20.0007180524,REVIEW_RECOMMENDED,JUMP_DET,0.0,9.991944789886475,MEASURED,100.78692107220111,MEASURED,False,candidates/jump-01/review.html
edge-01,1.0,96.0,10.0020322711,-19.9990069329,REVIEW_RECOMMENDED,DO_NOT_USE,0.15234375,10.007894515991211,MEASURED,112.30777811545464,MEASURED,False,candidates/edge-01/review.html
spike-01,80.0,100.0,9.9994634808,-19.9988847214,REVIEW_RECOMMENDED,,0.0,10.0,MEASURED,499.9999925494195,MEASURED,True,candidates/spike-01/review.html
```

`spike-01` has `isolated_pixel_heuristic` true. That is `RAL-MORPH-010` on a fixture built as one bright pixel. The same command on `examples/ngrst_candidates.csv` (a hand-written file in this repository, using `label`, `x_centroid`, `y_centroid`) wrote the same four statuses. It is not a catalogue produced by `ngrst-discover`.

```bash
romanartifactlens explain-diagnostic RAL-MORPH-010
```

```text
RAL-MORPH-010: Heuristic: one pixel dominates the local excess. This can be raised without a JUMP_DET flag. It is not a cosmic-ray classification.
```

### Find a commissioning dataset

NASA's 17 November 2026 media advisory schedules the first-image livestream for 3:30 p.m. EST on 7 December 2026 (21:30 in Brussels). Those images are the public reveal. The files this program reads are archive products.

STScI's 4 December 2026 "This Week in Roman" note, on <https://outerspace.stsci.edu/spaces/romaninfo/pages/246974426/Announcements>, says the Roman data archive opens on 8 December 2026 and that all commissioning data collected to date will be accessible. Science operations start by 1 January 2027. The same note says some commissioning observations were taken before focus, without fine guiding, or before attitude control was optimised, and that the recommended use is familiarisation and pipeline testing. It says STScI will publish a curated list of datasets, with the state of the observatory during those observations, and that observations not on that list are not recommended. Start from that list. On 7 December 2026 the announcement page did not contain a separate URL for the list. Use the announcement page, and the list once STScI links it.

The Roman archive in MAST is described at <https://roman-docs.stsci.edu/data-handbook/accessing-wfi-data/the-roman-archive-in-mast>. Data levels and filenames are at <https://roman-docs.stsci.edu/data-handbook/wfi-data-levels-and-products>.

One exposure is 18 L2 files, one per detector (`WFI01` through `WFI18`). This program reads one file at a time. An L2 science array in the handbook is 4088 by 4088. The SOC simulation used previously in this repository is 204,787,760 bytes, so plan for a large download for a single detector. This session did not re-download that simulation.

Handbook filename pattern for L1 and L2, retrieved 7 December 2026. The leading `r` marks a Roman WFI product. `pppppccaaasssooovvv` is the visit identifier (program, execution plan, pass, segment, observation, visit). `eeee` is the exposure number within the visit. `NN` is the detector, 01 to 18. The filter is lowercase.

| Level | Pattern | Handbook example |
| --- | --- | --- |
| L1 ramp | `rpppppccaaasssooovvv_eeee_wfiNN_filter_uncal.asdf` | suffix `_uncal.asdf` |
| L2 rate image | `rpppppccaaasssooovvv_eeee_wfiNN_filter_cal.asdf` | `r0012301008002013005_0005_wfi06_f184_cal.asdf` |
| L3 mosaic | `rppppp_prdr_subset_skycell_element_coadd.asdf` | `r00186_p_v01004007001012_10m6x2y50_f184_coadd.asdf` |
| L4 catalogue | same L3 root with `_cat.parquet` | `r00186_p_v01004007001012_10m6x2y50_f184_cat.parquet` |

This program analyses an L2 `_cal.asdf` (`ImageModel`) or, with weaker DQ evidence, an L3 `_coadd.asdf` (`MosaicModel`). It rejects `_uncal.asdf` ramps. It does not read an L4 parquet catalogue as an image. Guide-window files (`_gw.asdf`, `_face.asdf`) are L1 products and are rejected.

#### Portal

1. Open <https://mast.stsci.edu/search/ui/#/roman>. On 7 December 2026 the page title was "MAST Roman WFI Search", and the page said the form is used for Roman testing and commissioning and that data search is limited to authorized users. It pointed unauthorized readers to `archive@stsci.edu`.
2. The Roman Archive Manual page "Web Search Forms", last updated 30 September 2026, still says some of these interfaces do not yet contain Roman data during commissioning, and that pre-launch and commissioning data are access-restricted. That page is older than the 4 December announcement. This guide does not know whether the restriction lifts by itself on 8 December.
3. When the form accepts a search, the fields documented on "Roman WFI Search Components" (updated 4 December 2026) are Dataset Category, Dataset ID, Data Release, Exposure Time, Exposure Type, Observed Date, Optical Element, Principal Investigator, Program Category, and Program ID. The data-levels article's figure caption also names Object Name and the buttons "clear form", "search", and "show API query".
4. Search for a Dataset ID copied from the curated list. The MAST column service, queried in this session, lists `dataset_category` value `detector` for a single-detector file, `exposure_type` value `WFI_IMAGE` for an imaging exposure, and `productLevel` value `2` for a calibrated rate image. Use those fields to narrow a curated-list search. A search that is not tied to the curated list returns files STScI has said are not recommended.
5. Download one file whose name ends in `_cal.asdf`. The data-levels article says the portal can return a zip or a curl script. This session did not complete a portal search, so the results-page button labels were not observed. The API call below received HTTP 401, which matches the authorized-users notice.

#### astroquery

`astroquery` 0.4.12 is the current PyPI release (30 November 2026). Its documentation lists the Roman WFI mission name as `roman` (also `roman_spectra` and `roman_cgi`). The unreleased development docs list `roman_wfi` instead. On 7 December 2026, `MastMissions.available_missions` against the live MAST docs page returned `roman` and did not return `roman_wfi`. Use `roman`.

Column names below are from `https://mast.stsci.edu/search/util/api/v0.1/column_list?mission=roman`, retrieved in this session. `productLevel` is a string: `1` uncalibrated ramps, `2` calibrated rate images, `3` mosaics, `4` catalogues. `filename` is not a search column. It is a field on the product list, in the Roman OpenAPI schema `RomanDatasetProduct`.

Save this as `find_one_l2.py` in the repository root and run `python find_one_l2.py` with the virtual environment active. The query block is what this session ran.

```python
from astroquery.mast import MastMissions

missions = MastMissions(mission="roman")
print(missions.available_missions)
table = missions.query_criteria(
    productLevel="2",
    dataset_category="detector",
    exposure_type="WFI_IMAGE",
    limit=5,
    select_cols=[
        "fileSetName",
        "productLevel",
        "optical_element",
        "detector",
        "access",
        "exposure_type",
    ],
)
table.pprint(max_width=-1)
```

This session printed:

```text
available_missions: ['hst', 'hsla', 'jwst', 'classy', 'ullyses', 'roman', 'roman_spectra', 'all_missions', 'iue', 'roman_cgi', 'tess']
HTTPError: 401 Client Error: Unauthorized for url: https://mast.stsci.edu/search/roman/api/v0.1/search
```

No rows came back, so the filter values were not confirmed against a result table. The request did reach the Roman search endpoint. When that call returns a table, keep a row whose `access` is `PUBLIC` and whose `fileSetName` is on the curated list, then list products and keep one L2 file. This second half was not executed, because there was no table. `filename` and `file_suffix` are fields in the product schema. A live Roman product row was not seen, so the stored `file_suffix` text (`cal` or something else) is unverified. Filter the filename string:

```python
import numpy as np

products = missions.get_product_list(table)
names = np.asarray(products["filename"], dtype=str)
l2 = products[np.char.endswith(names, "_cal.asdf")]
if len(l2) == 0:
    raise SystemExit("No product filename ended in _cal.asdf. Print products.colnames and stop.")
manifest = missions.download_products(l2[:1], download_dir="data", flat=True)
print(manifest)
```

`download_products` is the documented download method. By default it writes a `mastDownload` tree. `flat=True` writes the file directly under `download_dir`. One L2 file is enough. Do not download all 18 detectors to try the tool.

### Run this program on that L2 file

Put the downloaded file somewhere you can name, for example `data\r0012301008002013005_0005_wfi06_f184_cal.asdf`. The name in the handbook example is a pattern example. Use the name you actually downloaded. From the repository root:

```bash
romanartifactlens inspect data/r0012301008002013005_0005_wfi06_f184_cal.asdf --data-level L2
```

Exit 0 prints one JSON object. On an `ImageModel` the fields to read are `data_level` (`L2`), `dataset_kind` (`ROMAN_L2`), `shape`, `units`, `units_note`, `dq_present`, `err_present`, and `meta.observatory_product`. In the library-fake check, `observatory_product` was false even though the file opened, and `units` was null. Exit 3 means the file is not an `ImageModel` or the `--data-level` does not match. Exit 4 means the `roman` extra is not installed.

This program does not detect sources. You supply positions. Pixel coordinates are 0-based pixel centers, `x` column, `y` row. A placeholder in the middle of a 4088 by 4088 array is only a place to test the reader. It is not a detected source. Create `data/one_position.csv`:

```text
candidate_id,x,y
source-01,2044,2044
```

```bash
romanartifactlens analyze data/r0012301008002013005_0005_wfi06_f184_cal.asdf \
  --catalog data/one_position.csv --data-level L2 --radius-px 8 --out reports/roman
```

The default radius is 8 pixels when `--radius-px` is omitted. This session ran the same command on the 32 by 32 library fake, with a one-row catalogue at `(16, 16)`. It printed `Wrote /tmp/fake-report/index.html` and exited 0. Photutils also warned that no sources were found in that cutout. The one row was `REVIEW_RECOMMENDED`, with `significance_status` `INVALID` and background `0.0`. That is a library fixture, not a commissioning exposure. On the synthetic scene, the same command's stdout is only the `Wrote ...` line. The table is on disk.

`romanartifactlens flags <file> --x <column> --y <row>` prints the DQ bits at one pixel, as in the synthetic example.

### Where the outputs land, and how to read them

`--out` is the directory you named. For the synthetic run it is `reports/demo`. For the L2 command above it is `reports/roman`. Both contain the same kinds of files:

| Path | What it is |
| --- | --- |
| `index.html` | One page for every candidate. Open it in a browser. |
| `evidence_table.csv` and `evidence_table.ecsv` | One row per candidate. The CSV from the synthetic run is printed above. |
| `manifest.json` | Schema version, command line, package versions, input path, size, SHA-256, DQ dictionary, and settings. |
| `candidates/<id>/evidence.json` | The checks for that position. `overall_review_status` is the summary. Each item has `code`, `kind`, and `status`. |
| `candidates/<id>/review.html` | The same packet with the cutout images embedded. |
| `candidates/<id>/cutout_science.npy` and `.csv` | The numeric cutout, in the file's own values. |
| `candidates/<id>/cutout_science.png` | A display stretch. The colour scale is not the data. |
| `candidates/<id>/cutout_display_dq.png` | DQ overlay: red `DO_NOT_USE`, orange `JUMP_DET`, gold `SATURATED`, purple any other set bit. |
| `candidates/<id>/cutout_uncertainty.png` | Present when the file has an error array. |

`kind` is one of `OBSERVED_FLAG`, `DERIVED_METRIC`, `HEURISTIC_WARNING`, `SIMULATED_EXPECTATION`, `NOT_EVALUATED`, `UNAVAILABLE`. Overall status is one of:

* `NO_FLAGGED_CONCERNS_IN_AVAILABLE_CHECKS`: the checks that had inputs did not fire. PSF comparison can still be `NOT_EVALUATED`. On `clean-01` it was.
* `REVIEW_RECOMMENDED`: at least one check fired. On `spike-01` that check was `RAL-MORPH-010` with `kind` `HEURISTIC_WARNING` and `status` `PRESENT`.
* `INSUFFICIENT_EVIDENCE`: the position is off the image, DQ was never read, the product is L3, or the background sample is too small.

Exit codes: 0 finished and wrote outputs, 2 bad inputs, 3 unsupported datamodel or a data level that does not match the file, 4 a requested optional reader is missing, 5 `--strict` and a candidate is `INSUFFICIENT_EVIDENCE` or DQ is missing. An unrequested PSF check stays `NOT_EVALUATED` and does not by itself change the exit code.

### How this repository fits with the other two

Three separate programs, three virtual environments. None of them decides that a source is new.

| Repository | Package and command on main | Role |
| --- | --- | --- |
| NGRST-Discovery-Toolkit | `ngrst` 0.2.0, `ngrst-discover` | Detect sources in one image and write a CSV. |
| RomanRecover | `romanrecoverer` 0.1.0, `romanrecoverer` | Compare a detection catalogue with a truth catalogue. |
| RomanArtifactLens | `romanartifactlens` 0.1.0, `romanartifactlens` | DQ, background, and gaps for one position in one image. |

`ngrst` 0.2.0 `src/ngrst/export.py` writes these columns, in this order: `label`, `x_centroid`, `y_centroid`, `area`, `segment_flux`, `max_value`, `eccentricity`, `semimajor_axis`, `semiminor_axis`, `orientation`, `anomaly_score`, `snr`, `anomaly_percentile`, `ra`, `dec`, `known`, `reference_id`. This program accepts `label` as the identifier and `x_centroid`, `y_centroid` as pixel centers. `anomaly_score` is stored and is not used as a probability. The `doctor` line that calls the alias list unverified is the stale sentence quoted above. The names were read from that file on 7 December 2026. This session did not run `ngrst-discover`.

From the toolkit environment, on a file that program can read (a toolkit `.npz` whose science array is named `data`, or a Roman `.asdf`):

```bash
ngrst-discover data/r0012301008002013005_0005_wfi06_f184_cal.asdf \
  --processed-dir data/processed \
  --candidate-dir data/candidates
```

Those flags exist in `src/ngrst/cli.py` on toolkit `main`. The command writes `data/processed/<stem>_catalog.csv`, `data/processed/<stem>_run.json`, and PNGs under `data/candidates/<stem>/`. Because of the reader and DQ behaviour listed at the top, treat that CSV as a familiarisation product until A1 to A4 merge. The positions can then be passed to this program, which opens the ASDF itself:

```bash
romanartifactlens analyze data/r0012301008002013005_0005_wfi06_f184_cal.asdf \
  --catalog data/processed/r0012301008002013005_0005_wfi06_f184_cal_catalog.csv \
  --data-level L2 --radius-px 8 --out reports/roman
```

That `analyze` command exists. It was not run on a CSV produced by `ngrst-discover`. It was run on this repository's fixture `examples/ngrst_candidates.csv`.

Pointing this program at a toolkit NPZ fails. A file with a `data` array and no `declaration` produced exit 2 and this stderr in this session:

```text
Synthetic NPZ is missing 'declaration'. RomanArtifactLens requires the string SYNTHETIC_TEST and will not treat an undeclared array as Roman data.
```

Keep the ASDF as the image. Keep the CSV as the catalogue.

RomanRecover's integration command, from its README and its CLI on `22d764d`, is:

```bash
romanrecoverer run \
  --image demo_scene.npz \
  --truth demo_scene_truth.csv \
  --detector ngrst-discover \
  --out reports/pipeline
```

`demo_scene.npz` has to be a toolkit NPZ (science array named `data`) or a Roman ASDF, together with a truth table. The file written by `romanrecoverer synth` stores `image` and is the wrong input for `ngrst-discover`. On 7 December 2026 the ecosystem audit ran this shape of command on the toolkit point scene. `ngrst-discover` exited 0 and wrote the catalogue. `romanrecoverer` then exited 2 because `read_image` requires an array named `image`, and the toolkit file has `data`. No `metrics.json` was written. This session did not re-run that command. RomanRecover `main` was still `22d764d`, and there was no open pull request for B2. Until B2 merges, that `run` command fails on a toolkit NPZ.

The catalogue-only command, which the audit completed on that point scene by omitting `--image`, is:

```bash
romanrecoverer evaluate \
  --truth point_scene_truth.csv \
  --detections point_scene_catalog.csv \
  --radius-px 2 \
  --image-shape 128 128 \
  --assumption truth_complete_synthetic \
  --out reports/recover
```

Those flags exist in `romanrecoverer` `evaluate` on `22d764d`. The audit's result on four bright Gaussians was completeness 1.0 inside 2 pixels, photometry `NOT_APPLICABLE`, and mode `catalogue_only`. That is a software result on a toy scene. It is not a Roman completeness. This session did not re-run it. `--assumption truth_complete_synthetic` is only for a scene whose truth table contains every injected source. A commissioning image is a populated sky. Leave the assumption at its default unless you built the truth table yourself.

There is no file that all three programs open today. This program wants a declared synthetic NPZ or a Roman ASDF. The toolkit wants `data` in an NPZ, or an ASDF. Recover's image reader wants `image` in an NPZ. Pass catalogues between them, and pass the Roman ASDF only to the program that is opening pixels.

### Known limitations with commissioning data

* Start from the curated list in the STScI announcement. Files off that list can be pre-focus, unguided, or taken before attitude control was optimised. They are for familiarisation and pipeline tests. Science operations start by 1 January 2027. Commissioning continues after 8 December.
* The 7 December public images are the press reveal. They are not the MAST L2 products this program reads. The MAST search returned HTTP 401 on 7 December.
* One call examines one file. It does not combine the 18 detectors, and it does not compare two exposures.
* L1 ramps are rejected. L3 mosaics in the handbook table have no DQ array. A missing DQ array stays missing and the candidate is `INSUFFICIENT_EVIDENCE`.
* The L2 handbook table lists `var_rnoise` and `var_flat`. `roman_datamodels` 1.2.0 `ImageModel`, including the library fake opened here, does not expose `var_rnoise`. The program does not invent the missing plane. If the science array has no attached unit, the packet leaves units null. The handbook's DN/s description is not copied onto the array.
* Any named DQ bit inside the aperture, including `LOW_QE`, sets `REVIEW_RECOMMENDED`. On the SOC simulation previously opened by this repository, `LOW_QE` was set on 650,508 pixels. Many ordinary apertures will be flagged for a look. The flag records a pipeline or reference-file condition.
* `RAL-MORPH-010` fires when the local segment has area 1, or when one pixel holds at least 85 percent of the positive excess. The WFI quick reference (Technical Information Repository v1.2, July 2025) lists the F062 PSF FWHM as 58 milliarcsec and the plate scale as 0.11 arcsec per pixel. Dividing those two published numbers gives about 0.53 pixel. A one-pixel segment is then a plausible description of a faint F062 star. The status is still only `REVIEW_RECOMMENDED`. The rule is unchanged on this branch.
* The default PSF adapter is `none`, so `RAL-PSF-020` is `NOT_EVALUATED`. `--psf stpsf` runs only when STPSF and a filter and a detector are present. STPSF was not installed here. `--psf synthetic-gaussian` is refused on Roman data.
* `observatory_product` is constant false. A flight file that opens is still recorded that way.
* A toolkit catalogue from current `main` can drop pixels the calibration pipeline kept, and it can present a missing DQ array as all zeros. Do not treat its detections as the source list for a commissioning conclusion until A1 to A4 have merged and you have re-read `ngrst-discover --help`.

### What this guide could not verify

* A MAST login, a successful search, or a downloaded commissioning file. The portal showed an authorized-users notice, and `astroquery` 0.4.12 received HTTP 401. The `file_suffix` value on a real Roman product row was not observed. The results-page button text was not clicked.
* A separate URL for the curated dataset list. The 4 December announcement says the list will be provided and does not link it.
* Whether the 30 September Archive Manual restriction is withdrawn on 8 December.
* `roman_wfi` as a live mission name. It is not in `available_missions`. The development docs use it. This guide uses `roman`, which is the name the live list returned.
* Windows 11 and Python 3.12.10. The commands were run on Linux, Python 3.12.3.
* `ngrst-discover` and `romanrecoverer run` in this session. The toolkit CLI and Recover CLI were read from GitHub `main`. The Recover failure is the 7 December audit, on a `main` that had not moved (`22d764d`). The ArtifactLens refusal of an undeclared NPZ was re-run here.
* The SOC tutorial file in this session. Its size, hash, and array layout remain the ones in [docs/roman-integration.md](docs/roman-integration.md). They were not re-measured today.
* A press-release image file. The 7 December event time is from NASA's 17 November 2026 advisory. The file format of those images was not opened here.

## Documentation

* [docs/prior-art-audit.md](docs/prior-art-audit.md) — NGRST, RomanRecoverer, WCSScene, and official Roman docs before the adapters were frozen
* [docs/data-contract.md](docs/data-contract.md) — files, coordinates, evidence schema
* [docs/dq-interpretation.md](docs/dq-interpretation.md) — bitmask policy
* [docs/scientific-limitations.md](docs/scientific-limitations.md) — what the tool will not conclude
* [docs/roman-integration.md](docs/roman-integration.md) — what was actually opened
* [docs/validation-matrix.md](docs/validation-matrix.md) — acceptance checks and measurements

## Privacy

Core commands do not phone home, do not need a token, and do not download MAST or CRDS files. `doctor` only reports what is already installed.

## Licence

MIT. See [LICENSE](LICENSE).
