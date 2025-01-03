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

#### Microservicio Básico

| Criterio                          | Cumplido | Evidencia                                                                                                            |
| --------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| API REST: GET, POST, PUT y DELETE | [x]      | [API](https://github.com/FIS2425/appointment-svc/blob/main/openapi.yaml)                                             |
| Autenticación                     | [x]      | [Middleware](https://github.com/FIS2425/appointment-svc/blob/main/src/middleware/verifyAuth.js)                      |
| Frontend                          | [x]      | Captura de una vista                                                                                                 |
| Desplegado y accesible            | [x]      | URL                                                                                                                  |
| Versionado                        | [ x ]    | [API doc](https://github.com/FIS2425/appointment-svc/blob/main/openapi.yaml)                                         |
| Documentación de la API           | [ x ]    | [Doc](https://github.com/FIS2425/appointment-svc/blob/main/openapi.yaml)                                             |
| MongoDB                           | [ x ]    | [Conexión](https://github.com/FIS2425/appointment-svc/blob/main/src/config/index.js)                                 |
| Validación de los datos           | [ x ]    | [Validación](https://github.com/FIS2425/appointment-svc/blob/main/src/utils/validation.js)                           |
| GitFlow                           | [ x ]    | [Github](https://github.com/FIS2425/appointment-svc)                                                                 |
| Github Actions                    | [ x ]    | [Actions](https://github.com/FIS2425/appointment-svc/actions/workflows/test.yml)                                     |
| Docker                            | [ x ]    | [Imagen](https://hub.docker.com/repository/docker/cloudmedix/appointment/general)                                    |
| Pruebas de componente             | [ x ]    | [Pruebas](https://github.com/FIS2425/appointment-svc/blob/main/tests/unit/controllers/appointmentController.test.js) |
| Pruebas de integración con la BDD | [ x ]    | [Pruebas](https://github.com/FIS2425/appointment-svc/blob/main/tests/unit/controllers/appointmentController.test.js) 
#### Microservicio Avanzado

| Característica                              | Cumplido | Evidencia                                                                                                                                               |
| ------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Frontend con rutas y navegación             | [x]      | Captura de una vista                                                                                                                                    |
| Pruebas en interfaz de usuario              | [ ]      |                                                                                                                                                         |
| Materialized view para otros microservicios | [x]      | [Appointments-Workshifts](https://github.com/FIS2425/appointment-svc/blob/main/src/config/workshiftSync.js)                                             |
| Cachés u optimización de acceso a datos     | [x]      | [Caché](https://github.com/FIS2425/appointment-svc/blob/ef4ad1eb18a74f4369c3e6df591d8baa381258a1/src/utils/weather.js#L56)                              |
| Consumo de API externa                      | [x]      | [OpenWeather API](https://github.com/FIS2425/appointment-svc/blob/ef4ad1eb18a74f4369c3e6df591d8baa381258a1/src/utils/weather.js#L26)                    |
| Autenticación JWT                           | [x]      | [Middleware](https://github.com/FIS2425/appointment-svc/blob/main/src/middleware/verifyAuth.js)                                                         |
| Circuit breaker                             | [x]      | [CircuitBreaker](https://github.com/FIS2425/appointment-svc/blob/ef4ad1eb18a74f4369c3e6df591d8baa381258a1/src/controllers/appointmentController.js#L24) |
| Serverless adicional                        | [ ]      |                                                                                                                                                         |
| Gestión de capacidad (throttling, toggles)  | [ ]      |                                                                                                                                                         |

#### Aplicación Básica 

| Criterio                                                   | Cumplido | Evidencia |
| ---------------------------------------------------------- | -------- | --------- |
| Integración completa entre microservicios                  | [ ]      |           |
| Frontend común que integre los frontends de microservicios | [ ]      |           |
| Pruebas de integración entre microservicios en CI/CD       | [ ]      |           |
| Uso de un API Gateway avanzado                             | [ ]      |           |
| Sistema de comunicación asíncrona                          | [ ]      |           |
| Mecanismo de deshacer transacciones distribuidas           | [ ]      |           |
| Customer Agreement documentado                             | [ ]      |           |
| Presentación de 30 minutos                                 | [ ]      |           |

### Aplicación Avanzadas

| Característica                              | Cumplido | Evidencia |
| ------------------------------------------- | -------- | --------- |
| Análisis de capacidad en Customer Agreement | [ ]      |           |
| Estudio de costes para cada plan            | [ ]      |           |
| Documentación de API con Swagger (OpenAPI)  | [ ]      |           |
| 3+ características de aplicación avanzada   | [ ]      |           |
|                                             |          |           |

##### Hasta 5 puntos

| Criterio                                             | Cumplido | Evidencia            |
| ---------------------------------------------------- | -------- | -------------------- |
| Microservicio mínimo                                 | [x]      | Mostrado previamente |
| CA de la aplicación con > 2 planes y con API externa | [x]      | Enlace               |
| Doc de Resumen del microservicio                     | [x]      | Contenido en la wiki |
| Vídeo del microservicio o app funcionando            | [x]      | Enlace al vídeo      |
| Presentación de 30 minutos por grupo                 | [x]      | Enlace al pdf        |

##### Hasta 7 puntos

| Criterio                                                               | Cumplido | Evidencia            |
| ---------------------------------------------------------------------- | -------- | -------------------- |
| Aplicación básica                                                      | [ x ]    | Mostrado previamente |
| 3 Microservicio avanzado                                               | [x]      | Mostrado previamente |

##### Hasta 9 puntos

| Criterio                                                    | Cumplido | Evidencia                                                                                                            |
| ----------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| 20 pruebas implementadas (escenarios positivos y negativos) | [x]      | [Pruebas](https://github.com/FIS2425/appointment-svc/blob/main/tests/unit/controllers/appointmentController.test.js) |
| API-REST con OpenAPI                                        | [x]      | [Doc](https://github.com/FIS2425/appointment-svc/blob/main/openapi.yaml)                                             |
| 5 Microservicio avanzado                                    | [x]      | Mostrado previamente                                                                                                 |
| 3 Aplicación avanzada                                       | [x]      | Mostrado previamente                                                                                                 |

##### Hasta 10 puntos

| Criterio                 | Cumplido | Evidencia            |
| ------------------------ | -------- | -------------------- |
| Feature toggles          | [ ]      |                      |
| 6 Microservicio avanzado | [x]      | Mostrado previamente |
| 4 Aplicación avanzada    | [x]      | Mostrado previamente |


## Clockify


## Enlace al vídeo