# Verification — 0.0.18

Changes prepared from the existing Next branch at 0.0.17. Added offline regressions for nickfedor LogFmt and JSON, invalid counters, duplicate sessions, Docker stderr redaction, event/status agreement and ExecStopPost wiring. Existing marker checks remain in place.

Automated execution is not available through the GitHub connector in this session. Run `python3 -m unittest discover -s tests -v`, `python3 -m py_compile mqtt_power_action_none.py tests/*.py`, and `systemd-analyze verify /etc/systemd/system/watchtower.service` on the target host after editing deployment paths. The existing privacy-maintenance missing-file test failures may remain. No live Docker, MQTT, email, systemd or Home Assistant operations were performed.
