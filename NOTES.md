Mobile Scan 1.0.3

- App lock: the app stays locked until it has been unlocked in this run, and a failed fingerprint prompt keeps it locked. Speed tests, dialogs and the map can't be seen or started behind the lock.
- Backups: restoring checks the whole backup first and replaces everything in one go, keeps your lock, data warning and server choices, and reapplies the speed-test schedule and monitor. Writing a backup is read back and the previous one put back if it fails. Weekly backup tells you if the schedule couldn't be set.
- Speed tests: always run over mobile data (never Wi-Fi), fail properly when the download or upload didn't work instead of showing a false speed, and Back cancels a running test. Scheduled tests stop when the schedule is turned off.
- Reports, CSV and KML: only readings you logged are included; two-SIM phones keep each SIM's readings apart; KML text is escaped; PDFs say when a table was cut short and mark readings with no signal value.
- Keep data for: old trail points, events and speed-test locations are now really removed as the setting says.
- Learning masts only happens when Learn is on. The app and the monitor no longer log the same event twice. Clearing the trail resets the nearby and serving masts. Delete counts are real.
- Signal readings: old cell readings are ignored, and "Signal not reported" is shown instead of a made-up value. The compass hint follows screen rotation; graphs show the last 3 minutes with gaps where there was no reading.
- Map: dead spots are worked out off the main thread, the serving mast and link hide with the Masts layer, opening a point from elsewhere works on the first try, and downloads and browsing don't fight over the network.
- Speeds show the same units everywhere. The Home speed test button uses your data SIM. The data allowance says when it's waiting for permission.
- Ofcom text: complaints raised from 8 April 2026 can go to the ombudsman after 6 weeks (or sooner with a deadlock letter).
- Accessibility: bottom tabs and map layer chips read properly with a screen reader; the purple header now has enough contrast for white text; the onboarding page explains clearly what goes online.

Installs over the earlier version and keeps everything.
