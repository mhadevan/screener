# JD → CV Heatmap Evaluator

A self-learning JD–CV evaluator that:
- Uploads/pastes Job Description and CVs.
- Extracts skills, compares candidates, and shows heatmap.
- Learns thresholds and synonyms locally (browser storage).
- No external APIs required.

## Deploy on Render
1. Push this repo to GitHub.
2. On Render:
   - Create new "Web Service".
   - Select this repo.
   - Set **Build Command**: `pip install -r requirements.txt`
   - Set **Start Command**: `python app.py`
   - Environment: Python 3.x
3. Open your app URL and use it!

## Local Run
```bash
pip install -r requirements.txt
python app.py
```
Then open [http://localhost:5000](http://localhost:5000).
