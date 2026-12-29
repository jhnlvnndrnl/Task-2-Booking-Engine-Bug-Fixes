# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar had no 11 pm (`23:00`) slot on Fridays and Saturdays, even though it is open until midnight (`24:00`). | `src/slots.js`, `openHours()`: always used `venue.closes` (`23:00`) and ignored `venue.lateClose` for Friday/Saturday. | Checked `venue.lateClose?.days.includes(day)` and used `venue.lateClose.closes` when matched. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | | | | | |

## The migration I added

File name, what it creates, and why a check in JavaScript alone could not stop double bookings.

## Replay results

- Self-check day 2026-11-28: paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.
- Proof day 2026-12-05: paste the `fingerprint` line.

## One thing I learned

Two or three sentences.
