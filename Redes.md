*LA CAPA DE RED*
La capa de red se encarga de llevar los paquetes todo el camino, desde el origen hasta el destino.

La función de la capa de red es tranferir datos desde el host que origina los datos hacia el host que los usa, a través de varias 
varias redes separadas si fuera necesario.

La capa de red utiliza cuatro proceso básicos:

- Direccionamiento
- Encapsulamiento
- Enrutamiento
- Desencapsulamiento

Durante el proceso de encapsulamiento en el host de origen, un paquete IP se construye en la *Capa de red* para transportar
el UDP de la capa 4.

Gracias a esto, el paquete puede llevar un UDP a través de muchas resde y muchos routers. Para ello, las decisiones de
envío están basadas en la información del encabezado del paquete IP.

Consideraciones importantes:

Ningún paquete puede ser enviado sin una ruta.

Los routers y otros dispositivos de networking, almacenan estas rutas en las tablas de enrutamiento, y las usan para determinar dónde enviar los datos.

Los routers en su tabla de enrutamiento tienen tres características principales:
– Red de destino
– Próximo salto
– Métrica

Un router toma una decisión de reenvío para cada paquete que llega a la interfaz del gateway. Este proceso de reenvío es denominado enrutamiento.

El enrutamiento se hace paquete por paquete y salto por salto.

El router hará una de tres cosas con el paquete:

– Enviarlo al router del próximo salto
– Enviarlo al host de destino
– Descartarlo

Podemos usar el Enrutamiento estático o el Enrutamiento dinámico.

La capa de red es la capa más baja que maneja la transmisión de extremo a extremo.

La capa de red necesita conocer la topología de la red y elegir las rutas apropiadas para transmitir los paquetes.





Referencias:
goo.gl/pLJjpY