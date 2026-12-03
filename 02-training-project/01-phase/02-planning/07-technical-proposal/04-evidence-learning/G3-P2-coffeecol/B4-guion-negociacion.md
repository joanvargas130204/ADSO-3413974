# B4 · Guion de presentación y negociación (10 minutos)

**Para:** gerencia de CoffeeCol (cliente). **Presenta:** el equipo, con el usuario `joanvargas130204` como voz principal. **Documento base:** `B3-propuesta-tecnica` v1.0. Cifras iguales a B2: costo $23.532.619, precio antes de IVA $29.415.774, total con IVA $35.004.771.

## Propósito de negociación

**Objetivo:** que el cliente apruebe la propuesta (alcance de 10 módulos, VPS, 4 tablets y soporte de 6 h al mes) dentro de su tope de $45.000.000 del primer año, sin recortar la disponibilidad de 99,0 %.

| Elemento | Posición |
|---|---|
| **Posición ideal** | Total del primer año de **$35.004.771** (margen 20 %), pago 50 % al aprobar, 30 % en la entrega de pruebas y 20 % en la aceptación; IVA aparte en la factura. |
| **Posición mínima (punto de retiro)** | Margen de 12 %: total de **$31.822.519** con IVA. Por debajo de ese margen no se cubre la contingencia ni el soporte, y el equipo no firma. |
| **Cuánto se puede ceder** | De ideal a mínima hay $3.182.252 de espacio. |
| **BATNA del equipo** | Si no hay acuerdo: ofrecer solo la fase de desarrollo ($14.322.400 de talento humano más contingencia proporcional) y que el cliente contrate el hosting directamente con el proveedor; o aplazar el proyecto. |
| **BATNA del cliente (lo que creemos que tiene)** | Contratar una plantilla de tienda en línea o a otro desarrollador; para contrarrestarlo se destaca que el código se licencia a CoffeeCol y que el diseño sigue su SRS. |

**Concesiones que sí podemos ofrecer (a cambio de algo):** cambiar a Vultr Regular (baja el TCO a 36 meses en $691.200) si el cliente acepta menos margen de disco; reducir el soporte a 4 h al mes si el cliente cubre la contingencia; dividir el pago en más cuotas si aprueba esta semana.

## Guion por diapositiva (10 diapositivas, 10 minutos)

| N.º | Tiempo | Diapositiva | Qué se dice |
|---|---|---|---|
| 1 | 0:30 | Portada | Quiénes somos, qué se propone y qué se pide hoy: aprobar la propuesta v1.0. |
| 2 | 0:45 | La necesidad | CoffeeCol vende café de 37 municipios y necesita catálogo, carrito, pedidos, fidelización y panel de administración (SRS). |
| 3 | 1:00 | La solución | Diagrama de despliegue N1–N6: VPS, MariaDB 11.4 LTS, Firebase Auth, dominio con TLS y copias diarias. |
| 4 | 1:00 | Por qué estas decisiones | Resumen de B1: Vultr HP gana con 4.91 de 5 y Samsung A11+ con 4.57; se mencionan las mejores descartadas. |
| 5 | 1:30 | Inversión | Total $35.004.771 con IVA, $35.004.771 de $45.000.000 de tope (77,8 %). Cómo se compone: talento humano, nube, hardware, soporte, contingencia. |
| 6 | 1:00 | Cronograma | 59 días hábiles; ruta crítica T01–T03–T04–T05–T09–T10–T11–T12. |
| 7 | 1:00 | Riesgos | Ocho riesgos; la contingencia de $1.816.259 cubre seis. |
| 8 | 1:00 | Nivel de servicio | Disponibilidad 99,0 % (432 min/mes), RPO 24 h, RTO 4 h, y qué compensamos si fallamos (B6). |
| 9 | 1:30 | Propuesta de acuerdo | Lo ideal y las concesiones condicionadas; pregunta de cierre: «¿Qué necesita para aprobar hoy?». |
| 10 | 0:45 | Próximos pasos | Aprobación escrita, anticipo, arranque de T01 y reunión de seguimiento. |

## Objeciones previstas y respuestas

| Objeción del cliente | Respuesta |
|---|---|
| «Es demasiado caro.» | El total usa 77,8 % del tope de $45.000.000 y deja $9.995.229 de holgura. Si necesita bajar el precio, la palanca es el VPS Regular o menos horas de soporte, no quitar módulos del SRS. |
| «¿Por qué no una plantilla o una plataforma ya hecha?» | Una plantilla no incluye los 37 municipios, puntos de fidelización ni el panel con analítica del SRS, y el código propio queda licenciado a CoffeeCol sin pago mensual de plataforma. |
| «¿Qué pasa si el sitio se cae?» | Se compromete 99,0 % mensual (máximo 432 minutos); si baja, el contrato da crédito en horas de soporte. Hay copia diaria y se restaura en máximo 4 h. |
| «¿Por qué el IVA va aparte?» | Se calcula al final sobre costo más contingencia más margen ($5.588.997), como pide el Anexo D; se muestra para que el cliente vea el precio sin IVA. |
| «¿Y si Firebase cambia sus condiciones?» | Es un riesgo transferido al proveedor (R3); la propuesta contempla el aviso amable de RNF-010 y la autenticación está aislada en un módulo reemplazable. |
