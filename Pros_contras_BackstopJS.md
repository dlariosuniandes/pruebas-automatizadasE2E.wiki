# BackstopJS
## Los pros/contras deben ser coherentes con las características de las herramienta.

Se realiza pruebas de regresión visual para 5 escenarios ejecutados sobre Kraken, donde se comparan las capturas de pantalla para la versión 3.3.0 y 3.42.5 de la aplicación bajo pruebas GHOST.

Los resultados de la herramienta se podrán consultar en este enlace: [Ver resultados BackstopJS](https://github.com/hvaron83/pruebas-automatizadasE2E/tree/main/comparison_backstopjs) 

Para realizar la comparación, se tomaron las imágenes de cada escenario separadas por cada versión de GHOST y se sube un http server mediante el cual cada escenario toma las imágenes que están ordenadas por paso y las compara. Al inicio se configuro un umbral de coincidencia incorrecta  de 0.1 varias de las pantallas marcaban diferencias y no pasaban la prueba, esto se presentaba en gran parte por que al realizar las pruebas con Kraken se generan datos aleatorios en las pantallas y por ese motivo las capturas se diferenciaban en los textos que mostraban. Para desechar esos casos se aumento el umbral de coincidencia incorrecta a 8, de esta manera las diferencias por el texto ya no daban pruebas fallidas.

![backstop](https://user-images.githubusercontent.com/78768306/118370881-6d056700-b56f-11eb-9a23-79dc79c410ad.png)
![Imagen4](https://user-images.githubusercontent.com/78768306/118348913-f3d82680-b512-11eb-8d01-2248c46374e3.png)


Las diferencias fueron reportadas en la sección de Issues de este mismo repositorio que podrá consultar [aqui](https://github.com/hvaron83/pruebas-automatizadasE2E/issues) 

**PROS**
* Es una herramienta que proporciona pruebas de regresión visual y no solo comparación de capturas de imágenes
* Puede localizar elementos en el DOM mediante el uso de selectores
* Funciona con Puppeteer
* Soporta generación de reportes HTML para presentar los resultados
* Se puede personalizar la presentación de resultados
* Para las pruebas con aplicaciones Web, existe una amplia variedad de eventos y acciones que pueden ser ejecutados sobre el DOM
* La definición de los pasos llegan a ser componentes reutilizables por diversos escenarios de prueba
* Fácil instalación y uso
* Ejecución de pruebas rápidas
* Se encuentra bastante documentación y foros acerca de la herramienta
* Pruebas por escenarios

**CONTRAS**
* Requiere de conocimiento en desarrollo con lo cual las habilidades de los probadores deben cubrir este aspecto
* Solo permite comparar dos sitios
* Al usar Puppeteer solo es compatible con Chrome únicamente 
