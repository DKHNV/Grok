# Grok DNS Maintenance Report

Generated: `2026-12-20T22:19:29Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 108 |
| Pending | 0 |
| Suspect | 7 |
| Quarantine | 23 |
| Excluded | 13 |
| Expired | 18 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 57 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 51 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **108**
Average stability: **52.9%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| REFUSED | 2 |
| TIMEOUT | 46 |
| TLS_CERT_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `ebecker.hades-api.grok-sandbox.com` | dead | `2026-11-20T08:29:49Z` | 56 | TIMEOUT | 34.67.206.254 | 0.0 | 26 |
| `fvugwdk3.email.grok.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 137.22.248.76 | 0.0 | 26 |
| `gix.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TLS_CERT_ERROR | 34.23.245.206 | 0.0 | 26 |
| `grok-chat.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 35.245.167.101 | 0.0 | 26 |
| `grok-code-wild.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 8.234.156.60 | 0.0 | 26 |
| `grok-code-xai.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 34.48.102.92 | 0.0 | 26 |
| `grok-computer-wild.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.48.178.33 | 0.0 | 26 |
| `grok-computer-xai.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.86.77.84 | 0.0 | 26 |
| `hades-ebecker.api.gcp.grok-sandbox.com` | dead | `2026-11-20T08:29:49Z` | 56 | TIMEOUT | 34.67.206.254 | 0.0 | 26 |
| `hades-gix.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TLS_CERT_ERROR | 34.23.245.206 | 0.0 | 26 |
| `hades-grok-chat.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 35.245.167.101 | 0.0 | 26 |
| `hades-grok-code-wild.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 8.234.156.60 | 0.0 | 26 |
| `hades-grok-code-xai.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 34.48.102.92 | 0.0 | 26 |
| `hades-grok-computer-wild.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.48.178.33 | 0.0 | 26 |
| `hades-grok-computer-xai.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.86.77.84 | 0.0 | 26 |
| `hades-ic-prod-h100.api.gcp.grok-sandbox.com` | dead | `2026-10-15T04:32:07Z` | 160 | TIMEOUT | 136.70.140.203 | 0.0 | 26 |
| `hades-iowa.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.67.185.15 | 0.0 | 26 |
| `hades-janetl.api.gcp.grok-sandbox.com` | dead | `2026-11-09T22:58:08Z` | 78 | TIMEOUT | 136.116.144.143 | 0.0 | 26 |
| `hades-lv.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | REFUSED | 34.16.250.174 | 0.0 | 26 |
| `hades-mh.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 35.227.115.226 | 0.0 | 26 |
| `hades-mini.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 104.196.162.208 | 0.0 | 26 |
| `hades-nevada.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.125.95.100 | 0.0 | 26 |
| `hades-odyssey.api.gcp.grok-sandbox.com` | dead | `2026-08-21T18:53:47Z` | 355 | TIMEOUT | 34.86.181.21 | 0.0 | 26 |
| `hades-ohio.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.162.150.75 | 0.0 | 26 |
| `hades-rl.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.21.58.27 | 0.0 | 26 |
| `hades-rl2.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.138.9.57 | 0.0 | 26 |
| `hades-st.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 34.145.172.50 | 0.0 | 26 |
| `hades-tool-calling.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 35.245.67.216 | 0.0 | 26 |
| `hades-vbrowser.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.86.225.51 | 0.0 | 26 |
| `hades-vendor.api.gcp.grok-sandbox.com` | dead | `2026-11-21T20:03:38Z` | 53 | TIMEOUT | 34.46.244.70 | 0.0 | 26 |
| `ic-prod-h100.hades-api.grok-sandbox.com` | dead | `2026-10-15T04:32:07Z` | 160 | TIMEOUT | 136.70.140.203 | 0.0 | 26 |
| `iowa.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.67.185.15 | 0.0 | 26 |
| `janetl.hades-api.grok-sandbox.com` | dead | `2026-11-09T22:58:08Z` | 78 | TIMEOUT | 136.116.144.143 | 0.0 | 26 |
| `lv.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | REFUSED | 34.16.250.174 | 0.0 | 26 |
| `mh.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 35.227.115.226 | 0.0 | 26 |
| `mini.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 104.196.162.208 | 0.0 | 26 |
| `nevada.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.125.95.100 | 0.0 | 26 |
| `nxat9edg.email.grok.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 137.22.224.203 | 0.0 | 26 |
| `odyssey.hades-api.grok-sandbox.com` | dead | `2026-08-21T18:53:47Z` | 355 | TIMEOUT | 34.86.181.21 | 0.0 | 26 |
| `ohio.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.162.150.75 | 0.0 | 26 |
| `rl.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.21.58.27 | 0.0 | 26 |
| `rl2.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.138.9.57 | 0.0 | 26 |
| `sip.voice.x.ai` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 8.228.120.166 | 0.0 | 26 |
| `st.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 34.145.172.50 | 0.0 | 26 |
| `tool-calling.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 35.245.67.216 | 0.0 | 26 |
| `us-east-1-raw.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 184.192.60.67, 3.209.50.254, 3.233.188.96 | 0.0 | 26 |
| `us-east-4-raw.api.x.ai` | dead | `2026-12-10T04:05:56Z` | 22 | TLS_CERT_ERROR | 34.48.4.24 | 11.5 | 26 |
| `us-south-1-pltr.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 199.16.156.221 | 0.0 | 26 |
| `us-west-1-raw.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 357 | TIMEOUT | 199.16.156.218 | 0.0 | 26 |
| `vbrowser.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 356 | TIMEOUT | 34.86.225.51 | 0.0 | 26 |
| `vendor.hades-api.grok-sandbox.com` | dead | `2026-11-21T20:03:38Z` | 53 | TIMEOUT | 34.46.244.70 | 0.0 | 26 |

## Discovery

Discovery state updated: `2026-12-20T22:19:29Z`

## Notes

- Public active DNS file: `Grok_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
