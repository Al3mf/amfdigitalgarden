---
{"dg-publish":true,"permalink":"/uaslp/2026-b/57-diseno-e-implementacion-de-redes/57-3-tercer-parcial/modulo-13/","dgHomeLink":true,"dgShowBacklinks":true,"dgShowLocalGraph":true,"dgShowGraphDepthControl":true,"dgShowInlineTitle":true,"dgShowFileTree":true,"dgEnableSearch":true,"dgShowToc":true,"dgLinkPreview":true,"dgShowTags":true,"dg-note-properties":{}}
---

# Mensajes ICMP
- Internet Control Message Protocol

# Destino o servicio inalcanzable
Se pued eutiliar un mensaje de desitno inalcanzable ICMP para notificar al origen que un destino o servicio no es accesible
El mensaje ICMP incluira un coidog que indica po rque no se pudo entegar el paquete

Algunos codigos de destino inalcanzable para ICMPv4 son los sguientes:
- 0: red inalcanzable
- 1: host inalcanzable
- 2: protocolo inalcanzable
- 3: puerto inalcanzable

# Tiempo excedido
Cuando el campo Tiempo de Vida (TTL) de un paquete se reduce a 0, se enviara un mensaje ICMPv4 Tiempo Excedido al host de origen
ICMPv6 tambien envia un mensaje de tiemo excedido.

>[!Note]
>Los mensajes de tiempo excedido son utilizados por la herramienta traceroute


# Mensajes ICMPv6
Tiene nuevas caravteristicas y funcionalidad mejorada que no se encuentra en v4, incluendo cuatro nuevos protcolos como parte del protocolo de deteccion de vecinos (ND o NDP)

Los mensajes entre un router IPv6 y un dispositivo IPv6, incluida la asignacion dinamica de direcciones, son los siguientes:
- Mensaje de soicitud de router (RS)
- Mensaje de anuncio de router (RA)

Los mensajes entre dispositivos IPv6, incluida la deteccion de direcciones duplicadas y la resolucion de direcciones, son los siguientes:
- Mensaje de solicitud de vecino (NS)
- Mensaje de anuncio de vecino (NA)

Los routers habilitados para IPv6 envian mensajes de RA cada 200 segundos para proporcionar informacion de direccionamiento a los hosts habilitados para IPv6

El mensaje RA puede incluir inormacion de direccionamiento para el host, como el prefijo, la longitud del prefijo, la direccion DNS y el nombre de dominio.

Un host que utiliza la Configuracion automatica de direcciones sin estado (SLAAC) establecera su puerta de enlace predeterminada en la direccion de enlace local del router que envio el RA.

