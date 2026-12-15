# CKGYM

Mobile-first, offline-capable personal workout tracker.

## Privacy
Workout data is stored locally in the browser using IndexedDB. No account, analytics, remote database, or workout-data upload is implemented. Export backups are created only when the user requests them.

## Run
Open `index.html` in a modern browser, or serve this folder over HTTPS / localhost for full PWA installation and service-worker support.

## Features
- Exercise library with search and muscle filters
- Workout session logging (sets, reps, weight, rest timer, notes)
- Workout history and progress charts
- JSON backup and restore
- Installable offline PWA
