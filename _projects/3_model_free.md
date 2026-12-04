---
layout: page
title: Feedback optimization and learning dynamics
description: Optimizing dynamical systems online from measurements, and the stability of learning dynamics in games.
img:
importance: 3
category:
related_publications: true # lists the papers named in the nocite tag below under "References"
---

Many control problems must be solved without an accurate model: the objective is available only through measurements, and the system can only be probed, not predicted. We study feedback optimization, in which an optimization algorithm runs in closed loop with the plant and steers it to an optimal operating point in real time. This includes stochastic plants, for which we establish a separation principle between optimization and noise attenuation, and zeroth-order optimization on manifolds.

A second focus is the stability of learning dynamics driven by non-conservative vector fields, such as those that arise when multiple agents learn in games.

{% nocite tang2026separation abdelgalil2026resetting abdelgalil2025manifolds ochoa2025nesterov %}
