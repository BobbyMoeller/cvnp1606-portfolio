# Intune Remote Actions Checklist

**Reference Device Observed:** `CVNP1601_SWOS` (`VMware20,1`, last check-in `11/02/2026, 09:14 PM`)
**Evidence Sources:** `captures/device-actions.png`, `captures/device-actions-removal-menu.jpg`

> **Authorization Principle:** If a technician can reverse the action without needing anyone else, it is a **Technician-level** action. If the action is irreversible or will affect user/company data, **Manager authorization** is required before doing it.

| Remote Action | Intune Menu Location | Description | Authorization Level | Reversibility | Required Ticket Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sync** | Top action bar | Makes the device to check in with Intune immediately and apply pending policies. Try this first when a recent change is not reflecting. | Technician | Reversible | Ticket #, device name, reason for sync, timestamp, and check-in confirmation result. |
| **Restart** | `Remote actions` dropdown | Makes a device reboot to complete pending updates or apply policy changes. | Technician | Reversible | Ticket #, device name, reason for restart, user notification status, and confirmation the device returned online. |
| **Remote lock** | `Secure` dropdown | Immediately locks the device screen to protect data when a device is reported lost or stolen. | Technician | Reversible | Ticket #, device name, requester identity, lost/stolen confirmation, timestamp, and follow-up status. |
| **Wipe** | `Remove data` dropdown | Performs a factory reset, removing all data and reinstalling Windows. | Manager authorization required | Irreversible | Ticket #, device name, written manager approval, data-loss confirmation, reason (e.g., lost, compromised, or repurpose), and timestamp. |
| **Retire** | `Remove data` dropdown | Removes company data and unenrolls the device from Intune. On BYOD devices, personal data remains intact. | Manager authorization required (corporate devices) | Irreversible (unenrolls device; company data removed) | Ticket #, device name, ownership type (corporate vs. BYOD), manager approval (for corporate), offboarding/reason, and timestamp. |
| **Fresh start** | `Remove data` dropdown | Reinstalls Windows while optionally preserving user data; used when an endpoint is too degraded to remediate normally. | Manager authorization required | Irreversible for removed apps/OS state | Ticket #, device name, written manager approval, data-preservation option selected, prior troubleshooting attempted, and timestamp. |
