# Task 2: Booking Engine Bug Fixes

# Bug log


| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
|---|---|---|---|---|---|
| 1 | C2 | Saturday 11 PM slot was missing at Vijay Nagar. | `src/slots.js`, `openHours()`: regular closing time was used instead of the late closing time on Friday and Saturday. | Updated the logic to use `lateClose` when applicable. | `test/slots.test.js`: VN-C1 on a Saturday also has the late 23:00 slot |
| 2 | C3 | Thursday 5 PM Box Cricket showed ₹800 instead of ₹1,400. | `src/pricing.js`, `priceFor()`: peak-hour pricing was incorrect. | Corrected the peak price to 140000 paise. | `test/pricing.test.js`: weekday box cricket: off-peak before 17:00, peak from 17:00 |
| 3 | C5 | Indian mobile number with +91 was rejected. | `src/phone.js`, `normalisePhone()`: country codes and separators were not handled correctly. | Added normalization for +91, 91, 0 prefixes and common separators before validation. | `test/holds.test.js`: one phone number may hold at most 2 slots at a time, however it is written |

## Test results

- Before fixes: 22 passed, 17 failed (39 total).
- After fixes: 29 passed, 10 failed (39 total).
- Improvement: 7 additional tests passing.

## One thing I learned

I learned how small bugs in slot availability, pricing conditions, and phone number validation can affect a booking system. I also learned how to reproduce bugs, understand their root causes, fix them individually, and verify the changes using automated tests.


## The migration I added

File: db/migrations/001_create_tables.sql

It creates two tables: holds for temporary reservations and bookings for confirmed bookings. It also creates indexes on slot_id and phone to make database lookups faster.

A JavaScript-only availability check cannot reliably prevent double bookings because two simultaneous requests can both check availability before either request saves its hold. Preventing this reliably requires database-level atomic protection.

## Replay results

- Self-check day 2026-11-28: paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.
- Proof day 2026-12-05: paste the `fingerprint` line.

## One thing I learned

Two or three sentences.
