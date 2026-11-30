---
layout: default
title: Artemis II simulations
nav_title: Artemis II simulations
nav_order: 3
description: Two-dimensional flow, nozzle, and ascent simulations inspired by Artemis II.
---

<div class="project-hero project-hero-artemis">
  <p class="eyebrow">CFD · Aerospace simulation</p>
  <h1>Artemis II simulations</h1>
  <p class="project-lede">A collection of Python models for studying rocket ascent, aerodynamic drag, wake formation, and compressible flow.</p>
  <div class="project-actions">
    <a class="button button-primary" href="https://github.com/iancullinane06/Fluid-Syms-Artemis-II">View repository <span aria-hidden="true">↗</span></a>
    <span class="project-status">Experimental educational simulations</span>
  </div>
</div>

## Overview

The project contains three related simulations: a rocket-frame flow visualiser,
a converging-diverging nozzle model, and a one-dimensional ascent and drag
comparison. The shared solver and visualisation code connects numerical methods
with animation and analysis rather than treating each as an isolated plot.

## Simulation set

<div class="feature-grid">
  <section>
    <span class="feature-number">01</span>
    <h3>Rocket flow</h3>
    <p>An Artemis-inspired rocket scenario updates the relative freestream around a moving body and renders flow, wake, pressure, and drag behaviour.</p>
  </section>
  <section>
    <span class="feature-number">02</span>
    <h3>Nozzle flow</h3>
    <p>A compressible converging-diverging nozzle case visualises Mach, pressure, density, and temperature structure.</p>
  </section>
  <section>
    <span class="feature-number">03</span>
    <h3>Ascent and drag</h3>
    <p>A standalone one-dimensional model compares ascent behaviour and drag estimates against atmospheric models.</p>
  </section>
  <section>
    <span class="feature-number">04</span>
    <h3>Shared solver</h3>
    <p>Incompressible projection and compressible finite-volume branches share geometry, dynamics, and output helpers.</p>
  </section>
</div>

## Numerical methods

The incompressible branch uses semi-Lagrangian advection, iterative diffusion,
and a pressure-projection step. The compressible branch advances conservative
Euler variables with CFL-limited timesteps and HLLC or Rusanov interface fluxes.
Directional boundary conditions keep the inlet and outlet tied to the changing
rocket-frame freestream.

For obstacle handling, the incompressible model reconstructs near-wall flow
while the compressible model resets obstacle cells to wall-constrained
thermodynamic states. These approaches are intended as transparent prototypes
for visual and comparative study.

## Outputs

Simulations can generate animated MP4 or GIF output, along with multi-panel
visualisations for flow fields and thermodynamic quantities.

## Stack

<ul class="tag-list tag-list-large">
  <li>Python 3.10+</li><li>NumPy</li><li>SciPy</li><li>Matplotlib</li>
  <li>Seaborn</li><li>FFmpeg</li>
</ul>
