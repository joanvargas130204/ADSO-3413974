# A2 · Fichas técnicas diligenciadas (formato A1)

Cuatro fichas: dos de software o servicio (la primera es el software propio) y dos de hardware o infraestructura. Todas con ocho características medibles (mínimo exigido: 6). Precios y características de terceros con fecha de consulta 2026-12-03.

---

## FT-SW-01 · Tienda web CoffeeCol (software propio)

| Campo | Valor |
|---|---|
| Tipo | Software propio (aplicación web con API REST de tres capas) |
| Descripción y función | Catálogo, carrito persistente, checkout, puntos de fidelización y panel administrativo para vender café especial del Huila |
| Cantidad | 1 instalación (= 1 sede) |
| Normas o estándares | Ley 1581 de 2012; Ley 527 de 1999; Ley 23 de 1982; Decisión Andina 351 de 1993; ISO/IEC 25010:2023 |
| Compatibilidad | Navegadores Chrome, Edge, Firefox y Safari en sus dos últimas versiones (RNF-015); pantallas desde 360 px (RNF-011) |
| Garantía y soporte | 90 días de corrección de defectos sin costo; soporte mensual de 6 h |
| Obligaciones de licencia | Código propio bajo la licencia decidida en A4; 37 dependencias de Composer con licencia permisiva (atribución) |
| Versión y fecha | 1.0 · 2026-12-03 |

| Característica | Valor | Unidad | Método de verificación | Trazabilidad | Observación |
|---|---|---|---|---|---|
| Usuarios concurrentes soportados | 15 | usuarios | Prueba de carga con 15 usuarios virtuales, 10 min | Variante A | Pico |
| Usuarios registrados | 60 | usuarios | Conteo en la tabla de usuarios | Variante A | |
| Carga del catálogo | < 3,0 (percentil 95) | s | Herramientas del navegador, 100 cargas | RNF-001 | Conexión estándar |
| Operación del carrito | < 200 | ms | Medición en la consola del navegador | RNF-002 | Subtotal y cantidad |
| Cálculo del dashboard | ≤ 4,0 con 10.000 registros | s | Prueba con datos de prueba sembrados | RNF-003 | |
| Peticiones por segundo | ≥ 50 sin pérdida de transacciones | req/s | Prueba de carga y revisión de pedidos creados | RNF-004 | Se estima 115 req/s (A5) |
| Disponibilidad mensual | ≥ 99.0 | % | Monitor externo, reporte mensual | Variante A | Máx. 432 min de caída |
| Atomicidad de pedidos y canje de puntos | 100 | % de operaciones en transacción | Revisión de código y prueba de fallo a mitad de operación | RNF-009 | `beginTransaction` y `commit` |

---

## FT-SW-02 · Servicio de autenticación de identidades (ejemplo: Firebase Authentication)

| Campo | Valor |
|---|---|
| Tipo | Servicio en la nube (identidad como servicio) |
| Descripción y función | Inicio de sesión de compradores con Google y enlace mágico; la API valida el token |
| Cantidad | 60 usuarios activos al mes (fórmula: usuarios totales × 1) |
| Normas o estándares | OAuth 2.0 / OpenID Connect; Ley 1581 de 2012 (transferencia de datos al proveedor) |
| Compatibilidad | Librería `kreait/firebase-php` 5.26 y `firebase/php-jwt` 7.x del proyecto |
| Garantía y soporte | Términos de servicio del proveedor; sin SLA contratado en la capa gratuita |
| Obligaciones de licencia | Aceptar los términos del proveedor; informar la transferencia en la política de datos |
| Versión y fecha | 1.0 · 2026-12-03 |

| Característica | Valor | Unidad | Método de verificación | Trazabilidad | Observación |
|---|---|---|---|---|---|
| Usuarios activos mensuales incluidos sin costo | ≥ 50.000 | usuarios | Página de precios del proveedor, consulta 2026-12-03 | Variante A | Uso previsto 0.12 % |
| Usuarios activos mensuales previstos | 60 | usuarios | Panel de autenticación del proveedor | Variante A | |
| Costo mensual previsto | 0 | COP | Factura del proveedor | A6 | |
| Tiempo de inicio de sesión | ≤ 2,0 (percentil 95) | s | Cronómetro en 50 inicios de sesión de prueba | RNF-001 | Sin contar la red del usuario |
| Comportamiento ante caída del servicio | Catálogo sigue navegable y se muestra aviso | sí/no | Prueba desconectando la validación | RNF-010 | |
| Validación del token en el servidor | 100 de las rutas de administración | % de rutas | Revisión de rutas bajo `/api/admin/` | RNF-005 | JWT HS256 |
| Método de acceso | Google y enlace por correo | n.º de métodos | Prueba funcional | SRS 3.2.5 | |
| Datos personales almacenados fuera del servidor propio | Solo identificador, correo y nombre | n.º de campos | Revisión del esquema | RNF-016 | Minimización |

---

## FT-IN-01 · Servidor virtual privado (VPS) de aplicación y base de datos

| Campo | Valor |
|---|---|
| Tipo | Infraestructura en la nube |
| Descripción y función | Aloja Apache, PHP y MariaDB de CoffeeCol; recibe el tráfico HTTPS |
| Cantidad | 1 servidor (fórmula: 1 por sede) |
| Normas o estándares | ISO/IEC 25010:2023 (eficiencia de desempeño, fiabilidad); Ley 1581 de 2012 (seguridad de la información) |
| Compatibilidad | Ubuntu Server 24.04 LTS, Apache 2.4, PHP 8.x, MariaDB 11.4 LTS |
| Garantía y soporte | Soporte del proveedor por tiquetes; soporte propio 6 h al mes |
| Obligaciones de licencia | Sistema operativo libre; términos de servicio del proveedor |
| Versión y fecha | 1.0 · 2026-12-03 |

| Característica | Valor | Unidad | Método de verificación | Trazabilidad | Observación |
|---|---|---|---|---|---|
| Procesadores virtuales | ≥ 2 | vCPU | `nproc` en el servidor | A5 par. 2 y 3 | |
| Memoria RAM | ≥ 4 | GiB | `free -h` | A5 par. 2 | Uso previsto 2.85 GiB |
| Almacenamiento SSD o NVMe | ≥ 80 | GB | `df -h` | A5 par. 4 | Ocupación a 3 años ≈ 19.1 GB |
| Transferencia mensual incluida | ≥ 3 | TB | Hoja de precios del proveedor | A5 par. 5 | Uso previsto 3.6 GB |
| Copias automáticas | Diarias, ≥ 2 copias retenidas | copias | Panel del proveedor | A5 par. 8 | RPO 24 h |
| Tiempo de restauración | ≤ 4 | h | Simulacro cronometrado | A5 par. 8 | RTO |
| Disponibilidad mensual medida | ≥ 99.0 | % | Monitor externo | Variante A | |
| Cifrado en tránsito | TLS 1.2 o superior | versión | Prueba de configuración TLS | RNF-016 | Certificado gratuito |

---

## FT-HW-01 · Tableta de punto de atención

| Campo | Valor |
|---|---|
| Tipo | Hardware |
| Descripción y función | Atender el panel administrativo (pedidos, inventario) en caja, barra y administración |
| Cantidad | 4 unidades (fórmula: ⌈3 puestos × (1 + 10 %)⌉) |
| Normas o estándares | Marcado CE o certificación equivalente exigida por la SIC para la venta en Colombia (verificar en la factura) |
| Compatibilidad | Navegador Chrome o equivalente con soporte de las dos últimas versiones; Wi-Fi del local |
| Garantía y soporte | ≥ 12 meses del fabricante o importador |
| Obligaciones de licencia | Sistema operativo del fabricante; sin costo adicional |
| Versión y fecha | 1.0 · 2026-12-03 |

| Característica | Valor | Unidad | Método de verificación | Trazabilidad | Observación |
|---|---|---|---|---|---|
| Tamaño de pantalla | ≥ 10,5 | pulgadas | Ficha del fabricante | RNF-011 | |
| Resolución | ≥ 1920 × 1200 | píxeles | Ficha del fabricante | RNF-011 | |
| Memoria RAM | ≥ 4 | GB | Ajustes del dispositivo | RNF-001 | |
| Almacenamiento interno | ≥ 128 | GB | Ajustes del dispositivo | A5 | |
| Conectividad | Wi-Fi 5 o superior | estándar | Ficha del fabricante | RNF-015 | |
| Garantía | ≥ 12 | meses | Factura y ficha del vendedor | A4 | |
| Autonomía de batería en uso continuo | ≥ 8 | h | Prueba de descarga con el panel abierto | Variante A | Ficha del vendedor declara ≈ 10 h |
| Cantidad de unidades | 4 | unidades | Acta de entrega | A5 par. 9 | |

Ejemplos de producto verificados para esta ficha (no son requisito): ver comparativo B1 del Producto 2.
