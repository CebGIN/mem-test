# Plan de trabajo · Laboratorio de concurrencia y memoria

## 1. Equipo y responsabilidades

| Rol | Persona | Frente |
|---|---|---|
| Lead / integración | Compañero A | Contratos, `process/`, `app/`, `worker/`, CMake, revisión, documentos |
| Métricas y límites | Compañero B | `metrics/`, `limits/`, pruebas de `/proc` y `rlimit` |
| Runtime y workloads | Compañero C | `runtime/`, `workload/` |
| UI y persistencia | Compañero D | `ui/`, `core/ResultStore`, `core/CsvExporter` |

Reglas:

- El **Lead** es el único que cambia contratos de `domain/` y las interfaces de `app/`, `process/`, `metrics/`, `runtime/` y `workload/`. Se anuncian en el chat y se commitean **primero en `main`**. Hoy el diseño está congelado: no hay cambios de contrato sin justificación.
- Cada tarea tiene dueño y un revisor distinto del dueño. Nadie mergea su propio PR.
- A revisa B; B revisa C; C revisa A. El Lead revisa `process/`, `app/` y los contratos.

## 2. Paquetes de trabajo

### WP0 · Contratos y esqueleto

**Objetivo:** que los otros tres puedan empezar sin esperar al núcleo.

Entregables:

- `src/domain/Types.hpp` con los enums y structs de `Arquitectura.md` §4, y `src/domain/Validation.hpp`.
- Interfaces: `app/IExperimentController.hpp`, `process/IProcessSupervisor.hpp`, `metrics/IMetricsSource.hpp`, `runtime/IWorkerPool.hpp`, `workload/IWorkload.hpp`.
- `src/app/FakeExperimentController.hpp/.cpp` (§4 de este plan).
- `CMakeLists.txt` con `memtest_core`, `mem-test`, `mem-test-worker`, `memtest_tests` y `enable_testing()`.
- `tests/TestHarness.hpp` con `CHECK`/`CHECK_EQ`.
- `tools/generate_diagram.py`, `tools/check_diagram.py` y las 6 páginas de `docs/diagrama.drawio`.

Criterio de salida:

- `cmake -S . -B build && cmake --build build` compila los cuatro targets.
- `ctest --test-dir build` corre al menos un test trivial y `python3 tools/check_diagram.py` pasa.
- `./build/mem-test` abre la TUI con el fake y muestra las tres zonas.

### WP1 · Métricas y límites

**Consume:** `MetricsSnapshot`, `SystemInfo`, `LimitReport`, `ExperimentConfig`.
**Entrega:** `ProcMetricsSource`, `ResourceLimiter`.

| Pasos | Tarea | Archivos |
|---|---|---|
| 1 | Leer contratos; armar fixtures de `/proc` | `tests/fixtures/proc-*` |
| 2 | Parseo de `status` desde cero (`ProcFs` ya cubre `stat`, `meminfo`, `loadavg`) | `src/metrics/ProcMetricsSource.*` |
| 3 | `RLIMIT_AS`, `RLIMIT_DATA`, `RLIMIT_CPU` | `src/limits/ResourceLimiter.*` |
| 4 | Integración con el supervisor (apoyo al Lead) | — |

Reglas de parseo y `setrlimit`: ver `Arquitectura.md` §8.1 y §9.1–9.2 (último `)` del `comm`, `from_chars` con rango, ticks con `sysconf(_SC_CLK_TCK)`, `soft = hard` en memoria, `soft = N`/`hard = N+1` en CPU, `NotApplied` sin abortar).

Criterios de aceptación:

- Un hijo que asigna y toca 64 MiB muestra `VmRSS` y fallos de página crecientes.
- Con `RLIMIT_AS` por debajo de la reserva, `mmap` falla y el worker reporta `memory_limit`.
- Con `RLIMIT_CPU=1`, una carga CPU-bound termina en `cpu_limit` (o el hard la mata y el padre lo clasifica).

### WP2 · Runtime y workloads

**Consume:** `IWorkerPool`, `CancellationToken`, `IWorkload`, `ExperimentConfig`.
**Entrega:** `NativeThreadPool`, `TaskPool`, los cuatro workloads.

| Pasos | Tarea | Archivos |
|---|---|---|
| 1 | `CancellationToken` y utilidades de rango | `src/runtime/CancellationToken.hpp` |
| 2 | `NativeThreadPool` (1:1) | `src/runtime/NativeThreadPool.*` |
| 2–3 | `TaskPool`: N tareas sobre `min(N, max(1, núcleos))` hilos nativos, cola FIFO | `src/runtime/TaskPool.*` |
| 3 | `ConcurrencyWorkload` y `CpuLimitWorkload` | `src/workload/*` |
| 4 | `MemoryRegion` y `MemoryPressureWorkload` | `src/workload/*` |
| 5 | `SharedCounterWorkload` | `src/workload/*` |

Reglas: ver `Arquitectura.md` §11 y §12 (cancelación cada 256 unidades o 64 páginas, `SyncMode::None` con load/store relajados, `mmap` anónimo privado, `ENOMEM` → `MemoryLimitHit`). Además:

- `parallel_for` captura excepciones y las propaga al llamador después de unir los hilos.
- `TaskPool` es un pool fijo de hilos nativos con cola FIFO; la distinción "tarea vs hilo del SO" se muestra con `worker_count()`.

Criterios de aceptación:

- `test_workload_sync`: 4 hilos × 200 000 incrementos; `None` observa menos que el esperado, `Mutex` y `Atomic` exactamente el esperado.
- `test_worker_pool`: 1000 tareas ejecutadas sin pérdidas ni duplicados.
- Cancelar una carga de 10 s termina en menos de 1 s.

### WP3 · UI y persistencia

**Consume:** `IExperimentController`, `FakeExperimentController`, `ExperimentResult`, `LiveState`.
**Entrega:** escenas, paneles, formulario, tabla, gráfica, CSV.

| Pasos | Tarea | Archivos |
|---|---|---|
| 1 | Árbol de nodos y mock | `src/ui/MainScene.*` |
| 2 | Layout de 3 zonas con `SplitContainer` de v1.3.0 | `src/ui/MainScene.*` |
| 3 | Formulario adaptativo y validación | `src/ui/ExperimentForm.*` |
| 4 | Panel de métricas + `Graph` | `src/ui/MetricsPanel.*` |
| 5 | Historial, comparación y botón "Repetir" | `src/ui/HistoryPanel.*`, `CompareView.*` |
| 6 | `ResultStore` y `CsvExporter` | `src/core/*` |
| 7 | Integración con el controlador real | `src/ui/*` |

Reglas de UI: ver `Arquitectura.md` §13 (frontera de capas, `SpinBox`/`CheckBox`/`ListView`, unidades siempre visibles, SWAP "no disponible", `*LimitHit` en ámbar, gráfica sobre `LiveState.recent`). Además:

- La UI solo incluye `app/IExperimentController.hpp` y `domain/Types.hpp`.
- No hay lógica de negocio en los nodos: los formularios solo leen/escriben `ExperimentConfig`.

Criterios de aceptación:

- A 80×24 no se solapan paneles ni se cortan botones; a 120×40 se aprovecha el espacio.
- `export_csv` genera archivos abribles en una planilla.
- La app no se cae si el controlador devuelve un error o un resultado vacío.

### WP4 · Núcleo, supervisor e integración 

| Pasos | Tarea | Archivos |
|---|---|---|
| 2 | Protocolo `clave=valor` | `src/process/WorkerProtocol.*` |
| 3 | `PosixProcessSupervisor` (`spawn`, `READY`, `SIGTERM`, `SIGKILL`) | `src/process/PosixProcessSupervisor.*` |
| 4 | `ExperimentRunner` de una ejecución | `src/app/ExperimentRunner.*` |
| 5 | `ExperimentController` + `LiveState` | `src/app/ExperimentController.*` |
| 6 | `worker/main.cpp` + `ProbeMode` + `--probe` | `src/worker/*` |
| 7–8 | Integración UI y correcciones | — |

`ProbeMode` es responsabilidad del Lead (aunque A lo use para la integración). Protocolo y señales: ver `Arquitectura.md` §7.

Criterios de aceptación:

- `./build/mem-test` lanza `mem-test-worker`, muestra métricas y termina con un resultado.
- Detener responde en <500 ms y deja `Stopped` con serie parcial.
- Un `SIGKILL` no pedido produce `ExternalKill`; no quedan workers huérfanos.
