# Segment Tree

---

## Antes de empezar

Este documento explica el Segment Tree desde la motivación hasta cada variante, priorizando el *por qué* sobre el *cómo*. Cuando termines, podrás reconstruir la estructura desde cero — porque entenderás la razón detrás de cada decisión de diseño.

Al final podrás:
- Construir un Segment Tree para cualquier operación asociativa
- Extenderlo con Lazy Propagation para actualizaciones de rango eficientes
- Aplicarlo sobre matrices (2D)
- Usar la variante Persistente para mantener versiones históricas
- Saber cuándo usar cada variante, porque entenderás qué problema resuelve cada una

---

## Parte 1: Segment Tree clásico

### El problema y la idea

Tienes un arreglo de números. Te van a hacer dos tipos de operaciones, mezcladas:
1. "¿Cuál es la suma entre la posición $L$ y la posición $R$?"
2. "Cambia el valor de la posición $p$ a $x$."

Con una Sparse Table podrías responder consultas en $O(1)$, pero no soporta actualizaciones — tendrías que reconstruir toda la tabla cada vez que un valor cambia. Con un arreglo de sumas acumuladas, las consultas son $O(1)$ pero cada actualización es $O(n)$.

El Segment Tree logra $O(\log n)$ para ambas. No es el más rápido en ninguna por separado, pero es rápido en **ambas al mismo tiempo**. Y esa es la clave: necesitas una estructura que balancee consultas y actualizaciones.

La idea fundamental: dividir el arreglo en segmentos organizados como un árbol binario. Cada nodo es responsable de un rango. Actualizar un valor solo requiere recalcular los nodos en el camino de la hoja a la raíz — y ese camino tiene largo $\log_2(n)$.

---

### Cómo se generan los segmentos

Antes de hablar de consultas o actualizaciones, necesitas entender cómo nace el árbol. El proceso es simple: empiezas con el rango completo y lo partes por la mitad. Cada mitad la partes otra vez. Repites hasta que cada segmento tenga un solo elemento.

La regla de partición es siempre la misma: el punto medio $m = \lfloor (l + r) / 2 \rfloor$ divide $[l, r]$ en $[l, m]$ y $[m+1, r]$.

Arreglo de ejemplo (lo usaremos en todo el tutorial):

```
Índice:  0    1    2    3    4    5    6    7
Valor:  [3,   1,   4,   1,   5,   9,   2,   6]
```

Veámoslo paso a paso:

**Paso 1** — Empezamos con el rango completo:
$$[0, 7]$$

**Paso 2** — Lo partimos por la mitad ($m = 3$):
$$[0, 7] \rightarrow [0, 3] \quad y \quad [4, 7]$$

**Paso 3** — Cada mitad se parte otra vez:
$$[0, 3] \rightarrow [0, 1] \quad y \quad [2, 3]$$
$$[4, 7] \rightarrow [4, 5] \quad y \quad [6, 7]$$

**Paso 4** — Otra vez:
$$[0, 1] \rightarrow [0, 0] \quad y \quad [1, 1]$$
$$[2, 3] \rightarrow [2, 2] \quad y \quad [3, 3]$$
$$[4, 5] \rightarrow [4, 4] \quad y \quad [5, 5]$$
$$[6, 7] \rightarrow [6, 6] \quad y \quad [7, 7]$$

Los segmentos de un solo elemento son las **hojas** — ahí se detiene la partición. El árbol resultante:

```mermaid
graph TD
    N1["[0, 7]"] --> N2["[0, 3]"]
    N1 --> N3["[4, 7]"]
    N2 --> N4["[0, 1]"]
    N2 --> N5["[2, 3]"]
    N3 --> N6["[4, 5]"]
    N3 --> N7["[6, 7]"]
    N4 --> N8["[0, 0]"]
    N4 --> N9["[1, 1]"]
    N5 --> N10["[2, 2]"]
    N5 --> N11["[3, 3]"]
    N6 --> N12["[4, 4]"]
    N6 --> N13["[5, 5]"]
    N7 --> N14["[6, 6]"]
    N7 --> N15["[7, 7]"]
```

> [!NOTE]
> La forma del árbol **no depende de los valores del arreglo**. Solo depende del tamaño $n$. Un arreglo de 8 elementos siempre produce este mismo árbol. Los valores determinan qué se guarda en cada nodo, no la estructura.

Observa algo importante sobre cada nivel:
- **Nivel 0** (raíz): un solo segmento cubre todo — resolución mínima.
- **Nivel 1**: dos segmentos, cada uno cubre la mitad — el doble de resolución.
- **Nivel 2**: cuatro segmentos — resolución cuádruple.
- **Nivel 3** (hojas): ocho segmentos, uno por elemento — resolución máxima.

Cada nivel es una **partición completa** del arreglo: los segmentos no se solapan y juntos cubren todo. Bajar un nivel es "aumentar la resolución". Subir es "perder detalle pero ganar visión global". Esa dualidad es la que permite tanto consultas como actualizaciones eficientes.

> [!TIP]
> **¿Por qué binario y no ternario o cuaternario?** Porque partir en 2 da la mejor relación entre altura del árbol ($\log_2 n$ niveles) y trabajo por nodo (comparar 2 hijos). Un árbol ternario tendría menos niveles ($\log_3 n$) pero más trabajo por nodo. El binario es el punto óptimo — y el más simple de implementar.

---

### Llenar los valores: de abajo hacia arriba

Una vez que la estructura existe, la llenamos:

1. Cada **hoja** copia su valor del arreglo: el nodo $[i, i]$ guarda $A[i]$.
2. Cada **nodo interno** calcula su valor combinando los de sus dos hijos.

Con nuestro arreglo $[3, 1, 4, 1, 5, 9, 2, 6]$:

**Hojas:**
- $[0,0] = 3$, $[1,1] = 1$, $[2,2] = 4$, $[3,3] = 1$, $[4,4] = 5$, $[5,5] = 9$, $[6,6] = 2$, $[7,7] = 6$

**Nivel 1** (combinan hijos):
- $[0,1] = 3 + 1 = 4$
- $[2,3] = 4 + 1 = 5$
- $[4,5] = 5 + 9 = 14$
- $[6,7] = 2 + 6 = 8$

**Nivel 2:**
- $[0,3] = 4 + 5 = 9$
- $[4,7] = 14 + 8 = 22$

**Raíz:**
- $[0,7] = 9 + 22 = 31$

```mermaid
graph TD
    N1["[0, 7] sum=31"] --> N2["[0, 3] sum=9"]
    N1 --> N3["[4, 7] sum=22"]
    N2 --> N4["[0, 1] sum=4"]
    N2 --> N5["[2, 3] sum=5"]
    N3 --> N6["[4, 5] sum=14"]
    N3 --> N7["[6, 7] sum=8"]
    N4 --> N8["[0] = 3"]
    N4 --> N9["[1] = 1"]
    N5 --> N10["[2] = 4"]
    N5 --> N11["[3] = 1"]
    N6 --> N12["[4] = 5"]
    N6 --> N13["[5] = 9"]
    N7 --> N14["[6] = 2"]
    N7 --> N15["[7] = 6"]
```

Cada nodo interno es un "resumen" de lo que está debajo. No guarda datos nuevos — solo la combinación de sus hijos. Si un hijo cambia, el padre se recalcula. Esa propiedad es la que permite actualizaciones eficientes.

La construcción visita cada nodo una vez. Hay $2n - 1$ nodos. Complejidad: $O(n)$.

---

### Las 3 reglas: el corazón del Segment Tree

Cada nodo tiene un rango fijo $[l, r]$ — el segmento del arreglo del que es responsable. Cuando llega una operación con un rango $[L, R]$ (la consulta o actualización), el nodo se pregunta:

**"Mi rango $[l, r]$, qué relación tiene con $[L, R]$?"**

Solo hay 3 casos posibles:

---

**Caso 1: Completamente fuera** — mi rango no toca $[L, R]$ en absoluto.

```
Operación:          [L────────R]
Mi rango:    [l──r]                        
```

No tengo nada que aportar. Devuelvo el elemento neutro ($0$ para suma, $\infty$ para mínimo) y no hago nada más.

---

**Caso 2: Completamente dentro** — mi rango está totalmente contenido en $[L, R]$.

```
Operación:    [L──────────────────R]
Mi rango:          [l────────r]
```

Toda mi información es relevante. Devuelvo mi valor directamente — no necesito bajar a mis hijos porque ya tengo la respuesta completa para todo mi segmento.

---

**Caso 3: Intersección parcial** — mi rango se solapa parcialmente con $[L, R]$.

```
Operación:         [L────────R]
Mi rango:    [l────────────r]
```

Parte de mi rango es relevante y parte no. No puedo responder directamente. Tengo que **preguntarle a mis dos hijos** y combinar lo que me digan.

---

> [!IMPORTANT]
> Estas 3 reglas son el patrón universal del Segment Tree. **Todas** las operaciones (construir, consultar, actualizar) las usan. La única diferencia es qué acción toman en cada caso. Si entiendes esto, entiendes el Segment Tree completo.

Las condiciones en términos de comparaciones:
- Caso 1 (fuera): $L > r$ o $R < l$
- Caso 2 (dentro): $L \leq l$ y $r \leq R$
- Caso 3 (parcial): todo lo demás

---

### Consultar un rango

Consulta: suma de $[2, 6]$.

La raíz cubre $[0, 7]$. Su rango se solapa parcialmente con $[2, 6]$ — es el Caso 3. Baja a sus hijos.

- Hijo izquierdo $[0, 3]$: solapa parcialmente con $[2, 6]$. Caso 3 — baja.
  - $[0, 1]$: completamente fuera de $[2, 6]$ (Caso 1). Devuelve $0$.
  - $[2, 3]$: completamente dentro de $[2, 6]$ (Caso 2). Devuelve $5$.
- Hijo derecho $[4, 7]$: solapa parcialmente. Caso 3 — baja.
  - $[4, 5]$: completamente dentro (Caso 2). Devuelve $14$.
  - $[6, 7]$: solapa parcialmente. Caso 3 — baja.
    - $[6]$: completamente dentro (Caso 2). Devuelve $2$.
    - $[7]$: completamente fuera (Caso 1). Devuelve $0$.

```mermaid
graph TD
    N1["[0..7] PARCIAL"] --> N2["[0..3] PARCIAL"]
    N1 --> N3["[4..7] PARCIAL"]
    N2 --> N4["[0..1] FUERA → 0"]
    N2 --> N5["[2..3] DENTRO → 5"]
    N3 --> N6["[4..5] DENTRO → 14"]
    N3 --> N7["[6..7] PARCIAL"]
    N7 --> N14["[6] DENTRO → 2"]
    N7 --> N15["[7] FUERA → 0"]
```

Resultado: $5 + 14 + 2 = 21$

Verificación: $4 + 1 + 5 + 9 + 2 = 21$

**Por qué es $O(\log n)$:** La clave es el Caso 2. Cada vez que un nodo cae completamente dentro de $[L, R]$, funciona como un **atajo** — devuelve la respuesta de todo su segmento sin bajar a ninguno de sus descendientes. Eso es potencialmente miles de nodos que no se visitan. Sin esos atajos, tendrías que bajar hasta cada hoja relevante y sería $O(n)$.

En cada nivel del árbol, como máximo 2 nodos caen en Caso 3 (los de los bordes del rango $[L, R]$). Todos los demás se resuelven inmediatamente con Caso 1 o Caso 2. La profundidad es $\log_2(n)$. Total: $O(\log n)$.

---

### Actualizar un elemento

Actualización: cambiar $A[5]$ de $9$ a $0$.

Aquí no hay un rango $[L, R]$ — hay una sola posición $p = 5$. El recorrido es más simple: en cada nodo, miras si $p$ cae en el hijo izquierdo o el derecho, y bajas solo por ese lado. Es un camino recto de la raíz a la hoja.

Al llegar a la hoja, cambias su valor. Al volver, cada nodo en el camino recalcula su valor como la suma de sus dos hijos.

```
Camino: [0..7] → [4..7] → [4..5] → [5]

Cambios:
  [5]:    9 → 0
  [4..5]: 14 → 5      (recalculado: 5 + 0)
  [4..7]: 22 → 13     (recalculado: 5 + 8)
  [0..7]: 31 → 22     (recalculado: 9 + 13)
```

Solo $\log_2(n)$ nodos se tocan. Todo lo demás permanece intacto.

> [!TIP]
> Observa la asimetría: en la consulta bajas a **ambos** hijos cuando hay intersección parcial. En la actualización puntual bajas a **un solo** hijo — el que contiene la posición. Eso es porque una posición solo puede estar en un lado de la partición, nunca en ambos. El camino raíz-hoja es único.

---

### El patrón común

Todas las operaciones siguen el mismo esqueleto: bajar por el árbol, decidir en cada nodo qué hacer según las 3 reglas, y al volver recalcular.

| | Build | Query | Update |
|---|---|---|---|
| En la hoja | Copiar $A[l]$ | Devolver valor | Asignar nuevo valor |
| Caso 1 | — | Devolver neutro | — |
| Caso 2 | — | Devolver valor del nodo | — |
| Caso 3 | Siempre baja a ambos hijos | Baja a ambos, combina | Baja solo al hijo que contiene $p$ |
| Al subir | Combinar hijos | Combinar respuestas | Recalcular combinando hijos |

---

### Operaciones compatibles

Funciona para cualquier operación **asociativa** con elemento neutro:

| Operación | Elemento neutro |
|-----------|:-:|
| Suma | $0$ |
| Producto | $1$ |
| Mínimo | $+\infty$ |
| Máximo | $-\infty$ |
| GCD | $0$ |
| XOR | $0$ |

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Construcción | $O(n)$ | $O(4n)$ |
| Consulta de rango | $O(\log n)$ | — |
| Actualización puntual | $O(\log n)$ | — |

---

### Cómo se almacena en memoria

El árbol se guarda en un **arreglo plano**. No necesitas punteros. La relación entre un nodo y sus hijos es puramente aritmética:

- El hijo izquierdo del nodo $i$ está en la posición $2i$
- El hijo derecho del nodo $i$ está en la posición $2i + 1$
- El padre del nodo $i$ está en la posición $\lfloor i/2 \rfloor$

La raíz está en la posición $1$ (no en $0$ — por eso se desperdicia la posición $0$).

**¿Por qué $4n$ de espacio y no $2n$?** Un árbol binario completo con $n$ hojas tiene $2n - 1$ nodos. Pero si $n$ no es potencia de 2, el último nivel puede estar parcialmente lleno y la indexación por $2i$/$2i+1$ puede necesitar posiciones más allá de $2n$. Usar $4n$ garantiza que siempre alcance sin importar el valor de $n$.

---

### Qué pasa cuando $n$ no es potencia de 2

Si $n = 6$ en vez de $8$, el árbol no es perfectamente balanceado. Algunas ramas son más profundas que otras:

$$[0, 5] \rightarrow [0, 2] \quad y \quad [3, 5]$$
$$[0, 2] \rightarrow [0, 1] \quad y \quad [2, 2]$$

El nodo $[2, 2]$ es hoja en el nivel 2, mientras que $[0, 1]$ se parte una vez más. Esto no afecta la corrección — las 3 reglas funcionan igual. Solo significa que la altura real puede ser $\lceil \log_2(n) \rceil$ en vez de exactamente $\log_2(n)$. La complejidad sigue siendo $O(\log n)$.

---

## Parte 2: Segment Tree con Lazy Propagation

### El problema

El Segment Tree clásico actualiza **un elemento** en $O(\log n)$. Pero si necesitas sumar $\Delta$ a **todo un rango** $[L, R]$, tendrías que llamar Update para cada posición: $O((R - L + 1) \cdot \log n)$. Inaceptable.

La pregunta: **podemos actualizar un rango completo en $O(\log n)$?**

---

### La intuición: no hagas trabajo que nadie va a usar

Imagina que te piden "suma 5 a las posiciones 0 hasta 7". Eso afecta todo el arreglo. El enfoque ingenuo baja hasta cada una de las 8 hojas y les suma 5.

Pero la raíz cubre $[0..7]$ — que es exactamente el Caso 2 (completamente dentro). Si nadie va a preguntar por subrangos individuales todavía, bajar es trabajo inútil. Simplemente **anota** en la raíz: "tengo pendiente sumar 5 a todo lo que está debajo de mí". Si después preguntan por todo $[0..7]$, la respuesta es directa: la suma original más $5 \times 8$.

Solo si después preguntan por un subrango (digamos $[2, 4]$), **en ese momento** propagas la anotación un nivel abajo — porque ahora sí necesitas que los hijos tengan la información correcta.

Esa es toda la idea de Lazy Propagation: **postergar el trabajo hasta que sea necesario**.

---

### Qué almacena cada nodo ahora

En el clásico, cada nodo tenía un solo valor (la suma de su segmento). Ahora tiene dos:

| | Qué es | Significado |
|---|---|---|
| **tree[nodo]** | El valor actual | La suma del segmento, ya actualizada con todo lo que le aplicaron directamente a este nodo |
| **lazy[nodo]** | La deuda pendiente | Lo que todavía no le pasé a mis hijos. Si es $0$, no debo nada |

Piénsalo como un sistema de deudas. Cuando te llega una actualización de rango y caes en Caso 2, en vez de bajar a cobrarles a tus hijos, simplemente anotas la deuda. Tus hijos no se enteran — hasta que alguien necesite preguntarles algo directamente.

---

### La operación nueva: propagar la deuda (Push Down)

Antes de bajar a los hijos de un nodo (Caso 3), necesitas pagarles lo que les debes. Eso es Push Down:

1. A cada hijo le sumas la deuda multiplicada por su tamaño (porque la deuda es "sumar $\Delta$ a cada elemento", y el hijo tiene varios elementos).
2. Le transfieres la deuda a cada hijo (para que ellos se la cobren a sus propios hijos cuando sea necesario).
3. Limpias tu deuda — ya la pagaste un nivel abajo.

Esto no baja hasta las hojas. Solo paga un nivel. Los nietos no se enteran hasta que alguien visite a los hijos directamente.

---

### El árbol auxiliar: misma forma, diferente propósito

El arreglo $\text{lazy}$ tiene exactamente la misma estructura que $\text{tree}$ — un valor por nodo, organizado como el mismo árbol binario. Pero su propósito es diferente:

- $\text{tree}$ responde la pregunta "¿cuánto vale este segmento **ahora**?"
- $\text{lazy}$ responde la pregunta "¿cuánto le **debo** a mis hijos que todavía no les pagué?"

Son dos árboles paralelos con la misma forma. Cuando operas sobre el Segment Tree, siempre consultas ambos: primero verificas si hay deuda ($\text{lazy}$), y luego usas el valor ($\text{tree}$).

---

### El orden: qué pasa primero

Esto es crucial para entender Lazy Propagation. El orden estricto en cada nodo es:

1. **Revisar si tengo deuda** — antes de hacer cualquier otra cosa.
2. **Si voy a bajar a mis hijos (Caso 3)** → primero pago la deuda (Push Down). Esto garantiza que mis hijos tengan información correcta antes de que les pregunte algo.
3. **Si NO voy a bajar (Caso 1 o Caso 2)** → no necesito pagar nada. La deuda se queda ahí esperando.

La regla es simple: **Push Down solo ocurre cuando vas a bajar**. Si no bajas, la deuda no se mueve.

---

### Qué pasa cuando llegan múltiples updates antes de una query

Las deudas **se acumulan**. Si primero llega "suma $+3$ a $[0, 7]$" y después "suma $+5$ a $[0, 7]$", la raíz no necesita bajar en ninguno de los dos — ambos son Caso 2. Simplemente:

- Primer update: $\text{tree}[\text{raíz}] += 3 \times 8 = 24$, $\text{lazy}[\text{raíz}] = 3$
- Segundo update: $\text{tree}[\text{raíz}] += 5 \times 8 = 40$, $\text{lazy}[\text{raíz}] = 3 + 5 = 8$

La deuda se sumó. Cuando finalmente alguien haga una consulta que requiera bajar, los hijos recibirán la deuda acumulada de $8$ de una sola vez — no importa si vino de un update o de diez.

> [!NOTE]
> Esto es lo que hace a Lazy Propagation eficiente: si mil updates consecutivos afectan al mismo nodo sin que nadie pregunte por sus hijos, la deuda se acumula en $O(1)$ cada vez. Solo se paga cuando es necesario.

---

### Cómo cambian las operaciones

Las 3 reglas siguen siendo exactamente las mismas. La única diferencia: **en el Caso 3, antes de bajar a los hijos, haces Push Down**.

#### Actualización de rango

Cuando llega "suma $\Delta$ a $[L, R]$", cada nodo se pregunta lo mismo de siempre:

- **Caso 1 (fuera):** no me afecta. No hago nada.
- **Caso 2 (dentro):** me afecta completamente. Actualizo mi valor ($\text{tree} += \Delta \times \text{mi tamaño}$) y anoto la deuda ($\text{lazy} += \Delta$). **No bajo.** Esa es la magia — me detengo aquí.
- **Caso 3 (parcial):** me afecta parcialmente. **Primero pago mi deuda** (Push Down). Luego bajo a mis dos hijos. Al volver, recalculo mi valor como la suma de mis hijos.

#### Consulta de rango

Cuando preguntan por $[L, R]$:

- **Caso 1 (fuera):** devuelvo $0$.
- **Caso 2 (dentro):** devuelvo mi valor. (Ya es correcto porque las actualizaciones que me afectan ya están reflejadas en tree[nodo].)
- **Caso 3 (parcial):** **primero pago mi deuda** (Push Down). Luego bajo a mis dos hijos y combino sus respuestas.

La consulta es **idéntica** al clásico con una sola línea extra: Push Down antes de bajar.

---

### Ejemplo

Arreglo: $[3, 1, 4, 1, 5, 9, 2, 6]$. Operación: sumar $+3$ a posiciones $[1, 5]$.

La raíz $[0..7]$ tiene intersección parcial con $[1, 5]$. Push Down (no tiene deuda, nada que hacer). Baja a sus hijos:

- $[0..3]$: parcial con $[1, 5]$. Push Down. Baja:
  - $[0..1]$: parcial con $[1, 5]$. Push Down. Baja:
    - $[0]$: fuera de $[1, 5]$. No hace nada.
    - $[1]$: dentro de $[1, 5]$. Suma $3 \times 1 = 3$. Valor: $1 + 3 = 4$.
  - Recalcula $[0..1]$: $3 + 4 = 7$.
  - $[2..3]$: **completamente dentro** de $[1, 5]$. Caso 2: suma $3 \times 2 = 6$. Valor: $5 + 6 = 11$. Anota $\text{lazy} = 3$. **No baja.**
- Recalcula $[0..3]$: $7 + 11 = 18$.

- $[4..7]$: parcial con $[1, 5]$. Push Down. Baja:
  - $[4..5]$: **completamente dentro** de $[1, 5]$. Caso 2: suma $3 \times 2 = 6$. Valor: $14 + 6 = 20$. Anota $\text{lazy} = 3$. **No baja.**
  - $[6..7]$: fuera de $[1, 5]$. No hace nada.
- Recalcula $[4..7]$: $20 + 8 = 28$.

Recalcula raíz $[0..7]$: $18 + 28 = 46$.

#### Estado de ambos árboles después de $\text{RangeUpdate}(1, 5, +3)$

**Árbol tree (valores actuales):**

```mermaid
graph TD
    T1["[0,7] = 46"] --> T2["[0,3] = 18"]
    T1 --> T3["[4,7] = 28"]
    T2 --> T4["[0,1] = 7"]
    T2 --> T5["[2,3] = 11"]
    T3 --> T6["[4,5] = 20"]
    T3 --> T7["[6,7] = 8"]
    T4 --> T8["[0] = 3"]
    T4 --> T9["[1] = 4"]
```

**Árbol lazy (deudas pendientes):**

```mermaid
graph TD
    L1["[0,7] lazy=0"] --> L2["[0,3] lazy=0"]
    L1 --> L3["[4,7] lazy=0"]
    L2 --> L4["[0,1] lazy=0"]
    L2 --> L5["[2,3] lazy=3"]
    L3 --> L6["[4,5] lazy=3"]
    L3 --> L7["[6,7] lazy=0"]
```

Observa la relación entre ambos:
- Los nodos con $\text{lazy} = 0$ ya están completamente al día — sus valores en $\text{tree}$ son definitivos.
- Los nodos con $\text{lazy} = 3$ (como $[2,3]$ y $[4,5]$) tienen su propio valor correcto ($11$ y $20$ ya incluyen el $+3$), pero sus **hijos** todavía no saben que les deben $3$. Si alguien baja a preguntar por $[2, 2]$ o $[4, 4]$, primero se dispara Push Down.
- El nodo $[1]$ (hoja) recibió el $+3$ directamente porque se llegó hasta ella en el recorrido. No tiene lazy porque las hojas no tienen hijos a quienes deberles.

Los nodos $[2..3]$ y $[4..5]$ tienen $\text{lazy} = 3$. Sus hijos **no saben** que les deben 3. Si mañana alguien pregunta por $[2, 2]$, recién en ese momento $[2..3]$ hará Push Down y le pagará a $[2]$ y $[3]$.

---

### Cuándo se dispara Push Down y cuándo no

Para que quede absolutamente claro:

| Situación del nodo | ¿Hace Push Down? | Por qué |
|---|---|---|
| Caso 1 (fuera) | No | No voy a bajar, no necesito que mis hijos estén actualizados |
| Caso 2 (dentro) en **query** | No | Devuelvo mi valor directamente, no necesito a mis hijos |
| Caso 2 (dentro) en **update** | No | Me detengo aquí y anoto la deuda, no bajo |
| Caso 3 (parcial) | **Sí** | Voy a bajar a mis hijos, necesito que tengan información correcta antes |

> [!IMPORTANT]
> Push Down es un **requisito previo para bajar**, no una operación independiente. Solo se ejecuta en el Caso 3, justo antes de la recursión. Si nunca bajas, nunca se propaga. Eso es lo que mantiene la eficiencia — la mayoría de los nodos nunca necesitan propagar.

Nota sobre las hojas: una hoja no tiene hijos, por lo tanto nunca necesita hacer Push Down. Si una hoja tiene $\text{lazy} \neq 0$, simplemente se suma a su valor directamente — no hay nadie debajo a quien propagar. En la práctica, las hojas rara vez acumulan lazy porque las actualizaciones se detienen en nodos más altos (Caso 2).

---

### No todas las operaciones lazy son iguales

En nuestro ejemplo, el lazy acumula **sumas**: si llegan $+3$ y después $+5$, el lazy se vuelve $8$. Pero hay otro tipo común de operación: **asignar** un valor a todo un rango ("haz que todas las posiciones de $[L, R]$ valgan $x$").

La diferencia es cómo se combinan múltiples lazys pendientes:

| Tipo de update | Cómo se acumula el lazy | Push Down al hijo |
|---|---|---|
| Sumar $\Delta$ | $\text{lazy} += \Delta$ (se suman) | $\text{tree[hijo]} += \text{lazy} \times \text{tamaño}$, $\text{lazy[hijo]} += \text{lazy}$ |
| Asignar $x$ | $\text{lazy} = x$ (se reemplaza) | $\text{tree[hijo]} = \text{lazy} \times \text{tamaño}$, $\text{lazy[hijo]} = \text{lazy}$ |

Con asignación, un lazy nuevo **borra** el anterior — porque "asignar 7" después de "asignar 3" significa que el 3 nunca importó. Con suma, ambos importan y se acumulan.

> [!TIP]
> Si tu problema mezcla ambos tipos (sumar Y asignar), necesitas un lazy más complejo que lleve ambas operaciones y sepa cuál tiene prioridad. Eso se llama "lazy compuesto" y es un tema avanzado.

---

### Por qué es $O(\log n)$

Igual que en el clásico: en cada nivel, como máximo 2 nodos caen en Caso 3. Los nodos en Caso 2 se detienen sin bajar — eso es lo que ahorra trabajo. Push Down es $O(1)$ por nodo (solo toca los dos hijos directos). Total: $O(\log n)$.

---

### Resumen: qué cambió vs el clásico

| | Segment Tree clásico | Con Lazy |
|---|---|---|
| Cada nodo almacena | Solo $\text{tree}$ | $\text{tree}$ + $\text{lazy}$ |
| Actualización puntual | $O(\log n)$ | $O(\log n)$ (igual) |
| Actualización de rango | $O(n \log n)$ | $O(\log n)$ |
| Antes de bajar en Caso 3 | Nada | Push Down |
| Caso 2 en actualización | No existe (siempre baja a la hoja) | Se detiene y anota la deuda |

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Construcción | $O(n)$ | $O(4n)$ para tree + $O(4n)$ para lazy |
| Consulta de rango | $O(\log n)$ | — |
| Actualización de rango | $O(\log n)$ | — |

---

## Parte 3: Segment Tree 2D

### El salto a dos dimensiones

Si los datos están en una **matriz** de $n \times m$ y necesitas consultar sumas sobre rectángulos y actualizar celdas individuales, necesitas extender la idea a dos dimensiones.

La solución: un **Segment Tree de Segment Trees**. Un árbol externo sobre las filas, donde cada nodo contiene un árbol interno sobre las columnas.

---

### Cómo funciona

Las 3 reglas se aplican **dos veces** — una por dimensión:

1. En el árbol externo, descompones el rango de filas $[r_1, r_2]$ según las 3 reglas. Eso te da $O(\log n)$ nodos.
2. Para cada nodo que cae en Caso 2 (dentro), consultas su árbol interno en el rango de columnas $[c_1, c_2]$ — aplicando las mismas 3 reglas. Eso toma $O(\log m)$.

Total: $O(\log n \cdot \log m)$ por consulta y por actualización.

Para actualizar una celda $(x, y)$: bajas en el árbol externo hasta la hoja de fila $x$, actualizas su árbol interno en posición $y$, y al subir recalculas los árboles internos de cada nodo ancestro.

---

### Ejemplo

Matriz $4 \times 4$:
```
     c0  c1  c2  c3
r0 [  1   2   3   4 ]
r1 [  5   6   7   8 ]
r2 [  9  10  11  12 ]
r3 [ 13  14  15  16 ]
```

Consulta: suma del rectángulo $(1, 1)$ a $(2, 3)$ — filas $1$ a $2$, columnas $1$ a $3$.

**Paso 1 — Árbol externo (filas):**
- Raíz $[\text{filas } 0..3]$: parcial con $[1, 2]$. Baja.
  - $[\text{filas } 0..1]$: parcial con $[1, 2]$. Baja.
    - $[\text{fila } 0]$: fuera de $[1, 2]$. Devuelve $0$.
    - $[\text{fila } 1]$: dentro de $[1, 2]$. Consulta su árbol interno en $[1, 3]$.
  - $[\text{filas } 2..3]$: parcial con $[1, 2]$. Baja.
    - $[\text{fila } 2]$: dentro de $[1, 2]$. Consulta su árbol interno en $[1, 3]$.
    - $[\text{fila } 3]$: fuera de $[1, 2]$. Devuelve $0$.

**Paso 2 — Árboles internos (columnas):**
- Árbol interno de fila $1$, consulta $[1, 3]$: $6 + 7 + 8 = 21$
- Árbol interno de fila $2$, consulta $[1, 3]$: $10 + 11 + 12 = 33$

**Resultado:** $21 + 33 = 54$

Verificación: $6 + 7 + 8 + 10 + 11 + 12 = 54$

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Construcción | $O(n \cdot m)$ | $O(n \cdot m)$ |
| Consulta de rectángulo | $O(\log n \cdot \log m)$ | — |
| Actualización puntual | $O(\log n \cdot \log m)$ | — |

> [!NOTE]
> Comparación con Sparse Table 2D: la Sparse Table tiene consultas $O(1)$ pero no soporta actualizaciones y usa mucha más memoria. El Segment Tree 2D soporta actualizaciones y usa $O(n \cdot m)$ de memoria.

---

## Parte 4: Segment Tree Persistente

### Por qué querríamos versiones

Hay problemas donde necesitas consultar **estados anteriores** del arreglo:

- "Después de la $k$-ésima operación, cuál es la suma de $[L, R]$?"
- "¿Cuál es el $k$-ésimo elemento más pequeño en $[L, R]$?"
- Crear "branches" — una nueva versión basada en una versión antigua, no la más reciente.

La solución ingenua (copiar todo el árbol por cada versión) cuesta $O(n)$ por versión. Inaceptable.

---

### La observación clave

Cuando actualizas un elemento, solo $O(\log n)$ nodos cambian — los del camino de la hoja a la raíz. Los demás $2n - 1 - \log n$ nodos quedan idénticos entre la versión anterior y la nueva.

Entonces: **no copies lo que no cambió**. Crea solo los nodos nuevos y apunta al resto de la versión anterior.

---

### Cómo funciona: path copying

Cada actualización produce una **nueva raíz** que comparte la mayoría de los nodos con la versión anterior:

```mermaid
graph TD
    subgraph "Version 0"
        R0["raiz v0 [0..7]"] --> L0["[0..3]"]
        R0 --> R0R["[4..7]"]
        R0R --> R0RL["[4..5]"]
        R0R --> R0RR["[6..7]"]
    end

    subgraph "Version 1 (update pos 5)"
        R1["raiz v1 [0..7]"] --> L0
        R1 --> R1R["[4..7] NUEVO"]
        R1R --> R1RL["[4..5] NUEVO"]
        R1R --> R0RR
    end
```

La versión 1 comparte $[0..3]$ y $[6..7]$ con la versión 0 — son exactamente los mismos nodos en memoria. Solo se crearon 3 nodos nuevos.

Guardas un arreglo de raíces: $\text{roots}[t]$ = raíz de la versión $t$. Para consultar la versión $t$, simplemente usas $\text{roots}[t]$ como punto de partida — las 3 reglas funcionan igual, porque el árbol tiene la misma forma.

Para "branching": si quieres crear una versión basada en la versión 3 (no la más reciente), haces la actualización partiendo de $\text{roots}[3]$. La nueva versión hereda todo lo que no cambió de la versión 3. Como git branches.

---

### Ejemplo: consultar el pasado

Arreglo inicial: $[3, 1, 4, 1, 5]$. Suma total $= 14$.

- **Versión 0**: estado original. $\text{roots}[0]$ apunta al árbol con suma $14$.
- **Operación**: cambiar $A[2]$ de $4$ a $10$. Se crea versión 1.
- **Versión 1**: $[3, 1, 10, 1, 5]$. Suma total $= 20$. $\text{roots}[1]$ apunta al árbol nuevo.

Ahora te preguntan: "¿Cuál es la suma de $[0, 4]$ en la **versión 0**?"

Respuesta: $\text{Query}(\text{roots}[0], 0, 4) = 14$. El árbol original sigue intacto — $\text{roots}[0]$ apunta a nodos que nunca se modificaron.

Y si preguntan por la versión 1: $\text{Query}(\text{roots}[1], 0, 4) = 20$. Los nodos nuevos tienen el valor actualizado.

Ambas versiones coexisten en memoria simultáneamente, compartiendo los nodos que no cambiaron.

---

### Diferencia clave con el clásico

En el Segment Tree clásico, los nodos se almacenan en un arreglo y se modifican in-place (el hijo izquierdo del nodo $i$ es $2i$, el derecho es $2i + 1$). **Eso destruye la versión anterior.**

En el persistente, cada nodo tiene punteros explícitos a sus hijos. Cuando actualizas, **creas un nodo nuevo** y le pones los punteros: uno apunta al hijo nuevo (el que cambió) y otro apunta al hijo viejo (que se comparte). Nunca modificas un nodo existente.

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Construcción | $O(n)$ | $O(n)$ |
| Consulta (cualquier version) | $O(\log n)$ | — |
| Actualización (crea nueva versión) | $O(\log n)$ | $O(\log n)$ nuevos nodos |
| Espacio total con $q$ updates | — | $O(n + q \cdot \log n)$ |

---

## Cuándo usar cada estructura

Una vez que conoces las tres estructuras principales para consultas de rango, la decisión depende de qué combinación de operaciones necesitas:

| Criterio | Sparse Table | Fenwick Tree | Segment Tree |
|----------|:---:|:---:|:---:|
| Consulta de rango | $O(1)$ | $O(\log n)$ | $O(\log n)$ |
| Actualización puntual | No soporta | $O(\log n)$ | $O(\log n)$ |
| Actualización de rango | No soporta | $O(\log n)$ con diferencias | $O(\log n)$ con Lazy |
| Operaciones soportadas | Solo idempotentes | Solo con inversa (suma, XOR) | Cualquier asociativa |
| Memoria | $O(n \log n)$ | $O(n)$ | $O(4n)$ |
| Complejidad de implementación | Baja | Baja | Media-Alta |

**Criterios de selección:**

- **Arreglo estático, operación idempotente** → Sparse Table. Consultas en $O(1)$, imbatible cuando no hay actualizaciones.
- **Arreglo dinámico, operación con inversa** (suma, XOR) → Fenwick Tree. Misma complejidad que Segment Tree, implementación más simple y constante más baja.
- **Arreglo dinámico, operación sin inversa** (mínimo, máximo, GCD) → Segment Tree. El Fenwick no puede resolver estas operaciones.
- **Actualizaciones de rango** → Segment Tree con Lazy Propagation.
- **Acceso a versiones anteriores** → Segment Tree Persistente. No existe equivalente en las otras estructuras.

> [!NOTE]
> "Operación con inversa" significa que dado el resultado de combinar un conjunto, puedes recuperar el resultado sin un elemento específico. La suma tiene inversa (restar). El XOR tiene inversa (XOR otra vez). El mínimo no: si el mínimo de un rango es $3$, determinar el mínimo sin cierto elemento requiere recalcular. Esa limitación define cuándo el Fenwick no alcanza y se necesita un Segment Tree.

---

## Cierre

El Segment Tree es la estructura más versátil para consultas y actualizaciones sobre rangos. Todo se reduce a las 3 reglas: Fuera, Dentro, Parcial.

Cada variante agrega algo encima:

| Variante | Qué agrega | Por qué |
|----------|------------|---------|
| Clásico | Las 3 reglas puras | Consultas + actualizaciones puntuales en $O(\log n)$ |
| Lazy Propagation | Push Down + arreglo de deudas | Actualizaciones de **rango** en $O(\log n)$ |
| 2D | Las 3 reglas aplicadas dos veces | Consultas sobre **matrices** |
| Persistente | Crear nodos nuevos en vez de modificar | Acceso a **versiones anteriores** sin copiar todo |

Si entiendes las 3 reglas, puedes reconstruir cualquier variante.

---

## Implementación

Todo el código está a continuación, separado de la explicación.

<details>
<summary><strong>Segment Tree clásico (suma, actualización puntual)</strong></summary>

```cpp
const int MAXN = 400005;
int tree[MAXN];
int n;

void build(int a[], int node, int l, int r) {
    if (l == r) { tree[node] = a[l]; return; }
    int mid = (l + r) / 2;
    build(a, 2*node, l, mid);
    build(a, 2*node+1, mid+1, r);
    tree[node] = tree[2*node] + tree[2*node+1];
}

void update(int node, int l, int r, int pos, int val) {
    if (l == r) { tree[node] = val; return; }
    int mid = (l + r) / 2;
    if (pos <= mid) update(2*node, l, mid, pos, val);
    else update(2*node+1, mid+1, r, pos, val);
    tree[node] = tree[2*node] + tree[2*node+1];
}

int query(int node, int l, int r, int ql, int qr) {
    if (ql > r || qr < l) return 0;
    if (ql <= l && r <= qr) return tree[node];
    int mid = (l + r) / 2;
    return query(2*node, l, mid, ql, qr) + query(2*node+1, mid+1, r, ql, qr);
}
```

</details>

<details>
<summary><strong>Segment Tree con Lazy Propagation (suma en rango)</strong></summary>

```cpp
const int MAXN = 400005;
long long tree[MAXN], lazy[MAXN];

void push_down(int node, int l, int r) {
    if (lazy[node] == 0) return;
    int mid = (l + r) / 2;
    tree[2*node] += lazy[node] * (mid - l + 1);
    tree[2*node+1] += lazy[node] * (r - mid);
    lazy[2*node] += lazy[node];
    lazy[2*node+1] += lazy[node];
    lazy[node] = 0;
}

void build(int a[], int node, int l, int r) {
    lazy[node] = 0;
    if (l == r) { tree[node] = a[l]; return; }
    int mid = (l + r) / 2;
    build(a, 2*node, l, mid);
    build(a, 2*node+1, mid+1, r);
    tree[node] = tree[2*node] + tree[2*node+1];
}

void range_update(int node, int l, int r, int ql, int qr, long long val) {
    if (ql > r || qr < l) return;
    if (ql <= l && r <= qr) {
        tree[node] += val * (r - l + 1);
        lazy[node] += val;
        return;
    }
    push_down(node, l, r);
    int mid = (l + r) / 2;
    range_update(2*node, l, mid, ql, qr, val);
    range_update(2*node+1, mid+1, r, ql, qr, val);
    tree[node] = tree[2*node] + tree[2*node+1];
}

long long query(int node, int l, int r, int ql, int qr) {
    if (ql > r || qr < l) return 0;
    if (ql <= l && r <= qr) return tree[node];
    push_down(node, l, r);
    int mid = (l + r) / 2;
    return query(2*node, l, mid, ql, qr) + query(2*node+1, mid+1, r, ql, qr);
}
```

</details>

<details>
<summary><strong>Segment Tree Persistente (suma, actualización puntual)</strong></summary>

```cpp
struct Node {
    int left, right;
    long long val;
};

const int MAXNODES = 20000005;
Node nodes[MAXNODES];
int cnt = 0;
int roots[200005];

int new_node() { return ++cnt; }

int build(int l, int r, int a[]) {
    int node = new_node();
    if (l == r) {
        nodes[node] = {0, 0, a[l]};
        return node;
    }
    int mid = (l + r) / 2;
    nodes[node].left = build(l, mid, a);
    nodes[node].right = build(mid+1, r, a);
    nodes[node].val = nodes[nodes[node].left].val + nodes[nodes[node].right].val;
    return node;
}

int update(int prev, int l, int r, int pos, long long val) {
    int node = new_node();
    nodes[node] = nodes[prev];
    if (l == r) { nodes[node].val = val; return node; }
    int mid = (l + r) / 2;
    if (pos <= mid)
        nodes[node].left = update(nodes[prev].left, l, mid, pos, val);
    else
        nodes[node].right = update(nodes[prev].right, mid+1, r, pos, val);
    nodes[node].val = nodes[nodes[node].left].val + nodes[nodes[node].right].val;
    return node;
}

long long query(int node, int l, int r, int ql, int qr) {
    if (ql > r || qr < l) return 0;
    if (ql <= l && r <= qr) return nodes[node].val;
    int mid = (l + r) / 2;
    return query(nodes[node].left, l, mid, ql, qr) +
           query(nodes[node].right, mid+1, r, ql, qr);
}
```

</details>

---

## Problemas para practicar

### Segment Tree clásico

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Dynamic Range Sum Queries](https://cses.fi/problemset/task/1648) | CSES | Fácil |
| [Dynamic Range Minimum Queries](https://cses.fi/problemset/task/1649) | CSES | Fácil |
| [Range Minimum Query](https://www.spoj.com/problems/RMQSQ/) | SPOJ | Media |

### Segment Tree + Lazy Propagation

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Range Update Queries](https://cses.fi/problemset/task/1651) | CSES | Media |
| [Range Updates and Sums](https://cses.fi/problemset/task/1735) | CSES | Media |
| [Polynomial Queries](https://cses.fi/problemset/task/1736) | CSES | Difícil |
| [A Simple Task](https://codeforces.com/contest/558/problem/E) | Codeforces | Difícil |

### Segment Tree 2D

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Forest Queries II](https://cses.fi/problemset/task/1739) | CSES | Media |
| [Matrix Sum Queries](https://www.spoj.com/problems/MATSUM/) | SPOJ | Media |

### Segment Tree Persistente

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [K-th Number](https://www.spoj.com/problems/MKTHNUM/) | SPOJ | Media |
| [COT - Count on a Tree](https://www.spoj.com/problems/COT/) | SPOJ | Difícil |
| [D. Persistent Bookcase](https://codeforces.com/contest/707/problem/D) | Codeforces | Difícil |
