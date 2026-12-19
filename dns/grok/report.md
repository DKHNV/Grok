# Grok DNS Maintenance Report

Generated: `2026-12-19T22:03:49Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 108 |
| Pending | 2 |
| Suspect | 5 |
| Quarantine | 24 |
| Excluded | 13 |
| Expired | 17 |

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
Average stability: **53.0%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| REFUSED | 2 |
| TIMEOUT | 46 |
| TLS_CERT_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `ebecker.hades-api.grok-sandbox.com` | dead | `2026-11-20T08:29:49Z` | 53 | TIMEOUT | 34.67.206.254 | 0.0 | 25 |
| `fvugwdk3.email.grok.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 137.22.248.76 | 0.0 | 25 |
| `gix.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TLS_CERT_ERROR | 34.23.245.206 | 0.0 | 25 |
| `grok-chat.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 35.245.167.101 | 0.0 | 25 |
| `grok-code-wild.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 8.234.156.60 | 0.0 | 25 |
| `grok-code-xai.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 34.48.102.92 | 0.0 | 25 |
| `grok-computer-wild.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.48.178.33 | 0.0 | 25 |
| `grok-computer-xai.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.86.77.84 | 0.0 | 25 |
| `hades-ebecker.api.gcp.grok-sandbox.com` | dead | `2026-11-20T08:29:49Z` | 53 | TIMEOUT | 34.67.206.254 | 0.0 | 25 |
| `hades-gix.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TLS_CERT_ERROR | 34.23.245.206 | 0.0 | 25 |
| `hades-grok-chat.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 35.245.167.101 | 0.0 | 25 |
| `hades-grok-code-wild.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 8.234.156.60 | 0.0 | 25 |
| `hades-grok-code-xai.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 34.48.102.92 | 0.0 | 25 |
| `hades-grok-computer-wild.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.48.178.33 | 0.0 | 25 |
| `hades-grok-computer-xai.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.86.77.84 | 0.0 | 25 |
| `hades-ic-prod-h100.api.gcp.grok-sandbox.com` | dead | `2026-10-15T04:32:07Z` | 157 | TIMEOUT | 136.70.140.203 | 0.0 | 25 |
| `hades-iowa.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.67.185.15 | 0.0 | 25 |
| `hades-janetl.api.gcp.grok-sandbox.com` | dead | `2026-11-09T22:58:08Z` | 75 | TIMEOUT | 136.116.144.143 | 0.0 | 25 |
| `hades-lv.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | REFUSED | 34.16.250.174 | 0.0 | 25 |
| `hades-mh.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 35.227.115.226 | 0.0 | 25 |
| `hades-mini.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 104.196.162.208 | 0.0 | 25 |
| `hades-nevada.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.125.95.100 | 0.0 | 25 |
| `hades-odyssey.api.gcp.grok-sandbox.com` | dead | `2026-08-21T18:53:47Z` | 352 | TIMEOUT | 34.86.181.21 | 0.0 | 25 |
| `hades-ohio.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.162.150.75 | 0.0 | 25 |
| `hades-rl.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.21.58.27 | 0.0 | 25 |
| `hades-rl2.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.138.9.57 | 0.0 | 25 |
| `hades-st.api.gcp.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 34.145.172.50 | 0.0 | 25 |
| `hades-tool-calling.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 35.245.67.216 | 0.0 | 25 |
| `hades-vbrowser.api.gcp.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.86.225.51 | 0.0 | 25 |
| `hades-vendor.api.gcp.grok-sandbox.com` | dead | `2026-11-21T20:03:38Z` | 50 | TIMEOUT | 34.46.244.70 | 0.0 | 25 |
| `ic-prod-h100.hades-api.grok-sandbox.com` | dead | `2026-10-15T04:32:07Z` | 157 | TIMEOUT | 136.70.140.203 | 0.0 | 25 |
| `iowa.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.67.185.15 | 0.0 | 25 |
| `janetl.hades-api.grok-sandbox.com` | dead | `2026-11-09T22:58:08Z` | 75 | TIMEOUT | 136.116.144.143 | 0.0 | 25 |
| `lv.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | REFUSED | 34.16.250.174 | 0.0 | 25 |
| `mh.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 35.227.115.226 | 0.0 | 25 |
| `mini.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 104.196.162.208 | 0.0 | 25 |
| `nevada.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.125.95.100 | 0.0 | 25 |
| `nxat9edg.email.grok.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 137.22.224.203 | 0.0 | 25 |
| `odyssey.hades-api.grok-sandbox.com` | dead | `2026-08-21T18:53:47Z` | 352 | TIMEOUT | 34.86.181.21 | 0.0 | 25 |
| `ohio.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.162.150.75 | 0.0 | 25 |
| `rl.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.21.58.27 | 0.0 | 25 |
| `rl2.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.138.9.57 | 0.0 | 25 |
| `sip.voice.x.ai` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 8.228.120.166 | 0.0 | 25 |
| `st.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 34.145.172.50 | 0.0 | 25 |
| `tool-calling.hades-api.grok-sandbox.com` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 35.245.67.216 | 0.0 | 25 |
| `us-east-1-raw.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 184.192.60.67, 3.209.50.254, 3.233.188.96 | 0.0 | 25 |
| `us-east-4-raw.api.x.ai` | dead | `2026-12-10T04:05:56Z` | 19 | TLS_CERT_ERROR | 34.48.4.24 | 20.0 | 25 |
| `us-south-1-pltr.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 199.16.156.221 | 0.0 | 25 |
| `us-west-1-raw.api.x.ai` | dead | `2026-08-21T10:45:25Z` | 354 | TIMEOUT | 199.16.156.218 | 0.0 | 25 |
| `vbrowser.hades-api.grok-sandbox.com` | dead | `2026-08-21T13:09:03Z` | 353 | TIMEOUT | 34.86.225.51 | 0.0 | 25 |
| `vendor.hades-api.grok-sandbox.com` | dead | `2026-11-21T20:03:38Z` | 50 | TIMEOUT | 34.46.244.70 | 0.0 | 25 |

## Discovery

Discovery state updated: `2026-12-19T22:03:49Z`

## Notes

- Public active DNS file: `Grok_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
