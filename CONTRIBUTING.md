# Contributing to `aedt-version-converter`

Thank you for helping improve safe HFSS `.aedt` version conversion!

## Important Confidentiality Notice

**NEVER commit real proprietary, company, or confidential `.aedt` project files** to pull requests or issues.
Always keep local work files inside `local_samples/` (which is ignored by `.gitignore`) or strip/sanitize projects down to a minimal dummy box geometry before sharing schema snippets.

## How to Discover & Add New Version Schema Rules

`aedt-version-converter` uses **Strict Safety Mode** by default: any unverified key or block in a `.aedt` file halts offline conversion instead of risking silent data corruption.

To help expand verified compatibility across AEDT versions (e.g., 2020 R1 – 2024 R2):

1. Save a minimal dummy HFSS project (e.g., a single vacuum box + air box + wave port) in two AEDT versions, e.g.:
   - `local_samples/dummy_2020r2.aedt`
   - `local_samples/dummy_2023r1.aedt`
2. Inspect the structure and diff them:
   ```bash
   aedt-convert inspect local_samples/dummy_2023r1.aedt
   aedt-convert diff local_samples/dummy_2020r2.aedt local_samples/dummy_2023r1.aedt
   ```
3. Classify the new fields/blocks you observe:
   - **Safe across versions**: Add the key/block to `KNOWN_SAFE_KEYS_BY_BLOCK` or `KNOWN_SAFE_SUBBLOCKS_BY_BLOCK` in `src/aedt_converter/rules/schema_rules.py`.
   - **Removable or remappable on downgrade**: Add a `FieldRule` or `BlockRule` with `downgrade_action="remove"` or `"remap"`.
   - **Incompatible feature**: Add a rule with `downgrade_action="block"` so Strict Mode reports the exact feature and recommends PyAEDT bundle export.
4. Add unit tests with a minimal synthetic fixture in `tests/` and run:
   ```bash
   pytest -v
   ```

## Development Setup

```bash
pip install --no-build-isolation --no-deps -e ".[dev]"
pytest -v
```
