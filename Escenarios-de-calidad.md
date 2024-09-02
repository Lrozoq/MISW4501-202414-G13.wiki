# Escenarios de calidad

## Latencia
| **Atributo de Calidad** | **Requisito de Calidad** | **Escenario de Calidad** |
| --- | --- | --- |
| **Latencia** | **Registro de Agentes** | **Escenario 1: EC01**  <br>**Cuando:** hago clic en la opción "registrarse" en la plataforma de ABCall.  <br>**Dado que:** El sistema se encuentra funcionando con normalidad.  <br>**Quiero:** registrarme en el sistema.  <br>**Para que:** pueda acceder a los servicios de ABCall y gestionar la atención al cliente de las empresas que me sean asignadas.  <br>**Esto debe suceder:** el proceso de registro debe completarse en **máximo 1.5 segundos**. |
|     |     | **Escenario 2: EC02**  <br>**Cuando:** intento registrarme en la plataforma durante horas pico de actividad.  <br>**Dado que:** el servidor está procesando una gran cantidad de solicitudes concurrentes de diferentes servicios.  <br>**Quiero:** que el proceso de registro sea rápido y eficiente.  <br>**Para que:** pueda comenzar a usar la plataforma sin demoras innecesarias.  <br>**Esto debe suceder:** el registro debe completarse en **no más de 3 segundos** |
| **Latencia** | **Carga de Información de Cliente** | **Escenario 1: EC03**  <br>**Cuando:** un agente de ABCall introduce el número de identificación de un cliente en el sistema.  <br>**Dado que:** la base de datos está optimizada y funcionando correctamente.  <br>**Se requiere:** que la información del cliente se presente rápidamente en la pantalla.  <br>**Para que:** el agente pueda atender al cliente de manera eficiente y sin demoras.  <br>**Esto debe suceder:** la información debe cargarse en **menos de 1 segundo** en el 99% de las consultas. |
|     |     | **Escenario 2: EC04**  <br>**Cuando:** un agente busca la información de un cliente durante una actualización masiva de datos en el sistema.  <br>**Dado que:** el sistema está realizando procesos de mantenimiento y podría estar más lento de lo habitual.  <br>**Se requiere:** que la información del cliente esté disponible de forma oportuna.  <br>**Para que:** la calidad del servicio al cliente no se vea afectada negativamente.  <br>**Esto debe suceder:** la información debe mostrarse en **menos de 2 segundos**, incluso durante tareas de mantenimiento. |

***
## Disponibilidad
| **Atributo de Calidad** | **Requisito de Calidad** | **Escenario de Calidad** |
| --- | --- | --- |
| **Disponibilidad** | **Creación de incidentes** | **Escenario 1: EC05**  <br>**Cuando:** los clientes de ABCall utilizan el servicio.  <br>**Dado que:** El sistema se encuentra funcionando con normalidad.  <br>**Quiero:** que el sistema garantice alta disponibilidad en todos los canales de comunicación.  <br>**Para que:** los clientes puedan confiar en que el servicio estará siempre operativo y se puedan registrar incidentes <br>**Esto debe suceder:** 24/7/365. |
|     |     | **Escenario 2: EC06**   <br>**Cuando:** Los clientes de ABCall utilizan el servicio  <br>**Dado que:** Se genera una falla en los servidores.  <br>**Quiero:** Que el sistema sea capaz de detectar la falla y redirigir automáticamente las solicitudes a servidores alternativos o una infraestructura de respaldo.  <br>**Para que:** El impacto en el servicio sea mínimo y los clientes no experimenten interrupciones o tiempos de inactividad prolongados. <br>**Esto debe suceder:**  El sistema debe redirigir las solicitudes a los servidores de respaldo en menos de 5 segundos tras la detección de la falla, garantizando que los clientes continúen usando el servicio sin interrupciones visibles. |

***
## Escalabilidad
| **Atributo de Calidad** | **Requisito de Calidad** | **Escenario de Calidad** |
| --- | --- | --- |
| **Escalabilidad** | **Crecimiento de la Base de Clientes** | **Escenario 1: EC07**  <br>**Cuando:** ABCall se expande y adquiere nuevos clientes.  <br>**Dado que:** La demanda sobrepasa la capacidad de procesamiento de los nodos actuales.  <br>**Quiero:** Que se despliegue  automáticamente un nuevo nodo en la infraestructura.  <br>**Para que:**  La plataforma pueda manejar este crecimiento sin degradar el rendimiento, asegurando que los tiempos de respuesta y la calidad del servicio se mantengan consistentes. <br>**Esto debe suceder:**  cuando el uso de CPU en los nodos existentes alcance el 80%  y  El nuevo nodo debe estar operativo y redistribuyendo la carga en menos de 1 minuto |
|     |     | **Escenario 2: EC08**   <br>**Cuando:** Los clientes de ABCall utilizan el servicio  <br>**Dado que:** Se experimenta un aumento en la carga de trabajo debido a un evento inesperado, como una ola de solicitudes de soporte simultáneas.  <br>**Quiero:** que la plataforma escale verticalmente, aumentando los recursos (como CPU y memoria) en los servidores actuales.  <br>**Para que:** el sistema mantenga un rendimiento óptimo y continúe proporcionando un servicio de alta calidad. <br>**Esto debe suceder:**  Al detectar que el uso de CPU o memoria supera el 70% en los servidores. |

***
## Facilidad de integración
| **Atributo de Calidad** | **Requisito de Calidad** | **Escenario de Calidad** |
| --- | --- | --- |
| **Facilidad de Integración** | **Integración de APIs** | **Escenario 1: EC09**  <br>**Cuando:** un cliente de ABCall desea integrar su sistema de gestión interna con los servicios de ABCall utilizando APIs REST y GraphQL.  <br>**Dado que:** el equipo técnico del cliente tiene recursos limitados y requiere una integración sencilla y rápida.  <br>**Quiero:** que el sistema de ABCall ofrezca APIs bien documentadas con mecanismos de adaptación de datos y manejo de errores claros.  <br>**Para que:** la integración se realice sin interrupciones y con mínimos ajustes técnicos.  <br>**Esto debe suceder:** la integración completa debe realizarse en **menos de 3 días laborables**, con una tasa de errores de **menos del 1%** . |
|     |     | **Escenario 2: EC10**  <br>**Cuando:** un cliente necesita personalizar la integración de ABCall para adaptarse a procesos únicos y específicos de su negocio.  <br>**Dado que:** los sistemas del cliente utilizan tecnologías y formatos de datos personalizados que difieren de los estándares comunes.  <br>**Quiero:** que las APIs de ABCall sean flexibles y altamente configurables para soportar diversas necesidades técnicas.  <br>**Para que:** la integración sea rápida, eficiente y se adapte perfectamente al entorno del cliente sin requerir desarrollos extensivos.  <br>**Esto debe suceder:** las APIs deben permitir configuraciones personalizadas y la integración debe completarse en **un máximo de 5 días laborables**, asegurando una **compatibilidad del 100%** con los sistemas del cliente. |

***
## Confidencialidad
| **Atributo de Calidad** | **Requisito de Calidad** | **Escenario de Calidad** |
| --- | --- | --- |
| **Confidencialidad** | **Seguridad de datos** | **Escenario 1: EC11**  <br>**Cuando:** Un agente de ABCall accede a la información de un cliente durante una llamada.  <br>**Dado que:**  El sistema está manejando datos sensibles del cliente, como historial de llamadas y detalles de incidentes.  <br>**Quiero:** Que los datos del cliente se muestren solo al agente autorizado que maneja la llamada actual.  <br>**Para que:** Se mantenga la privacidad del cliente y se evite el acceso no autorizado a la información sensible.  <br>**Esto debe suceder:** en el 100% de los casos. |
|     |     | **Escenario 2: EC12**  <br>**Cuando:** Un usuario de ABCall intenta acceder a datos sensibles.  <br>**Dado que:** El sistema funciona con normalidad.  <br>**Quiero:** Que el acceso a los datos este restringido a usuarios autenticados y autorizados.  <br>**Para que:** se asegure que solo usuarios autenticados con permisos adecuados puedan acceder a la información.  <br>**Esto debe suceder:**  La validación del token debe completarse el 100% de las veces y en menos de 300 milisegundos antes de que cualquier dato sensible sea mostrado. |

***
## Integridad
| **Atributo de Calidad** | **Requisito de Calidad** | **Escenario de Calidad** |
| --- | --- | --- |
| **Integridad** | **Prevención de Suplantación de Identidad** | **Escenario 1: EC13**  <br>**Cuando:** Un agente de ABCall actualiza el estado de un incidente registrado por un cliente.  <br>**Dado que:** El sistema se encuentra funcionando con normalidad <br>**Quiero:** Que el sistema registre y proteja la integridad de la actualización, asegurando que no pueda ser alterada la información del cliente sin antes validar su identidad  <br>**Para que:**  Se garantice que el historial del incidente refleje con precisión todas las modificaciones realizadas y que los registros no sean alterados maliciosamente.  <br>**Esto debe suceder:** En el 100% de los casos |
|     |     | **Escenario 2: EC14**  <br>**Cuando:** Un cliente intenta acceder a su cuenta y ver su historial de incidentes y facturación.  <br>**Dado que:** El sistema se encuentra funcionando con normalidad   <br>**Quiero:** Que el sistema valide la identidad del usuario de manera robusta antes de permitir el acceso a la información.  <br>**Para que:** Se prevenga que un actor malintencionado acceda y altere datos críticos, como el historial de incidentes o la información de facturación.  <br>**Esto debe suceder: en el **100% de los casos**. |

*** 

## Listado Escenarios
[Escenarios calidad.pdf](https://github.com/user-attachments/files/16742094/Escenarios.calidad.pdf)

***
## Priorización de escenarios
[ASR Priorizados.pdf](https://github.com/user-attachments/files/16742097/ASR.Priorizados.pdf)
