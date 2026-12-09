# Decisiones de negocio

Este documento reúne las decisiones de negocio que definen la e-commerce de Toolbox. Sirve para entender las necesidades generales de la tienda antes de construirla y es la base para formalizar después los requisitos. Las decisiones salen del análisis de igardi.com, que es la referencia principal, de Hiraoka, Falabella y Sodimac, y del archivo de categorías que entregó el cliente.

## Modelo de tienda

* **DEC-01: Tienda con compra en línea**
* Descripción: Toolbox vende sus productos por internet con carrito de compras y pago en línea. Cada producto también ofrece un botón de consulta por WhatsApp.
* Motivo: Igardi atiende por WhatsApp y no tiene carrito visible, mientras que Hiraoka, Falabella y Sodimac cierran la venta en línea. Toolbox necesita una tienda que venda sin intermediarios y que conserve el contacto directo para productos que el cliente quiere consultar.

- **DEC-02: Dos tipos de cliente**
- Descripción: La tienda atiende a personas y a empresas.
- Motivo: Los productos de Toolbox, como EPP, abrasivos, lubricantes y herramientas industriales, los compran talleres, empresas e industrias, y también público general. Igardi, Hiraoka, Sodimac y Falabella separan estas dos necesidades en su oferta.

## Catálogo y navegación

* **DEC-03: Estructura de categorías de dos niveles**
* Descripción: El catálogo usa las 13 categorías padre del archivo del cliente: Herramientas industriales, EPP y seguridad industrial, Eléctricos, Limpieza, Pintura, Ferretería, Útiles de oficina, Embalaje, Lubricantes y grasas, Adhesivos y selladores, Desengrasante y limpieza, Pilas y baterías, y Abrasivos. Cada una contiene sus subcategorías. Los nombres de las subcategorías se escriben con ortografía corregida, por ejemplo "Adhesivos instantáneos".
* Motivo: Es la estructura que Toolbox entregó y refleja cómo organiza su inventario. Dos niveles permiten encontrar cualquier producto en pocos clics, como en Igardi y Sodimac.

- **DEC-04: Menú principal con desplegable de subcategorías**
- Descripción: El encabezado muestra las categorías padre. Al pasar el cursor sobre una, aparecen sus subcategorías. En móvil, el menú se abre con un botón y recorre las mismas categorías por niveles.
- Motivo: Igardi, Hiraoka y Sodimac usan este patrón. Evita que el cliente regrese al inicio para cambiar de categoría y deja visible todo el catálogo.

* **DEC-05: Buscador en todas las páginas**
* Descripción: Una barra de búsqueda aparece en el encabezado de todas las páginas. Encuentra productos por nombre, SKU y marca.
* Motivo: Los compradores industriales suelen conocer el código o la marca del producto que necesitan. Igardi muestra SKU y marca en cada producto por esa razón.

- **DEC-06: Listado con filtros y orden**
- Descripción: Cada categoría muestra sus productos en una cuadrícula paginada. El cliente filtra por subcategoría, marca y rango de precio, y ordena por popularidad, novedad y precio de menor a mayor o de mayor a menor.
- Motivo: Igardi ofrece estos filtros y órdenes, y Sodimac suma más. Con catálogos de varios miles de productos, el cliente necesita reducir resultados rápido.

* **DEC-07: Ficha de producto completa**
* Descripción: La ficha muestra nombre, marca, SKU, galería de imágenes, precio, disponibilidad, descripción, especificaciones técnicas y productos relacionados. Incluye los botones "Agregar al carro" y "Consultar por WhatsApp".
* Motivo: Igardi, Hiraoka y Sodimac presentan esta información en la ficha. El cliente compara medidas, materiales y compatibilidades antes de pagar, y los productos relacionados ayudan a vender accesorios y repuestos.

- **DEC-08: Marcas como dato del producto**
- Descripción: Cada producto tiene una marca. La tienda ofrece una página por marca con todos sus productos, y la home muestra las marcas principales.
- Motivo: En herramientas, el cliente decide por marca. Igardi dedica una sección y una página a cada marca, y Hiraoka y Falabella hacen lo mismo.

## Precios y stock

* **DEC-09: Precios en soles con IGV incluido**
* Descripción: Todos los precios se muestran en soles con IGV incluido. El IGV es un impuesto de 18 % que paga el comprador dentro del precio y que Toolbox recauda al vender. El cliente ve un solo monto y el carrito no le suma impuestos.
* Motivo: Hiraoka, Sodimac y Falabella muestran un solo precio en soles. Una sola moneda simplifica el pago, y un precio final evita diferencias entre el carrito y el monto cobrado.

- **DEC-10: Promociones con precio tachado**
- Descripción: Un producto con promoción vigente muestra el precio regular tachado junto al precio especial. La promoción tiene fecha de inicio y de fin, y al terminar el producto vuelve a mostrar solo su precio regular.
- Motivo: Hiraoka, Sodimac y Falabella muestran el precio regular tachado junto al precio especial. El tachado comunica el ahorro sin textos adicionales.

* **DEC-11: Disponibilidad visible y venta solo con stock**
* Descripción: Cada producto indica si tiene stock. El cliente no puede agregar al carro un producto sin stock, y la ficha ofrece consultar por WhatsApp cuando falte.
* Motivo: Hiraoka muestra las unidades disponibles y Sodimac permite consultar stock por tienda. Igardi anula pedidos sin stock en sus términos. Mostrar la disponibilidad antes del pago evita esas anulaciones.

## Compra y pago

- **DEC-12: Carrito y proceso de compra en pocos pasos**
- Descripción: El cliente revisa su carrito, ingresa datos de contacto y de entrega, elige el medio de pago y confirma. Puede comprar como invitado o con su cuenta. El invitado ve la casilla "Deseo recibir novedades de Toolbox por correo", sin marcar de inicio, junto al correo de confirmación. El pago también pide nombre, apellido, tipo de documento, número de documento y correo, con las reglas de la API de Nagi Payments (DNI de 8 dígitos, RUC de 11, nombres de 2 a 150 caracteres). Las empresas indican solo su razón social.
- Motivo: Falabella, Sodimac y Hiraoka permiten comprar sin crear cuenta primero. Exigir registro antes de pagar reduce las compras completadas.

* **DEC-13: Cuenta de cliente**
* Descripción: El cliente se registra con correo y contraseña, inicia sesión y recupera su contraseña. En su cuenta consulta sus pedidos y guarda sus direcciones de entrega. El formulario de registro incluye la casilla "Deseo recibir novedades de Toolbox por correo", sin marcar de inicio.
* Motivo: Las cuatro tiendas ofrecen cuenta con historial de pedidos. Una cuenta acelera las compras repetidas, que son frecuentes en insumos como abrasivos, EPP y pilas. La casilla pide el permiso del cliente antes de enviarle ofertas y novedades.

- **DEC-14: Pagos con la API de Nagi Payments**
- Descripción: Toolbox se registra como tenant de Nagi Payments y recibe una clave de acceso a su API de cobros. Cada pedido genera un cobro en soles, con los campos que define la API de Nagi Payments y el número de pedido como referencia. El cliente paga en una pantalla de pago externa a la tienda, con tarjeta o QR, a través de la pasarela (Izipay o Monnet) que Nagi Payments habilite a Toolbox. La tienda marca el pedido como pagado cuando Nagi Payments confirma el cobro con una notificación automática. Toolbox absorbe la comisión, así que el cliente paga el precio que ve en el carrito. El monto mínimo por pedido es S/ 10 y la tienda no guarda datos de tarjeta.
- Motivo: Nagi Payments construye la tienda y ya opera esta plataforma de cobros, que registra cada pago y liquida a Toolbox. Usarla evita contratar otra pasarela y concentra los cobros en un solo sistema. La notificación automática evita marcar pedidos como pagados por una redirección que el cliente puede abandonar. Que Toolbox asuma la comisión mantiene el total del carrito igual al monto cobrado.

## Entrega y postventa

* **DEC-15: Envío a Lima y recojo en local**
* Descripción: La tienda envía los pedidos a domicilio dentro de Lima y permite recogerlos en el local de Toolbox. La ficha y el pago muestran una fecha estimada de entrega.
* Motivo: Toolbox tiene un local físico y por ahora cubre solo Lima. Igardi despacha en 24 a 48 horas, y Hiraoka y Sodimac permiten recoger en tienda. El recojo en local ahorra el costo de envío al cliente.

- **DEC-16: Seguimiento del pedido**
- Descripción: El cliente recibe un correo de confirmación al pagar y ve el estado de su pedido en su cuenta: recibido, pagado, en preparación, enviado o entregado. El pedido pasa a pagado cuando Nagi Payments confirma el cobro.
- Motivo: Falabella y Sodimac ofrecen seguimiento de pedido. Reduce las consultas de clientes que preguntan por su compra.

* **DEC-17: Políticas de despacho y devoluciones publicadas**
* Descripción: La tienda publica sus condiciones de despacho, cambios y devoluciones en páginas propias. Cada página indica plazos, requisitos y productos excluidos.
* Motivo: Igardi, Hiraoka, Sodimac y Falabella publican ambas políticas. El cliente decide con esa información antes de pagar, y la tienda se protege ante reclamos.

## Atención al cliente

- **DEC-18: Contacto directo por WhatsApp**
- Descripción: Un botón de WhatsApp acompaña a cada producto y al sitio completo. Atiende consultas técnicas, de stock y de cantidades grandes.
- Motivo: Igardi usa WhatsApp como canal principal, y Sodimac y Falabella también lo ofrecen. En Perú el cliente espera resolver dudas por ese canal.

* **DEC-19: Ventas a empresas**
* Descripción: Una sección de ventas corporativas presenta un formulario de cotización donde la empresa indica su RUC, contacto y los productos o cantidades que necesita.
* Motivo: Hiraoka tiene "Ventas corporativas" y Sodimac y Falabella tienen "Venta empresa". Las compras por volumen suelen negociarse y no caben en el carrito normal.

- **DEC-20: Páginas informativas y datos de contacto**
- Descripción: La tienda incluye las páginas Nosotros, Contacto, Cómo comprar y Preguntas frecuentes. El pie de página muestra dirección, teléfonos, correo, horario de atención y redes sociales.
- Motivo: Estas páginas generan confianza en una tienda nueva. Igardi y Hiraoka las incluyen, y el pie de página concentra los datos que el cliente busca al final de su recorrido.

* **DEC-21: Libro de reclamaciones virtual y páginas legales**
* Descripción: La tienda incluye un libro de reclamaciones en línea, términos y condiciones, política de privacidad y política de cookies. Un aviso de cookies aparece en la primera visita.
* Motivo: La normativa peruana exige el libro de reclamaciones a los negocios que venden al público. Las cuatro tiendas analizadas lo publican junto con sus textos legales.

- **DEC-22: Novedades por correo**
- Descripción: El equipo de Toolbox redacta desde el panel un mensaje de novedades y lo envía a los compradores que marcaron la casilla "Deseo recibir novedades de Toolbox por correo". Cada mensaje incluye un enlace para dejar de recibirlas.
- Motivo: La casilla solo tiene valor si Toolbox puede escribir a esos compradores. El enlace de baja deja al comprador decidir sobre su correo y evita escribir a quien ya no quiere novedades.

* **DEC-23: Correos de la tienda**
* Descripción: La tienda envía todos sus correos desde una dirección de Toolbox mediante un servicio de envío de correo externo. Estos correos son la confirmación de pago, la recuperación de contraseña, el aviso de recojo, la constancia de reclamo y las novedades.
* Motivo: Varias funciones de la tienda dependen del correo. Un solo servicio mantiene el mismo remitente en todos los mensajes y concentra la revisión de la entrega en un lugar.

## Página de inicio y marca

- **DEC-24: Página de inicio orientada a categorías y ofertas**
- Descripción: La home reúne un banner principal, las categorías padre, productos destacados, las marcas y los beneficios de comprar en la tienda.
- Motivo: Igardi combina estos bloques en su portada, y Hiraoka y Sodimac destacan ofertas y categorías. La home orienta al cliente hacia el catálogo desde el primer momento.

* **DEC-25: Diseño neutro y adaptable a la marca**
* Descripción: La tienda se construye con un diseño neutro. Colores, tipografías y logotipo viven en un único conjunto de valores que se reemplaza cuando Toolbox defina su identidad.
* Motivo: Toolbox aún no tiene logotipo ni manual de marca. Concentrar estos valores en un solo lugar permite aplicar la marca después sin rehacer pantallas.

- **DEC-26: Diseño responsivo con prioridad móvil**
- Descripción: Todas las páginas funcionan en teléfono, tableta y computadora. Los flujos de búsqueda, carrito y pago se diseñan primero para móvil.
- Motivo: Las tiendas analizadas se usan desde el celular, y las compras que parten de un enlace de WhatsApp se abren en el teléfono.

* **DEC-27: Páginas de categoría optimizadas para buscadores**
* Descripción: Cada categoría y producto tiene una dirección web legible, un título y una descripción propios. Cada categoría muestra un texto descriptivo debajo del listado.
* Motivo: Igardi publica textos descriptivos en sus categorías para aparecer en buscadores. Un comprador que busca "guantes dieléctricos" llega directo a la categoría correspondiente.

## Administración

- **DEC-28: Panel de administración del negocio**
- Descripción: El equipo de Toolbox administra desde un panel privado las categorías, los productos, los precios, el stock, los pedidos, los banners de la home y las novedades por correo.
- Motivo: El equipo cambia precios y publica productos sin pedir ayuda a un desarrollador. Las tiendas analizadas actualizan ofertas y catálogo todos los días.

* **DEC-29: Carga masiva de productos**
* Descripción: El panel importa productos, precios y stock desde un archivo de Excel. El archivo incluye categoría, marca, SKU, nombre, descripción y precio.
* Motivo: El catálogo de Toolbox cubre 13 categorías con decenas de subcategorías, y las tiendas de referencia manejan miles de productos. Cargar uno por uno tomaría semanas, y el cliente ya trabaja con archivos de Excel.
