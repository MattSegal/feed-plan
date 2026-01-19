# Content Aggregation System - Build Guide

A blueprint for building a content aggregation platform that transforms YouTube channels, podcasts, and blogs into a unified feed of AI-generated Twitter-style threads.

## What This Is

This repository contains documentation and code snippets for building a system that:

- **Aggregates content** from YouTube, podcasts (RSS), and blogs (Substack, WordPress, RSS)
- **Transcribes audio/video** using Whisper on Modal's serverless GPU infrastructure
- **Generates personas** using Claude Opus to capture each source's writing voice
- **Creates threads** using Claude Sonnet to produce Twitter-style summaries
- **Displays everything** in a paginated feed via a REST API

## Documentation

Read these in order to understand and build the system:

- [00 - Overview](plan/00-overview.md) — System architecture, data flow, and tech stack
- [01 - Data Models](plan/01-data-models.md) — Core database models (Site, Link, SitePersona, Thread)
- [02 - Scraping YouTube](plan/02-scraping-youtube.md) — YouTube Data API integration
- [03 - Scraping Podcasts](plan/03-scraping-podcasts.md) — RSS feed parsing with feedparser
- [04 - Scraping Webpages](plan/04-scraping-webpages.md) — Substack, WordPress, and generic RSS
- [05 - Transcription](plan/05-transcription.md) — Modal + Whisper audio transcription pipeline
- [06 - AI Personas](plan/06-ai-personas.md) — Claude Opus persona generation
- [07 - AI Threads](plan/07-ai-threads.md) — Claude Sonnet thread generation
- [08 - Background Tasks](plan/08-background-tasks.md) — Django-Q task orchestration
- [09 - API Patterns](plan/09-api-patterns.md) — REST API design with Django REST Framework

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Django, Django REST Framework, Django-Q |
| Database | PostgreSQL |
| Transcription | Modal (serverless GPU) + OpenAI Whisper |
| AI Generation | Anthropic Claude (Opus for personas, Sonnet for threads) |
| Frontend | React (not covered in this guide) |

## Getting Started

1. Read the [Overview](plan/00-overview.md) to understand the architecture
2. Set up your [Data Models](plan/01-data-models.md)
3. Implement scrapers for your desired content sources (docs 02-04)
4. Set up [Transcription](plan/05-transcription.md) if handling audio/video
5. Implement [Persona](plan/06-ai-personas.md) and [Thread](plan/07-ai-threads.md) generation
6. Wire it together with [Background Tasks](plan/08-background-tasks.md)
7. Expose via [REST API](plan/09-api-patterns.md)

## Required API Keys

- `YOUTUBE_API_KEY` — YouTube Data API v3
- `ANTHROPIC_API_KEY` — Claude API for persona and thread generation
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` — S3 for temporary audio storage
- Modal account — For serverless Whisper transcription
