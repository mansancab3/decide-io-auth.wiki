### 1. Resumen
Durante este proyecto se mejorará la aplicación web Decide que es una plataforma de votos electrónica basado en **Django**, que es un framework de Python de alto nivel que fomenta el desarrollo rápido y el diseño limpio y pragmático. Es gratis y de código abierto. Dentro de la aplicación nuestro grupo se centrará en la parte de **Autenticación** para ello implementaremos mejoras para que el usuario se puede autentificar de forma más sencilla.

### 2. Introducción y contexto
Como anteriormente hemos dicho en el punto de resumen, el objetivo del proyecto será hacer mas fácil la autenticación de la usuarios, para ello implementaremos la autenticación mediante algunas redes sociales como son **Google **y **Facebook**, además se agregará un formulario el cual los usuarios podrán rellenar fácilmente (anteriormente solo se podría crear nuevos usuarios si el admin los creaba)

### 3. Descripción del sistema

El objetivo del proyecto Decide es implementar una plataforma de voto electrónico seguro, que cumpla una serie de garantías básicas, como la anonimicidad y el secreto del voto. Este proyecto está estructurado de forma modular basado en subsistemas (módulos). 
Los subsistemas son Almacenamiento, Cabina, Votación, Visualización, Censo, Mixnet y Autenticación, siendo este último módulo donde nuestro equipo desarrolle el trabajo.

A continuación se describen en qué consiste cada uno de los módulos:

* **Almacenamiento**: es el encargado de almacenar todos los datos en el sistema, como son los usuarios o los votos.
* **Cabina**: se encarga de desarrollar una abina de votación en la que cada votante deja su voto.
* **Voting**: este es el módulo donde se desarrollan las votaciones.
* **Visualizer**: este es el modulo encargado de darle un aspecto visual a los datos.
* **Census**: encargado de guardar a los votantes que han participado en alguna votación.
* **Mixnet**: este es el módulo encargado de  que cada voto sea anónimo por lo que cada voto se encripta con una clave. 
* **Autenticación**: encargado de autenticación de los votantes.

El sistema desarrollado permitirá a cualquier usuario registrarse con algunas de sus redes sociales favoritas o mediante un formulario de forma sencilla. Una vez registrado el usuario contará con varios campos rellenos, los cuales serán utilizados por el grupo de visualización para mostrar los datos de acuerdo a unos filtros (Ej: Votaciones en función de la edad)

### 4. Tipo de licencia
El proyecto realizado cuenta con licencia **copyleft (GPLv3)** ya que se pretende que el código se pueda modificar,copiar y distribuir pero que todo código que surja fruto de éste también sea accesible por cualquier persona, lo que hará que el código sea cada vez mejor.

### 5. Planificación del proyecto
Los miembros del grupo son que se encargaran del subsistema de autentificacón dentro del proyecto **Decide-Ío** son:
* Cabezas Santos, Manuel
* Lora Navarro, Manuel
* Romero López, Alejandro
* Ruiz Pazos, Juan Miguel
* Trigueros Rodríguez, Sergio

En un primer reparto se decide que Manuel Lora se ocupe de introducir los formularios de autenticación.
Manuel Santos, Alejandro Romero y Sergio Trigueros se ocupen de agregar redes sociales para loguearse en el sistema, los cuales serán agregados como nuevos usuarios al mismo, Juan Miguel Ruiz se encargará del CSS y dar un aspecto visual al sistema y por último Alejandro Romero y Juan Miguel se encargarán del despliegue en Heroku. 

Para ver el trabajo mas detallado de cada uno de los miembros del equipo se puede observar en el siguiente enlace de   [diario de trabajo](https://github.com/mansancab3/decide-io-auth/wiki/Diario-de-trabajo), además se puede ver en el enlace de Trello: https://trello.com/b/Jn8ZoPsF/decideio-auth

En la asignatura se exponen 4 fechas de entrega a las que llamaremos Misletone M1, Misletone M2, Misletone M3 y Misletone M4. 

### 6. Entorno de desarrollo
Para el desarrollo de la aplicación se ha utilizado [**Visual studio code**](https://code.visualstudio.com/) en su version 1.30 usando para ello sistema operativo **Linux**, ya sea de forma nativa o en maquina virtual.
A la hora de configurar Visual studio code se ha seguido este [manual](https://geekytheory.com/configurar-visual-studio-code-programar-python) y para configurar el proyecto [éste](https://github.com/mansancab3/decide-io-auth#configurar-y-ejecutar-el-proyecto)

### 7. Gestión del cambio, incidencias y depuración
Todas las incidencias, cambios y depuración se gestionarán de igual ya sea interna o externa, pero todas ellas deben tener la siguiente [estructura](https://github.com/mansancab3/decide-io-auth/blob/master/guia_incidencias.md). Además se crearán dos plantillas de las incidencias más comunes, una para [bugs](https://github.com/mansancab3/decide-io-auth/blob/master/.github/ISSUE_TEMPLATE/bug_report.md) y [otra](https://github.com/mansancab3/decide-io-auth/blob/master/.github/ISSUE_TEMPLATE/feature_request.md) para sugerir mejoras.
Un ejemplo de gestión de incidencias podría ser la [issue 1](https://github.com/mansancab3/decide-io-auth/issues/1)

### 8. Gestión del código fuente
Cada uno de los miembros de los diferentes subgrupos desarrollaran su código, cuando unos de estos consideren que su codigo funciona correctamentes subirá mediante un comint sus cambios a su rama y solicitará mediante un pull request al admin de grupo (Manuel Santos) que lo suba a la rama developing, y si éste observa que el código funciona correctamente y se adapta a lo que realmente se quería se subirá a la rama master y de ésta se subirá al repositorio Decide-IÓ permitiéndose en ese momento la interacción con otros subgrupos.
Los commits anteriormente mencionados deben tener la siguiente [forma](https://github.com/mansancab3/decide-io-auth/blob/master/.commit_template)

### 9. Gestión de la construcción e integración continua
Cada vez que se haga un commit a la rama máster, el sistema de construcción e integración continua construirá el proyecto en remoto y realizará los tests a cada uno de los módulos que constituyen el proyecto. Únicamente se subirá el código si este se puede construir y pasa los test. El sistema de construcción e integración continua será [Travis](https://travis-ci.com/), para la configuración del mismo se ha utilizado este [manual](https://1984.lsi.us.es/wiki-egc/index.php/Travis_CI_para_integraci%C3%B3n_continua)


###  10. Gestión de liberaciones, despliegue y entregas
Hemos acordado entre todos los miembros del equipo de autenticación de decide-io que la liberación de los proyectos , coincidiendo con la fecha límite del proyecto establecida por el profesorado

* Proceso definido para las liberaciones:
  Hemos acordado entre todos los miembros del equipo de autenticación de decide-io que la liberación de los 
  proyectos, coincidiendo con la fecha límite del proyecto establecida por el profesorado.

* Proceso definido para el despliegue:
  Para este proceso utilizaremos la herramienta Heroku.

* Proceso definido para las entregas:
  Para hacer la entrega se hará uso del repositorio GitHub, la fecha para la entrega es el día 13/01/2019.

* Política de nombrado e identificación de los entregables:
  El nombre del proyecto es decide-io-auth-M3, siendo M3 el número de milestone.

### 11. Mapa de herramientas

Las herramientas utilizadas usadas para  la gestión, pruebas y despliegue han sido la gestión de la configuración han sido Visual Studio, GitHub, Travis CI, y Heroku.

* **Visual Studio Code** será el entorno de desarrollo sobre el que trabajará nuestro equipo.

* **GitHub**,  es un repositorio donde se alojan proyectos utilizando el sistema de control de versiones Git. Se utiliza principalmente para la creación de código fuente de programas de computadora. En nuestro equipo será utilizado para la gestión de código y control de versiones del mismo

* **Travis CI** es un servicio de integración continua distribuido y alojado que se utiliza para crear y probar proyectos de software alojados en GitHub. En nuestro equipo se ha utilizado esta herramienta para ejecutar los test de prueba desarrollados, de manera que cada vez que se hace un  commit a GitHub, automáticamente Travis CI ejecuta los test comprobando su funcionalismo.

* **Heroku** es una plataforma como servicio de computación en la Nube que soporta distintos lenguajes de programación. En nuestro equipo, esta herramienta será utilizada para desplegar el proyecto, de manera automática cuando se ejecuten los test en Travis CI y estos funciones correctamente la aplicación será desplegada en la nube.


### 12. Conclusiones y trabajo futuro
Las conclusiones a las que hemos llegado los miembros del grupo se pueden resumir en:

Ninguno de los integrantes había trabajado en un proyecto con Django, por lo que se ha requerido un gran esfuerzo en aprender el funcionamiento del sistema y poder desarrollar los cambios sobre el mismo. 

Gracias a que ninguno de nosotros habíamos trabajado sobre un proyecto Django, hemos aprendido a trabajar de manera mas autónoma y eficiente, investigando y tomando nuestras propias decisiones, algo en lo que un futuro no muy lejano necesitaremos.

Unas de las ventajas con las que hemos contado ha sido que los integrantes del grupo ya habíamos trabajado conjuntamente en otros proyectos y/o asignaturas anteriormente, algo que nos ha venido muy bien a la hora de comunicarnos entre nosotros fácilmente.

Como trabajo futuro se propone la incorporación de nuevas redes sociales como son **Instagram **y/o **Twitter**.

Por otra parte sería interesante añadir a **GitHub **como un nuevo método de autenticación, ya que se trata de una herramienta muy utilizada en la actualidad y que cuenta con un perfil profesional dentro del sector.  
