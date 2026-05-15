# Akshara-Deepa Tutor

Akshara-Deepa Tutor is a native Android Kotlin MVP for offline SSLC self-study. It uses Jetpack Compose, Room, DataStore, Navigation Compose, and MVVM.

## Features

- Offline seeded syllabus for Science, Mathematics, and Social Studies
- 30 chapters and 60 bundled practice questions
- Dashboard with overall progress, subject progress, daily goal status, and gap areas
- Expandable syllabus tracker with persistent completion checkboxes
- Timed chapter quizzes with previous, next, submit, and auto-submit behavior
- Review screen with selected answer, correct answer, and explanation
- Weighted mastery scoring and gap detection
- Settings for student name, quiz duration, questions per quiz, daily goal, theme, and progress reset

## Build

Open the folder in Android Studio, let Gradle sync, then run:

```powershell
.\gradlew.bat test
.\gradlew.bat assembleDebug
```

If the first sync needs dependencies, allow Gradle to download from Google Maven, Maven Central, and Gradle Plugin Portal.
