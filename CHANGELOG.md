# CHANGELOG

PyPI `boring-math.recursive-functions` project.

## Semantic Versioning

Strict 3 digit semantic versioning.

- **MAJOR** version incremented for incompatible API changes
- **MINOR** version incremented for backward compatible added functionality
- **PATCH** version incremented for backward compatible bug fixes

See [Semantic Versioning 2.0.0](https://semver.org).

## Releases and other important milestones

### Version 5.0.0 - PyPI release date 2026-12-01

Part of the coordinated boring-math 5.0.0 PyPI release. Start of a
new rolling release series capped at `>=5.0,<6`. No API changes.

- requires Python 3.14+, PEP 649/749 deferred annotations
- dependency capped: pythonic-fp-iterables `>=6.0,<7`
- docstrings brought to the current Sphinx standard; fixed the
  CLI usage examples and a `.. note::` hidden as a comment
- description page now documents the right module
- docs now built like the Pythonic FP projects: current and
  previous PyPI releases published on GH-Pages

Also removed `CHANGELOG.rst`. This will break some PyPI CHANGELOG
links for previous releases.

### Version 1.0.0 - PyPI release date 2025-10-11

Completely rewrote Fibonacci library and created cli implementation.

Docs now use Sphinx.

### Version 0.8.1 - PyPI release date 2025-08-04

Changed remaining `bm.*` references to `boring_math.*`.
Infrastructure updated, now similar to Pythonic FP projects.

### Version 0.8.0 - PyPI release date 2025-08-04

First release as `boring-math-recursive-functions`, previously
`boring-math.recursive-functions`. Module's name is now
`boring_math.recursive_functions`. No docs, in the middle of
transitioning from pdoc to Sphinx.

### Version 0.7.1 - PyPI release date 2025-07-31

New PyPI name is `boring-math-recursive-functions

### Version 0.6.1 - PyPI release date 2025-07-14

First (correct) version to use boring-math.recursive-functions

- fixed munged CHANGELOG and Documentation links.

### Version 0.5.0 - PyPI release date 2025-01-??

- Part of the Boring Math projects
  - PyPI bm.recursive-functions
- Migrated code from grscheller/boring-math repo
