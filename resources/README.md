# Recorrer el job avanzado en JSON

[`ventas.job.json`](ventas.job.json) define el procesamiento. El archivo
[`pruebas.job.json`](pruebas.job.json) agrega la suite sólo a dev/test mediante
`targets.<destino>.resources.jobs.pruebas`. `databricks.yml` incluye ambos con
`resources/*.json`; el CLI los carga y despliega directamente.
La configuración principal sigue llamándose `databricks.yml`.

La documentación oficial describe bundles principalmente con YAML y Python. El
JSON se conserva para este ejercicio: comprobamos su carga con el CLI 1.23.0, que
está fijado en CI. El bundle admite 1.23.0 o superior dentro de 1.x para facilitar
su uso con el CLI del workspace. Esa comprobación no convierte a JSON en el formato
recomendado por Databricks ni garantiza compatibilidad con cualquier versión del CLI.

El JSON conserva el envoltorio `resources.jobs.ventas` y las referencias del bundle.
Un payload de `jobs create` de la API tiene otra estructura: no enviar este archivo
directamente a ese comando. Usar `bundle validate`, `deploy` y `run` como en el tutorial.

## El flujo principal

```mermaid
flowchart TD
    A[preparar] --> B[validar_calidad]
    A --> C[perfilar]
    B --> D{autorizar_publicacion}
    C --> D
    D -->|true| E[resumir_ventas]
    E --> F[reportes_por_pais: For each]
    F --> G[confirmar_exito: NONE_FAILED]
    D -->|false| H[rechazar_lote: falla]
    H -.-> I[manejar_error: AT_LEAST_ONE_FAILED]
    G --> J[cerrar: ALL_DONE, propaga fallo]
    I --> J
```

`manejar_error` también depende de las otras tareas del procesamiento, para capturar
fallos de preparación, validación, perfilado, publicación o reportes. Sus dependencias
completas están en el JSON. El cierre registra el final de las ramas y no borra datos.

## Qué demuestra cada tarea

| Tarea | Campo del JSON | Uso |
| --- | --- | --- |
| `preparar` | `notebook_task` | Escribe el lote y publica la lista de países mediante `taskValues` |
| `validar_calidad` | `depends_on`, `run_if: ALL_SUCCESS` | Cuenta errores y publica un valor que usará la condición |
| `perfilar` | La misma dependencia que calidad | Se ejecuta en paralelo con calidad; el orden del array no las serializa |
| `autorizar_publicacion` | `condition_task` | Une ambas ramas y compara los errores con cero |
| `resumir_ventas` | `depends_on.outcome: true` | Sólo publica si la condición da verdadero |
| `reportes_por_pais` | `for_each_task` | Ejecuta una tarea por elemento de la lista, con concurrencia 2 |
| `rechazar_lote` | `depends_on.outcome: false` | Falla explícitamente cuando el lote no pasa calidad |
| `confirmar_exito` | `run_if: NONE_FAILED` | Acepta una rama excluida, pero no una fallida |
| `manejar_error` | `run_if: AT_LEAST_ONE_FAILED` | Registra el fallo y vuelve a lanzar un error para conservar el estado fallido |
| `cerrar` | `run_if: ALL_DONE` | Registra el cierre y falla si el handler se activó, preservando el fallo del job |

`reporte_pais` es la tarea interna de `reportes_por_pais`. Las tareas posteriores
dependen del nodo externo `reportes_por_pais`, no de `reporte_pais`.

## Referencias y momento de resolución

| Referencia | Cuándo se resuelve | Ejemplo |
| --- | --- | --- |
| Variable del bundle | Al desplegar | `${var.tabla}` |
| Atributo del bundle | Al desplegar | `${bundle.target}` |
| Parámetro o metadato de ejecución | Al ejecutar el job | `{{job.parameters.fecha}}`, `{{job.run_id}}` |
| Valor producido por otra tarea | Al ejecutar el job | `{{tasks.validar_calidad.values.errores}}` |
| Elemento del bucle | En cada iteración | `{{input.pais}}` |

Por ejemplo, `preparar.ipynb` ejecuta:

```python
dbutils.jobs.taskValues.set(key="paises", value=[{"pais": "AR"}, {"pais": "BR"}])
```

El For each consume ese valor en su campo `inputs` y pasa cada `input.pais` al widget
`pais` de `reporte.ipynb`. Las iteraciones sólo leen la tabla publicada; no compiten para
sobrescribirla. Los datos viajan por Delta y los metadatos pequeños por task values.

Los parámetros del job `fecha`, `escenario`, `paises` y `tabla` llegan automáticamente a las
tareas notebook; no se repiten como claves de `base_parameters`. El notebook del
bucle usa `fecha_reporte: {{job.parameters.fecha}}` y
`tabla_reporte: {{job.parameters.tabla}}` para mostrar referencias explícitas con
otros nombres, además de `pais: {{input.pais}}`. Cada iteración devuelve su reporte
JSON con `dbutils.notebook.exit`; la suite puede consultar y verificar esa salida.

El default de `tabla` es `${var.tabla}`: la variable elige el nombre habitual al
desplegar y el parámetro permite reemplazarlo por ejecución. La suite lo usa para
escribir en tablas aisladas. Catálogo y esquema siguen fijados al desplegar; los
permisos de Unity Catalog controlan dónde puede escribir la identidad del job.

## Parámetros y escenarios

El parámetro `paises` contiene una lista JSON guardada como string, porque los
valores de los parámetros del job son strings:

```json
{"name": "paises", "default": "[\"AR\", \"BR\", \"UY\"]"}
```

Podés cambiar el valor en el JSON y desplegar, o usar Run now with different
parameters en la UI. `preparar.ipynb` lo convierte con `json.loads` y filtra el lote.

| `escenario` | Qué ocurre |
| --- | --- |
| `normal` | Publica AR=50, BR=45 y UY=24 USD; el bucle ejecuta tres reportes |
| `calidad` | Introduce cantidades negativas; toma la rama falsa, falla y conserva el resumen anterior |
| `vacio` | Escribe un lote vacío; calidad lo rechaza y evita publicar |
| `fallo_tecnico` | Falla antes de escribir el lote; prueba retries, handler y cierre |

```powershell
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15,escenario=normal
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15,escenario=calidad
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15,escenario=vacio
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15,escenario=fallo_tecnico
```

Las tres últimas ejecuciones deben terminar como fallidas. Revisá el DAG y sus
tareas excluidas. Un lote rechazado puede reemplazar la tabla de entrada de esa
fecha, mientras el resumen publicado conserva la última ejecución exitosa.

## Configuración del job y de las tareas

| Campo | Qué controla en este ejemplo |
| --- | --- |
| `parameters` | Fecha, escenario, lista de países y tabla por ejecución |
| `schedule` | Cron a las 06:00 UTC, inicialmente `PAUSED` |
| `queue.enabled` | Encola ejecuciones que no pueden iniciar de inmediato |
| `max_concurrent_runs` | Una ejecución del job a la vez |
| `timeout_seconds` del job | Límite total de una hora |
| `health.rules` | Umbral de duración de 30 minutos; no configura destinatarios |
| `tags` | Proyecto y entorno para identificar el recurso |
| `depends_on` | DAG explícito, independiente del orden del array |
| `run_if` | Política según los resultados de las dependencias |
| `max_retries` y `min_retry_interval_millis` | Reintentos acotados con espera de 30 segundos |
| `retry_on_timeout` | Permite decidir si un timeout se reintenta; en preparar está desactivado |
| `notebook_task.base_parameters` | Valores que reciben los widgets del notebook |
| `for_each_task.concurrency` | Máximo de iteraciones simultáneas dentro del bucle |

El schedule está pausado en todos los targets. Cambiarlo a `UNPAUSED` y desplegar
habilita ejecuciones programadas. El parámetro de fecha predetermina el día UTC de
inicio; una fuente que entrega el día anterior necesita otra política de fecha.

Otras políticas de `run_if` disponibles son `AT_LEAST_ONE_SUCCESS` y `ALL_FAILED`.
Una dependencia excluida se trata como exitosa al evaluar estas políticas, pero
si todas las dependencias están excluidas también se excluye la tarea dependiente.
La condición falsa es una rama de control; el fallo real lo provoca `rechazar_lote`.

El estado global depende de las tareas finales sin dependientes. Por eso `cerrar`
recibe `{{tasks.manejar_error.result_state}}` y vuelve a fallar si hubo un error:
un cierre siempre exitoso podría dejar el job como exitoso con fallos.
Ver [cómo se determina el estado del job](https://docs.databricks.com/aws/en/jobs/monitor#how-databricks-determines-job-run-status).

## Más tipos de tarea y opciones

Estos campos también pueden definirse en JSON. Cada uno necesita los activos
correspondientes antes de poder ejecutarse:

| Campo | Para qué sirve | Qué requiere |
| --- | --- | --- |
| `spark_python_task` | Ejecutar un script Python | Archivo Python y entorno de ejecución |
| `python_wheel_task` | Ejecutar un paquete Python | Wheel y entorno con sus dependencias |
| `sql_task` | Ejecutar SQL o un archivo SQL | SQL warehouse y consulta/archivo |
| `dbt_task` | Ejecutar comandos dbt | Proyecto, comandos y cómputo compatible |
| `pipeline_task` | Lanzar un pipeline declarativo | Pipeline existente o definido en el bundle |
| `run_job_task` | Componer workflows llamando a otro job | ID del otro job y permisos para ejecutarlo |
| `spark_jar_task` | Ejecutar una clase JVM | JAR, clase principal y cómputo compatible |
| `dashboard_task` | Actualizar un dashboard | Dashboard y permisos correspondientes |

También existen opciones de notificaciones por correo/webhook, permisos del job,
triggers por llegada de archivos o actualización de tablas y ejecución continua.
Necesitan destinos, activos y permisos reales; algunas formas de disparo son
alternativas entre sí y no se combinan en un mismo job.

El bundle ya utiliza `run_as`, targets y sincronización inmutable en su configuración
principal. La suite referencia `${resources.jobs.ventas.id}`: el bundle resuelve
el ID real del job desplegado, sin copiar IDs de otro workspace.

## El job de pruebas

`pruebas.job.json` repite la definición de la suite en dev/test para que prod no
cree ese recurso. Tiene dos tareas:

```mermaid
flowchart LR
    A[ejecutar_escenarios: seis runs de ventas] --> B[validar_resultados: ALL_DONE]
```

La primera usa el SDK para iniciar y observar corridas, comprobar ramas y consultar
salidas del bucle. La segunda valida importes independientes y limpia las dos tablas
creadas por esa ejecución; si la primera falló, la segunda también falla después
de limpiar. Test concede al principal ejecutor `CAN_MANAGE_RUN` sobre `ventas`.
Ver [casos y ejecución](../tests/README.md).

Referencias oficiales: [tipos de tarea](https://docs.databricks.com/aws/en/dev-tools/bundles/job-task-types),
[For each](https://docs.databricks.com/aws/en/jobs/tasks/for-each),
[dependencias y Run if](https://docs.databricks.com/aws/en/jobs/run-if) y
[condiciones](https://docs.databricks.com/aws/en/jobs/tasks/if-else).
