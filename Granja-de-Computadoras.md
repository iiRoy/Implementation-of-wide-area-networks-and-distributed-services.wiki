> [!IMPORTANT]
> Este proyecto tiene como propósito desarrollar una aplicación con interfaz gráfica que permita al usuario cargar hasta 600 imágenes BMP, seleccionar las transformaciones a aplicar y distribuir el procesamiento entre múltiples equipos en red mediante MPI. Los archivos de salida se generan automáticamente con una nomenclatura que identifica la transformación aplicada. En esta wiki se documenta la relación entre los elementos visuales de la interfaz y los procesos internos del sistema distribuido, así como una comparativa entre el sistema construido y un ecosistema equivalente en AWS. Las métricas de rendimiento y la comparativa de costos están disponibles en el submenú "Acerca de" de la aplicación.

# Abstract

> Este trabajo documenta el desarrollo de una aplicación de escritorio para el procesamiento distribuido de imágenes BMP, compuesta por una interfaz gráfica y un sistema de cómputo en red formado por tres equipos. La aplicación permite cargar hasta 600 imágenes, definir reglas de transformación y distribuir la carga de trabajo entre los nodos disponibles mediante MPI, aprovechando además el paralelismo a nivel de datos con OpenMP dentro de cada máquina.
>
> El sistema extiende las rutinas de transformación desarrolladas previamente en lenguaje C e implementa un esquema master-worker donde un proceso coordinador distribuye dinámicamente los trabajos a los nodos de procesamiento. Cada imagen puede generar hasta seis salidas distintas — espejo horizontal y vertical en color y escala de grises, además de desenfoque configurable — almacenadas con una nomenclatura que identifica la transformación aplicada.
>
> Adicionalmente, esta wiki documenta la arquitectura del sistema distribuido, la relación entre cada elemento gráfico de la interfaz y el proceso interno que ejecuta, las métricas de rendimiento obtenidas expresadas en notación científica, y una comparativa de costo operativo anual frente a un servicio equivalente en AWS. Se incluye evidencia en video del funcionamiento completo del sistema.

# 1. Objetivo

Esta wiki tiene como objetivo documentar el desarrollo de una aplicación capaz de procesar imágenes BMP mediante un sistema distribuido controlado desde una interfaz gráfica. El sistema distribuye la carga de trabajo entre tres equipos conectados en red, aplicando transformaciones en paralelo sobre conjuntos de hasta 600 imágenes y generando los archivos de salida con una nomenclatura consistente.

De manera más específica, se busca:

- Desarrollar una interfaz gráfica que permita cargar imágenes mediante arrastre y configurar las transformaciones a aplicar.
- Distribuir el procesamiento entre los equipos de la red mediante un esquema master-worker con MPI.
- Aplicar paralelismo a nivel de datos dentro de cada nodo usando OpenMP.
- Generar hasta seis salidas por imagen: espejo horizontal y vertical en color y escala de grises, además de desenfoque configurable.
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

**Nivel de red (MPI):**

- Patrón master-worker con balance dinámico de carga: el master distribuye jobs a medida que los workers quedan disponibles.
- Comunicación mediante `MPI_Send` / `MPI_Recv` con tres tags: `TAG_JOB` (enviar trabajo), `TAG_DONE` (confirmar resultado) y `TAG_STOP` (señal de terminación).
- Lanzamiento mediante `mpiexec` con `--hostfile` apuntando al `machinefile` de la red.

**Nivel de nodo (OpenMP):**

- Lectura y escritura directa de archivos BMP.
- Implementación de transformaciones de imagen mediante funciones específicas en `imgTrans.h`.
- Uso de `omp_set_num_threads()` para definir la cantidad de hilos por nodo.
- Uso de `omp_get_wtime()` para medir tiempos de ejecución por job.
- Ejecución concurrente mediante `#pragma omp parallel for schedule(static)` dentro de cada función de transformación.

## 2.3 Requerimientos establecidos por la práctica

De acuerdo con la consigna del entregable final, el sistema debe cumplir con los siguientes requerimientos:

**Sistema distribuido:**

- Procesar al menos 50 imágenes de gran formato por computadora en la red, usando OpenMP.
- Generar por cada imagen las siguientes seis salidas: escala de grises, espejo horizontal a color, espejo vertical a color, espejo horizontal en escala de grises, espejo vertical en escala de grises, y desenfoque con kernel entre 55 y 155.
- Almacenar cada archivo de salida con el nombre original más un sufijo que identifique la transformación.
- Determinar el número de píxeles totales procesados por el sistema distribuido, expresado en notación científica.
- Comparar el costo de operación anual del sistema distribuido contra un servicio equivalente en AWS, considerando 8 horas diarias de lunes a viernes.
- Entregar los resultados en un reporte en GitHub y una presentación de 5 minutos.

**Interfaz gráfica:**

- Permitir seleccionar una carpeta con hasta 600 archivos a procesar.
- Mostrar la carpeta donde se encuentran los archivos de salida ya procesados.
- Mostrar un elemento gráfico que estime el tiempo restante de procesamiento.
- Mostrar las métricas de rendimiento y la comparativa de costos dentro de la interfaz.
- Incluir un submenú con los nombres de los miembros del equipo.

## 2.4 Convención de nombres para archivos de salida

Cada archivo resultante sigue el patrón:

```
{base}_{color_key}_{effect_key}_{value_key}.bmp
```

Donde `color_key` indica los canales activos (`RGB`, `R-G`, `RGB-G`, etc.), `effect_key` indica la operación (`INV` o `DES`) y `value_key` indica la dirección o el kernel aplicado. Por ejemplo:

| Transformación | Ejemplo de salida |
|---|---|
| Espejo horizontal a color | `D1_RGB_INV_HOR.bmp` |
| Espejo vertical a color | `D1_RGB_INV_VER.bmp` |
| Espejo horizontal en grises | `D1_RGB-G_INV_HOR.bmp` |
| Espejo vertical en grises | `D1_RGB-G_INV_VER.bmp` |
| Desenfoque kernel 34 a color | `D6_RGB_DES_34.bmp` |
| Desenfoque kernel 34 en grises | `D1_RGB-G_DES_34.bmp` |

Esta convención permite identificar con claridad el resultado de cada procesamiento sin perder la referencia del archivo de origen.

> [!NOTE]
> El nombre de salida se construye automáticamente en `MainWindow.build_jobs_file()` a partir de la selección de canales, efecto y valor configurados por el usuario en la interfaz.

## 2.5 Hardware del equipo

Las pruebas se ejecutaron en las siguientes máquinas:

| ID | Persona | Sistema Operativo | Hilos | RAM utilizable | Perfil de energía | Frecuencia | Núcleos | Procesador |
|----|---------|-------------------|------:|---------------:|-------------------|------------|--------:|------------|
| A | Abigail | Linux (CachyOS) | 12 | 30.59 GB | Performance | 4.6 GHz | 6 | AMD Ryzen 5 7535HS |
| B | Rodrigo | Linux (CachyOS) | 16 | 14.86 GB | Performance | 4.79 GHz | 8 | AMD Ryzen 7 6800HS |
| C | Álvaro | Linux (CachyOS) | 16 | 31.7 GB | Performance | 2.3 GHz | 8 | Intel i7-11800H 11 gen |

Esto ya sugiere una base importante para interpretar resultados:

- Las laptops `B` y `C` tienen la mayor cantidad de hilos, con `16` cada una.
- Las laptops `B` y `C` tienen la misma cantidad de hilos y núcleos, pero la `C` cuenta con mucha más memoria RAM utilizable.
- En términos de memoria disponible, las laptops `A` y `C` se encuentran en valores cercanos a `32 GB`, mientras que la `B` tiene una capacidad considerablemente menor.

> [!NOTE]
> Diferencias en frecuencia, cantidad de hilos, memoria RAM y sistema operativo influyen directamente en el desempeño observado y en cómo escala el paralelismo.

---

# 3. Desarrollo del entregable

## 3.1 Elaboración de la GUI

Para el desarrollo de la interfaz gráfica se utilizó Qt Designer, herramienta seleccionada por su compatibilidad multiplataforma (macOS, Windows y Linux), lo cual facilita incorporar nuevos dispositivos a la granja sin problemas de portabilidad. La interfaz se compone de una ventana principal y tres diálogos auxiliares.

### 3.1.1 Ventana principal

Es el punto de entrada del usuario. Desde aquí se controla todo el flujo de trabajo: carga de imágenes, configuración de reglas de transformación, selección de carpeta de destino y lanzamiento del procesamiento distribuido. Sus funciones principales son:

- Cargar hasta 600 imágenes BMP mediante botón o arrastre directo a la lista.
- Eliminar imágenes individuales o limpiar la lista completa.
- Configurar reglas de transformación: tipo de efecto (inversión o desenfoque), dirección o kernel, y canales de color activos.
- Seleccionar qué imágenes de la lista serán procesadas.
- Definir la carpeta donde se guardarán los archivos de salida.
- Configurar el número de hilos OpenMP por nodo.
- Ejecutar el procesamiento distribuido vía MPI y monitorear el progreso en tiempo real.
- Ver el tiempo total de ejecución al finalizar.
- Acceder al submenú "Acerca de" con información del proyecto, nombres del equipo, métricas de rendimiento y comparativa de costos vs AWS.

<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/9879c21f-715c-4afd-96f2-2dcd2f2eaf5a" />

<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/1630e64c-6c4a-449d-a5c1-37d5a16c4818" />

<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/cb5a4658-0e1f-4b06-89c1-8673bdde3a9e" />

### 3.1.2 Seleccionador de imágenes

Accesible desde el botón "Seleccionar imágenes..." de la ventana principal. Muestra la lista completa de imágenes cargadas con una casilla de verificación por cada una, permitiendo indicar cuáles deben incluirse en el procesamiento. Incluye barra deslizadora para navegar listas largas.

<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/44933832-4b80-44cf-b8ce-8806ddc08dd4" />

### 3.1.3 Seleccionador de colores

Accesible desde el botón "Seleccionar color". Permite activar o desactivar individualmente los canales Rojo, Verde y Azul, así como aplicar conversión a escala de grises. Al activar grises, los demás checkboxes cambian visualmente a gris para indicar el modo. El diálogo valida que al menos un canal RGB esté activo antes de confirmar.

<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/0d8305f0-a499-4ecc-9eab-17b188d10329" />

### 3.1.4 Diálogo de progreso

Aparece automáticamente al lanzar el procesamiento y muestra en tiempo real el estado de la ejecución distribuida. Es modal pero no bloqueante: utiliza `show()` en lugar de `exec()` para que el event loop de Qt siga procesando las señales del proceso MPI. Sus elementos son:

- **Barra de progreso:** avanza conforme llegan líneas `FIN` del stdout de `mpiexec`.
- **Porcentaje completado:** texto numérico sincronizado con la barra.
- **Contador de transformaciones:** "Procesadas X de Y transformaciones".
- **Tiempo transcurrido y ETA:** calculado como promedio por job una vez completados al menos 5 trabajos; antes muestra "calculando...".
- **Último evento:** última línea significativa recibida del proceso MPI, por ejemplo: `[rank 1][host pca] FIN output=D1_RGB_INV_HOR effect=inv value=2 tiempo=0.124731 s`
- **Botón "Cancelar":** envía `SIGKILL` al proceso `mpiexec`, terminando inmediatamente todos los workers en los nodos remotos.

<img width="1108" height="610" alt="image" src="https://github.com/user-attachments/assets/886820b3-afad-4225-b9d1-e40a10aae216" />

---

## 3.2 Rutinas de transformación de imagen: `para_image.c` e `imgTrans.h`

Este módulo constituye la base de transformación de imágenes del proyecto. Fue desarrollado en el entregable intermedio y se conserva íntegramente en el entregable final, donde es consumido por `para_image_mpi.c` a través del header `imgTrans.h`.

Las funciones de transformación disponibles son:

- **Espejo horizontal (`INV_HOR`):** Invierte el eje horizontal de la imagen, trasladando los elementos del lado derecho al izquierdo y viceversa.
- **Espejo vertical (`INV_VER`):** Invierte el eje vertical, obteniendo una imagen volteada de cabeza.
- **Espejo doble (`INV_VH`):** Combina ambas inversiones, volteando la imagen simultáneamente en los dos ejes.
- **Desenfoque (`DES`):** Aplica un efecto de borrosidad sobre la imagen en base al tamaño de kernel configurado por el usuario.

Todas las funciones soportan selección de canales de color (R, G, B) y conversión a escala de grises, y utilizan `#pragma omp parallel for schedule(static)` internamente para paralelizar el procesamiento a nivel de píxel dentro de cada nodo.

---

## 3.3 Motor de procesamiento distribuido: `para_image_mpi.c`

Este módulo es el núcleo del sistema distribuido. Implementa el patrón master-worker sobre MPI, donde un proceso coordinador distribuye dinámicamente los trabajos entre los nodos de la red y cada worker los ejecuta en paralelo usando OpenMP.

### 3.3.1 Proceso master (rank 0)

Su responsabilidad principal es coordinar la distribución de trabajo. Dado que corre en `pcb` y ese nodo tiene 16 slots disponibles, los 15 procesos restantes en ese mismo nodo corren como workers y sí ejecutan transformaciones:

1. Lee y parsea el archivo `jobs.tsv` en memoria como un arreglo de strings.
2. Envía un job inicial a cada worker disponible (ranks 1..N-1).
3. Entra en un bucle bloqueante esperando respuestas de cualquier worker (`MPI_ANY_SOURCE`).
4. Cuando un worker responde con `TAG_DONE`, le envía el siguiente job pendiente; si no quedan jobs, le envía `TAG_STOP`.
5. Cuando todos los workers han recibido `TAG_STOP`, imprime el resumen final y termina:

```
[MPI master] Procesados=N Errores=E Tiempo_total=X.XXXXXX s
```

Este esquema implementa **balance dinámico de carga**: un nodo rápido recibe más trabajos que uno lento, evitando que el tiempo total lo dicte la máquina más lenta de la red.

### 3.3.2 Procesos worker (rank 1..N)

Cada worker ejecuta el siguiente ciclo hasta recibir la señal de parada:

1. Espera un mensaje del master (`TAG_JOB` o `TAG_STOP`).
2. Si recibe `TAG_STOP`: imprime `[rank X][host Y] STOP` y termina.
3. Si recibe `TAG_JOB`: recibe la longitud del job y luego el string TSV completo, lo parsea con `parse_job_line()`, ejecuta la transformación llamando directamente a `imgTrans.h`, y devuelve el código de resultado al master con `TAG_DONE`.

La salida en stdout por cada job completado tiene el siguiente formato:

```
[rank X][host Y] INICIO input=RUTA output=NOMBRE effect=EFECTO value=N
[rank X][host Y] FIN output=NOMBRE effect=EFECTO value=N tiempo=X.XXXXXX s
```

### 3.3.3 Uso combinado de MPI y OpenMP

El sistema aprovecha dos niveles de paralelismo de forma simultánea:

- **Entre máquinas (MPI):** el master distribuye jobs a los workers en distintos nodos de la red.
- **Dentro de cada máquina (OpenMP):** cada worker llama a `omp_set_num_threads()` con el valor de `--threads` recibido por argumento, y las funciones de `imgTrans.h` paralelizan el procesamiento píxel a píxel.

### 3.3.4 Secuencia de terminación

1. El master agota la lista de jobs.
2. A cada worker que responde, el master envía `TAG_STOP`.
3. El worker imprime `[rank N][host X] STOP` y sale de su bucle.
4. Todos los procesos llegan a `MPI_Finalize()`.
5. `mpiexec` termina con código 0.

---

## 3.4 Configuración distribuida

### 3.4.1 Archivo `jobs.tsv`

El archivo `jobs.tsv` es generado en tiempo de ejecución por `MainWindow.build_jobs_file()` antes de lanzar `mpiexec`. Contiene una línea por transformación a realizar, con nueve columnas separadas por tabulador y sin cabecera. Las líneas que comienzan con `#` se ignoran.

| Columna | Tipo | Descripción |
|---|---|---|
| `input` | ruta | Ruta absoluta del BMP de entrada |
| `output_dir` | ruta | Carpeta de destino del archivo procesado |
| `output_name` | string | Nombre de salida sin extensión ni ruta |
| `effect` | string | `inv` para inversión, `des` para desenfoque |
| `value` | entero | Para `inv`: 2=espejo horiz., 3=doble, 4=vertical. Para `des`: tamaño del kernel |
| `r` | 0/1 | Canal rojo activo |
| `g` | 0/1 | Canal verde activo |
| `b` | 0/1 | Canal azul activo |
| `gray` | 0/1 | Convertir a escala de grises |

Ejemplo de una línea real generada por la GUI:

```
/home/mpiu/PixFarm/Resultados/D1.bmp	/home/mpiu/PixFarm/Resultados	D1_RGB_INV_HOR	inv	2	1	1	1	0
```

### 3.4.2 Archivo `machinefile`

El `machinefile` define los nodos que participan en la ejecución distribuida. No forma parte del repositorio — es un archivo de configuración del entorno físico que debe existir en `~/machinefile` en la máquina que lanza la GUI.

Formato utilizado en el proyecto:

```
pcb 16
pca 12
pcc 16
```

Donde el número indica cuántos procesos MPI puede alojar cada nodo. Con esta configuración se lanzan 44 procesos en total: 1 master + 43 workers distribuidos entre los tres nodos. La GUI lee este archivo con `count_slots_from_machinefile()` para determinar el valor de `-n` al construir el comando `mpiexec`.

El comando completo que lanza la GUI es:

```bash
mpiexec \
  --bind-to none \
  --mca btl_tcp_if_include 192.168.133.0/24 \
  --mca oob_tcp_if_include 192.168.133.0/24 \
  --tag-output \
  -n 44 \
  --hostfile /home/mpiu/machinefile \
  /ruta/al/proyecto/func/para_image_mpi \
  --jobs /ruta/al/proyecto/jobs.tsv \
  --threads 47
```

Las opciones `--mca btl_tcp_if_include` y `--mca oob_tcp_if_include` fuerzan que todo el tráfico MPI use exclusivamente la interfaz de red interna `192.168.133.0/24`, evitando que Open MPI intente comunicarse por otras interfaces como loopback o WiFi.

---

## 3.5 `check_file.sh` — Verificación de la granja

Script de diagnóstico independiente que verifica que la granja esté operativa antes de lanzar el procesamiento. Debe ejecutarse después de compilar y distribuir el binario a los nodos, y antes de correr la aplicación por primera vez.

Realiza dos verificaciones:

**1. Verificación del binario en cada nodo:** Accede por SSH a cada nodo (`pca`, `pcb`, `pcc`) y comprueba que el binario `para_image_mpi` existe y tiene todas sus dependencias dinámicas resueltas. La salida esperada en caso de éxito es:

```
=== pca ===
/mirror/PixFarm/func/para_image_mpi: ELF 64-bit LSB executable, x86-64, ...
OK
=== pcb ===
...
OK
=== pcc ===
...
OK
```

Si alguna librería dinámica falta (por ejemplo `libmpi.so`), aparece el nombre de la dependencia no resuelta en lugar de `OK`.

**2. Prueba de conectividad MPI:** Lanza `mpiexec` con `hostname` como programa en los tres nodos. Si la red y las claves SSH están correctamente configuradas, imprime:

```
[0,0]<stdout>:pca
[0,1]<stdout>:pcb
[0,2]<stdout>:pcc
```

---

## 3.6 Configuración de la red y los nodos

Esta sección describe los pasos necesarios para preparar la infraestructura de red antes de usar el sistema por primera vez. Se asume que los tres nodos (`pcb`, `pca`, `pcc`) están conectados físicamente mediante un switch en la red `192.168.133.0/24` y tienen CachyOS instalado.

### 3.6.1 Definición de hostnames en `/etc/hosts`

Editar `/etc/hosts` en **todos los nodos** para que se reconozcan entre sí por nombre:

```
127.0.0.1       localhost
192.168.133.100 pcb
192.168.133.101 pca
192.168.133.102 pcc
```

> [!IMPORTANT]
> Verificar que el hostname del nodo **no** apunte a `127.0.1.1`, de lo contrario los otros nodos intentarán conectarse a localhost en lugar de la IP real.

### 3.6.2 Instalación de NFS

NFS permite compartir la carpeta `/mirror` del nodo master (`pcb`) con los demás nodos, de modo que todos accedan al mismo binario y archivos del proyecto.

**En `pcb` (master):**

```bash
sudo pacman -S nfs-utils
sudo mkdir /mirror
echo "/mirror *(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo systemctl enable --now nfs-server
sudo exportfs -a
```

**En `pca` y `pcc` (workers):**

```bash
sudo pacman -S nfs-utils
sudo mkdir /mirror
```

### 3.6.3 Montaje de `/mirror` en los nodos worker

**Montaje manual (para probar):**

```bash
# En pca:
sudo mount pcb:/mirror /mirror

# En pcc:
sudo mount pcb:/mirror /mirror
```

**Montaje automático al arrancar** — agregar esta línea a `/etc/fstab` en `pca` y `pcc`:

```
pcb:/mirror    /mirror    nfs    defaults    0    0
```

Y aplicar sin reiniciar:

```bash
sudo mount -a
```

### 3.6.4 Creación del usuario `mpiu`

Crear el usuario `mpiu` con el mismo UID en **todos los nodos** y asignarle `/mirror` como home:

```bash
# En todos los nodos:
sudo useradd -m -d /mirror/mpiu -u 1500 mpiu
```

Establecer la contraseña únicamente en `pcb` — al estar el home en `/mirror`, los demás nodos la reconocen automáticamente vía NFS:

```bash
# Solo en pcb:
sudo passwd mpiu
sudo chown mpiu /mirror
```

### 3.6.5 Configuración de SSH sin contraseña

Esto permite que `mpiexec` se conecte entre nodos sin intervención del usuario.

**Iniciar sesión como `mpiu` en `pcb` y generar par de claves RSA:**

```bash
su - mpiu
ssh-keygen -t rsa
# Aceptar ubicación por defecto (~/.ssh/id_rsa)
```

**Agregar la clave a `authorized_keys`:**

```bash
cd ~/.ssh
cat id_rsa.pub >> authorized_keys
```

Como el home de `mpiu` está en `/mirror/mpiu` y es compartido por NFS, este paso aplica automáticamente a todos los nodos.

**Verificar que funciona sin contraseña:**

```bash
ssh pca hostname   # debe responder: pca
ssh pcc hostname   # debe responder: pcc
```

### 3.6.6 Instalación de dependencias de compilación

**En `pcb` (es suficiente compilar en el master ya que `/mirror` es compartido):**

```bash
sudo pacman -S gcc openmp openmpi python python-pyqt6
```

**Verificar disponibilidad en todos los nodos:**

```bash
which mpiexec   # debe responder: /usr/bin/mpiexec
which mpicc     # debe responder: /usr/bin/mpicc
```

### 3.6.7 Configuración del `machinefile`

Crear el archivo `~/machinefile` en el home de `mpiu` en `pcb`:

```
pcb 16
pca 12
pcc 16
```

Con esta configuración el sistema lanza 44 procesos en total: 1 master + 43 workers distribuidos entre los tres nodos.

### 3.6.8 Prueba de conectividad

Verificar que la granja funciona correctamente antes de usar la aplicación:

```bash
cd /mirror/PixFarm
mpiexec -n 44 --hostfile ~/machinefile hostname
```

Si la configuración es correcta, se imprimirán 44 líneas con los hostnames distribuidos entre `pcb`, `pca` y `pcc`. Para una verificación más completa, ejecutar `check_file.sh` (ver sección 3.5).

---

# 4. Arquitectura general del sistema

El sistema se organiza en tres capas que interactúan de forma secuencial durante la ejecución:

```
GUI (Python/Qt)
     │
     ├─── genera ──────► jobs.tsv
     │
     └─── lanza ───────► mpiexec
                              │
                    ┌─────────┴──────────┐
                    ▼                    ▼
             Master (rank 0)      Workers (rank 1..43)
               pcb — coordina      pcb / pca / pcc
                    │               OpenMP por nodo
                    └── distribuye jobs dinámicamente
                              │
                              ▼
                    Archivos BMP de salida
```

## 4.1 Interfaz gráfica (GUI)

Responsable de toda la interacción con el usuario y de preparar el trabajo para el sistema distribuido:

- Carga y selección de imágenes
- Configuración de reglas de transformación
- Generación de `jobs.tsv` con todas las transformaciones a realizar
- Construcción y lanzamiento del comando `mpiexec`
- Monitoreo del progreso en tiempo real mediante `DialogProgreso`
- Visualización del tiempo total de ejecución al finalizar

## 4.2 Motor de procesamiento distribuido (MPI)

Responsable de coordinar y ejecutar el trabajo entre los nodos de la red:

- **Master (`pcb`, rank 0):** lee `jobs.tsv`, distribuye jobs dinámicamente a los workers y recolecta resultados.
- **Workers (`pcb`/`pca`/`pcc`, ranks 1..43):** reciben jobs vía `MPI_Send`/`MPI_Recv`, ejecutan la transformación llamando a `imgTrans.h` con paralelismo OpenMP, y devuelven el código de resultado al master.
- El balance dinámico de carga garantiza que ningún nodo quede inactivo mientras haya trabajo pendiente.

## 4.3 Módulo de archivos y transformaciones

Administra la lectura, procesamiento y escritura de cada imagen:

- Lectura y escritura directa de archivos BMP.
- Transformaciones implementadas en `imgTrans.h`: espejo horizontal, espejo vertical, espejo doble y desenfoque.
- Renombrado automático con el patrón `{base}_{color_key}_{effect_key}_{value_key}.bmp`.
- Escritura en carpeta temporal `./Resultados/` y movido a la carpeta de destino configurada por el usuario.

---

# 5. Relación entre interfaz gráfica y procesos internos

### Ventana principal (MainWindow)

| Elemento gráfico | Widget | Acción del usuario | Proceso interno ejecutado |
|---|---|---|---|
| Botón "Cargar imágenes" | `btnCargarImagenes` | Click | Abre `QFileDialog` filtrando `.bmp`; agrega rutas a `loaded_images` y crea ítems con miniaturas en `listImagenes` |
| Lista de imágenes | `listImagenes` | Arrastrar archivos | `eventFilter()` intercepta drag & drop; llama `agregar_imagenes_desde_paths()` |
| Botón "Eliminar imagen" | `btnEliminarImagen` | Click | Elimina ítems seleccionados de `listImagenes`, `loaded_images` y `selected_images` |
| Botón "Limpiar lista" | `btnLimpiarLista` | Click | Vacía `listImagenes`, `loaded_images` y `selected_images` |
| Contador de imágenes | `lblCantidadImagenes` | — | Actualizado automáticamente por `_actualizar_estado_imagenes()` tras cualquier cambio en la lista |
| Campo ruta de guardado | `txtRutaGuardado` | Click | Abre `QFileDialog.getExistingDirectory()`; actualiza el campo con la nueva ruta |
| Spinner de hilos | `txtNumberThreads` | Cambiar valor | Controla el parámetro `--threads N` que se pasa a `para_image_mpi` al ejecutar |
| Botón "Seleccionar color" | `btnSeleccionColor` | Click | Abre `DialogColores`; al confirmar actualiza `current_color_selection` y `lblPreviewNombre` |
| ComboBox efecto | `cmbEfecto` | Cambiar selección | Alterna entre vista de `cmbGiro` y `spinKernel`; actualiza `lblPreviewNombre` |
| ComboBox giro | `cmbGiro` | Cambiar selección | Actualiza `lblPreviewNombre` en tiempo real |
| SpinBox kernel | `spinKernel` | Cambiar valor | Actualiza `lblPreviewNombre` en tiempo real |
| Label preview nombre | `lblPreviewNombre` | — | Actualizado por `_actualizar_preview_nombre()`; muestra el nombre de salida que tendría la primera imagen con la regla actual |
| Botón "Agregar regla" | `btnAgregarRegla` | Click | Crea un objeto `Rule` con los valores del editor y lo agrega a `self.rules` y `rulesTable` |
| Botón "Editar regla" | `btnEditarRegla` | Click | Reemplaza la regla en la fila seleccionada de `rulesTable` con los valores actuales del editor |
| Botón "Eliminar regla" | `btnEliminarRegla` | Click | Elimina las filas seleccionadas de `self.rules` y `rulesTable` |
| Tabla de reglas | `rulesTable` | Click en fila | `_cargar_regla_seleccionada_en_editor()` carga los valores de esa regla de vuelta al editor |
| Botón "Seleccionar imágenes..." | `btnSeleccionarImagenesDestino` | Click | Abre `DialogSeleccionImagenes`; al confirmar actualiza `selected_images` |
| Botón "Ejecutar" | `btnEjecutarPrograma` | Click | Valida reglas e imágenes → verifica `machinefile` → genera `jobs.tsv` → construye comando `mpiexec` → abre `DialogProgreso` → lanza `QProcess` |
| Campo tiempo de ejecución | `txtTiempoEjecucion` | — | Actualizado por `mpi_finalizado()` con el tiempo total al terminar `mpiexec` |

### Diálogo de progreso (DialogProgreso)

| Elemento gráfico | Widget | Acción del usuario | Proceso interno ejecutado |
|---|---|---|---|
| Barra de progreso | `progressBar` | — | Actualizada por `QTimer` cada segundo y cada vez que llega una línea `FIN` en stdout; valor = `(completadas/total)*100` |
| Label porcentaje | `lblPorcentaje` | — | Texto sincronizado con la barra: "42%" |
| Label estado | `lblEstado` | — | Texto: "Procesadas X de Y transformaciones" |
| Label tiempo | `lblTiempo` | — | "Tiempo transcurrido: Xm Ys \| Tiempo estimado restante: Ym Zs" |
| Label último evento | `lblUltimoEvento` | — | Última línea significativa de stdout de `mpiexec`, truncada a 180 caracteres |
| Botón "Cancelar" | `btnCancelar` | Click | Llama `cancelar_mpi()`: activa `cancel_requested=True`, detiene el `QTimer` y envía `SIGKILL` al proceso `mpiexec` |

### Diálogo de colores (DialogColores)

| Elemento gráfico | Widget | Acción del usuario | Proceso interno ejecutado |
|---|---|---|---|
| Checkbox Rojo | `chkRojo` | Toggle | Activa/desactiva canal R; cambia estilo visual al confirmar |
| Checkbox Verde | `chkVerde` | Toggle | Activa/desactiva canal G |
| Checkbox Azul | `chkAzul` | Toggle | Activa/desactiva canal B |
| Checkbox Grises | `chkGris` | Toggle | Activa conversión a escala de grises; cambia visualmente los demás checkboxes a gris |
| Botón "Aplicar" | `btnAplicarColor` | Click | Valida que al menos un canal RGB esté activo; si no, muestra advertencia; si sí, llama `accept()` |
| Botón "Cancelar" | `btnCancelarColor` | Click | Llama `reject()`; descarta cambios |

### Diálogo de selección de imágenes (DialogSeleccionImagenes)

| Elemento gráfico | Widget | Acción del usuario | Proceso interno ejecutado |
|---|---|---|---|
| Lista con checkboxes | `listSeleccionImagenes` | Toggle checkbox por ítem | Cambia el estado `Checked`/`Unchecked` del ítem |
| Botón "Aplicar" | `btnAceptarSeleccion` | Click | Llama `accept()`; la ventana principal lee `get_selected_images()` filtrando ítems marcados |
| Botón "Cancelar" | `btnCancelarSeleccion` | Click | Llama `reject()`; `selected_images` no cambia |

---

# 6. Flujo de operación del usuario

## 6.1 Instrucciones realizadas en `build_ui.sh`

El script `build_ui.sh` automatiza la compilación completa del proyecto. Debe ejecutarse una vez antes de usar la aplicación, o cada vez que se modifiquen los archivos `.ui` o el código C.

**Dependencias requeridas:**

| Dependencia | Para qué |
|---|---|
| `pyuic6` | Convertir archivos `.ui` de Qt Designer a `.py` |
| `gcc` | Compilar el procesador local con OpenMP |
| `mpicc` | Compilar el procesador distribuido MPI+OpenMP |
| `libgomp` | Librería OpenMP (normalmente incluida con GCC) |
| `openmpi` / `libopenmpi-dev` | Librería MPI para compilación y ejecución |
| `Python 3` + `PyQt6` | Interfaz gráfica |
| `mpiexec` | Lanzar procesos MPI en tiempo de ejecución (incluido en Open MPI) |

**Pasos que realiza el script:**

1. Convierte `PixFarm.ui` → `ui/ui_pixfarm.py` (ventana principal)
2. Convierte `dialog_colores.ui` → `ui/ui_dialog_colores.py` (selector de colores)
3. Convierte `dialog_seleccion_imagenes.ui` → `ui/ui_dialog_seleccion_imagenes.py` (selector de imágenes)
4. Convierte `dialog_progreso.ui` → `ui/ui_dialog_progreso.py` (diálogo de progreso)
5. Compila `para_image.c` con `gcc + OpenMP` → binario `func/para_image`
6. Compila `para_image_mpi.c` con `mpicc + OpenMP` → binario `func/para_image_mpi`
7. Imprime mensaje de confirmación en terminal
8. Lanza la aplicación con `python main.py`

## 6.2 Verificación de la granja antes de ejecutar

Antes de lanzar el procesamiento distribuido por primera vez, ejecutar `check_file.sh` para confirmar que todos los nodos tienen el binario correctamente instalado y que la conectividad MPI funciona:

```bash
./check_file.sh
```

Si todos los nodos responden correctamente, la salida mostrará `OK` por cada nodo y los tres hostnames en la prueba de conectividad MPI. Ver sección 3.5 para más detalle.

## 6.3 Pasos realizados por el usuario

1. Ejecutar `./build_ui.sh` para compilar y lanzar la aplicación.
2. Cargar imágenes BMP desde botón o arrastrándolas a la lista (hasta 600 archivos).
3. Seleccionar qué imágenes serán procesadas desde "Seleccionar imágenes...".
4. Configurar las reglas de transformación:
   - 4.1 Seleccionar efecto (inversión o desenfoque) y su valor (dirección o kernel).
   - 4.2 Configurar canales de color y escala de grises desde "Seleccionar color".
   - 4.3 Agregar la regla a la tabla con "Agregar regla". Repetir para cada transformación deseada.
5. Configurar el número de hilos OpenMP por nodo.
6. Seleccionar la carpeta de destino para los archivos de salida.
7. Ejecutar el procesamiento con "Ejecutar" — se abre el diálogo de progreso automáticamente.
8. Monitorear el avance, tiempo transcurrido y ETA en el diálogo de progreso.
9. Al finalizar, consultar el tiempo total de ejecución en la ventana principal.
10. Consultar los archivos generados en la carpeta de destino configurada.

---

# 7. Métricas de rendimiento

## 7.1 Metodología

El rendimiento del sistema distribuido se mide en términos de píxeles procesados por segundo, considerando las operaciones de lectura y escritura realizadas sobre cada imagen durante la ejecución.

El cálculo se basa en tres valores:

- **Píxeles por imagen:** ancho × alto de cada imagen del banco de datos.
- **Total de jobs:** cada job implica leer una imagen del disco y escribir una imagen de salida — sin reutilización en memoria entre jobs.
- **Tiempo total:** tiempo reportado por `mpiexec` al finalizar el procesamiento completo.

La fórmula aplicada es:

```
throughput = píxeles_totales ÷ tiempo_total_segundos
```

Para la prueba realizada:

- 120 imágenes únicas de entrada
- 4 transformaciones por imagen (1 desenfoque + 3 inversiones) → 480 jobs totales
- Píxeles únicos de entrada: 1,337,364,818 píxeles (120 imágenes)
- Píxeles totales procesados: 5,349,458,880 píxeles (480 jobs × ~11.1M píxeles/imagen)
- Tiempo total de ejecución: 128.7242 s

## 7.2 Resultado

| Métrica | Valor |
|---|---|
| Imágenes únicas de entrada | 120 |
| Píxeles totales de entrada | 1.34 × 10⁹ píxeles |
| Total de jobs ejecutados | 480 |
| Píxeles totales procesados | 5.35 × 10⁹ píxeles |
| Tiempo total de ejecución | 128.7242 s |
| **Throughput del sistema** | **4.16 × 10⁷ píxeles/segundo** |

---

# 8. Comparativa de costo: granja propia vs AWS

## 8.1 Metodología

Para realizar una comparación justa entre el sistema distribuido propio y un servicio en la nube, se toma como referencia el rendimiento de los procesadores y se extrapola a dos escenarios de hardware: la granja física del equipo y una instancia AWS equivalente.

El escenario de operación considerado es el definido por la práctica: **8 horas diarias de lunes a viernes**, lo que equivale a:

```
52 semanas × 5 días × 8 horas = 2,080 horas de operación por año
```

Para las instancias en AWS se seleccionaron 3 instancias `m8g.2xlarge` (familia m8g), que ofrecen 8 vCPUs y 32 GB de RAM cada una, simulando las 3 máquinas de la granja.

## 8.2 Costo de operación de la granja propia

**Consumo eléctrico:**

| Nodo | TDP aproximado | Horas/año | Costo kWh (MXN) | Costo anual |
|---|---|---|---|---|
| `pcb` (Rodrigo) | 15 W | 2,080 | $1.125 | $2,340 |
| `pca` (Abigail) | 15 W | 2,080 | $1.125 | $2,340 |
| `pcc` (Álvaro) | 15 W | 2,080 | $1.125 | $2,340 |
| **Total electricidad** | | | | **$7,020** |

> [!IMPORTANT]
> Se utilizaron las tarifas de electricidad considerando un servicio doméstico con Tarifa 1 para el mes de junio de 2026.

**Amortización del hardware:**

| Nodo | Costo del equipo | Vida útil estimada | Costo anual amortizado |
|---|---|---|---|
| `pcb` | $7,399 MXN | 3 años | $2,466 |
| `pca` | $7,399 MXN | 3 años | $2,466 |
| `pcc` | $7,399 MXN | 3 años | $2,466 |
| **Total amortización** | $22,197 MXN | | **$7,399** |

> [!IMPORTANT]
> El costo anual amortizado considera el momento en que los equipos dejen de funcionar y deban ser reemplazados.

**Costo total anual de la granja: $14,419 MXN/año** ($7,020 electricidad + $7,399 amortización)

## 8.3 Costo de operación en AWS

| Parámetro | Valor |
|---|---|
| Tipo de instancia | `m8g.2xlarge` |
| Número de instancias | 3 |
| vCPUs por instancia | 8 |
| RAM por instancia | 32 GB |
| Precio por hora (on-demand) | $2.46 MXN |
| Horas de operación por año | 2,080 |
| **Costo anual estimado (3 instancias)** | **$62,052.60 MXN/año** |

## 8.4 Conclusión comparativa

| Concepto | Costo anual estimado |
|---|---|
| Granja propia (electricidad + amortización) | $14,419 MXN/año |
| Servicio equivalente en AWS (3× m8g.2xlarge) | $62,052.60 MXN/año |
| **Diferencia** | **AWS es aproximadamente 4.3× más costoso** |

La granja propia representa un costo significativamente menor al de AWS, siendo aproximadamente 4.3 veces más económica en operación anual. Si bien AWS ofrece ventajas en escalabilidad y mantenimiento, para cargas de trabajo predecibles y constantes como el procesamiento de imágenes en lote, una granja local resulta más rentable a mediano plazo, especialmente considerando que el hardware ya fue adquirido.

---

# 9. Conclusiones

## Conclusión general

Se desarrolló exitosamente una aplicación distribuida y multiplataforma capaz de procesar imágenes BMP mediante una interfaz gráfica intuitiva conectada a una granja de tres equipos en red. La integración entre la GUI en Python/Qt, el coordinador MPI y las rutinas de transformación en C con OpenMP permitió construir un sistema funcional que distribuye dinámicamente la carga de trabajo entre los nodos disponibles, a pesar de contar con la limitación de velocidad de transferencia impuesta por el switch de red del laboratorio.

## Conclusiones específicas

- El esquema master-worker con balance dinámico de carga garantiza que ningún nodo quede inactivo mientras existan trabajos pendientes, maximizando el aprovechamiento de los recursos de la granja.
- La combinación de MPI entre máquinas y OpenMP dentro de cada nodo permite explotar dos niveles de paralelismo de forma simultánea, escalando tanto en número de equipos como en núcleos por equipo.
- Qt Designer facilitó el desarrollo de una interfaz multiplataforma que abstrae toda la complejidad del sistema distribuido, ofreciendo al usuario una experiencia simple independientemente de la infraestructura subyacente.
- La separación entre la interfaz gráfica, el coordinador MPI y las rutinas de transformación en `imgTrans.h` permite extender o sustituir cualquiera de las tres capas sin afectar a las demás.
- El diálogo de progreso con ETA en tiempo real mejora significativamente la experiencia del usuario al procesar grandes volúmenes de imágenes, eliminando la incertidumbre sobre el tiempo restante de procesamiento.
- El switch de Cisco del laboratorio de redes limitó la velocidad de transferencia de archivos, generando que el proceso se retrasara al esperar los resultados de los workers remotos.

---

# 10. Video de la aplicación en funcionamiento

El siguiente video demuestra el funcionamiento completo del sistema distribuido: carga de imágenes, configuración de reglas de transformación, ejecución del procesamiento en los tres nodos de la red y monitoreo del progreso en tiempo real.

**Nodo master (pcb):**

[Ver video — PCB master](https://drive.google.com/file/d/1prKjyE6mwnny-At2VXv_ZJrQwi401H01/view?usp=drive_link)

**Nodos worker grabados en paralelo durante la ejecución:**

[Ver video — PCC](https://drive.google.com/file/d/1zxQvClotYAvuIUVZM3DP0zT--fHzCW3P/view?usp=drive_link)

[Ver video — PCA](https://drive.google.com/file/d/1xMJOyA-VTCdyNPBdf3zxG7ry5cpTs1YH/view?usp=drive_link)
