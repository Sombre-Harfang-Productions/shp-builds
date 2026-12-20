# SHP Plugin Builds

Public Windows VST3 binary releases for the SHP plugin suite.

This repository hosts **only compiled `.zip` artefacts** and the **versioned PDF manuals** for each SHP plugin — there is no source code here. Builds are produced by CI in the corresponding private source repositories under [`Sombre-Harfang-Productions`](https://github.com/Sombre-Harfang-Productions) and cross-published here as GitHub Releases.

The **[SHP Plugin Manager](https://github.com/Sombre-Harfang-Productions/shp-plugin-manager)** discovers these releases via the [`shp-plugin-registry`](https://github.com/Sombre-Harfang-Productions/shp-plugin-registry) manifest and installs them on user machines.

> **Note on DecentSampler sample libraries:** Sample libraries (such as the **LYTANY Synth** editions — Basalt, Muscovite, Brutalist, Obsidian — plus **LYTANY - Sampler** and **LYTANY - Drums**) are **not** hosted on `shp-builds`. They are served file-by-file from `shp-libraries.gabtech.ca` and indexed under `libraries` in [`shp-plugin-registry`](https://github.com/Sombre-Harfang-Productions/shp-plugin-registry#sample-libraries-decentsampler) (requires SHP Plugin Manager ≥ `v0.2.0`).

## Available plugins

| Plugin | Slug | Category | Source repo |
|---|---|---|---|
| **SHP Vocal Strip** | `vocalstrip` | Channel strip | [`shp-vocalstrip`](https://github.com/Sombre-Harfang-Productions/shp-vocalstrip) |
| **SHP Guitar Strip** | `guitarstrip` | Channel strip | [`shp-guitarstrip`](https://github.com/Sombre-Harfang-Productions/shp-guitarstrip) |
| **SHP Guitar Roar** | `guitarroar` | Amp simulator | [`shp-guitarroar`](https://github.com/Sombre-Harfang-Productions/shp-guitarroar) |
| **SHP Bass Strip** | `bassstrip` | Channel strip | [`shp-bassstrip`](https://github.com/Sombre-Harfang-Productions/shp-bassstrip) |
| **SHP Multiband Tube Saturator** | `multibandsaturator` | Saturation | [`shp-multibandsaturator`](https://github.com/Sombre-Harfang-Productions/shp-multibandsaturator) |
| **SHP Double Tracking** | `doubletracking` | Stereo imaging | [`shp-doubletracking`](https://github.com/Sombre-Harfang-Productions/shp-doubletracking) |
| **SHP Drum Bus** | `drumbus` | Bus processor | [`shp-drumbus`](https://github.com/Sombre-Harfang-Productions/shp-drumbus) |
| **SHP Master Bus** | `master` | Master bus | [`shp-master`](https://github.com/Sombre-Harfang-Productions/shp-master) |
| **SHP Atmos** | `atmos` | Reverb | [`shp-atmos`](https://github.com/Sombre-Harfang-Productions/shp-atmos) |
| **SHP Deharsh** | `deharsh` | Resonance suppressor | [`shp-deharsh`](https://github.com/Sombre-Harfang-Productions/shp-deharsh) |
| **The Monument** | `monument` | Synthesizer | LYTANY Brutalist Labs |

Browse all releases here: <https://github.com/Sombre-Harfang-Productions/shp-builds/releases>

## Tag naming

Releases use `<slug>-v<version>` so multiple plugins coexist on the same repo:

- `vocalstrip-v0.1.1`
- `guitarstrip-v0.1.1`
- `guitarroar-v0.1.0`
- `bassstrip-v0.2.3`
- `multibandsaturator-v0.1.1`
- `doubletracking-v0.1.0`
- `drumbus-v0.1.0`
- `master-v0.1.0`
- `atmos-v0.1.0`
- `deharsh-v0.1.0`
- `monument-v1.0.0`

## Release assets

Each Release attaches **two** files:

1. **`shp-<slug>-<version>-win64.zip`** — the `.vst3` folder bundle, ready to install.
2. **`SHP.<Name>.-.Manual.v<version>.pdf`** — the user manual, auto-generated from the plugin's `MANUAL_FR.md` at release time. Spaces in the plugin name are replaced by dots in the asset filename.

The SHP Plugin Manager downloads the zip on install/update; the "MANUEL" button inside each plugin links directly to the PDF for the installed version.

## How a release lands here

1. Developer pushes a tag `vX.Y.Z` on a plugin's private source repo (e.g. `shp-drumbus`).
2. CI on that repo builds the VST3 on `windows-2022`, generates the PDF manual, and uses a fine-grained PAT (`BUILDS_PAT`) to cross-publish a Release here under `<slug>-vX.Y.Z`.
3. Users running the manager see the new version on next Refresh.

See [`CLAUDE.md`](https://github.com/Sombre-Harfang-Productions) (in any plugin source repo) for the full release recipe.
