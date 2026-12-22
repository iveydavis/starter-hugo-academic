---
title: Radio + optical stellar observations
summary: I've written a variety of codes for identifying transients in optical and radio data, in both dedicated and archival datasets, with a focus on identifying stellar flares and associated radio emission. I've also been highly involved in instrument development and commissioning for this science. Read more about it here!
draft: false
featured: true
show_date: false
tags:
- Science
categories:
- Science


---

The bulk of my multiwavelength characterization of stars has been done through optical photometry and at radio wavelengths (below 100MHz and between 2--4 GHz). I am currently working on analysis of coordinated observations of T Tauri stars done with the VLA, ATCA, TESS, and APO. You can learn more about my completed work here.



### Flarescope + OVRO-LWA

The majority of my thesis was dedicated to designing, commissioning, and automating [Flarescope](/flarescope), a high precision optical photometry instrument. I designed this instrument with the explicit purpose of doing coordinated observations of nearby, solar-type stars with the Owens Valley Radio Observatory Long Wavelength Array. In addition to the instrumentation I did for both Flarescope and the OVRO-LWA, I developed code for tracking sources in unstable iono-/atmospheric conditions and extracting light curves and dynamic spectra. You can find this code [here](https://github.com/iveydavis/astro_toolbox/blob/main/vis_lc_extraction.py), read the design and performance of the coordinated system [here](https://scixplorer.org/abs/2025ApJ...993...82D/abstract), and read the science done with the first year of coordinated observing [here](https://scixplorer.org/abs/2026ApJ..1005..126D/abstract).

### TESS + VLASS

While commissioning Flarescope, I worked on archival data from the VLA Sky Survey and TESS. I identified radio emission from superflaring solar-type stars, finding a preference for the stars producing the most highly-energetic flares to produce radio emission in a shallow survey like VLASS. This led to the identification of electron cyclotron maser emission from at least one such star and may point towards a stellar analog of the solar phenomena where the brightest bursts from the Sun ~1 GHz are ECME rather than gyrosynchrotron. The [paper can be read here](https://scixplorer.org/abs/2026ApJ..1001..143D/abstract) and [the flare identification code I wrote for the TESS data can be accessed here](https://github.com/iveydavis/flare_id).
