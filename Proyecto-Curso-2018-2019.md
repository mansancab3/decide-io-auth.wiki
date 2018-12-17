### Resumen
Durante este proyecto se mejorará la aplicación web Decide que es una plataforma de votos electrónica basado en Django, que es un framework de Python de alto nivel que fomenta el desarrollo rápido y el diseño limpio y pragmático. Es gratis y de código abierto. Dentro de la aplicación nuestro grupo se centrará en la parte de Autenticación para ello implementaremos mejoras para que el usuario se puede autentificar de forma más sencilla.

### Introducción y contexto
Como anteriormente hemos dicho en el punto de resumen, el objetivo del proyecto será hacer mas facil la auteificacion de la usuarios, para ello implementaremos la autenticación mediante algunas redes sociales y mediante un formulario que los usuarios podrán rellenar fácilmente (anteriormente solo se podría crear nuevos usuarios si el admin los creaba)

### Descripción del sistema
El sistema desarrollado permitirá a cualquier usuario registrarse con algunas de sus redes sociales favoritas o mediante un formulario de forma sencilla. Una vez registrado el usuario contará con varios campos rellenos, los cuales serán utilizados por el grupo de visualización para mostrar los datos de acuerdo a unos filtros (Ej: Votaciones en función de la edad)

#### Tipo de licencia
El proyecto realizado cuenta con licencia licencia copyleft (GPLv3) ya que se pretende que el código se pueda modificar,copiar y distribuir pero que todo código que surja fruto de éste también sea accesible por cualquier persona, lo que hará que el código sea cada vez mejor.

### Planificación del proyecto
Para el reparto de tareas se ha visto en grupo todas aquellas funcionalidades que puedan ser interesantes incluir, y en base a estas se han hecho un reparto. Este reparto se puede ver tanto en el [diario de trabajo](https://github.com/mansancab3/decide-io-auth/wiki/Diario-de-trabajo) como en el siguiente Trello:
https://trello.com/b/Jn8ZoPsF/decideio-auth

### Entorno de desarrollo
Para el desarrollo de la aplicación se ha utilizado [Visual studio code](https://code.visualstudio.com/) en su version 1.30 usando para ello sistema operativo Linux, ya sea de forma nativa o en maquina virtual.
A la hora de configurar Visual studio code se ha seeguido este [manual](https://geekytheory.com/configurar-visual-studio-code-programar-python) y para configurar el proyecto [éste](https://github.com/mansancab3/decide-io-auth#configurar-y-ejecutar-el-proyecto)

## Gestión del cambio, incidencias y depuración
se describirá el proceso de gestión de incidencias, cambio y depuración que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso.

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas.

Cuando una incidencia esté relacionada con un commit, señalar el commit dentro de la propia incidencia y viceversa.

### Gestión del código fuente
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo hacer commits: de enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Usage model del repositorio: ¿cómo se gestiona el repositorio?

### Gestión de la construcción e integración continua
se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso de integración continua que usa
* Herramientas está usando para dar soporte a ese proceso

### Gestión de liberaciones, despliegue y entregas
se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso definido para las liberaciones
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables.

### Mapa de herramientas
se dará un esquema de cómo se conectan las herramientas que se usan en el proyecto, qué relaciones tienen o qué relaciones propondría añadir. No olvide explicar bien el mapa de herramientas. Se trata del mapa de herramientas de gestión de la configuración. El mapa de herramientas que se usen para el desarrollo (como bases de datos u otros) no es necesario que aparezca aquí.

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega