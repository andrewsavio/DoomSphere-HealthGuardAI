# HealthGuard AI: see *where* the model looked

Upload a medical scan and get scan-type detection, a Hi-Res CAM heatmap, marked regions and a downloadable PDF report. A Flutter companion app covers patient and doctor workflows.

> **Research prototype. Not a medical device.** Output has not been clinically validated and must not be used for diagnosis.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.6+-EE4C2C?logo=pytorch&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.10+-5C3EE8?logo=opencv&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

<!-- Add a screenshot or GIF here: ![demo](docs/demo.gif) -->

## Why this exists

Most "AI scan readers" return a label and a percentage. That is hard to question. HealthGuard AI pairs each result with a heatmap and contour-marked regions, so a reader can see what the network attended to and decide whether it makes sense.

## Features

- **Single and batch analysis**: `POST /api/analyze`, `POST /api/analyze-batch`, with a zip download of all reports.
- **Scan-type detection**: X-Ray, CT, MRI, Ultrasound, PET, Mammogram, DEXA and Fluoroscopy, using intensity, entropy, edge-density and Laplacian features (`backend/scan_classifier.py`).
- **Explainability**: Hi-Res CAM heatmap on the last DenseNet block, plus thresholded contours and bounding boxes drawn with OpenCV.
- **PDF reports**: generated with fpdf2, with bundled Noto fonts for Tamil and Oriya.
- **Feedback loop**: `POST /api/feedback` and `POST /api/train` fine-tune the classifier head. Weights persist to `models/healthguard_brain.pth`.
- **Custom findings**: the classifier grows a new output neuron when a reviewer adds a finding the model did not have.
- **AI summaries**: findings text from Groq (and Claude when configured), merged into one report.
- **Flutter app** (`chatbot_app/`): patient and doctor roles, report history, health tracker, Supabase backend.

## How it works

```
 scan ──▶ scan_classifier ──▶ DenseNet-121 ──▶ Hi-Res CAM ──▶ contours + boxes
 (web/API)   (modality)        (224×224)        (last block)       (OpenCV)
                                   │
                                   └─▶ LLM summaries (Groq / Claude) ─▶ merged findings ─▶ PDF
```

1. **Detect modality.** `classify_scan_type` scores each scan type from image statistics. It is rule-based, not learned.
2. **Classify.** `MedicalImageAnalyzer` (`backend/analyzer.py`) loads DenseNet-121 with ImageNet weights, swaps in an `nn.Linear` head, and returns the top findings above a 3% confidence threshold.
3. **Explain.** `HiResCAM` targets `model.features[-1]` for the top class. The map is thresholded at 0.4, and contours above a minimum area get an outline, a filled overlay and a bounding box.
4. **Summarise.** The image is also sent to the configured LLM APIs. `_merge_ai_results` keeps the primary model's findings, adds non-duplicate findings from the second, and takes the higher severity.
5. **Report.** `report_generator.py` builds the PDF. Results can also be stored in Supabase from a background thread so the request returns without waiting.
6. **Learn.** Reviewer corrections go through `apply_feedback`. `_expand_classifier` copies existing weights into a larger head, initialises only the new neuron, and rebuilds the Adam optimiser.

The AI proxy (`POST /api/groq/chat`) has a per-IP sliding-window rate limit held in memory behind a lock.

## Known limitations

- **The classifier head starts untrained.** The backbone has ImageNet weights, the head is Xavier-initialised, and the repo ships no medical dataset. Until the head is trained, heatmaps show what an untrained head attends to, not validated pathology. Use `POST /api/train` with labelled data of your own.
- **Findings text comes from LLM APIs** and has not been checked against clinical ground truth.
- **Scans leave your machine** when LLM APIs are enabled. Do not upload real patient data to a deployment you do not control.
- No accuracy, sensitivity or specificity figures are reported.

## Quick start

**Prerequisites:** Python 3.9+, pip, and a Groq API key for AI summaries.

```bash
git clone https://github.com/andrewsavio/DoomSphere-HealthGuardAI.git
cd DoomSphere-HealthGuardAI

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export GROQ_API_KEY=your_key     # PowerShell: $env:GROQ_API_KEY="your_key"
python server.py
```

Open <http://localhost:5000>, upload a scan and click **Analyze**.

### Flutter app

```bash
cd chatbot_app
flutter pub get
# add your Supabase URL and anon key to a local .env (never commit it)
flutter run
```

## Configuration

| Variable | Purpose | Required |
|---|---|---|
| `GROQ_API_KEY` | AI summaries and findings | For AI text |
| `groq_insurance` | Groq key for the insurance module | Insurance only |
| `project_url`, `anon_key` | Supabase storage of results | Optional |
| `GROQ_RATE_LIMIT`, `GROQ_RATE_WINDOW` | Requests per IP per window (default 20 / 60 s) | Optional |

## Project layout

```
server.py                 Flask app and API routes
backend/
  analyzer.py             DenseNet-121, Hi-Res CAM, feedback, training
  scan_classifier.py      modality detection
  report_generator.py     PDF reports
frontend/                 HTML and JS pages served by Flask
chatbot_app/              Flutter app (patient and doctor)
models/                   saved classifier weights
```

## Contributing

Issues and PRs are welcome, especially: a public-dataset training recipe, evaluation scripts, and tests for `_expand_classifier`.

## License

MIT. See [LICENSE](LICENSE). © 2026 Andrew Savio M.
