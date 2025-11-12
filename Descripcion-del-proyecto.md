# Descripción del Proyecto

## 🧠 Contexto
El centro cultural requiere una plataforma para gestionar sus eventos de manera integral. Actualmente, los registros se hacen manualmente, dificultando la organización y seguimiento de los asistentes.

## 🎯 Objetivo General
Desarrollar una plataforma web que permita el registro, control y seguimiento de eventos del centro cultural, optimizando los procesos de inscripción, pago y certificación.

## 🎯 Objetivos Específicos
- Facilitar la inscripción de participantes.
- Automatizar el control de pagos y asistencia.
- Generar certificados digitales.
- Enviar notificaciones y recordatorios automáticos.
- Proporcionar reportes de asistencia por evento.

## 💻 Alcance
El sistema incluye módulos de:
1. Registro de usuarios y asistentes.
2. Gestión de eventos y cupos.
3. Inscripción y pagos.
4. Envío de correos recordatorios.
5. Reportes y generación de certificados.

## 🔧 Tecnologías a Utilizar
- **Backend:** Java / Spring Boot
- **Frontend:** HTML, CSS, JavaScript 
- **Base de Datos:** SQlite: Respaldo, MongoAtlas: Base de datos principal
- **Patrones de diseño:** 
> 1. Layer: Cordina con DAO y gestiona transacciones 
> 2. Strategy: Permite cambiar los providers de correo sin tocar la lógica de negocio
> 3. Template: Permite las transacciones de la rama de Mongo
> 4. Utility: Aislando lógica de seguridad 
> 5. Flyweight: Mapear la base de datos para preservan estructuras ligeras reutilizables 
> 6. Command: Mapear rutas y condenados Http
