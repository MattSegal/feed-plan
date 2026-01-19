# Data Models

The core data models that power the content aggregation and thread generation system.

## Model Relationships

```
User
  │
  └─── M2M ──→ Site (following relationship)
                │
                ├─── 1:M ──→ Link (content items)
                │              │
                │              └─── 1:1 ──→ Thread (AI-generated tweets)
                │
                └─── 1:1 ──→ SitePersona (AI-generated voice profile)
```

## Enums

Define these enums to categorize content and track task states:

```python
from django.db import models

class SiteTypes(models.TextChoices):
    """Content source types"""
    YOUTUBE = "YOUTUBE", "YouTube"
    PODCAST = "PODCAST", "Podcast"
    WEBPAGE = "WEBPAGE", "Webpage"


class TaskState(models.TextChoices):
    """Background task state tracking"""
    UNSTARTED = "UNSTARTED", "Unstarted"
    IN_PROGRESS = "IN_PROGRESS", "In Progress"
    SUCCEEDED = "SUCCEEDED", "Succeeded"
    FAILED = "FAILED", "Failed"


class WebpageType(models.TextChoices):
    """Webpage scraping strategy"""
    SUBSTACK = "SUBSTACK", "Substack"
    WORDPRESS = "WORDPRESS", "WordPress"
    RSS = "RSS", "RSS"
```

## Site Model

Represents a content source (YouTube channel, podcast feed, or blog).

```python
from django.contrib.auth.models import User
from django.db import models

class Site(models.Model):
    """A site that hosts links"""

    # Timestamps
    created = models.DateTimeField(auto_now_add=True)
    modified = models.DateTimeField(auto_now=True)

    # Basic info
    title = models.CharField(max_length=1024)
    description = models.CharField(max_length=2048, default="", blank=True)
    content_type = models.CharField(max_length=32, choices=SiteTypes.choices)
    domain = models.CharField(max_length=256)
    feed_url = models.URLField(max_length=2048, unique=True)  # RSS URL or channel URL
    thumbnail_url = models.URLField(max_length=2048, default="", blank=True)
    display_url = models.URLField(max_length=2048)  # Human-readable URL

    # User following relationship
    users = models.ManyToManyField(User, related_name="sites")

    # YouTube-specific fields
    channel_id = models.CharField(max_length=64, default="", blank=True)
    uploads_playlist_id = models.CharField(max_length=64, default="", blank=True)

    # Webpage-specific fields
    webpage_type = models.CharField(
        max_length=32, choices=WebpageType.choices, default="", blank=True
    )
    webpage_is_paginated = models.BooleanField(null=True, blank=True)

    # Task state tracking
    sync_link_task_state = models.CharField(
        max_length=32, choices=TaskState.choices, default=TaskState.UNSTARTED.value
    )
    sync_link_task_last_ran = models.DateTimeField(null=True, blank=True)

    def get_last_published_dt(self):
        """Get the most recent link's publish date for incremental syncing"""
        links_qs = self.links.filter(published__isnull=False).order_by("-published")
        return links_qs.values_list("published", flat=True).first()
```

**Key points:**
- `content_type` discriminates between YouTube, Podcast, and Webpage sources
- `feed_url` stores the RSS URL or YouTube channel URL (unique constraint)
- `users` M2M relationship enables "following" sites
- Task state fields track background sync progress

## Link Model

Represents an individual piece of content (video, podcast episode, or article).

```python
class Link(models.Model):
    """A hyperlink to some web content"""

    # Timestamps
    created = models.DateTimeField(auto_now_add=True)
    modified = models.DateTimeField(auto_now=True)
    published = models.DateTimeField(null=True, blank=True)  # Content publish date

    # Basic info
    title = models.CharField(max_length=250)
    url = models.CharField(max_length=2048, unique=True)
    description = models.TextField(default="", blank=True)
    active = models.BooleanField(default=True)  # Soft delete flag
    thumbnail_url = models.URLField(max_length=2048, default="", blank=True)

    # Extracted content
    text = models.TextField(blank=True, default="")  # Full text content
    transcript = models.TextField(blank=True, default="")  # Audio/video transcript

    # Relationships
    user = models.ForeignKey(
        User, on_delete=models.CASCADE, related_name="links", blank=True, null=True
    )
    site = models.ForeignKey(
        Site, on_delete=models.CASCADE, related_name="links", blank=True, null=True
    )
    content_type = models.CharField(
        max_length=32, choices=SiteTypes.choices, blank=True, default=""
    )

    # YouTube-specific
    channel_id = models.CharField(max_length=64, default="", blank=True)
    video_id = models.CharField(max_length=64, default="", blank=True)

    # Podcast-specific
    audio_url = models.URLField(max_length=2048, default="", blank=True)

    # Task state tracking
    scrape_task_state = models.CharField(
        max_length=32, choices=TaskState.choices, default=TaskState.UNSTARTED.value
    )
    scrape_task_last_ran = models.DateTimeField(null=True, blank=True)

    def save(self, *args, **kwargs):
        # Ensure URL has scheme
        if not self.url.startswith(("http://", "https://")):
            self.url = f"http://{self.url}"
        super().save(*args, **kwargs)
```

**Key points:**
- `text` stores the extracted/cleaned content used for thread generation
- `transcript` stores raw transcription for audio/video content
- `video_id` and `audio_url` are content-type specific
- Task state tracks the scraping pipeline progress

## SitePersona Model

AI-generated persona capturing a site's writing voice and style.

```python
class SitePersona(models.Model):
    """AI-generated persona representing a site's voice/style for thread generation"""

    site = models.OneToOneField(Site, on_delete=models.CASCADE, related_name="persona")
    description = models.TextField()  # Generated persona description for prompts
    sample_links = models.ManyToManyField(Link)  # Links used to generate the persona
    created = models.DateTimeField(auto_now_add=True)
    modified = models.DateTimeField(auto_now=True)
```

**Key points:**
- OneToOne with Site - each site has exactly one persona
- `description` is the AI-generated text used in thread generation prompts
- `sample_links` tracks which content was analyzed to create the persona

## Thread Model

AI-generated Twitter-style thread for a link.

```python
class Thread(models.Model):
    """AI-generated Twitter-style thread summarizing a link"""

    link = models.OneToOneField(Link, on_delete=models.CASCADE, related_name="thread")
    tweets = models.JSONField()  # List of tweet strings: ["tweet 1", "tweet 2", ...]
    created = models.DateTimeField(auto_now_add=True)
    modified = models.DateTimeField(auto_now=True)

    # Task tracking
    generation_state = models.CharField(
        max_length=20, choices=TaskState.choices, default=TaskState.UNSTARTED
    )
    generation_last_ran = models.DateTimeField(null=True, blank=True)
```

**Key points:**
- OneToOne with Link - each link has exactly one thread
- `tweets` is a JSONField containing a list of strings
- Task state tracks generation progress

## Task State Pattern

The task state pattern is used throughout to track background job progress:

```python
# When starting a task
Link.objects.filter(pk=link_pk).update(
    scrape_task_state=TaskState.IN_PROGRESS.value,
    scrape_task_last_ran=timezone.now()
)

# On success
Link.objects.filter(pk=link_pk).update(
    scrape_task_state=TaskState.SUCCEEDED.value
)

# On failure
Link.objects.filter(pk=link_pk).update(
    scrape_task_state=TaskState.FAILED.value
)
```

This pattern enables:
- Observability into async processing
- Idempotency (skip already-processed items)
- Retry logic for failed items
- Debugging failed tasks

## Database Setup

Requires PostgreSQL. Example Docker Compose service:

```yaml
services:
  database:
    image: postgres:15
    environment:
      POSTGRES_DB: feed
      POSTGRES_USER: feed
      POSTGRES_PASSWORD: feed
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```
