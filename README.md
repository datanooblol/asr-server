# ASR Server

Automatic Speech Recognition (ASR) server built with FastAPI and Docker.

## Quick Start

### 1. Start the Server
```bash
docker-compose up
```

The server will be available at `http://localhost:8001`

### 2. Test the API

#### Health Check
```bash
curl http://localhost:8001/health
```

#### Transcribe Audio
```python
import requests

# Test with audio file
with open("audio.wav", "rb") as f:
    response = requests.post(
        "http://localhost:8001/transcribe",
        files={"file": f},
        data={
            "chunk_id": 1,
            "normalize": False,
            "with_timestamps": False,
            "format": "wav"
        }
    )

print(response.json())
```

## API Endpoints

### POST `/transcribe`
Transcribe audio file to text.

**Parameters:**
- `file`: Audio file (multipart/form-data)
- `chunk_id`: Chunk sequence number (int)
- `task_id`: Unique task identifier (str, optional)
- `normalize`: Normalize audio (bool, default: false)
- `with_timestamps`: Include timestamps (bool, default: false)
- `format`: Audio format (str, default: "wav")

**Response:**
```json
{
  "chunk_id": 1,
  "task_id": "79e3cb72-083f-4ed4-84c6-cad60ec05a11",
  "text": "Transcribed text from audio",
  "processing_time": 0.0
}
```

### GET `/health`
Health check endpoint.

## Development

See `app/dev.ipynb` for development examples and testing.

## Requirements

- Docker with NVIDIA GPU support
- Audio files in supported formats (WAV, MP3, etc.)
