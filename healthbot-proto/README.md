# HealthBot-Proto — Quick start

## Prerequisites
- Python 3.10+
- pip
- Docker & docker-compose (optional but recommended)
- ngrok (for webhook testing)

## Options
A) Run locally (no Docker) — recommended for debugging.
B) Run with Docker Compose — recommended for quick full-stack run.

---

## Local run (step-by-step)

1. Clone repo and open terminal in project root.

2. Create and activate venv:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   ```

3. Install backend deps and run backend:
   cd backend
   pip install -r requirements.txt
   uvicorn app:app --host 0.0.0.0 --port 8000

4. Install Rasa and train/run:
   cd ../rasa
   pip install rasa==3.6.18 rasa-sdk==3.6.2
   rasa train
   # In one terminal run actions server
   rasa run actions --port 5055 &
   # In another terminal run Rasa
   rasa run --enable-api --cors "*" --port 5005

5. Test Rasa parse:
   curl -X POST http://localhost:5005/model/parse -H "Content-Type: application/json" -d '{"text":"dengue symptoms"}'

6. Optionally run evaluation:
   cd ../eval
   python evaluate.py

---

## Docker run

1. Build and start all services:
   docker-compose up --build

2. Services will be available:
   - Rasa API: http://localhost:5005
   - Backend (FastAPI): http://localhost:8000

---

## Webhook testing (WhatsApp cloud API)
- Use ngrok to expose backend: `ngrok http 8000`
- Configure WhatsApp Cloud API webhook to: `https://<ngrok-id>.ngrok.io/wa/webhook`
- Set verify token in backend `.env` or environment variable

---

## Notes
- Fill environment variables before connecting to WhatsApp/Twilio.
- This prototype uses Azure Translator optionally. If you don't have Azure key, translator.py falls back to a simple no-op translator.
