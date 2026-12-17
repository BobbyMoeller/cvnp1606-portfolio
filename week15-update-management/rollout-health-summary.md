# Rollout Health Summary

## Source Reports Used
- `quality-distribution-table.txt` / `quality-update-report.png` — **Windows quality update distribution** (Scope tag: `Default`, generated `11/05/2026, 02:14 PM`; aggregate counts across `10` rows)
- `device-update-status.jpg` — **Windows quality update device version** (generated `11/05/2026, 02:17 PM`, `2 items`)
- `pilot-ring-properties.txt` / `pilot-ring-monitor.png` — **ACME-Ring-1-Pilot** policy check-in status
- `production-ring-properties.txt` — **ACME-Ring-2-Standard** policy check-in status
- `feature-update-report.png` — **Windows Feature updates** summary (generated `11/05/2026, 02:11 PM`, `0 items`)
- `expedited-quality-summary.png` — **Windows Expedited Quality updates** summary (generated `11/05/2026, 02:11 PM`, `0 items`)

## Quality Update Distribution (`quality-distribution-table.txt`)
| Update | Update Type | Release Date | Devices on Update | % of All Devices |
| :--- | :--- | :--- | :--- | :--- |
| `2026-08 B` | Monthly security update | `08/11/2026` | `1` | `50.00%` |
| `2026-10 B` | Monthly security update | `10/13/2026` | `1` | `50.00%` |
| `2026-08 D`, `2026-09 B`, `2026-09 D`, `2026-09 OOB` (x3), `2026-10 D`, `Older releases` | Other releases | Various | `0` | `0.00%` |
| **Total Devices** | | | **`2`** | **`100.00%`** |

## Observed Per-Device Versions (`device-update-status.jpg`)
| Device Name | OS Version | Feature Version | Quality Update | Managed By | Last Check-in |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CVNP1601_SWOS` | `10.0.26200.9711` | Windows 11, 25H2 | `2026-10 B` | Intune | `11/05/2026, 01:58` *(AM/PM truncated)* |
| `CVNP1606-LAB` | `10.0.26200.9168` | Windows 11, 25H2 | `2026-08 B` | Intune | `11/05/2026, 08:13` *(AM/PM truncated)* |

## Summary Counts by Status
| Status Category | Device Count | Percentage | Notes |
| :--- | :--- | :--- | :--- |
| **Current (`2026-10 B`) / Policy Succeeded** | `1` | `50.00%` | `CVNP1601_SWOS` is on `2026-10 B`; `ACME-Ring-1-Pilot` reports `1 Succeeded, 0 Error, 0 Conflict, 0 Not applicable`. |
| **Pending / Behind (`2026-08 B`)** | `1` | `50.00%` | `CVNP1606-LAB` is two monthly security updates behind (`2026-08 B` vs. `2026-10 B`). |
| **Error / Failed** | `0` | `0.00%` | No policy errors reported on `ACME-Ring-1-Pilot` or `ACME-Ring-2-Standard` (0 targeted devices in Standard). |
| **Total Devices** | **`2`** | **`100.00%`** | Small device count is expected in an isolated lab tenant. |

## Recommendation
**Chosen Recommendation:** **Investigate specific devices**

## Evidence Driving This Recommendation
- **No ring-level policy errors:** `ACME-Ring-1-Pilot` shows `1 Succeeded, 0 Error, 0 Conflict, 0 Not applicable`, and `ACME-Ring-2-Standard` shows `0` across all counts because `ACME-Standard` is currently empty. There is no evidence of a Microsoft regression or widespread failure requiring a ring pause or Microsoft support escalation.
- **One device is behind by two monthly security updates:** Per `quality-distribution-table.txt` and `device-update-status.jpg`, `50.00%` of lab devices (`1` of `2`) are on `2026-10 B` (`CVNP1601_SWOS`), while the other `50.00%` (`CVNP1606-LAB`) remains on `2026-08 B` (`10.0.26200.9168`).
- **Empty Standard / Delivery Optimization group:** Both `ACME-Ring-2-Standard` and `ACME-Delivery-Optimization-Review` are assigned to `ACME-Standard`, which currently has `0 devices, 0 users`.
- **Next action:** Trigger a **Sync** on `CVNP1606-LAB`, verify whether it is assigned to `ACME-Pilot-Devices` or unassigned, inspect its local Windows Update history for pending reboots or install errors, and populate `ACME-Standard` when expanding beyond the single pilot VM.