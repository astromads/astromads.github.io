---
title: Dust Evolution
description: 
published: true
importance: 2
category: research
<!-- img: /assets/img/projects/spectra_animation.gif -->
image_side: right
tags:
  - Dust
  - Galaxy Evolution
links:
  - label: URF Poster
    url: https://docs.google.com/presentation/d/1bsjZ_4hg1RnJD7R61IhQthY0dzEfOHJv/edit?usp=sharing&ouid=102857769889716145349&rtpof=true&sd=true
---
Dust fundamentally shapes how we observe galaxies by absorbing, scattering, and re-emitting starlight in a process called **attenuation**. Dust attenuation is not universal, and models based on nearby galaxies often fail to explain observations of galaxies in the early universe. Until recently, direct measurements of dust attenuation beyond redshift z≈3 were not possible, but the **James Webb Space Telescope (JWST)** has changed this, enabling us to observe Balmer emission lines (Hα, Hβ) in distant galaxies. 

Using JWST photometry and spectroscopy, I selected a sample of **star-forming galaxies at 2 < z < 7**, spanning the peak epoch of star formation when dust was most consequential. To ensure a clean sample, I built an MCMC emission-line fitting pipeline to simultaneously fit Balmer and forbidden lines, extract their signal-to-noise ratios (SNR), and measure their line fluxes. Using Bayesian Analysis of Galaxies for Physical Inference and Parameter EStimation (BAGPIPES), I am measuring the stellar masses, star formation rates, attenuation, and metallicities of the galaxies in my sample. I am currently working with the **Texas Advanced Computing Center [(TACC)](https://tacc.utexas.edu/)** to apply my code to my full 965-galaxy sample so I can construct well-constrained attenuation curves across cosmic time. These measurements will test the predictions of dust evolution models and help us understand how dust evolves in high-redshift galaxies.

I am working on this project with Dr. Steven Finkelstein as a member of his [Galaxy Evolution Vertically Integrated Projects (GEVIP)](https://astrosteven.github.io/gevip/) program.
