---
name: python-packaging
description: Configure Python packages, pyproject.toml, dependencies, build backends, and wheel or sdist validation. Use when packaging a library or CLI, changing Python project metadata, or diagnosing install-only import failures.
---
# Python packaging

- Inspect pyproject.toml, the supported Python versions, lockfiles, and the existing build backend before editing. Preserve the project's package manager and public import and command names.
- Keep build requirements under [build-system]. Put runtime dependencies in [project]. Use [project.optional-dependencies] for user-installable extras and the existing dev dependency mechanism for tooling. Put console entry points in [project.scripts] and verify the callable's exit behavior.
- Match package discovery and data inclusion to the backend and repository layout. Check case-sensitive names and confirm required package resources are in the wheel and sdist. Access packaged resources through importlib.resources where supported.
- Build with the existing backend workflow, for example python -m build when available. Install the built wheel into a clean environment and run an import and a representative CLI smoke test outside the checkout. Use python -m pip check to verify installed dependency consistency.
- For offline validation, use a populated wheelhouse with pip --no-index --find-links. Build isolation still needs its build requirements available through the configured source. Use --no-isolation only in an environment that already has the declared backend requirements.
