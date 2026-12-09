# PickupSports — Software Development Plan (SDP)

**Course:** ECE 49595 SD I — Fall 2026

**Team:** Team 10 (Donovan Baran, Soham Pandey, Pranav Balaji, Ashton Reece)

**Repository:** <https://github.com/ashtray72/PickupSports>

## 1. Project Overview

PickupSports is an iOS app, built with React Native, that turns a single stationary phone recording of a half-court pickup basketball game into per-player stats, shot charts, and highlights. It then uses that verified game history to help players find balanced pickup games and help organizers manage reliable attendance, offering users a choice between Wi-Fi-default post-game batch analysis or optional 7-minute macro-batch uploads (over Wi-Fi or explicit cellular opt-in) for mid-game team score updates.

## 2. Scope

### 2.1 In Scope

* **SYS-01: Purdue Account Sign-In and Profile Management**

  * **Description:** Users sign in with a verified Purdue (`@purdue.edu`) email address, and each account is linked to one persistent player profile.

  * **Justification:** Every other feature (stats, ratings, reliability, organizer controls) is tied to a persistent identity, so accounts are required for the MVP. Limiting sign-up to verified Purdue emails matches our target users and makes it harder to fake a history with throwaway accounts, supporting the trust goal in our proposal. Using a managed authentication provider avoids spending build time on custom auth.

* **SYS-02: Court Discovery and Mapping**

  * **Description:** The system maintains a reviewed catalog of public Purdue and West Lafayette basketball courts (location, number of hoops, indoor or outdoor, layout notes) and displays them on an interactive map with upcoming peer-organized drop-in meetups. Users can submit a missing court, which goes to a review queue before it appears. Scheduling a game coordinates an open drop-in meetup at a public court and does not constitute an official facility court reservation.

  * **Justification:** Every game is tied to a verified public court, preventing private or restricted venues (such as Mackey Arena) from appearing as playable courts and allowing saved 2D court alignments to be reused between games (`SYS-04`). Seeding Purdue and West Lafayette courts upfront ensures the MVP does not depend on user-generated data, while the review queue prevents duplicate or invalid entries.

* **SYS-03: Pickup Game Organization, Rosters, and Attendance**

  * **Description:** Organizers create, modify (time or court location), or cancel basketball games with a court, start time, player cap, continuous numerical Elo skill range (or "all levels"), minimum reliability score filter, visibility mode (Public, Request to Join, Private), scoring rule (1s and 2s, or 2s and 3s), and recording status. Players discover and filter eligible games, save reusable friend teams (up to 5 players), join or leave games under concurrency-safe roster caps, and check in via location within a time window around game start. Organizers can approve requests, remove players, and block players from future games, while no-shows and late cancellations lower a player's reliability score (blocking low-reliability organizers from creating Public games while still allowing Private games).

  * **Justification:** Reliable headcounts, schedule change communication, attendance accountability, and continuous skill filtering directly address the core coordination pain points for pickup players and organizers. Enforcing roster caps server-side prevents race conditions during popular sign-ups, and organizer modification/cancellation keeps rosters accurate when weather or court availability shifts.

* **SYS-04: Guided Recording, 2D Court Alignment, and Resumable Upload**

  * **Description:** The app guides the recording player through stationary baseline phone placement (tripod or fence clip) and 2D planar court-point alignment (detecting the rim and confirming baseline/free-throw landmarks to compute a camera-to-court homography matrix, reusing saved alignments for previously mapped courts). It records the game and lets the user choose between Post-Game Batch upload (Wi-Fi default) or 7-Minute Macro-Batch upload (Wi-Fi or explicit cellular opt-in with 3-second segment overlap and automatic fallback to the local post-game Wi-Fi queue if mid-game connectivity drops), uploading video in resumable chunks.

  * **Justification:** Usable stationary footage and an accurate 2D court-to-image mapping are prerequisites for shot-zone classification (`SYS-05`). A 60-minute 1080p/30fps recording is roughly 2.5 to 3.5 GB, so resumable chunked uploads are essential on fluctuating campus networks. Offering both Post-Game Batch and 7-Minute Macro-Batch modes lets users choose between conserving cellular data on Wi-Fi and receiving mid-game team score updates with faster post-game turnaround.

* **SYS-05: Automated Video Analytics, Highlights, and Post-Game Verification**

  * **Description:** For a recorded half-court game (one hoop, up to 5 on 5), cloud GPU workers asynchronously process either a full post-game video batch or 7-minute overlapping macro-batch segments to detect and track players and the ball, split teams by declared shirt colors, and identify shot attempts, makes, misses, and 2-point vs. 3-point court locations. The system produces per-player box scores, team scores (including incremental mid-game team score updates when 7-Minute Macro-Batch mode is selected), shot charts, and highlight clips of made shots. After processing, each player sees one anonymized thumbnail per detected person to self-tag and confirms or rejects low-confidence shot events, automatically recalculating all affected stats and ratings.

  * **Justification:** Automated player/ball tracking and shot detection without jerseys is the core technical contribution of PickupSports. Delivering verified box scores, shot charts, and highlights within a practical window solves the "no record" problem, while post-game self-tagging and low-confidence confirmation ensure trustworthy data without facial recognition.

* **SYS-06: Player Skill Rating, Matchmaking, and Notifications**

  * **Description:** Each player's continuous numerical Elo skill rating (range 0–3000, default 1000 for new accounts) updates after verified recorded games using game outcomes and confidence-weighted shooting statistics. The system recommends visible games ranked by rating fit, distance, and start time, suggests balanced teams from a game's roster, and sends push notifications when a joined game fills, is modified or canceled, is about to start, or when processed stats and highlights are ready.

  * **Justification:** Objective, confidence-weighted ratings connect verified game history to game discovery and balanced runs, preventing single detection errors from skewing skill scores. Timely push notifications close the loop for schedule changes and asynchronous stats delivery.

* **SYS-07: Recording Consent, Privacy Controls, and Data Governance**

  * **Description:** Only games explicitly marked as recorded at creation are recorded, and recording status is clearly displayed before anyone joins. Participants can opt out of tracking; opted-out and untagged players are excluded from all stats, and opted-out players who appear incidentally in the background of another player's highlight clip are automatically blurred/redacted (or the clip is withheld if redaction fails). The system uses no facial recognition or cross-game appearance storage, permanently deletes raw check-in GPS coordinates within 60 seconds of verification, and deletes raw game video within 14 days of processing.

  * **Justification:** Filming public pickup games involves participants and bystanders who did not initiate recording. Strict consent, data minimization, prompt GPS deletion, and 14-day video expiration protect user privacy and satisfy Apple App Store guidelines and Purdue RecWell concerns.

### 2.2 Under Evaluation

* **SYS-08: Full-Court Recording with Two Phones**

  * **Summary:** Record a full-court game with one phone at each end and merge both views into a single set of stats.

  * **Issues:** The two videos have to be time-synced, and each player has to be matched as they move from one camera's view to the other, which is a harder version of the tracking problem in `SYS-05`. It also roughly doubles upload size and GPU time per game, which puts the 30-minute target in `NFR-01` at risk.

  * **How we'll decide:** Full-court is our stated stretch goal, so we only start on it after the half-court pipeline meets the `FR-11` targets. We'll then record at least 3 full-court test games with two phones and prototype time sync and cross-camera matching. If correct shot attribution stays at or above 85% and processing takes no more than twice the half-court time, it moves in scope; otherwise it stays out for this project.

* **SYS-09: Rebounds and Assists in the Box Score**

  * **Summary:** Add rebounds and assists to the shooting stats in each player's box score.

  * **Issues:** Shooting stats only need the moment of the shot. Rebounds and assists need possession tracking, meaning we know who has the ball right before and after each shot, which is hard when the ball is hidden in a crowd. Wrong rebound or assist counts would hurt trust in the whole stat line and add noise to ratings (`SYS-06`).

  * **How we'll decide:** Once shot detection works, we'll label rebounds and assists in our test set and prototype possession tracking from the ball and player tracks we already have. If the prototype reaches at least 80% accuracy for each stat, we add it, with low-confidence events sent for confirmation like `SYS-05`. If not, the box score stays shooting-only.

* **SYS-10: Indoor Court Recording (CoRec)**

  * **Summary:** Support recording on the indoor courts at the CoRec, where a lot of Purdue pickup is played.

  * **Issues:** Filming inside the CoRec has to follow RecWell's facility rules, which we haven't confirmed. Indoor courts are also harder technically: several courts side by side put players from other games in the frame, and lighting and busy backgrounds can confuse detection and team assignment.

  * **How we'll decide:** We'll ask RecWell for their written filming policy. If filming is allowed, we'll record a few indoor test games with consent and measure them against the `FR-11` targets. Indoor support moves in scope only if the policy allows it and accuracy holds; until then, the MVP targets outdoor courts and indoor courts where filming is clearly allowed.

* **SYS-11: Android Support**

  * **Summary:** Release the app on Android in addition to iOS.

  * **Issues:** React Native lets us share most of the code, but camera capture, background upload, location permissions, and push setup all behave differently on Android and need separate testing. Android phones also vary widely in camera quality, which directly affects CV accuracy, and our development and testing plan targets iOS first.

  * **How we'll decide:** After the iOS MVP is feature-complete, we'll build for Android and run the full record, upload, and stats flow on at least 2 Android phones. If it works without rewriting the recording or upload code and stats stay within the `FR-11` targets, we include an Android build; otherwise Android stays out.

### 2.3 Out of Scope

* **SYS-12: Sports Other Than Basketball** — Each sport requires its own detection model, event logic, labeled footage, and 2D court alignment. Narrowing to basketball keeps the CV pipeline achievable while leaving the architecture extensible for future sports.

* **SYS-13: Continuous Live Streaming or On-Device Video Processing** — Real-time frame-by-frame streaming (sub-30-second latency) and on-device inference drain battery, overheat phones, and prevent multi-minute offline track stitching. Asynchronous cloud GPU processing (Post-Game Batch or optional 7-Minute Macro-Batch) meets user needs without live streaming.

* **SYS-14: Facial Recognition and Cross-Game Biometric Identification** — Prohibited for privacy and consent compliance (`SYS-07`). Identity is resolved via post-game self-tagging (`SYS-05`), and appearance features are strictly session-scoped in memory.

* **SYS-15: Payments, Official Court Reservations, and League Management** — PickupSports coordinates free, open drop-in play at public courts; scheduling a game does not reserve a facility court. Formal leagues and payments are excluded.

* **SYS-16: In-App Chat and Public Social Feed** — Excluded to avoid moderation overhead and prevent unauthorized sharing of clips containing other players.

* **SYS-17: Users Outside Purdue** — Sign-in is restricted to verified `@purdue.edu` accounts (`SYS-01`), and court data and training footage are scoped to Purdue and West Lafayette.

### 2.4 Assumptions

* **A-01:** Users are Purdue students with verified `@purdue.edu` emails and supported iPhones (`SYS-01`, `SYS-17`).

* **A-02:** At least one player per recorded game will mount a phone on a tripod or fence clip near the baseline with sufficient battery and 3–4 GB of free storage (`SYS-04`).

* **A-03:** Recorded games are half-court (one hoop, up to 5 on 5) with adequate lighting and visible court landmarks for 2D planar alignment (`SYS-04`, `SYS-05`).

* **A-04:** Players are willing to spend under 60 seconds post-game self-tagging and confirming flagged events, and waiting up to 30 minutes for full post-game stats (or opting into 7-minute macro-batch mid-game team score updates) (`SYS-05`).

* **A-05:** Recording users can reach Wi-Fi post-game for default Post-Game Batch uploads, or explicitly opt into cellular data for 7-Minute Macro-Batch uploads (\~300–400 MB per segment) (`SYS-04`).

* **A-06:** Sufficient Purdue pickup players will consent to filming so the team can assemble a labeled training set and a 20-game held-out test set (`SYS-05`, `SYS-07`).

### 2.5 Constraints

* **C-01 (Technical — Training Data):** Public sports tracking datasets come from broadcast footage \[1\], not amateur phone video without jerseys; the team must film and hand-label its own dataset.

* **C-02 (Regulatory — Apple Platform Rules):** The app must comply with Apple's App Store Review Guidelines \[2\] for camera/location permissions, privacy disclosures, and iOS background execution limits (requiring resumable uploads).

* **C-03 (Regulatory — RecWell Facility Rules):** Indoor filming at the CoRec is governed by Purdue RecWell policies (`SYS-10`).

* **C-04 (Technical — Phone Camera Limits):** Single-viewpoint 30 fps baseline phone cameras require 2D planar homography alignment (not 3D camera calibration) and motivate human-in-the-loop confirmation for low-confidence events (`SYS-05`).

## 3. Software Requirements

### 3.1 Functional Requirements

#### FR-01: Purdue Email Authentication

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-01 | 
| **Statement** | The system shall restrict account registration and sign-in to users with a verified Purdue University (`@purdue.edu`) email address and associate each account with a single persistent player profile. | 
| **Rationale** | Ensures that all platform users are verified members of the Purdue community to build trust and prevent throwaway accounts. | 
| **Test Method** | Attempt registration and login with 5 valid verified `@purdue.edu` accounts, 5 unverified `@purdue.edu` accounts, and 5 non-Purdue email domains; verify that only verified `@purdue.edu` accounts succeed and each maps to exactly one profile record. | 
| **Supporting Context** | Implemented via Firebase Authentication domain-suffix validation and email verification tokens. | 
| **Tracing Information** | TOP-01 | 
| **Priority** | Must Have | 

#### FR-02: Court Map Display and Submission

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-02 | 
| **Statement** | The system shall display approved public basketball courts within a user-selected search radius on an interactive map along with court attributes and upcoming scheduled drop-in games, and shall allow users to submit missing courts to a moderation queue. | 
| **Rationale** | Enables users to visually discover nearby open public courts and active game schedules without seeing restricted or private facilities. | 
| **Test Method** | Seed 15 approved public courts and 3 restricted venues (e.g., Mackey Arena). Query from 5 test coordinates at 1-mile and 5-mile radii; verify only approved courts within radius appear with accurate coordinates and upcoming game counts, and confirm a user-submitted court remains hidden until approved in the review queue. | 
| **Supporting Context** | Uses PostgreSQL/PostGIS spatial queries and the Google Maps iOS SDK. | 
| **Tracing Information** | TOP-02 | 
| **Priority** | Must Have | 

#### FR-03: Custom Game Creation

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | When an eligible organizer initiates game creation, the system shall record the approved court, start time, player cap, continuous numerical Elo skill range (or "all levels"), optional minimum reliability score threshold, visibility mode, scoring rule, and recording status. | 
| **Rationale** | Provides organizers with the necessary controls to define game parameters that dictate roster management, matchmaking, and video processing behavior. | 
| **Test Method** | Create 10 games spanning Public, Request to Join, and Private visibility, both scoring rules (1s/2s and 2s/3s), and recorded/unrecorded flags; verify all attributes persist accurately and that organizers below the reliability threshold are blocked from creating Public games while still permitted to create Private games. | 
| **Supporting Context** | Persisted in PostgreSQL via FastAPI game creation endpoints. Visibility modes include Public, Request to Join, and Private. | 
| **Tracing Information** | TOP-03 | 
| **Priority** | Must Have | 

#### FR-04: Continuous Elo Skill-Based Game Filtering

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | While displaying available games and processing join requests, the system shall filter Public and Request to Join games using a single continuous numerical Elo rating scale (0–3000, default 1000 for new accounts) to show and permit joins only for games whose organizer-defined numerical Elo bounds (or "all levels") include the authenticated user's current rating, while hiding Private games unless accessed via a direct invite link. | 
| **Rationale** | Using one continuous numerical Elo scale eliminates ambiguity from qualitative tiers (e.g., beginner/intermediate/advanced) and ensures players find games appropriate for their competitive level while protecting private sessions. | 
| **Test Method** | Create 6 games with distinct numerical Elo ranges (e.g., 800–1100, 1100–1400, 1400–1800, plus an "all levels" game and a Private game) and test with 5 user profiles spanning ratings 750 to 1600; verify each user sees and can join only matching Public/Request to Join games, receives HTTP 403 on out-of-range join attempts, and cannot see Private games without an invite link. | 
| **Supporting Context** | Replaces qualitative skill tiers with continuous numerical Elo ratings managed dynamically after verified games. | 
| **Tracing Information** | TOP-04 | 
| **Priority** | Must Have | 

#### FR-05: Roster Cap Enforcement

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | If a user attempts to join a game whose active participant count has reached the player cap, then the system shall prevent registration, disallow duplicate registrations, and notify the user that the game is full. | 
| **Rationale** | Prevents game over-subscription and maintains accurate headcounts for pickup play. | 
| **Test Method** | Execute sequential join, duplicate-join, leave, and full-game attempts across 10 test accounts on a 10-player capped game; verify roster count never exceeds 10, duplicate joins are rejected, leaving immediately frees a slot, and an 11th join attempt returns a game-full error. | 
| **Supporting Context** | Concurrency safety under simultaneous joins is validated under `NFR-02` via PostgreSQL transactions and row-level locking. | 
| **Tracing Information** | TOP-05 | 
| **Priority** | Must Have | 

#### FR-06: Location-Based Attendance Check-In and Reliability Scoring

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | When a game's check-in window opens around start time, the system shall verify that participating players are physically present within the designated court geofence and automatically update each participant's reliability score based on verified attendance, late cancellations, and no-shows. | 
| **Rationale** | Verifies actual attendance to feed reliability metrics, deter no-shows, and prevent phantom sign-ups. | 
| **Test Method** | Simulate 10 valid check-ins (within 50 m and within the check-in window), 5 invalid out-of-bounds check-ins (>50 m), 3 late cancellations, and 3 no-shows; verify attendance status and resulting reliability score deltas match expected rules in 100% of cases. | 
| **Supporting Context** | Geofencing radius is set to 50 meters around the PostGIS court coordinates. | 
| **Tracing Information** | TOP-06 | 
| **Priority** | Must Have | 

#### FR-07: Guided 2D Court Alignment and Resumable Upload

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-04 | 
| **Statement** | Where recording is enabled, the system shall guide the user through stationary baseline phone placement and 2D planar court-point alignment (reusing saved alignments for previously mapped courts), allow the user to select either Post-Game Batch upload (Wi-Fi default) or 7-Minute Macro-Batch upload (Wi-Fi or explicit cellular opt-in toggle), capture game video, and upload recorded video in resumable chunks with automatic fallback to the local post-game Wi-Fi queue if mid-game connectivity drops. | 
| **Rationale** | Accurate 2D court-to-image alignment is essential for shot-zone mapping, resumable uploads ensure reliability on fluctuating campus networks, and selectable upload modes let users balance cellular data conservation (Post-Game Batch on Wi-Fi) against mid-game team score updates and faster post-game turnaround (7-Minute Macro-Batch). | 
| **Test Method** | Repeat across $n = 10$ full recording-and-upload sessions of 1080p/30fps video. During each session, force controlled network interruptions at 25%, 50%, and 90% upload progress by disabling Wi-Fi for 30 seconds, 2 minutes, and 5 minutes respectively, plus backgrounding the app; verify 10 of 10 uploads resume from the last completed chunk with at most 1 chunk re-transmitted and identical SHA-256 checksums. Additionally, run 5 sessions in 7-Minute Macro-Batch mode (with cellular opt-in enabled and disabled) verifying 7-minute segments with a 3-second overlap upload automatically, cellular uploads remain blocked unless explicitly toggled on, and mid-game signal loss queues unsent segments locally for automatic post-game Wi-Fi resumption with intact SHA-256 checksums. | 
| **Supporting Context** | Uses a baseline tripod/fence mount, 4+ user-confirmed coplanar court landmarks (baseline and free-throw lane corners) to compute a 2D planar homography matrix in OpenCV (not 3D intrinsic camera calibration), and chunked HTTP uploads to cloud storage. 7-minute macro-batch segments (\~300–400 MB each at 1080p/30fps) use a 3-second overlap buffer (e.g., 0:00–7:03, 7:00–14:03) to prevent splitting shot arcs across boundaries. | 
| **Tracing Information** | TOP-07 | 
| **Priority** | Must Have | 

#### FR-08: Computer Vision Player, Ball, and Shot Event Detection

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-05 | 
| **Statement** | The system shall process uploaded game video files to detect and track all players and the basketball across frames, identify shot attempts, classify makes and misses, and project each shot's release point onto a 2D half-court diagram to distinguish 2-point and 3-point attempts. | 
| **Rationale** | Automates the extraction of key basketball events to generate objective box scores and shot charts without manual scorekeeping. | 
| **Test Method** | Process 5 labeled validation game clips (minimum 10 minutes each) and compare generated database records against manual frame-by-frame ground-truth annotations; verify both database persistence and detection correctness (event timestamp alignment within 1.5 seconds, accurate 2-pt vs. 3-pt zone classification, and make/miss agreement). | 
| **Supporting Context** | Runs on Python GPU workers using fine-tuned YOLO detection, ByteTrack tracking, in-memory appearance re-identification, and OpenCV 2D homography projection. Supports both full post-game batches and 7-minute overlapping macro-batch segments, deduplicating events in the 3-second overlap window and passing a short-lived in-memory game-session appearance gallery between segments (discarded when the game finishes). | 
| **Tracing Information** | TOP-08 | 
| **Priority** | Must Have | 

#### FR-09: Post-Game Statistics, Mid-Game Score Updates, and Highlight Generation

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-05 | 
| **Statement** | When video processing finishes, the system shall generate and display per-player box scores (attempts, makes, points, 2-point and 3-point splits), team scores, 2D shot charts, and highlight clips of made shots. When 7-Minute Macro-Batch mode is selected, the system shall also publish incremental mid-game team score updates (by declared shirt color) as each segment finishes processing. | 
| **Rationale** | Box scores, shot charts, and highlight clips are the primary user-facing value of the MVP and confirm a successful end-to-end system. | 
| **Test Method** | Run the analytics pipeline on 5 recorded test games; verify each tagged player's box score totals exactly equal the sum of their confirmed shot events, every shot coordinate renders on the 2D court diagram, each made shot produces a playable highlight clip, and 7-minute macro-batch runs publish accurate incremental team scores per segment. | 
| **Supporting Context** | Highlight clips are extracted asynchronously with FFmpeg using detected make timestamps. Processing latency targets are verified under `NFR-01`. | 
| **Tracing Information** | TOP-08, TOP-09 | 
| **Priority** | Must Have | 

#### FR-10: Player Self-Tagging and Event Confirmation

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-05 | 
| **Statement** | After video processing completes, the system shall present one anonymized thumbnail per detected player track so participants can claim their own track, flag shot events below the model confidence threshold for user confirmation or rejection, and automatically recalculate all affected statistics and ratings upon submission. | 
| **Rationale** | Because facial recognition is excluded, self-tagging is mandatory to attribute stats to player accounts, and human-in-the-loop confirmation prevents low-confidence CV errors from corrupting stats and ratings. | 
| **Test Method** | Process a test game containing 6 players and 5 intentionally injected low-confidence shot events; have test users claim tracks and confirm or reject flagged events, then verify that box scores, shot charts, and Elo ratings recalculate deterministically within 5 seconds of submission. | 
| **Supporting Context** | Thumbnails use non-biometric torso crops; low-confidence events are flagged when detection or attribution confidence falls below threshold. | 
| **Tracing Information** | TOP-10 | 
| **Priority** | Must Have | 

#### FR-11: Computer Vision Accuracy Benchmark Verification

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-05 | 
| **Statement** | When evaluated against the team's held-out labeled test set of 20 Purdue pickup games, the system shall achieve at least 90% recall on shot attempts, at least 90% accuracy on make/miss classification, and at least 85% correct shooter attribution after player self-tagging. | 
| **Rationale** | Quantitative accuracy targets moved from Scope (formerly `SYS-11`) into Requirements provide a verifiable pass/fail bar ensuring automated statistics are trustworthy. | 
| **Test Method** | Run automated evaluation scripts against the frozen 20-game held-out test dataset (never used in training) and verify aggregate shot recall $\ge 90\%$, make/miss accuracy $\ge 90\%$, and post-tagging shooter attribution $\ge 85\%$. | 
| **Supporting Context** | Ground truth is established via manual frame-by-frame annotation of consented Purdue pickup footage. | 
| **Tracing Information** | TOP-11 | 
| **Priority** | Must Have | 

#### FR-12: Rating Updates, Recommendations, and Team Balancing

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-06 | 
| **Statement** | When a recorded game's statistics are finalized, the system shall update each tagged participant's continuous Elo rating using match results and confidence-weighted shooting performance, recommend visible upcoming games ranked by a weighted match score, and generate balanced team split suggestions from a game's roster. | 
| **Rationale** | Transparent, confidence-weighted rating formulas ensure dynamic ratings reflect true skill without letting noisy detections distort matchmaking. | 
| **Test Method** | Execute unit tests on 10 synthetic game scenarios (varying opponent Elo, win/loss outcome, shooting efficiency, and CV confidence weights) and verify exact numerical agreement with the documented formulas; verify balanced team splits minimize the absolute difference in summed team Elo ratings. | 
| **Supporting Context** | **Rating Update Formula:** $R_{\text{new}} = R_{\text{old}} + K \cdot C_{\text{avg}} \cdot ((W - E) + \alpha \cdot P_{\text{norm}})$, where $K = 32$ (provisional $K = 48$ for the first 5 games), $C_{\text{avg}} \in [0.5, 1.0]$ is the mean CV confidence score of confirmed events, $W \in \{0, 1\}$ is game outcome, $E = \frac{1}{1 + 10^{(R_{\text{opp}} - R_{\text{self}})/400}}$ is expected win probability, $\alpha = 0.25$ caps stat impact, and $P_{\text{norm}} \in [-1, 1]$ is normalized shooting efficiency relative to game average. **Recommendation Match Score:** $\text{Match\_Score} = 0.50 \cdot \text{Skill\_Fit} + 0.30 \cdot \text{Distance\_Score} + 0.20 \cdot \text{Time\_Proximity\_Score}$ (each normalized to $[0, 1]$). | 
| **Tracing Information** | TOP-12 | 
| **Priority** | Must Have | 

#### FR-13: Push Notification Dispatch

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03, SYS-06 | 
| **Statement** | The system shall send push notifications to participating users when a joined game fills, undergoes schedule or location changes, is canceled, is about to start, or when its processed statistics and highlights are ready. | 
| **Rationale** | Keeps users informed of real-time schedule updates and notifies them promptly when asynchronous game analytics are available. | 
| **Test Method** | Trigger roster capacity completion, game edit/cancellation, start-time threshold, and stats completion events across 5 test devices; verify accurate notification delivery within 10 seconds of each trigger. | 
| **Supporting Context** | Delivered via Firebase Cloud Messaging (FCM) and Apple Push Notification service (APNs). | 
| **Tracing Information** | TOP-13 | 
| **Priority** | Should Have | 

#### FR-14: Recording Consent and Player Opt-Out Controls

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-07 | 
| **Statement** | The system shall require explicit recording opt-in at game creation, clearly label recorded games on listings before users join, disable video recording and upload for unrecorded games, and provide an in-app opt-out control allowing any participant to decline statistical tracking and highlight attribution for a game. | 
| **Rationale** | Separates user-facing consent and opt-out controls (`FR-14`) from backend data retention, biometric prohibition, and video redaction compliance (`NFR-04`), removing previous requirement duplication. | 
| **Test Method** | Create 1 recorded and 1 unrecorded game; verify the recording badge appears prior to joining, confirm unrecorded games disable camera upload controls, and verify that toggling opt-out records the user's exclusion flag before video processing begins. | 
| **Supporting Context** | Connects user consent state to the backend redaction and retention controls verified in `NFR-04`. | 
| **Tracing Information** | TOP-14 | 
| **Priority** | Must Have | 

#### FR-15: Organizer Roster Administration

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | When acting in an organizer role, the user shall be permitted to review pending join requests, approve participants, remove participants from a game roster, and block disruptive users from future games. | 
| **Rationale** | Empowers game organizers to curate participants and maintain a safe, well-managed playing environment. | 
| **Test Method** | Log in as a game organizer, submit approval, removal, and block actions on participant requests, verify roster updates in the database, and verify that blocked users cannot rejoin that organizer's games. | 
| **Supporting Context** | Applies to games with Request to Join or restricted visibility settings. | 
| **Tracing Information** | TOP-03, TOP-05 | 
| **Priority** | Should Have | 

#### FR-16: Organizer Game Modification and Cancellation

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | When a game organizer edits a scheduled game's time or court location, or cancels the game, the system shall update the stored game details, prevent additional registrations for canceled games, and notify all registered participants. | 
| **Rationale** | Added from peer feedback; pickup game times and locations shift frequently due to weather or court availability, and players must be informed promptly without registering for canceled runs. | 
| **Test Method** | Create a game with 5 registered test participants. Edit the game's time and court location and verify changes persist and all 5 participants receive notifications. Then cancel the game and verify all 5 participants are notified and subsequent join requests are rejected. | 
| **Supporting Context** | Game status and schedule updates are persisted in PostgreSQL and trigger FCM push notifications. | 
| **Tracing Information** | TOP-03, TOP-13 | 
| **Priority** | Must Have | 

#### FR-17: Location Check-In Privacy and Prompt Coordinate Deletion

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03, SYS-07 | 
| **Statement** | The system shall use a player's exact GPS coordinates solely at check-in time to verify geofence attendance eligibility and shall permanently delete the raw location coordinates within 60 seconds of completing the check-in check. | 
| **Rationale** | Added from peer feedback; retaining exact user GPS history after verifying attendance creates unnecessary privacy exposure. | 
| **Test Method** | Complete 5 valid and 5 invalid check-ins at a test court location to verify geofence accuracy, then query the database 60 seconds post-check-in to confirm zero raw latitude/longitude user records remain stored (only a boolean attendance status). | 
| **Supporting Context** | Aligns location-based attendance (`SYS-03`) with data minimization rules (`SYS-07`). | 
| **Tracing Information** | TOP-06, TOP-14 | 
| **Priority** | Must Have | 

#### FR-18: Reliability Score Game Filtering

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | While displaying available public games, the system shall filter games to show only those whose organizer-defined minimum reliability score threshold is met by the authenticated user's current reliability score. | 
| **Rationale** | Added from peer feedback; allows game organizers to ensure public runs have dependable attendance. | 
| **Test Method** | Create integration tests with games having distinct minimum reliability thresholds and a simulated flaky player account that misses scheduled runs; verify the reliability score decreases appropriately and games above the user's score are filtered out. | 
| **Supporting Context** | Integrates with the reliability score computed in `FR-06`. | 
| **Tracing Information** | TOP-06 | 
| **Priority** | Must Have | 

#### FR-19: Saved Team Creation

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | The system shall allow users to create, manage, and save friend teams (up to 5 players) and register a saved team for a game as a group whenever sufficient open roster spots remain. | 
| **Rationale** | Added from peer feedback; campus students frequently play with regular friend groups, and saved teams streamline game sign-up rather than requiring each player to register individually. | 
| **Test Method** | Create 6 dummy teams of varying sizes (2 to 5 players) using test accounts; verify each account can create, join, and leave multiple teams, verify teams can sign up for games with sufficient open slots, and confirm teams smaller than 5 allow other teams or individuals to fill remaining spots up to the roster cap. | 
| **Supporting Context** | Enforces roster capacity checks atomically via PostgreSQL transactions. | 
| **Tracing Information** | TOP-05 | 
| **Priority** | Should Have | 

### 3.2 Non-Functional Requirements

#### NFR-01: Video Processing Time

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-05 | 
| **Statement** | Each individual 60-minute half-court recording uploaded in Post-Game Batch mode shall finish processing on a single GPU worker in 30 minutes or less, measured from upload completion to when the "stats ready" notification is sent. When 7-Minute Macro-Batch mode is selected, each 7-minute segment shall finish processing in 3 minutes or less on a single GPU worker, delivering mid-game team score updates within \~10 minutes of play and finalizing full post-game stats within 5 minutes of the final segment upload. | 
| **Rationale** | Clarifies unambiguously that the 30-minute target applies per individual 60-minute game (not 5 games combined), ensuring results arrive while the game is still fresh without requiring multiple GPUs per game. | 
| **Test Method** | Process 5 labeled 60-minute test games sequentially (one at a time) on the target GPU worker, logging elapsed time from upload completion to notification for each, and confirm each individual game finishes in 30 minutes or less. Additionally, process 5 consecutive 7-minute overlapping segments on a single GPU worker and confirm each segment finishes in 3 minutes or less. | 
| **Supporting Context** | Jobs run asynchronously through a Redis/Celery queue on cloud GPU workers, never inside API requests. | 
| **Tracing Information** | TOP-09 | 
| **Priority** | Must Have | 

#### NFR-02: Roster Consistency Under Concurrent Joins

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03 | 
| **Statement** | When 50 or more join requests for the same game arrive at the same time, the system shall keep the roster at or below the player cap and shall never record a duplicate participant. | 
| **Rationale** | Popular games create real race conditions; client-side checks cannot prevent overfilling, so the cap must hold on the server under load. | 
| **Test Method** | Send 50 parallel join requests to a game with a cap of 10 using Locust load-testing scripts. Confirm exactly 10 unique participants are stored and the other 40 receive a "game full" (HTTP 409) response. Repeat 20 times with zero failures. | 
| **Supporting Context** | Enforced with PostgreSQL transactions and row-level locking (`SELECT ... FOR UPDATE`) through SQLAlchemy, plus a unique constraint on `(game_id, user_id)`. | 
| **Tracing Information** | TOP-05 | 
| **Priority** | Must Have | 

#### NFR-03: Upload Resilience

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-04 | 
| **Statement** | If a video upload is interrupted by network loss or the app being suspended, the system shall resume automatically from the last completed chunk without re-sending finished chunks, losing no more than one chunk of data per interruption. In 7-Minute Macro-Batch mode, interrupted mid-game uploads over cellular or Wi-Fi shall queue locally without interrupting recording and automatically resume or fall back to Wi-Fi once connectivity returns. | 
| **Rationale** | A 60-minute recording is 2.5 to 3.5 GB, campus Wi-Fi drops frequently between buildings, and iOS restricts background execution. Restarting an entire upload would make recording impractical. | 
| **Test Method** | Execute 10 throttled upload test runs using Network Link Conditioner, interrupting uploads at 25%, 50%, and 90% by disabling Wi-Fi for 30 seconds, 2 minutes, and 5 minutes respectively, plus sending the app to the background. Confirm 10 of 10 uploads resume and complete, final SHA-256 checksums match the originals, and server logs show at most 1 chunk re-sent per interruption. | 
| **Supporting Context** | Uses resumable/multipart cloud object storage uploads, defaulting to Wi-Fi with local device progress persistence. Related to constraint `C-02` and assumption `A-05`. | 
| **Tracing Information** | TOP-07 | 
| **Priority** | Must Have | 

#### NFR-04: Data Retention, Biometric Privacy, and Opt-Out Redaction

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-07 | 
| **Statement** | The system shall permanently delete raw game video from cloud storage within 14 days of processing, store zero facial recognition embeddings or cross-game appearance features, exclude opted-out and untagged players from all stored stats and shot charts, and automatically blur/redact any opted-out player who appears incidentally in the background of another player's highlight clip (withholding the clip if automated redaction fails). | 
| **Rationale** | Consolidates backend privacy compliance into a single verifiable NFR (eliminating prior `FR-14`/`NFR-04` overlap) and explicitly addresses the realistic edge case where an opted-out player appears incidentally in the background of another player's made-shot highlight. | 
| **Test Method** | (1) Perform a static database schema and API payload audit confirming zero facial-embedding or cross-game appearance columns exist. (2) Process a 15-minute recorded test game containing 1 opted-out player that produces at least 10 highlight clips, including at least 2 clips where the opted-out player is in the frame during another player's made shot; inspect database stat tables and all 10 clips to confirm zero stat rows for the opted-out player and that their bounding box is visibly blurred in every frame of the incidental clips (or the clip is withheld). (3) In staging, configure a 5-minute retention TTL and confirm raw video objects are permanently purged upon expiration. | 
| **Supporting Context** | Deletion is enforced via a cloud storage lifecycle rule plus a scheduled cleanup job. Short-lived appearance features used for within-game track stitching (including across 7-minute macro-batch segments of the same game) exist strictly in memory and are discarded immediately when the full game finishes processing. Pairs with `FR-14` and `SYS-14`. | 
| **Tracing Information** | TOP-14 | 
| **Priority** | Must Have | 

#### NFR-05: Secure Access to Data

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-01, SYS-07 | 
| **Statement** | The system shall reject every API and WebSocket request that lacks a valid authentication token, enforce TLS 1.3 on all client-server traffic, and return private game details, recorded stats, and highlight clips exclusively to authorized game participants. | 
| **Rationale** | The system handles authentication tokens, check-in location checks, and video of identifiable people; unauthorized access would undermine both privacy and trust. | 
| **Test Method** | Call every protected endpoint in CI with no token, an expired token, and a valid token from a non-participant user, confirming HTTP 401 or 403 on 100% of calls. Run an automated TLS scan in GitHub Actions confirming only TLS 1.3 is accepted. | 
| **Supporting Context** | A FastAPI dependency verifies Firebase ID tokens on every route; highlight clips are served via short-lived signed storage URLs. | 
| **Tracing Information** | TOP-01, TOP-04, TOP-14 | 
| **Priority** | Must Have | 

#### NFR-06: Map and Recommendation Responsiveness

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-02, SYS-06 | 
| **Statement** | On a supported iPhone over campus Wi-Fi, the system shall show court pins and visible games within 2 seconds of opening the map and return ranked game recommendations within 1 second at the 95th percentile. | 
| **Rationale** | Fast map rendering and recommendation responses keep spontaneous pickup game discovery frictionless. | 
| **Test Method** | Seed the database with all Purdue and West Lafayette courts and 200 upcoming games. Time 50 map loads and 50 recommendation requests using Locust, confirming 95th-percentile latencies are $\le 2.0$ seconds and $\le 1.0$ second respectively. | 
| **Supporting Context** | Uses PostGIS GIST spatial indexes returning GeoJSON payloads rendered via Google Maps iOS SDK. | 
| **Tracing Information** | TOP-02, TOP-12 | 
| **Priority** | Should Have | 

#### NFR-07: Real-Time Roster Updates

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-03, SYS-06 | 
| **Statement** | When a game's roster or schedule details change, the system shall push the update over WebSocket to every connected client viewing that game within 2 seconds. | 
| **Rationale** | Players need accurate spot counts without manual refreshing, and organizers need schedule edits seen immediately. | 
| **Test Method** | Connect 10 test clients to one game session, perform join, leave, and start-time edit actions, and verify all 10 clients receive and render each update within 2.0 seconds. | 
| **Supporting Context** | Uses FastAPI WebSocket channels per game; disconnected clients receive changes via FCM push notifications. | 
| **Tracing Information** | TOP-05, TOP-13 | 
| **Priority** | Should Have | 

#### NFR-08: Processing Pipeline Fault Tolerance

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-05 | 
| **Statement** | If a GPU worker fails while processing a game or macro-batch segment, the system shall automatically retry the job up to 3 times with exponential backoff without requiring the user to re-upload; after 3 consecutive failures, the job shall be marked failed, the raw video retained (within the 14-day window), and the organizer notified. | 
| **Rationale** | Losing a game recording after players spent an hour filming it would destroy user trust. | 
| **Test Method** | Terminate a GPU worker mid-job and confirm automatic re-queueing and completion; then force 3 consecutive failures and confirm failed status, preserved raw video, and organizer push notification. | 
| **Supporting Context** | Managed via Redis/Celery retry policies and PostgreSQL job state tracking. | 
| **Tracing Information** | TOP-08, TOP-09 | 
| **Priority** | Should Have | 

#### NFR-09: Usability of Setup, 2D Court Alignment, and Tagging

| Attribute | Details | 
| ----- | ----- | 
| **System Requirement ID(s)** | SYS-04, SYS-05 | 
| **Statement** | A first-time user shall complete stationary phone placement and 2D planar court-point alignment in under 60 seconds, or under 20 seconds when a saved alignment for that court is reused. Each player shall complete post-game self-tagging and flagged-event confirmation in under 60 seconds. All primary mobile screens shall meet WCAG 2.1 AA text contrast ($\ge 4.5:1$) for outdoor readability. | 
| **Rationale** | Promoted to Must Have because a usable, rapid setup is mandatory for real-world adoption; spending 2 minutes setting up a phone before a casual run deters players. Because PickupSports uses a single fixed viewpoint, the workflow performs 2D planar homography point alignment (tapping 4 known court corners and confirming the rim) rather than 3D camera calibration. | 
| **Test Method** | Run automated WCAG 2.1 AA contrast checks ($\ge 4.5:1$) across all core screens, and have at least 5 first-time Purdue student users set up a recording at an outdoor court in daylight and tag themselves in a processed game; time each task and confirm at least 4 of 5 meet the $< 60\text{ s}$ first-time alignment, $< 20\text{ s}$ reused alignment, and $< 60\text{ s}$ tagging limits. | 
| **Supporting Context** | The rim is detected automatically so users only confirm 4+ court landmarks; 2D homography coordinates are saved per court and baseline mount position. | 
| **Tracing Information** | TOP-07, TOP-10 | 
| **Priority** | Must Have | 

## 4. Deliverables

| Deliverable ID | Description | Mapped Requirements | 
| ----- | ----- | ----- | 
| **DEL-01** | **PickupSports iOS App:** React Native client with Purdue sign-in, interactive court map, game creation/editing/cancellation, saved teams, check-in, guided baseline recording and 2D court alignment, user-selectable Post-Game Batch (Wi-Fi default) vs. 7-Minute Macro-Batch (Wi-Fi or opt-in cellular) resumable upload, mid-game team score display, self-tagging, box scores, shot charts, highlights, and opt-out controls. | FR-01, FR-02, FR-03, FR-04, FR-06, FR-07, FR-09, FR-10, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, FR-19, NFR-03, NFR-06, NFR-09 | 
| **DEL-02** | **Backend API Service:** FastAPI REST and WebSocket server incorporating the PostgreSQL/PostGIS database schema, spatial indexes, seeded Purdue and West Lafayette court dataset, Firebase token verification, continuous Elo rating and matchmaking engine (with documented formulas), visibility and reliability filtering, concurrency-safe roster locking, prompt GPS check-in deletion, FCM notification triggers, and auto-generated OpenAPI 3.0.3 documentation. | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-10, FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, FR-19, NFR-02, NFR-05, NFR-06, NFR-07 | 
| **DEL-03** | **Video Processing Pipeline:** Redis/Celery job queue and cloud GPU worker supporting both full post-game batch jobs and 7-minute overlapping macro-batch segments (with 3-second overlap deduplication and session-scoped in-memory track stitching), 2D homography mapping, YOLO detection, ByteTrack tracking, team assignment, shot detection, box scores, mid-game team score updates, FFmpeg highlight clips, automated opt-out player blurring, fault-tolerant retries, and 14-day raw-video deletion. | FR-08, FR-09, FR-11, NFR-01, NFR-04, NFR-08 | 
| **DEL-04** | **CV Accuracy and Performance Report:** Results from the evaluation scripts on the 20-game held-out test set: shot-attempt recall, make/miss accuracy, shooter attribution, and per-game / per-segment processing time, with error analysis. | FR-11, NFR-01 | 
| **DEL-05** | **Privacy and Compliance Package:** Recording consent and opt-out flow description, automated background-player blurring policy, 60-second GPS check-in deletion and 14-day video retention policy, and App Store privacy disclosures and permission-prompt wording. | FR-14, FR-17, NFR-04, NFR-05 | 

## 5. Standards

* **IETF RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3** — <https://datatracker.ietf.org/doc/html/rfc8446>

  * Enforces TLS 1.3 encryption across all React Native client, FastAPI REST, and WebSocket communications, disallowing legacy protocols and verified via automated CI/CD TLS scans.

* **OpenAPI Specification (OAS) Version 3.0.3** — <https://spec.openapis.org/oas/v3.0.3.html>

  * Dictates REST API schema structure, request/response payloads, and Pydantic data definitions across all FastAPI endpoints, validated through automated API contract test suites.

* **IETF RFC 7946: The GeoJSON Format** — <https://datatracker.ietf.org/doc/html/rfc7946>

  * Standardizes geographic coordinates and spatial payloads exchanged between PostgreSQL/PostGIS, FastAPI, and the Google Maps iOS SDK.

## 6. Development Methodology

**Chosen Methodology:** **Scrum**

Team 10 selected the **Scrum** methodology for PickupSports because our system spans multiple tightly coupled components—a React Native iOS client, a FastAPI/PostGIS backend, and a PyTorch/YOLO computer vision pipeline—that benefit from structured, fixed-length **two-week sprints** (8 sprints across Spring 2027). Scrum establishes clear milestone increments and supports continuous integration and iterative testing of our computer vision accuracy benchmarks (`FR-11`) alongside mobile and API development. To mitigate Scrum's primary risks of mid-sprint scope creep and shifting cross-component integration dependencies (such as 2D homography alignment feeding into shot-zone classification), the team enforces strict sprint backlog locking during Sprint Planning, uses GitHub Projects to map dependencies transparently across backend, CV, and mobile tracks, and conducts regular Sprint Reviews and Retrospectives to adjust velocity and risk mitigations early.

## 7. Verification and Validation Plan

* **Verification and Validation Plan (PDF):** [Verification and Validation Plan (PDF)](Verification%20and%20Validation.pdf)

## 8. Gantt Chart & Spring 2027 Schedule

* **Full Spring 2027 Gantt Chart:** [PickupSports Verification & Validation Schedule (Google Drive)](https://drive.google.com/file/d/1dzzYIsa4a68V4SZDfOfqlKECb8_yTtGp/view?usp=sharing)

### Schedule Highlights

* **Duration & Cadence:** Covers all 16 weeks of Spring 2027 (Jan 11 – May 7) across **8 two-week Scrum sprints**, accounting for **Spring Break (Mar 15–20)**.

* **Granular Sub-Tasks & Team Ownership:** Decomposes 126 detailed tasks with provisional team allocations across four parallel tracks:

  * *CV Model & Pipeline* (Lead: Soham Pandey; supported by full team for footage collection and labeling)

  * *Backend, Database & Infrastructure* (Lead: Donovan Baran)

  * *Google Maps, Courts, Location, Calibration & QA* (Lead: Ashton Reece)

  * *UI/UX & React Native Mobile App* (Lead: Pranav Balaji)

* **Iterative Testing & Integration Checkpoints:** Schedules 8 CI regression runs, 5 CV accuracy benchmark runs, 3 integration test cycles, 3 system test cycles, 2 field pilots (Pilot 1 and Pilot 2 Beta), and dedicated load, performance, privacy, and usability test cycles—paired with explicit bug-fix and retraining windows after each test phase.

## 9. Citations

1. Y. Cui, C. Zeng, X. Zhao, Y. Yang, G. Wu, and L. Wang, "SportsMOT: A large multi-object tracking dataset in multiple sports scenes," in *Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV)*, 2023, pp. 9921–9931. Available: <https://arxiv.org/abs/2304.05170>

2. Apple Inc., "App Store Review Guidelines," *Apple Developer*. Available: <https://developer.apple.com/app-store/review/guidelines/> (Accessed: Oct. 15, 2026).

3. C. Drumond, "What Is Scrum and How to Get Started," *Atlassian*, 2024. Available: <https://www.atlassian.com/agile/scrum> (Accessed: Oct. 24, 2026).

## 10. GenAI Statement

Google Gemini was used to consolidate our revised Software Development Plan into a clean Markdown format for the GitHub `doc/` folder, integrate our Exercise 6 Scrum methodology justification, and summarize the Spring 2027 Gantt chart milestones. Specifically, GenAI drafted the Markdown tables, formatted the Development Methodology and Gantt Chart summary sections, and verified requirement traceability across all sections. All technical specifications, schedules, and methodology decisions were reviewed and verified by Team 10.