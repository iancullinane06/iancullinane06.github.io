---
layout: default
title: Zenith
nav_title: Zenith
nav_order: 2
description: A hand-controlled 3D desktop viewer for STL meshes and OpenRocket designs.
---

<div class="project-hero project-hero-zenith">
  <p class="eyebrow">Computer vision · 3D interaction</p>
  <h1>Zenith</h1>
  <p class="project-lede">A desktop 3D viewer that lets you rotate, pan, zoom, slice, and inspect rocket models with natural hand gestures.</p>
  <div class="project-actions">
    <a class="button button-primary" href="https://github.com/iancullinane06/Zenith">View repository <span aria-hidden="true">↗</span></a>
    <span class="project-status">Python desktop application</span>
  </div>
</div>

## Overview

Zenith combines webcam hand tracking, calibrated gesture classification, and
VTK rendering. It can load standard STL files or generate navigable geometry
from OpenRocket `.ork` designs, giving rocket designs an interactive inspection
tool without requiring a full CAD workflow.

## Capabilities

<div class="feature-grid">
  <section>
    <span class="feature-number">01</span>
    <h3>Hand-controlled viewing</h3>
    <p>Move one or two tracked hands to rotate, pan, and zoom. Gesture stability and smoothing settings tune the response to different cameras.</p>
  </section>
  <section>
    <span class="feature-number">02</span>
    <h3>OpenRocket import</h3>
    <p>Read supported body tubes, nose cones, rings, bulkheads, motor tubes, and fin sets directly from OpenRocket design archives.</p>
  </section>
  <section>
    <span class="feature-number">03</span>
    <h3>Interactive slicing</h3>
    <p>Inspect models with movable XY, XZ, and ZY cutting planes that follow model rotation without changing the source file.</p>
  </section>
  <section>
    <span class="feature-number">04</span>
    <h3>Model presentation</h3>
    <p>Control component colours, reduce large meshes, reset the camera, and export clean PNG views from the desktop interface.</p>
  </section>
</div>

## Interaction design

The application separates tracking from rendering so a slow camera frame does
not build up a command queue. A three-pose classifier distinguishes open, pinch,
and fist gestures. Movement is engaged only after stable matching updates, which
reduces accidental actions caused by tracking noise.

Mouse orbit, pan, and zoom remain available when no camera or calibration is
present.

## Stack

<ul class="tag-list tag-list-large">
  <li>Python 3.11</li><li>MediaPipe</li><li>VTK</li><li>PySide / Qt</li>
  <li>OpenCV</li><li>scikit-learn</li><li>NumPy</li>
</ul>

## Architecture

Application modules live in the `zenith/` package, with the desktop interface,
model-loading logic, tracking worker, renderer, and calibration workflow kept
separate. Unit tests cover the supporting logic, while local models and
calibration data stay outside the source history.
