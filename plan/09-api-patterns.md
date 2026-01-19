# REST API Design Patterns

Design patterns for the Django REST Framework API that powers the frontend.

## Overview

The API provides:
- Thread feed (paginated list of AI-generated threads)
- Site management (add, follow/unfollow content sources)
- User authentication state

## Setup

```bash
pip install djangorestframework
```

**Django settings:**
```python
INSTALLED_APPS = [
    # ...
    'rest_framework',
]

REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 40,
}
```

## Thread Feed Endpoint

The main endpoint that powers the feed UI.

**URL:** `GET /api/threads/`

**Response:**
```json
{
  "count": 150,
  "next": "/api/threads/?page=2",
  "previous": null,
  "results": [
    {
      "id": 123,
      "tweets": [
        "Been thinking about why remote work feels different now...",
        "The real shift: we stopped trying to replicate the office online...",
        "What's interesting is how this changed documentation culture..."
      ],
      "link_id": 456,
      "link_title": "The Evolution of Remote Work",
      "link_url": "https://example.com/remote-work",
      "link_published": "2024-01-15T10:30:00Z",
      "link_thumbnail_url": "https://example.com/thumb.jpg",
      "site_id": 78,
      "site_title": "Tech Blog",
      "site_thumbnail_url": "https://example.com/site-thumb.jpg",
      "created": "2024-01-15T12:00:00Z"
    }
  ]
}
```

### Implementation

```python
# views/thread.py
from rest_framework import mixins, viewsets
from rest_framework.permissions import AllowAny
from rest_framework.pagination import PageNumberPagination

from api.models import TaskState, Thread
from api.serializers import ThreadSerializer


class LinksPagination(PageNumberPagination):
    page_size = 40
    page_size_query_param = 'page_size'
    max_page_size = 100


class ThreadFeedViewSet(
    viewsets.GenericViewSet,
    mixins.ListModelMixin,
):
    """
    Paginated feed of AI-generated Twitter-style threads.
    Returns threads ordered by link publication date (newest first).
    Filtered by sites the user follows (if authenticated).
    """
    permission_classes = [AllowAny]
    pagination_class = LinksPagination
    serializer_class = ThreadSerializer

    def get_queryset(self):
        queryset = (
            Thread.objects.select_related("link", "link__site")
            .filter(
                generation_state=TaskState.SUCCEEDED,
                link__published__isnull=False,
                link__active=True,
            )
            .order_by("-link__published")
        )

        # Filter by sites the user follows
        # Anonymous users see all threads
        if self.request.user.is_authenticated:
            queryset = queryset.filter(link__site__users=self.request.user.id)

        # Optional filtering by site
        site_id = self.request.query_params.get("site_id")
        if site_id:
            queryset = queryset.filter(link__site_id=site_id)

        return queryset
```

### Thread Serializer

Flatten nested relationships for frontend convenience:

```python
# serializers.py
from rest_framework import serializers
from api.models import Thread

class ThreadSerializer(serializers.ModelSerializer):
    """Serializer for Thread with nested link and site info"""

    # Flatten link fields
    link_id = serializers.IntegerField(source="link.id", read_only=True)
    link_title = serializers.CharField(source="link.title", read_only=True)
    link_url = serializers.CharField(source="link.url", read_only=True)
    link_published = serializers.DateTimeField(source="link.published", read_only=True)
    link_thumbnail_url = serializers.CharField(source="link.thumbnail_url", read_only=True)

    # Flatten site fields
    site_id = serializers.IntegerField(source="link.site.id", read_only=True)
    site_title = serializers.CharField(source="link.site.title", read_only=True)
    site_thumbnail_url = serializers.CharField(source="link.site.thumbnail_url", read_only=True)

    class Meta:
        model = Thread
        fields = (
            "id",
            "tweets",
            "created",
            "link_id",
            "link_title",
            "link_url",
            "link_published",
            "link_thumbnail_url",
            "site_id",
            "site_title",
            "site_thumbnail_url",
        )
```

## Site Management Endpoints

Add content sources and manage following.

### List/Retrieve Sites

**URL:** `GET /api/sites/` and `GET /api/sites/{id}/`

```python
# views/site.py
from django.db.models import Exists, OuterRef
from rest_framework import mixins, viewsets

from api.models import Site
from api.serializers import SiteSerializer


class SiteViewSet(
    viewsets.GenericViewSet,
    mixins.ListModelMixin,
    mixins.RetrieveModelMixin,
):
    serializer_class = SiteSerializer

    def get_queryset(self):
        queryset = Site.objects.prefetch_related("playlists").order_by("-created")

        # Annotate with is_following for authenticated users
        queryset = queryset.annotate(
            is_following=Exists(
                Site.users.through.objects.filter(
                    user_id=self.request.user.pk,
                    site_id=OuterRef("pk")
                )
            )
        )
        return queryset
```

### Site Serializer

```python
class SiteSerializer(serializers.ModelSerializer):
    created = serializers.DateTimeField(read_only=True)
    is_following = serializers.BooleanField(read_only=True)

    class Meta:
        model = Site
        fields = (
            "id",
            "created",
            "title",
            "description",
            "content_type",
            "domain",
            "feed_url",
            "display_url",
            "thumbnail_url",
            "is_following",
        )
```

### Add New Site

**URL:** `POST /api/sites/`

**Request:**
```json
{
  "url": "https://www.youtube.com/@channelname",
  "site_type": "YOUTUBE"
}
```

```python
from rest_framework import status
from rest_framework.response import Response
from rest_framework.exceptions import ValidationError

from api.tools.youtube import get_youtube_channel_data
from api.tools.webpage import get_webpage_site
from api.tools.podcast import fetch_podcast_site


class AddSiteSerializer(serializers.Serializer):
    url = serializers.URLField()
    site_type = serializers.CharField()  # "YOUTUBE", "WEBPAGE", or "PODCAST"


class SiteViewSet(viewsets.GenericViewSet, ...):
    # ... other methods ...

    def create(self, request, *args, **kwargs):
        """Add a new site feed"""
        request_serializer = AddSiteSerializer(data=request.data)
        request_serializer.is_valid(raise_exception=True)

        url = request_serializer.validated_data["url"]
        site_type = request_serializer.validated_data["site_type"]

        # Validate and fetch site metadata based on type
        if site_type == "YOUTUBE":
            site_data = self.validate_youtube_channel(url)
        elif site_type == "WEBPAGE":
            site_data = self.validate_webpage(url)
        elif site_type == "PODCAST":
            site_data = self.validate_podcast(url)
        else:
            raise ValidationError("Invalid site type")

        serializer = self.get_serializer(data=site_data)
        serializer.is_valid(raise_exception=True)
        serializer.save()

        return Response(serializer.data, status=status.HTTP_201_CREATED)

    def validate_youtube_channel(self, url: str) -> dict:
        channel_data = get_youtube_channel_data(url)
        if channel_data is None:
            raise ValidationError("Invalid YouTube channel URL")

        return {
            "title": channel_data.title,
            "description": channel_data.description,
            "content_type": "YOUTUBE",
            "domain": "youtube.com",
            "feed_url": channel_data.custom_url,
            "display_url": channel_data.custom_url,
            "channel_id": channel_data.channel_id,
            "uploads_playlist_id": channel_data.uploads_playlist_id,
            "thumbnail_url": channel_data.thumbnail_url,
        }

    def validate_podcast(self, feed_url: str) -> dict:
        podcast_data = fetch_podcast_site(feed_url, minimal=True)
        if podcast_data is None:
            raise ValidationError("Invalid podcast RSS URL")

        return {
            "title": podcast_data.title,
            "description": podcast_data.description,
            "content_type": "PODCAST",
            "domain": podcast_data.domain,
            "feed_url": podcast_data.feed_url,
            "display_url": podcast_data.display_url,
            "thumbnail_url": podcast_data.thumbnail_url,
        }

    def validate_webpage(self, url: str) -> dict:
        webpage_data = get_webpage_site(url)
        if webpage_data is None:
            raise ValidationError("Cannot scrape this website")

        return {
            "title": webpage_data.title,
            "description": webpage_data.description,
            "content_type": "WEBPAGE",
            "domain": webpage_data.domain,
            "feed_url": webpage_data.feed_url,
            "display_url": webpage_data.display_url,
            "thumbnail_url": webpage_data.thumbnail_url,
            "webpage_type": webpage_data.webpage_type,
        }
```

### Follow/Unfollow Site

**URLs:**
- `POST /api/sites/{id}/follow/`
- `POST /api/sites/{id}/unfollow/`

```python
from rest_framework.decorators import action
from rest_framework.request import Request

class SiteViewSet(viewsets.GenericViewSet, ...):
    # ... other methods ...

    @action(detail=True, methods=["POST"], url_path="follow")
    def follow_site(self, request: Request, pk: int):
        site = self.get_object()
        site.users.add(request.user)
        return Response(status=status.HTTP_200_OK)

    @action(detail=True, methods=["POST"], url_path="unfollow")
    def unfollow_site(self, request: Request, pk: int):
        site = self.get_object()
        site.users.remove(request.user)
        return Response(status=status.HTTP_200_OK)
```

## URL Configuration

```python
# urls.py
from django.urls import include, path
from rest_framework.routers import DefaultRouter

from api.views import ThreadFeedViewSet, SiteViewSet

router = DefaultRouter()
router.register(r'threads', ThreadFeedViewSet, basename='thread')
router.register(r'sites', SiteViewSet, basename='site')

urlpatterns = [
    path('api/', include(router.urls)),
]
```

## Permission Classes

```python
# permissions.py
from rest_framework.permissions import BasePermission, SAFE_METHODS

class IsAuthenticatedOrReadOnly(BasePermission):
    """Allow read access to anyone, write access to authenticated users."""

    def has_permission(self, request, view):
        if request.method in SAFE_METHODS:
            return True
        return request.user and request.user.is_authenticated
```

## Query Optimization

Use `select_related` and `prefetch_related` to avoid N+1 queries:

```python
# Good - single query with joins
Thread.objects.select_related("link", "link__site").all()

# Bad - N+1 queries
threads = Thread.objects.all()
for thread in threads:
    print(thread.link.site.title)  # Each access triggers a query
```

## Pagination Pattern

```python
from rest_framework.pagination import PageNumberPagination

class LinksPagination(PageNumberPagination):
    page_size = 40
    page_size_query_param = 'page_size'
    max_page_size = 100
```

## Frontend Integration

The API is designed for easy consumption with RTK Query or similar:

```typescript
// Example RTK Query usage
const { data, isLoading } = useGetThreadsQuery({ page: 1 });

// Infinite scroll pattern
const [page, setPage] = useState(1);
const { data } = useGetThreadsQuery({ page });

// When user scrolls to bottom
if (data?.next) {
  setPage(p => p + 1);
}
```

## OpenAPI Schema Generation

Generate TypeScript types from your API:

```bash
pip install drf-spectacular
```

```python
# settings.py
INSTALLED_APPS = [
    # ...
    'drf_spectacular',
]

REST_FRAMEWORK = {
    'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
}
```

```bash
# Generate schema
python manage.py spectacular --file schema.yaml
```

Use `@rtk-query/codegen-openapi` to generate typed API hooks from the schema.
