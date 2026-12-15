# AGENTS.md

## Estado real del repo

- `main` tiene integrados WP0 (contratos/esqueleto), WP1 Linux (métricas/límites), WP2 (runtime/workloads), WP3 (UI, historial, comparación y CSV) y WP4 (worker real, supervisor y controlador). Pasan 12 suites de CTest.
- `CMakeLists.txt` compila `memtest_core` (sin Guayaba), `memtest_ui`, `mem-test`, `mem-test-worker` y `memtest_tests`. La TUI usa `ExperimentController` real; `mem-test-worker --probe` ya funciona.
- La TUI mantiene un monitor del sistema en vivo (CPU, RAM, SWAP, load, fallos y cambios de contexto) y las cargas usan duración real.
- La comparación es una vista A/B aparte (`src/ui/CompareView.*`) dentro de la misma escena: `body` alterna `main_page` y `compare_page`, y la cabecera/estado se comparten. Se entra con el botón Comparar, Enter/doble clic o F9; Esc vuelve. `ComparePanel` ya no existe.
- El soporte Windows quedó estacionado: CMake aborta en `WIN32`. El MVP compila solo en Linux.
- `external/GuayabaTUIEngine` es un submódulo fijado en `v1.3.0-alpha`. No editarlo ni commitear cambios dentro.

## No trackear (regla explícita)

- `tools/`, `docs/Plan-de-trabajo.md` y este `AGENTS.md` deben quedar **untracked**.
- Nunca usar `git add -A` ni `git add .`: arrastra esos paths. Stagear siempre rutas explícitas.
- No reintroducir `docs/Reutilizacion-tasks-lens.md` ni copiar la arquitectura de `tasks-lens`; solo se portaron los helpers de `/proc` a `src/metrics/ProcFs.*`.
- No hacer commit salvo pedido explícito.

## Comandos

```bash
git submodule update --init --recursive   # solo si falta external/GuayabaTUIEngine
cmake -S . -B build
cmake --build build
./build/mem-test
ctest --test-dir build --output-on-failure
```

- El diagrama no se edita a mano: `./tools/verify_diagram.sh` regenera `docs/diagrama.drawio` y lo valida.
- Para exportar previews, usar una ruta dentro del proyecto; el snap de draw.io no puede escribir en `/tmp`:

```bash
mkdir -p build/diagramas
for i in 1 2 3 4 5 6; do
  drawio -x -f png -o build/diagramas/p$i.png -p $i -s 1.5 docs/diagrama.drawio
done
```

## Arquitectura que no es obvia

- `memtest_core` no depende de Guayaba. La UI solo conoce `IExperimentController`; no incluye cabeceras de `process/`, `metrics/`, `limits/` ni `workload/`.
- La carga corre en el proceso hijo `mem-test-worker`. Los `RLIMIT_*` los aplica el worker, no el padre; el padre muestrea `/proc/<pid>`.
- El protocolo worker↔padre es `clave=valor` por `stdin`/`stdout`. Al worker se lo controla con señales; no se le envían comandos por pipe.
- `ProcFs` ya cubre `stat`, `meminfo` y `loadavg`. `status` se escribe desde cero. En `stat`, cortar por el **último** `)` porque `comm` puede contener espacios y paréntesis.
- Documentación y comentarios en español; identificadores de código en inglés.

## Diagrama

- `tools/generate_diagram.py` genera 6 páginas con rutas ortogonales explícitas y estilo UML monocromo (cabeceras oscuras, cuerpo blanco). No cambiar a layout automático ni introducir colores.
- `tools/check_diagram.py` valida ids, orden de secuencia, solapes y cruces de aristas con figuras.
- Las previews versionadas están en `docs/diagramas/`; si cambia el `.drawio`, regenerar las 6.
