# Depth First Search (DFS) 

---

## Antes de empezar

La DFS (búsqueda en profundidad) suele ser el primer algoritmo de grafos que aprendemos, y parece demasiado simple para hacer algo interesante. Este documento demuestra lo contrario: casi todas las técnicas avanzadas sobre grafos —puentes, puntos de articulación, componentes fuertemente conexas, 2-SAT— **no son algoritmos nuevos, sino lecturas distintas de una única estructura que la DFS construye gratis: el árbol de la DFS**.

Como en el resto de la serie, priorizamos el *porqué* sobre el *cómo*. Cada técnica se presenta primero como una pregunta ("¿cómo detecto esto sin fuerza bruta?"), luego como una observación sobre el árbol de la DFS, y solo al final como código. Si entiendes la observación, el código se vuelve inevitable.

Al finalizar la lectura serás capaz de:

- Entender por qué la DFS **organiza** cualquier grafo en aristas de árbol y *back-edges*, y por qué eso es tan poderoso.
- Calcular `low[v]` (*lowlink*) y explicar qué mide realmente.
- Encontrar todos los **puentes** en $O(V + E)$ y comprimir el grafo en una **Bridge Tree**.
- Encontrar todos los **puntos de articulación** y las **componentes biconexas**, y construir la **Block-cut Tree**.
- Encontrar **componentes fuertemente conexas** con Kosaraju y construir el **grafo de condensación** (un DAG).
- Resolver **2-SAT** en tiempo lineal reduciéndolo a componentes fuertemente conexas.
- Decidir qué herramienta usar en cada situación, porque entenderás qué las une a todas: el árbol de la DFS y el `lowlink`.

> [!NOTE]
> **Convención de nombres usada en todo el documento.**
> - `pre[v]` — tiempo de entrada de la DFS en `v` (preorden). Un número menor significa "más arriba / visitado antes".
> - `low[v]` — el *lowlink*: el menor `pre` alcanzable desde `v` bajo ciertas reglas (lo definimos con calma en la Parte 2).
> - `parent` — el vértice desde el cual la DFS llegó a `v`.
> - `timer` — contador global que reparte los `pre[]`.
> - Las Partes 6–8 (dirigidas) reutilizan `comp[v]` para el identificador de componente. El 2-SAT reutiliza las componentes fuertemente conexas de la Parte 6.

---

## Parte 1: El árbol de la DFS y las back-edges

### El problema y la idea

Cuando corremos una DFS sobre un grafo, parece que solo "visitamos vértices". Pero está ocurriendo algo mucho más profundo: **la DFS impone un orden y una jerarquía sobre un grafo que no tenía ninguno**.

Para cada vértice, considera como su *padre* al vértice desde el cual la DFS lo llamó por primera vez. Esa relación padre-hijo, aplicada a todo el grafo, forma un árbol: el **árbol de la DFS**. La DFS, aunque recorre una componente conexa cualquiera, en realidad **camina por un árbol**.

¿Por qué esto es importante? Porque en un árbol las preguntas difíciles se vuelven fáciles: hay ancestros y descendientes, hay subárboles, hay un "arriba" y un "abajo". Toda la magia de este documento consiste en **traducir preguntas sobre el grafo original a preguntas sobre este árbol**.

### La observación clave: solo existen dos tipos de aristas

Aquí está el hecho que sostiene todo. En un **grafo no dirigido**, una vez que fijamos el árbol de la DFS, cada arista del grafo cae en exactamente una de dos categorías:

1. **Arista de árbol** — conecta un vértice con su hijo directo en el árbol de la DFS.
2. **Back-edge (arista de retorno)** — conecta un vértice con uno de sus **ancestros** en el árbol.

**¿Por qué no puede existir un tercer tipo?** Imagina que la DFS llega al vértice `v` y mira a un vecino `u`. Solo hay dos posibilidades:

- `u` **no ha sido visitado** → la DFS entrará en `u` desde `v`, así que `v` es el padre de `u`: **arista de árbol**.
- `u` **ya fue visitado** → la DFS de `u` todavía **no puede haber terminado**. Si hubiera terminado, ya habría explorado esta misma arista `u–v` y `v` no sería nuevo para ella. Que `u` esté "visitado pero no terminado" significa que estamos dentro de su subárbol; es decir, **`u` es ancestro de `v`**: **back-edge**.

Lo que queda prohibido es una "cross-edge" (arista entre dos ramas distintas que no son ancestro/descendiente). En un grafo **no dirigido** simplemente no puede aparecer: si existiera la arista, la DFS la habría usado para bajar antes de que las ramas se separaran.

> [!TIP]
> **Curiosidad.** Toma dos vértices en ramas separadas del árbol, digamos uno en el subárbol izquierdo y otro en el derecho. ¿Por qué **no** puede haber una arista directa entre ellos? Porque si existiera, cuando la DFS visitó al primero habría bajado de inmediato por esa arista al segundo, y este habría quedado como su descendiente — no en otra rama. La ausencia de esa arista no es casualidad: es la DFS la que, al organizar el grafo, garantiza que las únicas conexiones "extra" apunten hacia arriba (back-edges).

> [!IMPORTANT]
> **Esta es la razón de ser de toda la Parte 2 en adelante.** Como las únicas aristas "extra" (fuera del árbol) son back-edges que apuntan hacia arriba, medir "qué tan arriba puedo llegar usando una back-edge" resume toda la conectividad redundante del grafo. Ese número es el `lowlink`.

### Los tres colores: por qué "visitado pero no terminado" = ancestro

Es útil pensar en tres estados durante la DFS:

- **Blanco** — aún no visitado.
- **Gris** — la DFS entró pero todavía no salió (está en la pila de recursión).
- **Negro** — la DFS entró y ya salió (subárbol completamente explorado).

Los vértices **grises** son exactamente la cadena de ancestros del vértice actual. Por eso, cuando desde `v` vemos un vecino ya visitado, ese vecino es gris (ancestro) y la arista es una back-edge. Esta equivalencia "gris = ancestro" es la que justifica la detección de back-edges.

Visualízalo en el instante en que la DFS está en `v`: los **rojos** son ancestros (entraron, no salieron → están en la pila), los **azules** ya terminaron, y los **grises claros** aún no se ven. La única forma de que `v` vea un vecino ya visitado es que sea uno de sus ancestros rojos — y esa arista es la back-edge:

```mermaid
graph TD
    R["r (raíz)"] --> X["ancestro"]
    X --> A["ancestro"]
    A --> V["v (actual)"]
    V --> S["descendiente<br/>(gris: sin ver)"]
    B["rama ya terminada"]
    A --> B
    V -.->|back-edge| X

    classDef anc fill:#c1121f,stroke:#780000,color:#fff;
    classDef done fill:#457b9d,stroke:#1d3557,color:#fff;
    classDef unseen fill:#e9ecef,stroke:#adb5bd,color:#000;
    classDef cur fill:#2d6a4f,stroke:#1b4332,color:#fff;
    class R,X,A anc;
    class B done;
    class S unseen;
    class V cur;
```

> [!NOTE]
> La back-edge siempre se descubre **desde el vértice de abajo** (`v`) apuntando hacia arriba (a un ancestro). Nunca al revés: cuando la DFS estaba en el ancestro, `v` todavía no existía para ella.

### Nuestro grafo de ejemplo (lo usaremos hasta la Parte 5)

```
Aristas (no dirigido):
  0-1, 1-2, 2-0        (triángulo entre 0,1,2)
  2-3                  (arista puente)
  3-4, 4-5, 5-3        (triángulo entre 3,4,5)
  3-6                  (arista puente)
```

Así se ve el grafo **tal cual**, sin ninguna jerarquía — solo vértices y aristas:

```mermaid
graph LR
    G0["0"] --- G1["1"]
    G1 --- G2["2"]
    G2 --- G0
    G2 --- G3["3"]
    G3 --- G4["4"]
    G4 --- G5["5"]
    G5 --- G3
    G3 --- G6["6"]
```

Ahora corremos la DFS desde `0`. **La misma información** se reorganiza en un árbol con un "arriba" y un "abajo": las líneas sólidas son aristas de árbol, las punteadas son las back-edges que sobran (justo las que cierran cada triángulo):

```mermaid
graph TD
    N0["0<br/>pre=0"] --- N1["1<br/>pre=1"]
    N1 --- N2["2<br/>pre=2"]
    N2 --- N3["3<br/>pre=3"]
    N3 --- N4["4<br/>pre=4"]
    N4 --- N5["5<br/>pre=5"]
    N3 --- N6["6<br/>pre=6"]
    N2 -.->|back-edge| N0
    N5 -.->|back-edge| N3
```

Compara los dos dibujos: es **el mismo grafo**, pero el segundo tiene una estructura que el primero escondía. Ese es todo el poder de la DFS. El árbol tiene 6 aristas y sobran exactamente 2 (las back-edges `2–0` y `5–3`). Esa separación entre "aristas de árbol" y "las que sobran" es lo que hace visible toda la estructura que explotaremos.

### Cómo detectar back-edges en código (y el error clásico)

La detección ingenua es tentadora:

```cpp
// ⚠️ ESTA FORMA ESTÁ MAL
if (vis[u]) {
    // "es una back-edge"
}
```

**¿Por qué está mal?** Porque en un grafo no dirigido, la arista hacia tu propio **padre** también apunta a un vértice ya visitado, y no es una back-edge: es la misma arista de árbol por la que bajaste, vista al revés. Contarla como back-edge corrompe todo lo que viene después.

La corrección: **ignorar la arista al padre**. Pero hay una sutileza con **aristas múltiples** (dos aristas distintas entre `v` y su padre): en ese caso la *segunda* arista al padre **sí** es una conexión redundante real y debe contar. Por eso, en implementaciones robustas, se ignora al padre **una sola vez**, o se marca por **id de arista** en vez de por vértice.

```cpp
void dfs(int v, int parent) {
    vis[v] = true;
    bool skippedParent = false;
    for (int u : adj[v]) {
        if (u == parent && !skippedParent) { skippedParent = true; continue; }
        if (vis[u]) {
            // back-edge genuina (u es ancestro de v)
        } else {
            dfs(u, v); // arista de árbol
        }
    }
}
```

> [!TIP]
> Si tu grafo puede tener aristas múltiples o self-loops, marca las aristas por su **id** (no por el par de vértices). Es la forma que nunca falla. Lo haremos explícito cuando importe (puentes y componentes biconexas).

---

## Parte 2: Puentes (bridges) y el lowlink

### El problema y la idea

Una arista es un **puente** si al removerla el grafo deja de ser conexo (se parte en dos). En nuestro ejemplo, `2–3` y `3–6` son puentes: son los únicos caminos entre bloques del grafo.

La solución de fuerza bruta es directa pero cara: quita cada arista, corre una DFS para ver si sigue conexo, repite. Eso cuesta $O(E \cdot (V + E))$. La pregunta es la de siempre: **¿podemos leer la respuesta directamente del árbol de la DFS, en una sola pasada?**

### Cuatro propiedades que reducen el problema

Estas cuatro observaciones convierten "encontrar puentes" en "medir back-edges":

1. **Una back-edge nunca es puente.** Si `A–B` es una back-edge, entre `A` y `B` ya existe *otro* camino: el que baja por el árbol. Quitar la back-edge no desconecta nada.

2. **Toda spanning tree contiene _todos_ los puentes.** El árbol de la DFS es una spanning tree, y las únicas aristas del grafo que quedan *fuera* de ella son back-edges. Como una back-edge nunca es puente (propiedad 1), **ningún puente puede quedar fuera del árbol** → todo puente es forzosamente una arista de árbol.

3. **Toda arista de árbol es candidata; las únicas no-candidatas son las back-edges.** Es la otra cara de la propiedad 2: como en un grafo no dirigido solo hay aristas de árbol y back-edges (Parte 1), la búsqueda de puentes se restringe por completo a las aristas del árbol.

4. **Una arista de árbol es puente si y solo si ninguna back-edge la "cubre".** Una back-edge que sale del subárbol de `v` y salta *por encima* de la arista `v–padre` crea una ruta alternativa que hace que esa arista **no** sea puente. Si ninguna back-edge salta por encima, la arista es la única conexión: es puente.

```mermaid
graph TD
    P["p (padre)"] --- V["v"]
    V --- H["subárbol de v"]
    H -.->|back-edge que 'cubre' la arista p-v| P
    linkStyle 2 stroke:#c1121f,stroke-width:2px;
```

El problema entero se reduce a: **para la arista `v–padre`, ¿alguna back-edge desde el subárbol de `v` alcanza a `padre` o más arriba?** Necesitamos una forma barata de responder eso para todas las aristas a la vez.

> [!TIP]
> **Curiosidad.** ¿Por qué no simplemente, por cada back-edge, marcar todas las aristas de árbol que "cubre"? Porque una sola back-edge puede cubrir un camino larguísimo hacia arriba, y marcar arista por arista se vuelve **cuadrático** en el peor caso. El `lowlink` esquiva ese costo: resume "hasta dónde llega la cobertura" en **un solo número por vértice**, calculado en la misma DFS.

Ese número es el `lowlink`.

### Qué es realmente el `low[v]`

> [!IMPORTANT]
> **Definición de lowlink.** `low[v]` es el **menor `pre`** (el vértice más arriba) que puedo alcanzar partiendo de `v`, con estas reglas:
> - Puedo **bajar** por el subárbol de `v` usando aristas de árbol, cuanto quiera.
> - Puedo usar **como máximo una** back-edge (la que me sube).
> - **No** puedo usar la arista de `v` hacia su padre.

Intuitivamente: *"¿qué tan arriba en el árbol puede escapar el subárbol de `v` sin pasar por la arista hacia el padre?"* Usamos el tiempo de entrada `pre[]` (y no la profundidad) para comparar "quién está más arriba", porque `pre[]` funciona igual en escenarios más generales y es lo que ya calcula la DFS.

### Cómo calcular `low[v]` durante la propia DFS

`low[v]` empieza valiendo `pre[v]` (siempre puedo quedarme donde estoy). Luego, al recorrer cada vecino `u` de `v`:

- **`u` es hijo (arista de árbol):** primero calculamos recursivamente `low[u]`, y después
  `low[v] = min(low[v], low[u])`.
  *Por qué:* todo lo que el subárbol de `u` puede alcanzar, también lo puede alcanzar `v` (pasando por `u`).

- **`u` es el padre:** lo ignoramos (con el cuidado de aristas múltiples de la Parte 1).
  *Por qué:* la regla prohíbe usar la arista al padre.

- **`u` es un ancestro (back-edge):** `low[v] = min(low[v], pre[u])`.
  *Por qué:* usamos **una** back-edge para saltar directo a `u`. Tomamos `pre[u]` (el ancestro), no `low[u]`, porque solo se permite una back-edge; encadenar `low[u]` usaría más de una.

- **`u` es un descendiente ya visitado:** en la práctica lo podemos ignorar. Aunque lo tratáramos como back-edge, `pre[u] > pre[v]`, así que nunca bajaría el mínimo. No hace daño.

### El test del puente

Con `low[]` calculado, la arista de árbol `v–padre` es puente si y solo si:

$$\text{low}[v] > \text{pre}[\text{padre}] \quad\Longleftrightarrow\quad \text{low}[v] = \text{pre}[v]$$

*Por qué:* si `low[v]` no logra subir por encima del padre, es que **ninguna** back-edge cubre la arista → puente. Si `low[v] <= pre[padre]`, alguna back-edge alcanzó al padre o más arriba → hay ruta alternativa → no es puente.

> [!NOTE]
> **Cuidado con la raíz.** La raíz no tiene arista hacia un padre, así que este test no aplica sobre ella. En la formulación `low[u] > pre[v]` (evaluada desde el padre `v` hacia el hijo `u`) la raíz se maneja sola, porque nunca se compara la raíz consigo misma.

### Verificación con el ejemplo

Recorriendo desde `0`, obtenemos:

| v         | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|-----------|---|---|---|---|---|---|---|
| `pre[v]`  | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| `low[v]`  | 0 | 0 | 0 | 3 | 3 | 3 | 6 |

- `low[3] = 3 = pre[3]` → la arista `2–3` **es puente** ✓
- `low[6] = 6 = pre[6]` → la arista `3–6` **es puente** ✓
- `low[2] = 0 < pre[2]` → la arista `1–2` no es puente (la back-edge `2–0` la cubre) ✓
- `low[5] = 3 < pre[5]` → la arista `4–5` no es puente (la back-edge `5–3` la cubre) ✓

Coincide exactamente con la intuición: los puentes son las aristas que unen los dos triángulos y el "colgajo" `6`.

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Fuerza bruta | $O(E \cdot (V + E))$ | $O(V + E)$ |
| Lowlink (una DFS) | $O(V + E)$ | $O(V + E)$ |

---

## Parte 3: Bridge Tree (componentes 2-arista-conexas)

### El problema y la idea

Ya sabemos cuáles aristas son puentes. Observa qué pasa si **contraemos** (colapsamos) todas las aristas que **no** son puentes: cada grupo de vértices que estaba fuertemente atado por rutas redundantes se convierte en un solo súper-vértice, y las únicas aristas que sobreviven son los puentes.

**¿Por qué querríamos esto?** Porque el grafo resultante **es un árbol**, y los árboles son muchísimo más fáciles de atacar (LCA, distancias, DP en árbol...). Convertimos un grafo con ciclos en un problema de árbol.

**¿Por qué es un árbol?** Es conexo (el original lo era) y **no puede tener ciclos**: si hubiera un ciclo en el grafo contraído, sus aristas (que son puentes) tendrían rutas alternativas por el ciclo, y entonces no serían puentes — contradicción.

### Qué son las componentes 2-arista-conexas

Cada súper-vértice es una **componente 2-arista-conexa** (2-edge-connected component). Su propiedad definitoria, y la razón del nombre:

> [!IMPORTANT]
> Dados dos vértices cualesquiera dentro de una misma componente 2-arista-conexa, existen **al menos dos caminos disjuntos en aristas** entre ellos (pueden repetir vértices, pero no aristas). Por eso ningún corte de una sola arista los separa: **no hay puentes internos**.
>
> *Curiosidad:* si conoces teoría de flujos, esta propiedad es exactamente el **teorema de Menger** (versión de aristas): el número mínimo de aristas que hay que cortar para separar dos vértices es igual al número máximo de caminos disjuntos en aristas entre ellos. "Sin puentes internos" ⟹ el corte mínimo es ≥ 2 ⟹ hay ≥ 2 caminos disjuntos.

En nuestro ejemplo, las componentes son `{0,1,2}`, `{3,4,5}` y `{6}`, y la Bridge Tree es un camino simple:

```mermaid
graph LR
    A["{0,1,2}"] ---|puente 2-3| B["{3,4,5}"]
    B ---|puente 3-6| C["{6}"]
```

### Cómo construirla

Dos pasos, ambos $O(V+E)$:

1. **Etiquetar componentes.** Corre una segunda DFS/flood que **no cruce puentes**. Todos los vértices alcanzables sin cruzar un puente forman una componente; les asignas el mismo `comp[]`.
2. **Crear las aristas del árbol.** Recorre todas las aristas del grafo. Si los extremos tienen `comp[]` distinto, esa arista es un puente: agrega una arista entre esas dos componentes en el nuevo grafo.

> [!TIP]
> El algoritmo de Tarjan permite obtener las componentes directamente con una **pila de vértices**: se desapila toda una componente al encontrar un puente (y también en la raíz). Es más elegante, pero el método de "dos DFS" es más fácil de recordar y depurar. **Cuidado con las aristas múltiples**: dos aristas paralelas entre `A` y `B` *no* son puente, así que conviene marcar por id de arista.

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Encontrar puentes + etiquetar componentes | $O(V + E)$ | $O(V + E)$ |
| Construir la Bridge Tree | $O(V + E)$ | $O(V + E)$ |

---

## Parte 4: Puntos de articulación

### El problema y la idea

Un vértice es un **punto de articulación** si al removerlo (junto con sus aristas) el grafo deja de ser conexo. Es el análogo "de vértices" del puente. Otra vez, la fuerza bruta (quitar cada vértice y probar conectividad) cuesta $O(V \cdot (V+E))$, y otra vez el árbol de la DFS nos da la respuesta en una pasada.

Antes de la técnica, dos mitos que conviene derribar para *entender* de verdad qué es un punto de articulación:

- *¿Un punto de articulación tiene que tocar un puente?* **No.** El vértice central de dos triángulos pegados es articulación pero no toca ningún puente.
- *¿Todo vértice que toca un puente es articulación?* **No.** El extremo-hoja de un puente (un vértice de grado 1) no desconecta nada al quitarse.

Puentes y puntos de articulación son conceptos **relacionados pero independientes**. Necesitan su propio criterio.

### La observación clave (otra vez, el lowlink)

Pensemos en un vértice `v` (que no es la raíz) y en un hijo `f` suyo en el árbol de la DFS. La pregunta decisiva es:

> *¿Puede el subárbol de `f` alcanzar la parte de arriba de `v` **sin pasar por `v`**?*

- Si **sí** puede (hay una back-edge desde el subárbol de `f` que salta por encima de `v`), entonces quitar `v` no aísla a `f`: sigue habiendo ruta hacia arriba.
- Si **no** puede, entonces `v` es el **único** paso de `f` hacia el resto del grafo. Quitar `v` desconecta a `f`. **`v` es punto de articulación.**

Y "alcanzar la parte de arriba de `v`" es justo lo que mide `low[f]`. El criterio:

> [!IMPORTANT]
> Un vértice `v` (no raíz) es **punto de articulación** si tiene **algún** hijo `f` con
> $$\text{low}[f] \ge \text{pre}[v].$$
> *Por qué `≥` y no `>` como en los puentes:* aquí basta con que `f` no pueda subir **estrictamente por encima** de `v`. Si `low[f]` llega exactamente a `v` (`= pre[v]`), `f` alcanza a `v` pero no lo *rebasa*; sigue dependiendo de `v` para salir. En cambio para un puente exigíamos rebasar al padre.

### El caso especial de la raíz

La raíz no tiene "parte de arriba", así que el criterio anterior no aplica. Se maneja por conteo de hijos **en el árbol de la DFS**:

- **Un solo hijo** → **no** es articulación (quitarla deja el resto conectado por ese único subárbol).
- **Dos o más hijos** → **sí** es articulación (esos subárboles solo estaban conectados *a través de* la raíz; sin ella, se separan).

### Verificación con el ejemplo

Con los mismos `pre[]` y `low[]` de la Parte 2:

- `v = 2` (`pre=2`): su hijo `3` tiene `low[3] = 3 ≥ 2` → **articulación** ✓
- `v = 3` (`pre=3`): su hijo `4` tiene `low[4] = 3 ≥ 3` → **articulación** ✓
- `v = 1`: su hijo `2` tiene `low[2] = 0 ≥ 1`? No → no es articulación.
- Raíz `0`: tiene **un solo** hijo (`1`) → no es articulación.

Puntos de articulación: `{2, 3}`. Coincide con la intuición: son exactamente los vértices que pegan los bloques del grafo.

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Fuerza bruta | $O(V \cdot (V + E))$ | $O(V + E)$ |
| Lowlink (una DFS) | $O(V + E)$ | $O(V + E)$ |

---

## Parte 5: Componentes biconexas y Block-cut Tree

### El problema y la idea

En la Parte 3 comprimimos por **puentes** (conectividad de aristas). Ahora hacemos el análogo con **puntos de articulación** (conectividad de vértices). Una **componente biconexa** (o 2-vertex-connected component) es un subconjunto **maximal de aristas** cuyo grafo inducido sigue conexo al quitar *cualquier* vértice — es decir, no tiene punto de articulación interno.

> [!NOTE]
> Fíjate en el detalle: las componentes biconexas se definen sobre **aristas**, no sobre vértices. Un mismo vértice (justamente un punto de articulación) puede pertenecer a **varias** componentes biconexas a la vez. Por eso se agrupan aristas y luego se ve qué vértices hacen falta.

### Sus propiedades (el porqué del nombre)

- Al remover cualquier vértice, la componente sigue conexa → **no tiene punto de articulación propio**. (Ojo: puede contener vértices que *sí* son articulación en el grafo original; como componente aislada, no lo son.)
- Dados dos vértices de la componente, existen **al menos dos caminos disjuntos en vértices** entre ellos → de ahí "2-vertex-connected".
- Dadas dos aristas de la componente, existe un **ciclo simple** que pasa por ambas.
- Cada **puente** forma, él solo, una componente biconexa trivial.

### La idea del algoritmo: una pila de aristas

Reutilizamos exactamente el criterio de los puntos de articulación (`low[f] ≥ pre[v]`), pero ahora lo usamos para **cortar** grupos de aristas:

1. Cada vez que la DFS **recorre una arista**, la empuja a una pila.
2. Cuando detectamos un hijo `f` de `v` con `low[f] ≥ pre[v]` (el mismo trigger de articulación), acabamos de cerrar una componente biconexa: **todas sus aristas están en el tope de la pila**.
3. Desapilamos hasta sacar la arista `v–f` inclusive: eso es exactamente una componente biconexa.

**¿Por qué funciona?** Porque `low[f] ≥ pre[v]` significa que el subárbol de `f` no escapa por encima de `v`: todo lo que se apiló mientras explorábamos ese subárbol pertenece al mismo bloque, delimitado por la arista `v–f`.

> [!IMPORTANT]
> **Cuidado con la raíz.** Igual que en articulación, la raíz solo genera un nuevo bloque a partir de su segundo hijo. Y al final de la DFS **siempre sobra** una componente en la pila (la que contiene la raíz): hay que vaciarla explícitamente.

### La Block-cut Tree

Al comprimir las componentes biconexas obtenemos otra estructura de árbol, la **Block-cut Tree**, cuyos nodos son de dos tipos:

- un nodo por cada **componente biconexa** (bloque),
- un nodo por cada **punto de articulación**.

Se conecta cada bloque con los puntos de articulación que contiene. En nuestro ejemplo:

```mermaid
graph TD
    B1["Bloque: triángulo {0,1,2}"] --- C2(("art. 2"))
    C2 --- B2["Bloque: puente 2-3"]
    B2 --- C3(("art. 3"))
    C3 --- B3["Bloque: triángulo {3,4,5}"]
    C3 --- B4["Bloque: puente 3-6"]
```

> [!TIP]
> Como con la Bridge Tree, la gracia es que **un problema sobre un grafo con ciclos se convierte en un problema sobre un árbol**. Cuida no generar la misma arista del árbol dos veces al construirla.

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Componentes biconexas (una DFS) | $O(V + E)$ | $O(V + E)$ |
| Construir la Block-cut Tree | $O(V + E)$ | $O(V + E)$ |

---

## Parte 6: Componentes fuertemente conexas (Kosaraju)

### El problema y la idea

Todo lo anterior fue para grafos **no dirigidos**. En grafos **dirigidos** la conectividad cambia de significado: que exista un camino de `A` a `B` **no** garantiza uno de `B` a `A`.

Por eso definimos la **componente fuertemente conexa (SCC)**: un conjunto **maximal** de vértices tal que desde cualquiera se puede llegar a cualquier otro (ida y vuelta). Formalmente, `A` y `B` están en la misma SCC si existe camino `A → B` **y** camino `B → A`.

La meta: particionar los vértices en SCCs de forma eficiente. Kosaraju lo logra con **dos DFS** y una idea muy elegante.

### Dos propiedades que hacen posible a Kosaraju

1. **El grafo reverso tiene exactamente las mismas SCCs.** *Por qué:* si había ida y vuelta entre `A` y `B`, al invertir todas las aristas sigue habiendo ida y vuelta (solo intercambiadas). La relación "estar en la misma SCC" es simétrica y sobrevive a la inversión.

2. **Orden de finalización entre componentes.** Si una componente `A` tiene una arista hacia otra componente `B` (`A → B`), entonces en una DFS **el tiempo de salida de `A` es mayor que el de `B`**. *Por qué:* no puede haber camino de `B` de vuelta a `A` (si lo hubiera, serían la misma SCC). Entonces hay dos casos: o entro primero en `A` y, al bajar a `B`, la termino antes de volver a cerrar `A`; o entro primero en `B`, la cierro entera y `A` cierra después. En ambos casos, **`A` finaliza después que `B`**.

La propiedad 2 dice que **el vértice con mayor tiempo de salida pertenece a una componente "fuente"** (que no tiene aristas entrantes desde otra componente).

### El algoritmo de Kosaraju

1. **DFS1** sobre el grafo original. Al **terminar** cada vértice, apílalo (guarda el orden de salida).
2. **DFS2** sobre el grafo **reverso**, procesando los vértices en **orden inverso de salida** (el que salió último, primero). Cada vez que empiezas una DFS2 desde un vértice aún no marcado, **acabas de descubrir una nueva SCC**: todos los vértices que alcanza en el reverso.

**¿Por qué funciona?** Tomamos `v`, el no-marcado con mayor tiempo de salida → `v` está en una componente fuente `C`. En el grafo **reverso**, desde `v` solo puedes quedarte dentro de `C`: cualquier vértice de otra componente alcanzable en el reverso pertenecería a una componente que en el grafo original apunta a `C`, pero esa ya fue procesada antes (salió después) y está marcada. Así, cada DFS2 recoge exactamente una SCC.

### Ejemplo

```
Grafo dirigido:
  0→1, 1→2, 2→0   (ciclo → SCC {0,1,2})
  2→3
  3→4, 4→3        (ciclo → SCC {3,4})
  4→5             (SCC {5})
```

```mermaid
graph LR
    N0["0"] --> N1["1"] --> N2["2"] --> N0
    N2 --> N3["3"]
    N3 --> N4["4"] --> N3
    N4 --> N5["5"]
```

- **DFS1** desde `0`: se hunde `0→1→2→3→4→5`, y las salidas quedan (de primera a última): `5, 4, 3, 2, 1, 0`. El último en salir es `0`.
- **DFS2** en el reverso, procesando `0, 1, 2, 3, 4, 5`:
  - Desde `0` (reverso): alcanza `0, 2, 1` → **SCC `{0,1,2}`**.
  - Siguiente no marcado, `3`: alcanza `3, 4` → **SCC `{3,4}`**.
  - Siguiente, `5`: alcanza solo `5` → **SCC `{5}`**.

SCCs: `{0,1,2}`, `{3,4}`, `{5}`. ✓

### El ejemplo del PDF (12 vértices)

Para conectar con la charla, este es el ejemplo del PDF: 12 vértices cuyas SCCs son `{5}`, `{1,10,6}`, `{8}`, `{4,7,2,12}`, `{11,9}` y `{3}`. Cada color agrupa una SCC:

```mermaid
graph LR
    subgraph A["SCC {1,10,6}"]
        v1["1"] --> v10["10"] --> v6["6"] --> v1
    end
    subgraph C["SCC {4,7,2,12}"]
        v4["4"] --> v7["7"] --> v2["2"] --> v12["12"] --> v4
    end
    subgraph E["SCC {11,9}"]
        v11["11"] --> v9["9"] --> v11
    end
    v5["5"] --> v1
    v6 --> v8["8"]
    v10 --> v7
    v8 --> v4
    v12 --> v11
    v2 --> v3["3"]
    v9 --> v3
```

> [!NOTE]
> **Sobre este diagrama.** Reproduce fielmente los **datos** del PDF —el mismo conjunto de vértices y **exactamente** las mismas seis SCCs— y por eso sirve para seguir la charla. Las aristas *entre* componentes son una reconstrucción coherente con ese resultado: la figura original del PDF es una imagen y su trazado exacto no es recuperable del texto. Lo que importa (las SCCs y su condensación) es idéntico.

Verás que dentro de cada SCC hay un ciclo (todos se alcanzan entre sí) y que las aristas entre SCCs nunca vuelven hacia atrás: por eso al comprimir obtenemos un DAG (Parte 7).

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Kosaraju (dos DFS) | $O(V + E)$ | $O(V + E)$ |

*Nota:* se necesita almacenar el grafo reverso, de ahí el espacio $O(V + E)$ adicional. Tarjan resuelve SCCs con una sola DFS (sin grafo reverso), pero Kosaraju es preferible en 2-SAT porque entrega las componentes en orden topológico.

---

## Parte 7: Grafo de condensación

### El problema y la idea

Igual que comprimimos por puentes (Bridge Tree) y por puntos de articulación (Block-cut Tree), ahora comprimimos por SCCs: **cada SCC se colapsa en un solo súper-vértice**. El resultado es el **grafo de condensación**.

> [!IMPORTANT]
> **El grafo de condensación siempre es un DAG (grafo dirigido acíclico).** *Por qué:* si en la condensación existiera un ciclo `C₁ → C₂ → … → C₁`, entonces todos los vértices de esas componentes se alcanzarían mutuamente, y serían **una sola** SCC — contradice que las hubiéramos separado. Sin ciclos ⇒ DAG.

Esto es enormemente útil: convierte cualquier grafo dirigido en un DAG, donde podemos hacer **orden topológico** y **DP sobre DAG**.

Para construirlo: recorre todas las aristas; si los extremos están en SCCs distintas, agrega una arista entre esas SCCs.

### La propiedad regalo de Kosaraju

> [!TIP]
> El **orden en que Kosaraju descubre las SCCs** (en la DFS2) es ya un **orden topológico** del grafo de condensación (de las fuentes hacia los sumideros). No necesitas ordenar topológicamente aparte: sale gratis. Esta propiedad es exactamente la que explota el 2-SAT en la Parte 8.

En el ejemplo de la Parte 6, la condensación es el camino `{0,1,2} → {3,4} → {5}`, y ese es también el orden en que Kosaraju las descubrió.

Para el ejemplo de 12 vértices del PDF, al colapsar cada SCC en un súper-vértice obtenemos este DAG (las etiquetas `A..F` son las del PDF; su orden topológico coincide con el orden de descubrimiento de Kosaraju: `B, A, D, C, E, F`):

```mermaid
graph LR
    B["B = {5}"] --> A["A = {1,10,6}"]
    A --> D["D = {8}"]
    A --> C["C = {4,7,2,12}"]
    D --> C
    C --> E["E = {11,9}"]
    C --> F["F = {3}"]
    E --> F
```

Observa que no hay ningún ciclo entre súper-vértices (es un DAG), y que `B` es una fuente y `F` un sumidero — justo lo que promete la propiedad anterior.

### Complejidades

| | Tiempo | Espacio |
|---|---|---|
| Encontrar SCCs (Kosaraju) + construir la condensación | $O(V + E)$ | $O(V + E)$ |

---

## Parte 8: 2-SAT

### El problema y la idea

**SAT** pregunta si una fórmula booleana puede hacerse verdadera eligiendo bien sus variables. En general es NP-completo. Pero las formas restringidas se vuelven tratables. Empecemos por la más sencilla para construir intuición.

### Calentamiento: 1-SAT

Supón una fórmula que es un **AND de literales sueltos** (variables o sus negaciones):

$$F = \lnot x_1 \land x_2 \land x_3 \land \lnot x_4$$

¿Se puede hacer verdadera? Aquí sí, y de forma trivial: `x₁ = falso, x₂ = verdadero, x₃ = verdadero, x₄ = falso`. La regla general del **1-SAT** es directa:

- Si **alguna** variable aparece a la vez como sí misma y como su negación → **imposible** (una tendría que ser verdadera y falsa al mismo tiempo).
- Si no: a cada variable que aparezca **negada** asígnale **falso**; a las demás, **verdadero**.

El 1-SAT es fácil porque cada literal está aislado: no hay interacción entre variables. La dificultad real aparece cuando las cláusulas atan **dos** variables entre sí — ahí entra el 2-SAT.

### 2-SAT: el problema

En 2-SAT la fórmula es un **AND de cláusulas**, y cada cláusula es un **OR de exactamente dos literales** (una variable o su negación):

$$F = (x_1 \lor \lnot x_2) \land (\lnot x_1 \lor x_2) \land (\lnot x_1 \lor \lnot x_2) \land (x_1 \lor x_3)$$

La pregunta: ¿existe una asignación de `x₁, x₂, x₃` que haga `F` verdadera? El caso general de $k$ literales por cláusula ($k \ge 3$) es NP-completo, pero **2-SAT se resuelve en $O(n + m)$** ($n$ variables, $m$ cláusulas) — y, sorprendentemente, se reduce a SCCs.

### El grafo de implicaciones (la traducción clave)

El truco es reescribir cada cláusula como **implicaciones**. Una cláusula `(a ∨ b)` es verdadera salvo cuando ambos literales son falsos, lo que equivale a decir:

$$(a \lor b) \equiv (\lnot a \Rightarrow b) \land (\lnot b \Rightarrow a)$$

*Por qué:* si `a` es falso, para salvar la cláusula `b` está **obligado** a ser verdadero; y simétricamente. Construimos entonces un grafo dirigido con un nodo por cada literal (`xᵢ` y `¬xᵢ`) y, por cada cláusula, **dos** aristas de implicación.

Nota una **simetría** importante: por cada implicación `p ⇒ q` agregamos también su contrapositiva `¬q ⇒ ¬p`. El grafo de implicaciones nunca es arbitrario; siempre es "espejado". Esa simetría es la que hace correcta la solución.

### El criterio de satisfacibilidad

> [!IMPORTANT]
> `F` es satisfacible **si y solo si** no existe ninguna variable `xᵢ` tal que `xᵢ` y `¬xᵢ` estén en la **misma** SCC del grafo de implicaciones.
>
> *Por qué:* estar en la misma SCC significa que hay camino `xᵢ → ¬xᵢ` **y** `¬xᵢ → xᵢ`. Pero "camino de implicaciones" es "si eliges esto, te obligas a aquello". Si eliges `xᵢ = verdadero`, el camino `xᵢ → ¬xᵢ` te obliga a `xᵢ = falso`: absurdo. Si lo eliges falso, el otro camino te obliga a verdadero: absurdo también. No hay salida.

### Cómo construir una solución (usando el orden topológico)

Si no hay contradicción, ¿qué valor le damos a cada variable? Aquí usamos la propiedad regalo de Kosaraju (Parte 7): sus componentes salen en **orden topológico**. La regla:

> [!TIP]
> Para cada variable `xᵢ`:
> - Si `Componente[xᵢ] < Componente[¬xᵢ]` → elige `xᵢ = FALSO`.
> - Si `Componente[¬xᵢ] < Componente[xᵢ]` → elige `xᵢ = VERDADERO`.
>
> En palabras: **elige como verdadero el literal cuya componente aparece más tarde** en el orden topológico (más cerca del sumidero).

*Por qué la componente "más tarde":* en un orden topológico, no hay aristas que vayan hacia atrás. Elegir el literal del final garantiza que sus implicaciones apuntan solo a cosas ya decididas de forma consistente, y nunca te obligan a un absurdo.

### La demostración completa: ¿por qué la asignación nunca se contradice?

La regla anterior garantiza que **la elección de `xᵢ` no genera un absurdo por sí misma**. Pero falta lo importante: ¿podría la elección de `xᵢ` **forzar** un absurdo en *otra* variable `xⱼ`? Aquí es donde la **simetría** del grafo de implicaciones cierra el argumento.

Supón, buscando una contradicción, que:

- `Componente[xᵢ] < Componente[¬xᵢ]`, así que elegimos `xᵢ = falso` (tomamos `¬xᵢ`, la componente más tardía).
- `Componente[¬xⱼ] < Componente[xⱼ]`, así que elegimos `xⱼ = verdadero` (tomamos `xⱼ`).

El absurdo aparecería si `¬xᵢ ⇒ ¬xⱼ` (elegir `xᵢ` falso me obligaría a `xⱼ` falso, contradiciendo la elección `xⱼ` verdadero). Probemos que **eso no puede pasar**:

1. Por la **simetría** del grafo, si existe camino `¬xᵢ → ¬xⱼ`, entonces existe también el camino contrapositivo `xⱼ → xᵢ`.
2. Como usamos Kosaraju (componentes en orden topológico), un camino implica un `≤` entre componentes:
   - de `¬xᵢ → ¬xⱼ`: &nbsp; `Componente[¬xᵢ] ≤ Componente[¬xⱼ]`
   - de `xⱼ → xᵢ`: &nbsp; `Componente[xⱼ] ≤ Componente[xᵢ]`
3. Encadenando con nuestras dos suposiciones:

$$\text{Comp}[x_i] < \text{Comp}[\lnot x_i] \le \text{Comp}[\lnot x_j] < \text{Comp}[x_j] \le \text{Comp}[x_i]$$

Esto dice `Comp[xᵢ] < Comp[xᵢ]` — **¡absurdo!** Por lo tanto la implicación `¬xᵢ → ¬xⱼ` no puede existir, y la asignación nunca se contradice.

> [!IMPORTANT]
> La demostración se apoya en **dos** hechos que ya construimos: la **simetría** del grafo de implicaciones (paso 1) y el hecho de que **Kosaraju entrega las componentes en orden topológico** (paso 2). Sin cualquiera de los dos, el argumento se cae. Por eso para 2-SAT conviene Kosaraju.

### Verificación con el ejemplo

Para `F` de arriba, analizando cada variable por caminos en el grafo de implicaciones:

- **x₁:** existe camino `x₁ → ¬x₁` pero no de vuelta → elige `x₁ = falso`.
- **x₂:** existe camino `x₂ → ¬x₂` pero no de vuelta → elige `x₂ = falso`.
- **x₃:** existe camino `¬x₃ → x₃` pero no de vuelta → elige `x₃ = verdadero`.

Asignación: `x₁ = falso, x₂ = falso, x₃ = verdadero`. Comprobando `F`: cada cláusula tiene al menos un literal verdadero. ✓

### El truco de indexación

Para representar `xᵢ` y `¬xᵢ` como enteros, numera las variables `1..n` y usa `0..2n-1`:

- versión no negada de `i`: `2*(i-1)` (siempre **par**),
- versión negada de `i`: `2*(i-1)+1` (siempre **impar**),
- la **otra versión** de un nodo `v` es `v XOR 1` (par↔impar).

Así, negar un literal es un simple `^ 1`, y montar el grafo de implicaciones queda trivial.

### Resumen del método

1. Construir el grafo de implicaciones (dos aristas por cláusula).
2. Encontrar las SCCs (conviene **Kosaraju**, por el orden topológico gratis).
3. Si algún `xᵢ` y `¬xᵢ` comparten SCC → **no hay solución**.
4. Si no, asignar cada `xᵢ` según qué componente aparece más tarde.

---

## Cierre

Todo este documento gira alrededor de **una sola** estructura. Si entiendes estas preguntas, puedes reconstruir cualquier técnica sin memorizar código:

1. **¿Por qué un grafo no dirigido solo tiene aristas de árbol y back-edges?** Porque un vecino ya visitado siempre está "gris" (en la pila), y eso significa que es un ancestro.
2. **¿Qué mide el `lowlink`?** Qué tan arriba puede escapar el subárbol de `v` usando a lo sumo una back-edge, sin usar la arista al padre.
3. **¿Por qué el lowlink detecta puentes y puntos de articulación?** Porque un puente/articulación es justamente el lugar donde el subárbol **no logra** escapar por encima (`low[v] > pre[p]` para puentes; `low[f] ≥ pre[v]` para articulación).
4. **¿Por qué comprimir da árboles?** Contraer redundancia (no-puentes, biconexas) elimina los ciclos, dejando Bridge Tree / Block-cut Tree.
5. **¿Por qué Kosaraju funciona con dos DFS?** Porque el mayor tiempo de salida marca una componente fuente, y el grafo reverso confina cada DFS2 a una sola SCC.
6. **¿Por qué la condensación es un DAG?** Porque un ciclo entre componentes las fusionaría en una sola SCC.
7. **¿Por qué 2-SAT se resuelve con SCCs?** Porque las implicaciones son caminos: `xᵢ` y `¬xᵢ` en la misma SCC = contradicción; y el orden topológico de Kosaraju dicta una asignación consistente.

---

## Implementación

Todo el código está separado de la explicación. Si entendiste las partes anteriores, cada línea debería leerse sin comentarios adicionales. Las implementaciones usan listas de adyacencia y `pre[]`/`low[]`/`timer` como en la convención inicial.

<details>
<summary><strong>Puentes (bridges) con lowlink</strong></summary>

```cpp
const int MAXN = 100005;
vector<int> adj[MAXN];
int pre[MAXN], low[MAXN], timer = 0;
bool vis[MAXN];
vector<pair<int,int>> bridges;

void dfs(int v, int parent) {
    vis[v] = true;
    pre[v] = low[v] = timer++;
    bool skippedParent = false;              // maneja aristas múltiples
    for (int u : adj[v]) {
        if (u == parent && !skippedParent) { skippedParent = true; continue; }
        if (vis[u]) {
            low[v] = min(low[v], pre[u]);    // back-edge: una sola, usa pre[u]
        } else {
            dfs(u, v);                       // arista de árbol
            low[v] = min(low[v], low[u]);
            if (low[u] > pre[v])
                bridges.push_back({v, u});   // (v,u) es puente
        }
    }
}

// Uso: for (int i = 0; i < n; i++) if (!vis[i]) dfs(i, -1);
```

</details>

<details>
<summary><strong>Bridge Tree (componentes 2-arista-conexas)</strong></summary>

```cpp
// Requiere marcar los puentes por id de arista para soportar aristas múltiples.
vector<pair<int,int>> g[MAXN];   // g[v] = {vecino, id_arista}
bool isBridge[2 * MAXN];          // por id de arista
int comp[MAXN], nc = 0;

void labelComp(int v) {
    comp[v] = nc;
    for (auto [u, id] : g[v]) {
        if (comp[u] != -1 || isBridge[id]) continue;
        labelComp(u);
    }
}

vector<int> bridgeTree[MAXN];
void buildBridgeTree(int n) {
    fill(comp, comp + n, -1);
    for (int i = 0; i < n; i++)
        if (comp[i] == -1) { labelComp(i); nc++; }
    for (int v = 0; v < n; v++)
        for (auto [u, id] : g[v])
            if (isBridge[id] && comp[v] != comp[u])
                bridgeTree[comp[v]].push_back(comp[u]); // se agrega en ambos sentidos al recorrer todo
}
```

</details>

<details>
<summary><strong>Puntos de articulación</strong></summary>

```cpp
const int MAXN = 100005;
vector<int> adj[MAXN];
int pre[MAXN], low[MAXN], timer = 0;
bool vis[MAXN], isArt[MAXN];

void dfs(int v, int parent) {
    vis[v] = true;
    pre[v] = low[v] = timer++;
    int children = 0;
    for (int u : adj[v]) {
        if (u == parent) continue;
        if (vis[u]) {
            low[v] = min(low[v], pre[u]);
        } else {
            dfs(u, v);
            low[v] = min(low[v], low[u]);
            if (low[u] >= pre[v] && parent != -1)
                isArt[v] = true;             // criterio para no-raíz
            children++;
        }
    }
    if (parent == -1 && children > 1)
        isArt[v] = true;                     // caso especial de la raíz
}
```

</details>

<details>
<summary><strong>Componentes biconexas + Block-cut Tree</strong></summary>

```cpp
const int MAXN = 100005;
vector<int> adj[MAXN];
int pre[MAXN], low[MAXN], timer = 0;
bool vis[MAXN];
stack<pair<int,int>> st;                     // pila de aristas
vector<vector<pair<int,int>>> bcc;           // cada bcc = lista de aristas

void dfs(int v, int parent) {
    vis[v] = true;
    pre[v] = low[v] = timer++;
    for (int u : adj[v]) {
        if (u == parent) continue;
        if (!vis[u]) {
            st.push({v, u});
            dfs(u, v);
            low[v] = min(low[v], low[u]);
            if (low[u] >= pre[v]) {          // se cierra una componente biconexa
                vector<pair<int,int>> comp;
                pair<int,int> e;
                do { e = st.top(); st.pop(); comp.push_back(e); }
                while (e != make_pair(v, u));
                bcc.push_back(comp);
            }
        } else if (pre[u] < pre[v]) {        // back-edge (evita empujar dos veces)
            st.push({v, u});
            low[v] = min(low[v], pre[u]);
        }
    }
}
// Al terminar, si queda algo en la pila (componente de la raíz), vaciarla.
```

</details>

<details>
<summary><strong>Componentes fuertemente conexas (Kosaraju) + condensación</strong></summary>

```cpp
const int MAXN = 100005;
vector<int> adj[MAXN], radj[MAXN];           // original y reverso
bool vis[MAXN];
int comp[MAXN];
vector<int> order;                            // orden de salida de DFS1

void dfs1(int v) {
    vis[v] = true;
    for (int u : adj[v]) if (!vis[u]) dfs1(u);
    order.push_back(v);
}

void dfs2(int v, int c) {
    comp[v] = c;
    for (int u : radj[v]) if (comp[u] == -1) dfs2(u, c);
}

int kosaraju(int n) {
    for (int i = 0; i < n; i++) if (!vis[i]) dfs1(i);
    fill(comp, comp + n, -1);
    int c = 0;
    for (int i = n - 1; i >= 0; i--)          // mayor salida primero
        if (comp[order[i]] == -1) dfs2(order[i], c++);
    return c;                                  // número de SCCs; comp[] = orden topológico
}
```

</details>

<details>
<summary><strong>2-SAT (sobre Kosaraju)</strong></summary>

```cpp
// Nodo de xi (verdadero) = 2*i ; ¬xi = 2*i+1 ; otra versión = v ^ 1
struct TwoSAT {
    int n;                                    // número de variables (0..n-1)
    vector<vector<int>> adj, radj;
    vector<int> comp, order;
    vector<bool> vis, value;

    TwoSAT(int n) : n(n), adj(2*n), radj(2*n), comp(2*n, -1),
                    vis(2*n, false), value(n) {}

    void addImplication(int a, int b) { adj[a].push_back(b); radj[b].push_back(a); }

    // (x_u == tu) OR (x_v == tv)
    void addClause(int u, bool tu, int v, bool tv) {
        int U = 2*u + (tu ? 0 : 1);
        int V = 2*v + (tv ? 0 : 1);
        addImplication(U ^ 1, V);             // ¬U -> V
        addImplication(V ^ 1, U);             // ¬V -> U
    }

    void dfs1(int v) { vis[v] = true; for (int u : adj[v]) if (!vis[u]) dfs1(u); order.push_back(v); }
    void dfs2(int v, int c) { comp[v] = c; for (int u : radj[v]) if (comp[u] == -1) dfs2(u, c); }

    bool solve() {
        for (int i = 0; i < 2*n; i++) if (!vis[i]) dfs1(i);
        int c = 0;
        for (int i = 2*n - 1; i >= 0; i--)
            if (comp[order[i]] == -1) dfs2(order[i], c++);
        for (int i = 0; i < n; i++) {
            if (comp[2*i] == comp[2*i + 1]) return false;   // xi y ¬xi juntos: absurdo
            value[i] = comp[2*i] > comp[2*i + 1];           // el literal más tardío = verdadero
        }
        return true;
    }
};
```

</details>

---

## Problemas para practicar

### DFS y DFS Tree

| Problema | Plataforma |
|----------|-----------|
| Connect the Graph | Varios |
| Seating Pairs | Varios |
| Pairs of Pairs | Varios |

### Puentes y Bridge Tree

| Problema | Plataforma |
|----------|-----------|
| Necessary Roads | Varios |
| Two-Edge-Connected Components | Varios |
| Unique Path | Varios |
| DESVRUA | Varios |
| One-Way Streets | Codeforces |

### Puntos de articulación, Componentes biconexas y Block-cut Tree

| Problema | Plataforma |
|----------|-----------|
| SUBMERGE | SPOJ |
| Critical Structures | Varios |
| Blockade | Varios |

### Componentes fuertemente conexas

| Problema | Plataforma |
|----------|-----------|
| Planets and Kingdoms | CSES |
| True Friends | Varios |

### Grafo de condensación

| Problema | Plataforma |
|----------|-----------|
| Ralph and Mushrooms | Codeforces |
| FPLAN | Varios |
| Unstable String Sort | Varios |

### 2-SAT

| Problema | Plataforma |
|----------|-----------|
| CARDAPIO | Varios |
| Giant Pizza | CSES |
| Illumination | Codeforces |
| Recording Episodes | Varios |
