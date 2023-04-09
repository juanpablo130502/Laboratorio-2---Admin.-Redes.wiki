Welcome to the Laboratorio-2---Admin.-Redes wiki!
# **_INTEGRANTES_**

Nicolas David Rincon Canon

Nicolas Santiago Alonso Torres

Juan Pablo Mateus Pardo


# **_LINK VIDEO_**



# **_PROCEDIMIENTO_**

## **_TOPOLOGÍA_**

Para la ejecución del segundo laboratorio de administración de redes fue necesario seguir la misma topología establecida por el profesor.

![image](https://user-images.githubusercontent.com/78219039/230661471-985ad672-f010-482a-9c80-436d3b19a5ee.png)

## **_Síntesis de la metodología seguida para el montaje_**

En esta topología es posible encontrar una DMZ con dos servidores, un espacio WAN en IPv4 por las cuales se pueden conectar las 2 intranets de la topología y por último se puede visualizar dos intranets  IPv6.

## **_Configuración y verificación de la topología_**

Para la realización de este laboratorio es necesario agregar todos los componentes solicitados en la guía del laboratorio 2 Cisco Packet Tracer.
Dentro de la aplicación empleamos los siguientes componentes:

* 8 PCs
* 6 Routers (2811 - con tarjetas  WIC-2T)
* 6 Switches (2960)
* Multilayer switch (3650)
* 3 Servidores

Fue imprescindible realizar la configuración básica de todos los componentes mencionados anteriormente, teniendo como referente los conocimientos previos, pero para la configuración del multilayer switch fue necesario buscar información sobre este procedimiento.


# **_PREGUNTAS DEL LABORATORIO_**

### **_¿Qué  método(s)de  asignación  se  debe(n)  configurar?¿En  qué  terminales  se  deben  configurar  los servicios requeridos?_**

La configuración de los siguientes métodos de asignación permitirá la asignación eficiente del esquema de direccionamiento.

DHCPv6: Este protocolo permite la asignación de direcciones IPv6 de forma automatizada y centralizada. Si un dispositivo o terminal de red necesita una asignación dinámica de direcciones IPv6, se recomienda su implementación.

SLAAC: Este método permite que los dispositivos de red y los puntos finales generen sus propias direcciones IPv6 utilizando la información de configuración de la red. Se recomienda para hardware de red y terminales que no requieran direcciones IPv6 dinámicas.

Asignación manual: En este enfoque, el hardware de la red y los terminales reciben direcciones IPv6 a mano. Se recomienda para terminales y equipos de red que necesiten direcciones IPv6 estáticas.

En dispositivos de red como enrutadores y conmutadores, así como servidores que ofrecen servicios de red como DHCPv6, se deben configurar los servicios necesarios para configurar estos métodos de asignación. Además, los métodos de asignación apropiados deben configurarse en todos los puntos finales que necesitan una dirección IPv6.



### **_¿Dónde se deben ubicar los ACLs?_**

Las access list nos facilitan la opción de manejar la entrada o denegar el permiso de acceso a un protocolo, redes o paquetes, esto se puede ver reflejado en dos tipos de comunicación: INBOUND y OUTBOUND.
El INBOUND es cuando entran desde fuera de las interfaces que están designadas como inside y se deben procesar antes de ser enrrutadas.
En el OUTBOUND se mandan paquetes desde una interfaz seleccionada como inside a una outside y se enrutan antes de ser procesadas.

### **_¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)y/o rutas estáticasy redistribución entre protocolos?_**

Los protocolos de enrrutamiento dinámico más usuados en IPv4 son: OSPFv2 y EIGRP. A continuación se va a presentar las ventajas de cada uno de los protocolos mencionados anteriormente:

### _OSPFv2:_
OSPFv2 (Open Shortest Path First version 2) es un protocolo de enrutamiento de estado de enlace que ofrece muchas ventajas sobre otros protocolos de enrutamiento, como RIP o EIGRP. Algunas de las ventajas más destacadas de OSPFv2 incluyen:

* Convergencia rápida: OSPFv2 utiliza un algoritmo de cálculo de rutas eficiente que minimiza el tiempo necesario para que la red se adapte a los cambios en la topología. Esto significa que la red puede recuperarse rápidamente de fallas o cambios en los enlaces.

* Escalabilidad: OSPFv2 puede manejar redes grandes y complejas, gracias a su capacidad para dividir la red en áreas separadas y usar resúmenes de ruta para reducir la cantidad de información de enrutamiento que se necesita para cada router.

* Flexibilidad: OSPFv2 ofrece una gran cantidad de opciones de configuración y ajuste, lo que permite a los administradores de red optimizar el protocolo para adaptarse a las necesidades específicas de su red.

* Reducción de tráfico de red: OSPFv2 minimiza la cantidad de información de enrutamiento que se intercambia en la red al utilizar la difusión selectiva en lugar de la difusión de toda la red. Esto reduce el tráfico de red y mejora el rendimiento general de la red.

* Seguridad: OSPFv2 ofrece opciones de autenticación para proteger la red de enrutamiento de posibles ataques.

* Soporte para IPv6: OSPFv2 es compatible con IPv6, lo que lo hace una buena opción para redes que están migrando a IPv6.

### _EIGRP:_ 
EIGRP (Enhanced Interior Gateway Routing Protocol) es un protocolo de enrutamiento avanzado que ofrece una serie de ventajas sobre otros protocolos de enrutamiento. Algunas de las principales ventajas de EIGRP son:

* Convergencia rápida: EIGRP utiliza una técnica de difusión de paquetes parciales para reducir la cantidad de información de enrutamiento que se transmite a través de la red, lo que resulta en una convergencia más rápida en comparación con otros protocolos de enrutamiento.

* Escalabilidad: EIGRP es altamente escalable y puede manejar redes grandes y complejas sin sacrificar el rendimiento. También admite la segmentación de la red en múltiples dominios de enrutamiento.

* Ancho de banda eficiente: EIGRP utiliza técnicas avanzadas de enrutamiento y optimización de enlaces para minimizar el uso del ancho de banda de la red.

* Soporte de múltiples protocolos: EIGRP admite múltiples protocolos de capa 3, incluidos IPv4 y IPv6.

* Tolerancia a fallos: EIGRP es capaz de detectar rápidamente y recuperarse de fallas en la red.

* Fácil configuración: EIGRP es fácil de configurar y administrar, lo que lo hace una buena opción para redes de mediano a gran tamaño.


en conclusión EIGRP es un protocolo de enrutamiento avanzado que ofrece una convergencia rápida, escalabilidad, eficiencia de ancho de banda, soporte para múltiples protocolos y tolerancia a fallos. También es fácil de configurar y administrar, lo que lo hace una buena opción para redes empresariales de mediano a gran tamaño y OSPFv2 es un protocolo de enrutamiento robusto, escalable y flexible que puede manejar redes grandes y complejas con rapidez y eficiencia.





### **_¿Qué  servicio(s)de  migración  se  debe(n)implementar  para  permitir  el  acceso al  servidor  Webinstalado en el DMZ configuradocompletamente en IPv6?_**
Se requiere la implementación de servicios de migración para permitir el acceso al servidor web IPv6 desde las intranets de Bogotá y Madrid. La implementación de Dual Stack, que permite que la red transporte paquetes tanto en IPv4 como en IPv6, es la solución más sugerida. La tunelización o la configuración de un proxy IPv6 se pueden usar como planes de respaldo si esto no es posible. En cualquier escenario, la red IPv4 tiene acceso garantizado al servidor web IPv6. A continuación se expande más cada una de ellas:

**Dual Stack:** Esta es la solución más sencilla y eficiente, ya que permite la implementación de paquetes IPv4 e IPv6 en la red al mismo tiempo. Al implementar Dual Stack en los routers y dispositivos de red de ambas intranets, los usuarios podrían acceder al servidor web IPv6 utilizando sus direcciones IPv6.

**Tunelización o tunneling:** Si la implementación de Dual Stack no es posible, se podría utilizar la tunelización para enviar los paquetes IPv6 a través de la red IPv4. Una posible opción es configurar un túnel IPv6 sobre IPv4 en el enrutador DMZ, lo que permitiría el envío y recepción de paquetes IPv6 desde el servidor web a través de la red IPv4.

**Proxy:** También se podría instalar un proxy IPv6 en la DMZ, el cual actuaría como intermediario entre el servidor web IPv6 y los usuarios de las intranets de Bogotá y Madrid. El proxy convertiría las solicitudes IPv6 para el servidor web en solicitudes IPv4 y, a su vez, convertiría las respuestas IPv4 del servidor web en IPv6 para enviarlas a los usuarios en las intranets.

# **_DESAFIO_**

En este laboratorio se fue un reto necesario recordar los temas vistos el semestre pasado en comunicación de redes, los temas vistos el corte pasado de este semestre y los temas vistos en este corte, también fue necesario retomar e investigar sobre IPv6, métodos de migración y sobre los protocolos dinámicos OSPF y EIGRP, pero en lo que más tiempo nos tomó al momento de realizar este laboratorio fue construir una red empresarial basada en IPv4 e IPv6 utilizando subnetting. 


# **_CONCLUSIÓN_**

En el laboratorio se llegó a la conclusión de que uno de los retos fue retomar, repasar y aprender más sobre los temas vistos en comunicación de redes del semestre pasado y los temas vistos en lo que llevamos de este semestre, además nos dimos cuenta de que realizar este tipo de laboratorios nos ayuda para afianzar nuestros conocimientos y empezar a utilizar los temas como tunnel, IPv6, protocolos dinámicos, entre otros. Por último nos enfrentamos a nuevos retos y mirar la solución de diferentes problemas que aún no se habían visto.

# **_REFERENCIAS_**

* https://www.ciscopress.com/articles/article.asp?p=3004580&seqNum=5

* https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6_basic/configuration/15-mt/ip6b-15-mt-book/ip6-add-basic-conn.html

* https://content.cisco.com/chapter.sjs?uri=/searchable/chapter/content/en/us/td/docs/ios-xml/ios/interface/configuration/xe-3s/ir-xe-3s-book/ir-impl-tun-xe.html.xml

* https://www.youtube.com/watch?v=474pi7GAD-o


