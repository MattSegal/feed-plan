# Audio Transcription with Modal + Whisper

Transcribe YouTube videos and podcast episodes using OpenAI Whisper running on Modal's serverless GPU infrastructure.

## Overview

The transcription pipeline:
1. Download audio locally (avoids IP blocking from content servers)
2. Upload to AWS S3 (temporary, publicly accessible)
3. Call Modal function with S3 URL
4. Modal downloads audio, resamples to 16kHz WAV, runs Whisper
5. Return timestamped transcript
6. Clean up S3 file

## Why This Architecture?

- **GPU compute is expensive** - Pay-per-use with Modal vs. running 24/7
- **Whisper needs GPU** - T4 provides good cost/performance for inference
- **Avoid IP blocking** - Download locally first, then pass to Modal via S3
- **Serverless scaling** - Handle bursts without managing infrastructure

## Setup

### Modal Account
1. Create account at [modal.com](https://modal.com)
2. Install CLI: `pip install modal`
3. Authenticate: `modal token new`

### AWS S3 Bucket
1. Create S3 bucket for temporary audio storage
2. Configure public read access (or presigned URLs)
3. Set environment variable: `AWS_FILE_HOSTING_BUCKET=your-bucket-name`

### Dependencies
```bash
pip install modal boto3
```

## Modal App Definition

Create a Modal app with two functions: download and transcribe.

```python
import logging
import os
import shutil
import subprocess
import time
from typing import Optional
from urllib.parse import urlparse

from modal import App, Image, Volume

logger = logging.getLogger(__name__)

MODAL_APP = "whisper-transcriber-v3"

# Model options
class WhisperModel:
    LARGE_V3 = "openai/whisper-large-v3"       # 1550m params - best quality
    LARGE_V3_TURBO = "openai/whisper-large-v3-turbo"  # 809m params
    MEDIUM_EN = "openai/whisper-medium.en"     # 764m params
    SMALL_EN = "openai/whisper-small.en"       # 244m params - good balance
    TINY_EN = "openai/whisper-tiny.en"         # 39m params - fastest

# Configuration
GPU = "T4"  # or "A10G" for faster inference
WORKER_TIMEOUT = 60 * 5  # 5 minutes
INFERENCE_TIMEOUT = 60 * 5
CACHE_DIR = "/cache"
MEDIA_DIR = "/media"

# Model settings (small.en is good cost/quality tradeoff)
WHISPER_MODEL = WhisperModel.SMALL_EN
BATCH_SIZE = 24
CHUNK_LENGTH_S = 30
STRIDE_LENGTH_S = (4, 4)
```

### Docker Images

Define separate images for download and inference:

```python
# Lightweight image for downloading/resampling
worker_image = (
    Image.debian_slim(python_version="3.10")
    .apt_install("ffmpeg")
    .pip_install("requests==2.31.0")
)

# GPU image with model pre-loaded
inference_image = (
    Image.debian_slim(python_version="3.10")
    .apt_install("ffmpeg")
    .pip_install(
        "torch==2.2.0",
        "transformers==4.37.2",
        "accelerate==0.27.2",
    )
    .run_function(setup_model, gpu=GPU)  # Pre-load model into image
)
```

### Model Setup Function

```python
def setup_model():
    """Load Whisper model - runs during image build to cache weights."""
    import torch
    from transformers import AutoModelForSpeechSeq2Seq, AutoProcessor, pipeline

    device = "cuda"
    torch_dtype = torch.float16

    model = AutoModelForSpeechSeq2Seq.from_pretrained(
        WHISPER_MODEL,
        torch_dtype=torch_dtype,
        low_cpu_mem_usage=True,
        use_safetensors=True,
        cache_dir=CACHE_DIR,
    )
    model.to(device)

    processor = AutoProcessor.from_pretrained(WHISPER_MODEL, cache_dir=CACHE_DIR)

    pipe = pipeline(
        "automatic-speech-recognition",
        model=model,
        tokenizer=processor.tokenizer,
        feature_extractor=processor.feature_extractor,
        chunk_length_s=CHUNK_LENGTH_S,
        stride_length_s=STRIDE_LENGTH_S,
        batch_size=BATCH_SIZE,
        torch_dtype=torch_dtype,
        device=device,
        return_timestamps=True,  # Important for chapter markers
    )
    return pipe
```

### Persistent Volume

Use a Modal volume to share audio files between download and transcribe functions:

```python
volume = Volume.from_name(f"{MODAL_APP}-volume", create_if_missing=True)
app = App(MODAL_APP, image=worker_image)
```

## Modal Functions

### Download and Resample Audio

```python
@app.function(timeout=WORKER_TIMEOUT, volumes={MEDIA_DIR: volume})
def download_audio(audio_url: str, filename: str):
    """Download audio from URL and resample to 16kHz WAV."""
    import requests

    # Download from URL
    audio_filename = urlparse(audio_url).path.split("/")[-1]
    download_path = f"/tmp/{audio_filename}"

    with open(download_path, "wb") as f:
        r = requests.get(audio_url, allow_redirects=True)
        f.write(r.content)

    # Resample to 16kHz mono WAV (required by Whisper)
    resampled_path = resample_audio(download_path)

    # Copy to shared volume
    audio_path = os.path.join(MEDIA_DIR, filename)
    shutil.copy(resampled_path, audio_path)
    volume.commit()


def resample_audio(audio_filepath: str) -> Optional[str]:
    """Convert audio to 16kHz mono WAV using FFmpeg."""
    resampled_filepath = audio_filepath.rsplit(".", 1)[0] + ".16hz.wav"

    cmd = [
        "ffmpeg",
        "-i", audio_filepath,
        "-ar", "16000",      # 16kHz sample rate
        "-ac", "1",          # Mono
        "-c:a", "pcm_s16le", # 16-bit PCM
        resampled_filepath,
    ]

    subprocess.run(cmd, capture_output=True)
    return resampled_filepath if os.path.exists(resampled_filepath) else None
```

### Transcribe Audio

```python
@app.function(
    gpu=GPU,
    image=inference_image,
    timeout=INFERENCE_TIMEOUT,
    volumes={MEDIA_DIR: volume},
)
def transcribe_audio(audio_url: str, filename: str):
    """Run Whisper inference on downloaded audio."""
    volume.reload()  # Sync volume from download step
    audio_path = os.path.join(MEDIA_DIR, filename)

    # Load model (cached in image)
    pipe = setup_model()

    # Run inference
    outputs = pipe(audio_path)

    return outputs
```

## S3 Upload Context Manager

Upload audio to S3 temporarily and clean up after transcription:

```python
import time
from contextlib import contextmanager
import boto3
from django.conf import settings

@contextmanager
def file_upload_url(filepath: str):
    """
    Upload file to S3, yield public URL, then delete.
    Usage:
        with file_upload_url(audio_path) as s3_url:
            transcript = modal.transcribe_audio(s3_url)
    """
    url, status = upload_s3(filepath)
    try:
        yield url if status == 200 else None
    finally:
        remove_s3(filepath)


def upload_s3(filepath: str) -> tuple[str, int]:
    """Upload file to S3 with public-read ACL."""
    time_seconds = int(time.time())
    filename = filepath.split("/")[-1]
    s3_key = f"{time_seconds}/{filename}"
    bucket_name = settings.AWS_FILE_HOSTING_BUCKET

    client = boto3.client("s3")
    with open(filepath, "rb") as f:
        response = client.put_object(
            Bucket=bucket_name,
            Key=s3_key,
            Body=f,
            ACL="public-read"
        )
        status = response.get("ResponseMetadata", {}).get("HTTPStatusCode")

    url = f"https://{bucket_name}.s3.amazonaws.com/{s3_key}"
    return url, status


def remove_s3(filepath: str):
    """Delete file from S3."""
    time_seconds = int(time.time())
    filename = filepath.split("/")[-1]
    s3_key = f"{time_seconds}/{filename}"
    bucket_name = settings.AWS_FILE_HOSTING_BUCKET

    client = boto3.client("s3")
    client.delete_object(Bucket=bucket_name, Key=s3_key)
```

## Calling Modal from Django

```python
from api.tools import modal
from api.tools.aws import file_upload_url

def get_youtube_transcript(video_id: str) -> Optional[str]:
    """Download YouTube audio and transcribe with Modal."""
    # Download audio locally (see 02-scraping-youtube.md)
    audio_filepath = download_youtube_audio(video_id)
    if not audio_filepath:
        return None

    # Upload to S3 and transcribe
    with file_upload_url(audio_filepath) as s3_audio_url:
        if not s3_audio_url:
            return None

        filename = f"{video_id}.wav"
        modal.download_audio.remote(s3_audio_url, filename)
        transcript_data = modal.transcribe_audio.remote(s3_audio_url, filename)

    # Parse transcript
    transcript = parse_transcript(transcript_data) if transcript_data else None

    # Clean up local file
    if os.path.exists(audio_filepath):
        os.remove(audio_filepath)

    return transcript
```

## Transcript Parsing

Convert Whisper output to timestamped text:

```python
import time

def parse_transcript(transcript_data: dict) -> str:
    """
    Convert Whisper output to timestamped text format.

    Input: {"chunks": [{"timestamp": (0.0, 5.5), "text": "Hello world"}, ...]}
    Output: "[00:00:00.000 --> 00:00:05.500] Hello world\n..."
    """
    transcript_lines = []
    for chunk in transcript_data["chunks"]:
        start_second, end_second = chunk["timestamp"]
        start_str = _timestamp(start_second)
        end_str = _timestamp(end_second)
        text = chunk["text"].strip()
        line = f"[{start_str} --> {end_str}] {text}"
        transcript_lines.append(line)

    return "\n".join(transcript_lines)


def _timestamp(seconds: float) -> str:
    """Convert seconds to HH:MM:SS.000 format."""
    formatted = time.strftime("%H:%M:%S", time.gmtime(seconds))
    return f"{formatted}.000"
```

## Deploying the Modal App

```bash
# Deploy to Modal
modal deploy functions.py

# Test locally
modal run functions.py --audio-url "https://example.com/audio.mp3"
```

## Cost Estimates

Using T4 GPU on Modal:
- ~$0.000463/second for T4
- 1-hour podcast ≈ 3-5 minutes transcription ≈ $0.08-0.14
- Whisper small.en is faster than large models

## Alternatives

If Modal doesn't suit your needs:
- **Replicate** - Similar serverless GPU, different pricing
- **RunPod** - Cheaper but more setup
- **OpenAI Whisper API** - Simplest, ~$0.006/minute
- **Self-hosted** - Cheapest at scale, most complex
