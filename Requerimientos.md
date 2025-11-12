# Requerimientos del Sistema

## ✅ Requerimientos Funcionales
1. **RF-01 – Gestión de eventos:** crear/editar/activar/desactivar eventos con título, descripción, categorías, aforo, fecha y lugar (presencial/virtual, enlace, sala, etc.).
2. **RF-02 – Gestión de asistentes:** alta de asistentes con nombre, documento, email, teléfono; actualización de perfil y preferencias de comunicación.
3. **RF-03 – Inscripciones:** inscripción a eventos (gratuitos o de pago), cupos, lista de espera automática, códigos de invitación.
4. **RF-04 – Pagos:** integración con pasarelas (p.ej., PayU, Stripe, Mercado Pago); estados (pendiente, autorizado, rechazado, reembolsado), comprobantes.
5. **RF-05 – Recordatorios:** envío de recordatorios (email/SMS/WhatsApp) N días/horas antes del evento; reintentos y métricas de entrega.
6. **RF-06 – Control de acceso/Asistencia:** check-in el día del evento (QR o lista), control de aforo en tiempo real.
7. **RF-07 – Certificados:** emisión y descarga de certificados personalizados (PDF) post evento con validación por código/URL.
8. **RF-08 – Reportes:** reportes por evento, rango de fechas, categoría; exportación (CSV/Excel), gráficos básicos.
9. **RF-09 – Administración:** gestión de roles (organizador, operador, revisor), parametrización (plantillas de correo, textos, políticas).
10. **RF-10 – Auditoría:** bitácora de cambios críticos (eventos, pagos, certificados emitidos).
11. **RF-11 – Gestión de usuarios:** registro de nuevos usuarios con nombre, correo electrónico y contraseña; inicio de sesión mediante validación de credenciales; recuperación y cambio de contraseña a través de enlace enviado por correo electrónico.

## ⚙️ Requerimientos No Funcionales
1. **RNF-01 Rendimiento:** latencia p50 < 300 ms para operaciones de lectura típicas; p95 < 800 ms.
2. **RNF-02 Disponibilidad:** objetivo 99.5% anual; tolerancia a fallos de un servicio sin caída total.
3. **RNF-03 Escalabilidad:** escalar de 100 a 10,000 asistentes/mes y picos de 100 RPS en inscripciones.
4. **RNF-04 Seguridad:** cifrado en tránsito, cifrado en reposo para scope reducido para pagos.
5. **RNF-05 Observabilidad:** métricas, logs estructurados, trazas distribuidas.
6. **RNF-06 Mantenibilidad:** servicios desacoplados con contratos versionados; cobertura de test ≥ 70% por servicio.
7. **RNF-07 Portabilidad:** despliegue en contenedores declarativo.
8. **RNF-08 Accesibilidad:** en front.
9. **RNF-09 Cumplimiento:** (consentimiento, derecho al olvido, minimización de datos), políticas antispam.

## 🎯 Escenarios de Calidad
1. **Rendimiento:** Durante la apertura de inscripciones (pico 100 RPS), el sistema mantiene p95 < 800 ms en POST /inscripciones mediante auto escalado del servicio de Inscripciones y caché de lectura de Eventos.
2. **Disponibilidad:** Si Notificaciones falla, las inscripciones siguen funcionando y los recordatorios se reenvían cuando el servicio se recupere.
3. **Seguridad:** Acceso a reportes requiere rol organizador; datos personales de asistentes se cifran en base y se anonimizan en exportaciones.
4. **Evolutivita:** Agregar un nuevo canal de notificación (WhatsApp) sin afectar email/SMS, mediante patrón provider plugin y contratos estables.
5. **Escalabilidad:** Múltiples eventos concurrentes con 5k asistentes cada uno; Pagos y Notificaciones escalan horizontalmente con colas.
6. **Observabilidad:** Un error de generación de certificado se rastrea de Frontend, API Gateway, Certificados en < 5 min.

## 📋 Requerimientos Presentes en la Plataforma
1. **RF-1 – Gestión de usuarios:** registro de nuevos usuarios con nombre, correo electrónico y contraseña; inicio de sesión mediante validación de credenciales; recuperación y cambio de contraseña a través de enlace enviado por correo electrónico.
2. **RF-02 – Gestión de eventos:** crear/editar/activar/desactivar eventos con título, descripción, categorías, aforo, fecha y lugar (presencial/virtual, enlace, sala, etc.).
3. **RF-03-Gestión de asistentes:** alta de asistentes con nombre, documento, email, teléfono; actualización de perfil y preferencias de comunicación.
4. **RF-04 – Inscripciones:** inscripción a eventos (gratuitos o de pago), cupos, lista de espera automática, códigos de invitación.

## 🧾 Criterios de Aceptación
- si el pago es autorizado, se marca la inscripción como pagada y se envía comprobante; si es rechazado, se notifica y mantiene pendiente con reintento.
- solo asistentes con estado asistieron true obtienen certificado; el PDF incluye nombre, evento, horas y código de verificación.
