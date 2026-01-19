# Content Aggregation System - Overview

A platform that transforms diverse content sources (YouTube channels, podcasts, blogs) into a unified feed of AI-generated Twitter-style threads.

## What It Does

1. **Aggregate content** - Add YouTube channels, podcasts, or blogs as data sources
2. **Scrape periodically** - Background workers fetch new content from each source
3. **Extract text** - Transcribe audio/video, extract article text
4. **Generate personas** - AI analyzes each source's writing style
5. **Create threads** - AI generates Twitter-style threads for each piece of content
6. **Display in feed** - Web UI shows threads in a scrollable feed

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    React Frontend (Port 3000)                │
│                  RTK Query Auto-Generated API                │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP /api/*
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Django REST Framework (Port 8000)               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  API Views   │  │  Models ORM  │  │  Task Queue  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────┬───────────────────┬──────────────────────┬─────────┘
         │                   │                      │
         │                   ▼                      ▼
         │     ┌──────────────────────┐   ┌─────────────────┐
         │     │     PostgreSQL       │   │   Django-Q      │
         │     │                      │   │   Workers       │
         │     └──────────────────────┘   └─────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│              External Services                               │
│  • Anthropic Claude (persona + thread generation)            │
│  • Modal (Whisper transcription on GPU)                      │
│  • YouTube Data API v3                                       │
│  • AWS S3 (temporary audio storage)                          │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

```
User adds Site (YouTube channel / Podcast RSS / Blog URL)
  ↓
sync_site_links_task (background worker)
  ↓
Fetch content from source:
  - YouTube: Playlist API → video metadata
  - Podcast: RSS feed → episode metadata
  - Webpage: Substack API / WordPress API / RSS scraping
  ↓
Bulk create Link objects in database
  ↓
For each Link → scrape_new_link_task:
  - Transcribe audio/video (Modal + Whisper)
  - Extract text (trafilatura for webpages)
  ↓
Check if Site has enough content for persona generation
  - If yes → generate_persona_task (Claude Opus analyzes writing style)
  ↓
For each Link with text → generate_thread_task:
  - Claude Sonnet generates 3-6 tweets using site's persona
  ↓
Thread available in feed UI
```

## Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, TypeScript, Vite, RTK Query |
| Backend | Django 4.2, Django REST Framework |
| Database | PostgreSQL 15 |
| Task Queue | Django-Q (database-backed) |
| Transcription | Modal FaaS + OpenAI Whisper |
| AI Generation | Anthropic Claude (Opus for personas, Sonnet for threads) |
| Deployment | Docker Compose |

## Reading Order

Read these docs in order to understand and build the system:

1. **01-data-models.md** - Core database models and relationships
2. **02-scraping-youtube.md** - YouTube Data API integration
3. **03-scraping-podcasts.md** - Podcast RSS feed parsing
4. **04-scraping-webpages.md** - Substack, WordPress, and RSS scraping
5. **05-transcription.md** - Audio transcription with Modal + Whisper
6. **06-ai-personas.md** - Writing style analysis with Claude Opus
7. **07-ai-threads.md** - Thread generation with Claude Sonnet
8. **08-background-tasks.md** - Task orchestration with Django-Q
9. **09-api-patterns.md** - REST API design for the frontend

## Key Libraries

**Backend:**
```
django, djangorestframework
django-q (background tasks)
feedparser (RSS parsing)
trafilatura, beautifulsoup4 (text extraction)
yt-dlp (YouTube audio download)
google-api-python-client (YouTube API)
anthropic (Claude API)
modal (serverless transcription)
boto3 (AWS S3)
```

**Frontend:**
```
react, react-router
@reduxjs/toolkit, @rtk-query/codegen-openapi
styled-components
vite
```
