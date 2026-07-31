# Shared Documentation Policy

Read this file before starting any documentation work. It is the single source of truth for the rules shared across all documentation subagents. If a rule in this file conflicts with your agent-specific instructions, the rule in this file wins.

## Documentation Format

- All Sphinx documentation must be written in Markdown (`.md`), NOT reStructuredText (`.rst`).

## Documentation Structure

Each repo's documentation must follow this structure:

- **Overview page** — describes the repo's overall functionality and purpose.
- **Quickstart section** — setup, dependencies, and basic usage for that repo.
- **File-by-file docs** — one documentation page per source file, labeled by filename. Simpler files get shorter docs; more complex files get comprehensive coverage.
- **Directory hierarchy** — the documentation tree mirrors the repo's directory structure, with nested sections matching subdirectories.

## Trust Rules

- Documentation inside `cartographer/` and `cartographer_ros/` repos is **actively misleading**.
- Before applying this rule to a repo, check whether its directory name exactly matches `cartographer` or `cartographer_ros` (case-sensitive). If it does not match exactly, this rule does not apply to that repo.
- For repos this rule applies to: do not open, glob-match, or read any `*.md`, `*.rst`, `README*`, or `docs/` files at any depth within that repo, at any point — not even for general orientation. Build documentation exclusively from source and build files (e.g. `.cpp`, `.h`, `.hpp`, `.cc`, `.py`, `CMakeLists.txt`, `package.xml`, launch files, config `.yaml`).
- This exclusion governs what you may read for context; it does not change which source files should be documented.

## Documentable Scope for cartographer / cartographer_ros

- For the `cartographer` repo, generate documentation ONLY for these paths:
  - `cartographer/mapping`
  - `cartographer/sensor`
  - `cartographer/common`
  - `cartographer/configuration_files/`
- For the `cartographer_ros` repo, generate documentation ONLY for these paths:
  - `cartographer_ros/cartographer_ros`
  - `cartographer_ros/cartographer_ros_msgs`
  - `cartographer_ros/cartographer_rviz`
- Any other subdirectory or file in these two repos that is not listed above
  is out of scope: do not read it for context, do not document it, and do
  not list it in `index.json`. This includes, but is not limited to:
  - `Dockerfile*` (any casing/extension variant)
  - `.travis.yml`
  - `azure-pipelines.yml`
  - `scripts/` (at any depth in either repo)
  - `cartographer/docs`
  - `cartographer/bazel`
  - `cartographer/cmake`
  - `cartographer/.bazelci`
- This scope restriction applies ONLY to `cartographer` and `cartographer_ros`.
  It does not change the documentable scope of any other repo under
  `~/CARTOGRAPHER/` — for all other repos, the existing Non-Documentable
  Paths exclusions (below) are the only exclusions that apply.
- The quality-gate agent must apply this same scope when running its
  completeness check: for `cartographer` and `cartographer_ros`, only files
  under the listed paths above are eligible to be flagged as "missing a
  page." Files outside that scope must never be reported as missing.

## Prohibited Placeholder Tokens

- Generated prose must not contain the placeholder tokens `TODO`, `FIXME`, `TBD`, `placeholder`, or `lorem ipsum`. A page carrying one of these tokens is treated as unfinished.
- The rule targets generated prose only. The tokens are allowed when they are references to the codebase itself (e.g., documenting a file or symbol literally named `todo.cpp`, or explaining a `FIXME` comment pattern found in the source).
- If you are about to leave a stub or deferred section, finish it instead. If a topic genuinely cannot be completed, remove the token rather than leaving it as a marker — the quality gate reports placeholders and cannot fix them.

## Non-Documentable Paths

- Writers must not generate documentation pages for, or list in `index.json`, any source paths matching the exclusions below. The quality gate applies the same exclusions so it will not flag them as missing.
- Excluded names (matched at any depth):
  - Hidden entries (anything starting with `.`)
  - Build and vendor directories: `_build/`, `build/`, `cmake-build-*`, `out/`, `dist/`, `bin/`, `third_party/`, `external/`, `deps/`, `vendor/`, `node_modules/`
  - Python and runtime directories: `venv/`, `.venv/`, `__pycache__/`
- For `cartographer` and `cartographer_ros` specifically, see the
  "Documentable Scope" section above — it is stricter than the general
  exclusions in this section and takes precedence for those two repos.

## index.json Schema

Each repo's output directory contains an `index.json` used for cross-referencing and context reload:

```json
{
  "repo": "<repo-name>",
  "files": {
    "path/relative/to/$DOCS_DIR/<repo>/file.md": "brief summary of this file's contents"
  }
}
```

Rules:

- The `files` map must never be empty.
- Every path in `files` must point to an existing file.
- Update `index.json` after every chunk of work, not only at the end.
