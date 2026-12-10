# Learning video starter collection — December 10, 2026

Status: **Four third-party YouTube video links added to the development preview**, not published to production. Each creator is identified, with a link to the original YouTube video and optional click-to-load youtube-nocookie iframe. No videos are downloaded, mirrored, or branded as TMCOMTECH originals. Embedding availability has not yet been browser-verified and may depend on uploader and browser restrictions.

| Title | Creator | YouTube source | Proposed level | Topic | Format |
| --- | --- | --- | --- | --- | --- |
| Breadboard Basics Explained in 60 Seconds | SparkFun Electronics | https://www.youtube.com/watch?v=DRCy2WY1DYw | Beginner | Electronics | Skills |
| Introduction to ESP32 - Getting Started | DroneBot Workshop | https://www.youtube.com/watch?v=xPlN_Tk3VLQ | Intermediate | Electronics | Build |
| Using Servo Motors with Arduino | DroneBot Workshop | https://www.youtube.com/watch?v=kUHmYKWwuWs | Intermediate | Robotics | Build |
| Stepper Motors with Arduino | DroneBot Workshop | https://www.youtube.com/watch?v=0qwrnUeSpYQ | Advanced | Automation | Guide |

All four source-specific videos were found with creator/title matching by web search on December 10, 2026. Levels and formats are editorial TMCOMTECH classifications, not creator-certified education levels.

## Implementation
- `assets/learning.js`: `LEARNING_VIDEOS` array, filtering on the same search/level/topic/format controls as `LEARNING_EXAMPLES`, individual credits, Open on YouTube links and explicit Play controls.
- YouTube player loads only after a direct visitor click, using youtube-nocookie. No automatic thumbnail retrieval, tracking request, or forced playback before click.
- `learning.html`: changed reference to `learning.js?v=002` for cache-busting; `assets/style.css`: responsive presentation.
- Source/script checks: 10/10 PASS including JS syntax. End-to-end embed playback and external link tests in real browser **PENDING**. Live main untouched.

## Weekend video review workflow
1. Record exact title, creator, original watch URL, topic, experience level and project format.
2. Open and watch the video; check instructions, safety warnings, duration, and any affiliate/sponsor messaging.
3. Decide whether it belongs in TMCOMTECH's curated directory; avoid treating any creator as a partner.
4. Replace or expand starter entries using the reviewed list on draft; test filters and playback on Luna and desktop.
5. If a creator disables embedding, retain an outbound original watch link instead.
