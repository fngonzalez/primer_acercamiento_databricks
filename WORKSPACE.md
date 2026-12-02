# Subir y ejecutar el proyecto en Databricks

Los seis notebooks son Jupyter `.ipynb`, con celdas de código y Markdown, sin
resultados guardados ni configuración de un intérprete local. El job referencia
estos archivos mediante rutas relativas. La implementación usa Python estándar y
Spark/Databricks. Las pruebas usan además el SDK de Databricks, declarado en el
environment del job; no requieren instalar un proyecto Python local.

## 1. Subir la carpeta completa

Conservá esta estructura:

```text
ejemplo_dabs/
  databricks.yml
  resources/
    ventas.job.json
    pruebas.job.json
  notebooks/
    preparar.ipynb
    pasos.ipynb
    ventas.ipynb
    reporte.ipynb
  tests/
    validar_escenarios.ipynb
    validar_resultados.ipynb
```

También podés subir los README, `REVISION_DABS.md` y `.github/`: documentan el ejemplo
y conservan CI/CD en GitHub. No hacen falta paquetes Python locales para ejecutar el job.

La ruta recomendada es subir el proyecto a tu repositorio Git y **clonarlo como una
Git folder de Databricks**. El workspace reconoce el bundle por el `databricks.yml`
de la raíz. Si la Git folder ya existe, sincronizala con el repositorio actualizado.

Si estás copiando los archivos manualmente, hacelo dentro de la Git folder,
manteniendo las carpetas `resources`, `notebooks` y `tests`. Importá los `.ipynb` como
notebooks Jupyter y conservá sus nombres. Evitá tener versiones `.py` y `.ipynb`
con el mismo nombre: en Databricks representan el mismo nombre de notebook.

El editor de bundles del workspace requiere una Git folder. Subir notebooks sueltos
a una carpeta común no crea el job ni prepara el bundle para desplegarlo desde el editor.
Ver [bundles en el workspace](https://docs.databricks.com/aws/en/dev-tools/bundles/workspace).

## 2. Elegir dónde guardar las tablas

En `databricks.yml`, configurá los defaults de estas variables con valores existentes
en tu Unity Catalog:

```yaml
variables:
  catalogo:
    default: TU_CATALOGO
  esquema:
    default: TU_ESQUEMA
```

Tu usuario necesita acceso al workspace, usar serverless y crear/escribir/leer tablas
en ese destino. Para empezar usá el target **dev**: funciona con tu identidad y genera
un nombre de tabla personal. No requiere configurar los principals de test/prod.
No cambies `tabla` salvo que quieras elegir otro nombre explícitamente.

## 3. Desplegar y ejecutar desde el workspace

1. Abrí `databricks.yml` en el editor del bundle.
2. Entrá al panel **Deployments**, elegí **dev** y hacé **Deploy**.
3. Al terminar, abrí el recurso `ventas` desde **Bundle resources**.
4. Ejecutá el job con `fecha = 2026-01-15` y `escenario = normal`.
   Para cambiar parámetros, usá la opción de ejecutar con distintos parámetros del job.
5. Mirá el DAG: primero prepara, luego valida y perfila en paralelo, publica y genera
   un reporte por país. El resumen debe mostrar AR=50, BR=45 y UY=24 USD.

Ejecutá el **job completo** para probar la orquestación y los task values. Los cuatro
notebooks son sus tareas; abrir uno y ejecutarlo aisladamente no reproduce ese contexto.

Para ejecutar las pruebas, abrí también el recurso **`pruebas`** en Bundle resources
y ejecutalo completo, sin parámetros adicionales. Inicia seis corridas de `ventas`,
comprueba resultados y errores esperados, y elimina sus tablas aisladas. Podés abrir
los enlaces impresos por `ejecutar_escenarios` para recorrer cada DAG.
Ver [qué comprueba la suite](tests/README.md). El job `pruebas` existe en dev/test;
en prod tampoco se suben los notebooks de `tests/`.

Dev usa sincronización `overwrite` para desplegar una copia del código. Cuando edites
un notebook o el JSON, volvé a desplegar antes de ejecutar el job actualizado.
El schedule permanece pausado y las ejecuciones manuales consumen cómputo.

El diálogo de deploy muestra la versión del CLI del workspace. El bundle admite
`>= 1.23.0, < 2.0.0`; CI usa 1.23.0. Si el CLI que provee tu interfaz no entra en ese
rango, desplegá el mismo proyecto con un CLI compatible contra ese workspace.
Ver [deploy y ejecución desde el workspace](https://docs.databricks.com/aws/en/dev-tools/bundles/workspace-deploy).

## 4. Llevarlo a otro workspace

Cloná el mismo repositorio en la Git folder del otro workspace. Configurá su catálogo,
esquema y permisos antes de desplegar. Las rutas de los notebooks siguen siendo válidas
porque se resuelven desde el proyecto, no desde el usuario o la computadora de origen.

Para test/prod, configurá además el principal de ejecución y una carpeta dedicada
propiedad del equipo. En CI/CD estos valores provienen de las variables de cada
GitHub Environment, incluidas `DATABRICKS_HOST` y `DATABRICKS_BUNDLE_ROOT`.
Ver [configuración de CI/CD](.github/README.md).

El editor del workspace despliega en el workspace actual. Para desplegar en otro,
abrí el proyecto allí o usá CI/CD con el host correspondiente. Elegir un target no
crea un workspace ni redirige por sí solo el editor a otro workspace.

Formato: [notebooks Jupyter en Databricks](https://docs.databricks.com/aws/en/notebooks/notebook-format).
