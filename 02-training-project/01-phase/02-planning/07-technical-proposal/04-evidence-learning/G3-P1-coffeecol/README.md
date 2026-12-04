# G3 · Producto 1 · Especificaciones técnicas · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P1 Especificaciones técnicas |
| Usuario de GitHub del autor | @joanvargas130204 |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **A** (asumida: el instructor no asignó variante; la elegí por ajuste con el proyecto, una sola sede y 60 usuarios, y la declaro como supuesto del ejercicio) |
| Caso de estudio (nombre del proyecto de mi fork) | CoffeeCol, tienda web de café especial del Huila |
| Fecha de la última actualización | 2026-12-04 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

Parámetros de la variante A usados en todos los cálculos: 60 usuarios totales, 15 concurrentes en pico, 1 sede, 99.0 % de disponibilidad mensual, tope de $45.000.000 el primer año, IVA 19 % al final (Anexo D) y TRM de $4.000 por dólar.

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| A1 Formato de ficha | No existe un formato previo en mi fork; punto de partida: la estructura de requisitos medibles del SRS (`02-training-project/01-phase/01-analysis/02-requirements/04-evidence-learning/SRS_CoffeeCol_IEEE830_SENA_ADSO.docx`) | Construí el formato de 17 campos y lo basé en ISO/IEC 25010:2023 |
| A2 Fichas técnicas | SRS (RNF-001 a RNF-004, RNF-009, RNF-010, RNF-011, RNF-015) y `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-coffeecol/06-despliegue.md` | Convertí requisitos no funcionales y los nodos de despliegue en características con valor, unidad y método de verificación; agregué las cantidades de la variante A |
| A3 Referentes | `03-execute/14-week/02-optional-activity/CoffeeCol_Normativa.docx` (normas internas) y RNF-016 y RNF-017 del SRS | Separé las reglas internas (sección 3 de A3) de la normatividad legal, que construí desde cero con fuentes oficiales |
| A4 Licencias e inventario | `composer.json` y `composer.lock` del código de CoffeeCol del equipo (repositorio de @estiben08, consultado el 2026-12-03); SRS 3.1.3 (tecnologías) | Inventarié los 37 paquetes con su licencia y agregué la tabla de 11 componentes, las alertas y la decisión de licencia propia |
| A5 Condiciones técnicas | RNF del SRS | Calculé cada parámetro con fórmula a partir de la variante A |
| A6 Estimación económica | Los 10 módulos funcionales del SRS (sección 3.2) | Tomé cada módulo como ítem de esfuerzo (13 ítems con pruebas, despliegue y capacitación) y le puse tres puntos de horas, tarifa y costos recurrentes |

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| A1 | Formato propio de 17 campos; regla de «valor, unidad y método» | Criterio C1: 12 o más campos con método de verificación |
| A2 | Cuatro fichas con 8 características cada una, sin marca como requisito | Criterio C2: 6 o más características medibles; 2 de software o servicio y 2 de hardware o infraestructura |
| A3 | Tabla de 6 referentes con enlace y fecha de consulta; correspondencia con ISO/IEC 25010 | Criterio C3: cuatro referentes obligatorios más opcionales |
| A4 | 11 componentes con cantidad por fórmula, inventario de 37 dependencias, alerta de ciclo de vida de MariaDB 10.4 y decisión de licencia propia | Criterio C4. Cambio concreto frente al SRS: recomendar MariaDB 11.4 LTS en lugar de 10.4, porque 10.4 dejó de tener mantenimiento en junio de 2024 |
| A5 | Nueve parámetros con fórmula o supuesto marcado | Criterio C5 |
| A6 | Hoja de cálculo con 95 fórmulas vivas, método de tres puntos, rango de error y supuestos | Criterio C6 |

## 4. Enlaces a los entregables

### Solo Producto 1

- [x] A1. Formato de ficha técnica: [A1-formato-ficha-tecnica.md](A1-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 o más): [A2-fichas-tecnicas.md](A2-fichas-tecnicas.md)
- [x] A3. Referente técnico (4 referentes obligatorios con fecha y enlace de verificación; un quinto opcional): [A3-referentes-tecnicos.md](A3-referentes-tecnicos.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [A4-licencias-y-dependencias.md](A4-licencias-y-dependencias.md)
- [x] A5. Estimación de condiciones técnicas (5 o más parámetros): [A5-condiciones-tecnicas.md](A5-condiciones-tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (hoja de cálculo con fórmulas): [A6-estimacion-economica.xlsx](A6-estimacion-economica.xlsx)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | 4 / 8 |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | 6 / sí |
| [P1] Componentes de licencias / dependencias inventariadas | 11 / 37 |
| [P2] No aplica a este producto | — |
| Mis hojas de cálculo usan fórmulas | sí (95 fórmulas; recalculadas sin errores) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| 2026-12-03 | Leí la rúbrica, verifiqué normas, licencias y precios; construí A1 a A6; agregué el ítem E13 (capacitación) para que A6 y el presupuesto del Producto 2 sumen lo mismo | `88f9c50`, `656e705`, `2c45023` y el commit de coherencia con el Producto 2 |
| 2026-12-04 | Corregí la coma decimal en A2 y A5 | `b96076c` |

Regla: commits en al menos 2 días distintos entre la publicación de la guía (sábado 21 de noviembre de 2026) y la entrega, con un mínimo de 3 commits por producto.

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Ley 1581 de 2012, Función Pública: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981 | 2026-12-03 | Referente 1 (A3) |
| Decreto 1074 de 2015 (capítulos 25 y 26), Cancillería: https://cancilleria.gov.co/sites/default/files/Normograma/docs/pdf/decreto_1074_2015_pr026.pdf | 2026-12-03 | Reglamentación de la Ley 1581 (A3) |
| Ley 23 de 1982, Función Pública: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431 | 2026-12-03 | Referente 2 (A3) |
| Decisión 351 de 1993, Cancillería: https://cancilleria.gov.co/normograma/compilacion/docs/decision_comisioncandina_dec351.htm | 2026-12-03 | Referente 3 (A3) |
| ISO/IEC 25010:2023, ISO: https://www.iso.org/standard/78176.html | 2026-12-03 | Estándar técnico (A1, A3) |
| Ley 1273 de 2009, Función Pública: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492 | 2026-12-03 | Referente opcional (A3) |
| Ley 527 de 1999, Función Pública: https://funcionpublica.gov.co/eva/gestornormativo/norma.php?i=4276 | 2026-12-03 | Referente complementario (A3) |
| Vultr, precios y copias automáticas: https://www.vultr.com/pricing/ y https://docs.vultr.com/support/platform/billing/how-much-does-it-cost-to-enable-automatic-backups | 2026-12-03 | Costo del VPS (A4, A6) |
| Licencias: https://www.apache.org/licenses/LICENSE-2.0 · https://www.php.net/license/ · https://github.com/MariaDB/server · https://canonical.com/legal/intellectual-property-policy · https://letsencrypt.org/about/ | 2026-12-03 | Tipo de licencia y obligaciones (A4) |
| Ciclo de vida de MariaDB: https://endoflife.ai/article-mariadb-eol.html | 2026-12-03 | Alerta de mantenibilidad (A4) |
| Alkosto, tablets: https://www.alkosto.com/tablet-samsung-11-pulgadas-tab-a11-256gb-wifi-gris/p/8806097886808 | 2026-12-03 | Precio de la tablet (A6); el precio es de campaña y se confirma al cotizar |
| Namecheap, dominio .com y Firebase, precios: https://www.namecheap.com/domains/registration/gtld/com/ · https://firebase.google.com/pricing | 2026-12-03 | Costos de dominio y autenticación (A4, A6) |

Las normas se consultan en portales oficiales o de compilación del Estado; los precios, en páginas públicas de proveedores con fecha de consulta.

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Claude (Anthropic) | Buscar y resumir normas, precios y licencias; redactar las fichas y tablas; generar la hoja de cálculo con fórmulas | A1 a A6 | Abrí cada fuente citada con su fecha; recalculé la hoja con LibreOffice (95 fórmulas, sin errores) y cotejé los totales con A4 y A5; revisé que las cifras de A2, A4, A5 y A6 coincidieran entre sí |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso CoffeeCol, el SRS y el código son trabajo del equipo (el código está en el repositorio de @estiben08); las fichas, cálculos y redacción de esta carpeta son míos y usan la variante A.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: @joanvargas130204 · Fecha: 2026-12-04
