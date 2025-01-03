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

2. **`POST /appointments`**  
   **Función:** Crear una nueva cita con detalles especificados. 

3. **`GET /appointments/available`**  
   **Función:** Consultar horarios disponibles para un médico en una fecha específica. 
   **Características avanzadas (opcional):**  
   - [x] Petición asíncrona mediante un patrón "Materialized View" con rabbitMQ.
   - [x] Comunicación con otros microservicios comprobar la disponibilidad en tiempo real (En concreto, con el microservicio de **Workshifts**).

4. **`GET /appointments/{id}`**  
   **Función:** Recuperar los detalles de una cita específica por ID.  

5. **`PUT /appointments/{id}`**  
   **Función:** Actualizar detalles de una cita específica por ID.

6. **`PUT /appointments/{id}/cancel`**  
   **Función:** Cancelar una cita específica cambiando su estado a "cancelled".

7. **`GET /appointments/{id}/weather`**  
   **Función:** Obtener el pronóstico del clima para la fecha y ubicación de una cita específica.  
   **Características avanzadas (opcional):**  
   - [x] Comunicación con API externas para datos meteorológicos. 
   - [x] Uso de circuit breakers para gestionar fallos en la conexión con la API externa.  
   - [x] Cache para evitar múltiples consultas a la api externa (y así minimizar el número de peticiones duplicadas)

8. **`GET /appointments/patient/{patientId}`**  
   **Función:** Listar todas las citas de un paciente específico.   

### Workshifts
El **API REST de Workshifts Service** se utiliza para gestionar turnos de trabajo. Permite programar, asignar y modificar turnos de empleados.

#### Endpoints principales

1. **`GET /workshifts`**  
   **Función:** Obtener una lista de todos los turnos de trabajo registrados.  

2. **`POST /workshifts`**  
   **Función:** Crear un nuevo turno de trabajo con detalles específicos.  

3. **`POST /workshifts/week`**  
   **Función:** Programar turnos de trabajo para una semana completa.  

4. **`GET /workshifts/{id}`**  
   **Función:** Obtener los detalles de un turno de trabajo específico por ID.  

5. **`PUT /workshifts/{id}`**  
   **Función:** Actualizar un turno de trabajo específico por ID.  

6. **`DELETE /workshifts/{id}`**  
   **Función:** Eliminar un turno de trabajo específico por ID.  

7. **`GET /workshifts/doctor/{doctorId}`**  
   **Función:** Obtener todos los turnos de trabajo asignados a un médico específico por su ID.   

## Justificación de los microservicios


## Clockify


## Enlace al vídeo