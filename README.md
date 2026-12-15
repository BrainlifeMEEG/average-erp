<h1 align="center">Average ERPs</h1>

<p align="center">
  Average MEG/EEG epochs into one or more condition ERPs (Evoked objects).
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.949"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.949-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Average MEG/EEG epochs into one or more condition ERPs (Evoked objects).**

Uses `Epochs.average()` either on all epochs or, for each `;`-separated group of conditions in `stimulus_names`, on `Epochs[conditions].average()`, to produce one Evoked per group, all saved together in `ave.fif` with `mne.write_evokeds`. A joint plot (`Evoked.plot_joint()`) is drawn for each group and an HTML QC report is generated; `product.json` records the averaging and embeds screen-resolution copies of the plots. Use it after epoching to get ERPs/ERFs per condition. It needs epoched MEG/EEG data (`-epo.fif`).

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` |
| **Outputs** | `neuro/meeg/mne/evoked` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 8 GB memory · 0.5 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.949](https://doi.org/10.25663/brainlife.app.949) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epo` | `neuro/meeg/mne/epochs` | yes | Epoched MEG/EEG data to average (MNE `-epo.fif`). |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/evoked` | One or more Evoked objects, one per condition group (`ave.fif`). |
| `out_figs` | — | Joint ERP plots per condition group (`evoked*.png`); not archived, shown in `product.json`. |
| `out_report` | `report/html` | HTML QC report with the evoked traces and joint plots (`report.html`). |

<details>
<summary><b>Parameters</b> (4)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `average_all` | boolean | `required` | If `true`, average all epochs together into a single Evoked labelled `"All"`, ignoring `stimulus_names` and `condition`. If `false`, average the condition groups given in `stimulus_names`. |
| `stimulus_names` | string | `required` when `average_all` is `false` | Stimulus/condition names to average. To produce several Evokeds in one run, separate independent groups with `;`; within a group, conditions are pooled together with `,` (e.g. `"auditory/left,auditory/right;visual/left,visual/right"` produces two Evokeds). A value with no `;` is a single group. |
| `condition` | string | `required` when `average_all` is `false` | Name(s) for each group in `stimulus_names`, matching 1:1 and `;`-separated the same way (e.g. `"auditory;visual"`). Used as each output Evoked's label. Enter the name(s) with no quotation marks. |
| `peaks` | string | `required` (enter `None` for automatic) | Comma-separated time values (seconds) at which to display topomaps on the joint ERP plot, applied to every group (e.g. `"0.170,0.300"`). `None` uses MNE's automatic peak selection. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.949](https://doi.org/10.25663/brainlife.app.949), choose the epoched data (`neuro/meeg/mne/epochs`) from your project as the `epo` input, set the parameters and press **Execute**. The results are saved to your project as `neuro/meeg/mne/evoked` (`out_dir`) and `report/html` (`out_report`); the joint plots (`out_figs`) are shown on the process page.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone this repository with its submodules and check out the App's branch:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/average-erp.git
   cd average-erp
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "epo": "/path/to/sub-01_task-example_epo.fif",
       "average_all": false,
       "stimulus_names": "auditory/left,auditory/right;visual/left,visual/right",
       "condition": "auditory;visual",
       "peaks": "None"
   }
   ```

3. Run `./main`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `average_all` | boolean | `required` | If `true`, average all epochs into a single Evoked named `"All"`, ignoring `stimulus_names`/`condition` entirely. |
| `stimulus_names` | string | `required` when `average_all` is `false` | Stimulus/condition names to average (used when `average_all` is `false`). To produce several Evokeds in one run, separate independent groups with `;`; within a group, conditions are pooled together with `,` (e.g. `"auditory/left,auditory/right;visual/left,visual/right"` produces two Evokeds). A value with no `;` is a single group. |
| `condition` | string | `required` when `average_all` is `false` | Name(s) for each group in `stimulus_names`, matching 1:1 and `;`-separated the same way (e.g. `"auditory;visual"`). Used as each output Evoked's `comment`. |
| `peaks` | string | `required` (enter `None` for automatic) | Comma-separated time values (seconds) to show topomaps at on the joint plot, applied to every group, e.g. `"0.170,0.300"`. `None` uses MNE's automatic peak selection. |

## Local Testing

```bash
# Edit config.json to point "epo" at a real epoched .fif file, then:
python main.py
```

## Technical Details

- Uses MNE-Python's `Epochs.average()` to build each Evoked, and `Epochs[stimuli].average()` for
  named condition groups.
- Each Evoked's joint plot is produced with `Evoked.plot_joint()`; with more than one channel type
  (e.g. mag + grad + eeg), it returns one figure per type. Figures are saved as `out_figs/evoked.png`
  (one group, one channel type), `out_figs/evoked_<label>.png` (several groups) or
  `out_figs/evoked_<label>_<i>.png` (several channel types).
- All Evokeds are written together with `mne.write_evokeds` to `out_dir/ave.fif`. Reading the file
  back with `mne.read_evokeds` and the default `condition=None` returns a list of Evokeds, even when
  the file holds a single one; pass `condition=<index or comment>` to get one `Evoked`.
- Generates an interactive QC report with `mne.Report.add_evokeds()`.
- If `stimulus_names` and `condition` do not contain the same number of `;`-separated entries, the
  App writes an error to `product.json` and stops.
- Figures embedded in `product.json` are screen-resolution copies (at most 900 px wide, shrunk further if needed to keep `product.json` under its 1 MB limit) of the full-resolution files in `out_figs/`.

## Versions on brainlife.io

This repository hosts several Apps, each built from its own branch.

| App | Branch | Run it | Status |
|---|---|---|---|
| Average ERPs | [`v1.0`](https://github.com/BrainlifeMEEG/average-erp/tree/v1.0) | [doi:10.25663/brainlife.app.949](https://doi.org/10.25663/brainlife.app.949) | current |
| Average ERP (MNE) | [`main`](https://github.com/BrainlifeMEEG/average-erp/tree/main) | [doi:10.25663/brainlife.app.644](https://doi.org/10.25663/brainlife.app.644) | available |

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Average ERPs. brainlife.io App. [doi:10.25663/brainlife.app.949](https://doi.org/10.25663/brainlife.app.949)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Kamilya Salibayeva (https://github.com/KSalibay)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
