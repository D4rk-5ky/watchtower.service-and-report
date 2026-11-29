# Privacy maintenance — version 0.0.17 retained

This is historical privacy maintenance, not a new application release.

All audited commits have distinct sanitized counterparts. Their dates, parent ordering,
merge structure, versions, source files and modes are retained. The owner's author and
committer identity uses the public GitHub handle and verified noreply address. One
commit message has only its device label generalized. Modified GitHub commit signatures
cannot remain valid and were removed from the rewritten commits.

Device names, MQTT topics, Home Assistant entity identifiers, the device-specific YAML
filename, deployment directory examples and production-style timestamp fixtures now
use neutral examples. Source A, source B, backup-server and standby-server remain
distinct roles. Public contributor attribution and intentional test credentials remain.

SMTP example passwords are empty and use the existing SMTP_APP_PASSWORD environment
option. Tests supply their own offline password fixtures under mocks. No runtime
authentication, notification, shutdown, completion or failure guard was weakened.
Installed users must map example topics/entities/commands back to their own deployment;
do not replace live service or Home Assistant settings without reviewing that mapping.

## Checks and existing limitations

The original current checkout ran 64 tests: 62 passed, one failure and one error.
The two existing problems are a deleted reference automation still required by a layout
test, and a dedicated backup-server config that was never tracked but is required by the
publisher/consumer agreement test. The privacy-clean checkout has the same two failures
and no new failure or skip. No failing test was removed, skipped or weakened.

The deleted HomeAssistant/syncerate-all-servers.yaml and absent
configs/config-backup-server-watchtower.example.ini have not been silently restored or
invented. Both complete generic INI examples remain available. README explains the
missing dedicated config; the current manifest inventories files actually shipped.
The earlier VERIFICATION.md records the original release author's test results and
does not override this current-checkout verification.

All Python sources compile. CLI help/version and generic dry-run paths are checked in
isolation with no external notification/power actions. Every historical parent, date,
version, mode and allowed transformation is compared against the original audit.
The full reachable cleaned history is rescanned for known audit findings, including
commit metadata, filenames and deleted historical content. The source ZIP is checked
against its manifest and contains no Git data, private backup, caches or live configs.

Updating branch heads cannot remove GitHub-owned PR refs, cached original commits,
prior clones or mirrors. Server-side sensitive-data removal may require GitHub Support.
The private original backup is stored separately and must never be uploaded.
