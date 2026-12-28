---
layout: about
title: About
permalink: /
subtitle: Undergraduate Research Assistant

profile:
  align: left
  image: profpic.jpeg
  image_circular: true # crops the image to make it circular
  more_info: >
    <div><i class="fas fa-fw fa-location-dot" aria-hidden="true"></i> Austin, TX</div>
    <div><i class="fas fa-fw fa-building-columns" aria-hidden="true"></i> University of Texas at Austin</div>
    <div><i class="fas fa-fw fa-envelope" aria-hidden="true"></i> <a href="mailto:mkg2448@my.utexas.edu">Email</a></div>
    <div><i class="fab fa-fw fa-linkedin" aria-hidden="true"></i> <a href="https://www.linkedin.com/in/maddie-gerard/">LinkedIn</a></div>
    <div><i class="ai ai-orcid ai-fw" aria-hidden="true"></i> <a href="https://orcid.org/0009-0007-3225-2543">ORCID</a></div>

# Add images under assets/img/about/ and list them here.
photos: []
# - image: /assets/img/about/photo.jpg
#   alt: A descriptive summary of the photo
#   caption: Optional caption
---

I am an Undergraduate Research Assistant at the University of Texas at Austin, where I am pursuing a Bachelor of Science in Astronomy and Physics. 

Under the mentorship of Dr. Steven Finkelstein and Dr. Sebastian Gomez, I am studying supernovae, host environments, dust, and high-redshift galaxies. Outside of research, I am incredibly passionate about working with young women in STEM, and I serve as a mentor for UT's Women in Natural Sciences program.

In my free time, I love spending time outside, going to concerts, making music, and reading sci-fi novels!

{% if page.photos and page.photos.size > 0 %}
<section class="about-photo-section" aria-labelledby="about-photos-heading">
  <h2 id="about-photos-heading">Photos</h2>
  <div class="about-photo-grid">
    {% for photo in page.photos %}
    <figure class="about-photo">
      <img src="{{ photo.image | relative_url }}" alt="{{ photo.alt | escape }}" loading="lazy" decoding="async">
      {% if photo.caption %}
      <figcaption>{{ photo.caption | escape }}</figcaption>
      {% endif %}
    </figure>
    {% endfor %}
  </div>
</section>
<style>
  .about-photo-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
  }

  .about-photo {
    margin: 0;
  }

  .about-photo img {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    border-radius: 0.5rem;
  }

  .about-photo figcaption {
    margin-top: 0.4rem;
    font-size: 0.9rem;
  }

  @media (max-width: 700px) {
    .about-photo-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 480px) {
    .about-photo-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
{% endif %}
