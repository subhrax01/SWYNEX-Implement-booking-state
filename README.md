# SWYNEX | Booking State Management

A Flutter/Dart project repository focused on **field-service booking state management**, JSON state inspection, and technician time-slot conflict validation.

**Internship:** SWYNEX Technologies — App Development Internship  
**Task:** 03 — Implement Booking State

---

## Project Overview

This task focuses on maintaining booking records and preventing a technician from being assigned to an already occupied time slot. The documented workflow uses a set of 24 synthetic booking records and distinguishes active bookings from terminal booking states.

## Core Concepts

- **Booking state management:** Maintain a consistent collection of booking records.
- **State inspection:** Represent booking state in JSON for review and debugging.
- **Slot conflict detection:** Check technician and time-slot combinations before accepting a booking.
- **Active booking statuses:** `pending` and `open`.
- **Terminal booking statuses:** `closed` and `cancelled`.
- **Validation:** Reject incomplete booking input and conflicting slot assignments.

## Booking Validation Logic

A technician/time-slot combination is treated as occupied when an existing booking for that same technician and slot has an active status (`pending` or `open`).

Bookings in terminal states (`closed` or `cancelled`) should not be treated as active conflicts. A booking that has already reached a terminal state should not be cancelled again.

## Repository Contents

| File | Description |
| --- | --- |
| `practice-data.csv` | 24 synthetic booking records used as the practice dataset |
| `mock-input.json` | JSON representation of the sample booking records |
| `data-dictionary.csv` | Field names, examples, and descriptions |
| `validation-template.csv` | Template for recording test cases and observed results |
| `Screenshot 2026-12-28 192520.png` | Screenshot showing the occupied-slot rejection |
| `Screenshot 2026-12-28 192552.png` | Screenshot showing the JSON state view |
| `pubspec.yaml` | Flutter package configuration |
| `analysis_options.yaml` | Dart analyzer and lint configuration |

## Sample Data Structure

Each booking record contains the following fields:

| Field | Description | Example |
| --- | --- | --- |
| `booking_id` | Unique synthetic booking identifier | `BOOKING-0001` |
| `service` | Requested service | `Installation` |
| `slot` | Booking time slot | `09:00` |
| `status` | Current booking state | `pending` |
| `technician` | Assigned technician | `Tech-B` |

The included data is fictional and intended only for development and testing.

## Screenshots

### Occupied-slot validation
![Occupied slot rejection](Screenshot%202026-12-28%20192520.png)

### JSON booking state
![Booking state JSON view](Screenshot%202026-12-28%20192552.png)

## Validation Scenarios

The project documentation describes these expected scenarios:

| Test ID | Scenario | Expected behaviour |
| --- | --- | --- |
| T01 | Available technician and slot | Booking can be created |
| T02 | Missing or empty service | Input is rejected |
| T03 | Technician slot already occupied | Conflicting booking is rejected |

Use `validation-template.csv` to record the actual observed result and evidence for each test. Do not treat the template as completed test evidence.

## Technology

- Flutter
- Dart
- Material Design 3
- JSON and CSV data formats

## Current Repository Scope

This repository currently contains the sample datasets, configuration files, screenshots, and validation template. The Flutter application source file referenced in earlier task notes (`main.dart`) is not present in the current repository contents. Therefore, the application cannot be built or run from this repository as currently published.

To make this a fully reproducible Flutter project, add the application source code and then include the exact setup and run commands.

## Author

**Subhranil Paul**  
B.Sc. Computer Science (Honours) Student  
SWYNEX Technologies — App Development Internship

---

*Created for practising booking-state modelling, validation rules, structured data, and conflict detection.*
