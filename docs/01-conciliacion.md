# 01 · ¿Cuánto debía llegar al banco?

**Borrador de producto · Datos ficticios en pesos colombianos**

## Problema que queremos validar

Al cerrar la semana, la persona que lleva las cuentas de una tienda compara el reporte de ventas de su pasarela con el extracto bancario. Un abono menor que la venta puede explicarse por una comisión. Queremos que pueda revisar primero las diferencias que siguen sin explicación.

Suponemos que esta tarea consume tiempo y que el comercio tiene una referencia común en ambos archivos. Ambas hipótesis requieren entrevistas. No hemos validado la disposición a pagar.

## Primer caso de uso

Como responsable del cierre, quiero comparar el dinero esperado con el recibido para saber qué movimiento investigar y por qué.

Para empezar, trabajamos con una venta liquidada y un abono por referencia dentro del mismo comercio y periodo cerrado. La comisión viene informada en el reporte. Usamos montos enteros en COP y sin otros descuentos en este ejemplo.

| Referencia | Venta | Comisión | Neto esperado | Abono | Diferencia | Resultado |
|---|---:|---:|---:|---:|---:|---|
| V-101 | 100.000 | 3.000 | 97.000 | 97.000 | 0 | Conciliada |
| V-102 | 100.000 | 3.000 | 97.000 | 95.000 | −2.000 | Revisar |
| V-103 | 100.000 | 3.000 | 97.000 | Sin registro | Sin calcular | Sin abono identificado |

## Reglas de la primera versión

1. Busca una coincidencia única por comercio, moneda y referencia. Una coincidencia solo por importe es insuficiente.
2. Neto esperado = venta − comisión informada.
3. Diferencia = abono recibido − neto esperado. Un valor negativo indica que llegó menos de lo esperado. Uno positivo indica que llegó más.
4. Solo marca como conciliada una coincidencia única con diferencia cero. Si falta el abono, conserva su ausencia. Si hay varias coincidencias, marca la referencia para revisión sin elegir una arbitrariamente.
5. Conserva los importes originales. Una diferencia por sí sola no demuestra la causa.

## Primer criterio de aceptación

**Dado** que la venta V-102 es de 100.000 y su comisión es de 3.000,  
**cuando** encontramos un único abono V-102 de 95.000,  
**entonces** mostramos un neto esperado de 97.000, una diferencia de −2.000 y el estado «Revisar».

Más adelante este ejemplo será una prueba automatizada de la función de TypeScript. Empezaremos con datos en memoria. Los archivos CSV, los abonos agrupados, los reversos y la interfaz vendrán después.

## Práctica acompañada

Añade una fila V-104 con venta de 80.000, comisión de 2.000 y abono de 79.000. Usa la misma convención de signos. Como guía, primero descuenta la comisión de la venta y luego compara lo recibido con ese resultado.

## Conversación con un posible usuario

«Cuéntame cómo resolviste el último cierre que no cuadró. ¿Qué documentos comparaste y cuánto tardaste?»

Confirma si el banco deposita cada venta por separado o agrupa varias. Si predominan los lotes, revisaremos la unidad de conciliación antes de diseñar la base de datos. No solicites datos bancarios reales.
