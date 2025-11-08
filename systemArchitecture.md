# Habitude System Architecture

## Overview
Habitude is a mobile-first application built around capturing frequent, lightweight reflection inputs and surfacing patterns back to the user. The system is designed to be simple, privacy-respectful, and low-friction.

The architecture follows a client–server model with real-time sync for user entries.

---

## Architecture Diagram (Logical)

Mobile App (React Native)
|
| REST API / HTTPS
|
Backend Server (Node.js + Express)
|
| Secure Data Access (SDK)
|
Database (Firestore)


---

## Frontend (Mobile App)
- Built using **React Native** for cross-platform delivery.
- Local caching used to ensure offline journaling.
- UI organized into four core screens:
  1. Daily Check-In Prompt
  2. Habit Reflection Journal
  3. Mood/Trigger Log
  4. Weekly Summary Dashboard

The UI will prioritize **minimal cognitive load**, soft visuals, and short text entry flows.

---

## Backend (API Layer)
- Developed using **Node.js + Express**.
- Responsible for:
  - Authentication validation
  - Storing reflection entries and logs
  - Generating weekly summaries
  - Basic query-based pattern detection (e.g., "You log this emotion often at night")

Endpoints (MVP):


POST /entry - Save daily reflection entry
GET /entries - Retrieve journal history
GET /summary - Generate weekly pattern summary

## Database
Option: **Firestore** (document-based)
- Suitable for journaling + reflection logs
- Real-time sync
- Offline caching support on mobile

Example Collections:

users/{userId}
entries/{entryId}
patterns/{patternId}

Data Model (Simplified):
```json
{
  "timestamp": "...",
  "habitType": "mindless scrolling",
  "emotion": "anxious",
  "contextNotes": "late night, couldn't sleep"
}


