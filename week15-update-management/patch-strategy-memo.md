# Patch Strategy Memo

## 1. Ring Rationale
Windows endpoints are separated into two update rings:
- **Pilot Ring (`ACME-Ring-1-Pilot`):** Created `11/03/26, 09:50:39 AM`. Assigned to **`ACME-Pilot-Devices`** (`Active`, `1 devices, 0 users`, with no excluded groups). This group receives updates first so that compatibility issues and crashes show up in an isolated lab VM before other devices are affected.
- **Production / Standard Ring (`ACME-Ring-2-Standard`):** Created `11/05/26, 02:08:56 PM`. Targets **`ACME-Standard`** (`Active`, currently `0 devices, 0 users`) and **excludes `ACME-Pilot-Devices`** (`Active`, `1 devices, 0 users`) to prevent overlap in policy. Receives their updates after the Pilot ring finishes its validation window without major incidents.

## 2. Deferral & User Experience Choices
All deferrals, deadlines, and grace periods are measured in **days** (captured `2026-11-05`):

| Setting | Pilot Ring (`ACME-Ring-1-Pilot`) | Standard Ring (`ACME-Ring-2-Standard`) | Reasoning |
| :--- | :--- | :--- | :--- |
| Servicing channel | `General Availability channel` | `General Availability channel` | Avoids Pre-release instability (`Enable pre-release builds`: `Not Configured`). |
| Microsoft product updates | `Allow` | `Allow` | Keeps Office/Microsoft apps updated alongside Windows. |
| Windows drivers | `Allow` | `Allow` | Updates hardware drivers automatically. |
| Quality update deferral (days) | `0` | `7` | Pilot tests monthly security updates immediately; Standard waits 7 days for validation. |
| Feature update deferral (days) | `7` | `30` | Standard defers major feature updates 30 days to reduce workflow disruption. |
| Upgrade Windows 10 to Windows 11 | `No` | `No` | Prevents unintended OS upgrades. |
| Feature update uninstall period (days) | `10` | `10` | Preserves a 10-day rollback window after feature updates. |
| Automatic update behavior | `Auto install at maintenance time` | `Auto install at maintenance time` | Installs outside active working hours (`8 AM` - `5 PM`). |
| Deadline for feature updates (days) | `7` | `14` | Makes sure that the endpoints cannot stop feature updates indefinitely. |
| Deadline for quality updates (days) | `2` | `3` | Keeps the security patching timely while giving Standard users slightly more flexibility. |
| Grace period (days) | `1` | `2` | Gives users time to save work before a forced restart after the deadline. |
| Auto reboot before deadline | `No` | `No` | Avoids reboots during active hours. |
| Pause / Check for updates options | `Enable` / `Enable` | `Enable` / `Enable` | Allows local visibility and temporary user pause if needed. |
| Notification level | Default Windows Update notifications | Default Windows Update notifications | Standard user experience without hiding critical alerts. |

**Delivery Optimization:** The Settings catalog profile **`ACME-Delivery-Optimization-Review`** sets **DO Download Mode** to **`HTTP blended with peering behind the same NAT`** and is assigned to **`ACME-Standard`** (`0 devices, 0 users`, no excluded groups). Peer sharing behind the same NAT reduces the bandwidth on Patch Tuesday mornings compared to HTTP-only downloads, though active device groups must be added to **`ACME-Standard`** before the profile applies to the endpoints.

## 3. Monitoring Strategy
Rollout health is tracked through Microsoft Intune (**Devices → Windows updates** ring monitors and **Reports → Windows updates**):
- **Ring policy check-in status:**
  - `ACME-Ring-1-Pilot`: `Feature: Running`, `Quality: Running`, `1 Succeeded / 0 Error / 0 Conflict / 0 Not applicable`.
  - `ACME-Ring-2-Standard`: `Feature: Running`, `Quality: Running`, `0 Succeeded / 0 Error / 0 Conflict / 0 Not applicable` (expected while `ACME-Standard` has `0` devices).
- **Feature & Expedited Quality summaries:** Both reports show `0 items` (generated `11/05/2026, 02:11 PM`).
- **Failure Triage:** When a device reports `Failed` or lags behind the target quality update, inspect **Settings → Update & Security → View update history** on the endpoint for error codes.
- **Cadence:** Review metrics within 24-48 hours after Patch Tuesday release and before the 7-day Standard ring deferral expires.

## 4. Continuity and Recovery Proof
- **Monitoring Signal:** Check the **ACME-Ring-1-Pilot** monitor (`pilot-ring-monitor.png`), the **Windows quality update distribution** report (`quality-update-report.png` / `quality-distribution-table.txt`), and the **Windows quality update device version** report (`device-update-status.jpg`) for failing installs, stalled check-ins, or devices that are lagging behind the current monthly security update (`2026-10 B`).
- **Escalation Trigger:** A **10% or higher failure rate** in the Pilot ring, or a verified critical application crash/regression triggers an immediate rollout hold. (A 5-10% error rate triggers a targeted investigation on each device.)
- **Rollback / Recovery Path:**
  1. **Pause** `ACME-Ring-2-Standard` in Intune (*Devices → Windows updates → Update rings → Properties → Pause*) to stop deployment while investigating.
  2. Triage affected endpoints by the Windows Update history and check-in timestamps.
  3. If a faulty quality update is already installed, use the ring's **Uninstall** action (available in the `ACME-Ring-1-Pilot` and `ACME-Ring-2-Standard` action bars) or uninstall locally; escalate to Microsoft Support if the issue is a confirmed Microsoft regression.
  4. Resume `ACME-Ring-2-Standard` only after remediation is confirmed in Pilot.