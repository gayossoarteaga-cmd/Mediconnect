# MediConnect: Sistema de Gestión de Consultas Médicas

MediConnect es una plataforma integral diseñada para digitalizar la relación entre médicos y pacientes, optimizando el agendamiento de citas y el control de recetas médicas.

### Arquitectura del Ecosistema
El sistema utiliza una arquitectura desacoplada para maximizar el rendimiento y la escalabilidad:
* **Panel Administrativo / Doctor:** Desarrollado en **Laravel**, centraliza la lógica de negocio y la gestión clínica.
* **Portal del Paciente:** Una Single Page Application (SPA) desarrollada en **React** para una experiencia de usuario fluida y moderna.

### Funcionalidades Principales

#### Módulo del Doctor (Laravel)
* **Gestión de Citas:** Flujo dinámico de atención. Al procesar una consulta, el sistema cambia automáticamente el estado de "Atender" a "Ver Receta".
* **Control de Inventario:** Gestión detallada de medicamentos disponibles.
* **Administración de Personal:** Registro y control de perfiles médicos.

#### Módulo del Paciente (React)
* **Autenticación Segura:** Sistema de registro e inicio de sesión personalizado.
* **Agendamiento Online:** Reserva de citas médicas en tiempo real.
* **Expediente Digital:** Acceso inmediato al historial de consultas realizadas y descarga/visualización de recetas médicas.

### Tech Stack
* **Backend & API:** Laravel (PHP)
* **Frontend Paciente:** React.js
* **Base de Datos:** PostgreSQL 
* **Estilos:** CSS / Bootstrap 

