Fecha: 2026-03-03

Nuestra implementación de la API Gateway para regular nuestro proyecto ha sido decidida de realizarse con el framework de desarrollo Spring en Java, hemos tomado esta decisión debido a diversas razones:
* Conocimiento previo: Todo nuestro equipo de desarrollo esta muy familiarizado con Java y desarrollo en Spring gracias a otras asignaturas, por lo que nos resulta más simple.
* Información y documentación: Existe mucha información y recursos para arreglar fallos o dudas que tengamos acerca de este tipo de implementación.
* Compatibilidad total con Spring Security.
* Capacidad de programar lógica de negocio compleja usando Java dentro de los GlobalFilters, algo que nos permite regular todas las urls de nuestro proyecto, y además, viene integrado en el propio Spring, algo más costoso de implementar en otras implementaciones.

Para esta implementación realizaremos un nuevo módulo y desarrollar ahí la implementación. 