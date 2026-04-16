> [!IMPORTANT]
> Este experimento busca comparar el desempeño de los múltiples dispositivos del equipo para identificar cuál sería el "amo" y los "esclavor" para llevar a cabo la transformación de imágenes.

## Abstract

> Este trabajo evalúa el rendimiento de una implmentación paraleda de múltiples transformaciones a imágenes BMP de gran formato, analizando el comportamiento del tiempo de ejecicón en función del número de hilos en 4 entornos de Hardware distintos. El estudio examina la eficiencia de los dispositivos con paralelismo bajo diferentes configuraciones, identificando cuál es capaz de soportar las cargas en un menor tiempo.
>
> Los resultados muestran que de los 4 equipos evaluados, aquel que requirió la menor cantidad de tiempo y por ende es la más adecuada para gestionar los procesos a través de la red entre los 
> Los resultados evidencian que el aumento del número de hilos no produce una mejora lineal en el tiempo de ejecución, debido a factores como la sobrecarga de gestión de hilos, la contención de recursos y las características del sistema subyacente. Se observa la existencia de un rango óptimo de paralelización, variable según el hardware, más allá del cual el rendimiento tiende a estabilizarse o incluso empeorar.
>
> Asimismo, el análisis comparativo entre sistemas pone de manifiesto la influencia significativa de la arquitectura del procesador, el sistema operativo y la configuración del entorno de ejecución en la eficiencia del programa paralelo.

## 1. Objetivo

Esta wiki analiza el rendimiento del programa paralelo de cálculo de Pi del equipo, comparando los tiempos de ejecución obtenidos al variar el número de hilos. El propósito es identificar:

- ¿Qué configuración ofrece el mejor tiempo para cada integrante?
- ¿Cómo escala el programa al aumentar los hilos?
- ¿Qué diferencias pueden atribuirse al hardware o al sistema operativo?
- ¿Qué conclusiones metodológicas se pueden extraer del experimento?


![Ejemplo de ejecución](https://github.com/user-attachments/assets/a3d4c44d-9d6c-4892-b2c6-00d630683141)


---

## 2. Contexto experimental

### 2.1 Programa utilizado

El código fuente implementa una aproximación numérica de Pi mediante integración, usando **OpenMP** para paralelizar el trabajo entre hilos. Cada hilo procesa una parte del rango de iteración y acumula una suma parcial, que luego se combina al final.

- Usa `omp_get_wtime()` para medir el tiempo.
- Reparte iteraciones entre hilos a partir del identificador de cada thread.
- El volumen de trabajo es de 1.9e9.

```c
#include <stdio.h>
#include <omp.h>

static long num_pasos = 1.9e9;
double paso;

#define NUM_THREADS XX //Cambiamos "XX" por el número de hilos que se desea utilizar para la experimentación controlada.

int main() {
    int i, nthreads;
    double pi, sum[NUM_THREADS];

    paso = 1.0 / (double) num_pasos;

    omp_set_num_threads(NUM_THREADS);

    const double ST = omp_get_wtime();

    #pragma omp parallel
    {
        int i, id, nthrds;
        double x;

        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();

        if (id == 0)
            nthreads = nthrds;

        for (i = id, sum[id] = 0.0; i < num_pasos; i += nthrds) {
            x = (i + 0.5) * paso;
            sum[id] += 4.0 / (1.0 + x * x);
        }
    }

    for (i = 0, pi = 0.0; i < nthreads; i++) {
        pi += sum[i] * paso;
    }

    printf("pi = (%lf)\n", pi);

    const double STOP = omp_get_wtime();
    printf("Tiempo = %lf\n", (STOP - ST));

    return 0;
}
```
> [!TIP]
> Puedes consultar la implementación completa en el repositorio: [pi_parallel.c en GitHub](https://github.com/iiRoy/Threads-Comparison-Performance/blob/main/Threads%20Comparison%20Performance/pi_parallel.c)

### 2.2 Hardware del equipo

Las pruebas se ejecutaron dentro las siguientes máquinas:

| ID | Persona  | Sistema Operativo | Hilos | RAM utilizable | Perfil de energía | Frecuencia | Núcleos | Procesador |
|----|----------|-------------------|------:|---------------:|-------------------|------------|--------:|------------|
| A  | Abigail  | Linux (CachyOS)   | 12    | 30.59 GB       | Equilibrado       | 4.6 GHz    | 6       | AMD Ryzen 5 7535HS |
| B  | Rodrigo  | Linux (CachyOS)   | 16    | 14.86 GB       | No especificado   | 4.79 GHz   | 8       | AMD Ryzen 7 6800HS |
| C  | Álvaro   | Windows 11        | 16    | 31.7 GB        | Equilibrado       | 2.3 GHz    | 8       | Intel i7-11800H 11 gen |

Esto ya sugiere una base importante para interpretar resultados:

- La laptop ```A``` parte con la CPU más fuerte.
- La laptop ```B``` tiene menos hilos lógicos.
- La laptop ```C``` corre en Windows, mientras que la laptop ```A``` y ```B``` usan Linux.

> [!NOTE]
> Diferencias en frecuencia, arquitectura y sistema operativo influyen directamente en cómo escala el paralelismo.

---

## 3. Datos medidos

Se midieron los siguientes tiempos para estas cantidades de hilos:

`1, 5, 10, 20, 50, 75, 100, 200, 500, 750, 1000, 1500, 2000, 5000, 7500, 10000`

### 3.1 Tabla consolidada

| Hilos | Laptop A | Laptop B | Laptop C |
|---:|---:|---:|---:|
| 1 | 5.555951 | 6.447261 | 10.17 |
| 5 | 18.089424 | 35.169669 | 16.63 |
| 10 | 18.772750 | 25.513639 | 23.25 |
| 20 | 11.611307 | 12.206190 | 7.92 |
| 50 | 5.701553 | 5.011657 | 8.09 |
| 75 | 5.035934 | 4.520729 | 6.20 |
| 100 | 3.183143 | 2.759085 | 3.58 |
| 200 | 2.329701 | 1.740351 | 3.93 |
| 500 | 2.039387 | 1.407489 | 3.10 |
| 750 | 1.850639 | 1.343163 | 2.69 |
| 1000 | 2.335648 | 1.274770 | 2.518 |
| 1500 | 2.005587 | 1.316799 | 2.49 |
| 2000 | 2.060329 | 1.462688 | 2.51 |
| 5000 | 2.334864 | 2.541903 | 2.18 |
| 7500 | 3.466168 | 2.729314 | 2.46 |
| 10000 | 3.638604 | 3.451208 | 2.43 |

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

- **La laptop ```A``` logra su mejor tiempo** con **750 hilos**: **1.850639 s**.
- **La laptop ```B``` obtiene el mejor tiempo absoluto del equipo**: **1.274770 s** con **1000 hilos**.
- **La laptop ```C``` logra su mejor tiempo** con **5000 hilos**: **2.18 s**.
- En general, **la laptop ```B``` domina la zona media del experimento**.
- **La laptop ```C``` domina la zona extrema** entre 5000 y 10000 hilos.
- Las tres laptops muestran un comportamiento no lineal: **subir hilos no siempre mejora el tiempo**.
- Los resultados de 5 y 10 hilos son especialmente malos para las tres laptops.

---

## 5. Análisis por integrante

## 5.1 Abigail

### Mejor resultado
- **1.850639 s con 750 hilos**

### Peor resultado
- **18.772750 s con 10 hilos**

### Ejemplo Video de Ejecución

> [!TIP]
> Haz clic en la imagen para ver el video.

[![Demo cálculo de Pi - Laptop A](https://github.com/iiRoy/Implementation-of-wide-area-networks-and-distributed-services/blob/main/Threads%20Comparison%20Performance/Images/LaptopA.png)](https://www.youtube.com/watch?v=yauKNg4bVy0)

### Evolución

La laptop ```A``` presenta este patrón:

1. Con **1 hilo**, empieza en **5.555951 s**, mejor que la laptop ```B``` y mucho mejor que la laptop ```C```.
2. Al pasar a **5 y 10 hilos**, el rendimiento cae de forma fuerte.
3. A partir de **20 hilos**, empieza una recuperación sostenida.
4. Entre **100 y 2000 hilos**, entra en su zona más eficiente.
5. Su pico óptimo ocurre en **750 hilos**.
6. Después de **5000 hilos**, vuelve a empeorar con claridad.

### Interpretación

La laptop ```A``` tiene:

- Muy buen rendimiento base con poca contención,
- Una penalización fuerte en configuraciones pequeñas-medias,
- Ina buena estabilización en la zona alta.

Frente a su medición de 1 hilo, su mejor tiempo representa una mejora cercana al **66.7%**.

---

## 5.2 Rodrigo

### Mejor resultado
- **1.274770 s con 1000 hilos**

### Peor resultado
- **35.169669 s con 5 hilos**

### Ejemplo Video de Ejecución

> [!TIP]
> Haz clic en la imagen para ver el video.

[![Demo cálculo de Pi - Laptop B](https://github.com/iiRoy/Implementation-of-wide-area-networks-and-distributed-services/blob/main/Threads%20Comparison%20Performance/Images/LaptopB.png)](https://www.youtube.com/watch?v=fbqDXReNZVg)

### Evolución

La laptop ```B``` fue el caso más interesante del experimento:

1. Con **1 hilo**, registra **6.447261 s**.
2. Con **5 hilos**, su tiempo sube hasta **35.169669 s**, el peor valor de toda la tabla.
3. Con **10 hilos**, sigue muy alto: **25.513639 s**.
4. A partir de **20 hilos**, empieza una mejora muy fuerte.
5. Entre **50 y 2000 hilos**, es claramente el mejor del equipo en casi todos los puntos.
6. Su mejor marca aparece en **1000 hilos**, con **1.274770 s**.
7. Luego pierde eficiencia a partir de **5000 hilos**.

### Interpretación

La laptop ```B``` es quien muestra la **mejor aceleración global** del equipo. Frente a su tiempo con 1 hilo, mejora aproximadamente un **80.2%**.

---

## 5.3 Álvaro

### Mejor resultado
- **2.18 s con 5000 hilos**

### Peor resultado
- **23.25 s con 10 hilos**

### Ejemplo Video de Ejecución

> [!TIP]
> Haz clic en la imagen para ver el video.

[![Demo cálculo de Pi - Laptop C](https://github.com/iiRoy/Implementation-of-wide-area-networks-and-distributed-services/blob/main/Threads%20Comparison%20Performance/Images/LaptopC.png)](https://www.youtube.com/watch?v=xlr3IPeFYos)

### Evolución

La laptop ```C``` muestra un perfil distinto:

1. Parte peor con **1 hilo**: **10.17 s**.
2. También cae mucho con **5 y 10 hilos**.
3. En **20 hilos** logra una bajada fuerte a **7.92 s**, siendo el mejor en ese punto.
4. En la zona intermedia queda por detrás de la laptop ```B```.
5. Desde **5000 hilos en adelante**, se convierte en el mejor del grupo.
6. Su mejor valor es **2.18 s con 5000 hilos**, y además conserva bastante estabilidad en **7500** y **10000** hilos.

### Interpretación

La laptop ```C``` no tiene el mejor tiempo absoluto, pero sí muestra algo importante: **estabilidad en la cola alta del experimento**. Mientras la laptop ```A``` y ```B``` empeoran más allá de cierto punto, la laptop ```C``` mantiene tiempos relativamente compactos entre 5000 y 10000 hilos.

---

## 6. Comparación directa entre los tres

## 6.1 Quién gana en cada región

### Zona baja
- **1 hilo**: gana **laptop ```A```**
- **5 hilos**: gana **laptop ```B```**
- **10 hilos**: gana **laptop ```A```**
- **20 hilos**: gana **laptop ```A```**

### Zona media
De **50 a 2000 hilos**, la **laptop ```B```** es la mejor. Gana en:

- 50
- 75
- 100
- 200
- 500
- 750
- 1000
- 1500
- 2000

### Zona alta

De **5000 a 10000 hilos**, la **laptop ```C```** es la mejor. Gana en:
- 5000
- 7500
- 10000

---

## 6.2 Mejor tiempo absoluto

Ranking de mejores marcas personales:

1. **Laptop ```B```** — **1.274770 s** en 1000 hilos.  
2. **Laptop ```A```** — **1.850639 s** en 750 hilos. 
3. **Laptop ```C```** — **2.18 s** en 5000 hilos.

---

## 6.3 Rendimiento base con 1 hilo

Con 1 hilo, el ranking es:

1. **Laptop ```A```** — 5.555951 s  
2. **Laptop ```B```** — 6.447261 s  
3. **Laptop ```C```** — 10.17 s

Esto muestra que el mejor rendimiento paralelo no coincide necesariamente con el mejor rendimiento secuencial.

---

## 6.4 Estabilidad general

Si observamos el comportamiento global:

- **La laptop ```B```** es el más rápido en la mayor parte del rango útil.
- **La laptop ```A```** tiene buen comportamiento general, pero con una curva menos agresiva.
- **La laptop ```C```** arranca peor, pero resiste mejor en el rango extremo.

---

## 7. Tendencias del gráfico

La gráfica nos permite ver diferentes tendencias interesantes:

- Las tres curvas tienen un **descenso fuerte inicial** tras superar la zona problemática de 5–10 hilos.
- Luego entran en una zona de **meseta baja**.
- Finalmente aparece una **subida o degradación** en los rangos más altos, salvo que la laptop ```C``` la amortigua mejor.

En otras palabras:

- Hay una región donde agregar más hilos sí ayuda.
- Una región donde el beneficio de agregar más hilos se reduce.
- Una región donde el exceso de hilos empieza a costar más de lo que aporta.

---

## 8. Interpretación técnica del comportamiento

## 8.1 ¿Por qué más hilos no siempre significa menos tiempo?

En teoría, más hilos pueden repartir mejor el trabajo. En la práctica, aparecen costes adicionales:

- Creación y gestión de hilos.
- Sincronización.
- Planificación del sistema operativo.
- Uso de caché.
- Contención de memoria.
- Dobrecarga del runtime de OpenMP.

Cuando esos costes crecen más rápido que el beneficio del paralelismo, el tiempo empeora.

> [!TIP]
> Más hilos solo mejoran el rendimiento cuando el costo de coordinación es menor que el beneficio del paralelismo.

---

## 8.2 ¿Por qué 5 y 10 hilos salen tan mal?

Los valores en 5 y 10 hilos son extrañamente altos para los tres equipos. Eso sugiere que no se trata solo de una diferencia de CPU, sino de una condición experimental compartida o de una interacción concreta entre el programa y la configuración usada.

Hipótesis posibles:

- Afinidad de hilos mal distribuida.
- Calentamiento insuficiente en algunas corridas.
- Frecuencia del procesador variando por perfil energético.
- Compilación distinta entre corridas.
- Una forma de medición no totalmente homogénea.

> [!NOTE]
> El comportamiento anómalo en 5 y 10 hilos aparece en los tres equipos, lo que sugiere un factor común más allá del hardware individual.

---

## 9. Lectura por escalabilidad

### Abigail
Escala bien desde 20 hasta 750 hilos, luego se estabiliza y finalmente pierde eficiencia.

### Rodrigo
Es la laptop con mejor escala en el rango útil. Su mínimo en 1000 hilos indica que su máquina aprovecha más eficazmente el paralelismo antes de saturarse.

### Álvaro
Escala peor al principio, pero aguanta mejor en el rango más alto. Su comportamiento puede interpretarse como menos explosivo, pero más estable cuando el experimento entra en sobreparalelización extrema.

---

## 10. Conclusiones

### Conclusión general
El experimento muestra que el rendimiento del cálculo paralelo de Pi depende fuertemente del equipo y de la cantidad de hilos usada. No existe una única configuración óptima para todos.

### Conclusiones específicas
- **La laptop ```B```** obtuvo el mejor rendimiento global del equipo.
- **La laptop ```A```** fue la mejor con 1 hilo y mostró una mejora consistente en el rango medio.
- **La laptop ```C```** fue el más resistente en rangos de hilos extremadamente altos.
- El rango **5–10 hilos** fue problemático para todos.
- La zona más útil del experimento, en términos prácticos, parece estar entre **100 y 2000 hilos**.

> [!CAUTION]
> Aumentar el número de hilos más allá del rango óptimo puede degradar el rendimiento, incluso en hardware potente.