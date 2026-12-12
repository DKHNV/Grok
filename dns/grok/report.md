# Grok DNS Maintenance Report

Generated: `2026-12-12T10:05:41Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 105 |
| Pending | 6 |
| Suspect | 5 |
| Quarantine | 20 |
| Excluded | 13 |
| Expired | 15 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 55 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 50 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **105**
Average stability: **52.2%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| REFUSED | 2 |
| TIMEOUT | 44 |
| TLS_CERT_ERROR | 5 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `ebecker.hades-api.grok-sandbox.com` | dead | `2026-11-20T08:29:49Z` | 38 | TIMEOUT | 34.67.206.254 | 0.0 | 21 |
| `fvugwdk3.email.grok.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 137.22.248.76 | 0.0 | 21 |
| `gix.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TLS_CERT_ERROR | 34.23.245.206 | 0.0 | 21 |
| `grok-chat.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 35.245.167.101 | 0.0 | 21 |
| `grok-code-wild.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 8.234.156.60 | 0.0 | 21 |
| `grok-code-xai.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 34.48.102.92 | 0.0 | 21 |
| `grok-computer-wild.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.48.178.33 | 0.0 | 21 |
| `grok-computer-xai.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.86.77.84 | 0.0 | 21 |
| `hades-ebecker.api.gcp.grok-sandbox.com` | dead | `2026-11-20T08:29:49Z` | 38 | TIMEOUT | 34.67.206.254 | 0.0 | 21 |
| `hades-gix.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TLS_CERT_ERROR | 34.23.245.206 | 0.0 | 21 |
| `hades-grok-chat.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 35.245.167.101 | 0.0 | 21 |
| `hades-grok-code-wild.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 8.234.156.60 | 0.0 | 21 |
| `hades-grok-code-xai.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 34.48.102.92 | 0.0 | 21 |
| `hades-grok-computer-wild.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.48.178.33 | 0.0 | 21 |
| `hades-grok-computer-xai.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.86.77.84 | 0.0 | 21 |
| `hades-ic-prod-h100.api.gcp.grok-sandbox.com` | dead | `2026-10-15T04:32:07Z` | 142 | TIMEOUT | 136.70.140.203 | 0.0 | 21 |
| `hades-iowa.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.67.185.15 | 0.0 | 21 |
| `hades-janetl.api.gcp.grok-sandbox.com` | dead | `2026-11-09T22:58:08Z` | 60 | TIMEOUT | 136.116.144.143 | 0.0 | 21 |
| `hades-lv.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | REFUSED | 34.16.250.174 | 0.0 | 21 |
| `hades-mh.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 35.227.115.226 | 0.0 | 21 |
| `hades-mini.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 104.196.162.208 | 0.0 | 21 |
| `hades-nevada.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TLS_CERT_ERROR | 34.125.95.100 | 0.0 | 21 |
| `hades-odyssey.api.gcp.grok-sandbox.com` | dead | `2026-08-21T18:53:47Z` | 337 | TIMEOUT | 34.86.181.21 | 0.0 | 21 |
| `hades-ohio.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.162.150.75 | 0.0 | 21 |
| `hades-rl.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.21.58.27 | 0.0 | 21 |
| `hades-rl2.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.138.9.57 | 0.0 | 21 |
| `hades-st.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 34.145.172.50 | 0.0 | 21 |
| `hades-tool-calling.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 35.245.67.216 | 0.0 | 21 |
| `hades-vbrowser.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.86.225.51 | 0.0 | 21 |
| `hades-vendor.api.gcp.grok-sandbox.com` | dead | `2026-11-21T20:03:38Z` | 35 | TIMEOUT | 34.46.244.70 | 0.0 | 21 |
| `ic-prod-h100.hades-api.grok-sandbox.com` | dead | `2026-10-15T04:32:07Z` | 142 | TIMEOUT | 136.70.140.203 | 0.0 | 21 |
| `iowa.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.67.185.15 | 0.0 | 21 |
| `janetl.hades-api.grok-sandbox.com` | dead | `2026-11-09T22:58:08Z` | 60 | TIMEOUT | 136.116.144.143 | 0.0 | 21 |
| `lv.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | REFUSED | 34.16.250.174 | 0.0 | 21 |
| `mh.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 35.227.115.226 | 0.0 | 21 |
| `mini.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 104.196.162.208 | 0.0 | 21 |
| `nevada.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TLS_CERT_ERROR | 34.125.95.100 | 0.0 | 21 |
| `nxat9edg.email.grok.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 137.22.224.203 | 0.0 | 21 |
| `odyssey.hades-api.grok-sandbox.com` | dead | `2026-08-21T18:53:47Z` | 337 | TIMEOUT | 34.86.181.21 | 0.0 | 21 |
| `ohio.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.162.150.75 | 0.0 | 21 |
| `rl.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.21.58.27 | 0.0 | 21 |
| `rl2.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.138.9.57 | 0.0 | 21 |
| `sip.voice.x.ai` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 8.228.120.166 | 0.0 | 21 |
| `st.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 34.145.172.50 | 0.0 | 21 |
| `tool-calling.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 35.245.67.216 | 0.0 | 21 |
| `us-east-1-raw.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 184.192.60.67, 3.233.188.96, 98.88.221.157 | 0.0 | 21 |
| `us-east-4-raw.api.x.ai` | alive | `2026-12-10T04:05:56Z` | 4 | TLS_CERT_ERROR | 34.48.4.24 | 76.2 | 21 |
| `us-south-1-pltr.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 199.16.156.221 | 0.0 | 21 |
| `us-west-1-raw.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 339 | TIMEOUT | 199.16.156.218 | 0.0 | 21 |
| `vbrowser.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 338 | TIMEOUT | 34.86.225.51 | 0.0 | 21 |
| `vendor.hades-api.grok-sandbox.com` | dead | `2026-11-21T20:03:38Z` | 35 | TIMEOUT | 34.46.244.70 | 0.0 | 21 |

## Discovery

Discovery state updated: `2026-12-12T10:05:41Z`

## Notes

- Public active DNS file: `Grok_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
