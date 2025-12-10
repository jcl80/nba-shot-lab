# NBA Shot Lab

**Real-time Shot Probabilities and Model Playground**

Status: Early exploration / WIP

## What is this?

NBA Shot Lab is a second-screen app and experimentation lab for NBA fans and prediction enthusiasts.

The goal: watch an NBA game (live or replay) and see something like:

```
Curry – corner 3 – 57% (Model: Career Baseline)
```

Beyond passive viewing, users can:

- **Tune model behavior** – weight recent games more heavily, filter to playoffs only, adjust for home/away
- **Switch models mid-game** – compare "Hot Streak Mode" vs "Career Averages" in real-time
- **Share configurations** – export model configs as versioned links

This project is meant to be:

- A serious engineering + ML portfolio piece
- An educational resource for sports analytics, prediction systems, and computer vision
- A playground for fans who prefer probabilities over vibes

## How is this different?

Similar work exists:

| Category | Examples |
|----------|----------|
| Academic | Shot probability papers using spatial stats, defender proximity |
| Open source | XGBoost repos predicting make/miss from public shot logs |
| Analytics sites | DunksAndThrees, PBPStats, Cleaning the Glass |
| Commercial | ShotQuality, ShotTracker (sensors + AI for teams/broadcasters) |

**NBA Shot Lab is not competing with these.** Instead, it aims to be:

- **Open and educational** – all code visible, hackable, documented
- **Fan-centric** – built for watching games, not coaching terminals
- **Model-playground-first** – users configure how predictions work, not just consume a black box
- **End-to-end transparent** – from broadcast video to probability, every step is inspectable

If you want to understand how these systems work from scratch, this repo should be a good example.

## Architecture Overview

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Video Ingest   │────▶│   CV Pipeline   │────▶│  Shot Events    │
│  (local file)   │     │  Detection +    │     │  (who, where,   │
│                 │     │  Tracking       │     │   when, type)   │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                        ┌─────────────────┐              │
                        │  Play-by-Play   │──────────────┤
                        │  API (backup)   │              │
                        └─────────────────┘              │
                                                         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Web Frontend  │◀────│   Prediction    │◀────│  Historical     │
│   (Next.js)     │     │   Engine        │     │  Data + Stats   │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### Components

1. **Video Ingest** – Process broadcast footage (local files only; see Legal section)

2. **CV Pipeline** – Detect players/ball, track across frames, identify shooter via jersey number + team colors

3. **Play-by-Play Reconciliation** – NBA API as ground truth to validate and correct CV output (hybrid approach)

4. **Prediction Engine** – Configurable models that take shot events and return probabilities

5. **Web Frontend** – Game timeline, shot-by-shot predictions, model switching, config sharing

## Roadmap

### Phase 0: Offline Shot Model (No Video)

**Goal:** Predict shot success from historical data only.

- [ ] Set up repo structure (`data/`, `model/`, `web/`, `docs/`)
- [ ] Collect shot-level data from public sources (NBA API, Kaggle)
- [ ] Implement baseline models (logistic regression, gradient boosting)
- [ ] Features: distance, zone, shooter, quarter, score differential, home/away
- [ ] Evaluation: calibration plots, Brier score, shot charts
- [ ] "Game replay" CLI that prints shot-by-shot predictions for historical games

**Output:** Working prediction from box score data, no video required.

### Phase 1: Prediction Engine + Model Configs

**Goal:** Treat model logic as a configurable prediction service.

- [ ] Define `ShotEvent` schema (shooter, location, time, game state)
- [ ] Define `ModelConfig` format (JSON) with versioning
  - Weight: career vs season vs last N games
  - Filters: regular season only, playoffs only, home/away
  - Streak/cohort toggles
- [ ] Implement config-driven prediction logic
- [ ] REST API: `POST /predict` accepts `ShotEvent` + `model_config_id`
- [ ] Basic frontend: replay past games, switch configs, display probabilities
- [ ] Config versioning system (configs reference specific model versions)

**Output:** API + UI for exploring different model configurations.

### Phase 2: Computer Vision Pipeline

**Goal:** Detect shots and shooters from recorded broadcast footage.

> **Note:** This phase is significantly harder than Phases 0-1. Broadcast footage presents real challenges: camera angle changes, player occlusion, motion blur, variable lighting, and often-unreadable jersey numbers.

- [ ] Detection: YOLO (or similar) for players, ball, hoop
- [ ] Tracking: ByteTrack or similar multi-object tracker
- [ ] Player identification: jersey number OCR + team color classification
- [ ] Action classification: detect "shooting" pose/motion
  - Option A: 3D CNN on short clips
  - Option B: Pose estimation + temporal classifier
- [ ] **Evaluation criteria (define before building):**
  - Shot detection: target 85%+ recall, 70%+ precision
  - Player ID: target 80%+ accuracy on clear frames
  - Acceptable: miss some shots, misattribute some; hybrid approach corrects
- [ ] Hybrid reconciliation: align CV detections with play-by-play API
- [ ] Output CSV: `timestamp, player_id, team_id, shot_type, location, confidence`

**Output:** End-to-end pipeline from video file to shot event CSV.

### Phase 3: Advanced Features (Future)

Ideas for later, not committed:

- [ ] Near-live processing (poll play-by-play, process DVR delay footage)
- [ ] Hot streak / cohort conditioning ("players who started 5/6 from three")
- [ ] Spatial models (defender proximity if tracking data available)
- [ ] Expected value / betting views
- [ ] Other leagues or prediction problems

## Evaluation Plan

Before building each component, define success criteria:

| Component | Metric | Target | Acceptable |
|-----------|--------|--------|------------|
| Shot prediction model | Brier score | < 0.20 | < 0.23 |
| Shot prediction model | Calibration | Within 5% | Within 10% |
| CV: Shot detection | Recall | 85% | 75% |
| CV: Shot detection | Precision | 70% | 60% |
| CV: Player ID | Accuracy | 80% | 70% |
| End-to-end | Shots correctly attributed | 70% | 60% |

The hybrid approach (CV + play-by-play reconciliation) exists because CV alone won't be perfect. The goal is educational transparency, not commercial-grade accuracy.

## Legal Considerations

**This project is for personal, educational, and research purposes only.**

- **No rebroadcasting:** Do not stream, host, or redistribute NBA footage
- **Local files only:** Process your own recordings; no scraping broadcast streams
- **API terms:** Respect rate limits and terms of service for any data sources
- **No gambling features:** Prediction outputs are educational, not betting advice (for now).

The project demonstrates technical skills. It does not provide a service that competes with or infringes on NBA or broadcast rights.

## Tech Stack (Planned)

| Layer | Technology |
|-------|------------|
| Data pipeline | Python, pandas, SQLite/DuckDB |
| ML models | scikit-learn, XGBoost, PyTorch |
| Computer vision | Ultralytics YOLO, OpenCV, ByteTrack |
| Prediction API | FastAPI |
| Frontend | Next.js, React |
| Config storage | JSON files, versioned |

## Project Structure

```
nbalab/
├── data/
│   ├── raw/              # Downloaded datasets
│   ├── processed/        # Cleaned, feature-engineered data
│   └── scripts/          # Download and cleaning scripts
├── model/
│   ├── baseline/         # Simple models (logistic, trees)
│   ├── configs/          # Model configuration files
│   ├── evaluation/       # Calibration, metrics, plots
│   └── engine/           # Prediction engine code
├── cv/
│   ├── detection/        # Player/ball detection
│   ├── tracking/         # Multi-object tracking
│   ├── identification/   # Jersey OCR, team colors
│   └── action/           # Shot action classification
├── api/
│   └── ...               # FastAPI prediction service
├── web/
│   └── ...               # Next.js frontend
├── docs/
│   ├── experiments/      # Research notes, failed approaches
│   └── references/       # Papers, links, inspiration
├── tests/
└── README.md
```

## Contributing

This is primarily a personal learning project, but contributions are welcome.

**Useful contributions:**

- Data cleaning scripts or new public data sources
- Model improvements, new features, evaluation methods or new models altogether.
- CV improvements: detection, tracking, jersey OCR, action recognition
- Frontend/visualization improvements
- Documentation and explanations of the math

**Before contributing:**

1. Check existing issues
2. For large changes, open an issue to discuss first
3. Follow existing code style
4. Add tests where applicable

## Inspirations and References

- Academic work on spatial shot modeling and defender impact
- Open-source shot prediction repos (various XGBoost implementations)
- Analytics sites: [Cleaning the Glass](https://cleaningtheglass.com/), [PBPStats](https://www.pbpstats.com/), [DunksAndThrees](https://dunksandthrees.com/)
- Commercial systems: ShotQuality, ShotTracker, Second Spectrum

This project is not affiliated with any of the above.

## License

MIT License (see [LICENSE](LICENSE))

Educational and non-commercial use encouraged. See Legal Considerations above.

---

**Status:** Setting up Phase 0. Watch this space.
