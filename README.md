# test-case-generation
AI based test case generators
# AI Test Case Generator — Streamlit Prototype

Small prototype that demonstrates:  
1. Requirement input → 2. Generated test cases → 3. (Mock) Firestore storage view.

This repo contains:
- `streamlit_app.py` — Streamlit app (calls Vertex AI + Firestore if secrets provided; otherwise runs demo mode).
- `requirements.txt` — Python dependencies.
- `.gitignore` — make sure secrets are not committed.

---

## Quick setup (10 minutes)

### 1. Prepare repo
1. Create a new GitHub repo (e.g. `test-case-generator-prototype`).
2. Add these files: `streamlit_app.py`, `requirements.txt`, `.gitignore`, `README.md` (this file).

### 2. Local test (optional)
```bash
python -m venv .venv
# on Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
streamlit run streamlit_app.py
