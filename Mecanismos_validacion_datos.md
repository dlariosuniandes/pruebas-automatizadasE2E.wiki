# Descripción de las estrategias usadas y cómo se integran estas estrategias en los escenarios de pruebas.

<hr>
<h1>POOL DE DATOS A PRIORI</h1>

<strong>Código de las pruebas</strong>: <code>/cypress_ghost_3.42.5/cypress/integration</code> (escenarios desarrollados en Cypress del 20 al 37)

<strong>Tecnología usada</strong>: Página <code>Mockaroo</code>

<strong>Escenarios cubiertos</strong>: 42

<strong>Descripción de la estrategia</strong>:

Se generaron sets de datos a priori a través de Mockaroo para validar valores limite en los campos para crear Post, Tag y Page. Estos datos se integraron a nuevos escenarios en Cypress donde según el tipo de dato cambia el oráculo de prueba: [Ver pruebas](https://github.com/hvaron83/pruebas-automatizadasE2E/tree/main/cypress_ghost_3.42.5) 


## Data Post
![post_data](https://user-images.githubusercontent.com/78768306/119239672-3e0f6800-bb10-11eb-937c-8fdb1e33aecb.png)

## Data Page
![page_data](https://user-images.githubusercontent.com/78768306/119240128-782e3900-bb13-11eb-907a-9229207d6978.png)

## Data Tag
![tag_data](https://user-images.githubusercontent.com/78768306/119239702-61d2ae00-bb10-11eb-81b0-8acf22265f96.png)


<hr>
<h1>POOL DE DATOS (PSEUDO) ALEATORIO DINÁMICO ONLINE</h1>
<strong>Código de las pruebas</strong>: <code>/cypress_ghost_3.42.5/cypress/integration</code> (escenarios desarrollados en Cypress 38, 39, 40, 49, 50, 64, 65, 66, 67, 68, 69, 70)

<strong>Tecnología usada</strong>: API generado mediante página <code>Mockaroo</code>

<strong>Escenarios cubiertos</strong>: 12

<strong>Descripción de la estrategia</strong>:

Se generaron sets de datos aleatorios mediante APIS a través de Mockaroo para validar las fronteras limite en los campos para cambiar el nombre del sitio, invitar, revocar staff y longitud de email para login. Estos datos se integraron a nuevos escenarios en Cypress donde según el tipo de dato cambia el oráculo de prueba: [Ver pruebas](https://github.com/hvaron83/pruebas-automatizadasE2E/tree/main/cypress_ghost_3.42.5)

## Data Schema
![Mockaroo Schema](https://github.com/hvaron83/vinilos/blob/master/mockaroo-schema.png)

## Data API
![Mockaroo API](https://github.com/hvaron83/vinilos/blob/master/mockaroo-api.png)

<hr>
<h1>ESCENARIO ALEATORIO</h1>

<strong>Grupo de escenarios de pruebas</strong>: 1

<strong>Código de las pruebas</strong>: <code>kraken_with_data_pool</code> (escenarios desarrollados en Kraken) y <code>/cypress_ghost_3.42.5/cypress/integration</code> (escenarios desarrollados en Cypress del 1 al 19)

<strong>Tecnología usada</strong>: librería <code>Faker</code> para Ruby

<strong>Escenarios cubiertos</strong>: 54 (Kraken) y 19 (Cypress)

<strong>Descripción de la estrategia Kraken</strong>:

En la ruta del código de las pruebas <code>kraken_with_data_pool/features/web/step_definitions/web_steps.rb</code> se hace uso de la función <code>random_text</code> que integra el uso de la librería <code>Faker</code> para ser consumidos en la definición de los pasos de los escenarios.

20 de los 54 escenarios fueron reutilizados de los escenarios desarrollados en la semana 6 (escenarios en <code>kraken_with_data_pool/features/</code> con nombre de la forma <code>ghostXX.feature</code>) y adaptados para integrar el uso de la función <code>random_text</code>.  Esto no representó mayor dificultad ya que la función ya era usada en los escenarios existentes y sólo se incluyó el uso de la librería <code>Faker</code>.

Los 34 escenarios restantes de los 54 fueron desarrollados en el único escenario <code>kraken_with_data_pool/features/ghost_user_profile_form.feature</code>, el cual carga un archivo .csv (<code>kraken_with_data_pool/user_profile_form_cases.csv</code>) que contiene la definición de los 34 escenarios de prueba.  Este escenario cumple con el patrón para BDT <i>Given-When-Then</i>, que se presenta a continuación:

<pre>Feature: Profile form data validation

@user1 @web @version3.42.5 @scenario21
Scenario: Profile form data validation
  Given I login into the administrator site
  When I load and execute test scenarios from file "user_profile_form_cases.csv"
  Then I should not see any failed scenario for file "user_profile_form_cases.csv"</pre>

Estos escenarios se aplican en el sitio administrador sobre el formulario de perfil del usuario conectado (click en imagen de perfil de esquina inferior izquierda, seleccionar la opción <i>Your Profile</i>)

Se presenta a continuación la descripción de los valores de cada campo del archivo .csv:

<ul>
<li><code>form_type</code>: identificador del formulario al que aplica el escenario.  <i>Valor válido</i>: "Your Profile".</li>
<li><code>field_type</code>: ID del campo de texto (en etiqueta <input> del HTML) sobre el que se realiza el escenario.  <i>Valores válidos</i>: los ID de los campos del formulario.</li>
<li><code>value_type</code>: tipo de valor a generar para ingreso al campo.  <i>Valores válidos</i>: title, sentence, description, tag, slug, email, url, facebook, twitter</li>
<li><code>length</code>: longitud del valor a generar.  <i>Valores válidos</i>: -1 (con longitud generada por la librería Faker), valores enteros positivos</li>
<li><code>special_case</code>: si existe alguna condición especial sobre el el valor a generar.  <i>Valores válidos</i>: none (valor normal), only spaces (generar sólo espacios), bad formed (valor mal formado acorde al tipo de valor)</li>
<li><code>expected</code>: indicador general del oráculo del escenario de prueba.  <i>Valores válidos</i>: pass (se espera que al guardar el formulario, no se generen errores), fail (se esperan errores al guardar el formulario)</li>
</ul>

Así, dentro del paso <i>When I load and execute test scenarios from file "user_profile_form_cases.csv"</i> se lee cada registro del archivo .csv y con los parámetros del archivo se genera el valor mediante el uso de la función <code>random_text</code> que como se indicó antes hace uso de la librería <code>Faker</code>.  Este paso además va generando archivos los archivos ocultos <code>kraken_with_data_pool/.user_profile_form_cases.csv.n_errors</code> y <code>kraken_with_data_pool/.user_profile_form_cases.csv.error_logs</code>.  El primero contiene un conteo de los escenarios de prueba que no cumplen con el indicador general del oráculo (campo <code>expected</code> del .csv) y el segundo los registros específicos que no hay cumplido con la bitácora.  El contenido de estos archivos es el usado pasa el paso <i>Then I should not see any failed scenario for file "user_profile_form_cases.csv"</i> de la definición del escenraio de pruebas.

<strong>Incidencias reportadas</strong>: 9.  Ver en la pestaña <i>Issue</i> del repositorio los incidentes reportados que contienen el prefijo <i>[Validación de datos]</i>.

<strong>Descripción de la estrategia Cypress</strong>:

Los datos para los escenarios del 1 al 19 se generaron con la librería de Faker y fueron parte de la entrega inicial de la semana 5.

