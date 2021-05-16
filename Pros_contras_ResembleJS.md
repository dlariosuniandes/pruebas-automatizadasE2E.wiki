# ResembleJS
## Los pros/contras deben ser coherentes con las características de las herramienta.

Se realiza pruebas de regresión visual para 5 escenarios ejecutados sobre Cypress, donde se comparan las capturas de pantalla para la versión 3.3.0 y 3.42.5 de la aplicación bajo pruebas GHOST.

Los resultados de la herramienta se podrán consultar en este enlace: [Ver resultados Resemble JS](https://github.com/hvaron83/pruebas-automatizadasE2E/tree/main/comparison_resemblejs) 


**PROS**
* Al tratarse de una dependencia de node es posible incluir esto con otros frameworks que permitan generar frontend para hacer el procesamiento de imágenes de manera dinámica.
* Puede adaptarse fácilmente a cualquier librería de pruebas que tengas la capacidad de tomar screenshots.
* El archivo de configuración u opciones es muy sencillo y los valores intuitivos.
* Debido a su funcionamiento tipo API es posible reutilizar la lógica para procesar grandes cantidades de imágenes 
* La comparación de imágenes es sumamente rápida
* Si ya tienes tu ambiente de Node JS o un servidor de frontend corriendo es fácil mostrar resultados.


**CONTRAS**
* El procesamiento de imágenes debe hacerse en un paso aparte a la ejecución de pruebas
* Permite solo la comparación de dos imágenes.
* En algunos de mis casos de pruebas en Cypress se ingresan valores de texto diferentes que podrían afectar el mismatch score.
* No reconoce Texto
* Los resultados deben procesarse para que sena presentables