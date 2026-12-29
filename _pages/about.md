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

# Add image files under assets/gallery/ and list them here.
photos:
- image: /assets/gallery/IMG_4206.jpg
  alt: Observing at McDonald Observatory
  caption: Observing on the 2.7m at McDonald Observatory
- image: /assets/gallery/IMG_1460.PNG
  alt: UTTEX research group
  caption: UTTEX Research Group 2026
- image: /assets/gallery/IMG_0843.jpg
  alt: Presenting astronomy research
  caption: Presenting at AAS 247
- image: /assets/gallery/IMG_0535.JPG
  alt: 2026 Student Distinction Awards
  caption: 2026 Dean's Distinction in Research
- image: /assets/gallery/IMG_7749.jpg
  alt: Observing at the Loines Observatory
  caption: Public Nights at the Loines Observatory
- image: /assets/gallery/IMG_4009.PNG
  alt: GEVIP Research Group
  caption: GEVIP program 2026
- image: /assets/gallery/IMG_0831.jpg
  alt: Dust Attenuation Across Cosmic Time poster presentation
  caption: UT's Undergraduate Research Forum 2026
- image: /assets/gallery/IMG_1054.jpg
  alt: College of Natural Science's Student Life Office 2026
  caption: College of Natural Science's Student Life Office 2026
- image: /assets/gallery/IMG_2033.JPG
  alt: Presenting research to high school students
  caption: Presenting research to high school students with WiSTEM
---

I am an Undergraduate Research Assistant at the University of Texas at Austin, where I am pursuing a Bachelor of Science in Astronomy and Physics. 

Under the mentorship of Dr. Steven Finkelstein and Dr. Sebastian Gomez, I am studying supernovae, host environments, dust, and high-redshift galaxies. Outside of research, I am incredibly passionate about working with young women in STEM, and I serve as a mentor for UT's Women in Natural Sciences program.

In my free time, I love spending time outside, going to concerts, making music, and reading sci-fi novels!

{% if page.photos and page.photos.size > 0 %}
<section class="about-photo-section" aria-label="Photo gallery">
  <div class="about-photo-grid">
    {% for photo in page.photos %}
    <figure class="about-photo" tabindex="0">
      <img src="{{ photo.image | relative_url }}" alt="{{ photo.alt | escape }}" loading="lazy" decoding="async">
      {% if photo.caption %}
      <figcaption>{{ photo.caption | escape }}</figcaption>
      {% endif %}
    </figure>
    {% endfor %}
  </div>
</section>
<style>
  .about-photo-section {
    clear: both;
    margin: 2rem auto 0;
  }

  .about-photo-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
  }

  .about-photo {
    position: relative;
    aspect-ratio: 4 / 3;
    margin: 0;
    overflow: hidden;
    border-radius: 0.5rem;
  }

  .about-photo img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: filter 180ms ease;
  }

  .about-photo figcaption {
    position: absolute;
    right: 0;
    bottom: 0;
    left: 0;
    padding: 2rem 0.75rem 0.75rem;
    color: #fff;
    font-size: 0.9rem;
    line-height: 1.3;
    background: linear-gradient(transparent, rgb(0 0 0 / 75%));
    opacity: 0;
    visibility: hidden;
    transform: translateY(0.25rem);
    transition: opacity 180ms ease, transform 180ms ease, visibility 180ms;
  }

  .about-photo:hover img,
  .about-photo:focus img {
    filter: brightness(0.55);
  }

  .about-photo:hover figcaption,
  .about-photo:focus figcaption {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
  }

  .about-photo:focus-visible {
    outline: 3px solid currentColor;
    outline-offset: 3px;
  }

  @media (hover: none) {
    .about-photo img {
      filter: brightness(0.75);
    }

    .about-photo figcaption {
      opacity: 1;
      visibility: visible;
      transform: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .about-photo img,
    .about-photo figcaption {
      transition: none;
    }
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
