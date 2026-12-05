---
layout: notes
title: Damped and forced response
nav_title: Damped and forced
nav_order: 2
---
{% raw %}

# Topics

- Viscous damping regimes
- Quality factor and decay
- Forced harmonic response
- Resonance and phase
- Transients and driven energy

# Damped oscillator

Linear viscous damping produces a force $-b\dot{x}$. The free equation is

$$
m\ddot{x}+b\dot{x}+kx=0
\quad\Longleftrightarrow\quad
\ddot{x}+2\zeta\omega_n\dot{x}+\omega_n^2x=0.
$$

Here

$$
\omega_n=\sqrt{\frac{k}{m}},
\qquad
\zeta=\frac{b}{2\sqrt{km}}.
$$

The characteristic roots are

$$
r_{1,2}=-\zeta\omega_n\pm\omega_n\sqrt{\zeta^2-1}.
$$

# Damping regimes

## Underdamped: $0<\zeta<1$

The system oscillates with a decaying envelope:

$$
x_h(t)=e^{-\zeta\omega_nt}
\left[C_1\cos(\omega_dt)+C_2\sin(\omega_dt)\right],
$$

where

$$
\omega_d=\omega_n\sqrt{1-\zeta^2}.
$$

For initial displacement $x_0$ and velocity $v_0$,

$$
C_1=x_0,
\qquad
C_2=\frac{v_0+\zeta\omega_nx_0}{\omega_d}.
$$

The amplitude envelope time constant is

$$
\tau=\frac{1}{\zeta\omega_n}=\frac{2m}{b}.
$$

## Critically damped: $\zeta=1$

$$
x_h(t)=(C_1+C_2t)e^{-\omega_nt}.
$$

Critical damping gives the fastest return to equilibrium without overshoot for the standard second-order oscillator.

## Overdamped: $\zeta>1$

$$
x_h(t)=C_1e^{r_1t}+C_2e^{r_2t},
$$

with both roots real and negative. There is no oscillation, and the slow root normally dominates late in the response.

# Quality factor and logarithmic decrement

For light damping, the quality factor is

$$
Q=\frac{1}{2\zeta}=\frac{\sqrt{km}}{b}.
$$

It measures stored energy relative to energy dissipated per cycle. More precisely for the weakly damped amplitude envelope,

$$
\frac{E(t+\text{one cycle})}{E(t)}\approx e^{-2\pi/Q}.
$$

The logarithmic decrement between successive same-direction peaks is

$$
\delta=\ln\left(\frac{x_n}{x_{n+1}}\right)
=\frac{2\pi\zeta}{\sqrt{1-\zeta^2}}.
$$

Thus

$$
\zeta=\frac{\delta}{\sqrt{4\pi^2+\delta^2}}.
$$

# Sinusoidally forced response

Consider

$$
m\ddot{x}+b\dot{x}+kx=F_0\cos(\omega t).
$$

Write the steady-state response as $x_{\rm ss}=X\cos(\omega t-\phi)$. Its amplitude and phase are

$$
X=\frac{F_0}{\sqrt{(k-m\omega^2)^2+(b\omega)^2}},
$$

$$
\phi=\tan^{-1}\left(\frac{b\omega}{k-m\omega^2}\right),
$$

with the phase selected by the quadrant of the denominator. In normalised form,

$$
\frac{X}{F_0/k}
=\frac{1}{\sqrt{(1-r^2)^2+(2\zeta r)^2}},
\qquad
r=\frac{\omega}{\omega_n}.
$$

## Frequency limits

- At low frequency, $m\omega^2\ll k$, and the response is nearly static: $X\approx F_0/k$.
- At $\omega=\omega_n$, the spring and inertia terms cancel in the phasor equation; $X=F_0/(b\omega_n)$ and the phase lag is $90^\circ$.
- At high frequency, inertia dominates and $X\approx F_0/(m\omega^2)$, with a phase lag approaching $180^\circ$.

# Resonance

The displacement-amplitude peak occurs at

$$
\omega_r=\omega_n\sqrt{1-2\zeta^2},
\qquad 0\le\zeta<\frac{1}{\sqrt2}.
$$

For light damping, $\omega_r\approx\omega_n$. At resonance,

$$
X_{\rm peak}\approx\frac{QF_0}{k}.
$$

Other quantities peak at different frequencies: velocity and absorbed power peak at $\omega_n$, while displacement peaks below $\omega_n$. It is therefore important to state which response is resonant.

# Complex or phasor form

Using $f(t)=\operatorname{Re}\{\hat F e^{j\omega t}\}$ and $x(t)=\operatorname{Re}\{\hat X e^{j\omega t}\}$,

$$
(k-m\omega^2+j\omega b)\hat X=\hat F.
$$

Hence the displacement frequency-response function is

$$
H_x(j\omega)=\frac{\hat X}{\hat F}
=\frac{1}{k-m\omega^2+j\omega b}.
$$

Its magnitude gives the displacement amplitude per unit force and its argument is the phase of displacement relative to force.

# Transient plus steady state

The complete response is

$$
x(t)=x_h(t)+x_{\rm ss}(t).
$$

The homogeneous term carries the initial-condition response and decays in a stable damped system. The particular term remains while forcing is present. For design, the steady-state amplitude alone is not enough if the load is switched rapidly or the startup transient must be limited.

At exact resonance with no damping, the forced equation

$$
\ddot{x}+\omega_n^2x=\frac{F_0}{m}\cos(\omega_nt)
$$

has a secular term

$$
x_p(t)=\frac{F_0}{2m\omega_n}t\sin(\omega_nt).
$$

The envelope grows linearly in the ideal undamped model until material nonlinearity, damping, or a finite forcing interval becomes important.

# Power and energy under sinusoidal forcing

Instantaneous input power is $p(t)=f(t)\dot{x}(t)$. Over one steady-state cycle, the average absorbed power is

$$
\overline P=\frac12 F_0^2\operatorname{Re}\{Y(j\omega)\},
$$

where $Y(j\omega)=1/Z_m(j\omega)$ is mechanical mobility when velocity is the output. For force-drive damping,

$$
\overline P
=\frac12 b\omega^2X^2
=\frac12\,\frac{b\omega^2F_0^2}
{(k-m\omega^2)^2+(b\omega)^2}.
$$

At steady state, average supplied power equals average dissipated power because the stored energy returns to the same value after each cycle.

# Bandwidth

For light damping, near resonance the half-power points of displacement or force-to-velocity response satisfy

$$
\Delta\omega\approx\frac{\omega_n}{Q}=2\zeta\omega_n.
$$

Thus high-$Q$ systems resonate strongly but respond over a narrow frequency band, while low-$Q$ systems have broader, less selective response.

{% endraw %}
