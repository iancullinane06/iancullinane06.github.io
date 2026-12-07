---
layout: lecture
title: Thermodynamics Concepts and Equations
nav_title: Complete reference
nav_order: 30
---
{% raw %}

# Thermodynamics complete course reference

This document consolidates the definitions and working equations covered by the
23 thermodynamics lectures in this course, including statistical mechanics,
quantum models, real gases, phase transitions, cooling, and radiation. It is a
course reference, not a claim to list every result in all branches of
thermodynamics. Worked examples and derivations remain in the numbered
lectures; the dedicated
[thermodynamic cycles page](Thermodynamic_Cycles.html) contains the Carnot,
Otto, Diesel, Brayton, and Rankine cycle formulas.

The equations use **work done on the system as positive**, so $W_{\rm on}>0$
for compression and $Q>0$ for heat supplied to the system.

Notation is consistent with the lectures: $N$ is a particle count, $n_{\rm
mol}$ is an amount in moles, and density variables are labelled explicitly.

# Core concepts

## System, surroundings, and boundary

- An **isolated system** exchanges neither matter nor energy.
- A **closed system** exchanges energy but not matter.
- An **open system** exchanges both energy and matter.
- A **state variable** has a value fixed by the equilibrium state, such as $P$, $V$, $T$, $U$, $S$, $H$, $F$, and $G$.
- A **process quantity** depends on the path, especially heat $Q$ and work $W$.
- A **quasistatic process** proceeds through a sequence of near-equilibrium states. It is not necessarily reversible.
- A **reversible process** produces no entropy and can be reversed without leaving a change in the system or surroundings.
- An **extensive variable** scales with system size, such as $U$, $V$, $S$, and
  $N$. An **intensive variable** does not, such as $T$, $P$, and $\mu$.
- A **microstate** is one complete microscopic configuration. A **macrostate**
  is described by macroscopic quantities and generally corresponds to
  $\Omega$ microstates.

State variables have exact differentials, ${\rm d}U$ or ${\rm d}S$. Heat and work are inexact transfer increments, written $\delta Q$ and $\delta W$.

## Large-number counting

For $N$ independant two-state objects with $n$ in one of the two states, the
multiplicity is

$$
\Omega(N,n)=\binom{N}{n}=\frac{N!}{n!(N-n)!}.
$$

Stirling's approximation is

$$
\ln N!\simeq N\ln N-N
$$

for large $N$, with logarithmic corrections neglected.

## Equilibrium

A system is at thermodynamic equilibrium when temperature, pressure, and chemical composition have no macroscopic tendency to change. The equilibrium condition is set by the constraints:

| Constraint | Stable equilibrium criterion |
| --- | --- |
| Isolated system, fixed $U,V,N$ | $S$ is maximised |
| Fixed $T,V,N$ | $F$ is minimised |
| Fixed $T,P,N$ | $G$ is minimised |
| Fixed $S,V,N$ | $U$ is minimised |

# Equations of state

An equation of state relates equilibrium state variables.

## Ideal gas

$$
PV=Nk_{\rm B}T=n_{\rm mol}RT,
$$

where $n_{\rm mol}=N/N_{\rm A}$ and $R=N_{\rm A}k_{\rm B}$.

The total internal energy of a classical monatomic ideal gas is

$$
U=\frac32Nk_{\rm B}T.
$$

The historical gas laws are restrictions of the same equation of state:

$$
P\propto V^{-1}\quad(T\ \text{fixed}),
\qquad
V\propto T\quad(P\ \text{fixed}),
\qquad
P\propto T\quad(V\ \text{fixed}).
$$

Pressure is force per area, $P=F/A$.

## Real-gas correction

The van der Waals model is

$$
\left(P+a\frac{N^2}{V^2}\right)(V-Nb)=Nk_{\rm B}T.
$$

The $a$ term represents attractions, while $b$ accounts for excluded molecular volume.

The liquid-gas critical point of this model satisfies

$$
\left(\frac{\partial P}{\partial V}\right)_T=0,
\qquad
\left(\frac{\partial^2P}{\partial V^2}\right)_T=0.
$$

Solving these conditions gives

$$
V_c=3Nb,
\qquad
T_c=\frac{8a}{27k_{\rm B}b},
\qquad
P_c=\frac{a}{27b^2}.
$$

# Zeroth law and temperature

If two systems are separately in thermal equilibrium with a third system, they are in thermal equilibrium with each other. Temperature labels that equivalence class.

For a reversible thermometer or Carnot argument, absolute temperature is the scale that makes entropy transfer satisfy

$$
{\rm d}S=\frac{\delta Q_{\rm rev}}{T}.
$$

# First law: energy conservation

With work done on the system taken as positive,

$$
{\rm d}U=\delta Q+\delta W.
$$

For simple compressible pressure-volume work,

$$
\delta W_{\rm on}=-P_{\rm ext}\,{\rm d}V.
$$

Thus for a reversible path,

$$
{\rm d}U=\delta Q_{\rm rev}-P\,{\rm d}V.
$$

If work done by the system is instead positive, the first law appears as ${\rm d}U=\delta Q-\delta W_{\rm by}$; the physics is unchanged.

For finite changes,

$$
\Delta U=Q+W_{\rm on}.
$$

Over a complete cycle, $\Delta U=0$, so the net heat and work transfers balance.

# Heat capacity

Heat capacity is the heat input per temperature increment under specified constraints:

$$
C_V=\left(\frac{\delta Q}{\delta T}\right)_V
=\left(\frac{\partial U}{\partial T}\right)_V,
$$

$$
C_P=\left(\frac{\delta Q}{\delta T}\right)_P
=\left(\frac{\partial H}{\partial T}\right)_P.
$$

For an ideal gas,

$$
C_P-C_V=n_{\rm mol}R,
\qquad
\gamma=\frac{C_P}{C_V}.
$$

For reversible adiabatic ideal-gas compression or expansion,

$$
PV^\gamma=\text{constant},
\qquad
TV^{\gamma-1}=\text{constant},
\qquad
\frac{T_2}{T_1}=\left(\frac{V_1}{V_2}\right)^{\gamma-1}.
$$

## Thermal expansion and compressibility

The volume thermal-expansion coefficient and isothermal compressibility are

$$
\alpha=\frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P,
\qquad
\kappa_T=-\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T.
$$

For a stable material, $\kappa_T>0$. A general response identity is

$$
C_P-C_V=\frac{TV\alpha^2}{\kappa_T}.
$$

A state with $\kappa_T<0$ is mechanically unstable: pressure would decrease
when volume is compressed.

Specific heat capacity is heat capacity per unit mass,

$$
c=\frac{C}{m}.
$$

# Second law and entropy

The **Kelvin-Planck statement** says that no cyclic device can convert heat
from a single thermal reservoir entirely into work. The **Clausius
statement** says that no cyclic device can transfer heat from a colder body
to a hotter body with no other effect. The statements are equivalent.

The Clausius inequality states

$$
\oint\frac{\delta Q}{T}\le0.
$$

Equality holds for a reversible cycle. Entropy is a state function defined along a reversible path by

$$
{\rm d}S=\frac{\delta Q_{\rm rev}}{T}.
$$

For an irreversible process,

$$
{\rm d}S\ge\frac{\delta Q}{T},
$$

with equality only for a reversible change. The total entropy of an isolated system obeys

$$
\Delta S_{\rm universe}
=\Delta S_{\rm system}+\Delta S_{\rm surroundings}\ge0.
$$

For an ideal gas with constant heat capacity,

$$
\Delta S=n_{\rm mol}C_V\ln\left(\frac{T_2}{T_1}\right)
+n_{\rm mol}R\ln\left(\frac{V_2}{V_1}\right).
$$

The second law forbids the complete conversion of cyclically absorbed heat into work and sets the fundamental direction of spontaneous processes.

## Entropy of mixing

For ideal-gas species mixed at a common temperature and pressure,

$$
\Delta S_{\rm mix}
=-k_{\rm B}\sum_iN_i\ln x_i
=-n_{\rm mol}R\sum_i x_i\ln x_i,
\qquad
x_i=\frac{N_i}{N}.
$$

This positive entropy increase describes mixing distinguishable species.
Exchanging identical particles must not be counted as a new mixed state.

# Thermodynamic potentials

## Fundamental relations

For a fixed-composition simple compressible system,

$$
{\rm d}U=T\,{\rm d}S-P\,{\rm d}V.
$$

The common Legendre-transformed potentials are

$$
H=U+PV,
\qquad
F=U-TS,
\qquad
G=H-TS=U+PV-TS.
$$

Their differentials are

$$
{\rm d}H=T\,{\rm d}S+V\,{\rm d}P,
$$

$$
{\rm d}F=-S\,{\rm d}T-P\,{\rm d}V,
$$

$$
{\rm d}G=-S\,{\rm d}T+V\,{\rm d}P.
$$

For systems with variable particle number, add $\sum_i\mu_i\,{\rm d}N_i$.
For a single component,

$$
{\rm d}U=T\,{\rm d}S-P\,{\rm d}V+\mu\,{\rm d}N.
$$

## Useful derivatives

$$
T=\left(\frac{\partial U}{\partial S}\right)_{V,N},
\qquad
-P=\left(\frac{\partial U}{\partial V}\right)_{S,N},
$$

$$
S=-\left(\frac{\partial F}{\partial T}\right)_{V,N},
\qquad
P=-\left(\frac{\partial F}{\partial V}\right)_{T,N},
$$

$$
S=-\left(\frac{\partial G}{\partial T}\right)_{P,N},
\qquad
V=\left(\frac{\partial G}{\partial P}\right)_{T,N},
\qquad
\mu=\left(\frac{\partial G}{\partial N}\right)_{T,P}.
$$

Equivalent derivatives of $U$ include

$$
\mu=\left(\frac{\partial U}{\partial N}\right)_{S,V}
      =\left(\frac{\partial H}{\partial N}\right)_{S,P}
      =\left(\frac{\partial F}{\partial N}\right)_{T,V}.
$$

Writing the entropy representation $S(U,V,N)$ also gives

$$
\frac1T=\left(\frac{\partial S}{\partial U}\right)_{V,N},
\qquad
\mu=-T\left(\frac{\partial S}{\partial N}\right)_{U,V}.
$$

For a homogeneous, extensive, one-component simple system, Euler's relation is

$$
U=TS-PV+\mu N.
$$

# Maxwell relations

Equality of mixed derivatives gives relations such as

$$
\left(\frac{\partial T}{\partial V}\right)_S
=-\left(\frac{\partial P}{\partial S}\right)_V,
$$

$$
\left(\frac{\partial T}{\partial P}\right)_S
=\left(\frac{\partial V}{\partial S}\right)_P,
$$

$$
\left(\frac{\partial S}{\partial V}\right)_T
=\left(\frac{\partial P}{\partial T}\right)_V,
$$

$$
\left(\frac{\partial S}{\partial P}\right)_T
=-\left(\frac{\partial V}{\partial T}\right)_P.
$$

These convert entropy derivatives into experimentally accessible pressure, volume, and temperature derivatives.

# Common thermodynamic processes

| Process | Constraint | Reversible ideal-gas result |
| --- | --- | --- |
| Isochoric | $V$ constant | $W=0$, $\Delta U=Q=n_{\rm mol}C_V\Delta T$ |
| Isobaric | $P$ constant | $Q=\Delta H=n_{\rm mol}C_P\Delta T$ |
| Isothermal | $T$ constant | $\Delta U=0$, work on $=n_{\rm mol}RT\ln(V_1/V_2)$ |
| Adiabatic | $Q=0$ | $PV^\gamma$ constant if reversible |
| Isentropic | $S$ constant | Reversible adiabatic process for a closed simple system |

For a reversible isothermal ideal-gas path,

$$
W_{\rm on}=-n_{\rm mol}RT\ln\left(\frac{V_2}{V_1}\right).
$$

For a closed simple compressible system, the reversible pressure-volume work
is the area $\int P\,{\rm d}V$ in magnitude and is directly represented by a
$P$-$V$ path.

# Cycles and efficiency

For a heat engine receiving $Q_H>0$ and rejecting heat magnitude $Q_C$ to a cold reservoir,

$$
W_{\rm out}=Q_H-Q_C,
\qquad
\eta=\frac{W_{\rm out}}{Q_H}=1-\frac{Q_C}{Q_H}.
$$

A reversible Carnot engine has

$$
\frac{Q_C}{Q_H}=\frac{T_C}{T_H},
\qquad
\eta_{\rm Carnot}=1-\frac{T_C}{T_H}.
$$

For a refrigerator, the useful coefficient of performance is

$$
{\rm COP}_{\rm R}=\frac{Q_C}{W_{\rm in}},
$$

and for a heat pump,

$$
{\rm COP}_{\rm HP}=\frac{Q_H}{W_{\rm in}}.
$$

# Statistical mechanics

## Ensembles

| Ensemble | Fixed quantities | Reservoir exchange |
| --- | --- | --- |
| Microcanonical | $U,V,N$ | No matter or energy |
| Canonical | $T,V,N$ | Energy |
| Grand canonical | $T,V,\mu$ | Energy and particles |

The microcanonical probability is equal over all $\Omega$ accessible
microstates, and

$$
S=k_{\rm B}\ln\Omega.
$$

The canonical probability of microstate $i$ at temperature $T$ is

$$
P_i=\frac{e^{-\beta E_i}}{Z},
\qquad
Z=\sum_i e^{-\beta E_i},
\qquad
\beta=\frac{1}{k_{\rm B}T}.
$$

Average energy follows from

$$
\langle E\rangle=-\frac{\partial\ln Z}{\partial\beta}.
$$

Thermal fluctuation and heat capacity are related by

$$
\operatorname{Var}(E)=\frac{\partial^2\ln Z}{\partial\beta^2}
=k_{\rm B}T^2C_V.
$$

The Helmholtz free energy connects the partition function to thermodynamics:

$$
F=-k_{\rm B}T\ln Z.
$$

For the grand canonical ensemble, the particle count may fluctuate:

$$
\mathcal{Z}
=\sum_i e^{-\beta(E_i-\mu N_i)},
\qquad
\Omega_{\rm grand}=-k_{\rm B}T\ln\mathcal{Z},
$$

where $\Omega_{\rm grand}=U-TS-\mu N$ is the grand potential.

For independant distinguishable subsystems, partition functions multiply:

$$
Z_{\rm total}=\prod_j Z_j.
$$

## Two-level system and harmonic oscillator

For a two-level system with energies $-\epsilon/2$ and $+\epsilon/2$,

$$
Z=2\cosh\left(\frac{\beta\epsilon}{2}\right),
\qquad
U=-\frac{\epsilon}{2}\tanh\left(\frac{\beta\epsilon}{2}\right),
$$

$$
S=k_{\rm B}\left[
\ln\left(2\cosh\frac{\beta\epsilon}{2}\right)
-\frac{\beta\epsilon}{2}\tanh\frac{\beta\epsilon}{2}
\right].
$$

For a quantum harmonic oscillator,

$$
E_r=\hbar\omega\left(r+\frac12\right),
$$

$$
Z_{\rm osc}
=\frac{e^{-\beta\hbar\omega/2}}{1-e^{-\beta\hbar\omega}},
\qquad
\langle E\rangle
=\hbar\omega\left(\frac12+
\frac{1}{e^{\beta\hbar\omega}-1}\right).
$$

## Paramagnetism

Magnetic flux density $\mathbf B$ and magnetic field strength $\mathbf H$ are
related to magnetisation $\mathbf M$ by

$$
\mathbf B=\mu_0(\mathbf H+\mathbf M).
$$

For sample volume $V$, total magnetic moment $\mathbf m$ and magnetisation are
related by $\mathbf m=\mathbf M V$. The energy of a dipole $\boldsymbol\mu$ in
a field is

$$
E=-\boldsymbol\mu\cdot\mathbf B.
$$

For $N$ noninteracting dipoles aligned or anti-aligned with $B$,

$$
Z_1=2\cosh(\beta\mu B),
\qquad
Z_N=Z_1^N,
$$

$$
U=-N\mu B\tanh(\beta\mu B),
\qquad
F=-Nk_{\rm B}T\ln[2\cosh(\beta\mu B)],
$$

$$
m=-\left(\frac{\partial F}{\partial B}\right)_T
=N\mu\tanh(\beta\mu B),
\qquad
M=\frac{m}{V}.
$$

Magnetic susceptibility is

$$
\chi=\lim_{H\to0}\frac{M}{H}.
$$

In weak field, $M\propto B/T$ and

$$
M\simeq\frac{N\mu^2B}{Vk_{\rm B}T},
\qquad
\chi\simeq\frac{N\mu^2\mu_0}{Vk_{\rm B}T}\propto\frac1T.
$$

This is the Curie law for an ideal paramagnet. With magnetic work written as
work on the system, $\delta W_{\rm on}=-m\,{\rm d}B$, and therefore

$$
{\rm d}U=T\,{\rm d}S-m\,{\rm d}B,
\qquad
{\rm d}F=-S\,{\rm d}T-m\,{\rm d}B.
$$

The corresponding magnetic Maxwell relation is

$$
\left(\frac{\partial S}{\partial B}\right)_T
=\left(\frac{\partial m}{\partial T}\right)_B.
$$

Defining $C_B=T(\partial S/\partial T)_B$ and applying the weak-field
susceptibility approximation gives the adiabatic-demagnetisation relation

$$
\left(\frac{\partial T}{\partial B}\right)_S
\simeq-\frac{TVB}{\mu_0C_B}
\left(\frac{\partial\chi}{\partial T}\right)_B>0.
$$

Thus reducing $B$ adiabatically cools an ideal paramagnet. During an isothermal
field change,

$$
\delta Q_{\rm rev}
=T\left(\frac{\partial S}{\partial B}\right)_T{\rm d}B;
$$

for a paramagnet, increasing $B$ emits heat because
$(\partial\chi/\partial T)_B<0$.

# Equipartition

Each independant quadratic term in a classical Hamiltonian contributes $\tfrac12k_{\rm B}T$ to the mean energy. A monatomic ideal gas has three translational quadratic terms per atom:

$$
U=\frac32Nk_{\rm B}T,
\qquad
C_V=\frac32Nk_{\rm B}.
$$

The theorem applies to classical accessible modes and fails when quantum level spacing is not small compared with $k_{\rm B}T$.

# Quantum states and ideal-gas statistics

## Density of states

For a free particle in a cubic box of side $L$, with a zero-boundary
wavefunction,

$$
k_i=\frac{n_i\pi}{L},
\qquad
E=\frac{\hbar^2k^2}{2m}.
$$

Counting wave-vector states in three dimensions gives, without spin
degeneracy,

$$
g(k)\,{\rm d}k=\frac{Vk^2}{2\pi^2}\,{\rm d}k.
$$

If several spin states are available, their degeneracy multiplies $g(k)$.

## Thermal wavelength and quantum concentration

For a nonrelativistic particle,

$$
\lambda_{\rm th}
=\frac{h}{\sqrt{2\pi mk_{\rm B}T}},
\qquad
n_{\rm Q}=\lambda_{\rm th}^{-3}.
$$

The classical dilute-gas limit is

$$
\rho_N\lambda_{\rm th}^3\ll1,
\qquad \rho_N\ll n_{\rm Q},
$$

where $\rho_N=N/V$ is number density. In this Maxwell-Boltzmann limit,

$$
Z_1=\frac{V}{\lambda_{\rm th}^3},
\qquad
Z_N=\frac{Z_1^N}{N!},
\qquad
F=Nk_{\rm B}T\left[\ln(\rho_N\lambda_{\rm th}^3)-1\right].
$$

The factor $N!$ corrects for indistinguishable particles in the classical
limit; it is not a substitute for Bose-Einstein or Fermi-Dirac statistics.

## Maxwell-Boltzmann speed distribution

The probability of a molecular speed between $v$ and $v+{\rm d}v$ is

$$
P(v)\,{\rm d}v
=4\pi v^2
\left(\frac{m}{2\pi k_{\rm B}T}\right)^{3/2}
\exp\left(-\frac{mv^2}{2k_{\rm B}T}\right){\rm d}v.
$$

It is normalised by $\int_0^\infty P(v)\,{\rm d}v=1$. Its first useful
moments are

$$
\langle v^2\rangle=\frac{3k_{\rm B}T}{m},
\qquad
\langle E_{\rm kin}\rangle=\frac12m\langle v^2\rangle
=\frac32k_{\rm B}T.
$$

# Heat capacity of solids

The classical Dulong-Petit result is

$$
C_V=3Nk_{\rm B}
$$

for $N$ atoms, or $3R$ per mole. Quantum level spacing suppresses modes at low
temperature.

## Einstein model

The Einstein model treats all $3N$ oscillators as having one frequency
$\omega_{\rm E}$. Defining $\Theta_{\rm E}=\hbar\omega_{\rm E}/k_{\rm B}$,

$$
C_V=3Nk_{\rm B}
\left(\frac{\Theta_{\rm E}}{T}\right)^2
\frac{e^{\Theta_{\rm E}/T}}
{\left(e^{\Theta_{\rm E}/T}-1\right)^2}.
$$

## Debye model

The Debye cutoff frequency $\omega_{\rm D}$ is chosen so that the model has
$3N$ vibrational modes:

$$
\int_0^{\omega_{\rm D}}g(\omega)\,{\rm d}\omega=3N.
$$

With $\Theta_{\rm D}=\hbar\omega_{\rm D}/k_{\rm B}$,

$$
C_V=9Nk_{\rm B}
\left(\frac{T}{\Theta_{\rm D}}\right)^3
\int_0^{\Theta_{\rm D}/T}
\frac{x^4e^x}{(e^x-1)^2}\,{\rm d}x.
$$

Consequently, $C_V\propto T^3$ as $T\to0$.

# Phase equilibrium and chemical potential

For phases $\alpha$ and $\beta$ in equilibrium,

$$
T_\alpha=T_\beta,
\qquad
P_\alpha=P_\beta,
\qquad
\mu_\alpha=\mu_\beta.
$$

For a one-component homogeneous phase at fixed $T$ and $P$, Gibbs free energy
is extensive and $\mu=G/N$. Particles spontaneously transfer toward the phase
with lower chemical potential. A vapor-pressure curve separates liquid and
vapour; a melting curve separates solid and liquid; a sublimation curve
separates solid and vapour.

Along a first-order coexistence curve, the Clausius-Clapeyron equation is

$$
\frac{{\rm d}P}{{\rm d}T}
=\frac{\Delta S}{\Delta V}
=\frac{L}{T\Delta V},
$$

where $L=T\Delta S$ is the latent heat for the chosen amount of material. Chemical potential measures the change in free energy caused by adding particles at the stated constraints.

Here $\Delta S$ and $\Delta V$ are the second-phase value minus the first-phase
value for the same amount of substance. $L$ must use the same per-particle,
molar, mass-specific, or total-system basis.

# Gas cooling and throttling

## Joule free expansion

An ideal-gas free expansion into a vacuum exchanges neither heat nor work, so
$U$ is constant. Its temperature-change coefficient is

$$
\mu_{\rm J}=\left(\frac{\partial T}{\partial V}\right)_U
=\frac{1}{C_V}\left[
P-T\left(\frac{\partial P}{\partial T}\right)_V
\right].
$$

For an ideal gas, $\mu_{\rm J}=0$ because $U=U(T)$ only.

## Joule-Thomson throttling

A steady adiabatic throttling process has constant enthalpy. Its temperature
change with pressure is

$$
\mu_{\rm JT}=\left(\frac{\partial T}{\partial P}\right)_H
=\frac{1}{C_P}\left[
T\left(\frac{\partial V}{\partial T}\right)_P-V
\right].
$$

With pressure decreasing, $\mu_{\rm JT}>0$ means cooling and
$\mu_{\rm JT}<0$ means heating. The condition $\mu_{\rm JT}=0$ defines an
inversion curve. This constrained pressure drop is distinct from Joule free
expansion at constant internal energy.

# Blackbody radiation

Photons have energy and momentum

$$
E=\hbar\omega=h\nu,
\qquad
p=\hbar k,
\qquad
k=\frac{2\pi}{\lambda}.
$$

Including the two photon polarisations, the frequency-mode density of states
in volume $V$ is

$$
g(\omega)\,{\rm d}\omega
=\frac{V\omega^2}{\pi^2c^3}\,{\rm d}\omega.
$$

Planck's spectral energy density per unit angular frequency is

$$
u_\omega(\omega,T)
=\frac{\hbar}{\pi^2c^3}
\frac{\omega^3}{e^{\hbar\omega/(k_{\rm B}T)}-1}.
$$

Per unit ordinary frequency,

$$
u(\nu,T)=
\frac{8\pi h\nu^3}{c^3}
\frac{1}{e^{h\nu/(k_{\rm B}T)}-1}.
$$

Per unit wavelength,

$$
u_\lambda(\lambda,T)
=\frac{8\pi hc}{\lambda^5}
\frac{1}{e^{hc/(\lambda k_{\rm B}T)}-1}.
$$

The total energy density and emitted power per unit area are

$$
u(T)=aT^4,
\qquad
j^\star=\sigma T^4,
$$

where

$$
a=\frac{4\sigma}{c}
=\frac{\pi^2k_{\rm B}^4}{15c^3\hbar^3},
\qquad
U=aVT^4.
$$

Wien's displacement law locates the peak of the wavelength spectrum:

$$
\lambda_{\rm max}T=b,
\qquad
b\simeq2.898\times10^{-3}\ {\rm m\,K}.
$$

# Third law

As $T\to0$, the entropy of a perfect crystal approaches a constant, conventionally set to zero. Consequently, heat capacities and many thermal expansion coefficients tend to zero for physically consistent equilibrium models.

At fixed volume or pressure,

$$
C=T\left(\frac{\partial S}{\partial T}\right)\longrightarrow0
\qquad(T\to0).
$$

Absolute zero cannot be reached in a finite sequence of thermodynamic
processes. This rules out extending a classical ideal-gas constant heat
capacity unchanged down to $T=0$.

# Availability and useful work

For a system exchanging heat with a reservoir at $T_0$ and volume-changing
work with a pressure $P_0$, the useful non-expansion work is bounded by a
decrease in an availability or exergy function. In the fixed-$T_0,P_0$
reference state, the relevant potential is

$$
B=U+P_0V-T_0S,
\qquad
W_{\rm useful,max}=-\Delta B
$$

for a process ending at equilibrium with the surroundings. Irreversibility
reduces the useful work by the amount $T_0S_{\rm gen}$.

# Constants and notation

| Symbol | Meaning | Approximate value |
| --- | --- | --- |
| $k_{\rm B}$ | Boltzmann constant | $1.381\times10^{-23}\ {\rm J\,K^{-1}}$ |
| $R=N_{\rm A}k_{\rm B}$ | Molar gas constant | $8.314\ {\rm J\,mol^{-1}\,K^{-1}}$ |
| $N_{\rm A}$ | Avogadro constant | $6.022\times10^{23}\ {\rm mol^{-1}}$ |
| $h$ | Planck constant | $6.626\times10^{-34}\ {\rm J\,s}$ |
| $\hbar=h/(2\pi)$ | Reduced Planck constant | $1.055\times10^{-34}\ {\rm J\,s}$ |
| $c$ | Speed of light | $2.998\times10^8\ {\rm m\,s^{-1}}$ |

# Units and sign-convention checklist

1. Use kelvin for temperature in all ratios, Carnot relations, and exponentials.
2. State whether $W$ is work on or by the system.
3. Use $N$ for particle count and $n_{\rm mol}$ for moles; do not silently
   reuse a symbol for number density or mole fraction.
4. Keep heat and work positive in the chosen transfer direction, not as stored state variables.
5. State constraints when taking derivatives, for example $C_V$ and $C_P$.
6. Use reversible relations only on reversible paths; entropy is still a state function for irreversible processes.

{% endraw %}
