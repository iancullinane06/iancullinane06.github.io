---
layout: lecture
title: Multivariable Calculus Quick Reference
nav_title: Multivariable calculus
nav_order: 10
---
{% raw %}

# Multivariable calculus quick reference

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
