# Configurar CI/CD para el ejemplo

Inicializá el proyecto como repositorio Git con rama `main` y subilo a GitHub.
El workflow despliega el procesamiento y su suite de pruebas en test, sin construir
paquetes. En prod sólo despliega el procesamiento.

## Configuración por entorno

Crear dos GitHub Environments: `test` y `prod`. En cada uno definir estas **variables**:

| Variable | Valor |
| --- | --- |
| `DATABRICKS_HOST` | URL del workspace del entorno |
| `DATABRICKS_CLIENT_ID` | Application ID del principal de despliegue |
| `DATABRICKS_RUN_AS_CLIENT_ID` | Application ID del principal de ejecución, distinto del anterior |
| `DATABRICKS_CATALOGO` | Catálogo existente |
| `DATABRICKS_ESQUEMA` | Esquema existente |
| `DATABRICKS_BUNDLE_ROOT` | Carpeta dedicada existente del equipo en ese workspace |

Usá identidades distintas para despliegue y ejecución, y otro par para el siguiente
entorno. El desplegador administra jobs y archivos y necesita permiso para usar el
principal de ejecución; no necesita acceso a las tablas del negocio. El ejecutor
necesita usar serverless, leer los archivos desplegados y acceder al catálogo,
esquema y tablas de su entorno. `run_as` selecciona la identidad y no otorga grants.

En test, el ejecutor también inicia y consulta corridas del job `ventas` desde el
notebook de pruebas. `resources/pruebas.job.json` le asigna `CAN_MANAGE_RUN` sobre
ese job; el desplegador debe poder administrar sus permisos. La suite usa
`WorkspaceClient()` con autenticación nativa del notebook y el SDK fijado a 0.49.0
en el environment serverless 4. No copia las credenciales OIDC de GitHub al notebook.

Antes del primer deploy, la plataforma debe disponer una carpeta dedicada al equipo,
por ejemplo `/Workspace/Teams/dabs-demo`. Definí su ruta en `DATABRICKS_BUNDLE_ROOT`
para que cada environment use la carpeta de su workspace. El desplegador necesita escribir allí y el
ejecutor leer los notebooks desplegados. Configurá las ACL según sus roles y limitá
la administración al equipo propietario. La ruta se cambia mediante la variable
`carpeta_equipo` del bundle; no se aprovisiona la carpeta ni sus permisos desde este proyecto.

Si ambos entornos comparten workspace, las tablas `ventas_demo_test` y
`ventas_demo_prod` permanecen separadas. Para un uso real, preferí workspaces y
catálogos separados. Si ya desplegaste la versión que usaba `/Workspace/Shared`,
revisá `databricks bundle plan -t <target>` y la
[guía oficial para mover el despliegue](https://docs.databricks.com/aws/en/dev-tools/bundles/faqs#how-do-i-move-a-bundle-deployment-off-workspaceshared)
antes de aplicar el cambio de ubicación. No destruyas el job para cambiar de carpeta.

## OIDC

En Databricks, crear una política de federación para cada principal de despliegue que acepte el
repositorio y el GitHub Environment correspondiente. El issuer es
`https://token.actions.githubusercontent.com`. El subject debe coincidir exactamente
con el emitido por GitHub; en repositorios recientes puede incluir IDs numéricos.
Seguí la [guía oficial de federación para GitHub Actions](https://docs.databricks.com/aws/en/dev-tools/auth/provider-github).

El workflow usa `github-oidc` y solicita `id-token: write` sólo para desplegar.
Las revisiones de PR no tienen esa autorización ni acceso a las variables del entorno.

## Protecciones y promoción

- Proteger `main` y exigir la revisión `revisar` antes de hacer merge.
- Restringir ambos environments a `main`.
- Configurar **required reviewers** en el environment `prod`.

Estas protecciones se configuran en GitHub Settings; el YAML no las activa.
Un push a `main` despliega y ejecuta test. Para promover, lanzar el workflow manual
desde `main` marcando `promover_prod`. Test se ejecuta de nuevo antes de prod. Los
dos jobs comprueban el mismo `github.sha`, aunque `main` avance mientras se aprueba.

Las releases se serializan y `--fail-on-active-runs` evita actualizar jobs que están
corriendo. No hay schedules ni ejecuciones automáticas de datos en prod. El deploy
productivo finaliza mostrando el enlace al recurso con `bundle summary`.

Si falla test, prod no se despliega. Para volver a una versión anterior, revertir el
cambio en Git y repetir el flujo. Revertir código no revierte automáticamente datos.
Conservar los grants de tablas y limitar las escrituras a un único job por destino.

## Qué valida cada paso

En PR: validación del formato Jupyter `.ipynb`, sintaxis de sus celdas Python y
parseo de YAML/JSON. En test/prod: configuración DABs con el CLI y workspace reales.
En test, `databricks bundle run -t test pruebas` ejecuta seis corridas reales del job
de ventas y comprueba las expectativas de negocio y los estados del DAG:

1. Lote normal: AR=50, BR=45 y UY=24 USD, con tres reportes.
2. Reproceso de la misma fecha: resultados idénticos, sin duplicados.
3. Otra fecha con AR/UY: filtro aplicado y primera fecha conservada.
4. Calidad inválida: rechazo esperado y ventas previas intactas.
5. Lote vacío: rechazo esperado y ventas previas intactas.
6. Fallo técnico: reintento real, handler y cierre; sin modificar entradas ni ventas.

Que una corrida negativa falle no alcanza para aprobarla: debe fallar en la tarea
y por el motivo previstos. `validar_resultados` usa importes constantes, revisa
los reportes devueltos por el `for_each` y elimina las tablas aisladas de la suite.
Su `ALL_DONE` permite limpiar tras errores y vuelve a fallar si los escenarios fallaron.
Un error de permisos, una expectativa incorrecta o una limpieza fallida bloquean prod.

La suite crea dos tablas con sufijo aleatorio y nunca usa la tabla habitual de ventas.
Si no puede confirmar la cancelación de una corrida, conserva sus tablas para evitar
borrarlas mientras sigue escribiendo. Ver [operación de las pruebas](../tests/README.md).
El límite es de 20 minutos por corrida, 140 minutos para el job de pruebas y
180 minutos para el paso de CI. Las seis corridas consumen cómputo; no son controles
locales instantáneos. El pipeline no crea cuentas ni configura la plataforma.
