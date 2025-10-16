# Flatpage Template Quick Reference

## Version Available

### 1. Extends Base Version ⭐
- Inherits from base.html
- Consistent with site

---

## Creating Flatpages in Admin

### Basic Page
```
URL: /about/
Title: About Metron
Content: [Your content here]
Template name: (leave empty for default)
Registration required: ☐
Enable comments: ☑ (shows last updated)
```

### Protected Page
```
URL: /api-docs/
Title: API Documentation  
Content: [Your content here]
Template name: (leave empty)
Registration required: ☑
Enable comments: ☑
```

---

## Common URLs

| URL | Title | Purpose |
|-----|-------|---------|
| `/privacy/` | Privacy Policy | Legal requirement |
| `/editing-guidelines/` | Editing Guidelines | Help content |
| `/api-guidelines/` | API Guidelines | Developer docs |

---

## Content Formatting

### Headings
```html
<h2>Main Section</h2>
<h3>Subsection</h3>
<h4>Detail</h4>
```

### Lists
```html
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
</ul>

<ol>
    <li>First</li>
    <li>Second</li>
</ol>
```

### Links
```html
<!-- Internal -->
<a href="/series/">Browse Series</a>

<!-- External -->
<a href="https://example.com" target="_blank" rel="noopener">External Link</a>
```

### Images
```html
<img src="/media/diagram.png" 
     alt="Description" 
     loading="lazy">
```

### Call-to-Action Boxes
```html
<div class="notification is-info is-light">
    <p><strong>Need help?</strong> Check our <a href="/faq/">FAQ</a></p>
</div>
```

---

## Customization Examples

### Custom Hero Color

Create: `templates/flatpages/custom_hero.html`

```django
{% extends "base.html" %}

{% block content %}
    <section class="hero is-medium is-primary mb-5">
        <div class="hero-body">
            <div class="container has-text-centered">
                <h1 class="title is-2">{{ flatpage.title }}</h1>
            </div>
        </div>
    </section>
    
    <div class="box">
        <article class="content">
            {{ flatpage.content|safe }}
        </article>
    </div>
{% endblock %}
```

Then in admin: **Template name:** `flatpages/custom_hero.html`

### Full-Width Layout

```django
{% extends "base.html" %}

{% block content %}
    <section class="hero is-fullheight is-link">
        <div class="hero-body">
            <div class="container">
                <h1 class="title is-1">{{ flatpage.title }}</h1>
                <div class="content is-large has-text-light">
                    {{ flatpage.content|safe }}
                </div>
            </div>
        </div>
    </section>
{% endblock %}
```

### Two-Column Layout

```django
{% extends "base.html" %}

{% block content %}
    <h1 class="title is-3 mb-5">{{ flatpage.title }}</h1>
    
    <div class="columns">
        <div class="column is-8">
            <div class="box">
                <article class="content">
                    {{ flatpage.content|safe }}
                </article>
            </div>
        </div>
        <div class="column is-4">
            <div class="box">
                <h2 class="title is-5">Related Links</h2>
                <aside class="menu">
                    <ul class="menu-list">
                        <li><a href="/about/">About</a></li>
                        <li><a href="/faq/">FAQ</a></li>
                    </ul>
                </aside>
            </div>
        </div>
    </div>
{% endblock %}
```

---

## Styling Content

### Bulma Classes for Content

```html
<!-- Notifications -->
<div class="notification is-info">Info message</div>
<div class="notification is-success">Success message</div>
<div class="notification is-warning">Warning message</div>
<div class="notification is-danger">Error message</div>

<!-- Messages -->
<article class="message is-info">
    <div class="message-header">
        <p>Note</p>
    </div>
    <div class="message-body">
        Important information here.
    </div>
</article>

<!-- Buttons -->
<a href="/signup/" class="button is-primary">Sign Up</a>
<a href="/login/" class="button is-link">Log In</a>

<!-- Tags -->
<span class="tag is-info">Version 2.0</span>
<span class="tag is-success">New</span>

<!-- Progress -->
<progress class="progress is-primary" value="75" max="100">75%</progress>
```

---

## Troubleshooting

### Hero Not Showing
```django
{# Make sure extends is first line #}
{% extends "base.html" %}

{# Make sure hero is in content block #}
{% block content %}
    <section class="hero">...</section>
{% endblock %}
```