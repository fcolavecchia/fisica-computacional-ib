---
title: "Doble pozo"
subtitle: "Trabajo práctico 07"
---

Este práctico se apoya en dos clases:

- la [10](../../clases/10-1-schrodinger-estacionaria.qmd): el Hamiltoniano discretizado, el dominio y la grilla como dos aproximaciones, y el desdoblamiento por túnel;
- la [11](../../clases/11-1-schrodinger-temporal.qmd): Crank–Nicolson, la referencia espectral y qué prueba la conservación de la norma.

Es individual. La pregunta es: **¿cuánto tarda una partícula en pasar de un pozo al otro de un doble pozo, y cuánta confianza merece ese número?**

El práctico tiene cuatro partes: un espectro con sus tests, la auditoría de un
informe, una evolución temporal que no da lo esperado y el paquete de
afirmación.

::: {.callout-important}

## Repositorio

Este práctico es **individual**. La cátedra crea un repositorio privado para cada estudiante, `fiscom-2026-07-doble-pozo-<usuario>`, y les envía una invitación de GitHub. Acéptenla y clonen el repositorio desde ese enlace. El equipo docente tiene acceso para seguir y revisar el trabajo; no creen una copia desde un template.

:::

## El modelo

Unidades con $\hbar=m=1$. El Hamiltoniano es

$$
\hat H=-\frac12\frac{d^2}{dx^2}+V(x),
$$

con un potencial `doble_pozo` de dos pozos de ancho $1$ y potencial nulo, separados por una barrera de ancho $s$ y altura $15$. La misma altura rodea a los pozos. Los dos niveles más bajos, $E_0$ y $E_1$, quedan separados por el **desdoblamiento** $\Delta E=E_1-E_0$.

El código está en `src/doblepozo/`:

| Módulo | Qué tiene |
|---|---|
| `modelos.py` | la grilla y el potencial |
| `espectro.py` | `espectro` (a completar) y `desdoblamiento` |
| `evolucion.py` | Crank–Nicolson, la evolución espectral exacta, el estado localizado |
| `analisis.py` | orden de convergencia, pendiente de $\ln y$, instante de un extremo |

Los puntos de la grilla son los **centros de las celdas** que cubren $[-L,L]$:
van de $-L+dx/2$ a $L-dx/2$. Así, los bordes del potencial, que son múltiplos
de `dx`, caen entre puntos; `doble_pozo` rechaza un borde que no lo sea.

La condición de Dirichlet del Hamiltoniano discretizado impone $\psi=0$ un
paso más allá del primer y del último centro. Por lo tanto, `L` fija la caja de
celdas, pero no coincide exactamente con la posición de esos ceros. Al comparar
con una solución continua deberán deducir el ancho efectivo correspondiente.
Esta convención es parte del modelo numérico; `L` y `dx` son dos aproximaciones
distintas y deben controlarse por separado.

## Parte 1 — Espectro

1. Completen `espectro` en `src/doblepozo/espectro.py`. No hace falta implementar un algoritmo de autovalores: usen `eigh_tridiagonal` y devuelvan las autofunciones normalizadas como funciones de onda.
2. Escriban los tres tests de `tests/test_espectro.py`: la caja de ancho $1$ contra su fórmula exacta, las propiedades de las autofunciones del doble pozo, y el oscilador armónico con valores absolutos. Elijan las tolerancias y justifíquenlas en `lab.md` mediante una estimación del error esperado o un estudio de refinamiento.
3. Comprueben que cada test falla si introducen a propósito un error en `espectro`. Un test que no detecta un `espectro` mal escrito no está controlando `espectro`. Registren en `lab.md` los errores que introdujeron y qué tests los detectaron.

## Parte 2 — Auditoría

Un asistente de IA produjo un informe a partir de este repositorio. Corre, da números razonables y tiene una figura prolija. Audítenlo siguiendo `auditoria/README.md`.

Escriban una entrada de `lab.md` con el formato de [auditar un informe](../../la-materia/03-entrega-tps.md#auditar-un-informe): si la conclusión vale, por qué y qué afirmación sí sostiene la evidencia.

## Parte 3 — Primera evolución

1. Corran `uv run python experiments/primera_evolucion.py`. Evoluciona con Crank–Nicolson un estado localizado en el pozo derecho e imprime el instante en que la probabilidad de ese pozo llega a su primer mínimo, junto con $\pi/\Delta E$.
2. Si los dos números no coinciden, averigüen **por qué** antes de tocar código o tolerancias. Clasifiquen el problema como de modelo, de método o de código.
3. Completen `test_crank_nicolson_converge_a_la_referencia_espectral` en `tests/test_evolucion.py`. La referencia espectral ya está en `evolucion.py`: es exacta en el tiempo para el mismo Hamiltoniano discretizado, pero conserva el error espacial y el efecto del dominio finito.
4. Si encontraron un defecto, el test y la corrección van en **commits separados**, el test primero.

> **Cambiar la tolerancia de un test para que pase no es arreglarlo.** Si deciden hacerlo, justifíquenlo en `lab.md` con evidencia.

## Parte 4 — Paquete de afirmación

**Pregunta:** ¿cuánto tarda la partícula en pasar de un pozo al otro, cómo depende ese tiempo de la separación $s$ y cuánta confianza merece el número?

"Pasar" tiene que definirse con un observable. Una opción: el instante en que la probabilidad de encontrar la partícula en $x>0$ llega a su primer mínimo.

1. **Antes de ejecutar `experiments/doble_pozo.py` o hacer los barridos de esta parte**, completen `question.md`: la pregunta precisa, el modelo y sus supuestos, las predicciones y los criterios de aceptación.
2. Escriban `experiments/doble_pozo.py`, que genere en `results/` todo lo que citen. Como mínimo:
   - $\Delta E$ para varias separaciones, con la pendiente de $\ln\Delta E$ contra $s$;
   - la convergencia de $\Delta E$ en `dx` y en $L$, **por separado**;
   - el instante de paso medido con Crank–Nicolson, comparado con la predicción y con el orden en `dt`.
   Guarden las tablas regenerables, al menos una figura de síntesis, los órdenes
   medidos y la variación que usan para decidir si cada resultado está
   convergido.
3. Completen `lab.md` con las entradas del experimento y ciérrenlo con la afirmación vigente, las limitaciones y las explicaciones alternativas.
4. Documenten en `ai-use.md` qué delegaron a la IA y cómo lo verificaron.

Ver [Paquete de afirmación](../../la-materia/03-entrega-tps.md).

## Versionar y entregar

Un commit por cada cambio que deja los tests en verde, con un mensaje que diga **por qué**. Se considera entregado el último commit subido al repositorio antes del horario límite indicado por la cátedra. Recuerden hacer `git push`: los cambios que sólo estén en su computadora no se revisan.

## Qué deberían poder explicar al terminar

- Por qué un Hamiltoniano discretizado necesita controles que no salgan de la misma matriz.
- Qué prueba y qué no prueba que la norma se conserve.
- Cómo se separan el error del paso temporal y el espacial con una referencia
  exacta en el tiempo para el mismo Hamiltoniano discretizado.
- Qué observable define un "tiempo de paso" y por qué el período no es ese tiempo.
