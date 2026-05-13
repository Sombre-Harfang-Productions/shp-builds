# SHP Plugin Builds

Public Windows VST3 binary releases for the SHP plugin suite.

This repository hosts **only compiled `.zip` artefacts** of the SHP plugins — there is no source code here. Builds are produced by CI in the corresponding private source repositories and cross-published here as GitHub Releases.

The **[SHP Plugin Manager](https://github.com/akheron98/shp-plugin-manager)** discovers these releases via the [`shp-plugin-registry`](https://github.com/akheron98/shp-plugin-registry) manifest and installs them on user machines.

## Tag naming

Releases use `<slug>-v<version>` so multiple plugins coexist on the same repo:

- `vocalstrip-v0.1.1`
- `guitarstrip-v0.1.1`
- `bassstrip-v0.1.1`
- `multibandsaturator-v0.1.1`

Each Release attaches a single `.zip` asset containing the `.vst3` folder bundle.
