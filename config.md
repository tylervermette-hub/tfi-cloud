# Configuration (phase 1, v3.1, 2026-12-01)
The Notion pages were created and verified by read-back on 2026-12-01 (action `migration:notion:tfi-cloud-pages`). Page IDs aren't secrets: without the integration's key they open nothing.

- **The mode** is the first word of each routine's prompt. It isn't set here.
- **The Calendly user** is read at run time with `users-get_current_user`. It isn't stored here (QA W8).

## Notion pages
- TFI_CLOUD_ROOT: 429171973b7e81a4b317ed015c08c699
- PREP_PARENT: 429171973b7e81e8b224f824ebb59e39
- OPS_LOG: 429171973b7e81398ee7ce1d66d26dbd
- STATUS_PAGE: 429171973b7e8173b234f32ae4d4bd4b
- TEST_PAGE: 429171973b7e817b8998e8e8fdc570a5
- BOUNDARY_PROBE_PAGE: 40d171973b7e8189a486d55908300c15. This is the private hub above TFI Cloud. It's never shared with the integration and is used only in probes N1 and N2.

## Calendly
**Candidate event types.** These names were read from Calendly on 2026-12-01; they cover the bookings since 2026-09-01:
- 20 Minute Discovery Call
- 15 Min Franchise Intro Call
- 90 Minute Consultation (After Discovery Call)

**Owners.** tyler@franchiseeinsight.com is Tyler. Every booking since September was hosted by Tyler. Lauren's bookings aren't in this Calendly account; adding her needs her own connection later (separate identities).
