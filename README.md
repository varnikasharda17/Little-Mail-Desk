# Little Mail Desk

**Your mail, mindfully.** A Streamlit application for reviewing email text, documents and screenshots using a fitted TF-IDF + Logistic Regression spam classifier, with local explanatory indicators and educational safety tools.

**[Open the live Little Mail Desk app](https://mpe83vretaptux3cqyyrxi.streamlit.app/)** — hosted on Streamlit.

## Features

- Email scanning from pasted text or TXT, PDF, DOCX, PNG, JPG/JPEG and WEBP uploads.
- Fitted TF-IDF and Logistic Regression inference with class probabilities.
- Separate wording cues and local URL-structure checks; these do not change the model probability.
- AI Insights showing active feature contributions to the classifier score.
- Scan history, result comparison, session analytics and downloadable review reports.
- Mail Buddy with deterministic local guidance and editable reply templates. It does not send email or call an external LLM.
- Educational Playground scenarios, quiz, Safety Centre and Learning Centre.
- Light and dark themes with locally included stationery artwork.

## Run locally

Use Python 3.12 (recommended for the hosted Streamlit deployment) or a compatible Python version. From the repository root:

```bash
python -m venv .venv
```

Windows PowerShell:
```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

macOS / Linux:
```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m nltk.downloader punkt punkt_tab stopwords
python -m streamlit run app.py
```

Streamlit prints the local URL after launch. On the first email scan, the app automatically downloads any missing NLTK resources (punkt, punkt_tab and English stopwords) into a writable temporary runtime directory. An internet connection is required for that first setup; successful setup is cached for subsequent scans.

## Repository layout

```text
Little-Mail-Desk/
├── .streamlit/
│   └── config.toml
├── models/
│   ├── spam_model.pkl
│   └── tfidf_vectorizer.pkl
├── app.py
├── engine.py
├── buddy.py
├── desk_features.py
├── presentation.py
├── stationery.py
├── design_assets.py
├── theme.css
├── requirements.txt
├── packages.txt
├── test_app.py
├── TESTING.md
├── VERIFICATION.md
├── FILE_MANIFEST.sha256
├── logo.svg
├── favicon.png
├── stationery-collage.jpg
├── wallpaper-ivory.png
└── wallpaper-plum.png
```

The model files are required and must stay inside `models/`. The Streamlit settings belong in `.streamlit/config.toml`.

## Image OCR

The Python package `pytesseract` requires the Tesseract OCR executable with English language data installed separately and available on PATH. You can set `TESSERACT_CMD` to its full path. TXT, PDF text-layer and DOCX extraction do not need Tesseract. Scanned/image-only PDFs are not automatically OCRed.

## Prediction limitations

The model classes are **0 = Ham** and **1 = Spam**. A model prediction is not sender authentication and cannot guarantee that a message, link or attachment is safe. URL checks are structural text checks only; they do not open websites, follow redirects or query reputation services. Scan history is kept in the active Streamlit session, not a persistent database.

The included fitted model and vectorizer are trusted project artefacts. Do not replace them with unrelated pickle files. Loading untrusted pickle/joblib files can execute code. The original training dataset and full training experiment are not included, so this repository does not claim that the model can be retrained reproducibly or that a new accuracy benchmark was run.

## Dependencies and tests

Dependencies are listed in `requirements.txt`. Run the supplied regression tests from the repository root:

```bash
python -m unittest test_app -v
```

See `VERIFICATION.md` for the recorded validation scope and known limitations. Tests should be run in the same Python environment used to launch Streamlit.

## Deployment

The Streamlit app entry point is `app.py`. Configure the hosted app to use the `main` branch and Python 3.12. Keep the required folder structure and model artefacts in the repository. Do not commit virtual environments, secrets, or local credentials.
