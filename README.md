
<div align="center">

# POSTSTINT ANALYSIS

### Your personal AI driving coach for iRacing.

**DRIVE. LEARN. OPTIMIZE.**

*Don't just collect telemetry. Understand it, learn from it and improve your driving.*

![Version](https://img.shields.io/badge/Version-0.1.125--Alpha-red)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![AI](https://img.shields.io/badge/AI-Local-green)
![Languages](https://img.shields.io/badge/Languages-DE%20%7C%20EN%20%7C%20JA-blue)
![Alpha](https://img.shields.io/badge/Alpha-100%20Testers-orange)

[**DOWNLOAD LATEST RELEASE**](https://github.com/hitschler23/PostStint-Analysis-PS-Analysis-/releases/latest) | [**JOIN DISCORD**](https://discord.gg/E4RNEa25k)

---

**Local AI · Personal Learning · Telemetry Analysis · Community Knowledge**

</div>

---

## Table of Contents

- [What is PostStint Analysis?](#1-what-is-poststint-analysis)
- [How does it work?](#2-how-does-it-work)
- [Explore the application](#3-explore-the-application)
- [Why use PS-Analysis?](#4-why-use-ps-analysis)
- [Privacy and your data](#privacy-and-your-data)
- [Performance and hardware](#performance-and-hardware)
- [Alpha program](#alpha-program)
- [Get started](#get-started)

---

# 1. What is PostStint Analysis?

**PostStint Analysis (PS-Analysis)** is a standalone AI-powered driving coach, telemetry analysis tool and intelligent setup assistant designed for iRacing.

Unlike traditional telemetry tools that simply display graphs and numbers, PS-Analysis helps you understand what your telemetry means and what you can improve during your next session.

Your personal AI coach analyzes your driving technique, identifies potential improvements and builds a personal driving memory over time.

It learns from your previous sessions, recognizes recurring weaknesses and tracks your progress.

**The application runs locally on your PC. No cloud AI subscription is required.**

*PostStint Analysis is an independent application and is not affiliated with iRacing.com.*

---

# 2. How does it work?

### 01 — DRIVE

Start iRacing and complete your session as usual.

PS-Analysis is designed to avoid heavy AI processing while you are driving.

### 02 — ANALYZE

After your session, PS-Analysis processes your iRacing IBT telemetry files.

The analysis includes:

- Braking points and brake pressure
- Brake release and trail braking
- Throttle application
- Steering input
- Cornering speed
- Gear selection
- Lap times and consistency
- Potential time losses
- Available vehicle setup parameters

### 03 — COMPARE

Your driving is compared with suitable references from:

- Community telemetry profiles
- Your own historical sessions
- Your personal best laps
- Representative laps from your current session
- Available validated vehicle and track knowledge

Reference selection considers the vehicle, track layout, driving mode and available session conditions.

### 04 — LEARN

Your personal AI coach builds a local driving memory.

It can recognize recurring driving weaknesses, track previous training tasks and identify whether your performance has improved or regressed.

Your coach can use this information when generating future recommendations.

### 05 — OPTIMIZE

Receive practical coaching recommendations supported by real telemetry.

Review your driving through the interactive coaching replay, understand potential time losses and apply your findings during your next session.

<div align="center">

### DRIVE → ANALYZE → COMPARE → LEARN → OPTIMIZE

*Repeat. Improve. Become more consistent.*

</div>

---

# 3. Explore the application

## Session Overview

**Your performance at a glance.**

![Session Overview](docs/screenshots/01-overview.png)

*Screenshot: Session overview with lap times and performance information.*

The session overview provides a central starting point for understanding your driving performance.

### What you can see:

- Session and lap information
- Personal best lap times
- Historical reference comparisons
- Lap time development
- Driving consistency
- Session-specific performance information

**Your benefit:** Quickly identify which laps are worth analyzing and how your performance is developing.

---

## Personal AI Driving Coach

**Understand where and how you can improve.**

![Driving Coach](docs/screenshots/02-driving-coach.png)

*Screenshot: Personal AI coaching recommendations based on real telemetry.*

The driving coach turns complex telemetry measurements into understandable and practical recommendations.

Instead of simply showing that you lost time, it helps you identify measurable differences in your driving technique.

### Coaching areas:

- Braking too early or too late
- Insufficient or excessive brake pressure
- Inconsistent brake release
- Delayed throttle application
- Lower cornering speed
- Inconsistent driving inputs

Recommendations are based on available telemetry evidence rather than invented measurements.

The coach can also consider your previous driving sessions and personal training history.

### Three local AI performance levels

| Model | AI Model | Designed for |
| :--- | :--- | :--- |
| **Mini** | Qwen 2.5 3B | Lower hardware requirements |
| **Lite** | Qwen 2.5 7B | Balanced performance |
| **Full** | Qwen 2.5 14B | More powerful systems |

PS-Analysis recommends a suitable AI model based on your hardware.

You can also select your preferred model manually.

All three models use the same underlying telemetry analysis and coaching evidence.

If the AI model is unavailable or exceeds its processing time limit, the application can provide rule-based coaching feedback instead.

**Your benefit:** Receive specific training recommendations instead of trying to find improvements in complex telemetry graphs on your own.

---

## Interactive Coaching Replay

**Don't just watch your replay. Learn from it.**

![Interactive Coaching Replay](docs/screenshots/03-coaching-replay.png)

*Screenshot: Interactive replay with integrated telemetry HUD and reference comparison.*

The interactive coaching replay combines recorded driving footage, telemetry measurements and coaching recommendations in one place.

### Integrated Telemetry HUD

- Current and reference speed
- Current and reference gear
- Steering input
- Brake pressure
- Throttle application
- Time differences
- Braking point comparisons
- Brake release analysis
- Trail braking information

### Detailed Braking Analysis

![Braking Analysis](docs/screenshots/04-braking-analysis.png)

*Screenshot: Personal braking inputs compared with reference telemetry.*

Compare your driving inputs directly with the selected reference.

Understand not only where you lose time, but also which measurable differences may contribute to that time loss.

### Interactive Coaching Pauses

![Coaching Pause](docs/screenshots/05-coaching-pause.png)

*Screenshot: Automatic coaching pause with recommendation and telemetry information.*

When a coaching recommendation appears, the replay can automatically pause.

This gives you time to read the recommendation, examine the telemetry and understand the situation.

After the coaching pause, playback continues automatically.

Individual HUD elements can be enabled or disabled directly within the replay.

**Your benefit:** Connect your driving footage with actual telemetry and coaching recommendations to understand what happened on track.

---

## Intelligent Setup Coach

**Understand your setup instead of changing values blindly.**

![Setup Coach](docs/screenshots/06-setup-coach.png)

*Screenshot: Vehicle setup analysis and personalized recommendations.*

The setup coach analyzes available setup parameters from your iRacing telemetry files.

It combines available information from:

- Your current vehicle setup
- Your personal setup history
- Previously observed setup values
- Suitable community setup references
- Your personal driving characteristics
- Available validated vehicle knowledge

### Supported setup areas

Depending on the vehicle and available telemetry information:

- Tire pressures
- Camber and toe
- Springs and dampers
- Anti-roll bars
- Aerodynamic settings
- Brake bias
- Differential settings

Personal setup recommendations can use previously observed values rather than inventing arbitrary targets.

Original iRacing setup parameter names are retained, while explanations follow your selected application language.

**Your benefit:** Make more informed setup decisions and better understand how potential changes may affect your driving.

---

## Personal Learning and Historical References

**A coach that remembers your driving.**

![Personal Learning](docs/screenshots/07-personal-learning.png)

*Screenshot: Personal driving history and adaptive coaching information.*

PS-Analysis builds a personal driving history from your sessions.

Instead of starting from zero after every session, your coach can use information from previous analyses.

### Adaptive Learning

Your coach can track:

- Newly identified driving weaknesses
- Recurring driving mistakes
- Previous training recommendations
- Improvements over time
- Performance regressions
- Personal historical reference laps
- Previously observed setup values

### Historical Telemetry

Your previous iRacing IBT recordings can become valuable personal driving references.

Compare your current performance with your historical laps, not just the fastest lap from your current session.

### Train the Coach

You can train PS-Analysis using existing eligible IBT recordings.

This allows the application to build a more extensive personal driving history without requiring you to complete every session again.

Content-based duplicate detection helps prevent renamed or copied recordings from being counted repeatedly.

Personal learning information is stored locally and remains available after restarting the application.

**Your benefit:** Your coach can become increasingly personal as your driving history grows.

---

## Community V2

**Your experience. Shared knowledge. Collective improvement.**

![Community](docs/screenshots/08-community.png)

*Screenshot: Community reference information and coach training.*

PS-Analysis combines personal driving data with optional community reference profiles.

Community V2 provides a detailed and structured approach to collecting and processing driving and setup information.

### Intelligent Reference Matching

Community references are matched using:

- Vehicle
- Track
- Track layout
- Driving mode
- Dry or wet conditions
- Track temperature band
- Fuel-load band

### Community Telemetry

Community contributions can include:

- Braking points
- Brake pressure
- Throttle application
- Steering input
- Speed
- Cornering information
- Position-based telemetry measurements
- Driving events

### Community Setup Knowledge

Available setup parameters can contribute to community setup reference ranges.

As more drivers participate, these reference ranges can become more useful across different vehicles, tracks and driving conditions.

### Quality and Reliability

Community V2 includes:

- Automatic server-side quality and plausibility checks
- Duplicate protection
- Contribution tracking
- Separate telemetry and setup processing
- Condition-based reference matching
- Minimum contributor requirements

> **Community quality requirement**
>
> A community telemetry reference requires at least three independent contributing accounts for the same compatible combination.
>
> Individual telemetry parameters must also meet the minimum contributor requirement.

This prevents a single driver's data from being presented as a reliable community reference.

Contributions are stored before this threshold is reached, allowing the community database to grow over time.

If a suitable community reference is not available, PS-Analysis can use your personal historical references instead.

Previously downloaded eligible community references can also be available offline.

**Community participation is voluntary.**

**Your benefit:** Learn from your own driving while benefiting from the collective experience of other participating drivers when suitable references are available.

---

## Settings and Personalization

**Your coach. Your hardware. Your preferences.**

![Settings](docs/screenshots/09-settings.png)

*Screenshot: Application settings, local AI models and personalization options.*

Configure PS-Analysis to suit your system and individual requirements.

### Available options

- Local AI model selection
- Hardware-based model recommendations
- Automatic telemetry folder detection
- Replay and recording options
- HUD customization
- Online and offline operation
- Community sharing preferences
- Application language

### International Support

| Language | Support |
| :--- | :--- |
| English | Supported |
| Deutsch | Supported |
| 日本語 | Supported |

The application also supports localized Windows Documents folders, OneDrive-redirected folders and non-Latin characters in supported file paths.

### Interactive Introduction

An integrated interactive introduction guides new users through the application and explains its main features.

The introduction is text-based, allowing users to explore the application at their own pace.

**Your benefit:** Configure the application according to your hardware, language and personal preferences.

---

# 4. Why use PS-Analysis?

## Understand Your Telemetry

You do not need to be a professional race engineer to benefit from telemetry analysis.

PS-Analysis helps turn complex measurements into understandable coaching recommendations.

## Learn From Your Own Driving

Your previous sessions are valuable.

Instead of analyzing each session in isolation, PS-Analysis can build a personal driving history and identify recurring weaknesses.

## Train With a Purpose

Enter your next session with specific training objectives instead of simply trying to drive faster.

Focus on measurable improvements in braking, throttle application, cornering and consistency.

## Become More Consistent

Improving your personal best is only one part of becoming a better driver.

PS-Analysis also helps you understand differences between your laps and identify opportunities to improve consistency.

## Learn Directly From Your Replay

Connect recorded driving footage, telemetry and coaching recommendations.

Understand what happened, where it happened and what you can work on during your next session.

## Make More Informed Setup Decisions

Understand your available setup parameters and use personal setup history and community reference information to evaluate potential changes.

## Benefit From Collective Knowledge

Every eligible community contribution can help build a more useful reference database.

As the community grows, more vehicle and track combinations can become available for comparison.

## Keep Your AI Coaching Local

PS-Analysis runs its AI coaching locally on your computer.

- No cloud AI subscription required
- No external AI processing of complete IBT files
- Personal learning history stored locally
- Offline coaching supported
- Hardware-based AI model recommendations
- Heavy AI analysis performed after driving

---

# PS-Analysis at a Glance

| Feature | Availability |
| :--- | :---: |
| Local AI Driving Coach | Included |
| Personal Driving Memory | Included |
| Adaptive Learning | Included |
| Historical Telemetry Analysis | Included |
| Interactive Coaching Replay | Included |
| Integrated Telemetry HUD | Included |
| Automatic Coaching Pauses | Included |
| Braking Analysis | Included |
| Setup Coach | Included |
| Personal Setup History | Included |
| Community V2 | Included |
| Community Telemetry References | Contributor requirements apply |
| Community Setup References | Data availability required |
| Offline Coaching | Supported |
| Hardware-Based AI Recommendations | Included |
| English, German and Japanese | Supported |
| Cloud AI Subscription | Not required |

---

# Privacy and Your Data

**Your original telemetry files remain on your PC.**

Your original iRacing IBT files remain on your computer.

Personal driving history, local analysis and learning information are stored locally.

If you enable community sharing, selected telemetry and setup reference data may be transmitted to the community service.

Complete IBT recordings are not uploaded.

Community contributions are associated with an authenticated account for contribution management, duplicate protection and quality control.

Public community reference profiles are aggregated and do not display individual driver identities.

Discord is used for authentication.

Online services are required for sign-in, updates and community synchronization.

Local coaching can continue offline using locally available data.

---

# Performance and Hardware

**Designed to analyze after driving, not during driving.**

PS-Analysis is designed to avoid unnecessary interference with your iRacing sessions.

Heavy telemetry processing and AI coaching take place after driving.

Three different local AI models allow users to select a suitable balance between hardware requirements, processing time and coaching capabilities.

The application recommends an AI model based on your hardware configuration.

Actual performance depends on your system, available RAM, GPU memory and selected AI model.

---

# Alpha Program

> **Current version: 0.1.125 Alpha**
>
> **Limited to a maximum of 100 registered testers.**

PostStint Analysis is currently in active Alpha development.

Our goal is to improve coaching quality, telemetry accuracy, setup recommendations, application performance and overall reliability through real-world feedback.

We are looking for drivers who want to help shape the future of PS-Analysis.

### Your feedback matters

Your feedback is especially valuable in the following areas:

- Driving coach quality
- Historical reference accuracy
- Personal adaptive learning
- Interactive coaching replay
- Setup recommendations
- Community reference quality
- Hardware performance
- Application stability
- Different vehicle and track combinations
- International language support

Community reference availability will increase as more eligible drivers contribute their data.

*As an Alpha tester, you are helping build the future of PostStint Analysis.*

---

# Get Started

1. Download and install PostStint Analysis.
2. Sign in with Discord.
3. Select the recommended local AI model.
4. Complete the interactive introduction.
5. Train your coach with existing eligible telemetry recordings.
6. Drive your next iRacing session.
7. Analyze your performance.
8. Learn, optimize and repeat.

---

<div align="center">

# Ready to improve?

### Download PostStint Analysis

[![Download](https://img.shields.io/badge/DOWNLOAD-LATEST%20RELEASE-red?style=for-the-badge)](https://github.com/hitschler23/PostStint-Analysis-PS-Analysis-/releases/latest)

### Join our Community

[![Discord](https://img.shields.io/badge/JOIN-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/E4RNEa25k)

Share your feedback. Report bugs. Discuss coaching recommendations.

Help shape the future of PS-Analysis.

---

# POSTSTINT ANALYSIS

**Your personal AI driving coach.**

### DRIVE. LEARN. OPTIMIZE.

</div>
