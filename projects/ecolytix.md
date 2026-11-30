---
layout: default
title: Ecolytix
nav_title: Ecolytix
nav_order: 1
description: Machine learning and geospatial image analysis for forestry and fire detection.
---

<div class="project-hero project-hero-ecolytix">
  <p class="eyebrow">Machine learning · Geospatial analysis</p>
  <h1>Ecolytix</h1>
  <p class="project-lede">Environmental monitoring through multispectral imagery, semantic segmentation, and image classification.</p>
  <div class="project-actions">
    <a class="button button-primary" href="https://github.com/iancullinane06/EcoLytix">View repository <span aria-hidden="true">↗</span></a>
    <span class="project-status">BT Young Scientist &amp; Technology Exhibition project</span>
  </div>
</div>

## Overview

Ecolytix explores how machine-learning models can turn aerial and multispectral
image data into practical environmental insight. The project has two main
directions: locating plant species at pixel level and identifying images that
contain forest fires.

## Capabilities

<div class="feature-grid">
  <section>
    <span class="feature-number">01 /</span>
    <h3>Species segmentation</h3>
    <p>DeepLabV3+ experiments segment rhododendron from multispectral forestry scans and produce useful geographic masks.</p>
  </section>
  <section>
    <span class="feature-number">02 /</span>
    <h3>Forest-fire classification</h3>
    <p>Fine-tuned ResNet-50 and ResNet-101 models classify the presence of forest fires, with experiments focused on reducing overfitting.</p>
  </section>
  <section>
    <span class="feature-number">03 /</span>
    <h3>Image alignment</h3>
    <p>Feature alignment and mosaic workflows combine separate captures into more useful datasets and visual outputs.</p>
  </section>
  <section>
    <span class="feature-number">04 /</span>
    <h3>Geospatial output</h3>
    <p>Rasterio, GeoPandas, Shapely, and Fiona support multispectral TIFF processing and shapefile generation.</p>
  </section>
</div>

## Technical approach

The segmentation work uses aerial imagery with six colour bands and evolves from
early pixel-statistics experiments into model-based segmentation. The goal is
not simply to label pixels, but to produce masks and geographic boundaries that
can support forestry analysis.

The classification side compares transfer-learning approaches for forest-fire
recognition. Initial work used pretrained networks, while later development
expanded the data pipeline and evaluated model behaviour beyond training
accuracy.

## Stack

<ul class="tag-list tag-list-large">
  <li>Python</li><li>TensorFlow</li><li>Keras</li><li>PyTorch</li>
  <li>OpenCV</li><li>Rasterio</li><li>GeoPandas</li><li>Shapely</li>
</ul>

## Project direction

Future work could improve fire detection through segmentation, strengthen
evaluation across different image conditions, and package the most reliable
analysis workflows into a focused desktop or web tool.
