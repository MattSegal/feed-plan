# Scraping Webpages

Fetch articles from blogs and news sites using Substack API, WordPress API, or generic RSS feeds.

## Overview

The system supports three webpage types:
1. **Substack** - Uses Substack's internal API
2. **WordPress** - Uses the WordPress REST API
3. **RSS/Generic** - Parses RSS feeds and extracts article text with trafilatura

## Setup

**Required libraries:**
```bash
pip install feedparser beautifulsoup4 trafilatura requests html5lib
```

## Data Classes

```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Optional
from urllib.parse import urlencode

class WebpageType(Enum):
    SUBSTACK = "SUBSTACK"
    WORDPRESS = "WORDPRESS"
    RSS = "RSS"


@dataclass
class WebpageLink:
    title: str
    url: str
    description: str
    published: Optional[datetime]
    thumbnail_url: str
    text: str  # Full article text


@dataclass
class WebpageSite:
    title: str
    description: str
    domain: str
    feed_url: str
    thumbnail_url: str
    display_url: str
    webpage_type: WebpageType
    links: list[WebpageLink]
    is_paginated: bool
```

## Common Utilities

### HTTP Request with Rate Limiting

```python
import time
import requests
import logging
from typing import Optional

logger = logging.getLogger(__name__)

def http_get(url: str, wait: float = 0) -> Optional[requests.Response]:
    """
    Make HTTP GET request with optional rate limiting.
    Returns None on failure.
    """
    if wait:
        time.sleep(wait)

    try:
        response = requests.get(url, timeout=30)
        return response
    except requests.RequestException as e:
        logger.error("HTTP request failed for %s: %s", url, e)
        return None
```

### HTML to Text Extraction

```python
import json
from bs4 import BeautifulSoup
from trafilatura import extract
from typing import Optional

def html_to_text(html: str) -> Optional[str]:
    """
    Extract clean text from HTML using trafilatura.
    Falls back to BeautifulSoup if trafilatura fails.
    """
    if not html:
        return None

    # Clean HTML first with BeautifulSoup
    cleaned_html = BeautifulSoup(html, "html5lib").prettify()

    # Extract text with trafilatura
    contents_raw = extract(cleaned_html, output_format="json")
    if contents_raw:
        contents = json.loads(contents_raw)
        if contents.get("text"):
            return contents["text"].strip()

    # Fallback: just strip tags
    soup = BeautifulSoup(html, "html.parser")
    return soup.get_text(separator=" ", strip=True)
```

---

## Substack Scraping

Substack has an internal API that returns JSON.

### API Endpoints

```
/api/v1/archive       - List of posts (paginated)
/api/v1/posts/{slug}  - Full post content
```

### Detect Substack Sites

```python
from bs4 import BeautifulSoup

def is_substack_html(soup: BeautifulSoup) -> bool:
    """Check if a page is hosted on Substack."""
    results = soup.findAll("link", {"rel": "preconnect", "href": "https://substackcdn.com"})
    return bool(results)
```

### Fetch Posts from Archive

```python
from datetime import datetime, timezone
from typing import Optional, Any
from urllib.parse import urlencode

SUBSTACK_PAGE_SIZE = 12
SUBSTACK_API_ARCHIVE_PATH = "/api/v1/archive"

def fetch_substack_posts(
    base_url: str,
    last_published: Optional[datetime] = None
) -> list[dict[str, Any]]:
    """
    Fetch all posts from a Substack publication.
    Uses pagination and stops when reaching posts older than last_published.
    """
    url = base_url + SUBSTACK_API_ARCHIVE_PATH
    posts = []
    page = 0

    while True:
        offset = page * SUBSTACK_PAGE_SIZE
        params = {"sort": "new", "offset": offset, "limit": SUBSTACK_PAGE_SIZE}
        paged_url = url + "?" + urlencode(params)

        logger.info("Fetching Substack API page %s for %s", page, base_url)
        resp = http_get(paged_url, wait=1)  # Rate limit
        if resp is None or not resp.ok:
            break

        page_results = resp.json()
        # Filter to public posts only
        public_results = [r for r in page_results if r["audience"] == "everyone"]
        if not public_results:
            break

        posts.extend(public_results)
        page += 1

        # Stop if we've reached posts older than last sync
        if last_published:
            earliest = min([parse_post_date(p["post_date"]) for p in public_results])
            if earliest <= last_published:
                break

    return posts


def parse_post_date(date_str: str) -> datetime:
    return datetime.strptime(date_str, "%Y-%m-%dT%H:%M:%S.%fZ").replace(tzinfo=timezone.utc)
```

### Fetch Full Post Text

```python
SUBSTACK_API_POSTS_PATH = "/api/v1/posts"

def fetch_substack_post_text(base_url: str, slug: str) -> Optional[str]:
    """Fetch the full HTML body of a Substack post and convert to text."""
    url = base_url + SUBSTACK_API_POSTS_PATH + "/" + slug

    resp = http_get(url, wait=1)
    if resp is None or not resp.ok:
        return None

    try:
        data = resp.json()
        html = data["body_html"]
        return html_to_text(html)
    except Exception:
        logger.exception("Failed to parse Substack post %s", slug)
        return None
```

### Complete Substack Fetch

```python
def fetch_substack_links(base_url: str, last_published: Optional[datetime] = None) -> Optional[WebpageSite]:
    posts = fetch_substack_posts(base_url, last_published)
    if not posts:
        return None

    links = [
        WebpageLink(
            title=post["title"],
            url=post["canonical_url"],
            description=post.get("search_engine_description", ""),
            published=parse_post_date(post["post_date"]),
            thumbnail_url=post.get("cover_image", ""),
            text="",  # Fetched separately when scraping
        )
        for post in posts
    ]

    # Extract publication info from first post
    pub = posts[0]["publishedBylines"][0]["publicationUsers"][0]["publication"]

    return WebpageSite(
        title=pub["name"],
        description=pub.get("hero_text", ""),
        domain=pub.get("custom_domain") or f"{pub['subdomain']}.substack.com",
        feed_url=base_url,
        thumbnail_url="",
        display_url=base_url,
        webpage_type=WebpageType.SUBSTACK,
        links=links,
        is_paginated=True,
    )
```

---

## WordPress Scraping

WordPress sites expose a REST API at `/wp-json/wp/v2/posts`.

### API Endpoint

```
/wp-json/wp/v2/posts?page=1&per_page=10
```

### Fetch Posts

```python
from datetime import datetime, timezone
from urllib.parse import urlencode, urlparse

WORDPRESS_PAGE_SIZE = 10
WORDPRESS_POST_API_PATH = "/wp-json/wp/v2/posts"

def fetch_wordpress_posts(
    base_url: str,
    last_published: Optional[datetime] = None
) -> list[dict[str, Any]]:
    """
    Fetch all posts from a WordPress site via REST API.
    """
    url = base_url + WORDPRESS_POST_API_PATH
    posts = []
    page = 1

    while True:
        params = {"page": page, "per_page": WORDPRESS_PAGE_SIZE}
        paged_url = url + "?" + urlencode(params)

        logger.info("Fetching WordPress API page %s for %s", page, base_url)
        resp = http_get(paged_url)
        if resp is None or resp.status_code == 400 or not resp.ok:
            break

        try:
            page_results = resp.json()
        except Exception:
            break

        if not page_results:
            break

        posts.extend(page_results)
        page += 1

        # Stop at older posts
        if last_published:
            earliest = min([parse_wp_date(p["date"]) for p in page_results])
            if earliest <= last_published:
                break

    return posts


def parse_wp_date(date_str: str) -> datetime:
    return datetime.strptime(date_str, "%Y-%m-%dT%H:%M:%S").replace(tzinfo=timezone.utc)
```

### Complete WordPress Fetch

```python
def fetch_wordpress_links(base_url: str, last_published: Optional[datetime] = None) -> Optional[WebpageSite]:
    # Get site metadata from RSS feed
    feed_url = base_url + "/feed"
    feed_doc = feedparser.parse(feed_url)
    if not feed_doc or not feed_doc.get("feed"):
        return None

    posts = fetch_wordpress_posts(base_url, last_published)
    links = []

    for post in posts:
        # WordPress returns HTML in content.rendered
        text = html_to_text(post["content"]["rendered"])
        title = html_to_text(post["title"]["rendered"])
        excerpt = html_to_text(post["excerpt"]["rendered"])

        if not (text and title):
            continue

        links.append(WebpageLink(
            title=title,
            url=post["link"],
            description=excerpt or "",
            published=parse_wp_date(post["date"]),
            thumbnail_url="",
            text=text,  # WordPress gives us the full text
        ))

    return WebpageSite(
        title=feed_doc["feed"]["title"],
        description=feed_doc["feed"].get("description", ""),
        domain=urlparse(base_url).netloc,
        feed_url=base_url,
        thumbnail_url="",
        display_url=base_url,
        webpage_type=WebpageType.WORDPRESS,
        links=links,
        is_paginated=True,
    )
```

---

## Generic RSS Scraping

For sites that aren't Substack or WordPress, fall back to RSS feeds.

### Common RSS Paths

```python
RSS_PATHS = [
    "/feed",
    "/atom.xml",
    "/rss",
    "/?feed=rss2",
    "/journal?format=rss",
]
```

### Discover RSS Feed

```python
import feedparser
from bs4 import BeautifulSoup

def extract_feed_from_html(base_url: str, soup: BeautifulSoup) -> Optional[str]:
    """Find RSS feed URL from HTML link tags."""
    atom_results = soup.findAll("link", {"type": "application/atom+xml"})
    rss_results = soup.findAll("link", {"type": "application/rss+xml"})
    results = [*atom_results, *rss_results]

    # Filter out comment feeds
    hrefs = [r.get("href") for r in results]
    hrefs = [h for h in hrefs if h and "comment" not in h]

    if not hrefs:
        return None

    # Return first valid feed URL
    href = hrefs[0]
    parsed = urlparse(href)
    path = parsed.path
    if parsed.query:
        path += "?" + parsed.query

    return base_url + path


def ingest_rss_url(url: str) -> Optional[Any]:
    """Parse an RSS feed URL and return feedparser document."""
    resp = http_get(url)
    if resp is None or not resp.ok:
        return None

    doc = feedparser.parse(resp.text)
    if getattr(doc, "bozo_exception", None):
        return None

    return doc
```

### Fetch Post Text with Trafilatura

```python
def fetch_rss_post_text(url: str) -> Optional[str]:
    """Fetch and extract text from an article URL."""
    resp = http_get(url)
    if resp is None or not resp.ok:
        return None

    html = resp.text
    cleaned_html = BeautifulSoup(html, "html5lib").prettify()
    contents_raw = extract(cleaned_html, output_format="json")
    contents = json.loads(contents_raw)

    if contents.get("text"):
        return contents["text"].strip()
    return None
```

### Fetch RSS Links with Pagination

```python
from datetime import datetime
from urllib.parse import parse_qs, urlencode, urlparse

def fetch_rss_links(base_url: str, rss_url: str, is_paginated: bool) -> Optional[WebpageSite]:
    feed_doc = ingest_rss_url(rss_url)
    if not feed_doc:
        return None

    webpage_site = WebpageSite(
        title=feed_doc["feed"]["title"],
        description=feed_doc["feed"].get("description", ""),
        domain=urlparse(base_url).netloc,
        feed_url=rss_url,
        thumbnail_url="",
        display_url=base_url,
        webpage_type=WebpageType.RSS,
        links=[],
        is_paginated=is_paginated,
    )

    # Track seen GUIDs to detect pagination loops
    guids = set()

    for entry in feed_doc.entries:
        guids.add(entry.guid)
        webpage_site.links.append(get_link_from_entry(entry))

    # Handle pagination if supported
    if is_paginated:
        page = 2
        parsed_url = urlparse(rss_url)

        while True:
            query_params = parse_qs(parsed_url.query)
            query_params["paged"] = page
            qs = urlencode(query_params, doseq=True)
            paged_rss_url = base_url + parsed_url.path + "?" + qs

            feed_doc = ingest_rss_url(paged_rss_url)
            if not feed_doc:
                break

            # Check for repeating entries (end of pagination)
            is_repeating = False
            for entry in feed_doc.entries:
                if entry.guid in guids:
                    is_repeating = True
                    break
                guids.add(entry.guid)
                webpage_site.links.append(get_link_from_entry(entry))

            if is_repeating:
                break
            page += 1

    return webpage_site


def get_link_from_entry(entry: Any) -> WebpageLink:
    description = html_to_text(entry.description) if entry.get("description") else ""
    published = datetime(*entry.published_parsed[:6]) if entry.published_parsed else None

    return WebpageLink(
        title=entry.title,
        url=entry.link,
        description=description,
        published=published,
        thumbnail_url="",
        text="",  # Fetched separately with trafilatura
    )
```

---

## Site Type Detection

When adding a new site, detect which scraping strategy to use:

```python
def detect_webpage_type(url: str) -> tuple[WebpageType, Optional[str]]:
    """
    Detect the type of webpage and return appropriate scraping strategy.
    Returns (type, rss_url) where rss_url is only set for RSS type.
    """
    resp = http_get(url)
    if resp is None or not resp.ok:
        return None, None

    soup = BeautifulSoup(resp.text, "html.parser")

    # Check for Substack
    if is_substack_html(soup):
        return WebpageType.SUBSTACK, None

    # Check for WordPress API
    wp_api_url = url + "/wp-json/wp/v2/posts"
    wp_resp = http_get(wp_api_url)
    if wp_resp and wp_resp.ok:
        return WebpageType.WORDPRESS, None

    # Fall back to RSS
    rss_url = extract_feed_from_html(url, soup)
    if rss_url:
        return WebpageType.RSS, rss_url

    # Try common RSS paths
    for path in RSS_PATHS:
        test_url = url + path
        if ingest_rss_url(test_url):
            return WebpageType.RSS, test_url

    return None, None
```
