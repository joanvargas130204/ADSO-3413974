# B1 · Análisis comparativo de proveedores (variante A)

**Fecha de consulta de todos los precios y especificaciones:** 2026-12-03. **Moneda:** COP sin IVA (Anexo D); los dólares se convierten a TRM $4.000. **Cálculos vivos:** `B1-comparativo-proveedores.xlsx` (hojas `VPS` y `Tablets`; 92 fórmulas).

Todas las alternativas se comparan contra **las mismas fichas del Producto 1**: FT-IN-01 (VPS: ≥ 2 vCPU, ≥ 4 GiB, ≥ 80 GB, ≥ 3 TB de transferencia, copia diaria) y FT-HW-01 (tablet: ≥ 10,5 pulgadas, ≥ 1920 × 1200, ≥ 4 GB de RAM, ≥ 128 GB, Wi-Fi, ≥ 12 meses de garantía), con la cantidad de A5: 1 servidor y 4 tablets. Las siete alternativas cumplen las fichas (fila «¿Cumple?» de cada hoja).

## Categoría 1 · Servidor virtual (hosting en la nube)

### Evidencia de cada alternativa

| Alternativa | Especificación y precio | Evidencia (enlace) | Consulta |
|---|---|---|---|
| Vultr Cloud Compute High Performance (AMD) | 2 vCPU, 4 GB, 100 GB, 5 TB; USD 24,00 al mes; copias automáticas +20 %; instantánea USD 0,05 por GB al mes | https://www.vultr.com/pricing/#cloud-compute · https://docs.vultr.com/support/platform/billing/how-much-does-it-cost-to-enable-automatic-backups · https://docs.vultr.com/support/platform/billing/does-vultr-charge-for-stored-snapshots | 2026-12-03 |
| Vultr Cloud Compute Regular Performance | 2 vCPU, 4 GB, 80 GB, 3 TB; USD 20,00 al mes; copias +20 % (procesadores de generación anterior y SSD regulares según el proveedor) | https://www.vultr.com/pricing/#cloud-compute · https://www.vultr.com/products/regular-performance-compute/ | 2026-12-03 |
| DigitalOcean Droplet Basic (CPU regular) | 2 vCPU, 4 GiB, 80 GiB SSD, 4.000 GiB; USD 24,00 al mes; copias diarias +30 %; instantánea USD 0,06 por GB al mes | https://www.digitalocean.com/pricing/droplets · https://docs.digitalocean.com/products/backups/details/pricing/ | 2026-12-03 |
| AWS Lightsail General Purpose (IPv4 público) | 2 vCPU, 4 GB, 80 GB, 4 TB; USD 24 al mes; instantáneas manuales y automáticas USD 0,05 por GB al mes | https://aws.amazon.com/lightsail/pricing/ | 2026-12-03 |

Supuestos del TCO: copia diaria con 2 copias retenidas; en Lightsail se estiman 2 instantáneas de 80 GB como cota superior (USD 8.00 al mes) porque la frecuencia de las automáticas no se verificó; soporte propio de 6 h al mes a $30.000 (igual para todas); dominio igual para todas.

### Matriz ponderada (5 criterios, pesos 30 + 20 + 15 + 20 + 15 = 100 %)

| Criterio | Peso | Vultr HP | Vultr Regular | DigitalOcean | Lightsail | Cómo se puntúa |
|---|---|---|---|---|---|---|
| TCO a 36 meses | 30 % | 4,68 | 5,00 | 4,54 | 4,50 | 5 × TCO mínimo ÷ TCO de la alternativa |
| Disco | 20 % | 5,00 | 4,00 | 4,00 | 4,00 | 5 × GB ÷ máximo (100 GB) |
| Transferencia incluida | 15 % | 5,00 | 3,00 | 4,00 | 4,00 | 5 × TB ÷ máximo (5 TB) |
| Copia diaria nativa | 20 % | 5,00 | 5,00 | 5,00 | 4,00 | 5 si el proveedor documenta frecuencia diaria; 4 si no se verificó |
| Costo de instantánea adicional | 15 % | 5,00 | 5,00 | 4,17 | 5,00 | 5 × precio mínimo ÷ precio |
| **Puntaje ponderado** | **100 %** | **4,91** | **4,50** | **4,39** | **4,30** | |
| Posición | | 1 | 2 | 3 | 4 | |

### TCO a 36 meses (recomendada y mejor descartada)

| Rubro | Recomendada: Vultr HP | Mejor descartada: Vultr Regular |
|---|---|---|
| Cuota mensual con copias (USD) | 28.80 | 24.00 |
| Suscripción 36 meses | $4.147.200 | $3.456.000 |
| Licencias (sistema libre, TLS gratuito) | $0 | $0 |
| Soporte propio 36 meses (6 h × 36 × $30.000) | $6.480.000 | $6.480.000 |
| Dominio 3 años | $335.520 | $335.520 |
| Capacitación (incluida en E13 del presupuesto) | $0 | $0 |
| **TCO 36 meses** | **$10.962.720** | **$10.271.520** |

### Recomendación y por qué se descartó lo demás

Se recomienda **Vultr High Performance**: es la mejor posición ponderada (4,91 de 5) porque ofrece más disco (100 GB) y más transferencia (5 TB) que las demás por la misma cuota base de USD 24 que DigitalOcean y Lightsail, y sus copias automáticas cuestan 20 % frente a 30 % en DigitalOcean.

- **Vultr Regular (mejor descartada):** su TCO es $691.200 menor a 36 meses (6.7 % menos), pero tiene 80 GB, 3 TB (el mínimo de la ficha) y hardware de generación anterior; con el crecimiento de 2 GB al año de A5 aún cabría, pero deja menos margen ante el pico de carga. Si el cliente prioriza ahorro sobre margen, es la alternativa de reserva.
- **DigitalOcean:** cuota con copias diarias $124.800 al mes frente a $115.200; menos disco y menos transferencia por el mismo precio base.
- **Lightsail:** mayor TCO estimado y frecuencia de instantáneas no verificada.

## Categoría 2 · Tableta de punto de atención

### Evidencia de cada alternativa

| Alternativa | Especificación y precio publicado | Evidencia (enlace) | Consulta |
|---|---|---|---|
| Samsung Galaxy Tab A11+ 11" | 8 GB, 256 GB, Wi-Fi, 1920 × 1200, garantía 12 meses; $809.930 | https://www.alkosto.com/tablet-samsung-11-pulgadas-tab-a11-256gb-wifi-gris/p/8806097886808 | 2026-12-03 |
| Xiaomi Redmi Pad 2 11" | 4 GB, 128 GB, Wi-Fi, 2,5K (2560 × 1600), garantía 12 meses; $749.030 | https://www.alkosto.com/tablet-redmi-11-pulgadas-pad-2-128gb-wifi-gris/p/6932554444525 | 2026-12-03 |
| Lenovo Idea Tab 11" | 8 GB, 128 GB, Wi-Fi, 2,5K (2560 × 1600); $949.070; la garantía no aparece en la ficha del comercio | https://www.alkosto.com/tablet-lenovo-11-pulgadas-idea-tab-8gb-128gb-wifi-gris/p/198157015135 | 2026-12-03 |

Los precios son de campaña (el comercio muestra descuentos sobre un precio de lista) y la página no los entregó en texto completo en mi consulta de la ficha; los tomé de la información publicada por el comercio en los resultados de búsqueda del 2026-12-03. Deben confirmarse al comprar. Las resoluciones de pantalla (Samsung 1920 × 1200; Redmi y Lenovo 2560 × 1600) no pude confirmarlas en la ficha completa del comercio; son datos a verificar antes de comprar y afectan solo el criterio «Pantalla» de la matriz.

### Matriz ponderada (5 criterios, pesos 30 + 20 + 15 + 15 + 20 = 100 %)

| Criterio | Peso | Samsung A11+ | Redmi Pad 2 | Lenovo Idea Tab | Cómo se puntúa |
|---|---|---|---|---|---|
| TCO a 36 meses | 30 % | 4,65 | 5,00 | 4,01 | 5 × TCO mínimo ÷ TCO |
| RAM | 20 % | 5,00 | 2,50 | 5,00 | 5 × GB ÷ 8 GB |
| Almacenamiento | 15 % | 5,00 | 2,50 | 2,50 | 5 × GB ÷ 256 GB |
| Pantalla | 15 % | 2,81 | 5,00 | 5,00 | 5 × píxeles ÷ máximo |
| Garantía | 20 % | 5,00 | 5,00 | 4,00 | 5 si 12 meses visibles; 4 si no se ve |
| **Puntaje ponderado** | **100 %** | **4,57** | **4,12** | **4,13** | |
| Posición | | 1 | 3 | 2 | |

### TCO a 36 meses (recomendada y mejor descartada)

| Rubro (4 tablets) | Recomendada: Samsung A11+ | Mejor descartada: Lenovo Idea Tab |
|---|---|---|
| Adquisición | $3.239.720 | $3.796.280 |
| Fundas y protectores ($60.000 c/u) | $240.000 | $240.000 |
| Licencias (Android incluido) | $0 | $0 |
| Soporte: reposición esperada (10 %) | $347.972 | $403.628 |
| Operación (energía) | Despreciable, excluida | Despreciable, excluida |
| Capacitación | Incluida en E13 | Incluida en E13 |
| **TCO 36 meses** | **$3.827.692** | **$4.439.908** |

### Recomendación y por qué se descartó lo demás

Se recomienda la **Samsung Galaxy Tab A11+**: tiene la mejor posición ponderada (4,57 de 5) por combinar 8 GB de RAM y 256 GB con un precio intermedio y garantía de 12 meses visible.

- **Lenovo Idea Tab (mejor descartada por puntaje):** cuesta $612.216 más a 36 meses, y su garantía no se ve en la ficha del comercio.
- **Redmi Pad 2:** es la más barata ($3.559.732 de TCO) pero con 4 GB de RAM y 128 GB, el mínimo de la ficha; una sola aplicación web pesada en el panel de administración dejaría poco margen.

## Coherencia con el resto de entregables

Las cuotas y precios recomendados son los mismos de A6 y del presupuesto B2: VPS $115.200 al mes, tablets $809.930 c/u × 4. Si cambia la alternativa recomendada, cambian A4, A6, B2 y B3.
