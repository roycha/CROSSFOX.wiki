# RESUMEN
La aparición de los teléfonos inteligentes, comúnmente llamados SMARTPHONES, ha revolucionado la vida. Los teléfonos que antes solo se utilizaban para realizar llamadas y recibir mensajes se han convertido en una herramienta de trabajo y de ocio indispensable. 

Un gran porcentaje de estos dispositivos móviles, hoy en día,  llevan como sistema operativo Android.

Tras una breve introducción de la plataforma Android, con sus características y conceptos, se analizará, diseñará e implementará un juego para esta plataforma. 

El juego trata principalmente de una actividad deportiva, como es el ciclismo de aventura, o también llamado DOWNHILL.

El juego principalmente consiste en la un ciclista que pasa por diversas pruebas para asi poder acumular mas puntaje y lograr pasar al siguiente nivel.
 
INTRODUCCION
Con el avance tecnológico y el desarrollo de nuevas tecnologías en torno a la informática uno se pone a pensar en cuanto hemos logrado el desarrollo gracias a las mismas, esto significativamente emplazo a que se desarrollaran nuevos sistemas que van desde la implantación de la primera red, hasta el logro del internet, también se forjo una industria que fue creciendo a pasos gigantescos, esta industria es las de los juegos de video o también llamado videojuegos, que desde la aparición de la primera computadora fueron muy bien aceptados por la gente, esto significo que a lo largo se desarrollen diversas compañías en torno al desarrollo de dichos videojuegos, desde la primera empresa llamada ATARI, hasta el logro de las grandes empresas como KONAMI.

Visto desde este punto y con la llegada de los SMARTPHONES (Celulares Inteligentes), se tiene en cuenta que la gran mayoría de la población opto por utilizar estos en gran magnitud, ya que cuenta con muchas funcionalidades que ayudan al usuario en sus diversas actividades cotidianas y hasta facilitan su día a día; es por esto que el crecimiento de las industrias en torno al desarrollo y creación de aplicaciones y juegos, va en aumento ya que al menos se descargan más de 30 millones de apps entre aplicaciones y juegos.

Es por eso que nace la idea de la creación de un juego para estos dispositivos, de sistema operativo ANDROID, ya que este sistema operativo alcanza a más de un 50 % de usuarios en torno a todo el mercado de sistemas operativos, por lo cual es un buen mercado el que se tiene y por ende es muy rentable crear apps para este sistema operativo.
 
1.	  ESTUDIO DE VIABILIDAD

1.1.	Introducción

Existen una gran variedad de juegos para Android y van en aumento tanto su calidad, como su variedad en cuanto a géneros y categorías. Lo que intentaré es coger uno de los géneros más extendidos y desarrollar un juego que contenga todas las características básicas de dicha categoría.

1.1.1.	  Tipología y palabras clave

El juego se llamará CrossFox y será una aplicación implementada para la plataforma Android. Las palabras claves son: Android, App, Unity.

1.1.2.	   Descripción

Como se ha dicho anteriormente hoy en día el uso de los smartphones en la mayoría de países desarrollados es muy elevado, y no tan solo para llamar, sino también para consultar el correo electrónico, navegar por internet, escuchar música o jugar. Esto último ha derivado en la formación de numerosos estudios indie* debido a la gran fuente de ingresos para los desarrolladores de dichos estudios.

Cabe mencionar que muchos de esos juegos requieren conexión de datos para jugar a pesar de no ser un juego multijugador propiamente dicho. Por tanto, en mi opinión un juego que solo requiera de dicha conexión para descargarse e instalarse y posteriormente no la necesitase más sería una mejora respecto a los anteriores.

1.1.3.	Objetivos del proyecto


•	Aprender a utilizar el software de Photoshop y Unity.(O1)

•	Entender el funcionamiento de los juegos en 2D en términos generales. (O2)

•	Diseñar un juego que proporcione cierto entretenimiento al usuario(O3)

•	Desarrollar el juego  haciendo  que sea fácilmente  ampliable,  en cuanto  a  niveles, incorporación de ítems, objetivos, etc. (O4)

•	Añadir un sistema de  puntuaciones. (O5)


Indie: Se dice que un juego es indie cuando ha sido desarrollado por un programador no profesional o por estudios con presupuestos muy bajos.


Priorización de los objetivos:

OBJETIVO	CRÍTICO	PRIORITARIO	SECUNDARIO
O1	X		
O2	X		
O3	X		
O4	X		
O5			X
Tabla 1: Tabla de priorización objetivos.


1.1.4.	Partes Interesadas


•	Stakeholders:

Nombre	Descripción	Responsabilidad
A	Responsable de la entidad	Aprobación del proyecto. Participa en su definición y hace el seguimiento del proyecto.
B	Responsable contable	Descripción de requisitos y funcionalidades. Hace el seguimiento del proyecto.
C	Director del Proyecto	Supervisa el trabajo del alumno haciendo un seguimiento constante del proyecto.
Tabla 2: Tabla de Stakeholders.

•	Perfiles de usuario:

Nombre	Perfil	Responsabilidad
U1	Usuario	Crear partida, seleccionar opciones, jugar, etc.

Tabla 3: Tabla de perfiles de usuario. 

•	Project Team:

Nombre	Descripción	Responsabilidad
A	Jefe del proyecto (CP)	Define, gestiona, planifica y
controla el proyecto.
B	Analista (A)	Colabora con el jefe de proyectos en el estudio de viabilidad y en la
planificación. Participa en el diseño y la validación.
C	Programador (P)	Diseña y desarrolla la aplicación de acuerdo con el
análisis y la planificación
prevista. Participa en el proceso de validación e
implementación.
D	Técnico de pruebas (TP)	Realiza los test y participa en el proceso de control de
errores.
Tabla 4: Tabla de Project Team.




2.	Analisis y Requisitos.

El juego consistirá en sobrevivir a los diferentes obstáculos que se encontrara en su camino, ganando asi puntos y logrando un mayor tiempo.

El sistema consta de:

•	Se entregará una aplicación gratuita. En el futuro se podría subir a Google Play, donde los usuarios de Android podrían descargarla.

•	Se elaborará una memoria del proyecto.

2.1.	Requisitos del Proyecto

Si el juego pide demasiados recursos del sistema, jugar en algunos dispositivos podría ser imposible. Veamos a continuación los requisitos.

2.1.1.	Requisitos funcionales

a)  Continuación de partidas guardadas.
b)  Sistema de pausa de juego.
c)   Selección del nivel de dificultad.

d)  Aumento de dificultad al subir de nivel.

e)  Funcionamiento del juego sin errores ni ralentizaciones.


2.1.2.	   Requisitos no funcionales:

a)  Conseguir que móviles con procesadores de 800 MHz puedan instalar y ejecutar el juego sin problemas. Esto se traduce en, que la aplicación ocupe un espacio mínimo (entre 5 y 10MB como máximo) y que funcione de manera fluida (que no abuse del uso de RAM).

b)  Que la interfaz sea intuitiva.

c)   Conexión de internet solo necesaria para descarga.

d)  Que el sistema de  base de datos sólo contenga datos vitales: Que la cantidad de datos almacenados no supere 1MB de espacio.

2.1.3.	Restricciones del sistema:

a)  La aplicación se ha de desarrollar para Android.

b)  El sistema en el que se ejecute debe tener un mínimo de 10MB de memoria libre.

2.1.4.	Catalogación y priorización de los requisitos

Prioridad de los Requisitos Funcionales

	A	B	C	D	E
Esencial				X	X
Condicional	X	X			
Opcional			X		
Tabla 5: Tabla de P. de R.F. 

Prioridad de los Requisitos Funcionales

	A	B	C	D
Esencial		X	X	
Condicional	X			
Opcional				X
Tabla 6: Tabla de P. de R.N.F.



Relación de los requisitos con los objetivos del sistema:

	REQUISITOS FUNCIONALES	REQUISITOS NO FUNCIONALES
	A	B	C	D	E	A	B	C	D
O1	X	X	X	X	X	X	X	X	X
O2		X	X	X	X		X		
O3			X	X	X		X		
O4	X	X	X	X	X	X	X	X	X
O5	X	X	X	X		X		X	X
O6		X					X		X
Tabla 7: Tabla de Relación de los Req. con los Obj. del sistema

2.2.	Planificación del proyecto

El proyecto sigue una planificación lineal. Dicha metodología se suele dar en proyectos donde la fecha de entrega está marcada por un usuario final o comprador.
Para estimar la duración se tendrá en cuenta, a parte del procedimiento técnico usado, recursos, costes, etc. Durante desarrollo de la aplicación, a veces, los objetivos cambian de prioridad, aumenta la complejidad prevista o el consiguiente aumento de costes. Estos problemas a veces se pueden arrastrar hasta el final del proyecto.
El proyecto está planificado de la siguiente manera:

•	Calendario del proyecto: El proyecto será desarrollado desde Abril de 2017 hasta Agosto de 2017 con una dedicación media de 20 horas semanales. En total se le dedicarán
•	360 horas.

•	Fecha de inicio: 10/04/2017

•	Fecha de finalización: 10/08/2017

•	Herramientas de planificación y control utilizadas: Microsoft Project.
 
2.2.1.	EDT(Estado Detallado del Trabajo)

Fases y actividades del proyecto

Fases	Descripción
Iniciación	Incluye la definición del proyecto, asignación y matriculación.
Planificación	Incluye el estudio de viabilidad y la planificación.
Análisis	Incluye el análisis de requisitos funcionales y no funcionales.
Diseño	Incluye el diseño de la capa de datos, de control y de interfaz. Diseño de los test.
Desarrollo	Incluye el desarrollo de la aplicación.
Test i pruebas	Incluye test unitarios y de integración.
Generación de documentos	Incluye la documentación del proyecto.
Cierre del proyecto	Incluye el cierre del proyecto. El director del proyecto firma la aceptación y cierre del proyecto.
Defensa del proyecto	Incluye la defensa del proyecto ante el jurado.
Tabla 8: Tabla de Fases y actividades del proyecto


Diagrama EDT:

 
Figura 3: Diagrama EDT. 
2.2.2.	Recursos del Proyecto
Recursos humanos


Recursos Humanos	Valoración
Jefe del Proyecto (CP)	
Analista(A)	
Programador(P)	
Técnico de pruebas(TP)	
Diseñador Gráfico(DG)	
Tabla 9: Tabla de Recursos Humanos.


Recursos Materiales

Se usarán recursos materiales propios. El desarrollo se hará utilizando software libre, Unity, un entorno de desarrollo gratuito.

A parte se utilizará un PC con Windows 7 Pro para el desarrollo de la aplicación y un Smaethphone con sistema operativo Android para las pruebas y el test respectivo.

2.2.3.	Calendario de los Recursos

Los recursos humanos se usarán durante todo el proyecto:

•	Jefe del proyecto: Asignación del proyecto, aprobación de las diferentes fases del proyecto y cierre del proyecto.

•	Analista: Análisis y diseño, implantación y puntos de control de análisis, diseño y desarrollo.

•	Programador: Diseño, desarrollo y test. Parcialmente en la implantación.

•	Técnico de pruebas: Fase de test.

•	Diseñador Gráfico: Diseño. Diseñar las imágenes y texturas usadas para crear, objetos, menús, etc.

•	Los recursos materiales se utilizarán principalmente en las fases de desarrollo, test e implantación.


2.2.4.	Calendario del Proyecto

Todas las fases se desarrollan usando un modelo lineal. Por lo tanto, cada fase no empezará hasta que la fase anterior no se haya completado.

En la fase de desarrollo se prevé un modelo ágil de tal manera que el diseño, el desarrollo y el test sigan un modelo iterativo

La fase de generación de documentos será al final porque incluirá los documentos elaborados durante el desarrollo del proyecto, inicio, estudio de viabilidad y planificación del proyecto.

