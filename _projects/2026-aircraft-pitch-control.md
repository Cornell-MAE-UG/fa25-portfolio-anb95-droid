---
layout: project
title: "Aircraft Pitch Control - MAE 3260"
description: "Aircraft dynamics, turbulence modeling, and feedback control"
technologies: [MATLAB, System Dynamics, State-Space Modeling]
image: /assets/images/pitch_control_block_diagram.png
---

# Pondering about Practical Pitch Control

## Project Overview

For MAE 3260 (System Dynamics), my partner and I investigated aircraft pitch control and the effects of atmospheric turbulence on aircraft dynamics.

Our project explored how elevator deflection influences aircraft pitch and how feedback control can be used to compensate for atmospheric disturbances.

## My Contributions

- Researched the Dryden Spectral Model to represent atmospheric turbulence.
- Modified the aircraft governing equations to incorporate vertical gust disturbances.
- Developed a multiple-input, single-output state-space model.
- Created a closed-loop block diagram illustrating pitch control and disturbance rejection.

## Turbulence Modeling

The Dryden Spectral Model was used to represent vertical turbulence by transforming white noise into a correlated gust disturbance.

<p style="text-align: center; margin: 24px 0;">
  <img src="{{ '/assets/images/Dryden_filter_block_diagram.png' | relative_url }}" alt="Dryden Filter" style="width: 100%; max-width: 600px; height: auto; display: block; margin: 0 auto;">
</p>

<p style="text-align: center; font-size: 14px; font-style: italic; color: #666;">
  Figure 1. Dryden turbulence shaping filter.
</p>

## State-Space Model

The aircraft governing equations were modified to incorporate vertical turbulence as an additional disturbance input.

<p style="text-align: center; margin: 24px 0;">
  <img src="{{ '/assets/images/State_space_model.png' | relative_url }}" alt="State-Space Model" style="width: 100%; max-width: 600px; height: auto; display: block; margin: 0 auto;">
</p>

<p style="text-align: center; font-size: 14px; font-style: italic; color: #666;">
  Figure 2. Modified aircraft state-space representation.
</p>

## Closed-Loop Pitch Control

A closed-loop feedback system was developed conceptually to illustrate how elevator deflection can be adjusted in response to atmospheric disturbances.

<p style="text-align: center; margin: 24px 0;">
  <img src="{{ '/assets/images/pitch_control_block_diagram.png' | relative_url }}" alt="Pitch Control Diagram" style="width: 100%; max-width: 600px; height: auto; display: block; margin: 0 auto;">
</p>

<p style="text-align: center; font-size: 14px; font-style: italic; color: #666;">
  Figure 3. Closed-loop aircraft pitch control system with vertical turbulence.
</p>

## Frequency Response

Our group also analyzed the aircraft's frequency response using transfer functions and Bode plots generated in MATLAB.

<p style="text-align: center; margin: 24px 0;">
  <img src="{{ '/assets/images/bode_plots.png' | relative_url }}" alt="Bode Plots" style="width: 100%; max-width: 600px; height: auto; display: block; margin: 0 auto;">
</p>

<p style="text-align: center; font-size: 14px; font-style: italic; color: #666;">
  Figure 4. Aircraft frequency response.
</p>

## Engineering Concepts Applied

- Ordinary differential equations
- Transfer functions
- State-space modeling
- Bode plots
- Feedback control
- Disturbance rejection

## Project Outcomes

This project provided insight into how aircraft dynamics can be mathematically modeled and how feedback control can be used to maintain desired flight conditions in the presence of atmospheric turbulence.
