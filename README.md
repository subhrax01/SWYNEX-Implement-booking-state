# SWYNEX - Implement Booking State (Task 03)

Simulated **Field Service Booking** state management prototype built with **Flutter & Dart** (`Material 3`) for the SWYNEX Technologies App Development Internship (Curriculum V2 / Task 03).

## 1. Key Features Implemented
- **Persisted State Store (`BookingStateStore`):** Centralized in-memory state repository initialized with all 24 synthetic records from `practice-data.csv` (`booking_id`, `service`, `slot`, `status`, `technician`).
- **JSON State Export & Reset:** Built-in **Persisted State (JSON)** dialog (`{ }` icon) to inspect live booking state in JSON format matching `mock-input.json` and reset back to the baseline 24 records.
- **Occupied Slot Conflict Guard:** `findConflict(technician, slot)` checks active bookings (`pending` or `open`). Attempting to book an occupied technician + slot is rejected with both an inline warning banner and a red SnackBar alert.
- **Terminal-State Protection:** Bookings in `closed` or `cancelled` state cannot be cancelled again.

## 2. Validation Summary (`validation-results.csv`)
| test_id | test_case | result | evidence |
| :--- | :--- | :--- | :--- |
| T01 | Normal input (available slot) | PASS | Created & reflected in Persisted JSON view |
| T02 | Missing/empty service input | PASS | Blocked with orange SnackBar warning |
| T03 | Occupied slot (`Tech-B`, `09:00`) | PASS | Rejected with red banner & SnackBar (`BOOKING-0001`) |

## 3. Repository Contents
- `main.dart` — Complete Flutter app with `BookingStateStore` & slot-conflict validation
- `practice-data.csv` — Original supplied practice dataset (24 records)
- `data-dictionary.csv` — Field definitions
- `mock-input.json` — Supplied JSON input reference
- `validation-results.csv` — Completed validation evidence (T01–T03)
- Screenshots: `Screenshot 2026-12-28 192520.png` (slot rejection), `Screenshot 2026-12-28 192552.png` (JSON state view)
- `README.md` — Documentation, setup, assumptions, and limitations
