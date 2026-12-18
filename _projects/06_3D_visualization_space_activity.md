---
layout: page
title: Crowd Dynamics as a B-Spline Surface
description: Agent-based simulation plotted as a live B-spline surface · individual project · UCLA, 2021–22
img: assets/img/projects/3D_visualization_space_activity/crowd_dynamics_cover.jpg
importance: 4
category: Simulation
related_publications: false
---

Individual academic project @ UCLA · Fall 2021 – Winter 2022<br>
**Tools** · Unity · C#, written from scratch

{% comment %} portfolio project; videos from Youtube {% endcomment %}

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/3D_visualization_space_activity/crowd_dynamics_cover.png" caption="The roof as a live map of the crowd: louvers rise and turn red where people gather" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

_The Flux of Form_ uses 3D visualization to make a complex dynamic system readable. Pedestrians, delivery robots and transformable platforms share
one site, and each reacts to the others. An
agent-based simulation in Unity runs the system, and a B-spline surface over the site plots its state as it changes. The surface works like a
function plot over the plan: its heigh ($f(x)$) is crowd density beneath it and is recomputed every frame, so the flow of people can be read
directly from the changing form.

### The simulation

The site is a plaza beside the Staples Center in downtown Los Angeles, used for temporary events and exhibitions. It is split into four zones and
built from static and transformable platforms. Three kinds of agents share it:

- **Pedestrians** enter the site, walk to random destinations and may hang around. Every so often a pedestrian calls a delivery robot, and when a
  new event appears, each pedestrian decides whether it is interested.
- **Delivery robots** wait at the factory for a call. The nearest available robot is sent out, or a new one is spawned if none is free.
- **Transformable platforms** The moved platform bridges and changes the terrain, and
  a hot-zone event spawns on it that draws interested pedestrians in.

<div class="row">
    <div class="col-sm-8 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/3D_visualization_space_activity/annotation.jpg" caption="Annotated scene. Small boxes are delivery robots: black while waiting, white while delivering, red on approach, cyan on return" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### A roof that follows the crowd

The surface is spanned by B-spline curves whose control points sit above the site, one set per curve. Each control point reads the density of people
beneath it and moves up or down, and the curve is interpolated again at an adjustable resolution. The roof rises where people gather and drops where
the plaza empties.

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
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include video.liquid path="https://player.vimeo.com/video/662159377" class="img-fluid rounded z-depth-1" caption="Version 1.0: the spline curves" width="100%" height="400" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include video.liquid path="https://player.vimeo.com/video/662371677" class="img-fluid rounded z-depth-1" caption="Version 1.0: simulation" width="100%" height="400" %}
    </div>
</div>

### Reading density from the roof

In later versions, the curves carry a surface of louvers, patched between them like a sweep and rebuilt every frame.

- **Version 2.0** adds the louver roof.
- **Version 2.5** turns height into openness. The louvers start half open to the sun; as the density under and around them rises or falls, they rotate
  to open or close. A color map marks where the crowd gathers, and the shadows on the ground follow: thin stripes when the louvers open parallel to
  the sunlight, wide patches when they close.
- **Version 3.0** makes the louvers respond to the angle and orbit of the sun. Clicking any louver plots its position over time (red), its first
  derivative (blue), which reads as the population flow, and its second derivative (yellow), which reads as the shift of people's interest in that
  area.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/v25_heat_a.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/v25_heat_b.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Version 2.5: the same plaza at two moments, colored by crowd density</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include video.liquid path="https://player.vimeo.com/video/667437966" class="img-fluid rounded z-depth-1" caption="Version 2.0: louver roof" width="100%" height="400" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include video.liquid path="https://player.vimeo.com/video/668631590" class="img-fluid rounded z-depth-1" caption="Version 2.5: openness and color by density" width="100%" height="400" %}
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/v3_graph_a.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3D_visualization_space_activity/v3_graph_b.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Version 3.0: the graph of a selected louver, with its position (red), flow (blue) and shift of interest (yellow)</div>

{% include video.liquid path="https://player.vimeo.com/video/673092394" class="img-fluid rounded z-depth-1" caption="Version 3.0: response to the sun's orbit and the louver graph" width="100%" height="400" %}
