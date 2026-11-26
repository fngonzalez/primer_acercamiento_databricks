# Aprender Databricks Asset Bundles

Un ejemplo para entender cómo un bundle permite **versionar, desplegar y
ejecutar un job de Databricks junto con su código**.

**Para subirlo ahora al workspace, seguí [WORKSPACE.md](WORKSPACE.md).** Los cuatro
notebooks de implementación y los dos de pruebas son Jupyter `.ipynb`, con rutas
relativas al bundle.

```text
databricks.yml              # Nombre del bundle, variables y destinos
resources/ventas.job.json   # Job avanzado, tareas y parámetros en JSON
resources/pruebas.job.json  # Job de pruebas disponible sólo en dev/test
resources/README.md         # Recorrido del DAG y guía de los campos JSON
notebooks/preparar.ipynb       # Lote de ejemplo y task values
notebooks/pasos.ipynb          # Calidad, perfilado, rechazo y cierre
notebooks/ventas.ipynb         # Publicación del resumen
notebooks/reporte.ipynb        # Tarea que se repite para cada país
tests/validar_escenarios.ipynb  # Ejecuta seis corridas reales de ventas
tests/validar_resultados.ipynb  # Comprueba valores esperados y limpia sus tablas
.github/workflows/cicd.yml  # Revisión de PR, despliegue a test y promoción a prod
```

El workflow toma cuatro pedidos ficticios, calcula ventas por país y guarda el
resultado en una tabla Delta. Es un ejemplo batch: cada ejecución reemplaza el
resultado de la fecha elegida, conservando las demás fechas.

## Requisitos

- Acceso a un workspace. Para CLI local: versión 1.23.0 o superior dentro de 1.x;
  CI/CD usa 1.23.0. El editor del workspace proporciona su propio CLI.
- Serverless habilitado para ejecutar notebooks como tareas de un job.
- Un catálogo y esquema existentes con permiso para crear y escribir tablas.
- Para test/prod: carpeta de equipo y dos identidades por entorno, como indica la guía de CI/CD.

El ejemplo usa `main.default`. Podés cambiar ambos con variables del bundle.

## 1. Autenticarse

```powershell
databricks auth login --host https://TU-WORKSPACE --profile aprendizaje
```

## 2. Validar y desplegar

Desde la carpeta del proyecto:

```powershell
databricks bundle validate -t dev --profile aprendizaje
databricks bundle deploy -t dev --profile aprendizaje
databricks bundle summary -t dev --profile aprendizaje
```

`validate` comprueba la configuración y resuelve sus referencias usando el workspace.
`deploy` sube los notebooks y crea o actualiza los jobs. `summary` muestra los recursos
desplegados. El despliegue no ejecuta el procesamiento.

Si tu catálogo o esquema tienen otro nombre, usá los mismos valores en todos los
comandos. En PowerShell:

```powershell
$env:BUNDLE_VAR_catalogo = "mi_catalogo"
$env:BUNDLE_VAR_esquema = "mi_esquema"
```

## 3. Ejecutar el job

```powershell
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15
```

`ventas` es la clave del recurso en `resources/ventas.job.json`. El comando ejecuta
el job ya desplegado y devuelve un enlace para ver su ejecución.

Resultado esperado en `main.default.ventas_demo_dev_<tu_usuario>`:

| fecha | pais | pedidos | ventas_usd |
| --- | --- | ---: | ---: |
| 2026-01-15 | AR | 2 | 50.00 |
| 2026-01-15 | BR | 1 | 45.00 |
| 2026-01-15 | UY | 1 | 24.00 |

## 4. Entender variables, parámetros y targets

| Concepto | Ejemplo | Cuándo se define |
| --- | --- | --- |
| Variable del bundle | `${var.catalogo}` | Al desplegar |
| Parámetro del job | `fecha`, `escenario`, `paises`, `tabla` | En cada ejecución |
| Target | `dev`, `test` o `prod` | Al elegir el destino con `-t` |

Dev usa tu identidad y una tabla personal. Test y prod usan un service principal
y una carpeta dedicada al equipo para el estado del bundle. Ambos declaran
`mode: production`: test también necesita comportarse como un despliegue de equipo.
Los targets no crean otro workspace, catálogo ni esquema.

Para desplegar test manualmente, configurá un perfil para su workspace y el
Application ID de su service principal. Tu usuario necesita permiso para usarlo:

```powershell
databricks auth login --host https://WORKSPACE-TEST --profile aprendizaje-test
$env:BUNDLE_VAR_principal_ejecucion = "APPLICATION-ID-DEL-SP-TEST"
databricks bundle deploy -t test --profile aprendizaje-test --fail-on-active-runs
databricks bundle run -t test --profile aprendizaje-test ventas --params fecha=2026-01-16
```

Ahora tendrás el job de ventas y el de pruebas en test. Ventas usa por defecto la
tabla `ventas_demo_test`, con estado de despliegue
independiente del target `dev`.

## 5. Probar un cambio

Modificá un precio en `notebooks/preparar.ipynb`, volvé a ejecutar `bundle deploy -t dev`
con tu perfil y luego `bundle run`. Verás el nuevo resultado en la tabla de dev.
El notebook desplegado en test mantiene el código de su último despliegue.

Éste es el uso central de la herramienta: el código y la definición del job se
mantienen en archivos, y el CLI aplica sus cambios al destino elegido.

## 6. CI/CD

El [workflow](.github/workflows/cicd.yml) tiene tres pasos:

1. **Pull request:** valida el formato `.ipynb`, la sintaxis de sus celdas Python,
   YAML y JSON sin credenciales.
2. **Push a `main`:** ejecuta `bundle validate`, despliega y corre el job `pruebas`
   en test. Verifica resultados, reproceso, historial, filtro de países, calidad,
   lote vacío, reintentos y reportes de cada iteración del `for_each`.
3. **Promoción manual:** en Actions, ejecutar el workflow desde `main` con
   `promover_prod` activado. Tras aprobar test, despliega ese mismo commit a prod.
   El procesamiento productivo se ejecuta por separado.

La validación completa de DABs usa el workspace y ocurre en test/prod. El control de
un PR es estático. Ver [cómo configurar OIDC y los environments](.github/README.md).

También podés ejecutar la misma suite en tu workspace de desarrollo:

```powershell
databricks bundle run -t dev --profile aprendizaje pruebas
```

La suite llama al job `ventas` desplegado, con una tabla exclusiva por ejecución;
al terminar elimina sus dos tablas de prueba. Las expectativas de importes son
constantes independientes del cálculo productivo. Si falla una comprobación,
`pruebas` falla y CI/CD impide desplegar prod. Ver [las pruebas](tests/README.md),
incluidos sus permisos y el comportamiento ante cancelaciones.

## 7. Buenas prácticas incorporadas

- Variables para el destino; parámetros del job para la fecha de cada ejecución.
- Dev aislado por usuario; test/prod con identidades y estado estables por entorno.
- Lock de despliegue, una corrida a la vez y bloqueo de deploy si hay runs activos.
- Código inmutable en test/prod y promoción del mismo commit que se ejecutó en test.
- CLI de CI y actions fijados; rango compatible del CLI para el workspace y OIDC sin tokens persistentes.
- Identidades de despliegue y ejecución separadas en CI/CD.
- Reintento acotado y timeouts; escritura Delta por fecha para soportar reintentos.
- Verificación de datos después de escribir. Cada tabla debe tener un único job escritor.
- Pruebas funcionales separadas de la implementación, ejecutadas sobre el job real.

Los catálogos, esquemas, identidades y grants se configuran fuera del proyecto.
El procesamiento usa un job y cuatro notebooks. Dev/test agregan un job con dos
notebooks de pruebas; prod despliega únicamente el procesamiento.
No incluye aprovisionamiento de infraestructura.

Ver la [revisión contra documentación oficial](REVISION_DABS.md) para conocer las
correcciones aplicadas, las decisiones didácticas y lo que falta comprobar en el workspace.

## 8. Eliminar el job del ejemplo

```powershell
databricks bundle destroy -t dev --profile aprendizaje
databricks bundle destroy -t test --profile aprendizaje-test
```

El CLI pide confirmar la eliminación de los recursos de cada target. Las tablas
creadas por el notebook permanecen porque son resultados del procesamiento.
Las ejecuciones del job usan cómputo facturable.

## 9. Explorar la complejidad del job en JSON

El job ahora tiene **10 tareas principales y una tarea interna del bucle**. Incluye
ramas paralelas, condición de publicación, task values, `for_each`, manejo de errores
y cierre. Su schedule está pausado; las ejecuciones manuales funcionan igualmente.

```powershell
# Camino exitoso: publica y genera tres reportes.
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15,escenario=normal

# Camino de rechazo: falla calidad y se conserva el resumen publicado previamente.
databricks bundle run -t dev --profile aprendizaje ventas --params fecha=2026-01-15,escenario=calidad
```

Ver el [mapa del job y las posibilidades del JSON](resources/README.md), incluidos
los escenarios de lote vacío y fallo técnico. Cada tarea notebook y cada iteración
requieren ejecución en Databricks; el ejemplo avanzado consume más cómputo que la versión inicial.

Referencias: [modos de despliegue](https://docs.databricks.com/aws/en/dev-tools/bundles/deployment-modes),
[identidad de ejecución](https://docs.databricks.com/aws/en/dev-tools/bundles/run-as) y
[reemplazo selectivo en Delta](https://docs.databricks.com/aws/en/delta/selective-overwrite).
