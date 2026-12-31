---
layout: page
title: Outreach
permalink: /outreach/
description:
nav: true
nav_order: 2
display_categories: [work, fun]
horizontal: false

# Add photos under assets/img/outreach/ and list each activity here.
activities: []
# - title: Activity title
#   description: A short description of the activity.
#   image: /assets/img/outreach/activity-photo.jpg
#   alt: A brief description of the photo
---

{% if page.activities and page.activities.size > 0 %}
<div class="outreach-activities">
  {% for activity in page.activities %}
  <article class="outreach-activity">
    <div class="outreach-activity-copy">
      <h2>{{ activity.title | escape }}</h2>
      <p>{{ activity.description | escape }}</p>
    </div>
    {% if activity.image %}
    <img class="outreach-activity-image" src="{{ activity.image | relative_url }}" alt="{{ activity.alt | default: activity.title | escape }}" loading="lazy" decoding="async">
    {% endif %}
  </article>
  {% endfor %}
</div>

<style>
  .outreach-activities {
    display: grid;
    gap: 2rem;
  }

  .outreach-activity {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 1.5rem;
  }

  .outreach-activity-copy {
    flex: 1 1 0;
    min-width: 0;
  }

  .outreach-activity-copy h2 {
    margin-top: 0;
  }

  .outreach-activity-image {
    flex: 0 1 18rem;
    width: 100%;
    max-width: 18rem;
    height: auto;
    object-fit: cover;
    border-radius: 0.5rem;
  }

  .outreach-activity:nth-child(even) .outreach-activity-image {
    order: -1;
  }

  @media (max-width: 600px) {
    .outreach-activity {
      flex-direction: column;
      gap: 0.75rem;
    }

    .outreach-activity-image {
      flex: none;
      max-width: 100%;
    }
  }
</style>
{% endif %}
