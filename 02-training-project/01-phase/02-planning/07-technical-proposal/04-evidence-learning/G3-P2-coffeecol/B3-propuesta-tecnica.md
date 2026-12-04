---
title: "Propuesta técnica y económica · CoffeeCol · versión 1.0"
---

**Versión:** 1.0 · **Fecha:** 2026-12-03 · **Autoría:** equipo CoffeeCol (ficha 3413974), elaborada por el usuario de GitHub `joanvargas130204` · **Variante de trabajo:** A (60 usuarios, 15 concurrentes, 1 sede, disponibilidad 99,0 % mensual, tope de $45.000.000 el primer año). El instructor no asignó una variante; el equipo adoptó la A como supuesto y así queda declarado en este documento.

## 1. Resumen ejecutivo

Proponemos entregar la tienda en línea de CoffeeCol (10 módulos del SRS) sobre un servidor virtual **Vultr High Performance** con Apache, PHP 8.x y MariaDB 11.4 LTS, autenticación con Firebase y cuatro tablets Samsung para el punto de atención. El precio de venta del primer año es **$35.004.771 con IVA** ($29.415.774 antes de IVA), un 77,8 % del tope de $45.000.000, con $9.995.229 de holgura. El desarrollo toma **59 días hábiles** de calendario de proyecto y la disponibilidad comprometida es de 99,0 % mensual (máximo 432 minutos de caída al mes).

## 2. Contexto y necesidad

CoffeeCol vende café de 37 municipios productores y necesita un sitio con catálogo, carrito, pedidos, fidelización y un panel de administración. El alcance técnico sale del SRS del proyecto (módulos 3.2.1 a 3.2.10 y requisitos no funcionales RNF-001 a RNF-017) y de las fichas técnicas del Producto 1 (A2), que esta propuesta no contradice.

## 3. Alcance

**Incluye:** desarrollo de los 10 módulos, pruebas, migración de la base de datos, despliegue en el VPS, copias automáticas, dominio con TLS, cuatro tablets con fundas, capacitación y soporte de 6 h al mes durante 12 meses.

**No incluye:** contenido comercial (fotos, textos), pasarela de pagos con comisiones, campañas de mercadeo ni más de 1 sede o más de 60 usuarios (eso cambiaría A5, B1 y B2).


```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## 4. Solución técnica

La figura 1 es el diagrama de despliegue propio de esta propuesta, adaptado del diagrama de despliegue del Producto 2 de la fase de arquitectura (G2-P1): se pasó de un servidor local XAMPP a un VPS, se separaron los nodos de dominio, TLS y copias, y se subió MariaDB de 10.4 (sin soporte desde junio de 2024) a 11.4 LTS. Los nodos N1 a N6 son los mismos de la columna «Nodo o componente» de B2.

![Figura 1. Diagrama de despliegue con nodos N1 a N6 y protocolos](B3-diagrama-despliegue.png)

| Enlace | Protocolo y puerto | Función |
|-----|---------------|---------------|
| N1 → N2 | HTTPS 443, JSON | Consumo de la API REST |
| N1 → N4 | HTTPS 443 | Inicio de sesión con Firebase |
| N2 → N3 | TCP 3306, PDO, solo localhost | Consultas a la base de datos |
| N2 → N4 | HTTPS 443 | Verificación de identidad |
| N5 → N2 | DNS y HTTPS 443 | Nombre de dominio y certificado |
| N2 → N6 | Instantánea diaria del proveedor | Respaldo con RPO 24 h |

## 5. Dimensionamiento (condiciones técnicas de A5)

23 procesos PHP simultáneos, capacidad de 115 peticiones por segundo frente a las 50 exigidas por RNF-004, 13 GB de datos al inicio con crecimiento de 2,05 GB al año, 60 Mb/s de ancho de banda en el pico, caída máxima de 432 minutos al mes, RPO de 24 h y RTO de 4 h, y cuatro tablets (tres puestos más 10 % de reserva, redondeado hacia arriba). El VPS de 2 vCPU, 4 GB y 100 GB cubre estas cifras con holgura de disco.

## 6. Alternativas y decisiones (resumen de B1)

Se compararon cuatro VPS y tres tablets con cinco criterios cada categoría (pesos que suman 100 %). **VPS:** gana Vultr High Performance (4,91 de 5; TCO a 36 meses $10.962.720); la mejor descartada es Vultr Regular (4,50; $10.271.520), más barata pero con menos disco, menos transferencia y hardware anterior. **Tablet:** gana Samsung Galaxy Tab A11+ (4,57; TCO $3.827.692); la mejor descartada es Lenovo Idea Tab (4,13; $4.439.908). Evidencia y fechas de consulta en `B1-comparativo-proveedores.md`.

## 7. Presupuesto (resumen de B2)

| Categoría | Año 1 (COP) | 36 meses (COP) |
|---|---|---|
| Talento humano | $14.322.400 | $14.322.400 |
| Licencias de software | $0 | $0 |
| Hardware | $3.479.720 | $3.479.720 |
| Nube y operación | $1.494.240 | $4.482.720 |
| Capacitación y soporte | $2.420.000 | $6.740.000 |
| Contingencia | $1.816.259 | $1.816.259 |

Desarrollo: 434 h esperadas por el método de tres puntos (desviación combinada 19,48 h; rango de ±2σ entre 395 y 473 h) a $30.000 por hora (supuesto del autor), más 12 % de gestión. Subtotal sin contingencia: $21.716.360; contingencia: $1.816.259 (8,4 % del subtotal, suma de valores esperados de los riesgos cubiertos, dentro del rango de 5 a 15 %); costo total: $23.532.619; margen del 20 % sobre el precio (precio = costo ÷ (1 − margen)): $29.415.774; IVA del 19 % al final: $5.588.997; **total del primer año: $35.004.771**. Dólares a TRM $4.000. A 36 meses el total es $45.876.135 (el tope aplica al primer año).


```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## 8. EDT, cronograma y ruta crítica

Duración en días hábiles = horas esperadas ÷ 6 h por día, redondeado hacia arriba, con trabajo en paralelo entre integrantes cuando no hay dependencia. ES/EF: inicio y fin más temprano; la holgura es LS − ES.

| Id | Tarea | Ítems | h | Días | Predec. | ES | EF | Holg | Crít |
|-------|--------------------|-------|-------|------|----------|-----|-----|------|------|
| T01 | Seguridad y autenticación (Firebase + JWT) | E05 | 37,3 | 7 | — | 0 | 7 | 0 | Sí |
| T02 | Landing y mapa de 37 municipios | E01 | 25,3 | 5 | — | 0 | 5 | 33 | No |
| T03 | Catálogo y navegación | E02 | 37,3 | 7 | T01 | 7 | 14 | 0 | Sí |
| T04 | Carrito persistente | E03 | 37,3 | 7 | T03 | 14 | 21 | 0 | Sí |
| T05 | Checkout y pedidos | E04 | 49,3 | 9 | T04 | 21 | 30 | 0 | Sí |
| T06 | Perfil y favoritos | E06+E07 | 38,0 | 7 | T01,T03 | 14 | 21 | 13 | No |
| T07 | Puntos y fidelización | E08 | 37,3 | 7 | T05,T06 | 30 | 37 | 4 | No |
| T08 | Contacto y captación de caficultores | E09 | 12,7 | 3 | T02 | 5 | 8 | 33 | No |
| T09 | Administración y analítica | E10 | 62,7 | 11 | T05 | 30 | 41 | 0 | Sí |
| T10 | Pruebas y aseguramiento de calidad | E11 | 50,7 | 9 | T07,T08,T09 | 41 | 50 | 0 | Sí |
| T11 | Despliegue, migración de BD y copias | E12 | 37,3 | 7 | T10 | 50 | 57 | 0 | Sí |
| T12 | Capacitación y manual de usuario | E13 | 8,7 | 2 | T11 | 57 | 59 | 0 | Sí |

**Ruta crítica:** T01 → T03 → T04 → T05 → T09 → T10 → T11 → T12, con duración total de **59 días hábiles**. Las tareas T02 y T08 tienen 33 días de holgura y T06 tiene 13; T07 tiene 4, de modo que un retraso mayor a 4 días en Puntos y fidelización sí alarga el proyecto.

## 9. Riesgos

| Id | Riesgo | Prob. | Impacto (COP) | Valor esperado (COP) | Respuesta | Responsable |
|------|----------------|-------|-------------|-------------|-----------|-----------|
| R1 | Subestimación de esfuerzo de desarrollo | 30 % | $2.400.000 | $720.000 | Mitigar | Líder técnico |
| R2 | Migración de MariaDB 10.4 a 11.4 con incompatibilidades | 20 % | $1.200.000 | $240.000 | Mitigar | Responsable de datos |
| R3 | Interrupción o cambio de términos de Firebase Auth | 10 % | $1.800.000 | $180.000 | Transferir/Aceptar | Líder técnico |
| R4 | Daño o pérdida de una tablet | 15 % | $809.930 | $121.490 | Aceptar con reserva | Cliente |
| R5 | Pérdida de datos sin restauración exitosa | 5 % | $6.000.000 | $300.000 | Mitigar | Responsable de datos |
| R6 | Variación de la TRM por encima de $4.000 | 40 % | $149.424 | $59.770 | Aceptar con reserva | Gerente del proyecto |
| R7 | Reclamo por incumplimiento de la Ley 1581 | 10 % | $3.000.000 | $300.000 | Evitar | Responsable legal |
| R8 | Indisponibilidad del equipo de desarrollo | 25 % | $1.500.000 | $375.000 | Mitigar | Gerente del proyecto |

La contingencia ($1.816.259) reserva los valores esperados de R1, R2, R4, R5, R6 y R8. R3 se transfiere al proveedor y se maneja con el aviso de RNF-010; R7 se evita con las tareas de cumplimiento incluidas en T01. Detalle en la hoja `Riesgos` de B2.


```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## 10. Calidad y acuerdos de nivel de servicio

Disponibilidad mensual de 99,0 %, tiempos de respuesta del catálogo menores a 3 s (RNF-001), RPO de 24 h y RTO de 4 h. Cada métrica tiene valor, ventana, fuente de medición y compensación en `B6-contrato-y-ans.md`.

## 11. Normatividad y licencias

La aplicación trata datos personales de clientes, por lo que aplican la Ley 1581 de 2012 (protección de datos personales) y su decreto único reglamentario compilado en el Decreto 1074 de 2015; la Ley 527 de 1999 (mensajes de datos y comercio electrónico); la Ley 1273 de 2009 (delitos informáticos) y, para la titularidad del software, la Ley 23 de 1982 y la Decisión Andina 351 de 1993. El software de base (Linux, Apache, PHP, MariaDB) es libre; Firebase Auth opera en plan gratuito hasta 50.000 usuarios activos al mes; el código se licencia al cliente de forma perpetua, no exclusiva y para una sede (decisión de A4).

## 12. Supuestos, condiciones y aceptación

1. Variante A adoptada por el equipo; si el instructor asigna otra, se rehace A5, B1 y B2.
2. Tarifa de $30.000 por hora, gestión de 12 % y margen de 20 % son supuestos del autor.
3. Precios de proveedores consultados el 2026-12-03; los de tablets son de campaña y se confirman al comprar.
4. El precio de la tablet se trata como base y no se le suma IVA dos veces.
5. Validez de la oferta: 30 días desde la fecha de este documento.
6. Aceptación: el cliente aprueba por escrito la versión vigente, y los cambios después de esa aprobación pasan por control de cambios.
