# AI Persona Generation with Claude

Generate AI personas that capture each content source's writing voice and style, enabling authentic thread generation.

## Overview

A **persona** is a text description of a site's writing style, voice, and perspective. It's used as context when generating threads to make them sound authentic to the source.

The flow:
1. Wait until a site has enough scraped content (5+ links with text)
2. Sample diverse links across time periods
3. Send samples to Claude Opus for analysis
4. Store the generated persona description
5. Use persona in all future thread generation for that site

## Setup

```bash
pip install anthropic
```

**Environment variable:**
```
ANTHROPIC_API_KEY=your_api_key_here
```

## When to Generate Personas

Generate a persona when a site meets these criteria:
- Has at least 5 successfully scraped links
- Links have substantial text content (500+ characters each)
- Site doesn't already have a persona

```python
MIN_SCRAPED_LINKS = 5
MIN_TEXT_LENGTH = 500

def site_ready_for_persona(site: Site) -> bool:
    """Check if site has enough content for persona generation."""
    from api.models import Link, TaskState

    if hasattr(site, 'persona'):
        return False  # Already has persona

    eligible_links = Link.objects.filter(
        site=site,
        scrape_task_state=TaskState.SUCCEEDED,
    ).exclude(text="").exclude(text__isnull=True)

    # Count links with substantial text
    count = sum(1 for link in eligible_links if len(link.text or "") >= MIN_TEXT_LENGTH)

    return count >= MIN_SCRAPED_LINKS
```

## Sample Selection

Select a diverse sample of links for persona analysis:

```python
from api.models import Link, Site, TaskState

MAX_TEXT_CHARS_PER_SAMPLE = 6000  # Cap long transcripts
MAX_LINKS = 10

def get_persona_sample_links(site: Site, max_links: int = MAX_LINKS) -> list[Link]:
    """
    Get a diverse sample of links for persona generation.
    - Sample from different time periods for variety
    - Cap per-sample chars to handle long transcripts
    - Skip very short content
    """
    # Get pool of recent eligible links
    all_links = (
        Link.objects.filter(
            site=site,
            scrape_task_state=TaskState.SUCCEEDED
        )
        .exclude(text="")
        .exclude(text__isnull=True)
        .order_by("-published")[:100]  # Pool of 100 most recent
    )

    # Filter to links with substantial text
    links = [link for link in all_links if len(link.text or "") >= 500]

    if len(links) <= max_links:
        return links

    # Sample evenly across the time range for diversity
    # Takes from beginning, middle, and end of the list
    step = len(links) // max_links
    selected = [links[i * step] for i in range(max_links)]

    return selected
```

## Anthropic Client Setup

```python
from functools import cache
import anthropic
from django.conf import settings

OPUS_MODEL = "claude-opus-4-5-20251101"  # Best for nuanced analysis

@cache
def get_anthropic_client() -> anthropic.Anthropic:
    return anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)
```

## Generate Persona Description

```python
import logging

logger = logging.getLogger(__name__)

MAX_TEXT_CHARS_PER_SAMPLE = 6000

def generate_persona_description(site: Site, sample_links: list[Link]) -> str:
    """Use Claude Opus to generate a persona description from sample content."""
    if not sample_links:
        raise ValueError("No sample links provided for persona generation")

    # Build samples section with truncated text
    samples_text = ""
    for i, link in enumerate(sample_links, 1):
        text = (link.text or "")[:MAX_TEXT_CHARS_PER_SAMPLE]
        samples_text += f"---\n{link.title}\n{text}\n"

    prompt = f"""You are analyzing writing samples to create a persona description for an AI that will write Twitter threads in this author's voice.

Here are writing samples from this source ({site.title}):

{samples_text}---

Based on these samples, write a concise persona description (2-3 paragraphs) that captures:

1. **Voice & Tone**: How does this author communicate? (formal/casual, serious/playful, academic/accessible, etc.)

2. **Perspective & Interests**: What topics do they focus on? What's their worldview or angle?

3. **Distinctive Patterns**: Any recurring phrases, rhetorical moves, or stylistic quirks?

The persona description will be used to prompt another AI to write Twitter threads summarizing this author's content. Focus on what would help that AI capture the authentic feel of this source.

Write the persona description now:"""

    logger.info("Generating persona for site %s (%s sample links)", site.pk, len(sample_links))

    client = get_anthropic_client()
    message = client.messages.create(
        model=OPUS_MODEL,
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
    )

    description = message.content[0].text
    logger.info("Generated persona for site %s (%s chars)", site.pk, len(description))

    return description
```

## Store Persona

Save the generated persona to the database:

```python
from api.models import SitePersona

def create_site_persona(site: Site) -> SitePersona:
    """Generate and store a persona for a site."""
    sample_links = get_persona_sample_links(site)

    if len(sample_links) < MIN_SCRAPED_LINKS:
        raise ValueError(f"Not enough content for persona: {len(sample_links)} links")

    description = generate_persona_description(site, sample_links)

    persona = SitePersona.objects.create(
        site=site,
        description=description,
    )

    # Track which links were used for the persona
    persona.sample_links.set(sample_links)

    return persona
```

## Example Persona Output

For a tech blogger, Claude might generate:

> This writer communicates with a conversational yet technically rigorous voice. They frequently use analogies to explain complex concepts, often drawing from everyday experiences to make abstract ideas concrete. The tone is curious and exploratory rather than authoritative—they're thinking alongside the reader rather than lecturing.
>
> Their perspective centers on software engineering practices and system design, with particular interest in distributed systems and developer experience. They have a pragmatic worldview that values simplicity and maintainability over clever solutions.
>
> Distinctive patterns include starting posts with a concrete problem or observation, liberal use of code examples, and a tendency to conclude with open questions rather than definitive answers. They often acknowledge tradeoffs and uncertainty, using phrases like "it depends" and "in my experience."

## Management Command

Create a Django management command to generate personas:

```python
# backend/api/management/commands/generate_personas.py
from django.core.management.base import BaseCommand
from api.models import Site

class Command(BaseCommand):
    help = "Generate personas for eligible sites"

    def handle(self, *args, **options):
        sites = Site.objects.all()

        for site in sites:
            if site_ready_for_persona(site):
                self.stdout.write(f"Generating persona for {site.title}...")
                try:
                    persona = create_site_persona(site)
                    self.stdout.write(self.style.SUCCESS(f"Created persona for {site.title}"))
                except Exception as e:
                    self.stdout.write(self.style.ERROR(f"Failed for {site.title}: {e}"))
            else:
                self.stdout.write(f"Skipping {site.title} - not ready or already has persona")
```

Run with:
```bash
python manage.py generate_personas
```

## Cost Considerations

- Claude Opus is expensive (~$15/M input tokens, $75/M output tokens)
- Persona generation is a one-time cost per site
- Input: ~10 links × 6000 chars ≈ 15K tokens ≈ $0.22
- Output: ~500 tokens ≈ $0.04
- Total: ~$0.25 per persona

Since personas are generated once and reused for all future threads, this is cost-effective.

## Updating Personas

Consider regenerating personas when:
- The site's content focus changes significantly
- You want to incorporate newer content
- The current persona produces poor thread quality

```python
def regenerate_persona(site: Site) -> SitePersona:
    """Delete existing persona and create a new one."""
    if hasattr(site, 'persona'):
        site.persona.delete()
    return create_site_persona(site)
```
