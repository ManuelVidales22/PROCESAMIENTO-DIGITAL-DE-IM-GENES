# Sustentación — Control 2: Segmentación de imágenes

**Notebook:** `Control2.ipynb`
**Objetivo:** aplicar un mismo pipeline de segmentación a cuatro imágenes de naturaleza muy distinta y analizar cómo hay que adaptar cada paso, en especial la **morfología matemática**, a cada tipo de imagen.

```
Imagen ─► 0. Suavizado ─► 1. Canny ─► 2. Otsu ─► 3. MORFOLOGÍA ─► 4. Marcadores + Watershed ─► 5. Histograma de bordes
                              │                                          ▲
                              └──── magnitud del gradiente (relieve) ────┘
```

Todas las técnicas se implementaron **a mano con NumPy**: convolución, Canny, Otsu, erosión, dilatación, apertura, cierre, etiquetado de componentes y watershed. No se usó OpenCV ni scikit-image para el procesamiento; solo se usan `PIL`, `nibabel` y `pydicom` para **leer** los archivos y `matplotlib` para graficar.

---

## Reparto: una persona por imagen

Cada persona presenta **el pipeline completo de su imagen**: la imagen y su preparación, los pasos 0 a 5, la morfología con sus figuras y los resultados.

| Persona | Imagen | Secciones del notebook | Lo que hace especial a su pipeline |
|---|---|---|---|
| **Persona 1** | **Imagen plana** (androide) | 2.1 · 4.1 + "Detalle del Paso 3" | Caso base. **Explica la teoría general** (Canny, Otsu, morfología, cómo leer las figuras, watershed) con el ejemplo más simple. |
| **Persona 2** | **Resonancia FLAIR de epilepsia** | 2.2 · 4.2 + "Detalle del Paso 3" | Otsu en dos niveles, morfología con radios mínimos y **validación con Dice**. |
| **Persona 3** | **Resonancia T2 con tumor** | 2.3 · 4.3 + "Detalle del Paso 3" | Separa **núcleo y edema**: el edema se construye con morfología y operaciones de conjuntos, y hay 3 marcadores. |
| **Persona 4** | **Tomografía de cráneo** | 2.4 · 4.4 + "Detalle del Paso 3" | Trabaja en **unidades Hounsfield**, usa Otsu invertido y radios distintos para apertura y cierre. **Cierra con las conclusiones.** |

Tiempo sugerido: unos 5 minutos por persona. La Persona 1 puede tomar 1 o 2 minutos más porque explica la teoría común.

---

# PERSONA 1 — Pipeline de la imagen plana (y teoría general)

> **Mostrar en el notebook:** la tabla del inicio, la sección **2.1** (carga), la celda de funciones de morfología con la celda **"Ejemplo: qué hace cada operación morfológica"**, y la sección **4.1** con su **"Detalle del Paso 3"**.

**Frase para abrir:** "Vamos a aplicar el mismo pipeline de cinco pasos a cuatro imágenes. Yo lo explico con la imagen más sencilla, una foto, y mis compañeros muestran qué cambia en las imágenes médicas."

## La imagen y su preparación
- **Archivo:** `imagenes/imagen plana/androide.png`, una foto RGB de 8 bits de un androide rosado sobre un fondo gris con granos de arroz.
- **Por qué se eligió:** es un caso controlado con bordes rectos y sirve de referencia para las imágenes médicas.
- **Preparación:**
  - Se reduce a un máximo de 400 px de lado (queda en 300×400) para que los algoritmos hechos a mano corran rápido.
  - Se trabaja con el canal **R − B**: en el fondo gris R ≈ B, así que la resta lo deja oscuro, mientras que el androide queda brillante. Da más contraste que pasar la foto a gris.

## Paso 0: Suavizado gaussiano y Sobel
- **Suavizado:** convolución con un **kernel gaussiano 5×5 (σ = 1,2)**. Reduce el ruido y la textura fina, para que Canny no detecte el grano como bordes y Otsu vea un histograma más limpio.
- **Sobel** sobre la imagen suavizada: Gx y Gy con las máscaras de Sobel y magnitud `√(Gx² + Gy²)`. Esta magnitud es el **relieve** que inunda el watershed en el paso 4.

## Paso 1: Canny
1. Suavizado gaussiano 3×3 y gradientes con Sobel.
2. Dirección del gradiente cuantizada en **4 sectores: 0°, 45°, 90° y 135°**.
3. **Supresión de no máximos:** un píxel se queda solo si es el máximo a lo largo de su dirección, lo que deja bordes de 1 píxel de grosor.
4. **Histéresis:** los bordes fuertes (≥ 8 % del máximo, `pct_alto = 0,08`) se aceptan. Los débiles (≥ 30 % del umbral alto) solo sobreviven si tocan uno fuerte.

En esta imagen Canny encuentra la silueta y también los granos de arroz, pero eso no afecta: la segmentación la decide Otsu.

## Paso 2: Otsu
Otsu prueba todos los umbrales y elige el que **maximiza la varianza entre clases**:

$$\sigma_B^2(t) = n_{fondo}(t)\; n_{objeto}(t)\; \big(\mu_{fondo}(t) - \mu_{objeto}(t)\big)^2$$

- Umbral de Otsu: **109,7**. Se multiplica por **0,85** (queda en **93,3**) para no perder las zonas en sombra del androide.

## Paso 3: Morfología (teoría general)

Otsu decide píxel por píxel, sin mirar a los vecinos, así que su máscara puede traer **ruido**: puntos sueltos, huecos, puentes finos y bordes dentados. La morfología corrige eso comparando cada vecindario con un **elemento estructural B**.

| Operación | Regla | Efecto |
|---|---|---|
| **Erosión** A ⊖ B | El píxel queda si **B cabe completo** dentro del objeto | Adelgaza: borra objetos más pequeños que B y rompe puentes finos |
| **Dilatación** A ⊕ B | El píxel queda si **B toca al menos un** píxel del objeto | Engrosa: rellena huecos y une objetos cercanos |
| **Apertura** | Erosión y luego dilatación | Limpia el **exterior**: borra ruido y salientes **sin cambiar el tamaño** de lo que queda |
| **Cierre** | Dilatación y luego erosión | Limpia el **interior**: rellena huecos y grietas **sin engrosar** el objeto |

**Elementos estructurales** (función `crear_elemento_estructural`):
```
Cuadrado r=1      Disco r=1 = Rombo r=1 = Cruz r=1     Disco r=2          Disco r=3
1 1 1             0 1 0                                0 0 1 0 0          0 0 0 1 0 0 0
1 1 1             1 1 1                                0 1 1 1 0          0 1 1 1 1 1 0
1 1 1             0 1 0                                1 1 1 1 1          0 1 1 1 1 1 0
(8 vecinos)       (4 vecinos)                          0 1 1 1 0          1 1 1 1 1 1 1
                                                       0 0 1 0 0          0 1 1 1 1 1 0
                                                                          0 1 1 1 1 1 0
                                                                          0 0 0 1 0 0 0
```
- La **forma** de B debe parecerse a la del objeto: el **disco** respeta contornos curvos y el **cuadrado** conserva esquinas rectas.
- El **radio** debe ser **mayor que el ruido** y **menor que el objeto**. Es la decisión más importante.
- Con radio 1, el disco, el rombo y la cruz son **el mismo elemento**. Las formas se diferencian a partir del radio 2.
- **Borde de la imagen:** antes de recorrer la máscara, se extiende repitiendo el último píxel (`np.pad(..., mode="edge")`), para que la orilla también se procese.

**Ejemplo didáctico (celda "Ejemplo"):** una máscara pequeña con un hueco, un saliente fino y un punto de ruido.
- La **erosión** borra el ruido y el saliente.
- La **dilatación** rellena el hueco.
- La **apertura** quita el ruido y el saliente conservando el bloque.
- El **cierre** rellena el hueco sin quitar nada.

**Cómo leer las figuras "Detalle del Paso 3"** (las usan todos los compañeros):
- **Columnas:** una por operación. La apertura y el cierre se separan en su erosión y su dilatación.
- **Fila 1:** la máscara completa. En **rojo**, los píxeles que se apagaron (1 → 0); en **verde**, los que se encendieron (0 → 1).
- **Fila 2:** un zoom de 11×11 en **0 y 1**, en la zona con más cambios.
- **Fila 3:** el elemento B usado.
- **Regla:** en las erosiones solo hay rojo y en las dilataciones solo verde.

**Morfología de esta imagen — cuadrado, radio 1:**
```python
mascara_limpia = cierre(apertura(otsu, radio=1), radio=1)   # cuadrado 3×3
semillas       = erosion(mascara_limpia, radio=1)
fondo_seguro   = erosion(fondo, radio=3)
```

| Etapa | Píxeles | Componentes |
|---|---|---|
| Otsu | 18 594 | 1 |
| Apertura r=1 | 18 594 | 1 |
| Cierre r=1 (máscara limpia) | 18 594 | 1 |
| Erosión r=1 (semillas) | 17 246 | 1 |

- **Por qué cuadrado:** el androide está hecho de **rectángulos**, y el cuadrado conserva sus esquinas a 90°; un disco las redondearía.
- **Por qué radio 1:** las antenas y las piernas son finas, y un radio mayor las cortaría.
- **Figura 3a:** la erosión de la apertura quita una capa del borde (rojo) y la dilatación la devuelve igual (verde). El resultado neto es **cero cambios**, porque el **suavizado ya dejó limpia la máscara**.
- **Figura 3b:** la erosión quita 1 348 píxeles del borde y deja **una semilla** bien adentro del objeto.

## Paso 4: Marcadores y Watershed
- **Idea:** la magnitud de Sobel se ve como un **relieve**. Las zonas homogéneas son valles y los bordes son crestas.
- **Inundación:** el agua sale de los **marcadores** y avanza siempre por el píxel más bajo, con una cola de prioridad (`heapq`). Donde se encuentran aguas de marcadores distintos queda la frontera, sobre las crestas, es decir, sobre los bordes.
- **Marcadores:**
  - **Objetos (1…N):** las semillas de la morfología, numeradas con etiquetado de componentes en vecindad 8.
  - **Fondo seguro (N+1):** el fondo erosionado con radio 3, lejos del borde dudoso.
- **Por qué hacen falta:** sin marcadores el watershed **sobresegmenta**, porque cada mínimo local genera una región.

## Paso 5: Histograma de bordes por dirección
Cuenta los píxeles de borde de Canny de cada dirección que caen dentro del objeto segmentado. Se presenta en barras verticales con el porcentaje de cada dirección:

| 0° | 45° | 90° | 135° |
|---|---|---|---|
| 579 (41 %) | 102 (7 %) | 601 (42 %) | 139 (10 %) |

**0° y 90° suman el 83 %**, lo que es coherente con un objeto hecho de rectángulos.

## Resultados
- **1 región:** la silueta completa del androide, sin huecos ni fragmentos.
- El contorno final coincide con el androide en la imagen original.
- Los granos de arroz no entran en la segmentación.

> **Paso a la Persona 2:** "En una foto limpia el pipeline funciona casi solo. Ahora veamos qué pasa con una resonancia real de un paciente con epilepsia, donde la lesión es difícil de ver."

### Preguntas para la Persona 1
- **¿Por qué apertura y luego cierre, y no al revés?** Si se cerrara primero, la dilatación uniría los puntos de ruido al objeto y ya no se podrían quitar.
- **¿Diferencia entre erosión y apertura?** La erosión encoge todo lo que sobrevive. La apertura recupera el tamaño de lo que sobrevivió y solo elimina lo que era más pequeño que B.
- **¿Por qué la apertura y el cierre no cambian nada aquí?** Porque el suavizado gaussiano ya dejó la máscara de Otsu sin ruido ni huecos.
- **¿Por qué el watershed se hace sobre el gradiente y no sobre la imagen?** Porque los bordes son crestas del gradiente, y así las fronteras del watershed caen sobre ellos.
- **¿Para qué el fondo seguro?** Para que el marcador del fondo empiece lejos del borde, y la frontera exacta la decida el gradiente y no el umbral.

---

# PERSONA 2 — Pipeline de la resonancia FLAIR de epilepsia

> **Mostrar en el notebook:** la sección **2.2** (carga y ROI) y la sección **4.2** con su **"Detalle del Paso 3"**.

**Frase para abrir:** "Esta es una resonancia real de un paciente con epilepsia. La lesión es una displasia cortical, difícil de ver a simple vista, y tenemos la máscara de los radiólogos para medir qué tan bien la segmentamos."

## La imagen y su preparación
- **Paciente `sub-00010`** del dataset público **OpenNeuro ds004199** (Universidad de Bonn): epilepsia por **displasia cortical focal tipo II**, hemisferio derecho, lóbulos temporal y occipital.
- **Formato:** volumen NIfTI 3D de 160×256×256 vóxeles de 1 mm, en secuencia **FLAIR**. En FLAIR el líquido se ve oscuro y la displasia se ve **hiperintensa**.
- **Máscara de la lesión** (`*_FLAIR_roi.nii.gz`): 1 = lesión, 0 = resto, en la misma rejilla del FLAIR. De ella sale todo:
  - Coordenadas de la lesión: 16 345 vóxeles, x 102–141, y 44–94, z 128–165.
  - El **corte axial con más lesión**: z = 145, con 813 píxeles de lesión.
  - La **ROI**: la caja de la lesión en ese corte más 15 px de margen (80×69 px, unos 8 × 7 cm).
- La intensidad se escala a [0, 255] recortando en el percentil 99,5.

## Paso 0: Suavizado
Gaussiano **5×5 con σ = 1,5**, un poco más fuerte que en la foto, porque el FLAIR tiene un grano fino que llena Canny de bordes falsos.

## Paso 1: Canny
- Umbrales más exigentes que en la foto (`pct_alto = 0,25`, `pct_bajo = 0,40`), para quedarse solo con los bordes anatómicos.
- Su magnitud del gradiente es el relieve del watershed.

## Paso 2: Otsu en dos niveles
Un solo umbral no basta porque hay **tres grupos**: líquido (oscuro), tejido y lo hiperintenso.
1. **Otsu 1 = 94,9:** separa el líquido del tejido.
2. **Otsu 2 = 164,1:** aplicado **solo a los píxeles de tejido**, separa lo hiperintenso (la lesión y la corteza brillante).

## Paso 3: Morfología — disco y rombo de radio pequeño
```python
mascara_limpia = cierre(apertura(otsu, B=disco_1), B=disco_1)
semillas       = apertura(erosion(mascara_limpia, B=disco_2), B=rombo_1)
fondo_seguro   = erosion(fondo, radio=2)
```

| Etapa | Píxeles | Componentes |
|---|---|---|
| Otsu (2 niveles) | 1 826 | 9 |
| Apertura disco r=1 | 1 741 | 10 |
| Cierre disco r=1 (máscara limpia) | 1 782 | 9 |
| Erosión disco r=2 | 1 063 | 7 |
| Apertura rombo r=1 (semillas) | 1 017 | **5** |

- **Por qué disco:** la corteza y la lesión tienen **bordes curvos**; un cuadrado dejaría contornos escalonados.
- **Por qué radios tan pequeños:** la ROI es pequeña y la lesión ocupa franjas de pocos píxeles. Un disco de radio 3 la borraría.
- **Lo que se ve en la figura 3a (limpieza):**
  1. La **apertura** quita 85 píxeles de ruido (rojo). Sube de 9 a 10 componentes porque corta un puente fino.
  2. El **cierre** agrega 41 píxeles (verde): une lo separado por grietas de 1 px y rellena huecos (vuelve a 9).
- **Lo que se ve en la figura 3b (semillas):**
  3. La **erosión con disco r=2** reduce la máscara a sus núcleos y elimina las franjas delgadas (de 9 a 7 componentes).
  4. La **apertura con rombo r=1** borra dos fragmentos más (de 7 a 5).
- **Resultado:** 5 semillas, es decir, **5 regiones** en el watershed.

## Paso 4: Watershed
- **Marcadores:** las 5 semillas más el fondo seguro (fondo erosionado con radio 2).
- **Relieve:** la magnitud del gradiente de Canny.
- **Resultado:** **5 regiones**. Una corresponde a la lesión y 4 a corteza hiperintensa sana.

## Paso 5: Histograma de bordes
En barras horizontales se compara la dirección de los bordes **dentro de lo segmentado** con la dirección **dentro de la lesión real**:

| | 0° | 45° | 90° | 135° |
|---|---|---|---|---|
| Segmentación | 82 | 36 | 29 | 12 |
| Lesión (máscara) | 45 | 22 | 4 | 0 |

En los dos casos domina 0°, así que la forma de lo segmentado se parece a la de la lesión. La segmentación tiene más bordes porque incluye corteza sana.

## Resultados

| Métrica (vs. máscara de los radiólogos) | Otsu | Watershed |
|---|---|---|
| **Dice** | 0,56 | **0,62** |
| Sensibilidad | — | **0,97** |
| Precisión | — | 0,46 |

- El **watershed mejora a Otsu** (de 0,56 a 0,62), porque la morfología y el watershed separan la lesión de la corteza vecina.
- **Sensibilidad 0,97:** casi toda la lesión queda detectada.
- **Precisión 0,46:** la mitad de lo segmentado es corteza sana, porque en FLAIR la corteza normal **también es hiperintensa**. Es la principal limitación de un método basado solo en intensidad.
- **Comparación con otros pacientes probados:**

| Paciente | Píxeles de lesión en el corte | Dice |
|---|---|---|
| sub-00024 | 87 | 0,19 |
| sub-00146 | 152 | 0,33 |
| sub-00001 | 279 | 0,46 |
| **sub-00010** | **813** | **0,62** |

  Cuanto más grande es la lesión, mejor funciona el método. Por eso se eligió sub-00010.
- En la figura final, las flechas señalan **"Lesión (displasia)"** y **"Corteza hiperintensa"**.

> **Paso a la Persona 3:** "Aquí la lesión tenía un solo nivel de brillo. En el tumor hay dos, y eso permite separar dos zonas con significado clínico."

### Preguntas para la Persona 2
- **¿Por qué Otsu en dos niveles?** Porque hay tres grupos de intensidad; un solo umbral solo separa dos.
- **¿Por qué disco y no cuadrado?** Porque los contornos anatómicos son curvos.
- **¿Si con radio 1 el disco y el rombo son iguales, por qué se usan los dos?** Con radio 1 son la misma cruz de 5 píxeles. Se dejaron con su nombre para que el código escale: con radio 2 o más ya darían resultados diferentes.
- **¿Por qué la precisión es baja?** Porque la corteza sana es tan brillante como la lesión en FLAIR; la intensidad sola no las distingue.
- **¿Cómo se valida?** Con la máscara de referencia del dataset: Dice, sensibilidad y precisión.

---

# PERSONA 3 — Pipeline de la resonancia T2 con tumor

> **Mostrar en el notebook:** la sección **2.3** (carga y ROI) y la sección **4.3** con su **"Detalle del Paso 3"**.

**Frase para abrir:** "En esta resonancia hay un tumor que cruza la línea media. Tiene un núcleo muy brillante y alrededor edema, y vamos a separarlos."

## La imagen y su preparación
- **Archivo:** `imagenes/resonancia tumor/IM-0001-0020.dcm`, un corte axial **T2 turbo spin echo** (Siemens, 1,5 T) de 448×364 píxeles de **0,51 mm**.
- Se ve una masa **hiperintensa y heterogénea** que **cruza la línea media**.
- No trae máscara, así que la **ROI se fijó a mano** alrededor de la masa: filas 140–300 y columnas 80–250 (160×170 px).
- Como el DICOM trae el tamaño de píxel, las áreas se reportan en **cm²**.

## Paso 0: Suavizado
Gaussiano **5×5 con σ = 1,5**.

## Paso 1: Canny
`pct_alto = 0,20` y `pct_bajo = 0,40`. Su gradiente es el relieve del watershed.

## Paso 2: Otsu en dos niveles
En T2 tanto el tumor como el edema son brillantes, y el núcleo lo es todavía más:
1. **Otsu 1 = 134,4:** marca **toda la lesión** (núcleo + edema).
2. **Otsu 2 = 192,6:** dentro de la lesión, marca solo el **núcleo**.

## Paso 3: Morfología — disco r=2 para limpiar y disco r=3 para las semillas
```python
lesion_limpia = cierre(apertura(otsu_lesion, B=disco_2), B=disco_2)
nucleo_limpio = cierre(apertura(otsu_nucleo, B=disco_2), B=disco_2)
edema         = lesion_limpia AND NOT nucleo_limpio          # operación de conjuntos
semilla_nucleo = erosion(nucleo_limpio, B=disco_3)
semilla_edema  = erosion(edema,         B=disco_3)
semilla_fondo  = erosion(NOT lesion_limpia, radio=4)
```

| Máscara | Otsu (px / comp.) | Tras apertura + cierre | Semilla (erosión) |
|---|---|---|---|
| Lesión completa | 10 451 px / 14 | 10 254 px / 8 | — |
| Núcleo | 2 710 px / 12 | 2 669 px / **2** | 1 907 px / 2 |
| Edema (= lesión − núcleo) | — | 7 585 px / 8 | 4 567 px / 8 |
| Fondo (= no lesión) | — | — | 12 388 px / 1 |

- **Por qué disco r=2 (figura 3a, núcleo):** el tumor es grande y su núcleo es **heterogéneo**, con puntos oscuros dentro (necrosis o calcificaciones).
  - La **apertura** quita 91 píxeles (rojo): los surcos brillantes delgados, que son líquido en T2 y que Otsu confundía con tumor. El núcleo pasa de **12 a 2 componentes**.
  - El **cierre** agrega 50 píxeles (verde): rellena los huecos oscuros del interior para que el núcleo quede como una sola masa.
- **El edema se construye con una operación de conjuntos:** lesión limpia **AND NOT** núcleo limpio. La morfología no solo limpia, también permite **componer regiones** a partir de otras.
- **Por qué disco r=3 para las semillas (figura 3b):** al erosionar el núcleo y el edema por separado, sus semillas quedan **separadas por una franja de al menos 3 px**. Esa franja es la zona de transición dudosa entre núcleo y edema, y la decide el watershed.
- **Fondo seguro con radio 4:** más alejado que en las otras imágenes, porque el edema se desvanece gradualmente hacia el tejido sano.

## Paso 4: Watershed con tres marcadores
- **Marcadores:** **1 = núcleo**, **2 = edema** y **3 = fondo**.
- El watershed inunda el gradiente desde las tres semillas y decide la **frontera núcleo-edema** siguiendo el borde real, no el umbral.
- En la figura final, las flechas señalan **"Núcleo del tumor"**, cuya etiqueta va abajo para no taparlo, y **"Edema"**.

## Paso 5: Histograma de bordes
Barras apiladas al 100 % que comparan el núcleo con el edema:

| | 0° | 45° | 90° | 135° |
|---|---|---|---|---|
| Núcleo | 44 % | 15 % | 21 % | 21 % |
| Edema | 49 % | 15 % | 16 % | 20 % |

- En el **núcleo** las direcciones están más repartidas, lo que refleja un contorno **irregular**.
- En el **edema** domina 0°, porque se extiende en sentido horizontal hacia el otro hemisferio.

## Resultados

| Zona | Umbral de Otsu | Área en el corte |
|---|---|---|
| Lesión completa | ≥ 134,4 | 28,1 cm² |
| **Núcleo** | ≥ 192,6 | **6,93 cm²** |
| **Edema** | entre 134,4 y 192,6 | **21,20 cm²** |

- El edema es unas **3 veces** el área del núcleo y **cruza la línea media**.
- **Limitación:** al edema se le pegan la **hoz del cerebro** y algunos surcos, porque en T2 el líquido es igual de brillante que el edema.

> **Paso a la Persona 4:** "Hasta aquí trabajamos con intensidades de resonancia. La tomografía mide otra cosa, la densidad en unidades Hounsfield, y eso cambia el pipeline."

### Preguntas para la Persona 3
- **¿Cómo se obtuvo el edema si Otsu no lo da directo?** Con una operación de conjuntos: lesión AND NOT núcleo, sobre las máscaras ya limpias.
- **¿Por qué el cierre es importante aquí?** Porque el núcleo tiene huecos oscuros (necrosis); sin el cierre quedaría fragmentado.
- **¿Por qué disco r=3 para las semillas?** Para dejar una franja de transición entre núcleo y edema que la decida el watershed por el gradiente.
- **¿Cómo se valida sin máscara?** Con las áreas en cm², calculadas con el tamaño de píxel del DICOM, y viendo que la segmentación coincide con la masa visible.

---

# PERSONA 4 — Pipeline de la tomografía de cráneo (y conclusiones)

> **Mostrar en el notebook:** la sección **2.4** (carga y ROI) y la sección **4.4** con su **"Detalle del Paso 3"**.

**Frase para abrir:** "La tomografía no mide intensidad de señal, sino densidad física en unidades Hounsfield. Hay tres materiales muy distintos (aire, tejido y hueso), y eso cambia cómo umbralizamos y cómo usamos la morfología."

## La imagen y su preparación
- **Serie:** `Series 201 [CT - CRÁNEO SANS]`, 11 cortes DICOM de 512×512.
- Los cortes se ordenan por su posición z y se pasan a **unidades Hounsfield**: `HU = valor × RescaleSlope + RescaleIntercept`.
- Se usa el corte al 55 % de la serie (corte 6) y una **ROI central** (filas 30–70 %, columnas 32–68 %).
- La serie solo cubre la **base del cráneo** (z de −9 a 14 mm): se ven los lóbulos temporales, la fosa posterior y el seno esfenoidal, pero no los ventrículos laterales.

## Paso 0: Ventana y suavizado
- **Ventana cerebral 0–80 HU:** los valores se recortan a ese rango (`np.clip`), así el hueso queda en 80 y el aire en 0.
- Gaussiano **5×5 con σ = 1,2**, para limpiar el grano típico de la TC.

## Paso 1: Canny
`pct_alto = 0,16` y `pct_bajo = 0,35`, sobre la imagen en HU suavizada.

## Paso 2: Otsu invertido
- **Otsu = 49,6 HU:** separa el **hueso** (brillante) de todo lo demás.
- Interesa la clase **oscura**, así que la máscara se **invierte** (`255 − máscara`).
- **Ojo:** la clase oscura incluye **tejido cerebral (≈ 30 HU) y aire (≈ −1000 HU)**, porque con la ventana el aire queda en 0 y cae del mismo lado del umbral.

## Paso 3: Morfología — cuadrado, radio 2 para abrir y radio 1 para cerrar
```python
mascara_limpia = cierre(apertura(otsu_invertido, radio=2), radio=1)   # cuadrado
semillas       = erosion(mascara_limpia, radio=2)
fondo_seguro   = erosion(fondo, radio=4)
```

| Etapa | Píxeles | Componentes |
|---|---|---|
| Otsu invertido (< 49,6 HU) | 28 662 | 11 |
| Apertura r=2 | 28 523 | 11 |
| Cierre r=1 (máscara limpia) | 28 537 | 10 |
| Erosión r=2 (semillas) | 26 019 | **13** |

- **Por qué cuadrado:** aquí el ruido son los **bordes dentados del hueso**, y el cuadrado, con vecindad 8, los limpia en todas las direcciones.
- **Lo que se ve en la figura 3a (limpieza):**
  - La **apertura r=2** quita 139 píxeles (rojo): los dientes que deja el hueso y las pequeñas celdas de aire del hueso temporal (mastoides).
  - El **cierre r=1**, más pequeño que la apertura, agrega 14 píxeles (verde): solo rellena grietas mínimas. Con radio 2 uniría estructuras que el hueso separa, como un lóbulo temporal con la fosa posterior.
- **Lo que se ve en la figura 3b (semillas):**
  - La **erosión r=2** **aumenta** las componentes de 10 a 13, porque rompe los cuellos finos que unían regiones. Separa bien las estructuras grandes, pero también deja semillas pequeñas en los bordes de la ROI.
- **Fondo seguro con radio 4.**

## Paso 4: Watershed
- **Resultado:** 13 regiones. Las 4 grandes tienen significado anatómico y el resto son fragmentos pequeños.
- Las regiones se identifican por su **densidad media**:

| Región | Píxeles | HU medio | Interpretación |
|---|---|---|---|
| Fosa posterior | 14 901 | 26,7 | Tronco encefálico y cerebelo |
| Lóbulo temporal (izq. imagen) | 4 167 | 27,3 | Parénquima cerebral |
| Lóbulo temporal (der. imagen) | 4 178 | 33,3 | Parénquima cerebral |
| Seno esfenoidal | 4 636 | **−790,5** | **Aire** |

- En la figura final, las flechas señalan **"Fosa posterior (tronco y cerebelo)"**, **"Lóbulo temporal"** y **"Seno esfenoidal (aire)"**.

## Paso 5: Histograma de bordes

| 0° | 45° | 90° | 135° |
|---|---|---|---|
| 492 | 234 | 374 | 203 |

Dominan 0° y 90°, porque las interfaces hueso-tejido de la base del cráneo son largas y bastante rectas.

## Resultados
- El pipeline separa las **estructuras grandes** de la base del cráneo y se valida por su **densidad en HU**.
- **Limitación:** el aire del seno esfenoidal sale como una región más porque, con la ventana 0–80 HU, cae del mismo lado del umbral que el cerebro. Se reconoce por su HU medio negativo.

## Conclusiones (cierre de la sustentación)
1. **Un mismo pipeline sirve para las cuatro imágenes, pero los parámetros no.** El paso que más hubo que adaptar fue la **morfología**:

   | Imagen | Elemento y radio | Motivo |
   |---|---|---|
   | Androide | Cuadrado r=1 | Formas rectas y detalles finos |
   | Lesión de epilepsia | Disco r=1 | Lesión pequeña y curva |
   | Tumor | Disco r=2–3 | Lesión grande y heterogénea |
   | Tomografía | Cuadrado r=2 / r=1 | Ruido del borde del hueso |

2. **La morfología cumple dos papeles:** la apertura y el cierre **limpian** la máscara de Otsu, y la erosión **crea los marcadores** del watershed. Sin marcadores, el watershed sobresegmenta. En el tumor, además, sirvió para **construir el edema**.
3. **El preprocesamiento reduce el trabajo de la morfología.** En la foto, el suavizado dejó la máscara tan limpia que la apertura y el cierre no cambiaron nada.
4. **Otsu en dos niveles** fue clave en las resonancias: aisló lo hiperintenso (epilepsia) y separó el núcleo del edema (tumor).
5. **La intensidad sola tiene un límite.** La corteza sana es tan brillante como la lesión en FLAIR (precisión 0,46), y en la TC el aire y el tejido caen del mismo lado del umbral. Para superarlo harían falta información de textura, de forma o de varios cortes (3D).

### Preguntas para la Persona 4
- **¿Por qué Otsu invertido?** Porque interesa la clase oscura (todo lo que no es hueso), y Otsu marca la clase brillante.
- **¿Por qué el cierre tiene radio 1 y la apertura radio 2?** La apertura debe borrar los dientes del hueso, de un par de píxeles. El cierre solo debe rellenar grietas mínimas; con radio 2 uniría estructuras que el hueso separa.
- **¿Por qué la erosión aumenta el número de componentes?** Porque rompe los cuellos finos que unían regiones.
- **¿Por qué aparece el seno esfenoidal si es aire?** Porque con la ventana 0–80 HU el aire queda en 0 y cae por debajo del umbral, igual que el cerebro. Se identifica por su HU medio de −790.
- **¿Cómo se valida sin máscara?** Por la densidad media en HU de cada región, que corresponde a cada tejido.
