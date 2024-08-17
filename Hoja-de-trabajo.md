# Objetivos de negocio
* Crecimiento del 15% anual en la base de clientes durante los próximos 5 años.
* Reducción del costo total de manejo de incidentes en un 15% en comparación con los competidores más cercanos durante los próximos 5 años.


***
# Restricciones de negocio
* **El equipo de trabajo no podrá ser de más de 4 personas:** Esta restricción limita el tamaño del equipo de desarrollo y arquitectura, lo que significa que todo el diseño y la implementación deben ser manejables por un equipo pequeño.
* **El proyecto debe completarse en 16 semanas, con 8 semanas dedicadas al diseño de la arquitectura y 8 semanas al desarrollo de la primera versión de la aplicación:** Esta restricción impone un límite estricto en el tiempo disponible para completar tanto el diseño arquitectónico como el desarrollo inicial.

***
# Restricciones de tecnología

**1. Backend de la Aplicación:**

> El backend debe ser desarrollado exclusivamente en _**Python**_ utilizando el framework _**FastAPI**_ para la creación de APIs RESTful.

**2. Frontend Web:**

> La interfaz web debe ser desarrollada utilizando _**React**_ como biblioteca de JavaScript, acompañada de JavaScript o TypeScript según la preferencia del equipo.

**3. Aplicación Móvil:**

> El desarrollo de la aplicación móvil debe realizarse en _**React Native**_ para asegurar una base de código única para plataformas Android e iOS.

**4. Contenedores:**

> El despliegue de la aplicación debe realizarse utilizando _**Docker**_ para la contenedorización. Se debe asegurar que todas las partes de la aplicación estén correctamente empaquetadas y desplegadas en contenedores.

**5. Infraestructura en la Nube:**

> Los servicios de la aplicación deben ser desplegados en _**Google Cloud Platform (GCP)**_ de forma exclusiva. El despliegue de las aplicaciones en contenedores debe realizarse mediante _**Cloud Run**_ para garantizar la escalabilidad y administración automática de la infraestructura.

**6. Integración Continua / Despliegue Continuo (CI/CD):**

> El pipeline de CI/CD debe ser configurado utilizando **_Github Actions_** para gestionar el flujo de integración y despliegue continuo, asegurando que todos los cambios en el código sean probados y desplegados automáticamente.

**7. Calidad del Código:**

> Para asegurar la calidad del código, se debe utilizar _**Sonar**_ para el análisis estático del código, identificando y corrigiendo posibles vulnerabilidades, problemas de calidad, y asegurando adherencia a las mejores prácticas de codificación.

**8. Control de Versiones:**

> El sistema de control de versiones a utilizar será _**Github**_ de forma exclusiva, garantizando la gestión centralizada del código fuente y facilitando la colaboración entre los desarrolladores.

***
# Requisitos de calidad
* **Latencia:** El sistema debe garantizar que toda la información requerida por un gesto en el callcenter, como la vista 360 del usuario y el historial de incidentes, se cargue en menos de 1.5 segundos después de que el usuario proporcione su número de identificación.
* **Disponibilidad:** El sistema de ABCall debe garantizar una alta disponibilidad en todos los canales de comunicación posibles, ofreciendo un servicio 7x24x365, para asegurar que siempre esté operativo y accesible para los usuarios, incluso en situaciones de emergencia.

***
# Backlog de arquitectura
[Tablero Jira Backlog arquitectura](https://proyecto-abcall-grupo13.atlassian.net/jira/software/projects/BARQ/boards/1)