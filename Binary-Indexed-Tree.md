# Binary Indexed Tree (Fenwick Tree)

---

## Antes de empezar

Este documento no es un manual de referencia. Es una conversación contigo.

Voy a explicarte el Fenwick Tree como si estuviéramos sentados frente a una pizarra, y cada vez que aparezca algo nuevo, te voy a decir *por qué* existe antes de mostrarte *cómo* funciona. No voy a lanzarte fórmulas y esperar que las aceptes. Cada fórmula que aparezca va a ser algo que vos mismo podrías haber descubierto si te hacías las preguntas correctas.

Al final de este documento vas a poder:
- Usar un Fenwick Tree sin depender de copiar código
- Actualizar un solo elemento y consultar sumas de rangos
- Actualizar rangos completos y consultar sumas de rangos
- **Reconstruir el código desde cero**, porque vas a entender qué significa cada parte

---

## Parte 1: El Fenwick Tree clásico

### El problema que queremos resolver

Tenés un arreglo de números. Querés hacer dos cosas rápido:

1. Sumar todos los elementos entre dos posiciones (consulta de rango)
2. Cambiar el valor de un elemento (actualización puntual)

Con un arreglo normal, la consulta es lenta: tenés que recorrer todo el rango sumando uno por uno. Con un arreglo de sumas acumuladas, la consulta es instantánea pero la actualización es lenta: si cambio un elemento, tengo que recalcular todas las sumas que lo incluyen.

**El Fenwick Tree es el punto medio.** Hace ambas cosas en tiempo logarítmico. No es el más rápido para consultas ni el más rápido para actualizaciones, pero es rápido para *ambas* al mismo tiempo.

---

### La idea central: bloques de tamaño inteligente

Imaginate que en vez de guardar cada elemento por separado, o toda la suma acumulada, guardas **sumas parciales**. Cada posición guarda la suma de un "bloque" de elementos.

La pregunta es: ¿de qué tamaño hago cada bloque?

Si todos los bloques fueran del mismo tamaño, no ganaríamos mucho. El truco del Fenwick es que **el tamaño de cada bloque depende de la posición**, y esa dependencia tiene una lógica binaria hermosa.

---

### ¿Qué tamaño tiene cada bloque?

Acá viene la regla:

> El bloque en la posición $i$ cubre tantos elementos como el **último 1 del número $i$ escrito en binario**.

Ejemplo:

```
Posición 6 = 110 en binario
                ^
                └── el último 1 vale 2

Entonces $BIT[6]$ guarda la suma de $2$ elementos: $A[5] + A[6]$
```

```
Posición 4 = 100 en binario
              ^
              └── el último 1 vale 4

Entonces $BIT[4]$ guarda la suma de $4$ elementos: $A[1] + A[2] + A[3] + A[4]$
```

```
Posición 7 = 111 en binario
                ^
                └── el último 1 vale 1

Entonces $BIT[7]$ guarda solo $A[7]$
```

Veamos todos para un arreglo de 8 elementos:

| Posición | Binario | Último 1 | Cubre |
|----------|---------|----------|-------|
| 1 | $001$ | 1 | $A[1]$ |
| 2 | $010$ | 2 | $A[1..2]$ |
| 3 | $011$ | 1 | $A[3]$ |
| 4 | $100$ | 4 | $A[1..4]$ |
| 5 | $101$ | 1 | $A[5]$ |
| 6 | $110$ | 2 | $A[5..6]$ |
| 7 | $111$ | 1 | $A[7]$ |
| 8 | $1000$ | 8 | $A[1..8]$ |

¿Ves el patrón? Los impares siempre cubren $1$ solo elemento. Las potencias de $2$ cubren bloques grandes. Los demás están en el medio.

Visualmente, la estructura se ve así (cada nodo muestra qué rango cubre):

```mermaid
graph TD
    BIT8["BIT[8]: A[1..8]"]
    BIT4["BIT[4]: A[1..4]"]
    BIT6["BIT[6]: A[5..6]"]
    BIT2["BIT[2]: A[1..2]"]
    BIT1["BIT[1]: A[1]"]
    BIT3["BIT[3]: A[3]"]
    BIT5["BIT[5]: A[5]"]
    BIT7["BIT[7]: A[7]"]

    BIT8 --> BIT4
    BIT8 --> BIT6
    BIT8 --> BIT7
    BIT4 --> BIT2
    BIT4 --> BIT3
    BIT2 --> BIT1
    BIT6 --> BIT5
```

Los nodos más altos cubren rangos más grandes. Cuando consultás un prefijo, bajás por el árbol. Cuando actualizás un punto, subís.

---

### ¿Por qué funciona esta elección?

Porque cualquier número se puede escribir como suma de potencias de $2$ distintas. Y eso significa que cualquier prefijo (la suma de los primeros $i$ elementos) se puede armar combinando **exactamente los bloques que corresponden a los bits encendidos de $i$**.

Ejemplo: quiero la suma de los primeros $7$ elementos.

```
7 = 111 en binario = tiene 3 bits encendidos
```

Entonces necesito exactamente $3$ bloques:
- El bloque de tamaño $4$ (posiciones 1-4)
- El bloque de tamaño $2$ (posiciones 5-6)
- El bloque de tamaño $1$ (posición 7)

¿Cuántos bloques necesito en el peor caso? Tantos como bits puede tener el número. Para un arreglo de tamaño $n$, eso es como máximo $\log_2(n)$. Para un arreglo de un millón de elementos, son como máximo $20$ operaciones.

**Eso es lo que hace al Fenwick rápido: descompone cualquier suma en pocos bloques grandes.**

---

### Consultar: "¿Cuánto suman los primeros $i$ elementos?"

El proceso es directo una vez que entendés la idea de los bloques:

1. Empezás en la posición $i$
2. Sumás el bloque que está ahí ($BIT[i]$)
3. Quitás el último bit de $i$ → eso te lleva al bloque anterior
4. Repetís hasta que no queden bits

Ejemplo concreto con $A = [5, 2, 1, 7, 4, 8, 6, 3]$:

```
BIT[1] = 5          (solo A[1])
BIT[2] = 7          (A[1] + A[2])
BIT[3] = 1          (solo A[3])
BIT[4] = 15         (A[1] + A[2] + A[3] + A[4])
BIT[5] = 4          (solo A[5])
BIT[6] = 12         (A[5] + A[6])
BIT[7] = 6          (solo A[7])
BIT[8] = 36         (todo)
```

Quiero $\text{Prefix}(6)$ (sumar los primeros 6):

```
Empiezo en i = 6 (binario: 110)
  → Sumo BIT[6] = 12        (cubre posiciones 5-6)
  → Quito último bit: 110 → 100 = 4
  
Ahora i = 4 (binario: 100)
  → Sumo BIT[4] = 15        (cubre posiciones 1-4)
  → Quito último bit: 100 → 000 = 0

i = 0 → terminé.

Resultado: 12 + 15 = 27
```

Verificación: $5 + 2 + 1 + 7 + 4 + 8 = 27$ ✓

**Lo que hiciste:** tomaste el número $6$ (que en binario tiene $2$ bits encendidos), y usaste exactamente $2$ bloques para reconstruir la suma. Rápido.

---

### Lo que significa "quitar el último bit"

Cuando hacés $i = i - (i \land -i)$, lo que estás diciendo es:

> "Ya usé el bloque que corresponde a este bit. Lo tacho y paso al siguiente."

Es como una lista de tareas. El número binario de $i$ ES tu lista: cada $1$ es un bloque pendiente. Cada vez que quitás un $1$, tachás una tarea.

```
i = 7 = 111 → tres tareas pendientes
              |||
              ||└─ bloque de tamaño 1 → uso y tacho → queda 110 = 6
              |└── bloque de tamaño 2 → uso y tacho → queda 100 = 4
              └─── bloque de tamaño 4 → uso y tacho → queda 000 = 0 → FIN
```

No necesitás memorizar la operación. Necesitás recordar:

> [!TIP]
> **Cada bit es un bloque, quitar un bit es tachar un bloque.**

---

### Actualizar: "El elemento $i$ cambió"

Cuando un elemento cambia, necesitás actualizar todos los bloques que lo contienen. ¿Cuáles son?

Son los bloques "más grandes" que incluyen tu posición. Para encontrarlos, hacés lo opuesto de la consulta: en vez de quitar el último bit, **lo sumás**.

¿Por qué sumar el último bit te lleva al bloque más grande que te contiene? Porque al sumar, se produce un **carry binario** que te empuja al siguiente nivel de la jerarquía.

```
Actualizar posición 3:

i = 3 (011) → actualizo BIT[3] (cubre [3])
  Sumo último bit: 011 + 001 = 100 = 4

i = 4 (100) → actualizo BIT[4] (cubre [1-4], incluye posición 3 ✓)
  Sumo último bit: 100 + 100 = 1000 = 8

i = 8 (1000) → actualizo BIT[8] (cubre [1-8], incluye posición 3 ✓)
  Sumo último bit: 1000 + 1000 = 10000 = 16 > 8 → FIN
```

Solo tocaste $3$ nodos. Rápido.

**Lo que significa "sumar el último bit":**

> "Ya actualicé este bloque. Ahora subo al siguiente bloque más grande que también me contiene."

Es escalar una pirámide: cada paso te lleva un nivel arriba.

---

### La simetría hermosa

> [!NOTE]
> **Consultar:** bajo por la estructura quitando bits → "¿Qué bloques componen mi prefijo?"
>
> **Actualizar:** subo por la estructura sumando bits → "¿Qué bloques me contienen?"
>
> Son el mismo recorrido en direcciones opuestas. Si entendés uno, entendés el otro.

---

### Consultar un rango $[l, r]$

Si ya sabés calcular "la suma de los primeros $i$ elementos" (el prefijo), entonces la suma de un rango es trivial:

$$
\text{suma}(l, r) = \text{prefijo}(r) - \text{prefijo}(l - 1)
$$

¿Por qué? Porque el prefijo hasta $r$ contiene todo desde $1$ hasta $r$. Si le restás el prefijo hasta $l-1$, te queda solo la parte de $l$ a $r$.

```
Prefijo(6):  [5, 2, 1, 7, 4, 8] = 27
Prefijo(2):  [5, 2]             =  7
Resta:            [1, 7, 4, 8]  = 20    ← eso es suma(3, 6)
```

---

### Resumen del Fenwick clásico (sin código)

Lo que necesitás recordar:

| Concepto | Significado |
|----------|-------------|
| $BIT[i]$ | La suma de un bloque que termina en $i$, de tamaño = último bit de $i$ |
| Consulta | Recorro los bloques que forman mi prefijo (quito bits = bajo) |
| Actualización | Recorro los bloques que me contienen (sumo bits = subo) |
| Rango $[l, r]$ | Resto dos prefijos: $\text{prefijo}(r) - \text{prefijo}(l-1)$ |

Con esto podés hacer **actualización puntual** y **consulta de rango**. Ambas en tiempo logarítmico.

Pero... ¿qué pasa si querés actualizar un rango completo de golpe?

---

> [!NOTE]
> **Pausa.** Hasta acá, entendés el Fenwick completo: qué es un bloque, por qué su tamaño es el último bit, cómo bajar tachando bits para consultar, cómo subir por carry para actualizar. Eso es todo lo que necesitás para problemas donde cambiás un solo elemento a la vez.
>
> Pero hay problemas donde necesitás cambiar mil elementos de golpe. Y ahí el Fenwick clásico se queda corto. Lo que sigue es cómo lo resolvemos — sin tirar nada de lo que ya sabés, sino construyendo encima.

---

## Parte 2: Cuando queremos actualizar rangos

### El problema

Hasta ahora cambiabas un elemento a la vez. Pero imaginate que necesitás sumar $5$ a mil posiciones consecutivas. Con el Fenwick clásico, serían mil actualizaciones separadas. Cada una toma $O(\log n)$, así que en total es $O(1000 \times \log n)$. Eso ya no es eficiente.

¿Hay forma de actualizar un rango completo tocando solo $2$ posiciones?

**Sí. Y la clave es cambiar lo que almacenamos.**

---

### El arreglo de diferencias: un cambio de perspectiva

En vez de almacenar los valores directamente, almacenamos las **diferencias entre vecinos**:

```
D[1] = A[1]               (el primer valor, sin vecino anterior)
D[2] = A[2] - A[1]        (cuánto sube o baja respecto al anterior)
D[3] = A[3] - A[2]
D[4] = A[4] - A[3]
...
```

Ejemplo:

```
A = [3, 3, 3, 3, 3]      → todos iguales
D = [3, 0, 0, 0, 0]      → ninguna diferencia entre vecinos
```

¿Qué tiene de especial? Que si sumo los primeros $i$ valores de $D$, recupero $A[i]$:

```
D[1] + D[2] + D[3] = 3 + 0 + 0 = 3 = A[3] ✓
```

Funciona porque las diferencias se cancelan telescópicamente: cada "subida" se suma y cada "bajada" se resta, y al final solo queda el valor final.

---

### ¿Por qué esto es útil para actualizar rangos?

Hagamos $\text{Update}(2, 4, +5)$: sumar $5$ a las posiciones $2, 3, 4$.

```
Antes:  A = [3, 3, 3, 3, 3]
Después: A = [3, 8, 8, 8, 3]
```

Ahora miremos qué pasó con las diferencias:

```
Antes:  D = [3,  0,  0,  0,  0]
Después: D = [3, +5,  0,  0, -5]
                  ↑              ↑
              subió en l=2    bajó en r+1=5
```

**¡Solo cambiaron $2$ valores en $D$!** El interior del rango no cambió porque ambos vecinos subieron lo mismo (la diferencia entre ellos sigue siendo cero).

Esto es el descubrimiento central:

> [!IMPORTANT]
> **Actualizar un rango $[l, r]$ en el arreglo de diferencias es simplemente:**
> - $D[l] \mathrel{+}= \Delta$ (enciende el incremento)
> - $D[r+1] \mathrel{-}= \Delta$ (apaga el incremento)

---

### La metáfora del interruptor

Pensalo como una manguera:

- En la posición $l$, abrís la llave: el agua (el incremento) empieza a fluir
- En la posición $r+1$, cerrás la llave: el agua deja de fluir

Todo lo que está entre $l$ y $r$ recibe agua. Lo de antes y después, no. Y para lograrlo solo necesitaste tocar dos posiciones: donde abrís y donde cerrás.

```
Posiciones:   1    2    3    4    5
              │   🔓   │    │   🔒   │
              │  abrir │    │  cerrar│
              │    │    │    │    │
Efecto:      +0   +5   +5   +5   +0
```

---

### ¿Por qué el interior no cambia?

Porque la diferencia entre dos vecinos que ambos subieron lo mismo sigue siendo la misma:

```
Antes:  A[3] - A[2] = 3 - 3 = 0
Después: A[3] - A[2] = 8 - 8 = 0    ← no cambió
```

Solo cambia el borde donde UNO subió y el otro NO:

```
Borde izquierdo: A[2] subió pero A[1] no → D[2] sube
Borde derecho:   A[4] subió pero A[5] no → D[5] baja
```

**El arreglo de diferencias detecta los bordes de un cambio.** El interior es invisible porque es uniforme.

---

### Lo que tenemos hasta ahora

Si ponemos $D$ dentro de un Fenwick Tree, podemos:

- **Actualizar un rango:** solo dos actualizaciones puntuales sobre $D$ → $O(\log n)$ ✓
- **Consultar un punto** (¿cuánto vale $A[i]$?): es la suma de $D[1]+\ldots+D[i]$ → $O(\log n)$ ✓

Pero falta algo: **¿cómo consulto la SUMA de un rango?** Es decir, no solo $A[i]$, sino $A[l] + A[l+1] + \ldots + A[r]$.

Acá es donde la cosa se pone interesante.

---

## Parte 3: El doble Fenwick Tree

### El descubrimiento del problema

Queremos calcular:

```
prefix(i) = A[1] + A[2] + A[3] + ... + A[i]
```

Sabemos que cada $A[k]$ es la suma de las diferencias hasta $k$:

```
A[1] = D[1]
A[2] = D[1] + D[2]
A[3] = D[1] + D[2] + D[3]
```

Si sumamos todo:

```
prefix(3) = A[1] + A[2] + A[3]
          = D[1]
          + D[1] + D[2]
          + D[1] + D[2] + D[3]
```

Contemos cuántas veces aparece cada $D$:

```
D[1] aparece 3 veces (está en A[1], A[2], A[3])
D[2] aparece 2 veces (está en A[2], A[3])
D[3] aparece 1 vez   (solo en A[3])
```

Entonces:

```
prefix(3) = 3·D[1] + 2·D[2] + 1·D[3]
```

Miremos los coeficientes: $3, 2, 1$. ¿De dónde sale cada uno?

- $D[1]$ está en $A[1], A[2], A[3]$ → son las posiciones 1, 2, 3. Desde la posición 1 hasta la 3: eso es $3 - 1 + 1 =$ **3**
- $D[2]$ está en $A[2], A[3]$ → son las posiciones 2, 3. Desde la posición 2 hasta la 3: eso es $3 - 2 + 1 =$ **2**
- $D[3]$ está en $A[3]$ → solo la posición 3. Desde la posición 3 hasta la 3: eso es $3 - 3 + 1 =$ **1**

¿Ves el patrón? El coeficiente de $D[k]$ es siempre $3 - k + 1$. Y el $3$ es nuestro $i$.

Hagamos otro para confirmar. $\text{Prefix}(5)$:

```
prefix(5) = A[1] + A[2] + A[3] + A[4] + A[5]
```

- $D[1]$ está en $A[1], A[2], A[3], A[4], A[5]$ → $5 - 1 + 1 =$ **5** veces
- $D[2]$ está en $A[2], A[3], A[4], A[5]$ → $5 - 2 + 1 =$ **4** veces
- $D[3]$ está en $A[3], A[4], A[5]$ → $5 - 3 + 1 =$ **3** veces
- $D[4]$ está en $A[4], A[5]$ → $5 - 4 + 1 =$ **2** veces
- $D[5]$ está en $A[5]$ → $5 - 5 + 1 =$ **1** vez

```
prefix(5) = 5·D[1] + 4·D[2] + 3·D[3] + 2·D[4] + 1·D[5]
```

El patrón es claro: **el coeficiente de $D[k]$ siempre es $i - k + 1$**.

¿Por qué? Porque $D[k]$ vive dentro de $A[j]$ para todo $j \geq k$. Cuando calculamos $\text{Prefix}(i)$, sumamos $A[1]$ hasta $A[i]$. $D[k]$ aparece en $A[k], A[k+1], \ldots, A[i]$. Contar desde $k$ hasta $i$ da $i - k + 1$ posiciones.

Para un $i$ general:

$$
\text{Prefix}(i) = i \cdot D[1] + (i-1) \cdot D[2] + (i-2) \cdot D[3] + \ldots + 1 \cdot D[i] = \sum_{k=1}^{i}(i - k + 1) \cdot D[k]
$$

Ahora tenemos la fórmula. Pero mirémosla con cuidado: hay un problema serio.

---

### El problema: los pesos cambian según la consulta

Volvamos a nuestros dos ejemplos:

```
prefix(3) = 3·D[1] + 2·D[2] + 1·D[3]
prefix(5) = 5·D[1] + 4·D[2] + 3·D[3] + 2·D[4] + 1·D[5]
```

Mirá $D[1]$: en $\text{Prefix}(3)$ pesa $3$, en $\text{Prefix}(5)$ pesa $5$. **El mismo dato tiene peso diferente según qué consulta hago.**

Un solo Fenwick Tree no puede manejar eso, porque un Fenwick suma valores fijos: no puede "cambiar el peso" de algo según quién pregunta.

Pensá en qué hace un Fenwick: guarda valores en posiciones y calcula sumas de prefijos. Esos valores son FIJOS hasta que los actualicés. Pero acá, el "peso" de $D[1]$ no es un valor fijo: depende de hasta dónde estoy sumando. No puedo meter eso adentro del Fenwick porque cambiaría con cada consulta.

Parece que estamos atascados. Pero hagamos una pregunta:

**¿Puedo reescribir el peso de forma que una parte sea fija y otra parte la calcule al momento de la consulta?**

---

### La observación clave: el peso tiene dos componentes

Volvamos a $\text{Prefix}(3)$ y miremos sus coeficientes:

```
prefix(3) = 3·D[1] + 2·D[2] + 1·D[3]
```

Los coeficientes son $3, 2, 1$. Reescribámoslos:

```
3 = (3+1) - 1 = 4 - 1
2 = (3+1) - 2 = 4 - 2
1 = (3+1) - 3 = 4 - 3
```

¡Cada coeficiente es $(i+1) - k$! Donde $i=3$ (la consulta) y $k$ es la posición del dato.

Verifiquemos con $\text{Prefix}(5)$:

```
prefix(5) = 5·D[1] + 4·D[2] + 3·D[3] + 2·D[4] + 1·D[5]

5 = (5+1) - 1 = 6 - 1
4 = (5+1) - 2 = 6 - 2
3 = (5+1) - 3 = 6 - 3
2 = (5+1) - 4 = 6 - 4
1 = (5+1) - 5 = 6 - 5
```

Funciona. El peso de $D[k]$ se descompone en:

$$
\text{peso de } D[k] = \underbrace{(i + 1)}_{\text{depende de la consulta}} - \underbrace{k}_{\text{depende del dato (fijo)}}
$$

Ahora viene la pregunta: **¿qué pasa si sustituimos esto en la fórmula?**

---

### Sustituyamos en $\text{Prefix}(3)$ para ver qué pasa

```
prefix(3) = 3·D[1] + 2·D[2] + 1·D[3]
```

Reemplazo cada coeficiente por $(i+1) - k$ con $i=3$:

```
prefix(3) = [(4) - 1]·D[1] + [(4) - 2]·D[2] + [(4) - 3]·D[3]
```

Distribuyo:

```
= 4·D[1] - 1·D[1]  +  4·D[2] - 2·D[2]  +  4·D[3] - 3·D[3]
```

Reagrupo (junto todos los "$4 \cdot D[k]$" por un lado y todos los "$k \cdot D[k]$" por otro):

```
= [4·D[1] + 4·D[2] + 4·D[3]]  −  [1·D[1] + 2·D[2] + 3·D[3]]
= 4 × [D[1] + D[2] + D[3]]    −  [1·D[1] + 2·D[2] + 3·D[3]]
```

**¡Mirá lo que pasó!** Se separó en dos sumas completamente independientes:

- **Primera:** $4 \times (D[1] + D[2] + D[3])$ → es $(i+1)$ multiplicando la suma simple de las $D$
- **Segunda:** $1 \cdot D[1] + 2 \cdot D[2] + 3 \cdot D[3]$ → es cada $D$ multiplicada por su posición

Ninguna de las dos tiene pesos que cambien con la consulta. El $4$ (que es $i+1$) es un número que conozco al momento de consultar y multiplico afuera.

Hagámoslo con números reales. Si $D = [5, -3, -1, \ldots]$:

```
Primera suma: D[1] + D[2] + D[3] = 5 + (-3) + (-1) = 1
Segunda suma: 1·5 + 2·(-3) + 3·(-1) = 5 - 6 - 3 = -4

prefix(3) = 4 × 1 − (-4) = 4 + 4 = 8
```

Verificación: $A = [5, 2, 1, \ldots]$, $\text{Prefix}(3) = 5 + 2 + 1 = 8$ ✓

---

### La fórmula general (que ahora es obvia)

Lo que hicimos con $\text{Prefix}(3)$ funciona para cualquier $i$:

$$
\text{Prefix}(i) = (i+1) \cdot \left[\sum_{k=1}^{i} D[k]\right] - \left[\sum_{k=1}^{i} k \cdot D[k]\right]
$$

O más corto:

$$
\text{Prefix}(i) = (i+1) \cdot S_1(i) - S_2(i)
$$

Donde:
- $S_1(i) = \sum_{k=1}^{i} D[k]$ → suma simple de las diferencias hasta $i$
- $S_2(i) = \sum_{k=1}^{i} k \cdot D[k]$ → suma de cada diferencia multiplicada por su posición, hasta $i$

---

### ¿Por qué esto resuelve el problema?

Antes teníamos UNA suma con pesos variables → imposible para un Fenwick.

Ahora tenemos DOS sumas con pesos fijos → cada una cabe en un Fenwick.

El truco no fue "inventar" algo. Fue notar que:

$$
\text{peso variable} = \underbrace{(i+1)}_{\text{consulta}} - \underbrace{k}_{\text{dato}}
$$

Y al distribuir la suma, el peso variable **desaparece** y queda reemplazado por dos sumas fijas.

**En resumen:**
- El problema era que $D[k]$ pesaba diferente según la consulta
- Descubrimos que ese peso se descompone en $(i+1) - k$
- Al distribuir, $(i+1)$ sale como factor de toda la primera suma (multiplicamos afuera)
- La $k$ se absorbe dentro de la segunda suma (cada $D[k]$ se guarda ya multiplicada por $k$)
- Resultado: dos consultas simples en vez de una consulta imposible

> [!TIP]
> - $BIT1$ sabe **cuánto incremento se acumuló** hasta cada posición (almacena $D[k]$)
> - $BIT2$ sabe **dónde se produjo cada cambio** (almacena $k \cdot D[k]$)
> - **Juntos** reconstruyen exactamente cuánto contribuye cada incremento a la suma total

---

### Verificación con ejemplo

Sea todo en cero inicialmente, y hacemos $\text{RangeUpdate}(2, 5, +3)$:

**Paso 1: ¿Qué pasa con el arreglo de diferencias?**

```
Antes:   A = [0, 0, 0, 0, 0, 0, 0, 0]
         D = [0, 0, 0, 0, 0, 0, 0, 0]    (todo cero)
```

Aplicamos: $D[2] \mathrel{+}= 3$ y $D[6] \mathrel{-}= 3$

```
Después: D = [0, 3, 0, 0, 0, -3, 0, 0]
                 ↑              ↑
             se enciende    se apaga
```

El arreglo $A$ resultante (sumando las $D$ acumuladas):

```
A[1] = D[1] = 0
A[2] = D[1]+D[2] = 0+3 = 3
A[3] = D[1]+D[2]+D[3] = 0+3+0 = 3
A[4] = D[1]+D[2]+D[3]+D[4] = 0+3+0+0 = 3
A[5] = D[1]+...+D[5] = 0+3+0+0+0 = 3
A[6] = D[1]+...+D[6] = 0+3+0+0+0-3 = 0
A[7] = 0
A[8] = 0

A = [0, 3, 3, 3, 3, 0, 0, 0] ✓
```

**Paso 2: ¿Qué almacena cada Fenwick?**

Recordemos lo que descubrimos en la derivación anterior: necesitamos poder calcular DOS sumas:

- $S_1(i) = D[1] + D[2] + \ldots + D[i]$ → la suma simple de diferencias
- $S_2(i) = 1 \cdot D[1] + 2 \cdot D[2] + \ldots + i \cdot D[i]$ → la suma ponderada por posición

Un Fenwick Tree es una máquina de sumar prefijos: le metés valores en posiciones y te devuelve la suma de todo hasta donde pidas. No le importa qué representan esos valores — solo los suma.

Entonces:
- Si le metemos $D[k]$ en cada posición $k$ → cuando pidamos "sumá hasta $i$", nos da $S_1(i)$. Listo.
- Si le metemos $k \cdot D[k]$ en cada posición $k$ → cuando pidamos "sumá hasta $i$", nos da $S_2(i)$. Listo.

Es así de directo. No hay magia: decidimos *qué meter* en cada Fenwick para que al sumar nos dé lo que la fórmula necesita.

```
BIT1 almacena D[k]:         [0, 3, 0, 0, 0, -3, 0, 0]
BIT2 almacena k·D[k]:       [0, 6, 0, 0, 0, -18, 0, 0]
```

¿De dónde salen esos números en $BIT2$? De multiplicar cada diferencia por su posición:
- Posición $2$: $D[2]=3$, entonces guardamos $2 \times 3 = 6$
- Posición $6$: $D[6]=-3$, entonces guardamos $6 \times (-3) = -18$
- Todas las demás posiciones tienen $D[k]=0$, así que $k \times 0 = 0$

**Paso 3: Calculemos $\text{Prefix}(5)$ con la fórmula**

```
S1(5) = D[1] + D[2] + D[3] + D[4] + D[5] = 0 + 3 + 0 + 0 + 0 = 3

S2(5) = 1·D[1] + 2·D[2] + 3·D[3] + 4·D[4] + 5·D[5] = 0 + 6 + 0 + 0 + 0 = 6

prefix(5) = (5+1) × 3 − 6 = 18 − 6 = 12
```

Verificación directa: $A[1]+A[2]+A[3]+A[4]+A[5] = 0+3+3+3+3 = 12$ ✓

**Paso 4: ¿Qué significa cada número en esa cuenta?**

Desglosemos qué pasó con $D[2] = 3$ (la única diferencia no-cero en el rango $[1..5]$):

```
El primer Fenwick (S1) dice: "hay un incremento de 3 acumulado hasta la posición 5"
    → S1(5) = 3

La fórmula multiplica por (i+1) = 6:
    → 6 × 3 = 18
    → Esto es como darle 6 copias a D[2]: sumar 3 seis veces = 3+3+3+3+3+3 = 18

Pero $D[2]$ NO debería contar 6 veces. ¿Cuántas debería contar?
    → D[2] aparece en A[2], A[3], A[4], A[5] = 4 veces
    → Necesitamos solo 4 copias, no 6. Nos sobran 2.

El segundo Fenwick (S2) corrige ese exceso: S2(5) = 6

¿De dónde sale ese 6?
    → En BIT2, la posición 2 guarda k × D[k] = 2 × 3 = 6
    → Restar S2 es restar 6 al resultado
    → Eso equivale a quitar 2 copias de D[2] (porque 2 copias × 3 = 6)
    → ¿Por qué exactamente 2 copias? Porque D[2] está en la posición k=2.
      Siempre se quitan k copias. Esa es la función de BIT2.

Resultado final:
    → 18 - 6 = 12
    → O pensado en copias: 6 copias - 2 copias = 4 copias de D[2]
    → 4 × 3 = 12 ✓
```

**La lógica general (funciona para cualquier $D[k]$):**

$$
\underbrace{(i+1) \text{ copias}}_{\text{primer Fenwick da de más}} - \underbrace{k \text{ copias}}_{\text{segundo Fenwick corrige}} = \underbrace{(i+1-k) \text{ copias}}_{\text{exactamente lo que necesitamos}}
$$

Con nuestro ejemplo:

```
D[2], con i=5:  (5+1) - 2 = 4 copias reales
```

$D[2]$ aparece en $A[2], A[3], A[4], A[5]$ = $4$ veces ✓

> [!IMPORTANT]
> El primer Fenwick siempre da de más. El segundo siempre corrige. Y la cantidad que corrige es exactamente la posición donde está el dato. Por eso $BIT2$ multiplica por la posición: para que al sumar, reste las copias justas.

---

### ¿Cómo se actualiza un rango con los dos Fenwick?

Cuando hacés $\text{RangeUpdate}(l, r, \Delta)$, lo que realmente pasa es:

1. **Le decís a $BIT1$:** "la diferencia en $l$ subió en $\Delta$, y la diferencia en $r+1$ bajó en $\Delta$"
2. **Le decís a $BIT2$:** "la diferencia ponderada en $l$ subió en $l \cdot \Delta$, y la de $r+1$ bajó en $(r+1) \cdot \Delta$"

¿Por qué $BIT2$ multiplica por la posición? Porque $BIT2$ almacena $\text{posición} \times \text{diferencia}$. Si la diferencia en la posición $l$ cambió en $\Delta$, entonces el producto $l \times D[l]$ cambió en $l \times \Delta$.

No es magia. Es mantener la consistencia: si $BIT2$ almacena $k \cdot D[k]$, y $D[k]$ cambia, el producto cambia proporcionalmente.

> [!TIP]
> Hago un $\text{RangeUpdate}(l, r, \Delta)$. Eso significa:
> - "Abro la llave en $l$" → le aviso a ambos Fenwick
> - "Cierro la llave en $r+1$" → le aviso a ambos Fenwick
>
> $BIT1$ registra que se abrió y se cerró (el cuánto).
> $BIT2$ registra DÓNDE se abrió y se cerró (el dónde).

---

### ¿Cómo se consulta un rango $[l, r]$?

Exactamente igual que antes: restás dos prefijos.

$$
\text{Query}(l, r) = \text{Prefix}(r) - \text{Prefix}(l - 1)
$$

Donde:

$$
\text{Prefix}(i) = (i + 1) \cdot S_1(i) - S_2(i)
$$

Cada $\text{Prefix}(i)$ son dos consultas sobre Fenwick Trees (una sobre $BIT1$, otra sobre $BIT2$) más una multiplicación y una resta. Todo en tiempo logarítmico.

---

## Resumen mental (hasta acá)

### Las 6 ideas que reemplazan al código

Si recordás estas 6 cosas, podés reconstruir todo:

**1. Un nodo del Fenwick guarda la suma de un bloque.**
El tamaño del bloque es el último bit encendido del índice.

**2. Consultar = bajar tachando bits.**
Cada bit encendido de $i$ es un bloque pendiente. Quitás uno, sumás su bloque, repetís.

**3. Actualizar = subir por carry.**
Sumás el último bit para llegar al bloque más grande que te contiene. Repetís.

**4. Diferencias = modelar los bordes del cambio.**
Un range update solo toca el inicio (abrir) y el final (cerrar) en el arreglo de diferencias.

**5. Dos Fenwick Trees porque los pesos son variables.**
El primer BIT sabe cuánto vale cada diferencia. El segundo sabe dónde está. Juntos reconstruyen la suma.

**6. La fórmula existe porque separamos lo que depende de la consulta de lo que depende del dato.**
No se inventó: se descubrió al hacer álgebra sobre "cuántas veces contribuye cada diferencia".

---

### ¿Cuándo usar qué?

| Situación | Solución |
|-----------|----------|
| Actualizar un punto, consultar un rango | Fenwick clásico (1 BIT) |
| Actualizar un rango, consultar un punto | 1 BIT sobre diferencias (lo que vimos en la Parte 2 antes de necesitar el doble) |
| Actualizar un rango, consultar un rango | Fenwick doble (2 BITs) |
| Actualizar un punto en una matriz, consultar un rectángulo | Fenwick 2D |

---

### La prueba de que entendiste

Si alguien te pregunta "¿por qué el Fenwick doble tiene DOS árboles?", tu respuesta debería ser algo como:

> [!NOTE]
> "Porque cuando sumo muchos $A[k]$, cada diferencia $D[j]$ aparece un número diferente de veces, y ese número depende de la consulta. No puedo meter eso en un solo Fenwick porque los pesos cambian. Pero si separo el peso en dos partes — una que depende de la consulta y otra que depende de la posición del dato — cada parte es una suma fija que sí cabe en un Fenwick."

Si podés decir eso (o algo equivalente), no necesitás mirar el código nunca más.

---

<details>
<summary><strong>Parte 4: Fenwick Tree en 2D</strong></summary>

## Parte 4: Fenwick Tree en 2D

> [!IMPORTANT]
> **Todo lo que sigue es la misma idea de las Partes 1-3 aplicada una vez más.** No hay conceptos nuevos en este capítulo — solo extensiones:
> - Un bloque → un rectángulo (misma regla del último bit, por cada dimensión)
> - Tachar bits en una dirección → tachar bits en dos direcciones (anidado)
> - Restar $2$ prefijos → restar/sumar $4$ prefijos (inclusión-exclusión)
> - Diferencias en $2$ puntos → diferencias en $4$ puntos ($4$ esquinas)
>
> Si entendiste las partes anteriores, este capítulo debería sentirse como "ah, obvio".

### El salto a dos dimensiones

Ya sabés todo sobre Fenwick en arreglos lineales. Pero ahora imaginate que tus datos no son una fila sino una **grilla** — una tabla con filas y columnas.

Por ejemplo: un mapa de calor de una ciudad, donde cada celda tiene la cantidad de personas en ese bloque. Y querés responder rápido: "¿cuántas personas hay en total en este rectángulo de la ciudad?"

|  | col 1 | col 2 | col 3 | col 4 |
|--|-------|-------|-------|-------|
| **fila 1** | 1 | 2 | 3 | 4 |
| **fila 2** | 5 | 6 | 7 | 8 |
| **fila 3** | 9 | 10 | 11 | 12 |
| **fila 4** | 13 | 14 | 15 | 16 |

Pregunta: "¿cuánto suman las celdas del rectángulo de $(2,2)$ a $(3,4)$?"

$6+7+8+10+11+12 = 54$

---

### ¿Por qué el Fenwick 1D no alcanza?

Con un Fenwick 1D podés manejar una fila. Pero acá tenés muchas filas y muchas columnas. Si quisieras sumar un rectángulo, tendrías que hacer un Fenwick por cada fila y luego sumar los resultados de varias filas. Eso te da $O(n \times \log m)$ por consulta — no es logarítmico en ambas dimensiones.

**¿Hay forma de que cada operación sea $O(\log n \times \log m)$?**

---

### La pregunta clave: ¿qué cubriría un "bloque" en 2D?

Pensemos. En 1D, un bloque es un **segmento** (un rango de posiciones consecutivas). Su tamaño es el último bit del índice.

Si extendemos esa idea a 2D, un "bloque" sería un **rectángulo**. Y su tamaño sería:
- En filas: el último bit del índice de fila
- En columnas: el último bit del índice de columna

Cada dimensión aplica la misma regla **por separado**, sin saber nada de la otra.

---

### ¿Qué cubre cada celda del BIT 2D?

Veamos con un ejemplo concreto. ¿Qué cubre $\text{BIT}[6][4]$?

```
Fila:    6 = 110  → último bit = 2 → cubre 2 filas (filas 5 y 6)
Columna: 4 = 100  → último bit = 4 → cubre 4 columnas (cols 1, 2, 3, 4)
```

Visualmente:

|  | col 1 | col 2 | col 3 | col 4 | col 5 | col 6 | col 7 | col 8 |
|--|-------|-------|-------|-------|-------|-------|-------|-------|
| **fila 5** | ■ | ■ | ■ | ■ | · | · | · | · |
| **fila 6** | ■ | ■ | ■ | ■ | · | · | · | · |

$\text{BIT}[6][4]$ guarda la suma de esas $8$ celdas marcadas con ■.

Veamos más:

|  $\text{BIT}[i][j]$ | Filas que cubre | Columnas que cubre | Rectángulo |
|---|---|---|---|
| $\text{BIT}[3][5]$ | 1 fila (fila 3) | 1 col (col 5) | Solo la celda $(3,5)$ |
| $\text{BIT}[4][2]$ | 4 filas (1-4) | 2 cols (1-2) | $4 \times 2 = 8$ celdas |
| $\text{BIT}[8][8]$ | 8 filas (1-8) | 8 cols (1-8) | Toda la matriz |

> [!TIP]
> Es la misma regla que ya conocés: el último bit dice cuánto cubre. La única diferencia es que ahora se aplica **dos veces** — una por cada dimensión.

---

### Consultar: "¿Cuánto suman las celdas de $(1,1)$ hasta $(x,y)$?"

En 1D, para calcular un prefijo bajabas tachando bits en una dirección. En 2D es lo mismo, pero en dos niveles.

Empezás en la fila $x$. Preguntás "¿qué bloques de filas componen mi prefijo?" — los mismos que en 1D: quitás el último bit, sumás el bloque, repetís. Pero cada vez que llegás a un bloque de filas, **adentro** hacés la misma pregunta para las columnas: "¿qué bloques de columnas componen mi prefijo?" — quitás el último bit de $y$, sumás, repetís.

Es un "tachar bits" dentro de otro "tachar bits".

> [!NOTE]
> **Interpretación:** El nivel externo pregunta "¿qué bloques de filas necesito?" Y para cada bloque de filas, el nivel interno pregunta "¿qué bloques de columnas necesito?"
>
> Es exactamente lo que ya sabías hacer, pero repetido una vez por cada dimensión.

Esto es lo que acabamos de describir, en forma compacta:

```
prefix_2d(x, y):
    sum = 0
    i = x
    while i > 0:                 ← bajo por filas (quito bits)
        j = y
        while j > 0:             ← para cada bloque de filas, bajo por columnas
            sum += BIT[i][j]
            j -= j & -j          ← quito último bit en columnas
        i -= i & -i              ← quito último bit en filas
    return sum
```

Veámoslo con un ejemplo concreto. Calculemos $\text{Prefix2D}(6, 5)$ en una grilla de $8 \times 8$:

```
Empiezo en fila i=6 (110), columna j=5 (101)

── Fila i=6 (110): último bit = 2, cubre filas 5-6
      │
      ├── Columna j=5 (101): último bit = 1
      │   → sumo BIT[6][5] (cubre filas 5-6, col 5)
      │   → quito bit: 101 → 100 = 4
      │
      ├── Columna j=4 (100): último bit = 4
      │   → sumo BIT[6][4] (cubre filas 5-6, cols 1-4)
      │   → quito bit: 100 → 000 = 0
      │
      └── j=0 → terminé columnas para esta fila
      
   Quito bit de fila: 110 → 100 = 4

── Fila i=4 (100): último bit = 4, cubre filas 1-4
      │
      ├── Columna j=5 (101): último bit = 1
      │   → sumo BIT[4][5] (cubre filas 1-4, col 5)
      │   → quito bit: 101 → 100 = 4
      │
      ├── Columna j=4 (100): último bit = 4
      │   → sumo BIT[4][4] (cubre filas 1-4, cols 1-4)
      │   → quito bit: 100 → 000 = 0
      │
      └── j=0 → terminé columnas para esta fila

   Quito bit de fila: 100 → 000 = 0

── i=0 → TERMINÉ
```

Resultado: sumé exactamente 4 bloques:

```
BIT[6][5] → rectángulo filas 5-6, col 5        (2×1 celdas)
BIT[6][4] → rectángulo filas 5-6, cols 1-4     (2×4 celdas)
BIT[4][5] → rectángulo filas 1-4, col 5        (4×1 celdas)
BIT[4][4] → rectángulo filas 1-4, cols 1-4     (4×4 celdas)
```

Juntos cubren exactamente todo el rectángulo de $(1,1)$ a $(6,5)$ — sin solapamiento, sin huecos. ✓

> [!NOTE]
> Fijate cómo funciona: los bits de la fila ($6 = 110$ → dos bloques de filas) se combinan con los bits de la columna ($5 = 101$ → dos bloques de columnas). Total de bloques: $2 \times 2 = 4$. Cada par (bloque de filas, bloque de columnas) es un rectángulo que sumamos.

---

### Actualizar: "La celda $(x,y)$ cambió"

Cuando una celda cambia, necesitás avisar a todos los bloques que la contienen. En 1D subías en una dirección. En 2D, subís en ambas.

Empezás en la fila $x$. Preguntás "¿qué bloques de filas me contienen?" — sumás el último bit, subís. Y para cada bloque de filas donde parás, hacés lo mismo con las columnas: "¿qué bloques de columnas me contienen?" — sumás el último bit de $y$, subís.

> [!TIP]
> **La misma simetría de siempre:**
> - Consultar = bajar en ambas dimensiones (quitar bits) → "¿qué bloques componen mi prefijo?"
> - Actualizar = subir en ambas dimensiones (sumar bits) → "¿qué bloques me contienen?"
>
> Si entendiste la simetría en 1D, ya la entendiste en 2D.

En forma compacta:

```
update_2d(x, y, delta):
    i = x
    while i <= N:                ← subo por filas (sumo bits)
        j = y
        while j <= M:            ← para cada fila, subo por columnas
            BIT[i][j] += delta
            j += j & -j          ← sumo último bit en columnas
        i += i & -i              ← sumo último bit en filas
```

---

### Consultar un rectángulo que no empieza en $(1,1)$

Hasta ahora solo podemos calcular prefijos desde $(1,1)$. Pero si queremos un rectángulo arbitrario — por ejemplo de $(2,2)$ a $(3,4)$ — necesitamos un truco.

En 1D el truco era restar dos prefijos. En 2D necesitamos **cuatro** prefijos. ¿Por qué?

Pensalo así. Queremos solo la parte sombreada:

```
     col1  col2  col3  col4
fila1  ·     ·     ·     ·
fila2  ·    ██    ██    ██    ← queremos esto
fila3  ·    ██    ██    ██    ← y esto
fila4  ·     ·     ·     ·
```

El prefijo $P(3,4)$ nos da TODO desde $(1,1)$ hasta $(3,4)$. Pero incluye cosas que no queremos: la fila $1$ completa y la columna $1$ completa.

Si restamos $P(1,4)$ (la fila de arriba completa), quitamos lo que sobra arriba.
Si restamos $P(3,1)$ (la columna izquierda completa), quitamos lo que sobra a la izquierda.

Pero la celda $(1,1)$ se restó **dos veces** (una por cada resta). Hay que devolverla sumando $P(1,1)$.

```
TODO              - ARRIBA         - IZQUIERDA      + ESQUINA
┌─────────────┐   ┌─────────────┐   ┌──┐            ┌──┐
│  ·  ·  ·  · │   │  ·  ·  ·  · │   │· │            │· │
│  · ██ ██ ██ │   └─────────────┘   │· │            └──┘
│  · ██ ██ ██ │                      │· │
└─────────────┘                      └──┘

P(3,4)            - P(1,4)          - P(3,1)         + P(1,1)
```

> [!IMPORTANT]
> **Inclusión-exclusión:** al restar dos regiones que se solapan, la zona de solapamiento se resta dos veces. Hay que sumarla de vuelta.

La fórmula:

$$
\text{query}(x_1, y_1, x_2, y_2) = P(x_2, y_2) - P(x_1-1, y_2) - P(x_2, y_1-1) + P(x_1-1, y_1-1)
$$

---

### Complejidad

| Operación | 1D | 2D |
|-----------|----|----|
| Consulta | $O(\log n)$ | $O(\log n \times \log m)$ |
| Actualización puntual | $O(\log n)$ | $O(\log n \times \log m)$ |

Para una matriz de $1000 \times 1000$: como máximo $10 \times 10 = 100$ operaciones. Muy rápido.

---

### El arreglo de diferencias en 2D

En 1D, la diferencia era simple: "cuánto cambia esta posición respecto a la anterior".

```
D[i] = A[i] - A[i-1]
```

Y la propiedad mágica era: si sumás $D[1] + D[2] + \ldots + D[i]$, recuperás $A[i]$.

En 2D, la idea es la misma pero necesitás considerar **dos vecinos** (el de arriba y el de la izquierda). La diferencia 2D se define así:

```
D[i][j] = A[i][j] - A[i-1][j] - A[i][j-1] + A[i-1][j-1]
```

¿Por qué $4$ términos? Porque estás midiendo "cuánto aporta esta celda que NO estaba ya cubierto por su vecino de arriba ni por su vecino de la izquierda". Y como la esquina diagonal se restó dos veces (una por cada vecino), hay que devolverla.

Es inclusión-exclusión otra vez — pero al revés: en vez de reconstruir una suma, estás **extrayendo** la contribución pura de cada celda.

**La propiedad se mantiene:** si sumás todas las diferencias 2D desde $(1,1)$ hasta $(i,j)$, recuperás el valor original:

```
Σ Σ D[x][y] para x=1..i, y=1..j  =  A[i][j]
```

Ejemplo con nuestra matriz:

```
A[2][3] = 7

D[2][3] = A[2][3] - A[1][3] - A[2][2] + A[1][2]
         = 7 - 3 - 6 + 2
         = 0
```

¿Por qué da $0$? Porque en esta matriz los valores crecen uniformemente — no hay "saltos sorpresa" en la celda $(2,3)$. La diferencia solo es distinta de cero donde hay un cambio que no se explica por los vecinos.

> [!NOTE]
> **Interpretación:** La diferencia 2D de una celda te dice "¿cuánto cambia esta celda que no se predecía mirando sus vecinos?" Si es $0$, la celda es una continuación natural de su entorno. Si es distinta de $0$, hay un "salto" en ese punto.

---

### ¿Y si quiero actualizar un rectángulo completo en 2D?

En 1D descubrimos que actualizar un rango solo requería tocar **$2$ posiciones** en el arreglo de diferencias: una donde se enciende y otra donde se apaga.

En 2D es la misma idea, pero con **$4$ posiciones**. ¿Por qué $4$? Porque un rectángulo tiene $4$ esquinas.

Supongamos que queremos sumar $\Delta$ a todo el rectángulo $(x_1, y_1)$ hasta $(x_2, y_2)$. En la matriz de diferencias 2D, solo tocamos:

```
D[x1][y1]       += Δ     ← encender esquina superior izquierda
D[x1][y2+1]     -= Δ     ← apagar borde derecho
D[x2+1][y1]     -= Δ     ← apagar borde inferior
D[x2+1][y2+1]   += Δ     ← corregir la esquina (devolver lo restado de más)
```

¿Por qué el último suma en vez de restar? Por la misma razón que en la consulta por inclusión-exclusión: al "apagar" el borde derecho y el borde inferior, la esquina inferior derecha se apagó **dos veces**. Hay que devolverla.

Visualmente:

```
         col1    col_y1    col_y2   col_y2+1
fila_x1   │      +Δ ──────────── -Δ
           │       │  ██  ██  ██  │
           │       │  ██  ██  ██  │
fila_x2   │       │  ██  ██  ██  │
fila_x2+1 │      -Δ ──────────── +Δ
```

> [!TIP]
> **La metáfora del interruptor en 2D:**
> - En 1D: abrís la llave en $l$, cerrás en $r+1$ → $2$ puntos
> - En 2D: abrís en una esquina, cerrás en dos bordes, corregís la esquina opuesta → $4$ puntos
>
> Misma lógica, una dimensión más.

Si además necesitás **consulta de rango sobre esa misma estructura** (range update + range query en 2D), necesitarías $4$ BIT 2D — el equivalente al doble Fenwick pero en dos dimensiones. Existe, pero es mucho menos común en la práctica.

---

### Lo que necesitás recordar del 2D

> [!NOTE]
> **Resumen 2D — todo es 1D aplicado por cada dimensión:**
> | Concepto en 1D | Extensión en 2D |
> |---|---|
> | Bloque = segmento | Bloque = rectángulo |
> | Quitar/sumar $1$ bit | Quitar/sumar $1$ bit por fila Y por columna |
> | Rango = $2$ prefijos | Rectángulo = $4$ prefijos |
> | Diferencias en $2$ puntos | Diferencias en $4$ esquinas |
> | Doble Fenwick ($2$ BITs) | Cuádruple Fenwick ($4$ BITs) |

</details>

---

<details>
<summary><strong>Parte 5: Implementación</strong></summary>

## Parte 5: El código (como confirmación, no como punto de partida)

Este código no es lo que tenés que memorizar. Es la **consecuencia** de todo lo anterior. Cada línea corresponde a algo que ya entendiste.

> [!TIP]
> **Antes de ver la implementación, intentá escribirla vos.** Si entendiste las partes anteriores, tenés todo lo necesario. Usá las 6 ideas del resumen mental como guía. Después compará con lo que hay abajo.

<details>
<summary>🔓 Fenwick clásico (point update + range query) — Intentá implementarlo antes de ver</summary>

### Fenwick clásico

```cpp
#include <iostream>
using namespace std;

const int N = 100;
int BIT[N], n;

// Consulta: "sumá los bloques que forman mi prefijo"
int prefix(int i) {
    int sum = 0;
    while (i > 0) {       // mientras queden bits (bloques pendientes)
        sum += BIT[i];    // sumo el bloque actual
        i -= i & (-i);    // tacho ese bit → paso al siguiente bloque
    }
    return sum;
}

// Actualización: "avisale a todos los bloques que me contienen"
void update(int i, int delta) {
    while (i <= n) {      // mientras no me salga del arreglo
        BIT[i] += delta;  // actualizo este bloque
        i += i & (-i);    // subo al siguiente bloque más grande (carry)
    }
}

// Consulta de rango: restar dos prefijos
int query(int l, int r) {
    return prefix(r) - prefix(l - 1);
}

// Construcción: meter cada elemento uno por uno
void build(int A[], int size) {
    for (int i = 0; i < size; i++) {
        update(i + 1, A[i]);  // posiciones 1-based
    }
}

int main() {
    int A[] = {5, 2, 1, 7, 4, 8, 6, 3};
    n = 8;

    build(A, n);

    // Consulta: suma de posiciones 3 a 6 = 1+7+4+8 = 20
    cout << "sum(3,6) = " << query(3, 6) << endl;  // 20

    // Actualización puntual: A[4] += 10
    update(4, 10);

    // Ahora A = [5, 2, 1, 17, 4, 8, 6, 3]
    // sum(3,6) = 1+17+4+8 = 30
    cout << "sum(3,6) = " << query(3, 6) << endl;  // 30

    return 0;
}
```

</details>

<details>
<summary>🔓 Fenwick doble (range update + range query) — Intentá implementarlo antes de ver</summary>

### Fenwick doble (range update + range query)

```cpp
#include <iostream>
using namespace std;

const int N = 100;
long long BIT1[N], BIT2[N];  // BIT1 = diferencias, BIT2 = diferencias × posición
int n;

// Actualización interna (misma lógica de siempre: subir por carry)
void bit_update(long long bit[], int i, long long val) {
    while (i <= n) {
        bit[i] += val;
        i += i & (-i);
    }
}

// Consulta interna (misma lógica de siempre: bajar tachando bits)
long long bit_prefix(long long bit[], int i) {
    long long sum = 0;
    while (i > 0) {
        sum += bit[i];
        i -= i & (-i);
    }
    return sum;
}

// Actualización de rango: "abrir la llave en l, cerrarla en r+1"
void range_update(int l, int r, long long delta) {
    // Aviso a BIT1 (el cuánto):
    bit_update(BIT1, l, delta);        // abrir
    bit_update(BIT1, r + 1, -delta);   // cerrar

    // Aviso a BIT2 (el dónde):
    bit_update(BIT2, l, l * delta);           // abrí en posición l
    bit_update(BIT2, r + 1, -(r + 1) * delta); // cerré en posición r+1
}

// Consulta de prefijo: "(i+1) × cuánto − dónde"
long long prefix(int i) {
    if (i <= 0) return 0;
    long long s1 = bit_prefix(BIT1, i);  // suma de diferencias hasta i
    long long s2 = bit_prefix(BIT2, i);  // suma de diferencias×posición hasta i
    return (long long)(i + 1) * s1 - s2;
}

// Consulta de rango: restar dos prefijos (igual que siempre)
long long query(int l, int r) {
    return prefix(r) - prefix(l - 1);
}

int main() {
    n = 8;

    // Empezamos con todo en cero: A = [0, 0, 0, 0, 0, 0, 0, 0]

    // range_update(2, 5, +3): sumar 3 a posiciones 2,3,4,5
    // A = [0, 3, 3, 3, 3, 0, 0, 0]
    range_update(2, 5, 3);

    cout << "Despues de range_update(2, 5, +3):" << endl;
    cout << "  query(3,5) = " << query(3, 5) << endl;  // 9
    cout << "  query(1,8) = " << query(1, 8) << endl;  // 12

    // range_update(4, 7, +2): sumar 2 a posiciones 4,5,6,7
    // A = [0, 3, 3, 5, 5, 2, 2, 0]
    range_update(4, 7, 2);

    cout << "\nDespues de range_update(4, 7, +2):" << endl;
    cout << "  query(3,6) = " << query(3, 6) << endl;  // 15
    cout << "  query(1,8) = " << query(1, 8) << endl;  // 20

    return 0;
}
```

</details>

<details>
<summary>🔓 Fenwick 2D (matrix point update + rectangle query) — Intentá implementarlo antes de ver</summary>

### Fenwick 2D

```cpp
#include <iostream>
using namespace std;

const int MAXN = 105;
int BIT[MAXN][MAXN];
int N, M;  // filas, columnas

// Actualización: subir en ambas dimensiones
void update(int x, int y, int delta) {
    for (int i = x; i <= N; i += i & (-i))        // subo por filas
        for (int j = y; j <= M; j += j & (-j))    // subo por columnas
            BIT[i][j] += delta;
}

// Consulta de prefijo 2D: suma del rectángulo (1,1) hasta (x,y)
int prefix(int x, int y) {
    int sum = 0;
    for (int i = x; i > 0; i -= i & (-i))         // bajo por filas
        for (int j = y; j > 0; j -= j & (-j))     // bajo por columnas
            sum += BIT[i][j];
    return sum;
}

// Consulta de rectángulo arbitrario: inclusión-exclusión
int query(int x1, int y1, int x2, int y2) {
    return prefix(x2, y2)
         - prefix(x1 - 1, y2)
         - prefix(x2, y1 - 1)
         + prefix(x1 - 1, y1 - 1);
}

int main() {
    N = 4; M = 4;

    // Llenar la matriz:
    // [1,  2,  3,  4 ]
    // [5,  6,  7,  8 ]
    // [9,  10, 11, 12]
    // [13, 14, 15, 16]
    int val = 1;
    for (int i = 1; i <= N; i++)
        for (int j = 1; j <= M; j++)
            update(i, j, val++);

    // query(2,2,3,4) = 6+7+8+10+11+12 = 54
    cout << "query(2,2,3,4) = " << query(2, 2, 3, 4) << endl;  // 54

    // query(1,1,4,4) = suma de toda la matriz = 136
    cout << "query(1,1,4,4) = " << query(1, 1, 4, 4) << endl;  // 136

    // Actualizar celda (2,3) += 100
    update(2, 3, 100);

    // query(2,2,3,4) = 6+107+8+10+11+12 = 154
    cout << "query(2,2,3,4) = " << query(2, 2, 3, 4) << endl;  // 154

    return 0;
}
```

</details>

<details>
<summary>🔓 Fenwick 2D (range update + range query) — Intentá implementarlo antes de ver</summary>

### Fenwick 2D con range update + range query

```cpp
#include <iostream>
using namespace std;

const int MAXN = 105;
int N, M;

// Necesitamos 4 BIT 2D (equivalente al doble Fenwick en 1D, pero en 2D)
long long B1[MAXN][MAXN];  // almacena D[i][j]
long long B2[MAXN][MAXN];  // almacena i * D[i][j]
long long B3[MAXN][MAXN];  // almacena j * D[i][j]
long long B4[MAXN][MAXN];  // almacena i * j * D[i][j]

// Point update sobre un BIT 2D (subir en ambas dimensiones)
void bit_update(long long bit[][MAXN], int x, int y, long long val) {
    for (int i = x; i <= N; i += i & (-i))
        for (int j = y; j <= M; j += j & (-j))
            bit[i][j] += val;
}

// Prefix query sobre un BIT 2D (bajar en ambas dimensiones)
long long bit_prefix(long long bit[][MAXN], int x, int y) {
    long long sum = 0;
    for (int i = x; i > 0; i -= i & (-i))
        for (int j = y; j > 0; j -= j & (-j))
            sum += bit[i][j];
    return sum;
}

// Range update: sumar delta al rectángulo (x1,y1) a (x2,y2)
// Toca 4 esquinas en cada uno de los 4 BITs
void range_update(int x1, int y1, int x2, int y2, long long delta) {
    // Para cada esquina, actualizamos los 4 BITs
    // Esquina (x, y) con signo s:
    auto touch = [&](int x, int y, long long s) {
        bit_update(B1, x, y, s * delta);
        bit_update(B2, x, y, s * delta * x);
        bit_update(B3, x, y, s * delta * y);
        bit_update(B4, x, y, s * delta * x * y);
    };

    touch(x1,     y1,     +1);  // encender
    touch(x1,     y2 + 1, -1);  // apagar derecho
    touch(x2 + 1, y1,     -1);  // apagar abajo
    touch(x2 + 1, y2 + 1, +1);  // corregir esquina
}

// Prefix sum: suma de (1,1) hasta (x,y)
// Fórmula 2D análoga a (i+1)*S1 - S2 en 1D
long long prefix(int x, int y) {
    return (long long)(x + 1) * (y + 1) * bit_prefix(B1, x, y)
         - (long long)(y + 1) * bit_prefix(B2, x, y)
         - (long long)(x + 1) * bit_prefix(B3, x, y)
         + bit_prefix(B4, x, y);
}

// Range query: suma del rectángulo (x1,y1) a (x2,y2)
// Inclusión-exclusión con 4 prefijos
long long query(int x1, int y1, int x2, int y2) {
    return prefix(x2, y2)
         - prefix(x1 - 1, y2)
         - prefix(x2, y1 - 1)
         + prefix(x1 - 1, y1 - 1);
}

int main() {
    N = 4; M = 4;

    // range_update(2,2,3,4, +3): sumar 3 al rectángulo (2,2)-(3,4)
    range_update(2, 2, 3, 4, 3);

    // La matriz ahora:
    // [0, 0, 0, 0]
    // [0, 3, 3, 3]
    // [0, 3, 3, 3]
    // [0, 0, 0, 0]

    cout << "query(2,2,3,4) = " << query(2, 2, 3, 4) << endl;  // 18
    cout << "query(1,1,4,4) = " << query(1, 1, 4, 4) << endl;  // 18
    cout << "query(2,3,3,4) = " << query(2, 3, 3, 4) << endl;  // 12

    // Otro update: sumar 5 a todo el rectángulo (1,1)-(4,4)
    range_update(1, 1, 4, 4, 5);

    // Ahora:
    // [5, 5, 5, 5]
    // [5, 8, 8, 8]
    // [5, 8, 8, 8]
    // [5, 5, 5, 5]

    cout << "\nDespues de range_update(1,1,4,4, +5):" << endl;
    cout << "query(1,1,4,4) = " << query(1, 1, 4, 4) << endl;  // 98
    cout << "query(2,2,3,4) = " << query(2, 2, 3, 4) << endl;  // 48

    return 0;
}
```

**¿Por qué 4 BITs?** Es la extensión del doble Fenwick 1D a 2D:

- En 1D: la fórmula $\text{Prefix}(i) = (i+1) \cdot S_1 - S_2$ necesita **$2$ sumas** → $2$ BITs
- En 2D: la fórmula tiene **$4$ términos** (combinaciones de multiplicar por $x$, por $y$, por ambos, o por ninguno) → $4$ BITs

Cada BIT almacena una variante de la diferencia 2D:
| BIT | Almacena | Para qué |
|-----|----------|----------|
| B1 | $D[i][j]$ | La diferencia pura |
| B2 | $i \cdot D[i][j]$ | Corrección por posición de fila |
| B3 | $j \cdot D[i][j]$ | Corrección por posición de columna |
| B4 | $i \cdot j \cdot D[i][j]$ | Corrección cruzada |

</details>

</details>


## Problemas para practicar

### Fenwick clásico (point update + range query)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) | LeetCode | Media |
| [Static Range Sum Queries](https://cses.fi/problemset/task/1646) | CSES | Fácil |
| [Dynamic Range Sum Queries](https://cses.fi/problemset/task/1648) | CSES | Media |
| [Inversion Count](https://www.spoj.com/problems/INVCNT/) | SPOJ | Media |
| [Distinct Values Queries](https://cses.fi/problemset/task/1734) | CSES | Media |

### Range update + Point query (1 BIT sobre diferencias)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Range Update Queries](https://cses.fi/problemset/task/1651) | CSES | Media |
| [Little Girl and Maximum Sum](https://codeforces.com/contest/276/problem/C) | Codeforces | Media |
| [B. Greg and Array](https://codeforces.com/contest/295/problem/A) | Codeforces | Media |

### Range update + Range query (doble Fenwick)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Polynomial Queries](https://cses.fi/problemset/task/1736) | CSES | Difícil |
| [Subarray Sum Queries](https://cses.fi/problemset/task/1190) | CSES | Difícil |
| [E. Turn Off The TV](https://codeforces.com/contest/863/problem/E) | Codeforces | Difícil |

### Fenwick 2D (point update + rectangle query)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Forest Queries](https://cses.fi/problemset/task/1652) | CSES | Media |
| [2D Region Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-2d-mutable/) | LeetCode | Difícil |
| [Matrix Sum Queries](https://www.spoj.com/problems/MATSUM/) | SPOJ | Media |
| [Stars](https://acm.timus.ru/problem.aspx?space=1&num=1028) | Timus | Media |

### Fenwick 2D (range update + range query)

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Forest Queries II](https://cses.fi/problemset/task/1739) | CSES | Difícil |
| [Template: 2D BIT Range Update](https://codeforces.com/blog/entry/88013) | Codeforces (blog) | Referencia |

### Desafíos avanzados

| Problema | Plataforma | Dificultad |
|----------|-----------|------------|
| [Nested Ranges Count](https://cses.fi/problemset/task/2169) | CSES | Difícil |
| [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | LeetCode | Difícil |
| [Salary Queries](https://cses.fi/problemset/task/1144) | CSES | Difícil |
