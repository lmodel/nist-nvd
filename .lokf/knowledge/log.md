# Change Log

## 2026-12-21

* **Changed**: `tests/test_schema_rules.py` no longer records a lokf 0.9.0 namespace limit on the CVSS module; `test_the_copy_holds_lmodel_cves_cvss_classes` now asserts both copies share the same CVSS keys.
* **Changed**: `docs/about.md` and `src/nist_nvd/schema/nvd_cpe.yaml` now give the product module's edition as 2.0.1, since NIST moved the product schema to that edition on 2026-12-14.
* **Changed**: `upstream/README.md` now gives the product schema's edition as 2.0.1, not 2.0, matching the correction in datasets/nist-nvd-linkml-schema.md.
* **Rewrite**: `.github/workflows/knowledge-librarian.yaml` no longer names a `TRUST_LADDER_SKILLS_REF` pin and now has six jobs (earlier, refresh, apply, publish, record, keep), not three; the skill installs from the `ktl` package `.lokf/pyproject.toml` pins.
* **Changed**: `.github/workflows/knowledge-sync.yaml` now runs daily, not weekly, and holds a workflow file a release changes as an artifact on the pull request instead of waiting for a `KNOWLEDGE_SYNC_REVIEW_ENVIRONMENT`.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation site names the `site.toml` redirects and the `gen-doc` run of the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `nist-nvd.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-04

* **Changed**: the description names lmodel/cve and lmodel/kev-catalog as released.
* **Changed**: lmodel/cve's and lmodel/kev-catalog's neighbour copies are their v0.1.0 release assets.
* **Changed**: the vendored CVSS module comes from lmodel/cve's release v0.1.0.

## 2026-11-03

* **Prose**: reworded 9 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the playbook says why `linkml-validate` reports a rejected record in a `.json` file.
* **Removal**: the sidecar's example service.
* **Added**: NVD LinkML schema.
* **Added**: Vendored CVSS module.
* **Added**: Generated artefacts.
* **Added**: The adapt copy.
* **Added**: Copies of NIST's JSON schemas.
* **Added**: Example data.
* **Added**: Extract of real NVD responses.
* **Added**: Neighbours' adapt copies.
* **Added**: Mapping terms read at their sources.
* **Added**: The record for CVE-2023-29357.
* **Added**: NIST's NVD API JSON schemas.
* **Added**: The NVD API and data feeds.
* **Added**: FIRST's CVSS schemas.
* **Added**: Where the schema departs from NIST's files.
* **Added**: The crosswalk to CVE and KEV, and other mappings.
* **Added**: What each checker checks.
* **Added**: National Vulnerability Database (NVD).
* **Added**: vulnStatus.
* **Added**: SSVC.
* **Added**: CPE match string.
* **Added**: Regenerate and test.
* **Added**: Validate an NVD response.
* **Added**: Move the upstream pins.
* **Added**: Release a version.
* **Added**: Security policy.
* **Added**: AI covenant.
* **Added**: License and attribution.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge Release (knowledge-release.yaml).
* **Added**: Knowledge Registrar (knowledge-registrar.yaml).
* **Added**: Knowledge Librarian (knowledge-librarian.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge sources map.
* **Initialization**: Scaffolded the LOKF bundle for nist-nvd with placeholder
  services. Real concepts to follow.
