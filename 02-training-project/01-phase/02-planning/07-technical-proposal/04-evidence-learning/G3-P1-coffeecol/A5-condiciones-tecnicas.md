# A5 · Estimación de condiciones técnicas (variante A)

**Variante:** A · 60 usuarios totales · 15 concurrentes en pico · 1 sede · 99,0 % de disponibilidad mensual · tope $45.000.000 el primer año. El instructor no asignó una variante a cada aprendiz; elegí la A por ajuste con el proyecto (una sola sede, catálogo de 25 a 120 productos) y la declaro como supuesto del ejercicio.

Los valores de CoffeeCol salen del SRS (RNF-001 a RNF-004, RNF-009, RNF-010); los demás se calculan con la fórmula indicada. Los supuestos que no vienen del SRS ni de la variante están marcados como **(S)**.

| N.º | Parámetro | Valor | Fórmula o supuesto | Ficha con la que es coherente |
|---|---|---|---|---|
| 1 | Usuarios totales y concurrentes | 60 y 15 usuarios | Anexo A de la variante A; relación concurrentes/totales = 15/60 = 25 % | FT-SW-01 |
| 2 | Procesos PHP simultáneos y memoria | 23 procesos; 2,85 GiB de 4 GiB (71 % de uso) | procesos = ⌈concurrentes × 1,5⌉ = ⌈15 × 1,5⌉ = 23 **(S: factor 1,5 por ráfagas)**; memoria = 23 × 60 MB **(S)** + 1,0 GiB MariaDB **(S)** + 0,5 GiB sistema **(S)** | FT-IN-01 (4 GiB) |
| 3 | Capacidad de atención | 115 req/s frente a 50 req/s exigidos (RNF-004) | req/s = procesos ÷ tiempo de servicio = 23 ÷ 0,2 s **(S: 0,2 s por petición)**; holgura = 2,3 veces | FT-SW-01 |
| 4 | Almacenamiento inicial y crecimiento anual | Inicial ≈ 13,0 GB; crecimiento ≈ 2,05 GB/año; ocupación a 3 años ≈ 19,1 GB de 100 GB | pedidos/año = 60 × 2 × 52 = 6.240 **(S: 2 pedidos por usuario por semana)** × 5 KB = 30 MB; imágenes nuevas 40 × 0,4 MB = 16 MB; registros del servidor 2 GB/año **(S)** | FT-IN-01 (≥ 80 GB) |
| 5 | Ancho de banda | Pico ≈ 60 Mb/s; tráfico mensual ≈ 3,6 GB | pico = 50 req/s × 150 KB × 8 = 60 Mb/s **(S: 150 KB por petición)**; mensual = 60 usuarios × 20 sesiones × 3 MB **(S)** = 3,6 GB, frente a ≥ 3 TB incluidos | FT-IN-01 |
| 6 | Disponibilidad objetivo | 99,0 % mensual = máximo 432 min (7,2 h) de caída al mes | minutos = 30 días × 24 h × 60 min × (1 − 0,99) = 432 | FT-SW-01, FT-IN-01 |
| 7 | Tiempos de respuesta | Catálogo < 3 s; carrito < 200 ms; dashboard ≤ 4 s con 10.000 registros | Tomados tal cual de RNF-001, RNF-002 y RNF-003 | FT-SW-01 |
| 8 | RPO y RTO de las copias | RPO = 24 h; RTO = 4 h | Copia automática diaria del proveedor (RPO = intervalo de copia); RTO = restaurar la instancia completa y validar las 15 tablas **(S: 4 h)**. Pierde como máximo un día de pedidos | FT-IN-01 |
| 9 | Puestos de atención y tablets | 3 puestos → 4 tablets | tablets = ⌈3 × (1 + 10 %)⌉ = 4 (una de reserva) | FT-HW-01 |

## Cómo se verifica cada parámetro

- Parámetros 2 a 5: prueba de carga con 15 usuarios virtuales durante 10 minutos y lectura de `free -m`, `df -h` y del contador de transferencia del panel del proveedor.
- Parámetro 6: monitor externo de disponibilidad con sondeo cada 5 minutos y reporte mensual.
- Parámetro 7: medición con las herramientas de desarrollo del navegador (percentil 95 de 100 cargas).
- Parámetro 8: simulacro semestral de restauración con cronómetro.
