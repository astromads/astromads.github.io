---
layout: page
title: Research
permalink: /research/
description:
nav: true
nav_order: 1
horizontal: false
---

{% assign research_projects = site.projects | sort: "importance" %}
{% for project in research_projects %}
  <div style="display: flex; flex-wrap: wrap; align-items: flex-start; gap: 1.5rem; border: 1px solid var(--global-divider-color, #ccc); border-radius: 0.75rem; padding: 1rem; margin-bottom: 1.5rem;">
    {% if project.image_side == "left" and project.img %}
      <img src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" style="flex: 0 1 30rem; width: 100%; max-width: 30rem; height: auto;">
    {% endif %}
    <div style="flex: 1 1 18rem; min-width: 0; text-align: justify;">
      <h2>{{ project.title | escape }}</h2>
      <p>{{ project.description | escape }}</p>
      {% if project.tags %}
        <p><strong>Keywords:</strong>
          {% for tag in project.tags %}
            {{ tag | escape }}{% unless forloop.last %} ·{% endunless %}
          {% endfor %}
        </p>
      {% endif %}
      {{ project.content }}
    </div>
    {% if project.image_side != "left" and project.img %}
      <img src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" style="flex: 0 1 30rem; width: 100%; max-width: 30rem; height: auto;">
    {% endif %}
    {% if project.links %}
      <nav class="research-project-links" aria-label="Links for {{ project.title | escape }}">
        {% for link in project.links %}
          <a class="research-project-link" href="{{ link.url | escape }}">{{ link.label | escape }}</a>
        {% endfor %}
      </nav>
    {% endif %}
  </div>
{% endfor %}

<style>
  .research-project-links {
    display: flex;
    flex: 0 0 100%;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .research-project-link {
    display: inline-block;
    padding: 0.3rem 0.65rem;
    border: 1px solid var(--global-theme-color, currentColor);
    border-radius: 0.35rem;
    color: var(--global-theme-color, currentColor);
    font-size: 0.9rem;
    line-height: 1.4;
    text-decoration: none;
  }

  .research-project-link:hover,
  .research-project-link:focus-visible {
    color: var(--global-bg-color, #fff);
    background: var(--global-theme-color, currentColor);
    text-decoration: none;
  }
</style>
