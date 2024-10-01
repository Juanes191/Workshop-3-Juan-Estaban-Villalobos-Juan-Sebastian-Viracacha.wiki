Welcome to the Workshop-3-Juan-Estaban-Villalobos-Juan-Sebastian-Viracacha wiki!
# Workshop 3
## Descripcion General

Esta practica  consistió en el desarrollo de un sistema de automatización industrial para monitorear los niveles de líquidos en un tanque químico. Utilizando CODESYS, se diseñó e implementó una interfaz Hombre-Máquina (HMI) que simula el monitoreo en tiempo real de los niveles del tanque, mostrando alertas y permitiendo una interacción intuitiva con el sistema. Además, se conectó el HMI a hardware real utilizando OPENPLC, lo que permitió validar el sistema en condiciones reales mediante el uso de sensores y actuadores.

## Problematica Abordado
![Imagen W3 1](https://github.com/user-attachments/assets/c8dd1c42-9a18-4e33-8dec-132df7377a55)

La probelmatica o situacion que trabajamos en esta practica se centra en el monitoreo preciso y eficiente de los niveles de líquidos en tanques utilizados en procesos industriales. En entornos industriales donde se manejan líquidos químicos, es crucial mantener los niveles de estos líquidos dentro de rangos seguros y operativos. Un desbordamiento o un nivel demasiado bajo puede generar riesgos de seguridad, contaminación, pérdida de producto o incluso daños al equipo.

El desafío radica en diseñar un sistema automatizado que permita monitorear continuamente los niveles de líquido en tiempo real y generar alertas cuando estos niveles se encuentren fuera de los parámetros establecidos. Además, el sistema debe poder interactuar con equipos reales, como sensores de nivel y actuadores, para activar respuestas automáticas, como detener el llenado o vaciado del tanque, cuando sea necesario.

Este tipo de monitoreo es esencial en la industria química y otras industrias donde se manejan fluidos peligrosos o costosos. La implementación de este sistema ayuda a reducir el riesgo de accidentes, minimizar pérdidas, optimizar el uso de recursos y mejorar la seguridad operativa en las plantas. El uso de tecnologías como CODESYS para la simulación y OPENPLC para la validación con equipos reales es clave para garantizar que el sistema sea fiable y adecuado para un entorno industrial.

## Acta De Reunion

| **Fecha**   | **Descripción** |
|-------------|-----------------|
| **23/09/2024** | **División de tareas:** Juan Esteban se encargará de la creación y actualización de la wiki del proyecto y del ensamble físico. Juan Viracachá trabajará en la simulación de procesos utilizando las plataformas CodeSys y OpenPLC. |
| **26/09/2024** | **Avances en tareas:** Se presentaron los primeros avances de las tareas asignadas. Juan Viracachá compartió el progreso en la simulación de los procesos en CodeSys y OpenPLC, mientras que Juan Esteban actualizó la wiki con información clave del proyecto. |
| **29/09/2024** | **Problemas con el ensamble:** Se identificaron dificultades en el proceso de ensamble del sistema. Estos problemas afectan el avance del proyecto, por lo que se discutieron posibles soluciones y ajustes necesarios. |
| **30/09/2024** | **Ensamble final, grabación del video y completación de la wiki:** Se completó el proceso de ensamble, se grabó el video de demostración del funcionamiento del sistema, y se finalizaron los últimos detalles en la wiki. |


## Desarrollo De La Solucion

![Imagen W3 2](https://github.com/user-attachments/assets/98c135fa-8f83-4dc4-a443-c07c3143376c)

Nuestra solucion se enfoco en el uso de los sensores que estan al aldo del tanque donde se establecen ciertos rangos o niveles del liquido dependiendo de la concentracion de dicho liquido logrando detectar todos estos niveles lo cual es importante para el control del proceso. 

Por lo tanto establecimos las variables dentro del proceso:

* H1 - Nivel Correcto: Cuando el nivel de líquido está entre los sensores B1 y B2, el sistema considera que el tanque está en un estado óptimo de llenado, sin necesidad de intervención.
* H2 - Nivel Demasiado Bajo: Si el nivel de líquido está por debajo del sensor B2 pero por encima de B1, el sistema emite una alerta indicando que el nivel es demasiado bajo y debe llenarse.
* H3 - Nivel Demasiado Alto: Si el líquido alcanza el sensor B3, se considera que el nivel es demasiado alto, activando una alerta que puede detener el proceso de llenado para evitar el desbordamiento.
* H4 - Tanque Vacío: Cuando el sensor B1 detecta que no hay líquido en el tanque, se activa el estado de "tanque vacío", lo que indica que es necesario iniciar el proceso de llenado inmediatamente.
* H5 - Error: Un error se genera si hay una discrepancia en las señales, por ejemplo, si B1 y B3 están activados simultáneamente, lo que es físicamente imposible y sugeriría un mal funcionamiento del sistema.

Al definir estas variales y como es su funcioanmiento dentro del proceso y sus involucraciones, realizamos la tabla de verdad tomando como variables de entrada B1, B2, B3 y como variables de salida H1,H2,H3,H4 y H5:

![Tabla de verdad W3](https://github.com/user-attachments/assets/2bcd5468-f3e2-49a8-8447-3715ee390bb5)

A partir de la tabla de verdad usamos Mapas de Karnaught para poder simplificar y hacer un circuito mas ameno al proceso:

![Mapas Karnau](https://github.com/user-attachments/assets/de958e59-33ae-4d41-bb0b-ca62e1819ae7)

Tomando en cuenta las simplificaciones realizadas con los Mapas de Karnaught se establceio el siguiente circuito:

![Circuito W3](https://github.com/user-attachments/assets/d690c748-b7cc-4716-8867-f331b2b4ee11)

Haciendo uso de este circuito que generamos para poder hacer uso de herramientas como CODESYS o OpenPLC transformamos este circito a un diagrama ladder:

![Diagrama Ladder W3](https://github.com/user-attachments/assets/a92465f3-34a9-457e-a882-b282be17fa19)


Ya con todo esto realizado, en especial el diagrama ladder el cual es el que  nos da paso a la logic aen PLC, hicimos uso de CODESYS la cual es una plataforma de desarrollo de automatización que permite diseñar, simular y programar sistemas de control en un entorno virtual con la cual realizamo nuestra simulacion con la cual nos podemos basar para realziar nuestro protitipado. Ademas la herramineta CODESYS tambein hicimos uso de OpenPLC herramienta con la cual pudimos corroborar el correcto funcionamiento de nuestra solucion.

## Resultados
Para llevar a cabo la simulación del sistema de monitoreo de niveles en el tanque químico, utilizamos la plataforma CODESYS, que nos permitió diseñar y probar la lógica de control del proceso en un entorno virtual antes de implementarlo en hardware real. En CODESYS, creamos un diagrama ladder simplificado a partir de los mapas de Karnaugh, que reflejaba la lógica de los sensores y las alertas correspondientes. Además, diseñamos una interfaz Hombre-Máquina (HMI) visual, que proporcionaba una representación en tiempo real del estado del tanque, mostrando los niveles de líquido y generando alertas visuales y sonoras cuando se alcanzaban los límites predefinidos. Esta simulación permitió validar la funcionalidad del sistema y hacer ajustes necesarios para asegurar un comportamiento óptimo.

![CODESYS HMI](https://github.com/user-attachments/assets/c99be7c7-b835-48ec-9eb3-5cc28dacf8d3) ![CODESYS LD](https://github.com/user-attachments/assets/140d2618-b86c-4f84-bf25-b8fd550f287f)


Para validar el sistema con hardware real, empleamos la plataforma OpenPLC, que permitió traducir la lógica de control del sistema a un entorno físico utilizando un Arduino UNO. OpenPLC facilitó la programación del circuito, permitiendo controlar los estados del tanque en función de las señales de los sensores conectados al Arduino. A través de OpenPLC, también logramos solucionar el desafío de las salidas limitadas del Arduino, reconfigurando una entrada digital como salida. Con esta configuración, el sistema pudo operar correctamente, controlando los LEDs que representaban los diferentes estados del tanque, y validando la funcionalidad completa del sistema en un entorno real.

![OpenPLC LD](https://github.com/user-attachments/assets/ef9d6ba9-73ef-45a8-9bd9-5f33b215ac52)

 
Ya habiendo logrado realizar correctamente la simulacion tanto en CODESYS in OpenPLC realizamos el montaje haceindo uso de una protoboard, un arduino UNO, 5 LEDS, un Dip Swithc y jumpers para la conexion de todo el circuito, en este circuito los leds hacen referencia a los disntios estados que definimos al inicio en el plantemaiento de la solución H1-H5 y el Dip Switch hace alución a los tres sensores que monitorean el nivel del agua del tanque B1-B3 y este montaje quedo como se ve en la siguiente imagen:

![Circuito Tanque B1](https://github.com/user-attachments/assets/c7392db3-d47d-4dca-96b3-fb3bfab48c93)

Dentro de la funcionalidad se establecieron  vestados que nos dan las 5 salidas del circuito dando solucion a la situacion que trabajamos:

### 1. Es el estado cuando el nivel del agua esta por debajo del primer sensor por lo que se considera vacio el tanque

![Circuito Tanque Vacio](https://github.com/user-attachments/assets/3954dde2-97df-464d-b21d-aabb500cd87a)

### 2. Es el estado cuando el nivel del agua en el tanque es demasiado bajo y solo se enciende el primer sensor

![Circuito Tanque Primer sensor](https://github.com/user-attachments/assets/d7dde0ac-1e37-40a5-9778-da40f331f792)

### 3. Es el estado donde el nivel del agua es el optimo o el correcto por lo que esta entre el sensor 1 y el dos y el nivel del agua llega al segundo sensor

![Circuito Tanque Segundo sensor](https://github.com/user-attachments/assets/d103d036-3515-4b16-9a4e-09c631a45d3c)

### 4. En este estado es cuando el nivel del agua es demasiado alto por lo que el nivel del agua llega al tercer sensor

![Circuito Tanque Tercer sensor sensor](https://github.com/user-attachments/assets/dc3b66ca-5ae6-488e-9174-ebb66268c9ca)

### 5. Este estado es cuando hay un error ya que no hay posibilidad de que los sensores 1 y 3 esten prendidos si el 2 esta apagado o que el tres este prendido si el 1 y 2 estan apagados estosn son ya errores en los sensores

![Circuito Tanque Error](https://github.com/user-attachments/assets/4cb3c13c-588e-430a-85ef-3c7f6dbfbe43)

Como se puede apreciar en cada imagen hay que tener presente que el dip esta funcionando como si fueran los sensores de modo que la señal que estas mandas son lo que nos permite verificar en que estado esta el tanque variando segun como esten estas señales.

## Analisis De Los Resultados

![Circuito Tanque B2](https://github.com/user-attachments/assets/57da7e66-a204-47d7-8859-c52d4bb605ef)

La solución implementada para el monitoreo de los niveles de líquido en el tanque químico mediante CODESYS y OPENPLC resultó ser efectiva y funcional. El uso de simulaciones para comprobar el funcionamiento previo a la implementación física permitió identificar y corregir posibles errores antes del montaje. A continuación, se detallan los puntos clave de los resultados obtenidos:

### Funcionamiento del Sistema en la Simulación:

En la simulación de CODESYS, se comprobó que el sistema responde correctamente a las variaciones en los niveles de líquido simulados en el tanque. Los diferentes estados del tanque fueron monitoreados en tiempo real, y las alertas correspondientes se activaron de manera adecuada al alcanzar los umbrales predeterminados (nivel demasiado bajo, nivel correcto, nivel demasiado alto).
La implementación del diagrama ladder en OPENPLC permitió corroborar que la lógica diseñada era válida para un entorno industrial real, donde los sensores y actuadores trabajan en conjunto.

### Comportamiento del Sistema en el Montaje Físico:

En el montaje físico, utilizando un Arduino UNO y componentes como LEDs y un dip switch, se verificó la funcionalidad de los estados del sistema (H1-H5) tal como se había diseñado en el proceso de simulación. Los LEDs representaron los diferentes estados del tanque (nivel correcto, nivel bajo, nivel alto, tanque vacío, y error), mientras que el dip switch emuló las señales de los sensores.
El sistema fue capaz de reflejar los estados con precisión al recibir diferentes combinaciones de señales desde el dip switch, lo que confirmó que la lógica de control establecida en la tabla de verdad y simplificada mediante mapas de Karnaugh era consistente.


## Conclusiones

El desarrollo del sistema automatizado para el monitoreo de niveles de líquidos en un tanque químico demostró ser una solución eficiente y confiable tanto en simulaciones como en hardware real. La integración de CODESYS permitió realizar simulaciones precisas del comportamiento del sistema, mientras que la validación en hardware utilizando OPENPLC y Arduino confirmó la funcionalidad del diseño en un entorno físico. El sistema fue capaz de detectar con exactitud los diferentes niveles del líquido y activar las alertas correspondientes, además de identificar y gestionar posibles errores en los sensores, garantizando así la seguridad y fiabilidad del proceso.

Ademas de que el uso de herramientas como los mapas de Karnaugh simplificó el diseño lógico, permitiendo una implementación eficiente del circuito en un diagrama ladder, lo que facilitó su traducción a un entorno industrial real. Esta solución no solo es aplicable al monitoreo de líquidos, sino que tiene potencial para otros procesos industriales que requieran control y automatización en tiempo real, destacando la importancia de la validación física para asegurar el éxito en aplicaciones prácticas.

Finalmente a pesar de encontrar diversos obstáculos durante el desarrollo del sistema, se logró investigar y dar solución tanto en la simulación como, especialmente, en la parte de hardware. Inicialmente, se planeaba utilizar un ESP32 DEVKIT V1 para implementar el circuito, pero el proyecto no avanzaba como se esperaba debido a problemas con el voltaje insuficiente de 3.3V y dificultades en las conexiones. Esto nos llevó a replantear la estrategia y optar por un Arduino UNO, con el que finalmente conseguimos que el circuito funcionara correctamente.

Sin embargo, al cambiar a Arduino, surgió un nuevo desafío: el Arduino UNO solo cuenta con 4 salidas digitales, mientras que el sistema necesitaba 5 salidas para cubrir todos los estados de los sensores y las alertas. Para resolver este problema, investigamos posibles soluciones y logramos cambiar la configuración en OpenPLC. Con esta herramienta, pudimos reprogramar uno de los inputs digitales del Arduino para que funcionara como una salida digital, lo que nos permitió cumplir con los requerimientos del proyecto sin necesidad de cambiar el hardware nuevamente. Este proceso de adaptación fue clave para lograr el éxito del sistema, superando las limitaciones técnicas con una solución creativa y eficiente.
