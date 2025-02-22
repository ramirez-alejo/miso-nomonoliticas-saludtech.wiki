

## Diseño Experimentación (Entrega 3)

###  1. Atributos de calidad definidos en la entrega 2: 

- Escalabilidad 
- Seguridad 
- Disponibilidad 

### 2. Definición de los 3 escenarios de calidad para cada atributo de calidad 

#### 2.1. Escenarios de  Escalabilidad
##### 2.1.1. Consultas masivas con filtros específicos de metadata
| Escenario #: 1 | Escenario de consultas masivas con el uso de filtros de metadata |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Alta demanda de diferentes usuarios y sistemas, trabajos de ingestión procesando nuevas imágenes médicas, clientes consultando datos para entrenar modelos de IA y realizar análisis. |
| Estímulo | Pico de consultas con filtros comunes; se presenta una pandemia de una infección respiratoria y se dispara el número de consultas con filtros relacionados a síntomas como fiebre y estornudo, y con condiciones inflamatorias. |
| Ambiente | Producción, en operación normal |
| Artefacto | Módulo de consultas y sus bases de datos asociadas |
| Respuesta | El servicio de consultas enruta cada petición, según sus filtros, al modelo de lectura especializado correspondiente, garantizando que la alta demanda en ingestión no afecte la consulta de datos y escalando las instancias que procesan cada filtro de manera independiente. |
| Medida de la respuesta | (a) 100% de las peticiones de consulta son atendidas<br>(b) El tiempo de respuesta de las peticiones, por filtro específico, es de 5 segundos o menos.<br>(c) El sistema escala horizontalmente de manera independiente las instancias que procesan los filtros de consulta para manejar la demanda.<br>(d) Una alta demanda de ingestión no genera deadlock en las consultas. |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Tener múltiples modelos de lectura en vez de una única agregación. | Módulo de consultas (como se indica en el diagrama por medio de la línea punteada en color rojo) | Se incrementa la complejidad del sistema a cambio de escalabilidad (al poder atender un mayor número de consultas en menos tiempo y replicando una cantidad menor de información), rendimiento o eficiencia (al atender las consultas en menor tiempo). | Perder la consistencia en alguno de los almacenamientos de filtros debido a fallas en la propagación de los eventos. |
| Usar una arquitectura basada en eventos con broker de mensajería | Módulo de Ingestión y Anonimización, Módulo de consultas | Usar una arquitectura basada en eventos con broker de mensajería puede aumentar la complejidad de la arquitectura. | Aumentar la complejidad de la arquitectura e incrementar el tiempo de desarrollo. |

- *Diagrama*:
![Disponibilidad 1](https://github.com/user-attachments/assets/dcbd6b3e-06ea-4463-bb66-e58d5a7519a1)

- *Justificación*:
Debido a la gran cantidad de datos y al tamaño de la agregación de imágenes médicas, proponemos generar eventos de dominio en el módulo de ingestión para posteriormente generar pequeñas agrupaciones. Estos eventos son persistidos por manejadores de filtros (del módulo de consultas).  
Posteriormente, el módulo de consultas, aprovechando modelos de lectura especializados, invoca cada filtro para obtener la llave primaria o ID de la imagen médica que cumple el criterio y, utilizando estos IDs, consulta la agregación completa de imágenes médicas. Este método reduce significativamente la complejidad de las consultas a realizar en el motor que almacena las imágenes médicas (eliminando la necesidad de cláusulas "Where" complejas) y reduce el tiempo de respuesta en comparación con la consulta sobre la agregación completa de imágenes. También permite escalar de manera independiente los filtros; para el escenario presentado, en el que los filtros se concentran en síntomas y condiciones inflamatorias, se pueden escalar las instancias que procesan los filtros de metadatos y atributos sin escalar los demás filtros.


##### 2.1.2. Escenario de acaparamiento de recursos por parte de un usuario
| Escenario #: 2 | Un usuario acapara los recursos del sistema |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Un usuario |
| Estímulo | Un usuario realiza una gran cantidad de peticiones a la API |
| Ambiente | Producción, en operación normal |
| Artefacto | Modulo de consultas |
| Respuesta | El sistema enruta las peticiones de un usuario a la misma instancia del modulo de consultas, evitando que un usuario acapare y afecte el rendimiento para otros usuarios |
| Medida de la respuesta | (a) 100% de las peticiones de consulta son atendidas<br>(b) El tiempo de respuesta de las peticiones de consulta es menor a 1 segundo <br>(c) El sistema enruta las peticiones de un usuario a la misma instancia del modulo de consultas, evitando que un usuario acapare y afecte el rendimiento para otros usuarios |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Uso del patron Bulkhead | Modulo de consultas | Usar el patron Bulkhead requiere la introducion de un nuevo componente en la arquitectura | - Aumentar la complejidad de la arquitectura e incrementar el tiempo de desarrollo <br> - Si el sistema cuenta con pocos usuarios, el uso del patron Bulkhead puede ser innecesario
| Uso de un balanceador de carga | Modulo de consultas | Usar un balanceador de carga puede aumentar la complejidad de la arquitectura | Aumentar la complejidad de la arquitectura e incrementar el tiempo de desarrollo

- *Diagrama*:
![Bulkhead](https://github.com/user-attachments/assets/dad7048b-526d-4287-b802-2c63ba5497b0)

- *Racionale*: 
El uso del patron Bulkhead permite aislar los recursos de un usuario, evitando que un usuario acapare los recursos del sistema y afecte el rendimiento para otros usuarios. Por medio del uso de un balanceador de carga se puede enrutar las peticiones de un usuario a la misma instancia del modulo de consultas, asi si genera una demanda muy alta de peticiones no afectara el rendimiento de otros usuarios.


##### 2.1.3. Anomalía de Recursos (Memory Leak) en el Microservicio de Ingestión
| Escenario #: 3 | Un memory leak en el microservicio de Ingestión |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | El microservicio de Ingestión |
| Estímulo | Un memory leak en el microservicio de Ingestión |
| Ambiente | Producción, en operación normal |
| Artefacto | Modulo de Ingestión |
| Respuesta | El sistema detecta el memory leak y reinicia el microservicio de Ingestión |
| Medida de la respuesta | (a) 100% de las peticiones de ingestion son atendidas<br>(b) El tiempo de respuesta de las peticiones de ingestion es menor a 1 segundo <br>(c) El sistema detecta el memory leak y reinicia el microservicio de Ingestión en menos de 60 segundos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Uso de un orquestador de contenedores | Modulo de Ingestión | Usar un orquestador de contenedores puede aumentar la complejidad de la arquitectura | Aumentar la complejidad de la arquitectura e incrementar el tiempo de desarrollo
| Uso de un sistema de monitoreo | Modulo de Ingestión | Usar un sistema de monitoreo puede aumentar la complejidad de la arquitectura | Aumentar la complejidad de la arquitectura e incrementar el tiempo de desarrollo

- *Diagrama*:
![OrquestadorContenedores](https://github.com/user-attachments/assets/9a0bc885-5f21-4734-a4c5-ce68bfe8a5cf)

- *Racionale*:
Utilizar un orquestador de contenedores como Kubernetes, junto con un sistema de monitoreo, permite detectar rápidamente un memory leak y reiniciar automáticamente el microservicio de Ingestión en menos de 60 segundos.




#### 2.2. Escenarios de Seguridad 

##### 2.2.1.  Protección contra intrusión maliciosa (ataque externo)

| Escenario #: 4 | Un atacante externo intenta realizar una inyección de código en endpoints críticos de la API |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Un atacante externo |
| Estímulo | Intento de inyección de código (SQL injection o similar) en uno de los endpoints críticos de la API |
| Ambiente | Producción, en operación normal |
| Artefacto | Servicio de Ingestión y Anonimización y sus bases de datos asociadas |
| Respuesta | El sistema rechaza las peticiones maliciosas y registra el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos |
| Medida de la respuesta | (a) 100% de los datos sensibles permanecen protegidos<br>(b) Generación de alerta en el sistema de monitoreo en < 60 segundos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Añadir un sidecar de seguridad con logica para validar las peticiones | Servicio de Ingestión y Anonimización | Añadir un sidecar de seguridad puede aumentar la complejidad de la arquitectura | Reducir la velocidad de ingestion y anonimizacion
| Añadir un firewall de aplicaciones web | Servicio de Ingestión y Anonimización | Añadir un firewall de aplicaciones web puede aumentar la complejidad de la arquitectura | Rechazar peticiones legítimas


- *Diagrama*:
![SideCar](https://github.com/user-attachments/assets/025b2a33-42e9-4a0d-be51-b1cf4494eafb)

- *Racionale*:
El uso de un sidecar de seguridad con logica para validar las peticiones permite rechazar las peticiones maliciosas y registrar el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos. Por otro lado, el uso de un firewall de aplicaciones web permite rechazar las peticiones maliciosas y registrar el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos.

##### 2.2.2.  Protección contra fuga de información (ataque interno)

| Escenario #: 5 | Un usuario interno administrador intenta acceder a información  sin anonimizar de un proveedor diferente al pais diferente al pais donde se encuentra asignado |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Un usuario interno administrador |
| Estímulo | Intento de acceso a información sin anonimizar de un proveedor diferente al pais donde se encuentra asignado |
| Ambiente | Producción, en operación normal | 
| Artefacto | Servicio de Ingestión y Anonimización y sus bases de datos temporales |
| Respuesta | El sistema rechaza las peticiones maliciosas y registra el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos |
| Medida de la respuesta | (a) 100% de los datos sensibles permanecen protegidos<br>(b) Generación de alerta en el sistema de monitoreo en < 60 segundos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Añadir un sidecar de seguridad con logica para validar las peticiones | Servicio de Ingestión y Anonimización | Añadir un sidecar de seguridad puede aumentar la complejidad de la arquitectura | Reducir la velocidad de ingestion y anonimizacion
| Añadir un firewall de aplicaciones web | Servicio de Ingestión y Anonimización | Añadir un firewall de aplicaciones web puede aumentar la complejidad de la arquitectura | Rechazar peticiones legítimas

- *Diagrama*:
![SideCar_0](https://github.com/user-attachments/assets/a0479634-6060-4f7a-bf9b-c790190a9309)

- *Racionale*:
El uso de un sidecar de seguridad con logica para validar las peticiones permite rechazar las peticiones maliciosas y registrar el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos. Por otro lado, el uso de un firewall de aplicaciones web permite rechazar las peticiones maliciosas y registrar el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos.



##### 2.2.3.  Escenario de manipulación de datos en tránsito 

| Escenario #: 6 | Un atacante intenta manipular los datos en tránsito |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Un atacante |
| Estímulo | Intento de manipulación de los datos en tránsito |
| Ambiente | Producción, en operación normal |
| Artefacto | Servicio de Ingestión y Anonimización y sus bases de datos temporales |
| Respuesta | El sistema rechaza las peticiones maliciosas y registra el evento para auditoría, sin filtrar información sensible ni comprometer la base de datos |
| Medida de la respuesta | (a) 100% de los datos sensibles permanecen protegidos<br>(b) Generación de alerta en el sistema de monitoreo en < 60 segundos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Uso de un protocolo de comunicación seguro | Servicio de Ingestión y Anonimización | Usar un protocolo de comunicación seguro puede aumentar la complejidad de la arquitectura | Aumentar la complejidad de la arquitectura e incrementar el tiempo de desarrollo
| Agregar una firma a los mensajes usando un certificado digital a acada uno de los eventos generados en el sistema, para garantizar la integridad de los datos | Servicio de Ingestión y Anonimización | Agregar una firma a los mensajes usando un certificado digital requiere de trabajo adicional de infraestructura para la generacion y manejo de los certificados | Vencimiento de los certificados o perdida de mensajes por problemas de sincronización (generacion de la firma con un certificado y verificacion con otro)

- *Diagrama*:
![Firmado](https://github.com/user-attachments/assets/94d63436-e4c0-42cd-8347-bf406a7d4e0b)

- *Racionale*:
El uso de un protocolo de comunicación seguro permite rechazar las peticiones maliciosas y registrar el evento para auditoría, admitir datos manipulados ni comprometer la base de datos. Por ejemplo un proveedor podria intentar manipular los datos de otros proveedores para simular que le pertenecen y asi al momento de la compensacion se le pague a el, si el mensaje es firmado con un certificado digital se garantiza la integridad de los datos y se evita la manipulacion de los datos en transito ya que al hacer cualquier cambio en el mensaje la firma no coincidira con el mensaje y se rechazara la peticion.


#### 2.3. Escenarios de  Disponibilidad

##### 2.3.1.  Fallo de un nodo de procesamiento de datos y recuperación automática 
| Escenario #:7 | Fallo de un nodo de procesamiento de datos y recuperación automática |
|----------------|-------------------------------------------------------------------------------------------|
| Fuente | Un fallo inesperado en un nodo de procesamiento  |
| Estímulo | Un servidor de procesamiento fallando |
| Ambiente | Producción, en operación normal con tráfico real de ingestión de datos|
| Artefacto | Nodo de procesamiento dentro del servicio de ingestión y procesamiento de datos |
| Respuesta | El sistema redirige la carga automáticamente a otros nodos disponibles sin interrumpir el flujo de datos |
| Medida de la respuesta | Tiempo de recuperación menor a 30 segundos sin pérdida de datos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Balanceador de carga | Capacidad de distribuir la carga de manera eficiente | Aumento en la latencia por redirección de tráfico |  Configuración incorrecta puede causar desequilibrios en la distribución | 
| Estrategias de failover con nodos redundantes | Sincronización y replicación de datos entre nodos | Mayor costo por infraestructura redundante | Riesgo de sobrecarga en los nodos restantes | 

- *Justificación*: La capacidad del sistema para recuperarse rápidamente ante la falla de un nodo es clave para garantizar la disponibilidad del servicio sin interrupciones. La combinación de balanceo de carga y failover con nodos redundantes permite distribuir la carga eficientemente y redirigir el tráfico de manera automática en caso de falla, minimizando el impacto en el procesamiento de datos médicos. 

| Diagrama |
|------------------------|
| ![image](https://github.com/user-attachments/assets/c396f83a-c942-4f44-9fda-70a136d63fd1) | 



##### 2.3.2.  Fallo de un microservicio y recuperación sin afectar la disponibilidad general
| Escenario #: 8 | Fallo de un microservicio y recuperación sin afectar la disponibilidad general |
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


- *Justificación*:  En un entorno de procesamiento de imágenes médicas, la arquitectura basada en microservicios y comunicación por eventos permite manejar fallos de forma graceful, asegurando la continuidad del servicio sin interrupciones visibles para el usuario. Gracias al balanceo de carga, las solicitudes se redirigen automáticamente a instancias operativas. 


| Diagrama |
|------------------------|
| ![image](https://github.com/user-attachments/assets/131a8253-8441-4dce-8d1f-37f8b9e443fe) |
| El ejemplo ilustra solo un bff con sus microservicios, los otros expuestos estan para ver el ambiente general de STA|

##### 2.3.3. Fallo en la base de datos con información ya procesados y continuidad del servicio
| Escenario #: 9 | Fallo en la base de datos con información ya procesados y continuidad del servicio |
|----------------|----------------------------------------------------------------|
| Fuente | Falla en la base de datos con información ya procesados por caída del servidor o corrupción de datos |
| Estímulo | La base de datos deja de responder o se vuelve inaccesible |
| Ambiente | Producción, en operación normal con múltiples solicitudes concurrentes |
| Artefacto | Base de datos para los datos ya procesados |
| Respuesta | El sistema conmuta automáticamente a una réplica secundaria modo lectura/escritura, asegurando continuidad del servicio |
| Medida de la respuesta | Tiempo de conmutación menor a 15 segundos |

| Decisión arquitectural | Punto de Sensibilidad | Trade-off | Riesgo |
|------------------------|-----------------------|-----------|--------|
| Replicación en tiempo real de la base de datos | Sincronización continua entre instancias | Aumento del uso de recursos y complejidad en la gestión | Posible inconsistencia de datos en eventos de conmutación inesperados |
| Mecanismo de failover automático con detección de fallos | Minimizar tiempo de inactividad | Requiere monitoreo constante para evitar activaciones innecesarias | Conmutación accidental si hay falsos positivos en la detección de fallos |
| Uso de caché distribuida para reducir carga en la base de datos | Mejorar disponibilidad ante fallas transitorias | Datos en caché pueden no estar actualizados en tiempo real | Necesidad de definir estrategias adecuadas de invalidación |

- *Justificación*:  La disponibilidad ininterrumpida del sistema es fundamental para el procesamiento de los datos. Para evitar interrupciones en el flujo de trabajo, se implementan estrategias de replicación y failover automático, asegurando un tiempo de conmutación mínimo en caso de fallos. Implementar estrategias de replicación, *failover* automático permite garantizar un tiempo de conmutación mínimo, evitando interrupciones. Estas prácticas aseguran que los profesionales de la salud puedan acceder a la información cuando la necesiten, minimizando riesgos operacionales en entornos criticos.  


| Diagrama |
|------------------------|
| ![image](https://github.com/user-attachments/assets/07461472-8de4-4e24-a52d-0b02c8376263) |

Es importante destacar que este diseño utiliza CQRS, pero no como una estrategia de disponibilidad, sino para mejorar la escalabilidad del sistema. CQRS permite manejar de manera eficiente la alta demanda de ingesta y consulta de datos, separando las operaciones de lectura y escritura. Sin embargo, en este escenario de disponibilidad, la estrategia clave no es CQRS, sino los mecanismos de replicación y failover, que garantizan la continuidad del servicio ante posibles fallos en la base de datos.
