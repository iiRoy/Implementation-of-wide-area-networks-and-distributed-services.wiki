> [!IMPORTANT]
> Este proyecto tiene como propósito desarrollar una aplicación con interfaz gráfica que permita al usuario arrastrar hasta 10 imágenes BMP, seleccionar un tipo de procesamiento para el conjunto y generar automáticamente los archivos de salida con la nomenclatura solicitada. Además de implementar la funcionalidad, la wiki documenta la relación entre los elementos visuales de la interfaz y los procesos internos de transformación de imágenes.

## Abstract

> Este trabajo documenta el desarrollo de una aplicación para el procesamiento de imágenes BMP a partir de una interfaz gráfica orientada a la interacción directa con el usuario. La aplicación permite cargar múltiples imágenes mediante arrastre, seleccionar una transformación para el conjunto de archivos y ejecutar el procesamiento correspondiente utilizando como base las rutinas desarrolladas previamente en lenguaje C.
>
> El sistema retoma las transformaciones implementadas en la actividad anterior y las integra dentro de una interfaz que facilita su uso, organización y ejecución. Además, se establece una convención de nombrado para los archivos de salida, de modo que cada imagen procesada conserve el nombre original acompañado de un acrónimo representativo de la transformación aplicada.
>
> Asimismo, esta wiki describe la conexión entre los componentes gráficos y los procesos internos del programa, detallando qué acción detona cada elemento visual dentro de la aplicación. Finalmente, se incorpora evidencia en video para demostrar el funcionamiento completo del sistema.

## 1. Objetivo

Esta wiki tiene como objetivo documentar el desarrollo de una aplicación capaz de procesar imágenes BMP mediante una interfaz gráfica. El sistema debe permitir al usuario cargar hasta 10 imágenes, seleccionar una transformación y aplicar dicho procesamiento al conjunto completo, generando los archivos de salida de forma ordenada y con una nomenclatura consistente.

De manera más específica, se busca:

- Desarrollar una interfaz gráfica que permita cargar imágenes mediante arrastre.
- Integrar las transformaciones solicitadas en la actividad anterior dentro de un flujo de uso claro para el usuario.
- Permitir que una sola selección de procesamiento se aplique al conjunto de imágenes cargadas.
- Generar automáticamente los archivos de salida con el nombre original más un acrónimo alusivo a la transformación realizada.
- Documentar la relación entre cada elemento gráfico de la interfaz y el proceso interno que ejecuta.
- Presentar evidencia visual del funcionamiento completo del proyecto mediante un video demostrativo.

---

## 2. Contexto experimental

### 2.1 Descripción general del sistema

El sistema propuesto corresponde a una aplicación de escritorio orientada al procesamiento de imágenes BMP. Su finalidad es ofrecer una capa de interacción gráfica sobre las rutinas de transformación desarrolladas previamente, de modo que el usuario no dependa exclusivamente de la ejecución manual desde código o terminal.

A diferencia de la actividad anterior, donde el énfasis principal estaba en las rutinas de procesamiento, en esta etapa el foco se encuentra en la integración entre dos partes fundamentales:

1. La interfaz gráfica, encargada de la carga, organización y selección de acciones.
2. El módulo de procesamiento, encargado de ejecutar la transformación elegida sobre cada imagen.

Por ello, esta práctica no solo evalúa que las transformaciones funcionen correctamente, sino también que la interacción entre interfaz y procesamiento esté bien definida, documentada y demostrada.

### 2.2 Base técnica utilizada

Para este ejercicio se retomaron cuatro implementaciones previas desarrolladas en lenguaje C. En ellas se identifican rutinas orientadas al procesamiento de imágenes BMP, así como el uso de OpenMP para dividir el trabajo en secciones paralelas.

De forma general, los códigos compartidos muestran las siguientes características:

- Lectura y escritura directa de archivos BMP.
- Implementación de transformaciones de imagen a partir de funciones específicas.
- Uso de `omp_set_num_threads()` para definir la cantidad de hilos.
- Uso de `omp_get_wtime()` para medir tiempos de ejecución.
- Ejecución concurrente de tareas mediante `#pragma omp parallel` y `#pragma omp sections`.

Estas implementaciones constituyen la base funcional del proyecto actual, ya que proporcionan las operaciones que posteriormente deben ser invocadas desde la interfaz gráfica.

### 2.3 Requerimientos establecidos por la práctica

De acuerdo con la consigna del profesor, la aplicación debe cumplir con los siguientes requerimientos funcionales:

- Permitir al usuario arrastrar hasta 10 imágenes hacia la interfaz.
- Permitir la selección del tipo de procesamiento que se aplicará al conjunto de imágenes.
- Mostrar dentro de la interfaz todos los elementos visuales requeridos en el ejemplo proporcionado.
- Generar archivos de salida con el nombre original más un acrónimo alusivo a la transformación aplicada.
- Documentar dentro de la wiki todos los elementos gráficos de la interfaz.
- Explicar qué acción o proceso detona cada componente visual.
- Incluir un video demostrativo que compruebe el funcionamiento completo del proyecto.

### 2.4 Convención de nombres para archivos de salida

Cada archivo resultante debe conservar el nombre base de la imagen original y agregar un sufijo que identifique la transformación aplicada. Por ejemplo:

- `FotoA.bmp -> FotoA_vg.bmp`
- `FotoA.bmp -> FotoA_vc.bmp`

Donde el sufijo representa la operación realizada sobre la imagen. Esta convención permite identificar con claridad el resultado de cada procesamiento sin perder la referencia del archivo de origen.

> [!NOTE]
> En esta etapa del proyecto, la documentación no debe centrarse únicamente en el algoritmo de transformación, sino también en cómo la interfaz gráfica organiza, activa y comunica dichas operaciones al usuario.

---

## 3. Datos medidos

Se midieron los siguientes tiempos/resultados para estas configuraciones:

`[valor 1], [valor 2], [valor 3]`

### 3.1 Tablas consolidadas

### 3.1.1 - Código 1 - Autor: [Nombre]
| Configuración | Laptop A | Laptop B | Laptop C | Laptop D |
|---------------|----------|----------|----------|----------|
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |

### 3.1.2 - Código 2 - Autor: [Nombre]
| Configuración | Laptop A | Laptop B | Laptop C | Laptop D |
|---------------|----------|----------|----------|----------|
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |

### 3.1.3 - Código 3 - Autor: [Nombre]
| Configuración | Laptop A | Laptop B | Laptop C | Laptop D |
|---------------|----------|----------|----------|----------|
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |

### 3.1.4 - Código 4 - Autor: [Nombre]
| Configuración | Laptop A | Laptop B | Laptop C | Laptop D |
|---------------|----------|----------|----------|----------|
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |
| [valor] | [dato] | [dato] | [dato] | [dato] |

> [!WARNING]
> Los resultados dependen del hardware, del sistema operativo, de la implementación y de las condiciones de ejecución. Deben interpretarse como comparaciones relativas dentro del experimento.

### 3.2 Gráficas de comparación

<img width="464" height="289" alt="[descripción gráfica 1]" src="[URL]" />

<img width="464" height="289" alt="[descripción gráfica 2]" src="[URL]" />

<img width="464" height="289" alt="[descripción gráfica 3]" src="[URL]" />

<img width="464" height="289" alt="[descripción gráfica 4]" src="[URL]" />

---

## 4. Resumen ejecutivo

### Hallazgos principales

- **El código `[X]` obtuvo el menor tiempo / mejor desempeño general**.
- **El código `[Y]` presentó el peor desempeño global**.
- **La laptop `[X]` logró el mejor tiempo absoluto** en **[configuración]**.
- En general, **la laptop `[X]` mostró el comportamiento más consistente**.
- **La laptop `[X]` obtuvo el mejor tiempo en `[n]` de `[m]` pruebas**.
- **La laptop `[Y]` fue la más lenta** en la mayoría de los escenarios.
- El comportamiento del experimento fue **[lineal / no lineal / dependiente del número de hilos / dependiente del tamaño de entrada]**.

---

## 5. Análisis por integrante

## 5.1 [Nombre integrante 1]

### Mejor resultado
- **[dato] con [configuración] en [código/prueba]**

### Peor resultado
- **[dato] con [configuración] en [código/prueba]**

### Ejemplo video de ejecución
[Video o evidencia](#)

### Evolución

La laptop `A` presenta este patrón:

1. **[describir comportamiento general]**
2. **[describir mejor configuración]**
3. **[describir efecto del cambio de parámetro]**
4. **[describir estabilidad o degradación]**
5. **[describir punto óptimo o límite]**

### Interpretación

La laptop `A` muestra:

- **[fortaleza 1]**
- **[fortaleza o limitación 2]**
- **[conclusión breve]**

---

## 5.2 [Nombre integrante 2]

### Mejor resultado
- **[dato] con [configuración] en [código/prueba]**

### Peor resultado
- **[dato] con [configuración] en [código/prueba]**

### Ejemplo video de ejecución
[Video o evidencia](#)

### Evolución

La laptop `B` presenta este patrón:

1. **[describir comportamiento general]**
2. **[describir mejor configuración]**
3. **[describir efecto del cambio de parámetro]**
4. **[describir estabilidad o degradación]**
5. **[describir punto óptimo o límite]**

### Interpretación

La laptop `B` presenta:

- **[fortaleza 1]**
- **[fortaleza o limitación 2]**
- **[conclusión breve]**

---

## 5.3 [Nombre integrante 3]

### Mejor resultado
- **[dato] con [configuración] en [código/prueba]**

### Peor resultado
- **[dato] con [configuración] en [código/prueba]**

### Ejemplo video de ejecución
[Video o evidencia](#)

### Evolución

La laptop `C` presenta este patrón:

1. **[describir comportamiento general]**
2. **[describir mejor configuración]**
3. **[describir efecto del cambio de parámetro]**
4. **[describir estabilidad o degradación]**
5. **[describir punto óptimo o límite]**

### Interpretación

La laptop `C` evidencia:

- **[fortaleza 1]**
- **[fortaleza o limitación 2]**
- **[conclusión breve]**

---

## 5.4 [Nombre integrante 4]

### Mejor resultado
- **[dato] con [configuración] en [código/prueba]**

### Peor resultado
- **[dato] con [configuración] en [código/prueba]**

### Ejemplo video de ejecución
[Video o evidencia](#)

### Evolución

La laptop `D` presenta este patrón:

1. **[describir comportamiento general]**
2. **[describir mejor configuración]**
3. **[describir efecto del cambio de parámetro]**
4. **[describir estabilidad o degradación]**
5. **[describir punto óptimo o límite]**

### Interpretación

La laptop `D` muestra:

- **[fortaleza 1]**
- **[fortaleza o limitación 2]**
- **[conclusión breve]**

---

## 6. Comparación directa entre los equipos

## 6.1 Quién gana en cada código

### Código 1
**Mejor resultado**
- **[configuración]**: gana **laptop `[X]`**

**Peor resultado**
- **[configuración]**: es **laptop `[Y]`**

### Código 2
**Mejor resultado**
- **[configuración]**: gana **laptop `[X]`**

**Peor resultado**
- **[configuración]**: es **laptop `[Y]`**

### Código 3
**Mejor resultado**
- **[configuración]**: gana **laptop `[X]`**

**Peor resultado**
- **[configuración]**: es **laptop `[Y]`**

### Código 4
**Mejor resultado**
- **[configuración]**: gana **laptop `[X]`**

**Peor resultado**
- **[configuración]**: es **laptop `[Y]`**

---

## 6.2 Mejor resultado por código

Considerando los **[número] códigos evaluados**, el ranking de mejores resultados absolutos queda:

1. **Laptop `X`** — **[dato]** ([código], [configuración])  
2. **Laptop `Y`** — **[dato]** ([código], [configuración])  
3. **Laptop `Z`** — **[dato]** ([código], [configuración])  
4. **Laptop `W`** — **[dato]** ([código], [configuración])  

### Observaciones clave

- El **Código `[X]`** domina completamente el rendimiento en **[número]** equipos.
- Las laptops **[X]** y **[Y]** tienen un rendimiento muy cercano entre sí.
- La laptop **[Z]** presenta **[observación relevante]**.
- El mejor rendimiento general se alcanza típicamente con **[configuración óptima]**.

---

## 6.3 Rendimiento base

Dado que en esta medición el mínimo fue **[valor mínimo]**, el ranking base es:

1. **Laptop `X`** — **[dato]** ([código])  
2. **Laptop `Y`** — **[dato]** ([código])  
3. **Laptop `Z`** — **[dato]** ([código])  
4. **Laptop `W`** — **[dato]** ([código])  

### Observaciones clave

- La laptop **[X]** tiene el mejor rendimiento inicial.
- La laptop **[Y]** presenta el peor desempeño base.
- La laptop **[Z]** mantiene un rendimiento intermedio.
- Esto refuerza que el rendimiento óptimo no depende únicamente del hardware, sino también de **[implementación / configuración / carga de trabajo]**.

---

## 6.4 Estabilidad general

Analizando el comportamiento global a través de los **[número] códigos**:

- **Laptop `A`**
  - **[observación]**
  - **[observación]**
  - **[observación]**

- **Laptop `B`**
  - **[observación]**
  - **[observación]**
  - **[observación]**

- **Laptop `C`**
  - **[observación]**
  - **[observación]**
  - **[observación]**

- **Laptop `D`**
  - **[observación]**
  - **[observación]**
  - **[observación]**

---

## 7. Tendencias del gráfico

La gráfica nos permite ver diferentes tendencias interesantes:

- **[tendencia general 1]**
- **[tendencia general 2]**
- **[tendencia general 3]**
- **[tendencia general 4]**
- **[tendencia general 5]**

En resumen, existe una región donde **[parámetro]** sí mejora el rendimiento, pero los beneficios se agotan al superar **[umbral aproximado]**.

---

## 8. Interpretación técnica del comportamiento

### 8.1 ¿Por qué [variable experimental] no siempre mejora el rendimiento?

En teoría, **[hipótesis ideal]**. En la práctica, **[tipo de sistema o carga]** introduce costos adicionales que limitan ese beneficio:

- **Contención de memoria:** [explicación].
- **Saturación de núcleos físicos:** [explicación].
- **Sobrecarga del runtime / entorno de ejecución:** [explicación].
- **Falsa compartición de caché / acceso concurrente:** [explicación].
- **Sección secuencial del programa:** [explicación].

Cuando estos costos crecen más rápido que el beneficio de dividir el trabajo, el tiempo total puede aumentar en lugar de disminuir.

> [!TIP]
> Más recursos solo mejoran el rendimiento cuando el costo de coordinación es menor que el beneficio obtenido.

### 8.2 ¿Por qué [equipo/componente/configuración] presenta alta variabilidad?

**[Nombre o identificador]** presenta una alta variabilidad en los resultados del experimento. Esto puede explicarse por una combinación de factores:

- **[Hipótesis 1]**
- **[Hipótesis 2]**
- **[Hipótesis 3]**
- **[Hipótesis 4]**

### 8.3 ¿Por qué [equipo/componente/configuración] fue el más lento?

**[Nombre o identificador]** presenta los tiempos más altos en gran parte de las pruebas. Sus limitaciones estructurales pueden explicarlo:

- **[Limitación de hardware]**
- **[Limitación de software]**
- **[Limitación de arquitectura]**
- **[Limitación de configuración]**

A pesar de estas limitaciones, **[observación positiva o matiz]**.

> [!NOTE]
> Los comportamientos anómalos o no lineales sugieren que existe una interacción importante entre el hardware, el sistema operativo y la implementación del programa.

---

## 9. Lectura por escalabilidad

La escalabilidad describe qué tan bien aprovecha cada laptop el incremento en **[parámetro experimental]**. En este experimento se evaluaron **[valores o niveles]**.

### Laptop A — [Nombre]

**[Párrafo interpretativo sobre el comportamiento de escalabilidad]**

**Rango útil de paralelismo/configuración:** **[valor o intervalo]**

### Laptop B — [Nombre]

**[Párrafo interpretativo sobre el comportamiento de escalabilidad]**

**Rango útil de paralelismo/configuración:** **[valor o intervalo]**

### Laptop C — [Nombre]

**[Párrafo interpretativo sobre el comportamiento de escalabilidad]**

**Rango útil de paralelismo/configuración:** **[valor o intervalo]**

### Laptop D — [Nombre]

**[Párrafo interpretativo sobre el comportamiento de escalabilidad]**

**Rango útil de paralelismo/configuración:** **[valor o intervalo]**

### Comparativa de escalabilidad

| Laptop | Mejora inicial | Comportamiento en saturación | Rango óptimo |
|--------|----------------|------------------------------|--------------|
| A | [dato] | [dato] | [dato] |
| B | [dato] | [dato] | [dato] |
| C | [dato] | [dato] | [dato] |
| D | [dato] | [dato] | [dato] |

El dato más relevante de esta tabla es que **[hallazgo principal de escalabilidad]**.

---

## 10. Conclusiones

### Conclusión general
El experimento confirma que **[conclusión general principal]**. Para esta carga de trabajo específica, el punto óptimo se ubicó en **[valor/configuración]**.

### Conclusiones específicas
- **La laptop `[X]`** obtuvo el mejor rendimiento global.
- **La laptop `[Y]`** fue la segunda mejor opción.
- **La laptop `[Z]`** mostró el mayor rango de variabilidad.
- **La laptop `[W]`** fue la más lenta en términos absolutos.
- El número/configuración óptima para esta carga de trabajo fue **[valor]**.
- Aumentar **[parámetro]** más allá de **[umbral]** no produjo mejoras relevantes.
- La mejora al pasar de **[valor inicial]** a **[valor óptimo]** fue **[describir magnitud o comportamiento]**.