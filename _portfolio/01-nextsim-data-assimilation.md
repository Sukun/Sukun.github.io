---
title: "Ensemble Data Assimilation for Arctic Sea Ice Forecasting (neXtSIM / DASIM II)"
excerpt: "Building the ensemble Kalman filter forecasting system for a next-generation Lagrangian sea ice model, now feeding operational Arctic forecasts.<br/>"
collection: portfolio
---

**Role:** Primary developer — ensemble forecast system development  
**Host:** Nansen Environmental and Remote Sensing Center (NERSC), Bergen, Norway  
**Project:** DASIM II — *Data Assimilation in a new-generation sea ice model* (2019–2022)

## Overview

I led the development of the ensemble forecasting system for **neXtSIM**, a novel Lagrangian sea ice model. The goal was to bring rigorous ensemble data assimilation to a model whose moving, deforming mesh makes conventional assimilation methods difficult to apply.

## Contributions

- **Ensemble design:** Characterized how the neXtSIM ensemble responds to uncertainty in surface wind forcing and sea-ice cohesion. Through statistical analysis of ice-drift trajectories, I showed that perturbing these two sources generates an ensemble with sufficient spread to support meaningful data assimilation.
- **Assimilation:** Implemented the **Ensemble Kalman Filter (EnKF)** within the Lagrangian neXtSIM ensemble system, ingesting real-time satellite sea-ice observations.
- **Impact:** The system significantly improved winter sea-ice thickness, concentration, and extent, and now provides the ensemble forecasting framework for the operational neXtSIM system used within the EU Copernicus Marine Service.

**Key publication:** Cheng et al. (2023), *The Cryosphere* — [10.5194/tc-17-1735-2023](https://doi.org/10.5194/tc-17-1735-2023)
