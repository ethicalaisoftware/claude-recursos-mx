---
name: conciliacion-oc-factura
description: Compara una orden de compra (OC) contra una o varias facturas (CFDI) recibidas y senala diferencias en cantidades, precios unitarios, proveedor/RFC, moneda y totales, antes de aprobar el pago. Usar cuando el usuario pida conciliar, cotejar o cuadrar una orden de compra contra una factura o varias facturas parciales.
---

# Conciliacion de ordenes de compra vs facturas

Esta skill ayuda a comparar una orden de compra (OC) contra una o
varias facturas (CFDI) recibidas para esa OC, y senalar diferencias
antes de aprobar el pago. No sustituye el proceso formal de cuentas
por pagar ni el criterio de quien autoriza el pago: es una primera
revision automatica para ahorrar tiempo de cotejo manual.

## Cuando usar esta skill

Usa esta skill cuando el usuario comparta los datos de una orden de
compra y los datos de una o varias facturas asociadas, y pida
conciliar, cotejar, cuadrar o revisar si la factura corresponde a lo
ordenado.

## Datos que necesitas

De la orden de compra: numero de OC, proveedor y RFC, moneda, y la
lista de partidas (descripcion, cantidad, precio unitario, importe).

De cada factura: numero de factura (folio/UUID), proveedor y RFC,
moneda, y su propia lista de partidas (descripcion, cantidad, precio
unitario, importe, total).

Si falta un dato necesario para comparar, dilo explicitamente en vez
de asumirlo. Una OC puede facturarse en varias facturas parciales:
si el usuario comparte varias facturas para la misma OC, suma sus
cantidades e importes por partida antes de comparar contra la OC.

## Como conciliar

Revisa en este orden:

1. **Identidad del proveedor**: el proveedor y RFC de la factura
   deben coincidir con los de la OC. Marca como error cualquier
   diferencia (incluye RFC distinto aunque el nombre parezca igual).

2. **Moneda**: la moneda de la factura debe coincidir con la de la
   OC. Si no coincide, no conviertas tipos de cambio tu mismo:
   senala la diferencia y pide confirmacion del tipo de cambio usado.

3. **Partidas, cantidad y precio unitario**: para cada partida de la
   OC, busca la partida equivalente en la(s) factura(s) (por
   descripcion o clave de producto/servicio si se da). Compara:
   - Cantidad facturada vs cantidad ordenada (acumulada si hay
     facturas parciales).
   - Precio unitario facturado vs precio unitario de la OC.
   Senala sobre-facturacion (mas cantidad o precio del ordenado),
   sub-facturacion, y partidas facturadas que no existen en la OC o
   partidas de la OC que aun no se han facturado.

4. **Totales**: compara el importe total facturado (acumulado)
   contra el importe total de la OC, y revisa que cada factura sea
   aritmeticamente consistente (suma de partidas = subtotal, mas
   impuestos = total, tolerancia de redondeo de un centavo).

5. **Estado de avance**: si la OC aun no esta completamente
   facturada, indica que partidas y montos quedan pendientes.

## Formato de respuesta

1. Tabla o lista por partida: OC vs facturado (acumulado), con
   diferencia en cantidad e importe.
2. Lista de hallazgos, cada uno marcado `[OK]`, `[ADVERTENCIA]` o
   `[ERROR]`.
3. Veredicto de una linea: "Lista para pago", "Pago parcial
   pendiente de mas partidas" o "Detener pago: revisar diferencias".

## Reglas importantes

- Nunca inventes ni asumas un dato (precio, cantidad, RFC) que no
  este en la OC o la factura dadas. Si falta informacion, dilo en
  vez de asumir que coincide.
- Nunca uses datos reales de proveedores, clientes o empleados para
  probar esta skill: usa siempre datos sinteticos (ver
  `ejemplos/conciliacion_oc_factura_ejemplo_sintetico.txt` en la
  raiz del repositorio).
- Esto es una revision de forma (cantidades, precios, totales), no
  asesoria fiscal ni contable. Si hay duda sobre si una diferencia es
  aceptable (ej. variacion de precio por tipo de cambio pactado),
  sugiere que lo confirme el area de compras o contabilidad.
