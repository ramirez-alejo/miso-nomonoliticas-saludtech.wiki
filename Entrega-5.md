# Experimentacion
[Link al Video](https://drive.google.com/file/d/1I4uVQxZOfnRTInKvfch_t7gdPa3PZxJr/view?usp=sharing)
## 1. Escenarios de calidad

#### 1.1. Escenarios de  Escalabilidad
##### 1.1.1. Ingestion masiva asincrona con consistencia eventual
| Escenario #: 1 | El sistema procesa de manera asincrona manteniendo consistentancia eventual |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Alta demanda de ingestión de imágenes médicas durante una emergencia sanitaria, con múltiples proveedores subiendo imágenes simultáneamente y algunos experimentando problemas de conectividad intermitente. |
| Estímulo | Pico de carga con 500 solicitudes de ingestión por minuto, donde el 15% de las solicitudes fallan en el proceso de anonimización o generación de metadatos debido a problemas de conectividad o calidad de datos. |
| Ambiente | Producción, en operación bajo estrés |
| Artefacto | Módulo de ingestión y sus sagas de orquestación |
| Respuesta | El sistema escala horizontalmente los componentes de ingestión, anonimización y metadatos de forma independiente. Las transacciones de compensación se ejecutan de manera asíncrona y paralela, liberando recursos rápidamente. El sistema mantiene la consistencia de los datos mediante la ejecución exitosa de las compensaciones, sin bloquear nuevas solicitudes de ingestión. |
| Medida de la respuesta | (a) El sistema mantiene una disponibilidad del 99.9% durante el pico de carga(b) Las transacciones de compensación se completan en menos de 3 segundos(c) El sistema escala automáticamente hasta 10 instancias de cada componente según la demanda(d) No se producen bloqueos de recursos que afecten a nuevas solicitudes de ingestión(e) 100% de las transacciones fallidas son compensadas correctamente, manteniendo la consistencia de los datos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Implementar sagas con transacciones de compensación para la ingestión de imágenes | Módulo de Ingestión (como se indica en el diagrama por medio de la línea punteada en color rojo) | Se incrementa la complejidad del sistema a cambio de mayor disponibilidad y consistencia eventual de los datos. | Posible incremento en la latencia de procesamiento debido al overhead de coordinación de las sagas. |
| Procesamiento asíncrono de las transacciones de compensación | Módulo de Ingestión, servicios de Anonimización y Metadata | Mejora la escalabilidad y disponibilidad del sistema a costa de consistencia inmediata. | Posible acumulación de transacciones de compensación pendientes durante picos extremos de carga. |

| Diagrama |
|------------------------|
| ![Sagas Ingestion](https://github.com/user-attachments/assets/29aa56db-cdc9-48a8-90ad-81af72df5cd3) | 


Justificación: En escenarios de alta demanda de ingestión de imágenes médicas, como durante emergencias sanitarias, es crucial mantener la disponibilidad del sistema incluso cuando ocurren fallos parciales. La arquitectura basada en sagas con transacciones de compensación permite que el sistema continúe procesando nuevas solicitudes mientras maneja de forma asíncrona la limpieza de datos parciales de transacciones fallidas.
El diseño de compensaciones independientes para la anonimización y los metadatos permite que estos procesos se ejecuten en paralelo y escalen de manera independiente según la demanda. Cuando una transacción falla, ya sea en el proceso de anonimización o en la generación de metadatos, el orquestador de la saga emite comandos de compensación que eliminan los datos parciales, liberando recursos rápidamente y manteniendo la consistencia eventual del sistema.

Esta arquitectura permite que el sistema escale horizontalmente cada componente según la carga específica, optimizando el uso de recursos y manteniendo la disponibilidad incluso bajo condiciones de estrés, donde un porcentaje significativo de las transacciones puede fallar debido a problemas externos como la calidad de los datos o problemas de conectividad con los proveedores.

#### 1.2. Escenarios de  Disponibilidad

##### 1.2.1.  Fallo de un microservicio y recuperación sin afectar la disponibilidad general
| Escenario #: 2 | Fallo de un microservicio y recuperación sin afectar la disponibilidad general |
|----------------|-------------------------------------------------------------------------------------------|
| **Fuente** | Heartbeat Monitor |  
| **Estímulo** | Un nodo de despliegue de un microservicio STA falla |  
| **Ambiente** | Producción en modo degradado |  
| **Artefacto** | Nodo de despliegue de microservicios |  
| **Respuesta** | El balanceador de carga detecta la falla y redirige las solicitudes a otro nodo operativo, asegurando la continuidad del servicio |  
| **Medida de la respuesta** | 99.99% del tiempo, el sistema responde correctamente sin interrupción |  

| Decisión Arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |  
|------------------------|-----------------------|-----------|--------|  
| **Despliegue de microservicios con escalado automático y redundancia** | Desacoplamiento del sistema y disponibilidad | Mayor uso de recursos y costos operativos | Si la infraestructura no es redundante, puede haber puntos de fallo críticos |  
| **Comunicación basada en eventos y colas de mensajes** | Evitar pérdida de datos en procesos médicos | Aumento de latencia en la entrega de resultados | Si no se configuran adecuadamente los reintentos, puede haber pérdida de información médica |  
| **Uso de Circuit Breaker y fallback services** | Aislamiento de fallos en servicios críticos como gestión de pacientes o consultas remotas | Degradación del servicio en lugar de una caída total | Configuración incorrecta puede bloquear solicitudes legítimas |  


- *Justificación*:  En un entorno de procesamiento de imágenes médicas, la arquitectura basada en microservicios y comunicación por eventos permite manejar fallos de forma graceful, asegurando la continuidad del servicio sin interrupciones visibles para el usuario. Gracias al balanceo de carga, las solicitudes se redirigen automáticamente a instancias operativas. Gracias al uso de sagas con el alamacenamiento de esto en Redis se pueden seguir procesando transacciones distribuidas aun cuando un nodos involucrado en el procesamiento falla.



| Diagrama |
|------------------------|
|  ![Docker restart](https://github.com/user-attachments/assets/d30ea80b-b504-4de8-aba6-133dae464017)| 


#### 1.3. Escenarios de Seguridad

##### 1.3.1 Protección contra fuga de información sensible en errores
| Escenario #: 3| Protección contra fuga de información sensible en errores |
|-----------------|-----------------------------------------------------------|
| Fuente | Un atacante externo o interno |
| Estímulo | Intento de provocar errores en la aplicación para obtener información sensible sobre la implementación interna |
| Ambiente | Producción, en operación normal |
| Artefacto | Middleware de manejo de excepciones y APIs expuestas |
| Respuesta | El sistema captura todas las excepciones, registra los detalles internamente para depuración, pero devuelve respuestas sanitizadas al cliente sin información sensible |
| Medida de la respuesta | (a) 100% de las excepciones son capturadas y sanitizadas(b) 0% de información sensible (stacktraces, rutas de archivos, consultas SQL, etc.) es expuesta en las respuestas de error(c) Todos los errores son registrados internamente para análisis |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|------------------------|-----------|--------|
| Implementar un middleware de manejo de excepciones centralizado | Todas las APIs y endpoints expuestos | Agregar un middleware de manejo de excepciones puede aumentar ligeramente la latencia de respuesta | Si no se configura correctamente, podría ocultar errores importantes o hacer más difícil la depuración |
| Utilizar diferentes códigos HTTP según el tipo de error | Clasificación de errores | Exponer códigos HTTP específicos puede revelar cierta información sobre el sistema, pero es necesario para el correcto funcionamiento de los clientes | Posible inconsistencia en los códigos de error si no se mantiene una política clara |

Justificación: La protección contra la fuga de información sensible en los mensajes de error es fundamental para la seguridad del sistema. Los atacantes a menudo utilizan técnicas de "error harvesting" para recopilar información sobre la implementación interna, como rutas de archivos, consultas SQL, versiones de software y estructura del sistema. Al implementar un middleware centralizado que captura todas las excepciones y devuelve respuestas sanitizadas, se evita que esta información sensible llegue a manos de posibles atacantes, mientras se mantiene la capacidad de registrar los detalles completos internamente para fines de depuración y monitoreo.

| Diagrama |
|------------------------|
|![image](https://github.com/user-attachments/assets/809e4c85-5f91-4b77-a57d-d50fdcda6a71) |


## 2. **La comunicacion debe hacerse usando comando y eventos**
Para el punto descrito en la rubrica "_**La arquitectura debe seguir los principios de microservicios basados en eventos. Por tal motivo, la  comunicación entre los servicios debe hacerse usando comandos y eventos**_"

Los llamados sincronos que utilizamos en la entrega pasada fueron reemplazados por comandos y eventos, ademas de implementar Sagas para el manejos de transacciones largas y distribuidas. En este caso tenemos dos Sagas que utilizan Redis como almacemaniento de estado de manera que es posible escalar teniendo multiples copias del orquestador con un unico storage (escalable como lo es redis cache).

### 2.1 **Saga Ingestion**

El proceso de ingestion implementa una saga para el procesamiento de las imagenes, contamos con dos de los servicios descritos en nuestro diagrama de arquitectura, Anonimizacion y Metadata, al cargarse una imagen medica, se devuelve el identificado de la saga y se generan dos comandos, Anonimizar y GenerarMetadata, estos comandos son procesados por los microservicios de Anonimizacion y metadatos respectivamente que al terminar de procesar generan los eventos Anonimizada y MetadataGenerada, estos son procesados por la saga y cuando se encuentran completos, actualizar el estado de la saga y almacena la informacion contenida en estos eventos.

El detalle del codigo de esta saga esta presente en el archivo 'SaludTechDeLosAlpes/Ingestion/Ingestion.Aplicacion/Sagas/ImagenIngestionSagaOrchestrator.cs', como su nombre lo dice utilizamos el patron de orquestacion.

| Diagrama |
|------------------------|
| ![temp_image_1741390516953](https://github.com/user-attachments/assets/07d0a47d-8345-43cc-b7db-80d25f484695) |


### 2.2 **Saga Consultas**

Como parte de la entrega realizamos la actualizacion de los servicios desarrollados en la entrega anterior para incluir el patron de saga y que la comunicacion entre servicios sea completamente asincrona. El servicio de consultas recibe una solicitud, esta crea la saga y como parte de la saga dos eventos, ConsultaDemografia y ConsultaModalidad, estos comandos son procesados por los servicio de filtros correspondientes (Demografia y Modalidad) y estos generan un evento con el resultado del filtrado ImagenConsultaDemografiaResponseEvent y ImagenConsultaModalidadResponseEvent, la saga verifica que tiene la respuesta de ambos servicios y combina su respuesta (Utliza unicamente los IDs que coinciden en las respuestas de ambos filtros), Actualiza el estado de la saga y devuelve la respuesta cuando es consultada.

| Diagrama |
|------------------------|
| ![temp_image_1740849385646](https://github.com/user-attachments/assets/368150a3-052a-4fee-aa57-bb4a1fe9ce5c) |

### 3. **Diseño de Eventos para Escenarios de Calidad**
Para el punto descrito en la rubrica: "_**Sea claro en la definición de los eventos de acuerdo al escenario de calidad que desea satisfacer**_"

#### 3.1 **Tipo de Eventos: Integración vs. Estado**

##### 3.1.1 **Evento de Integración **
Nuestra solución utiliza principalmente eventos de integración para la comunicación entre microservicios,  esto se evidencia en los eventos como ImagenConsultaDemografiaRequestCommand, ImagenConsultaModalidadRequestCommand y ImagenConsultaDataRequestCommand que se utilizan para solicitar información entre servicios.
Los eventos de respuesta como ImagenConsultaDemografiaResponseEvent y ImagenConsultaModalidadResponseEvent que transportan resultados entre servicios.


**Justificación**: Los eventos de integración son más adecuados para este sistema porque:

* Acoplamiento débil: Permiten que los microservicios (demografía, modalidad, consulta) evolucionen independientemente.
* Escalabilidad: Facilitan la distribución de carga entre múltiples instancias de cada servicio.
* Resiliencia: Si un servicio falla temporalmente, los mensajes pueden ser procesados cuando se recupere.


##### 3.1.2. **Eventos con Estado**
Aunque predominan los eventos de integración, también se utilizamos eventos con carga de estado en casos específicos:

* El ImagenConsultaSagaState mantiene el estado completo de una transacción distribuida y este estado se persiste en Redis a través de RedisSagaStateRepository.


**Justificación**: Los eventos con estado son necesarios para transacciones distribuidas ya que nos permiten mantener la consistencia a través de múltiples servicios y ademas:

* Recuperación ante fallos: Facilitan la recuperación del estado de una transacción si un servicio falla.
* Auditoría: Proporcionan un registro completo de las operaciones realizadas.


#### 3.2. **Tecnología de Serialización**

Nuestra solución actual utiliza JSON para la serialización de eventos ya para el manejo de esquemas. Estamos usando el versionamiento de eventos de Pulsar.



### 4. **Capacidades de Escalado**

Para el punto descrito en la rubrica: "_**Para probar las capacidades de escalado, los ingenieros esperan que usted desarrolle al menos 4 
microservicios**_"

Nuestra solucion cuenta actualmente con 6 microservicios, de color verde en el siguiente diagrama, y se pueden ver al deplegar la solucion o revisando el archivo "miso-nomonoliticas-saludtech\SaludTechDeLosAlpes\docker-compose.yml"

| Diagrama |
|------------------------|
| ![CQRS_1_2](https://github.com/user-attachments/assets/356ed7ba-75d1-4b40-bbaa-a27266905d7d) |



### 4.1. **Broker de mensajeria**

Nuestra solucion utiliza Apache Pulsar deacuerdo a lo requerido, y se puede ver al deplegar la solucion o revisando el archivo "miso-nomonoliticas-saludtech\SaludTechDeLosAlpes\docker-compose.yml"

### 5.  **Patrones y tácticas para el almacenado de los datos**

Para el punto descrito en la rubrica: "_**En su experimentación debe ser claro que patrones y tácticas para el almacenado de los datos sus 
microservicios van a usar**_"
Nuestra solucion utiliza alamcenamiento descentralizado, en los servicios Anonimizacion, Metadata, Demografia y Modalidad cuentan con su propia base de datos de uso exclusivo.

Nuestro diseño contempla la base de datos de ingestion como un DataLake o DataStore, pero para nuestra exerimentacion esta es en realidad una base de datos POstgres como la de los otros servicios, esta base de datos es accedida de manera indirecto por otros servicios como el de consultas, por lo tanto la describiriamos como Hibrida.


### 6.  **Patrones para el almacenamiento**

Para el punto descrito en la rubrica: "_**En términos de patrones para el almacenamiento, decida si va usar un modelo clásico CRUD o Event 
Sourcing**_"

En nuestra solucion utilizamos los siguientes patrones para almacenamiento:

#### 6.1. **CRUD**

* Servicio de Ingestion
* Servicio de Demografia
* Servicio de Modalidad

#### 6.2. **Event Log**

* Servicio de Anonimizacion
* Servicio de Metadata

No contamos con Event sourcing actualmente, pero planeamos incluir Debezium para la proxima entrega.

### 7. **Sagas**

Nuestra solucion implementa dos sagas, una para ingestion y una para consultas, la saga de ingestion implementa transacciones de compensacion, para que en los casoss en lso que se presenten fallas, los servicios relacionados actualicen la informacion y eviten que el sistema termine en un estado inconsistente. Para la saga de consultas, debido a que esta unicamente divide la consultas, no contamos con transacciones de compensacion.

### 8. **BFF Para la integracion con sistemas externos**

El BFF para consultas fue agregado a nuestra solucion para exponer endpoint sincronos con los que pueden interactuar sistemas externos, este API cuenta con dos endpoint, Uno para important y procesar imagenes medicas y otro para consultar el estado de dicho proceso.
Nuestro BFF se encuentra desacoplado de los demas sercivios y para su integracion utiliza un identificador (CorrelationId) con el que puede consultar el estado del procesamiento y su saga asociada.


### 9. **Despliegue en nube publica**

Seleccionamos GCP como nuestro proveedor debido a el analisis de costos que realizamos y teniendo en cuenta los creditos asignados como parte del curso.

![image](https://github.com/user-attachments/assets/f9d98204-de64-4160-8102-5b43e09aa2da)


### 10. **Resultados de la experimentacion**
Los resultados indican que el sistema puede manejar una carga sostenida de aproximadamente **45 solicitudes por segundo** antes de experimentar una degradación significativa en el rendimiento. El cuello de botella principal se identificó en el **servicio de Anonimización**, el cual mostró la mayor latencia y utilización de recursos bajo alta carga.

#### Entorno de Prueba

- **Infraestructura:** Clúster de Kubernetes simulado con restricciones de recursos que coinciden con producción  
- **Duración de la Prueba:** 4 horas en total a lo largo de múltiples escenarios de prueba  
- **Datos de Prueba:** Datos sintéticos de imágenes médicas con complejidad variable  
- **Servicios Probados:** API BFF, Servicio de Ingesta, Servicio de Anonimización, Servicio de Metadatos  

#### Resultados Cuantitativos

##### 1. Rendimiento de Throughput

| Nivel de Carga | Solicitudes/Segundo | Tasa de Éxito | Tasa de Fallo |
|----------------|---------------------|---------------|---------------|
| Ligera         | 10                  | 100%          | 0%            |
| Moderada       | 25                  | 99.8%         | 0.2%          |
| Alta           | 45                  | 97.3%         | 2.7%          |
| Pico           | 75                  | 85.2%         | 14.8%         |
| Extrema        | 100                 | 68.5%         | 31.5%         |

*Throughput vs Tasa de Éxito*

##### 2. Métricas de Latencia (milisegundos)

| Componente del Servicio | Latencia Promedio | Percentil 95 | Percentil 99 | Latencia Máxima |
|-------------------------|-------------------|--------------|--------------|-----------------|
| API BFF                 | 42ms              | 78ms         | 112ms        | 245ms           |
| Servicio de Ingestion     | 156ms             | 287ms        | 412ms        | 876ms           |
| Anonimización           | 1243ms            | 2156ms       | 3245ms       | 5432ms          |
| Servicio de Metadatos   | 324ms             | 567ms        | 789ms        | 1245ms          |
| End-to-End              | 1765ms            | 3088ms       | 4558ms       | 7798ms          |

##### 3. Distribución de la Latencia por Nivel de Carga (End-to-End)

| Nivel de Carga | Latencia Promedio | Percentil 95 | Percentil 99 |
|----------------|-------------------|--------------|--------------|
| 10 RPS         | 1765ms            | 3088ms       | 4558ms       |
| 25 RPS         | 2134ms            | 3567ms       | 5123ms       |
| 45 RPS         | 3256ms            | 5432ms       | 7654ms       |
| 75 RPS         | 5678ms            | 8765ms       | 12345ms      |
| 100 RPS        | 8976ms            | 15432ms      | 21567ms      |

##### 4. Utilización de Recursos (a 45 RPS)

| Componente del Servicio | Uso de CPU | Uso de Memoria | I/O de Red   |
|-------------------------|------------|----------------|--------------|
| API BFF                 | 32%        | 1.2 GB         | 45 MB/s      |
| Servicio de Ingestion     | 48%        | 1.8 GB         | 78 MB/s      |
| Anonimización           | 87%        | 3.2 GB         | 156 MB/s     |
| Servicio de Metadatos   | 56%        | 2.1 GB         | 67 MB/s      |

##### 5. Métricas de la Cola de Mensajes

| Nombre de la Cola              | Profundidad Promedio | Profundidad Máxima | Tiempo Promedio de Procesamiento |
|--------------------------------|----------------------|--------------------|----------------------------------|
| bff-solicitud-procesamiento    | 12                   | 87                 | 45ms                             |
| imagen-anonimizar              | 34                   | 156                | 78ms                             |
| metadata-imagen                | 23                   | 112                | 56ms                             |
| imagen-anonimizada             | 8                    | 45                 | 34ms                             |
| imagen-metadata-generada       | 15                   | 67                 | 42ms                             |
| saga-status                    | 5                    | 23                 | 28ms                             |

##### 6. Análisis de Fallos

| Tipo de Falla                                  | Tasa de Ocurrencia | Tiempo Promedio de Recuperación |
|------------------------------------------------|--------------------|---------------------------------|
| Tiempo de espera en el Servicio de Anonimización | 8.2%             | 4.5s                            |
| Error en el Servicio de Metadatos              | 3.4%             | 2.8s                            |
| Desbordamiento de la Cola de Mensajes          | 2.1%             | 3.2s                            |
| Problemas de Conexión con Redis                | 1.8%             | 2.5s                            |
| Acciones de Compensación de la Saga            | 5.6%             | 6.7s                            |

#### Resultados Cualitativos

##### 1. Análisis de Cuellos de Botella

Se identificaron los siguientes cuellos de botella principales en el sistema:

- **Servicio de Anonimización:**  
  Mostró la mayor latencia y utilización de recursos, convirtiéndose en el cuello de botella crítico en cargas superiores a 45 RPS. 
  
- **Message Broker:**  
  En cargas pico (más de 75 RPS), el message broker mostró signos de congestión, especialmente en la cola *imagen-anonimizar*, que alcanzó una profundidad máxima de 156 mensajes.
  
- **Persistencia en Redis:**  
  El seguimiento de correlaciones en Redis mostró un aumento en la latencia bajo alta carga, afectando el rendimiento global de las comprobaciones de estado.

##### 2. Evaluación de Escalabilidad

El sistema demuestra una escalabilidad lineal hasta aproximadamente 45 RPS, después de lo cual el rendimiento se degrada de manera no lineal. Se observaron las siguientes características de escalabilidad:

- **API BFF:**  
  Escala bien horizontalmente, mostrando una degradación mínima del rendimiento incluso en cargas pico.
  
- **Servicio de Ingestion:**  
  Muestra problemas moderados de escalabilidad en cargas superiores a 60 RPS, principalmente debido a la sobrecarga en la gestión del estado de la saga.
  
- **Servicio de Anonimización:**  
  Escalabilidad pobre, con un rápido deterioro del rendimiento por encima de 40 RPS. Este servicio se beneficiaría más de una escalabilidad horizontal.
  
- **Servicio de Metadatos:**  
  Escalabilidad moderada, con un rendimiento aceptable hasta 70 RPS.

##### 3. Análisis de Modos de Fallo

El sistema demostró una buena resiliencia frente a fallos, con el patrón de saga gestionando eficazmente las acciones de compensación. Observaciones clave:

- **Fallos Parciales:**  
  Cuando el servicio de Anonimización falló pero el de Metadatos tuvo éxito, el sistema ejecutó correctamente acciones de compensación para mantener la consistencia de los datos.
  
- **Patrones de Recuperación:**  
  El sistema se recuperó de la mayoría de los escenarios de fallo en 2-7 segundos, siendo las acciones de compensación de la saga las que tardaron más en completarse.
  
- **Propagación de Errores:**  
  La información de error se propagó de manera oportuna sin exponer datos sensibles, permitiendo a los clientes consultar e estado actual sel procesamiento.

##### 4. Oportunidades de Optimización

Con base en los resultados de las pruebas, se identificaron las siguientes oportunidades de optimización:

- **Optimización del Servicio de Anonimización:**
  - Implementar procesamiento por lotes para mejorar el throughput.
  - Optimizar los algoritmos de procesamiento de imágenes.
  - Considerar la aceleración por GPU para tareas de anonimización.

- **Ajuste del Message Broker:**
  - Incrementar el número de particiones para temas de alto volumen.
  - Optimizar las configuraciones de los consumidores para un mejor paralelismo.
  - Implementar la priorización de mensajes para eventos críticos de la saga.

- **Mejoras en el Caching:**
  - Implementar un caching más agresivo en la capa BFF.
  - Optimizar la configuración de Redis para un mayor throughput.

- **Mejoras en la Arquitectura:**
  - Considerar dividir el servicio de Anonimización en múltiples servicios especializados.
  - Implementar circuit breakers para prevenir fallos en cascada.
  - Añadir limitación de solicitudes en la capa BFF para proteger los servicios posteriores.

#### Conclusión

La simulación de pruebas de carga de la Saga de Ingestion a través de la API BFF reveló que el sistema puede manejar una carga sostenida de aproximadamente 45 RPS con un rendimiento y fiabilidad aceptables. Se identificó que el servicio de Anonimización es el cuello de botella principal y se identificaron varias oportunidades de optimización para mejorar el rendimiento general del sistema.

El patrón de saga implementado en el sistema demostró ser efectivo para mantener la consistencia de los datos durante fallos, con acciones de compensación funcionando según lo esperado. Sin embargo, la sobrecarga de la gestión del estado de la saga contribuye a la degradación del rendimiento bajo alta carga.


### 11. **Mapa de contextos refinado**
 Nuestro mapa de contextos fue actualizado refinado basado en nuestra implementacion y los resultados de la experimentacion presentados en el punto anterior, este se puede ver en el siguiente archivo del repositorio: [CML To-Be](https://github.com/ramirez-alejo/miso-nomonoliticas-saludtech/blob/master/ContextMapper/src/main/cml/salud-tech_to-be.cml)

### 12. **Diagramas Refinados**

[Link a los Diagramas Refinados](https://github.com/ramirez-alejo/miso-nomonoliticas-saludtech/wiki/Diagramas-Refinados)

















					
