# Sparse Table

---

## Antes de empezar

Este documento explica la Sparse Table desde la motivación hasta cada variante, priorizando el *por qué* sobre el *cómo*. Cada decisión de diseño tiene una razón, y cuando la entiendas, podrás reconstruir la estructura desde cero sin depender de copiar código.

Al final podrás:
- Construir una Sparse Table para cualquier operación idempotente
- Extenderla para devolver índices en vez de valores
- Aplicarla sobre matrices (2D)
- Usar la variante Disjoint para operaciones no idempotentes (suma, XOR, producto)
- Saber cuándo usar cada variante, porque entenderás qué las diferencia a nivel fundamental

---

## Parte 1: Sparse Table clásica

### El problema y la idea

Tienes un arreglo de números, y te van a hacer muchísimas preguntas del tipo "¿cuál es el mínimo entre la posición $i$ y la posición $j$?", una y otra vez, con rangos diferentes cada vez.

Si cada vez recorres el rango entero, y el arreglo es grande y las preguntas son muchas, te tardas una eternidad. Entonces alguien pensó: "¿y si preparo la información de antemano, para no tener que recalcular todo cada vez que me preguntan?"

El primer intento ingenuo sería guardar la respuesta de absolutamente todos los rangos posibles. Para un arreglo de tamaño $n$, eso son $n \cdot (n+1)/2$ rangos — casi $n^2/2$. Carísimo en memoria y en tiempo de preparación.

La pregunta clave fue: **¿existe un conjunto más chico de rangos que, combinados, me dejen responder cualquier consulta sin guardarlos todos?**

Y ahí viene la chispa de genio. Alguien se dio cuenta de algo hermoso: cualquier rango, sin importar dónde empiece ni dónde termine, se puede cubrir usando nada más **dos bloques**, cuando esos bloques tengan una longitud que sea una **potencia de dos** (1, 2, 4, 8, 16...). Esos dos bloques pueden superponerse en el medio, y para una operación como el mínimo, eso no importa — porque el mínimo del mínimo sigue siendo el mínimo. Contar un elemento dos veces no cambia la respuesta.

Esa observación tiene un nombre: **idempotencia**. Una operación es idempotente cuando aplicarla al mismo elemento repetidamente no altera el resultado. Y es exactamente la propiedad que hace funcionar a la Sparse Table clásica.

¿Cuántos bloques de potencia de dos existen? Para cada posición de inicio, hay solo $\log_2(n)$ tamaños posibles. Eso da un total de $n \cdot \log_2(n)$ bloques — órdenes de magnitud menos que los $n^2/2$ rangos totales.

Esa es la Sparse Table: **precalcular las respuestas solo para bloques de tamaño potencia de dos**, y usar pares de ellos para responder cualquier consulta en tiempo constante.


---

### ¿Qué es un bloque?

Un bloque es un subarreglo contiguo definido por:
- Una **posición de inicio** $i$
- Un **tamaño** $2^k$ (siempre una potencia de dos)

Arreglo de ejemplo (lo usaremos en todo el tutorial):

```
Índice:  0    1    2    3    4    5    6    7
Valor:  [5,   2,   4,   7,   1,   3,   6,   8]
```

Algunos bloques:
- Inicio $i=1$, tamaño $2^0 = 1$: cubre $[2]$
- Inicio $i=1$, tamaño $2^1 = 2$: cubre $[2, 4]$
- Inicio $i=1$, tamaño $2^2 = 4$: cubre $[2, 4, 7, 1]$
- Inicio $i=3$, tamaño $2^2 = 4$: cubre $[7, 1, 3, 6]$

Para un arreglo de 100,000 elementos, hay apenas $100{,}000 \times 17 \approx 1.7$ millones de bloques.

---

### La tabla: qué representan filas, columnas y valores

La Sparse Table es una matriz $ST[k][i]$ donde:

- **Fila $k$** — el exponente. Determina el tamaño del bloque: $2^k$ elementos.
- **Columna $i$** — la posición donde arranca el bloque.
- **Celda $ST[k][i]$** — la respuesta precalculada del subarreglo $[i,\ i + 2^k - 1]$.

> [!NOTE]
> La fila dice "¿de qué tamaño son mis bloques?". La columna dice "¿dónde arranca este bloque?". El valor es la respuesta ya calculada.

#### La tabla completa para nuestro ejemplo (operación: mínimo)

**Fila $k=0$** — bloques de tamaño $1$:

| i=0 | i=1 | i=2 | i=3 | i=4 | i=5 | i=6 | i=7 |
|-----|-----|-----|-----|-----|-----|-----|-----|
|  5  |  2  |  4  |  7  |  1  |  3  |  6  |  8  |

**Fila $k=1$** — bloques de tamaño $2$:

| i=0 | i=1 | i=2 | i=3 | i=4 | i=5 | i=6 |
|-----|-----|-----|-----|-----|-----|-----|
|  2  |  2  |  4  |  1  |  1  |  3  |  6  |

**Fila $k=2$** — bloques de tamaño $4$:

| i=0 | i=1 | i=2 | i=3 | i=4 |
|-----|-----|-----|-----|-----|
|  2  |  1  |  1  |  1  |  1  |

**Fila $k=3$** — bloque de tamaño $8$ (todo el arreglo):

| i=0 |
|-----|
|  1  |

La tabla completa:

|       | i=0 | i=1 | i=2 | i=3 | i=4 | i=5 | i=6 | i=7 |
|-------|-----|-----|-----|-----|-----|-----|-----|-----|
| k=0   |  5  |  2  |  4  |  7  |  1  |  3  |  6  |  8  |
| k=1   |  2  |  2  |  4  |  1  |  1  |  3  |  6  |     |
| k=2   |  2  |  1  |  1  |  1  |  1  |     |     |     |
| k=3   |  1  |     |     |     |     |     |     |     |

Cada fila tiene menos columnas que la anterior: solo se crean bloques que caben dentro del arreglo.

---

### Construcción: programación dinámica

Un bloque de tamaño $2^k$ se parte exactamente a la mitad en dos bloques de tamaño $2^{k-1}$:

```
Bloque [i, i + 2^k - 1]:
├── Primera mitad:  [i, ..., i + 2^(k-1) - 1]       →  ST[k-1][i]
└── Segunda mitad:  [i + 2^(k-1), ..., i + 2^k - 1]  →  ST[k-1][i + 2^(k-1)]
```

Ambas mitades ya están calculadas en la fila anterior. La recurrencia:

```
ST[k][i] = min( ST[k-1][i],  ST[k-1][i + 2^(k-1)] )
```

En vez de recorrer $2^k$ elementos, comparas dos valores que ya tienes. $O(1)$ por celda, $O(n \log n)$ en total.

#### Ejemplo

$ST[2][1]$ — mínimo de $[2, 4, 7, 1]$:

```
ST[2][1] = min( ST[1][1], ST[1][3] ) = min(2, 1) = 1  ✓
```

En la Sparse Table los bloques se **solapan** — elementos compartidos entre bloques vecinos:

```mermaid
graph TD
    subgraph "k = 2 (bloques de tamaño 4)"
        ST21["ST[2][1] = 1<br/>cubre [1..4]"]
        ST22["ST[2][2] = 1<br/>cubre [2..5]"]
    end

    subgraph "k = 1 (bloques de tamaño 2)"
        ST11["ST[1][1] = 2<br/>cubre [1..2]"]
        ST12["ST[1][2] = 4<br/>cubre [2..3]"]
        ST13["ST[1][3] = 1<br/>cubre [3..4]"]
        ST14["ST[1][4] = 1<br/>cubre [4..5]"]
    end

    subgraph "k = 0 (elementos)"
        A1["A[1] = 2"]
        A2["A[2] = 4"]
        A3["A[3] = 7"]
        A4["A[4] = 1"]
        A5["A[5] = 3"]
    end

    ST21 --> ST11
    ST21 --> ST13
    ST22 --> ST12
    ST22 --> ST14

    ST11 --> A1
    ST11 --> A2
    ST12 --> A2
    ST12 --> A3
    ST13 --> A3
    ST13 --> A4
    ST14 --> A4
    ST14 --> A5
```

Los nodos $A[2], A[3], A[4]$ reciben flechas desde **múltiples bloques** — son compartidos. Eso es el solapamiento: cada posición participa en varios bloques de un mismo nivel. Un Segment Tree nunca tendría esto.

---

### Consultas: dos bloques y traslape

Consulta: mínimo entre $L=1$ y $R=6$.

1. Longitud: $R - L + 1 = 6$
2. Mayor $k$ con $2^k \leq 6$: $k = 2$ (bloques de tamaño 4)
3. Dos bloques:
   - Anclado a la izquierda: empieza en $L=1$, cubre $[1, 2, 3, 4]$
   - Anclado a la derecha: empieza en $R - 2^k + 1 = 3$, cubre $[3, 4, 5, 6]$

```
Posiciones:   0   1   2   3   4   5   6   7

Bloque izq:      [2,  4,  7,  1]
Bloque der:              [7,  1,  3,  6]
                          ↑↑↑↑↑↑
                       Traslape en posiciones 3 y 4
```

4. Respuesta: $\min(ST[2][1],\ ST[2][3]) = \min(1, 1) = 1$

```mermaid
graph TD
    subgraph "Consulta: min en [1, 6]"
        Q["L=1, R=6<br/>longitud=6, k=2"]
    end

    subgraph "Bloque izquierdo (ancla en L)"
        L["ST[2][1] = 1<br/>cubre [1, 2, 3, 4]"]
    end

    subgraph "Bloque derecho (ancla en R)"
        R["ST[2][3] = 1<br/>cubre [3, 4, 5, 6]"]
    end

    subgraph "Posiciones cubiertas"
        P1["pos 1, 2 (solo izq)"]
        P2["pos 3, 4 (traslape)"]
        P3["pos 5, 6 (solo der)"]
    end

    Q --> L
    Q --> R
    L --> P1
    L --> P2
    R --> P2
    R --> P3

    P1 --> Ans["min(1, 1) = 1 ✓"]
    P2 --> Ans
    P3 --> Ans
```

- Posiciones 1, 2: cubiertas solo por el bloque izquierdo
- Posiciones 3, 4: **traslape** (cubiertas por ambos) — no afecta el resultado porque la operación es idempotente
- Posiciones 5, 6: cubiertas solo por el bloque derecho

#### ¿Por qué el traslape no arruina nada?

Porque para el mínimo, ver un elemento dos veces no cambia el resultado:

```
min(A, B, C) = min( min(A, B), min(B, C) )
```

> [!IMPORTANT]
> **Idempotencia.** El traslape entre los dos bloques no afecta el resultado porque la operación absorbe las repeticiones. Esta es la propiedad fundamental que sostiene toda la estructura.

#### ¿Por qué siempre alcanzan dos bloques?

Porque $2^k \leq \text{longitud}$, lo que significa que un bloque cubre al menos la mitad del rango. Dos bloques — uno anclado a cada extremo — siempre cubren la totalidad:

```
|←————————— longitud —————————→|
|←——— 2^k ———→|
                    |←——— 2^k ———→|
```

---

### Operaciones compatibles

La Sparse Table clásica funciona exclusivamente para operaciones idempotentes:

| Operación | $x \oplus x = x$? | Compatible |
|-----------|:---:|:---:|
| min       | ✓ | ✓ |
| max       | ✓ | ✓ |
| gcd       | ✓ | ✓ |
| OR bits   | ✓ | ✓ |
| AND bits  | ✓ | ✓ |
| **suma**  | ✗ ($3+3=6\neq3$) | ✗ |
| **XOR**   | ✗ ($5\oplus5=0\neq5$) | ✗ |
| **producto** | ✗ ($3\times3=9\neq3$) | ✗ |

> [!TIP]
> **Regla rápida:** si tu operación "sobrevive" a que le repitas un elemento sin cambiar el resultado, la Sparse Table clásica funciona. Si no, necesitas la Disjoint (Parte 4).

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Preprocesamiento | $O(n \log n)$ | $O(n \log n)$ |
| Consulta | $O(1)$ | — |

---

## Parte 2: Sparse Table con índices

### Motivación

A veces no basta saber que el mínimo de un rango es $1$. Necesitas saber **dónde** está — en qué posición del arreglo vive.

Aparece en:
- El algoritmo de **LCA** (reducción a RMQ necesita el índice para identificar el nodo ancestro)
- Divide and conquer sobre rangos (el mínimo es el punto de corte)
- Cualquier problema que pida "la posición del mínimo", no su valor

El cambio es mínimo: la estructura es idéntica, solo cambia qué guardamos en cada celda.

---

### El cambio

| Sparse Table clásica | Con índices |
|---|---|
| $ST[k][i]$ = **valor** mínimo del bloque | $ST[k][i]$ = **índice** donde está el mínimo |

Para comparar dos bloques, vas al arreglo original, miras los valores en los índices guardados, y te quedas con el índice del menor.

---

### La tabla con nuestro ejemplo

Arreglo: $[5, 2, 4, 7, 1, 3, 6, 8]$

**Fila $k=0$** — cada posición apunta a sí misma:

| i=0 | i=1 | i=2 | i=3 | i=4 | i=5 | i=6 | i=7 |
|-----|-----|-----|-----|-----|-----|-----|-----|
|  0  |  1  |  2  |  3  |  4  |  5  |  6  |  7  |

**Fila $k=1$** — bloques de tamaño $2$:

| i=0 | i=1 | i=2 | i=3 | i=4 | i=5 | i=6 |
|-----|-----|-----|-----|-----|-----|-----|
|  1  |  1  |  2  |  4  |  4  |  5  |  6  |

- $ST[1][0] = 1$ → $A[1]=2 < A[0]=5$, el mínimo de $[5,2]$ está en posición $1$
- $ST[1][3] = 4$ → $A[4]=1 < A[3]=7$, el mínimo de $[7,1]$ está en posición $4$

**Fila $k=2$** — bloques de tamaño $4$:

| i=0 | i=1 | i=2 | i=3 | i=4 |
|-----|-----|-----|-----|-----|
|  1  |  4  |  4  |  4  |  4  |

**Fila $k=3$** — todo el arreglo:

| i=0 |
|-----|
|  4  |

El mínimo global está en posición $4$ (valor $1$).

---

### Construcción y consulta

La recurrencia:

```
left  = ST[k-1][i]
right = ST[k-1][i + 2^(k-1)]

ST[k][i] = left   si A[left] ≤ A[right]
ST[k][i] = right  en caso contrario
```

La consulta:

```
k = floor(log2(R - L + 1))
idx_izq = ST[k][L]
idx_der = ST[k][R - 2^k + 1]

respuesta = idx_izq   si A[idx_izq] ≤ A[idx_der]
respuesta = idx_der   en caso contrario
```

Misma estructura, misma complejidad. Solo cambia qué guardamos y cómo comparamos.

---

## Parte 3: Sparse Table 2D

### El salto a dos dimensiones

Ya sabemos responder consultas de mínimo sobre un arreglo en $O(1)$. Ahora: ¿qué pasa si los datos están en una **matriz**?

Te preguntan muchas veces "¿cuál es el mínimo dentro del rectángulo desde $(r_1, c_1)$ hasta $(r_2, c_2)$?". La filosofía es la misma — precalcular bloques estratégicos — pero ahora un bloque es un **rectángulo**, no un segmento.

---

### Bloques en 2D

En 1D un bloque se definía con posición de inicio y tamaño. En 2D se define con:

- Esquina superior izquierda $(i, j)$
- Alto $2^k$ filas
- Ancho $2^l$ columnas

La tabla tiene 4 dimensiones: $ST[k][l][i][j]$

| Dimensión | Significado |
|-----------|-------------|
| $k$ | Exponente del alto ($2^k$ filas) |
| $l$ | Exponente del ancho ($2^l$ columnas) |
| $i$ | Fila de inicio |
| $j$ | Columna de inicio |
| **Valor** | Mínimo del rectángulo correspondiente |

> [!NOTE]
> Es la misma idea que en 1D, aplicada en cada dimensión por separado. Antes tenías un exponente para el tamaño; ahora tienes dos.

---

### Construcción: dos fases

**Fase 1 — Expandir en columnas (fijar k=0, variar l):**

Para cada fila, construir una Sparse Table 1D normal. Resultado: todos los bloques horizontales (una sola fila de alto).

```
ST[0][l][i][j] = min( ST[0][l-1][i][j], ST[0][l-1][i][j + 2^(l-1)] )
```

**Fase 2 — Expandir en filas (variar k, para cada l ya calculado):**

Combinar bloques horizontales verticalmente:

```
ST[k][l][i][j] = min( ST[k-1][l][i][j], ST[k-1][l][i + 2^(k-1)][j] )
```

Un rectángulo de $2^k$ filas es el mínimo de su mitad superior y su mitad inferior.

---

### Ejemplo

Matriz 4×4:
```
     c0  c1  c2  c3
r0 [  3   1   4   1 ]
r1 [  5   9   2   6 ]
r2 [  5   3   5   8 ]
r3 [  9   7   9   3 ]
```

**ST[0][1]** — mínimos horizontales de pares (bloques 1×2):
```
     j=0  j=1  j=2
r0 [  1    1    1  ]
r1 [  5    2    2  ]
r2 [  3    3    5  ]
r3 [  7    7    3  ]
```

**ST[1][1]** — bloques 2×2 (combinar verticalmente los de 1×2):
```
ST[1][1][0][0] = min(1, 5) = 1
ST[1][1][1][0] = min(5, 3) = 3
```

---

### Consultas: 4 bloques

En 1D necesitábamos 2 bloques (un ancla por extremo). En 2D hay dos dimensiones × dos anclas = **4 bloques**.

Para el rectángulo $(r_1, c_1)$ a $(r_2, c_2)$:

1. $k = \lfloor\log_2(r_2 - r_1 + 1)\rfloor$, $l = \lfloor\log_2(c_2 - c_1 + 1)\rfloor$
2. Cuatro bloques de tamaño $2^k \times 2^l$:

```
┌───────────────────────────────┐
│  Bloque 1          Bloque 2  │  ← anclados arriba
│  (r1, c1)          (r1, c2') │
│                               │
│  Bloque 3          Bloque 4  │  ← anclados abajo
│  (r2', c1)         (r2', c2')│
└───────────────────────────────┘

c2' = c2 - 2^l + 1
r2' = r2 - 2^k + 1
```

3. Respuesta: $\min(\text{Bloque1},\ \text{Bloque2},\ \text{Bloque3},\ \text{Bloque4})$

El traslape (ahora en ambas dimensiones) no importa: idempotencia.

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Preprocesamiento | $O(n \cdot m \cdot \log n \cdot \log m)$ | $O(n \cdot m \cdot \log n \cdot \log m)$ |
| Consulta | $O(1)$ | — |

Para matrices $\leq 500 \times 500$ es cómodo. Para $1000 \times 1000$ son $\sim 10^8$ celdas — al límite.

> [!TIP]
> Usar cuando la matriz es estática, hay muchas consultas de mínimo/máximo sobre rectángulos, y la memoria no es un problema.

---

## Parte 4: Disjoint Sparse Table

### El problema que no pudimos resolver antes

La Sparse Table clásica no funciona para suma, XOR ni producto. El traslape cuenta elementos dos veces, y para estas operaciones eso corrompe el resultado:

```
Arreglo: [1, 2, 3, 4, 5]
Consulta: suma [1..4]

Bloque izq [1..4]: 2+3+4+5 = 14
Bloque der [2..4]: 3+4+5 = 12

Suma de ambos: 14 + 12 = 26  ← INCORRECTO (posiciones 2,3,4 contadas dos veces)
Correcto: 14
```

La pregunta: **¿podemos tener $O(1)$ por consulta para cualquier operación asociativa?**

Sí. La Disjoint Sparse Table lo logra. El truco: garantizar que los dos bloques **nunca se superpongan**.

---

### La idea central: divide and conquer estático

En vez de dos bloques traslapados, la Disjoint Sparse Table parte el arreglo por **centros fijos** y precalcula:
- **Sufijos** desde el centro hacia la izquierda
- **Prefijos** desde el centro hacia la derecha

Cualquier consulta $[L, R]$ cae en uno de dos casos:
1. $L$ y $R$ están en la misma mitad → se resuelve en el siguiente nivel (recursión)
2. $L$ está a la izquierda del centro y $R$ a la derecha → la respuesta es $\text{sufijo}[L] \oplus \text{prefijo}[R]$

El sufijo cubre $[L,\ \text{centro}-1]$. El prefijo cubre $[\text{centro},\ R]$. **No comparten ni un solo elemento.**

> [!IMPORTANT]
> **La diferencia fundamental:** la Sparse Table clásica confía en la idempotencia para tolerar el traslape. La Disjoint elimina el traslape por completo — por eso funciona para cualquier operación asociativa.

---

### Estructura por niveles

El arreglo se divide recursivamente:

```
Nivel 0: [0 ─────────────────────── 15]         un bloque, centro = 8
Nivel 1: [0 ─────── 7] [8 ─────── 15]           dos bloques, centros = 4, 12
Nivel 2: [0─3] [4─7] [8─11] [12─15]             cuatro bloques, centros = 2, 6, 10, 14
Nivel 3: [0,1] [2,3] [4,5] [6,7] ...            ocho bloques, centros = 1, 3, 5, 7...
```

En cada nivel, para cada bloque: sufijos acumulados desde el centro hacia la izquierda, prefijos acumulados desde el centro hacia la derecha.

---

### Ejemplo concreto (operación: suma)

Arreglo: $[3, 1, 4, 1, 5, 9, 2, 6]$ ($n=8$)

**Nivel 0** — un bloque $[0..7]$, centro $= 4$:

Sufijos (desde posición $3$ hacia la izquierda):
```
tabla[0][3] = 1
tabla[0][2] = 1 + 4 = 5
tabla[0][1] = 1 + 4 + 1 = 6
tabla[0][0] = 1 + 4 + 1 + 3 = 9
```

Prefijos (desde posición $4$ hacia la derecha):
```
tabla[0][4] = 5
tabla[0][5] = 5 + 9 = 14
tabla[0][6] = 5 + 9 + 2 = 16
tabla[0][7] = 5 + 9 + 2 + 6 = 22
```

**Consulta: suma $[1, 6]$**

$L=1$ está a la izquierda del centro. $R=6$ está a la derecha.

```
Respuesta = tabla[0][1] + tabla[0][6] = 6 + 16 = 22
Verificación: 1 + 4 + 1 + 5 + 9 + 2 = 22 ✓
```

El sufijo cubre $[1, 2, 3]$. El prefijo cubre $[4, 5, 6]$. Sin superposición.

---

### ¿Cómo saber qué nivel usar?

El nivel donde $L$ y $R$ se separan se obtiene con un truco de bits:

```
nivel = bit más significativo de (L XOR R)
```

$L \oplus R$ indica en qué bits difieren. El bit más significativo corresponde al nivel de separación en la estructura de divide and conquer.

Caso especial: si $L = R$, la respuesta es $A[L]$.

---

### Construcción

Cada posición se procesa exactamente una vez por nivel (como sufijo o prefijo). Cada nivel toma $O(n)$. Hay $O(\log n)$ niveles. Total: **$O(n \log n)$**.

---

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Preprocesamiento | $O(n \log n)$ | $O(n \log n)$ |
| Consulta | $O(1)$ | — |

---

### Comparación final

| | Sparse Table clásica | Disjoint Sparse Table |
|---|---|---|
| Operaciones | Solo idempotentes (min, max, gcd) | Cualquier asociativa (suma, XOR, producto...) |
| Consulta | Dos bloques con traslape | Dos bloques sin traslape |
| Complejidades | $O(n \log n)$ / $O(1)$ | $O(n \log n)$ / $O(1)$ |
| Implementación | Más simple | Un poco más compleja |

> [!TIP]
> **¿Cuándo usar cuál?**
> - Operación idempotente → Sparse Table clásica (más simple)
> - Operación no idempotente + necesitas $O(1)$ → Disjoint Sparse Table
> - No necesitas $O(1)$ → Segment Tree con $O(\log n)$ es más flexible

---

## Cierre

La Sparse Table parece difícil cuando se presenta como "una tabla mágica que responde en O(1)". Pero cada pieza tiene una razón:

1. **¿Por qué bloques de potencia de dos?** Porque cualquier rango se cubre con solo dos de ellos.
2. **¿Por qué el traslape está bien?** Porque usamos operaciones idempotentes.
3. **¿Por qué la construcción es $O(n \log n)$?** Porque cada bloque se arma combinando dos de la fila anterior en $O(1)$.
4. **¿Por qué la consulta es $O(1)$?** Porque un logaritmo precalculado dice qué dos bloques usar.
5. **¿Por qué existe la Disjoint?** Porque para operaciones donde repetir sí importa, necesitamos bloques que no se superpongan.

Si entiendes estas cinco preguntas, puedes reconstruir cualquier variante sin mirar código.

---

## Implementación

Todo el código está a continuación, separado de la explicación. Si entendiste las partes anteriores, cada línea debería ser legible sin comentarios adicionales.

<details>
<summary><strong>Sparse Table clásica (mínimo)</strong></summary>

```cpp
const int MAXN = 100005;
const int LOG = 17;

int st[LOG][MAXN];
int lg[MAXN];

void build(int a[], int n) {
    lg[1] = 0;
    for (int i = 2; i <= n; i++)
        lg[i] = lg[i / 2] + 1;

    for (int i = 0; i < n; i++)
        st[0][i] = a[i];

    for (int k = 1; k < LOG; k++)
        for (int i = 0; i + (1 << k) - 1 < n; i++)
            st[k][i] = min(st[k-1][i], st[k-1][i + (1 << (k-1))]);
}

int query(int L, int R) {
    int k = lg[R - L + 1];
    return min(st[k][L], st[k][R - (1 << k) + 1]);
}
```

</details>

<details>
<summary><strong>Sparse Table con índices</strong></summary>

```cpp
int st[LOG][MAXN];
int a[MAXN];

void build(int n) {
    for (int i = 0; i < n; i++)
        st[0][i] = i;

    for (int k = 1; k < LOG; k++)
        for (int i = 0; i + (1 << k) - 1 < n; i++) {
            int left = st[k-1][i];
            int right = st[k-1][i + (1 << (k-1))];
            st[k][i] = (a[left] <= a[right]) ? left : right;
        }
}

int query(int L, int R) {
    int k = lg[R - L + 1];
    int left = st[k][L];
    int right = st[k][R - (1 << k) + 1];
    return (a[left] <= a[right]) ? left : right;
}
```

</details>

<details>
<summary><strong>Sparse Table 2D</strong></summary>

```cpp
const int MAXN = 505;
const int LOG = 9;

int st[LOG][LOG][MAXN][MAXN];
int lg[MAXN];

void build(int n, int m) {
    lg[1] = 0;
    for (int i = 2; i < MAXN; i++)
        lg[i] = lg[i / 2] + 1;

    // Fase 1: expandir en columnas
    for (int l = 1; (1 << l) <= m; l++)
        for (int i = 0; i < n; i++)
            for (int j = 0; j + (1 << l) - 1 < m; j++)
                st[0][l][i][j] = min(st[0][l-1][i][j],
                                     st[0][l-1][i][j + (1 << (l-1))]);

    // Fase 2: expandir en filas
    for (int k = 1; (1 << k) <= n; k++)
        for (int l = 0; (1 << l) <= m; l++)
            for (int i = 0; i + (1 << k) - 1 < n; i++)
                for (int j = 0; j + (1 << l) - 1 < m; j++)
                    st[k][l][i][j] = min(st[k-1][l][i][j],
                                         st[k-1][l][i + (1 << (k-1))][j]);
}

int query(int r1, int c1, int r2, int c2) {
    int k = lg[r2 - r1 + 1];
    int l = lg[c2 - c1 + 1];
    int r2p = r2 - (1 << k) + 1;
    int c2p = c2 - (1 << l) + 1;

    return min({st[k][l][r1][c1],
                st[k][l][r1][c2p],
                st[k][l][r2p][c1],
                st[k][l][r2p][c2p]});
}
```

</details>

<details>
<summary><strong>Disjoint Sparse Table (suma — reemplazar + por tu operación)</strong></summary>

```cpp
const int MAXN = 100005;
const int LOG = 17;

int dst[LOG][MAXN];
int a[MAXN];
int n;

void build() {
    for (int k = 0; (1 << (k + 1)) <= n; k++) {
        int block_size = 1 << (k + 1);

        for (int start = 0; start < n; start += block_size) {
            int mid = start + block_size / 2;
            int end = min(start + block_size, n);

            // Sufijos: desde mid-1 hacia la izquierda
            if (mid - 1 >= start) {
                dst[k][mid - 1] = a[mid - 1];
                for (int j = mid - 2; j >= start; j--)
                    dst[k][j] = a[j] + dst[k][j + 1];
            }

            // Prefijos: desde mid hacia la derecha
            if (mid < end) {
                dst[k][mid] = a[mid];
                for (int j = mid + 1; j < end; j++)
                    dst[k][j] = dst[k][j - 1] + a[j];
            }
        }
    }
}

int query(int L, int R) {
    if (L == R) return a[L];
    int k = __lg(L ^ R);
    return dst[k][L] + dst[k][R];
}
```

</details>

---

## Problemas para practicar

### Sparse Table clásica

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Static Range Minimum Queries](https://cses.fi/problemset/task/1647) | CSES | Fácil |
| [Sliding Window Minimum](https://cses.fi/problemset/task/1076) | CSES | Media |
| [Stripies](https://www.spoj.com/problems/STRIPIES/) | SPOJ | Media |
| [D. CGCDSSQ](https://codeforces.com/contest/475/problem/D) | Codeforces | Media |
| [Towers](https://www.spoj.com/problems/TOWERS/) | SPOJ | Difícil |

### Sparse Table con índices (RMQ + LCA)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Company Queries II](https://cses.fi/problemset/task/1688) | CSES | Media |
| [Distance Queries](https://cses.fi/problemset/task/1135) | CSES | Media |
| [D. Cartesian Tree](https://codeforces.com/contest/1490/problem/D) | Codeforces | Media |
| [B. Tournament](https://codeforces.com/contest/1260/problem/B) | Codeforces | Difícil |

### Sparse Table 2D

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [RMQSQ - Range Minimum Query](https://www.spoj.com/problems/RMQSQ/) | SPOJ | Media |
| [A. Mike and Geometry Problem](https://codeforces.com/contest/689/problem/A) | Codeforces | Media |
| [Maximum of Maximums of Minimums](https://codeforces.com/contest/872/problem/B) | Codeforces | Difícil |

### Disjoint Sparse Table

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Static Range Sum Queries](https://cses.fi/problemset/task/1646) | CSES | Fácil |
| [XOR on Segment](https://codeforces.com/contest/242/problem/E) | Codeforces | Media |
| [Product on Segment](https://codeforces.com/edu/course/2/lesson/9/2) | Codeforces EDU | Media |
