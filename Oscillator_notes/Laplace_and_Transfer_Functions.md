---
layout: notes
title: Laplace transforms and transfer functions
nav_title: Laplace transforms
nav_order: 3
---
{% raw %}

# Topics

- Transforming differential equations
- Initial-condition response
- Transfer functions and poles
- Impulse, step, and ramp response
- Stability and final values

# Laplace transform

For causal signals, the unilateral Laplace transform is

$$
\mathcal L\{x(t)\}=X(s)=\int_{0^-}^{\infty}x(t)e^{-st}\,{\rm d}t.
$$

Differentiation becomes algebra:

$$
\mathcal L\{\dot{x}\}=sX(s)-x(0^-),
$$

$$
\mathcal L\{\ddot{x}\}=s^2X(s)-sx(0^-)-\dot{x}(0^-).
$$

# Second-order oscillator in the Laplace domain

Transforming

$$
m\ddot{x}+b\dot{x}+kx=f(t)
$$

gives

$$
(ms^2+bs+k)X(s)
=F(s)+m(sx_0+v_0)+bx_0,
$$

for $x(0^-)=x_0$ and $\dot{x}(0^-)=v_0$. Therefore

$$
X(s)=
\underbrace{\frac{F(s)}{ms^2+bs+k}}_{\text{forced response}}
+
\underbrace{\frac{msx_0+mv_0+bx_0}{ms^2+bs+k}}_{\text{initial-condition response}}.
$$

The transformed response separates initial-state dynamics from the external input.

# Transfer function

With zero initial conditions, the force-to-displacement transfer function is

$$
H(s)=\frac{X(s)}{F(s)}
=\frac{1}{ms^2+bs+k}.
$$

Equivalently,

$$
H(s)=\frac{1/m}{s^2+2\zeta\omega_ns+\omega_n^2}.
$$

Useful related transfer functions are

$$
\frac{V(s)}{F(s)}=sH(s),
\qquad
\frac{A(s)}{F(s)}=s^2H(s),
$$

where $V(s)=sX(s)$ and $A(s)=s^2X(s)$ under zero initial conditions.

# Poles, damping, and impulse response

The poles are the roots of

$$
ms^2+bs+k=0.
$$

For the underdamped case,

$$
p_{1,2}=-\zeta\omega_n\pm j\omega_d,
\qquad
\omega_d=\omega_n\sqrt{1-\zeta^2}.
$$

The impulse $f(t)=\delta(t)$ has $F(s)=1$, so the displacement impulse response is

$$
h(t)=\frac{1}{m\omega_d}e^{-\zeta\omega_nt}\sin(\omega_dt),
\qquad 0<\zeta<1.
$$

The real part $-\zeta\omega_n$ sets decay and the imaginary part $\omega_d$ sets the oscillation frequency.

# Common inputs

| Input | $F(s)$ | Interpretation |
| --- | --- | --- |
| Unit impulse $\delta(t)$ | $1$ | Fundamental system response $h(t)$ |
| Unit step $u(t)$ | $1/s$ | Constant force switched on at $t=0$ |
| Ramp $t u(t)$ | $1/s^2$ | Force increasing linearly |
| Sine $\sin(\omega t)$ | $\omega/(s^2+\omega^2)$ | Sinusoidal forcing |
| Cosine $\cos(\omega t)$ | $s/(s^2+\omega^2)$ | Sinusoidal forcing |

For a unit step force, zero initial conditions give

$$
X(s)=\frac{1}{s(ms^2+bs+k)}.
$$

The final-value theorem, where applicable, gives

$$
\lim_{t\to\infty}x(t)=\lim_{s\to0}sX(s)=\frac{1}{k}.
$$

The damped system therefore settles to the static extension $1/k$.

# Time response from partial fractions

An arbitrary Laplace response can be expressed as

$$
X(s)=X_h(s)+X_p(s).
$$

The homogeneous denominator poles create natural modes. Input-dependent poles create particular responses. In the underdamped oscillator, complex-conjugate poles produce decaying sine and cosine terms, while real poles correspond to exponential transients.

For a series RLC circuit driven by a voltage source,

$$
\frac{Q(s)}{V(s)}
=\frac{1}{Ls^2+Rs+1/C}.
$$

Its pole geometry obeys the same rules after identifying $m\leftrightarrow L$, $b\leftrightarrow R$, and $k\leftrightarrow1/C$.

# Frequency response from a transfer function

For a stable linear system, its steady-state sinusoidal response follows from

$$
H(j\omega)=H(s)\big\rvert_{s=j\omega}.
$$

For the oscillator,

$$
H(j\omega)=\frac{1}{k-m\omega^2+j\omega b}.
$$

The output sinusoid has magnitude $\lvert H(j\omega)\rvert$ times the input magnitude and phase shifted by $\arg H(j\omega)$.

# Stability criteria

A continuous-time LTI system is bounded-input bounded-output stable if its transfer-function poles are in the open left half-plane:

$$
\operatorname{Re}(p_i)<0.
$$

The passive oscillator with $m>0$, $b>0$, and $k>0$ satisfies this requirement. If $b=0$, poles lie on the imaginary axis and the system is marginal rather than asymptotically stable. If $k<0$ in the simplified linear model, one pole lies in the right half-plane and equilibrium is unstable.

# Convolution and superposition

For zero initial conditions,

$$
x(t)=(h*f)(t)=\int_0^t h(t-\tau)f(\tau)\,{\rm d}\tau.
$$

This expresses the response to an arbitrary force as a weighted superposition of impulse responses. It is the time-domain counterpart of multiplication in the Laplace domain, $X(s)=H(s)F(s)$.

# Laplace-domain workflow

1. Write the differential equation and sign conventions.
2. Specify the initial displacement and velocity.
3. Transform the equation term by term.
4. Solve algebraically for $X(s)$.
5. Factor or complete the square in the denominator.
6. Use partial fractions and inverse-transform tables.
7. Check dimensions, static limits, initial values, and pole locations.

{% endraw %}
