# Experimentacion

## 1. Escenarios de calidad

#### 1.1. Escenarios de  Escalabilidad
##### 1.1.1. Consultas masivas con filtros específicos de metadata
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

| Diagrama |
|------------------------|
|![Disponibilidad 1](https://github.com/user-attachments/assets/dcbd6b3e-06ea-4463-bb66-e58d5a7519a1) |

- *Justificación*:
Debido a la gran cantidad de datos y al tamaño de la agregación de imágenes médicas, proponemos generar eventos de dominio en el módulo de ingestión para posteriormente generar pequeñas agrupaciones. Estos eventos son persistidos por manejadores de filtros (del módulo de consultas).  
Posteriormente, el módulo de consultas, aprovechando modelos de lectura especializados, invoca cada filtro para obtener la llave primaria o ID de la imagen médica que cumple el criterio y, utilizando estos IDs, consulta la agregación completa de imágenes médicas. Este método reduce significativamente la complejidad de las consultas a realizar en el motor que almacena las imágenes médicas (eliminando la necesidad de cláusulas "Where" complejas) y reduce el tiempo de respuesta en comparación con la consulta sobre la agregación completa de imágenes. También permite escalar de manera independiente los filtros; para el escenario presentado, en el que los filtros se concentran en síntomas y condiciones inflamatorias, se pueden escalar las instancias que procesan los filtros de metadatos y atributos sin escalar los demás filtros.



#### 1.2. Escenarios de  Disponibilidad

##### 1.2.1.  Fallo de un microservicio y recuperación sin afectar la disponibilidad general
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


- *Justificación*:  En un entorno de procesamiento de imágenes médicas, la arquitectura basada en microservicios y comunicación por eventos permite manejar fallos de forma graceful, asegurando la continuidad del servicio sin interrupciones visibles para el usuario. Gracias al balanceo de carga, las solicitudes se redirigen automáticamente a instancias operativas. Gracias al uso de sagas con el alamacenamiento de esto en Redis se pueden seguir procesando transacciones distribuidas aun cuando un nodos involucrado en el procesamiento falla.



| Diagrama |
|------------------------|
|  ![Docker restart](https://github.com/user-attachments/assets/d30ea80b-b504-4de8-aba6-133dae464017)| 


#### 1.3. Escenarios de Seguridad

##### 1.3.1 Protección contra fuga de información sensible en errores
| Escenario #: 10 | Protección contra fuga de información sensible en errores |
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

					
