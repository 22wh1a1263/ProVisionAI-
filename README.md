# ProVision AI

Upload an image in a Streamlit app and get it analyzed by a FastAPI backend.

<!-- Demo GIF goes here -->

## Status

Early prototype. The upload flow works end to end and the backend returns the image's format, size and channel count. The Gemini step that writes a text description of the image is not wired in yet.

## Features

- Upload PNG or JPG images from the browser
- FastAPI endpoint `POST /analyze-image/` that reads the image with Pillow and NumPy
- Gemini API configuration loaded from `.env`

## Tech stack

Python, FastAPI, Streamlit, Pillow, NumPy, Google Gemini API

## Setup

```bash
cd backend
pip install -r requirements.txt
cp ../.env.example ../.env    # add your GEMINI_API_KEY
uvicorn main:app --reload     # runs on http://127.0.0.1:8000
```

In a second terminal:

```bash
pip install streamlit requests
streamlit run frontend/app.py
```

## Roadmap

- Connect `process.py` to Gemini so the endpoint returns an image description
- Show the description and image metadata together in the frontend
- Add a test for the endpoint
