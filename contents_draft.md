# Flow Matching Walkthrough

This artifact presents the concepts and practice of flow matching models as a series of interactive demos.
The goal is to build up a clear and precise mental model of each piece of the flow matching theory:
what are the underlying mathematical functions and their types,
how the continuous marginal velocity field and its associated ODE are defined,
and the way in which we approximate these continuous functions with discrete (stochastic) training and ODE solvers.
However; we do not dive into the flow matching correctness proofs, and simply present the proof statements and intuition.

In part 1, we describe the **problem setup**: the distributions that give data samples $x$ and noise samples $\epsilon$,
the "schedule" functions that connect sampled $x$ and $\epsilon$ into curves,
and the goal of flow matching: constructing a velocity field that allows predicting data samples $x$ from noise samples $\epsilon$.
In part 2, we describe the **marginal velocity field**: the solution to the said goal,
defined as a probability-weighted average of the velocities of curves passing through each point in the field.
Finally, part 3 describes **training**: how we approximate the loss from stochastic velocity samples,
and how certain distributions may be easier or harder to fit.

# Table of Contents

## Part 1: Problem Setup

<!-- Note bold/italic just for markdown clarity and not verbatim formatting for the HTML. The bold parts should appear as links similar to those in the top bar. -->

**Data and Curves:** The data distributions, schedule functions, and curves connecting data samples $x$ and noise samples $\epsilon$.

*Demo:* 2D point clouds connected by curves.

**The Goal:** a velocity field that turns the noise distribution into the data distribution.  <!-- Handwavey; trying to strike correct balance for table of contents when nothing has been taught yet -->

*Demo:* Example exact velocity field, for illustration.

## Part 2: Marginal Velocity Field

**The Marginal Velocity Field:** Average the velocities of all curves through a point.

*Demo:* Average of curves' velocities $v_t$ and data values $x$.

**The Claim:** The marginal velocity field is the field we want to reconstruct the data distribution.

*Demo:* The distribution of data points $x$ given by solving the marginal velocity field starting from noise samples $\epsilon$
empirically matches the underlying data distribution.
<!-- Don't have to mention the intermediate p_t here -->

**Euler's Method:** Solving the ODE in steps (the reader may skip this).

*Demo:* Numerical error varies with the number of steps $K$.

## Part 3: Training

**The Loss:** Learning the marginal velocity field $v$ from stochastic velocity samples $v_t$ .

*Demo:* Least-squares fit from a set of velocity samples $v_t$.

**The Network:** The learned $v_\theta$ field, trained live.

*Demo:* Training a 2D flow-matching network.

**Hard to Fit:** Network capacity and "watersheds" (our term for locations where the velocity field rapidly "flips").

*Demos:* Training multiple 2D flow-matching networks with different distributions and network parameters, inspecting a watershed in detail.
