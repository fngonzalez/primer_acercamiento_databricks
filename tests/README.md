# Pruebas funcionales del bundle

Las pruebas corren en Databricks contra el job `ventas` desplegado. Están separadas
de los cuatro notebooks de implementación y disponibles sólo en dev/test.

```powershell
databricks bundle deploy -t dev --profile aprendizaje
databricks bundle run -t dev --profile aprendizaje pruebas
```

Desde el workspace: desplegá dev y ejecutá el recurso `pruebas` completo en
**Bundle resources**. No requiere parámetros adicionales. Los notebooks necesitan
el contexto de tareas del job; no se ejecutan individualmente.

## Qué hace cada notebook

- [`validar_escenarios.ipynb`](validar_escenarios.ipynb) inicia seis corridas reales
  de `ventas`, revisa estados del DAG y obtiene los reportes de cada iteración.
- [`validar_resultados.ipynb`](validar_resultados.ipynb) compara la tabla con
  expectativas constantes, valida los reportes y elimina las tablas de la suite.

| Corrida | Comprobación |
| --- | --- |
| Normal, 15/01 | AR: 2 pedidos y USD 50; BR: 1 y USD 45; UY: 1 y USD 24 |
| Reproceso, 15/01 | Resultado idéntico, sin filas duplicadas |
| Filtro, 16/01 | Sólo AR/UY, USD 74; el 15/01 permanece intacto |
| Calidad inválida, 15/01 | Rechazo por calidad, handler y cierre; ventas intactas |
| Vacío, 15/01 | Rechazo del lote vacío; ventas intactas |
| Fallo técnico, 15/01 | Reintento de preparación, error previsto, handler y cierre; entrada y ventas intactas |

Los tres casos negativos deben terminar con el job hijo fallido y el mensaje
previsto en la tarea prevista. Un error de permisos no cuenta como rechazo válido.
La suite termina aprobada sólo si todas las expectativas se cumplen.
El cierre de `ventas` se ejecuta también ante errores y propaga el fallo; se verifica
que termine fallido en los casos negativos y exitoso en los normales. Esto evita
que una tarea final exitosa deje errores anteriores como “exitoso con fallos”.

Los importes esperados son constantes de negocio, independientes de la fórmula de
`ventas.ipynb`. Cambiar accidentalmente un precio o una agregación debe romper las
pruebas. Si cambiás intencionalmente el ejemplo de negocio, revisá también esas
expectativas. No se trata de una prueba de rendimiento ni de un conjunto exhaustivo
de casos para un producto real.

## Datos y permisos

Cada ejecución crea `<tabla_base>_qa_<12 caracteres aleatorios>` y su tabla
`_pedidos`, dentro del catálogo/esquema desplegados. El parámetro `tabla` del job
de ventas permite aislar esas escrituras del destino habitual. La suite se niega
a sobrescribir tablas de prueba preexistentes.

El ejecutor necesita usar serverless y crear, leer, escribir y eliminar sus tablas.
En dev usa tu usuario. En test usa `run_as` y el bundle le concede
`CAN_MANAGE_RUN` sobre `ventas`. Usa `WorkspaceClient()` con autenticación nativa
del notebook; el environment declara `databricks-sdk==0.49.0`.

La tarea final usa `ALL_DONE`: intenta limpiar incluso después de una aserción
fallida y conserva el estado fallido del job. Sólo elimina los dos nombres exactos
generados para esa suite. Si una corrida supera 20 minutos, intenta cancelarla;
si no puede confirmar su finalización, deshabilita la limpieza e imprime su ID
para revisarla manualmente. Una cancelación forzada del job de pruebas también
puede dejar tablas: verificá que no haya una corrida hija activa antes de eliminarlas.

## Cómo interviene CI/CD

```text
commit → revisión estática → deploy test → job pruebas → deploy prod
                                            │
                                    falla: bloquea prod
```

El workflow espera el resultado de `databricks bundle run -t test pruebas`.
Prod depende de ese paso, además de la solicitud manual de promoción y las
aprobaciones configuradas en GitHub. No crea el job de pruebas ni sube estos
notebooks a prod. Las seis corridas consumen cómputo real.

Se verificaron localmente el formato de los notebooks, su sintaxis, la configuración
y los validadores con resultados deliberadamente alterados. La ejecución integrada
queda pendiente hasta conectarlo a tu workspace.
