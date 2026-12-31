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
activities:
- title: Mentorship
  description: I have served as a mentor for UT Austin's Women in Natural Sciences program for three years. As a mentor, I have worked with astronomy, physics, math, and computer science students, preparing them for research careers by hosting advising hours, study sessions, career panels, and outreach events.
  image: /assets/gallery/IMG_2831.jpg
#   alt: A brief description of the photo
  caption: 2026-2027 WINS Mentees at UT's Party on the Plaza
  mentees:
  - Hannah Gordon (Computer Science, 2026-2027)
  - Iris Kim (Physics, 2026-2027)
  - Mansi Patel (Computer Science, 2026-2027)
  - Sydney Parlevliet (Astronomy & Physics, 2026-2027)
  - Taarika Udayakumaran (Computer Science, 2026-2027)
  - Akshara Bommi Reddy (Astronomy & Physics, 2025-2026)
  - Sri Vidya Komaragiri (Computer Science & Physics, 2025-2026)
  - Medha Shah (Astronomy & Physics, 2025-2026)
  - Amy Choi (Mathematics, 2024-2025)
  - Jordis Magness (2024-2025)
  - Nikki Rissell (2024-2025)
  - Kate Sur (Mathematics, Current WINS Mentor, 2024-2025)
  - Maddie Wells (Astronomy & Physics, 2024-2025)
---

{% if page.activities and page.activities.size > 0 %}
<div class="outreach-activities">
  {% for activity in page.activities %}
  <article class="outreach-activity">
    <div class="outreach-activity-copy">
      <h2>{{ activity.title | escape }}</h2>
      <p>{{ activity.description | escape }}</p>
      {% if activity.mentees %}
      <p><strong>Students mentored:</strong></p>
      <ul>
        {% for mentee in activity.mentees %}
        <li>{{ mentee | escape }}</li>
        {% endfor %}
      </ul>
      {% endif %}
    </div>
    {% if activity.image %}
    <figure class="outreach-activity-figure">
      <img src="{{ activity.image | relative_url }}" alt="{{ activity.alt | default: activity.title | escape }}" loading="lazy" decoding="async">
      {% if activity.caption %}
      <figcaption>{{ activity.caption | escape }}</figcaption>
      {% endif %}
    </figure>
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

  .outreach-activity-figure {
    flex: 0 1 18rem;
    width: 100%;
    max-width: 18rem;
    margin: 0;
  }

  .outreach-activity-figure img {
    display: block;
    width: 100%;
    height: auto;
    object-fit: cover;
    border-radius: 0.5rem;
  }

  .outreach-activity-figure figcaption {
    margin-top: 0.4rem;
    font-size: 0.9rem;
  }

  .outreach-activity:nth-child(even) .outreach-activity-figure {
    order: -1;
  }

  @media (max-width: 600px) {
    .outreach-activity {
      flex-direction: column;
      gap: 0.75rem;
    }

    .outreach-activity-figure {
      flex: none;
      max-width: 100%;
    }
  }
</style>
{% endif %}
