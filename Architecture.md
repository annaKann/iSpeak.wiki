# Architecture

## Overview

This document describes the architecture of the iSpeak app, showing the interaction between the frontend and backend components. The app is built using FlutterFlow for the frontend, Firebase for backend services, and integrates with Gemini API and ElevenLabs API for AI-powered voice generation.

---

## Architecture Diagram

<img width="1536" height="1024" alt="Image" src="https://github.com/user-attachments/assets/2784db1f-c007-4c89-8bba-2bf881545ec8" />

---

## Frontend Architecture

Built with FlutterFlow, the frontend handles all user interactions and UI components.

| Screen | Description |
|--------|-------------|
| Login/Signup | User authentication with email and password |
| Onboarding | Profile setup with goals, target date, and rewards |
| Home | Voice selection, intensity mode, start workout |
| Voice Selection | Browse and select celebrity voice personas |
| Workout Session | Timer, audio playback, pause/play controls |
| Workout Result | Session summary, streak update |
| Progress | Workout history, stats, streaks |
| Profile | User goals and rewards management |

---

## API / Cloud Functions

| Service | Purpose |
|---------|---------|
| Gemini API | Generates personalized motivational scripts based on user goals |
| ElevenLabs API | Converts text scripts into celebrity-style audio |

---

## Backend Architecture

| Service | Purpose |
|---------|---------|
| Firebase Authentication | Manages user accounts and login sessions |
| Firestore Database | Stores user data, goals, rewards, workout history |
| Firebase Storage | Stores generated audio files (if applicable) |

---

## Data Flow

1. User logs in or signs up via Firebase Authentication
2. User sets goals during onboarding, saved to Firestore
3. User selects voice and starts workout
4. App sends user goals to Gemini API
5. Gemini returns personalized motivational script
6. Script sent to ElevenLabs API
7. ElevenLabs returns audio in selected voice
8. Audio plays during workout session
9. Workout data saved to Firestore when session ends

---

## Database Schema
users/
└── {userId}/
├── uid: string
├── username: string
├── email: string
├── sessionAmount: number
├── lastWorkoutDate: timestamp
│
├── goals/
│    └── {goalId}/
│         ├── goalTitle: string
│         ├── targetDate: timestamp
│         ├── reward: string
│         └── is_active: boolean
│
└── workouts/
└── {workoutId}/
├── duration_seconds: number
├── voice_used: string
├── intensity_mode: string
└── completed_at: timestamp
---

## Security

| Layer | Implementation |
|-------|----------------|
| Authentication | Firebase Auth (email/password) |
| Database Rules | Firestore rules restrict access to user's own data |
| API Keys | Stored securely, not exposed in frontend |