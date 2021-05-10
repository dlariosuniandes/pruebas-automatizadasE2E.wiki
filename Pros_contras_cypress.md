# Los pros/contras deben ser coherentes con las características de las herramienta.

**PROS**
* Permite mediante un patrón organizar el código que tiene la definición de los pasos a ejecutar.
* Al desacoplar el código donde se definen los escenarios, agrega una capa de abstracción para que no se manipulen directamente sobre la ABP.
* Sirve tanto como un artefacto de documentación como de ejecución de las pruebas
* Para los desarrolladores que han trabajado con el patrón de diseño de fachada, favorece la curva de aprendizaje.

**CONTRAS**
* El etiquetado de ghost al generar ids aleatorios bloquea la ejecución de las pruebas.
* Hay cierta incompatibilidad que genera fallos con webpack cuando se triggean ciertos eventos.
* Se requiere un nivel intermedio de experiencia en programación
* Se observan cierta fragilidad en las pruebas cuando se crean posts.
* Tiene varios componentes que esperan entrada de texto pero no son inputs y no tienen ids.
* La apropiación de conocimiento para el uso de la herramienta requiere una curva de aprendizaje amplia en tiempo.


