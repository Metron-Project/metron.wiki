# List Templates Quick Reference

## Quick Start


### Standard List Template

```django
{% extends parent_template|default:"base.html" %}
{% load static %}

{% block title %}[Items] - Metron{% endblock %}

{% block content %}
    <header class="block has-text-centered">
        <h1 class="title">[Items] List</h1>
    </header>
    
    {% if [item]_list %}
        <section>
            {% include "comicsdb/partials/list_header.html" with 
                title="[Item]" 
                count=page_obj.paginator.count 
                search_url="[item]:search" 
                search_placeholder="Find a [item]" 
                create_url="[item]:create" 
                create_title="Add a new [item]" 
            %}
            
            {% include "comicsdb/partials/card_grid.html" with 
                items=[item]_list 
                detail_url_name="[item]:detail" 
                image_ratio="is-2by3" 
                default_image="site/img/image-not-found.webp" 
                count_url_name="[item]:issue" 
                count_label="Issue" 
            %}
        </section>
    {% else %}
        {% include "comicsdb/partials/empty_state.html" with 
            item_type="[Item]" 
            create_url="[item]:create" 
            create_title="Add a new [item]" 
        %}
    {% endif %}
{% endblock %}

{% block pagination %}
    {% load pagination_tags %}
    {% include "comicsdb/partials/pagination.html" %}
{% endblock %}
```

---

## Partial Parameters

### list_header.html

| Parameter | Required | Example | Notes |
|-----------|----------|---------|-------|
| `title` | ✅ | `"Character"` | Singular form |
| `count` | ✅ | `page_obj.paginator.count` | Total items |
| `search_url` | ✅ | `"character:search"` | URL name |
| `search_placeholder` | ✅ | `"Find a character"` | Input placeholder |
| `create_url` | ❌ | `"character:create"` | URL name (optional) |
| `create_title` | ❌ | `"Add a new character"` | Button title |

### card_grid.html

| Parameter | Required | Example | Notes |
|-----------|----------|---------|-------|
| `items` | ✅ | `character_list` | Queryset/list |
| `detail_url_name` | ✅ | `"character:detail"` | Detail URL name |
| `image_ratio` | ✅ | `"is-2by3"` | Bulma ratio class |
| `default_image` | ✅ | `"site/img/image-not-found.webp"` | Fallback image |
| `count_type` | ❌ | `"issue"` or `"series"` | Default: "issue" |
| `count_url_name` | ❌ | `"character:issue"` | Related items URL |
| `count_label` | ❌ | `"Issue"` | Count label |
| `show_count` | ❌ | `True` | Show/hide count |

**Image Ratio Behavior:**
- `"is-square"`: Generates 256x256 thumbnail, crop="top" (for portraits)
- `"is-2by3"`: Generates 320x480 thumbnail, crop="center" (for covers)

### empty_state.html

| Parameter | Required | Example | Notes |
|-----------|----------|---------|-------|
| `item_type` | ✅ | `"Character"` | Item type name |
| `create_url` | ❌ | `"character:create"` | URL name (optional) |
| `create_title` | ❌ | `"Add a new character"` | Button title |

---

## Entity-Specific Configs

### Characters
```django
title="Character"
image_ratio="is-2by3"
default_image="site/img/image-not-found.webp"
count_type="issue"
count_url_name="character:issue"
count_label="Issue"
```

### Creators
```django
title="Creator"
image_ratio="is-square"
default_image="site/img/creator-not-found.webp"
count_type="issue"
count_url_name="creator:issue"
count_label="Issue"
```

### Publishers
```django
title="Publisher"
image_ratio="is-2by3"
default_image="site/img/image-not-found.webp"
count_type="series"
count_url_name="publisher:series"
count_label="Series"
```

### Series (Special)
```django
# Use series_card_grid.html instead
{% include "comicsdb/partials/series_card_grid.html" with items=series_list %}
```

### Issues (Special)
```django
# Use issue_card_grid.html instead
{% include "comicsdb/partials/issue_card_grid.html" with items=issue_list %}
```

---

## Image Ratios

| Ratio | Use For | Description |
|-------|---------|-------------|
| `is-2by3` | Comics, most entities | Standard comic cover |
| `is-square` | Creators | Profile photos |
| `is-16by9` | Widescreen | Landscape images |
| `is-4by3` | Traditional | Legacy photos |

---

## Common Patterns

### Basic List
```django
{% include "comicsdb/partials/list_header.html" with ... %}
{% include "comicsdb/partials/card_grid.html" with ... %}
```

### Series List
```django
{% include "comicsdb/partials/list_header.html" with ... %}
{% include "comicsdb/partials/series_card_grid.html" with items=series_list %}
```

### Issue List (with sidebar)
```django
<div class="columns">
    <div class="column">
        {# Custom header with just count and add button #}
        {% include "comicsdb/partials/issue_card_grid.html" with items=issue_list %}
    </div>
    <div class="column is-one-fifth">
        {% include "comicsdb/issue_search_box.html" %}
    </div>
</div>
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Partial not found | Check path: `comicsdb/partials/` |
| Images not loading | Check static files collected |
| Search broken | Verify `search_url` name |
| Add button missing | Check user authenticated |
| Wrong count | Check model property name |
| Empty state wrong | Check `item_type` parameter |
