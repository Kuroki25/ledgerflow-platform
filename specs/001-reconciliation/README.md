# Conciliación individual · borrador 01

Objetivo: explicar por qué una venta de un periodo cerrado queda conciliada o necesita revisión. Datos sintéticos. [Contexto](../../docs/01-conciliacion.md).

## Alcance propuesto

Una venta por referencia y un abono esperado en el mismo comercio y moneda. Importes en COP enteros. Los abonos por lote requieren otra regla, pendiente de validar con comercios. Conservar filas originales y motivos. Sin escrituras en sistemas bancarios.

## Orden de decisión

1. Marcar las filas con referencia ausente o vacía tras quitar espacios exteriores como MISSING_REFERENCE. No emparejar dos campos vacíos. No deducir una referencia del importe.
2. Agrupar las filas válidas por comercio, moneda y referencia recortada, respetando mayúsculas y ceros iniciales. Si hay más de una venta o más de un abono dentro de la clave, marcar AMBIGUOUS_MATCH y conservar los identificadores candidatos. No elegir el primero ni sumarlos.
3. Una venta sin candidato queda en NO_DEPOSIT. Un abono sin venta queda en NO_SALE. En estos casos y los anteriores la diferencia es null.
4. Solo con una venta y un abono calcular neto = venta − comisión y diferencia = recibido − neto. Cero da MATCHED. Otro valor da AMOUNT_MISMATCH.

## Ejemplos de aceptación

Venta de 100000 COP y comisión de 3000 COP. Cada fila es un escenario independiente.

| Caso | Referencia de venta | Abonos (referencia e importe) | Resultado de la venta | Diferencia |
|---|---|---|---|---|
| A | V-102 | V-102 97000 | MATCHED | 0 |
| B | V-102 | V-102 95000 | AMOUNT_MISMATCH | -2000 |
| C | V-102 | Ninguno | NO_DEPOSIT | null |
| D | V-102 | V-102 97000 y V-102 95000 | AMBIGUOUS_MATCH | null |
| E | vacía | vacía 97000 | MISSING_REFERENCE | null |
| F | V-102 | V-102 97000 de otro comercio | NO_DEPOSIT | null |

## Primera prueba automática propuesta

Dado el caso D, ejecutar con ambos órdenes de abonos. En ambos resultados exigir AMBIGUOUS_MATCH, diferencia null y los mismos dos identificadores candidatos sin importar su orden. Ningún candidato se debe marcar conciliado.

## Pendiente de validación

¿La referencia del proveedor se conserva en el extracto? ¿Identifica una venta o un lote de liquidación? Revisar el supuesto antes de fijar el diseño de persistencia.
