# G3 · Producto 2 · Propuesta técnica y económica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y económica |
| Usuario de GitHub del autor | @joanvargas130204 |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **A** (asumida: el instructor no asignó variante; la declaro como supuesto del ejercicio) |
| Caso de estudio (nombre del proyecto de mi fork) | CoffeeCol, tienda web de café especial del Huila |
| Fecha de la última actualización | 2026-12-04 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

Parámetros de la variante A: 60 usuarios, 15 concurrentes, 1 sede, 99,0 % de disponibilidad mensual, tope de $45.000.000 el primer año, IVA 19 % al final (Anexo D) y TRM de $4.000. Total de la propuesta v1.0: $35.004.771 con IVA el primer año.

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| B1 Comparativo | Fichas A2 y condiciones A5 del Producto 1 (`../G3-P1-coffeecol/`) | Usé las fichas como requisitos que debe cumplir cada alternativa |
| B2 Presupuesto | A6 del Producto 1 y SRS 3.2 | Partí de los mismos 13 ítems de esfuerzo y de la misma tarifa; agregué riesgos, contingencia, margen, flujo a 36 meses y trazabilidad a nodos |
| B3 Propuesta | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-coffeecol/diagramas/despliegue.mmd` y A5 | Adapté el diagrama de despliegue de la fase de arquitectura (de XAMPP local a VPS con nodos N1 a N6) |
| B4 Guion | Cifras de B2 y B3 | Convertí el resumen de la propuesta en un guion de 10 minutos con propósito de negociación |
| B6 Contrato y ANS | SRS (RNF-001, RNF-008 a RNF-010) y A4/A5 | Tomé la licencia de A4 y los RPO y RTO de A5 |

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| B1 | Dos categorías (VPS: 4 alternativas; tableta: 3), matriz de 5 criterios que suman 100 %, TCO a 36 meses | Criterio C1 |
| B2 | Hoja con 275 fórmulas: 12 rubros en 6 categorías, directo o indirecto, único o recurrente, contingencia por valor esperado, IVA, margen y tope | Criterio C2 |
| B3 | Propuesta de 6 páginas y 12 secciones, diagrama propio, matriz de 8 riesgos, EDT de 12 tareas con ruta crítica calculada (59 días) | Criterio C3 |
| B4 | Guion de 10 diapositivas con objetivo, posición ideal y mínima, BATNA y 5 objeciones | Criterio C4 |
| B5 | **Pendiente**: la reunión de validación con una contraparte distinta del autor aún no se ha realizado; el acta se sube solo cuando ocurra | Criterio C5 |
| B6 | 13 elementos de contrato, 8 requisitos de los TdR y 4 métricas de ANS con valor, ventana, fuente y compensación | Criterio C6 |
| B7 | **Pendiente**: versión 1.1 con control de cambios después de la reunión | Criterio C7 |

## 4. Enlaces a los entregables

### Solo Producto 2

- [x] B1. Comparativo de proveedores: [B1-comparativo-proveedores.md](B1-comparativo-proveedores.md) y [B1-comparativo-proveedores.xlsx](B1-comparativo-proveedores.xlsx)
- [x] B2. Presupuesto de software y hardware: [B2-presupuesto.xlsx](B2-presupuesto.xlsx)
- [x] B3. Propuesta técnica v1.0: [B3-propuesta-tecnica.md](B3-propuesta-tecnica.md) · [PDF](B3-propuesta-tecnica.pdf) · [DOCX](B3-propuesta-tecnica.docx) · diagrama: [B3-diagrama-despliegue.png](B3-diagrama-despliegue.png)
- [x] B4. Guion de presentación y negociación: [B4-guion-negociacion.md](B4-guion-negociacion.md)
- [ ] B5. Acta de validación con contraparte: pendiente
- [x] B6. Contrato, matriz de requisitos y ANS: [B6-contrato-y-ans.md](B6-contrato-y-ans.md)
- [ ] B7. Propuesta v1.1 con control de cambios: pendiente

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P2] Categorías comparadas / alternativas por categoría | 2 / 4 y 3 |
| [P2] Criterios de la matriz (suman 100 %) | 5 y 5 |
| [P2] Categorías de costo / contingencia como suma de valores esperados | 6 / sí (8.4 %) |
| [P2] Páginas de la propuesta / secciones | 6 / 12 |
| [P2] Riesgos en la matriz / tareas en la EDT | 8 / 12 |
| [P2] Elementos de contrato / requisitos en la matriz / métricas de ANS | 13 / 8 / 4 |
| [P2] Sugerencias clasificadas en el acta / ajustes antes y después | pendiente |
| Mis hojas de cálculo usan fórmulas | sí (B1: 92; B2: 275; recalculadas sin errores) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| 2026-12-03 | Comparé proveedores, armé el presupuesto con fórmulas, redacté la propuesta con su diagrama y la EDT, el guion de negociación y el contrato con ANS; corregí la fuente del ítem E12 | `7f2e2c2`, `b372e47`, `d7f74d5`, `bf733fe`, `9896a43` y el commit del README |
| 2026-12-04 | Aclaré que 115 req/s es capacidad frente a 50 exigidas (B3) y declaré las resoluciones de pantalla sin verificar (B1) | `96d477b`, `1701ac6` |

Regla: commits en al menos 2 días distintos entre la publicación de la guía (sábado 21 de noviembre de 2026) y la entrega, con un mínimo de 3 commits por producto.

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Vultr, precios: https://www.vultr.com/pricing/#cloud-compute · copias: https://docs.vultr.com/support/platform/billing/how-much-does-it-cost-to-enable-automatic-backups · instantáneas: https://docs.vultr.com/support/platform/billing/does-vultr-charge-for-stored-snapshots | 2026-12-03 | B1 y B2 (VPS) |
| DigitalOcean, Droplets y copias: https://www.digitalocean.com/pricing/droplets · https://docs.digitalocean.com/products/backups/details/pricing/ | 2026-12-03 | B1 (alternativa) |
| AWS Lightsail: https://aws.amazon.com/lightsail/pricing/ | 2026-12-03 | B1 (alternativa) |
| Alkosto, tablets Samsung, Redmi y Lenovo: enlaces completos en `B1-comparativo-proveedores.md` | 2026-12-03 | B1 y B2 (hardware); precios de campaña, se confirman al comprar |
| Namecheap, dominio .com: https://www.namecheap.com/domains/registration/gtld/com/ · Firebase: https://firebase.google.com/pricing | 2026-12-03 | B2 (dominio y autenticación) |
| Ley 1581 de 2012: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981 · Decreto 1074 de 2015: https://cancilleria.gov.co/sites/default/files/Normograma/docs/pdf/decreto_1074_2015_pr026.pdf | 2026-12-03 | B3 sección 11 y B6 cláusula 8 |
| Ley 527 de 1999: https://funcionpublica.gov.co/eva/gestornormativo/norma.php?i=4276 · Ley 1273 de 2009: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492 · Ley 23 de 1982: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431 · Decisión 351 de 1993: https://cancilleria.gov.co/normograma/compilacion/docs/decision_comisioncandina_dec351.htm | 2026-12-03 | B3 sección 11 |
| Ciclo de vida de MariaDB: https://endoflife.ai/article-mariadb-eol.html | 2026-12-03 | Decisión de usar MariaDB 11.4 LTS (B3 sección 4) |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Claude (Anthropic) | Buscar precios y normas; redactar los documentos; generar las hojas de cálculo con fórmulas; calcular la ruta crítica; dibujar el diagrama | B1, B2, B3, B4 y B6 | Abrí las fuentes con su fecha; recalculé las hojas con LibreOffice (sin errores); comprobé que las cifras de B1, B2, B3, B4 y B6 y del Producto 1 coincidieran |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso CoffeeCol, el SRS y el código son trabajo del equipo (el código está en el repositorio de @estiben08); los documentos, cálculos y redacción de esta carpeta son míos y usan la variante A.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: @joanvargas130204 · Fecha: 2026-12-04
