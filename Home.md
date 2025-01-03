¡Bienvenido a la wiki del microservicio **Appointment Service**! Este microservicio forma parte del proyecto **CloudMedix**, un sistema cloud diseñado para la gestión de consultoría médica. A continuación, encontrarás toda la información necesaria para comprender, desarrollar y mantener este microservicio.

# Descomposición en microservicios

El proyecto CloudMedix se basa en una arquitectura de microservicios bien definida. Cada microservicio tiene una responsabilidad única y está desacoplado del resto para facilitar el mantenimiento y la escalabilidad.


| Nombre del Microservicio       | Puerto | Descripción                                                | Pareja asociada                            |
|--------------------------------|--------|------------------------------------------------------------|-----------------------------------|
| Auth Service                   | 3001   | Servicio de autenticación y gestión de sesiones.            | Antonio Rodríguez y Álvaro González       |
| Payment Service                | 3003   | Servicio de procesamiento de pagos.                         | María García y Manuel Sánchez  |
| Alert Service                  | 3004   | Servicio de notificación y alertas.                         |  Carlos Baquero y Aitor Rodríguez |
| Clinical History Service       | 3005   | Servicio de gestión del historial clínico de pacientes.     | Daniel Arriaza y Rafael González  |
| Patient Service                | 3006   | Servicio de gestión de datos de pacientes.                  | María García y Manuel Sánchez |
| Staff Service                  | 3007   | Servicio de gestión de datos de personal.                   | Carlos Baquero y Aitor Rodríguez       
| Clinic Service                 | 3003   | Servicio de gestión de información de clínicas.             | María García y Manuel Sánchez
| Event Logger                   | 3009   | Servicio de registro de eventos del sistema.                |  Antonio Rodríguez y Álvaro González
| **Work Shift Service**             | **3011**   | **Servicio de gestión de turnos laborales del personal.**       | **Álvaro Bernal y Adrián Romero** [Enlace al microservicio](https://github.com/FIS2425/workshift-svc)          
| **Appointment Service**            | **3012**   | **Servicio de programación de citas médicas.**                  | **Álvaro Bernal y Adrián Romero** [Enlace al microservicio](https://github.com/FIS2425/appointment-svc)           |

---

## Diseño inicial
![cloudmedix](https://github.com/user-attachments/assets/b5c9e778-2127-4308-be8c-dee49eecb271)
