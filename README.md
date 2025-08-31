# CANTILEVER – Chatbot (NLP + Flask)

## Run locally
python -m venv venv
source venv/Scripts/activate  # on Windows Git Bash
pip install -r requirements_chatbot.txt
python app.py

## Deploy (Render)
Build Command:  pip install -r requirements_chatbot.txt
Start Command:  gunicorn --bind 0.0.0.0:$PORT app:app
Python version: set in runtime.txt (python-3.11.9)
