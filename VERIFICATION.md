# Verification — 0.0.19

- The full 67-test suite passed on Python 3.12 and 3.13 with PyYAML and Jinja2 installed.
- The new regression verifies that duplicate JSON keys and oversized JSON and LogFmt counters return 1 and publish one matching failure report even when Compose exits 0. It also passes with Python's integer-string digit limit disabled.
- Both complete INI examples parse in strict mode and pass their CLI dry runs. The Home Assistant checks use each template to build a temporary private backup-server config and verify its MQTT topic and result routing.
- The CLI help and version checks, Python compilation, YAML parsing, and systemd unit parsing with a stub Docker dependency passed. Both unit copies match.
- The clean release ZIP matches the manifest and preserves all 21 source paths from 0.0.18.

Live Docker, MQTT, email, systemd, and Home Assistant operations remain unverified. Run `systemd-analyze verify /etc/systemd/system/watchtower.service` on the deployment host after setting the installation paths.
