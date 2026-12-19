---
title: "Ensemble Data Assimilation for Arctic Sea Ice Forecasting (neXtSIM / DASIM II)"
excerpt: "Developing and evaluating ensemble data assimilation for a Lagrangian sea ice model on a moving adaptive mesh.<br/>"
collection: portfolio
---

**Role:** Primary developer — ensemble forecast system development  
**Host:** Nansen Environmental and Remote Sensing Center (NERSC), Bergen, Norway  
**Project:** DASIM II — *Data Assimilation in a new-generation sea ice model* (2019–2022)

## Overview

I was the primary developer of the ensemble forecasting system for **neXtSIM**, a novel Lagrangian sea ice model. The goal was to bring rigorous ensemble data assimilation to a model whose moving, deforming mesh makes conventional assimilation methods difficult to apply.

## Contributions

- **Ensemble design:** Characterized how the neXtSIM ensemble responds to uncertainty in surface wind forcing and sea-ice cohesion. Through statistical analysis of ice-drift trajectories, I showed that perturbing these two sources generates an ensemble with sufficient spread to support meaningful data assimilation.
- **Assimilation:** Implemented the **deterministic Ensemble Kalman Filter (DEnKF)** within the Lagrangian neXtSIM ensemble system, assimilating OSI-SAF concentration and CS2SMOS thickness observations through a fixed reference mesh.
- **Evaluation:** Compared 40-member experiments with a free-run ensemble for winter 2019–2020, assessed concentration and thickness against the assimilated products, and validated drift against unassimilated OSI-SAF observations. The work provides a research basis for future operational implementation.

**Key publication:** Cheng et al. (2023), *The Cryosphere* — [10.5194/tc-17-1735-2023](https://doi.org/10.5194/tc-17-1735-2023)
