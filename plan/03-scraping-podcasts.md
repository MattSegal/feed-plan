# Scraping Podcasts

Fetch podcast episode metadata from RSS feeds.

## Overview

Podcast scraping involves:
1. Parse RSS feed URL
2. Extract episode metadata (title, description, audio URL)
3. Download audio for transcription (covered in 05-transcription.md)

## Setup

**Required:**
- `feedparser` library for RSS parsing
- `requests` for audio download

```bash
pip install feedparser requests
```

## Data Classes

```python
from dataclasses import dataclass
from datetime import datetime

@dataclass
class PodcastLink:
    title: str
    description: str
    url: str  # Episode page URL
    audio_url: str  # Direct audio file URL
    thumbnail_url: str
    published: datetime


@dataclass
class PodcastSite:
    title: str
    description: str
    domain: str
    feed_url: str
    thumbnail_url: str
    display_url: str
    links: list[PodcastLink]
```

## Fetch Podcast Feed

Parse an RSS feed and extract all episodes:

```python
import feedparser
from datetime import datetime
from typing import Optional
from urllib.parse import urlparse
import logging

logger = logging.getLogger(__name__)

def fetch_podcast_site(podcast_rss_url: str) -> Optional[PodcastSite]:
    """
    Fetch and parse a podcast RSS feed.
    Returns PodcastSite with all episodes or None if feed is invalid.
    """
    logger.info("Fetching RSS feed for podcast %s", podcast_rss_url)

    # Parse the RSS feed
    feed_doc = feedparser.parse(podcast_rss_url)

    # Check if feed is valid
    if not feed_doc or not feed_doc.get("feed"):
        logger.info("No RSS feed found for podcast at %s", podcast_rss_url)
        return None

    # Extract site metadata
    feed = feed_doc["feed"]
    podcast_site = PodcastSite(
        title=feed.get("title", ""),
        description=feed.get("description", ""),
        domain=urlparse(feed.get("link", "")).netloc,
        feed_url=podcast_rss_url,
        thumbnail_url=feed.get("image", {}).get("href", ""),
        display_url=feed.get("link", ""),
        links=[],
    )

    # Extract episodes
    for entry in feed_doc.entries:
        # Parse publish date
        published = None
        if entry.get("published_parsed"):
            published = datetime(*entry.published_parsed[:6])

        # Get audio URL from enclosures
        audio_url = ""
        if entry.get("enclosures"):
            audio_url = entry.enclosures[0].href

        # Clean description HTML to text
        description = ""
        if entry.get("description"):
            description = html_to_text(entry.description)

        podcast_link = PodcastLink(
            title=entry.get("title", ""),
            description=description,
            url=entry.get("link", ""),
            audio_url=audio_url,
            thumbnail_url=entry.get("image", {}).get("href", ""),
            published=published,
        )
        podcast_site.links.append(podcast_link)

    return podcast_site
```

## HTML to Text Helper

Convert HTML descriptions to plain text:

```python
from bs4 import BeautifulSoup

def html_to_text(html: str) -> str:
    """Strip HTML tags from text."""
    if not html:
        return ""
    soup = BeautifulSoup(html, "html.parser")
    return soup.get_text(separator=" ", strip=True)
```

## Download Audio

Download podcast audio files for transcription:

```python
import os
import requests
from typing import Optional
from urllib.parse import urlparse

PODCAST_DOWNLOAD_DIR = "/tmp/podcast"

def download_podcast_audio(audio_url: str) -> Optional[str]:
    """
    Download podcast audio to local filesystem.
    Returns the local filepath or None if download fails.
    """
    logger.info("Downloading podcast audio from %s", audio_url)
    os.makedirs(PODCAST_DOWNLOAD_DIR, exist_ok=True)

    # Extract filename from URL
    parsed_url = urlparse(audio_url)
    filename = parsed_url.path.split("/")[-1]
    if not filename:
        filename = "podcast_audio.mp3"

    audio_path = os.path.join(PODCAST_DOWNLOAD_DIR, filename)

    try:
        response = requests.get(audio_url, allow_redirects=True, timeout=300)
        response.raise_for_status()
        with open(audio_path, "wb") as f:
            f.write(response.content)
        logger.info("Downloaded podcast audio to %s", audio_path)
        return audio_path
    except requests.RequestException as e:
        logger.error("Failed to download podcast audio: %s", e)
        return None
```

## Example RSS Feed Sources

Podcasts typically have RSS feeds at predictable URLs:

```
# Substack
https://api.substack.com/feed/podcast/69345.rss

# Libsyn
https://cowenconvos.libsyn.com/rss

# Transistor
https://feeds.transistor.fm/programming-throwdown

# Audioboom
https://audioboom.com/channels/4278829.rss

# NPR
https://feeds.npr.org/510289/podcast.xml
```

## Complete Sync Flow

```python
from api.models import Site, Link, SiteTypes

def sync_podcast_site_links(site: Site):
    """Sync all episodes from a podcast RSS feed."""

    podcast_data = fetch_podcast_site(site.feed_url)
    if not podcast_data:
        return

    # Create Link objects for each episode
    links_to_create = []
    for episode in podcast_data.links:
        link = Link(
            title=episode.title,
            url=episode.url,
            description=episode.description,
            published=episode.published,
            thumbnail_url=episode.thumbnail_url,
            site=site,
            content_type=SiteTypes.PODCAST.value,
            audio_url=episode.audio_url,
        )
        links_to_create.append(link)

    # Bulk create, ignoring duplicates
    Link.objects.bulk_create(links_to_create, ignore_conflicts=True)
```

## RSS Feed Structure

Standard RSS 2.0 feed structure with podcast extensions:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>Podcast Title</title>
    <description>Podcast description</description>
    <link>https://podcast-website.com</link>
    <image>
      <url>https://example.com/cover.jpg</url>
    </image>

    <item>
      <title>Episode Title</title>
      <description><![CDATA[<p>Episode description HTML</p>]]></description>
      <link>https://podcast-website.com/episode-1</link>
      <pubDate>Mon, 01 Jan 2024 00:00:00 GMT</pubDate>
      <enclosure url="https://cdn.example.com/audio.mp3"
                 length="12345678"
                 type="audio/mpeg"/>
      <itunes:image href="https://example.com/episode-cover.jpg"/>
    </item>

    <!-- More items... -->
  </channel>
</rss>
```

**Key fields:**
- `enclosure.url` - Direct link to audio file
- `pubDate` - Episode publish date
- `itunes:image` - Episode-specific thumbnail
