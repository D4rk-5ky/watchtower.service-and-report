# Verification — 0.0.19

## Original release verification — 2026-12-02

- The full 67-test suite passed on Python 3.12 and 3.13 with PyYAML and Jinja2 installed.
- The new regression verifies that duplicate JSON keys and oversized JSON and LogFmt counters return 1 and publish one matching failure report even when Compose exits 0. It also passes with Python's integer-string digit limit disabled.
- Both complete INI examples parse in strict mode and pass their CLI dry runs. The Home Assistant checks use each template to build a temporary private backup-server config and verify its MQTT topic and result routing.
- The CLI help and version checks, Python compilation, YAML parsing, and systemd unit parsing with a stub Docker dependency passed. Both unit copies match.
- The clean release ZIP matches the manifest and preserves all 21 source paths from 0.0.18.

Live Docker, MQTT, email, systemd, and Home Assistant operations remain unverified. Run `systemd-analyze verify /etc/systemd/system/watchtower.service` on the deployment host after setting the installation paths.

## Branch integration verification — 2026-12-04

- Merged `main` at `9c69c0af911b676a89455bd3cc4ddb19280cae01` into Next at `00c8d9a782bb5c58cdd3b7ac208df23ba4d0155a`, retaining both histories and Next's runtime, services, tests and examples.
- All 67 tests passed with no skips on Python 3.14.4, PyYAML 6.0.3 and Jinja2 3.1.6. Python compilation also passed.
- Refreshed current file sizes and SHA-256 hashes after the documentation corrections; checked all 21 tracked paths against the manifest and retained the 0.0.18 baseline and previous-file metadata.
- Historical privacy-maintenance results remain in `PRIVACY_CLEANUP.md`; their missing-file test failures were addressed by the 0.0.19 tests. Earlier verification and archive provenance remain in Git history.
- This integration does not create a new release or rebuild the release ZIP. The original ZIP checks above apply to the December 2 release, not to the documentation updated by this merge. No live services were exercised.
