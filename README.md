# Federati receipts anchor
One line per day: date, receipt-log file, event count, head hash (SHA-256 of the newest signed event). Tamper-evident, not immutable: a log cut back or rewritten no longer matches a head published earlier. Each day's file has an OpenTimestamps proof (anchors.log.ots, upgrade later with `ots upgrade`). No receipt contents are published.
