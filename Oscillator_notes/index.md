---
layout: notes
title: Harmonic oscillators
---

# Harmonic oscillator notes

The harmonic oscillator is a model for any system whose restoring force is proportional to displacement and whose motion near a stable equilibrium is approximately linear. The same mathematics describes mass-spring systems, RLC circuits, small pendulum motion, molecular vibrations, resonators, filters, and control-system modes.

## Note sequence

1. [Free oscillators and core concepts]({{ '/Oscillator_notes/Free_Oscillators.html' | relative_url }})  
   Equilibrium, Hooke's law, natural frequency, phase, energy, normalisation, and the undamped solution.
2. [Damped and forced response]({{ '/Oscillator_notes/Damped_and_Forced.html' | relative_url }})  
   Damping regimes, quality factor, forcing, resonance, transient and steady-state response, and power.
3. [Laplace transforms and transfer functions]({{ '/Oscillator_notes/Laplace_and_Transfer_Functions.html' | relative_url }})  
   Initial conditions, poles, impulse response, step response, transfer functions, and stability.
4. [Impedance and mechanical-electrical analogies]({{ '/Oscillator_notes/Impedance_and_Analogies.html' | relative_url }})  
   Mechanical and electrical impedance, series RLC systems, mobility, energy variables, and mapping between domains.

## The standard second-order model

With displacement $x(t)$, mass $m$, viscous damping $b$, stiffness $k$, and applied force $f(t)$,

$$
m\ddot{x}+b\dot{x}+kx=f(t).
$$

Dividing by $m$ gives

$$
\ddot{x}+2\zeta\omega_n\dot{x}+\omega_n^2x=\frac{f(t)}{m},
\qquad
\omega_n=\sqrt{\frac{k}{m}},
\qquad
\zeta=\frac{b}{2\sqrt{km}}.
$$

The undamped equation $\zeta=0$ is the simple harmonic oscillator. Real structures and circuits also contain damping, forcing, constraints, and sometimes nonlinear stiffness. The linear model is most reliable for small perturbations about equilibrium.

## Essential frequency quantities

| Symbol | Meaning | Units |
| --- | --- | --- |
| $\omega_n$ | Undamped natural angular frequency | rad/s |
| $f_n$ | Natural frequency, $\omega_n/(2\pi)$ | Hz |
| $\omega_d$ | Damped natural angular frequency | rad/s |
| $\zeta$ | Damping ratio | dimensionless |
| $Q$ | Quality factor, approximately $1/(2\zeta)$ for a lightly damped resonator | dimensionless |
| $\tau$ | Envelope time constant, $1/(\zeta\omega_n)$ | s |

## Domain checklist

| Question | Most useful representation |
| --- | --- |
| What is the motion for given initial displacement and velocity? | Time-domain homogeneous solution |
| What happens after sinusoidal forcing has settled? | Phasors and frequency-response function |
| How do forcing and initial conditions combine? | Laplace transform |
| Which frequencies are passed, rejected, or amplified? | Bode magnitude and phase |
| How do mechanical and electrical systems correspond? | Transfer function or impedance analogy |

