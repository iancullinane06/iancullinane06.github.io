---
layout: notes
title: Free oscillators and core concepts
nav_title: Free oscillators
nav_order: 1
---
{% raw %}

# Topics

- Equilibrium and restoring force
- Simple harmonic motion
- Initial conditions and phase
- Energy of the oscillator
- Linearisation and quantum analogue

# Restoring force and equilibrium

A position $x_{\rm eq}$ is a stable equilibrium if a displacement creates a force directed back toward it. For a mass-spring system measured from equilibrium,

$$
F_{\rm spring}=-kx.
$$

Hooke's law and Newton's second law give

$$
m\ddot{x}=-kx,
\qquad
\ddot{x}+\omega_n^2x=0,
\qquad
\omega_n=\sqrt{\frac{k}{m}}.
$$

The natural period and frequency are

$$
T_n=\frac{2\pi}{\omega_n}=2\pi\sqrt{\frac{m}{k}},
\qquad
f_n=\frac{1}{2\pi}\sqrt{\frac{k}{m}}.
$$

Increasing $k$ raises the natural frequency; increasing $m$ lowers it.

# General free, undamped solution

The solution is equivalent to either trigonometric form

$$
x(t)=A\cos(\omega_nt)+B\sin(\omega_nt)
=C\cos(\omega_nt-\phi).
$$

For $x(0)=x_0$ and $\dot{x}(0)=v_0$,

$$
x(t)=x_0\cos(\omega_nt)+\frac{v_0}{\omega_n}\sin(\omega_nt).
$$

Its amplitude and phase are

$$
C=\sqrt{x_0^2+\left(\frac{v_0}{\omega_n}\right)^2},
\qquad
\phi=\tan^{-1}\left(\frac{v_0}{\omega_nx_0}\right),
$$

where $\phi$ must be selected in the correct quadrant. Thus initial conditions determine only amplitude and phase; they do not alter the natural frequency of a linear oscillator.

# Velocity, acceleration, and phase

Differentiating $x=C\cos(\omega_nt-\phi)$ gives

$$
\dot{x}=-C\omega_n\sin(\omega_nt-\phi),
\qquad
\ddot{x}=-C\omega_n^2\cos(\omega_nt-\phi)=-\omega_n^2x.
$$

Velocity is $90^\circ$ out of phase with displacement. Acceleration is proportional and opposite to displacement, which is the defining kinematic property of simple harmonic motion.

# Energy

For a spring-mass oscillator,

$$
E=K+U=\frac{1}{2}m\dot{x}^{\,2}+\frac{1}{2}kx^2.
$$

Substitution of the free solution shows

$$
E=\frac{1}{2}kC^2=\frac{1}{2}m\omega_n^2C^2.
$$

The total energy is constant in an undamped, unforced system. Maximum kinetic energy occurs at $x=0$, while maximum spring energy occurs at the turning points.

For systems with damping or external forcing,

$$
\frac{{\rm d}E}{{\rm d}t}
=-b\dot{x}^{\,2}+f(t)\dot{x}.
$$

The first term removes mechanical energy and the second is the instantaneous power supplied to the system.

# Displacement from an equilibrium point

Equilibrium is determined by the static balance of forces. If a constant force $F_0$ acts on a spring-mass system, set

$$
x_{\rm eq}=\frac{F_0}{k}.
$$

Writing $y=x-x_{\rm eq}$ removes the constant and gives the homogeneous equation

$$
m\ddot{y}+ky=0.
$$

This shift is important in practical systems because static loads change the equilibrium but not the linear natural frequency around it.

# Linearisation near equilibrium

For a particle with potential $V(x)$,

$$
m\ddot{x}=-\frac{{\rm d}V}{{\rm d}x}.
$$

At a stable equilibrium $x_{\rm eq}$, $V'(x_{\rm eq})=0$ and $V''(x_{\rm eq})>0$. With $y=x-x_{\rm eq}$, a Taylor expansion gives

$$
m\ddot{y}=-V''(x_{\rm eq})y+\mathcal O(y^2),
$$

so the small-motion model is

$$
\omega_n^2=\frac{V''(x_{\rm eq})}{m}.
$$

This is why oscillators appear throughout physics: almost any smooth stable potential is approximately quadratic near a minimum.

# Common oscillator examples

## Small-angle pendulum

For a point mass on a massless rod of length $\ell$,

$$
\ddot{\theta}+\frac{g}{\ell}\sin\theta=0.
$$

For $\lvert\theta\rvert\ll 1$, $\sin\theta\approx\theta$, giving

$$
\omega_n=\sqrt{\frac{g}{\ell}}.
$$

## Ideal LC circuit

For a charge $q$ in an ideal series LC circuit,

$$
L\ddot{q}+\frac{1}{C}q=0,
\qquad
\omega_n=\frac{1}{\sqrt{LC}}.
$$

The inductor plays the inertia role and the capacitor plays the stiffness role.

# Quantum harmonic oscillator

The corresponding quantum Hamiltonian is

$$
\hat H=\frac{\hat p^{\,2}}{2m}+\frac{1}{2}m\omega^2\hat x^{\,2}.
$$

Its energy levels are

$$
E_n=\hbar\omega\left(n+\frac{1}{2}\right),
\qquad n=0,1,2,\ldots
$$

and adjacent levels are separated by $\hbar\omega$. The nonzero ground-state energy $\tfrac12\hbar\omega$ follows from the uncertainty-principle-compatible kinetic and potential contributions.

{% endraw %}
