---
numbering:
  enumerator: 2.8.%s
---
(seccion-condicionamiento-sistemas-lineales)=

# Condicionamiento de sistemas lineales

Estamos listos para considerar el condicionamiento de resolver el sistema lineal cuadrado $\mathbf{A}\mathbf{x}=\mathbf{b}$. En este problema, los datos son $\mathbf{A}$ y $\mathbf{b}$, y la solución es $\mathbf{x}$. Tanto los datos como el resultado son multidimensionales, así que usaremos normas para medir sus magnitudes.

La motivación para la definición del número de condición relativo fue cuantificar la respuesta del resultado a perturbaciones de los datos. Por simplicidad, comenzamos permitiendo perturbaciones solo a $\mathbf{b}$ mientras $\mathbf{A}$ permanece fija.

Sea $\mathbf{A}\mathbf{x}=\mathbf{b}$ perturbado a

$$
\mathbf{A}(\mathbf{x}+\mathbf{h}) = \mathbf{b}+\mathbf{d}.
$$

El número de condición debe ser el cambio relativo en la solución dividido por el cambio relativo en los datos,

$$
\frac{\quad\dfrac{\| \mathbf{h} \| }{\| \mathbf{x} \| }\quad}{\dfrac{\| \mathbf{d} \| }{\| \mathbf{b} \|}} 
= \frac{\| \mathbf{h} \|\;\| \mathbf{b} \| }{\| \mathbf{d} \|\; \| \mathbf{x} \| }.
$$

Podemos acotar $\| \mathbf{h} \|$ en términos de $\| \mathbf{d} \|$:

$$
\begin{split}
\mathbf{A}\mathbf{x} +  \mathbf{A} \mathbf{h} &= \mathbf{b} + \mathbf{d}, \\
\mathbf{A} \mathbf{h} &= \mathbf{d},\\
\mathbf{h} &= \mathbf{A}^{-1} \mathbf{d},\\
\| \mathbf{h} \| &\le \| \mathbf{A}^{-1}\| \,\| \mathbf{d} \|,
\end{split}
$$

Esto nos lleva a la definición del número de condición de la matriz.

## Número de Condición de una Matriz

El **número de condición de la matriz** de una matriz cuadrada invertible $\mathbf{A}$ es

$$
\kappa(\mathbf{A}) = \| \mathbf{A}^{-1}\| \, \| \mathbf{A} \|.
$$

Este valor depende de la elección de la norma. Si $\mathbf{A}$ es singular, definimos $\kappa(\mathbf{A}) = \infty$.

## Resultado Principal

El número de condición de la matriz es igual al número de condición de resolver un sistema de ecuaciones lineales:

Si $\mathbf{A}(\mathbf{x} + \Delta \mathbf{x}) = \mathbf{b} + \Delta \mathbf{b}$, entonces

$$
\frac{\| \Delta \mathbf{x} \|}{\| \mathbf{x} \|} \le \kappa(\mathbf{A}) \frac{\| \Delta \mathbf{b} \|}{\| \mathbf{b} \|}.
$$

Si $(\mathbf{A}+\Delta \mathbf{A}) (\mathbf{x} + \Delta \mathbf{x}) = \mathbf{b}$, entonces

$$
\frac{\| \Delta \mathbf{x} \|}{\| \mathbf{x} \|} \le \kappa(\mathbf{A}) \frac{\| \Delta \mathbf{A} \|}{\| \mathbf{A} \|}.
$$

Nótese que para cualquier norma matricial inducida,

$$
1 = \| \mathbf{I} \| = \| \mathbf{A} \mathbf{A}^{-1} \| \le \| \mathbf{A} \|\, \| \mathbf{A}^{-1} \| = \kappa(\mathbf{A}).
$$

Un número de condición de 1 es lo mejor que podemos esperar. Un número de condición de tamaño $10^t$ indica que en aritmética de punto flotante, aproximadamente $t$ dígitos se pierden al calcular la solución $\mathbf{x}$.

## Residual y Error Hacia Atrás

Para el problema $\mathbf{A}\mathbf{x}=\mathbf{b}$, el **residual** en una estimación de solución $\tilde{\mathbf{x}}$ es

$$
\mathbf{r} = \mathbf{b} - \mathbf{A}\tilde{\mathbf{x}}.
$$

Un residual cero significa que $\tilde{\mathbf{x}}=\mathbf{x}$, y tenemos la solución exacta. La conexión con el error está dada por:

$$
\frac{\| \mathbf{x}-\tilde{\mathbf{x}} \|}{\| \mathbf{x} \|} \le
\kappa(\mathbf{A}) \frac{\| \mathbf{r} \|}{\| \mathbf{b} \|}.
$$

Esto dice que la brecha entre el error relativo y el residual relativo es una multiplicación por el número de condición de la matriz.

**Observación:** Al resolver un sistema lineal, todo lo que se puede esperar es que el error hacia atrás, no el error, sea pequeño.