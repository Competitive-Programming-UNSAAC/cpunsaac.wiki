# Union Find (Disjoint Set Union)

---

## Antes de empezar

Este documento presenta la estructura de datos *Union Find* desde su motivación conceptual hasta cada una de sus optimizaciones, priorizando el *porqué* sobre el *cómo*. Cada decisión de diseño responde a una necesidad concreta; una vez que comprendas esa necesidad, podrás reconstruir la estructura desde cero sin depender de memorizar código.

Al finalizar la lectura serás capaz de:

- Identificar la clase de problemas que Union Find resuelve y por qué surge.
- Implementar la versión clásica basada en árboles (*Quick Union*).
- Explicar por qué esa versión puede degradarse hasta volverse ineficiente.
- Aplicar *Union by Rank* para acotar la altura de los árboles.
- Combinarla con *Path Compression* para alcanzar un costo prácticamente constante.
- Resolver las consultas derivadas más frecuentes: conectividad, número de componentes y tamaño de un componente.
- Decidir qué variante emplear en cada situación, a partir de comprender qué las distingue en el nivel fundamental.

> [!NOTE]
> **Convención de nombres usada en todo el documento.** Los arreglos se llaman `parent` y `rank`; los nodos que recibe cada operación son `u` y `v`; sus raíces son `rootU` y `rootV`. La operación de unión se llama `join` (no `union`, que es palabra reservada en C++).

---

## Parte 1: Union Find clásico

### El problema y la idea

Supongamos que trabajamos con un conjunto de elementos —personas, ciudades, cuentas de usuario, celdas de un tablero— y debemos responder repetidamente a dos operaciones:

1. **Unir dos elementos en un mismo grupo** (operación `join`).
2. **Determinar si dos elementos pertenecen al mismo grupo** (operación `find`, o `connected`).

Aunque el enunciado parezca elemental, este patrón aparece de forma recurrente: verificar la conectividad de una red, detectar si al agregar una arista se forma un ciclo (algoritmo de Kruskal), agrupar componentes conexas de una imagen o resolver relaciones de equivalencia entre variables.

Una primera solución consiste en asignar a cada elemento una **etiqueta de grupo**. Consultar si dos elementos comparten grupo se reduce entonces a comparar etiquetas, en tiempo $O(1)$. Sin embargo, **unir dos grupos obliga a recorrer todos los elementos de uno de ellos y reescribir su etiqueta**, con un costo de $O(n)$ por unión. Ante muchas operaciones de unión, el rendimiento se degrada rápidamente.

La pregunta central es, por tanto: **¿existe una representación de los grupos en la que tanto unir como consultar resulten económicos, sin necesidad de reetiquetar el grupo completo en cada unión?**

La respuesta reside en un cambio de perspectiva. En lugar de que cada elemento almacene el *nombre* de su grupo, hagamos que almacene únicamente una referencia a **su elemento "padre"**, otro miembro del mismo grupo. Si seguimos la cadena de padres hacia arriba, siempre alcanzamos un elemento distinguido que es su propio padre: la **raíz**. Esa raíz constituye la identidad del grupo.

Con esta representación:

- Dos elementos pertenecen al mismo grupo **si y solo si alcanzan la misma raíz**.
- Para unir dos grupos no se reetiqueta a nadie: basta con hacer que **una raíz apunte a la otra**. Una única modificación.

Esta es la esencia de Union Find: **representar cada grupo como un árbol identificado por su raíz** y operar exclusivamente sobre las raíces.

---

### La representación: el arreglo `parent`

Toda la estructura se sostiene sobre un único arreglo:

- `parent[u]` es el padre de `u`.
- Si `parent[u] == u`, entonces `u` es una **raíz** y representa a su grupo.

En el estado inicial, cada elemento constituye un grupo unitario; en consecuencia, **cada elemento es su propia raíz**.

```
Índice:   0    1    2    3    4    5    6    7
parent:  [0,   1,   2,   3,   4,   5,   6,   7]
          ↑ cada elemento se apunta a sí mismo → 8 grupos independientes
```

Interpretado como bosque (ocho árboles de un solo nodo):

```
 (0)  (1)  (2)  (3)  (4)  (5)  (6)  (7)
```

> [!NOTE]
> El arreglo `parent` **constituye la estructura completa**. No hay listas auxiliares ni nombres de grupo: toda la información sobre qué elementos están relacionados queda codificada en la dirección a la que apunta cada elemento.

---

### `find`: ascender hasta la raíz

Para determinar a qué grupo pertenece `u`, seguimos la cadena de padres hasta alcanzar un elemento que sea su propio padre:

```
find(u):
    mientras parent[u] != u:
        u = parent[u]
    devolver u
```

La raíz cumple el papel de "etiqueta" del grupo, con la diferencia de que se calcula en el momento de la consulta en lugar de almacenarse explícitamente.

---

### `join`: enlazar una raíz a la otra

Para unir los grupos de `u` y `v`:

1. Calcular la raíz de cada uno: `rootU` y `rootV`.
2. Si coinciden, los elementos ya pertenecen al mismo grupo y no se realiza ninguna acción.
3. Si difieren, hacer que **una raíz apunte a la otra**.

```
join(u, v):
    rootU = find(u)
    rootV = find(v)
    si rootU == rootV: devolver        # ya pertenecen al mismo grupo
    parent[rootU] = rootV              # el árbol de rootU queda enlazado bajo rootV
```

Esa única asignación `parent[rootU] = rootV` fusiona dos grupos completos en tiempo $O(1)$ —una vez conocidas las raíces—, lo que elimina precisamente el costo de reetiquetar que penalizaba la solución inicial.

---

### Ejemplo paso a paso

Partimos de ocho elementos aislados y aplicamos una secuencia de uniones.

**`join(0, 1)`** → `parent[0] = 1`

```
parent: [1, 1, 2, 3, 4, 5, 6, 7]

  (1)        (2) (3) (4) (5) (6) (7)
   |
  (0)
```

**`join(2, 3)`** → `parent[2] = 3`

```
parent: [1, 1, 3, 3, 4, 5, 6, 7]

  (1)   (3)      (4) (5) (6) (7)
   |     |
  (0)   (2)
```

**`join(1, 3)`** → `rootU = find(1) = 1`, `rootV = find(3) = 3` → `parent[1] = 3`

```
parent: [1, 3, 3, 3, 4, 5, 6, 7]

      (3)          (4) (5) (6) (7)
     /   \
   (1)   (2)
    |
   (0)
```

Ahora `find(0)` asciende `0 → 1 → 3` y devuelve `3`; `find(2)` asciende `2 → 3` y también devuelve `3`. Al coincidir las raíces, concluimos que **0 y 2 están conectados**, aun cuando nunca los unimos de forma directa. La pertenencia al grupo emerge de la estructura.

```mermaid
graph TD
    N0["0"] -->|padre| N1["1"]
    N1 -->|padre| R3["3 · raíz"]
    N2["2"] -->|padre| R3

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class R3 root;
```

Cada arista representa la relación `parent[hijo] = padre` y apunta **hacia la raíz**, siguiendo el sentido en que opera `find`.

---

### La limitación del Union Find clásico: los árboles se alargan

Nada en el procedimiento impide construir un grupo con forma de **cadena larga y estrecha**. En el orden de uniones más desfavorable, el resultado degenera en:

```
parent: [0, 0, 1, 2, 3, ...]
```

```mermaid
graph TD
    N4["4"] -->|padre| N3["3"]
    N3 -->|padre| N2["2"]
    N2 -->|padre| N1["1"]
    N1 -->|padre| R0["0 · raíz"]

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class R0 root;
```

Esta estructura es, en esencia, una **lista enlazada con apariencia de árbol**. En este escenario, `find(4)` debe recorrer cuatro niveles y, en el caso general, una operación `find` puede costar $O(n)$: exactamente la ineficiencia que buscábamos evitar.

> [!IMPORTANT]
> El Union Find clásico es correcto, pero su rendimiento depende de **la forma del árbol**. Si el árbol degenera en una cadena, `find` alcanza un costo de $O(n)$. Las optimizaciones que siguen atacan precisamente este punto: **mantener los árboles de baja altura**.

---

### Complejidad (versión clásica, sin optimizar)

| Operación | Peor caso |
|---|---|
| `find`  | $O(n)$ |
| `join`  | $O(n)$ (dominado por los `find`) |

---

## Parte 2: Union by Rank

### Motivación

La deficiencia del enfoque clásico radica en que la elección de qué raíz enlazar bajo cuál se realiza de forma arbitraria: enlazábamos siempre `rootU` bajo `rootV` sin considerar sus tamaños. Si `rootU` encabeza un árbol alto y `rootV` uno pequeño, la operación incrementa innecesariamente la altura resultante.

*Union by Rank* introduce un criterio para esa decisión:

> Al unir dos árboles, **enlazar el de menor altura bajo el de mayor altura**.

El fundamento es directo: enlazar el árbol más bajo bajo el más alto **no incrementa la altura** del resultado. La altura solo aumenta cuando se unen dos árboles de igual altura, y en ese caso crece únicamente en una unidad.

---

### El concepto de *rank*

El **rank** de una raíz es una cota superior de la altura de su árbol. No requerimos la altura exacta; es suficiente una estimación que pueda actualizarse con facilidad.

- Cada elemento comienza con `rank = 0` (un árbol de un solo nodo tiene altura 0).
- Al unir dos raíces:
  - Si sus rangos **difieren**, la de menor rango se enlaza bajo la de mayor rango, y el rango del ganador **no cambia**.
  - Si sus rangos **coinciden**, una se enlaza bajo la otra y el rango del ganador **aumenta en 1**, pues la altura efectivamente creció.

```
parent: arreglo de padres (como antes)
rank:   arreglo con la altura estimada de cada raíz
```

> [!NOTE]
> El valor de `rank` solo es significativo para las raíces. Cuando un nodo deja de ser raíz, su `rank` queda obsoleto y se ignora.

---

### `join` con rank

```
join(u, v):
    rootU = find(u)
    rootV = find(v)
    si rootU == rootV: devolver

    si rank[rootU] < rank[rootV]:
        parent[rootU] = rootV               # el más bajo se enlaza bajo el más alto
    sino si rank[rootU] > rank[rootV]:
        parent[rootV] = rootU
    sino:                                   # rangos iguales
        parent[rootV] = rootU
        rank[rootU] = rank[rootU] + 1        # la altura aumentó en 1
```

---

### Por qué este criterio acota la altura

Este es el punto central del análisis. Examinemos los dos casos posibles.

**Caso 1: rangos distintos (enlazar el bajo bajo el alto).**

```
        alto (rank 2)              alto (rank 2)   ← la altura NO cambia
       /    \          +  bajo   =    /    \
     ...    ...        (rank 1)     ...    ...
                                            \
                                            bajo
```

El árbol más bajo se incorpora dentro de la altura que el árbol más alto ya poseía, de modo que la altura total no aumenta.

**Caso 2: rangos iguales (único caso en que la altura crece).**

```
   (rank 1)     (rank 1)            (rank 2)   ← la altura aumenta en 1
      |            |         =        /  \
     ...          ...              (r1)  ...
                                     |
                                    ...
```

Solo en este caso la altura se incrementa, y lo hace en una sola unidad.

De aquí se desprende la propiedad clave: **para que un árbol alcance rango $k$ debe contener al menos $2^k$ elementos.** La demostración procede por inducción: un árbol de rango $k$ solo se forma al unir dos árboles de rango $k-1$, cada uno con al menos $2^{k-1}$ nodos; en conjunto suman al menos $2^k$.

Si un árbol de rango $k$ contiene al menos $2^k$ nodos y el total de nodos es $n$, entonces:

$$2^k \leq n \implies k \leq \log_2 n$$

En consecuencia, **el rango —y por tanto la altura— nunca supera $\log_2 n$**, lo que reduce el costo de cada `find` de $O(n)$ a $O(\log n)$.

> [!IMPORTANT]
> **Idea fundamental de Union by Rank.** La altura solo crece al unir dos árboles del mismo rango, operación que exige duplicar la cantidad de nodos. Dado que $n$ nodos no pueden duplicarse más de $\log_2 n$ veces, la altura queda acotada logarítmicamente.

---

### Ejemplo: el mismo peor caso, ahora controlado

Retomemos la secuencia que degeneraba en una cadena, aplicando ahora Union by Rank.

**`join(1, 0)`** → ambos con rango 0 → empate → enlazamos e incrementamos el rango.
Tomamos `parent[0] = 1` y `rank[1] = 1`.

```
parent: [1, 1, 2, 3, ...]      rank: [0, 1, 0, 0, ...]

  (1) rank 1
   |
  (0)
```

**`join(2, 1)`** → `rank[rootU=2] = 0` y `rank[rootV=1] = 1` → difieren → el más bajo (`2`) se enlaza bajo el más alto (`1`). El rango de `1` **no cambia**.

```
parent: [1, 1, 1, 3, ...]      rank: [0, 1, 0, 0, ...]

     (1) rank 1
    /   \
  (0)   (2)
```

**`join(3, 1)`** → `rank[3] = 0`, menor que `rank[1] = 1` → `3` se enlaza bajo `1`.

```
parent: [1, 1, 1, 1, ...]      rank: [0, 1, 0, 0, ...]

      (1) rank 1
    /  |  \
  (0) (2) (3)
```

En contraste con la Parte 1, donde obteníamos una cadena de altura 4, ahora disponemos de un árbol **plano de altura 1**, en el que toda operación `find` cuesta un solo paso. La siguiente comparación ilustra ambos resultados sobre el mismo conjunto de nodos:

```mermaid
graph TD
    subgraph "Clásico · peor caso (altura 4)"
        C0["0"] --> C1["1"] --> C2["2"] --> C3["3"] --> CR["4 · raíz"]
    end

    subgraph "Union by Rank · aplanado (altura 1)"
        A0["0"] --> RR["4 · raíz"]
        A1["1"] --> RR
        A2["2"] --> RR
        A3["3"] --> RR
    end

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class CR,RR root;
```

---

### Complejidad (Union by Rank)

| Operación | Peor caso |
|---|---|
| `find`  | $O(\log n)$ |
| `join`  | $O(\log n)$ |

---

## Parte 3: Path Compression (complemento natural del rank)

### La idea

Union by Rank previene la formación de árboles altos. *Path Compression* persigue el mismo objetivo por la vía opuesta: **una vez pagado el costo de ascender hasta la raíz durante un `find`, aprovechar ese recorrido para acortar el camino** en las consultas futuras.

La intuición es la siguiente: cada vez que ejecutamos `find(u)` y recorremos `u → ... → raíz`, todos los nodos intermedios podrían pasar a apuntar **directamente a la raíz**. No hay razón para volver a recorrer la cadena completa en la próxima consulta.

```
Antes de find(0):        Después de find(0):

  (3)                       (3)
   |                       / | \
  (1)          ==>       (1)(0)(2)   ← todos apuntan directamente a la raíz
   |
  (0)  ← find asciende por aquí
```

---

### `find` con Path Compression

La formulación recursiva es la más clara: al retornar de la recursión, cada `parent` se reescribe para que apunte a la raíz.

```
find(u):
    si parent[u] != u:
        parent[u] = find(parent[u])     # reapunta u directamente a la raíz
    devolver parent[u]
```

Todo nodo visitado durante el `find` queda enlazado directamente a la raíz. El primer `find` sobre un camino largo resulta costoso, pero **aplana el árbol**, de modo que las consultas posteriores sobre esos mismos nodos son prácticamente inmediatas.

> [!TIP]
> Path Compression hace que la estructura **se optimice con el uso**: cuantas más consultas se realizan, más planos se vuelven los árboles.

> [!NOTE]
> **Es un cambio de una sola línea.** Partiendo de un `find` recursivo sin compresión (`return find(parent[u])`), activar la compresión consiste únicamente en asignar el resultado antes de devolverlo (`return parent[u] = find(parent[u])`). Por eso, en muchos códigos de referencia la versión con compresión aparece como una línea alternativa comentada junto a la versión sin comprimir.

---

### Ejemplo

Partimos de una cadena y ejecutamos `find(0)`. Una sola operación colapsa una cadena de altura 3 en un árbol de altura 1:

```mermaid
graph TD
    subgraph "Antes de find(0)"
        B0["0"] --> B1["1"] --> B2["2"] --> B3["3 · raíz"]
    end

    subgraph "Después de find(0): comprimido"
        F0["0"] --> RR["3 · raíz"]
        F1["1"] --> RR
        F2["2"] --> RR
    end

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class B3,RR root;
```

---

### Rank y Path Compression: costo casi constante

Al combinar **Union by Rank** con **Path Compression**, el costo amortizado de cada operación se reduce a $O(\alpha(n))$, donde $\alpha$ es la **función inversa de Ackermann**.

Esta función crece con tal lentitud que, para cualquier valor de $n$ representable en la práctica ($n < 2^{65536}$), se cumple $\alpha(n) \leq 4$. A efectos prácticos, el costo es **constante**.

> [!IMPORTANT]
> **Por qué ambas optimizaciones se emplean juntas.** El rango decide *correctamente* qué árbol enlazar bajo cuál, evitando generar altura. La compresión *elimina* la altura existente en cada consulta. Una previene, la otra corrige. Ninguna alcanza por sí sola el costo $O(\alpha(n))$; es la interacción de ambas la que lo produce.

> [!NOTE]
> **Precisión sobre el rank.** Con Path Compression los árboles se aplanan, por lo que el `rank` deja de reflejar la altura real y pasa a ser únicamente una cota superior. Esto no supone ningún problema: para decidir qué raíz enlazar bajo cuál, una cota superior es suficiente. Por ello **no** recalculamos el rango al comprimir; hacerlo sería costoso e innecesario.

---

## Parte 4: Union by Size (alternativa a Rank)

### La variante

En lugar de rastrear una altura estimada (`rank`), podemos rastrear el **número de elementos** de cada árbol (`size`) y enlazar siempre **el árbol menor bajo el mayor**.

```
join(u, v):
    rootU = find(u); rootV = find(v)
    si rootU == rootV: devolver
    si size[rootU] < size[rootV]:
        intercambiar(rootU, rootV)
    parent[rootV] = rootU               # el menor (rootV) se enlaza bajo el mayor (rootU)
    size[rootU] += size[rootV]
```

Esta variante ofrece las **mismas garantías** que Union by Rank —$O(\log n)$ por sí sola y $O(\alpha(n))$ combinada con compresión— y aporta una ventaja adicional: el `size` de cada raíz indica de forma inmediata **cuántos elementos contiene su componente**, dato de gran utilidad en numerosos problemas.

| Aspecto | Union by Rank | Union by Size |
|---|---|---|
| Información almacenada | Altura estimada | Cantidad de nodos |
| Regla de enlace | El bajo bajo el alto | El menor bajo el mayor |
| Garantía de altura | $O(\log n)$ | $O(\log n)$ |
| Ventaja adicional | — | Tamaño del componente disponible |

> [!TIP]
> Si el problema requiere conocer el tamaño de los grupos —situación muy frecuente—, conviene emplear **Union by Size**. En caso contrario, ambas variantes son equivalentes en rendimiento.

---

## Parte 5: Operaciones derivadas (lo que se obtiene casi gratis)

Una vez implementados `find` y `join`, varias consultas de uso frecuente se resuelven de forma casi inmediata. En la práctica, estas consultas —no las operaciones básicas— suelen ser lo que un problema realmente pide.

Retomamos el árbol construido en la Parte 1 para ilustrarlas. Los cinco componentes actuales son `{0, 1, 2, 3}`, `{4}`, `{5}`, `{6}` y `{7}`:

```mermaid
graph TD
    N0["0"] -->|padre| N1["1"]
    N1 -->|padre| R3["3 · raíz"]
    N2["2"] -->|padre| R3
    N4["4 · raíz"]
    N5["5 · raíz"]
    N6["6 · raíz"]
    N7["7 · raíz"]

    classDef root fill:#2d6a4f,stroke:#1b4332,stroke-width:2px,color:#fff;
    class R3,N4,N5,N6,N7 root;
```

---

### ¿Están conectados? (`connected` / `sameComponent`)

Dos elementos pertenecen al mismo grupo si y solo si alcanzan la misma raíz. La consulta se reduce, por tanto, a comparar sus raíces:

```
connected(u, v):
    devolver find(u) == find(v)
```

- `connected(0, 2)` → `find(0) = 3`, `find(2) = 3` → **true**.
- `connected(0, 5)` → `find(0) = 3`, `find(5) = 5` → **false**.

> [!NOTE]
> **Por qué basta comparar raíces.** La raíz es la identidad del grupo (Parte 1); no se almacena en ningún otro lugar. Si dos elementos comparten raíz, están en el mismo árbol y, por definición, en el mismo grupo. Esta consulta cuesta lo mismo que un `find`.

---

### ¿Cuántos componentes hay?

Existen dos estrategias, según lo que se necesite:

**1. Contador incremental (el más eficiente).** Se inicia el contador en $n$ (cada elemento es su propio grupo) y **cada unión efectiva** —aquella que realmente fusiona dos árboles distintos— lo decrementa en 1. Las uniones sobre elementos ya conectados no lo modifican.

```
join(u, v):
    rootU = find(u); rootV = find(v)
    si rootU == rootV: devolver     # unión NO efectiva: el contador no cambia
    ... enlazar ...
    components -= 1                 # unión efectiva: un componente menos
```

**2. Recuento por escaneo.** Contar cuántos elementos son su propia raíz. Cada raíz representa exactamente un componente.

```
countComponents(n):
    total = 0
    para i en [0, n):
        si parent[i] == i: total += 1
    devolver total
```

> [!IMPORTANT]
> **Por qué el contador incremental funciona.** Comenzamos con $n$ grupos. Fusionar dos grupos distintos reduce el total en exactamente 1; intentar unir dos elementos ya conectados no cambia nada. Por eso la condición `rootU == rootV` distingue una unión *efectiva* de una que no lo es —y es también el criterio que, en el algoritmo de Kruskal, indica que una arista formaría un ciclo.

Para nuestro ejemplo, ambos métodos devuelven **5**.

---

### ¿Qué tamaño tiene el componente?

**Con Union by Size** (Parte 4), la respuesta es directa y de costo casi constante: el `size` de la raíz ya lo mantiene actualizado.

```
componentSize(u):
    devolver size[find(u)]
```

**Sin mantener `size`**, aún es posible obtenerlo mediante un escaneo en $O(n)$: contar cuántos elementos comparten la raíz de `u`. Esta es la estrategia de la función `getNumberNodes` del código de referencia, que además lista la raíz y el tamaño de cada componente.

```
componentSizeScan(u, n):
    r = find(u); total = 0
    para i en [0, n):
        si find(i) == r: total += 1
    devolver total
```

- `componentSize(0)` → raíz `3`, elementos con raíz `3`: `{0,1,2,3}` → **4**.

> [!TIP]
> Si vas a consultar tamaños con frecuencia, mantén `size` con Union by Size ($O(\alpha(n))$ por consulta). Si solo necesitas los tamaños una vez al final, el escaneo en $O(n)$ es suficiente y ahorra el arreglo adicional.

---

## Cierre

Union Find puede parecer un artificio cuando se presenta como una estructura que "une y consulta en tiempo casi constante". Sin embargo, cada componente responde a una razón precisa:

1. **¿Por qué representar los grupos con árboles sobre un arreglo `parent`?** Porque la unión se reduce a una única modificación —una raíz apunta a otra— en lugar de reetiquetar el grupo completo.
2. **¿Por qué la raíz identifica al grupo?** Porque dos elementos están conectados si y solo si alcanzan la misma raíz: la relación emerge de la estructura en lugar de almacenarse explícitamente.
3. **¿Por qué la versión clásica puede ser ineficiente?** Porque nada impide que el árbol degenere en una cadena de altura $O(n)$.
4. **¿Por qué Union by Rank resuelve ese problema?** Porque la altura solo crece al unir árboles del mismo rango, lo que exige duplicar los nodos —operación que no puede repetirse más de $\log_2 n$ veces.
5. **¿Por qué añadir Path Compression?** Porque aplana el camino ya recorrido, de modo que las consultas futuras resultan casi gratuitas. Combinada con el rango, el costo amortizado desciende a $O(\alpha(n))$.

Comprender estas cinco cuestiones permite reconstruir cualquier variante sin recurrir al código.

---

## Implementación

El código se presenta a continuación, separado de la explicación. Si las secciones anteriores quedaron claras, cada línea debería resultar legible sin comentarios adicionales.

<details>
<summary><strong>Union Find clásico (sin optimizar)</strong></summary>

```cpp
const int MAXN = 100005;

int parent[MAXN];

void init(int n) {
    for (int i = 0; i < n; i++)
        parent[i] = i;                  // cada elemento es su propia raíz
}

int find(int u) {
    while (parent[u] != u)
        u = parent[u];
    return u;
}

void join(int u, int v) {
    int rootU = find(u), rootV = find(v);
    if (rootU == rootV) return;
    parent[rootU] = rootV;              // enlaza una raíz bajo la otra
}

bool connected(int u, int v) {
    return find(u) == find(v);
}
```

</details>

<details>
<summary><strong>Union by Rank</strong></summary>

```cpp
const int MAXN = 100005;

int parent[MAXN];
int rank[MAXN];

void init(int n) {
    for (int i = 0; i < n; i++) {
        parent[i] = i;
        rank[i] = 0;
    }
}

int find(int u) {
    while (parent[u] != u)
        u = parent[u];
    return u;
}

void join(int u, int v) {
    int rootU = find(u), rootV = find(v);
    if (rootU == rootV) return;

    if (rank[rootU] < rank[rootV]) {
        parent[rootU] = rootV;          // el más bajo se enlaza bajo el más alto
    } else if (rank[rootU] > rank[rootV]) {
        parent[rootV] = rootU;
    } else {
        parent[rootV] = rootU;          // empate: enlaza e incrementa el rango
        rank[rootU]++;
    }
}
```

</details>

<details>
<summary><strong>Union by Rank + Path Compression (versión estándar en programación competitiva)</strong></summary>

```cpp
const int MAXN = 100005;

int parent[MAXN];
int rank[MAXN];

void init(int n) {
    for (int i = 0; i < n; i++) {
        parent[i] = i;
        rank[i] = 0;
    }
}

int find(int u) {
    if (parent[u] != u)
        parent[u] = find(parent[u]);    // path compression: reapunta a la raíz
    return parent[u];
}

void join(int u, int v) {
    int rootU = find(u), rootV = find(v);
    if (rootU == rootV) return;

    if (rank[rootU] < rank[rootV]) parent[rootU] = rootV;
    else if (rank[rootU] > rank[rootV]) parent[rootV] = rootU;
    else { parent[rootV] = rootU; rank[rootU]++; }
}
```

</details>

<details>
<summary><strong>Union by Size + Path Compression (tamaño del componente disponible)</strong></summary>

```cpp
const int MAXN = 100005;

int parent[MAXN];
int size[MAXN];

void init(int n) {
    for (int i = 0; i < n; i++) {
        parent[i] = i;
        size[i] = 1;                    // cada componente comienza con un elemento
    }
}

int find(int u) {
    if (parent[u] != u)
        parent[u] = find(parent[u]);
    return parent[u];
}

void join(int u, int v) {
    int rootU = find(u), rootV = find(v);
    if (rootU == rootV) return;
    if (size[rootU] < size[rootV]) swap(rootU, rootV);  // rootU será el mayor
    parent[rootV] = rootU;
    size[rootU] += size[rootV];
}

int componentSize(int u) {
    return size[find(u)];               // tamaño del componente de u
}
```

</details>

<details>
<summary><strong>Operaciones derivadas (conectividad, número y tamaño de componentes)</strong></summary>

```cpp
// Reutilizan find/join de las variantes anteriores.
// (En el archivo de referencia estas rutinas usan los nombres padre / rango.)

bool connected(int u, int v) {
    return find(u) == find(v);          // misma raíz ⇒ mismo componente
}

// --- Número de componentes ---

// Opción A (recomendada): contador incremental.
// Inicializar 'components = n' en init() y decrementar dentro de join()
// únicamente cuando la unión es EFECTIVA:
//     if (rootU == rootV) return;   // no efectiva: no cambia nada
//     ... enlazar ...
//     components--;                 // efectiva: un componente menos

// Opción B: recuento por escaneo, O(n).
int countComponents(int n) {
    int total = 0;
    for (int i = 0; i < n; i++)
        if (parent[i] == i) total++;    // cada raíz representa un componente
    return total;
}

// --- Tamaño de un componente ---

// Con Union by Size: O(alpha(n)) por consulta.
int componentSize(int u) {
    return size[find(u)];
}

// Sin size[]: escaneo O(n) — equivalente a getNumberNodes del archivo de referencia,
// que además lista la raíz y el tamaño de cada componente.
int componentSizeScan(int u, int n) {
    int r = find(u), total = 0;
    for (int i = 0; i < n; i++)
        if (find(i) == r) total++;
    return total;
}
```

</details>

> [!NOTE]
> **Sobre el nombre `rank` en C++.** `rank` no es palabra reservada, pero con `using namespace std;` puede colisionar con `std::rank` (de `<type_traits>`). Si el compilador se queja, renombra el arreglo a `rnk` o `rango` —como hace el archivo de referencia— sin ningún otro cambio.

---

## Problemas para practicar

### Union Find básico (conectividad)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Building Roads](https://cses.fi/problemset/task/1666) | CSES | Fácil |
| [Road Construction](https://cses.fi/problemset/task/1676) | CSES | Media |
| [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | LeetCode | Fácil |
| [Number of Connected Components](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | LeetCode | Media |

### Union by Rank / Size y conteo de componentes

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [D. Roads not only in Berland](https://codeforces.com/contest/25/problem/D) | Codeforces | Media |
| [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | LeetCode | Media |
| [Accounts Merge](https://leetcode.com/problems/accounts-merge/) | LeetCode | Media |
| [C. Kefa and Park](https://codeforces.com/contest/580/problem/C) | Codeforces | Media |

### Aplicaciones clásicas (MST, detección de ciclos, DSU avanzado)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Road Reparation (Kruskal)](https://cses.fi/problemset/task/1675) | CSES | Media |
| [Almost Union-Find](https://codeforces.com/gym/101635) | Codeforces | Media |
| [D. Zip-line (DSU sobre aristas)](https://codeforces.com/contest/650/problem/D) | Codeforces | Difícil |
| [Flight Routes Check](https://cses.fi/problemset/task/1682) | CSES | Difícil |
