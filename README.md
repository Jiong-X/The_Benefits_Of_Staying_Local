# Adaptive-Control-by-Modeling-Linearly-and-Acting-Locally
This repository contains data, model codes and figures for the project "The Benefits of Stay Local: Bounded Adaptive Control by Modeling Linearly and Acting Locally" by Jiong Xiao and Neil Bramley.


# Abstract
We present a novel experiment and perspective on human adaptive control. In our experiment, participants repeatedly adjust,
zero, one or two variables with the goal of controlling a third variable, targeting a moving reward region. Across tasks, we
vary the function that maps the control variables to the target variable, and use computational modeling to examine how
participants represent and solve the tasks. While broadly successful, we find evidence suggesting that participants fall back
on projecting a locally linear monotonic relationship, while also taking control actions that are conservative, preferring to
adjust one variable rather than both relative to their previous action. We suggest that this allows for robust performance even
when interacting with nonlinear non-monotonic functions.

# Task Interface
  <td><img src="./assets/Task Interface.png" width="750">
  </td>
  The task can be accessed here https://eco.ppls.ed.ac.uk/~s1915883/Experiment1/control_2025.html
  
# Demo Trajectory
Each heatmap corresponds to the action space for a certain generative function. The regions highlighted in yellow are actions that 
produce rewards at the given timestep. The locations of arrowheads represent the actions selected by the participant at 
the given timestep.
<table>
  <tr>
    <td><img src="./assets/linearsum.gif" width="250">
      <sub>Linear Sum</sub>    
    </td>
    <td><img src="./assets/expsum.gif" width="250">
      <sub>Exponential Sum</sub>
    </td>
    <td><img src="./assets/quadsum.gif" width="250">
      <sub>Quadratic Sum</sub>    
    </td>

  </tr>
  <tr>
    <td><img src="./assets/linearprod.gif" width="250">
      <sub>Linear Product</sub>
    </td>
    <td><img src="./assets/expprod.gif" width="250">
      <sub>Exponential Product</sub>
    </td>
    <td><img src="./assets/quadprod.gif" width="250">
      <sub>Quadratic Product</sub>
    </td>
  </tr>
</table>
