---
layout: lecture
title: Thermodynamics Concepts and Equations
nav_title: Concepts and equations
nav_order: 30
---
{% raw %}

# Thermodynamics quick reference

Thermodynamics connects macroscopic state variables to heat, work, equilibrium, and energy conversion. Statistical mechanics supplies the microscopic interpretation through probabilities, multiplicities, and ensembles. The equations below use **work done on the system as positive**, so $W_{\rm on}>0$ for compression and $Q>0$ for heat supplied to the system.

# Core concepts

## System, surroundings, and boundary

- An **isolated system** exchanges neither matter nor energy.
- A **closed system** exchanges energy but not matter.
- An **open system** exchanges both energy and matter.
- A **state variable** has a value fixed by the equilibrium state, such as $P$, $V$, $T$, $U$, $S$, $H$, $F$, and $G$.
- A **process quantity** depends on the path, especially heat $Q$ and work $W$.
- A **quasistatic process** proceeds through a sequence of near-equilibrium states. It is not necessarily reversible.
- A **reversible process** produces no entropy and can be reversed without leaving a change in the system or surroundings.

State variables have exact differentials, ${\rm d}U$ or ${\rm d}S$. Heat and work are inexact transfer increments, written $\delta Q$ and $\delta W$.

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
PV=Nk_{\rm B}T=nRT,
$$

where $n=N/N_{\rm A}$ and $R=N_{\rm A}k_{\rm B}$.

The total internal energy of a classical monatomic ideal gas is

$$
U=\frac32Nk_{\rm B}T.
$$

## Real-gas correction

The van der Waals model is

$$
\left(P+a\frac{N^2}{V^2}\right)(V-Nb)=Nk_{\rm B}T.
$$

The $a$ term represents attractions, while $b$ accounts for excluded molecular volume.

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
C_P-C_V=nR,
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

# Second law and entropy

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
\Delta S=nC_V\ln\left(\frac{T_2}{T_1}\right)
+nR\ln\left(\frac{V_2}{V_1}\right).
$$

The second law forbids the complete conversion of cyclically absorbed heat into work and sets the fundamental direction of spontaneous processes.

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

For systems with variable particle number, add $\mu\,{\rm d}N$ to ${\rm d}U$:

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
| Isochoric | $V$ constant | $W=0$, $\Delta U=Q=nC_V\Delta T$ |
| Isobaric | $P$ constant | $Q=\Delta H=nC_P\Delta T$ |
| Isothermal | $T$ constant | $\Delta U=0$, work on $=nRT\ln(V_1/V_2)$ |
| Adiabatic | $Q=0$ | $PV^\gamma$ constant if reversible |
| Isentropic | $S$ constant | Reversible adiabatic process for a closed simple system |

For a reversible isothermal ideal-gas path,

$$
W_{\rm on}=-nRT\ln\left(\frac{V_2}{V_1}\right).
$$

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

For a microcanonical isolated system,

$$
S=k_{\rm B}\ln\Omega,
\qquad
\frac{1}{T}=\left(\frac{\partial S}{\partial U}\right)_{V,N}.
$$

# Equipartition

Each independent quadratic term in a classical Hamiltonian contributes $\tfrac12k_{\rm B}T$ to the mean energy. A monatomic ideal gas has three translational quadratic terms per atom:

$$
U=\frac32Nk_{\rm B}T,
\qquad
C_V=\frac32Nk_{\rm B}.
$$

The theorem applies to classical accessible modes and fails when quantum level spacing is not small compared with $k_{\rm B}T$.

# Phase equilibrium and chemical potential

For phases $\alpha$ and $\beta$ in equilibrium,

$$
T_\alpha=T_\beta,
\qquad
P_\alpha=P_\beta,
\qquad
\mu_\alpha=\mu_\beta.
$$

Along a first-order coexistence curve, the Clausius-Clapeyron equation is

$$
\frac{{\rm d}P}{{\rm d}T}
=\frac{\Delta S}{\Delta V}
=\frac{L}{T\Delta V},
$$

where $L=T\Delta S$ is the latent heat for the chosen amount of material. Chemical potential measures the change in free energy caused by adding particles at the stated constraints.

# Third law

As $T\to0$, the entropy of a perfect crystal approaches a constant, conventionally set to zero. Consequently, heat capacities and many thermal expansion coefficients tend to zero for physically consistent equilibrium models.

# Units and sign-convention checklist

1. Use kelvin for temperature in all ratios, Carnot relations, and exponentials.
2. State whether $W$ is work on or by the system.
3. Use $N$ for particle count and $n$ for moles.
4. Keep heat and work positive in the chosen transfer direction, not as stored state variables.
5. State constraints when taking derivatives, for example $C_V$ and $C_P$.
6. Use reversible relations only on reversible paths; entropy is still a state function for irreversible processes.

{% endraw %}
