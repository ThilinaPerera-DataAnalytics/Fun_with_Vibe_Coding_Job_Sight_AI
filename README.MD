# JobSight AI

AI-powered job application automation pipeline for image-based job advertisements.

---

## Features

- OCR extraction from image-based job ads
- AI-powered job description structuring
- CV and skill matching
- Tailored cover letter generation
- Gmail draft automation
- Job application tracking

---

## Planned Workflow

```text
Job Image
→ OCR
→ AI Cleanup
→ Structured JD Extraction
→ CV Matching
→ Cover Letter Generation
→ Gmail Draft Creation
→ Tracker Update
```

---

## Project Structure

```text
JobSight_AI/
│
├── config/
├── cv/
├── data/
├── notebooks/
├── outputs/
├── src/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Current Development Phase

Phase 0 — Project Initialization

---

## Tech Stack

- Python
- Tesseract OCR
- Google Gemini API
- Gmail API
- Pandas
- OpenCV



```bash
JobSight_AI/
│
├── data/
│   ├── new_jobs/
│   ├── processed_jobs/
│   ├── failed_jobs/
│   ├── tracker/
│   │   └── tracker.csv
│   │
│   └── temp/
│
├── cv/
│   ├── current_cv.pdf
│   └── extracted_cv.txt
│
├── outputs/
│   ├── cover_letters/
│   ├── structured_data/
│   ├── gmail_drafts/
│   └── logs/
│
├── notebooks/
│   ├── 01_ocr_testing.ipynb
│   ├── 02_llm_extraction.ipynb
│   ├── 03_cv_matching.ipynb
│   └── 04_gmail_drafting.ipynb
│
├── src/
│   ├── ocr/
│   │   └── ocr_engine.py
│   │
│   ├── llm/
│   │   ├── gemini_client.py
│   │   ├── extractor.py
│   │   └── cover_letter_generator.py
│   │
│   ├── matching/
│   │   └── matcher.py
│   │
│   ├── gmail/
│   │   └── gmail_draft.py
│   │
│   ├── tracker/
│   │   └── tracker_update.py
│   │
│   ├── utils/
│   │   ├── file_manager.py
│   │   ├── logger.py
│   │   └── image_preprocessing.py
│   │
│   └── main.py
│
├── config/
│   ├── settings.py
│   ├── prompts.py
│   └── api_keys.env
│
├── requirements.txt
├── README.md
└── .gitignore
```
