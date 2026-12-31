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
  description: I have served as a mentor for UT Austin's [Women in Natural Sciences (WINS)](https://wins.cns.utexas.edu/) program for three years. As a mentor, I have worked with astronomy, physics, math, and computer science students, preparing them for research careers by hosting advising hours, study sessions, career panels, and outreach events.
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

- title: Student Life
  description: I work in the College of Natural Sciences’ [Office of Student Life, Recruitment, and Special Programs](https://cns.utexas.edu/info-undergraduate-students/communities-experience/student-life), where I serve as the representative for the Department of Physics, Math, and Astronomy. A major component of my job is meeting with donors to discuss the importance of our ongoing research and encouraging them to support the college financially. I also work with local elementary schools to bring STEM events to their campuses and help host STEM Girl Day, which brings thousands of K-8 students to UT to participate in hands-on STEM activities.
  image: /assets/gallery/IMG_8262.jpg
  caption: Serving at the 2026 STEM Girl Day hosted by [WiSTEM](https://womeninstem.utexas.edu/)

- title: Open Nights at the Loines Observatory
  description: During my time at the Maria Mitchell Association, I led multiple public observing nights a week at the [Loines Observatory](https://www.mariamitchell.org/loines-observatory) that reached hundreds of island visitors and residents. I taught audiences about the life and work of America’s first woman astronomer, Maria Mitchell, showed visitors how to identify constellations, and operated a historic 8-inch Alvan Clark refractor and a modern 24-inch research telescope.
  image: /assets/gallery/IMG_7600.jpg
  caption: Sunset at the Loines Observatory
---

{% if page.activities and page.activities.size > 0 %}
<div class="outreach-activities">
  {% for activity in page.activities %}
  <article class="outreach-activity">
    <div class="outreach-activity-copy">
      <h2>{{ activity.title | escape }}</h2>
      {{ activity.description | markdownify }}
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
      <figcaption>{{ activity.caption | markdownify }}</figcaption>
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

  .outreach-activity-figure figcaption p {
    margin: 0;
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
