---
layout: lecture
title: Multivariable Calculus Quick Reference
nav_title: Multivariable calculus
nav_order: 10
---
{% raw %}

# Multivariable calculus quick reference

# Notation

| Symbol | Meaning |
| --- | --- |
| $\mathbf r(t)=(x(t),y(t),z(t))$ | Parametric curve |
| $\mathbf R(u,v)$ | Parametric surface |
| $f_x,f_y$ | Partial derivatives of $f$ |
| $\nabla f$ | Gradient of a scalar field |
| $\nabla\cdot\mathbf F$ | Divergence of a vector field |
| $\nabla\times\mathbf F$ | Curl of a vector field |
| $D$ | Planar region |
| $E$ | Solid region in $\mathbb R^3$ |
| $S$ | Surface |
| $C$ or $\partial D$ | Curve, often the boundary of a region |
| $\partial S$ or $\partial E$ | Boundary of a surface or solid |
| $dS$ | Scalar surface-area element |
| $d\mathbf S=\mathbf n\,dS$ | Oriented vector surface element |
| $\mathbf T$ | Unit tangent vector |
| $\mathbf n$ | Unit normal vector |

# Vectors and geometry

For $\mathbf a=\langle a_1,a_2,a_3\rangle$ and
$\mathbf b=\langle b_1,b_2,b_3\rangle$:

$$
\mathbf a\cdot\mathbf b
=a_1b_1+a_2b_2+a_3b_3
=\|\mathbf a\|\,\|\mathbf b\|\cos\theta.
$$

$$
\mathbf a\times\mathbf b
=
\begin{vmatrix}
\mathbf i&\mathbf j&\mathbf k\\
a_1&a_2&a_3\\
b_1&b_2&b_3
\end{vmatrix},
\qquad
\|\mathbf a\times\mathbf b\|
=\|\mathbf a\|\,\|\mathbf b\|\sin\theta.
$$

- $\mathbf a\perp\mathbf b$ exactly when $\mathbf a\cdot\mathbf b=0$.
- $\mathbf a\parallel\mathbf b$ exactly when $\mathbf a\times\mathbf b=\mathbf 0$
  (provided neither vector is zero).
- $\operatorname{proj}_{\mathbf b}\mathbf a
  =(\mathbf a\cdot\mathbf b)\,\mathbf b/\|\mathbf b\|^2$.
- The component of $\mathbf a$ along $\mathbf b$ is
  $(\mathbf a\cdot\mathbf b)/\|\mathbf b\|$.

## Lines, planes, and distances

A line through $\mathbf r_0$ parallel to $\mathbf v$ is

$$
\mathbf r(t)=\mathbf r_0+t\mathbf v.
$$

A plane through $\mathbf r_0$ with normal $\mathbf n=\langle A,B,C\rangle$ is

$$
\mathbf n\cdot(\mathbf r-\mathbf r_0)=0,
\qquad
A(x-x_0)+B(y-y_0)+C(z-z_0)=0.
$$

Distance from $P$ to the plane $Ax+By+Cz+D=0$:

$$
d=\frac{|Ax_P+By_P+Cz_P+D|}{\sqrt{A^2+B^2+C^2}}.
$$

Distance from a point $P$ to a line $\mathbf r=\mathbf r_0+t\mathbf v$:

$$
d=\frac{\|(\overrightarrow{P_0P})\times\mathbf v\|}{\|\mathbf v\|}.
$$

The scalar triple product

$$
\mathbf a\cdot(\mathbf b\times\mathbf c)
$$

is the signed volume of the parallelepiped spanned by the three vectors. Its
absolute value is the volume.

# Compact formula summary

$$
\nabla f=\langle f_x,f_y,f_z\rangle,
\qquad
\nabla\cdot\mathbf F=P_x+Q_y+R_z.
$$

$$
\nabla\times\mathbf F
=\langle R_y-Q_z,\ P_z-R_x,\ Q_x-P_y\rangle.
$$

$$
D_{\mathbf u}f=\nabla f\cdot\mathbf u,
\qquad
L(\mathbf x)=f(\mathbf a)+\nabla f(\mathbf a)\cdot(\mathbf x-\mathbf a).
$$

$$
L=\int_a^b\|\mathbf r'(t)\|\,dt,
\qquad
\int_C f\,ds=\int_a^b f(\mathbf r(t))\|\mathbf r'(t)\|\,dt.
$$

$$
\int_C\mathbf F\cdot d\mathbf r
=\int_a^b\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt.
$$

$$
dA=r\,dr\,d\theta,
\qquad
dV=r\,dz\,dr\,d\theta,
\qquad
dV=\rho^2\sin\phi\,d\rho\,d\phi\,d\theta.
$$

$$
dS=\|\mathbf R_u\times\mathbf R_v\|\,du\,dv,
\qquad
d\mathbf S=(\mathbf R_u\times\mathbf R_v)\,du\,dv.
$$

$$
\oint_{\partial D}P\,dx+Q\,dy
=\iint_D(Q_x-P_y)\,dA.
$$

$$
\oint_{\partial S}\mathbf F\cdot d\mathbf r
=\iint_S(\nabla\times\mathbf F)\cdot d\mathbf S.
$$

$$
\iint_{\partial E}\mathbf F\cdot d\mathbf S
=\iiint_E\nabla\cdot\mathbf F\,dV.
$$

{% endraw %}
