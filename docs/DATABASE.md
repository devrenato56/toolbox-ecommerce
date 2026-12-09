# Diseño de base de datos: tienda en línea de Toolbox

---

## 1. Arquitectura del sistema

### 1.1 Diagrama de la arquitectura

![Arquitectura del sistema de la tienda en línea de Toolbox](assets/arquitectura.svg)

### 1.2 Módulo de seguridad

**Función.** Controla quién entra al sistema y qué puede hacer. Aplica a los módulos on-line y batch.

| Elemento | Descripción |
|---|---|
| Entrada | Credenciales del usuario, rol asignado y firma de las notificaciones de Nagi Payments. |
| Salida | Sesión autorizada o rechazo del acceso. Registro de cada intento fallido. |
| Parámetros | Tiempo de vida de la sesión, intentos permitidos antes del bloqueo y clave de firma del webhook. |
| Roles | Cliente, personal de tienda y administrador. Cada rol accede solo a las opciones de su nivel. |

### 1.3 Módulo on-line

El módulo on-line procesa transacciones y consultas en el momento en que el usuario las solicita.

#### 1.3.1 Nivel gerencial

Atiende al administrador. Mantiene los datos que gobiernan el comportamiento de la tienda y entrega información para decidir.

##### Mantenimiento de parámetros

Función: alta, modificación y baja lógica de los datos maestros de la tienda. Cada cambio se registra en D6.

| Submódulo | Función | Entrada | Salida | Datos |
|---|---|---|---|---|
| Parámetros de entrega | Define distritos de Lima con reparto, costo de envío, plazo de entrega y datos del local de recojo. | Distrito, costo, plazo, dirección del local | Parámetro vigente | D1 |
| Parámetros de pago | Define el monto mínimo de cobro, la pasarela habilitada y el tiempo de espera del pago. | Monto mínimo, pasarela, minutos de espera | Parámetro vigente | D1, D5 |
| Parámetros de seguridad y sesión | Define el tiempo de sesión y los intentos permitidos. | Minutos, número de intentos | Parámetro vigente | D3 |
| Parámetros de contacto y marca | Define teléfono, WhatsApp, correo, redes sociales y textos de pie de página. | Datos de contacto | Parámetro vigente | D1 |
| Catálogo de categorías | Mantiene el árbol de categorías y subcategorías. | Nombre, categoría padre, orden | Categoría activa o inactiva | D1 |
| Catálogo de marcas | Mantiene las marcas de los productos. | Nombre, logo | Marca activa o inactiva | D1 |
| Catálogo de productos y precios | Mantiene ficha, imágenes, atributos, precio con IGV incluido y estado de cada producto. | Datos del producto | Producto publicado, oculto o agotado | D1 |
| Catálogo de banners y destacados | Mantiene banners, productos destacados y su vigencia. | Imagen, enlace, fecha de inicio y fin | Banner vigente o vencido | D1 |
| Catálogo de páginas informativas y legales | Mantiene el texto de las páginas informativas, términos y políticas. | Título, contenido | Página publicada | D1 |

##### Consultas

Función: consultas de solo lectura para el administrador. Cada una admite filtros y paginación.

| Submódulo | Función | Entrada | Salida | Datos |
|---|---|---|---|---|
| Consulta de pedidos | Busca pedidos por número, cliente, estado, fecha o modalidad de entrega. | Filtros | Lista y detalle del pedido | D2, D3, D5 |
| Consulta de stock y disponibilidad | Muestra stock por producto y los productos agotados o bajo el mínimo. | Categoría, marca, umbral | Lista de stock | D1 |
| Consulta de reclamos y solicitudes de cotización | Lista reclamos y solicitudes con su estado de atención. | Estado, rango de fechas | Lista y detalle | D4 |
| Consulta de suscriptores y envíos de novedades | Lista suscriptores activos y el historial de envíos. | Estado, rango de fechas | Lista | D3 |
| Consulta de ventas y productos más vendidos | Resume ventas por periodo, categoría y producto. | Periodo, categoría | Cuadro resumen | D2, D1 |
| Consulta de la bitácora de cambios | Muestra quién cambió qué y cuándo. | Usuario, tabla, rango de fechas | Lista de cambios | D6 |

#### 1.3.2 Nivel operativo

Atiende al cliente y al personal de tienda. Captura las transacciones del negocio y entrega las pantallas y reportes de uso diario.

##### Data-Entry

Función: captura de datos con validación en línea.

| Submódulo | Función | Entrada | Salida | Datos |
|---|---|---|---|---|
| Registro de carro y pedido | Agrega productos al carro, valida stock, calcula el total con IGV incluido y el costo de envío, y crea el pedido. | Producto, cantidad, modalidad de entrega, datos del cliente | Pedido en estado pendiente de pago | D2, D1, D3 |
| Registro de cuenta y direcciones | Crea la cuenta del cliente y administra sus direcciones. | Datos personales, dirección | Cuenta activa | D3 |
| Registro de reclamo o queja | Registra el reclamo del libro de reclamaciones. | Datos del cliente, detalle del reclamo | Hoja de reclamación y número | D4 |
| Registro de solicitud de cotización | Registra la consulta del cliente. Queda pendiente de validación con el negocio (RF-33). | Datos del cliente, productos, mensaje | Solicitud registrada | D4 |
| Registro y baja de novedades | Alta de suscriptor con consentimiento y baja con un clic. | Correo, consentimiento | Suscriptor activo o dado de baja | D3 |
| Actualización de estado de pedido | Cambia el estado del pedido (pagado, en preparación, listo, entregado, anulado). Recibe el webhook `charge.paid` y valida su firma. | Pedido, nuevo estado o notificación de pago | Pedido actualizado y evento de pago | D2, D5, D6 |
| Registro de stock | Registra ingresos, ajustes y salidas de mercadería. | Producto, cantidad, motivo | Stock actualizado | D1, D6 |

##### Reportes

Función: pantallas de lectura y comprobantes para cliente y personal de tienda.

| Submódulo | Función | Entrada | Salida | Datos |
|---|---|---|---|---|
| Listado de productos | Muestra productos por categoría o marca, con filtros y orden. | Categoría, marca, filtros | Lista paginada | D1 |
| Ficha de producto | Muestra detalle, imágenes, precio y disponibilidad. | Producto | Ficha | D1 |
| Página de inicio | Muestra banners, destacados y novedades. | Fecha actual | Pantalla de inicio | D1 |
| Resumen del carro y del pedido | Muestra productos, envío y total antes de pagar. | Carro | Resumen | D2 |
| Estado del pago y constancias | Muestra el resultado del cobro y envía la constancia al cliente. | Pedido | Estado y correo de confirmación | D2, D5 |
| Mis pedidos | Muestra el historial y estado de los pedidos del cliente. | Cliente | Lista de pedidos | D2, D3 |
| Pedidos por preparar y entregar | Lista los pedidos pagados para armado, despacho o recojo. | Estado, fecha | Lista de trabajo | D2 |
| Páginas informativas y legales | Muestra términos, políticas y libro de reclamaciones. | Página | Texto publicado | D1 |

### 1.4 Módulo batch

El módulo batch agrupa procesos programados que no dependen de una acción del usuario. Se ejecutan en horarios definidos y dejan un registro de inicio, fin y resultado.

#### 1.4.1 Nivel aplicativo

Procesos propios del negocio.

##### Actualización de BD

Función: actualiza la base de datos en bloque a partir de archivos, fechas o servicios externos.

| Proceso | Función | Entrada | Salida | Datos |
|---|---|---|---|---|
| Carga masiva desde Excel | Importa o actualiza productos, categorías, precios y stock desde un archivo. Rechaza las filas con error y las lista. | Archivo Excel | Catálogo actualizado e informe de filas rechazadas | D1, D6 |
| Vigencia de promociones y banners | Activa y desactiva banners y precios promocionales según su fecha. | Fecha del sistema | Vigencia actualizada | D1 |
| Conciliación de cobros pendientes | Consulta `GET /charges/{id}` de los pedidos pendientes de pago. Confirma, anula o libera el stock según el resultado. Corre cada 15 minutos. | Pedidos pendientes | Pedido pagado o anulado | D2, D5, D1 |
| Envío masivo de novedades | Envía por correo las novedades a los suscriptores activos. | Campaña programada | Registro de envíos | D3 |
| Detección de excepciones de pedidos | Marca los pedidos pagados sin avance dentro del plazo de entrega. | Pedidos y plazos | Lista de excepciones | D2 |

##### Estadísticas

Función: precalcula indicadores para que las consultas gerenciales respondan rápido.

| Proceso | Función | Entrada | Salida | Datos |
|---|---|---|---|---|
| Estadística de popularidad de productos | Cuenta vistas y ventas por producto para los listados de más vendidos. | Pedidos y visitas | Ranking de productos | D1, D2 |
| Estadística de ventas | Totaliza ventas por día, mes, categoría y modalidad de entrega. | Pedidos pagados | Tabla resumen | D2 |
| Estadística de stock y quiebres | Calcula rotación y detecta productos con quiebre de stock. | Movimientos de stock | Tabla resumen | D1 |
| Estadística de pagos y reintentos | Mide pagos exitosos, rechazados y reintentados por pasarela. | Eventos de pago | Tabla resumen | D5 |
| Generación / precálculo de KPI's | Consolida los indicadores del panel del administrador. | Tablas resumen | KPI's del periodo | D2, D5 |

#### 1.4.2 Nivel técnico

Procesos que conservan la base de datos y garantizan su recuperación. Los ejecuta el responsable técnico, sin participación de los usuarios del negocio.

##### Mantenimiento de la BD

| Proceso | Función | Entrada | Salida |
|---|---|---|---|
| Reorganización | Reubica registros y libera espacio de las tablas con muchas bajas lógicas. | Tablas con fragmentación | Tablas reorganizadas |
| Optimización / desfragmentación | Reduce la fragmentación del almacenamiento y actualiza las estadísticas del motor. | Base de datos | Base optimizada |
| Mantenimiento de índices | Reconstruye los índices que perdieron eficiencia. | Índices | Índices reconstruidos |

##### Contingencia

| Proceso | Función | Entrada | Salida |
|---|---|---|---|
| Backup | Copia la base de datos completa cada día y las transacciones de forma continua. | Base de datos | Copia de respaldo |
| Restore | Restaura la base desde un respaldo hasta un punto en el tiempo. | Copia de respaldo | Base restaurada |
| Reconstrucción | Reconstruye datos derivados (estadísticas, resúmenes) desde los datos base tras una restauración. | Base restaurada | Datos derivados recalculados |
