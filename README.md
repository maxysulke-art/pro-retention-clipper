# Pro Retention Clipper (Android)

On-device Android app implementing the **Pro Retention Clipper Insta** + **Reach TJR $100K Clipping Campaign** workflow.

## Architecture
- **UI (`ui/`):** Jetpack Compose + Material 3 (`ClipperScreen`, `ClipperViewModel`).
- **Domain (`domain/`):** `RetentionScoringEngine` and `TjrCampaignRules`.
- **YouTube Ingestion (`data/youtube/`):** `NewPipeExtractor` + OkHttp `HeatMarkerParser`.
- **On-Device Heuristics (`engine/heuristics/`):** audio and video analysis.
- **Export & Background (`engine/export/`, `worker/`):** Media3 MP4 export and WorkManager.

## Building Locally
Open in Android Studio (JDK 17, Android SDK 35), sync Gradle, then run `./gradlew testDebugUnitTest assembleDebug`.
