# AutoAssist

AI-based vehicle damage assessment and garage locator.

**Status: Planned.** Development starts after 5th-semester exams. Nothing below is built yet; this README is the plan and it will be updated as each phase is completed.

## Problem

After an accident or damage, vehicle owners struggle to estimate the repair cost and to find a reliable garage nearby. Garages receive vague requests with no photos and no idea of the damage.

## Solution

A verified user uploads photos of the damage. An ML model classifies the damage type and severity, nearby garages are shown on a map, and the user can book a slot and track the service status.

## Planned features

| Feature | How | Why |
|---|---|---|
| Photo capture | Browser camera (`getUserMedia`) | Easy input from a phone or laptop |
| Damage classification | Transfer learning (MobileNet / EfficientNet), 3-4 classes (dent, scratch, broken glass) | Core AI feature |
| Garage locator | Leaflet + OpenStreetMap | Nearby garages and distance |
| Sign-in verification | Email OTP + JWT | Verified users only |
| Roles | Customer, Garage owner, Admin | Separate dashboards |
| Booking | Slot booking with status: Booked, In service, Done | Real workflow |
| Damage report | PDF with severity and an estimated cost range | Professional output |
| Notifications | Email on booking status change | Practical feature |

## Tech stack

- Backend: Java, Spring Boot, Spring Security, Spring Data JPA, MySQL
- Frontend: React (responsive, installable web app)
- ML service: Python, FastAPI, TensorFlow/Keras
- Auth: Email OTP, JWT
- Maps: Leaflet, OpenStreetMap

## Architecture (planned)

```
React frontend  ->  Spring Boot REST API  ->  MySQL
                          |
                          +->  FastAPI ML service (damage classification)
```

## Database (planned tables)

- `users` (id, name, email, password_hash, role, verified)
- `garages` (id, owner_id, name, address, lat, lng, phone)
- `damage_reports` (id, user_id, image_path, damage_type, severity, est_cost_min, est_cost_max, created_at)
- `bookings` (id, report_id, garage_id, slot_time, status)

## API (planned)

- `POST /auth/register`, `POST /auth/verify-otp`, `POST /auth/login`
- `POST /reports` (upload photo, returns classification)
- `GET /garages?lat=&lng=&radius=`
- `POST /bookings`, `PATCH /bookings/{id}/status`
- `GET /reports/{id}/pdf`

## Roadmap

- [ ] Phase 0 (Dec 2026): repo setup, schema, project skeletons
- [ ] Phase 1 (Jan 2027): auth with OTP + JWT, roles
- [ ] Phase 2 (Feb 2027): photo upload + ML service. **MVP**
- [ ] Phase 3 (Mar 2027): map and garage search
- [ ] Phase 4 (Mar-Apr 2027): booking, PDF report, email notifications

## Known limitations

- The estimated cost range is rule-based on severity, not predicted by ML.
- Classification accuracy depends on the dataset (to be finalized from public car-damage datasets).

## Author

Paawan Singhai, B.Tech AIML