# Plagiarism & AI Detector

Upload multiple student files (PDF/TXT) to compare them, check AI-likelihood via Gemini,
and optionally find matching web sources using the Google Custom Search API.

## Setup

1. `python -m venv venv`
2. Activate it (`venv\Scripts\activate` or `source venv/bin/activate`)
3. `pip install -r requirements.txt`
4. In`.env`insert your Google API keys
5. `python app.py`
6. Open http://127.0.0.1:5000
