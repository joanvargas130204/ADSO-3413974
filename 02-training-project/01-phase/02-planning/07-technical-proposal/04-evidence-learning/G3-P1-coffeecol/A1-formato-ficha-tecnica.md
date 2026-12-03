# A1 · Formato de ficha técnica (plantilla propia)

**Autor:** @joanvargas130204 · **Versión:** 1.0 · **Fecha:** 2026-12-03 · **Caso:** CoffeeCol (tienda web de café especial del Huila)

## Estándar en que se basa

El formato toma como base (1) el modelo de calidad del producto de **ISO/IEC 25010:2023**, que agrupa la calidad en nueve características y sirve para especificar requisitos y criterios de aceptación (https://www.iso.org/standard/78176.html, consulta 2026-12-03); y (2) la forma de redactar requisitos medibles de **IEEE 830 / ISO/IEC/IEEE 29148** que ya usa el SRS de CoffeeCol. La regla del formato es que **toda característica lleva valor, unidad y método de verificación**; una característica sin los tres no es medible y no entra en la ficha.

## Campos de la plantilla (17)

| N.º | Campo | Qué se escribe | Obligatorio |
|---|---|---|---|
| 1 | Código de ficha | `FT-<tipo>-<n.º>`, por ejemplo FT-SW-01 | Sí |
| 2 | Nombre del componente | Nombre genérico, sin marca como requisito | Sí |
| 3 | Tipo | Software propio, servicio, hardware o infraestructura | Sí |
| 4 | Descripción y función | Para qué sirve en CoffeeCol, en una o dos frases | Sí |
| 5 | Característica | Nombre de la propiedad medible | Sí |
| 6 | Valor requerido | Número o condición exacta (≥, ≤, =) | Sí |
| 7 | Unidad | s, ms, GB, %, req/s, etc. | Sí |
| 8 | Método de verificación | Cómo se comprueba (prueba, medición, documento del proveedor) | Sí |
| 9 | Cantidad | Número de unidades, con la fórmula que la origina | Sí |
| 10 | Unidad de medida de la cantidad | Unidad, servidor, licencia, usuario, mes | Sí |
| 11 | Normas o estándares | Norma legal o técnica aplicable | Sí |
| 12 | Compatibilidad | Con qué otros componentes de la solución debe funcionar | Sí |
| 13 | Garantía y soporte | Duración y alcance | Sí |
| 14 | Obligaciones de licencia | Atribución, copyleft, términos de servicio | Sí |
| 15 | Trazabilidad | Requisito del SRS o parámetro de la variante de donde sale | Sí |
| 16 | Observaciones | Excepciones, marcas de referencia solo como ejemplo | No |
| 17 | Versión y fecha | Control de cambios de la ficha | Sí |

## Reglas de uso

1. Las características se escriben como tabla de seis columnas: **característica, valor, unidad, método de verificación, trazabilidad, observación**.
2. No se exige marca ni modelo. Si se nombra un producto, es como **ejemplo verificado** en el campo 16 y se justifica la compatibilidad.
3. Prohibidos los adjetivos sin medida («rápido», «robusto», «alta disponibilidad»); se reemplazan por un número y su unidad.
4. Cada valor debe salir del SRS, de la variante del escenario o de una fuente con fecha de consulta.
5. Las cuatro fichas de **A2** usan este mismo formato sin cambios.
