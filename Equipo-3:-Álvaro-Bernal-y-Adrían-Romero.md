**Leyenda de Equipos**:
- Equipo 1: Antonio Rodríguez Ruiz y Álvaro González Frías
- Equipo 2: María García Cáceres y Manuel Sánchez Jiménez
- Equipo 3: Álvaro Bernal Caunedo y Adrián Romero Flores
- Equipo 4: Carlos Baquero Villena y Aitor Rodríguez Dueñas
- Equipo 5: Daniel Arriaza Arriaza y Rafael González Castillero

## Nivel de acabado


## Descripción del API Rest
### Appointments

#### Descripción general
El **API REST de Appointment Service** está diseñado para gestionar citas médicas. Proporciona funcionalidades como la creación, actualización, cancelación y consulta de citas, además de permitir verificar la disponibilidad de horarios y consultar detalles relacionados, como el clima para una cita específica.

#### Endpoints principales

1. **`GET /appointments`**  
   **Función:** Recuperar todas las citas registradas en el sistema.  
   **Características avanzadas (opcional):**  
   - [ ] Cache para evitar múltiples consultas a la base de datos.  
   - [ ] Comunicación con otros microservicios para enriquecer la respuesta.  

2. **`POST /appointments`**  
   **Función:** Crear una nueva cita con detalles especificados.
   **Características avanzadas (opcional):**  
   - [ ] Integración con colas para manejo de solicitudes en alta concurrencia.  

3. **`GET /appointments/available`**  
   **Función:** Consultar horarios disponibles para un médico o clínica en una fecha específica. 
   **Características avanzadas (opcional):**  
   - [ ] Peticiones asíncronas para verificar disponibilidad en tiempo real.  

4. **`GET /appointments/{id}`**  
   **Función:** Recuperar los detalles de una cita específica por ID.  
   **Características avanzadas (opcional):**  
   - [ ] Uso de circuit breakers para gestionar fallos en la consulta de la base de datos.  

5. **`PUT /appointments/{id}`**  
   **Función:** Actualizar detalles de una cita específica por ID.  
   **Características avanzadas (opcional):**  
   - [ ] Integración con un servicio externo para validación previa de datos.  

6. **`PUT /appointments/{id}/cancel`**  
   **Función:** Cancelar una cita específica cambiando su estado a "cancelled".
   **Características avanzadas (opcional):**  
   - [ ] Notificación automática al paciente.  

7. **`GET /appointments/{id}/weather`**  
   **Función:** Obtener el pronóstico del clima para la fecha y ubicación de una cita específica.  
   **Características avanzadas (opcional):**  
   - [ ] Comunicación con API externas para datos meteorológicos.  

8. **`GET /appointments/patient/{patientId}`**  
   **Función:** Listar todas las citas de un paciente específico.   
   **Características avanzadas (opcional):**  
   - [ ] Cache de corto plazo para mejorar la velocidad de respuesta.  

#### Sección para añadir información avanzada

- **Endpoint:** `___`  
  **Uso avanzado:**  
  - [ ] Cache  
  - [ ] API externa  
  - [ ] Circuit breaker  
  - [ ] Comunicación entre microservicios  
  - [ ] Peticiones asíncronas  
  - [ ] Uso de colas  
  - [ ] Otros: `___________`


## Justificación de los microservicios



## Clockify


## Enlace al vídeo