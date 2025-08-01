# Audio Transcription Monorepo

A full-stack application for transcribing audio files using OpenAI's Whisper API, built with FastAPI backend and React frontend.

```

## Features

- Audio Transcription: Upload and transcribe audio files using OpenAI Whisper
- Modern UI: Beautiful, responsive interface built with React and Tailwind CSS
- ast API**: FastAPI backend with automatic API documentation
- Real-time: Live transcription with progress indicators
- Responsive: Works on desktop and mobile devices

## Prerequisites

- Python 3.8+
- Node.js 16+ (for frontend development)
- OpenAI API key
- Ollama with Gemma model

## Setup Instructions

1. Clone and Install Dependencies
# Install root dependencies
npm install
# Install frontend dependencies
cd frontend && npm install
# Install backend dependencies
cd ../backend
source .venv/bin/activate
pip install -r requirements.txt

2. Configure OpenAI API Key
Set your OpenAI API key as an environment variable:
Or update the API key directly in `backend/app.py`.

3. Start the Development Servers
Option 1: Start both servers together 
npm run dev
Option 2: Start servers separately

Backend:
```bash
cd backend
source .venv/bin/activate
python -m uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Frontend:
```bash
cd frontend
npm run dev
```

## Usage

1. Open your browser and go to `http://localhost:5173`
2. Click "Upload" or drag and drop an audio file
3. Click "Transcribe Audio" to start the transcription
4. View the transcription result

## API Endpoints

- `POST /transcribe` - Upload and transcribe audio file
- `GET /` - API health check
- `GET /docs` - Interactive API documentation (Swagger UI)

## Supported Audio Formats

- MP3
- MP4
- M4A
- WAV
- WebM
- And other formats supported by OpenAI Whisper

## Development
Backend Development

The FastAPI backend includes:
- CORS middleware for frontend communication
- File upload handling
- OpenAI Whisper integration
- Error handling and validation

Frontend Development

The React frontend includes:
- Modern UI with Tailwind CSS
- File upload with drag-and-drop
- Real-time loading states
- Error handling and user feedback

## Environment Variables

- `OPENAI_API_KEY`: Your OpenAI API key (required)