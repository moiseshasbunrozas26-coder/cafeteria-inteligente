# Punto de control de avance — 2026-11-30

## Alcance del respaldo

Se consolidó el avance de la validación del prototipo Cafetería Inteligente al 30 de noviembre de 2026 (hora de Chile). Esta bitácora correspondió a una síntesis técnica anonimizada del informe integrado, sección 4 y anexos H e I. No sustituyó las capturas, consultas SQL, matriz académica completa ni planillas originales.

El repositorio fue público al preparar el respaldo. Se excluyeron ventas históricas, información comercial, datos personales, credenciales, archivos de entorno, planillas, documento académico original y volcados PostgreSQL. Se conservó la documentación original por separado. No se afirmó que los cambios locales de código o las bases de datos se hubieran transferido al repositorio: el commit anterior de main fue f04bbf117245aa771fce911ff80ace8403d11242.

## Plataforma y entorno de trabajo

- Se utilizó el frontend React + TypeScript con Vite, el backend NestJS + TypeScript con Prisma y API REST, y PostgreSQL 16 en Docker.
- Se utilizaron Git y GitHub para control de versiones; se conservó la separación entre la base original y la base de pruebas independiente.
- Se accedió al prototipo desde Mac y Windows 11 mediante dos sesiones; se utilizó el frontend local en el puerto 5173.
- Se trabajó con el registro diagnóstico consolidado de 18 jornadas, el catálogo de productos, las recetas y los insumos. Los montos y datos del establecimiento quedaron en los archivos privados.
- Se diseñaron y abordaron 40 casos de prueba funcional e integración; se consolidaron capturas de pantalla, consultas SQL y confirmaciones operativas.
- Se distinguieron unidad de medida, consumo teórico por receta, saldo actual, stock mínimo y movimientos de inventario. Se utilizó el mínimo inclusivo: stock actual <= stock mínimo.

## Resultado consolidado de la sesión

| Bloque | Casos | Aprobados | Fallidos | Bloqueados | Pendientes |
|---|---:|---:|---:|---:|---:|
| Ventas y consumo por receta | 10 | 8 | 1 | 1 | 0 |
| Recetas y movimientos | 10 | 7 | 2 | 1 | 0 |
| Alertas y reposición | 10 | 10 | 0 | 0 | 0 |
| Integración, permisos y aceptación | 10 | 3 | 1 | 1 | 5 |
| **Total** | **40** | **28** | **4** | **3** | **5** |

La aprobación estricta fue 28/40 = 70 %. Se obtuvieron 32 resultados concluyentes; no se acreditó cierre integral de los 40 casos. No se alcanzó el objetivo de 90 % de aprobación (36/40). No se calculó aceptación del 80 % por falta de encuesta individual y denominador verificable. No se certificó ausencia definitiva de defectos críticos en los casos sin cierre.

## Matriz técnica de seguimiento

A: aprobado; F: fallido; B: bloqueado; P: pendiente de cierre documental. Los códigos E01–E16 remitieron a la evidencia privada del Anexo I; D-01–D-07 remitieron a las incidencias registradas. No se equiparó confirmación indirecta con evidencia visual.

| ID | Alcance | Estado | Resultado observado y evidencia de origen |
|---|---|---|---|
| CP-01 | Venta simple y descuento de receta | A | Se registró salida de un ingrediente vinculada a venta; saldo conciliado. E01. |
| CP-02 | Venta de varias unidades | A | Se descontó el consumo agregado. E01. |
| CP-03 | Venta con varios ingredientes | A | Se descontaron los insumos según receta. E01. |
| CP-04 | Ingrediente compartido en dos líneas | F | Se descontó cantidad agregada; no se acreditó vínculo por línea. E01; D-01. |
| CP-05 | Pedido sin confirmar | B | Se preservó el saldo, pero no se encontró guardado persistente de borrador. E01; D-02. |
| CP-06 | Venta con stock exactamente suficiente | A | Se registró venta, saldo cero y stock bajo. E02. |
| CP-07 | Venta con stock insuficiente | A | Se rechazó la venta sin alterar saldo ni recuentos. E02. |
| CP-08 | Venta con ingrediente agotado | A | Se rechazó la venta; no se registró consumo. E02. |
| CP-09 | Variante con ingrediente alternativo | A | Se descontó solo el ingrediente correspondiente a la variante. E03. |
| CP-10 | Confirmación repetida en interfaz | A | Se observó una venta y un descuento; no se certificó idempotencia de API. E04. |
| CP-11 | Crear receta válida | A | Se vinculó ingrediente y cantidad positiva sin consumir stock. E05. |
| CP-12 | Receta con cantidad inválida | A | Se rechazaron cero y valores negativos; se conservó receta válida. E05. |
| CP-13 | Unidad incompatible | B | La interfaz fijó la unidad del ingrediente; no se probó la API. E05; D-03. |
| CP-14 | Modificación de receta | A | Se conservaron consumos históricos y se aplicó nueva cantidad a la venta posterior. E06. |
| CP-15 | Equivalencia de gramos y kilogramos | A | Se observó descuento coherente con unidad de inventario. E06. |
| CP-16 | Recepción de inventario | A | Se registró entrada y motivo descriptivo; el saldo aumentó. E07. |
| CP-17 | Conversión de unidades de envase | A | Se registró entrada convertida manualmente a kg. E07. |
| CP-18 | Recepción con cantidad inválida | A | Se rechazó el negativo y cero no produjo movimiento; faltó mensaje visible para cero. E07; D-04. |
| CP-19 | Merma con motivo y autor | F | Se observó salida y motivo; no se acreditó autor. Una entrada accidental se compensó conservando historial. E08; D-05. |
| CP-20 | Conciliación de inventario físico | F | Se ajustó el saldo, pero el historial registró saldo objetivo, no diferencia auditable. E08; D-06. |
| CP-21 | Saldo superior al mínimo | A | Se mantuvo estado normal. E09. |
| CP-22 | Saldo igual al mínimo | A | Apareció stock bajo. E09. |
| CP-23 | Saldo inferior al mínimo | A | Se informó alerta; el historial posterior corroboró indirectamente. E10. |
| CP-24 | Ventas repetidas con stock bajo | A | Se observó una fila por ingrediente en la vista. E10. |
| CP-25 | Reposición sobre el mínimo | A | Se informó cierre y se corroboró entrada posterior; sin captura aislada del cierre. E11. |
| CP-26 | Reposición hasta el mínimo | A | Persistió stock bajo al igualar mínimo. E11. |
| CP-27 | Mínimos diferentes por ingrediente | A | Se evaluó cada ingrediente con su umbral. E11. |
| CP-28 | Ajuste que generó stock bajo | A | Se registró ajuste y se observó alerta en dashboard. E11–E12. |
| CP-29 | Vista operativa de reposición | A | Se mostraron ingrediente, saldo y stock mínimo. E12. |
| CP-30 | Desaparición y reaparición de alerta | A | Se observó el comportamiento en pantalla; no se acreditó entidad de alerta persistente. E12. |
| CP-31 | Dos sesiones con stock limitado | A | Una venta fue aceptada y otra rechazada; se consultó saldo final en SQL. E13. |
| CP-32 | Pedido mixto con falta de stock | A | Se rechazó completo sin descuentos parciales de otros insumos. E14. |
| CP-33 | Anulación de venta confirmada | B | No se encontró opción de anulación ni se efectuó prueba de API o reversa. E15; D-07. |
| CP-34 | Acceso sin autenticación | P | Se observó pantalla de inicio de sesión tras cerrar sesión; faltó comprobar acceso directo a inventario. E15. |
| CP-35 | Permiso de rol de caja | P | Se informó que trabajador no accedió ni modificó inventario; faltó evidenciar intento, saldo y respuesta API. E16. |
| CP-36 | Ajuste por rol autorizado | F | Se informó ajuste y motivo; no se acreditó autor en historial. E16; D-05. |
| CP-37 | Conciliación de tres tipos de movimientos | P | Se informó venta, recepción y ajuste; faltó demostrar historial completo y saldo conciliado. E16. |
| CP-38 | Tarea operativa de caja | P | Se informó registro de venta; faltó acreditar ausencia de ayuda y reconocimiento de confirmación. E16. |
| CP-39 | Tarea operativa de administración | P | Se informó identificación de stock bajo; faltó documentar participante y saldo reconocido. E16. |
| CP-40 | Tarea operativa de cocina | A | Se informó identificación del producto afectado por ingrediente agotado antes de vender y sin ayuda; confirmación del evaluador, sin captura específica. E16. |

## Incidencias y trabajo pendiente

| Código | Prioridad | Casos | Acción de continuidad |
|---|---|---|---|
| D-01 | Alta | CP-04 | Verificar o implementar trazabilidad del consumo por línea de venta. |
| D-02 | Media | CP-05 | Definir persistencia de borrador y reejecutar. |
| D-03 | Media | CP-13 | Probar validación de unidades en servicio/API. |
| D-04 | Baja | CP-18 | Mostrar validación explícita para cantidad cero. |
| D-05 | Alta | CP-19, CP-36 | Registrar autor de cada movimiento y verificar historial. |
| D-06 | Media | CP-20 | Registrar saldo previo, nuevo saldo y diferencia auditable. |
| D-07 | Alta | CP-33 | Definir política de reversión/merma e implementar o verificar anulación trazable. |

- Se identificó consistencia del inventario en escenarios observados, no una certificación de concurrencia bajo carga.
- Quedó pendiente cerrar CP-34, CP-35, CP-37, CP-38 y CP-39 con evidencia verificable.
- Quedó pendiente verificar o corregir los fallidos y bloqueados, reejecutar los casos y actualizar los anexos sin inventar resultados.
- Quedó pendiente formalizar la encuesta de aceptación, verificar el objetivo específico 3 y sustentar el objetivo específico 4 mediante mediciones.
- Se mantuvo la redacción en pasado para acciones realizadas y se identificaron explícitamente los trabajos que quedaron pendientes.

## Respaldo complementario en el equipo donde se ejecutó el prototipo

La copia local del servidor y sus datos no estuvieron disponibles desde esta sesión. El repositorio de código no respaldó automáticamente los volúmenes de PostgreSQL. Se recomendó completar un respaldo independiente del estado local antes de nuevas pruebas.

1. En la terminal del equipo servidor, inspeccionar la copia local con `git status --short --branch`, `git remote -v`, `git diff --stat` y `git log -1 --oneline`. No ejecutar comandos destructivos.
2. Verificar `docker compose ps` y las bases presentes. Conservar una copia previa a la carga y generar un nuevo volcado de cada base que corresponda, en una carpeta privada fuera del repositorio.
3. Verificar la integridad de los volcados mediante `pg_restore --list`, conservar fecha y tamaño y probar restauración únicamente en una base nueva y separada.
4. Descargar y preservar el último informe integrado, Excel corregido, las capturas y las evidencias originales en el respaldo privado.
5. Revisar los cambios de código antes de agregarlos explícitamente a Git. Excluir dependencias, compilados, respaldos, secretos, archivos .env y datos personales o comerciales. Sincronizar con el commit remoto antes de enviar un nuevo commit; no utilizar force-push.
6. Si se decide versionar los archivos privados, utilizar un repositorio con acceso restringido o una solución privada autorizada. No publicar las credenciales ni los volcados en este repositorio público.

Este punto de control registró el estado documental y técnico recuperado; no modificó los resultados de pruebas, el código de la aplicación ni el contenido de las bases.


## Actualización de cierre del respaldo técnico

- Se sincronizaron con la rama main los cambios del frontend para acceso desde la red local (203afce), la configuración CORS del backend (29c4628) y los archivos de dependencias npm (38bdca7). Se verificó en GitHub la presencia de los tres commits y del punto de control documental.
- Se comprobó que PostgreSQL 16 estaba en ejecución y saludable y que coexistían las bases original y de pruebas.
- Se generaron dos volcados en formato personalizado de PostgreSQL, fuera del repositorio público: base original (33 KB) y base de pruebas (35 KB). Se configuraron permisos privados de archivo.
- Se informó la finalización de la comprobación de lectura de ambos archivos con pg_restore sin conexión a una base de datos. No se realizó una restauración integral sobre una instancia nueva ni se subieron los volcados al repositorio público.
- Las copias .bak y un lockfile raíz sin seguimiento se conservaron localmente y no se incorporaron al historial público. Los documentos académicos y comerciales originales se mantuvieron por separado.

El punto de control se mantuvo como respaldo documental del estado de validación, con sus resultados y pendientes originales, sin afirmar que las incidencias hubieran sido corregidas.
