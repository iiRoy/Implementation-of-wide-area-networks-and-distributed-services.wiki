> [!IMPORTANT]
> Este experimento busca comparar el desempeño de los múltiples dispositivos del equipo para identificar cuál sería el "amo" y los "esclavos" para llevar a cabo la transformación de imágenes.

## Abstract

> Este trabajo evalúa el rendimiento de una implmentación paraleda de múltiples transformaciones a imágenes BMP de gran formato, analizando el comportamiento del tiempo de ejecicón en función del número de hilos en 4 entornos de Hardware distintos. El estudio examina la eficiencia de los dispositivos con paralelismo bajo diferentes configuraciones, identificando cuál es capaz de soportar las cargas en un menor tiempo.
>
> Los resultados muestran que de los 4 equipos evaluados, aquel que requirió la menor cantidad de tiempo y por ende es la más adecuada para gestionar los procesos a través de la red entre el Hardware con el que se cuenta, considerando también la diferencia de desempeños en base al número de hilos que se emplean para ejecutar el programa.
>
> Asimismo, el análisis comparativo entre sistemas pone de manifiesto la influencia significativa de la arquitectura del procesador, el sistema operativo y la configuración del entorno de ejecución en la eficiencia del programa paralelo.

## 1. Objetivo

Esta wiki analiza el rendimiento de las laptops del equipo al ejecutar transformaciones de imágenes en paralelo, comparando los tiempos de ejecución obtenidos al variar el número de hilos. El propósito es identificar:

- ¿Cuántos hilos se requieren para obtener el mejor tiempo de cada uno de los integrantes?
- ¿Cuál de los códigos empleados requiere el menor tiempo de ejecución?
- De los dispositivos del equipo, ¿cuál es el mejor candidato para las pruebas de transformaciones finales?

![Ejemplo de ejecución HAY QUE CAMBIARLO](https://github.com/user-attachments/assets/a3d4c44d-9d6c-4892-b2c6-00d630683141)


---

## 2. Contexto experimental

### 2.1 Programas utilizado

Se usaron 4 códigos fuente implementando cada uno las mismas 8 funciones de transformación de imágenes, siendo estos el efecto espejo (vertical y horizontal), inversión de imagen y desenfoque, tanto a color como blanco y negro. Igualmente se usó **OpenMP** para paralelizar el trabajo entre hilos. 

- Usa `omp_get_wtime()` para medir el tiempo.
- Reparte iteraciones entre hilos a partir del identificador de cada thread.
- El trabajo para cada código constó de aplicar las 8 transformaciones a 3 imágenes BMP de gran formato.

A continuación se muestra el código para la función de espejo horizontal a color (no se muestran todas las transformaciones de imágenes debido a que hay diferencias entre las de los integrantes y requieren ~80 líneas de código cada una).
```
extern void fliph(const char *mask, const char *path){
    FILE *image, *outputImage, *lecturas, *fptr;

    char output_path[100];
    snprintf(output_path, sizeof(output_path), "./Flipped/%s.bmp", mask);
    printf("%s\n", output_path);

    image = fopen(path,"rb");
    outputImage = fopen(output_path, "wb");

    if(!image || !outputImage){
        fprintf(stderr, "Error opening file\n");
        return;
    }

    int i, j, k;
    long ancho, tam, bpp, alto;
    unsigned char r,g,b, pixel;

    unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);
    }

    tam = (long)xx[4]*65536+(long)xx[3]*256+(long)xx[2];
    bpp = (long)xx[29]*256+(long)xx[28];
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];

    unsigned char* arr_in_b = (unsigned char*)malloc(ancho*alto*sizeof(unsigned char));
    unsigned char* arr_in_g = (unsigned char*)malloc(ancho*alto*sizeof(unsigned char));
    unsigned char* arr_in_r = (unsigned char*)malloc(ancho*alto*sizeof(unsigned char));

    j = 0;

    int total_pixels = ancho * alto;

    for (j = 0; j < total_pixels; j++) {
        b = fgetc(image);
        g = fgetc(image);
        r = fgetc(image);

        if (feof(image)) break;

        unsigned char pixel = 0.21*r+0.72*g+0.07*b;
        arr_in_b[j] = pixel;
        arr_in_g[j] = pixel;
        arr_in_r[j] = pixel;
    }

    printf("Lectura de datos: %d\n", j*3);
    printf("Elementos faltantes: %d\n", tam - (j*3));

    for(int row = 0; row < alto ; row++){
        for (int column = ancho - 1; column >= 0; column--) {
            int idx = (ancho * row) + column;
            fputc(arr_in_b[idx], outputImage);
            fputc(arr_in_g[idx], outputImage);
            fputc(arr_in_r[idx], outputImage);
        }
    }

    free(arr_in_b);
    free(arr_in_g);
    free(arr_in_r);

    fclose(image);
    fclose(outputImage);
}
```
> [!TIP]
> Se pueden consultar los 4 códigos de los integrantes del equipo en el siguiente Drive: # VERIFICAR SI ESTA IDEA ESTÁ BIEN

### 2.2 Hardware del equipo

Las pruebas se ejecutaron dentro las siguientes máquinas:

| ID | Persona  | Sistema Operativo | Hilos | RAM utilizable | Perfil de energía | Frecuencia | Núcleos | Procesador |
|----|----------|-------------------|------:|---------------:|-------------------|------------|--------:|------------|
| A  | Abigail  | Linux (CachyOS)   | 12    | 30.59 GB       | Performance       | 4.6 GHz    | 6       | AMD Ryzen 5 7535HS     |
| B  | Rodrigo  | Linux (CachyOS)   | 16    | 14.86 GB       | Performance       | 4.79 GHz   | 8       | AMD Ryzen 7 6800HS     |
| C  | Álvaro   | Linux (CachyOS)   | 16    | 31.7 GB        | Performance       | 2.3 GHz    | 8       | Intel i7-11800H 11 gen |
| D  | Humberto | Linux (Ubuntu)    | 8     | 32 GB          | Performance       | 2.4 GHz    | 8       | Intel i5-9300H  11 gen |

Esto ya sugiere una base importante para interpretar resultados:

- La laptop ```A``` parte con la CPU más fuerte.
- La laptop ```B``` y ```C``` tienen la misma cantidad de hilos pero la ```C``` tiene el doble de memoria RAM.
- La laptop ```D``` tiene menos hilos lógicos.
- La laptop ```D``` corre en Ubuntu, mientras que la laptop ```A```,```B``` y ```C``` usan CachyOS, lo que puede variar los resultados.

> [!NOTE]
> Diferencias en frecuencia, arquitectura y sistema operativo influyen directamente en cómo escala el paralelismo.

---

## 3. Datos medidos

Se midieron los siguientes tiempos para estas cantidades de hilos:

`6, 12, 18`

### 3.1 Tablas consolidada

### 3.1.1 - Código 1 - Autor: Abigail
| Hilos | Laptop A | Laptop B | Laptop C  | Laptop D  |
|------ |----------|----------|-----------|-----------|
| 6     | 6.756379 | 6.332679 | 12.733079 | 14.55515  |
| 12    | 6.540243 | 6.101319 | 10.075956 | 14.183935 |
| 18    | 6.710749 | 6.260198 | 10.670038 | 13.753115 |

### 3.1.2 - Código 2 - Autor: Rodrigo
| Hilos | Laptop A | Laptop B | Laptop C  | Laptop D  |
|------ |----------|----------|-----------|-----------|
| 6     | 6.704093 | 6.280258 | 16.345496 | 14.986052 |
| 12    | 6.204127 | 5.824348 | 12.52713  | 14.093122 |
| 18    | 6.53013  | 5.969099 | 11.497532 | 14.653979 |

### 3.1.2 - Código 3 - Autor: Álvaro
| Hilos | Laptop A | Laptop B | Laptop C  | Laptop D  |
|------ |----------|----------|-----------|-----------|
| 6     | 4.628839 | 4.394431 | 9.637225  | 10.38     |
| 12    | 4.445678 | 4.293984 | 8.323193  | 9.316715  |
| 18    | 4.764074 | 4.596213 | 9.12827   | 10.115505 |

### 3.1.2 - Código 4 - Autor: Humberto
| Hilos | Laptop A | Laptop B | Laptop C  | Laptop D  |
|------ |----------|----------|-----------|-----------|
| 6     | 6.309192 | 6.361897 | 12.917955 | 15.41039  |
| 12    | 5.971095 | 5.972825 | 10.442722 | 13.43736  |
| 18    | 5.971095 | 6.203382 | 10.786155 | 13.790898 |

> [!WARNING]
> Los resultados dependen fuertemente del hardware, sistema operativo y condiciones de ejecución. No deben interpretarse como valores absolutos, sino como comparaciones relativas dentro del experimento.

### 3.2 Gráficas de Comparación

<img width="600" height="371" alt="Desempeño de cálculo de Pi (100 hilos)" src="https://github.com/user-attachments/assets/f7333949-2900-404c-a89e-9170d6100f39" />

<img width="600" height="371" alt="Desempeño de cálculo de Pi (1,000 hilos)" src="https://github.com/user-attachments/assets/c9d9720c-30f1-41e8-8fa2-a4c14e9e4f75" />

<img width="600" height="371" alt="Desempeño de cálculo de Pi (10,000 hilos)" src="https://github.com/user-attachments/assets/2b1ffdc8-addd-4121-b5fa-c7271366af0d" />

<img width="600" height="371" alt="Resultados por Persona" src="https://github.com/user-attachments/assets/718d42e4-98c1-4729-8f3d-51991239b8b4" />

---

## 4. Resumen ejecutivo

### Hallazgos principales

- **El código ```3``` requirió el menor tiempo de ejecución a través de los 4 dispositivos**.
- **El código ```4``` obtuvó el mayor tiempo de ejecución** de los códigos probados.
- **La laptop ```A``` logró el mejor tiempo** en el **Código 4**: **6.31s con 6 hilos, 5.97s con 12 hilos y 5.97s con 18 hilos**.
- En general, **la laptop ```B``` cuenta con un mejor desempeño**.
- **La laptop ```B``` obtiene el mejor tiempo en 3 de los 4 códigos probados**: Códigos **1**, **2** y **3**.
- **La laptop ```B``` contó con el menor tiempo a de todas las pruebas**: **4.39s con 6 hilos, 4.29s con 12 hilos y 4.6s con 18 hilos**.
- **Las laptop ```C``` y ```D```obtuvieron tiempos equiparables** a través de las pruebas.
- **La laptop ```D``` fue la más lenta** en la gran mayoría de las pruebas.
- Las tres laptops muestran un comportamiento no lineal: **subir hilos no siempre mejora el tiempo**.

---

## 5. Análisis por integrante

## 5.1 Abigail

### Mejor resultado
- **4.445678 s con 12 hilos en código 3**

### Peor resultado
- **6.756379 s con 6 hilos en código 1**

### Ejemplo Video de Ejecución

> [!TIP ACTUALIZAR]  
> Haz clic en la imagen para ver el video.

[![Demo cálculo de Pi - Laptop A](https://github.com/iiRoy/Implementation-of-wide-area-networks-and-distributed-services/blob/main/Threads%20Comparison%20Performance/Images/LaptopA.png)](https://www.youtube.com/watch?v=yauKNg4bVy0)

### Evolución

La laptop `A` presenta este patrón:

1. En general, los tiempos se mantienen en un rango relativamente estable entre **4.4 s y 6.7 s**.
2. El **código 3** destaca claramente como el más eficiente en todos los niveles de hilos.
3. Al pasar de **6 a 12 hilos**, se observa una mejora ligera en la mayoría de los códigos.
4. Con **18 hilos**, el rendimiento tiende a estabilizarse o incluso empeorar ligeramente.
5. No hay una mejora significativa al aumentar más allá de **12 hilos**, lo que indica un límite práctico de paralelización.

### Interpretación

La laptop `A` muestra:

- Buen rendimiento general y consistente  
- Beneficio moderado del paralelismo hasta cierto punto  
- Limitaciones claras al escalar más allá de 12 hilos  

El mejor resultado representa aproximadamente una mejora del **34%** respecto al peor caso.

---

## 5.2 Rodrigo

### Mejor resultado
- **4.293984 s con 12 hilos en código 3**

### Peor resultado
- **6.361897 s con 6 hilos en código 4**

### Ejemplo Video de Ejecución

> [!TIP ACTUALIZAR]  
> Haz clic en la imagen para ver el video.

[![Demo cálculo de Pi - Laptop B](https://github.com/iiRoy/Implementation-of-wide-area-networks-and-distributed-services/blob/main/Threads%20Comparison%20Performance/Images/LaptopB.png)](https://www.youtube.com/watch?v=yauKNg4bVy0)

### Evolución

La laptop `B` presenta este patrón:

1. Tiene un comportamiento muy similar a la laptop A, con tiempos entre **4.3 s y 6.3 s**.
2. El **código 3** nuevamente es el más eficiente, especialmente con menor número de hilos.
3. Al aumentar de **6 a 12 hilos**, hay mejoras en algunos códigos, pero no de forma consistente.
4. Con **18 hilos**, el rendimiento tiende a estabilizarse o degradarse ligeramente.
5. El escalamiento no es lineal, indicando overhead en la gestión de hilos.

### Interpretación

La laptop `B` presenta:

- Buen rendimiento base  
- Alta eficiencia con pocos hilos  
- Menor beneficio al incrementar el paralelismo  

La mejora entre el peor y mejor caso es cercana al **30%**, lo que sugiere optimización moderada.

---

## 5.3 Álvaro

### Mejor resultado
- **8.323193 s con 12 hilos en código 3**

### Peor resultado
- **16.345496 s con 6 hilos en código 2**

### Ejemplo Video de Ejecución

> [!TIP ACTUALIZAR]  
> Haz clic en la imagen para ver el video.

[Screencast_20260416_125822.webm](https://github.com/user-attachments/assets/18ecfcca-3ff4-481a-abe4-9da48ac510fc)

### Evolución

La laptop `C` presenta este patrón:

1. Tiene una gran variabilidad en los tiempos, desde **~4.3 s hasta más de 16 s**.
2. Con **6 hilos**, el rendimiento es muy bajo en varios códigos.
3. Al aumentar a **12 hilos**, hay una mejora drástica, especialmente en el código 3.
4. Con **18 hilos**, el rendimiento se mantiene estable o mejora ligeramente.
5. El **código 3** muestra una optimización muy superior comparado con los demás.

### Interpretación

La laptop `C` evidencia:

- Alta dependencia del paralelismo  
- Problemas de rendimiento con pocos hilos  
- Gran mejora al alcanzar un nivel adecuado de concurrencia  

El mejor caso mejora más del **70%** respecto al peor, indicando que esta laptop aprovecha mucho mejor múltiples hilos.

---

## 5.4 Humberto

### Mejor resultado
- **9.316715 s con 12 hilos en código 3**

### Peor resultado
- **15.41039 s con 6 hilos en código 4**

### Ejemplo Video de Ejecución

> [!TIP ACTUALIZAR]  
> Haz clic en la imagen para ver el video.

[![Demo cálculo de Pi - Laptop D](https://github.com/iiRoy/Implementation-of-wide-area-networks-and-distributed-services/blob/main/Threads%20Comparison%20Performance/Images/LaptopD.png)](https://www.youtube.com/watch?v=yauKNg4bVy0)

### Evolución

La laptop `D` presenta este patrón:

1. Es la más lenta en términos generales, con tiempos entre **9 s y 15 s**.
2. Se observa una mejora clara al pasar de **6 a 12 hilos** en todos los códigos.
3. Con **18 hilos**, el rendimiento se mantiene estable o empeora ligeramente.
4. El **código 3** vuelve a ser el más eficiente.
5. A diferencia de otras laptops, aquí el impacto del paralelismo es más evidente.

### Interpretación

La laptop `D` muestra:

- Menor rendimiento base  
- Mayor dependencia del uso de múltiples hilos  
- Mejora significativa al alcanzar 12 hilos  

La mejora entre el peor y mejor caso es de aproximadamente **40%**, lo que indica que el paralelismo ayuda, pero está limitado por el hardware.

---

## 6. Comparación directa entre los tres

## 6.1 Quién gana en cada código

### Código 1
**Mejor tiempo**
- **6 hilo**: gana **laptop ```B```**
- **12 hilos**: gana **laptop ```B```**
- **18 hilos**: gana **laptop ```B```**

**Peor tiempo**
- **6 hilo**: es **laptop ```D```**
- **12 hilos**: es **laptop ```D```**
- **18 hilos**: es **laptop ```D```**

### Código 2
**Mejor tiempo**
- **6 hilo**: gana **laptop ```B```**
- **12 hilos**: gana **laptop ```B```**
- **18 hilos**: gana **laptop ```B```**

**Peor tiempo**
- **6 hilo**: es **laptop ```C```**
- **12 hilos**: es **laptop ```D```**
- **18 hilos**: es **laptop ```D```**

### Código 3
**Mejor tiempo**
- **6 hilo**: gana **laptop ```B```**
- **12 hilos**: gana **laptop ```B```**
- **18 hilos**: gana **laptop ```B```**

**Peor tiempo**
- **6 hilo**: es **laptop ```D```**
- **12 hilos**: es **laptop ```D```**
- **18 hilos**: es **laptop ```D```**

### Código 4
**Mejor tiempo**
- **6 hilo**: gana **laptop ```A```**
- **12 hilos**: gana **laptop ```A```**
- **18 hilos**: gana **laptop ```A```**

**Peor tiempo**
- **6 hilo**: es **laptop ```D```**
- **12 hilos**: es **laptop ```D```**
- **18 hilos**: es **laptop ```D```**

---

## 6.2 Mejor tiempo por código

Considerando los **4 códigos evaluados**, el ranking de mejores tiempos absolutos queda:

1. **Laptop `B`** — **4.293984 s** (Código 3, 12 hilos)  
2. **Laptop `A`** — **4.445678 s** (Código 3, 6 hilos)  
3. **Laptop `C`** — **8.323193 s** (Código 3, 12 hilos)  
4. **Laptop `D`** — **9.316715 s** (Código 3, 12 hilos)  

### Observaciones clave

- El **Código 3** domina completamente el rendimiento en **todas las laptops**, siendo el mejor en cada caso.
- Las laptops A y B tienen un rendimiento muy cercano entre sí (diferencia de ~0.15 s), mientras que las laptops C y D quedan significativamente por detrás.
- La laptop **D** queda considerablemente por detrás, evidenciando limitaciones de hardware o arquitectura.
- El mejor rendimiento general se alcanza típicamente con **12 hilos**, no con el máximo número probado.

---

## 6.3 Rendimiento base (menor número de hilos evaluado)

Dado que en esta medición el mínimo fue **6 hilos**, el ranking base es:

1. **Laptop `B`** — **4.394431 s** (Código 3)  
2. **Laptop `A`** — **4.628839 s** (Código 3)  
3. **Laptop `D`** — **10.38 s** (Código 3)  
4. **Laptop `C`** — **12.733079 s** (Código 1)  

### Observaciones clave

- La laptop **B** tiene el mejor rendimiento inicial, seguida muy de cerca por la **A**.
- La laptop **C** presenta el peor desempeño base, lo que indica alta dependencia del paralelismo.
- La laptop **D** mantiene un rendimiento intermedio, pero claramente más lento que A y B.
- Nuevamente, el **Código 3** destaca incluso en escenarios de baja concurrencia.

Esto refuerza que el rendimiento paralelo óptimo **no depende únicamente del hardware**, sino también de la implementación del código.

---

## 6.4 Estabilidad general

Analizando el comportamiento global a través de los 4 códigos:

- **Laptop `B`**
  - Presenta el comportamiento más consistente.
  - Mantiene tiempos bajos en casi todos los códigos.
  - Es la más equilibrada entre rendimiento base y paralelo.

- **Laptop `A`**
  - Muy cercana a la laptop B en rendimiento.
  - Ligera variabilidad, pero generalmente estable.
  - Buen desempeño en todos los códigos sin caídas drásticas.

- **Laptop `C`**
  - Alta variabilidad entre códigos.
  - Muy mal rendimiento con pocos hilos en algunos casos.
  - Excelente rendimiento cuando el código está bien optimizado (Código 3).

- **Laptop `D`**
  - Rendimiento más bajo en general.
  - Mejora clara al aumentar hilos, pero con límites evidentes.
  - Mayor dependencia del paralelismo para alcanzar resultados aceptables.

---

## 7. Tendencias del gráfico

La gráfica nos permite ver diferentes tendencias interesantes:

- En casi todos los códigos y dispositivos, se aprecia una mejora al pasar de 6 a 12 hilos, aunque no siempre es drástica.
- Al llegar a 18 hilos, el rendimiento tiende a estabilizarse o incluso a degradarse ligeramente, lo cual indica que el sistema ya no puede aprovechar de forma productiva el incremento en concurrencia.
- Las laptops A y B presentan curvas más planas, lo que refleja que ya son eficientes desde los 6 hilos y el margen de mejora es pequeño.
- La laptop C muestra la mayor variación entre niveles de hilos: parte con tiempos muy altos en algunos códigos y baja considerablemente al llegar a 12 hilos, evidenciando una fuerte dependencia del paralelismo.
- La laptop D mantiene una tendencia de mejora más suave pero constante de 6 a 12 hilos, siendo el incremento más pronunciado que en A y B, pero sin alcanzar sus niveles de rendimiento.

En resumen, existe una región donde agregar hilos sí reduce el tiempo de ejecución, pero los beneficios se agotan rápidamente, y para este tipo de carga de trabajo la zona óptima se sitúa en torno a 12 hilos.

---

## 8. Interpretación técnica del comportamiento

## 8.1 ¿Por qué más hilos no siempre significa menos tiempo?

En teoría, distribuir el trabajo entre más hilos debería reducir el tiempo de ejecución de forma proporcional. En la práctica, el procesamiento de imágenes BMP con OpenMP introduce costos adicionales que limitan ese beneficio:

- Contención de memoria: las transformaciones de imágenes son operaciones intensivas en lectura y escritura. Con muchos hilos accediendo simultáneamente a grandes bloques de memoria (las imágenes BMP de gran formato), se incrementa la presión sobre el ancho de banda del bus de memoria, generando esperas.
- Saturación de núcleos físicos: ninguna laptop del equipo supera los 8 núcleos físicos. Ejecutar 18 hilos implica que el sistema operativo debe multiplexarlos sobre menos núcleos reales, introduciendo cambios de contexto que consumen tiempo sin hacer trabajo útil.
- Sobrecarga del runtime de OpenMP: la distribución de iteraciones entre hilos, las barreras de sincronización implícitas al final de cada región paralela y la gestión del pool de hilos tienen un costo que crece con el número de hilos activos.
- Falsa compartición de caché (false sharing): cuando hilos adyacentes escriben en posiciones de memoria cercanas pero distintas, los núcleos pueden invalidarse mutuamente las líneas de caché, forzando recargas innecesarias y degradando el rendimiento.
- I/O secuencial de archivos: la lectura y escritura de archivos BMP mediante fopen/fgetc/fputc no se paraleliza. Esta porción secuencial del programa limita la ganancia máxima posible del paralelismo, en línea con la Ley de Amdahl.

Cuando estos costos crecen más rápido que el beneficio de dividir el trabajo, el tiempo total aumenta en lugar de disminuir, lo cual explica por qué pasar de 12 a 18 hilos no mejoró los resultados en ninguna de las laptops evaluadas.

> [!TIP]
> Más hilos solo mejoran el rendimiento cuando el costo de coordinación es menor que el beneficio del paralelismo.

---

## 8.2 ¿Por qué la laptop C tiene tan alta variabilidad?

La laptop C presenta el rango más amplio de resultados del experimento, desde 8.32 s en su mejor caso (Código 3, 12 hilos) hasta 16.34 s en su peor caso (Código 2, 6 hilos). Esto se explica por una combinación de factores:
Hipótesis posibles:

- Frecuencia base baja (2.3 GHz): cuando el código no explota bien el paralelismo, la laptop C no tiene velocidad de reloj suficiente para compensar, quedando muy por detrás de las laptops A y B que operan cerca de 4.6–4.8 GHz.
- Cifrado del disco duro: La laptop C cuenta con un disco duro encriptado, el cuál afecta la velocidad de las lecturas en memoria a diferencia de las laptops A y B que no poseen un disco encriptado.


## 8.2 ¿Por qué la laptop C tiene tan alta variabilidad?

La laptop D presenta los tiempos más altos en prácticamente todas las pruebas. Sus limitaciones estructurales explican este comportamiento:

- Procesador Intel i5-9300H de 9ª generación: es el hardware más antiguo del grupo, con menor IPC (instrucciones por ciclo) y menor caché L3 que los procesadores de las otras laptops.
- Solo 8 hilos lógicos disponibles: mientras las laptops B y C disponen de 16 hilos, la laptop D se ve limitada a 8, lo cual restringe el paralelismo máximo alcanzable con las configuraciones de 12 y 18 hilos probadas, donde el sistema operativo debe multiplexar hilos sobre menos recursos lógicos.
- Sistema operativo Ubuntu vs CachyOS: las laptops A, B y C utilizan CachyOS, una distribución Linux optimizada para rendimiento con un scheduler más agresivo. Ubuntu, en su configuración estándar, prioriza la estabilidad sobre la latencia, lo que puede traducirse en una planificación de hilos menos eficiente para cargas de trabajo de cómputo intensivo.

A pesar de estas limitaciones, la laptop D sí muestra una mejora clara al pasar de 6 a 12 hilos, lo que confirma que el paralelismo le aporta beneficio real, aunque acotado por su arquitectura.

> [!NOTE]
> El comportamiento anómalo en 5 y 10 hilos aparece en los tres equipos, lo que sugiere un factor común más allá del hardware individual.

---

## 9. Lectura por escalabilidad

La escalabilidad describe qué tan bien aprovecha cada laptop el incremento en el número de hilos. En este experimento se evaluaron tres niveles: 6, 12 y 18 hilos. A continuación se analiza el comportamiento de cada dispositivo a lo largo de esa progresión.

## 9. Lectura por escalabilidad

### Laptop A — Abigail (AMD Ryzen 5 7535HS)

La laptop A presenta una escalabilidad moderada y predecible. Al pasar de 6 a 12 hilos se observa una mejora real en todos los códigos, siendo la más notable en el Código 3 (de 4.63 s a 4.45 s) y en el Código 4 (de 6.31 s a 5.97 s). Sin embargo, al aumentar a 18 hilos el rendimiento se estanca o retrocede ligeramente en todos los casos.
Esto es coherente con su hardware: el Ryzen 5 7535HS tiene 6 núcleos físicos y 12 hilos lógicos, por lo que 12 hilos representa su punto de saturación natural. Ir más allá no agrega capacidad real de cómputo, solo overhead de gestión.

Rango útil de paralelismo: 6 a 12 hilos.

### Laptop B — Rodrigo (AMD Ryzen 7 6800HS)

La laptop B es la que mejor combina rendimiento base con escalabilidad controlada. Ya desde los 6 hilos obtiene los mejores tiempos del grupo en los Códigos 1, 2 y 3. Al pasar a 12 hilos mejora de forma consistente, alcanzando su mejor resultado absoluto de 4.29 s en el Código 3. Con 18 hilos la degradación es mínima, manteniéndose muy cerca del mínimo.
Su Ryzen 7 6800HS con 8 núcleos físicos y 16 hilos lógicos le da un margen más amplio antes de saturarse, lo que explica por qué escala mejor que la laptop A y no se penaliza tanto con 18 hilos.

Rango útil de paralelismo: 6 a 12 hilos, con degradación mínima a 18.

### Laptop C — Álvaro (Intel i7-11800H)

La laptop C es el caso más extremo en términos de escalabilidad. Con 6 hilos registra los tiempos más altos del experimento en los Códigos 1, 2 y 4, pero al llegar a 12 hilos experimenta las mejoras más drásticas de todo el grupo. En el Código 3 pasa de 9.64 s a 8.32 s, y en el Código 2 de 16.34 s a 12.53 s, una reducción de más del 23% solo por duplicar los hilos.
Con 18 hilos, el rendimiento se estabiliza o retrocede ligeramente, siguiendo el patrón general del experimento. Su i7-11800H tiene 8 núcleos físicos y 16 hilos lógicos, pero su frecuencia base de 2.3 GHz lo penaliza severamente cuando el paralelismo no es suficiente para compensarla. Esta laptop depende más que ninguna otra de tener una configuración de hilos adecuada para rendir competitivamente.

Rango útil de paralelismo: 12 hilos. Con 6 hilos su rendimiento cae drásticamente.

### Laptop D — Humberto (Intel i5-9300H)

La laptop D presenta la escalabilidad más limitada del grupo, condicionada por su hardware más antiguo. Aun así, la mejora de 6 a 12 hilos es la más pronunciada en términos relativos dentro de su propio rango: en el Código 3 pasa de 10.38 s a 9.32 s, y en el Código 4 de 15.41 s a 13.44 s, representando reducciones de aproximadamente 10% y 13% respectivamente.
Con 18 hilos el rendimiento se degrada en todos los códigos, lo cual es especialmente significativo dado que esta laptop solo dispone de 8 hilos lógicos. Ejecutar 18 hilos sobre 8 recursos lógicos implica una multiplexación forzada que genera más overhead del que el hardware puede absorber.

Rango útil de paralelismo: estrictamente 12 hilos. A 18 hilos el rendimiento empeora de forma consistente.


### Comparativa de Escalabilidad

| Laptop | Mejora 6-->12 | Comportamiento a 18 hilos | Rango óptimo  |
|------ |----------|----------|-----------|
| A     | Moderada | Estancamiento leve | 12 hilos |
| B    | Consistente | Degradación mínima | 12 hilos |
| C    | Muy pronunciada | Estancamiento leve | 12 hilos | 
| D    | Pronunciada | Degradación clara | 12 hilos | 


El dato más relevante de esta tabla es que los 4 dispositivos convergen en 12 hilos como punto óptimo, independientemente de su arquitectura, sistema operativo o cantidad de núcleos disponibles. Esto sugiere que el límite no está impuesto únicamente por el hardware, sino también por la naturaleza de la carga de trabajo: las transformaciones de imágenes BMP con OpenMP, tal como están implementadas, no escalan más allá de ese umbral de forma productiva.

---

## 10. Conclusiones

### Conclusión general
El experimento confirma que el paralelismo tiene rendimientos decrecientes: existe un punto óptimo de concurrencia más allá del cual agregar hilos genera más overhead del que aporta beneficio. Para esta carga de trabajo específica, ese punto se ubicó consistentemente en 12 hilos en los 4 dispositivos evaluados.

### Conclusiones específicas
- **La laptop ```B```** obtuvo el mejor rendimiento global, siendo la más consistente a través de todos los códigos y niveles de hilos. Su combinación de alta frecuencia (4.79 GHz), 8 núcleos físicos y CachyOS la posiciona como el candidato más adecuado para actuar como nodo maestro en la etapa de transformaciones distribuidas.
- **La laptop ```A```** es la segunda mejor opción, con tiempos muy cercanos a los de la laptop B y un comportamiento estable en todas las pruebas. Es un candidato sólido como nodo esclavo de alto rendimiento.
- **La laptop ```C```** mostró el mayor rango de variabilidad del experimento, con resultados que van desde competitivos hasta los peores registrados. Su dependencia del paralelismo la hace predecible únicamente cuando se garantiza una configuración de hilos adecuada. Puede integrarse como nodo esclavo, siempre que opere con al menos 12 hilos.
- **La laptop ```D```** fue la más lenta en términos absolutos en prácticamente todas las pruebas, limitada por su hardware más antiguo y su menor cantidad de hilos lógicos disponibles. Puede participar en la red como nodo esclavo para tareas de menor carga, pero no es recomendable asignarle trabajos de alta demanda computacional.
- El número óptimo de hilos para esta carga de trabajo fue 12 en todos los dispositivos, independientemente de su arquitectura o sistema operativo.
- Aumentar a 18 hilos no produjo mejoras en ningún caso y en varios dispositivos empeoró el rendimiento, confirmando que el overhead de gestión supera el beneficio del paralelismo adicional.
- La mejora al pasar de 6 a 12 hilos fue real y consistente en todos los dispositivos, con ganancias que van desde un 5% en la laptop B hasta más de un 20% en la laptop C.