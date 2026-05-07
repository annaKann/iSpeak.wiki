# API Documentation

This page documents every API the iSpeak app interacts with, including Firebase SDK calls (Authentication, Firestore, Cloud Storage, Analytics) and the external BuildShip orchestration endpoint that powers our AI audio generation pipeline.

---

## Table of Contents

- [Firebase Authentication](#firebase-authentication)
- [Cloud Firestore](#cloud-firestore)
- [Firebase Cloud Storage](#firebase-cloud-storage)
- [Firebase Analytics](#firebase-analytics)
- [BuildShip — Audio Generation Endpoint](#buildship--audio-generation-endpoint)
- [External Services Behind BuildShip](#external-services-behind-buildship)

---

## Firebase Authentication

iSpeak uses Firebase Authentication for all user identity management — sign up, sign in, password reset, and session management. FlutterFlow integrates Firebase Authentication natively, so calls are made through the Firebase SDK rather than direct REST endpoints.

### Sign Up (Email / Password)

- **Action:** Create a new account
- **SDK Method:** `createUserWithEmailAndPassword(email, password)`
- **Inputs:** `email` (string), `password` (string)
- **Output:** A `User` object containing a unique `uid` that ties the user to their Firestore document
- **Used on:** Signup tab of the Login/Signup page
- **On success:** Navigate to homePage; create a corresponding user document in the `users` Firestore collection

### Sign In (Email / Password)

- **Action:** Authenticate an existing user
- **SDK Method:** `signInWithEmailAndPassword(email, password)`
- **Inputs:** `email` (string), `password` (string)
- **Output:** Authenticated `User` object with `uid`
- **Used on:** Login tab of the Login/Signup page
- **On success:** Navigate to homePage and load the user's Firestore document

### Sign Out

- **Action:** End the current user session
- **SDK Method:** `signOut()`
- **Inputs:** None
- **Output:** None
- **Used on:** Profile/Settings page
- **On success:** Navigate to Login page

---

## Cloud Firestore

iSpeak uses Cloud Firestore as its NoSQL document database for all structured user data. All reads and writes go through the Firebase SDK and are governed by Firestore security rules tied to the authenticated user's `uid`.

### `users` Collection

Each authenticated user has one corresponding document in the `users` collection, keyed by their Firebase Authentication `uid`.

**Document fields:**

| Field | Type | Description |
|---|---|---|
| `uid` | string | Firebase Authentication UID (also used as the document ID) |
| `email` | string | User's email address |
| `selectedCelebrityName` | string | Name of the celebrity voice the user has chosen (e.g., "Dwayne Johnson") |
| `selectedVoiceId` | string | ElevenLabs voice ID for the chosen celebrity |
| `selectedPersonality` | string | Personality preset associated with the celebrity (used for prompt construction) |
| `selectedImageUrl` | string | URL of the celebrity's image in Cloud Storage |
| `selectedIntensity` | string | User-selected intensity mode: "Light", "Standard", or "Intense" |
| `workoutAudiopath` | string | URL of the most recently generated motivational audio MP3 in Cloud Storage |
| `last_active` | timestamp | Last time the user opened the app — used for retention/churn metrics |
| `created_at` | timestamp | Account creation timestamp — used to flag returning vs. new users |
| `nps_score` | integer | NPS survey response (0-10), populated after the user completes the in-app NPS survey |

### Common Operations

- **Read user document:** `firestore.collection('users').doc(currentUser.uid).get()` — called on app load and home page render to populate App State variables
- **Update voice selection:** `firestore.collection('users').doc(currentUser.uid).update({ selectedVoiceId, selectedCelebrityName, selectedPersonality, selectedImageUrl })` — called when a user taps a celebrity card on the Voice Selection page
- **Update intensity:** `firestore.collection('users').doc(currentUser.uid).update({ selectedIntensity })` — called when a user taps Light/Standard/Intense on the home page
- **Update last_active:** `firestore.collection('users').doc(currentUser.uid).update({ last_active: serverTimestamp() })` — called on the home page load action
- **Save generated audio path:** `firestore.collection('users').doc(currentUser.uid).update({ workoutAudiopath })` — called after BuildShip returns a successful MP3 URL
- **Update NPS score:** `firestore.collection('users').doc(currentUser.uid).update({ nps_score })` — called when the user submits the in-app NPS survey

---

## Firebase Cloud Storage

iSpeak uses Firebase Cloud Storage for all binary files — celebrity images and generated motivational audio MP3s. Files are referenced from Firestore by their public download URL.

### Stored Assets

- **Celebrity images:** Pre-uploaded portraits of each celebrity voice, displayed on the Voice Selection page and home page. Path pattern: `/celebrities/{celebrityName}.jpg`
- **Generated audio MP3s:** Audio files produced by the BuildShip → ElevenLabs pipeline. Path pattern: `/audio/{userId}/{timestamp}.mp3`

### Operations

- **Read image:** Image URLs are read directly from Firestore documents (the `selectedImageUrl` field) and rendered in FlutterFlow Image widgets
- **Write generated audio:** Handled server-side by BuildShip — the BuildShip workflow writes the MP3 to Cloud Storage and returns the public URL, which the app then saves to Firestore

---

## Firebase Analytics

Firebase Analytics is used to track user behavior for the HEART framework metrics. FlutterFlow auto-logs several events; we also log custom events for app-specific actions.

### Auto-Logged Events (FlutterFlow Built-Ins)

- `screen_view` — fired on every page load; the screen name is in the `screen_name` parameter
- `Button_navigate_to` — fired when a button triggers a navigate action
- `sign_up` — fired on successful account creation
- `login` — fired on successful sign-in
- `logout` — fired on sign-out

### Custom Events

| Event Name | Trigger | Purpose |
|---|---|---|
| `workout_completed` | User taps "End Workout" on the playback page | Measures Task Success and average sessions per returning user |
| `user_churned` | User taps "Delete Account" or cancels a subscription | Active churn signal for Retention metric |
| `audio_generated` | BuildShip returns a successful MP3 URL | Tracks click-through rate on the golden path |
| `nps_submitted` | User completes the in-app NPS survey | Tracks Happiness data collection |

---

## BuildShip — Audio Generation Endpoint

BuildShip is a third-party visual workflow tool we use to orchestrate the AI audio generation pipeline. The iSpeak app makes a single HTTP POST request to a BuildShip endpoint, and BuildShip handles calls to Gemini (script generation) and ElevenLabs (voice synthesis) before returning the final MP3 URL.

### Endpoint

POST https://buildship.run/generateworkoutaudio

### Request

**Headers:**

Content-Type: application/json

**Body:**

{
  "voiceID": "h6vLgL7gxWvjic7kybwV",
  "usergoals": "I want to push through 30 minutes of cardio and finish strong"
}

**Field naming is strict:**
- `voiceID` — uppercase `ID` (not `voiceId` or `voiceid`)
- `usergoals` — lowercase, single word (not `userGoals` or `user_goals`)

The BuildShip trigger will reject the request if these fields don't match exactly.

### Response

**Success (200):**

{
  "audioUrl": "https://storage.googleapis.com/i-speak-xf26f2.appspot.com/audio/{userId}/{timestamp}.mp3"
}

The app reads the `audioUrl` from the response, saves it to the user's Firestore document as `workoutAudiopath`, and binds it to the audio player widget on the playback page.

**Failure:** Standard HTTP error codes (4xx for client errors like malformed payloads, 5xx for upstream failures from Gemini or ElevenLabs).

### How the App Calls It

The app uses FlutterFlow's API Call action with the BuildShip endpoint configured as a custom API. Inputs come from App State variables (`selectedVoiceId`, user-entered goals from the home page text field), and the response is parsed via JSON path to extract the `audioUrl` string.

---

## External Services Behind BuildShip

The BuildShip workflow internally calls two external APIs. iSpeak does not call these directly — they are abstracted behind our BuildShip endpoint — but they are documented here for completeness.

### Google Gemini

- **Purpose:** Generates the motivational script text from the user's workout goals and selected celebrity personality
- **Model used:** `gemini-2.5-flash`
- **Called by:** BuildShip workflow (not by the app directly)
- **Output:** A short motivational script tailored to the user's goals and the celebrity's persona

### ElevenLabs

- **Purpose:** Synthesizes the Gemini-generated script as audio in the selected celebrity's voice
- **Model used:** `eleven_monolingual_v1`
- **Called by:** BuildShip workflow (not by the app directly)
- **Output:** An MP3 file, which BuildShip uploads to Google Cloud Storage and returns the URL of

---

## Pipeline Summary

The full data flow for iSpeak's golden path:

1. User selects a celebrity on the Voice Selection page → app updates `selectedVoiceId` in Firestore
2. User enters workout goals on the home page and taps Generate Audio
3. App makes a POST to `buildship.run/generateworkoutaudio` with `voiceID` and `usergoals`
4. BuildShip calls Gemini (`gemini-2.5-flash`) to generate the script
5. BuildShip calls ElevenLabs (`eleven_monolingual_v1`) to synthesize audio in the chosen voice
6. BuildShip uploads the MP3 to Cloud Storage and returns the URL
7. App saves the URL to Firestore (`workoutAudiopath`) and loads it into the audio player widget on the playback page