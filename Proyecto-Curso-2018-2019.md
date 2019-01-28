### Resumen
Durante este proyecto se mejorará la aplicación web Decide que es una plataforma de votos electrónica basado en Django, que es un framework de Python de alto nivel que fomenta el desarrollo rápido y el diseño limpio y pragmático. Es gratis y de código abierto. Dentro de la aplicación nuestro grupo se centrará en la parte de Autenticación para ello implementaremos mejoras para que el usuario se puede autentificar de forma más sencilla.

### Introducción y contexto
Como anteriormente hemos dicho en el punto de resumen, el objetivo del proyecto será hacer mas facil la auteificacion de la usuarios, para ello implementaremos la autenticación mediante algunas redes sociales como son Google y Facebook, además se agregará un formulario el cual los usuarios podrán rellenar fácilmente (anteriormente solo se podría crear nuevos usuarios si el admin los creaba)

### Descripción del sistema

El objetivo del proyecto Decide es implementar una plataforma de voto electrónico seguro, que cumpla una serie de garantías básicas, como la anonimicidad y el secreto del voto. Este proyecto está estructurado de forma modular basado en subsistemas (módulos). 
Los subsistemas son Almacenamiento, Cabina, Votación, Visualización, Censo, Mixnet y Autenticación, siendo este último módulo donde nuestro equipo desarrolle el trabajo.

A continuación se describen en qué consiste cada uno de los módulos:

* Almacenamiento: es el encargado de almacenar todos los datos en el sistema, como son los usuarios o los votos.
* Cabina:se encarga de desarrollar una abina de votación en la que cada votante deja su voto.
* Voting: este es el módulo donde se desarrollan las votaciones.
* Visualizer: este es el modulo encargado de darle un aspecto visual a los datos.
* Census: encargado de guardar a los votantes que han participado en alguna votación.
* Mixnet: este es el módulo encargado de  que cada voto sea anónimo por lo que cada voto se encripta con una clave. 
* Autenticación: encargado de autenticación de los votantes.

El sistema desarrollado permitirá a cualquier usuario registrarse con algunas de sus redes sociales favoritas o mediante un formulario de forma sencilla. Una vez registrado el usuario contará con varios campos rellenos, los cuales serán utilizados por el grupo de visualización para mostrar los datos de acuerdo a unos filtros (Ej: Votaciones en función de la edad)

### Tipo de licencia
El proyecto realizado cuenta con licencia licencia copyleft (GPLv3) ya que se pretende que el código se pueda modificar,copiar y distribuir pero que todo código que surja fruto de éste también sea accesible por cualquier persona, lo que hará que el código sea cada vez mejor.

### Planificación del proyecto
Los miembros del grupo son que se encargaran del subsistema de autentificacón dentro del proyecto Decide-Ío son:
* Lora Navarro, Mnauel
Para el reparto de tareas se ha visto en grupo todas aquellas funcionalidades que puedan ser interesantes incluir, y en base a estas se han hecho un reparto. Este reparto se puede ver tanto en el [diario de trabajo](https://github.com/mansancab3/decide-io-auth/wiki/Diario-de-trabajo) como en el siguiente Trello:
https://trello.com/b/Jn8ZoPsF/decideio-auth



### Entorno de desarrollo
Para el desarrollo de la aplicación se ha utilizado [Visual studio code](https://code.visualstudio.com/) en su version 1.30 usando para ello sistema operativo Linux, ya sea de forma nativa o en maquina virtual.
A la hora de configurar Visual studio code se ha seeguido este [manual](https://geekytheory.com/configurar-visual-studio-code-programar-python) y para configurar el proyecto [éste](https://github.com/mansancab3/decide-io-auth#configurar-y-ejecutar-el-proyecto)

## Gestión del cambio, incidencias y depuración
Todas las incidencias, cambios y depuración se gestionarán de igual ya sea interna o externa, pero todas ellas deben tener la siguiente [estructura](https://github.com/mansancab3/decide-io-auth/blob/master/guia_incidencias.md). Además se crearán dos plantillas de las incidencias más comunes, una para [bugs](https://github.com/mansancab3/decide-io-auth/blob/master/.github/ISSUE_TEMPLATE/bug_report.md) y [otra](https://github.com/mansancab3/decide-io-auth/blob/master/.github/ISSUE_TEMPLATE/feature_request.md) para sugerir mejoras.
Un ejemplo de gestión de incidencias podría ser la [issue 1](https://github.com/mansancab3/decide-io-auth/issues/1)

### Gestión del código fuente
Cada uno de los miembros de los diferentes subgrupos desarrollaran su código, cuando unos de estos consideren que su codigo funciona correctamentes subirá mediante un comint sus cambios a su rama y solicitará mediante un pull request al admin de grupo (Manuel Santos) que lo suba a la rama developing, y si éste observa que el código funciona correctamente y se adapta a lo que realmente se quería se subirá a la rama master y de ésta se subirá al repositorio Decide-IÓ permitiéndose en ese momento la interacción con otros subgrupos.
Los commits anteriormente mencionados deben tener la siguiente [forma](https://github.com/mansancab3/decide-io-auth/blob/master/.commit_template)

### Gestión de la construcción e integración continua
Cada vez que se haga un commint a la rama master, el sistema de construcción e integracción continua construirá el proyecto en remoto y realizará los tests a cada uno de los módulos que constituyen el proyecto. Unicamente se subira el codigo si este se puede construir y pasa los test. El sistema de construcción e integración continua será [Travis](https://travis-ci.com/), para la configuración del mismo se ha utilizado este [manual](https://1984.lsi.us.es/wiki-egc/index.php/Travis_CI_para_integraci%C3%B3n_continua)


### Gestión de liberaciones, despliegue y entregas
Hemos acordado entre todos los miembros del equipo de autenticación de decide-io que la liberación de los proyetos , coincidiendo con la fecha límite del proyecto establecida por el profesorado

* Proceso definido para las liberaciones:
  Hemos acordado entre todos los miembros del equipo de autenticación de decide-io que la liberación de los 
  proyetos , coincidiendo con la fecha límite del proyecto establecida por el profesorado.

* Proceso definido para el despliegue:
  Para este proceso utilizaremos la herramienta Heroku.

* Proceso definido para las entregas:
  Para hacer la entrega se hará uso del repositorio GitHub, la fecha para la entrega es el día 13/01/2019.

* Política de nombrado e identificación de los entregables:
  El nombre del proyecto es decide-io-auth-M3, siendo M3 el número de milestone.

### Mapa de herramientas

### Ejercicio de propuesta de cambio

### Conclusiones y trabajo futuro
