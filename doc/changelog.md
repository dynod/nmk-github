# 📝 Changelog

Here are listed all the meaningfull changes done on **`nmk-github`** since version 1.0

```{note}
Only interface and important behavior changes are listed here.

The fully detailed changelog is also available on [Github](https://github.com/dynod/nmk-github/releases)
```

## Release 2.2

### Configuration items

- Removed deprecated items:
  - **`githubLicense`** (replaced by [${projectLicense}](https://nmk-base.readthedocs.io/en/stable/config.html#projectlicense))
  - **`githubLicenseFile`** (replaced by [${projectLicenseFile}](https://nmk-base.readthedocs.io/en/stable/config.html#projectlicensefile))
- Now contributes to standard project information:
  - [projectRepository](https://nmk-base.readthedocs.io/en/stable/config.html#projectrepository): set to project's main page URL on GitHub
  - [projectIssuesTracker](https://nmk-base.readthedocs.io/en/stable/config.html#projectissuestracker): set to project's issues page URL on Github

---

## Release 2.1

### Configuration items

- Changed {ref}`${githubCommand}<githubCommand>` and {ref}`${githubPackageCommand}<githubPackageCommand>` to use [${backendWrapper}](https://nmk-base.readthedocs.io/en/stable/config.html#backendwrapper) instead of **buildenv.sh** script.

---

## Release 2.0

### Supported python versions

- Added support for <font color="green">Python 3.15</font>

### Breaking changes

- Removed support for <font color="red">Python 3.10</font>

### Configuration items

- Added {ref}`${githubBuildArtifacts}<githubBuildArtifacts>` item to list paths to be archived as GitHub build artifacts
- Added {ref}`${githubBuildOutput}<githubBuildOutput>` item to list paths to be archived as GitHub build output

---

## Release 1.2

- Update documentation theme
- Add buildenv 2 template support
- Move to [astral-sh/setup-uv](https://github.com/astral-sh/setup-uv) action to handle python install in generated GitHub actions file

---

## Release 1.1.1

- When using checkout action, enable submodules

---

## Release 1.1.0

- Workflow file generation behavior changed: add packaging/publishing steps only if **{ref}`${githubPackageCommand}<githubPackageCommand>`** is not empty
- Updated used Github actions versions to their latest release at the moment
