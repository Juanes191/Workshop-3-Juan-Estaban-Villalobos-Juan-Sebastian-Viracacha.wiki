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



## Desarrollo De La Solucion

![Imagen W3 2](https://github.com/user-attachments/assets/98c135fa-8f83-4dc4-a443-c07c3143376c)

Nuestra solucion se enfoco en el uso de los sensores que estan al aldo del tanque donde se establecen ciertos rangos o niveles del liquido dependiendo de la concentracion de dicho liquido logrando detectar todos estos niveles lo cual es importante para el control del proceso. 

Por lo tanto establecimos las variables dentro del proceso:

* H1 - Nivel Correcto: Cuando el nivel de líquido está entre los sensores B1 y B2, el sistema considera que el tanque está en un estado óptimo de llenado, sin necesidad de intervención.
* H2 - Nivel Demasiado Bajo: Si el nivel de líquido está por debajo del sensor B2 pero por encima de B1, el sistema emite una alerta indicando que el nivel es demasiado bajo y debe llenarse.
* H3 - Nivel Demasiado Alto: Si el líquido alcanza el sensor B3, se considera que el nivel es demasiado alto, activando una alerta que puede detener el proceso de llenado para evitar el desbordamiento.
* H4 - Tanque Vacío: Cuando el sensor B1 detecta que no hay líquido en el tanque, se activa el estado de "tanque vacío", lo que indica que es necesario iniciar el proceso de llenado inmediatamente.
* H5 - Error: Un error se genera si hay una discrepancia en las señales, por ejemplo, si B1 y B3 están activados simultáneamente, lo que es físicamente imposible y sugeriría un mal funcionamiento del sistema.

Ya con estas variables definidas vamos a hacer uso de CODESYS y OPENPLC para po

## Resultados



## Analisis De Los Resultados




## Conclusiones


