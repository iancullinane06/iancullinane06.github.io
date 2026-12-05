---
layout: notes
title: Impedance and mechanical-electrical analogies
nav_title: Impedance and analogies
nav_order: 4
---
{% raw %}

# Topics

- Mechanical impedance and mobility
- Electrical impedance
- Series RLC and mass-spring-damper models
- Force-voltage and force-current analogies
- Multi-domain energy variables

# Impedance concept

Impedance is a frequency-domain ratio of an effort variable to a flow or motion variable. It turns differential equations into algebraic expressions for sinusoidal steady state.

For the phasor convention $e^{j\omega t}$,

$$
j=\sqrt{-1}.
$$

The real part associated with a passive loss element represents average energy dissipation; imaginary parts represent reversible storage.

# Mechanical impedance

For the velocity $\dot{x}$, define mechanical impedance by

$$
Z_m(j\omega)=\frac{\hat F}{\hat V}.
$$

The phasor relations for the three elementary linear mechanical elements are:

| Element | Force law | Impedance $F/V$ |
| --- | --- | --- |
| Mass | $F=m\dot v$ | $j\omega m$ |
| Viscous damper | $F=bv$ | $b$ |
| Spring | $F=kx=k v/(j\omega)$ | $k/(j\omega)=-jk/\omega$ |

For a series force-sharing mass-spring-damper idealisation,

$$
Z_m(j\omega)=b+j\omega m+\frac{k}{j\omega}
=b+j\left(\omega m-\frac{k}{\omega}\right).
$$

The inverse is mechanical mobility or admittance:

$$
Y_m(j\omega)=\frac{\hat V}{\hat F}=\frac{1}{Z_m(j\omega)}.
$$

If displacement rather than velocity is used as the output,

$$
\frac{\hat F}{\hat X}=k-m\omega^2+j\omega b.
$$

This ratio is sometimes called dynamic stiffness.

At resonance, the reactive terms cancel:

$$
\omega m-\frac{k}{\omega}=0
\quad\Rightarrow\quad
\omega_r=\sqrt{\frac{k}{m}}.
$$

# Electrical impedance

Voltage is effort and current is flow for an electrical impedance:

$$
Z_e(j\omega)=\frac{\hat V_e}{\hat I}.
$$

For ideal lumped elements:

$$
Z_R=R,\qquad Z_L=j\omega L,\qquad Z_C=\frac{1}{j\omega C}.
$$

The series RLC impedance is

$$
Z_{\rm RLC}=R+j\omega L+\frac{1}{j\omega C}
=R+j\left(\omega L-\frac{1}{\omega C}\right).
$$

Series resonance occurs when

$$
\omega_0L=\frac{1}{\omega_0C},
\qquad
\omega_0=\frac{1}{\sqrt{LC}}.
$$

# Canonical mechanical-electrical mapping

There are two common consistent analogies. The mapping must be kept consistent throughout a network; mixing the two produces incorrect circuit topologies.

## Force-voltage analogy

| Mechanical variable or element | Electrical analogue |
| --- | --- |
| Force $F$ | Voltage $V_e$ |
| Velocity $v$ | Current $i$ |
| Mass $m$ | Inductance $L$ |
| Viscous coefficient $b$ | Resistance $R$ |
| Compliance $1/k$ | Capacitance $C$ |
| Displacement $x=\int v\,{\rm d}t$ | Charge $q=\int i\,{\rm d}t$ |

The correspondence follows by matching

$$
m\ddot{x}+b\dot{x}+kx=F
$$

to

$$
L\ddot{q}+R\dot{q}+\frac{1}{C}q=V_e.
$$

Therefore $C_{\rm electrical}=1/k_{\rm mechanical}$ under this convention.

## Force-current or mobility analogy

An alternative mapping uses force as current and velocity as voltage:

| Mechanical | Electrical analogue |
| --- | --- |
| Force $F$ | Current $i$ |
| Velocity $v$ | Voltage $V_e$ |
| Mass $m$ | Capacitance $C$ |
| Damper $b$ | Conductance $1/R$ |
| Stiffness $k$ | Inverse inductance $1/L$ |

This analogy preserves parallel/series network connections differently and is especially useful when mobility, rather than mechanical impedance, is the natural ratio.

# Energy correspondence

For the force-voltage analogy,

$$
U_m^{\rm kinetic}=\frac12mv^2
\quad\leftrightarrow\quad
U_e^{\rm magnetic}=\frac12Li^2,
$$

$$
U_m^{\rm spring}=\frac12kx^2
\quad\leftrightarrow\quad
U_e^{\rm electric}=\frac12\frac{q^2}{C},
$$

and

$$
bv^2
\quad\leftrightarrow\quad
Ri^2
$$

are corresponding instantaneous dissipated-power terms.

# Source and response conventions

The frequency-response equation depends on which quantity is regarded as the input.

For force-to-velocity:

$$
\frac{\hat V}{\hat F}=Y_m(j\omega)
=\frac{1}{b+j(\omega m-k/\omega)}.
$$

For force-to-displacement:

$$
\frac{\hat X}{\hat F}
=\frac{1}{j\omega Z_m(j\omega)}.
$$

For the dual electrical variables, the series RLC current is

$$
\hat I=\frac{\hat V_e}{Z_{\rm RLC}(j\omega)}.
$$

# Parallel electrical resonator

A parallel RLC circuit is not the direct force-voltage analogue of a series mechanical oscillator, but it is governed by the same sort of second-order dynamics after choosing voltage or current as the state.

For a parallel circuit driven by a current source,

$$
C\frac{{\rm d}v_e}{{\rm d}t}+\frac{v_e}{R}
+\frac{1}{L}\int v_e\,{\rm d}t=i_s(t).
$$

Differentiating, for a differentiable input, gives

$$
C\ddot v_e+\frac{1}{R}\dot v_e+\frac{1}{L}v_e=\dot i_s(t).
$$

This illustrates why state-variable choice matters: the same topology can appear as a different transfer function depending on the chosen input and output.

# Coupled oscillators

For two coupled masses with displacements $\mathbf x=[x_1,x_2]^{\mathsf T}$,

$$
\mathbf M\ddot{\mathbf x}+\mathbf B\dot{\mathbf x}+\mathbf K\mathbf x=\mathbf f(t).
$$

With no damping, the free-mode ansatz $\mathbf x=\boldsymbol\phi e^{j\omega t}$ gives the generalised eigenvalue problem

$$
(\mathbf K-\omega^2\mathbf M)\boldsymbol\phi=0.
$$

Each eigenvalue gives a natural frequency and each eigenvector gives a mode shape. Electrical coupled resonators have the same matrix form with inductance, resistance, and inverse-capacitance matrices taking the inertia, damping, and stiffness roles.

# Practical checks

1. Keep force and velocity or voltage and current as conjugate power variables.
2. Verify dimensions: $Fv$ and $V_ei$ both have units of watts.
3. Confirm low- and high-frequency limits.
4. Use the same analogy convention throughout a network.
5. Check that ideal reactive elements exchange stored energy, while resistive or damping elements give nonnegative average dissipated power.

{% endraw %}
