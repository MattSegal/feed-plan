# AI Thread Generation with Claude

Generate Twitter-style threads from content using the site's persona for authentic voice.

## Overview

A **thread** is a series of 3-6 tweets that summarize a piece of content in the voice of the original author. Threads are generated:
1. Automatically after a link is scraped (if site has a persona)
2. Using Claude Sonnet for speed and cost efficiency
3. With the site's persona injected into the prompt

## Setup

```bash
pip install anthropic
```

**Environment variable:**
```
ANTHROPIC_API_KEY=your_api_key_here
```

## When to Generate Threads

Generate a thread when:
- Link has been successfully scraped (has text content)
- Site has a persona
- Link doesn't already have a thread
- Link was published recently (within 14 days, optional)

```python
from datetime import timedelta
from django.utils import timezone
from api.models import Link, TaskState

RECENT_DAYS = 14

def link_ready_for_thread(link: Link) -> bool:
    """Check if a link should have a thread generated."""
    # Must have text content
    if not link.text:
        return False

    # Site must have a persona
    if not link.site or not hasattr(link.site, 'persona'):
        return False

    # Must not already have a thread
    if hasattr(link, 'thread'):
        return False

    # Optional: only generate for recent content
    if link.published:
        cutoff = timezone.now() - timedelta(days=RECENT_DAYS)
        if link.published < cutoff:
            return False

    return True
```

## Anthropic Client Setup

```python
from functools import cache
import anthropic
from django.conf import settings

SONNET_MODEL = "claude-sonnet-4-5-20250929"  # Fast and cost-effective

@cache
def get_anthropic_client() -> anthropic.Anthropic:
    return anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)
```

## Generate Thread

```python
import json
import logging
from api.models import Link

logger = logging.getLogger(__name__)

MAX_CONTENT_CHARS = 10000  # Leave room for prompt

def generate_thread(link: Link, persona_description: str) -> list[str]:
    """Use Claude Sonnet to generate a thread from link content."""
    site_title = link.site.title if link.site else "Anonymous"
    link_text = link.text or link.description or ""

    # Truncate very long content
    if len(link_text) > MAX_CONTENT_CHARS:
        link_text = link_text[:MAX_CONTENT_CHARS] + "..."

    prompt = f"""You are {site_title}, sharing ideas on Twitter.

YOUR PERSONA:
{persona_description}

SOURCE MATERIAL:
{link_text}

---

Write a Twitter thread (3-6 tweets) sharing the key ideas from this material.

Important:
- Don't reference or promote a blog post. The thread IS the content - share the ideas directly as if you're just thinking out loud on Twitter.
- Don't use label prefixes like "the real insight:" or "interesting pattern:" or "the deeper issue:" - just say the thing.
- No emojis, no hashtags.
- Keep each tweet under 280 characters.

Format as a JSON array: ["tweet 1", "tweet 2", ...]"""

    logger.info("Generating thread for link %s", link.pk)

    client = get_anthropic_client()
    message = client.messages.create(
        model=SONNET_MODEL,
        max_tokens=2048,
        messages=[{"role": "user", "content": prompt}],
    )

    response_text = message.content[0].text

    # Parse JSON response
    tweets = parse_thread_response(response_text, link.pk)

    logger.info("Generated thread for link %s (%s tweets)", link.pk, len(tweets))
    return tweets


def parse_thread_response(response_text: str, link_pk: int) -> list[str]:
    """Extract tweets from Claude's response."""
    try:
        # Try to extract JSON array from response
        # Sometimes the model includes extra text around the JSON
        start_idx = response_text.find("[")
        end_idx = response_text.rfind("]") + 1

        if start_idx != -1 and end_idx > start_idx:
            json_str = response_text[start_idx:end_idx]
            tweets = json.loads(json_str)
            return tweets
        else:
            raise ValueError("No JSON array found in response")

    except (json.JSONDecodeError, ValueError) as e:
        logger.warning(
            "Failed to parse thread JSON for link %s: %s. Response: %s",
            link_pk, e, response_text[:500]
        )
        # Fallback: split response into tweets by newlines
        tweets = [line.strip() for line in response_text.split("\n") if line.strip()]
        tweets = tweets[:8]  # Cap at 8 tweets
        return tweets
```

## Store Thread

```python
from api.models import Thread, TaskState
from django.utils import timezone

def create_thread_for_link(link: Link) -> Thread:
    """Generate and store a thread for a link."""
    if not link.site or not hasattr(link.site, 'persona'):
        raise ValueError(f"Site for link {link.pk} has no persona")

    persona_description = link.site.persona.description
    tweets = generate_thread(link, persona_description)

    thread = Thread.objects.create(
        link=link,
        tweets=tweets,
        generation_state=TaskState.SUCCEEDED,
        generation_last_ran=timezone.now(),
    )

    return thread
```

## Background Task Integration

Generate threads automatically after scraping:

```python
from django_q.tasks import async_task
from api.models import Link, TaskState
from django.utils import timezone

def generate_thread_task(link_pk: int):
    """Background task to generate a thread for a link."""
    link = Link.objects.select_related('site', 'site__persona').get(pk=link_pk)

    # Update task state
    Thread.objects.filter(link=link).update(
        generation_state=TaskState.IN_PROGRESS,
        generation_last_ran=timezone.now()
    )

    try:
        thread = create_thread_for_link(link)
    except Exception as e:
        Thread.objects.filter(link=link).update(
            generation_state=TaskState.FAILED
        )
        raise


# Called at the end of scrape_new_link()
def maybe_queue_thread_generation(link: Link):
    """Queue thread generation if link is ready."""
    if link_ready_for_thread(link):
        async_task("api.tasks.generate_thread_task", link.pk)
```

## Example Thread Output

For a blog post about remote work, the generated thread might be:

```json
[
  "Been thinking about why remote work feels different now than it did in 2020. It's not just that we got better at Zoom.",
  "The real shift: we stopped trying to replicate the office online. Nobody schedules 'virtual water cooler chats' anymore. We finally accepted that async communication is the natural state.",
  "What's interesting is how this changed documentation culture. When you can't tap someone on the shoulder, you write things down. Institutional knowledge actually survives now.",
  "The teams struggling most are the ones still fighting this. Mandatory cameras on, 9-5 online presence, daily standups that could be a Slack message.",
  "Remote work works when you embrace what makes it different, not when you try to preserve what made offices work."
]
```

## Prompt Engineering Tips

The prompt is carefully designed:

1. **"You are {site_title}"** - Establishes identity
2. **"sharing ideas on Twitter"** - Sets the format expectation
3. **Persona injection** - Provides voice/style guidance
4. **"Don't reference a blog post"** - Prevents meta-commentary
5. **"No label prefixes"** - Avoids robotic phrasing
6. **"No emojis, no hashtags"** - Clean, professional style
7. **"JSON array"** - Structured output for parsing

## Cost Considerations

- Claude Sonnet: ~$3/M input tokens, $15/M output tokens
- Per thread:
  - Input: ~2500 tokens (persona + content) ≈ $0.0075
  - Output: ~200 tokens ≈ $0.003
  - Total: ~$0.01 per thread

At scale (1000 threads/month): ~$10/month

## Handling Failures

```python
def retry_failed_threads():
    """Retry thread generation for failed links."""
    from api.models import Thread, TaskState

    failed_threads = Thread.objects.filter(generation_state=TaskState.FAILED)

    for thread in failed_threads:
        link = thread.link
        thread.delete()  # Remove failed thread

        if link_ready_for_thread(link):
            async_task("api.tasks.generate_thread_task", link.pk)
```

## Quality Control

Consider adding validation:

```python
def validate_thread(tweets: list[str]) -> bool:
    """Check if generated thread meets quality standards."""
    if not tweets:
        return False

    if len(tweets) < 2:
        return False  # Too short

    if len(tweets) > 10:
        return False  # Too long

    # Check tweet lengths
    for tweet in tweets:
        if len(tweet) > 300:  # Some buffer over 280
            return False

    return True
```
