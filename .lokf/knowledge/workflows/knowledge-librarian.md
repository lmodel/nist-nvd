---
type: Service
id: https://w3id.org/lmodel/nist-nvd/knowledge/workflows/knowledge-librarian
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: every Monday at 05:00 UTC, once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`, it runs the ktl-librarian skill with no write token and opens a pull request a person reviews."
genre: reference
resource: .github/workflows/knowledge-librarian.yaml
about:
  - https://w3id.org/lmodel/nist-nvd/knowledge/playbooks/knowledge-sources
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-21T12:38:55Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` runs the ktl-librarian skill every Monday at 05:00 UTC and by hand, once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`. Six jobs keep the write token away from the agent. Its `earlier` job reads what became of the earlier pull requests, with a token that only reads pull requests. Its `refresh` job installs the skill from the `ktl` package `.lokf/pyproject.toml` pins, runs the agent with no write token, and enforces the agent's write scope before handing on the patch file the agent wrote. Its `apply` job, on a runner the agent never shared, applies that file with the default branch's pen, validates the bundle and checks the conventions. Its `publish` job runs no agent, refuses a change outside the bundle or to a person's record, and opens the review pull request. Its `record` and `keep` jobs write a run record and add it to a standing pull request of run records, from steps that run no agent.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
