# B6 · Contrato de servicios: lista de verificación, matriz de requisitos y ANS

**Documento base:** B3 v1.0 (se actualiza a v1.1 en B7). Los términos de referencia (TdR) usados son los requisitos del SRS y del enunciado de la variante A.

## 1. Lista de verificación de elementos del contrato

| N.º | Elemento | ¿Incluido? | Sección o cláusula |
|---|---|---|---|
| 1 | Partes (cliente y proveedor, identificados por rol) | Sí | Cláusula 1 |
| 2 | Objeto y alcance (10 módulos, VPS, 4 tablets) | Sí | Cláusula 2 · B3 §3 |
| 3 | Precio y forma de pago (total $35.004.771 con IVA; 50/30/20) | Sí | Cláusula 3 · B2 · B4 |
| 4 | Plazo y cronograma (59 días hábiles) | Sí | Cláusula 4 · B3 §8 |
| 5 | Entregables y criterios de aceptación | Sí | Cláusula 5 |
| 6 | Acuerdos de nivel de servicio (ANS) y compensaciones | Sí | Cláusula 6 · §3 de este documento |
| 7 | Propiedad intelectual y licencia (perpetua, no exclusiva, 1 sede) | Sí | Cláusula 7 · A4 |
| 8 | Protección de datos personales (Ley 1581 de 2012) | Sí | Cláusula 8 |
| 9 | Confidencialidad | Sí | Cláusula 9 |
| 10 | Control de cambios | Sí | Cláusula 10 |
| 11 | Garantía y soporte (6 h al mes durante 12 meses) | Sí | Cláusula 11 |
| 12 | Terminación y causales | Sí | Cláusula 12 |
| 13 | Solución de controversias y ley aplicable (Colombia) | Sí | Cláusula 13 |

## 2. Matriz de requisitos de los TdR contra la propuesta

| N.º | Requisito (TdR) | Dónde se cumple | Evidencia |
|---|---|---|---|
| 1 | Tope presupuestal de $45.000.000 el primer año | Total $35.004.771 | B2, hoja Presupuesto |
| 2 | 60 usuarios con 15 concurrentes | 23 procesos PHP y VPS de 2 vCPU, 4 GB | A5 · B3 §5 |
| 3 | 1 sede | 4 tablets (3 puestos + reserva) | A5 · B1 |
| 4 | Disponibilidad 99,0 % mensual | ANS métrica 1 | §3 |
| 5 | Catálogo en menos de 3 s (RNF-001) | ANS métrica 2 | §3 |
| 6 | Copias y recuperación (RPO y RTO de la condición técnica A5) | N6 con RPO 24 h y RTO 4 h | B3 §4 · ANS métrica 3 |
| 7 | Cumplimiento de la Ley 1581 de 2012 | Cláusula 8 y tareas de T01 | B3 §11 |
| 8 | Presupuesto con contingencia, IVA y margen | Hoja Presupuesto | B2 |

## 3. Acuerdos de nivel de servicio (ANS)

| N.º | Métrica | Valor comprometido | Ventana de medición | Fuente de medición | Compensación si se incumple |
|---|---|---|---|---|---|
| 1 | Disponibilidad del sitio | ≥ 99,0 % (máximo 432 min de caída de un mes de 30 días) | Mes calendario, excluyendo mantenimientos avisados con 48 h | Monitoreo externo de la URL pública cada 5 minutos | Menor a 99,0 % y mayor o igual a 98,0 %: crédito de 2 h de soporte; menor a 98,0 %: crédito de 6 h (un mes de soporte, $180.000) |
| 2 | Tiempo de respuesta del catálogo | < 3 s en el 95 % de las cargas (RNF-001) | Prueba mensual con 15 usuarios simultáneos | Informe de la prueba de carga de T10 y repetición mensual | Corrección sin costo en 10 días hábiles; si persiste, crédito de 2 h |
| 3 | Recuperación ante fallos | RPO ≤ 24 h y RTO ≤ 4 h | Prueba de restauración cada trimestre | Acta de la prueba firmada por ambas partes | Repetir la prueba en 15 días y crédito de 2 h por trimestre incumplido |
| 4 | Atención de incidentes críticos | Primera respuesta en ≤ 2 h hábiles | Horario hábil, lunes a viernes | Registro de solicitudes (correo o tablero) | Crédito de 1 h por incidente atendido tarde |

**Tope de compensaciones:** el crédito acumulado no excede el valor del soporte mensual ($180.000) por mes.

## 4. Cláusulas clave (resumen)

- **Cláusula 6 (ANS):** aplica la tabla de la sección 3 y se informa mensualmente.
- **Cláusula 8 (datos personales):** el cliente es responsable del tratamiento y el proveedor actúa como encargado; se publica política y autorización según la Ley 1581 de 2012.
- **Cláusula 10 (cambios):** todo cambio se registra con fecha, descripción, impacto en horas y en el precio, y requiere aprobación escrita del cliente.
