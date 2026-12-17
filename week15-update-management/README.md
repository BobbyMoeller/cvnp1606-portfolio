Bobby Moeller

Matt M

CVNP1606

12/16/2026

In this scenario, ACME branch devices missed the last patch cycle, and Riley needs a controlled rollout strategy before the next Patch Tuesday. Emily's device is one of two pilot machines flagged to receive updates first. I must document a pilot-and-production update ring strategy, write a patch strategy memo with a full continuity and recovery proof, produce a remote actions checklist that establishes authorization boundaries, and interpret the Intune update compliance report to produce a rollout health summary. Maya will review the patch strategy memo before any production ring configuration is changed.

First, I reviewed the provided screenshots, first was the update ring policies in Intune and captured the properties, settings, deadlines, and assignments for both ACME-Ring-1-Pilot and ACME-Ring-2-Standard. I confirmed on the screenshot that ACME-Ring-1-Pilot is assigned to ACME-Pilot-Devices (1 device) with a 0-day quality deferral, 7-day feature deferral, 2-day quality deadline, and 1-day grace period, while ACME-Ring-2-Standard targets the empty ACME-Standard group (0 devices) with ACME-Pilot-Devices excluded, using a 7-day quality deferral, 30-day feature deferral, 3-day quality deadline, and 2-day grace period. Next, I navigated to Reports → Windows updates screenshot and reviewed the Windows quality update distribution report (showing 1 device on 2026-10 B and 1 device on 2026-08 B), the Windows quality update device version report (CVNP1601_SWOS on 10.0.26200.9711 and CVNP1606-LAB on 10.0.26200.9168), and the Feature and Expedited Quality summaries (Which had 0 items each). I used these findings to write patch-strategy-memo.md covering the reason for the rings, deferral choices, monitoring strategy, and recovery steps. I then reviewed the ACME-Delivery-Optimization-Review profile screenshots and inspected the Intune remote action bar on CVNP1601_SWOS—capturing Sync, Restart, Retire, Wipe, and Fresh start—before writing remote-actions-checklist.md with the authorization levels, if these actions, and documentation requirements. Finally, I wrote rollout-health-summary.md using the device counts and versions, recommending the targeted investigation of CVNP1606-LAB.


Evidence:

Screenshot Folder: Screenshots that go with each step

patch-strategy-memo.md

remote-actions-checklist.md

rollout-health-summary.md

evidence-report.txt


Portfolio Card: I reviewed Intune Windows Update rings, Delivery Optimization, and update distribution reporting, documented a continuity and recovery patch strategy with safe rules for remote actions, and produced a rollout health summary that recommended targeted remediation for an out-of-date lab endpoint.
