---
{"dg-publish":true,"permalink":"/uaslp/2026-b/59-bases-de-datos/59-2-segundo-parcial/repaso-examen-2do-parcial/","dgHomeLink":true,"dgShowBacklinks":true,"dgShowLocalGraph":true,"dgShowGraphDepthControl":true,"dgShowInlineTitle":true,"dgShowFileTree":true,"dgEnableSearch":true,"dgShowToc":true,"dgLinkPreview":true,"dgShowTags":true,"dg-note-properties":{}}
---

# Biblioteca Central
En la biblioteca central de la universidad se requiere automatizar el proceso de prestamo de libros par a mejorar la organizacion y el control del material bibliografico.
Cada libro sera registrado con un folio unico (folio_libro) que servira com identificador. Ademas, se almacena su titulo, el autor o autores, la editorial y el area del conocimento al que pertenece (por ejemplo: Matematicas, Geografia, Fisica, Historia). Estos atributos permiten clasificar y recuperar facilmente los ejemplares dentro del catalogo.
Los usuarios de la bibliotcea se dividen en varias categorias: estudiantes, administrativos, profesores y publico en general. De cada usuario se debe registrar una clave unica de usuario (usuario_id), su nombre completo, direccion, telefono de contacto y la categoria de usuario a la que ertenece. Esta clasificacion permitira aplicar diferentes politicas de prestamo segun el tipo de usuario (por ejemplo, mayor tiempo de prestamo para profesores que para estudiantes).
Para el control de los prestamos, se registran los siguientes datos: la clave del libro (folio_libro), la clave del usuario (usuario_id) que solicita el ejemplar y la fecha en que se solicita el prstamo. En caso de extender el sistema, se podra anadir tambien la fecha de devolucion y el estado del prestamo (vigente, devuelto o retrasado).



# Empresa Comercializadora
La empresa Comercializadora Global administra la informacion de sus clientes, productos y proveedores para poder llevar un mejor control de las ventas.
Los clientes son identificados mediante una clave interna (cliente_id). De cada cliente se almacenan sus nombres y apellidos completos, su CURP, su direccion (compuesta por calle, numero exterior, numero interior, colonia, ciudad, estado y codigo postal) y su fecha de nacimiento, que permite calcular la edad como atributo derivado. 
Los productos que comercializa la empresa cuentan con un codigo unico (producto_id), un nombre descriptivo y un precio unitario. Cada producto se asocia a un unico proveedor, aunque puede ser comparado por muchos clientes diferentes.
Los proveedores son registrados mediante su RFC (atributo clave primaria) y se almacena tambien su nombre comercial y su direccion completa (calle, numero exterior, numero interior, colonia, ciuda, estado, codigo postal). Un proveedor puede suministrar varios productos, pero cada producto solo puede star vinculado a un unico proveedor.
Finalmente, para registrar las ventas, se relaciona el cliente con los productos que compra. Cada operacion de venta contiene la clave del cliente (cliente_id), la clave del producto (producto_id) y, opcionalmente, la cantidad adquirida junto con la fecha de la compra. Esto refleja la relacion muchos a muchos entre clientes y productos


