# Guía de Rescate: Algoritmos Metaheurísticos

## 1. Optimización por Colonia de Hormigas (ACO)

* **¿Qué resuelve?** Problemas combinatorios/discretos (ej. Agente Viajero - TSP).

* **Idea:** Las hormigas construyen soluciones en un grafo guiadas por memoria colectiva (**feromona**, $\tau$) y visibilidad local (**heurística**, $\eta = 1/\text{distancia}$).

### Fórmulas clave

1. **Probabilidad de moverse del nodo** $i$ **al** $j$**:**
   

   $$
   P_{ij}^k = \frac{[\tau_{ij}]^\alpha [\eta_{ij}]^\beta}{\sum_{l \in N_i^k} [\tau_{il}]^\alpha [\eta_{il}]^\beta}
   $$

2. **Actualización de feromona (Evaporación + Depósito):**
   

   $$
   \tau_{ij} \leftarrow (1 - \rho)\tau_{ij} + \sum_{k=1}^m \Delta \tau_{ij}^k
   $$

   
   *(donde* $\Delta \tau_{ij}^k = Q / L_k$ *si la hormiga* $k$ *pasó por ahí;* $L_k$ *es el costo de su ruta).*

### Preguntas típicas de examen

* **¿Qué pasa si** $\alpha = 0$**?** Ignora la feromona; se vuelve una búsqueda voraz (*greedy*).

* **¿Qué pasa si** $\beta = 0$**?** Solo usa feromona; converge rápido a óptimos locales.

* **¿Para qué sirve** $\rho \in (0,1]$ **(tasa de evaporación)?** Para olvidar caminos malos y evitar convergencia prematura.

## 2. Optimización por Enjambre de Partículas (PSO)

* **¿Qué resuelve?** Optimización continua (espacios reales). No usa cruza ni mutación.

* **Idea:** Partículas vuelan por el espacio ajustando su velocidad según su propia experiencia ($pBest$) y la del grupo ($gBest$).

### Fórmulas clave

1. **Nueva Velocidad (3 componentes):**
   

   $$
   \mathbf{v}_i(t+1) = \underbrace{w \mathbf{v}_i(t)}_{\text{Inercia}} + \underbrace{c_1 r_1 (pBest_i - \mathbf{x}_i(t))}_{\text{Cognitivo (propio)}} + \underbrace{c_2 r_2 (gBest - \mathbf{x}_i(t))}_{\text{Social (grupo)}}
   $$

2. **Nueva Posición:**
   

   $$
   \mathbf{x}_i(t+1) = \mathbf{x}_i(t) + \mathbf{v}_i(t+1)
   $$

### Preguntas típicas de examen

* $w$ **(Inercia):** Controla el balance exploración/explotación ($w$ alto = explora más; $w$ bajo = explota local).

* $c_1$ **y** $c_2$**:** Constantes de aceleración (cognitiva y social). $r_1, r_2 \sim U(0,1)$ dan aleatoriedad.

* **Diferencia entre** $pBest$ **y** $gBest$**:** $pBest$ es el récord personal de la partícula; $gBest$ es el récord histórico de todo el enjambre.

## 3. Evolución Diferencial (DE)

* **¿Qué resuelve?** Optimización continua. Destaca porque su mutación usa diferencias entre vectores de la misma población.

### Ciclo estricto (en este orden)

Para cada vector objetivo $\mathbf{x}_{i,G}$:

1. **Mutación (Crea vector mutante** $\mathbf{v}_{i,G}$**):**
   Elige 3 vectores aleatorios distintos entre sí y distintos a $i$ ($r_1 \neq r_2 \neq r_3 \neq i$):
   

   $$
   \mathbf{v}_{i,G} = \mathbf{x}_{r_1,G} + F \cdot (\mathbf{x}_{r_2,G} - \mathbf{x}_{r_3,G})
   $$

   * $F \in [0, 2]$: **Factor de escala** (controla qué tan grande es el paso de mutación).

2. **Cruza / Recombinación (Crea vector de prueba** $\mathbf{u}_{i,G}$**):**
   Mezcla genes del original ($\mathbf{x}$) y el mutante ($\mathbf{v}$) para cada dimensión $j$:
   

   $$
   u_{j,i,G} = \begin{cases} v_{j,i,G} & \text{si } (\text{rand}_j \le CR) \text{ o } (j = j_{\text{rand}}) \\ x_{j,i,G} & \text{en otro caso} \end{cases}
   $$

   * $CR \in [0,1]$: Probabilidad de cruza.

   * $j_{\text{rand}}$**:** Índice aleatorio obligatorio que garantiza que $\mathbf{u}$ herede al menos 1 valor del mutante $\mathbf{v}$.

3. **Selección (Elitismo 1 a 1):**
   Compite el hijo ($\mathbf{u}$) contra su padre ($\mathbf{x}$). Pasa el mejor (asumiendo minimización):
   

   $$
   \mathbf{x}_{i,G+1} = \begin{cases} \mathbf{u}_{i,G} & \text{si } f(\mathbf{u}_{i,G}) \le f(\mathbf{x}_{i,G}) \\ \mathbf{x}_{i,G} & \text{en otro caso} \end{cases}
   $$

## 4. Sistemas Inmunes Artificiales (AIS / ASI)

* **¿Qué resuelve?** Optimización, reconocimiento de patrones y detección de anomalías.

### Diccionario Biológico $\rightarrow$ Computacional

* **Antígeno (Ag):** El problema a resolver (función objetivo / datos).

* **Anticuerpo (Ab):** Una solución candidata.

* **Afinidad:** Calidad de la solución (*fitness*) o similitud entre anticuerpos.

### Modelos principales

1. **Selección Clonal (CLONALG) — *Para optimización*:**

   * Se mide afinidad con el antígeno.

   * **Clonación:** Los mejores anticuerpos producen **más clones**.

   * **Hipermutación somática:** Mutación inversamente proporcional a la afinidad (**los mejores mutan poco** para refinar; **los peores mutan mucho** para explorar).

   * **Reemplazo:** Los mejores clones sustituyen a los peores de la población.

2. **Selección Negativa (NSA) — *Para anomalías/seguridad*:**

   * Se generan detectores aleatorios y se eliminan los que reaccionan a lo "propio" (datos normales). Los sobrevivientes detectan lo "no propio" (intrusos/fallas).

3. **Redes Inmunes (aiNet):**

   * Los anticuerpos se estimulan o suprimen entre sí para eliminar soluciones redundantes y mantener diversidad.

## Chuleta Comparativa Express

| Algoritmo | Espacio | Operador Estrella | Parámetros Clave | 
| ----- | ----- | ----- | ----- | 
| **ACO** | Discreto / Grafos | Feromona + Heurística | $\alpha, \beta, \rho$ | 
| **PSO** | Continuo | Ecuación de Velocidad | $w, c_1, c_2$ | 
| **DE** | Continuo | Mutación Diferencial | $F, CR, NP$ | 
| **AIS** | Ambos | Clonación + Hipermutación | Tasa de clonación y mutación | 
