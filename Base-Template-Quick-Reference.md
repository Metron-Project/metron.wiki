# Base Templates Quick Reference

## File Locations

```
templates/
├── base.html
└── partials/
    ├── navbar.html
    ├── footer.html
    ├── social_meta.html
    └── messages.html

static/site/css/
└── base.css (append accessibility styles)
```

## Block Structure in base.html

```django
{% block title %}Metron Comic Book Database{% endblock %}
{% block sitedesc %}<meta name="description" content="...">{% endblock %}
{% block sitekeywords %}<meta name="keywords" content="...">{% endblock %}
{% block social_meta %}{% include "partials/social_meta.html" %}{% endblock %}
{% block headcss %}{# Additional CSS #}{% endblock %}
{% block headscripts %}{# Head scripts #}{% endblock %}
{% block content %}{# Main content #}{% endblock %}
{% block pagination %}{# Pagination controls #}{% endblock %}
{% block js %}{# Footer scripts #}{% endblock %}
{% block analytics %}{# Analytics code #}{% endblock %}
```

## Common Template Patterns

### Basic Page

```django
{% extends "base.html" %}

{% block title %}My Page Title{% endblock %}

{% block content %}
    <h1>My Page</h1>
    <p>Content goes here</p>
{% endblock %}
```

### Page with Custom Meta

```django
{% extends "base.html" %}

{% block title %}{{ item.name }} - Metron{% endblock %}

{% block sitedesc %}
    <meta name="description" content="{{ item.description }}">
{% endblock %}

{% block social_meta %}
    <meta property="og:title" content="{{ item.name }}">
    <meta property="og:image" content="{{ item.image.url }}">
    <meta property="og:url" content="{{ request.build_absolute_uri }}">
{% endblock %}

{% block content %}
    {# Your content #}
{% endblock %}
```

### Page with Extra CSS/JS

```django
{% extends "base.html" %}

{% block headcss %}
    <link rel="stylesheet" href="{% static 'custom.css' %}">
{% endblock %}

{% block js %}
    {{ block.super }}
    <script src="{% static 'custom.js' %}"></script>
{% endblock %}
```

## Using Messages

### In Views

```python
from django.contrib import messages

# Success message
messages.success(request, 'Successfully saved!')

# Error message
messages.error(request, 'An error occurred.')

# Warning message
messages.warning(request, 'Please review your input.')

# Info message
messages.info(request, 'New version available.')
```

### Message Behavior

- ✅ Auto-displays in all pages (via base.html)
- ✅ Auto-dismisses after 5 seconds (except errors)
- ✅ Click dismiss button to close manually
- ✅ Animated slide-in effect

## Accessibility Checklist

### Links

```django
{# Internal link #}
<a href="{% url 'home' %}">Home</a>

{# External link #}
<a href="https://example.com"
   target="_blank"
   rel="noopener noreferrer"
   aria-label="Visit Example site">
    Example
</a>
```

### Images

```django
{# Always include alt, width, height #}
<img src="..." 
     alt="Description" 
     width="100" 
     height="100"
     loading="lazy">
```

### Icons

```django
{# Mark decorative icons as aria-hidden #}
<span class="icon" aria-hidden="true">
    <i class="fas fa-star"></i>
</span>
<span>Text label</span>
```

### Forms

```django
{# Use proper labels and aria-label #}
<button type="submit" aria-label="Submit form">
    <span class="icon" aria-hidden="true">
        <i class="fas fa-check"></i>
    </span>
    <span>Submit</span>
</button>
```

## Navigation Structure

### Main Sections

1. **Releases**: This Week, Next Week, Future
2. **Browse**: 
   - Publications: Publishers, Imprints, Series, Issues
   - People: Creators, Characters, Teams
   - Story: Story Arcs, Universes
3. **More**: Guidelines, API, Privacy, Stats, Blog

### Authentication

- Logged in: Account link + Log out button
- Logged out: Sign up + Log in buttons

## Footer Structure

### Contact Column
- Email Site Admin
- Matrix Chat
- GitHub Discussions

### Info Column
- Built with credits
- License information
- Copyright notice

## Performance Tips

### Preconnect to External Domains

Already included for:
- `metron-static.nyc3.digitaloceanspaces.com`

Add more if needed:
```django
<link rel="preconnect" href="https://your-cdn.com">
```

### Lazy Load Images

```django
<img src="..." loading="lazy">
```

### Defer Non-Critical JS

```django
<script src="..." defer></script>
```

## Common Customizations

### Change Navigation Color

```css
.navbar.is-link {
    background-color: #your-color;
}
```

### Change Footer Background

```css
.footer.has-background-dark {
    background-color: #your-dark-color;
}
```

### Add Custom Font

```django
{% block headcss %}
    <link href="https://fonts.googleapis.com/css2?family=Your+Font" rel="stylesheet">
    <style>
        body { font-family: 'Your Font', sans-serif; }
    </style>
{% endblock %}
```

### Add Favicon Variants

```django
<link rel="icon" type="image/x-icon" href="{% static 'site/img/favicon.ico' %}">
<link rel="icon" type="image/png" sizes="32x32" href="{% static 'site/img/favicon-32x32.png' %}">
<link rel="icon" type="image/png" sizes="16x16" href="{% static 'site/img/favicon-16x16.png' %}">
<link rel="apple-touch-icon" sizes="180x180" href="{% static 'site/img/apple-touch-icon.png' %}">
```

## Troubleshooting

### Issue: Navbar burger not working on mobile

**Check:**
```django
{# Ensure this script is loaded #}
<script src="{% static 'site/js/bulma-navbar-burger.js' %}"></script>
```

### Issue: Social meta tags not showing

**Debug:**
```bash
# View page source and search for og:title
curl https://your-site.com | grep og:title
```

### Issue: Footer links not styled correctly

**Check CSS is loaded:**
```django
<link rel="stylesheet" href="{% static 'site/css/base.css' %}">
```

### Issue: Focus indicators not visible

**Ensure CSS is added:**
```css
*:focus-visible {
    outline: 2px solid #3273dc;
    outline-offset: 2px;
}
```

## Template Variables Available

### From base.html context
- `request` - HTTP request object
- `user` - Current user object
- `messages` - Django messages
- `is_paginated` - Boolean for pagination display

### Common checks

```django
{# Check authentication #}
{% if user.is_authenticated %}
    {# Logged in user content #}
{% else %}
    {# Anonymous user content #}
{% endif %}

{# Check if staff #}
{% if user.is_staff %}
    {# Admin content #}
{% endif %}

{# Check messages #}
{% if messages %}
    {# Messages exist #}
{% endif %}
```

## CSS Classes Reference

### Bulma Utilities Used

```css
/* Layout */
.container              /* Centered container */
.section               /* Page section padding */
.columns, .column      /* Grid system */

/* Typography */
.title                 /* Page/section titles */
.has-text-left         /* Text alignment */
.has-text-light        /* Light text color */

/* Spacing */
.mb-2, .mb-4          /* Margin bottom */
.mt-4                 /* Margin top */
.is-flex-grow-1       /* Flex grow */

/* Components */
.navbar                /* Navigation bar */
.navbar-item           /* Nav item */
.navbar-dropdown       /* Dropdown menu */
.button                /* Button styling */
.notification          /* Message boxes */
.footer                /* Footer styling */

/* Modifiers */
.is-link              /* Link color theme */
.is-primary           /* Primary color */
.is-rounded           /* Rounded corners */
.is-fullwidth         /* Full width */
```

### Custom Classes Added

```css
.messages              /* Messages container */
.is-sr-only           /* Screen reader only */
.external-link-icon   /* External link indicator */
```

## Advanced Patterns

### Conditional Navigation Items

```django
{% if user.is_authenticated %}
    <a class="navbar-item" href="{% url 'profile' %}">
        Profile
    </a>
{% endif %}

{% if user.is_staff %}
    <a class="navbar-item" href="/admin/">
        Admin
    </a>
{% endif %}
```

### Dynamic Active State

```django
<a class="navbar-item {% if request.resolver_match.url_name == 'home' %}is-active{% endif %}"
   href="{% url 'home' %}">
    Home
</a>
```

### Breadcrumbs

```django
{% block content %}
    <nav class="breadcrumb" aria-label="breadcrumbs">
        <ul>
            <li><a href="{% url 'home' %}">Home</a></li>
            <li><a href="{% url 'series:list' %}">Series</a></li>
            <li class="is-active">
                <a href="#" aria-current="page">{{ series.name }}</a>
            </li>
        </ul>
    </nav>
    
    {# Page content #}
{% endblock %}
```

### Loading States

```django
<button class="button is-loading">
    Loading...
</button>

{# Or with JavaScript #}
<button id="submitBtn" class="button">
    Submit
</button>

<script>
document.getElementById('submitBtn').addEventListener('click', function() {
    this.classList.add('is-loading');
});
</script>
```

## SEO Optimization

### Page-Specific Title

```django
{% block title %}{{ comic.title }} #{{ comic.number }} - Metron{% endblock %}
```

### Structured Data (JSON-LD)

```django
{% block headscripts %}
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "ComicIssue",
        "name": "{{ comic.title }} #{{ comic.number }}",
        "issueNumber": "{{ comic.number }}",
        "datePublished": "{{ comic.cover_date|date:'Y-m-d' }}"
    }
    </script>
{% endblock %}
```

### Canonical URL

```django
{% block headcss %}
    <link rel="canonical" href="{{ request.build_absolute_uri }}">
{% endblock %}
```

### Robots Meta

```django
{% block sitedesc %}
    {{ block.super }}
    <meta name="robots" content="index, follow">
{% endblock %}
```

## Analytics Integration

### Google Analytics 4

```django
{% block analytics %}
    {% if not DEBUG %}
        <!-- Google tag (gtag.js) -->
        <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
        <script>
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', 'G-XXXXXXXXXX');
        </script>
    {% endif %}
{% endblock %}
```

### Plausible Analytics (Privacy-Friendly)

```django
{% block analytics %}
    {% if not DEBUG %}
        <script defer data-domain="metron.cloud" src="https://plausible.io/js/script.js"></script>
    {% endif %}
{% endblock %}
```

## Resources

### Documentation
- **Django**: https://docs.djangoproject.com/
- **Bulma**: https://bulma.io/documentation/
- **WCAG 2.1**: https://www.w3.org/WAI/WCAG21/quickref/

### Testing Tools
- **Lighthouse**: Built into Chrome DevTools
- **WAVE**: https://wave.webaim.org/

### Validators
- **HTML**: https://validator.w3.org/
- **CSS**: https://jigsaw.w3.org/css-validator/
- **Links**: https://validator.w3.org/checklink

### Performance
- **PageSpeed Insights**: https://pagespeed.web.dev/
- **WebPageTest**: https://www.webpagetest.org/
- **GTmetrix**: https://gtmetrix.com/
