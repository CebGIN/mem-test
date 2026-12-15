# Glosario de la interfaz

Términos que aparecen en la TUI de `mem-test`, en el mismo orden en que se
encuentran en pantalla. Las cadenas entre comillas invertidas son literales de
la interfaz; las definiciones explican qué hay detrás.

## 1. Cabecera, estado y barra inferior

| Término | Significado |
|---|---|
| `mem-test` | Nombre de la aplicación. |
| `Estado:` | Estado de la ejecución actual (ver §7). |
| `Sistema:` | Resumen de la máquina completa, no del proceso de carga. |
| `midiendo...` | Todavía no llegó la primera muestra válida de `/proc`. |
| `núcleos` | Cantidad de CPUs lógicas disponibles (`_SC_NPROCESSORS_ONLN`). |
| `CPU` | Porcentaje de CPU total del sistema (0–100 %). En la cabecera y en el monitor es uso global; en la ficha de la carga es tiempo de CPU consumido (ver §5). |
| `RAM` | Memoria física del sistema: usada / total. “Usada” es `MemTotal - MemAvailable` de `/proc/meminfo`. |
| `SWAP` | Memoria de intercambio: usada / total. Si el equipo no tiene swap, aparece `no disponible` o `no disp`. |
| `no disponible` / `no disp` | El sistema no tiene SWAP configurada; no es un error. |
| `Listo.` | Barra de estado en reposo, sin ejecución ni aviso. |
| `F5 inicia · F6 detiene · F7 repite · F8 exporta · F9 compara · Esc sale` | Atajos de teclado de la pantalla principal. |
| `Comparación` | Modo de vista A/B. Muestra qué corrida es A y cuál B. |
| `vs` | “Versus”: separa la corrida A de la B en la barra de estado. |
| `sin segunda ejecución` | Hay una A seleccionada pero todavía no se eligió una B. |
| `Esc vuelve · ↑↓ elige` | Atajos dentro de la vista de comparación. |
| `CSV exportado en exportaciones` | Confirmación de exportación. `CSV` = *comma-separated values*; el directorio por defecto es `exportaciones/`. |

## 2. Formulario de configuración

### Pestañas de experimento

| Término | Significado |
|---|---|
| `Conc.` | **Concurrencia**: reparte un trabajo total entre varios hilos. |
| `CPU` | **Límite de CPU**: carga CPU-bound de un hilo para probar `RLIMIT_CPU` o una cuota de cgroup. |
| `Memoria` | **Presión de memoria**: reserva memoria anónima privada y toca una página por vez. |
| `Comp.` | **Acceso compartido**: varias tareas incrementan un contador; sirve para ver *data races* y actualizaciones perdidas. |

### Campos

| Término | Significado |
|---|---|
| `Worker` | Modo de ejecución de la carga dentro del proceso hijo. `Nativos` = un hilo del sistema operativo por tarea (1:1); `Tareas` = un pool fijo de hilos que consume una cola de tareas. |
| `Nativos` / `Tareas` | Los dos valores anteriores, tal como aparecen en la lista. |
| `Sincronización` | Mecanismo usado por el contador compartido. |
| `Ninguna` | Sin sincronización: hay *data race* real y pueden perderse incrementos. |
| `Mutex` | Exclusión mutua: cada incremento se hace con el cerrojo tomado. |
| `Atómico` | Operación atómica sin cerrojo; no hay actualizaciones perdidas. |
| `Hilos` | Cantidad de hilos o tareas que ejecutan la carga. |
| `Trabajo total` | Unidades de trabajo fijas que se reparten entre los hilos (solo en Concurrencia). La carga termina al agotarlas o al vencer la duración. |
| `Total 100M` | Trabajo total expresado en millones de unidades: `100M` = 100 000 000. |
| `Memoria (MiB)` | Bytes a reservar en la prueba de presión de memoria, en mebibytes. |
| `Forzar SWAP (MADV_PAGEOUT)` | Pide al kernel que mande a swap las páginas ya tocadas. Es *best-effort*: solo funciona si hay swap y el kernel lo permite. |
| `Duración (s)` | Tiempo de pared que corre la carga, en segundos. Es duración real, no una estimación. |
| `Límite de CPU (RLIMIT_CPU)` | Activa el límite de tiempo de CPU del proceso para las pruebas que no son de CPU ni de memoria. |
| `CPU total (s)` | Segundos de CPU permitidos antes de que actúe `RLIMIT_CPU`. |
| `Límite` (en prueba CPU) | Modalidad del límite: `Tiempo total` (`RLIMIT_CPU`) o `Cuota` (cgroup v2). |
| `Tiempo total` | Usa `RLIMIT_CPU`: el proceso recibe `SIGXCPU` al llegar al límite blando y `SIGKILL` al duro. |
| `Cuota` | Usa el controlador de CPU de cgroup v2 (`cpu.max`): un porcentaje de un núcleo. |
| `Cuota (%)` | Porcentaje de un núcleo que puede consumir la carga (1–100 %). |
| `Límite de memoria` | Restricción de memoria que se aplica al worker. |
| `Sin límite` | No se aplica ningún `RLIMIT` de memoria. |
| `AS (virtual)` | `RLIMIT_AS`: limita todo el espacio de direcciones virtuales del proceso. |
| `DATA (datos)` | `RLIMIT_DATA`: limita el segmento de datos (heap/`brk` y, según el kernel, mapeos anónimos privados). |
| `Límite (MiB)` | Valor del límite de memoria elegido, en mebibytes. |
| `Iniciar` | Valida la configuración y lanza una ejecución (F5). |
| `Detener` | Pide detener la ejecución en curso (F6). |
| `Repetir` | Vuelve a lanzar la corrida seleccionada del historial (F7). |
| `Exportar` | Escribe el historial y las series en CSV (F8). |

### Términos que aparecen en la ayuda contextual

| Término | Significado |
|---|---|
| `pool fijo` | Cantidad constante de hilos que toman tareas de una cola; no se crea un hilo por tarea. |
| `1:1` | Un hilo del sistema operativo por cada tarea de la carga. |
| `data race` | Acceso concurrente a un dato donde al menos una operación es escritura y no hay sincronización. El resultado es indefinido. |
| `MemoryLimitHit` | Resultado esperado cuando la reserva de memoria supera el límite configurado. |
| `cgroup v2` | Jerarquía de control de recursos de Linux; acá se usa para la cuota de CPU. |
| `RLIMIT_CPU` | Límite por proceso del tiempo de CPU consumido, en segundos. |

> `Paso (bytes)` e `Incrementos/tarea` existen en el formulario pero quedan
> ocultos: el paso se fija al tamaño real de página y los incrementos se
> reemplazaron por la duración real.

## 3. Panel `Sistema` (monitor en vivo)

| Término | Significado |
|---|---|
| `Sistema` | Título del panel. Mide la máquina completa, aunque no haya una carga corriendo. |
| `RAM` | Métrica seleccionable: memoria física usada por todo el sistema, en MiB. |
| `SWAP` | Métrica seleccionable: swap usada por todo el sistema, en MiB. |
| `Fallos/s` | Métrica seleccionable: suma de fallos de página menores y mayores por segundo en todo el sistema. |
| `RSS carga` | Métrica seleccionable: memoria residente del worker de la carga, en MiB. |
| `(+x MiB)` | Diferencia de RAM usada respecto de la línea base tomada al iniciar la corrida. Solo se muestra si la RAM subió. |
| `L` | *Load average* de 1 minuto (`/proc/loadavg`). No es un porcentaje: se compara con la cantidad de núcleos. |
| `Fall` | Abreviatura de **fallos de página**. En esta línea son tasas por segundo: `Fall menores/mayores`. |
| `men` | Fallos de página **menores** (*minor*): se resuelven sin leer de disco, porque la página ya estaba en memoria o es una página cero. |
| `may` | Fallos de página **mayores** (*major*): requieren una operación de E/S, típicamente leer desde disco o swap. |
| `hilos` | Cantidad de hilos del worker en la última muestra. |
| `VSZ` | *Virtual Size*: tamaño total del espacio de direcciones virtuales del worker (`VmSize`). |
| `RSS` | *Resident Set Size*: memoria física residente del worker (`VmRSS`). |
| `Carga` | La ejecución que corre en el proceso hijo (`mem-test-worker`). |
| `sin ejecución` | No hay una corrida activa; igual se sigue monitoreando el sistema. |

### Las tres apariciones de “Fall”

| Dónde | Qué muestra | Unidad |
|---|---|---|
| Monitor, línea `SWAP … · L … · Fall …/…` | Tasa de fallos menores / mayores de **todo el sistema**. | por segundo |
| Monitor, línea `Carga … · Fallos N men/M may` | Contadores acumulados de fallos del **worker**. | cantidad total |
| Ficha del resultado, `Fallos: N men / M may` | Valor máximo observado de esos contadores durante la corrida. | cantidad total |

## 4. Historial

| Término | Significado |
|---|---|
| `Historial` | Lista de ejecuciones terminadas de esta sesión. |
| `Sin ejecuciones todavía.` | El historial está vacío. |
| `Historial · N ejecuciones` | Cantidad de corridas guardadas. |
| `run-1`, `run-2`, … | Identificador de la corrida. |
| `Conc.` | Concurrencia. |
| `CPU` | Límite de CPU. |
| `Mem.` | Presión de memoria. |
| `Com.` | Acceso compartido (contador). |
| `4h` | Cuatro hilos. |
| `nat` | Worker con hilos nativos. |
| `task` | Worker con tareas de runtime. |
| `sin sync` | Contador compartido sin sincronización. |
| `Mutex` / `Atómico` | Modo de sincronización del contador. |
| `128MiB` | Parámetro distintivo de la corrida de memoria: reserva en MiB. |
| `5.0s` | Duración real de la corrida, en segundos. |
| `OK` | Resultado `Completed`: terminó normalmente. |
| `Det.` | Resultado `Stopped`: la detuvo el usuario. |
| `Mem!` | Resultado `MemoryLimitHit`: chocó con el límite de memoria. |
| `CPU!` | Resultado `CpuLimitHit`: chocó con el límite de CPU. |
| `Kill` | Resultado `ExternalKill`: la mató una señal externa (por ejemplo, el OOM killer). |
| `Error` | Falló el lanzamiento, el protocolo o el worker. |
| `Comparar` | Abre la vista A/B con la corrida seleccionada. |

## 5. Ficha de resultado y vista de comparación

| Término | Significado |
|---|---|
| `A` / `B` | Insignias de las dos corridas comparadas. A es la seleccionada; B es la que se elige a la derecha. |
| `Volver` | Regresa a la pantalla principal (también `Esc`). |
| `Repetir A` | Relanza la configuración de la corrida A. |
| `Comparar con · N` | Selector de la corrida B; `N` es la cantidad de candidatas. |
| `Sin ejecución` / `Sin ejecución seleccionada` | No hay corrida A válida. |
| `Elegí una corrida del historial.` | Instrucción cuando falta la selección A. |
| `Sin segunda ejecución` / `Sin otra ejecución` | Todavía no hay una B para comparar. |
| `Elegí una ejecución de la lista` | Hay candidatas, pero ninguna seleccionada. |
| `Usá ↑↓ o hacé clic en una fila del selector.` | Cómo elegir la corrida B. |
| `Reserva: 128 MiB` | Memoria configurada para la prueba de presión. |
| `Pág. observado/esperado` | Páginas efectivamente tocadas frente a las que se esperaba tocar. |
| `Hilos: 4` | Hilos configurados. |
| `Nativo` / `Tareas` | Modo de worker usado. |
| `Total 100M` | Trabajo total de la corrida, en millones de unidades. |
| `Resultado:` | Resultado final (`Completada`, `Detenida`, etc.). |
| `RSS pico` | Máximo de memoria residente observado. Se toma `max(VmRSS, VmHWM)` para no perder el pico real si el muestreo llega tarde. |
| `(+x MiB)` / `(-x MiB)` | Delta de B respecto de A. Solo aparece al comparar. |
| `Virtual` | `VmSize` máximo: espacio de direcciones virtuales del worker. |
| `SWAP carga` | `VmSwap` del worker: parte de su memoria que fue enviada a swap. No es la swap del sistema. |
| `Fallos: N men / M may` | Fallos de página acumulados del worker en el pico de la corrida. |
| `CPU carga` | Tiempo de CPU consumido por el worker: `user + sys`, en segundos. No es un porcentaje. |
| `Ctxt` | *Context switches* (cambios de contexto) del worker: se muestra como `voluntarios/involuntarios`. |
| voluntario / involuntario | Voluntario: el proceso se bloquea solo (E/S, sleep, esperar un mutex). Involuntario: el planificador lo desaloja. |
| `Sist.: CPU N%` | Pico de uso de CPU de todo el sistema durante la corrida. |
| `ΔRAM` | Incremento de RAM usada del sistema respecto de la línea base: `pico - base` (nunca negativo). |
| `SWAP sist.` | Swap usada en el pico del sistema / swap total de la línea base. |
| `Lím. mem:` | Resumen del límite de memoria aplicado. |
| `Lím. cpu:` | Resumen del límite de CPU aplicado. |
| `Perdidas: N (x%)` | Solo en acceso compartido: incrementos esperados menos observados, y su porcentaje sobre el total esperado. |
| `no aplicado` | El límite se pidió pero el sistema no lo pudo aplicar. |
| `no soportado` | El sistema no ofrece ese límite. |
| `cuota 50%` | Cuota de CPU aplicada: 50 % de un núcleo. |
| `throttled 1.20 s (34)` | Tiempo total en que el cgroup estuvo limitado y cantidad de episodios de *throttling*. |

## 6. Límites del sistema operativo

| Término | Significado |
|---|---|
| `RLIMIT` | Familia de límites por proceso de POSIX/Linux (`getrlimit`/`setrlimit`). |
| `RLIMIT_CPU` | Tiempo de CPU en segundos. La aplicación configura blando = `N` y duro = `N+1`: al blando llega `SIGXCPU`, al duro `SIGKILL`. |
| `RLIMIT_AS` | *Address Space*: tamaño máximo del espacio de direcciones virtuales. |
| `RLIMIT_DATA` | *Data Segment*: tamaño máximo del segmento de datos. |
| blando / duro | *Soft* / *hard limit*. El blando se puede alcanzar y genera una señal; el duro es el techo absoluto. |
| `cgroup v2` | Jerarquía de grupos de control de Linux. Se usa para limitar CPU sin tocar el proceso entero. |
| `cpu.max` | Archivo de cgroup v2 con la cuota y el período de CPU. |
| `throttled` | Tiempo en que el cgroup alcanzó su cuota y fue frenado. |
| `MADV_PAGEOUT` | Bandera de `madvise(2)` que pide reclaim de páginas; se usa para forzar SWAP. |
| `watchdog` | Temporizador de pared del padre: si el worker no termina a tiempo, lo mata. |
| `OOM` / `OOM killer` | *Out Of Memory*: el kernel mata un proceso cuando no puede satisfacer memoria. Se reporta como `Kill` / `Muerte externa`. |

## 7. Estados y resultados

### Estado de la ejecución (`Estado:`)

| Término | Significado |
|---|---|
| `Inactivo` | No hay ninguna corrida. |
| `Validando` | Se está comprobando la configuración. |
| `Iniciando` | Se está lanzando el worker y aplicando límites. |
| `Ejecutando` | La carga corre. |
| `Deteniendo` | Se enviaron señales y se espera que el worker termine. |
| `Recolectando` | Se cierran las últimas muestras y se arma el resultado. |
| `Terminada` | La corrida terminó y el resultado está disponible. No implica éxito. |

### Resultado de la ejecución (`Resultado:`)

| Término | Significado | Color |
|---|---|---|
| `Completada` | Terminó normalmente, sin límite ni error. | verde |
| `Detenida` | La detuvo el usuario con `Detener` o `F6`. | cian |
| `Límite de memoria` | Se alcanzó `RLIMIT_AS`/`RLIMIT_DATA` o falló la reserva. | amarillo |
| `Límite de CPU` | Se alcanzó `RLIMIT_CPU` o la cuota de cgroup. | amarillo |
| `Muerte externa` | La mató una señal ajena a la aplicación (OOM killer, `kill` externo). | rojo |
| `Error` | Falló el lanzamiento, el protocolo o el worker. | rojo |

## 8. Unidades y abreviaturas

| Término | Significado |
|---|---|
| `B` | Byte. |
| `MiB` | Mebibyte: 1024² bytes = 1 048 576 B. |
| `GiB` | Gibibyte: 1024³ bytes = 1 073 741 824 B. |
| `s` | Segundos. |
| `ms` | Milisegundos (aparece en mensajes de validación). |
| `%` | Porcentaje. |
| `k` | Sufijo de tasa: `1.5k` = 1500 por segundo. |
| `M` | Sufijo de trabajo: `100M` = 100 millones de unidades. |
| `h` | Abreviatura de “hilos” en las filas del historial (`4h`). |
| `Δ` | Delta o diferencia respecto de una línea base. |
| `pág.` | Página de memoria (normalmente 4096 B). |
| `RSS` | Resident Set Size: memoria física residente. |
| `VSZ` | Virtual Size: espacio de direcciones virtuales. |
| `HWM` | High Water Mark: pico histórico (`VmHWM`). |
| `Ctxt` | Context switches: cambios de contexto. |
| `CSV` | Comma-Separated Values: formato de exportación. |
| `TUI` | Terminal User Interface: la interfaz de texto. |

## 9. Siglas de un vistazo

| Sigla | Expansión | En una línea |
|---|---|---|
| `AS` | Address Space | `RLIMIT_AS`, límite de memoria virtual. |
| `CPU` | Central Processing Unit | Uso global (%) o tiempo consumido (s), según la línea. |
| `CSV` | Comma-Separated Values | Formato de exportación. |
| `Ctxt` | Context switches | Cambios de contexto voluntarios/involuntarios. |
| `DATA` | Data segment | `RLIMIT_DATA`, límite del segmento de datos. |
| `Fall` | Page faults | Fallos de página; la unidad depende de la línea (ver §3). |
| `GiB` | Gibibyte | 1024³ bytes. |
| `HWM` | High Water Mark | Pico de memoria (`VmHWM`). |
| `L` | Load average | Carga media de 1 minuto. |
| `may` | Major faults | Fallos de página que requieren E/S. |
| `men` | Minor faults | Fallos de página resueltos sin E/S. |
| `MiB` | Mebibyte | 1024² bytes. |
| `RSS` | Resident Set Size | Memoria física residente. |
| `RLIMIT` | Resource limit | Límites por proceso de Linux. |
| `SWAP` | Swap space | Memoria de intercambio en disco. |
| `VSZ` | Virtual Size | Espacio de direcciones virtuales. |

## 10. Teclas

| Tecla | Acción |
|---|---|
| `F5` | Iniciar una ejecución. |
| `F6` | Detener la ejecución en curso. |
| `F7` | Repetir la corrida seleccionada. |
| `F8` | Exportar el historial a CSV. |
| `F9` | Comparar la corrida seleccionada. |
| `Esc` | Volver de la comparación o salir de la aplicación. |
| `Q` | Salir de la aplicación. |
| `↑` / `↓` | Moverse por listas y elegir la corrida B. |
| `Enter` | Abrir la comparación sobre la fila seleccionada. |
| doble clic | Equivale a `Enter` sobre una fila del historial. |

## 11. Términos del proceso y del protocolo

| Término | Significado |
|---|---|
| `worker` | Proceso hijo `mem-test-worker`. Allí se aplican los límites y corre la carga; la TUI nunca ejecuta la carga. |
| `carga` | El *workload* o experimento que ejecuta el worker. |
| `protocolo clave=valor` | Formato de comunicación padre↔worker por `stdin`/`stdout`. Al worker se lo controla con señales. |
| `/proc/<pid>` | Sistema de archivos del kernel del que el padre muestrea al worker (`status`, `stat`). |
| `/proc/meminfo` | Fuente de RAM y SWAP del sistema. |
| `/proc/loadavg` | Fuente del *load average*. |
| `/proc/stat` | Fuente de tiempos de CPU del sistema. |
| `/proc/vmstat` | Fuente de fallos de página globales (`pgfault`, `pgmajfault`). |
| línea base | Muestra del sistema tomada al recibir `READY`, antes de que empiece la carga. Los deltas se calculan contra ella. |
| muestreo | Lectura periódica de métricas mientras la carga corre. |
| `peak` / pico | Valor máximo observado durante la corrida. |

## 12. Mensajes de estado, validación y error

### Barra de estado durante una corrida

| Mensaje | Cuándo aparece |
|---|---|
| `Preparando ejecución` | Se validó la configuración y se está por lanzar el worker. |
| `Ejecutando carga` | El worker ya arrancó y la carga está corriendo. |
| `Deteniendo ejecución` | Se pidió detener y se espera al worker. |
| `Ejecución terminada` | La corrida terminó y se está armando el resultado. |
| `No se pudo iniciar la ejecución` | Falló el lanzamiento del worker. |
| `Límites: memoria … · CPU …` | Resumen que se agrega al terminar: estado de los límites aplicados. |

### Mensajes de la UI

| Mensaje | Significado |
|---|---|
| `Configuración inválida: …` | La validación encontró un problema; el texto siguiente lo describe. |
| `No se pudo iniciar: …` | El controlador rechazó el arranque. |
| `No se pudo exportar: …` / `No se pudo exportar el CSV.` | Falló la escritura del CSV. |
| `CSV exportado en …` | Exportación correcta; se muestra el directorio. |
| `Elegí una ejecución del historial para repetir.` | `F7` o `Repetir` sin fila seleccionada. |
| `Elegí una ejecución del historial para comparar.` | `F9` o `Comparar` sin fila seleccionada. |
| `Error al cargar el historial: …` | No se pudo leer el historial guardado. |
| `Error de UI: …` | Excepción atrapada durante el refresco de la interfaz. |
| `Error al iniciar/detener/repetir/comparar/exportar: …` | Excepción atrapada en la acción correspondiente. |
| `Error desconocido …` | Excepción no reconocida en esa acción. |

### Nombres de campo en los errores de validación

El formulario muestra `campo: mensaje` cuando una regla no se cumple. Los
identificadores internos que pueden verse son:

| Campo | Qué valida |
|---|---|
| `threads` | Cantidad de hilos: al menos 1; 2 o más en acceso compartido; exactamente 1 en límite de CPU; no superar el máximo de la máquina. |
| `duration_ms` | Duración no negativa y dentro del máximo permitido. |
| `work_units` | Al menos una unidad de trabajo cuando el modo es trabajo total. |
| `increments` | Al menos un incremento por tarea en el modo histórico del contador. |
| `wall_timeout_ms` | Watchdog mayor que cero, dentro del máximo y con margen sobre la duración. |
| `memory_bytes` | Reserva de memoria dentro del tope de la máquina. |
| `memory_limit_bytes` | Límite de memoria mayor que cero y dentro del tope. |
| `cpu_seconds` | Límite de CPU entre 1 y 120 segundos. |
| `cpu_quota` | Cuota entre 1 y 100 %. |
| `cpu_limit` | La prueba de CPU requiere exactamente una modalidad de límite. |
| `page_stride` | Paso entre páginas mayor que cero. |

### Detalles del resultado que pueden aparecer en la barra de estado

| Texto | Significado |
|---|---|
| `detenida por el usuario` | La detuvo `Detener`/`F6`. |
| `limite blando de CPU` | Se alcanzó el `RLIMIT_CPU` blando (`SIGXCPU`). |
| `limite duro de CPU alcanzado` | Se alcanzó el `RLIMIT_CPU` duro (`SIGKILL`). |
| `senal externa N` | El worker terminó por la señal `N` (por ejemplo, `SIGKILL` externo). |
| `posible OOM o kill externo` | Terminación anómala compatible con el OOM killer o un `kill` ajeno. |
| `watchdog de pared` | El padre mató al worker por superar el tiempo de pared. |
| `detencion escalada a SIGKILL` | El worker no respondió a la señal de detención y se lo mató. |
| `no se pudo lanzar el worker` | Falló `posix_spawn` o la preparación del proceso hijo. |
| `worker salio con codigo N` | El worker terminó con código distinto de cero. |
| `worker termino sin RESULT` | El worker cerró sin enviar el evento final `RESULT`. |
| `worker error: …` | El worker reportó un error interno por el protocolo. |
