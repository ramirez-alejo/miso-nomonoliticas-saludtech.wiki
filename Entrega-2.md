# Punto de vista de contexto
![image](https://github.com/user-attachments/assets/325bb6fd-2afa-4ea8-b3bc-2b103d65a612)
### Justificación
- El sistema ha sido diseñado en tres etapas principales: Ingestión/Anonimización, Procesamiento y Distribución. Cada una de estas etapas representa un conjunto de funcionalidades clave que garantizan el cumplimiento de seguridad, escalabilidad y disponibilidad en el manejo de datos médicos, en alineación con las regulaciones como HIPAA.
- Se han utilizado sidecars en diferentes servicios críticos para mejorar seguridad, escalabilidad y observabilidad, asegurando que las funciones esenciales del sistema puedan evolucionar sin afectar el núcleo principal.
- En un sistema de datos médicos multi-regional es fundamental comprender que cada país tiene sus propias normativas y regulaciones sobre la privacidad, seguridad y almacenamiento de la información médica. Adaptar el core del sistema a cada una de estas reglas sería un error, ya que lo haría complejo, difícil de mantener y propenso a fallos.

Para garantizar que el sistema cumpla con las normas locales sin afectar su núcleo, los sidecars juegan un papel clave al encargarse de funciones:
- Filtrado de datos según normativa, control de accesos diferencias y por último adaptación a formatos de datos específicos
- Se han implementado sidecars en Ingestión, Etiquetado y Metadatos, Almacenamiento y Acceso a Datos.
- Sidecar de Ingestión:  Este sidecar protege la integridad y privacidad de los datos médicos antes de que ingresen al sistema. En entornos médicos, el cumplimiento de normativas como HIPAA o GDPR exige que los datos sensibles sean manejados con extremo cuidado.
- Sidecar de Etiquetado y Metadatos: En un sistema de datos médicos, la búsqueda y clasificación eficiente de información es clave. Sin una buena organización, encontrar un registro específico puede volverse extremadamente lento o hasta imposible. Estandariza la información para compartirla entre sistemas médicos distintos lo que resulta facilitar las consultas posteriormente
- Sidecar de Almacenamiento y Acceso a Datos:  Los registros médicos contienen información extremadamente sensible, por lo que el acceso debe estar controlado estrictamente. Este sidecar protege la base de datos mediante autenticación, permisos y auditoría.
- Los event brokers garantizan que los sistemas sean escalables y desacoplados Entre Gestión de Proveedores y Atribución juega un papel clave en la sincronización y automatización de pagos. Actúa como un mediador que captura eventos generados por el uso de datos  Entre Ingestión y Procesado, evitan la sobrecarga del sistema, asegurando que ningún dato se pierda y permitiendo balancear la carga. Finalmente, entre Almacenamiento y Acceso a Datos, optimizan el rendimiento, mejoran la seguridad y facilitan auditoría y control de acceso.

- **Puntos de sensibilidad**:

La implementación de sidecars en servicios críticos introduce una capa adicional de seguridad, escalabilidad y observabilidad. Sin embargo, su correcta configuración y mantenimiento es clave, ya que una mala gestión podría generar latencias innecesarias o cuellos de botella en el procesamiento de datos.

La integración de event brokers mejora el desacoplamiento y la escalabilidad, pero también introduce nuevos desafíos en términos de monitoreo y confiabilidad.
La adaptación del sistema a regulaciones locales sin modificar su núcleo es una estrategia clave para la mantenibilidad. Sin embargo, garantizar el cumplimiento normativo a través de sidecars requiere un monitoreo constante para asegurar que las normativas cambiantes sean correctamente aplicadas sin afectar la funcionalidad del sistema.
La segmentación del sistema en tres etapas principales (Ingestión/Anonimización, Procesamiento y Distribución) ayuda a organizar las funcionalidades clave, pero también puede generar complejidad en la gestión de la latencia y el flujo de datos si no se implementan mecanismos de control adecuados.

- **Puntos de tradeoff:**

El uso de sidecars permite desacoplar responsabilidades clave sin modificar el core del sistema, pero a su vez incrementa la cantidad de componentes a gestionar. Esto puede aumentar la carga operativa y la dificultad en la depuración de errores.
Los event brokers garantizan un sistema escalable y desacoplado, pero introducen latencia adicional en la comunicación entre servicios. 
La implementación de sidecars para control de acceso, auditoría y filtrado de datos médicos mejora la seguridad del sistema, pero puede incrementar el consumo de recursos y requerir una infraestructura más robusta para mantener un rendimiento óptimo.

# Punto de vista funcional
## Tipo Componente&Conector
![Componente Conector](https://github.com/user-attachments/assets/6e55cf55-cd0f-40b7-ad45-acd1397d3dfe)
### Decisiones de diseño y descripción
- El diagrama presenta varios microservicios diseñados siguiendo los principios de DDD. La definición de nuestros servicios se basa en los contextos, aunque no de manera estrictamente 1-1. En algunos casos, como el contexto de Ambiente-Dedicado, sus componentes se generan a partir de instancias adicionales de los microservicios definidos en el diagrama (por ejemplo, el de procesamiento para el entrenamiento de IA). Esto se debe a que mantienen la misma funcionalidad base, pero operan en un entorno aislado y con una configuración diferente.
- Nuestros servicios se comunican mediante el intercambio de mensajes a través de un broker de mensajería. Esto permite reducir el acoplamiento y garantizar que nunca se procesen datos de dos partners en la misma máquina.
Nuestros servicios implementan el patrón de coreografía, ya que la naturaleza del sistema nos permite utilizar consistencia eventual. 
Contamos con tres aplicaciones web y BFFs para las interfaces de usuario: una destinada a la administración de proveedores y la gestión del ciclo de vida de la carga de información, otra para los clientes 'Standard' y una tercera para los clientes 'Pro' y 'Enterprise', que opera en entornos dedicados e incluye funcionalidades adicionales.
- **Puntos de sensibilidad**:
Utilizamos múltiples brokers de eventos para la comunicación y el enrutamiento de eventos. Contamos con un broker global y otro específico para cada instancia dentro de la zona geográfica donde se almacenan los datos, lo que proporciona aislamiento (Cumplimiento de HIPAA)  tanto de la información como de posibles fallos.
- **Puntos de tradeoff**:
El uso de broker de mensajería aumenta la complejidad del sistema. Dado que es crucial controlar las instancias en las que se procesan los datos, la infraestructura debe adaptarse a los requerimientos del broker. Por ello, es fundamental contar con múltiples instancias del broker.

## Tipo Modulo
![Funcional - Modulo](https://github.com/user-attachments/assets/9fcb3dd6-9418-4a23-964c-8a94a10f9304)
### Decisiones de diseño y descripción
- El diseño de nuestro sistema se basa principalmente en el patrón de modelo de dominio combinado con la inversión de dependencias. Cada módulo esencial está organizado en tres capas: aplicación, dominio e infraestructura. En esta arquitectura, la capa de dominio se mantiene completamente aislada y libre de dependencias externas.
- **Puntos de sensibilidad:**
A través de la inversión de dependencias y la separación del dominio, diseñamos un sistema desacoplado con componentes de responsabilidad única. Gracias a la coreografía de eventos, cada componente conoce solo lo necesario y se mantiene completamente independiente.
- **Puntos de tradeoff:**
La coreografía aumenta la complejidad en la revisión y corrección de errores, lo que hace necesario disponer de trazas y registros completos para diagnosticar fallas de manera efectiva.

# Diagrama de entidades
## Punto de vista de información
![Informacion - Modulo](https://github.com/user-attachments/assets/2514f001-02fd-41f9-a937-fad241e62969)
### Decisiones de diseño y descripción
- El diagrama ofrece una visión general de las entidades, objetos de valor y agregaciones dentro del sistema. En términos generales, podemos decir que contamos con cuatro tipos distintos de agregaciones.
Proveedor, Usuario, Imagen Diagnostico y Consulta.
- En el diagrama plasmamos los diferentes objetos de dominio evitando asociaciones entre objetos raíz y otros objetos de negocio donde es posible.
- **Puntos de sensibilidad:**
La agregación de Imagen se extiende a través de múltiples contextos, pero esto obedece a la naturaleza de nuestro dominio donde las imágenes de diagnóstico son el punto principal de las operaciones de múltiples servicios como la ingestión, procesamiento y entrenamiento de modelos además de las consultas. Las consultas se descomponen como trabajo de consulta dado el volumen de información y que es un proceso asíncrono.
- **Puntos de tradeoff:**
Debe considerarse el uso de la agregación de imágenes y utilizarla solo cuando sea necesario. Por ejemplo, si se realiza una consulta basada en factores presentes en los metadatos, es recomendable filtrar utilizando el objeto valor en lugar de la agregación completa y en este caso la agregación sólo se emplea al momento de exportar los datos.

# Requerimientos de calidad prioritarios
## Seguridad
La expansión a EE.UU. requiere el cumplimiento de la ley HIPAA, la cual impone estrictos requerimientos de seguridad y privacidad de datos médicos. Se debe proteger el sistema contra ataques cibernéticos, accesos no autorizados y fugas de información, minimizando vulnerabilidades en almacenamiento y transmisión de datos. Al final la seguridad debe implementarse en todas las capas del sistema, desde la ingestión de datos hasta su procesamiento y visualización.
- Se debe garantizar que bajo operación normal, únicamente los usuarios y sistemas autorizados pueden acceder a la información el 100 % de las veces.

## Escalabilidad
Se proyecta un crecimiento significativo al atender hasta un 5% de los 600 mil centros de salud en EE.UU., lo que implica manejar grandes volúmenes de datos. Es fundamental que la infraestructura pueda adaptarse sin degradar el rendimiento y teniendo en cuenta los retos que involucra cada país.
- Se debe garantizar que en operación normal, el sistema puede procesar la ingestión de la información de hasta 100 centros médicos de forma paralela en un periodo de 24 horas.

## Disponibilidad
l sistema debe estar disponible 24/7 para procesar y presentar datos médicos de manera confiable, minimizando interrupciones en la prestación del servicio basado en la automatización que es clave para eliminar procesos manuales en la ingestión, anonimización y presentación de datos, asegurando continuidad operativa
Dado que se espera manejar datos de hasta 30,000 centros de salud en EE.UU. (5% del TAM), se necesita una arquitectura altamente disponible que soporte el crecimiento exponencial y garantice acceso sin fallas.
- Se debe garantizar que dada la operación normal del sistema, se tiene una disponibilidad (SLA) del 99.8% anual, para los servicio de ingestión y acceso a datos.

![image](https://github.com/user-attachments/assets/338b2f02-6927-4836-98d3-5d7e9400a1c8)








