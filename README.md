# Onboarding identity check (Windows Python)

Matches a new hire to the ID they uploaded during onboarding. I put this together in Python for Windows Python.

HR runs the check once, during the first week, and files the result.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

Fixes and questions are welcome. Open an issue if something breaks.
