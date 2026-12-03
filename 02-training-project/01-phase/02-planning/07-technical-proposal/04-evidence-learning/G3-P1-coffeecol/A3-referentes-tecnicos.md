# A3 · Referentes técnicos con normatividad vigente

**Fecha de consulta de todas las fuentes:** 2026-12-03. Las normas se verificaron en portales oficiales o de compilación del Estado; lo que cito de cada norma lo leí en el enlace indicado. Esto es un análisis técnico del equipo, no asesoría jurídica.

## 1. Referentes legales y técnicos aplicables

| N.º | Norma o estándar | Qué exige | A qué parte del software aplica | Cómo se cumple | Cómo se verifica | Fecha y enlace |
|---|---|---|---|---|---|---|
| 1 | **Ley Estatutaria 1581 de 2012** (expedida el 17 de octubre de 2012; Diario Oficial 48.587) y su reglamentación: **Decreto 1074 de 2015**, que compila los Decretos 1377 de 2013 y 886 de 2014 | Principios del tratamiento de datos personales (art. 4); autorización previa, expresa e informada del titular (art. 9); restricción de datos sensibles (art. 6); deberes del responsable, entre ellos conservar la autorización y proteger la información (art. 17); Registro Nacional de Bases de Datos para los obligados (art. 25; Decreto 886 de 2014 y sus modificaciones, entre ellas el art. 2.2.2.26.1.2 del Decreto 1074) | Registro e inicio de sesión (SRS 3.2.5), perfil y direcciones (3.2.6), pedidos (3.2.4), formulario de contacto (3.2.9) | Casilla obligatoria de aceptación de la política de tratamiento (RNF-016); solo se guarda identificador, correo y nombre en el proveedor de identidad; política publicada en el sitio; no se piden datos sensibles; el cliente confirma con la SIC si su base debe inscribirse en el RNBD según el umbral vigente | Prueba funcional: el registro falla sin la casilla; revisión del esquema de la base de datos (15 tablas); revisión de la política | 2026-12-03 · https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981 · Decreto 1074 (capítulos 25 y 26): https://cancilleria.gov.co/sites/default/files/Normograma/docs/pdf/decreto_1074_2015_pr026.pdf · Ámbito del RNBD: https://www.funcionpublica.gov.co/eva/gestornormativo/norma_pdf.php?i=85039 |
| 2 | **Ley 23 de 1982** sobre derechos de autor (expedida el 28 de enero de 1982), con sus modificaciones (Ley 44 de 1993, Ley 1915 de 2018) | Los derechos de autor recaen sobre las obras científicas, literarias y artísticas (art. 2); facultades patrimoniales exclusivas de reproducir, comunicar y transformar (art. 12); derecho moral de paternidad e integridad (art. 30); la cesión de derechos patrimoniales debe constar por escrito (art. 183, verificar la redacción vigente) | Código fuente, base de datos, textos, imágenes y documentación de CoffeeCol | Los autores conservan el derecho moral; el uso por el cliente se otorga por contrato escrito (ver A4); las imágenes y textos de terceros se usan solo con autorización o licencia libre | Revisión del contrato (B6) y del inventario de activos con su licencia (A4) | 2026-12-03 · https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431 |
| 3 | **Decisión 351 de 1993** de la Comisión del Acuerdo de Cartagena, Régimen Común sobre Derecho de Autor y Derechos Conexos (17 de diciembre de 1993) | Define «programa de ordenador» como conjunto de instrucciones que incluye la documentación técnica y los manuales (art. 3); los programas de ordenador son obras protegidas (art. 4, literal l); derechos morales inalienables e irrenunciables (art. 11); la titularidad de obras por encargo o relación laboral se rige por la ley interna (arts. 9 y siguientes) | Todo el software y su documentación (manuales, SRS, diagramas) | La propuesta fija quién es el titular de cada entregable y qué licencia recibe el cliente; el manual de usuario se trata como parte del programa | Cláusula de propiedad intelectual en el contrato (B6) con titularidad y licencia | 2026-12-03 · https://cancilleria.gov.co/normograma/compilacion/docs/decision_comisioncandina_dec351.htm · texto oficial del Tribunal Andino: https://www.tribunalandino.org.ec/decisiones/normativa/DEC351.pdf |
| 4 | **ISO/IEC 25010:2023**, modelo de calidad del producto (SQuaRE), 2.ª edición, noviembre de 2023 | Modelo de nueve características de calidad (con subcaracterísticas) para especificar requisitos y evaluar productos de TIC | Fichas FT-SW-01 y FT-IN-01: eficiencia de desempeño, fiabilidad, seguridad, compatibilidad, mantenibilidad | Cada característica de las fichas se asigna a una característica de la norma (ver 2) | Pruebas de A5; cada ficha indica el método de verificación | 2026-12-03 · https://www.iso.org/standard/78176.html (la norma completa es de pago; consulté el resumen oficial) |
| 5 | **Ley 1273 de 2009**, delitos informáticos (5 de enero de 2009; Diario Oficial 47.223), referente opcional | Tipifica, entre otros, el acceso abusivo a un sistema informático (269A), la violación de datos personales (269F) y la suplantación de sitios web para capturar datos personales (269G) | Panel administrativo, API, base de datos y servidor | Autenticación obligatoria en rutas de administración (RNF-005), secretos fuera de la carpeta pública (RNF-008), registros de acceso, política de contraseñas | Revisión de rutas `/api/admin/` y del archivo de variables de entorno | 2026-12-03 · https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492 |
| 6 | **Ley 527 de 1999**, comercio electrónico (18 de agosto de 1999; Diario Oficial 43.673), complementario por el SRS (RNF-017) | Reconoce los mensajes de datos y su valor probatorio; regula comercio electrónico y firmas digitales | Checkout y comprobantes (SRS 3.2.4) | El pedido genera resumen fiel y comprobante con desglose de transporte; los registros se conservan | Prueba funcional del comprobante; muestreo de pedidos | 2026-12-03 · https://funcionpublica.gov.co/eva/gestornormativo/norma.php?i=4276 |

## 2. Correspondencia entre las fichas y ISO/IEC 25010:2023

| Característica de la norma | Característica de la ficha | Ficha |
|---|---|---|
| Eficiencia de desempeño | Carga del catálogo, operación del carrito, peticiones por segundo, procesadores y memoria | FT-SW-01, FT-IN-01 |
| Fiabilidad | Disponibilidad mensual, copias diarias, tiempo de restauración, comportamiento ante caída del proveedor | FT-SW-01, FT-SW-02, FT-IN-01 |
| Seguridad | Validación de token en rutas de administración, cifrado TLS, minimización de datos | FT-SW-02, FT-IN-01 |
| Compatibilidad | Navegadores y sistema operativo | FT-SW-01, FT-HW-01 |
| Mantenibilidad | Actualizaciones de la versión de base de datos con soporte (ver A4) | FT-IN-01 |

## 3. Reglas internas del proyecto (no son normatividad legal)

Estas reglas salen del documento «Normativa del Proyecto» de CoffeeCol (`03-execute/14-week/02-optional-activity/CoffeeCol_Normativa.docx`) y del SRS. Son obligatorias para el equipo, pero no sustituyen ninguna norma de la sección 1.

| Regla interna | Origen |
|---|---|
| Rutas de administración con token JWT firmado y vigente | Normativa sección 6; SRS RNF-005 |
| Contraseñas de administrador de mínimo 8 caracteres con mayúsculas, números y símbolos; límite de intentos de inicio de sesión | Normativa sección 6 |
| Consultas con sentencias preparadas; carpeta de inclusiones protegida; imágenes validadas por tipo y extensión | Normativa sección 6 |
| Credenciales y llaves en variables de entorno fuera de la carpeta pública y del repositorio | Normativa sección 6; SRS RNF-008 |
| Los registros de pedidos se conservan mínimo 2 años | Normativa sección 7 |
| El total de cada orden se recalcula en el servidor | SRS RNF-006 |
| Pedidos y canje de puntos dentro de transacciones SQL | SRS RNF-009 |
| Acceso a la base de datos por un único archivo de conexión | SRS RNF-013 |

## 4. Observaciones de vigencia

- Las páginas de la Función Pública advierten que sus datos son informativos y que no se hacen responsables de la vigencia; por eso cruzo con los compendios oficiales de la Cancillería y la SIC cuando existen.
- La Ley 23 de 1982 se cita con sus modificaciones; antes de firmar un contrato se debe confirmar la redacción vigente de los artículos 12, 30 y 183.
- ISO/IEC 25010:2023 reemplaza a la edición de 2011; el SRS cita IEEE 830 e ISO/IEC/IEEE 29148, que siguen siendo la base de los requisitos.
