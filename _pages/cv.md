---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

A summary of my education, experience, and academic activity. [Download the CV as PDF](/files/SukunCheng_CV.pdf). My full publication list is available on [Google Scholar](https://scholar.google.com/citations?user=v0MCVPoAAAAJ&hl=zh-CN).

Education
======
* **Ph.D. in Civil Engineering** (focus: polar ocean wave & sea ice dynamics), Clarkson University, USA, 2018
  * Advisor: Prof. Hayley H. Shen
  * Full research assistantship throughout
* **M.E. in Aeronautics & Astronautics Engineering** (Aircraft Design; Computational Fluid Dynamics), Fudan University, China, 2013
  * Advisor: Prof. Aiming Yang
* **B.S. in Mathematics & Applied Mathematics**, China University of Petroleum (East China), China, 2009

Professional Experience
======
* **Strategic Research Scientist**, *August 2024 – Present*
  * National Centre for Earth Observation (NCEO), University of Reading, UK
  * Main researcher in the evaluation of global ocean reanalysis products (GLOREN) with ECMWF, UK Met Office, Mercator Ocean, and CMCC, focusing on AMOC and subpolar ocean–ice interaction; first-author AMOC paper submitted to *Ocean Science*
  * Develop AI-enhanced smoothing methods (ORACS) to recover reanalysis skill in data-sparse eras
  * Data-driven analysis of coupled carbon–water cycle processes (CPEO), integrating GRACE and MODIS observations

* **Xinghai Associate Professor (talent recruitment appointment)**, Navigation College, *April 2023 – July 2024*
  * Dalian Maritime University, Dalian, China
  * Designed the framework and experimental protocols for a coastal ocean dynamics monitoring platform; formulated national-level research funding proposals
  * Supervised undergraduate capstone projects applying CNNs to maritime object classification from radar and optical imagery

* **Research completion and career transition**, *May 2022 – March 2023*
  * Completed revisions of research manuscripts following the end of my NERSC contract in April 2022, while seeking my next position.

* **Postdoctoral Researcher**, *January 2019 – April 2022*
  * Nansen Environmental and Remote Sensing Center (NERSC), Bergen, Norway
  * Primary developer of the neXtSIM ensemble data assimilation system (DASIM II project); implemented the Ensemble Kalman Filter for a Lagrangian sea-ice model and assimilated OSI-SAF sea ice concentration and CS2SMOS sea ice thickness; used unassimilated drift observations for independent validation
  * Flagship result published in *The Cryosphere* (2023)

* **Postdoctoral Researcher**, *May – November 2018*
  * Clarkson University, USA
  * Calibrated viscoelastic wave-in-ice models against three independent field-campaign and satellite datasets, informing the WAVEWATCH III IC3 sea-ice module
  * Contributed to the EU Horizon 2020 LS-WICE laboratory experiments on wave propagation and wave loads on floating structures in ice

Research Areas
======
* Sea ice modelling and ocean wave–sea ice interactions
* Marginal ice zone processes and wave-in-ice attenuation
* Ensemble data assimilation (EnKF) for Arctic sea ice
* Ocean reanalysis evaluation and coupled ocean–ice processes

Technical Skills
======
* **Numerical Modelling:** neXtSIM (Lagrangian sea ice), WAVEWATCH III (spectral wave), NEMO (ocean GCM), OpenFOAM (CFD)
* **Data Assimilation & Statistics:** Ensemble Kalman Filter, uncertainty quantification, time-series analysis
* **Data Science & ML:** Python (Scikit-Learn, PyTorch), CNNs, statistical modeling
* **Geospatial & EO:** Satellite remote sensing (GRACE, MODIS, CryoSat, Sentinel), NetCDF/HDF5, Xarray, GeoPandas
* **Computing:** HPC/SLURM, Linux/Shell, Git; MATLAB, Fortran, C/C++
* **Languages:** Mandarin (native), English (fluent)

Publications
======
18 peer-reviewed journal articles in total, plus one first-author manuscript under review; selected publications are listed below.
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Selected Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Teaching & Mentoring
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Academic Service
======
* **Peer reviewer** for 10+ journals, including *The Cryosphere*, *Journal of Geophysical Research: Oceans*, *Ocean Modelling*, *Frontiers in Marine Science*, *Acta Oceanologica Sinica*, and *Journal of Oceanology and Limnology*
* **Research Excellence Framework (REF)** internal assessment reviewer, University of Reading (3 outputs annually, 2024 – present)
* **Professional memberships:** American Geophysical Union (AGU), European Geosciences Union (EGU), Bjerknes Centre for Climate Research
