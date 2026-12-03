---
title: "Rayos en un medio de índice variable"
subtitle: "Trabajo práctico 08"
---

Es individual. La pregunta es: **¿a qué distancia de un observador empieza el
espejismo sobre el asfalto caliente, y cuánta confianza merece ese número?**

El práctico tiene tres partes: un integrador de rayos con sus tests, un
resultado que no coincide con un control independiente y el paquete de
afirmación.

::: {.callout-important}

## Repositorio

Este práctico es **individual**. La cátedra crea un repositorio privado para
cada estudiante y les envía una invitación de GitHub. Acéptenla y clonen el
repositorio desde ese enlace. Se considera entregado el último commit registrado
por GitHub antes del horario determinado de finalización del TP. Confirmen con
la cátedra antes de retirarse del aula que el push haya llegado.

:::

## El modelo

Un observador tiene los ojos a altura $h=1.7$ m sobre un camino. El aire caliente
cerca del asfalto es menos denso y tiene menor índice de refracción $n$. La luz
se curva hacia donde $n$ es mayor: un rayo que sale hacia abajo puede volver a
subir antes de tocar el suelo.

![Esquema del rayo crítico y de un rayo que atraviesa la altura del suelo. Las
escalas horizontal y vertical no son iguales.](figuras/esquema-espejismo.svg){fig-alt="Un observador emite dos rayos hacia abajo en un índice que crece con la altura. El rayo crítico es tangente al suelo y vuelve a subir; otro rayo tiene el retorno bajo el nivel del suelo."}

- **Perfil:**

  $$
  n(y)=1+\frac{A}{T(y)}, \qquad
  T(y)=T_\text{aire}+(T_\text{suelo}-T_\text{aire})e^{-y/\delta}.
  $$

  Aquí $A=0.080$ K.
  En esta fórmula las temperaturas son absolutas y se expresan en kelvin.
  Valores nominales: $T_\text{aire}=303.15$ K ($30\,^\circ$C),
  $T_\text{suelo}=333.15$ K ($60\,^\circ$C), $\delta=0.3$ m. El perfil
  `espejismo` de `src/rayos/perfiles.py` lo implementa. Las diferencias de
  temperatura tienen el mismo valor numérico en kelvin y en grados Celsius.

- **Ecuación del rayo**:

  $$
  \frac{d}{ds}\!\left(n\frac{d\mathbf r}{ds}\right)=\nabla n,
  $$

  con $s$ la longitud de arco. Se define el parámetro $\tau$ por $ds=n\,d\tau$. Entonces

  $$
  \frac{d}{ds}=\frac1n\frac{d}{d\tau}, \qquad
  n\frac{d\mathbf r}{ds}=\frac{d\mathbf r}{d\tau}\equiv\mathbf p,
  $$

  de modo que la ecuación queda

  $$
  \frac1n\frac{d\mathbf p}{d\tau}=\nabla n.
  $$

  Con un punto para $d/d\tau$:

  $$
  \dot{\mathbf r}=\mathbf p, \qquad \dot{\mathbf p}=n\nabla n,
  $$

  que tiene la forma de la ecuación de una partícula en un potencial. Como $d\mathbf r/ds$ es el vector tangente
  unitario, $\mathbf p=n\,d\mathbf r/ds$ y por lo tanto $|\mathbf p|=n$. El paso `dtau` tiene
  unidades de longitud: un valor típico es $0.5$ m, con rayos que recorren varios
  cientos de metros.

  ![Magnitudes de la ecuación del rayo: el vector posición $\mathbf r(s)$, el tangente
  unitario $d\mathbf r/ds$, el momento $\mathbf p$ y el gradiente $\nabla n$. Sin escala:
  la curvatura y la diferencia entre las longitudes de las flechas están exageradas.](figuras/vectores-rayo.svg){fig-alt="Un rayo se curva hacia arriba, donde el índice crece. En un punto se muestran el vector posición desde el origen, el tangente unitario y el momento en la dirección del rayo, el gradiente del índice vertical hacia arriba y el ángulo theta entre la tangente y la horizontal."}

- **Índice que sólo depende de la altura:** si $n=n(y)$, el índice es el mismo sobre cada recta
  horizontal $y=\text{const}$ y $\nabla n$ apunta en la dirección vertical.
  La ley de Snell generalizada dice que $n(y)\cos\theta$ es constante a lo largo
  del rayo, con $\theta$ medido respecto de la horizontal. Para el rayo crítico,
  que llega horizontal al suelo, esto da $n(h)\cos\theta_c=n(0)$.
- **Punto de retorno:** la componente vertical de la dirección se anula allí.
  La constante de Snell permite calcular ese punto y la distancia horizontal
  mediante una cuadratura que usa solamente $n(y)$, sin integrar la ecuación
  vectorial del rayo. Es independiente de esa integración y de `grad`, pero
  comparte el perfil $n(y)$ y los supuestos del modelo: no comprueba por sí sola
  que el perfil describa una atmósfera real.
- **Principio de Fermat:** el camino óptico $\int n\,ds$ de un rayo es estacionario
  frente a variaciones del camino con los extremos fijos.
- **Observable:** el **rayo crítico** sale de los ojos con un ángulo $\theta_c<0$ (hacia
  abajo) tal que su punto de retorno está exactamente en $y=0$. Su distancia horizontal
  $d_c$, en metros, es donde empieza el espejismo. El suelo no es un obstáculo en el modelo: el perfil se
  extiende por debajo de $y=0$ y los rayos más inclinados que el crítico simplemente
  siguen hasta su punto de retorno. Es un artificio de cálculo: un rayo real más inclinado
  que el crítico chocaría con el asfalto. Seguirlo bajo el suelo permite definir la altura
  de su punto de retorno para cualquier ángulo, y el rayo crítico es el que la anula. Por eso
  $d_c$ no depende de cómo se extienda el perfil debajo de $y=0$.

::: {.callout-note}

## Si nunca vieron un índice que varía con la posición

No hace falta saber más óptica que la ley de Snell. De ahí salen las fórmulas
de arriba:

- **Capas finas.** Apilen capas horizontales de índices $n_1,n_2,\dots$. En cada
  interfaz, $n_i\sin\varphi_i=n_{i+1}\sin\varphi_{i+1}$, con $\varphi$ el ángulo
  con la **vertical**. Con $\theta=90^\circ-\varphi$, el ángulo con la horizontal,
  eso dice que $n\cos\theta$ no cambia al cruzar una interfaz. Con capas cada vez
  más finas queda $n(y)\cos\theta=\text{const}$ a lo largo del rayo.
- **Punto de retorno.** Como $\cos\theta\le 1$, un rayo que baja hacia índices
  menores sólo llega hasta donde $n(y)$ iguala a la constante $n(y_0)\cos\theta_0$.
  Allí $\theta=0$, el rayo es horizontal y empieza a subir. Es el mismo fenómeno
  que la reflexión total, repartido en una capa gruesa.
- **Reversibilidad.** Un rayo recorrido al revés es un rayo posible. Por eso los
  rayos que salen de los ojos son los que llegan a ellos.
- **Ecuación del rayo.** Es la versión de la ley de Snell para $n(x,y)$ general
  (sale del principio de Fermat). Se da: no hace falta deducirla. Lo que sí hay que
  entender es el cambio de variable $ds=n\,d\tau$, que la lleva a una forma que
  se integra como las ecuaciones de la mecánica.

:::

El código está en `src/rayos/`:

| Módulo          | Qué tiene                                                                      |
| --------------- | ------------------------------------------------------------------------------ |
| `perfiles.py`   | `Perfil` y los medios `homogeneo`, `lineal` y `espejismo`                      |
| `integrador.py` | `momento_inicial` y `paso_verlet` (a completar), `paso_euler`, `integrar_rayo` |
| `eventos.py`    | punto de retorno y recorrido hasta una altura                                  |
| `cuadratura.py` | punto de retorno por cuadratura, usando sólo $n(y)$                            |
| `espejismo.py`  | `rayo_critico`: ángulo y distancia críticos por `brentq`                       |
| `optica.py`     | camino óptico de una poligonal y su perturbación                               |
| `analisis.py`   | orden de convergencia y pendiente log-log                                      |

## Parte 1 — Integrador

1. Completen `momento_inicial` y `paso_verlet` en `src/rayos/integrador.py`.
2. Completen los tres tests pendientes de `tests/test_integrador.py`: medio homogéneo, cantidades
   conservadas en un medio con $n(y)$ y convergencia contra la cuadratura. Usen los
   perfiles `homogeneo` y `lineal`. Elijan las tolerancias y justifíquenlas en `lab.md`.
3. Comprueben que cada test falla si introducen a propósito un error en el integrador
   (por ejemplo, reemplacen `paso_verlet` por `paso_euler` o cambien la condición
   inicial). Registren en `lab.md` qué errores introdujeron y qué tests los detectaron.

## Parte 2 — Un resultado que no cierra

Corran `uv run python experiments/primer_espejismo.py`. Calcula el rayo crítico del
perfil nominal por integración y lo compara con la cuadratura.

1. Si los dos resultados no coinciden, averigüen **por qué** antes de tocar código o
   tolerancias. Clasifiquen el problema como de modelo, de método o de código y
   cuenten qué control lo mostró. Para empezar: ¿qué datos usa cada cálculo y qué
   relación debería cumplirse entre ellos?
2. Completen `test_distancia_critica_coincide_con_la_cuadratura` en
   `tests/test_espejismo.py`.
3. Si encontraron un defecto, el test y la corrección van en **commits separados**, el
   test primero.

> **Cambiar la tolerancia de un test para que pase no es arreglarlo.** Si deciden
> hacerlo, justifíquenlo en `lab.md` con evidencia.

## Parte 3 — Paquete de afirmación

**Pregunta:** ¿a qué distancia $d_c$ empieza el espejismo, cómo depende de la
diferencia de temperatura $T_\text{suelo}-T_\text{aire}$ y cuánta confianza merece el número?

1. **Antes de ejecutar `experiments/espejismo.py` o hacer los barridos**, completen
   `question.md`: la pregunta precisa, el modelo y sus supuestos, las predicciones
   (con una estimación analítica de orden cero de $d_c$) y los criterios de aceptación.
   Para la estimación, usen la constante de Snell del rayo crítico y una forma simple de
   $n(y)$ cerca del suelo: sólo tiene que dar el orden de magnitud y cómo escala con la
   diferencia de temperatura. Como guía, relacionen primero el ángulo inicial crítico
   con $n(h)$ y $n(0)$ mediante Snell; para ángulos pequeños, estimen después la
   distancia horizontal a partir de $h$ y ese ángulo, explicando qué aproximación hacen
   sobre la forma del rayo. Fijen antes de correr qué diferencia con la integración aceptan.
2. Escriban `experiments/espejismo.py`, que genere en `results/` todo lo que citen. Como
   mínimo:
   - la convergencia de $d_c$ en `dtau` con `paso_verlet`: usen al menos cuatro pasos
     consecutivos $a, a/2, a/4, a/8$. Escribiendo $d(a)$ para el valor obtenido con paso $a$,
     calculen las diferencias entre refinamientos consecutivos:

     $$
     \varepsilon_1=|d(a)-d(a/2)|,\qquad
     \varepsilon_2=|d(a/2)-d(a/4)|,\qquad
     \varepsilon_3=|d(a/4)-d(a/8)|.
     $$

     A partir de ellas, calculen, cuando sea posible,

     $$
     q_1=\log_2\!\left(\frac{\varepsilon_1}{\varepsilon_2}\right),\qquad
     q_2=\log_2\!\left(\frac{\varepsilon_2}{\varepsilon_3}\right).
     $$

     ¿Qué miden $q_1$ y $q_2$? ¿Qué indican sus valores sobre la convergencia de $d_c$?
     Justifiquen su interpretación sin suponer un valor exacto ni el orden esperado.
     Descarten los pasos donde las diferencias llegan al piso del redondeo o de la búsqueda
     de raíz; si no observan un régimen claro, explíquenlo con evidencia. Informen la última
     diferencia útil como medida del cambio de $d_c$ al refinar el paso;
   - $d_c$ para varias diferencias de temperatura $\Delta T=T_\text{suelo}-T_\text{aire}$
     con $T_\text{aire}=303.15$ K fijo y $\Delta T$ entre $5$ y $50$ K, con el exponente de
     la ley de potencia. Declaren el rango: el exponente es un ajuste válido en él, no una
     ley exacta. Fuera de ese rango puede hacer falta ampliar `intervalo` en `rayo_critico`;
     verifiquen que la función cambie de signo en sus extremos;
   - cómo cambia $d_c$ al variar $\delta$, la escala vertical del perfil térmico,
     y cómo se compara esa variación con el error numérico.
     Guarden las tablas, al menos una figura de síntesis y la variación que usan para
     decidir si cada resultado está convergido.
3. Completen `lab.md` con las entradas del experimento y ciérrenlo con la afirmación
   vigente, las limitaciones y las explicaciones alternativas.
4. Documenten en `ai-use.md` qué delegaron a la IA y cómo lo verificaron.

::: {.callout-note}

## Extensiones opcionales

Si terminan el núcleo, pueden comparar el orden de Verlet con `paso_euler`,
variar la altura del observador o comprobar que el camino óptico es estacionario
frente a perturbaciones con extremos fijos. Estas extensiones no son necesarias
para completar el práctico.
:::

Ver [Paquete de afirmación](../../la-materia/03-entrega-tps.md).

## Versionar y entregar

Un commit por cada cambio que deja los tests en verde, con un mensaje que diga
**por qué**.

## Qué deberían poder explicar al terminar

- Qué prueba y qué no prueba que una cantidad se conserve a lo largo del rayo.
- Qué controla una cuadratura independiente que no controlan las cantidades conservadas.
- Qué orden de convergencia tiene Verlet en una cantidad obtenida por búsqueda
  de raíz y punto de retorno.
- Qué parte de la incertidumbre de $d_c$ es numérica y cuál es del modelo.
