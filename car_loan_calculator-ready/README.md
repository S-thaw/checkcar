# Car Loan Calculator (Flask)

## Files
- app.py
- templates/index.html
- requirements.txt
- Procfile
- render.yaml (optional)

## Local run (optional)
pip install -r requirements.txt
python app.py

## Render deploy
Build: pip install -r requirements.txt
Start: gunicorn -w 2 -k gthread -b 0.0.0.0:$PORT app:app
