# AegisJava

A single-file Python CLI (`src/scanner.py`) that detects whether the locally installed Java version is affected by CVE-2025-30749, using the database in `data/vulnerable_versions.json`.

## Cursor Cloud specific instructions

- Pure Python 3 standard library — there are no third-party dependencies, no lockfile, no package manager, and no automated tests or lint configuration. Nothing needs to be installed to run the tool.
- Run the scanner from the repo root: `python3 src/scanner.py` (see `README.md`). The data-file path in `scanner.py` is resolved relative to the script, so running from any directory works, but the documented invocation assumes the repo root.
- The scanner reports on the **Java version installed in this environment** (detected via `java -version`). The base image currently ships OpenJDK 21.0.10, which is not in the vulnerable list, so a normal run reports `SAFE`. The result changes only if the environment's JDK changes — it is not a bug.
- To exercise the `VULNERABLE` detection path without changing the system JDK, call the module functions directly against a known-vulnerable version, e.g.:
  ```bash
  cd src && python3 -c "import scanner; d=scanner.load_vulnerability_data(); print(scanner.check_vulnerability('21.0.7', d))"
  ```
  Known-vulnerable examples: `1.8.0_451` (→ `8u451`), `11.0.27`, `17.0.15`, `21.0.7`, `24.0.1`.
