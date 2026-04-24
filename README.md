# First-A.I-Bot

LINE Messaging API bot built with Flask.

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Fill in .env with your LINE credentials
```

## Run locally

```bash
python app.py
```

Expose via ngrok for webhook testing:

```bash
ngrok http 5000
```

Set webhook URL in LINE Developers Console:
```
https://<ngrok-url>/callback
```

## Deploy

```bash
gunicorn app:app
```
