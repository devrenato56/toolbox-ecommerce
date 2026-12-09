# Requisitos de la e-commerce de Toolbox

Este documento reúne los requisitos de la e-commerce de Toolbox. Parte de las decisiones de negocio registradas en `DECISIONS.md` y se escribe por secciones. Esta versión contiene las secciones 1, 2, 3 y 4.

## 1. TO-BE y SIPOC

### 1.1 TO-BE: compra en la tienda en línea

El diagrama muestra cómo funcionará la compra de un producto una vez que la tienda esté en operación. Cada carril corresponde a un actor y las flechas indican el orden de las actividades.

![Diagrama TO-BE de la compra en la tienda en línea de Toolbox](assets/to-be.svg)

#### Actores

| Carril | Rol en el proceso |
|---|---|
| Cliente | Persona o empresa que busca, elige y paga los productos, y recibe el pedido. |
| Tienda en línea | Sistema web de Toolbox. Muestra el catálogo, administra el carro, registra los pedidos y actualiza su estado. |
| Nagi Payments | Plataforma de cobros. Toolbox opera como tenant y la tienda la usa mediante su API. |
| Equipo Toolbox | Personal que responde consultas, prepara los pedidos y los entrega al cliente o al transportista. |
| Transportista | Servicio de reparto que lleva el pedido al domicilio del cliente en Lima. |

#### Descripción del diagrama

1. **Inicio y búsqueda.** El cliente entra a la tienda, busca un producto o navega por las categorías y abre su ficha.
2. **Verificación de stock.** La tienda comprueba si el producto tiene stock. Si no lo tiene, el equipo de Toolbox responde la consulta por WhatsApp y el flujo termina en "Consulta atendida". Si lo tiene, el cliente agrega el producto al carro.
3. **Datos y entrega.** El cliente ingresa sus datos de contacto y de documento, y elige cómo recibir el pedido: envío a domicilio en Lima o recojo en el local.
4. **Registro del pedido.** La tienda valida el stock de nuevo y registra el pedido.
5. **Solicitud del cobro.** La tienda pide el cobro a Nagi Payments. Nagi Payments registra el cobro, crea la sesión de pago y la tienda lleva al cliente a la pantalla de pago.
6. **Pago.** El cliente paga en la pantalla de pago con alguno de los medios que Nagi Payments habilita a Toolbox.
7. **Resultado del pago.** Si el pago no se aprueba, la tienda informa el rechazo y permite reintentar desde la pantalla de pago. Si se aprueba, Nagi Payments avisa a la tienda con una notificación automática.
8. **Confirmación.** La tienda marca el pedido como pagado y envía al cliente un correo de confirmación.
9. **Preparación y entrega.** El equipo de Toolbox prepara el pedido y revisa el tipo de entrega:
   * **Recojo:** el equipo avisa que el pedido está listo y el cliente lo recoge en el local.
   * **Envío:** el equipo entrega el pedido al transportista y este lo lleva al domicilio del cliente en Lima.
10. **Cierre.** La tienda marca el pedido como entregado y el proceso termina en "Pedido entregado".

### 1.2 SIPOC

La tabla resume el proceso de compra en ocho etapas. Cada fila muestra quién aporta, qué entra, qué se hace, qué sale y quién recibe el resultado.

| Suppliers | Inputs | Process | Outputs | Consumers |
|---|---|---|---|---|
| Equipo Toolbox | Archivo de Excel con categorías, productos, marcas, precios y stock | Publicar y mantener el catálogo | Catálogo publicado con precios y stock vigentes | Cliente |
| Tienda en línea<br>Cliente | Catálogo publicado<br>Búsquedas, categorías y filtros del cliente | Buscar y elegir productos | Carro con los productos seleccionados | Tienda en línea |
| Cliente | Nombre, apellido, tipo y número de documento<br>Datos de contacto y dirección<br>Tipo de entrega | Registrar el pedido | Pedido registrado en estado "recibido" | Tienda en línea<br>Equipo Toolbox |
| Tienda en línea<br>Nagi Payments | Solicitud de cobro con monto en soles, datos del comprador y referencia del pedido | Cobrar el pedido | Sesión de pago<br>Resultado del pago | Cliente<br>Tienda en línea |
| Nagi Payments | Notificación automática de cobro pagado | Confirmar el pago | Pedido en estado "pagado"<br>Correo de confirmación | Cliente<br>Equipo Toolbox |
| Equipo Toolbox | Pedido pagado<br>Productos en stock<br>Datos de entrega | Preparar el pedido y despacharlo | Pedido preparado<br>Aviso de recojo en el local o entrega al transportista | Cliente<br>Transportista |
| Transportista<br>Equipo Toolbox | Pedido enviado o listo para recojo | Entregar el pedido | Pedido entregado<br>Estado del pedido actualizado | Cliente<br>Tienda en línea |
| Cliente | Consulta sobre un producto, su stock o una cantidad grande | Atender consultas por WhatsApp | Respuesta a la consulta | Cliente |

## 2. Requisitos funcionales y no funcionales

### 2.1 Requisitos funcionales

Cada requisito describe lo que el sistema deberá hacer. El ejemplo sigue la estructura dato, proceso y salida de la descripción. Los requisitos se agrupan por módulo y su numeración es continua. La columna Estado toma uno de tres valores: aceptado, rechazado o pendiente.

#### 2.1.1 Catálogo y navegación

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-01 | El sistema deberá mostrar en el encabezado de todas las páginas el menú de categorías padre y, al seleccionar una, sus subcategorías. | **Dato:** categoría padre "Abrasivos".<br>**Proceso:** el sistema consulta sus subcategorías.<br>**Salida:** lista con "Discos de corte", "Discos de desbaste", "Rueda flap" y las demás subcategorías de Abrasivos. | Aceptado |
| RF-02 | El sistema deberá listar de forma paginada los productos de la categoría o subcategoría elegida, con imagen, nombre, marca, SKU y precio. | **Dato:** subcategoría "Protección de manos".<br>**Proceso:** el sistema busca los productos asignados a ella y los divide en páginas.<br>**Salida:** cuadrícula con la primera página de productos y los enlaces a las páginas siguientes. | Aceptado |
| RF-03 | El sistema deberá buscar productos por nombre, SKU o marca desde la barra de búsqueda. | **Dato:** texto "guantes dieléctricos".<br>**Proceso:** el sistema compara el texto con el nombre, el SKU y la marca de los productos.<br>**Salida:** lista de productos que coinciden o un mensaje de que no hay resultados. | Aceptado |
| RF-04 | El sistema deberá filtrar el listado de productos por subcategoría, marca y rango de precio. | **Dato:** marca "Snap-on" y precio máximo de S/ 100.<br>**Proceso:** el sistema descarta los productos que no cumplen ambas condiciones.<br>**Salida:** listado con los productos de Snap-on de S/ 100 o menos. | Aceptado |
| RF-05 | El sistema deberá ordenar el listado de productos por popularidad, novedad, precio de menor a mayor y precio de mayor a menor. | **Dato:** criterio "Precio: menor a mayor".<br>**Proceso:** el sistema reordena el listado según el precio.<br>**Salida:** listado con el producto más barato en primer lugar. | Aceptado |
| RF-06 | El sistema deberá mostrar la ficha de cada producto con nombre, marca, SKU, imágenes, precio en soles con IGV incluido, disponibilidad, descripción, especificaciones técnicas y productos relacionados. | **Dato:** producto con SKU "TB-0001".<br>**Proceso:** el sistema consulta los datos del producto y sus productos relacionados.<br>**Salida:** página con la información completa y los botones "Agregar al carro" y "Consultar por WhatsApp". | Aceptado |
| RF-07 | El sistema deberá mostrar los productos de una marca en una página propia de esa marca. | **Dato:** marca "Williams".<br>**Proceso:** el sistema reúne los productos de esa marca.<br>**Salida:** página de la marca con su listado de productos. | Aceptado |
| RF-08 | El sistema deberá mostrar, en los productos con una promoción vigente, el precio regular tachado junto al precio especial. | **Dato:** producto con precio regular de S/ 99.00, precio especial de S/ 79.00 y promoción vigente hoy.<br>**Proceso:** el sistema comprueba que la fecha actual esté dentro de las fechas de la promoción.<br>**Salida:** "S/ 79.00" con "S/ 99.00" tachado. Fuera de las fechas, solo "S/ 99.00". | Aceptado |
| RF-09 | El sistema deberá indicar en el listado y en la ficha si el producto tiene stock y, cuando no lo tenga, reemplazar el botón "Agregar al carro" por la consulta por WhatsApp. | **Dato:** producto con stock 0.<br>**Proceso:** el sistema compara el stock con cero.<br>**Salida:** mensaje "Sin stock", sin botón "Agregar al carro" y con el botón "Consultar por WhatsApp". | Aceptado |
| RF-10 | El sistema deberá asignar a cada categoría y producto una dirección web legible, un título y una descripción propios, y mostrar un texto descriptivo debajo del listado de cada categoría. | **Dato:** categoría "Lubricantes y grasas".<br>**Proceso:** el sistema genera la dirección a partir del nombre y toma el título, la descripción y el texto de los datos de la categoría.<br>**Salida:** página en la dirección "/lubricantes-y-grasas" con su título, su descripción y su texto. | Aceptado |
| RF-11 | El sistema deberá mostrar una página de inicio con banner principal, categorías padre, productos destacados, marcas y beneficios de comprar en la tienda. | **Dato:** solicitud de la página de inicio.<br>**Proceso:** el sistema reúne los banners activos, los productos marcados como destacados y las marcas principales.<br>**Salida:** página de inicio con todos esos bloques. | Aceptado |

#### 2.1.2 Carrito y pedido

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-12 | El sistema deberá agregar al carro un producto con stock en la cantidad indicada por el cliente. | **Dato:** producto con stock 10 y cantidad 2.<br>**Proceso:** el sistema verifica que la cantidad no supere el stock y suma el producto al carro.<br>**Salida:** carro con 2 unidades del producto y subtotal actualizado. | Aceptado |
| RF-13 | El sistema deberá permitir cambiar la cantidad de un producto del carro o quitarlo. | **Dato:** cambio de cantidad de 2 a 3 unidades.<br>**Proceso:** el sistema valida la cantidad contra el stock y recalcula el total.<br>**Salida:** carro con 3 unidades del producto y total actualizado. | Aceptado |
| RF-14 | El sistema deberá permitir comprar sin crear una cuenta y, en ese caso, ofrecer junto al correo de confirmación la casilla "Deseo recibir novedades de Toolbox por correo", sin marcar de inicio. | **Dato:** compra iniciada sin sesión, correo "cliente@ejemplo.com" y casilla de novedades marcada.<br>**Proceso:** el sistema ofrece continuar como invitado, solicita los datos del comprador y guarda la decisión sobre las novedades.<br>**Salida:** pedido registrado sin cuenta asociada y novedades por correo activadas para ese correo. | Aceptado |
| RF-15 | El sistema deberá solicitar y validar los datos del comprador con las reglas de la API de Nagi Payments: tipo de documento (DNI, CE, PAS o RUC), número de documento (8 dígitos para DNI y 11 para RUC), nombre y apellido (de 2 a 150 caracteres cada uno), correo válido y teléfono con código de país. Para un RUC, solicitará la razón social (de 2 a 150 caracteres) en lugar del nombre y el apellido. | **Dato:** tipo de documento DNI y número "1234567".<br>**Proceso:** el sistema comprueba que el DNI tenga 8 dígitos.<br>**Salida:** mensaje de error en el campo "Número de documento". | Aceptado |
| RF-16 | El sistema deberá permitir elegir entre envío a domicilio en Lima y recojo en el local, y solicitar la dirección de entrega cuando el cliente elija el envío. | **Dato:** tipo "Envío a domicilio" y dirección "Av. Arequipa 1234, Lima".<br>**Proceso:** el sistema exige la dirección para este tipo de entrega y comprueba que pertenezca a Lima.<br>**Salida:** entrega registrada en el pedido con esa dirección. | Aceptado |
| RF-17 | El sistema deberá calcular y mostrar la fecha estimada de entrega en la ficha y en el pago, según el tipo de entrega y el plazo de entrega configurado. | **Dato:** envío a domicilio en Lima con plazo de 48 horas hábiles y pedido registrado un lunes.<br>**Proceso:** el sistema suma el plazo a la fecha del pedido en días hábiles.<br>**Salida:** fecha estimada de entrega el miércoles. | Aceptado |
| RF-18 | El sistema deberá registrar el pedido con número único, estado "recibido", detalle de productos, datos del comprador y datos de entrega, después de validar el stock de cada producto. | **Dato:** carro con 2 productos y datos del comprador completos.<br>**Proceso:** el sistema valida el stock, asigna el número de pedido y guarda el detalle.<br>**Salida:** pedido "TB-000123" en estado "recibido". | Aceptado |
| RF-19 | El sistema deberá impedir la confirmación de un pedido cuyo total sea menor a S/ 10. | **Dato:** carro con total de S/ 8.50.<br>**Proceso:** el sistema compara el total con el mínimo de S/ 10.<br>**Salida:** mensaje con el monto mínimo y bloqueo del paso al pago. | Pendiente |

#### 2.1.3 Pagos con Nagi Payments

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-20 | El sistema deberá solicitar a Nagi Payments el cobro del pedido con la estructura de su API: monto en soles (`amount` y `currency` "PEN"), concepto (`concept`), pasarela de pago (`method` "gateway" y `option` "izipay" o "monnet", según la habilitada para Toolbox), comisión a cargo de Toolbox (`feeMode` "merchant"), datos del comprador (`customer` con `documentType`, `documentNumber`, `name`, `lastname` salvo para RUC, `email` y `phoneNumber`), número del pedido como referencia (`externalRef`, hasta 100 caracteres) y una clave de idempotencia única por pedido (cabecera `Idempotency-Key`). | **Dato:** pedido "TB-000123" con total de S/ 250.00, comprador DNI "12345678", nombre "Ana", apellido "Pérez".<br>**Proceso:** el sistema arma la solicitud con esos campos, la envía a la API de Nagi Payments con la clave de acceso de Toolbox y guarda el identificador del cobro en el pedido.<br>**Salida:** cobro creado y vinculado al pedido. | Aceptado |
| RF-21 | El sistema deberá llevar al cliente a la pantalla de pago de Nagi Payments cuando elija pagar, creando la sesión de pago del cobro con el medio que el cliente elija (tarjeta o QR). | **Dato:** pedido con cobro creado y medio de pago "tarjeta".<br>**Proceso:** el sistema solicita la sesión de pago del cobro.<br>**Salida:** el navegador del cliente abre la pantalla de pago. | Aceptado |
| RF-22 | El sistema deberá permitir reintentar desde la página de la tienda el pago de un pedido cuyo intento terminó fallido, o cuyo cliente cerró el formulario de pago sin pagar, sobre el mismo cobro. | **Dato:** intento fallido del pedido "TB-000123".<br>**Proceso:** el sistema informa el resultado y, cuando el cliente pulsa "Reintentar pago", crea una nueva sesión de pago sobre el mismo cobro.<br>**Salida:** mensaje del resultado y nuevo formulario de pago, sin un pedido ni un cobro nuevo. | Aceptado |
| RF-23 | El sistema deberá recibir la notificación automática de pago de Nagi Payments, verificar su firma, ignorar las notificaciones repetidas y marcar el pedido como pagado. | **Dato:** notificación de cobro pagado con firma y referencia "TB-000123".<br>**Proceso:** el sistema verifica la firma, comprueba que el identificador de la notificación no se haya procesado y cambia el estado del pedido.<br>**Salida:** pedido "TB-000123" en estado "pagado". | Aceptado |
| RF-24 | El sistema deberá descontar del stock las unidades de un pedido cuando el pedido pase a pagado. | **Dato:** pedido pagado con 2 unidades de un producto con stock 10.<br>**Proceso:** el sistema resta las unidades del pedido al stock del producto.<br>**Salida:** producto con stock 8. | Aceptado |
| RF-25 | El sistema deberá enviar al comprador un correo de confirmación con el número de pedido, los productos, el total y el tipo de entrega cuando el pedido pase a pagado. | **Dato:** pedido pagado y correo del comprador.<br>**Proceso:** el sistema arma el mensaje con el detalle del pedido y lo envía.<br>**Salida:** correo de confirmación en la bandeja del comprador. | Aceptado |
| RF-26 | El sistema deberá mostrar al cliente el estado de su pago cuando vuelva de la pantalla de pago, sin marcar el pedido como pagado por esa consulta. | **Dato:** regreso del cliente a la tienda después de pagar.<br>**Proceso:** el sistema consulta el estado del pedido en la tienda y el estado del cobro en Nagi Payments.<br>**Salida:** mensaje "Pago en proceso" mientras la notificación no llegue o "Pago confirmado" cuando el pedido ya figura como pagado. | Aceptado |

#### 2.1.4 Cuenta de cliente y seguimiento

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-27 | El sistema deberá registrar una cuenta de cliente con correo y contraseña, y ofrecer la casilla "Deseo recibir novedades de Toolbox por correo", sin marcar de inicio, cuyo valor guardará en la cuenta. | **Dato:** correo "cliente@ejemplo.com", contraseña de 10 caracteres y casilla de novedades marcada.<br>**Proceso:** el sistema valida que el correo no esté registrado y que la contraseña tenga al menos 8 caracteres, y guarda la cuenta junto con la decisión sobre las novedades.<br>**Salida:** cuenta creada, sesión iniciada y novedades por correo activadas. | Aceptado |
| RF-28 | El sistema deberá iniciar la sesión del cliente con su correo y su contraseña. | **Dato:** correo y contraseña registrados.<br>**Proceso:** el sistema valida las credenciales.<br>**Salida:** sesión iniciada o mensaje de datos incorrectos. | Aceptado |
| RF-29 | El sistema deberá permitir al cliente recuperar su contraseña mediante un enlace enviado a su correo. | **Dato:** correo registrado.<br>**Proceso:** el sistema genera un enlace de un solo uso con vigencia de 1 hora y lo envía al correo.<br>**Salida:** correo con el enlace para definir una nueva contraseña. | Aceptado |
| RF-30 | El sistema deberá guardar las direcciones de entrega del cliente en su cuenta y ofrecerlas en sus compras siguientes. | **Dato:** dirección nueva ingresada durante una compra con sesión iniciada.<br>**Proceso:** el sistema guarda la dirección en la cuenta.<br>**Salida:** dirección disponible para elegir en la próxima compra. | Aceptado |
| RF-31 | El sistema deberá mostrar al cliente sus pedidos con número, fecha, total y estado (recibido, pagado, en preparación, enviado o entregado). | **Dato:** cliente con sesión iniciada.<br>**Proceso:** el sistema consulta los pedidos de su cuenta.<br>**Salida:** lista de pedidos con el estado de cada uno. | Aceptado |

#### 2.1.5 Atención al cliente e información

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-32 | El sistema deberá mostrar un botón de WhatsApp en cada ficha de producto y en el sitio, que abra un chat con Toolbox. | **Dato:** clic en el botón desde la ficha de un producto.<br>**Proceso:** el sistema arma el enlace con el número de Toolbox y un mensaje con el nombre y el SKU del producto.<br>**Salida:** chat de WhatsApp con el mensaje inicial listo para enviar. | Aceptado |
| RF-33 | El sistema deberá registrar solicitudes de cotización de empresas con RUC, razón social, datos de contacto, productos y cantidades. | **Dato:** RUC de 11 dígitos, razón social, correo, teléfono y lista de productos con cantidades.<br>**Proceso:** el sistema valida el RUC, registra la solicitud y avisa por correo al equipo de Toolbox.<br>**Salida:** solicitud registrada y mensaje de confirmación para la empresa. | Pendiente |
| RF-34 | El sistema deberá mostrar las páginas Nosotros, Contacto, Cómo comprar y Preguntas frecuentes, y un pie de página con dirección, teléfonos, correo, horario de atención y redes sociales. | **Dato:** solicitud de la página "Cómo comprar".<br>**Proceso:** el sistema obtiene el contenido de la página y el pie de página.<br>**Salida:** página con su contenido y el pie de página con los datos de contacto. | Aceptado |
| RF-35 | El sistema deberá mostrar las páginas de política de despacho, cambios y devoluciones, términos y condiciones, política de privacidad y política de cookies. | **Dato:** solicitud de la página "Política de devoluciones".<br>**Proceso:** el sistema obtiene el contenido de la página.<br>**Salida:** página con los plazos, los requisitos y los productos excluidos. | Aceptado |
| RF-36 | El sistema deberá registrar los reclamos y quejas del cliente en un libro de reclamaciones virtual y enviarle una constancia. | **Dato:** nombre, documento, correo, tipo "Reclamo" y detalle del reclamo.<br>**Proceso:** el sistema valida los datos, asigna un número correlativo y la fecha, y guarda el registro.<br>**Salida:** constancia con el número del reclamo enviada al correo del cliente. | Aceptado |
| RF-37 | El sistema deberá mostrar un aviso de cookies en la primera visita, con enlace a la política de cookies y las opciones de aceptar o rechazar las cookies no esenciales. | **Dato:** primera visita de un navegador.<br>**Proceso:** el sistema comprueba que no exista una decisión guardada sobre cookies.<br>**Salida:** aviso de cookies con las opciones de aceptar o rechazar. | Aceptado |

#### 2.1.6 Administración

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-38 | El sistema deberá permitir el acceso al panel de administración solo a usuarios autorizados mediante usuario y contraseña. | **Dato:** usuario y contraseña de un administrador.<br>**Proceso:** el sistema valida las credenciales.<br>**Salida:** acceso al panel o mensaje de rechazo. | Aceptado |
| RF-39 | El sistema deberá permitir crear, editar, ordenar y ocultar categorías y subcategorías. | **Dato:** subcategoría nueva "Mantas abrasivas" dentro de "Abrasivos".<br>**Proceso:** el sistema guarda la subcategoría y la agrega al menú.<br>**Salida:** subcategoría visible en el menú de la tienda. | Aceptado |
| RF-40 | El sistema deberá permitir crear, editar y ocultar productos con categoría, marca, SKU, nombre, descripción, especificaciones, imágenes, productos relacionados y marca de destacado. | **Dato:** datos de un producto nuevo.<br>**Proceso:** el sistema valida los campos obligatorios y que el SKU no se repita.<br>**Salida:** producto publicado en su categoría. | Aceptado |
| RF-41 | El sistema deberá permitir definir un precio regular y un precio especial con fechas de inicio y fin. | **Dato:** SKU "TB-0001", precio especial de S/ 79.00, inicio el 1 de febrero y fin el 28 de febrero.<br>**Proceso:** el sistema valida que el precio especial sea menor al precio regular y guarda las fechas.<br>**Salida:** producto con precio de oferta durante febrero. | Aceptado |
| RF-42 | El sistema deberá permitir registrar y actualizar el stock de cada producto. | **Dato:** SKU "TB-0001" y stock 25.<br>**Proceso:** el sistema guarda la cantidad y registra el cambio.<br>**Salida:** stock actualizado en la ficha del producto. | Aceptado |
| RF-43 | El sistema deberá importar productos, precios y stock desde un archivo de Excel con categoría, marca, SKU, nombre, descripción, precio y stock. | **Dato:** archivo de Excel con 500 filas.<br>**Proceso:** el sistema valida cada fila y crea o actualiza el producto según su SKU.<br>**Salida:** reporte con las filas cargadas y las filas rechazadas con su motivo. | Aceptado |
| RF-44 | El sistema deberá permitir al equipo de Toolbox consultar los pedidos y cambiar su estado a "en preparación", "enviado" o "entregado". | **Dato:** pedido pagado "TB-000123" y estado "En preparación".<br>**Proceso:** el sistema guarda el nuevo estado con su fecha.<br>**Salida:** estado actualizado en el panel y en la cuenta del cliente. | Aceptado |
| RF-45 | El sistema deberá avisar por correo al cliente cuando su pedido con recojo en el local esté listo. | **Dato:** pedido con recojo en el local marcado como "listo para recojo".<br>**Proceso:** el sistema arma el mensaje con la dirección y el horario del local y lo envía.<br>**Salida:** correo de aviso en la bandeja del cliente. | Aceptado |
| RF-46 | El sistema deberá permitir administrar los banners de la página de inicio y los productos destacados. | **Dato:** imagen de banner, enlace y fechas de publicación.<br>**Proceso:** el sistema guarda el banner y lo activa en las fechas indicadas.<br>**Salida:** banner visible en la página de inicio durante ese periodo. | Aceptado |
| RF-47 | El sistema deberá permitir al equipo de Toolbox consultar las solicitudes de cotización, los reclamos y los compradores que aceptaron recibir novedades por correo. | **Dato:** filtro por tipo "Reclamos".<br>**Proceso:** el sistema obtiene los registros de ese tipo.<br>**Salida:** lista con fecha, datos del cliente y detalle de cada reclamo. | Aceptado |

#### 2.1.7 Novedades por correo

| Requisito | Descripción | Ejemplo | Estado |
|---|---|---|---|
| RF-48 | El sistema deberá permitir al equipo de Toolbox redactar un mensaje de novedades y enviarlo por correo a los compradores que aceptaron recibirlas, con un enlace de baja en cada correo. | **Dato:** asunto "Ofertas de febrero", texto del mensaje y lista de compradores que marcaron la casilla de novedades.<br>**Proceso:** el sistema arma un correo para cada comprador de la lista, con su enlace de baja, y lo envía.<br>**Salida:** mensaje enviado a cada comprador de la lista y registro del envío con su fecha y la cantidad de destinatarios. | Aceptado |
| RF-49 | El sistema deberá permitir a un comprador darse de baja de las novedades desde el enlace de cualquier correo, sin iniciar sesión. | **Dato:** clic en el enlace de baja de un correo de novedades.<br>**Proceso:** el sistema identifica al comprador por el enlace y desactiva sus novedades por correo.<br>**Salida:** mensaje "Ya no recibirás novedades de Toolbox" y exclusión del comprador en los próximos envíos. | Aceptado |

### 2.2 Requisitos no funcionales

Los umbrales de esta sección son valores de partida para la construcción y la aceptación de la tienda. La columna de estándar usa las características de calidad de ISO/IEC 25010:2023 (modelo de calidad del producto). La columna Estado toma uno de tres valores: aceptado, rechazado o pendiente.

| Requisito | Descripción | Métrica | Umbral | Condición | Estándar o característica de calidad | Estado |
|---|---|---|---|---|---|---|
| RNF-01 | El monto de cada cobro enviado a Nagi Payments deberá ser igual al total del pedido en el 100 % de los pedidos. | Diferencia entre el monto del cobro y el total del pedido. | S/ 0.00 | Todo pedido que genera un cobro. | Adecuación funcional: corrección funcional | Aceptado |
| RNF-02 | La tienda deberá registrar cero pedidos con unidades por encima del stock disponible. | Pedidos registrados con unidades que superan el stock disponible. | 0 pedidos | Pedidos simultáneos de un mismo producto. | Adecuación funcional: corrección funcional | Aceptado |
| RNF-03 | En el 95 % de las visitas, el contenido principal de las páginas de categoría y de producto deberá mostrarse en 2.5 segundos o menos. | Largest Contentful Paint (LCP), percentil 95. | ≤ 2.5 s | Teléfono móvil con conexión 4G y catálogo de hasta 10 000 productos. | Eficiencia de desempeño: comportamiento temporal | Aceptado |
| RNF-04 | El 95 % de las búsquedas de productos deberá devolver resultados en 1 segundo o menos. | Tiempo de respuesta de la búsqueda, percentil 95. | ≤ 1 s | Catálogo de 10 000 productos y 50 búsquedas simultáneas. | Eficiencia de desempeño: comportamiento temporal | Aceptado |
| RNF-05 | La tienda deberá atender 200 usuarios concurrentes con un tiempo de respuesta de 3 segundos o menos en el 95 % de las solicitudes y menos de 1 % de errores. | Tiempo de respuesta, percentil 95, y tasa de errores. | ≤ 3 s y < 1 % de errores | Prueba de carga de 30 minutos con 200 usuarios navegando y comprando. | Eficiencia de desempeño: capacidad | Aceptado |
| RNF-06 | El panel deberá importar un archivo de 5 000 productos en 10 minutos o menos. | Tiempo total de importación. | ≤ 10 min | Archivo de Excel con hasta 5 000 filas válidas. | Eficiencia de desempeño: comportamiento temporal | Aceptado |
| RNF-07 | La tienda deberá estar disponible al menos el 99.5 % del tiempo cada mes. | Disponibilidad mensual: tiempo en operación dividido entre el tiempo total. | ≥ 99.5 % (hasta 3 h 36 min de caída al mes) | Se excluye el mantenimiento programado avisado con 24 horas de anticipación. | Fiabilidad: disponibilidad | Aceptado |
| RNF-08 | La tienda deberá restaurar su base de datos con una pérdida máxima de 24 horas de datos y en un máximo de 4 horas. | Punto de recuperación (RPO) y tiempo de recuperación (RTO). | RPO ≤ 24 h y RTO ≤ 4 h | Falla total del servidor de base de datos, con copias de seguridad diarias. | Fiabilidad: capacidad de recuperación | Aceptado |
| RNF-09 | La tienda deberá procesar una sola vez cada notificación de pago, aunque Nagi Payments la envíe más de una vez. | Pedidos con efectos duplicados (doble descuento de stock o doble correo) por una notificación repetida. | 0 pedidos | Reenvío de la misma notificación por parte de Nagi Payments. | Fiabilidad: tolerancia a fallos | Aceptado |
| RNF-10 | Cuando Nagi Payments no responda, la tienda deberá informar al cliente en 10 segundos o menos y conservar el pedido para reintentar el pago. | Tiempo hasta mostrar el mensaje al cliente. | ≤ 10 s | La API de Nagi Payments no responde al crear el cobro o la sesión de pago. | Fiabilidad: tolerancia a fallos | Aceptado |
| RNF-11 | Todo el tráfico entre el navegador y la tienda deberá usar HTTPS con TLS 1.2 o superior. | Porcentaje de solicitudes servidas por HTTPS con TLS 1.2 o superior. | 100 % | Todas las páginas de la tienda y del panel. | Seguridad: confidencialidad | Aceptado |
| RNF-12 | La base de datos y los registros de la tienda no deberán contener datos de tarjeta. | Campos o registros con número de tarjeta o código de seguridad. | 0 | Cualquier pago con tarjeta. | Seguridad: confidencialidad | Aceptado |
| RNF-13 | La tienda deberá guardar todas las contraseñas con un algoritmo de hash con sal, como bcrypt o Argon2. | Porcentaje de contraseñas guardadas con hash con sal. | 100 % | Cuentas de clientes y de administradores. | Seguridad: confidencialidad | Aceptado |
| RNF-14 | La clave de la API de Nagi Payments deberá existir solo en el servidor de la tienda. | Apariciones de la clave en código, respuestas o registros visibles en el navegador. | 0 | Todas las páginas y respuestas de la tienda. | Seguridad: confidencialidad | Aceptado |
| RNF-15 | La tienda deberá aceptar solo las notificaciones de Nagi Payments con firma válida y con una antigüedad de 300 segundos o menos. | Porcentaje de notificaciones aceptadas con firma válida y dentro de la tolerancia. | 100 % | Toda notificación recibida de Nagi Payments. | Seguridad: autenticidad | Aceptado |
| RNF-16 | El panel deberá bloquear durante 15 minutos a un usuario después de 5 intentos fallidos consecutivos de inicio de sesión. | Intentos fallidos consecutivos permitidos antes del bloqueo. | 5 intentos y bloqueo de 15 min | Inicio de sesión de administradores. | Seguridad: resistencia | Aceptado |
| RNF-17 | El panel deberá registrar el usuario, la fecha y los valores anterior y nuevo de cada cambio de precio, stock y estado de pedido, y conservar el registro 12 meses. | Porcentaje de cambios con registro completo. | 100 % y 12 meses de conservación | Cambios hechos desde el panel o por importación. | Seguridad: responsabilidad | Aceptado |
| RNF-18 | Todo formulario que recoja datos personales deberá enlazar la política de privacidad y cumplir la Ley N.° 29733 de Protección de Datos Personales. | Porcentaje de formularios con datos personales que muestran el enlace a la política de privacidad. | 100 % | Registro, datos del comprador, cotización y reclamos. | Seguridad: confidencialidad | Aceptado |
| RNF-19 | Todas las páginas deberán mostrarse sin desplazamiento horizontal ni elementos cortados. | Páginas con desplazamiento horizontal o elementos cortados. | 0 páginas | Anchos de pantalla de 360 px a 1920 px. | Capacidad de interacción: operabilidad | Aceptado |
| RNF-20 | Las páginas principales de compra deberán cumplir las pautas WCAG 2.1 de nivel AA. | Violaciones críticas y serias en una auditoría automática de accesibilidad. | 0 violaciones | Páginas de inicio, categoría, ficha, carro y datos del comprador. | Capacidad de interacción: inclusividad | Aceptado |
| RNF-21 | Un cliente nuevo deberá completar los pasos desde el carro hasta la pantalla de pago en 5 minutos o menos. | Tiempo medio de ejecución de la tarea. | ≤ 5 min | Prueba con 5 usuarios que no conocen la tienda, desde un teléfono móvil. | Capacidad de interacción: operabilidad | Aceptado |
| RNF-22 | Cada error de validación deberá indicar el campo con error y el motivo. | Porcentaje de errores de validación que indican campo y motivo. | 100 % | Formularios de registro, datos del comprador, cotización y reclamos. | Capacidad de interacción: protección ante errores del usuario | Aceptado |
| RNF-23 | La tienda deberá completar sin errores los flujos de búsqueda, carro, pedido y pago en los navegadores soportados. | Porcentaje de flujos completados sin errores. | 100 % | Últimas 2 versiones de Chrome, Edge, Firefox y Safari, incluido Safari en iOS. | Compatibilidad | Aceptado |
| RNF-24 | El cambio de colores, tipografías y logotipo deberá requerir la modificación de un único archivo de valores. | Archivos modificados para aplicar una nueva identidad de marca. | 1 archivo | Aplicación de la marca de Toolbox cuando esté definida. | Mantenibilidad: modificabilidad | Aceptado |
| RNF-25 | Las pruebas automáticas deberán cubrir al menos el 70 % de las líneas de código del carro, el pedido y los pagos. | Cobertura de líneas por pruebas automáticas. | ≥ 70 % | Cada versión publicada de los módulos de carro, pedido y pagos. | Mantenibilidad: capacidad de ser probado | Aceptado |
| RNF-26 | La tienda deberá mantener el tiempo de búsqueda del RNF-04 con un catálogo de hasta 50 000 productos, sin cambios de arquitectura. | Tiempo de respuesta de la búsqueda, percentil 95. | ≤ 1 s | Catálogo de 50 000 productos. | Flexibilidad: escalabilidad | Aceptado |
| RNF-27 | Un comprador dado de baja no deberá recibir más novedades por correo. | Envíos de novedades a correos dados de baja. | 0 envíos | Todo envío posterior a la baja. | Adecuación funcional: corrección funcional | Aceptado |

## 3. Cadena de valor, historias de usuario, casos de uso y product backlog

### 3.1 Cadena de valor

La cadena de valor sigue el modelo de Porter. Muestra las actividades que generan valor para el cliente de Toolbox y las que las sostienen. El margen es lo que queda de la venta después de cubrir el costo de ambos grupos.

![Cadena de valor de la tienda en línea de Toolbox](assets/value-chain.svg)

#### Actividades primarias

| Actividad | Qué hace Toolbox | Requisitos vinculados |
|---|---|---|
| Logística de entrada | Recibe la mercadería y registra en la tienda sus productos, precios y stock, de forma individual o con un archivo de Excel. | RF-39, RF-40, RF-41, RF-42, RF-43 |
| Operaciones | Publica el catálogo, recibe el pedido del cliente, cobra con Nagi Payments, confirma el pago y prepara el pedido. | RF-01 a RF-07, RF-11, RF-12 a RF-26, RF-44 |
| Logística de salida | Entrega el pedido por envío a domicilio en Lima o por recojo en el local, y mantiene informado al cliente del estado. | RF-16, RF-17, RF-31, RF-44, RF-45 |
| Marketing y ventas | Muestra el inicio con banners y promociones, aparece en buscadores, envía novedades por correo y atiende consultas de compras grandes. | RF-08, RF-10, RF-11, RF-33, RF-46, RF-48, RF-49 |
| Servicio posventa | Permite hacer seguimiento del pedido, publica las políticas de cambios y devoluciones, registra reclamos y responde por WhatsApp. | RF-31, RF-32, RF-35, RF-36 |

#### Actividades de apoyo

| Actividad | Qué aporta | Requisitos vinculados |
|---|---|---|
| Infraestructura | Panel de administración, páginas informativas y legales, libro de reclamaciones y protección de datos personales. | RF-34, RF-35, RF-36, RF-37, RNF-18 |
| Recursos humanos | Equipo de Toolbox con acceso autorizado al panel y con un registro de los cambios que hace. | RF-38, RNF-16, RNF-17 |
| Desarrollo tecnológico | Tienda web responsiva, panel, integración con la API de Nagi Payments y marca configurable. | RF-20, RF-21, RF-23, RNF-19, RNF-24 |
| Abastecimiento | Productos y marcas del catálogo, pasarela de pago, servicio de correo y WhatsApp. | RF-20, RF-25, RF-32 |

### 3.2 Historias de usuario

Cada historia describe una necesidad de un actor y se vincula con los requisitos funcionales de la sección 2. Los criterios de aceptación siguen la forma dado, cuando y entonces, y las referencias a un RNF indican el umbral que la historia también debe cumplir. Las historias HU-16 y HU-30 dependen de los requisitos RF-19 y RF-33, que están pendientes de confirmar.

#### E-01 Catálogo y navegación

##### HU-01: Navegar por categorías

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-01 |
| Redacción | Como visitante, quiero recorrer las categorías y subcategorías de productos, para llegar a lo que busco sin conocer su nombre. |
| Requisitos vinculados | RF-01, RF-02 |
| Criterios de aceptación | 1. Dada cualquier página de la tienda, cuando el visitante abre el menú, entonces ve todas las categorías padre activas.<br>2. Dada la categoría "Abrasivos", cuando el visitante la selecciona, entonces ve sus subcategorías, como "Discos de corte" y "Rueda flap".<br>3. Dada una subcategoría con más productos que los de una página, cuando el visitante la abre, entonces ve los productos paginados, cada uno con imagen, nombre, marca, SKU y precio. |

##### HU-02: Buscar productos

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-02 |
| Redacción | Como visitante, quiero buscar productos por nombre, SKU o marca, para encontrar rápido un producto concreto. |
| Requisitos vinculados | RF-03 |
| Criterios de aceptación | 1. Dado el texto "guantes dieléctricos", cuando el visitante busca, entonces ve los productos cuyo nombre, SKU o marca coinciden.<br>2. Dado un texto sin coincidencias, cuando el visitante busca, entonces ve un mensaje de que no hay resultados.<br>3. Dado un catálogo de 10 000 productos, el 95 % de las búsquedas responde en 1 segundo o menos (RNF-04). |

##### HU-03: Filtrar y ordenar el listado

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-03 |
| Redacción | Como visitante, quiero filtrar el listado por subcategoría, marca y precio, y ordenarlo, para comparar opciones. |
| Requisitos vinculados | RF-04, RF-05 |
| Criterios de aceptación | 1. Dados la marca "Snap-on" y un precio máximo de S/ 100, cuando el visitante aplica los filtros, entonces ve solo los productos que cumplen ambas condiciones.<br>2. Dado el criterio "Precio: menor a mayor", cuando el visitante lo elige, entonces el producto más barato aparece primero.<br>3. El visitante puede ordenar por popularidad, novedad, precio de menor a mayor y precio de mayor a menor. |

##### HU-04: Ver la ficha del producto

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-04 |
| Redacción | Como visitante, quiero ver la ficha completa de un producto, para decidir si me sirve antes de comprarlo. |
| Requisitos vinculados | RF-06 |
| Criterios de aceptación | 1. Dado un producto con SKU "TB-0001", cuando el visitante abre su ficha, entonces ve nombre, marca, SKU, imágenes, precio en soles con IGV incluido, disponibilidad, descripción, especificaciones técnicas y productos relacionados.<br>2. Dado un producto con stock, cuando el visitante abre su ficha, entonces ve los botones "Agregar al carro" y "Consultar por WhatsApp". |

##### HU-05: Ver promociones

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-05 |
| Redacción | Como visitante, quiero ver el precio regular tachado junto al precio especial, para saber cuánto ahorro. |
| Requisitos vinculados | RF-08 |
| Criterios de aceptación | 1. Dado un producto con precio regular de S/ 99.00, precio especial de S/ 79.00 y una promoción vigente hoy, cuando el visitante lo ve, entonces aparece "S/ 79.00" con "S/ 99.00" tachado.<br>2. Dado el mismo producto fuera de las fechas de la promoción, cuando el visitante lo ve, entonces aparece solo "S/ 99.00". |

##### HU-06: Conocer la disponibilidad

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-06 |
| Redacción | Como visitante, quiero saber si un producto tiene stock, para no armar un carro con productos que no puedo comprar. |
| Requisitos vinculados | RF-09 |
| Criterios de aceptación | 1. Dado un producto con stock 0, cuando el visitante ve el listado o la ficha, entonces aparece el mensaje "Sin stock".<br>2. Dado un producto sin stock, cuando el visitante abre su ficha, entonces no aparece el botón "Agregar al carro" y sí aparece el botón "Consultar por WhatsApp". |

##### HU-07: Ver los productos de una marca

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-07 |
| Redacción | Como visitante, quiero ver todos los productos de una marca en una página propia, para elegir entre los productos del fabricante que prefiero. |
| Requisitos vinculados | RF-07 |
| Criterios de aceptación | 1. Dada la marca "Williams", cuando el visitante abre su página, entonces ve el listado de productos de esa marca.<br>2. Dada una marca con más productos que los de una página, cuando el visitante abre su página, entonces ve los productos paginados. |

##### HU-08: Ver la página de inicio

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-08 |
| Redacción | Como visitante, quiero ver una página de inicio con las categorías y los productos destacados, para empezar a explorar la tienda desde ahí. |
| Requisitos vinculados | RF-11 |
| Criterios de aceptación | 1. Dada la solicitud de la página de inicio, cuando el sistema la arma, entonces muestra el banner principal, las categorías padre, los productos destacados, las marcas y los beneficios de comprar en la tienda.<br>2. Dado un banner activo, cuando el visitante abre el inicio, entonces ve ese banner en la posición del banner principal. |

##### HU-09: Encontrar la tienda en buscadores

| Campo | Detalle |
|---|---|
| Épica | E-01 Catálogo y navegación |
| Número de historia | HU-09 |
| Redacción | Como visitante que llega desde un buscador, quiero que cada categoría y producto tenga una dirección, un título y una descripción propios, para llegar directo a lo que busco. |
| Requisitos vinculados | RF-10 |
| Criterios de aceptación | 1. Dada la categoría "Lubricantes y grasas", cuando el sistema la publica, entonces queda disponible en la dirección "/lubricantes-y-grasas" con su título y su descripción propios.<br>2. Dada cualquier categoría, cuando el visitante abre su listado, entonces ve un texto descriptivo debajo del listado.<br>3. Dado cualquier producto, cuando el sistema lo publica, entonces tiene una dirección, un título y una descripción propios. |

#### E-02 Carrito y pedido

##### HU-10: Agregar un producto al carro

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-10 |
| Redacción | Como visitante, quiero agregar un producto al carro con la cantidad que necesito, para comprar varios productos en un solo pedido. |
| Requisitos vinculados | RF-12 |
| Criterios de aceptación | 1. Dado un producto con stock 10, cuando el visitante agrega 2 unidades, entonces el carro muestra 2 unidades del producto y el subtotal actualizado.<br>2. Dado un producto con stock 10, cuando el visitante intenta agregar 11 unidades, entonces el sistema no las agrega y muestra el stock disponible. |

##### HU-11: Modificar el carro

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-11 |
| Redacción | Como visitante, quiero cambiar la cantidad de un producto del carro o quitarlo, para corregir mi compra antes de pagar. |
| Requisitos vinculados | RF-13 |
| Criterios de aceptación | 1. Dado un producto con 2 unidades en el carro, cuando el visitante cambia la cantidad a 3, entonces el sistema valida el stock y el total se recalcula.<br>2. Dado un producto en el carro, cuando el visitante lo quita, entonces desaparece del carro y el total se recalcula. |

##### HU-12: Comprar sin crear una cuenta

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-12 |
| Redacción | Como comprador nuevo, quiero comprar como invitado, para terminar mi compra sin registrarme. |
| Requisitos vinculados | RF-14 |
| Criterios de aceptación | 1. Dada una compra iniciada sin sesión, cuando el visitante llega a los datos del comprador, entonces el sistema le ofrece continuar como invitado.<br>2. Dado el correo de confirmación, cuando el sistema lo solicita, entonces muestra junto a él la casilla "Deseo recibir novedades de Toolbox por correo", sin marcar.<br>3. Dado un invitado que marca la casilla, cuando confirma el pedido, entonces el pedido queda sin cuenta asociada y las novedades quedan activas para ese correo. |

##### HU-13: Ingresar los datos del comprador

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-13 |
| Redacción | Como comprador, quiero ingresar mis datos de documento y contacto con mensajes claros de error, para que mi cobro se registre sin rechazos. |
| Requisitos vinculados | RF-15 |
| Criterios de aceptación | 1. Dados el tipo de documento DNI y el número "1234567", cuando el comprador avanza, entonces el sistema muestra un error en el campo "Número de documento".<br>2. Dado un comprador con RUC de 11 dígitos, cuando el sistema pide sus datos, entonces solicita la razón social en lugar del nombre y el apellido.<br>3. El sistema valida que el nombre y el apellido tengan entre 2 y 150 caracteres, que el correo sea válido y que el teléfono incluya el código de país.<br>4. Cada error de validación indica el campo y el motivo (RNF-22). |

##### HU-14: Elegir la entrega

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-14 |
| Redacción | Como comprador, quiero elegir entre envío a domicilio en Lima y recojo en el local, y ver la fecha estimada, para saber cuándo tendré mi pedido. |
| Requisitos vinculados | RF-16, RF-17 |
| Criterios de aceptación | 1. Dado el tipo "Envío a domicilio", cuando el comprador continúa, entonces el sistema exige una dirección y comprueba que pertenezca a Lima.<br>2. Dado el tipo "Recojo en el local", cuando el comprador continúa, entonces el sistema no pide una dirección.<br>3. Dados un envío a domicilio con plazo de 48 horas hábiles y un pedido registrado un lunes, cuando el sistema calcula la fecha, entonces muestra el miércoles en la ficha y en el pago. |

##### HU-15: Registrar el pedido

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-15 |
| Redacción | Como sistema, quiero registrar el pedido con su detalle después de validar el stock, para conservar lo que el cliente compró. |
| Requisitos vinculados | RF-18 |
| Criterios de aceptación | 1. Dado un carro con 2 productos y los datos del comprador completos, cuando el cliente confirma, entonces el sistema registra el pedido con número único, por ejemplo "TB-000123", en estado "recibido".<br>2. Dado un producto cuyo stock bajó por debajo de la cantidad pedida, cuando el cliente confirma, entonces el sistema no registra el pedido e indica qué producto no alcanza.<br>3. Dados pedidos simultáneos de un mismo producto, el sistema no registra pedidos con unidades por encima del stock (RNF-02). |

##### HU-16: Respetar el monto mínimo del pedido

| Campo | Detalle |
|---|---|
| Épica | E-02 Carrito y pedido |
| Número de historia | HU-16 |
| Redacción | Como sistema, quiero impedir la confirmación de pedidos menores a S/ 10, para que Nagi Payments acepte el cobro. |
| Requisitos vinculados | RF-19 |
| Criterios de aceptación | 1. Dado un carro con total de S/ 8.50, cuando el cliente intenta pasar al pago, entonces el sistema muestra el monto mínimo y bloquea el paso.<br>2. Dado un carro con total de S/ 10 o más, cuando el cliente pasa al pago, entonces el sistema continúa. |

#### E-03 Pagos con Nagi Payments

##### HU-17: Solicitar el cobro a Nagi Payments

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-17 |
| Redacción | Como sistema, quiero pedir a Nagi Payments el cobro del pedido con la estructura de su API, para que el cliente pueda pagar. |
| Requisitos vinculados | RF-20 |
| Criterios de aceptación | 1. Dado el pedido "TB-000123" con total de S/ 250.00, cuando el sistema solicita el cobro, entonces envía `amount`, `currency` "PEN", `concept`, `method` "gateway", `option` ("izipay" o "monnet"), `feeMode` "merchant", `customer` y `externalRef` con el número del pedido.<br>2. Dado un pedido de comprador con RUC, cuando el sistema arma `customer`, entonces envía la razón social en `name` y omite `lastname`.<br>3. Dado el mismo pedido solicitado dos veces, cuando el sistema envía la solicitud, entonces usa la misma `Idempotency-Key` y existe un solo cobro.<br>4. El monto del cobro es igual al total del pedido (RNF-01).<br>5. Dado que Nagi Payments no responde, el sistema informa al cliente en 10 segundos o menos y conserva el pedido (RNF-10). |

##### HU-18: Pagar el pedido

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-18 |
| Redacción | Como comprador, quiero pagar con tarjeta o QR en una pantalla de pago segura, para completar mi compra. |
| Requisitos vinculados | RF-21 |
| Criterios de aceptación | 1. Dados un pedido con cobro creado y el medio de pago "tarjeta", cuando el cliente elige pagar, entonces el sistema crea la sesión de pago y abre la pantalla de pago.<br>2. La base de datos y los registros de la tienda no contienen datos de tarjeta (RNF-12). |

##### HU-19: Reintentar el pago

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-19 |
| Redacción | Como comprador, quiero reintentar el pago desde la tienda cuando mi intento falla, para no perder el pedido. |
| Requisitos vinculados | RF-22 |
| Criterios de aceptación | 1. Dado un intento de pago fallido del pedido "TB-000123", cuando el cliente vuelve a la tienda, entonces ve el resultado y el botón "Reintentar pago".<br>2. Dado el botón "Reintentar pago", cuando el cliente lo pulsa, entonces el sistema crea una nueva sesión de pago sobre el mismo cobro, sin crear un pedido ni un cobro nuevos.<br>3. Dado un cliente que cierra el formulario de pago sin pagar, cuando vuelve a la tienda, entonces ve el mismo botón "Reintentar pago". |

##### HU-20: Confirmar el pago con la notificación automática

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-20 |
| Redacción | Como sistema, quiero marcar el pedido como pagado solo cuando Nagi Payments lo notifique, para no confiar en una redirección que el cliente puede abandonar. |
| Requisitos vinculados | RF-23 |
| Criterios de aceptación | 1. Dada una notificación de cobro pagado con firma válida y una antigüedad de 300 segundos o menos, cuando el sistema la recibe, entonces cambia el pedido "TB-000123" a "pagado".<br>2. Dada una notificación con firma inválida, cuando el sistema la recibe, entonces la rechaza y no cambia el estado del pedido (RNF-15).<br>3. Dada una notificación cuyo identificador ya se procesó, cuando el sistema la recibe de nuevo, entonces la ignora (RNF-09). |

##### HU-21: Descontar el stock del pedido pagado

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-21 |
| Redacción | Como sistema, quiero descontar el stock cuando el pedido pasa a pagado, para que la tienda no venda unidades que ya no tiene. |
| Requisitos vinculados | RF-24 |
| Criterios de aceptación | 1. Dado un pedido pagado con 2 unidades de un producto con stock 10, cuando el pedido pasa a pagado, entonces el producto queda con stock 8.<br>2. Dada una notificación repetida del mismo pago, cuando el sistema la recibe, entonces no descuenta el stock por segunda vez (RNF-09). |

##### HU-22: Recibir el correo de confirmación

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-22 |
| Redacción | Como comprador, quiero recibir un correo cuando mi pago se confirme, para tener el comprobante de mi pedido. |
| Requisitos vinculados | RF-25 |
| Criterios de aceptación | 1. Dado un pedido que pasa a pagado, cuando el sistema lo registra, entonces envía al correo del comprador un mensaje con número de pedido, productos, total y tipo de entrega.<br>2. Dada una notificación repetida del mismo pago, el sistema no envía un segundo correo (RNF-09). |

##### HU-23: Ver el estado del pago al volver a la tienda

| Campo | Detalle |
|---|---|
| Épica | E-03 Pagos con Nagi Payments |
| Número de historia | HU-23 |
| Redacción | Como comprador, quiero ver el estado de mi pago al volver de la pantalla de pago, para saber si mi compra quedó confirmada. |
| Requisitos vinculados | RF-26 |
| Criterios de aceptación | 1. Dado un cliente que vuelve a la tienda sin que la notificación haya llegado, cuando el sistema consulta el pedido, entonces muestra "Pago en proceso".<br>2. Dado un pedido que ya figura como pagado, cuando el cliente vuelve a la tienda, entonces ve "Pago confirmado".<br>3. La consulta al volver nunca cambia el estado del pedido a pagado. |

#### E-04 Cuenta de cliente y seguimiento

##### HU-24: Registrar una cuenta

| Campo | Detalle |
|---|---|
| Épica | E-04 Cuenta de cliente y seguimiento |
| Número de historia | HU-24 |
| Redacción | Como visitante, quiero crear una cuenta con mi correo y una contraseña, para tener mis pedidos y direcciones en un solo lugar. |
| Requisitos vinculados | RF-27 |
| Criterios de aceptación | 1. Dados un correo no registrado y una contraseña de 10 caracteres, cuando el visitante se registra, entonces el sistema crea la cuenta e inicia la sesión.<br>2. Dado un correo ya registrado, cuando el visitante intenta registrarse, entonces el sistema muestra un mensaje y no crea otra cuenta.<br>3. Dada la casilla "Deseo recibir novedades de Toolbox por correo", cuando aparece en el registro, entonces está sin marcar y su valor queda guardado en la cuenta.<br>4. El sistema guarda la contraseña con un hash con sal (RNF-13). |

##### HU-25: Iniciar sesión

| Campo | Detalle |
|---|---|
| Épica | E-04 Cuenta de cliente y seguimiento |
| Número de historia | HU-25 |
| Redacción | Como cliente registrado, quiero iniciar sesión con mi correo y mi contraseña, para ver mis pedidos y comprar con mis datos. |
| Requisitos vinculados | RF-28 |
| Criterios de aceptación | 1. Dados un correo y una contraseña registrados, cuando el cliente inicia sesión, entonces el sistema abre su sesión.<br>2. Dadas credenciales incorrectas, cuando el cliente inicia sesión, entonces el sistema muestra un mensaje de datos incorrectos. |

##### HU-26: Recuperar la contraseña

| Campo | Detalle |
|---|---|
| Épica | E-04 Cuenta de cliente y seguimiento |
| Número de historia | HU-26 |
| Redacción | Como cliente registrado, quiero recuperar mi contraseña desde mi correo, para volver a entrar si la olvido. |
| Requisitos vinculados | RF-29 |
| Criterios de aceptación | 1. Dado un correo registrado, cuando el cliente pide recuperar su contraseña, entonces el sistema le envía un enlace de un solo uso con vigencia de 1 hora.<br>2. Dado un enlace vencido o ya usado, cuando el cliente lo abre, entonces el sistema no le permite definir una contraseña nueva. |

##### HU-27: Guardar direcciones de entrega

| Campo | Detalle |
|---|---|
| Épica | E-04 Cuenta de cliente y seguimiento |
| Número de historia | HU-27 |
| Redacción | Como cliente registrado, quiero que mis direcciones de entrega queden guardadas, para no escribirlas en cada compra. |
| Requisitos vinculados | RF-30 |
| Criterios de aceptación | 1. Dada una dirección nueva ingresada en una compra con sesión iniciada, cuando el cliente confirma el pedido, entonces el sistema la guarda en su cuenta.<br>2. Dada una dirección guardada, cuando el cliente inicia su próxima compra, entonces puede elegirla. |

##### HU-28: Consultar mis pedidos

| Campo | Detalle |
|---|---|
| Épica | E-04 Cuenta de cliente y seguimiento |
| Número de historia | HU-28 |
| Redacción | Como cliente registrado, quiero ver mis pedidos con su estado, para hacer seguimiento de lo que compré. |
| Requisitos vinculados | RF-31 |
| Criterios de aceptación | 1. Dado un cliente con sesión iniciada, cuando abre sus pedidos, entonces ve una lista con número, fecha, total y estado de cada pedido.<br>2. El estado toma uno de estos valores: recibido, pagado, en preparación, enviado o entregado.<br>3. Dado un cambio de estado hecho desde el panel, cuando el cliente abre sus pedidos, entonces ve el estado nuevo. |

#### E-05 Atención al cliente e información

##### HU-29: Consultar por WhatsApp

| Campo | Detalle |
|---|---|
| Épica | E-05 Atención al cliente e información |
| Número de historia | HU-29 |
| Redacción | Como visitante, quiero abrir un chat de WhatsApp con Toolbox desde la tienda, para hacer consultas sobre un producto, su stock o una cantidad grande. |
| Requisitos vinculados | RF-32 |
| Criterios de aceptación | 1. Dado un visitante en la ficha de un producto, cuando pulsa el botón de WhatsApp, entonces se abre un chat con el número de Toolbox y un mensaje con el nombre y el SKU del producto.<br>2. El botón de WhatsApp también aparece en el sitio, fuera de las fichas. |

##### HU-30: Solicitar una cotización

| Campo | Detalle |
|---|---|
| Épica | E-05 Atención al cliente e información |
| Número de historia | HU-30 |
| Redacción | Como empresa, quiero enviar una solicitud de cotización con los productos y cantidades que necesito, para recibir una oferta por compras grandes. |
| Requisitos vinculados | RF-33 |
| Criterios de aceptación | 1. Dados un RUC de 11 dígitos, razón social, correo, teléfono y una lista de productos con cantidades, cuando la empresa envía la solicitud, entonces el sistema la registra y muestra un mensaje de confirmación.<br>2. Dado un RUC que no tiene 11 dígitos, cuando la empresa envía la solicitud, entonces el sistema muestra un error en el campo del RUC.<br>3. Dada una solicitud registrada, el sistema avisa por correo al equipo de Toolbox. |

##### HU-31: Consultar las páginas informativas

| Campo | Detalle |
|---|---|
| Épica | E-05 Atención al cliente e información |
| Número de historia | HU-31 |
| Redacción | Como visitante, quiero leer quiénes son, cómo comprar y cómo contactar a Toolbox, para confiar en la tienda y resolver mis dudas. |
| Requisitos vinculados | RF-34 |
| Criterios de aceptación | 1. Dadas las páginas Nosotros, Contacto, Cómo comprar y Preguntas frecuentes, cuando el visitante abre una, entonces ve su contenido.<br>2. El pie de página de todas las páginas muestra dirección, teléfonos, correo, horario de atención y redes sociales. |

##### HU-32: Consultar las políticas de la tienda

| Campo | Detalle |
|---|---|
| Épica | E-05 Atención al cliente e información |
| Número de historia | HU-32 |
| Redacción | Como visitante, quiero leer las políticas de despacho, cambios y devoluciones, términos, privacidad y cookies, para conocer mis derechos antes de comprar. |
| Requisitos vinculados | RF-35 |
| Criterios de aceptación | 1. Dada la página "Política de devoluciones", cuando el visitante la abre, entonces ve los plazos, los requisitos y los productos excluidos.<br>2. Las páginas de política de despacho, cambios y devoluciones, términos y condiciones, política de privacidad y política de cookies se muestran con su contenido. |

##### HU-33: Registrar un reclamo o una queja

| Campo | Detalle |
|---|---|
| Épica | E-05 Atención al cliente e información |
| Número de historia | HU-33 |
| Redacción | Como cliente, quiero registrar un reclamo o una queja en el libro de reclamaciones virtual, para dejar constancia de un problema con mi compra. |
| Requisitos vinculados | RF-36 |
| Criterios de aceptación | 1. Dados nombre, documento, correo, tipo "Reclamo" y el detalle, cuando el cliente envía el formulario, entonces el sistema asigna un número correlativo y la fecha, y guarda el registro.<br>2. Dado un reclamo registrado, el sistema envía una constancia con el número del reclamo al correo del cliente.<br>3. Dado un formulario con datos incompletos, cuando el cliente lo envía, entonces el sistema indica el campo con error y el motivo (RNF-22). |

##### HU-34: Decidir sobre las cookies

| Campo | Detalle |
|---|---|
| Épica | E-05 Atención al cliente e información |
| Número de historia | HU-34 |
| Redacción | Como visitante, quiero aceptar o rechazar las cookies no esenciales, para controlar el uso de mis datos de navegación. |
| Requisitos vinculados | RF-37 |
| Criterios de aceptación | 1. Dada la primera visita de un navegador, cuando el sistema comprueba que no hay una decisión guardada, entonces muestra el aviso de cookies con el enlace a la política y las opciones de aceptar o rechazar.<br>2. Dada una decisión guardada, cuando el visitante vuelve a la tienda, entonces el sistema no muestra el aviso. |

#### E-06 Administración de la tienda

##### HU-35: Acceder al panel de administración

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-35 |
| Redacción | Como equipo de Toolbox, quiero entrar al panel con usuario y contraseña, para que solo el personal autorizado administre la tienda. |
| Requisitos vinculados | RF-38 |
| Criterios de aceptación | 1. Dados el usuario y la contraseña de un administrador, cuando inicia sesión, entonces el sistema le da acceso al panel.<br>2. Dadas credenciales incorrectas, cuando alguien inicia sesión, entonces el sistema rechaza el acceso.<br>3. Dados 5 intentos fallidos consecutivos, el sistema bloquea al usuario durante 15 minutos (RNF-16). |

##### HU-36: Administrar categorías

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-36 |
| Redacción | Como equipo de Toolbox, quiero crear, editar, ordenar y ocultar categorías y subcategorías, para mantener el menú de la tienda al día. |
| Requisitos vinculados | RF-39 |
| Criterios de aceptación | 1. Dada la subcategoría nueva "Mantas abrasivas" dentro de "Abrasivos", cuando el equipo la guarda, entonces queda visible en el menú de la tienda.<br>2. Dada una categoría oculta, cuando el visitante abre el menú, entonces no la ve.<br>3. Dado un orden definido en el panel, cuando el visitante abre el menú, entonces las categorías aparecen en ese orden. |

##### HU-37: Administrar productos

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-37 |
| Redacción | Como equipo de Toolbox, quiero crear, editar y ocultar productos con todos sus datos, para publicar el catálogo sin pedir ayuda técnica. |
| Requisitos vinculados | RF-40 |
| Criterios de aceptación | 1. Dados los datos de un producto nuevo con los campos obligatorios completos, cuando el equipo lo guarda, entonces queda publicado en su categoría.<br>2. Dado un SKU que ya existe, cuando el equipo guarda un producto nuevo, entonces el sistema rechaza el registro.<br>3. Dado un producto oculto, cuando el visitante navega por la tienda, entonces no lo ve.<br>4. El equipo puede definir categoría, marca, SKU, nombre, descripción, especificaciones, imágenes, productos relacionados y marca de destacado. |

##### HU-38: Definir precios y promociones

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-38 |
| Redacción | Como equipo de Toolbox, quiero definir un precio regular y un precio especial con fechas, para lanzar promociones sin cambiar los precios a mano cada día. |
| Requisitos vinculados | RF-41 |
| Criterios de aceptación | 1. Dados el SKU "TB-0001", un precio especial de S/ 79.00, inicio el 1 de febrero y fin el 28 de febrero, cuando el equipo los guarda, entonces el producto muestra el precio de oferta durante febrero.<br>2. Dado un precio especial igual o mayor al precio regular, cuando el equipo lo guarda, entonces el sistema lo rechaza.<br>3. Cada cambio de precio queda en un registro con usuario, fecha, valor anterior y valor nuevo (RNF-17). |

##### HU-39: Actualizar el stock

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-39 |
| Redacción | Como equipo de Toolbox, quiero registrar y actualizar el stock de cada producto, para que la tienda muestre lo que hay disponible. |
| Requisitos vinculados | RF-42 |
| Criterios de aceptación | 1. Dados el SKU "TB-0001" y un stock de 25, cuando el equipo lo guarda, entonces la ficha del producto muestra el stock actualizado.<br>2. Cada cambio de stock queda en un registro con usuario, fecha, valor anterior y valor nuevo (RNF-17). |

##### HU-40: Cargar productos desde Excel

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-40 |
| Redacción | Como equipo de Toolbox, quiero importar productos, precios y stock desde un archivo de Excel, para cargar el catálogo completo sin ingresar producto por producto. |
| Requisitos vinculados | RF-43 |
| Criterios de aceptación | 1. Dado un archivo de Excel con 500 filas, cuando el equipo lo importa, entonces el sistema valida cada fila y crea o actualiza el producto según su SKU.<br>2. Dado el fin de una importación, el sistema muestra un reporte con las filas cargadas y las filas rechazadas con su motivo.<br>3. Dado un archivo con hasta 5 000 filas válidas, la importación termina en 10 minutos o menos (RNF-06). |

##### HU-41: Administrar banners y productos destacados

| Campo | Detalle |
|---|---|
| Épica | E-06 Administración de la tienda |
| Número de historia | HU-41 |
| Redacción | Como equipo de Toolbox, quiero administrar los banners del inicio y los productos destacados, para cambiar lo que muestra la portada sin ayuda técnica. |
| Requisitos vinculados | RF-46 |
| Criterios de aceptación | 1. Dados una imagen de banner, un enlace y fechas de publicación, cuando el equipo los guarda, entonces el banner se muestra en el inicio durante ese periodo.<br>2. Dado un producto marcado como destacado, cuando el visitante abre el inicio, entonces ve ese producto entre los destacados. |

#### E-07 Gestión de pedidos y solicitudes

##### HU-42: Gestionar el estado de los pedidos

| Campo | Detalle |
|---|---|
| Épica | E-07 Gestión de pedidos y solicitudes |
| Número de historia | HU-42 |
| Redacción | Como equipo de Toolbox, quiero consultar los pedidos y cambiar su estado, para que el cliente sepa en qué etapa está su compra. |
| Requisitos vinculados | RF-44 |
| Criterios de aceptación | 1. Dado un cliente con pedidos pagados, cuando el equipo abre el panel, entonces ve la lista de pedidos.<br>2. Dado el pedido pagado "TB-000123", cuando el equipo lo cambia a "en preparación", "enviado" o "entregado", entonces el sistema guarda el estado con su fecha.<br>3. Dado un cambio de estado, el cliente ve el estado nuevo en su cuenta. |

##### HU-43: Avisar que el recojo está listo

| Campo | Detalle |
|---|---|
| Épica | E-07 Gestión de pedidos y solicitudes |
| Número de historia | HU-43 |
| Redacción | Como equipo de Toolbox, quiero que el cliente reciba un aviso cuando su pedido esté listo para recoger, para que vaya al local con el pedido preparado. |
| Requisitos vinculados | RF-45 |
| Criterios de aceptación | 1. Dado un pedido con recojo en el local marcado como "listo para recojo", cuando el equipo guarda el estado, entonces el sistema envía al cliente un correo con la dirección y el horario del local.<br>2. Dado un pedido con envío a domicilio, el sistema no envía este aviso. |

##### HU-44: Consultar solicitudes, reclamos y suscriptores

| Campo | Detalle |
|---|---|
| Épica | E-07 Gestión de pedidos y solicitudes |
| Número de historia | HU-44 |
| Redacción | Como equipo de Toolbox, quiero consultar las solicitudes de cotización, los reclamos y los compradores que aceptaron novedades, para atenderlos y usar la lista en los envíos. |
| Requisitos vinculados | RF-47 |
| Criterios de aceptación | 1. Dado el filtro por tipo "Reclamos", cuando el equipo lo aplica, entonces ve una lista con fecha, datos del cliente y detalle de cada reclamo.<br>2. El equipo puede consultar también las solicitudes de cotización y los compradores que aceptaron recibir novedades por correo. |

#### E-08 Novedades por correo

##### HU-45: Enviar novedades por correo

| Campo | Detalle |
|---|---|
| Épica | E-08 Novedades por correo |
| Número de historia | HU-45 |
| Redacción | Como equipo de Toolbox, quiero redactar un mensaje de novedades y enviarlo a los compradores que lo aceptaron, para avisarles de ofertas y productos nuevos. |
| Requisitos vinculados | RF-48 |
| Criterios de aceptación | 1. Dados un asunto, un texto y la lista de compradores que marcaron la casilla, cuando el equipo envía el mensaje, entonces el sistema envía un correo a cada comprador de la lista.<br>2. Cada correo incluye un enlace de baja propio.<br>3. Dado un envío terminado, el sistema guarda un registro con la fecha y la cantidad de destinatarios.<br>4. Un comprador dado de baja no recibe el envío (RNF-27). |

##### HU-46: Darme de baja de las novedades

| Campo | Detalle |
|---|---|
| Épica | E-08 Novedades por correo |
| Número de historia | HU-46 |
| Redacción | Como comprador, quiero darme de baja desde el enlace de cualquier correo de novedades, para dejar de recibirlas sin iniciar sesión. |
| Requisitos vinculados | RF-49 |
| Criterios de aceptación | 1. Dado el enlace de baja de un correo de novedades, cuando el comprador lo abre, entonces el sistema desactiva sus novedades por correo sin pedirle iniciar sesión.<br>2. Dada la baja, el sistema muestra el mensaje "Ya no recibirás novedades de Toolbox".<br>3. Dado un comprador dado de baja, los envíos posteriores lo excluyen. |

### 3.3 Diagrama de casos de uso

El diagrama muestra qué hace cada actor con la tienda. La línea continua une un actor con un caso de uso. La flecha punteada con «include» indica que un caso de uso siempre usa a otro, y la de «extend» indica que lo amplía en un caso particular. El caso de uso con borde punteado depende de un requisito pendiente.

![Diagrama de casos de uso de la tienda en línea de Toolbox](assets/use-cases.svg)

#### Actores

| Actor | Tipo | Descripción |
|---|---|---|
| Visitante | Persona | Persona o empresa que navega la tienda. Puede comprar como invitado, registrarse, consultar por WhatsApp, pedir una cotización y registrar un reclamo. |
| Cliente registrado | Persona | Visitante con cuenta e inicio de sesión. Hereda todo lo que hace el visitante y además consulta sus pedidos y guarda direcciones. |
| Equipo Toolbox | Persona | Personal con acceso al panel. Administra el catálogo, atiende los pedidos y envía novedades. |
| Nagi Payments | Sistema externo | Plataforma de cobros. Recibe la solicitud de cobro, procesa el pago y notifica el resultado a la tienda. |
| Servicio de correo | Sistema externo | Servicio que envía los correos de la tienda: confirmación de pedido, aviso de recojo y novedades. |
| WhatsApp | Sistema externo | Canal donde el visitante conversa con Toolbox. |

El transportista aparece en el TO-BE, pero no interactúa con la tienda, así que no figura como actor.

#### Casos de uso

| Caso de uso | Actores | Historias de usuario |
|---|---|---|
| Navegar por categorías y marcas | Visitante | HU-01, HU-07, HU-09 |
| Buscar, filtrar y ordenar productos | Visitante | HU-02, HU-03 |
| Ver la ficha del producto | Visitante | HU-04, HU-05, HU-06 |
| Ver la página de inicio | Visitante | HU-08 |
| Gestionar el carro | Visitante | HU-10, HU-11 |
| Realizar la compra | Visitante | HU-12, HU-13, HU-14, HU-15, HU-16 |
| Pagar el pedido | Nagi Payments | HU-18, HU-23 |
| Solicitar el cobro | Nagi Payments | HU-17 |
| Reintentar el pago | Nagi Payments | HU-19 |
| Confirmar el pago | Nagi Payments | HU-20 |
| Descontar el stock | Ninguno directo, lo incluye Confirmar el pago | HU-21 |
| Enviar correo de confirmación | Servicio de correo | HU-22 |
| Registrar una cuenta | Visitante | HU-24 |
| Iniciar sesión | Cliente registrado | HU-25 |
| Recuperar la contraseña | Cliente registrado | HU-26 |
| Consultar mis pedidos | Cliente registrado | HU-28 |
| Guardar direcciones de entrega | Cliente registrado | HU-27 |
| Consultar por WhatsApp | Visitante, WhatsApp | HU-29 |
| Solicitar una cotización (pendiente) | Visitante | HU-30 |
| Consultar páginas informativas y políticas | Visitante | HU-31, HU-32 |
| Registrar un reclamo o queja | Visitante | HU-33 |
| Decidir sobre las cookies | Visitante | HU-34 |
| Darse de baja de las novedades | Visitante | HU-46 |
| Acceder al panel | Equipo Toolbox | HU-35 |
| Administrar categorías y productos | Equipo Toolbox | HU-36, HU-37 |
| Definir precios y promociones | Equipo Toolbox | HU-38 |
| Actualizar el stock | Equipo Toolbox | HU-39 |
| Importar productos desde Excel | Equipo Toolbox | HU-40 |
| Administrar banners y destacados | Equipo Toolbox | HU-41 |
| Gestionar pedidos | Equipo Toolbox | HU-42 |
| Avisar que el recojo está listo | Servicio de correo | HU-43 |
| Consultar solicitudes, reclamos y suscriptores | Equipo Toolbox | HU-44 |
| Enviar novedades por correo | Equipo Toolbox, Servicio de correo | HU-45 |

### 3.4 Product backlog

El backlog ordena las 46 historias por prioridad y por dependencia, de modo que cada historia aparece después de las que necesita. La prioridad usa tres niveles: alta (sin ella no hay tienda funcionando), media (mejora la compra o la operación) y baja (puede esperar). Las fases agrupan el trabajo en entregas que dejan la tienda en un estado usable. La columna Estado marca como "Pendiente de definición" las historias que dependen de un requisito sin confirmar.

#### Fase 1: base del catálogo

| Orden | Historia | Título | Épica | Prioridad | Dependencias | Requisitos | Estado |
|---|---|---|---|---|---|---|---|
| 1 | HU-35 | Acceder al panel de administración | E-06 | Alta | Ninguna | RF-38 | Por hacer |
| 2 | HU-36 | Administrar categorías | E-06 | Alta | HU-35 | RF-39 | Por hacer |
| 3 | HU-37 | Administrar productos | E-06 | Alta | HU-35, HU-36 | RF-40 | Por hacer |
| 4 | HU-38 | Definir precios y promociones | E-06 | Alta | HU-37 | RF-41 | Por hacer |
| 5 | HU-39 | Actualizar el stock | E-06 | Alta | HU-37 | RF-42 | Por hacer |
| 6 | HU-40 | Cargar productos desde Excel | E-06 | Alta | HU-36, HU-37 | RF-43 | Por hacer |
| 7 | HU-01 | Navegar por categorías | E-01 | Alta | HU-36 | RF-01, RF-02 | Por hacer |
| 8 | HU-02 | Buscar productos | E-01 | Alta | HU-37 | RF-03 | Por hacer |
| 9 | HU-04 | Ver la ficha del producto | E-01 | Alta | HU-37 | RF-06 | Por hacer |
| 10 | HU-06 | Conocer la disponibilidad | E-01 | Alta | HU-04, HU-39 | RF-09 | Por hacer |
| 11 | HU-03 | Filtrar y ordenar el listado | E-01 | Media | HU-37 | RF-04, RF-05 | Por hacer |
| 12 | HU-08 | Ver la página de inicio | E-01 | Media | HU-37 | RF-11 | Por hacer |
| 13 | HU-41 | Administrar banners y productos destacados | E-06 | Media | HU-37 | RF-46 | Por hacer |

#### Fase 2: compra y pago

| Orden | Historia | Título | Épica | Prioridad | Dependencias | Requisitos | Estado |
|---|---|---|---|---|---|---|---|
| 14 | HU-10 | Agregar un producto al carro | E-02 | Alta | HU-04, HU-39 | RF-12 | Por hacer |
| 15 | HU-11 | Modificar el carro | E-02 | Alta | HU-10 | RF-13 | Por hacer |
| 16 | HU-12 | Comprar sin crear una cuenta | E-02 | Alta | HU-11 | RF-14 | Por hacer |
| 17 | HU-13 | Ingresar los datos del comprador | E-02 | Alta | HU-12 | RF-15 | Por hacer |
| 18 | HU-14 | Elegir la entrega | E-02 | Alta | HU-13 | RF-16, RF-17 | Por hacer |
| 19 | HU-15 | Registrar el pedido | E-02 | Alta | HU-14 | RF-18 | Por hacer |
| 20 | HU-16 | Respetar el monto mínimo del pedido | E-02 | Alta | HU-11 | RF-19 | Pendiente de definición |
| 21 | HU-17 | Solicitar el cobro a Nagi Payments | E-03 | Alta | HU-15 | RF-20 | Por hacer |
| 22 | HU-18 | Pagar el pedido | E-03 | Alta | HU-17 | RF-21 | Por hacer |
| 23 | HU-20 | Confirmar el pago con la notificación automática | E-03 | Alta | HU-18 | RF-23 | Por hacer |
| 24 | HU-21 | Descontar el stock del pedido pagado | E-03 | Alta | HU-20 | RF-24 | Por hacer |
| 25 | HU-22 | Recibir el correo de confirmación | E-03 | Alta | HU-20 | RF-25 | Por hacer |
| 26 | HU-23 | Ver el estado del pago al volver a la tienda | E-03 | Alta | HU-18, HU-20 | RF-26 | Por hacer |
| 27 | HU-19 | Reintentar el pago | E-03 | Alta | HU-18 | RF-22 | Por hacer |
| 28 | HU-42 | Gestionar el estado de los pedidos | E-07 | Alta | HU-20 | RF-44 | Por hacer |
| 29 | HU-43 | Avisar que el recojo está listo | E-07 | Media | HU-42 | RF-45 | Por hacer |

#### Fase 3: cuenta y atención

| Orden | Historia | Título | Épica | Prioridad | Dependencias | Requisitos | Estado |
|---|---|---|---|---|---|---|---|
| 30 | HU-33 | Registrar un reclamo o una queja | E-05 | Alta | Ninguna | RF-36 | Por hacer |
| 31 | HU-32 | Consultar las políticas de la tienda | E-05 | Alta | Ninguna | RF-35 | Por hacer |
| 32 | HU-31 | Consultar las páginas informativas | E-05 | Alta | Ninguna | RF-34 | Por hacer |
| 33 | HU-29 | Consultar por WhatsApp | E-05 | Alta | HU-04 | RF-32 | Por hacer |
| 34 | HU-34 | Decidir sobre las cookies | E-05 | Media | Ninguna | RF-37 | Por hacer |
| 35 | HU-24 | Registrar una cuenta | E-04 | Media | Ninguna | RF-27 | Por hacer |
| 36 | HU-25 | Iniciar sesión | E-04 | Media | HU-24 | RF-28 | Por hacer |
| 37 | HU-26 | Recuperar la contraseña | E-04 | Media | HU-25 | RF-29 | Por hacer |
| 38 | HU-28 | Consultar mis pedidos | E-04 | Media | HU-25, HU-42 | RF-31 | Por hacer |
| 39 | HU-27 | Guardar direcciones de entrega | E-04 | Baja | HU-25 | RF-30 | Por hacer |
| 40 | HU-30 | Solicitar una cotización | E-05 | Baja | HU-37 | RF-33 | Pendiente de definición |

#### Fase 4: crecimiento

| Orden | Historia | Título | Épica | Prioridad | Dependencias | Requisitos | Estado |
|---|---|---|---|---|---|---|---|
| 41 | HU-05 | Ver promociones | E-01 | Media | HU-38 | RF-08 | Por hacer |
| 42 | HU-09 | Encontrar la tienda en buscadores | E-01 | Media | HU-36, HU-37 | RF-10 | Por hacer |
| 43 | HU-07 | Ver los productos de una marca | E-01 | Baja | HU-37 | RF-07 | Por hacer |
| 44 | HU-44 | Consultar solicitudes, reclamos y suscriptores | E-07 | Media | HU-33, HU-30 | RF-47 | Por hacer |
| 45 | HU-45 | Enviar novedades por correo | E-08 | Media | HU-24 | RF-48 | Por hacer |
| 46 | HU-46 | Darme de baja de las novedades | E-08 | Media | HU-45 | RF-49 | Por hacer |

#### Resumen

| Prioridad | Historias |
|---|---|
| Alta | 29 |
| Media | 14 |
| Baja | 3 |
| Total | 46 |

## 4. SRS y DFD

### 4.1 Especificación de requisitos de software (SRS)

Esta especificación sigue la estructura de la norma ISO/IEC/IEEE 29148:2018. No repite los requisitos de la sección 2: los resume y remite a ellos, para que cada requisito tenga una sola definición.

#### 4.1.1 Introducción

**Propósito.** Este documento describe qué debe hacer la tienda en línea de Toolbox y con qué restricciones. Lo usan el equipo de Nagi Payments que construye la tienda, el equipo de Toolbox que la acepta y quienes la prueban.

**Alcance.** El producto es la tienda en línea de Toolbox, que incluye el sitio público de compra y el panel de administración. Cubre desde la consulta del catálogo hasta la confirmación del pago y el seguimiento del pedido. Quedan fuera:

* La emisión de comprobantes electrónicos.
* La atención de consultas por WhatsApp, que ocurre en ese canal.
* La entrega física del pedido.
* El envío a provincias.
* Los medios de pago que Nagi Payments no habilite a Toolbox.

**Definiciones, siglas y abreviaturas.**

| Término | Significado |
|---|---|
| Nagi Payments | Plataforma de cobros, antes llamada Cobrana. Toolbox opera en ella como tenant. |
| Tenant | Comercio registrado en Nagi Payments con su propia clave de acceso a la API. |
| Cobro | Registro en Nagi Payments de un monto que el cliente debe pagar. Cada pedido genera uno. |
| Sesión de pago | Intento de pago sobre un cobro. Un cobro puede tener varias sesiones. |
| Pasarela | Proveedor que procesa el pago con tarjeta o QR. Toolbox usa Izipay o Monnet. |
| Notificación automática | Aviso firmado que Nagi Payments envía a la tienda cuando un cobro se paga. En la API se llama evento `charge.paid`. |
| Idempotencia | Propiedad por la cual repetir una solicitud con la misma clave no crea un segundo cobro. |
| SKU | Código único de un producto. |
| IGV | Impuesto general a las ventas. Los precios de la tienda lo incluyen. |
| RUC, DNI, CE, PAS | Documentos de identidad que acepta la tienda para el comprador. |
| Panel | Aplicación de administración que usa el equipo de Toolbox. |
| RF, RNF, HU | Requisito funcional, requisito no funcional e historia de usuario de este documento. |

**Referencias.**

* `DECISIONS.md`: decisiones de negocio DEC-01 a DEC-29.
* Secciones 1 a 3 de este documento: TO-BE, SIPOC, requisitos, historias, casos de uso y backlog.
* API pública de Nagi Payments (v1): creación de cobros, sesiones de pago y notificaciones.
* Ley N.° 29733, de Protección de Datos Personales.
* Ley N.° 29571, Código de Protección y Defensa del Consumidor, para el libro de reclamaciones.
* ISO/IEC 25010:2023, modelo de calidad del producto.

**Visión general del documento.** La sección 4.1.2 describe el producto y su contexto. La sección 4.1.3 reúne las interfaces, los requisitos, las reglas de negocio y los datos. La sección 4.1.4 relaciona épicas, requisitos e historias. La sección 4.2 presenta los diagramas de flujo de datos.

#### 4.1.2 Descripción general

**Perspectiva del producto.** La tienda es un sistema nuevo e independiente. Se conecta con tres sistemas externos:

* **Nagi Payments.** Crea los cobros, abre la pantalla de pago y notifica los pagos.
* **Servicio de correo.** Envía los correos de la tienda. Es un servicio externo con una cuenta de remitente de Toolbox.
* **WhatsApp.** La tienda solo arma el enlace del chat. No intercambia datos con él.

**Funciones del producto.**

| Módulo | Función | Requisitos |
|---|---|---|
| Catálogo y navegación | Mostrar categorías, buscar, filtrar, ordenar, ver fichas, marcas, promociones, disponibilidad y la página de inicio. | RF-01 a RF-11 |
| Carrito y pedido | Armar el carro, comprar como invitado, capturar datos y entrega, y registrar el pedido. | RF-12 a RF-19 |
| Pagos con Nagi Payments | Pedir el cobro, abrir la pantalla de pago, reintentar, confirmar el pago, descontar el stock y avisar al comprador. | RF-20 a RF-26 |
| Cuenta y seguimiento | Registrar cuenta, iniciar sesión, recuperar contraseña, guardar direcciones y consultar pedidos. | RF-27 a RF-31 |
| Atención e información | Enlazar WhatsApp, registrar cotizaciones y reclamos, mostrar páginas informativas y legales, y pedir el consentimiento de cookies. | RF-32 a RF-37 |
| Administración | Acceder al panel, administrar categorías, productos, precios, stock, banners, importar desde Excel y gestionar pedidos y solicitudes. | RF-38 a RF-47 |
| Novedades por correo | Enviar novedades a quienes las aceptaron y permitir la baja. | RF-48 y RF-49 |

**Características de los usuarios.**

| Usuario | Descripción | Acceso |
|---|---|---|
| Visitante | Persona o empresa que navega la tienda, compra como invitado, consulta por WhatsApp o registra un reclamo. | Sitio público, sin cuenta. |
| Cliente registrado | Visitante con cuenta. Ve sus pedidos y guarda direcciones. | Sitio público, con sesión. |
| Equipo Toolbox | Personal que administra el catálogo, atiende los pedidos y envía novedades. | Panel, con usuario y contraseña. |

**Restricciones.**

* **Moneda y precios.** Todo se cobra en soles. Los precios incluyen el IGV.
* **Pasarela.** Los pagos pasan por Nagi Payments con Izipay o Monnet. La tienda no recibe ni guarda datos de tarjeta.
* **Comisión.** Toolbox absorbe la comisión, así que el cliente paga el total del carro.
* **Monto mínimo.** Nagi Payments rechaza cobros menores a S/ 10.
* **Entrega.** Solo envío a domicilio en Lima y recojo en el local.
* **Marca.** Toolbox aún no tiene logo ni manual de marca, así que el diseño es neutro y configurable.
* **Normas.** La tienda cumple la Ley N.° 29733 y mantiene un libro de reclamaciones virtual.
* **Catálogo inicial.** Parte de la estructura de categorías de dos niveles definida en `DECISIONS.md`.

**Supuestos y dependencias.**

* Nagi Payments registra a Toolbox como tenant, le entrega una clave de acceso y le habilita Izipay o Monnet. Esa configuración es independiente de la tienda.
* El servicio de correo envía los mensajes con el remitente de Toolbox.
* Toolbox entrega el catálogo, los precios y el stock en un archivo de Excel.
* Toolbox define su número de WhatsApp, su dirección y horario, y los plazos de entrega que muestra la tienda.
* Las consultas de productos y de compras grandes se atienden por WhatsApp.

#### 4.1.3 Requisitos específicos

##### Interfaces externas

**Interfaz de usuario.** El sitio es responsivo entre 360 px y 1920 px (RNF-19), cumple WCAG 2.1 nivel AA en las páginas de compra (RNF-20) y funciona en las dos últimas versiones de Chrome, Edge, Firefox y Safari, incluido Safari en iOS (RNF-23). Colores, tipografías y logotipo se cambian en un único archivo de valores (RNF-24).

**Interfaz con Nagi Payments.** La tienda llama a la API desde el servidor con la clave de Toolbox (RNF-14) y recibe un aviso.

| Operación | Uso en la tienda | Requisito |
|---|---|---|
| `POST /charges` con la cabecera `Idempotency-Key` | Crear el cobro del pedido con `amount`, `currency`, `concept`, `method` "gateway", `option` "izipay" o "monnet", `feeMode` "merchant", `customer` y `externalRef`. | RF-20 |
| `POST /charges/{id}/checkout_sessions` | Crear la sesión de pago con tarjeta o QR, y una nueva en cada reintento. | RF-21, RF-22 |
| `GET /charges/{id}` | Consultar el estado del cobro cuando el cliente vuelve a la tienda. | RF-26 |
| Notificación `charge.paid` | Recibir el pago. Lleva la firma `X-Cobrana-Signature` con tolerancia de 300 segundos y un identificador `evt_` que evita procesarla dos veces. | RF-23, RNF-09, RNF-15 |

**Interfaz con el servicio de correo.** La tienda envía la confirmación de pedido, el aviso de recojo, la recuperación de contraseña, la constancia de reclamo y las novedades (RF-25, RF-29, RF-36, RF-45, RF-48).

**Interfaz con WhatsApp.** El botón abre un chat con el número de Toolbox y un mensaje con el nombre y el SKU del producto (RF-32).

**Comunicaciones.** Todo el tráfico usa HTTPS con TLS 1.2 o superior (RNF-11).

##### Requisitos funcionales

Los 49 requisitos funcionales están en la sección 2.1, agrupados en siete módulos. Los de estado pendiente son RF-19 (monto mínimo del pedido) y RF-33 (solicitudes de cotización).

##### Requisitos no funcionales

Los 27 requisitos no funcionales están en la sección 2.2. La tabla los agrupa por característica de calidad.

| Característica (ISO/IEC 25010) | Requisitos |
|---|---|
| Adecuación funcional | RNF-01, RNF-02, RNF-27 |
| Eficiencia de desempeño | RNF-03, RNF-04, RNF-05, RNF-06 |
| Fiabilidad | RNF-07, RNF-08, RNF-09, RNF-10 |
| Seguridad | RNF-11 a RNF-18 |
| Capacidad de interacción | RNF-19 a RNF-22 |
| Compatibilidad | RNF-23 |
| Mantenibilidad | RNF-24, RNF-25 |
| Flexibilidad | RNF-26 |

##### Reglas de negocio

| Regla | Descripción | Origen |
|---|---|---|
| RN-01 | Todos los precios se muestran en soles con IGV incluido. | DEC-09 |
| RN-02 | El precio regular tachado aparece solo mientras la promoción está vigente. | DEC-10, RF-08 |
| RN-03 | Un producto se vende solo si tiene stock. El stock se descuenta cuando el pedido pasa a pagado. | DEC-11, RF-24 |
| RN-04 | Cada pedido genera un solo cobro. Los reintentos de pago usan nuevas sesiones sobre el mismo cobro. | DEC-14, RF-22 |
| RN-05 | Toolbox absorbe la comisión. El monto del cobro es igual al total del pedido. | DEC-14, RNF-01 |
| RN-06 | El pedido pasa a pagado solo con la notificación firmada de Nagi Payments. La vuelta del cliente a la tienda no lo marca como pagado. | DEC-14, RF-23, RF-26 |
| RN-07 | El monto mínimo de un pedido es S/ 10. Esta regla está pendiente de confirmar. | DEC-14, RF-19 |
| RN-08 | El cliente puede comprar sin cuenta. El pedido de un invitado queda sin cuenta asociada. | DEC-12, RF-14 |
| RN-09 | La entrega es a domicilio dentro de Lima o por recojo en el local. | DEC-15, RF-16 |
| RN-10 | Los datos del comprador siguen las reglas de la API de Nagi Payments. Un DNI tiene 8 dígitos y un RUC, 11. Un comprador con RUC indica su razón social. | DEC-12, RF-15 |
| RN-11 | La casilla de novedades por correo aparece sin marcar. La baja se hace desde cualquier correo, sin sesión. | DEC-22, RF-27, RF-49 |
| RN-12 | La tienda no guarda datos de tarjeta. | DEC-14, RNF-12 |
| RN-13 | Cada reclamo recibe un número correlativo y una constancia por correo. | DEC-21, RF-36 |

##### Requisitos de datos

| Entidad | Atributos principales | Almacén |
|---|---|---|
| Categoría | Nombre, categoría padre, orden, visibilidad, dirección web, título, descripción y texto. | D1 |
| Marca | Nombre. | D1 |
| Producto | SKU único, nombre, descripción, especificaciones, imágenes, categoría, marca, precio regular, precio especial con fechas, stock, destacado, visibilidad y productos relacionados. | D1 |
| Banner | Imagen, enlace y fechas de publicación. | D1 |
| Página | Título y contenido de las páginas informativas y legales. | D1 |
| Cliente | Correo, contraseña con hash y decisión sobre las novedades. | D3 |
| Dirección | Cliente y dirección de entrega. | D3 |
| Suscripción | Correo, estado y fecha de baja. | D3 |
| Pedido | Número, fecha, estado, tipo de entrega, dirección, datos del comprador, total e identificador del cobro. | D2 |
| Detalle de pedido | Producto, cantidad y precio unitario. | D2 |
| Reclamo | Número correlativo, fecha, datos del cliente, tipo y detalle. | D4 |
| Solicitud de cotización | RUC, razón social, contacto, productos y cantidades. Depende de RF-33. | D4 |
| Evento de pago | Identificador de la notificación y fecha de procesamiento. | D5 |
| Registro de cambios | Usuario, fecha, dato modificado, valor anterior y valor nuevo. | D6 |

#### 4.1.4 Trazabilidad

La tabla relaciona cada épica con sus requisitos y sus historias. Los casos de uso de cada historia están en la sección 3.3.

| Épica | Requisitos | Historias |
|---|---|---|
| E-01 Catálogo y navegación | RF-01 a RF-11 | HU-01 a HU-09 |
| E-02 Carrito y pedido | RF-12 a RF-19 | HU-10 a HU-16 |
| E-03 Pagos con Nagi Payments | RF-20 a RF-26 | HU-17 a HU-23 |
| E-04 Cuenta de cliente y seguimiento | RF-27 a RF-31 | HU-24 a HU-28 |
| E-05 Atención al cliente e información | RF-32 a RF-37 | HU-29 a HU-34 |
| E-06 Administración de la tienda | RF-38 a RF-43 y RF-46 | HU-35 a HU-41 |
| E-07 Gestión de pedidos y solicitudes | RF-44, RF-45 y RF-47 | HU-42 a HU-44 |
| E-08 Novedades por correo | RF-48 y RF-49 | HU-45 y HU-46 |

#### 4.1.5 Requisitos pendientes

| Requisito | Tema | Efecto en el producto |
|---|---|---|
| RF-19 | Monto mínimo del pedido | La tienda no valida el mínimo de S/ 10 hasta conocer el producto más barato del catálogo. |
| RF-33 | Solicitudes de cotización | El formulario de cotización no se construye hasta confirmar que Toolbox lo usa. Las consultas siguen por WhatsApp. |

### 4.2 Diagramas de flujo de datos (DFD)

Los diagramas muestran cómo se mueven los datos entre las personas, los sistemas externos y los procesos de la tienda. Se presentan en tres niveles: el contexto, los procesos principales y el detalle del pago.

#### 4.2.1 Notación

| Símbolo | Significado |
|---|---|
| Elipse | Proceso que transforma datos. Su número indica el nivel. |
| Rectángulo | Entidad externa que envía o recibe datos. |
| Cilindro | Almacén de datos. |
| Flecha roja | Flujo de datos, con el nombre de lo que viaja. |
| Nota amarilla | Condición que aplica a un proceso. |

#### 4.2.2 Nivel 0: diagrama de contexto

El sistema aparece como un solo proceso y se relaciona con cuatro entidades externas.

![DFD nivel 0: contexto de la tienda en línea de Toolbox](assets/dfd-nivel-0.svg)

| Entidad | Envía a la tienda | Recibe de la tienda |
|---|---|---|
| Cliente | Búsquedas, carro, datos del comprador, reclamos y datos de cuenta. | Catálogo, resumen del pedido, estado del pago y constancias. |
| Equipo Toolbox | Catálogo, precios, stock, estados de pedidos y novedades. | Reportes de importación, pedidos, reclamos y cotizaciones. |
| Nagi Payments | Notificación de pago. | Solicitud de cobro y de sesión de pago. |
| Servicio de correo | Ninguno. | Correos de confirmación, recojo, constancias y novedades. |

#### 4.2.3 Nivel 1: procesos principales

El nivel 1 divide la tienda en ocho procesos y cinco almacenes. El almacén D5 aparece en el nivel 2.

![DFD nivel 1: procesos principales de la tienda en línea de Toolbox](assets/dfd-nivel-1.svg)

**Procesos.**

| Proceso | Descripción | Requisitos |
|---|---|---|
| 1.0 Administrar catálogo | Crea y edita categorías, productos, precios, stock y banners, y recibe las cargas de Excel. Registra cada cambio. | RF-39 a RF-43, RF-46 |
| 2.0 Mostrar catálogo y páginas | Responde búsquedas y muestra categorías, fichas, marcas, inicio, páginas informativas y legales, y el aviso de cookies. | RF-01 a RF-11, RF-32, RF-34, RF-35, RF-37 |
| 3.0 Armar carro y registrar pedido | Gestiona el carro, captura los datos del comprador y la entrega, y registra el pedido. | RF-12 a RF-19 |
| 4.0 Procesar pago | Pide el cobro, abre la pantalla de pago, confirma el pago, descuenta el stock y avisa al comprador. Se detalla en el nivel 2. | RF-20 a RF-26 |
| 5.0 Gestionar cuenta y suscripciones | Registra cuentas, inicia sesión, recupera contraseñas, guarda direcciones, muestra los pedidos del cliente y registra las bajas de novedades. | RF-27 a RF-31, RF-49 |
| 6.0 Registrar reclamos y solicitudes | Registra los reclamos y las solicitudes de cotización, y envía la constancia. | RF-33, RF-36 |
| 7.0 Gestionar pedidos y solicitudes | Muestra los pedidos al equipo, cambia su estado, avisa el recojo y consulta reclamos y cotizaciones. | RF-44, RF-45, RF-47 |
| 8.0 Enviar novedades por correo | Arma y envía las novedades a los compradores suscritos. | RF-48 |

El acceso al panel (RF-38) protege los procesos 1.0, 7.0 y 8.0.

**Almacenes.**

| Almacén | Contenido |
|---|---|
| D1 Catálogo y contenido | Categorías, marcas, productos, precios, promociones, stock, banners y páginas. |
| D2 Pedidos | Pedidos, detalle, entrega, identificador del cobro y estado. |
| D3 Clientes y novedades | Cuentas, direcciones y suscripciones. |
| D4 Reclamos y solicitudes | Reclamos y solicitudes de cotización. |
| D6 Registro de cambios | Cambios de precio, stock y estado de pedido, con usuario y fecha. |

#### 4.2.4 Nivel 2: proceso 4.0 Procesar pago

El pago es el proceso más delicado porque mueve dinero y depende de un sistema externo. El diagrama muestra sus seis subprocesos. La nota indica la regla central: solo la notificación firmada de Nagi Payments marca el pedido como pagado.

![DFD nivel 2: proceso 4.0 Procesar pago](assets/dfd-nivel-2.svg)

| Subproceso | Descripción | Requisito |
|---|---|---|
| 4.1 Solicitar cobro | Lee el pedido, pide el cobro a Nagi Payments y guarda su identificador en el pedido. | RF-20 |
| 4.2 Crear sesión de pago | Pide a Nagi Payments una sesión con el medio que elige el cliente, y otra en cada reintento. Entrega al cliente la pantalla de pago. | RF-21, RF-22 |
| 4.3 Confirmar pago | Recibe la notificación, verifica su firma, descarta las ya procesadas con D5 y marca el pedido como pagado. | RF-23 |
| 4.4 Descontar stock | Resta del stock las unidades del pedido pagado. | RF-24 |
| 4.5 Notificar al comprador | Envía el correo de confirmación con el detalle del pedido. | RF-25 |
| 4.6 Mostrar estado del pago | Muestra "Pago en proceso" o "Pago confirmado" al volver el cliente, sin cambiar el estado del pedido. | RF-26 |

El almacén D5 guarda el identificador de cada notificación procesada, para que una notificación repetida no descuente el stock ni envíe el correo dos veces (RNF-09).
