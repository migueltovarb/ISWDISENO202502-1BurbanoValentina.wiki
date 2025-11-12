# Diseño de la Solución

## 🏗️ Arquitectura

La aplicación sigue una arquitectura por capas en el backend con un frontend React desacoplado:

- **Presentación (API REST):** centraliza los endpoints HTTP y delega la lógica a los servicios de negocio.

- **Negocio:** los servicios (UserService, EventService, RegistrationService, etc.) coordinan las reglas de negocio y las validaciones.

- **Persistencia:** los DAOs gestionan la lectura y escritura de datos, usando SQLite o MongoDB Atlas según la configuración.

## 🧩 Patrones de Diseño

**DAO / Repository:** cada DAO abstrae el acceso a datos (UserDao, EventDao, etc.) y mapea entre objetos Java y filas/documentos.

**Service Layer:** concentra la lógica de negocio, orquesta múltiples DAOs y gestiona transacciones.

**Singleton + Pool:** Database (HikariCP) y MongoDatabaseConfig mantienen instancias únicas de conexión.

**Strategy:** EmailService permite intercambiar implementaciones (por ejemplo, ConsoleEmailService).

**Template / Transaction Script:** los servicios controlan transacciones JDBC o flujos equivalentes en Mongo.

## ⚙️ Componentes Principales

**EventService / EventDao:** alta, baja, edición de eventos y activación de cupos.

**AttendeeService / AttendeeDao:** gestión de asistentes y actualización de datos de contacto.

**RegistrationService / RegistrationDao:** maneja registros, listas de espera e invitaciones; compatible con SQLite y Mongo.

**UserService / UserDao:** registro, inicio de sesión, hashing de contraseñas y recuperación mediante tokens (PasswordResetTokenDao).

**EmailService (Strategy):** envía notificaciones; actualmente implementado con la variante de consola.

## 🗃️ Base de Datos

Por defecto se usa SQLite (data/events.db), con soporte opcional para MongoDB :

Tablas / Colecciones básicas:

> users

> events

> attendees

> registrations

> invitation_codes

> password_reset_tokens

MongoDatabaseConfig crea índices únicos (emails, códigos de invitación) e IDs secuenciales.