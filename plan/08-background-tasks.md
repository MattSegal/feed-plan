# Background Task Orchestration with Django-Q

Orchestrate content scraping, transcription, and thread generation using Django-Q background workers.

## Overview

The task pipeline:
```
sync_all_site_links_task()  (scheduled periodically)
    ↓
sync_site_links_task(site_pk)  (per site)
    ↓
scrape_new_link_task(link_pk)  (per link)
    ↓
generate_thread_task(link_pk)  (per link, if site has persona)
```

## Setup

```bash
pip install django-q
```

**Django settings:**
```python
# settings.py
INSTALLED_APPS = [
    # ...
    'django_q',
]

Q_CLUSTER = {
    'name': 'feed',
    'workers': 8,
    'timeout': 600,  # 10 minutes
    'retry': 1200,   # 20 minutes
    'queue_limit': 50,
    'bulk': 10,
    'orm': 'default',  # Use database as broker
}
```

**Run workers:**
```bash
python manage.py qcluster
```

## Task State Pattern

Track task progress with state fields on models:

```python
from django.db import models

class TaskState(models.TextChoices):
    UNSTARTED = "UNSTARTED", "Unstarted"
    IN_PROGRESS = "IN_PROGRESS", "In Progress"
    SUCCEEDED = "SUCCEEDED", "Succeeded"
    FAILED = "FAILED", "Failed"

class Site(models.Model):
    sync_link_task_state = models.CharField(
        max_length=32,
        choices=TaskState.choices,
        default=TaskState.UNSTARTED.value
    )
    sync_link_task_last_ran = models.DateTimeField(null=True, blank=True)

class Link(models.Model):
    scrape_task_state = models.CharField(
        max_length=32,
        choices=TaskState.choices,
        default=TaskState.UNSTARTED.value
    )
    scrape_task_last_ran = models.DateTimeField(null=True, blank=True)
```

## Task Wrapper Pattern

Wrap task logic with state tracking:

```python
from django.utils import timezone
from django_q.tasks import async_task

def scrape_new_link_task(link_pk: int):
    """Background task to scrape a link."""
    logger.info("Running scrape task for Link[%s]", link_pk)

    # Update state to IN_PROGRESS
    Link.objects.filter(pk=link_pk).update(
        scrape_task_last_ran=timezone.now()
    )

    try:
        # Do the actual work
        scrape_new_link(link_pk)
    except Exception:
        # Mark as FAILED on error
        Link.objects.filter(pk=link_pk).update(
            scrape_task_state=TaskState.FAILED.value
        )
        logger.info("Failed scrape task for Link[%s]", link_pk)
        raise

    # Mark as SUCCEEDED
    Link.objects.filter(pk=link_pk).update(
        scrape_task_state=TaskState.SUCCEEDED.value
    )
    logger.info("Completed scrape task for Link[%s]", link_pk)
```

## Top-Level: Sync All Sites

Scheduled task that syncs all sites:

```python
from api.models import Site

def sync_all_site_links_task():
    """Sync all sites - run periodically via scheduler."""
    logger.info("Running sync task for all sites")

    site_pks = Site.objects.values_list("pk", flat=True)
    for site_pk in site_pks:
        try:
            sync_site_links_task(site_pk, is_update=True)
        except Exception:
            # Continue with other sites even if one fails
            continue

    logger.info("Finished sync task for all sites")
```

## Site-Level: Sync Site Links

Dispatches based on content type:

```python
from api.models import Site, SiteTypes

def sync_site_links_task(site_pk: int, is_update: bool = False):
    """Sync links for a single site."""
    logger.info("Running link sync task for Site[%s]", site_pk)

    Site.objects.filter(pk=site_pk).update(
        sync_link_task_last_ran=timezone.now()
    )

    try:
        sync_site_links(site_pk, is_update)
    except Exception:
        Site.objects.filter(pk=site_pk).update(
            sync_link_task_state=TaskState.FAILED.value
        )
        raise

    Site.objects.filter(pk=site_pk).update(
        sync_link_task_state=TaskState.SUCCEEDED.value
    )


def sync_site_links(site_pk: int, is_update: bool = False):
    """Dispatch to content-type-specific sync functions."""
    site = Site.objects.get(pk=site_pk)

    if site.content_type == SiteTypes.WEBPAGE.value:
        sync_website_site_links(site, is_update)
    elif site.content_type == SiteTypes.YOUTUBE.value:
        sync_youtube_site_links(site, is_update)
    elif site.content_type == SiteTypes.PODCAST.value:
        sync_podcast_site_links(site, is_update)
    else:
        raise ValueError(f"Unknown content type: {site.content_type}")
```

## Content-Type Sync Functions

### YouTube Sync

```python
from api.tools.youtube import get_youtube_playlist_videos

def sync_youtube_site_links(site: Site, is_update: bool):
    """Sync all videos from a YouTube channel."""
    if not site.uploads_playlist_id:
        raise ValueError(f"Playlist ID required for Site[{site.pk}]")

    # Fetch videos from YouTube API
    videos = get_youtube_playlist_videos(site.uploads_playlist_id)

    # Create Link objects
    links = [
        Link(
            title=video.title,
            description=video.description,
            site=site,
            content_type=SiteTypes.YOUTUBE,
            channel_id=video.channel_id,
            video_id=video.video_id,
            url=f"https://www.youtube.com/watch?v={video.video_id}",
            thumbnail_url=video.thumbnail_url,
            published=video.published_at,
        )
        for video in videos
    ]

    # Bulk create, ignoring duplicates
    Link.objects.bulk_create(links, ignore_conflicts=True)

    # Queue scraping for links that need it
    links_to_scrape = Link.objects.filter(site=site).needs_scraping()
    for link in links_to_scrape:
        Link.objects.filter(pk=link.pk).update(
            scrape_task_state=TaskState.IN_PROGRESS.value
        )
        async_task(scrape_new_link_task, link.pk)
```

### Podcast Sync

```python
from api.tools.podcast import fetch_podcast_site

def sync_podcast_site_links(site: Site, is_update: bool):
    """Sync all episodes from a podcast RSS feed."""
    site_data = fetch_podcast_site(site.feed_url)

    links = [
        Link(
            title=episode.title,
            url=episode.url,
            description=episode.description,
            site=site,
            content_type=SiteTypes.PODCAST.value,
            published=episode.published,
            thumbnail_url=episode.thumbnail_url,
            audio_url=episode.audio_url,
        )
        for episode in site_data.links
    ]

    Link.objects.bulk_create(links, ignore_conflicts=True)

    # Queue scraping
    links_to_scrape = Link.objects.filter(site=site).needs_scraping()
    for link in links_to_scrape:
        Link.objects.filter(pk=link.pk).update(
            scrape_task_state=TaskState.IN_PROGRESS.value
        )
        async_task(scrape_new_link_task, link.pk)
```

### Webpage Sync

```python
from api.tools.webpage import get_webpage_links

def sync_website_site_links(site: Site, is_update: bool):
    """Sync all articles from a blog/website."""
    last_published = site.get_last_published_dt() if is_update else None
    webpage_links = get_webpage_links(site, last_published)

    links = [
        Link(
            title=webpage_link.title,
            url=webpage_link.url,
            description=webpage_link.description,
            site=site,
            content_type=SiteTypes.WEBPAGE,
            published=webpage_link.published,
            thumbnail_url=webpage_link.thumbnail_url,
            text=webpage_link.text,  # Some scrapers provide text upfront
        )
        for webpage_link in webpage_links
    ]

    Link.objects.bulk_create(links, ignore_conflicts=True)

    # Queue scraping for links that need additional processing
    links_to_scrape = Link.objects.filter(site=site).needs_scraping()
    for link in links_to_scrape:
        Link.objects.filter(pk=link.pk).update(
            scrape_task_state=TaskState.IN_PROGRESS.value
        )
        async_task(scrape_new_link_task, link.pk)
```

## Link-Level: Scrape New Link

Process a single link - transcribe, extract text, generate thread:

```python
from api.models import Link, SiteTypes, TaskState
from api.tools.transcript import clean_transcript
from api.tools.youtube import get_youtube_transcript
from api.tools.podcast import get_podcast_transcript
from api.tools.webpage import fetch_rss_post_text

def scrape_new_link(link_pk: int):
    """Process a link: transcribe audio, extract text, queue thread generation."""
    link = Link.objects.select_related("site").get(pk=link_pk)

    # Accumulate all field updates to minimize DB queries
    updates = {}

    is_youtube = link.content_type == SiteTypes.YOUTUBE.value
    is_podcast = link.content_type == SiteTypes.PODCAST.value
    is_webpage = link.content_type == SiteTypes.WEBPAGE.value

    # Step 1: Transcribe audio/video if needed
    if is_youtube and not link.transcript:
        transcript = get_youtube_transcript(link.video_id)
        if transcript:
            link.transcript = transcript
            updates['transcript'] = transcript

    if is_podcast and not link.transcript:
        transcript = get_podcast_transcript(link.audio_url)
        if transcript:
            link.transcript = transcript
            updates['transcript'] = transcript

    # Step 2: Clean transcript to text
    if (is_youtube or is_podcast) and link.transcript and not link.text:
        text = clean_transcript(link.transcript)
        link.text = text
        updates['text'] = text

    # Step 3: Fetch webpage text if needed
    if is_webpage and not link.text:
        text = fetch_rss_post_text(link.url)
        if text:
            link.text = text
            updates['text'] = text

    # Step 4: Apply all updates in single query
    if updates:
        Link.objects.filter(pk=link_pk).update(**updates)
        logger.info(f"Updated Link[{link_pk}] with fields: {list(updates.keys())}")

    # Step 5: Queue thread generation if site has persona
    if link.text and hasattr(link.site, "persona"):
        async_task(generate_thread_task, link_pk)
        logger.info(f"Queued thread generation for Link[{link_pk}]")
```

## Thread Generation Task

```python
from datetime import timedelta
from api.models import Link, Thread, TaskState
from api.tools.llm.anthropic import generate_thread

def generate_thread_task(link_pk: int):
    """Generate a Twitter-style thread for a link."""
    link = Link.objects.select_related("site").get(pk=link_pk)

    # Skip if no persona
    if not hasattr(link.site, "persona"):
        logger.warning("No persona for site %s, skipping", link.site.pk)
        return

    # Skip old content (optional - only recent 14 days)
    cutoff = timezone.now() - timedelta(days=14)
    if link.published and link.published < cutoff:
        logger.info("Link %s is too old, skipping", link_pk)
        return

    # Skip if thread already exists
    if Thread.objects.filter(link=link).exists():
        logger.info("Thread already exists for Link[%s]", link_pk)
        return

    # Skip if no text
    if not link.text:
        logger.info("Link %s has no text, skipping", link_pk)
        return

    # Generate thread
    try:
        tweets = generate_thread(link, link.site.persona.description)
    except Exception as e:
        logger.error("Failed to generate thread for Link[%s]: %s", link_pk, e)
        Thread.objects.create(
            link=link,
            tweets=[],
            generation_state=TaskState.FAILED,
            generation_last_ran=timezone.now(),
        )
        return

    Thread.objects.create(
        link=link,
        tweets=tweets,
        generation_state=TaskState.SUCCEEDED,
        generation_last_ran=timezone.now(),
    )
    logger.info("Generated thread for Link[%s] (%s tweets)", link_pk, len(tweets))
```

## Scheduling Periodic Sync

Use Django-Q schedules or cron:

**Django-Q Schedule (via Django admin or code):**
```python
from django_q.models import Schedule

Schedule.objects.create(
    func='api.tasks.sync_all_site_links_task',
    schedule_type=Schedule.DAILY,
    repeats=-1,  # Run forever
)
```

**Or via management command with cron:**
```bash
# Crontab entry - run daily at 3am
0 3 * * * cd /app && python manage.py shell -c "from api.tasks import sync_all_site_links_task; sync_all_site_links_task()"
```

## Triggering Sync on Site Creation

Use Django signals to auto-sync when a site is added:

```python
from django.db.models.signals import post_save
from django.dispatch import receiver
from api.models import Site

@receiver(post_save, sender=Site)
def sync_site_on_create(sender, instance, created, **kwargs):
    if created:
        async_task(sync_site_links_task, instance.pk)
```

## Monitoring and Debugging

**View task status in Django admin:**
Django-Q provides admin views for tasks, schedules, and failures.

**Query failed tasks:**
```python
from django_q.models import Failure

recent_failures = Failure.objects.order_by('-started')[:20]
for failure in recent_failures:
    print(f"{failure.func}: {failure.result}")
```

**Retry failed links:**
```python
from api.models import Link, TaskState

failed_links = Link.objects.filter(scrape_task_state=TaskState.FAILED)
for link in failed_links:
    link.scrape_task_state = TaskState.UNSTARTED
    link.save()
    async_task(scrape_new_link_task, link.pk)
```
