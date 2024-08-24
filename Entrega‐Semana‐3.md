# 1. Hoja de trabajo escenarios de calidad en la que se incluyen al menos dos escenarios por requisito definido que  permitan validar posteriormente los ASR del proyecto (30 puntos) 

[Requisitos y escenarios de calidad.pdf](https://github.com/user-attachments/files/16738276/Requisitos.y.escenarios.de.calidad.pdf)


# 2. Documento con historias de usuario (alto nivel funcional y detalladas arquitectura) en la plataforma seleccionada. Priorización. (40 puntos)

* Se incluyen las historias de usuario web y móvil para el proyecto 

* Se realiza la priorización de las historias según la importancia 

* Se define la capacidad del grupo en términos de puntos de historia

## Link historias de usuarios Funcionales
https://misw-uniandes.atlassian.net/jira/software/projects/ABC/boards/1/backlog

## Link historias de usuario de arquitectura
https://misw-uniandes.atlassian.net/jira/software/projects/ABCA/boards/2/backlog

La velocidad del equipo para un sprint de 2 semanas es de 20 puntos de historia de usuario 
![image](https://github.com/user-attachments/assets/f371582f-af33-4315-9f22-e7357ba8d4d0)

![image](https://github.com/user-attachments/assets/8491af25-149f-4781-abef-f4d9ea8bc1d6)


# 3. Documento de estrategia de pruebas (6 puntos)

* Componentes a probar 

* Alcance de las pruebas (unitarias, módulo, integrales) 

* Tipos de pruebas (manuales, automáticas, rendimiento, usabilidad, seguridad, internacionalización)

[estrategia-pruebas.pdf](https://github.com/user-attachments/files/16738184/estrategia-pruebas.pdf)


# 4. Definición de frameworks y ambientes(4 puntos) 

* Framework para pruebas

* Framework para el componente web, alineado con test e internacionalización

* Framework para el componente móvil, alineado con test e internacionalización

* Ambiente cloud para backend, herramientas para test

## Framework para pruebas 

### Pruebas de Frontend Web 

Cypress: Cypress es un framework de pruebas end-to-end diseñado para aplicaciones web modernas. Ofrece una integración fluida con Angular, lo que facilita la creación y ejecución de pruebas automatizadas para verificar la funcionalidad y la experiencia de usuario en el frontend web de ABCall. 

### Pruebas de Rendimiento 

JMeter: Apache JMeter es una herramienta de pruebas de rendimiento y carga, ideal para evaluar cómo se comporta el backend de FastAPI bajo diferentes condiciones de carga. JMeter permite simular múltiples usuarios concurrentes, midiendo el rendimiento y detectando posibles cuellos de botella en el sistema. 

### Pruebas para Aplicaciones Móviles 

Appium: Para las pruebas de la aplicación móvil desarrollada con Ionic, Appium es una excelente opción. Appium es una herramienta de pruebas de automatización para aplicaciones móviles que soporta tanto iOS como Android. Es compatible con Ionic y permite escribir pruebas en diversos lenguajes de programación, integrándose fácilmente en un flujo de CI/CD. 

### Framework para el componente web, alineado con test e internacionalización 

Angular es un framework robusto para el desarrollo de aplicaciones web, que ofrece una amplia gama de funcionalidades que facilitan el desarrollo de aplicaciones escalables y de alto rendimiento. Es una excelente elección para construir la interfaz de usuario de ABCall. 

Angular se integra de manera fluida con Cypress, permitiendo pruebas end-to-end, pruebas de integración y pruebas unitarias. Cypress es ideal para probar las rutas, componentes y flujos de usuario dentro de la aplicación web. 

### Internacionalización (i18n) 

Angular i18n ofrece soporte nativo para internacionalización a través de su módulo i18n. Este módulo permite definir traducciones y adaptar la interfaz de la aplicación para múltiples idiomas. Con i18n, puedes gestionar fácilmente las cadenas de texto en diferentes idiomas y configurar la localización para fechas, números y monedas. 

### Framework para el componente móvil, alineado con test e internacionalización 

Ionic es un framework poderoso para el desarrollo de aplicaciones móviles híbridas. Basado en tecnologías web como HTML, CSS y JavaScript, y con integración a Angular, Ionic permite construir aplicaciones móviles que funcionan en iOS y Android con una única base de código. 

Para pruebas de la aplicación móvil desarrollada con Ionic, Appium es una de las mejores opciones. Appium es una herramienta de automatización de pruebas para aplicaciones móviles que soporta tanto aplicaciones nativas como híbridas, incluyendo aquellas desarrolladas con Ionic. 

### Internacionalización (i18n) 

ngx-translate: Ionic, al estar basado en Angular, se beneficia de las mismas herramientas de internacionalización. ngx-translate es ideal para gestionar traducciones en la aplicación móvil. Permite la carga dinámica de archivos de idioma y cambios de idioma en tiempo real, mejorando la experiencia del usuario en un entorno multilingüe. 

### Ambiente cloud para backend, herramientas para test 

AWS es una plataforma de servicios en la nube ampliamente utilizada que ofrece una infraestructura robusta y escalable para desplegar y operar aplicaciones backend. Para el proyecto ABCall, se ha decidido utilizar AWS para alojar el backend, aprovechando los siguientes servicios: 

Amazon RDS (PostgreSQL): Base de datos relacional administrada para almacenar y gestionar los datos de la aplicación. 

Amazon EKS (Elastic Kubernetes Service): Para orquestar contenedores usando Kubernetes, lo que permite una gestión eficiente y escalable de los servicios backend. 

### Herramientas para Pruebas en el Backend 

Cypress: Aunque Cypress se utiliza principalmente para pruebas de frontend, también puede ser configurado para realizar pruebas end-to-end que involucren llamadas a la API del backend, validando el flujo completo de la aplicación. 

JMeter: Apache JMeter es esencial para realizar pruebas de rendimiento y carga en el backend, evaluando cómo responde la API de FastAPI bajo diferentes niveles de estrés. Permite simular múltiples usuarios concurrentes, medir tiempos de respuesta y detectar posibles cuellos de botella. 

Postman: Para pruebas automatizadas y manuales de las APIs. Postman es una herramienta flexible que permite definir, probar y documentar las APIs REST. Se puede integrar en pipelines CI/CD para ejecutar tests de regresión en el backend. 

PyTest: Para pruebas unitarias y de integración en Python. PyTest es un framework de pruebas que facilita la creación de pruebas para el código backend en Python, asegurando la calidad del código y la detección temprana de errores. 

Appium: Aunque Appium se usa principalmente para pruebas móviles, también puede interactuar con APIs del backend para verificar su comportamiento en un contexto móvil. 

# 5. Actualización del plan de trabajo y tablero en la plataforma seleccionada por el equipo (Azure DevOps, Jira, Otro) 10 puntos

https://github.com/users/JuanDaCalderon/projects/4/views/1

# 6. Video con evidencias (10 puntos) 