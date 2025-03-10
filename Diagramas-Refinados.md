
# Punto de vista funcional
## Tipo Componente&Conector
![Componente Conector Refinado](https://github.com/user-attachments/assets/0797fe91-08c6-47df-b829-2bd205872ac5)

### Decisiones de diseño y descripción
- El diagrama presenta varios microservicios diseñados siguiendo los principios de DDD. La definición de nuestros servicios se basa en los contextos, aunque no de manera estrictamente 1-1. En algunos casos, como el contexto de Ambiente-Dedicado, sus componentes se generan a partir de instancias adicionales de los microservicios definidos en el diagrama (por ejemplo, el de procesamiento para el entrenamiento de IA). Esto se debe a que mantienen la misma funcionalidad base, pero operan en un entorno aislado y con una configuración diferente.
- Nuestros servicios se comunican mediante el intercambio de mensajes a través de un broker de mensajería. Esto permite reducir el acoplamiento y garantizar que nunca se procesen datos de dos partners en la misma máquina.
Nuestros servicios implementan el patrón de orquestador, ya que la naturaleza del sistema nos permite utilizar consistencia eventual. 

## Tipo Modulo
![Funcional - Modulo Ajustado](https://github.com/user-attachments/assets/e4b8d0e9-da85-482b-8954-bc25cb9520d0)

### Decisiones de diseño y descripción
- El diseño de nuestro sistema se basa principalmente en el patrón de modelo de dominio combinado con la inversión de dependencias. Cada módulo esencial está organizado en tres capas: aplicación, dominio e infraestructura. En esta arquitectura, la capa de dominio se mantiene completamente aislada y libre de dependencias externas. Algunos projectos tienen sub-componentes asociados con el sub-dominio y comparten lo necesario con otros componenetes del mismo sub-dominio.


# Diagrama de entidades
## Punto de vista de información
![Diagrama de Clases](https://github.com/user-attachments/assets/d6f07d5d-610c-4b93-adbc-e4ecb824d74c)

### Decisiones de diseño y descripción
- El diagrama ofrece una visión general de las entidades, objetos de valor y agregaciones dentro del sistema. En términos generales, podemos decir que contamos con distintos tipos de agregaciones.
Proveedor, Usuario, Imagen Diagnostico y Consulta.
- En el diagrama plasmamos los diferentes objetos de dominio evitando asociaciones entre objetos raíz y otros objetos de negocio donde es posible.

