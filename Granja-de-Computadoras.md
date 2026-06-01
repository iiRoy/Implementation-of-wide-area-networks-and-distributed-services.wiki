> [!IMPORTANT]
> Este proyecto tiene como propósito desarrollar una aplicación con interfaz gráfica que permita al usuario cargar hasta 600 imágenes BMP, seleccionar las transformciones a aplicar y distribuir el procesamiento entre múltiples equipos en red mediante MPI. Los archivos de salida se generan automáticamente con una nomenclatura que identifica la transformación aplicada. En esta wiki se documenta la relación entre los elementos visuales de la interfaz y los procesos internos del sistema distribuido. Así como una comparativa entre el sistema construido y un ecosistema equivalente para AWS.


# Abstract

> Este trabajo documenta el desarrollo de una aplicación de escritorio para el procesamiento distribuido de imágenes BMP, compuesta por una interfaz gráfica y un sistema de cómputo en red formado por tres equipos. La aplicación permite cargar hasta 600 imágenes, definir reglas de transformación y distribuir la carga de trabajo entre los nodos disponibles mediante MPI, aprovechando además el paralelismo a nivel de datos con OpenMP dentro de cada máquina.
>
> El sistema extiende las rutinas de transformación desarrolladas previamente en lenguaje C e implementa un esquema master-worker donde un proceso coordinador distribuye dinámicamente los trabajos a los nodos de procesamiento. Cada imagen puede generar hasta seis salidas distintas, espejo horizontal y vertical en color y escala de grises, además de desenfoque configurable, almacenadas con una nomenclatura que identifica la transformación aplicada.
>
> Adicionalmente, esta wiki documenta la arquitectura del sistema distribuido, la relación entre cada elemento gráfico de la interfaz y el proceso interno que ejecuta, las métricas de rendimiento obtenidas expresadas en notación científica, y una comparativa de costo operativo anual frente a un servicio equivalente en AWS. Se incluye evidencia en video del funcionamiento completo del sistema.

# 1. Objetivo

Esta wiki tiene como objetivo documentar el desarrollo de una aplicación capaz de procesar imágenes BMP mediante un sistema distribuido controlado desde una interfaz gráfica. El sistema distribuye la carga de trabajo entre tres equipos conectados en red, aplicando transfomraciones en paralelo sobre conjuntos de hasta 600 imágenes y generando los archivos de salida con una nomenclatura consistente.

De manera más específica, se busca:

- Desarrollar una interfaz gráfica que permita cargar imágenes mediante arrastre y configurar las transformaciones a aplicar.
- Distribuir el procesamiento entre los equipos de la red mediante un esquema master-worker con MPI.
- Aplicar paralelismo a nivel de datos dentro de cada nodo usando OpenMP.
- Generar hasta seis saldias por imágen: espejo horizontal, vertical en color y escala de grises además de desenfoque configurable. 
- Generar automáticamente los archivos de salida con el nombre original más un sufijo que identifique la transformación realizada.
- Medir el rendimiento del sistema distribuido en píxeles procesados por segundo, expresado en notación científica.
- Comparar el costo operativo anual de la granja propia contra un servicio equivalente en AWS.
- Documentar la relación entre cada elemento gráfico de la interfaz y el proceso interno que ejecuta.
- Presentar evidencia visual del funcionamiento completo del proyecto mediante un video demostrativo.
---

# 2. Contexto experimental

## 2.1 Descripción general del sistema

El sistema propuesto corresponde a una aplicación de escritorio orientada al procesamiento distribuido de imágenes BMP. Su finalidad es ofrecer una capa de interacción gráfica que coordine la ejecución de transformaciones sobre múltiples equipos en red, de modo que el usuario no dependa de la ejecución manual desde terminal y el trabajo se distribuya automáticamente entre los nodos disponibles.

A diferencia del entregable intermedio, donde el énfasis estaba en la integración entre la interfaz gráfica y las rutinas de procesamiento local, en esta etapa el foco se encuentra en la coordinación entre tres componentes fundamentales:

1. La interfaz gráfica, encargada de la carga de imágenes, configuración de reglas y monitoreo del progreso.
2. El coordinador MPI (master), encargado de distribuir dinámicamente los trabajos entre los nodos de la red.
3. Los workers MPI, encargados de ejecutar las transformaciones en paralelo dentro de cada máquina usando OpenMP.

Por ello, esta práctica no solo evalúa que las transformaciones funcionen correctamente, sino también que la distribución de carga entre equipos esté bien implementada, documentada y demostrada con métricas de rendimiento.

## 2.2 Base técnica utilizada

Para este entregable se retomaron las implementaciones previas desarrolladas en lenguaje C y se extendieron con un módulo de procesamiento distribuido basado en MPI. La base de OpenMP desarrollada anteriormente se conserva íntegramente y opera dentro de cada nodo worker.

De forma general, el sistema combina dos niveles de paralelismo:
- Nivel de red (MPI):
* Patrón master-worker con balance dinámico de carga: el master distribuye jobs a medida que los workers quedan disponibles.
* Comunicación mediante MPI_Send / MPI_Recv con tres tags: TAG_JOB (enviar trabajo), TAG_DONE (confirmar resultado) y TAG_STOP (señal de terminación).
* Lanzamiento mediante mpiexec con --hostfile apuntando al machinefile de la red.

- Nivel de nodo (OpenMP):

* Lectura y escritura directa de archivos BMP.
* Implementación de transformaciones de imagen mediante funciones específicas en imgTrans.h.
* Uso de omp_set_num_threads() para definir la cantidad de hilos por nodo.
* Uso de omp_get_wtime() para medir tiempos de ejecución por job.
* Ejecución concurrente mediante #pragma omp parallel for schedule(static) dentro de cada función de transformación.

## 2.3 Requerimientos establecidos por la práctica

De acuerdo con la consigna del profesor, la aplicación debe cumplir con los siguientes requerimientos funcionales:

- Permitir al usuario arrastrar hasta 10 imágenes hacia la interfaz.
- Permitir la selección del tipo de procesamiento que se aplicará al conjunto de imágenes.
- Mostrar dentro de la interfaz todos los elementos visuales requeridos en el ejemplo proporcionado.
- Generar archivos de salida con el nombre original más un acrónimo alusivo a la transformación aplicada.
- Documentar dentro de la wiki todos los elementos gráficos de la interfaz.
- Explicar qué acción o proceso detona cada componente visual.
- Incluir un video demostrativo que compruebe el funcionamiento completo del proyecto.

## 2.4 Convención de nombres para archivos de salida

Cada archivo resultante debe conservar el nombre base de la imagen original y agregar un sufijo que identifique la transformación aplicada. Por ejemplo:

- `FotoA.bmp -> FotoA_vg.bmp`
- `FotoA.bmp -> FotoA_vc.bmp`

Donde el sufijo representa la operación realizada sobre la imagen. Esta convención permite identificar con claridad el resultado de cada procesamiento sin perder la referencia del archivo de origen.

> [!NOTE]
> En esta etapa del proyecto, la documentación no debe centrarse únicamente en el algoritmo de transformación, sino también en cómo la interfaz gráfica organiza, activa y comunica dichas operaciones al usuario.

### 2.5 Hardware del equipo

Las pruebas se ejecutaron dentro las siguientes máquinas:

| ID | Persona  | Sistema Operativo | Hilos | RAM utilizable | Perfil de energía | Frecuencia | Núcleos | Procesador |
|----|----------|-------------------|------:|---------------:|-------------------|------------|--------:|------------|
| A  | Abigail  | Linux (CachyOS)   | 12    | 30.59 GB       | Performance       | 4.6 GHz    | 6       | AMD Ryzen 5 7535HS     |
| B  | Rodrigo  | Linux (CachyOS)   | 16    | 14.86 GB       | Performance       | 4.79 GHz   | 8       | AMD Ryzen 7 6800HS     |
| C  | Álvaro   | Linux (CachyOS)   | 16    | 31.7 GB        | Performance       | 2.3 GHz    | 8       | Intel i7-11800H 11 gen |
| D  | Humberto | MacOs (Tahoe)    | 12     | 16 GB          | Performance       | 3.7 GHz    | 12       | Intel i5-9300H  11 gen |

Esto ya sugiere una base importante para interpretar resultados:

- La laptop ```B``` y la laptop ```C``` tienen la mayor cantidad de hilos, con ```16``` cada una.
- La laptop ```C``` y la laptop ```B``` tienen la misma cantidad de hilos y núcleos, pero la ```C``` cuenta con mucha más memoria RAM utilizable.
- La laptop ```A``` y la laptop ```D``` tienen ```12``` hilos, por lo que la ```D``` no es la de menor cantidad de hilos lógicos frente a ```A```.
- La laptop ```A```, ```B``` y ```C``` usan ```Linux (CachyOS)```, mientras que la laptop ```D``` usa ```MacOs (Tahoe)```, lo que puede influir en los resultados obtenidos.
- En términos de memoria disponible, la laptop ```A```, ```C``` se encuentran en valores cercanos a ```32 GB```, mientras que la laptop ```B``` y ```D``` tienen una capacidad considerablemente menor.

> [!NOTE]
> Diferencias en frecuencia, cantidad de hilos, memoria RAM y sistema operativo influyen directamente en el desempeño observado y en cómo escala el paralelismo.

---
# 3. Desarrollo del Entregable

## 3.1 Elaboración de la GUI

Para el desarrollo de la UI se utilizó el Software para creación de interfaces de usuarios con el nombre de Qt Designer, siendo esta decisión tomada debido a que los elementos generados con dicha herramienta son compatibles a través de los sistemas operativos principales (MacOS, Windows y Linux), lo cual en una granja de computadoras facilita el añadir más dispositivos.

Cabe mencionar que, debido a la naturaleza del entregable, se tuvieron que realizar múltiples ventanas y menús para poder cumplir con los requerimientos solicitados.

### 3.1.1 Ventana Principal
Siendo esta la principal ventana para el usuario, contando con las secciones de "Transformador" donde se realizan operaciones varias tales como:
* Cargar las imágenes a transformar.
* Eliminar imágenes que se hayan cargado anteriormente.
* Definir las reglas de las transformaciones a aplicar en las imágenes, siendo estas invertir las imágenes en su eje horizontal, vertical o en ambas, al igual que aplicar desenfoques de diferentes grados a modificar el Kerner. Todas las operaciones anteriormente mencionadas se pueden aplicar en escala de grises, o en colores primarios.
* Seleccionar a cuáles imágenes de las que se han subido se van a aplicar los cambios.
* Ver el tiempo de ejecución del código.
* Definir la carpeta donde se guardarán las imágenes que resulten.
* Modificar la cantidad de Threads para llevar las operaciones de transformación.
* Acceder a la sección "Acerca de" para leer más respecto al proyecto, tal como el equipo de desarrollo, una descripción de este, la clase para la cuál se está desarrollando, el grupo, código de la materia y la versión.

### 3.1.2 Seleccionador de imágenes
Una interfaz a la cual se accede desde el botón "Seleccionar imágenes..." de la **Ventana Principal**, contando con una barra deslizadora para trasladarse en la lista de todas las imágenes que han sigo cargadas, y permitiendo indicar con una casilla de verificación cuáles imágenes se deben transformar y cuáles no, en caso de que no se deseen aplicar las transformaciones en todas las imágenes que se han cargado.
<p alight="center">
<img width="600" height="460" alt="image" src="https://github.com/user-attachments/assets/97c1fcbe-99fd-44a4-bca9-552c111eb13f" />
</p>

### 3.1.2 Seleccionador de colores
Se debe hacer clic en el botón "Seleccionar color", mostrando una breve descripción respecto al funcionamiento de la misma, mencionado que se brinda al usuario la opción de seleccionar cuáles canales de color puede usar, tal como Rojo, Verde y Azul (en conjunto con cualquier mezcla de estos 3), al igual que puede aplicar una escala de grises.
<p alight="center">
<img width="600" height="460" alt="image" src="https://github.com/user-attachments/assets/ea7220fc-15ab-403d-bee3-efc548c871ac" />
</p>

## 3.2 Elaboración de funciones de transformación

Para este ejercicio se retomaron cuatro implementaciones previas desarrolladas en lenguaje C. En ellas se identifican rutinas orientadas al procesamiento de imágenes BMP, así como el uso de OpenMP para dividir tanto la ejecución de funciones de manera paralela como en el nivel de datos.

Las funciones que se pueden usar para las transformaciones de las imágenes son las siguientes:
* Giro espero: Donde se invierte el eje horizontal de la imagen, dando como resultado que los elementos en la imagen que estuvieran en la derecha se pasan al lado izquierdo de la misma y viceversa.
* Giro vertical: En esta instancia se invierte el eje vertical, obteniendo un resultado donde la imagen se ha puesto "de cabeza".
* Giro vertical espejo: Siendo una mezcla de ambas funciones anteriores en cuanto el resultado refiere, siendo así que la imagen se voltea en ambos ejes, transformando lo que anteriormente era el lado derecho en el lado izquierdo y la parte superior se vuelve la inferior. En términos más simples se podría decir que la imagen se voltea totalmente en una de sus esquinas.
* Desenfocado: Volviendo la imagen más borrosa en base al Kernel asignado por el usuario, procurando que este sea múltiplos de 17.

# 4. Arquitectura general del sistema
La aplicación se divide en tres módulos principales:

## 4.1 Interfaz gráfica (GUI)

Responsable de la interacción con el usuario:

- Botones
- Ventanas
- Selectores
- Inputs
- Mensajes emergentes

## 4.2 Módulo de procesamiento

Encargado de ejecutar transformaciones sobre imágenes:

- Giro horizontal
- Giro vertical
- Giro doble
- Desenfoque
- Conversión de color

## 4.3 Módulo de archivos

Administra:

- Lectura BMP
- Escritura BMP
- Renombrado automático
- Carpeta destino

# 5. Relación entre interfaz gráfica y procesos internos

| Elemento gráfico | Acción del usuario | Proceso interno ejecutado |
|-----------------|-------------------|---------------------------|
| Botón "Cargar imágenes" | Seleccionar archivos | Lectura y validación BMP |
| Drag & Drop | Arrastrar imágenes | Registro automático en lista |
| Checkbox imagen | Activar/desactivar imagen | Marcar imagen para procesamiento |
| Dropdown de reglas | Elegir efecto | Configuración de función a ejecutar |
| Input Threads | Definir número de hilos | omp_set_num_threads() |
| Selector carpeta | Elegir destino | Guardar ruta de salida |
| Botón Procesar | Ejecutar transformación | Procesamiento paralelo |
| Tiempo de ejecución| Mostrar duración | omp_get_wtime() |
| Botón Acerca de | Ver información | Mostrar ventana secundaria |

# 6. Flujo de operación del usuario

## 6.1 Instrucciones Realizadas en build_ui.sh
1. Transforma el archvio PixFarm.ui en un .py para crear los elementos de la ventana principal, como los botones y las opciones, de tal manera que puedan llamarse para aplicaar funciones de nuesro archivo para_image.c
2. Convierte el archvio dialog_colores.ui en un .py, encargándose de la ventana de "Selección de Colores" para generar una ventana la cuál contiene la escala de colores a emplear.
3. El archivo dialog_seleccion_imagenes.ui igualmente se compila en un .py para generar al ventana de "Selección de Imágenes", donde el usuario puede escoger que archivos desea subir.
4. Compila el archivo para_image.c el cuál realiza las transformaciones, y agrega optimizaciones para el Hardware del dispositivo actual y acticva OpenMP para paralelizar tareas.
5. Indica en la terminal que haya convertido las imágenes correctamente.
6. Ejecuta el archivo main.py para llamar el archivo main_window.py para posteriormente establecer la conexión con el archivo ejecutable de para_image.c para ejecutar sus funciones por medio de los botones y otros componentes en las ventanas.

## 6.2 Pasos Realizados por el Usuario 
1. Abrir aplicación/Correr ./build_ui.sh.
2. Cargar imágenes BMP.
3. Seleccionar imágenes objetivo.
4. Agregar reglas de transformación para las imágenes.
4.1 Configurar colores / kernel / threads.
5. Seleccionar carpeta destino.
6. Ejecutar procesamiento.
7. Visualizar tiempo de ejecución.
8. Consultar archivos generados.

# 7. Conclusiones
## Conclusión general

Se desarrolló exitosamente una aplicación funcional y multiplataforma capaz de procesar imágenes BMP mediante una interfaz gráfica intuitiva.

La integración entre GUI y rutinas desarrolladas en lenguaje C permitió reutilizar lógica previa y encapsularla en una experiencia amigable para el usuario.

## Conclusiones específicas

- La interfaz simplifica procesos técnicos complejos.
- OpenMP permitió acelerar transformaciones múltiples.
- Qt Designer facilitó diseño multiplataforma.
- La separación entre GUI y lógica interna mejora mantenimiento futuro.

# 8. Vídeo de la Aplicación en Funcionamiento
[Entregable Intermedio.webm](https://github.com/user-attachments/assets/8424429d-18d3-4a1d-9a19-874ea609037b)