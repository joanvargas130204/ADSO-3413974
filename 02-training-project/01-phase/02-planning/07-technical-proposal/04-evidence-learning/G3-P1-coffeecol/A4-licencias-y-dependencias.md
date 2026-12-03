# A4 · Dimensionamiento de licencias e inventario de dependencias (variante A)

Fecha de consulta de las fuentes: 2026-12-03. Cantidades calculadas con los parámetros de la variante A (60 usuarios, 15 concurrentes, 1 sede). Los costos son los de la hoja `A6-estimacion-economica.xlsx` (hoja `Costos`).

## 1. Componentes licenciados

| N.º | Componente | Tipo de licencia | Modelo de cobro | Cantidad (fórmula) | Costo 12 m | Costo 36 m | Obligación de cumplimiento | Fuente |
|---|---|---|---|---|---|---|---|---|
| 1 | Sistema operativo: Ubuntu Server 24.04 LTS | Software libre (cada paquete con su licencia, mayoritariamente GPL); la marca Ubuntu es de Canonical | Gratuita | 1 servidor = sedes × 1 | $0 | $0 | No usar la marca UBUNTU en una redistribución modificada sin permiso escrito; usarlo internamente es libre | https://canonical.com/legal/intellectual-property-policy |
| 2 | Servidor web: Apache HTTP Server 2.4 | Apache License 2.0 | Gratuita | 1 = servidores | $0 | $0 | Si se redistribuye: incluir la licencia y los avisos NOTICE y marcar los archivos modificados | https://www.apache.org/licenses/LICENSE-2.0 |
| 3 | Lenguaje: PHP 8.x | BSD-3-Clause (PHP License v4, permisiva) | Gratuita | 1 = servidores | $0 | $0 | Conservar el aviso de copyright y el descargo al redistribuir | https://www.php.net/license/ |
| 4 | Base de datos: MariaDB Server 11.4 LTS (el SRS usa 10.4) | GPL versión 2 (sin «cualquier versión posterior»); copyleft | Gratuita | 1 = servidores | $0 | $0 | CoffeeCol lo usa como servicio por red y no lo modifica ni lo redistribuye: el copyleft no alcanza el código propio. Si se redistribuyera un MariaDB modificado, habría que publicar sus fuentes | https://github.com/MariaDB/server (consulta 2026-12-03) |
| 5 | Identidad: Firebase Authentication | Servicio con términos del proveedor | Capa gratuita hasta 50.000 usuarios activos al mes | ⌈60 × (1 + 20 %)⌉ = 72 usuarios activos (margen de crecimiento 20 %) | $0 | $0 | Aceptar términos del proveedor; informar la transferencia de datos en la política (Ley 1581) | https://firebase.google.com/pricing (consulta 2026-12-03) |
| 6 | Hosting: VPS 2 vCPU, 4 GB, 100 GB NVMe con copias automáticas (Vultr High Performance) | Suscripción de servicio | Mensual (USD 24,00 + 20 % de copias = USD 28,80 al mes) | 1 servidor × 12 meses; × 36 meses | $1.382.400 | $4.147.200 | Términos de servicio del proveedor; pagar a tiempo para no perder el servidor | https://docs.vultr.com/support/platform/billing/how-much-does-it-cost-to-enable-automatic-backups |
| 7 | Dominio .com | Registro anual | Anual (USD 27,96 el primer año, Namecheap) | 1 dominio | $111.840 | $335.520 (renovación supuesta igual) | Mantener vigente el registro y los datos de contacto | https://www.namecheap.com/domains/registration/gtld/com/ (consulta 2026-12-03) |
| 8 | Certificado TLS (Let's Encrypt) | Servicio de una autoridad de certificación sin ánimo de lucro | Gratuito | 1 certificado por dominio | $0 | $0 | Renovación automática; aceptar el acuerdo de suscriptor | https://letsencrypt.org/about/ |
| 9 | Interfaz: Bootstrap 5.3 (CDN) | MIT | Gratuita | 1 = aplicación | $0 | $0 | Conservar el aviso de copyright de la licencia | https://github.com/twbs/bootstrap/blob/main/LICENSE (2026-12-03) |
| 10 | Gráficos: Chart.js 4 (CDN) | MIT | Gratuita | 1 = aplicación | $0 | $0 | Conservar el aviso de copyright de la licencia | https://github.com/chartjs/Chart.js/blob/master/LICENSE.md (2026-12-03) |
| 11 | Control de versiones: Git y GitHub (repositorio público) | Plan gratuito | Gratuita | 1 repositorio por entregable | $0 | $0 | Supuesto sin cotización verificada: si el repositorio pasa a privado puede haber costo | — |

**Total de licencias y suscripciones de software (filas 1 a 5, 8 a 11):** $0 en 12 y 36 meses. Los únicos costos recurrentes de este bloque son el hosting y el dominio (filas 6 y 7), que la hoja A6 cuenta en «Nube y operación».

**Alerta de ciclo de vida (mantenibilidad):** MariaDB 10.4 dejó de recibir mantenimiento el 18 de junio de 2024; la serie 10.11 LTS se mantiene hasta febrero de 2028 y la 11.4 LTS hasta el 29 de mayo de 2029 (https://endoflife.ai/article-mariadb-eol.html, consulta 2026-12-03). Por eso la propuesta instala 11.4 LTS y reserva horas de migración y pruebas en el módulo E12 de A6. Para cubrir los 36 meses completos habría que pasar a una serie posterior antes de mayo de 2029; queda como tarea de mantenimiento del mes 30.

## 2. Inventario de dependencias del código (Composer)

Fuente: `composer.json` y `composer.lock` del repositorio del equipo (consultados el 2026-12-03). El proyecto declara **5 dependencias directas** y el archivo de bloqueo resuelve **37 paquetes** en total. Todas tienen licencia permisiva.

| Paquete | Versión | Licencia | Tipo | Obligación |
|---|---|---|---|---|
| `brick/math` | 0.14.8 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `fig/http-message-util` | 1.1.5 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `firebase/php-jwt` | v7.0.5 | BSD-3-Clause | Directa | Conservar aviso, lista de condiciones y descargo; no usar el nombre del autor para promocionar |
| `google/auth` | v1.50.2 | Apache-2.0 | Transitiva | Conservar licencia y avisos NOTICE; indicar archivos modificados |
| `google/cloud-core` | v1.53.1 | Apache-2.0 | Transitiva | Conservar licencia y avisos NOTICE; indicar archivos modificados |
| `google/cloud-storage` | v1.38.0 | Apache-2.0 | Transitiva | Conservar licencia y avisos NOTICE; indicar archivos modificados |
| `graham-campbell/result-type` | v1.1.4 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `guzzlehttp/guzzle` | 7.9.3 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `guzzlehttp/promises` | 1.5.3 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `guzzlehttp/psr7` | 2.11.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `kreait/clock` | 1.2 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `kreait/firebase-php` | 5.26.0 | MIT | Directa | Conservar el aviso de copyright y la licencia |
| `kreait/firebase-tokens` | 1.17.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `lcobucci/clock` | 2.3.0 | MIT | Directa | Conservar el aviso de copyright y la licencia |
| `lcobucci/jwt` | 4.2.0 | BSD-3-Clause | Directa | Conservar aviso, lista de condiciones y descargo; no usar el nombre del autor para promocionar |
| `monolog/monolog` | 3.10.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `mtdowling/jmespath.php` | 2.8.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `phpoption/phpoption` | 1.9.5 | Apache-2.0 | Transitiva | Conservar licencia y avisos NOTICE; indicar archivos modificados |
| `psr/cache` | 3.0.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `psr/clock` | 1.0.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `psr/http-client` | 1.0.3 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `psr/http-factory` | 1.1.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `psr/http-message` | 1.1 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `psr/log` | 3.0.2 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `psr/simple-cache` | 1.0.1 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `ralouphie/getallheaders` | 3.0.3 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `ramsey/collection` | 2.1.1 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `ramsey/uuid` | 4.9.2 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `riverline/multipart-parser` | 2.2.2 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `rize/uri-template` | 0.4.2 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `stella-maris/clock` | 0.1.7 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `symfony/deprecation-contracts` | v3.7.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `symfony/polyfill-ctype` | v1.37.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `symfony/polyfill-mbstring` | v1.38.2 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `symfony/polyfill-php80` | v1.37.0 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `symfony/polyfill-php81` | v1.38.1 | MIT | Transitiva | Conservar el aviso de copyright y la licencia |
| `vlucas/phpdotenv` | v5.6.3 | BSD-3-Clause | Directa | Conservar aviso, lista de condiciones y descargo; no usar el nombre del autor para promocionar |

**Resumen por licencia:** MIT 30 paquetes; BSD-3-Clause 3; Apache-2.0 4.

**Alertas de compatibilidad:**

1. No hay licencias copyleft entre las dependencias: ninguna obliga a publicar el código propio.
2. Las cuatro dependencias Apache-2.0 (`google/auth`, `google/cloud-core`, `google/cloud-storage`, `phpoption/phpoption`) son compatibles con una licencia propietaria o MIT; serían incompatibles únicamente si se eligiera GPL versión 2 para el código propio. Es una razón para no elegir GPLv2.
3. `kreait/firebase-php` está fijada en la versión 5.26 en `composer.json`; antes del despliegue se debe revisar en Packagist si esa línea sigue con mantenimiento (no lo verifiqué en esta consulta).
4. El reemplazo de una librería por otra se costea como horas × tarifa ($30.000 por hora, A6); por ejemplo, 16 horas = $480.000.

## 3. Decisión sobre la licencia del software propio

**Decisión:** el código de CoffeeCol se entrega al cliente con una **licencia de uso comercial propietaria, perpetua, no exclusiva e intransferible para 1 sede**, con entrega del código fuente. Los autores conservan la titularidad patrimonial y el derecho moral; si el cliente quiere titularidad, se negocia una cesión por escrito con precio aparte.

**Justificación:**

- La Ley 23 de 1982 y la Decisión Andina 351 protegen el programa y su documentación como obra; sin contrato escrito, el cliente no podría modificarlo ni transferirlo (A3, referentes 2 y 3).
- Ninguna dependencia obliga a publicar el código propio (inventario anterior), así que la elección es libre.
- Una licencia propietaria permite reutilizar los módulos en otros clientes de café, que es el interés comercial del equipo; la alternativa MIT facilitaría la difusión pero permitiría que el cliente revenda el software.
- **Alternativa descartada:** GPLv2, por incompatibilidad con las dependencias Apache-2.0 y porque obliga a publicar cualquier versión que se redistribuya.

**Efecto en el presupuesto:** ninguno en licencias (costo $0); la cesión de titularidad, si el cliente la pidiera, sería un cambio de alcance a cotizar.
