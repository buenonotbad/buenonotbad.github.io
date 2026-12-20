---
layout: page
title: Crowd Dynamics as a B-Spline Surface
description: Agent-based simulation plotted as a live B-spline surface · individual project · UCLA, 2021–22
img: assets/img/projects/3D_visualization_space_activity/crowd_dynamics_cover.jpg
importance: 4
category: Simulation
related_publications: false
---

Individual academic project @ UCLA · Fall 2021 <br>
**Tools** · Unity · C#

{% comment %} editted {% endcomment %}

<div class="row">
    <div class="col-sm-9 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/3D_visualization_space_activity/crowd_dynamics_cover.png" caption="The live map of the crowd." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

_The Flux of Form_ uses 3D visualization to make a complex dynamic system readable. Pedestrians, delivery robots and transformable platforms share
one site, and each reacts to the others. An
agent-based simulation in Unity runs the system, and a B-spline surface over the site plots its state as it changes. The surface works like a
function plot over the plan: its heigh ($f(x)$) is crowd density beneath it and is recomputed every frame, so the flow of people can be read
directly from the changing form.

### The simulation

The site is the former Mircrosoft Square (now Peacock Place) across from Staples Center (now Crypto.com Arena) in downtown Los Angeles, used for temporary events and exhibitions. It is split into four zones and
built from static and transformable platforms. Three kinds of agents share it:

- **Pedestrians** enter the site, walk to random destinations and may hang around. Every so often a pedestrian calls a delivery robot, and when a
  new event appears, each pedestrian decides whether it is interested.<br>
- **Delivery robots** wait at the factory for a call. The nearest available robot is sent out, or a new one is spawned if none is free.<br>
- **Transformable platforms** The moved platform bridges and changes the terrain, and
  a hot-zone event spawns on it that draws interested pedestrians in.<br>

<div class="row">
    <div class="col-sm-8 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/3D_visualization_space_activity/annotation.jpg" caption="Annotated scene. Small boxes are delivery robots: black while waiting, white while delivering, red on approach, cyan on return" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Function approximation: A 'roof' that follows the crowd

The surface is spanned by B-spline curves whose control points sit above the site. At a controllable density, each control point reads the density of people
beneath it and the curve is interpolated again at an adjustable resolution. The surface approximates the function mapping spatial position to density of the crowd.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/section_1.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/section_2.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/section_3.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Sections through the roof: the spline form shifts as the crowd moves between zones</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/v25_heat_a.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/v25_heat_b.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">two samples, colored by density</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include video.liquid path="https://www.youtube.com/embed/jdIL1NXVumQ" class="img-fluid rounded z-depth-1" caption="Version 2.0: louver roof" width="100%" height="400" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include video.liquid path="https://www.youtube.com/embed/KgPnK0vyc6U" class="img-fluid rounded z-depth-1" caption="Version 2.5: openness and color by density" width="100%" height="400" %}
    </div>
</div>
