Purpose

This file gives guidance to future Copilot CLI sessions about how this repository is organized and where to look for build/test/lint commands, documentation, and AI-assistant config files.

1) Build, test, and lint commands

- No language-specific build/test/lint configuration or scripts were found in the repository root at the time of writing (no package.json, pyproject.toml, Makefile, go.mod, Cargo.toml, pom.xml, or similar). If such files are added, Copilot should:
  - Node/npm: inspect package.json -> scripts. Run a single test with:
    - npm test -- <test-pattern> (or npm run test -- <pattern>)
    - yarn test <pattern>
    - pnpm test -- <pattern>
  - Python/pytest: run a single test:
    - pytest path/to/test_module.py::TestClass::test_method
    - pytest -k "substring" path/to/tests
  - Go: run a single test:
    - go test ./... -run ^TestName$
  - Java/Maven/Gradle: use mvn -Dtest=TestClass#testMethod test or gradle test --tests "com.example.TestClass.testMethod"
  - Generic Makefile: inspect available targets and run make <target>
  - Linting: look for eslint, flake8, golangci-lint, etc in project files and CI workflows

- Where to look: package.json, pyproject.toml, setup.cfg, tox.ini, pytest.ini, Makefile, .github/workflows/, and any CI config. If Copilot needs to suggest commands, prefer the project-specific scripts defined in these files.

2) High-level architecture

- This repository currently contains documentation about "Agents" and team structure. Key files and layout observed:
  - Agents/TEAM-STRUCTURE.md
  - Agents/LADDY.md
  - Agents/Team-Members/*.md (individual member notes)
  - Image-for-diff.png

- Big picture: the repo is a documentation-first project that collects agent/persona docs and team membership notes under the Agents/ directory. There are no application source folders (src/, pkg/, etc.) or test suites detected in the root.

- For future Copilot sessions: when asked to modify or reason about code that isn't present, first check whether a new language/service should be added (e.g., create package.json or pyproject.toml). If the user asks about running or debugging code, point out that no runtime artifacts were found and propose creating the appropriate project scaffolding.

3) Key conventions and repo-specific patterns

- Agents/ is the canonical place for agent/persona documentation and team metadata. New agent docs and team-member files should be added under Agents/ and Agents/Team-Members/ respectively.
- Team-member files are Markdown named by person (e.g., Norman.md, Pax.md). Follow the same filename capitalization and place any images in the repository root or an assets/ subfolder and reference them relatively.
- Keep standalone documentation files (TEAM-STRUCTURE.md, LADDY.md) at Agents/ top-level for discoverability by automation or scripts.

4) AI assistant / other assistant-config files

- No AI assistant configuration files were found (CLAUDE.md, AGENTS.md, .cursorrules, .windsurfrules, CONVENTIONS.md, AIDER_CONVENTIONS.md, .clinerules). If these are added, include relevant summaries in this file so Copilot sessions know where to read agent rules and assistant conventions.

5) When updating this file

- Update this document when the repo gains language-specific files (package.json, pyproject.toml, etc.), CI workflows that define test/lint commands, or any change to the Agents/ layout.

Notes

- This guidance is intentionally focused on repository structure, where to find build/test/lint commands if they appear, and the Agents/ documentation conventions used here.

---
Last updated: 2026-05-31
