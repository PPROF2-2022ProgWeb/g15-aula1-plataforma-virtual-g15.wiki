
# 
### Especificación de requisitos de software
Proyecto: SABER CONECTAR
2021
#
**_Verificado dep. Calidad._**

### Ficha del documento
#
_Fecha: 30/09/2021 
Revisión: Sprint 1,
Autor: 
Claudio Passero,
Carlos Figueroa,
Helen Villarroel,
Cintia Abate,
Eduardo Zoto,
Jennifer Farias,
Rodrigo Aguero_

_Fecha: 27/10/2021 
Revisión: Actualizacion,
Autor: 
Claudio Passero,
Carlos Figueroa,
Helen Villarroel,
Cintia Abate,
Eduardo Zoto,
Jennifer Farias,
Rodrigo Aguero_

_Fecha: 01/11/2021 
Revisión: Sprint 2,
Autor: 
Claudio Passero,
Carlos Figueroa,
Helen Villarroel,
Cintia Abate,
Eduardo Zoto,
Jennifer Farias,
Rodrigo Aguero_

_Fecha: 14/11/2021 
Revisión: Sprint 3,
Autor: 
Claudio Passero,
Carlos Figueroa,
Helen Villarroel,
Cintia Abate,
Eduardo Zoto,
Jennifer Farias,
Rodrigo Aguero_

_Fecha: 20/11/2021 
Revisión: Actualización IEEE 830,
Autor: 
Carlos Figueroa,
Cintia Abate_

_Fecha: 04/06/2022
Revisión: Sprint 0,
Autor: 
López Juan Manuel,
Cintia Abate,
Carlos Figueroa,
Helen Villarroel,
Virginia Fernandez_

_Fecha: 14/06/2022
Revisión: Sprint 1,
Autor: 
López Juan Manuel,
Cintia Abate,
Carlos Figueroa,
Helen Villarroel,
Virginia Fernandez_

### Contenido
#
1. [Ficha del documento](#ficha-del-documento)
1. [Contenido](#contenido)
   1. [Introducción](#-i-introducción)
      1. [Propósito](#-ia-propósito)
      1. [Alcance](#-ib-alcance)
      1. [Personal involucrado](#-ic-personal-involucrado)
      1. [Definiciones, acrónimos y abreviaturas](#-id-definiciones-acrónimos-y-abreviaturas)
      1. [Referencias](#-ie-referencias)
      1. [Resumen](#-if-resumen)
   1. [Descripción general](#-ii-descripción-general)
      1. [Perspectiva del producto](#-iia-perspectiva-del-producto)
      1. [Características de los usuarios](#-iib-características-de-los-usuarios)
      1. [Restricciones](#-iic-restricciones)
   1. [Requisitos específicos](#-iii-requisitos-específicos)
      1. [Product Backlog](#-iiia-product-backlog)
      1. [Sprints](#-iiib-sprints)
         1. [Sprint 1](#-iiiba-sprint-1)
         1. [Sprint 2](#-iiibb-sprint-2)
         1. [Sprint 3](#-iiibc-sprint-3)
         1. [Sprint 0](#-iiibd-sprint-0)
         1. [Sprint 1](#-iiibe-sprint-1)
# 
### 📃 i. Introducción

Este documento es una Especificación de Requisitos Software (ERS) para plataforma de oferta educativa “Saber Conectar”. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998.

# 
### 📃 i.a. Propósito

El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo de un sistema de información web que permitirá conectar la oferta de nivel educativa media y/o superior, permitiendo tener información actualizada y centralizada en nuestra plataforma, sobre la disponibilidad de cupos, orientaciones, carreras, cursos, etc. de las instituciones educativas de la República Argentina.

# 
### 📃 i.b. Alcance

Esta especificación de requisitos está dirigida a los usuarios del sistema Saber Conectar: estudiantes e instituciones, con el beneficio de facilitar la obtención de información clara, precisa y actualizada con el objetivo de que futuros alumnos puedan conocer las opciones de la oferta educativa de nuestro país.
Como  meta  del sistema proponemos crear una plataforma web que centralice la oferta educativa y simplifique la búsqueda para los interesados.

* El sistema deberá ofrecer una plataforma que centralice la oferta educativa.
* El sistema deberá proveer el registro de usuarios (estudiantes e instituciones).
* El sistema deberá permitir realizar la consulta y búsqueda de información.
* El sistema permitirá al usuario Alumno inscribirse a 1 curso/carrera por semestre.
* El sistema permitirá al usuario Institución crear 3 cursos/carreras cada 6 meses.
* El sistema ofrecerá la posibilidad de hacerse usuarios “premium” para acceder a más inscripciones sobre ofertas educativas:

  * El usuario Alumno podrá acceder a más de 1 curso en el semestre.
  * El usuario Institución podrá modificar y/o eliminar sus cursos/carreras sin restricciones.

# 
### 📃 i.c. Personal involucrado

🔷Nombre: Cintia Natalia Abate

🔷Rol: Desarrolladora - Scrum Master

🔷Categoría Profesional: Desarrollador especializado en Front-End

🔷Responsabilidad: Maquetadora - Desarrolladora front end - back end

🔷Información de contacto : [cintiabate1990@gmail.com](mailto:cintiabate1990@gmail.com)
#
🔷Nombre: Carlos A. Figueroa

🔷Rol: Desarrollador

🔷Categoría Profesional: Desarrollador especializado en Front-End

🔷Responsabilidad: Maquetador - Desarrollador front end - back end

🔷Información de contacto : [carlosafigueroa1980@gmail.com](mailto:carlosafigueroa1980@gmail.com)
#
🔷Nombre: Juan Manuel López

🔷Rol: Desarrollador

🔷Categoría Profesional: Desarrollador full stack

🔷Responsabilidad: Desarrollador front end - back end

🔷Información de contacto : [juanem@hotmail.com](mailto:juanem@hotmail.com)
#
🔷Nombre: Helen Aylén Villarroel

🔷Rol: Desarrolladora

🔷Categoría Profesional: Desarrollador front end

🔷Responsabilidad: Maquetadora - Desarrolladora front end - back end

🔷Información de contacto : [helenvillarroel78@gmail.com](mailto:helenvillarroel78@gmail.com)
#
🔷Nombre: Virginia Soledad Fernández

🔷Rol: Desarrolladora

🔷Categoría Profesional: Desarrollador front end

🔷Responsabilidad: Maquetadora - Desarrolladora front end - back end

🔷Información de contacto : [virysole23@gmail.com](mailto:virysole23@gmail.com)
#
### 📃 i.d. Definiciones, acrónimos y abreviaturas

✅Usuario : Persona que usará el sistema para gestionar procesos

✅SIS-I : Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos

✅ERS : Especificación de Requisitos Software

✅RF : Requerimiento Funcional

✅RNF : Requerimiento No Funcional

✅FTP : Protocolo de Transferencia de Archivos

✅Moodle : Aula Virtual

✅SQL: Lenguaje de Consulta Estructurada (Structured Query Language), es un lenguaje de programación diseñado para actualizar, obtener, y calcular información en bases de datos relacionales.

✅HTML: El Lenguaje de Marcado de Hipertexto (HTML).

✅HTTP: "Hypertext Transfer Protocol", es el nombre de un protocolo el cual nos permite realizar una petición de datos y recursos, como pueden ser documentos HTML.

✅FRONT END: El frontend es la parte del desarrollo web que se dedica a la parte frontal de un sitio web, desde la estructura del sitio hasta los estilos como colores, fondos, tamaños hasta llegar a las animaciones y efectos.

✅BACK END: En otras palabras, el Back-End es la parte o rama del desarrollo web encargada de que toda la lógica de una página funcione. Consiste en el conjunto de acciones que pasan dentro de una web.

✅FULL STACK DEVELOPER: Full-stack developer, es un programador con un perfil técnico muy completo que conoce bien tanto lo referente a back-end como lo referente a front-end.

✅BACKLOG: El Product Backlog o pila de producto en un proyecto que sigue la metodología Scrum consiste en una lista con todos los requerimientos iniciales del producto que se va a desarrollar.

✅CSS: CSS (en inglés Cascading Style Sheets) es lo que se denomina lenguaje de hojas de estilo en cascada y se usa para estilizar elementos escritos en un lenguaje de marcado como HTML.

✅HOSTING: El hosting, o alojamiento web es un servicio donde podrás alojar todos los contenidos necesarios (textos, imágenes, bases de datos, emails…) para que tu web y correo sea accesible por cualquier usuario en internet en cualquier momento.

✅JAVASCRIPT: es el único lenguaje de programación que funciona en los navegadores de forma nativa (lenguaje interpretado sin necesidad de compilación). Por tanto se utiliza como complemento de HTML y CSS para crear páginas webs.

✅TYPESCRIPT: es un lenguaje de programación libre y de código abierto desarrollado y mantenido por Microsoft. Es un superconjunto de JavaScript, que esencialmente añade tipos estáticos y objetos basados en clases.

✅ANGULAR: es un framework opensource desarrollado por Google para facilitar la creación y programación de aplicaciones web de una sola página, las webs SPA (Single Page Application).

✅POO: Programación orientada a objetos

#
### 📃 i.e. Referencias

Título del documento: Standard IEEE 830 - 1998 IEEE
#
### 📃 i.f. Resumen

Este sistema web permitirá conectar la oferta educativa de nivel medio y/o superior disponible en la región geográfica de Argentina, con un sector específico demandante. Permitiéndoles a los futuros estudiantes obtener información actualizada sobre la disponibilidad de cupos de cursos o carreras ofrecidas por instituciones educativas. Tiene por objetivo también, facilitar información clara, precisa y actualizada de la oferta educativa para que futuros alumnos puedan conocer sus propuestas académicas, es decir, que la plataforma web centralice la oferta educativa y simplifique la búsqueda para los interesados.
Dicho sistema comenzará como una plataforma o sitio web donde los usuarios (alumnos e instituciones educativas) deberán registrarse. Esos registros serán cargados y administrados en una base de datos, donde posteriormente se actualizarán para recorrer el sitio haciendo uso de los filtros correspondientes a la información que deseen obtener. Además, permitirá al usuario Alumno acceder al beneficio de una (1) inscripción semestral, además de ver su inscripción, modificarla o eliminarla y al usuario Institución la creación y/o carga de tres (3) cursos o carreras cada seis (6) meses, pudiendo modificarlas de forma limitada.
Se incorporará un e-commerce para ofrecer a los usuarios la compra de una licencia o membresía PREMIUM con la cual podrán acceder a más beneficios en la plataforma. El usuario Institución podrá modificar sus cursos y/o carreras sin restricciones y también eliminarlos. El usuario Alumno podrá inscribirse a más de un (1) curso o carrera en el semestre.
#
### 📃 ii Descripción general
#
### 📃 ii.a Perspectiva del producto

El sistema Saber Conectar será un producto diseñado para trabajar en entornos web, lo que permitirá su utilización de forma rápida, eficaz y segura, además de integrar datos específicos de las instituciones educativas, como el redireccionamiento a sus páginas webs, redes sociales y el registro de usuarios con la opción de hacerse “usuarios Premium” y poder acceder a más beneficios.
#
### 📃 ii.b Características de los usuarios

Tipo de usuario: _Administrador_

Formación: _Soporte Técnico de Saber Conectar._

Actividades: _Log in en plataforma, control y mantenimiento del sistema en general._
#
Tipo de usuario: _Institución_

Formación: _Manejo de entornos web._

Actividades: _Registro y log in aen la plataforma, carga, modificación y eliminación de cursos o carreras, habilitar y deshabilitar inscripciones a cursos o carreras, adquirir membresía Premium._
#
Tipo de usuario: _Alumno_

Formación: _Manejo de entornos web._

Actividades: _Registro y log in a la plataforma, conocer oferta educativa en Argentina, inscribirse a cursos o carreras, adquirir membresía Premium._
#
Tipo de usuario: _Visitante_

Formación: _Manejo de entornos web._

Actividades: _Observa e indaga información sobre la plataforma, precios de licencias y envío de consultas  sin necesidad de estar registrado._
#
### 📃 ii.c Restricciones

* Interfaz para ser usada con internet.
* Lenguajes y tecnologías en uso: HTML, CSS, Base de datos, MySQL, Java, JavaScript, TypeScript.
* Cada alumno podrá efectuar una inscripción gratuita por mes a un curso o una carrera, y en caso de querer realizar más inscripciones se le ofrecerá una licencia PREMIUM.
* Cada institución podrá efectuar tres posteos gratuitos por mes, y en caso de querer hacer más publicaciones se le ofrecerá una licencia PREMIUM.
#
### 📃 iii Requisitos Específicos**

[Requisitos de cada Sprint](https://docs.google.com/document/d/1fXyYKkt1AlqCC7e_ym8ttpuUlEp5y-aYPlNThL0zJmQ/edit)
#
### 📃 iii.a. Product Backlog

**Prioridad:** _Alta_

**Propósito:** _Agregar un logo a nuestra página_

**Alias:** _Imagen del sistema_

**Estado:** _Finalizada_

**Iteración(Sprint):** _001_
#
**Prioridad:** _Alta_

**Propósito:** _Crear registros de usuario Alumno_

**Alias:** _Interfaz de usuario_

**Estado:** _Finalizada_

**Iteración(Sprint):** _002_
#
**Prioridad:** _Alta_

**Propósito:** _Crear registro de usuario Institución_

**Alias:** _Interfaz de usuario_

**Estado:** _Finalizada_

**Iteración(Sprint):** _002_
#
**Prioridad:** _Alta_

**Propósito:** _Validar el registro de usuarios_

**Alias:** _Validar usuario_

**Estado:** _Finalizada_

**Iteración(Sprint):** _003_
#
**Prioridad:** _Media_

**Propósito:** _Crear los cursos y carreras que van a formar el contenido del sistema._

**Alias:** _Crear cursos y carreras_

**Estado:** _Finalizada_

**Iteración(Sprint):** _004_
#
**Prioridad:** _Media_

**Propósito:** _Crear una lista ordenada de cursos o carreras_

**Alias:** _Listar cursos y carreras_

**Estado:** _Finalizada_

**Iteración(Sprint):** _004_
#
**Prioridad:** _Media_

**Propósito:** _Revisar la estructura web Semántica y responsive_

**Alias:** _Estructura web_

**Estado:** _Finalizado_

**Iteración(Sprint):** _000_
#
**Prioridad:** _Media_

**Propósito:** _Que el visitante pueda enviar consultas a la administración_

**Alias:** _Formulario de consultas_

**Estado:** _Finalizado_

**Iteración(Sprint):** _000_
#
**Prioridad:** _Alta_

**Propósito:** _Agregar módulos y componentes de Angular_

**Alias:** _Módulos y componentes_

**Estado:** _Finalizada_

**Iteración(Sprint):** _001_
#
**Prioridad:** _Alta_

**Propósito:** _Tabla de inscripción a cursos - Usuario Alumno_

**Alias:** _Inscripción a curso_

**Estado:** _Finalizado_

**Iteración(Sprint):** _001_
#
**Prioridad:** _Alta_

**Propósito:** _Tabla para creación de cursos o carreras_

**Alias:** _Creación de cursos o carreras_

**Estado:** _Finalizado_

**Iteración(Sprint):** _001_
#
**Prioridad:** _Alta_

**Propósito:** _Implementar un e-commerce_
* Servicio: venta de credenciales PREMIUM para que el usuario pueda:
* Usuario ALUMNO: acceder a un nuevo nivel de usuario (Premium) para poder inscribirse a más de un curso o carrera.
* Usuario INSTITUCIÓN: registrarse a un nuevo NIVEL para poder cargar y/o eliminar más de tres cursos o carreras.

**Alias:** _Creación de cursos o carreras_

**Estado:** _Finalizada_

**Iteración(Sprint):** _001_
#
**Prioridad:** _Alta_

**Propósito:** _Revisar la funcionalidad de la base de datos en MySQL e incorporar nuevas tablas para el módulo e-commerce_

**Alias:** _DB MySQL_

**Estado:** _Finalizada_

**Iteración(Sprint):** _003_
#
**Prioridad:** _Alta_

**Propósito:** _Crear DER y Modelo Relacional para documentar las tablas en la DB._

**Alias:** _DER y Modelo Relacional_

**Estado:** _Finalizada_

**Iteración(Sprint):** _003_
#
**Prioridad:** _Alta_

**Propósito:** _Crear un Diagrama de Clases y Casos de Uso para el modelado en POO_

**Alias:** _Diagrama de Clases y Casos de Uso_

**Estado:** _Finalizada_

**Iteración(Sprint):** _003_
#
**Prioridad:** _Alta_

**Propósito:** _Tablero de control para usuarios: Mostrar catálogo_
**Alias:** _ Tablero de control para usuarios_

**Estado:** _Finalizada_

**Iteración(Sprint):** _004_
#

**Prioridad:** _Alta_

**Propósito:** _Tablero de control  administrador CRUD básico funcional de producto y cliente_

**Alias:** _ Tablero de control administrador_

**Estado:** _Finalizada_

**Iteración(Sprint):** _004_

#
### 📃 iii.b. Sprints
#
### 📃 iii.b.a. Sprint 1

**Sprint Backlog:** _El objetivo de este sprint es diseñar el logo del sistema.
Estructura HTML front. Instalación y registro en GIT. Tablero Kanban. Realizar el mapa de sitio._

**Responsabilidades:** 

_Claudio Passero_

_Carlos Figueroa_

_Helen Villarroel_

_Cintia Abate_

_Jennifer Farias_

_Rodrigo Agüero_

_Eduardo Zoto_

**Calendario:** _2 semanas_

**Inconvenientes:** _Descargar un editor de imágenes para tal fin._
#
### 📃 iii.b.b. Sprint 2

**Sprint Backlog:** _En este sprint trabajamos con Frontend y Backend:_
* _Para el Frontend:_
  * HTML : Navegabilidad
  * BOOTSTRAP
  * CSS
  * Web Responsive
* _Para el Backend:_
  * Script de la Base de Datos en MySQL
  * Consultas : Insert – Select
  * Actualizar documento IEEE 830

_La página de inicio tiene un logo, es el definitivo de nuestra página, el cual está vinculado en todas las secciones.
La estructura de nuestra página cuenta con: inicio, página de ingreso,  página de registro de alumnos, página de registro de instituciones, sobre nosotros y otra sobre links de interés referidos a la temática.
Todas las páginas están diseñadas con html5 e integran un navbar, además de estar diseñadas con CSS. Todas tienen aplicado el Bootstrap, cumpliendo así con los requisitos para ser responsive._

**Responsabilidades:** 

_Claudio Passero_

_Carlos Figueroa_

_Helen Villarroel_

_Cintia Abate_

_Jennifer Farias_

_Rodrigo Agüero_

_Eduardo Zoto_

**Calendario:** _2 semanas_

**Inconvenientes:** _Algunas fallas en la implementación del bootstrap.
Necesitamos de material extra (información) para poder conectar la base de datos al MySQL. No llegamos a actualizar el documento en tiempo y forma._
#
### 📃 iii.b.c. Sprint 3

**Sprint Backlog:** _Continuamos trabajamos con Frontend y Backend. 
En esta oportunidad se hará entrega del producto en funcionamiento.
Actualización de documento IEEE 830._

**Responsabilidades:** 

_Claudio Passero_

_Carlos Figueroa_

_Helen Villarroel_

_Cintia Abate_

_Jennifer Farias_

_Rodrigo Agüero_

**Calendario:** _2 semanas_

**Inconvenientes:** _Incorporación de las actividades de otras asignaturas. Demasiadas cosas para realizar en muy poco tiempo (todas relacionadas al proyecto).
Conflictos con botón enviar._

**Actividades específicas de programación web en este Sprint**
* **Validación de campos vacíos mediante Bootstrap (de acuerdo al template de la web oficial), luego con JavaScript la longitud de los campos, tipo de datos en los input. Los campos nombre y apellido deberán validarse con más de 2 caracteres.**

Este punto se realizó en el archivo registro-al.html y funcionesGrupo99.js. Los campos se muestran en rojo cuando la longitud o tipo de dato no son válidos y en verde cuando sí lo son. Los campos nombre y apellido deben contener 2 a 16 dígitos.
Cuando los campos están vacíos muestra un cartel en rojo al presionar el botón enviar con la leyenda “Error: por favor rellena el formulario correctamente”, este cartel dura 6 segundos y posterior a ese tiempo, desaparece.
* **Crear una función en JavaScript para mostrar un cálculo de fechas (edad, día de turno, u otro pertinente al proyecto en desarrollo).**

Este punto se realizó en la página de inicio: index.html, con el texto de que solo podrán registrarse las personas mayores a 18 años, al ingresar la fecha de nacimiento, nos arroja la edad.

* **Uno de los formularios debe tener funcionalidad en el botón Enviar, mostrando un Alert de operación exitosa.**

Este punto se realizó en el registro de alumnos: registro-al.html, al completar los campos con datos válidos, incluido el check box, todos los campos estarán marcados en verde y al presionar el botón enviar nos dará el mensaje “Formulario enviado exitosamente”, se borrarán los datos ingresados en pantalla y este mensaje durará 6 segundos.

* **Una vez procesado el formulario, mostrar en una pantalla siguiente: los datos procesados, la cual debe mantener la estética del sitio, luego de unos segundos, redireccionar a una página de sitio (por ejemplo al index).**

Este punto nos generó conflicto con las funciones que tenía el botón enviar, entonces lo tenemos en una rama aparte, (rama “Rocko”), no pudimos hacer que funcione todo en una sola página.

* **Las funciones en JavaScript deberán estar en un archivo llamado funcionesGrupo99.js. Agregar al menos 2 eventos de Javascript para que el usuario interactúe con el DOM.**

Estas funcionalidades las agregamos en el archivo registro-al.html.
 
La conexión a la base de datos se realizó de registro-al.html, asociado a enviar.php.
#
### 📃 iii.b.d. Sprint 0

**Sprint Backlog:** _Desafío e-commerce: tareas de inicio, revisión y análisis._

**Responsabilidades:** 

_Juan Manuel López_

_Cintia Abate_

_Carlos Figueroa_

_Helen Villarroel_

_Jennifer Farias_

_Virginia Fernández_

**Calendario:** _3 semanas_

**Inconvenientes:** _Dieron error las versiones de Angular - Typescript en su instalación._

**Actividades específicas de programación web en este Sprint**
* **En este sprint realizamos diferentes tareas antes de comenzar con la implementación del e-commerce y de análisis, entre ellas:**
  * Definimos el Scrum Master inicial e hicimos registro de todos los participantes dentro del nuevo repositorio. 
  * Importamos el repositorio anterior al nuevo.
  * Revisamos la documentación IEEE830 y registramos nuevos avances.
  * Revisamos la estructura web Semántica y responsive (RWD).
* ** Análisis**
  * Definimos los requerimientos para desarrollar e-commerce. Revisamos el cumplimiento de los requerimientos previos e hicimos mejoras.
  * Planteamos Historias de Usuarios y Tareas dependientes de las US, incorporándolas en el repositorio remoto GitHub. 
  * Definimos de tareas dentro de las Historias de Usuario en GitHub.
#
### 📃 iii.b.e. Sprint 1

**Sprint Backlog:** _Implementación FRONTEND._

**Responsabilidades:** 

_Juan Manuel López_

_Cintia Abate_

_Carlos Figueroa_

_Helen Villarroel_

_Jennifer Farias_

_Virginia Fernández_

**Calendario:** _3 semanas_

**Inconvenientes:** _Error al implementar el RoutingModule ( Solucionado ) ._

* Planning
* Daily
* Review
* [Retrospective](https://ideaboardz.com/for/Sprint%201/4547921)  

### 📃 iii.b.f. Sprint 4

En este sprint nos reagrupamos y formamos un nuevo equipo de trabajo, buscamos lograr los objetivos propuestos trabajando y colaborando todos los integrantes del grupo.

**Nuevo Equipo:**

🔷Nombre: Gaitán, Alba

🔷Rol: Desarrolladora

🔷Categoría Profesional: Desarrollador front end

🔷Responsabilidad: Maquetadora - Desarrolladora front end - back end

🔷Información de contacto : albagaitan.fsk@gmail.com
#
🔷Nombre: Storello, Brenda

🔷Rol: Desarrolladora

🔷Categoría Profesional: Desarrollador front end

🔷Responsabilidad: Maquetadora - Desarrolladora front end - back end

🔷Información de contacto : Brendastorello@gmail.com
#
🔷Nombre: Ledesma, Sebastián

🔷Rol: Desarrollador

🔷Categoría Profesional: Desarrollador full Stack

🔷Responsabilidad: Maquetador - Desarrollador front end - back end

🔷Información de contacto : sevaledesma@gmail.com
#
🔷Nombre: Lopez, Juan Manuel

🔷Rol: Desarrollador

🔷Categoría Profesional: Desarrollador Full Stack

🔷Responsabilidad: Maquetador - Desarrolladora front end - back end

🔷Información de contacto : juanem@hotmail.com
#

**Registro de las ceremonias en Scrum:**

**Sprint Planning:**
**Los objetivos propuestos fueron:**

* Validaciones con Angular: servicios - inyección de dependencias.
* Tablero de control para usuarios
* Tablero de control  administrador CRUD básico funcional de producto y cliente.
* Actualizar documentación IEEE 830 - tablero Kanban (project) y Wiki.


**INCLUIMOS:**
* Validaciones con Angular
* Tablero de control para usuarios y administrador CRUD básico funcional
* Token 


**Responsabilidades:** 

_Juan Manuel López_

_Alba Gaitán_

_Sebastián Ledesma_

_Brenda Storello_


Esta primera reunión que hicimos fue para comparar proyectos y decidir cuál era más conveniente seguir desarrollando. Nos presentamos los nuevos integrantes del grupo y decidimos, en principio, que tarea podía ir tomando cada uno para ir avanzando.

**Daily Scrum:**
Nos comunicamos constantemente por un grupo de WhatsApp, se asignan tareas que aún no están completas  para poder cumplir con los tiempos establecidos, creemos que es importante que cada miembro del equipo conozca qué debe hacer en cada momento, es ideal para facilitar el día a día. Además acordamos que ante algún bloqueante debemos informarlo en el acto para que el resto del equipo pueda ayudar a encontrar una solución.

**Review:**
Revisamos lo que se realizó durante el Sprint, y analizamos los cambios que tuvo el Product Backlog. Al planificar las actividades, creemos que pudimos tener un mejor control para la realización de las dichas actividades en el tiempo estipulado. Incorporamos y buscamos poner en práctica nuevas herramientas y conocimientos. Logramos los objetivos y pudimos ir avanzando corrigiendo errores y superando obstáculos que llegamos a tener, en las daylis los mencionábamos para encontrarles la solución y lograr el mejor desempeño del equipo. 

**Retrospective:**
Link: https://ideaboardz.com/for/SPRINT4%20-%20RETROSPECTIVE/4724547

