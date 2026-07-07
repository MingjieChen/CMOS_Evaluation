# Operation Log

## 2026-07-07 - Prepare SeedTTS zh first-200 CMOS data

- Goal: Prepare the new SeedTTS first-200 Chinese evaluation audio packages for later CMOS testing and GitHub Pages publication.
- Files changed or artifacts created: Added `seedtts-zh-first200/` with 1400 wav files across 7 aligned conditions, `seedtts-zh-first200/manifest.json`, `seedtts-zh-first200/manifest.jsonl`, copied source/package metadata under `seedtts-zh-first200/metadata/`, and added this log.
- Commands run: Inspected project files and git remote; inspected local package directories; copied audio and metadata from `/Users/amphion/Documents/Lits_delivery/eval_output/seedtts_zh_first200_temperature_step4_20260707_071902` and `/Users/amphion/Documents/中英混语测试/eval_audio_packages/seedtts_zh_first200_step4_step6_step10_20260707_065548`; generated manifests with `python3`; verified JSON parsing, wav counts, absence of `.DS_Store`, and git status.
- Verification result: `seedtts-zh-first200` contains 1400 wav files, 0 `.DS_Store` files, size about 475M. `manifest.json` parses successfully; `manifest.jsonl` has 200 records and every record resolves all 7 condition audio paths. Each condition has 200 wav files.
- Notes/next action: The originally provided `.tar.gz` paths were not present as archives, but same-named extracted directories existed and were used. Existing `origin` already points to `git@github.com:MingjieChen/CMOS_Evaluation.git`. Wait for the CMOS test pairing/evaluation instructions before modifying page data or publishing.

## 2026-07-07 - Publish two SeedTTS CMOS GitHub Pages tests

- Goal: Create two GitHub Pages CMOS tests: `step10 vs step4` and `step10 vs step6`, each with 20 randomly sampled pairs from the 200 prepared utterances, and submit only the selected wav files.
- Files changed or artifacts created: Updated `index.html`, `evaluate.html`, `config/models.json`, `data/evaluation-data.js`; added `data/seedtts_step10_vs_step4/zh_data.json`, `data/seedtts_step10_vs_step6/zh_data.json`, `seedtts-cmos-samples/selection_summary.json`, and 80 selected wav files under `seedtts-cmos-samples/`; removed the previously tracked old wav files from `harmony/`, `lits/`, and `zh-en-mix-samples/`; removed the temporary full `seedtts-zh-first200/` directory before staging.
- Commands run: Generated random samples with `python3` using seed `2026070710`; copied selected `step10`, `step4`, and `step6` wav files; removed old tracked wav files with `git rm`; ran JSON and path validation; served the site with `python3 -m http.server 8765`; checked HTML and audio URLs with `curl`; searched for stale Harmony/LITs fields with `rg`.
- Verification result: Both models contain 20 items. `seedtts-cmos-samples/` contains exactly 80 wav files. No wav files remain outside `seedtts-cmos-samples/` in the working tree. Local HTTP checks returned 200 for index, both evaluation pages, and first-pair audio files. Playwright visual verification was attempted but skipped because the local Playwright browser executable was not installed.
- Notes/next action: Commit and push the updated static site to `origin/main` for GitHub Pages.
