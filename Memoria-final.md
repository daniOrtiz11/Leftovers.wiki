# Leftovers
![alt text](https://github.com/daniOrtiz11/Leftovers/blob/master/mockups/leftovers.png)

**Número de grupo:** 4

**Componentes**:
* Daniel Ortiz Sánchez
* Sergio González Francisco
* Alicia Merayo Corcoba

## Índice
1. Breve descripción
2. Nuestros objetivos
3. Aspectos más importantes
4. A fondo
  * ¿Cómo usar nuestro proyecto?
  * ¿Cómo lo hemos hecho?
  * Propio vs. Externo
  * Problemas encontrados
5. Futuro
6. Análisis post mortem
7. Referencias

## 1. Breve descripción
Leftovers es un proyecto enfocado al desarrollo de una aplicación destinada a la gestión de recetas de cocina.
Aunque puede parecer que el mercado está copado de aplicaciones de este tipo, el enfoque de nuestra aplicación es diferente. En vez de encontrarte con una aplicación en la cual introduces el nombre de la receta y obtienes los aspectos relevantes de su preparación tales como los ingredientes o los pasos a seguir, se ofrece una interfaz en la cual el parámetro de entrada son los ingredientes con los que quieres cocinar.

Este es el enfoque principal de Leftovers, y el que ha guiado el desarrollo principal de la aplicación: poder clasificar las recetas por los ingredientes para posteriormente mostrar las más adecuadas. Esta fue, de hecho, la idea principal que dio lugar al proyecto.

En un primer momento, el planteamiento del desarrollo de una aplicación se enfocó a un brainstorming en el cual queríamos poder solucionar alguno de los problemas con los que nos encontramos en el día a día. Entre todas las ideas obtenidas, la de Leftovers despuntó y tomó fuerza, suponiendo una solución a un problema con el que todos los componentes del grupo nos encontrábamos muchas veces: no saber cómo combinar los distintos ingredientes de los que disponíamos, que sucedía muchas más veces de las que queríamos realizar una nueva receta de la que habíamos oído hablar.

Sin embargo, no está únicamente destinada a este filtro la aplicación, sino que quisimos aprovechar la información almacenada de las distintas recetas para poder aplicar otros filtros como la dificultad de la receta, el número de personas a las que se puede alimentar con esa cantidad de ingredientes, o el tiempo de preparación. Todos estos filtros surgieron de una combinación de la información de la que disponíamos y de otras necesidades que queríamos suplir, como saber si nos iba a dar tiempo a realizar una receta o conocer la cantidad que iba a resultar del proceso de preparación.

Además, la aplicación contempla la opción de que no quieras buscar por ningún ingrediente, por lo que da la opción de ver las recetas almacenadas en la aplicación sin ningún filtrado previo de las mismas, orientado en este caso a personas que quieran explorar las posibilidades culinarias que ofrece la aplicación, más que quedarse con una en concreto.

El resultado final del proceso descrito en esta memoria ha dado lugar a una aplicación que cumple con los objetivos principales planteados en un momento inicial, con una interfaz final agradable y sencilla de cara al usuario, un diseño responsive para la adaptación a distintos dispositivos, y una estructura interna de la aplicación que permite su escalabilidad hacia nuevas funcionalidades, así como un mantenimiento asequible a lo largo de su ciclo de vida.


## 2. Nuestros objetivos
Los objetivos iniciales de la aplicación han evolucionado a lo largo del ciclo de vida de la misma. El objetivo central de clasificación por ingrediente se ha mantenido, y los objetivos secundarios han sido adaptados al desarrollo realizado, priorizándose unos y descartándose otros.

En los objetivos iniciales de la aplicación, teníamos:
* **Filtrado por ingrediente.** Era el objetivo principal del proyecto, poder dar la posibilidad al usuario de obtener las recetas que tenían sus ingredientes.
* **Aplicación de filtros distintos a la obtención de recetas.** Consideraba la opción de evitar ingredientes, y filtrar por número de personas, dificultad o tiempo de preparación. Además, se consideraba la opción de recomendar ingredientes al usuario.
* **Utilización de la cámara del dispositivo para el reconocimiento de ingredientes.** Objetivo con marcado contenido orientado a la evolución del desarrollo multimedia. En vez de un método de entrada basado en texto y su interpretación, se buscaba el uso de la cámara del ordenador para el reconocimiento de los posibles ingredientes mediante la toma de una fotografía.
* **Diseño adaptable a los distintos dispositivos, tanto móviles como de ordenador.** No se quería permitir que la aplicación perdiese su formato al pasar de usarla en un tipo de dispositivo a otro.
* **Uso de contenido multimedia de distinto tipo en la interfaz.** Se ha introducido la aplicación de herramientas multimedia en el reconocimiento de imágenes basado en el uso de la cámara, y la aplicación contaba para mostrar toda su información con contenido multimedia en su formato más habitual, el texto, para mediante un formato agradable para el usuario dar la información más relevante, pero también se quería introducir otro tipo de contenido visual que proporcionase información al usuario, como una foto del proceso o el resultado final de la receta.

Partiendo de estos objetivos, los objetivos más importantes desarrollados durante el proyecto fueron:
* **Obtención de la información disponible en Internet.** Para poder obtener los datos de las recetas, se planteó como un objetivo el desarrollo de una estructura que permitiese obtener la información de una página web y parsearla según un formato dado para, después, rellenar el contenido de las bases de datos.
* **Creación de bases de datos.** Objetivo desarrollado a raíz de la necesidad de almacenar la información que necesita la aplicación para su funcionamiento.
* **Uso de la cámara.** En este caso, se plantearon dos objetivos derivados del uso de la cámara:
  * Por una parte, el uso de herramientas para poder reconocer elementos desde la cámara.
  * Por otra, la traducción de los elementos reconocidos por la cámara de inglés a español.
* **Aplicación de filtros de ingredientes a las recetas.** Se planteó como objetivo el filtrado de la información de la base de datos relativa a las recetas en base a los ingredientes que contenían.
* **Aplicación de otros filtros.** Se puso como objetivo filtrar por número de personas, dificultad, y tiempo de preparación. Se descartó incluir restricciones a qué ingredientes no se querían, por falta de tiempo. Se introdujo así mismo un recomendador de ingredientes al usuario partiendo de la información de la base de datos, para que supiese cuáles podían estar en una receta.
* **Diseño responsive y con una interfaz sencilla.** Se buscó un diseño sencillo y adaptativo, para cubrir el objetivo de una aplicación lo más amigable posible para el usuario final.
* **Inclusión de otro tipo de multimedia.** Aparte del texto y el reconocimiento mediante la cámara, se puso como objetivo incluir otro tipo de multimedia como imágenes.

## 3. Aspectos más importantes
En los aspectos más importantes de la aplicación, destacamos:
* Filtrado de recetas por ingredientes.
* Filtrado de recetas por dificultad, tiempo de preparación, o número de personas.
* Posibilidad de ver todas las recetas sin aplicar filtros.
* Recomendador de ingredientes en base al contenido de la base de datos.
* Utilización de la cámara del ordenador para el reconocimiento de ingredientes.
* Uso de herramientas de traducción para que el contenido estuviese en español.
* Diseño adaptativo.
* Muestra de contenido multimedia en formato texto y en formato imagen.
* Recomendación de recetas por criterios: primero las que se adaptan más a los ingredientes, y después las que contienen alguno de los ingredientes pedidos pero no todos.
* Parseo de información obtenida de Internet mediante web scraping.

Con estos aspectos enumerados, consideramos que se han logrado los objetivos principales planteados, así como se ha aumentado con funcionalidad no contemplada como el recomendador de ingredientes en el buscador, contrarrestando así aspectos que se querían introducir al principio pero que no se introdujeron finalmente.

Estos aspectos enumerados, derivados de los objetivos del punto anterior, dan lugar a la solución buscada por nuestra aplicación, en la que se quería dar al usuario la posibilidad de utilizar una aplicación distinta a las habituales de gestión de recetas, en la que la búsqueda principal no estuviese orientada a título sino a ingrediente, y en la que se mantuviesen otros aspectos secundarios como la aplicación de otro tipo de filtros.

## 4. A fondo
### 4.1. ¿Cómo usar nuestro proyecto?
* Base de datos: aunque para encontrar las recetas se usan algoritmos de scrapy web desde el repositorio de github ya se proporcionar un archivo leftovers_bd.sql con todas las recetas. Sólo necesitamos alguna herramienta donde poder importar la base de datos y además que haga como servidor de la misma. Nosotros hemos apostado por XAMPP, que permite tanto almacenar la base de datos como manejarla en caso de que sea necesaria. 

* Despliegue de aplicación: al estar realizado con Node.js lo primero que tenemos que tener instalado son una versión estable de Node.js y NPM (necesario para la descarga de los módulos y para arrancar la aplicación). una vez hecho nos dirigimos a la carpeta leftovers donde se encuentran los archivos package.json y app.js que son los “main” de la aplicación.  Para arrancar la aplicación bastará estando dentro de ese directorio con la instrucción npm start
En caso de que nos diera error debido a que los módulos no se encontraran instalados habría que instalar manualmente los módulos de google necesarios (vision y translate) con las siguientes instrucciones:
npm install --save google-translate-api
npm install --save @google-cloud/vision
Una vez solucionado el problema de los módulos volvemos a ejecutar la instrucción de arranque y debería inicializarse sin problema.

* Visualización: actualmente la aplicación corre en localhost en el puerto 3000. Una vez dentro ya deberíamos ver la pantalla de inicio de Leftovers y poder empezar a funcionar.
### 4.2. ¿Cómo lo hemos hecho?
En este apartado, se explica cómo hemos desarrollado el proyecto en cuanto al reparto de tareas y organización.

El proyecto ha constado de 4 partes diferenciadas:
* **Fase inicial:** realización de brainstorming y toma de decisión de la idea final del proyecto.
* **Fase de diseño:** detallar la información acerca de cómo vamos a llevar a cabo el proyecto, tanto de diseño (mockups) como de organización para el mismo. También la investigación sobre los distintos lenguajes de programación y técnicas que íbamos a utilizar.
* **Fase de implementación:** una vez realizadas las anteriores, desarrollo e implementación del código en su totalidad.
* **Fase final:** presentación de nuestro producto, realización de la memoria y entrega final.

Para llevar a cabo tanto la organización como el reparto de tareas, hemos utilizado GitHub. La idea fue que semanalmente (normalmente), se hacía un reparto de tareas entre los miembros del grupo a través de Issues que se creaban en GitHub y se asignaban al correspondiente miembro del grupo. Para tener mejor organizado esto, se crearon 4 Milestone principales: Frontend, Backend, Base de datos y Web Crawler.

Cada vez que se creaba un Issue se asignaba a las personas correspondientes y al Milestone correspondiente, teniendo luego la obligación esas personas de cerrar el Issue una vez concluida esa parte, con un pequeño comentario.

Adicionalmente, se han utilizado otras herramientas, como Whatsapp, para tener una comunicación más cercana y rápida entre los miembros del grupo, o por ejemplo, Google Drive, para la realización de parte de la documentación o como almacenamiento de otras cosas (por ejemplo, Mockups).

El reparto de tareas ha sido simple. Debido a que a cada miembro del grupo se le daba mejor o prefería una parte más que otra (por ejemplo, preferencia por el frontend en vez del backend), el reparto de tareas ha sido más sencillo otorgando a cada miembro sus preferencias, aunque al final todos los miembros del grupo han tocado todas las cosas de una manera o de otra.

También creemos que el reparto de tareas ha sido equitativo entre los miembros del grupo y no ha habido ningún problema entre ellos durante el desarrollo del proyecto.

### 4.3 Propio vs. Externo
En este apartado se explicará cuál es el software que hemos realizado por nuestra propia cuenta y cuál es el que hemos utilizado de terceros, dividiéndolo por partes:

* **Front-end:** para comenzar con el front de la página, se utilizó una pequeña plantilla HTML/CSS para dar un estilo más orientado a lo que iba a ser nuestro proyecto, una aplicación web de recetas de cocina. A partir de esa plantilla inicial, se confeccionaron todas las cosas según los mockups que se diseñaron al principio del proyecto. Toda la parte visible de la aplicación web ha sido desarrollada por el equipo del proyecto, incluidos los distintos archivos CSS ubicados dentro del código (excepto el de la plantilla y alguna cosa más específica).

  * *JavaScript/jQuery:* toda la parte de control de los componentes visuales, de las recetas que se muestran dependiendo qué momento etc.. ha sido controlado mediante JavaScript y jQuery. Todos estos controles han sido llevado a cabo por los componentes del grupo, sin necesidad de recurrir a desarrollos externos.

  * *Uso de la cámara:* para que la aplicación permitiera usar la webcam de nuestros ordenadores, se recurrió a una librería desarrollada en JavaScript (webcam.js). Esta misma librería nos dió bastantes problemas, pero tras mucho tiempo de investigación nos fue muy útil. Aún así, tuvimos que cambiar muchas cosas de la misma para que hiciera lo que nosotros queríamos (congelar la cámara etc...)


* **Back-end:** para explicar más detalladamente toda la parte del back, se va a subdividir esta categoría.

  * *Web Scraping:* para poder obtener todas las recetas que posteriormente almacenamos en la base de datos, se ha utilizado la técnica de web scraping, implementada en ficheros python desarrollados por parte del equipo.

  * *Base de datos MySQL:* la base de datos ha sido tanto diseñada como llevada a cabo por nosotros (fichero .sql). Algunos de los componentes del grupo han utilizado gestores de bases de datos específicos (Ej: XAMPP) para poder gestionar de una manera más sencilla y eficiente la base de datos.

  * *NodeJS:* para obtener los datos de la base de datos, utilización de APIs externas  y distintas consultas, se ha utilizado NodeJS. Todos los métodos que se utilizan para poder enviar y recibir información tanto del Front como de la base de datos, han sido implementados por nosotros mismos.

  * *API Google Cloud Vision:* para la realización del reconocimiento de imágenes, se optó por la utilización de esta API. Para poder utilizarla, se importó un módulo de Node que nos facilitó la conexión con la misma. Por otro lado, para poder obtener los datos que queríamos de este reconocimiento, tuvimos que retocar los métodos que nos ofrecía este módulo.
  * *API Google Translator:* una vez realizado el reconocimiento de las imágenes, los posibles objetos que obteníamos nos los devolvían en inglés, por lo que tuvimos que traducirlos mediante el uso de esta API (también con la importación de un módulo en Node).

### 4.4. Problemas encontrados
Dentro de nuestro proyecto, creemos que los mayores problemas que hemos encontrado son los siguientes:
* **Obtención de recetas (Web scraping):** a la hora de obtener las recetas ha habido ciertos problemas, ya que las páginas web que las ofrecen, muchas veces no siguen un mismo patrón para las mismas, por lo que ha sido un trabajo costoso el ir parseando las mismas para que a la hora de almacenarlas en nuestra base de datos, y posteriormente mostrarlas en nuestra aplicación web, lo hicieran de una manera correcta.
* **Uso de la cámara:** el problema de la cámara ha sido bastante importante, ya que creíamos que en un primer momento, con la inclusión de un parámetro en un campo por ejemplo ‘input’ ya íbamos a tener acceso a la webcam de nuestros ordenadores, pero esto no ha sido así. Hasta que hemos encontrado una librería bastante completa y legible, nos ha llevado un tiempo importante. Además, no solo queríamos que la librería estuviera decentemente implementada, sino que tuviéramos la opción de hacer cambios en la misma para poder usarla como quisiéramos en nuestra aplicación. Una vez conseguida, el realizar acciones como congelar la cámara, después descongelarla etc.. ha sido algo que nos ha llevado mucho tiempo.
* **Utilización de API Google Cloud Vision:** obviando los 2 problemas explicados anteriormente, sin duda creemos que este ha sido el mayor problema de todo el proyecto y en el que más teníamos que incidir ya que era el grueso del mismo. Ha sido realmente un infierno el poder conectarnos a esta API, ya no solo a nivel de permisos, certificaciones etc.. sino también a la hora de poder hacerlo desde la parte del back-end, y poder conseguir los datos que nosotros necesitábamos. Además, ya no solo eso, sino que solo uno de los miembros del grupo tenía acceso a Google Vision ya que el intento de conectarse por parte de los otros miembros del grupo ha sido prácticamente imposible. La verdad que esto nos ha chocado mucho, ya que en el uso de otras APIs de Google, no hay tantos problemas, pero creemos que puede ser debido a que el reconocimiento de imágenes es una tarea compleja y sus servidores quizá no soportarían tantas peticiones.

## 5. Futuro
En caso de que se continuara con el proyecto habría varias líneas abiertas por donde seguir para poder seguir mejorando y ampliando la aplicación de Leftovers.

**Despliegue del servicio**

El primer paso si se continuara con el proyecto sería el despliegue de la aplicación como servicio a la web. El despliegue pensado debería poder soportar el acceso a algún tipo de sistema operativo (linux sería lo ideal). Esto es debido a que al ser una aplicación realizada con Node.js es posible que por algún fallo el sistema se “caiga” por tanto se debe poder tener acceso a levantarlo de nuevo. Así mismo se debería implementar un “cron” que automáticamente volviera a levantar el servicio si este se cae por algún error no demasiado grave. Además se debe proporcionar espacio suficiente para albergar la base de datos y proporcionar un manejo , aunque sea básico, de esta.

**Ampliación de funcionalidad**

1. Mejorar recomendación:
Actualmente sí que se da una recomendación en la aplicación pero ésta debe mejorar y recomendar en más casos de los que se tratan actualmente. Para ello habría que recolectar datos de la interacción de los usuarios con la aplicación, mejorar los algoritmos de recomendación o basarnos en alguna clasificación (bayesiana por ejemplo). Debería ser capaz de partiendo de una receta poder recomendar otra que esté relacionada aunque no tenga ningún ingrediente en común.

2. Introducción de usuarios:
Actualmente los usuarios no quedan reflejados de ninguna manera en la aplicación. Poder ofrecer soporte a usuarios sería una de las funcionalidades más importantes a introducir. Poder saber que recetas suele ver el usuario, poder ofrecerle recomendaciones adaptadas a él, poder ofrecer un historial, ingredientes típicos etc.

3. Más lenguajes:
Actualmente la aplicación solo está disponible en castellano, restringida un poco por las recetas e ingredientes que están todos en nuestro idioma. Poder ofrecer el servicio en más idiomas, inglés sobre todo, nos ayudaría a aumentar exponencialmente el número de usuarios que podrían hacer uso de la aplicación. 

**Aumentar las recetas**

Otro paso para el futuro sería aumentar la cantidad de recetas actuales en la base de datos. Aunque la tarea no sería tan sencilla como se parece. Actualmente nos basamos en un algoritmo de scrapy web orientado a una web de recetas en concreto por lo tanto sería necesario la realización de un nuevo algoritmo orientado a las webs más famosas de recetas en la actualidad. 

**Corrección de bugs**

El último paso sería corregir todos los bugs que nos fuéramos encontrando. Es muy probable que la aplicación cuente con algún pequeño bug que se nos haya pasado por alto durante las pruebas y el desarrollo por tanto se debería corregir. Además al aumentar la funcionalidad,  como se explica en los párrafos anteriores, habría que realizar nuevos procesos de prueba etc. A la vez que se van corrigiendo los bugs la aplicación debería de seguir estando activa y levantada, por tanto una metodología DevOps aquí puede encajar muy bien para mantener entornos de la aplicación separados unos de otros.

## 6. Análisis post mortem
Como análisis post mortem de la aplicación lo primero que tenemos que destacar es que los miembros del equipo nos sentimos satisfechos con el producto resultante final.  Pero por supuesto una vez acabado sí que hubiéramos cambiado detalles del proyecto si tuviéramos que volver a empezar de nuevo. 
Cómo se nota una de las partes importantes del proyecto es el reconocimiento de de ingredientes a través de fotos para poder obtener las recetas a partir de ellos. Éste debería haber sido el primer punto en el que nos teníamos que haber centrado desde un primer momento. Llevar a cabo  un estudio en profundidad en la primera fase nos podría haber ayudado a adaptar la aplicación a éste reconocimiento y no al revés, como al final ha tenido que hacerse. Ésto, a parte de quitar varios dolores de cabeza a los integrantes, nos podría haber ayudado a realizar las fases siguientes con mucho más perspectiva de lo que se quería y un desarrollo mucho más claro. Aun así, al final el reconocimiento ha quedado bien integrado dentro de la aplicación.

## 7. Referencias
* https://www.directoalpaladar.com/
* https://www.crummy.com/software/BeautifulSoup/bs4/doc/
* https://cloud.google.com/vision/
* https://cloud.google.com/translate/docs/







