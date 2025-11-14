# cube_slam_Detector

Reproduction skeleton for *CubeSLAM: Monocular 3D Object SLAM* (Yang & Scherer, ICRA/TRO 2019).  
This repo contains Python implementations of the single-image cuboid proposal/generation and scoring pipeline for fast experimentation, and a C++ skeleton for integrating object factors into a g2o-based bundle adjuster (eg. ORB-SLAM2).

**Important:** This is a reproduction / implementation skeleton inspired by the paper:
Shichao Yang and Sebastian Scherer, "CubeSLAM: Monocular 3D Object SLAM", IEEE Transactions on Robotics, 2019. :contentReference[oaicite:1]{index=1}

## What’s included
- `code/cuboid/` — VP sampling, 2D corner generation, scoring (Python).
- `code/detectors/` — wrapper to run YOLO (or any 2D detector) and produce 2D boxes.
- `code/slam/` — C++ skeleton for adding object-camera & object-point factors to a g2o BA.
- `report/` — full 5–7 page report in Markdown and PDF.
- scripts to run a single-image test and a multi-view pipeline.

## Quick start (single-image cuboid detection)
1. Create virtualenv and install:
