### Bienvenid@ a la **Plataforma de Registro y Control de Eventos**.

Este proyecto tiene como objetivo crear una solución digital para un centro cultural que desea:
- Registrar asistentes a eventos.
- Gestionar inscripciones y pagos.
- Enviar recordatorios previos al evento.
- Generar reportes de asistencia.
- Permitir la descarga de certificados de participación.

## Equipo de desarrollo
- **Nombre del estudiante:** Valentina Burbano
- **Código / Grupo:** CuartoB-ISWDISENO202502-1
- **Profesor:** Miguel Tovar
- **Materia:** Ingeniería de Software

# Descripción del Proyecto

El centro cultural requiere una plataforma para gestionar sus eventos de manera integral. Actualmente, los registros se hacen manualmente, dificultando la organización y seguimiento de los asistentes.

## Objetivo General
Desarrollar una plataforma web que permita el registro, control y seguimiento de eventos del centro cultural, optimizando los procesos de inscripción, pago y certificación.

## Objetivos Específicos
- Facilitar la inscripción de participantes.
- Automatizar el control de pagos y asistencia.
- Generar certificados digitales.
- Enviar notificaciones y recordatorios automáticos.
- Proporcionar reportes de asistencia por evento.

## Alcance
El sistema incluye módulos de:
1. Registro de usuarios y asistentes.
2. Gestión de eventos y cupos.
3. Inscripción y pagos.
4. Envío de correos recordatorios.
5. Reportes y generación de certificados.

## Tecnologías a Utilizar
- **Backend:** Java / Spring Boot
- **Frontend:** HTML, CSS, JavaScript 
- **Base de Datos:** SQlite: Respaldo, MongoAtlas: Base de datos principal
- **Patrones de diseño:** Singleton, Factory, DAOs

## Roles Principales
- **Asistente:** Apoya en la organización general del proyecto y en la gestión administrativa y documental de los eventos.
- **Organizador:** Planifica, coordina y supervisa todas las actividades necesarias para la ejecución del evento.
- **Operador:** Ejecuta las tareas logísticas y técnicas durante la preparación y realización del evento.

## Historias de Usuario
1. Operador: Como operador, quiero hacer check in escaneando QR para agilizar el acceso
2. Organizador: Como organizador, quiero ver reportes de inscripciones y asistencia para evaluar el evento.
3. Asistente: Como asistente, quiero registrarme con mi email para inscribirme a eventos y recibir confirmaciones, pagar mi inscripción de forma segura y recibir el comprobante como recibir recordatorios antes del evento para no olvidarlo y descargar mi certificado si asistí al evento.

# Diseño de la Solución

## Arquitectura

La aplicación sigue una arquitectura por capas en el backend con un frontend React desacoplado:

- **Presentación (API REST):** centraliza los endpoints HTTP y delega la lógica a los servicios de negocio.

- **Negocio:** los servicios (UserService, EventService, RegistrationService, etc.) coordinan las reglas de negocio y las validaciones.

- **Persistencia:** los DAOs gestionan la lectura y escritura de datos, usando SQLite o MongoDB Atlas según la configuración.

## Patrones de Diseño

**DAO / Repository:** cada DAO abstrae el acceso a datos (UserDao, EventDao, etc.) y mapea entre objetos Java y filas/documentos.

**Service Layer:** concentra la lógica de negocio, orquesta múltiples DAOs y gestiona transacciones.

**Singleton + Pool:** Database (HikariCP) y MongoDatabaseConfig mantienen instancias únicas de conexión.

**Strategy:** EmailService permite intercambiar implementaciones (por ejemplo, ConsoleEmailService).

**Template / Transaction Script:** los servicios controlan transacciones JDBC o flujos equivalentes en Mongo.

## Componentes Principales

**EventService / EventDao:** alta, baja, edición de eventos y activación de cupos.

**AttendeeService / AttendeeDao:** gestión de asistentes y actualización de datos de contacto.

**RegistrationService / RegistrationDao:** maneja registros, listas de espera e invitaciones; compatible con SQLite y Mongo.

**UserService / UserDao:** registro, inicio de sesión, hashing de contraseñas y recuperación mediante tokens (PasswordResetTokenDao).

**EmailService (Strategy):** envía notificaciones; actualmente implementado con la variante de consola.

## Base de Datos

Por defecto se usa SQLite (data/events.db), con soporte opcional para MongoDB :

Tablas / Colecciones básicas:

> users

> events

> attendees

> registrations

> invitation_codes

> password_reset_tokens

MongoDatabaseConfig crea índices únicos (emails, códigos de invitación) e IDs secuenciales.

# Conclusiones y Aprendizajes

- El proyecto permitió aplicar conceptos de diseño de software y patrones arquitectónicos.
- Se logró integrar múltiples módulos funcionales de forma coherente.
- Se fortalecieron habilidades en modelado UML y documentación técnica.

>  La Plataforma de Registro y Control de Eventos contribuye a la modernización de la gestión cultural, optimizando la experiencia tanto para los organizadores como para los asistentes.

# Documento completo
[Proyecto Diseño.docx](https://github.com/user-attachments/files/23506586/Proyecto.Diseno.docx)

