# Revisión de la implementación DABs

Revisada el **3 de noviembre de 2026** contra fuentes oficiales de Databricks.
La estructura sigue los patrones documentados, con las correcciones y límites
indicados a continuación. Esta revisión no equivale a una ejecución en un workspace.

## Resultado por aspecto

| Aspecto | Resultado en este proyecto | Referencia |
| --- | --- | --- |
| Bundle enfocado y varios entornos | Un producto con targets dev/test/prod | [Buenas prácticas](https://docs.databricks.com/aws/en/developers/best-practices/) |
| Modos de despliegue | Dev personal; test y prod con `mode: production` y `run_as` | [Deployment modes](https://docs.databricks.com/aws/en/dev-tools/bundles/deployment-modes) |
| Identidades | **Corregido:** desplegador y ejecutor separados en CI, con comprobación de IDs distintos | [Service principals](https://docs.databricks.com/aws/en/developers/best-practices/#use-service-principals-or-oidc) |
| Ubicación | **Corregido:** carpeta del equipo en lugar de `/Workspace/Shared` | [Carpeta dedicada y traslado](https://docs.databricks.com/aws/en/dev-tools/bundles/faqs) |
| Autenticación de CI | `github-oidc` y environments test/prod; requiere políticas de federación reales | [OIDC para GitHub Actions](https://docs.databricks.com/aws/en/dev-tools/auth/provider-github) |
| Parámetros | Parámetros del job sin claves duplicadas en cada tarea; alias `fecha_reporte` y `tabla_reporte` en el bucle | [Task parameters](https://docs.databricks.com/aws/en/jobs/task-parameters) |
| Orquestación | Dependencias paralelas, condición y estados de ejecución documentados | [Run if](https://docs.databricks.com/aws/en/jobs/run-if) |
| Estado global | El cierre propaga el fallo del handler; la tarea final no oculta errores anteriores | [Estado del job](https://docs.databricks.com/aws/en/jobs/monitor#how-databricks-determines-job-run-status) |
| For each | Lista de objetos por task value, `input.pais`, concurrencia 2 y dependencias sobre el nodo externo | [For each](https://docs.databricks.com/aws/en/jobs/tasks/for-each) |
| Código desplegado | Notebooks del workspace, sin `git_source` remoto para resolver código distinto al desplegado | [Tipos de tarea en bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/job-task-types) |
| Reprocesamiento | Escritura Delta acotada a una fecha con `replaceWhere` | [Reemplazo selectivo](https://docs.databricks.com/aws/en/delta/selective-overwrite) |
| Pruebas integradas | Dos notebooks dev/test ejecutan seis corridas y comparan resultados independientes antes de promover | [SDK en notebooks](https://docs.databricks.com/aws/en/dev-tools/sdk-python) |

El flujo valida antes de desplegar y contempla ejecución integrada en test antes
de promover el mismo commit. Las protecciones de main y la aprobación de prod se
configuran en GitHub; no quedan activadas por escribir el workflow.
Ver las [recomendaciones de despliegue](https://docs.databricks.com/aws/en/dev-tools/bundles/faqs#what-are-some-best-practices-when-using-bundles-in-my-deployment-flow).

## Elección de JSON

Se conserva el recurso en JSON porque ése es el objetivo didáctico solicitado.
Las guías oficiales presentan la configuración de bundles en YAML y Python; el
archivo principal requerido es `databricks.yml`.
[Referencia de configuración](https://docs.databricks.com/aws/en/dev-tools/bundles/settings).

Se comprobó que el CLI 1.23.0 carga archivos `.json` incluidos y se verificó el
recurso contra su JSON Schema oficial. Eso acredita la compatibilidad comprobada
con esa versión, no una recomendación oficial de adoptar JSON ni una garantía
para versiones futuras. Los campos de orquestación siguen siendo los del recurso
Job del bundle, y este archivo no es un payload directo de `jobs create`.

## Qué quedó verificado localmente

- Carga de un recurso JSON por el CLI y validación contra su esquema oficial.
- Formato Jupyter de los seis `.ipynb`, sin resultados guardados, y sintaxis de
  sus celdas de código compatible con Python 3.11 o superior.
- Diez tareas principales sin ciclos; referencias de dependencias y rutas existentes.
- Paso estático de CI ejecutado localmente y workflow aprobado por actionlint.
- Los validadores detectan datos alterados: importes, cantidades, duplicados,
  historial perdido, países extra y reportes ausentes o incorrectos.
- Firmas y modelos del SDK 0.49.0 usados para iniciar corridas y leer iteraciones;
  recurso `pruebas` presente sólo en dev/test.

La conversión de source a `.ipynb` preservó el árbol sintáctico del código. Se actualizaron
las rutas del job y la validación de notebooks de CI. El bundle admite CLI 1.23.0 o
superior dentro de 1.x; CI sigue fijado a 1.23.0. El recorrido para subirlo y desplegarlo
desde una Git folder se encuentra en [WORKSPACE.md](WORKSPACE.md).

## Qué requiere el entorno real

La carpeta dedicada necesita ACL reales: escritura del desplegador y lectura del
ejecutor sobre los notebooks. El desplegador necesita autorización para usar el
principal de ejecución. Los grants de datos corresponden al ejecutor, con el mínimo
alcance requerido. El proyecto no provisiona esas identidades ni asigna grants de
datos. En test sí declara `CAN_MANAGE_RUN` sobre el job `ventas` para que la suite
pueda iniciarlo y consultar sus corridas.

Las tablas personales de dev evitan colisiones de nombres, pero no sustituyen
esquemas personales y catálogos/workspaces separados. `main.default` es un valor
de laboratorio; para uso real configurá los destinos por entorno y un esquema
personal de desarrollo. [Guía de aislamiento](https://docs.databricks.com/aws/en/developers/best-practices/).

Falta ejecutar la suite `pruebas` con los principals y permisos definitivos. El
pipeline ya la ejecuta en test cuando esté conectado; cubre `normal`, reproceso,
filtro e historial, `calidad`, `vacio` y `fallo_tecnico`. La revisión local no acredita
permisos, comportamiento remoto de las
ramas, funcionamiento de OIDC, costo ni configuración efectiva de las protecciones.

El environment de pruebas fija el SDK 0.49.0, incluido en el
[environment serverless 4](https://docs.databricks.com/aws/en/release-notes/serverless/environment-version/four).
Las llamadas usan autenticación nativa del notebook. La validación local del SDK
no sustituye probar esa autenticación y las salidas de cada iteración en el workspace.
