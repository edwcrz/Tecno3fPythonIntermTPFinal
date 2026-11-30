Pastelería Mordere

Sistema de gestión para una pastelería: catálogo con stock, métodos de pago con recargo, clientes con direcciones de entrega y pedidos con estados.
Backend: API REST con FastAPI + SQLite
Frontend: aplicación de escritorio con CustomTkinter que consume la API por HTTP.
El Backend y el Frontend  son dos procesos separados
Primero se levanta el backend y se testea con http://127.0.0.1:8000/docs 
Luego se prueba la GUI 
Requisitos
Python: 3.10 o superior (probado con 3.13) |
Git
pip
Pydantic v2: se usa model_dump() y min_length en listas.
Instalación
Instalar .venv
En powershell
1.	Ir a la carpeta del proyecto
cd "C:\Users\Eduardo\Mi unidad (edwcrz@gmail.com)\edwcrzdev\PythonProjects\Tecno3F\Tecno3fPythonIntermTPFinal"
2.	Crear el entorno virtual
python -m venv .venv
3.	Activarlo
.venv\Scripts\Activate.ps1
Instalar las librerías
Hay una Opción, que consiste en instalar desde `requirements.txt`

En powershell
python -m pip install --upgrade pip
pip install -r requirements.txt

Se decidió optar por tomar la instalación de cada librería para famirializarme con ellas

En powershell
pip install fastapi "uvicorn[standard]" pydantic requests customtkinter

para Generar o ir actualizando todas las depencencias instaladas se usa un freeze a `requirements.txt`
por cada actualización de librerías se llevan las depencencias actualizadas a requirements y se hace commit del archivo.
Con el entorno activo y todo instalado:
En powershell
pip freeze > requirements.txt
Se verifica con 
pip list

Librerías instaladas:
FastAPI: es un Framework para la gestión de la API: rutas, validación, `/docs` automático genera un swagger aumático sin intervención
Uvicorn: es el Servidor local que ejecuta la app FastAPI
pydantic (v2): son los Schemas de validación de entrada y salida (`BaseModel`, `Field`)
requests: es el Cliente HTTP de la GUI y del `seed.py`
customtkinter: Interfaz gráfica GUI que opera como aplicación de escritorio

librerías estándar (no se instalan)
sqlite3: Base de datos `pasteleria.db` |
contextlib: asynccontextmanager` (lifespan) y `contextmanager` (transacciones)
re: Validación de email y teléfono
typing: Anotaciones de tipos (`Optional`, `Dict`, `List`, `Callable`, `Tuple`) |
tkinter: messagebox` para confirmaciones
unicodedata: Normalización de texto en búsquedas locales
Ejecución
Se utilizan dos terminales, ambas con el entorno .venv activo posicionadas en la raíz del proyecto.
En la Terminal 1: backend (queda corriendo)
python main.py
Al arrancar crea `pasteleria.db` y las tablas. Documentación interactiva: <http://127.0.0.1:8000/docs>

En la Terminal 2 (una sola vez) se cargan algunos datos de ejemplo
python seed.py
Para cargar la interfaz gráfica en la terminal 2 se ejecuta
python run_gui.py
Para reiniciar la base de cero
Se detiene el backend (`Ctrl+C`).
Se borrar la base `pasteleria.db`.
Se vuelve a correr python main.py, luego python seed.py y luego python run_gui.py
Puerto
El puerto TCP 8000 debe coincidir en tres lugares:
`main.py` → `uvicorn.run(..., port=8000)`
`seed.py` → `BASE_URL`
`frontend/config.py` → `API_BASE_URL` (es importante que no haya una barra final para no perder tiempo con errores)
git y .gitignore
git init
git add .
git commit -m "Primer commit de la aplicación de la pastelería"
GitHub
git branch -M main
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin main
Operatoria de flujo diario
git status
git add .
git commit -m "Descripción del cambio"
git push
.gitignore
Debe incluir todo lo efímero
.venv/	.env/
__pycache__/
*.pyc
*.pyd
*.egg-info/
.pytest_cache/
# Editor / sistema
.vscode/
.idea/
.DS_Store
Thumbs.db
*.log
Para nuestro caso .venv y pasteleria.db habían sido agregados antes de crear el .gitignore, se resuelve con:
git rm -r --cached .venv
git rm --cached pasteleria.db
git commit -m "Quitar entorno y base del repositorio"
Google Drive: si el proyecto vive en una carpeta sincronizada, el `.venv` genera miles de archivos y puede dejar versiones viejas o en conflicto. Conviene trabajar en una carpeta local fuera de Drive.

##### Estructura del proyecto
##### proyecto/
##### ├── main.py			# Levanta la API (FastAPI + uvicorn)
##### ├── run_gui.py			# Levanta la interfaz de escritorio
##### ├── seed.py			# Carga de datos de ejemplo vía API
##### ├── check_db.py		# Diagnóstico de la base (solo lectura)
##### ├── requirements.txt
##### ├── .gitignore
##### ├── README.md
##### ├── app/			# BACKEND
##### │   ├── database.py		# Conexión SQLite e init_db()
##### │   ├── models/		# Solo SQL
##### │   ├── controllers/		# Reglas de negocio y transacciones
##### │   ├── routes/			# Endpoints finitos
##### │   └── views/			# Schemas Pydantic
##### └── frontend/			# FRONTEND
#####     ├── app.py			# Ventana principal (sidebar + vistas)
#####     ├── config.py		# URL de la API, tema y colores
#####     ├── services/		# Acceso HTTP, un servicio por pantalla
#####     ├── components/		# Formularios, tarjetas, sidebar, helpers
#####     └── views/			# Pantallas: Productos, Clientes, Pedidos
##### Todas las carpetas llevan un `__init__.py`.
##### `app/views/__init__.py` debe estar vacío.

##### Arquitectura del Backend
##### Request → Route → Controller → Model → SQLite
##### •	Route: Recibe, valida con el schema, delega y responde
##### •	Controller: Reglas de negocio, validaciones, `commit`/`rollback`
##### •	Model: Consultas SQL parametrizadas
##### •	Schema: Forma de entrada y salida (Pydantic)


##### Modelo de datos
##### product: Catálogo, stock físico y reserved_stock
##### payment_method: Método de pago y `overload` (recargo como fracción: 0.10 = 10%) |
##### product_payment: Precio base de un producto (un solo precio por producto) |
##### customer: Datos del cliente
##### customer_address: Direcciones de entrega (una o varias por cliente)
##### orders: Cabecera del pedido: estado, método de pago, total
##### order_detail: Líneas del pedido: quantity, unit_price, subtotal


##### Reglas de negocio
##### Sin stock no se vende. Disponible = `stock - reserved_stock`.
##### Para vender, el cliente debe existir, tener email y al menos una dirección.
##### Precio final = precio base × (1 + `overload`). Efectivo, transferencia y QR: 0%. Débito: 5%. Crédito: 10%.
##### El precio es una foto: `unit_price`, `subtotal` y `total` se guardan al momento de la compra y no cambian si el precio sube después.
##### La dirección no se copia al pedido: se lee del cliente.

##### Estados: 
##### Pending → Confirmed
##### Pending → Cancelled
##### Los estados finales no retroceden.
##### •	Pending: reserva stock.
##### •	Confirmed:  descuenta stock físico y libera la reserva.
##### •	Cancelled: libera la reserva.
##### Crear un pedido es todo o nada: si un ítem falla se hace `rollback`, sin pedido ni reservas a medias.
##### No se borra el historial: un producto o cliente con pedidos no se elimina (409).
##### El stock solo cambia por reposición (`POST /product/{id}/stock`) o por pedidos.

##### Métodos principales
##### Models (`app/models/`)
##### Todos reciben una `sqlite3.Connection` y usan parámetros `?`.
##### •	ProductModel: 
##### •	get_all, 
##### •	get_by_id, 
##### •	exists_name_size, 
##### •	search_like, 
##### •	create, 
##### •	update, 
##### •	reserve_stock, 
##### •	confirm_reserved_stock, 
##### •	release_reserved_stock, 
##### •	increase_stock, 
##### •	delete

##### 	PaymentMethodModel: 
•	get_all,
•	get_by_id, exists_name, 
•	create, 
•	update, 
•	delete
•	ProductPaymentModel: 
•	get_all, 
•	get_by_id, 
•	get_by_product, 
•	get_by_product_and_payment, 
•	delete_by_product, 
•	count_by_method, 
•	create, 
•	update, 
•	delete
•	CustomerModel:
•	get_all, 
•	get_by_id, 
•	get_by_email, 
•	create, 
•	update, 
•	delete
•	CustomerAddressModel: 
•	get_all
•	get_by_id
•	get_by_customer
•	count_by_customer
•	delete_by_customer
•	create
•	update
•	delete
•	OrderModel
•	get_all
•	get_by_id
•	create
•	update_state
•	update_total
•	count_by_customer
•	count_pending_by_customer
•	get_payment_method
•	get_base_price
•	OrderDetailModel
•	get_all
•	get_by_id
•	get_by_order
•	count_by_product
•	create
•	delete
Controllers (`app/controllers/`)
•	common_controller:
•	not_found
•	conflict
•	invalid
•	required_text
•	optional_text
•	positive_int
•	non_negative_int
•	transaction` (context manager: commit/rollback) |
•	ProductController
•	get_all
•	get
•	create
•	update
•	add_stock
•	delete
•	PaymentMethodController:
o	get_all
o	get
o	create
o	update
o	delete
•	ProductPaymentController
•	get_all
•	get
•	create
•	update
•	delete
•	price_list
•	CustomerController
•	get_all
•	get
•	create
•	update
•	delete
•	validate_can_buy
•	CustomerAddressController
•	list_by_customer
•	get
•	create
•	update
•	delete
•	OrderController
•	get_all
•	get
•	create
•	change_state
•	OrderDetailController:
•	list_by_order
•	get
•	add_item
•	remove_item
•	add_line
•	SearchController
•	customer_by_email
•	products
•	ingredient
Códigos de respuesta
200  201: Operación correcta / recurso creado
404: El recurso no existe
409: Conflicto de negocio (sin stock, duplicado, estado inválido, datos asociados)
422: Dato inválido
500: Error interno (ver traceback en la terminal del backend)
Endpoints
•	Product: 
•	GET /product/
•	GET /product/{id}
•	POST /product/ 
•	PUT /product/{id}
•	POST /product/{id}/stock
•	DELETE /product/{id}
•	Payment Method: 
•	GET /payment_method/
•	GET /payment_method/{id}
•	POST
•	PUT /{id}
•	DELETE /{id}
•	Product Payment 
•	GET /product_payment/
•	GET /product_payment/product/{id}/prices
•	GET /{id}
•	POST
•	PUT /{id}
•	DELETE /{id}
•	Customer
•	GET /customer/
•	GET /customer/{id}
•	POST
•	PUT /{id}
•	DELETE /{id}
•	Customer Address
•	GET /customer_address/customer/{customer_id}
•	GET /{id}
•	POST
•	PUT /{id}
•	DELETE /{id}

•	Order
•	GET /order/
•	GET /order/{id}
•	POST /order/
•	PATCH /order/{id}/state
•	Order Detail
•	GET /order_detail/{order_id}/items
•	POST /order_detail/{order_id}/items
•	DELETE /order_detail/{order_id}/items/{order_detail_id}
•	Search
•	GET /search/customer?email=` (exacta)
•	GET /search/product?q= (‘%texto%’) 
•	GET /search/ingredient?q= (‘%texto%’)

Tipos de búsqueda
Exacta
Cliente por email: `WHERE lower(email) = lower(?)`

Enmascarada
Producto e ingrediente: `WHERE campo LIKE '%texto%'` (varias palabras: deben estar todas)

`LIKE` ignora mayúsculas solo en letras ASCII: `limon` no encuentra `Limón`. El detalle completo de los tres buscadores está en la sección 12.
Arquitectura del frontend
La interfaz se organiza en tres pantallas, cada una agrupa tablas del backend:

| Pantalla | Servicio | Tablas | Pestañas |
Productos: 
`ProductService: 
`product`, 
`payment_method`, 
`product_payment` | 
Catálogo • Métodos de pago • Precios |
Clientes:
CustomerService` 
| `customer`, 
`customer_address` | 
Clientes • Direcciones |
Pedidos
`OrderService` 
| `orders`, 
`order_detail` | 
Nuevo pedido • Pedidos |
Piezas
`config.py` | `API_BASE_URL`, tamaño de ventana, tema y diccionario `COLORS`
`services/api_client.py` | Único punto HTTP: `request()` devuelve `(datos, error)` con el `detail` del backend
`services/*_service.py` | Métodos estáticos por pantalla, más `SearchService`
`components/forms.py` | `ProductForm`, `PaymentMethodForm`, `PriceForm`, `CustomerForm`, `AddressForm`, `OrderForm`
`components/cards.py` | `ProductCard`, `PaymentMethodCard`, `CustomerCard`, `AddressCard`, `OrderCard`
`components/search_helpers.py` | `say`, `clear_options`, `show_options`, `filter_local`, `label_*`
`components/sidebar.py` | Menú lateral y botón activo
`views/base_view.py` | Clase base con `refresh()`
`views/*_view.py` | Pantallas: ensamblan formulario, tarjetas y servicio
Convenciones
- Todo método de servicio devuelve `(resultado, error)`; si `error` no es `None`, la vista lo muestra.
- Cada vista implementa `refresh()`, que `app.py` llama al mostrarla. No se cargan datos en el constructor.
- Los widgets no usan nombres que empiecen con `_` que choquen con atributos internos de `CTkScrollableFrame` (por ejemplo `_label`).
- El recargo se escribe en % en el formulario (`10`) y viaja como fracción (`0.10`).
Guía de uso y lineamientos UX del frontend
Estructura general de la ventana
Menú lateral (izquierda):  tres botones, *Productos*, *Clientes* y *Pedidos*. El botón de la pantalla activa se resalta en azul.
Zona de contenido (derecha): cambia según el botón elegido. Cada vez que se entra a una pantalla se recargan los datos desde la API (`refresh()`), así que siempre se ve el estado actual.
Barra superior de cada pantalla: título y botón Actualizar, que recarga todas las pestañas de esa pantalla.
Pestañas: cada pantalla agrupa sus tablas relacionadas en pestañas (ver sección 10).
Tamaño: ventana inicial de 950x600, mínimo 800x500. Si el contenido no entra, las listas y formularios tienen scroll.
Tema: sigue el modo claro u oscuro del sistema operativo.
Patrón de cada pestaña
Todas las pestañas de gestión usan el mismo diseño de dos columnas:
| Zona | Contenido |
|---|---|
| Izquierda | Formulario de alta o edición |
| Derecha | Lista de tarjetas con los registros y sus botones |
Esto se repite en Catálogo, Métodos de pago, Precios, Clientes y Direcciones para que el usuario aprenda un solo patrón.
Lineamientos de interacción
Alta y edición
1. Los campos obligatorios están indicados en el texto de ayuda (por ejemplo, "Nombre (obligatorio)").
2. Para editar, se toca Editar en la tarjeta: el formulario se completa, el botón principal pasa de *Agregar* (azul) a Guardar Cambios (verde) y aparece Cancelar Edición. El estado indica "Modificando ... #id".
3. Al guardar con éxito, el formulario se limpia, vuelve al modo alta y se actualiza la lista.
4. Cancelar Edición vuelve al modo alta sin guardar nada.
Mensajes de estado
- Debajo de cada formulario hay una línea de estado: verde si salió bien, roja si hubo un error.
- Los errores se muestran en lenguaje claro y con el motivo que da el backend (por ejemplo, "Stock insuficiente de 'Lemon pie': pedido 5, disponible 3").
- En la pestaña *Pedidos*, los errores y confirmaciones aparecen arriba de la lista.
- Si el backend está apagado, el mensaje es: "No se pudo conectar con el servidor. ¿Está levantado el backend?".
Confirmaciones
Las acciones que no se pueden deshacer piden confirmación con un cuadro Sí/No: eliminar producto, método de pago, cliente o dirección, y confirmar o cancelar un pedido (el cuadro aclara el efecto sobre el stock).
Validación en dos niveles
1. El formulario valida lo básico antes de enviar (campos vacíos, números, formato de email, edad entre 0 y 120).
2. El backend vuelve a validar y es quien decide. Su mensaje es el que se muestra.
Código de colores
Azul: (`primary`) | Acción principal: agregar, buscar, crear |
Verde: (`success`) | Confirmar, guardar cambios, "+ Stock", estado correcto |
Rojo: (`danger`) | Eliminar, cancelar, errores, "no se puede vender" |
Celeste: (`info`) | Editar, agregar ítem, pedido pendiente |
Gris: (`cancel`) | Cancelar edición |
Gris tenue: (`muted_text`) | Datos secundarios (contacto, notas, detalles) |

Los colores salen de `frontend/config.py` (`COLORS`). No se escriben códigos hexadecimales sueltos en las pantallas.
Guía por pantalla
Productos
•	Catálogo: Alta y edición de productos. Nombre, descripción, tamaño y categoría son obligatorios. El stock inicial solo se carga al crear.
•	Métodos de pago: El recargo se escribe en porcentaje (`10` para 10%) y se guarda internamente como fracción.
•	Precios: Se busca el producto y un método sin recargo (Efectivo, Transferencia o QR), se carga el precio base y se guarda. A la derecha se ve el precio final por cada método, calculado automáticamente.
Reglas de la tarjeta de producto:
•	Muestra stock físico, reservado y disponible (lo que realmente se puede vender).
•	El stock no se edita en el formulario: al editar aparece bloqueado. Para sumar unidades se escribe la cantidad en la tarjeta y se toca + Stock.
•	La línea de stock se pinta en rojo cuando el producto no tiene precio base o no tiene disponible: en esos casos no se puede vender.
•	Un producto con pedidos asociados no se puede eliminar; el motivo aparece en el formulario.
Clientes
•	Clientes | Alta y edición. Para poder vender hace falta email y al menos una dirección. |
•	Direcciones | Se busca al cliente por email exacto y se cargan sus direcciones de entrega. |

•	Cada tarjeta muestra una marca de estado: "Puede comprar" (verde), "Falta email" o "Falta dirección" (rojo).
•	El botón Direcciones de la tarjeta salta directamente a esa pestaña con el cliente ya elegido.
•	Al editar una dirección, el buscador de cliente se bloquea: una dirección no cambia de cliente.
•	Un cliente con pedidos no se puede eliminar, para conservar el historial.
Pedidos
Pestaña Nuevo pedido (de arriba hacia abajo):

1. Cliente por email exacto. Si no puede comprar (falta email o dirección), se rechaza y se indica el motivo.
2. Método de pago. Se busca por nombre; con el campo vacío y *Buscar* se listan todos. Define el recargo.
3. Producto (comodín `%texto%`). Por ejemplo `cookie` o `torta`.
4. Ingrediente (comodín `%texto%`). Por ejemplo `pistacho`. Es una forma alternativa de llegar a un producto.
5. Carrito. Muestra cada producto con su subtotal; los botones + y - ajustan la cantidad, y al llegar a 0 se quita.
6. Total estimado y botón Crear Pedido.

Comportamiento de los buscadores de producto e ingrediente (detalle completo en la sección 12):

Un solo resultado
Se agrega directo al carrito
Varios resultados
Se muestran como botones: se hace clic en el que prefiera el cliente (se muestran hasta 8)
Ninguno
Se informa "Sin resultados"

- La búsqueda se dispara con el botón Buscar o con Enter.
- Producto e ingrediente requieren mínimo 2 letras.
- Solo se ofrecen productos vendibles (con precio base y stock disponible).
- Los botones de la búsqueda por ingrediente muestran los ingredientes, para ver por qué coincidió.
- El carrito no deja superar el stock disponible.
- El total del formulario es una estimación; el total definitivo lo calcula el backend.
Pestaña Pedidos (lista):
- Cada tarjeta muestra número, fecha, estado, total, datos del cliente, dirección de entrega (leída del cliente) e ítems con su precio.
- Colores de estado: Pendiente (celeste), Confirmado (verde), Cancelado (rojo).
- Solo un pedido pendiente permite:
  - Quitar ítems (no se muestra si queda una sola línea; en ese caso se usa *Cancelar*),
  - Agregar ítem con el mismo buscador por producto o ingrediente,
  - Confirmar (descuenta el stock) o Cancelar (libera las reservas).
- Los pedidos confirmados y cancelados quedan solo de lectura.
Principios de diseño a respetar al ampliar la interfaz
1. Un patrón por tipo de pantalla: formulario a la izquierda, lista a la derecha, estado debajo del formulario.
2. Una acción, un color: respetar la tabla de colores; no reutilizar el rojo para algo que no sea destructivo o error.
3. Siempre feedback: toda acción termina con un mensaje verde o rojo visible.
4. Confirmar lo irreversible: cualquier baja o cambio de estado definitivo pide confirmación.
5. El backend manda: la interfaz ayuda a prevenir errores, pero muestra el mensaje del servidor.
6. No ofrecer lo imposible: no mostrar opciones que el backend va a rechazar (productos sin stock, "Quitar" en un pedido de una línea, métodos con recargo para el precio base).
7. Mostrar el porqué: cuando algo no se puede hacer, decir la causa ("Falta email", "Sin precio base").
8. Cargar al mostrar: los datos se leen en `refresh()`, nunca en el constructor, y los errores de carga se ven en pantalla.
9. Textos en español, con el mismo vocabulario en toda la app (Pedido, Cliente, Producto, Dirección).
10. Sin lógica de negocio en la GUI: cálculos definitivos, stock y reglas viven en el backend.
Flujo recomendado de uso (primera vez)
1. Productos → Métodos de pago: cargar Efectivo (0%), Transferencia (0%), QR (0%), Débito (5%) y Crédito (10%), o correr `python seed.py`.
2. Productos → Catálogo: crear los productos (con ingredientes si se quiere buscar por ellos).
3. Productos → Precios: cargar el precio base de cada producto con un método sin recargo.
4. Clientes → Clientes y Direcciones: crear al cliente con email y agregar una dirección.
5. Pedidos → Nuevo pedido: buscar al cliente, elegir el método de pago, sumar productos al carrito y crear el pedido.
6. Pedidos → Pedidos: confirmar el pedido cuando se concreta la venta, o cancelarlo para liberar el stock reservado.

Los tres buscadores en detalle
El sistema tiene tres buscadores. Los tres viven bajo una URL central del backend, `/search`, y los usa la interfaz en las pantallas de Pedidos y Clientes.

•	Cliente | Exacta | `GET /search/customer?email=` | `customer.email` | Un único cliente |
•	Producto | Enmascarada `%texto%` | `GET /search/product?q=` | nombre, categoría, subcategoría, grupo y subgrupo | Lista de productos |
•	Ingrediente | Enmascarada `%texto%` | `GET /search/ingredient?q=` | `product.ingredients` | Lista de productos |
> No existe una tabla de ingredientes. `ingredients` es una columna de texto libre dentro de `product` (por ejemplo `"Harina, manteca, pistacho"`). El buscador de ingrediente busca dentro de ese texto y devuelve los productos que lo contienen.
Dónde está el código
•	Ruta | `app/routes/search_route.py` | Los tres endpoints, finitos: reciben y delegan |
•	Controller | `app/controllers/search_controller.py` | `customer_by_email`, `products`, `ingredient`, `_search_products`, y las listas `NAME_FIELDS` e `INGREDIENT_FIELDS` |
•	Modelo | `app/models/customer_model.py` | `get_by_email` (búsqueda exacta) |
•	Modelo | `app/models/product_model.py` | `search_like` (búsqueda con máscara) |
•	Schema | `app/views/search_schema.py` | `CustomerSearchResponse`, `ProductSearchItem`, `ProductSearchResponse` |
•	Servicio GUI | `frontend/services/search_service.py` | `customer_by_email`, `products`, `ingredient` |
•	Helpers GUI | `frontend/components/search_helpers.py` | `say`, `clear_options`, `show_options`, `filter_local`, `label_customer`, `label_product`, `label_method` |
•	Formularios GUI | `frontend/components/forms.py` | `OrderForm` (los tres buscadores) y `AddressForm` (cliente) |
•	Tarjetas GUI | `frontend/components/cards.py` | `OrderCard` (buscador de producto e ingrediente para agregar ítems) |

Cadena de una búsqueda:

GUI (forms/cards) → SearchService → GET /search/... → SearchController → Model → SQLite
Buscador 1: Cliente por email (búsqueda exacta)
Objetivo: encontrar un cliente de forma precisa, sin ambigüedad. El email es el dato que identifica a una persona, por eso el resultado es siempre uno solo.

SQL (`CustomerModel.get_by_email`):
SELECT ... FROM customer WHERE lower(email) = lower(?);

Compara el texto completo (no usa `LIKE`) y no distingue mayúsculas: `ANA@mail.com` encuentra a `ana@mail.com`.

Pasos del controller (`SearchController.customer_by_email`):

1. Limpia el texto, lo pasa a minúsculas y exige que no esté vacío (máximo 120 caracteres).
2. Valida el formato del email con una expresión regular. Si no tiene forma de email, responde 422.
3. Busca el cliente. Si no existe, responde 404.
4. Arma la ficha completa con `CustomerController.get`, que incluye sus direcciones.
5. Ejecuta `CustomerController.validate_can_buy`, la misma regla que usa el pedido, y agrega a la respuesta `can_buy` (true o false) y `reason` (el motivo).

Respuesta JSON: todos los datos del cliente más `addresses`, `can_buy` y `reason`.
{
  "customer_id": 1,
  "name": "Ana",
  "surname": "Pérez",
  "email": "ana@mail.com",
  "addresses": [ { "address_id": 1, "address": "Av. Rivadavia 1234, 3B" } ],
  "can_buy": true,
  "reason": "Puede comprar"
}

Respuestas posibles:
Cliente encontrado y completo | 200 | `can_buy: true`, `reason: "Puede comprar"` |
Cliente encontrado sin dirección | 200 | `can_buy: false` y el motivo ("El cliente no tiene dirección registrada: no se puede vender") |
Email sin formato válido (`sin-arroba`) | 422 | "El email no tiene un formato válido" |
Email vacío | 422 | "'email' es obligatorio" |
No existe ese email | 404 | "No hay ningún cliente con ese email" |

> Como se busca por email, el cliente siempre tiene email. El motivo de rechazo más frecuente para `can_buy: false` es la falta de dirección.

Uso en la interfaz:
| Pedidos → Nuevo pedido (caja "1. Cliente por email (exacto)") | Si `can_buy` es falso, se rechaza y se muestra "{nombre}: {motivo}. No se le puede vender." El cliente no queda elegido. Si puede comprar, queda elegido y se muestra "Elegido: #id Nombre Apellido - email". |
| Clientes → Direcciones (campo "Cliente (email exacto)") | Queda elegido aunque no pueda comprar, porque justamente se le están cargando las direcciones. Al elegirlo se listan sus direcciones a la derecha. |

Cada nueva búsqueda borra el cliente elegido antes de buscar: si falla, no queda un cliente viejo seleccionado.
Buscador 2: Producto con comodín (`%texto%`)
Objetivo: que el vendedor escriba una parte del nombre y obtenga todas las variantes. Ejemplos: `cookie` encuentra *Crumble cookie*; `torta` encuentra *Torta de chocolate (Grande)* y *Lemon pie (Individual)*.

Campos donde busca (`NAME_FIELDS`):
`name`, `product_category`, `product_subcategory`, `product_group`, `product_subgroup`

Por eso `torta` también trae *Lemon pie*: su categoría es "Tortas". Para buscar solo por nombre, se deja `NAME_FIELDS = ("name",)`.

SQL (`ProductModel.search_like`):
Cada palabra escrita se transforma en `%palabra%` y se busca en cualquiera de los campos. Si hay varias palabras, todas deben aparecer.

Con `cookie`:
SELECT ... FROM product
WHERE (COALESCE(name,'')                LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_category,'')    LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_subcategory,'') LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_group,'')       LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_subgroup,'')    LIKE '%cookie%' ESCAPE '\')
ORDER BY name, size;

Con `torta choco` (dos palabras, se unen con `AND`):

WHERE (name LIKE '%torta%' OR product_category LIKE '%torta%' OR ...)
  AND (name LIKE '%choco%' OR product_category LIKE '%choco%' OR ...)

Seguridad:
- Las palabras viajan como parámetros (`?`), nunca pegadas al SQL: no hay inyección SQL.
- Los caracteres `%` y `_` que escriba el usuario se escapan, así que se buscan como texto común y no funcionan como comodines. Buscar `100%` no devuelve todo el catálogo.
- Los nombres de los campos salen de una lista fija del controller, nunca del usuario.

Pasos del controller (`SearchController._search_products`):
1. Limpia el texto; no puede estar vacío ni superar 100 caracteres.
2. Exige al menos 2 letras (sin contar espacios). Si no, 422 "Escribí al menos 2 letras".
3. Llama a `ProductModel.search_like` con `NAME_FIELDS`.
4. A cada producto le agrega:
   - `available` = `stock - reserved_stock`,
   - `base_price`: el precio base, o `null` si no tiene,
   - `sellable`: `true` si tiene precio base y disponible mayor a 0.
5. Ordena: primero los vendibles, después por nombre y tamaño.

Respuesta JSON:
{
  "query": "torta",
  "total": 2,
  "results": [
    { "product_id": 3, "name": "Torta de chocolate", "size": "Grande",
      "available": 2, "base_price": 28000.0, "sellable": true, "...": "..." },
    { "product_id": 2, "name": "Lemon pie", "size": "Individual",
      "available": 4, "base_price": 9000.0, "sellable": true, "...": "..." }
  ]
}

Uso en la interfaz:

•	Pedidos → Nuevo pedido (caja "2. Producto (comodín %texto%)") | Un solo resultado: pasa directo al carrito con cantidad 1. Varios: aparecen como botones y el clic agrega el elegido al carrito. |
•	Pedidos → lista, en un pedido pendiente (selector Producto) | Un solo resultado: queda elegido ("Elegido: ..."). Varios: botones. Luego se indica la cantidad y se toca Agregar ítem. |
Cada botón muestra: `#id Nombre (Tamaño) - $precio - disp. N`.
Buscador 3: Ingrediente con comodín (`%texto%`)
Objetivo:  vender por gusto o ingrediente en lugar de por nombre: "¿qué tenés con pistacho?". 
Es una forma alternativa de elegir un producto: en vez de escribir `cookie`, el cliente pide `pistacho` y se muestran todas las opciones que lo contienen para que elija.

Campo donde busca (`INGREDIENT_FIELDS`): solo `ingredients`.

SQL: es exactamente el mismo método, `ProductModel.search_like`, con un solo campo:
SELECT ... FROM product
WHERE (COALESCE(ingredients,'') LIKE '%pistacho%' ESCAPE '\')
ORDER BY name, size;

Todo lo demás es idéntico al buscador de producto: mínimo 2 letras, varias palabras (todas deben estar), escape de `%` y `_`, campos `available`, `base_price` y `sellable`, y el mismo orden.

Ejemplo: con estos productos cargados
Torta de chocolate (Grande): Harina, cacao, pistacho
Lemon pie (Individual): Limón, manteca, pistacho
Crumble cookie (Individual): Harina, manteca, chocolate

la búsqueda pistacho devuelve la torta y el Lemon pie, y no la cookie.
harina manteca devuelve solo los que tengan ambas palabras.

Como es una búsqueda por contenido (`%pistacho%`), también encuentra variantes como "pistachos" o "crema de pistacho".

Requisito:  el producto debe tener el campo Ingredientes  cargado (Productos → Catálogo → Editar).
Un producto sin ingredientes nunca aparece en este buscador.

Uso en la interfaz:

Pedidos → Nuevo pedido (caja "3. Ingrediente (comodín %texto%)")
Un solo resultado: va al carrito. Varios: botones para que elija el cliente.
Pedidos → lista, pedido pendiente (selector Ingrediente)
Igual que el de producto: queda elegido o se muestran botones; después cantidad y Agregar ítem.

A diferencia del buscador de producto, cada botón muestra una segunda línea con los ingredientes, para ver por qué coincidió y comparar opciones:

#3 Torta de chocolate (Grande) - $28,000.00 - disp. 2
   Ingredientes: Harina, cacao, pistacho
Reglas comunes a los buscadores de producto e ingrediente
Mínimo de texto: 2 letras, sin contar espacios (si no: 422)
Máximo de texto: 100 caracteres
Varias palabras: Todas deben aparecer (`AND`); el orden no importa
Dónde puede estar cada palabra: En cualquiera de los campos del buscador (`OR` entre campos)
Comodines del usuario: `%` y `_` se tratan como texto común
Sin resultados: `total: 0` y la GUI informa "Sin resultados"
Qué se ofrece en la GUI: Solo productos `sellable` (con precio base y stock disponible)
Orden: Vendibles primero, después nombre y tamaño
Parámetro obligatorio: `q` es obligatorio; si falta, FastAPI responde 422

En la API los productos no vendibles también se devuelven (con `sellable: false`), para quien consulte el catálogo. La interfaz de pedidos los filtra, porque el backend los rechazaría igual.
Comportamiento de la interfaz común a los tres
•	Cómo se dispara: botón Buscar o tecla Enter dentro del campo.
•	Resultados: se muestran como botones debajo del campo; se hace clic en el elegido. Se muestran hasta 8 botones.
•	Línea de estado:  debajo de cada buscador, verde si salió bien y roja si hubo error o no hay resultados. Indica cuántas opciones hay ("3 opciones: hacé clic en la que prefiera el cliente.").
•	Un solo resultado:  no hace falta hacer clic; queda elegido o pasa al carrito.
•	Carrito (Nuevo pedido): agregar el mismo producto dos veces suma cantidad. No deja superar el stock disponible ("Stock insuficiente de ...: disponible N."). Los botones + y - ajustan la cantidad, y llegar a 0 quita la línea.
•	Frontend sin comodines: la GUI manda el texto tal cual lo escribió el usuario. La máscara `%` la agrega el backend en `search_like`.
Búsqueda del método de pago (no es uno de los tres)
El método de pago también se busca por texto, pero no usa `/search`: filtra en Python sobre la lista ya cargada, porque son pocos registros.

- Función: `filter_local` en `search_helpers.py`. Busca en `method_name` y `payment_category`.
- Ignora mayúsculas y tildes: `credito` encuentra "Tarjeta de crédito".
- Con el campo vacío, *Buscar* lista todos los métodos.
- Si la lista todavía no se cargó, el formulario la pide a la API por su cuenta.

En Productos → Precios, el producto y el método sin recargo se buscan con el mismo mecanismo local.
Limitaciones conocidas
`LIKE` de SQLite ignora mayúsculas solo en letras ASCII:  `limon` no encuentra "Limón". Para eso se puede cargar los nombres sin tilde, o filtrar en Python normalizando el texto
Sin tolerancia a errores de tipeo:  `pistacio` no encuentra "pistacho", para eso se puede buscar un fragmento (`pista`)
Cliente solo por email exacto: No se busca por nombre ni teléfono, para ello podemos ver la lista en Clientes
`ingredients` es texto libre: "pistacho" y "pistachio" son distintos, para resolver eso se debe unificar cómo se cargan los ingredientes  
Sin paginación: La GUI muestra hasta 8 resultados aunque la API devuelva más: para ello se debe especificar mejor para aAfinar el texto de búsqueda
Cómo probarlos
En Swagger:  (`/docs`, grupo Search):
`GET /search/customer?email=ana@mail.com` | 200, un cliente con `can_buy: true`
`GET /search/customer?email=ANA@MAIL.COM` | 200, el mismo cliente (no distingue mayúsculas)
`GET /search/customer?email=nadie@mail.com` | 404
`GET /search/customer?email=sin-arroba` | 422
`GET /search/product?q=cook` | Crumble cookie
`GET /search/product?q=torta` | Varias opciones (Torta de chocolate y Lemon pie)
`GET /search/product?q=a` | 422 (mínimo 2 letras)
`GET /search/product?q=100%25` | `total: 0`: el `%` se trata como texto
`GET /search/ingredient?q=pistacho` | Productos con pistacho (vacío hasta que se carguen ingredientes)

En la GUI: (Pedidos → Nuevo pedido):
1. Cliente: `ana@mail.com` + Enter queda elegida; `carla@mail.com` (sin dirección) se rechaza con el motivo.
2. Producto: `cook` va directo al carrito; `torta` muestra botones para elegir.
3. Ingrediente: `pistacho` muestra los productos que lo contienen, con sus ingredientes.
4. Pedidos → lista, en un pedido pendiente: alternar Producto / Ingrediente, buscar, elegir, indicar cantidad y Agregar ítem.
Pruebas
Las pruebas están pensadas para ejecutarse a mano: el backend en Swagger (`/docs`) y el frontend en la ventana de la aplicación. Cada caso indica qué hacer y qué resultado se espera. Los tests automáticos con `pytest` figuran como mejora en la sección 15.
Preparación y convenciones
Estado inicial para todas las series: base limpia y datos de ejemplo.
1. Detener el backend, borrar `pasteleria.db`.
2. `python main.py` (terminal 1) y `python seed.py` (terminal 2).
3. Verificar que el seed terminó sin errores.

Datos del seed (los IDs dependen de que la base haya estado limpia):

Métodos de pago: 1 Efectivo (0%), 2 Transferencia (0%), 3 QR Mercado Pago (0%), 4 Tarjeta de débito (5%), 5 Tarjeta de crédito (10%)
Productos: 1 Crumble cookie Individual (stock 20, base $2.500), 2 Lemon pie Individual (5, $9.000), 3 Torta de chocolate Grande (3, $28.000), 4 Brownie Individual (10, sin precio base)
Clientes: 1 Ana (email, instagram, 1 dirección: puede comprar), 2 Beto (sin email, con dirección), 3 Carla (con email `carla@mail.com`, sin dirección)

Convenciones:
- Las series son secuenciales: cada caso parte del estado que dejó el anterior. Si algo falla y se pierde el hilo, se reinicia desde la preparación.
- "Reservado" es `reserved_stock` y "disponible" es `stock - reserved_stock`.
- En Swagger: Try it out → Execute, y se revisan Code y Response body.
- Si el ID de un registro difiere del indicado, usar el real (`GET` de la entidad).
Pruebas del backend (series BE)
Arranque y datos de ejemplo
BE-A01 | `python main.py` | Arranca sin errores y crea `pasteleria.db`
BE-A02 | Abrir `/docs` | Aparecen los grupos Product, Payment Method, Product Payment, Customer, Customer Address, Order, Order Detail y Search
BE-A03 | `GET /product/` | 200, cuatro productos, cada uno con `reserved_stock` y `available`
BE-A04 | Correr `python seed.py` por segunda vez | Todo sale como "ya existe": no duplica nada (idempotente)
Métodos de pago
BE-B01 | `GET /payment_method/` | 200, cinco métodos con `overload` 0, 0, 0, 0.05 y 0.1
BE-B02 | `POST /payment_method/` con `overload: 10` | 422 (el recargo es una fracción, máximo 1)
BE-B03 | `POST` con `overload: -0.1` | 422
BE-B04 | `POST` con `method_name: "Efectivo"` | 409 "Ya existe el método de pago"
BE-B05 | `POST` con `method_name: "Cheque"`, `overload: 0.03` | 201
BE-B06 | `PUT` al método Cheque con `overload: 0.2` | 200, recargo actualizado
BE-B07 | `DELETE` del método Cheque (sin uso) | 200, devuelve el método eliminado
BE-B08 | `PUT /payment_method/1` con `overload: 0.05` | 409 (tiene precios base cargados, no puede tener recargo)
BE-B09 | `DELETE /payment_method/1` | 409 (hay precios que lo usan)
BE-B10 | `GET /payment_method/999` | 404
Productos y stock
BE-C01 | `POST /product/` con todos los campos obligatorios, `name: "Alfajor de prueba"`, `size: "Individual"`, `stock: 5` | 201, `reserved_stock: 0`, `available: 5` (queda con ID 5)
BE-C02 | `POST` sin `description` | 422
BE-C03 | `POST` con `stock: -1` | 422
BE-C04 | `POST` repitiendo nombre y tamaño del producto 5 (cualquier combinación de mayúsculas) | 409 "Ya existe ..."
BE-C05 | `PUT /product/5` cambiando la descripción | 200, el stock no cambia
BE-C06 | `POST /product/5/stock` con `quantity: 10` | 200, `stock: 15`
BE-C07 | `POST /product/5/stock` con `quantity: 0` y con `quantity: -3` | 422 en ambos
BE-C08 | `GET /product/999` y `PUT /product/999` | 404
Precio base y precio final
BE-D01 | `GET /product_payment/product/1/prices` | Base 2500. Efectivo, Transferencia y QR: 2500. Débito: 2625. Crédito: 2750
BE-D02 | `GET /product_payment/product/4/prices` (Brownie) | 409 "no tiene precio base cargado"
BE-D03 | `POST /product_payment/` con producto 4 y método 5 (crédito) | 409 (el precio base se carga con un método sin recargo)
BE-D04 | `POST` con producto 1 y método 1 | 409 "El producto ya tiene precio base"
BE-D05 | `POST` con producto 5, método 1, `price: 0` | 422 (mínimo 0.01)
BE-D06 | `POST` con producto 5, método 1, `price: 1000` | 201
BE-D07 | `GET /product_payment/product/5/prices` | Base 1000, débito 1050, crédito 1100
BE-D08 | `POST` con producto 999 | 404
Clientes
BE-E01 | `GET /customer/` | 200, tres clientes, cada uno con su lista `addresses` (Carla con lista vacía)
BE-E02 | `POST /customer/` con `name: "Dario"`, `email: "dario@mail.com"`, `age: 40` | 201 (queda con ID 4, sin direcciones)
BE-E03 | `POST` con `email: "ANA@mail.com"` | 409 "Ya existe un cliente con ese email" (no distingue mayúsculas)
BE-E04 | `POST` con `email: "sin-arroba"` | 422 formato inválido
BE-E05 | `POST` con `age: 200` | 422
BE-E06 | `POST` con `phone: "abc"` | 422 (solo números, espacios, `+`, `-`, paréntesis)
BE-E07 | `POST` con `name` vacío | 422
BE-E08 | `PUT /customer/4` cambiando el apodo | 200
BE-E09 | `PUT /customer/4` con el email de Ana | 409
BE-E10 | `GET /customer/999` | 404
Direcciones de entrega
BE-F01 | `GET /customer_address/customer/1` | 200, una dirección con el campo `country`
BE-F02 | `POST /order/` para el cliente 4 (Dario, sin dirección) con 1 cookie y método 1 | 409 "no tiene dirección registrada"
BE-F03 | `POST /customer_address/` para el cliente 4 con `address: "Calle 10 N 500"` | 201
BE-F04 | `POST /customer_address/` sin `address` | 422
BE-F05 | `POST` con `customer_id: 999` | 404
BE-F06 | `PUT /customer_address/{id}` de Dario cambiando la localidad y enviando otro `customer_id` en el cuerpo | 200, la dirección sigue siendo de Dario
BE-F07 | `GET /customer_address/customer/999` y `GET /customer_address/999` | 404 en ambos
Pedidos, caso feliz
BE-G01 | `POST /order/` cliente 1, método 5 (crédito), ítems: 3 cookies, 1 lemon pie, 1 torta | 201, `state: pending`, `total: 48950`. Líneas: 2750 x 3 = 8250, 9900, 30800. `delivery_addresses` con la dirección de Ana y `customer` con sus datos
BE-G02 | `GET /product/` | Cookie: stock 20 / reservado 3 / disponible 17. Lemon pie: 5 / 1 / 4. Torta: 3 / 1 / 2
BE-G03 | `GET /order/1` | Mismo total y las tres líneas
BE-G04 | `POST /order_detail/1/items` con 2 cookies | 201, cuatro líneas. `GET /order/1`: total 54450, cookie reservado 5
BE-G05 | `DELETE /order_detail/1/items/{id de la línea de 2 cookies}` | Vuelve a tres líneas, total 48950, cookie reservado 3
BE-G06 | `POST /order/` cliente 1, método 1 (efectivo), ítems: cookie x1 y cookie x1 (producto repetido) | 201. Se suman en una sola línea de cantidad 2. Total 5000. Cookie reservado 5
BE-G07 | `PATCH /order/1/state` con `{"state": "confirmed"}` | `confirmed`. Cookie: stock 17, reservado 2. Lemon pie 4 / 0. Torta 2 / 0
BE-G08 | `PATCH /order/2/state` con `{"state": "cancelled"}` | `cancelled`. Cookie reservado 0 y stock sigue en 17 (cancelar no descuenta)
BE-G09 | `POST /product/1/stock` con `quantity: 10` | Cookie stock 27
BE-G10 | `GET /order/` | Los pedidos aparecen del más nuevo al más viejo
BE-G11 | El precio es una foto: `PUT /product_payment/{id del precio de la cookie}` con `payment_method_id: 1`, `price: 3000` y luego `GET /order/1` | Las líneas del pedido 1 siguen con 2750. Volver a poner 2500
BE-G12 | La dirección no es una foto: cambiar el texto de la dirección de Ana y `GET /order/1` | `delivery_addresses` muestra la dirección nueva. Dejarla como estaba
Pedidos, rechazos y estados
BE-H01 | `POST /order/` con cliente 2 (Beto) | 409 "no tiene email registrado"
BE-H02 | `POST /order/` con cliente 3 (Carla) | 409 "no tiene dirección registrada"
BE-H03 | `POST /order/` con cliente 999 | 404
BE-H04 | `POST /order/` con método de pago 999 | 404
BE-H05 | `POST /order/` con un producto 999 | 404
BE-H06 | Cliente 1, ítem cookie x 100 | 409 "Stock insuficiente ... disponible 27"
BE-H07 | Todo o nada: cliente 1, ítems cookie x1 y torta x50 | 409. Después, `GET /product/1` muestra reservado 0 y `GET /order/` no tiene pedido nuevo
BE-H08 | Cliente 1 con el Brownie (producto 4) | 409 "no tiene precio base cargado"
BE-H09 | `POST /order/` con `items: []` | 422
BE-H10 | `POST /order/` con `quantity: 0` y con `quantity: -2` | 422 en ambos
BE-H11 | `PATCH /order/1/state` con `{"state": "pending"}` y con `{"state": "otro"}` | 422 (solo `confirmed` o `cancelled`)
BE-H12 | `PATCH /order/1/state` (confirmado) con `cancelled` y con `confirmed` | 409 "No se puede pasar de ..."
BE-H13 | `PATCH /order/2/state` (cancelado) con `confirmed` | 409
BE-H14 | `POST /order_detail/1/items` con 1 cookie (pedido confirmado) | 409 "solo se modifica si está 'pending'"
BE-H15 | Crear el pedido 3 (cliente 1, método 1, 1 cookie). Luego `DELETE /order_detail/3/items/{id de su única línea}` | 409 "No se puede dejar el pedido vacío"
BE-H16 | `DELETE /order_detail/3/items/{id de una línea del pedido 1}` | 404 (la línea no pertenece a ese pedido)
BE-H17 | `GET /order/999` y `GET /order_detail/999/items` | 404 en ambos
BE-H18 | `PATCH /order/999/state` | 404 
Integridad e historial
BE-I01 | `DELETE /product/1` | 409 (tiene reservas o pedidos asociados)
BE-I02 | `DELETE /customer/1` | 409 "tiene pedidos"
BE-I03 | `DELETE /payment_method/5` | 409 (lo usa el pedido 1)
BE-I04 | `DELETE /customer/4` (Dario, sin pedidos, con una dirección) | 200. Sus direcciones se eliminan con él
BE-I05 | `DELETE /product/5` (con precio base, sin pedidos) | 200. `GET /product_payment/` ya no lista su precio
BE-I06 | `DELETE /product/4` (Brownie, sin pedidos ni reservas) | 200, devuelve el producto eliminado
BE-I07 | `DELETE /customer_address/{id de la única dirección de Ana}` con el pedido 3 pendiente | 409 (única dirección con pedidos pendientes)
BE-I08 | Cancelar el pedido 3 con `PATCH` | Cookie reservado vuelve a 0
BE-I09 | `python check_db.py` | Sin huérfanos, `PRAGMA foreign_key_check` vacío, el reservado de cada producto coincide con la suma de sus líneas pendientes y cada `total` coincide con la suma de sus `subtotal`
BE-I10 | Detener y volver a levantar el backend | Los datos persisten
Buscadores
Preparación: con `PUT /product/{id}` cargar `ingredients: "Harina, cacao, pistacho"` en la torta (3) y `ingredients: "Limón, manteca, pistacho"` en el Lemon pie (2).
BE-J01 | `GET /search/customer?email=ana@mail.com` | 200, Ana con `addresses`, `can_buy: true` y `reason: "Puede comprar"`
BE-J02 | `GET /search/customer?email=ANA@MAIL.COM` | 200, el mismo cliente (no distingue mayúsculas)
BE-J03 | `GET /search/customer?email=carla@mail.com` | 200, `can_buy: false` y el motivo (falta dirección)
BE-J04 | `GET /search/customer?email=nadie@mail.com` | 404 "No hay ningún cliente con ese email”
BE-J05 | `GET /search/customer?email=sin-arroba` | 422
BE-J06 | `GET /search/customer` (sin parámetro) | 422
BE-J07 | `GET /search/product?q=cook` | Un resultado: Crumble cookie
BE-J08 | `GET /search/product?q=COOK` | El mismo resultado (ASCII sin distinguir mayúsculas)
BE-J09 | `GET /search/product?q=torta` | Torta de chocolate y Lemon pie (por su categoría "Tortas")
BE-J10 | `GET /search/product?q=torta choco` | Solo la torta (deben estar las dos palabras)
BE-J11 | `GET /search/product?q=a` | 422 "Escribí al menos 2 letras"
BE-J12 | `GET /search/product?q=100%25` | `total: 0`: el `%` se trata como texto, no como comodín
BE-J13 | `GET /search/product?q=zzzz` | 200, `total: 0`
BE-J14 | `GET /search/ingredient?q=pistacho` | Torta y Lemon pie, con su campo `ingredients`
BE-J15 | `GET /search/ingredient?q=harina manteca` | Ningún producto (ninguno tiene ambas palabras)
BE-J16 | `GET /search/ingredient?q=cacao` | Solo la torta
BE-J17 | Buscar un producto sin precio base o sin stock disponible | Aparece con `sellable: false` y va al final del listado
Pruebas del frontend (series FE)
Preparación: backend levantado, datos del seed, `python run_gui.py`. 
Para las pruebas de ingredientes, cargar ingredientes en la torta y en el Lemon pie desde:
Productos → Catálogo → Editar.
Arranque y navegación
•	FE-A01:  
o	Abrir la aplicación
o	Ventana de 950x600 con menú lateral (Productos, Clientes, Pedidos) y la pantalla Productos activa
•	FE-A02: 
o	Tocar cada botón del menú
o	Cambia la pantalla y el botón activo se resalta en azul
•	FE-A03: 
o	Volver a una pantalla ya visitada
o	Los datos se recargan (si se cambió algo en otra pantalla, se ve reflejado)
•	FE-A04: 
o	Tocar Actualizar  en cada pantalla
o	Recarga todas las pestañas de esa pantalla sin errores
•	FE-A05: 
o	Reducir la ventana al mínimo (800x500)
o	No se rompe el diseño; formularios y listas tienen scroll
•	FE-A06: 
o	Cambiar el tema del sistema (claro/oscuro) y reiniciar
o	Textos y tarjetas se leen bien en ambos modos
 Productos, Catálogo
FE-B01:
Abrir la pestaña Catálogo
Cuatro tarjetas con stock, reservado, disponible y precio base. 
Ejemplo: El Brownie muestra "Sin precio base" y la línea en rojo
FE-B02:
Guardar con nombre vacío
Mensaje rojo "Nombre, descripción, tamaño y categoría son obligatorios."
FE-B03:
Stock inicial `abc`
Mensaje rojo "El stock debe ser un número entero."
FE-B04:
Stock inicial `-3` 
Mensaje rojo "El stock no puede ser negativo."
FE-B05:
Crear un producto válido
Mensaje verde, formulario limpio y la tarjeta nueva en la lista
FE-B06:
Crear el mismo producto otra vez (mismo nombre y tamaño) 
Mensaje rojo con el motivo del backend ("Ya existe ...")
FE-B07:
Tocar Editar en una tarjeta
Formulario completo, botón "Guardar Cambios" en verde, aparece "Cancelar Edición", el campo de stock bloqueado con el valor actual
FE-B08:
Cambiar la descripción y guardar
Mensaje verde, vuelve al modo alta
FE-B09:
Editar y tocar  Cancelar Edición
Formulario vacío y botón Agregar Producto otra vez en azul
FE-B10
En una tarjeta, escribir `5` en la cantidad y tocar + Stock
El stock y el disponible suben 5
FE-B11:
+ Stock con cantidad vacía, `0` o `abc`
No hace nada, sin errores
FE-B12:
Eliminar un producto con pedidos
Pide confirmación; al aceptar:
mensaje rojo del backend ("tiene pedidos asociados" o "unidades reservadas")
FE-B13:
Eliminar  un producto sin pedidos
Pide confirmación:
Al aceptar, desaparece y el mensaje es verde. 
Al cancelar la confirmación, no pasa nada
FE-B14:
Editar un producto y, sin guardar, eliminar otro
El formulario se limpia al eliminar
Productos, Métodos de pago
FE-C01 | Abrir Métodos de pago | Cinco tarjetas con el recargo en porcentaje (0%, 5%, 10%)
FE-C02 | Crear un método con recargo `3` | La tarjeta muestra "Recargo: 3%"
FE-C03 | Editar ese método | El campo de recargo muestra `3` (no `0.03`)
FE-C04 | Recargo `150` | Mensaje rojo "El recargo va de 0 a 100 ..."
FE-C05 | Recargo `abc` | Mensaje rojo de formato inválido
FE-C06 | Recargo con coma (`2,5`) | Se acepta y la tarjeta muestra 2.5%
FE-C07 | Eliminar el método de prueba | Se elimina tras confirmar
FE-C08 | Eliminar "Efectivo" | Mensaje rojo del backend (hay precios o pedidos que lo usan)
Productos, Precios
FE-D01 | En Producto escribir `cookie` y Buscar (o Enter) | Queda elegido "Crumble cookie"; el campo de precio se completa con su precio base y a la derecha aparece la lista de precios finales
FE-D02 | Verificar la lista de la derecha | Efectivo, Transferencia y QR: $2.500. Débito: $2.625. Crédito: $2.750
FE-D03 | En Método escribir `cred` | "Sin resultados": el crédito tiene recargo y no se ofrece para el precio base
FE-D04 | Dejar el método vacío y Buscar | Aparecen solo los métodos sin recargo (Efectivo, Transferencia, QR)
FE-D05 | Buscar un producto con varios resultados (por ejemplo `a`) | Botones para elegir; el clic deja el producto elegido
FE-D06 | Guardar sin elegir producto o método | Mensaje rojo "Buscá y elegí un producto y un método sin recargo."
FE-D07 | Precio `abc` y precio `0` | Mensajes rojos ("El precio debe ser un número." / "al menos 0.01")
FE-D08 | Elegir el Brownie, método Efectivo, precio `3000` y guardar | "Precio base guardado."; la lista muestra débito $3.150 y crédito $3.300
FE-D09 | Entrar a Catálogo | El Brownie ya no está en rojo y muestra su precio base
FE-D10 | Producto con precio ya cargado: cambiar el valor y guardar | Se actualiza, no se duplica
Clientes
FE-E01 | Abrir Clientes | Ana en verde "Puede comprar"; Beto en rojo "Falta email"; Carla en rojo "Falta dirección"
FE-E02 | Guardar sin nombre | Mensaje rojo "El nombre es obligatorio."
FE-E03 | Email sin formato válido | Mensaje rojo "El email no tiene un formato válido."
FE-E04 | Edad `abc` o `200` | Mensaje rojo "La edad debe ser un número entre 0 y 120."
FE-E05 | Likes `abc` | Mensaje rojo "Los likes deben ser un número entero."
FE-E06 | Crear un cliente con el email de Ana | Mensaje rojo "Ya existe un cliente con ese email"
FE-E07 | Editar a Beto y agregarle un email | La tarjeta pasa a verde "Puede comprar"
FE-E08 | Editar un cliente y revisar el campo likes | Conserva su valor (no se pisa a 0)
FE-E09 | Eliminar a Ana | Pide confirmación; al aceptar, mensaje rojo "tiene pedidos"
FE-E10 | Eliminar un cliente sin pedidos | Se elimina junto con sus direcciones
FE-E11 | Tocar Direcciones en la tarjeta de Carla | Salta a la pestaña Direcciones con Carla elegida
Direcciones
FE-F01 | Buscar `ana@mail.com` y Enter | "Elegido: ..." y a la derecha la lista de sus direcciones
FE-F02 | Buscar un email inexistente | Mensaje rojo "No hay ningún cliente con ese email"
FE-F03 | Buscar `sin-arroba` | Mensaje rojo de formato
FE-F04 | Agregar una dirección sin completar el campo obligatorio | Mensaje rojo "La dirección es obligatoria."
FE-F05 | Sin elegir cliente, intentar guardar | Mensaje rojo "Buscá y elegí un cliente por email."
FE-F06 | Agregar una dirección a Carla | Mensaje verde. En la pestaña Clientes, Carla pasa a "Puede comprar"
FE-F07 | Tocar Editar en una dirección | Formulario completo, buscador de cliente bloqueado, botón "Guardar Cambios"
FE-F08 | Tocar Cancelar Edición | Se desbloquea el buscador y el formulario queda vacío
FE-F09 | Eliminar una dirección | Pide confirmación; se elimina; la lista se actualiza
FE-F10 | Eliminar la única dirección de un cliente con pedidos pendientes | Mensaje rojo del backend
FE-F11 | Buscar un cliente sin direcciones | La lista muestra "Este cliente no tiene direcciones: no se le puede vender.”
Pedidos, Nuevo pedido
FE-G01 | Abrir Pedidos → Nuevo pedido | Cajas numeradas: cliente, método de pago, producto, ingrediente; carrito vacío y total $0,00
FE-G02 | Crear sin cliente | Mensaje rojo "Buscá al cliente por email."
FE-G03 | Con cliente pero sin método | Mensaje rojo "Buscá y elegí un método de pago."
FE-G04 | Con cliente y método pero carrito vacío | Mensaje rojo "El carrito está vacío."
FE-G05 | Cliente `ana@mail.com` | "Elegido: #1 Ana Pérez - ana@mail.com"
FE-G06 | Cliente `carla@mail.com` | Rechazado con el motivo y "No se le puede vender."; no queda elegido 
FE-G07 | Método vacío y Buscar | Aparecen los cinco métodos como botones
FE-G08 | Método `credito` (sin tilde) | Queda elegido "Tarjeta de crédito (+10%)"
FE-G09 | Producto `cookie` | Un solo resultado: va directo al carrito
FE-G10 | Producto `torta` | Varios botones; el clic agrega el elegido al carrito
FE-G11 | Sumar 3 cookies, 1 lemon pie y 1 torta grande con crédito | Total estimado $48.950,00
FE-G12 | Cambiar el método a Efectivo | El total baja a $44.500,00
FE-G13 | Usar + y - en una línea | Cambian la cantidad y el total; llegar a 0 quita la línea
FE-G14 | Pasar el stock disponible con + | Mensaje rojo "Disponible: N." y no sube
FE-G15 | Buscar `a` en producto | Mensaje rojo "Escribí al menos 2 letras."
FE-G16 | Buscar un texto sin resultados | Mensaje rojo "Sin resultados con precio base y stock."
FE-G17 | Producto sin precio base o sin stock | No aparece entre las opciones
FE-G18 | Crear Pedido con todo completo | Mensaje verde "Pedido #N creado. Total: ...", formulario y carrito limpios
FE-G19 | Crear un pedido cuyo stock cambió entre tanto (por ejemplo, otro pedido lo consumió) | Mensaje rojo del backend con el disponible real
Pedidos, lista
FE-H01 | Abrir la pestaña Pedidos | Una tarjeta por pedido, el más nuevo primero, con estado, total, cliente, dirección de entrega e ítems con su precio
FE-H02 | Revisar los colores | Pendiente en celeste, Confirmado en verde, Cancelado en rojo
FE-H03 | Pedido pendiente con varias líneas | Cada línea tiene Quitar; además hay buscador, cantidad, Agregar ítem, Confirmar y Cancelar
FE-H04 | Pedido pendiente con una sola línea | La línea no muestra Quitar
FE-H05 | Agregar ítem: buscar `cookie`, cantidad 2, Agregar ítem | Mensaje verde, la línea aparece y el total sube
FE-H06 | Agregar ítem sin elegir producto | Mensaje rojo "Buscá y elegí un producto primero."
FE-H07 | Agregar ítem con cantidad superior al stock | Mensaje rojo del backend con el disponible
FE-H08 | Quitar una línea | Desaparece y el total baja
FE-H09 | Confirmar | Pide confirmación (aclara que descuenta stock); el pedido pasa a Confirmado y ya no tiene botones de edición
FE-H10 | Cancelar | Pide confirmación; pasa a Cancelado
FE-H11 | Pedidos confirmados y cancelados | Son de solo lectura: sin Quitar, buscador ni botones
FE-H12 | Abrir Productos → Catálogo después de confirmar | El stock bajó y el reservado se liberó
FE-H13 | Abrir Productos → Catálogo después de cancelar | El reservado se liberó y el stock físico no cambió
FE-H14 | Con la lista vacía (base limpia) | Mensaje "No hay pedidos registrados."
Buscadores en la interfaz
FE-I01 | Cliente: escribir el email y apretar Enter (sin tocar el botón) | Busca igual que con el botón
FE-I02 | Cliente en mayúsculas (`ANA@MAIL.COM`) | Lo encuentra
FE-I03 | Ingrediente `pistacho` en Nuevo pedido | Botones con la torta y el Lemon pie, cada uno con una segunda línea "Ingredientes: ..."
FE-I04 | Ingrediente con un solo producto coincidente (`cacao`) | Va directo al carrito
FE-I05 | Ingrediente `harina manteca` | "Sin resultados" si ningún producto tiene ambas palabras
FE-I06 | En un pedido pendiente, cambiar el selector a Ingrediente y buscar `pistacho` | Muestra los productos con sus ingredientes; al elegir, queda "Elegido: ..."
FE-I07 | Buscar con texto que contenga `%` | Se trata como texto común (sin resultados) y no devuelve todo el catálogo
FE-I08 | Buscar `limon` (sin tilde) | No encuentra "Limón" (limitación conocida, ver sección 12.8)
FE-I09 | Búsqueda con más de 8 coincidencias | La GUI muestra hasta 8 botones
Resiliencia y mensajes de error
FE-J01 | Detener el backend y tocar Actualizar | Mensaje rojo "No se pudo conectar con el servidor. ¿Está levantado el backend?"; la aplicación no se cierra
FE-J02 | Con el backend apagado, intentar crear un producto o un pedido | Mensaje rojo claro, sin pantallas de error
FE-J03 | Con el backend apagado, abrir la pantalla Pedidos | El error se ve en las dos pestañas (Nuevo pedido y Pedidos)
FE-J04 | Volver a levantar el backend y tocar Actualizar | Se recupera y muestra los datos
FE-J05 | Provocar cualquier error de negocio | El mensaje mostrado es el del backend, en español y con el motivo
FE-J06 | Revisar la terminal de `run_gui.py` durante las pruebas | Sin `Traceback` ni `Exception in Tkinter callback`
Consistencia entre pantallas
FE-K01 | Crear un cliente en Clientes y buscarlo por email en Pedidos | Lo encuentra
FE-K02 | Cargar el precio base de un producto en Precios y buscarlo en Nuevo pedido | Aparece como vendible
FE-K03 | Reponer stock en el Catálogo y revisar el disponible en el buscador de pedido | Refleja el nuevo disponible
FE-K04 | Cambiar la dirección de Ana y mirar un pedido viejo | Muestra la dirección nueva (la dirección se lee del cliente)
FE-K05 | Cambiar el precio base y mirar un pedido viejo | El pedido conserva el precio original (el precio es una foto)
Prueba de end to end
Simula un día de trabajo. Se parte de la base limpia, solo con los métodos de pago cargados.
1. Productos → Catálogo: crear "Cookie de pistacho" (Individual, categoría Cookies, ingredientes "Harina, manteca, pistacho", stock 12) y "Torta de limón" (Grande, categoría Tortas, stock 2).
2. Productos → Precios: cargar $2.800 para la cookie y $26.000 para la torta con Efectivo. Verificar la lista de precios finales (débito +5%, crédito +10%).
3. Clientes: crear a "Lucía" con email y sin dirección. Confirmar la marca roja "Falta dirección".
4. Clientes → Direcciones: buscar a Lucía por email y cargarle una dirección. La marca pasa a verde.
5. Pedidos → Nuevo pedido: buscar a Lucía, elegir Tarjeta de crédito, buscar el ingrediente `pistacho` y elegir la cookie, sumar 3 unidades y buscar la torta por `torta`. Verificar el total estimado y crear el pedido.
6. Pedidos → Pedidos: el pedido aparece pendiente con la dirección de Lucía. Agregar una cookie más y confirmar que el total sube.
7. Productos → Catálogo: la cookie muestra stock 12, reservado 4, disponible 8.
8. Pedidos: confirmar el pedido. En el Catálogo, la cookie queda con stock 8 y reservado 0.
9. Crear un segundo pedido pidiendo más torta de la disponible: debe rechazarse con el disponible real y no quedar nada reservado.
10. Crear un pedido válido y cancelarlo: el stock físico no cambia y el reservado se libera.
11. Intentar eliminar a Lucía y a la cookie: ambos se rechazan por tener pedidos.
12. Ejecutar `python check_db.py`: sin huérfanos y con reservas y totales consistentes.
Registro de resultados y criterio de aceptación
Para cada caso se anota ID, resultado obtenido y si coincide con el esperado. Plantilla:
Criterios para dar una versión por aprobada:
- Pasan todos los casos de las series BE-G, BE-H y BE-I (reglas de negocio e integridad).
- No quedan datos huérfanos ni reservas inconsistentes en `check_db.py`.
- Ninguna acción de la interfaz termina en pantalla de error o `Traceback`.
- Cada rechazo de negocio muestra un mensaje legible en español.
- Los casos marcados como "limitación conocida" se aceptan siempre que estén documentados.

Al reportar una falla, incluir: ID del caso, pasos, resultado esperado, resultado obtenido, el Code y el Response body de Swagger o la captura de la GUI y, si es un 500, el último `Traceback` de la terminal del backend.
Diagnóstico rápido
•	`python -c "import main"`: Verifica que todos los imports del backend cargan sin levantar el servidor
•	`python check_db.py`: Muestra productos, pedidos, líneas, huérfanos y el chequeo de claves foráneas (solo lectura)
•	`/openapi.json`: Confirma qué rutas están realmente registradas
•	Terminal del backend: Cada request queda registrado; un 500 trae el `Traceback`
•	Terminal de `run_gui.py`: Muestra las excepciones de la interfaz
Problemas frecuentes
•	`ConnectionError` en la GUI o el seed: Backend apagado o puerto distinto
•	404 en todo desde la GUI | `API_BASE_URL` termina en `/` (queda `//product/`)
•	`no such column`: Base vieja: borrar `pasteleria.db`
•	`ImportError ... from 'app.views'`: Ruta vieja que importa de `app.views`; importar del archivo del schema
•	500 con `AttributeError`: Falta un método en un modelo
•	500 con `ResponseValidationError`: El schema no coincide con lo que devuelve el controller
•	`TypeError: 'CTkLabel' object is not callable`: Método propio llamado `_label` en un `CTkScrollableFrame`
•	La lista de pedidos aparece vacía: `refresh()` falla antes de dibujar; mirar la terminal de la GUI
•	Error al activar el `.venv`: Política de ejecución de PowerShell (ver sección 2)
Roadmap de evolución (ideas, sin desarrollo)
Ideas para hacer crecer el sistema. 
Estas Ideas son descriptivas: no están implementadas ni diseñadas. Cada una indica el valor que aporta y de qué depende.
Solidez y calidad
Objetivo: que lo que ya existe sea confiable y fácil de mantener.
•	Tests automáticos: Pasar las series BE de la sección 13 a pruebas automáticas que corran con un solo comando y usen una base temporal
•	Búsqueda sin tildes: Que `limon` encuentre "Limón" y que el buscador tolere diferencias de escritura
•	Mensajes limpios: Quitar los sufijos de depuración de los errores y unificar el vocabulario de la interfaz
•	Registro de actividad (logs): Guardar en archivo quién hizo qué y cuándo: pedidos creados, cambios de estado, bajas
•	Migraciones de base: Un mecanismo versionado para cambiar el esquema sin borrar la baseCopias de seguridad: Respaldo automático y periódico de la base, con opción de restaurar
•	Configuración externa: Mover puerto, URL y nombre de la base a un archivo de configuración o variables de entorno
Operación diaria de la pastelería
Objetivo: cubrir cómo se trabaja realmente en la pastelería y en las entregas.
•	Estados de pedido ampliados: Sumar etapas como en preparación, listo para entregar, entregado y devuelto, manteniendo las reglas de stock
•	Fecha y franja de entrega: Que cada pedido tenga día y horario comprometidos, con aviso de los vencidos
•	Calendario de entregas: Vista por día o semana con los pedidos a entregar
•	Retiro o delivery: Elegir si el pedido se retira o se envía, y con cuál de las direcciones del cliente
•	Costo de envío: Tarifa según zona o distancia, sumada al total
•	Señas y pagos parciales: Registrar una seña al encargar y el saldo al entregar
•	Edición de pedidos: Modificar nota, método de pago o cantidades de un pedido pendiente
•	Motivo de cancelación: Pedir y guardar la razón al cancelar
•	Pedidos personalizados: Campos para dedicatoria, decoración, alergias y fotos de referencia
•	Alertas de stock bajo: Aviso cuando un producto baja de un mínimo definido
•	Producción diaria: Registrar lo producido cada día y sumarlo al stock en un solo paso
Gestión del negocio
Objetivo: mejorar la toma de decisiones con información.

•	Recetas e insumos: Definir qué ingredientes y cantidades lleva cada producto, y descontar insumos al producir
•	Costos y márgenes: Costo por producto y ganancia por venta
•	Proveedores y compras: Registrar compras de insumos y su costo
•	Reportes de ventas: Ventas por día, producto, método de pago y cliente; productos más y menos vendidos
•	Tablero de control: Pantalla con indicadores clave: ventas del mes, pedidos pendientes, stock crítico
•	Exportación: Descargar listados y reportes en CSV o PDF
•	Historial por cliente: Ver todos los pedidos de un cliente, su gasto total y su producto favorito
•	Fidelización: Aprovechar el campo de *likes* y el historial para puntos, descuentos o beneficios
•	Fechas especiales: Recordatorio de cumpleaños de clientes para ofrecer tortas
•	Promociones y combos: Descuentos por cantidad, packs (por ejemplo 6 cookies) y cupones
•	Precios por vigencia: Listas de precios con fecha de inicio y fin, y programar aumentos
Canales y comunicación
Objetivo: vender y comunicarse donde están los clientes.
•	Catálogo online: Página pública con productos, fotos, precios e ingredientes
•	Pedidos desde la web: Que el cliente arme su carrito y cree el pedido solo
•	Integración con WhatsApp e Instagram: Generar mensajes de confirmación y recibir encargos desde esos canales
•	Cobros online: Integrar Mercado Pago para links de pago y confirmación automática
•	Notificaciones al cliente: Avisos de pedido recibido, listo y en camino, por email o mensaje
•	Comanda y ticket: Imprimir la orden de producción y el comprobante del pedido
•	Facturación electrónica: Emitir comprobantes fiscales según la normativa vigente de ARCA
•	Fotos de productos: Imágenes en tarjetas y buscadores (ya anticipado en las notas de clase) 
Mejoras de interfaz
•	Filtros y orden en listas: Filtrar pedidos por estado, fecha o cliente; ordenar productos por nombre, stock o precio
•	Autocompletado: Sugerir resultados mientras se escribe, sin apretar Buscar
•	Atajos de teclado: Moverse entre pantallas, crear y confirmar sin usar el mouse
•	Paginación: Mostrar los resultados en páginas cuando hay muchos
•	Edición de pedido en pantalla: Cambiar cantidades directamente en las líneas
•	Preferencias guardadas: Recordar tema, tamaño de ventana y última pantalla
•	Ayuda contextual: Textos de ayuda y recorrido guiado para usuarios nuevos
•	Accesibilidad: Contraste, tamaños de letra ajustables y navegación por teclado completa
•	Multiidioma: Textos de la interfaz traducibles
Plataforma y escalabilidad
•	Usuarios y roles: Inicio de sesión con perfiles (dueño, vendedor, obrador) y permisos distintos
•	Base de datos mayor: Migrar de SQLite a un motor de servidor cuando haya varios usuarios simultáneos
•	Versionado de la API: Prefijo de versión para no romper a quienes la consuman
•	Contenedores: Empaquetar backend y base para instalarlos igual en cualquier equipo
•	Ejecutable de escritorio: Distribuir la GUI como programa instalable, sin pedir Python
•	Aplicación web o móvil: Reemplazar o complementar la GUI de escritorio
•	Varias sucursales: Stock, precios y pedidos por local
•	Modo sin conexión: Trabajar sin internet y sincronizar después
Priorización sugerida
1.	Tests automáticos, copias de seguridad, búsqueda sin tildes, mensajes limpios, alertas de stock bajo, filtros en listas
2.	Estados ampliados, fecha de entrega, calendario, retiro o delivery, reportes de ventas, exportación
3.	Historial y fidelización de clientes, comanda impresa, WhatsApp, fotos de productos, tablero de control
4.	Recetas y costos, señas, facturación, cobros online, catálogo web, usuarios y roles
5.	Base de servidor, aplicación web o móvil, varias sucursales, modo sin conexión
Dependencias entre ideas
Costos y márgenes necesitan recetas e insumos, y estos a su vez producción diaria.
Pedidos desde la web  y cobros online necesitan catálogo online y usuarios y roles.
Señas y pagos parciales conviene resolverlos antes de la facturación electrónica.
Calendario de entregas requiere fecha y franja de entrega.
Varias sucursales conviene abordarlas junto con una base de datos de servidor.
Notificaciones al cliente funcionan mejor con estados de pedido ampliados.
Relevamiento del Roadmap evolutivo de la Solución
Para realizar un relevamiento algunas preguntas que deben estar incluidas son preguntar:
¿Cuántos pedidos por día se manejan hoy y cuántos se esperan en un año?
¿Quiénes usan el sistema: una persona o varias a la vez?
¿La mayor parte de los pedidos llega por WhatsApp, Instagram, local o web?
¿Se trabaja con encargos a medida (tortas personalizadas) o con productos de vitrina?
¿Qué punto de dolor diario sería lo más valioso resolver primero: stock, entregas, cobros o costos?
¿Hay obligación de facturar electrónicamente?
¿Se planea abrir más de un local?
