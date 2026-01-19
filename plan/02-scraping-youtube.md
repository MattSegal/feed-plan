# Scraping YouTube Channels

Fetch video metadata from YouTube channels using the YouTube Data API v3.

## Overview

YouTube scraping involves:
1. Parse channel URL to extract handle
2. Fetch channel metadata (including uploads playlist ID)
3. Fetch all videos from the uploads playlist
4. Download audio for transcription (covered in 05-transcription.md)

## Setup

**Required:**
- YouTube Data API v3 key from Google Cloud Console
- `google-api-python-client` library

```bash
pip install google-api-python-client
```

**Environment variable:**
```
YOUTUBE_API_KEY=your_api_key_here
```

## Data Classes

Define data classes for type safety:

```python
from dataclasses import dataclass
from datetime import datetime

@dataclass
class YouTubeVideo:
    channel_id: str
    video_id: str
    published_at: datetime
    title: str
    description: str
    thumbnail_url: str


@dataclass
class YouTubeChannel:
    channel_id: str
    uploads_playlist_id: str
    title: str
    description: str
    custom_url: str
    thumbnail_url: str
```

## API Client Setup

Create a cached API client:

```python
import googleapiclient.discovery
from functools import cache
from django.conf import settings

@cache
def get_youtube_client():
    return googleapiclient.discovery.build(
        "youtube", "v3",
        developerKey=settings.YOUTUBE_API_KEY
    )
```

## Extract Channel Handle from URL

Parse various YouTube channel URL formats:

```python
import re
from typing import Optional

YOUTUBE_CHANNEL_URL_REGEX = r"(http:\/\/|https:\/\/)?(www\.)?youtube.com/@?(?P<handle>\S+)"

def extract_channel_handle(channel_url: str) -> Optional[str]:
    """
    Extract handle from URLs like:
    - https://www.youtube.com/@channelname
    - https://youtube.com/channelname
    - youtube.com/@channelname
    """
    match = re.search(YOUTUBE_CHANNEL_URL_REGEX, channel_url)
    if match:
        return match.group("handle")
    return None
```

## Fetch Channel Metadata

Get channel info including the uploads playlist ID:

```python
from datetime import timezone

def get_youtube_channel_data(channel_url: str) -> Optional[YouTubeChannel]:
    """Fetch info for a YouTube channel by URL."""
    channel_handle = extract_channel_handle(channel_url)
    if not channel_handle:
        return None

    request = (
        get_youtube_client()
        .channels()
        .list(
            part="snippet,contentDetails",
            forHandle=channel_handle,
            maxResults=1
        )
    )
    response = request.execute()
    channel_items = response.get("items")
    if not channel_items:
        return None

    channel_data = channel_items[0]
    return YouTubeChannel(
        channel_id=channel_data["id"],
        uploads_playlist_id=channel_data["contentDetails"]["relatedPlaylists"]["uploads"],
        title=channel_data["snippet"]["title"],
        description=channel_data["snippet"]["description"],
        custom_url=f"https://www.youtube.com/{channel_data['snippet']['customUrl']}",
        thumbnail_url=channel_data["snippet"]["thumbnails"]["medium"]["url"],
    )
```

**Key insight:** Every YouTube channel has an "uploads" playlist containing all their videos. The `uploads_playlist_id` is retrieved from `contentDetails.relatedPlaylists.uploads`.

## Paginated API Responses

YouTube API uses pagination. Create a helper to iterate through all pages:

```python
from typing import Any
import logging

logger = logging.getLogger(__name__)

def paginated_response(name: str, func: Any, **kwargs):
    """
    Iterate through all pages of a YouTube API response.
    Yields individual items from each page.
    """
    page_token = ""
    while True:
        if not page_token:
            logger.info("Fetching first page for %s", name)
        else:
            logger.info("Fetching next page for %s", name)

        request = func(pageToken=page_token, **kwargs)
        response = request.execute()
        page_token = response.get("nextPageToken", "")

        for item in response["items"]:
            yield item

        if not page_token:
            break
```

## Fetch Videos from Playlist

Get all videos from a channel's uploads playlist:

```python
from datetime import datetime, timezone

def get_youtube_playlist_videos(playlist_id: str) -> list[YouTubeVideo]:
    """Fetch all videos in a YouTube playlist."""
    videos = []
    results = paginated_response(
        f"YouTube videos from playlist {playlist_id}",
        get_youtube_client().playlistItems().list,
        part="snippet,contentDetails,status",
        maxResults=25,  # Max allowed per request
        playlistId=playlist_id,
    )

    for video_item in results:
        # Skip private videos
        status = video_item["status"]["privacyStatus"]
        if status == "private":
            continue

        published_at = datetime.strptime(
            video_item["snippet"]["publishedAt"],
            "%Y-%m-%dT%H:%M:%SZ"
        ).replace(tzinfo=timezone.utc)

        video = YouTubeVideo(
            channel_id=video_item["snippet"]["channelId"],
            video_id=video_item["contentDetails"]["videoId"],
            published_at=published_at,
            title=video_item["snippet"]["title"],
            description=video_item["snippet"]["description"],
            thumbnail_url=video_item["snippet"]["thumbnails"]["medium"]["url"],
        )
        videos.append(video)

    return videos
```

## Download Audio for Transcription

Use `yt-dlp` to download audio from videos:

```python
import os
from typing import Optional

YOUTUBE_DOWNLOAD_DIR = "/tmp/youtube"

def download_youtube_audio(video_id: str, output_format: str = "wav") -> Optional[str]:
    """
    Download audio from a YouTube video.
    Returns the local filepath or None if download fails.
    """
    audio_filename = f"{video_id}.{output_format}"
    audio_path = os.path.join(YOUTUBE_DOWNLOAD_DIR, audio_filename)

    # Skip if already downloaded
    if os.path.exists(audio_path):
        return audio_path

    os.makedirs(YOUTUBE_DOWNLOAD_DIR, exist_ok=True)
    video_url = f"https://www.youtube.com/watch?v={video_id}"

    cmd = [
        "yt-dlp",
        "--audio-format", output_format,
        "--output", "%(id)s",
        "--extract-audio",
        video_url,
    ]

    # Run the command (implement run_process with subprocess)
    import subprocess
    result = subprocess.run(cmd, cwd=YOUTUBE_DOWNLOAD_DIR, capture_output=True)

    return audio_path if os.path.exists(audio_path) else None
```

**Required:** Install `yt-dlp`:
```bash
pip install yt-dlp
```

## Complete Sync Flow

Putting it all together to sync a YouTube channel:

```python
from api.models import Site, Link, SiteTypes

def sync_youtube_site_links(site: Site):
    """Sync all videos from a YouTube channel to the database."""

    # Get channel data if not already stored
    if not site.uploads_playlist_id:
        channel_data = get_youtube_channel_data(site.feed_url)
        if not channel_data:
            return
        site.channel_id = channel_data.channel_id
        site.uploads_playlist_id = channel_data.uploads_playlist_id
        site.save()

    # Fetch all videos from uploads playlist
    videos = get_youtube_playlist_videos(site.uploads_playlist_id)

    # Create Link objects for each video
    links_to_create = []
    for video in videos:
        link = Link(
            title=video.title,
            url=f"https://www.youtube.com/watch?v={video.video_id}",
            description=video.description,
            published=video.published_at,
            thumbnail_url=video.thumbnail_url,
            site=site,
            content_type=SiteTypes.YOUTUBE.value,
            video_id=video.video_id,
            channel_id=video.channel_id,
        )
        links_to_create.append(link)

    # Bulk create, ignoring duplicates (unique URL constraint)
    Link.objects.bulk_create(links_to_create, ignore_conflicts=True)
```

## API Quotas

YouTube Data API has daily quotas:
- Default: 10,000 units/day
- `playlistItems.list`: 1 unit per request (25 videos max)
- `channels.list`: 1 unit per request

For a channel with 500 videos, you'd use ~21 units (20 for videos + 1 for channel info).
