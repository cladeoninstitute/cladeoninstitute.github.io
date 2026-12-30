---
layout: page
title: Research
lede: Basic science on how hosts and microbes live together, and how those partnerships came to be.
permalink: /research/
---

## Research areas

- **Ecology**: how environment, behavior, and interactions between species, including hosts and their microbes, shape living communities.
- **Evolution**: how species and their partnerships originate and change over deep time.
- **Symbiosis**: how close partnerships between species form, persist, and shape both partners.

## Projects

{% for p in site.data.projects %}
### {{ p.title }}

{% if p.image != "" and p.image %}
<img class="project-img" src="{{ '/assets/img/photos/' | append: p.image | relative_url }}" alt="{{ p.image_alt }}" loading="lazy" width="800" height="500">
{% endif %}

{{ p.summary }}
{% if p.people != "" %}<br>*People:* {{ p.people }}{% endif %}
{% if p.link != "" %}<br>[More &rarr;]({{ p.link }}){% endif %}
{% endfor %}

<!-- Edit projects in _data/projects.yml -->
