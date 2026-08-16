# Lowest Common Ancestor (LCA) y Binary Lifting

---

## Antes de empezar

Este documento explica el **Lowest Common Ancestor (LCA)** y la técnica de **Binary Lifting** desde la motivación hasta cada variante, priorizando el *porqué* sobre el *cómo*. Cada decisión de diseño responde a una necesidad concreta; una vez que la comprendas, podrás reconstruir la estructura desde cero sin depender de memorizar código.

Al finalizar la lectura serás capaz de:

- Entender qué es el LCA y por qué aparece en tantos problemas de árboles.
- Dominar **Binary Lifting** como técnica general para saltar ancestros en potencias de dos.
- Calcular el **LCA con Binary Lifting** en $O(\log n)$ por consulta.
- Usar el LCA para medir **distancias entre nodos** en un árbol.
- Reducir el LCA a un problema de **RMQ con Sparse Table** y responder en $O(1)$.
- Resolver todas las consultas de golpe, sin conexión (*offline*), con el **algoritmo de Tarjan** apoyado en Union Find.
- Decidir qué método usar en cada situación, porque entenderás qué los diferencia a nivel fundamental.

> [!NOTE]
> **Convención de nombres.** La tabla de ancestros se indexa como `up[v][k]` (**primero el nodo `v`, luego el nivel `k`**), igual que en el código de referencia del curso. Los nodos de cada consulta son `u` y `v`. La Parte 4 reutiliza la **Sparse Table** y la Parte 5 reutiliza el **Union Find** (Union by Rank + Path Compression), ambos de esta misma serie.

---

## Parte 0: El árbol de ejemplo

Usaremos el mismo árbol enraizado en `0` durante todo el documento:

```mermaid
graph TD
    N0["0"] --> N1["1"]
    N0 --> N2["2"]
    N0 --> N3["3"]
    N1 --> N4["4"]
    N1 --> N5["5"]
    N3 --> N6["6"]
    N4 --> N7["7"]
    N6 --> N8["8"]
    N6 --> N9["9"]

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class N0 root;
```

Dos cantidades básicas por nodo: su **profundidad** (`depth`, distancia en aristas desde la raíz) y su **padre directo** (`up[v][0]`, el ancestro inmediato). La raíz es su propio padre.

| nodo      | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|-----------|---|---|---|---|---|---|---|---|---|---|
| `depth`   | 0 | 1 | 1 | 1 | 2 | 2 | 2 | 3 | 3 | 3 |
| `up[v][0]`| 0 | 0 | 0 | 0 | 1 | 1 | 3 | 4 | 6 | 6 |

Ambos arreglos se llenan con un solo recorrido DFS desde la raíz, en $O(n)$.

---

## Parte 1: El problema del LCA

### Definición

El **ancestro común más bajo** (LCA) de dos nodos `u` y `v` es el nodo *más profundo* que es ancestro de ambos. Intuitivamente, es el punto donde se **encuentran** los dos caminos que suben hacia la raíz.

- $\text{LCA}(7, 5) = 1$ — los caminos $7\to4\to1$ y $5\to1$ se juntan en `1`.
- $\text{LCA}(8, 9) = 6$ — hermanos, se juntan en su padre.
- $\text{LCA}(7, 9) = 0$ — están en ramas distintas del árbol; solo coinciden en la raíz.

```mermaid
graph TD
    N0["0"] --> N1["1 · LCA(7,5)"]
    N0 --> N2["2"]
    N0 --> N3["3"]
    N1 --> N4["4"]
    N1 --> N5["5"]
    N3 --> N6["6"]
    N4 --> N7["7"]
    N6 --> N8["8"]
    N6 --> N9["9"]

    classDef lca fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    classDef camino fill:#e9c46a,stroke:#b8860b,color:#000;
    class N1 lca;
    class N4,N7,N5 camino;
```

### El intento ingenuo y su costo

La forma directa: subir simultáneamente desde `u` y `v` hasta que se encuentren. Primero igualas profundidades subiendo al más profundo, luego avanzas ambos de a un paso hasta que coincidan.

Es correcto, pero cada paso sube **una sola arista**. En un árbol que es casi una cadena, una consulta de LCA cuesta $O(n)$, y con muchas consultas se vuelve inviable.

La pregunta clave es la misma que motivó a la Sparse Table: **¿podemos subir muchos niveles de golpe, en vez de uno por uno?**

> [!IMPORTANT]
> Subir de a un nivel es $O(n)$ por consulta. Todo lo que sigue busca **subir en saltos grandes** para bajar ese costo a $O(\log n)$ o incluso $O(1)$.

---

## Parte 2: Binary Lifting

### La idea

*Binary Lifting* (salto binario) es una técnica general: **precalcular, para cada nodo, sus ancestros a distancias que son potencias de dos** ($1, 2, 4, 8, \dots$). Con esos saltos precalculados, subir cualquier número de niveles se compone a partir de potencias de dos —exactamente como cualquier entero se escribe en binario.

¿Por qué potencias de dos? Porque **todo número se descompone en suma de potencias de dos** (su representación binaria). Si quiero subir 13 niveles, $13 = 8 + 4 + 1$: salto 8, luego 4, luego 1. Tres saltos en vez de trece.

Esta es la misma idea que sostiene a la Sparse Table, aplicada ahora a los ancestros de un árbol en lugar de a los rangos de un arreglo.

---

### La tabla `up[v][k]`

Definimos:

- **`up[v][k]`** = el ancestro de `v` que está $2^k$ niveles más arriba.

- `up[v][0]` es el padre directo (ya lo tenemos, Parte 0).
- La columna $k$ se construye a partir de la $k-1$ con una observación simple: **subir $2^k$ niveles es subir $2^{k-1}$ y luego otros $2^{k-1}$**.

$$up[v][k] = up\big[\,up[v][k-1]\,\big][k-1]$$

```
Subir 2^k desde v:
├── primer salto de 2^(k-1):  v   → up[v][k-1]           (llamémoslo m)
└── segundo salto de 2^(k-1): m   → up[m][k-1]
                                   = up[v][k]
```

Cada celda se calcula en $O(1)$ a partir de la columna anterior. Con $n$ nodos y $\log_2 n$ niveles, la construcción es $O(n \log n)$.

---

### La tabla completa para nuestro árbol

Con $n = 10$ bastan los niveles $k = 0, 1, 2$ (porque $2^3 = 8 > $ profundidad máxima):

| `v`        | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|------------|---|---|---|---|---|---|---|---|---|---|
| `up[v][0]` | 0 | 0 | 0 | 0 | 1 | 1 | 3 | 4 | 6 | 6 |
| `up[v][1]` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 | 3 |
| `up[v][2]` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Verifiquemos `up[7][1]`: subir 2 niveles desde `7`. Un salto de 1 lleva a `up[7][0] = 4`; otro salto de 1 lleva a `up[4][0] = 1`. Entonces `up[7][1] = 1` ✓. Los saltos que se pasan de la raíz se quedan en la raíz (`0`).

```mermaid
graph TD
    N7["7"] -->|"salto 2⁰ = 1"| N4["4"]
    N7 -->|"salto 2¹ = 2"| N1["1"]
    N7 -->|"salto 2² = 4"| N0["0 · raíz"]

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class N0 root;
```

---

### `kthAncestor`: subir $j$ niveles

Antes del LCA, la aplicación más directa de la tabla: encontrar el ancestro que está $j$ niveles arriba. Recorremos los bits de `j`: por cada bit encendido, damos el salto correspondiente.

```
kthAncestor(v, j):
    para k en [LOG-1 .. 0]:
        si (j >> k) & 1:            # el bit k de j está encendido
            v = up[v][k]
    devolver v
```

Como `j` tiene a lo sumo $\log_2 n$ bits, damos a lo sumo $\log_2 n$ saltos: **$O(\log n)$ por consulta**.

> [!NOTE]
> Binary Lifting no es solo para LCA. `kthAncestor` sirve por sí solo (por ejemplo, en problemas de "el $k$-ésimo jefe en la jerarquía"). El LCA es su aplicación estrella, pero la técnica es más general.

---

## Parte 3: LCA con Binary Lifting

### La estrategia en dos fases

Ahora combinamos `depth` y `up[v][k]` para hallar el LCA en dos fases:

**Fase 1 — Igualar profundidades.** Si `u` es más profundo que `v`, hay que subirlo exactamente `k = depth[u] - depth[v]` niveles. Aquí aplicamos directamente la idea central de Binary Lifting: **expresamos `k` como suma de potencias de dos** (sus bits en binario) y damos un salto por cada bit encendido. Por ejemplo, si `k = 13 = 8 + 4 + 1`, subimos con tres saltos: `up[·][3]`, luego `up[·][2]`, luego `up[·][0]`. Tras igualar, si `u` y `v` cayeron en el mismo nodo, ese nodo *es* el LCA.

**Fase 2 — Subir ambos a la vez, sin pasarse.** Con `u` y `v` a la misma profundidad pero distintos, subimos ambos en saltos de potencia de dos, **pero solo cuando el salto los deje en ancestros diferentes**. Al terminar, `u` y `v` quedan justo *debajo* del LCA, y la respuesta es su padre `up[u][0]`.

```
lca(u, v):
    si depth[u] < depth[v]: intercambiar(u, v)      # u es el más profundo

    # Fase 1: igualar profundidades
    k = depth[u] - depth[v]
    para j en [LOG-1 .. 0]:
        si (k >> j) & 1:
            u = up[u][j]
    si u == v: devolver u

    # Fase 2: subir ambos sin pasarse del LCA
    para j en [LOG-1 .. 0]:
        si up[u][j] != up[v][j]:
            u = up[u][j]
            v = up[v][j]
    devolver up[u][0]
```

---

### Por qué funciona cada decisión

**¿Por qué recorrer los bits de mayor a menor?** Porque así cada nivel de salto se usa a lo sumo una vez, y la descomposición binaria de la distancia queda cubierta sin repeticiones. Es el mismo orden en que escribirías un número en binario, del bit más significativo al menos.

**¿Por qué en la Fase 2 saltamos solo si los ancestros *difieren*?** Porque queremos detenernos **justo debajo** del LCA, no en el LCA ni más arriba. Si `up[u][j] == up[v][j]`, ese salto nos llevaría al LCA *o más allá* —perderíamos la referencia—, así que lo evitamos. Al no poder saltar con ningún `j`, significa que un solo paso más (el padre) es el LCA.

> [!IMPORTANT]
> **La invariante de la Fase 2:** en todo momento `u` y `v` permanecen *estrictamente por debajo* del LCA. Saltar solo cuando los ancestros difieren garantiza no cruzar esa frontera. Por eso la respuesta final es `up[u][0]`: el primer ancestro común aparece exactamente un nivel más arriba.

---

### Ejemplo: `lca(7, 5)`

`depth[7] = 3`, `depth[5] = 2`, así que `u = 7`, `v = 5`.

**Fase 1** — `k = depth[7] - depth[5] = 1 = 2^0`. La descomposición de `1` tiene un solo bit encendido (el bit 0), así que damos un único salto: `u = up[7][0] = 4`. Ahora `u = 4`, `v = 5`, ambos a profundidad 2. No son iguales.

**Fase 2** — buscamos saltos con ancestros distintos:
- `j = 1`: `up[4][1] = 0`, `up[5][1] = 0` → iguales, **no saltamos**.
- `j = 0`: `up[4][0] = 1`, `up[5][0] = 1` → iguales, **no saltamos**.

No hubo saltos. Respuesta: `up[4][0] = 1`. Entonces $\text{LCA}(7,5) = 1$ ✓.

---

### Complejidad

| | Tiempo | Espacio |
|---|---|---|
| Preprocesamiento | $O(n \log n)$ | $O(n \log n)$ |
| Consulta LCA | $O(\log n)$ | — |
| `kthAncestor` | $O(\log n)$ | — |

> [!TIP]
> A veces se rotula la consulta como `O(N)` en comentarios (como en algunos códigos de referencia), pero el costo real es $O(\log n)$: cada fase da a lo sumo `LOG` saltos.

---

## Parte 4: Aplicación — distancia entre dos nodos

### El problema

Una consulta clásica: *"dado el árbol y dos nodos `u` y `v`, ¿cuántas aristas hay en el camino entre ellos?"*. En un árbol, entre dos nodos existe **un único camino**, y ese camino siempre pasa por su LCA.

### La fórmula

$$\text{dist}(u, v) = \text{depth}(u) + \text{depth}(v) - 2 \cdot \text{depth}(\text{LCA}(u, v))$$

### Por qué esta fórmula (y por qué el $2\times$)

El camino de `u` a `v` sube de `u` hasta el LCA y luego baja del LCA hasta `v`. Su longitud es la suma de esos dos tramos:

$$\big(\text{depth}(u) - \text{depth}(\text{LCA})\big) + \big(\text{depth}(v) - \text{depth}(\text{LCA})\big)$$

Al desarrollar, aparece $-2\cdot\text{depth}(\text{LCA})$.

> [!IMPORTANT]
> **De dónde sale el factor 2.** Si solo restáramos `depth(LCA)` una vez, estaríamos **contando dos veces** el tramo que va de la raíz al LCA —ese tramo está incluido tanto en `depth(u)` como en `depth(v)`, pero **no forma parte** del camino entre `u` y `v`. Restarlo dos veces lo elimina de ambas profundidades. Esa es la razón exacta del $2\times$.

```
        raíz
          |
       (tramo contado en depth(u) Y en depth(v),
        pero NO pertenece al camino u–v)
          |
        LCA ─────────┐
        /            \
   ...hasta u     ...hasta v
   (sí cuenta)    (sí cuenta)
```

### Ejemplos

- $\text{dist}(7, 5) = 3 + 2 - 2\cdot\text{depth}(1) = 3 + 2 - 2 = 3$. Camino $7\to4\to1\to5$: **3 aristas** ✓.
- $\text{dist}(7, 9) = 3 + 3 - 2\cdot\text{depth}(0) = 3 + 3 - 0 = 6$. Camino $7\to4\to1\to0\to3\to6\to9$: **6 aristas** ✓.

> [!TIP]
> Como ya tienes LCA, calcular una distancia **cuesta lo mismo que una consulta de LCA** más una resta: no hay costo adicional relevante.

---

## Parte 5: LCA con Sparse Table (reducción a RMQ)

### La idea: convertir el árbol en un arreglo

Binary Lifting responde en $O(\log n)$. ¿Podemos llegar a $O(1)$ por consulta? Sí, transformando el problema de LCA en un problema de **mínimo en rango (RMQ)** sobre un arreglo, y resolviéndolo con la **Sparse Table** clásica.

El puente es el **recorrido de Euler**: un DFS que anota el nodo visitado **cada vez que lo toca** —al entrar y cada vez que regresa de un hijo—. Para un árbol de $n$ nodos, el recorrido tiene longitud $2n - 1$.

### El recorrido de Euler de nuestro árbol

```
índice:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18
euler:  [0, 1, 4, 7, 4, 1, 5, 1, 0, 2, 0, 3, 6, 8, 6, 9, 6, 3, 0]
depth:  [0, 1, 2, 3, 2, 1, 2, 1, 0, 1, 0, 1, 2, 3, 2, 3, 2, 1, 0]
```

El DFS convierte el árbol en este arreglo lineal: cada vez que **toca** un nodo —al entrar y al regresar de cada hijo— lo anota. El siguiente diagrama muestra ese recorrido paso a paso, con la profundidad de cada visita entre paréntesis. En amarillo, el tramo que consultará `lca(7, 5)`; en verde, el nodo de menor profundidad de ese tramo, que resultará ser el LCA:

```mermaid
graph LR
    E0["0 (0)"] --> E1["1 (1)"] --> E2["4 (2)"] --> E3["7 (3)"] --> E4["4 (2)"] --> E5["1 (1)"] --> E6["5 (2)"] --> E7["1 (1)"] --> E8["0 (0)"] --> E9["2 (1)"]
    E9 --> E10["0 (0)"] --> E11["3 (1)"] --> E12["6 (2)"] --> E13["8 (3)"] --> E14["6 (2)"] --> E15["9 (3)"] --> E16["6 (2)"] --> E17["3 (1)"] --> E18["0 (0)"]

    classDef rango fill:#e9c46a,stroke:#b8860b,color:#000;
    classDef lca fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class E3,E4,E6 rango;
    class E5 lca;
```

Cada arista del diagrama es un **paso del DFS**: bajar a un hijo o volver al padre. Por eso un árbol de $n$ nodos produce exactamente $2n - 1$ visitas.

Guardamos además la **primera aparición** de cada nodo en el recorrido:

| nodo    | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---------|---|---|---|---|---|---|---|---|---|---|
| `first` | 0 | 1 | 9 | 11| 2 | 6 | 12| 3 | 13| 15|

### El teorema que lo hace funcionar

> [!IMPORTANT]
> **LCA es el nodo de menor profundidad en el tramo del Euler.** Entre la primera aparición de `u` y la de `v`, el recorrido de Euler **necesariamente sube hasta el LCA y no más arriba**. Por lo tanto, el nodo con **profundidad mínima** en ese subarreglo *es* el LCA. Así, un problema de árboles se vuelve un simple "mínimo en un rango".

$$\text{LCA}(u, v) = \text{euler}\big[\ \arg\min_{\,first[u]\,\le\, i\,\le\, first[v]} \text{depth}[i]\ \big]$$

### Ejemplo: `lca(7, 5)`

`first[7] = 3`, `first[5] = 6`. Miramos `euler[3..6]`:

```
índice:   3   4   5   6
euler:  [ 7,  4,  1,  5 ]
depth:  [ 3,  2,  1,  2 ]
                 ↑ profundidad mínima = 1  → nodo 1
```

El mínimo de profundidad es `1`, en el nodo `1`. Entonces $\text{LCA}(7, 5) = 1$ ✓.

### Por qué usamos la Sparse Table clásica (y no la Disjoint)

El RMQ que necesitamos es **mínimo**, una operación **idempotente**. Ese es precisamente el caso que la Sparse Table clásica resuelve en $O(1)$ por consulta, aprovechando que el traslape de bloques no altera el resultado. (Como queremos el *nodo* y no solo el valor mínimo, usamos la variante de Sparse Table que guarda el **índice** del mínimo.)

> [!TIP]
> Este es el motivo por el que la Sparse Table y el LCA aparecen siempre juntos en los cursos: el LCA por Euler **es** una consulta de RMQ disfrazada.

### Complejidad

| | Tiempo | Espacio |
|---|---|---|
| Preprocesamiento (Euler + Sparse Table) | $O(n \log n)$ | $O(n \log n)$ |
| Consulta LCA | $O(1)$ | — |

---

## Parte 6: LCA de Tarjan (offline, con Union Find)

### Cuándo conviene

Los métodos anteriores son **online**: responden cada consulta en cuanto llega. Pero si conoces **todas las consultas de antemano** (*offline*), el algoritmo de **Tarjan** las resuelve todas en un único DFS, con costo casi lineal total: $O(n + q\,\alpha(n))$, donde $q$ es el número de consultas.

Se apoya directamente en el **Union Find** (Union by Rank + Path Compression) de la serie.

### La idea

Hacemos un DFS. A medida que **terminamos** de procesar un subárbol, lo **fusionamos** (con `join`) al subárbol de su padre, y registramos quién es el "ancestro representante" de ese conjunto fusionado. La observación central:

> [!IMPORTANT]
> **Cuando estamos procesando `u` y consultamos un `v` ya terminado**, el LCA de `u` y `v` es el **ancestro representante del conjunto al que pertenece `v`** en ese instante. Ese representante es justo el punto donde la rama de `v`, ya colapsada por Union Find, se reconecta con el camino actual desde la raíz hasta `u`.

Cada nodo pasa por tres estados:

- **blanco** — aún no visitado.
- **gris** — en proceso (está en el camino actual del DFS desde la raíz).
- **negro** — terminado (su subárbol completo ya fue fusionado hacia arriba).

```
procesar(u):
    makeSet(u)
    ancestor[find(u)] = u
    para cada hijo c de u:
        procesar(c)
        join(u, c)                       # fusiona el subárbol de c con u
        ancestor[find(u)] = u            # el representante del conjunto vuelve a ser u
    color[u] = NEGRO
    para cada consulta (u, v):
        si color[v] == NEGRO:
            respuesta(u, v) = ancestor[find(v)]
```

### Por qué el representante es el LCA

Cuando `v` ya está negro y `u` está gris (en el camino actual), el subárbol de `v` ya fue colapsado dentro del conjunto de algún ancestro. Ese ancestro es el nodo más profundo que es a la vez ancestro de `v` y está en el camino activo hacia `u` —esto es, por definición, el LCA. El `ancestor[find(v)]` lo recupera en $O(\alpha(n))$ gracias al Union Find.

### Complejidad

| | Tiempo | Espacio | ¿Online? |
|---|---|---|---|
| Tarjan (todas las consultas) | $O(n + q\,\alpha(n))$ | $O(n + q)$ | No (offline) |

---

## Comparación final

| Método | Preproc. | Consulta | Online | Nota |
|---|---|---|:---:|---|
| Subida ingenua | $O(n)$ | $O(n)$ | ✓ | Solo para árboles pequeños |
| **Binary Lifting** | $O(n \log n)$ | $O(\log n)$ | ✓ | El más versátil; incluye `kthAncestor` sin costo extra |
| **Sparse Table (Euler + RMQ)** | $O(n \log n)$ | $O(1)$ | ✓ | Consulta más rápida; más memoria |
| **Tarjan (Union Find)** | — | $O(\alpha(n))$ amort. | ✗ | El más rápido en total si son *offline* |

> [!TIP]
> **¿Cuál usar?**
> - Consultas online + necesitas también `kthAncestor` o distancias → **Binary Lifting** (la opción por defecto).
> - Muchísimas consultas online y quieres $O(1)$ → **Sparse Table (Euler + RMQ)**.
> - Conoces todas las consultas de antemano → **Tarjan**, el mejor costo total.

---

## Cierre

El LCA parece un truco aislado, pero cada método responde a una razón precisa:

1. **¿Por qué Binary Lifting salta en potencias de dos?** Porque todo entero se descompone en suma de potencias de dos, así que cualquier ascenso se cubre con $O(\log n)$ saltos precalculados.
2. **¿Por qué la Fase 2 del LCA salta solo cuando los ancestros difieren?** Para detenerse *justo debajo* del LCA y no cruzarlo; el LCA es entonces el padre inmediato.
3. **¿Por qué la distancia resta $2\cdot\text{depth}(\text{LCA})$?** Porque el tramo raíz–LCA está contado en ambas profundidades pero no pertenece al camino; restarlo dos veces lo elimina.
4. **¿Por qué el LCA se reduce a RMQ?** Porque en el recorrido de Euler, el nodo de menor profundidad entre dos apariciones es exactamente el punto donde los caminos se encuentran.
5. **¿Por qué Tarjan usa Union Find?** Porque colapsar subárboles terminados en conjuntos permite recuperar el ancestro representante —el LCA— en tiempo casi constante.

Si entiendes estas cinco preguntas, puedes reconstruir cualquier método sin mirar código.

---

## Implementación

Todo el código está a continuación, separado de la explicación. Si entendiste las partes anteriores, cada línea debería ser legible sin comentarios adicionales.

<details>
<summary><strong>Binary Lifting: construcción (DFS) + kthAncestor + LCA + distancia</strong></summary>

```cpp
const int MAXN = 100005;
const int LOG = 20;                     // 2^20 > 10^6

vector<int> adj[MAXN];
int up[MAXN][LOG];                      // up[v][j] = ancestro 2^j niveles arriba de v
int depth[MAXN];

// La tabla de v se completa al descubrir v, usando la de su padre (ya lista).
void dfs(int a) {
    for (int b : adj[a]) {
        if (b == up[a][0]) continue;    // no volver al padre
        depth[b] = depth[a] + 1;
        up[b][0] = a;                    // a es el padre de b
        for (int j = 1; j < LOG; j++)
            up[b][j] = up[ up[b][j-1] ][j-1];   // 2^j = 2^(j-1) + 2^(j-1)
        dfs(b);
    }
}

void build(int root) {
    depth[root] = 0;
    for (int j = 0; j < LOG; j++)
        up[root][j] = root;             // la raíz es su propio ancestro en todo nivel
    dfs(root);
}

int kthAncestor(int v, int j) {
    for (int k = 0; k < LOG; k++)
        if ((j >> k) & 1)
            v = up[v][k];
    return v;
}

int get_lca(int u, int v) {             // O(log N)
    if (depth[u] < depth[v]) swap(u, v);        // u es el más profundo

    int k = depth[u] - depth[v];
    for (int j = LOG - 1; j >= 0; j--)          // Fase 1: igualar profundidades
        if ((k >> j) & 1)
            u = up[u][j];
    if (u == v) return u;

    for (int j = LOG - 1; j >= 0; j--)          // Fase 2: subir ambos sin pasarse
        if (up[u][j] != up[v][j]) {
            u = up[u][j];
            v = up[v][j];
        }
    return up[u][0];
}

int dist(int u, int v) {
    return depth[u] + depth[v] - 2 * depth[get_lca(u, v)];
}
```

</details>

<details>
<summary><strong>LCA con Sparse Table (Euler tour + RMQ por índice)</strong></summary>

```cpp
const int MAXN = 100005;
const int LOG = 18;

vector<int> adj[MAXN];
int depthArr[MAXN];
int euler[2 * MAXN];                    // recorrido de Euler (longitud 2n-1)
int firstOcc[MAXN];                     // primera aparición de cada nodo
int eulerLen = 0;

void dfs(int v, int parent, int d) {
    depthArr[v] = d;
    firstOcc[v] = eulerLen;
    euler[eulerLen++] = v;
    for (int to : adj[v])
        if (to != parent) {
            dfs(to, v, d + 1);
            euler[eulerLen++] = v;      // se re-anota v al volver de cada hijo
        }
}

// Sparse Table que guarda el ÍNDICE del euler con menor profundidad
int st[LOG][2 * MAXN];
int lg[2 * MAXN];

int minByDepth(int i, int j) {          // devuelve el índice de euler más "alto"
    return depthArr[euler[i]] < depthArr[euler[j]] ? i : j;
}

void buildSparse() {
    lg[1] = 0;
    for (int i = 2; i < eulerLen; i++) lg[i] = lg[i / 2] + 1;

    for (int i = 0; i < eulerLen; i++) st[0][i] = i;
    for (int k = 1; (1 << k) <= eulerLen; k++)
        for (int i = 0; i + (1 << k) - 1 < eulerLen; i++)
            st[k][i] = minByDepth(st[k-1][i], st[k-1][i + (1 << (k-1))]);
}

void build(int root) {
    eulerLen = 0;
    dfs(root, root, 0);
    buildSparse();
}

int get_lca(int u, int v) {
    int l = firstOcc[u], r = firstOcc[v];
    if (l > r) swap(l, r);
    int k = lg[r - l + 1];
    int idx = minByDepth(st[k][l], st[k][r - (1 << k) + 1]);
    return euler[idx];                  // el nodo de menor profundidad en el tramo
}
```

</details>

<details>
<summary><strong>LCA de Tarjan (offline, con Union Find)</strong></summary>

```cpp
const int MAXN = 100005;

vector<int> adj[MAXN];
vector<pair<int,int>> queries[MAXN];    // queries[u] = {(v, id), ...}
int answer[MAXN];                       // answer[id] = LCA de la consulta id

// --- Union Find (Union by Rank + Path Compression) ---
int parent[MAXN], rankArr[MAXN], ancestor[MAXN];
bool black[MAXN];

int find(int u) {
    if (parent[u] != u) parent[u] = find(parent[u]);
    return parent[u];
}
void join(int u, int v) {
    int ru = find(u), rv = find(v);
    if (ru == rv) return;
    if (rankArr[ru] < rankArr[rv]) swap(ru, rv);
    parent[rv] = ru;
    if (rankArr[ru] == rankArr[rv]) rankArr[ru]++;
}

void tarjan(int u, int parentNode) {
    parent[u] = u; rankArr[u] = 0;      // makeSet(u)
    ancestor[find(u)] = u;

    for (int c : adj[u])
        if (c != parentNode) {
            tarjan(c, u);
            join(u, c);
            ancestor[find(u)] = u;      // el representante del conjunto vuelve a ser u
        }

    black[u] = true;
    for (auto [v, id] : queries[u])
        if (black[v])
            answer[id] = ancestor[find(v)];
}
```

</details>

> [!NOTE]
> **Sobre los nombres en C++.** Con `using namespace std;`, `rank` puede colisionar con `std::rank`; por eso el bloque de Tarjan usa `rankArr` (y `depthArr` en el de Sparse Table). Renómbralos libremente sin ningún otro cambio.

---

## Problemas para practicar

### LCA con Binary Lifting

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Company Queries II](https://cses.fi/problemset/task/1688) | CSES | Media |
| [Distance Queries](https://cses.fi/problemset/task/1135) | CSES | Media |
| [Company Queries I (kth ancestor)](https://cses.fi/problemset/task/1687) | CSES | Fácil |
| [Kth Ancestor of a Tree Node](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/) | LeetCode | Difícil |

### LCA con Sparse Table (Euler + RMQ)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [LCA - Lowest Common Ancestor](https://www.spoj.com/problems/LCA/) | SPOJ | Media |
| [Lowest Common Ancestor](https://judge.yosupo.jp/problem/lca) | Library Checker | Media |
| [D. Tree and Queries](https://codeforces.com/contest/375/problem/D) | Codeforces | Difícil |

### LCA offline (Tarjan / Union Find)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Nearest Common Ancestors](https://www.spoj.com/problems/LCASQ/) | SPOJ | Media |
| [Distance Queries (offline)](https://cses.fi/problemset/task/1135) | CSES | Media |
| [E. Tree Queries](https://codeforces.com/contest/1328/problem/E) | Codeforces | Difícil |
