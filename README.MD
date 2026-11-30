# Pastelería Mordere

Sistema de gestión para una pastelería: catálogo con stock, métodos de pago con recargo, clientes con direcciones de entrega y pedidos con estados.

- **Backend**: API REST con FastAPI + SQLite.
- **Frontend**: aplicación de escritorio con CustomTkinter que consume la API por HTTP.
- El backend y el frontend son **dos procesos separados**.
- Primero se levanta el backend y se testea con <http://127.0.0.1:8000/docs>.
- Luego se prueba la GUI.

---

## 1. Requisitos

- **Python**: 3.10 o superior (probado con 3.13).
- **Git**: cualquiera reciente.
- **pip**: incluido con Python.
- **Pydantic v2**: el código usa `model_dump()` y `min_length` en listas.

---

## 2. Instalación

### 2.1 Crear el entorno virtual (`.venv`)

En PowerShell:

1. Ir a la carpeta del proyecto:

```powershell
cd "C:\Users\Eduardo\Mi unidad (edwcrz@gmail.com)\edwcrzdev\PythonProjects\Tecno3F\Tecno3fPythonIntermTPFinal"
```

2. Crear el entorno virtual:

```powershell
python -m venv .venv
```

3. Activarlo:

```powershell
.venv\Scripts\Activate.ps1
```

### 2.2 Instalar las librerías

- **Opción A**: instalar desde `requirements.txt`.

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

- **Opción B**: se decidió instalar cada librería a mano para familiarizarse con ellas.

```powershell
pip install fastapi "uvicorn[standard]" pydantic requests customtkinter
```

### 2.3 Generar o actualizar `requirements.txt` (freeze)

- **Cuándo**: por cada actualización de librerías se llevan las dependencias actualizadas a `requirements.txt` y se hace commit del archivo.
- **Cómo**: con el entorno activo y todo instalado:

```powershell
pip freeze > requirements.txt
```

- **Verificar lo instalado**:

```powershell
pip list
```

---

## 3. Librerías

### 3.1 Librerías instaladas

- **FastAPI**: framework para la gestión de la API: rutas, validación y `/docs` (genera un Swagger automático sin intervención).
- **Uvicorn**: servidor local que ejecuta la app FastAPI.
- **pydantic (v2)**: schemas de validación de entrada y salida (`BaseModel`, `Field`).
- **requests**: cliente HTTP de la GUI y del `seed.py`.
- **customtkinter**: interfaz gráfica (GUI) que opera como aplicación de escritorio.

### 3.2 Librerías estándar (no se instalan)

- **sqlite3**: base de datos `pasteleria.db`.
- **contextlib**: `asynccontextmanager` (lifespan) y `contextmanager` (transacciones).
- **re**: validación de email y teléfono.
- **typing**: anotaciones de tipos (`Optional`, `Dict`, `List`, `Callable`, `Tuple`).
- **tkinter**: `messagebox` para confirmaciones.
- **unicodedata**: normalización de texto en búsquedas locales.

---

## 4. Ejecución

Se utilizan **dos terminales**, ambas con el entorno `.venv` activo y posicionadas en la raíz del proyecto.

### 4.1 Terminal 1: backend (queda corriendo)

```powershell
python main.py
```

- Al arrancar crea `pasteleria.db` y las tablas.
- Documentación interactiva: <http://127.0.0.1:8000/docs>

### 4.2 Terminal 2: datos de ejemplo y GUI

- **Datos de ejemplo** (una sola vez):

```powershell
python seed.py
```

- **Interfaz gráfica**:

```powershell
python run_gui.py
```

### 4.3 Reiniciar la base de cero

1. Detener el backend (`Ctrl+C`).
2. Borrar la base `pasteleria.db`.
3. Volver a correr `python main.py`, luego `python seed.py` y luego `python run_gui.py`.

### 4.4 Puerto

El puerto TCP **8000** debe coincidir en tres lugares:

- **`main.py`**: `uvicorn.run(..., port=8000)`.
- **`seed.py`**: `BASE_URL`.
- **`frontend/config.py`**: `API_BASE_URL` (es importante que **no** tenga barra final, para no perder tiempo con errores).

---

## 5. Git y `.gitignore`

### 5.1 Inicializar el repositorio

```powershell
git init
git add .
git commit -m "Primer commit de la aplicación de la pastelería"
```

### 5.2 GitHub

```powershell
git branch -M main
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin main
```

### 5.3 Operatoria de flujo diario

```powershell
git status
git add .
git commit -m "Descripción del cambio"
git push
```

### 5.4 `.gitignore`

Debe incluir todo lo efímero:

```gitignore
# Entorno virtual
.venv/
.env/

# Python
__pycache__/
*.pyc
*.pyd
*.egg-info/
.pytest_cache/

# Base de datos local (se regenera con main.py + seed.py)
*.db

# Editor / sistema
.vscode/
.idea/
.DS_Store
Thumbs.db

# Logs
*.log
```

#### Si `.venv` o `pasteleria.db` ya estaban en el repositorio

En este caso se habían agregado antes de crear el `.gitignore`. Se resuelve con:

```powershell
git rm -r --cached .venv
git rm --cached pasteleria.db
git commit -m "Quitar entorno y base del repositorio"
```

#### Google Drive

- **Problema**: si el proyecto vive en una carpeta sincronizada, el `.venv` genera miles de archivos y puede dejar versiones viejas o en conflicto.
- **Recomendación**: trabajar en una carpeta local fuera de Drive.

---

## 6. Estructura del proyecto

```
proyecto/
├── main.py             # Levanta la API (FastAPI + uvicorn)
├── run_gui.py          # Levanta la interfaz de escritorio
├── seed.py             # Carga de datos de ejemplo vía API
├── check_db.py         # Diagnóstico de la base (solo lectura)
├── requirements.txt
├── .gitignore
├── README.md
├── app/                # BACKEND
│   ├── database.py     # Conexión SQLite e init_db()
│   ├── models/         # Solo SQL
│   ├── controllers/    # Reglas de negocio y transacciones
│   ├── routes/         # Endpoints finitos
│   └── views/          # Schemas Pydantic
└── frontend/           # FRONTEND
    ├── app.py          # Ventana principal (sidebar + vistas)
    ├── config.py       # URL de la API, tema y colores
    ├── services/       # Acceso HTTP, un servicio por pantalla
    ├── components/     # Formularios, tarjetas, sidebar, helpers
    └── views/          # Pantallas: Productos, Clientes, Pedidos
```

- Todas las carpetas llevan un `__init__.py`.
- `app/views/__init__.py` debe estar **vacío**.

---

## 7. Arquitectura del backend

Flujo de una petición:

```
Request → Route → Controller → Model → SQLite
```

### 7.1 Capas

- **Route**: recibe, valida con el schema, delega y responde.
- **Controller**: reglas de negocio, validaciones, `commit` y `rollback`.
- **Model**: consultas SQL parametrizadas.
- **Schema**: forma de entrada y salida (Pydantic).

### 7.2 Modelo de datos

- **`product`**: catálogo, stock físico y `reserved_stock`.
- **`payment_method`**: método de pago y `overload` (recargo como fracción: 0.10 = 10%).
- **`product_payment`**: precio base de un producto (un solo precio por producto).
- **`customer`**: datos del cliente.
- **`customer_address`**: direcciones de entrega (una o varias por cliente).
- **`orders`**: cabecera del pedido: estado, método de pago y total.
- **`order_detail`**: líneas del pedido: `quantity`, `unit_price` y `subtotal`.

### 7.3 Reglas de negocio

- **Sin stock no se vende**: disponible = `stock - reserved_stock`.
- **Cliente apto para comprar**: debe existir, tener email y al menos una dirección.
- **Precio final**: precio base × (1 + `overload`). Efectivo, transferencia y QR: 0%. Débito: 5%. Crédito: 10%.
- **El precio es una foto**: `unit_price`, `subtotal` y `total` se guardan al momento de la compra y no cambian si el precio sube después.
- **La dirección no se copia al pedido**: se lee del cliente.
- **Estados**: `pending → confirmed` y `pending → cancelled`. Los estados finales no retroceden.
  - **Pending**: reserva stock.
  - **Confirmed**: descuenta stock físico y libera la reserva.
  - **Cancelled**: libera la reserva.
- **Crear un pedido es todo o nada**: si un ítem falla se hace `rollback`, sin pedido ni reservas a medias.
- **No se borra el historial**: un producto o cliente con pedidos no se elimina (409).
- **El stock solo cambia** por reposición (`POST /product/{id}/stock`) o por pedidos.

---

## 8. Métodos principales

### 8.1 Models (`app/models/`)

Todos reciben una `sqlite3.Connection` y usan parámetros `?`.

- **ProductModel**: `get_all`, `get_by_id`, `exists_name_size`, `search_like`, `create`, `update`, `reserve_stock`, `confirm_reserved_stock`, `release_reserved_stock`, `increase_stock`, `delete`.
- **PaymentMethodModel**: `get_all`, `get_by_id`, `exists_name`, `create`, `update`, `delete`.
- **ProductPaymentModel**: `get_all`, `get_by_id`, `get_by_product`, `get_by_product_and_payment`, `delete_by_product`, `count_by_method`, `create`, `update`, `delete`.
- **CustomerModel**: `get_all`, `get_by_id`, `get_by_email`, `create`, `update`, `delete`.
- **CustomerAddressModel**: `get_all`, `get_by_id`, `get_by_customer`, `count_by_customer`, `delete_by_customer`, `create`, `update`, `delete`.
- **OrderModel**: `get_all`, `get_by_id`, `create`, `update_state`, `update_total`, `count_by_customer`, `count_pending_by_customer`, `get_payment_method`, `get_base_price`.
- **OrderDetailModel**: `get_all`, `get_by_id`, `get_by_order`, `count_by_product`, `create`, `delete`.

### 8.2 Controllers (`app/controllers/`)

- **common_controller**: `not_found`, `conflict`, `invalid`, `required_text`, `optional_text`, `positive_int`, `non_negative_int`, `transaction` (context manager: commit y rollback).
- **ProductController**: `get_all`, `get`, `create`, `update`, `add_stock`, `delete`.
- **PaymentMethodController**: `get_all`, `get`, `create`, `update`, `delete`.
- **ProductPaymentController**: `get_all`, `get`, `create`, `update`, `delete`, `price_list`.
- **CustomerController**: `get_all`, `get`, `create`, `update`, `delete`, `validate_can_buy`.
- **CustomerAddressController**: `list_by_customer`, `get`, `create`, `update`, `delete`.
- **OrderController**: `get_all`, `get`, `create`, `change_state`.
- **OrderDetailController**: `list_by_order`, `get`, `add_item`, `remove_item`, `add_line`.
- **SearchController**: `customer_by_email`, `products`, `ingredient`.

---

## 9. Endpoints

### 9.1 Códigos de respuesta

- **200 / 201**: operación correcta / recurso creado.
- **404**: el recurso no existe.
- **409**: conflicto de negocio (sin stock, duplicado, estado inválido, datos asociados).
- **422**: dato inválido.
- **500**: error interno (ver el traceback en la terminal del backend).

### 9.2 Lista de endpoints

- **Product**:
  - `GET /product/`
  - `GET /product/{id}`
  - `POST /product/`
  - `PUT /product/{id}`
  - `POST /product/{id}/stock`
  - `DELETE /product/{id}`
- **Payment Method**:
  - `GET /payment_method/`
  - `GET /payment_method/{id}`
  - `POST /payment_method/`
  - `PUT /payment_method/{id}`
  - `DELETE /payment_method/{id}`
- **Product Payment**:
  - `GET /product_payment/`
  - `GET /product_payment/product/{id}/prices`
  - `GET /product_payment/{id}`
  - `POST /product_payment/`
  - `PUT /product_payment/{id}`
  - `DELETE /product_payment/{id}`
- **Customer**:
  - `GET /customer/`
  - `GET /customer/{id}`
  - `POST /customer/`
  - `PUT /customer/{id}`
  - `DELETE /customer/{id}`
- **Customer Address**:
  - `GET /customer_address/customer/{customer_id}`
  - `GET /customer_address/{id}`
  - `POST /customer_address/`
  - `PUT /customer_address/{id}`
  - `DELETE /customer_address/{id}`
- **Order**:
  - `GET /order/`
  - `GET /order/{id}`
  - `POST /order/`
  - `PATCH /order/{id}/state`
- **Order Detail**:
  - `GET /order_detail/{order_id}/items`
  - `POST /order_detail/{order_id}/items`
  - `DELETE /order_detail/{order_id}/items/{order_detail_id}`
- **Search**:
  - `GET /search/customer?email=` (exacta)
  - `GET /search/product?q=` (`%texto%`)
  - `GET /search/ingredient?q=` (`%texto%`)

### 9.3 Tipos de búsqueda

- **Exacta**: cliente por email, `WHERE lower(email) = lower(?)`.
- **Enmascarada**: producto e ingrediente, `WHERE campo LIKE '%texto%'` (con varias palabras, deben estar todas).

`LIKE` ignora mayúsculas solo en letras ASCII: `limon` no encuentra `Limón`. El detalle completo de los tres buscadores está en la sección 12.

---

## 10. Arquitectura del frontend

### 10.1 Pantallas

La interfaz se organiza en **tres pantallas**, cada una agrupa tablas del backend:

- **Productos**: servicio `ProductService`; tablas `product`, `payment_method` y `product_payment`; pestañas Catálogo, Métodos de pago y Precios.
- **Clientes**: servicio `CustomerService`; tablas `customer` y `customer_address`; pestañas Clientes y Direcciones.
- **Pedidos**: servicio `OrderService`; tablas `orders` y `order_detail`; pestañas Nuevo pedido y Pedidos.

### 10.2 Piezas

- **`config.py`**: `API_BASE_URL`, tamaño de ventana, tema y diccionario `COLORS`.
- **`services/api_client.py`**: único punto HTTP; `request()` devuelve `(datos, error)` con el `detail` del backend.
- **`services/*_service.py`**: métodos estáticos por pantalla, más `SearchService`.
- **`components/forms.py`**: `ProductForm`, `PaymentMethodForm`, `PriceForm`, `CustomerForm`, `AddressForm`, `OrderForm`.
- **`components/cards.py`**: `ProductCard`, `PaymentMethodCard`, `CustomerCard`, `AddressCard`, `OrderCard`.
- **`components/search_helpers.py`**: `say`, `clear_options`, `show_options`, `filter_local`, `label_*`.
- **`components/sidebar.py`**: menú lateral y botón activo.
- **`views/base_view.py`**: clase base con `refresh()`.
- **`views/*_view.py`**: pantallas que ensamblan formulario, tarjetas y servicio.

### 10.3 Convenciones

- Todo método de servicio devuelve `(resultado, error)`; si `error` no es `None`, la vista lo muestra.
- Cada vista implementa `refresh()`, que `app.py` llama al mostrarla. **No se cargan datos en el constructor.**
- Los widgets no usan nombres que empiecen con `_` que choquen con atributos internos de `CTkScrollableFrame` (por ejemplo `_label`).
- El recargo se escribe en % en el formulario (`10`) y viaja como fracción (`0.10`).

---

## 11. Guía de uso y lineamientos UX del frontend

### 11.1 Estructura general de la ventana

- **Menú lateral (izquierda)**: tres botones, *Productos*, *Clientes* y *Pedidos*. El botón de la pantalla activa se resalta en azul.
- **Zona de contenido (derecha)**: cambia según el botón elegido. Cada vez que se entra a una pantalla se recargan los datos desde la API (`refresh()`), así que siempre se ve el estado actual.
- **Barra superior de cada pantalla**: título y botón **Actualizar**, que recarga todas las pestañas de esa pantalla.
- **Pestañas**: cada pantalla agrupa sus tablas relacionadas en pestañas (ver sección 10).
- **Tamaño**: ventana inicial de 950x600, mínimo 800x500. Si el contenido no entra, las listas y formularios tienen scroll.
- **Tema**: sigue el modo claro u oscuro del sistema operativo.

### 11.2 Patrón de cada pestaña

Todas las pestañas de gestión usan el mismo diseño de dos columnas:

- **Izquierda**: formulario de alta o edición.
- **Derecha**: lista de tarjetas con los registros y sus botones.

Esto se repite en Catálogo, Métodos de pago, Precios, Clientes y Direcciones para que el usuario aprenda un solo patrón.

### 11.3 Lineamientos de interacción

#### Alta y edición

1. Los campos obligatorios están indicados en el texto de ayuda (por ejemplo, "Nombre (obligatorio)").
2. Para **editar** se toca **Editar** en la tarjeta: el formulario se completa, el botón principal pasa de *Agregar* (azul) a **Guardar Cambios** (verde) y aparece **Cancelar Edición**. El estado indica "Modificando ... #id".
3. Al guardar con éxito, el formulario se limpia, vuelve al modo alta y se actualiza la lista.
4. **Cancelar Edición** vuelve al modo alta sin guardar nada.

#### Mensajes de estado

- Debajo de cada formulario hay una línea de estado: **verde** si salió bien, **roja** si hubo un error.
- Los errores se muestran en lenguaje claro y con el motivo que da el backend (por ejemplo, "Stock insuficiente de 'Lemon pie': pedido 5, disponible 3").
- En la pestaña *Pedidos*, los errores y confirmaciones aparecen arriba de la lista.
- Si el backend está apagado, el mensaje es: "No se pudo conectar con el servidor. ¿Está levantado el backend?".

#### Confirmaciones

Las acciones que no se pueden deshacer piden confirmación con un cuadro Sí/No: eliminar producto, método de pago, cliente o dirección, y confirmar o cancelar un pedido (el cuadro aclara el efecto sobre el stock).

#### Validación en dos niveles

1. El formulario valida lo básico antes de enviar (campos vacíos, números, formato de email, edad entre 0 y 120).
2. El backend vuelve a validar y es quien decide. Su mensaje es el que se muestra.

### 11.4 Código de colores

- **Azul** (`primary`): acción principal: agregar, buscar, crear.
- **Verde** (`success`): confirmar, guardar cambios, "+ Stock", estado correcto.
- **Rojo** (`danger`): eliminar, cancelar, errores, "no se puede vender".
- **Celeste** (`info`): editar, agregar ítem, pedido pendiente.
- **Gris** (`cancel`): cancelar edición.
- **Gris tenue** (`muted_text`): datos secundarios (contacto, notas, detalles).

Los colores salen de `frontend/config.py` (`COLORS`). No se escriben códigos hexadecimales sueltos en las pantallas.

### 11.5 Guía por pantalla

#### Productos

- **Catálogo**: alta y edición de productos. Nombre, descripción, tamaño y categoría son obligatorios. El **stock inicial** solo se carga al crear.
- **Métodos de pago**: el recargo se escribe en **porcentaje** (`10` para 10%) y se guarda internamente como fracción.
- **Precios**: se busca el producto y un método **sin recargo** (Efectivo, Transferencia o QR), se carga el precio base y se guarda. A la derecha se ve el **precio final por cada método**, calculado automáticamente.

Reglas de la tarjeta de producto:

- Muestra stock físico, reservado y **disponible** (lo que realmente se puede vender).
- El stock **no se edita** en el formulario: al editar aparece bloqueado. Para sumar unidades se escribe la cantidad en la tarjeta y se toca **+ Stock**.
- La línea de stock se pinta en **rojo** cuando el producto no tiene precio base o no tiene disponible: en esos casos no se puede vender.
- Un producto con pedidos asociados no se puede eliminar; el motivo aparece en el formulario.

#### Clientes

- **Clientes**: alta y edición. Para poder vender hace falta **email** y al menos **una dirección**.
- **Direcciones**: se busca al cliente por **email exacto** y se cargan sus direcciones de entrega.

Reglas de la pantalla:

- Cada tarjeta muestra una marca de estado: **"Puede comprar"** (verde), **"Falta email"** o **"Falta dirección"** (rojo).
- El botón **Direcciones** de la tarjeta salta directamente a esa pestaña con el cliente ya elegido.
- Al editar una dirección, el buscador de cliente se bloquea: una dirección no cambia de cliente.
- Un cliente con pedidos no se puede eliminar, para conservar el historial.

#### Pedidos

**Pestaña Nuevo pedido** (de arriba hacia abajo):

1. **Cliente por email exacto**: si no puede comprar (falta email o dirección), se rechaza y se indica el motivo.
2. **Método de pago**: se busca por nombre; con el campo vacío y *Buscar* se listan todos. Define el recargo.
3. **Producto (comodín `%texto%`)**: por ejemplo `cookie` o `torta`.
4. **Ingrediente (comodín `%texto%`)**: por ejemplo `pistacho`. Es una forma alternativa de llegar a un producto.
5. **Carrito**: muestra cada producto con su subtotal; los botones **+** y **-** ajustan la cantidad, y al llegar a 0 se quita.
6. **Total estimado** y botón **Crear Pedido**.

Comportamiento de los buscadores de producto e ingrediente (detalle completo en la sección 12):

- **Un solo resultado**: se agrega directo al carrito.
- **Varios resultados**: se muestran como botones; se hace clic en el que prefiera el cliente (se muestran hasta 8).
- **Ninguno**: se informa "Sin resultados".
- **Disparo**: la búsqueda se dispara con el botón **Buscar** o con **Enter**.
- **Texto mínimo**: producto e ingrediente requieren mínimo 2 letras.
- **Qué se ofrece**: solo productos **vendibles** (con precio base y stock disponible).
- **Ingredientes visibles**: los botones de la búsqueda por ingrediente muestran los ingredientes, para ver por qué coincidió.
- **Stock**: el carrito no deja superar el stock disponible.
- **Total**: el total del formulario es una **estimación**; el total definitivo lo calcula el backend.

**Pestaña Pedidos** (lista):

- Cada tarjeta muestra número, fecha, estado, total, datos del cliente, dirección de entrega (leída del cliente) e ítems con su precio.
- **Colores de estado**: Pendiente (celeste), Confirmado (verde), Cancelado (rojo).
- Solo un pedido **pendiente** permite:
  - **Quitar** ítems (no se muestra si queda una sola línea; en ese caso se usa *Cancelar*).
  - **Agregar ítem** con el mismo buscador por producto o ingrediente.
  - **Confirmar** (descuenta el stock) o **Cancelar** (libera las reservas).
- Los pedidos confirmados y cancelados quedan solo de lectura.

### 11.6 Principios de diseño a respetar al ampliar la interfaz

1. **Un patrón por tipo de pantalla**: formulario a la izquierda, lista a la derecha, estado debajo del formulario.
2. **Una acción, un color**: respetar la tabla de colores; no reutilizar el rojo para algo que no sea destructivo o error.
3. **Siempre feedback**: toda acción termina con un mensaje verde o rojo visible.
4. **Confirmar lo irreversible**: cualquier baja o cambio de estado definitivo pide confirmación.
5. **El backend manda**: la interfaz ayuda a prevenir errores, pero muestra el mensaje del servidor.
6. **No ofrecer lo imposible**: no mostrar opciones que el backend va a rechazar (productos sin stock, "Quitar" en un pedido de una línea, métodos con recargo para el precio base).
7. **Mostrar el porqué**: cuando algo no se puede hacer, decir la causa ("Falta email", "Sin precio base").
8. **Cargar al mostrar**: los datos se leen en `refresh()`, nunca en el constructor, y los errores de carga se ven en pantalla.
9. **Textos en español**: con el mismo vocabulario en toda la app (Pedido, Cliente, Producto, Dirección).
10. **Sin lógica de negocio en la GUI**: cálculos definitivos, stock y reglas viven en el backend.

### 11.7 Flujo recomendado de uso (primera vez)

1. **Productos → Métodos de pago**: cargar Efectivo (0%), Transferencia (0%), QR (0%), Débito (5%) y Crédito (10%), o correr `python seed.py`.
2. **Productos → Catálogo**: crear los productos (con ingredientes si se quiere buscar por ellos).
3. **Productos → Precios**: cargar el precio base de cada producto con un método sin recargo.
4. **Clientes → Clientes y Direcciones**: crear al cliente con email y agregar una dirección.
5. **Pedidos → Nuevo pedido**: buscar al cliente, elegir el método de pago, sumar productos al carrito y crear el pedido.
6. **Pedidos → Pedidos**: confirmar el pedido cuando se concreta la venta, o cancelarlo para liberar el stock reservado.

---

## 12. Los tres buscadores en detalle

El sistema tiene **tres buscadores**. Los tres viven bajo una URL central del backend, `/search`, y los usa la interfaz en las pantallas de **Pedidos** y **Clientes**.

- **Cliente**: búsqueda exacta, `GET /search/customer?email=`, campo `customer.email`, resultado: un único cliente.
- **Producto**: búsqueda enmascarada `%texto%`, `GET /search/product?q=`, campos nombre, categoría, subcategoría, grupo y subgrupo, resultado: lista de productos.
- **Ingrediente**: búsqueda enmascarada `%texto%`, `GET /search/ingredient?q=`, campo `product.ingredients`, resultado: lista de productos.

> No existe una tabla de ingredientes. `ingredients` es una columna de texto libre dentro de `product` (por ejemplo `"Harina, manteca, pistacho"`). El buscador de ingrediente busca dentro de ese texto y devuelve los **productos** que lo contienen.

### 12.1 Dónde está el código

- **Ruta**: `app/routes/search_route.py`, los tres endpoints, finitos: reciben y delegan.
- **Controller**: `app/controllers/search_controller.py`, con `customer_by_email`, `products`, `ingredient`, `_search_products` y las listas `NAME_FIELDS` e `INGREDIENT_FIELDS`.
- **Modelo (cliente)**: `app/models/customer_model.py`, `get_by_email` (búsqueda exacta).
- **Modelo (producto)**: `app/models/product_model.py`, `search_like` (búsqueda con máscara).
- **Schema**: `app/views/search_schema.py`, con `CustomerSearchResponse`, `ProductSearchItem` y `ProductSearchResponse`.
- **Servicio GUI**: `frontend/services/search_service.py`, con `customer_by_email`, `products` e `ingredient`.
- **Helpers GUI**: `frontend/components/search_helpers.py`, con `say`, `clear_options`, `show_options`, `filter_local`, `label_customer`, `label_product` y `label_method`.
- **Formularios GUI**: `frontend/components/forms.py`, `OrderForm` (los tres buscadores) y `AddressForm` (cliente).
- **Tarjetas GUI**: `frontend/components/cards.py`, `OrderCard` (buscador de producto e ingrediente para agregar ítems).

Cadena de una búsqueda:

```
GUI (forms/cards) → SearchService → GET /search/... → SearchController → Model → SQLite
```

### 12.2 Buscador 1: Cliente por email (búsqueda exacta)

**Objetivo**: encontrar un cliente de forma precisa, sin ambigüedad. El email es el dato que identifica a una persona, por eso el resultado es siempre **uno solo**.

#### SQL (`CustomerModel.get_by_email`)

```sql
SELECT ... FROM customer WHERE lower(email) = lower(?);
```

Compara el texto completo (no usa `LIKE`) y no distingue mayúsculas: `ANA@mail.com` encuentra a `ana@mail.com`.

#### Pasos del controller (`SearchController.customer_by_email`)

1. Limpia el texto, lo pasa a minúsculas y exige que no esté vacío (máximo 120 caracteres).
2. Valida el formato del email con una expresión regular. Si no tiene forma de email, responde **422**.
3. Busca el cliente. Si no existe, responde **404**.
4. Arma la ficha completa con `CustomerController.get`, que incluye sus **direcciones**.
5. Ejecuta `CustomerController.validate_can_buy`, la **misma regla que usa el pedido**, y agrega a la respuesta `can_buy` (true o false) y `reason` (el motivo).

#### Respuesta JSON

Todos los datos del cliente más `addresses`, `can_buy` y `reason`:

```json
{
  "customer_id": 1,
  "name": "Ana",
  "surname": "Pérez",
  "email": "ana@mail.com",
  "addresses": [ { "address_id": 1, "address": "Av. Rivadavia 1234, 3B" } ],
  "can_buy": true,
  "reason": "Puede comprar"
}
```

#### Respuestas posibles

- **Cliente encontrado y completo**: 200, `can_buy: true`, `reason: "Puede comprar"`.
- **Cliente encontrado sin dirección**: 200, `can_buy: false` y el motivo ("El cliente no tiene dirección registrada: no se puede vender").
- **Email sin formato válido** (`sin-arroba`): 422, "El email no tiene un formato válido".
- **Email vacío**: 422, "'email' es obligatorio".
- **No existe ese email**: 404, "No hay ningún cliente con ese email".

> Como se busca por email, el cliente siempre tiene email. El motivo de rechazo más frecuente para `can_buy: false` es la falta de dirección.

#### Uso en la interfaz

- **Pedidos → Nuevo pedido** (caja "1. Cliente por email (exacto)"): si `can_buy` es falso, **se rechaza** y se muestra "{nombre}: {motivo}. No se le puede vender." El cliente no queda elegido. Si puede comprar, queda elegido y se muestra "Elegido: #id Nombre Apellido - email".
- **Clientes → Direcciones** (campo "Cliente (email exacto)"): queda elegido **aunque no pueda comprar**, porque justamente se le están cargando las direcciones. Al elegirlo se listan sus direcciones a la derecha.

Cada nueva búsqueda borra el cliente elegido antes de buscar: si falla, no queda un cliente viejo seleccionado.

### 12.3 Buscador 2: Producto con comodín (`%texto%`)

**Objetivo**: que el vendedor escriba una parte del nombre y obtenga todas las variantes. Ejemplos: `cookie` encuentra *Crumble cookie*; `torta` encuentra *Torta de chocolate (Grande)* y *Lemon pie (Individual)*.

#### Campos donde busca (`NAME_FIELDS`)

`name`, `product_category`, `product_subcategory`, `product_group`, `product_subgroup`.

Por eso `torta` también trae *Lemon pie*: su categoría es "Tortas". Para buscar solo por nombre, se deja `NAME_FIELDS = ("name",)`.

#### SQL (`ProductModel.search_like`)

Cada palabra escrita se transforma en `%palabra%` y se busca en **cualquiera** de los campos. Si hay varias palabras, **todas** deben aparecer.

Con `cookie`:

```sql
SELECT ... FROM product
WHERE (COALESCE(name,'')                LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_category,'')    LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_subcategory,'') LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_group,'')       LIKE '%cookie%' ESCAPE '\'
    OR COALESCE(product_subgroup,'')    LIKE '%cookie%' ESCAPE '\')
ORDER BY name, size;
```

Con `torta choco` (dos palabras, se unen con `AND`):

```sql
WHERE (name LIKE '%torta%' OR product_category LIKE '%torta%' OR ...)
  AND (name LIKE '%choco%' OR product_category LIKE '%choco%' OR ...)
```

#### Seguridad

- Las palabras viajan como **parámetros** (`?`), nunca pegadas al SQL: no hay inyección SQL.
- Los caracteres `%` y `_` que escriba el usuario se **escapan**, así que se buscan como texto común y no funcionan como comodines. Buscar `100%` no devuelve todo el catálogo.
- Los nombres de los campos salen de una lista fija del controller, nunca del usuario.

#### Pasos del controller (`SearchController._search_products`)

1. Limpia el texto; no puede estar vacío ni superar 100 caracteres.
2. Exige **al menos 2 letras** (sin contar espacios). Si no, **422** "Escribí al menos 2 letras".
3. Llama a `ProductModel.search_like` con `NAME_FIELDS`.
4. A cada producto le agrega:
   - `available` = `stock - reserved_stock`.
   - `base_price`: el precio base, o `null` si no tiene.
   - `sellable`: `true` si tiene precio base **y** disponible mayor a 0.
5. Ordena: primero los **vendibles**, después por nombre y tamaño.

#### Respuesta JSON

```json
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
```

#### Uso en la interfaz

- **Pedidos → Nuevo pedido** (caja "2. Producto (comodín %texto%)"): un solo resultado pasa **directo al carrito** con cantidad 1. Varios aparecen como botones y el clic agrega el elegido al carrito.
- **Pedidos → lista, en un pedido pendiente** (selector **Producto**): un solo resultado queda elegido ("Elegido: ..."). Varios: botones. Luego se indica la cantidad y se toca **Agregar ítem**.

Cada botón muestra: `#id Nombre (Tamaño) - $precio - disp. N`.

### 12.4 Buscador 3: Ingrediente con comodín (`%texto%`)

**Objetivo**: vender por gusto o ingrediente en lugar de por nombre: "¿qué tenés con pistacho?". Es una **forma alternativa de elegir un producto**: en vez de escribir `cookie`, el cliente pide `pistacho` y se muestran todas las opciones que lo contienen para que elija.

#### Campo donde busca (`INGREDIENT_FIELDS`)

Solo `ingredients`.

#### SQL

Es exactamente el mismo método, `ProductModel.search_like`, con un solo campo:

```sql
SELECT ... FROM product
WHERE (COALESCE(ingredients,'') LIKE '%pistacho%' ESCAPE '\')
ORDER BY name, size;
```

Todo lo demás es idéntico al buscador de producto: mínimo 2 letras, varias palabras (todas deben estar), escape de `%` y `_`, campos `available`, `base_price` y `sellable`, y el mismo orden.

#### Ejemplo

Con estos productos cargados:

- **Torta de chocolate (Grande)**: Harina, cacao, pistacho.
- **Lemon pie (Individual)**: Limón, manteca, pistacho.
- **Crumble cookie (Individual)**: Harina, manteca, chocolate.

Resultados:

- **`pistacho`**: devuelve la torta y el Lemon pie, y no la cookie.
- **`harina manteca`**: devuelve solo los que tengan **ambas** palabras.

Como es una búsqueda por contenido (`%pistacho%`), también encuentra variantes como "pistachos" o "crema de pistacho".

**Requisito**: el producto debe tener el campo **Ingredientes** cargado (Productos → Catálogo → Editar). Un producto sin ingredientes nunca aparece en este buscador.

#### Uso en la interfaz

- **Pedidos → Nuevo pedido** (caja "3. Ingrediente (comodín %texto%)"): un solo resultado va al carrito. Varios: botones para que elija el cliente.
- **Pedidos → lista, pedido pendiente** (selector **Ingrediente**): igual que el de producto; queda elegido o se muestran botones, y después cantidad y **Agregar ítem**.

A diferencia del buscador de producto, **cada botón muestra una segunda línea con los ingredientes**, para ver por qué coincidió y comparar opciones:

```
#3 Torta de chocolate (Grande) - $28,000.00 - disp. 2
   Ingredientes: Harina, cacao, pistacho
```

### 12.5 Reglas comunes a los buscadores de producto e ingrediente

- **Mínimo de texto**: 2 letras, sin contar espacios (si no: 422).
- **Máximo de texto**: 100 caracteres.
- **Varias palabras**: todas deben aparecer (`AND`); el orden no importa.
- **Dónde puede estar cada palabra**: en cualquiera de los campos del buscador (`OR` entre campos).
- **Comodines del usuario**: `%` y `_` se tratan como texto común.
- **Sin resultados**: `total: 0` y la GUI informa "Sin resultados".
- **Qué se ofrece en la GUI**: solo productos `sellable` (con precio base y stock disponible).
- **Orden**: vendibles primero, después nombre y tamaño.
- **Parámetro obligatorio**: `q` es obligatorio; si falta, FastAPI responde 422.

En la API los productos **no vendibles también se devuelven** (con `sellable: false`), para quien consulte el catálogo. La interfaz de pedidos los filtra, porque el backend los rechazaría igual.

### 12.6 Comportamiento de la interfaz común a los tres

- **Cómo se dispara**: botón **Buscar** o tecla **Enter** dentro del campo.
- **Resultados**: se muestran como botones debajo del campo; se hace clic en el elegido. Se muestran **hasta 8** botones.
- **Línea de estado**: debajo de cada buscador, verde si salió bien y roja si hubo error o no hay resultados. Indica cuántas opciones hay ("3 opciones: hacé clic en la que prefiera el cliente.").
- **Un solo resultado**: no hace falta hacer clic; queda elegido o pasa al carrito.
- **Carrito (Nuevo pedido)**: agregar el mismo producto dos veces suma cantidad. No deja superar el stock disponible ("Stock insuficiente de ...: disponible N."). Los botones **+** y **-** ajustan la cantidad, y llegar a 0 quita la línea.
- **Frontend sin comodines**: la GUI manda el texto tal cual lo escribió el usuario. La máscara `%` la agrega el backend en `search_like`.

### 12.7 Búsqueda del método de pago (no es uno de los tres)

El método de pago también se busca por texto, pero **no usa `/search`**: filtra en Python sobre la lista ya cargada, porque son pocos registros.

- **Función**: `filter_local` en `search_helpers.py`. Busca en `method_name` y `payment_category`.
- **Tildes**: ignora mayúsculas y tildes; `credito` encuentra "Tarjeta de crédito".
- **Campo vacío**: *Buscar* lista todos los métodos.
- **Lista sin cargar**: si todavía no se cargó, el formulario la pide a la API por su cuenta.

En **Productos → Precios**, el producto y el método sin recargo se buscan con el mismo mecanismo local.

### 12.8 Limitaciones conocidas

- **`LIKE` de SQLite ignora mayúsculas solo en letras ASCII**: `limon` no encuentra "Limón". Alternativa: cargar los nombres sin tilde, o filtrar en Python normalizando el texto.
- **Sin tolerancia a errores de tipeo**: `pistacio` no encuentra "pistacho". Alternativa: buscar un fragmento (`pista`).
- **Cliente solo por email exacto**: no se busca por nombre ni teléfono. Alternativa: ver la lista en Clientes.
- **`ingredients` es texto libre**: "pistacho" y "pistachio" son distintos. Alternativa: unificar cómo se cargan los ingredientes.
- **Sin paginación**: la GUI muestra hasta 8 resultados aunque la API devuelva más. Alternativa: afinar el texto de búsqueda.

### 12.9 Cómo probarlos

#### En Swagger (`/docs`, grupo Search)

- **`GET /search/customer?email=ana@mail.com`**: 200, un cliente con `can_buy: true`.
- **`GET /search/customer?email=ANA@MAIL.COM`**: 200, el mismo cliente (no distingue mayúsculas).
- **`GET /search/customer?email=nadie@mail.com`**: 404.
- **`GET /search/customer?email=sin-arroba`**: 422.
- **`GET /search/product?q=cook`**: Crumble cookie.
- **`GET /search/product?q=torta`**: varias opciones (Torta de chocolate y Lemon pie).
- **`GET /search/product?q=a`**: 422 (mínimo 2 letras).
- **`GET /search/product?q=100%25`**: `total: 0`; el `%` se trata como texto.
- **`GET /search/ingredient?q=pistacho`**: productos con pistacho (vacío hasta que se carguen ingredientes).

#### En la GUI (Pedidos → Nuevo pedido)

1. **Cliente**: `ana@mail.com` + Enter queda elegida; `carla@mail.com` (sin dirección) se rechaza con el motivo.
2. **Producto**: `cook` va directo al carrito; `torta` muestra botones para elegir.
3. **Ingrediente**: `pistacho` muestra los productos que lo contienen, con sus ingredientes.
4. **Pedidos → lista, en un pedido pendiente**: alternar Producto / Ingrediente, buscar, elegir, indicar cantidad y **Agregar ítem**.

---

## 13. Pruebas

Las pruebas están pensadas para ejecutarse **a mano**: el backend en Swagger (`/docs`) y el frontend en la ventana de la aplicación. Cada caso indica qué hacer y qué resultado se espera. Los tests automáticos con `pytest` figuran como mejora en la sección 15.

Formato de cada caso: **ID**: paso. **Esperado:** resultado.

### 13.1 Preparación y convenciones

#### Estado inicial para todas las series

Base limpia y datos de ejemplo:

1. Detener el backend y borrar `pasteleria.db`.
2. `python main.py` (terminal 1) y `python seed.py` (terminal 2).
3. Verificar que el seed terminó sin errores.

#### Datos del seed

Los IDs dependen de que la base haya estado limpia:

- **Métodos de pago**: 1 Efectivo (0%), 2 Transferencia (0%), 3 QR Mercado Pago (0%), 4 Tarjeta de débito (5%), 5 Tarjeta de crédito (10%).
- **Productos**: 1 Crumble cookie Individual (stock 20, base $2.500), 2 Lemon pie Individual (5, $9.000), 3 Torta de chocolate Grande (3, $28.000), 4 Brownie Individual (10, **sin precio base**).
- **Clientes**: 1 Ana (email, instagram, 1 dirección: **puede comprar**), 2 Beto (**sin email**, con dirección), 3 Carla (con email `carla@mail.com`, **sin dirección**).

#### Convenciones

- Las series son **secuenciales**: cada caso parte del estado que dejó el anterior. Si algo falla y se pierde el hilo, se reinicia desde la preparación.
- "Reservado" es `reserved_stock` y "disponible" es `stock - reserved_stock`.
- En Swagger: **Try it out → Execute**, y se revisan **Code** y **Response body**.
- Si el ID de un registro difiere del indicado, usar el real (`GET` de la entidad).

### 13.2 Pruebas del backend (series BE)

#### Serie A: Arranque y datos de ejemplo

- **BE-A01**: `python main.py`. **Esperado:** arranca sin errores y crea `pasteleria.db`.
- **BE-A02**: abrir `/docs`. **Esperado:** aparecen los grupos Product, Payment Method, Product Payment, Customer, Customer Address, Order, Order Detail y Search.
- **BE-A03**: `GET /product/`. **Esperado:** 200, cuatro productos, cada uno con `reserved_stock` y `available`.
- **BE-A04**: correr `python seed.py` por segunda vez. **Esperado:** todo sale como "ya existe"; no duplica nada (idempotente).

#### Serie B: Métodos de pago

- **BE-B01**: `GET /payment_method/`. **Esperado:** 200, cinco métodos con `overload` 0, 0, 0, 0.05 y 0.1.
- **BE-B02**: `POST /payment_method/` con `overload: 10`. **Esperado:** **422** (el recargo es una fracción, máximo 1).
- **BE-B03**: `POST` con `overload: -0.1`. **Esperado:** **422**.
- **BE-B04**: `POST` con `method_name: "Efectivo"`. **Esperado:** **409** "Ya existe el método de pago".
- **BE-B05**: `POST` con `method_name: "Cheque"`, `overload: 0.03`. **Esperado:** **201**.
- **BE-B06**: `PUT` al método Cheque con `overload: 0.2`. **Esperado:** **200**, recargo actualizado.
- **BE-B07**: `DELETE` del método Cheque (sin uso). **Esperado:** **200**, devuelve el método eliminado.
- **BE-B08**: `PUT /payment_method/1` con `overload: 0.05`. **Esperado:** **409** (tiene precios base cargados, no puede tener recargo).
- **BE-B09**: `DELETE /payment_method/1`. **Esperado:** **409** (hay precios que lo usan).
- **BE-B10**: `GET /payment_method/999`. **Esperado:** **404**.

#### Serie C: Productos y stock

- **BE-C01**: `POST /product/` con todos los campos obligatorios, `name: "Alfajor de prueba"`, `size: "Individual"`, `stock: 5`. **Esperado:** **201**, `reserved_stock: 0`, `available: 5` (queda con ID 5).
- **BE-C02**: `POST` sin `description`. **Esperado:** **422**.
- **BE-C03**: `POST` con `stock: -1`. **Esperado:** **422**.
- **BE-C04**: `POST` repitiendo nombre y tamaño del producto 5 (cualquier combinación de mayúsculas). **Esperado:** **409** "Ya existe ...".
- **BE-C05**: `PUT /product/5` cambiando la descripción. **Esperado:** **200**, el stock no cambia.
- **BE-C06**: `POST /product/5/stock` con `quantity: 10`. **Esperado:** **200**, `stock: 15`.
- **BE-C07**: `POST /product/5/stock` con `quantity: 0` y con `quantity: -3`. **Esperado:** **422** en ambos.
- **BE-C08**: `GET /product/999` y `PUT /product/999`. **Esperado:** **404**.

#### Serie D: Precio base y precio final

- **BE-D01**: `GET /product_payment/product/1/prices`. **Esperado:** base 2500. Efectivo, Transferencia y QR: 2500. Débito: **2625**. Crédito: **2750**.
- **BE-D02**: `GET /product_payment/product/4/prices` (Brownie). **Esperado:** **409** "no tiene precio base cargado".
- **BE-D03**: `POST /product_payment/` con producto 4 y método 5 (crédito). **Esperado:** **409** (el precio base se carga con un método sin recargo).
- **BE-D04**: `POST` con producto 1 y método 1. **Esperado:** **409** "El producto ya tiene precio base".
- **BE-D05**: `POST` con producto 5, método 1, `price: 0`. **Esperado:** **422** (mínimo 0.01).
- **BE-D06**: `POST` con producto 5, método 1, `price: 1000`. **Esperado:** **201**.
- **BE-D07**: `GET /product_payment/product/5/prices`. **Esperado:** base 1000, débito **1050**, crédito **1100**.
- **BE-D08**: `POST` con producto 999. **Esperado:** **404**.

#### Serie E: Clientes

- **BE-E01**: `GET /customer/`. **Esperado:** 200, tres clientes, cada uno con su lista `addresses` (Carla con lista vacía).
- **BE-E02**: `POST /customer/` con `name: "Dario"`, `email: "dario@mail.com"`, `age: 40`. **Esperado:** **201** (queda con ID 4, sin direcciones).
- **BE-E03**: `POST` con `email: "ANA@mail.com"`. **Esperado:** **409** "Ya existe un cliente con ese email" (no distingue mayúsculas).
- **BE-E04**: `POST` con `email: "sin-arroba"`. **Esperado:** **422** formato inválido.
- **BE-E05**: `POST` con `age: 200`. **Esperado:** **422**.
- **BE-E06**: `POST` con `phone: "abc"`. **Esperado:** **422** (solo números, espacios, `+`, `-`, paréntesis).
- **BE-E07**: `POST` con `name` vacío. **Esperado:** **422**.
- **BE-E08**: `PUT /customer/4` cambiando el apodo. **Esperado:** **200**.
- **BE-E09**: `PUT /customer/4` con el email de Ana. **Esperado:** **409**.
- **BE-E10**: `GET /customer/999`. **Esperado:** **404**.

#### Serie F: Direcciones de entrega

- **BE-F01**: `GET /customer_address/customer/1`. **Esperado:** 200, una dirección con el campo `country`.
- **BE-F02**: `POST /order/` para el cliente 4 (Dario, sin dirección) con 1 cookie y método 1. **Esperado:** **409** "no tiene dirección registrada".
- **BE-F03**: `POST /customer_address/` para el cliente 4 con `address: "Calle 10 N 500"`. **Esperado:** **201**.
- **BE-F04**: `POST /customer_address/` sin `address`. **Esperado:** **422**.
- **BE-F05**: `POST` con `customer_id: 999`. **Esperado:** **404**.
- **BE-F06**: `PUT /customer_address/{id}` de Dario cambiando la localidad y enviando otro `customer_id` en el cuerpo. **Esperado:** **200**, la dirección sigue siendo de Dario.
- **BE-F07**: `GET /customer_address/customer/999` y `GET /customer_address/999`. **Esperado:** **404** en ambos.

#### Serie G: Pedidos, caso feliz

- **BE-G01**: `POST /order/` cliente 1, método **5 (crédito)**, ítems: 3 cookies, 1 lemon pie, 1 torta. **Esperado:** **201**, `state: pending`, **`total: 48950`**. Líneas: 2750 x 3 = 8250, 9900, 30800. `delivery_addresses` con la dirección de Ana y `customer` con sus datos.
- **BE-G02**: `GET /product/`. **Esperado:** cookie: stock 20 / reservado 3 / disponible 17. Lemon pie: 5 / 1 / 4. Torta: 3 / 1 / 2.
- **BE-G03**: `GET /order/1`. **Esperado:** mismo total y las tres líneas.
- **BE-G04**: `POST /order_detail/1/items` con 2 cookies. **Esperado:** **201**, cuatro líneas. `GET /order/1`: total **54450**, cookie reservado 5.
- **BE-G05**: `DELETE /order_detail/1/items/{id de la línea de 2 cookies}`. **Esperado:** vuelve a tres líneas, total **48950**, cookie reservado 3.
- **BE-G06**: `POST /order/` cliente 1, método **1 (efectivo)**, ítems: cookie x1 **y** cookie x1 (producto repetido). **Esperado:** **201**. Se suman en **una sola línea** de cantidad 2. Total **5000**. Cookie reservado 5.
- **BE-G07**: `PATCH /order/1/state` con `{"state": "confirmed"}`. **Esperado:** `confirmed`. Cookie: stock **17**, reservado 2. Lemon pie 4 / 0. Torta 2 / 0.
- **BE-G08**: `PATCH /order/2/state` con `{"state": "cancelled"}`. **Esperado:** `cancelled`. Cookie reservado 0 y **stock sigue en 17** (cancelar no descuenta).
- **BE-G09**: `POST /product/1/stock` con `quantity: 10`. **Esperado:** cookie stock **27**.
- **BE-G10**: `GET /order/`. **Esperado:** los pedidos aparecen del más nuevo al más viejo.
- **BE-G11**: **el precio es una foto**: `PUT /product_payment/{id del precio de la cookie}` con `payment_method_id: 1`, `price: 3000` y luego `GET /order/1`. **Esperado:** las líneas del pedido 1 siguen con 2750. Volver a poner 2500.
- **BE-G12**: **la dirección no es una foto**: cambiar el texto de la dirección de Ana y `GET /order/1`. **Esperado:** `delivery_addresses` muestra la dirección nueva. Dejarla como estaba.

#### Serie H: Pedidos, rechazos y estados

- **BE-H01**: `POST /order/` con cliente 2 (Beto). **Esperado:** **409** "no tiene email registrado".
- **BE-H02**: `POST /order/` con cliente 3 (Carla). **Esperado:** **409** "no tiene dirección registrada".
- **BE-H03**: `POST /order/` con cliente 999. **Esperado:** **404**.
- **BE-H04**: `POST /order/` con método de pago 999. **Esperado:** **404**.
- **BE-H05**: `POST /order/` con un producto 999. **Esperado:** **404**.
- **BE-H06**: cliente 1, ítem cookie x 100. **Esperado:** **409** "Stock insuficiente ... disponible 27".
- **BE-H07**: **todo o nada**: cliente 1, ítems cookie x1 y torta x50. **Esperado:** **409**. Después, `GET /product/1` muestra reservado **0** y `GET /order/` **no tiene pedido nuevo**.
- **BE-H08**: cliente 1 con el Brownie (producto 4). **Esperado:** **409** "no tiene precio base cargado".
- **BE-H09**: `POST /order/` con `items: []`. **Esperado:** **422**.
- **BE-H10**: `POST /order/` con `quantity: 0` y con `quantity: -2`. **Esperado:** **422** en ambos.
- **BE-H11**: `PATCH /order/1/state` con `{"state": "pending"}` y con `{"state": "otro"}`. **Esperado:** **422** (solo `confirmed` o `cancelled`).
- **BE-H12**: `PATCH /order/1/state` (confirmado) con `cancelled` y con `confirmed`. **Esperado:** **409** "No se puede pasar de ...".
- **BE-H13**: `PATCH /order/2/state` (cancelado) con `confirmed`. **Esperado:** **409**.
- **BE-H14**: `POST /order_detail/1/items` con 1 cookie (pedido confirmado). **Esperado:** **409** "solo se modifica si está 'pending'".
- **BE-H15**: crear el pedido 3 (cliente 1, método 1, 1 cookie). Luego `DELETE /order_detail/3/items/{id de su única línea}`. **Esperado:** **409** "No se puede dejar el pedido vacío".
- **BE-H16**: `DELETE /order_detail/3/items/{id de una línea del pedido 1}`. **Esperado:** **404** (la línea no pertenece a ese pedido).
- **BE-H17**: `GET /order/999` y `GET /order_detail/999/items`. **Esperado:** **404** en ambos.
- **BE-H18**: `PATCH /order/999/state`. **Esperado:** **404**.

#### Serie I: Integridad e historial

- **BE-I01**: `DELETE /product/1`. **Esperado:** **409** (tiene reservas o pedidos asociados).
- **BE-I02**: `DELETE /customer/1`. **Esperado:** **409** "tiene pedidos".
- **BE-I03**: `DELETE /payment_method/5`. **Esperado:** **409** (lo usa el pedido 1).
- **BE-I04**: `DELETE /customer/4` (Dario, sin pedidos, con una dirección). **Esperado:** **200**. Sus direcciones se eliminan con él.
- **BE-I05**: `DELETE /product/5` (con precio base, sin pedidos). **Esperado:** **200**. `GET /product_payment/` ya no lista su precio.
- **BE-I06**: `DELETE /product/4` (Brownie, sin pedidos ni reservas). **Esperado:** **200**, devuelve el producto eliminado.
- **BE-I07**: `DELETE /customer_address/{id de la única dirección de Ana}` con el pedido 3 pendiente. **Esperado:** **409** (única dirección con pedidos pendientes).
- **BE-I08**: cancelar el pedido 3 con `PATCH`. **Esperado:** cookie reservado vuelve a 0.
- **BE-I09**: `python check_db.py`. **Esperado:** sin huérfanos, `PRAGMA foreign_key_check` vacío, el reservado de cada producto coincide con la suma de sus líneas pendientes y cada `total` coincide con la suma de sus `subtotal`.
- **BE-I10**: detener y volver a levantar el backend. **Esperado:** los datos persisten.

#### Serie J: Buscadores

**Preparación**: con `PUT /product/{id}` cargar `ingredients: "Harina, cacao, pistacho"` en la torta (3) y `ingredients: "Limón, manteca, pistacho"` en el Lemon pie (2).

- **BE-J01**: `GET /search/customer?email=ana@mail.com`. **Esperado:** 200, Ana con `addresses`, `can_buy: true` y `reason: "Puede comprar"`.
- **BE-J02**: `GET /search/customer?email=ANA@MAIL.COM`. **Esperado:** 200, el mismo cliente (no distingue mayúsculas).
- **BE-J03**: `GET /search/customer?email=carla@mail.com`. **Esperado:** 200, `can_buy: false` y el motivo (falta dirección).
- **BE-J04**: `GET /search/customer?email=nadie@mail.com`. **Esperado:** **404** "No hay ningún cliente con ese email".
- **BE-J05**: `GET /search/customer?email=sin-arroba`. **Esperado:** **422**.
- **BE-J06**: `GET /search/customer` (sin parámetro). **Esperado:** **422**.
- **BE-J07**: `GET /search/product?q=cook`. **Esperado:** un resultado: Crumble cookie.
- **BE-J08**: `GET /search/product?q=COOK`. **Esperado:** el mismo resultado (ASCII sin distinguir mayúsculas).
- **BE-J09**: `GET /search/product?q=torta`. **Esperado:** Torta de chocolate y Lemon pie (por su categoría "Tortas").
- **BE-J10**: `GET /search/product?q=torta choco`. **Esperado:** solo la torta (deben estar las dos palabras).
- **BE-J11**: `GET /search/product?q=a`. **Esperado:** **422** "Escribí al menos 2 letras".
- **BE-J12**: `GET /search/product?q=100%25`. **Esperado:** `total: 0`; el `%` se trata como texto, no como comodín.
- **BE-J13**: `GET /search/product?q=zzzz`. **Esperado:** 200, `total: 0`.
- **BE-J14**: `GET /search/ingredient?q=pistacho`. **Esperado:** torta y Lemon pie, con su campo `ingredients`.
- **BE-J15**: `GET /search/ingredient?q=harina manteca`. **Esperado:** ningún producto (ninguno tiene ambas palabras).
- **BE-J16**: `GET /search/ingredient?q=cacao`. **Esperado:** solo la torta.
- **BE-J17**: buscar un producto sin precio base o sin stock disponible. **Esperado:** aparece con `sellable: false` y va al final del listado.

### 13.3 Pruebas del frontend (series FE)

**Preparación**: backend levantado, datos del seed y `python run_gui.py`. Para las pruebas de ingredientes, cargar ingredientes en la torta y en el Lemon pie desde **Productos → Catálogo → Editar**.

#### Serie A: Arranque y navegación

- **FE-A01**: abrir la aplicación. **Esperado:** ventana de 950x600 con menú lateral (Productos, Clientes, Pedidos) y la pantalla Productos activa.
- **FE-A02**: tocar cada botón del menú. **Esperado:** cambia la pantalla y el botón activo se resalta en azul.
- **FE-A03**: volver a una pantalla ya visitada. **Esperado:** los datos se recargan (si se cambió algo en otra pantalla, se ve reflejado).
- **FE-A04**: tocar **Actualizar** en cada pantalla. **Esperado:** recarga todas las pestañas de esa pantalla sin errores.
- **FE-A05**: reducir la ventana al mínimo (800x500). **Esperado:** no se rompe el diseño; formularios y listas tienen scroll.
- **FE-A06**: cambiar el tema del sistema (claro/oscuro) y reiniciar. **Esperado:** textos y tarjetas se leen bien en ambos modos.

#### Serie B: Productos, Catálogo

- **FE-B01**: abrir la pestaña **Catálogo**. **Esperado:** cuatro tarjetas con stock, reservado, disponible y precio base. El Brownie muestra "Sin precio base" y la línea en rojo.
- **FE-B02**: guardar con nombre vacío. **Esperado:** mensaje rojo "Nombre, descripción, tamaño y categoría son obligatorios."
- **FE-B03**: stock inicial `abc`. **Esperado:** mensaje rojo "El stock debe ser un número entero."
- **FE-B04**: stock inicial `-3`. **Esperado:** mensaje rojo "El stock no puede ser negativo."
- **FE-B05**: crear un producto válido. **Esperado:** mensaje verde, formulario limpio y la tarjeta nueva en la lista.
- **FE-B06**: crear el mismo producto otra vez (mismo nombre y tamaño). **Esperado:** mensaje rojo con el motivo del backend ("Ya existe ...").
- **FE-B07**: tocar **Editar** en una tarjeta. **Esperado:** formulario completo, botón "Guardar Cambios" en verde, aparece "Cancelar Edición", el campo de stock **bloqueado** con el valor actual.
- **FE-B08**: cambiar la descripción y guardar. **Esperado:** mensaje verde, vuelve al modo alta.
- **FE-B09**: editar y tocar **Cancelar Edición**. **Esperado:** formulario vacío y botón "Agregar Producto" otra vez en azul.
- **FE-B10**: en una tarjeta, escribir `5` en la cantidad y tocar **+ Stock**. **Esperado:** el stock y el disponible suben 5.
- **FE-B11**: **+ Stock** con cantidad vacía, `0` o `abc`. **Esperado:** no hace nada, sin errores.
- **FE-B12**: **Eliminar** un producto con pedidos. **Esperado:** pide confirmación; al aceptar, mensaje rojo del backend ("tiene pedidos asociados" o "unidades reservadas").
- **FE-B13**: **Eliminar** un producto sin pedidos. **Esperado:** pide confirmación; al aceptar, desaparece y el mensaje es verde; al cancelar la confirmación, no pasa nada.
- **FE-B14**: editar un producto y, sin guardar, eliminar otro. **Esperado:** el formulario se limpia al eliminar.

#### Serie C: Productos, Métodos de pago

- **FE-C01**: abrir **Métodos de pago**. **Esperado:** cinco tarjetas con el recargo en porcentaje (0%, 5%, 10%).
- **FE-C02**: crear un método con recargo `3`. **Esperado:** la tarjeta muestra "Recargo: 3%".
- **FE-C03**: editar ese método. **Esperado:** el campo de recargo muestra `3` (no `0.03`).
- **FE-C04**: recargo `150`. **Esperado:** mensaje rojo "El recargo va de 0 a 100 ...".
- **FE-C05**: recargo `abc`. **Esperado:** mensaje rojo de formato inválido.
- **FE-C06**: recargo con coma (`2,5`). **Esperado:** se acepta y la tarjeta muestra 2.5%.
- **FE-C07**: eliminar el método de prueba. **Esperado:** se elimina tras confirmar.
- **FE-C08**: eliminar "Efectivo". **Esperado:** mensaje rojo del backend (hay precios o pedidos que lo usan).

#### Serie D: Productos, Precios

- **FE-D01**: en Producto escribir `cookie` y **Buscar** (o Enter). **Esperado:** queda elegido "Crumble cookie"; el campo de precio se completa con su precio base y a la derecha aparece la lista de precios finales.
- **FE-D02**: verificar la lista de la derecha. **Esperado:** Efectivo, Transferencia y QR: $2.500. Débito: $2.625. Crédito: $2.750.
- **FE-D03**: en Método escribir `cred`. **Esperado:** "Sin resultados": el crédito tiene recargo y no se ofrece para el precio base.
- **FE-D04**: dejar el método vacío y **Buscar**. **Esperado:** aparecen solo los métodos sin recargo (Efectivo, Transferencia, QR).
- **FE-D05**: buscar un producto con varios resultados (por ejemplo `a`). **Esperado:** botones para elegir; el clic deja el producto elegido.
- **FE-D06**: guardar sin elegir producto o método. **Esperado:** mensaje rojo "Buscá y elegí un producto y un método sin recargo."
- **FE-D07**: precio `abc` y precio `0`. **Esperado:** mensajes rojos ("El precio debe ser un número." / "al menos 0.01").
- **FE-D08**: elegir el Brownie, método Efectivo, precio `3000` y guardar. **Esperado:** "Precio base guardado."; la lista muestra débito $3.150 y crédito $3.300.
- **FE-D09**: entrar a **Catálogo**. **Esperado:** el Brownie ya no está en rojo y muestra su precio base.
- **FE-D10**: producto con precio ya cargado: cambiar el valor y guardar. **Esperado:** se actualiza, no se duplica.

#### Serie E: Clientes

- **FE-E01**: abrir **Clientes**. **Esperado:** Ana en verde "Puede comprar"; Beto en rojo "Falta email"; Carla en rojo "Falta dirección".
- **FE-E02**: guardar sin nombre. **Esperado:** mensaje rojo "El nombre es obligatorio."
- **FE-E03**: email sin formato válido. **Esperado:** mensaje rojo "El email no tiene un formato válido."
- **FE-E04**: edad `abc` o `200`. **Esperado:** mensaje rojo "La edad debe ser un número entre 0 y 120."
- **FE-E05**: likes `abc`. **Esperado:** mensaje rojo "Los likes deben ser un número entero."
- **FE-E06**: crear un cliente con el email de Ana. **Esperado:** mensaje rojo "Ya existe un cliente con ese email".
- **FE-E07**: editar a Beto y agregarle un email. **Esperado:** la tarjeta pasa a verde "Puede comprar".
- **FE-E08**: editar un cliente y revisar el campo likes. **Esperado:** conserva su valor (no se pisa a 0).
- **FE-E09**: eliminar a Ana. **Esperado:** pide confirmación; al aceptar, mensaje rojo "tiene pedidos".
- **FE-E10**: eliminar un cliente sin pedidos. **Esperado:** se elimina junto con sus direcciones.
- **FE-E11**: tocar **Direcciones** en la tarjeta de Carla. **Esperado:** salta a la pestaña Direcciones con Carla elegida.

#### Serie F: Direcciones

- **FE-F01**: buscar `ana@mail.com` y Enter. **Esperado:** "Elegido: ..." y a la derecha la lista de sus direcciones.
- **FE-F02**: buscar un email inexistente. **Esperado:** mensaje rojo "No hay ningún cliente con ese email".
- **FE-F03**: buscar `sin-arroba`. **Esperado:** mensaje rojo de formato.
- **FE-F04**: agregar una dirección sin completar el campo obligatorio. **Esperado:** mensaje rojo "La dirección es obligatoria."
- **FE-F05**: sin elegir cliente, intentar guardar. **Esperado:** mensaje rojo "Buscá y elegí un cliente por email."
- **FE-F06**: agregar una dirección a Carla. **Esperado:** mensaje verde. En la pestaña Clientes, Carla pasa a "Puede comprar".
- **FE-F07**: tocar **Editar** en una dirección. **Esperado:** formulario completo, buscador de cliente **bloqueado**, botón "Guardar Cambios".
- **FE-F08**: tocar **Cancelar Edición**. **Esperado:** se desbloquea el buscador y el formulario queda vacío.
- **FE-F09**: eliminar una dirección. **Esperado:** pide confirmación; se elimina; la lista se actualiza.
- **FE-F10**: eliminar la única dirección de un cliente con pedidos pendientes. **Esperado:** mensaje rojo del backend.
- **FE-F11**: buscar un cliente sin direcciones. **Esperado:** la lista muestra "Este cliente no tiene direcciones: no se le puede vender."

#### Serie G: Pedidos, Nuevo pedido

- **FE-G01**: abrir **Pedidos → Nuevo pedido**. **Esperado:** cajas numeradas: cliente, método de pago, producto, ingrediente; carrito vacío y total $0,00.
- **FE-G02**: crear sin cliente. **Esperado:** mensaje rojo "Buscá al cliente por email."
- **FE-G03**: con cliente pero sin método. **Esperado:** mensaje rojo "Buscá y elegí un método de pago."
- **FE-G04**: con cliente y método pero carrito vacío. **Esperado:** mensaje rojo "El carrito está vacío."
- **FE-G05**: cliente `ana@mail.com`. **Esperado:** "Elegido: #1 Ana Pérez - ana@mail.com".
- **FE-G06**: cliente `carla@mail.com`. **Esperado:** rechazado con el motivo y "No se le puede vender."; no queda elegido.
- **FE-G07**: método vacío y **Buscar**. **Esperado:** aparecen los cinco métodos como botones.
- **FE-G08**: método `credito` (sin tilde). **Esperado:** queda elegido "Tarjeta de crédito (+10%)".
- **FE-G09**: producto `cookie`. **Esperado:** un solo resultado; va directo al carrito.
- **FE-G10**: producto `torta`. **Esperado:** varios botones; el clic agrega el elegido al carrito.
- **FE-G11**: sumar 3 cookies, 1 lemon pie y 1 torta grande con crédito. **Esperado:** total estimado **$48.950,00**.
- **FE-G12**: cambiar el método a Efectivo. **Esperado:** el total baja a **$44.500,00**.
- **FE-G13**: usar **+** y **-** en una línea. **Esperado:** cambian la cantidad y el total; llegar a 0 quita la línea.
- **FE-G14**: pasar el stock disponible con **+**. **Esperado:** mensaje rojo "Disponible: N." y no sube.
- **FE-G15**: buscar `a` en producto. **Esperado:** mensaje rojo "Escribí al menos 2 letras."
- **FE-G16**: buscar un texto sin resultados. **Esperado:** mensaje rojo "Sin resultados con precio base y stock."
- **FE-G17**: producto sin precio base o sin stock. **Esperado:** no aparece entre las opciones.
- **FE-G18**: **Crear Pedido** con todo completo. **Esperado:** mensaje verde "Pedido #N creado. Total: ...", formulario y carrito limpios.
- **FE-G19**: crear un pedido cuyo stock cambió entre tanto (por ejemplo, otro pedido lo consumió). **Esperado:** mensaje rojo del backend con el disponible real.

#### Serie H: Pedidos, lista

- **FE-H01**: abrir la pestaña **Pedidos**. **Esperado:** una tarjeta por pedido, el más nuevo primero, con estado, total, cliente, dirección de entrega e ítems con su precio.
- **FE-H02**: revisar los colores. **Esperado:** Pendiente en celeste, Confirmado en verde, Cancelado en rojo.
- **FE-H03**: pedido pendiente con varias líneas. **Esperado:** cada línea tiene **Quitar**; además hay buscador, cantidad, **Agregar ítem**, **Confirmar** y **Cancelar**.
- **FE-H04**: pedido pendiente con **una sola línea**. **Esperado:** la línea **no** muestra Quitar.
- **FE-H05**: agregar ítem: buscar `cookie`, cantidad 2, **Agregar ítem**. **Esperado:** mensaje verde, la línea aparece y el total sube.
- **FE-H06**: agregar ítem sin elegir producto. **Esperado:** mensaje rojo "Buscá y elegí un producto primero."
- **FE-H07**: agregar ítem con cantidad superior al stock. **Esperado:** mensaje rojo del backend con el disponible.
- **FE-H08**: **Quitar** una línea. **Esperado:** desaparece y el total baja.
- **FE-H09**: **Confirmar**. **Esperado:** pide confirmación (aclara que descuenta stock); el pedido pasa a Confirmado y ya no tiene botones de edición.
- **FE-H10**: **Cancelar**. **Esperado:** pide confirmación; pasa a Cancelado.
- **FE-H11**: pedidos confirmados y cancelados. **Esperado:** son de solo lectura: sin Quitar, buscador ni botones.
- **FE-H12**: abrir **Productos → Catálogo** después de confirmar. **Esperado:** el stock bajó y el reservado se liberó.
- **FE-H13**: abrir **Productos → Catálogo** después de cancelar. **Esperado:** el reservado se liberó y el stock físico no cambió.
- **FE-H14**: con la lista vacía (base limpia). **Esperado:** mensaje "No hay pedidos registrados."

#### Serie I: Buscadores en la interfaz

- **FE-I01**: cliente: escribir el email y apretar **Enter** (sin tocar el botón). **Esperado:** busca igual que con el botón.
- **FE-I02**: cliente en mayúsculas (`ANA@MAIL.COM`). **Esperado:** lo encuentra.
- **FE-I03**: ingrediente `pistacho` en Nuevo pedido. **Esperado:** botones con la torta y el Lemon pie, cada uno con una segunda línea "Ingredientes: ...".
- **FE-I04**: ingrediente con un solo producto coincidente (`cacao`). **Esperado:** va directo al carrito.
- **FE-I05**: ingrediente `harina manteca`. **Esperado:** "Sin resultados" si ningún producto tiene ambas palabras.
- **FE-I06**: en un pedido pendiente, cambiar el selector a **Ingrediente** y buscar `pistacho`. **Esperado:** muestra los productos con sus ingredientes; al elegir, queda "Elegido: ...".
- **FE-I07**: buscar con texto que contenga `%`. **Esperado:** se trata como texto común (sin resultados) y no devuelve todo el catálogo.
- **FE-I08**: buscar `limon` (sin tilde). **Esperado:** **no** encuentra "Limón" (limitación conocida, ver sección 12.8).
- **FE-I09**: búsqueda con más de 8 coincidencias. **Esperado:** la GUI muestra hasta 8 botones.

#### Serie J: Resiliencia y mensajes de error

- **FE-J01**: detener el backend y tocar **Actualizar**. **Esperado:** mensaje rojo "No se pudo conectar con el servidor. ¿Está levantado el backend?"; la aplicación **no se cierra**.
- **FE-J02**: con el backend apagado, intentar crear un producto o un pedido. **Esperado:** mensaje rojo claro, sin pantallas de error.
- **FE-J03**: con el backend apagado, abrir la pantalla Pedidos. **Esperado:** el error se ve **en las dos pestañas** (Nuevo pedido y Pedidos).
- **FE-J04**: volver a levantar el backend y tocar **Actualizar**. **Esperado:** se recupera y muestra los datos.
- **FE-J05**: provocar cualquier error de negocio. **Esperado:** el mensaje mostrado es el del backend, en español y con el motivo.
- **FE-J06**: revisar la terminal de `run_gui.py` durante las pruebas. **Esperado:** sin `Traceback` ni `Exception in Tkinter callback`.

#### Serie K: Consistencia entre pantallas

- **FE-K01**: crear un cliente en Clientes y buscarlo por email en Pedidos. **Esperado:** lo encuentra.
- **FE-K02**: cargar el precio base de un producto en Precios y buscarlo en Nuevo pedido. **Esperado:** aparece como vendible.
- **FE-K03**: reponer stock en el Catálogo y revisar el disponible en el buscador de pedido. **Esperado:** refleja el nuevo disponible.
- **FE-K04**: cambiar la dirección de Ana y mirar un pedido viejo. **Esperado:** muestra la dirección nueva (la dirección se lee del cliente).
- **FE-K05**: cambiar el precio base y mirar un pedido viejo. **Esperado:** el pedido conserva el precio original (el precio es una foto).

### 13.4 Prueba de punta a punta (end to end)

Simula un día de trabajo. Se parte de la base limpia, solo con los métodos de pago cargados.

1. **Productos → Catálogo**: crear "Cookie de pistacho" (Individual, categoría Cookies, ingredientes "Harina, manteca, pistacho", stock 12) y "Torta de limón" (Grande, categoría Tortas, stock 2).
2. **Productos → Precios**: cargar $2.800 para la cookie y $26.000 para la torta con Efectivo. Verificar la lista de precios finales (débito +5%, crédito +10%).
3. **Clientes**: crear a "Lucía" con email y sin dirección. Confirmar la marca roja "Falta dirección".
4. **Clientes → Direcciones**: buscar a Lucía por email y cargarle una dirección. La marca pasa a verde.
5. **Pedidos → Nuevo pedido**: buscar a Lucía, elegir Tarjeta de crédito, buscar el ingrediente `pistacho` y elegir la cookie, sumar 3 unidades y buscar la torta por `torta`. Verificar el total estimado y crear el pedido.
6. **Pedidos → Pedidos**: el pedido aparece pendiente con la dirección de Lucía. Agregar una cookie más y confirmar que el total sube.
7. **Productos → Catálogo**: la cookie muestra stock 12, reservado 4, disponible 8.
8. **Pedidos**: confirmar el pedido. En el Catálogo, la cookie queda con stock 8 y reservado 0.
9. Crear un segundo pedido pidiendo más torta de la disponible: debe rechazarse con el disponible real y no quedar nada reservado.
10. Crear un pedido válido y **cancelarlo**: el stock físico no cambia y el reservado se libera.
11. Intentar eliminar a Lucía y a la cookie: ambos se rechazan por tener pedidos.
12. Ejecutar `python check_db.py`: sin huérfanos y con reservas y totales consistentes.

### 13.5 Registro de resultados y criterio de aceptación

#### Registro

Para cada caso se anota **ID**, resultado obtenido y si coincide con el esperado. Plantilla:

- **ID**: por ejemplo, BE-G01.
- **Fecha**: cuándo se ejecutó.
- **Resultado obtenido**: lo que devolvió la API o mostró la GUI.
- **OK / Falla**: si coincide con lo esperado.
- **Observaciones**: notas adicionales.

#### Criterios para dar una versión por aprobada

- Pasan todos los casos de las series BE-G, BE-H y BE-I (reglas de negocio e integridad).
- No quedan datos huérfanos ni reservas inconsistentes en `check_db.py`.
- Ninguna acción de la interfaz termina en pantalla de error o `Traceback`.
- Cada rechazo de negocio muestra un mensaje legible en español.
- Los casos marcados como "limitación conocida" se aceptan siempre que estén documentados.

#### Al reportar una falla

Incluir: ID del caso, pasos, resultado esperado, resultado obtenido, el **Code** y el **Response body** de Swagger o la captura de la GUI y, si es un 500, el último `Traceback` de la terminal del backend.

### 13.6 Diagnóstico rápido

- **`python -c "import main"`**: verifica que todos los imports del backend cargan sin levantar el servidor.
- **`python check_db.py`**: muestra productos, pedidos, líneas, huérfanos y el chequeo de claves foráneas (solo lectura).
- **`/openapi.json`**: confirma qué rutas están realmente registradas.
- **Terminal del backend**: cada request queda registrado; un 500 trae el `Traceback`.
- **Terminal de `run_gui.py`**: muestra las excepciones de la interfaz.

---

## 14. Problemas frecuentes

- **`ConnectionError` en la GUI o el seed**: backend apagado o puerto distinto.
- **404 en todo desde la GUI**: `API_BASE_URL` termina en `/` (queda `//product/`).
- **`no such column`**: base vieja; borrar `pasteleria.db`.
- **`ImportError ... from 'app.views'`**: ruta vieja que importa de `app.views`; importar del archivo del schema.
- **500 con `AttributeError`**: falta un método en un modelo.
- **500 con `ResponseValidationError`**: el schema no coincide con lo que devuelve el controller.
- **`TypeError: 'CTkLabel' object is not callable`**: método propio llamado `_label` en un `CTkScrollableFrame`.
- **La lista de pedidos aparece vacía**: `refresh()` falla antes de dibujar; mirar la terminal de la GUI.
- **Error al activar el `.venv`**: política de ejecución de PowerShell (ver sección 2).

---

## 15. Roadmap de evolución (ideas, sin desarrollo)

Ideas para hacer crecer el sistema. Son **descriptivas**: no están implementadas ni diseñadas. Cada una indica el valor que aporta y de qué depende.

### 15.1 Solidez y calidad

**Objetivo**: que lo que ya existe sea confiable y fácil de mantener.

- **Tests automáticos**: pasar las series BE de la sección 13 a pruebas automáticas que corran con un solo comando y usen una base temporal.
- **Búsqueda sin tildes**: que `limon` encuentre "Limón" y que el buscador tolere diferencias de escritura.
- **Mensajes limpios**: quitar los sufijos de depuración de los errores y unificar el vocabulario de la interfaz.
- **Registro de actividad (logs)**: guardar en archivo quién hizo qué y cuándo: pedidos creados, cambios de estado, bajas.
- **Migraciones de base**: un mecanismo versionado para cambiar el esquema sin borrar la base.
- **Copias de seguridad**: respaldo automático y periódico de la base, con opción de restaurar.
- **Configuración externa**: mover puerto, URL y nombre de la base a un archivo de configuración o variables de entorno.

### 15.2 Operación diaria de la pastelería

**Objetivo**: cubrir cómo se trabaja realmente en la pastelería y en las entregas.

- **Estados de pedido ampliados**: sumar etapas como *en preparación*, *listo para entregar*, *entregado* y *devuelto*, manteniendo las reglas de stock.
- **Fecha y franja de entrega**: que cada pedido tenga día y horario comprometidos, con aviso de los vencidos.
- **Calendario de entregas**: vista por día o semana con los pedidos a entregar.
- **Retiro o delivery**: elegir si el pedido se retira o se envía, y con cuál de las direcciones del cliente.
- **Costo de envío**: tarifa según zona o distancia, sumada al total.
- **Señas y pagos parciales**: registrar una seña al encargar y el saldo al entregar.
- **Edición de pedidos**: modificar nota, método de pago o cantidades de un pedido pendiente.
- **Motivo de cancelación**: pedir y guardar la razón al cancelar.
- **Pedidos personalizados**: campos para dedicatoria, decoración, alergias y fotos de referencia.
- **Alertas de stock bajo**: aviso cuando un producto baja de un mínimo definido.
- **Producción diaria**: registrar lo producido cada día y sumarlo al stock en un solo paso.

### 15.3 Gestión del negocio

**Objetivo**: mejorar la toma de decisiones con información.

- **Recetas e insumos**: definir qué ingredientes y cantidades lleva cada producto, y descontar insumos al producir.
- **Costos y márgenes**: costo por producto y ganancia por venta.
- **Proveedores y compras**: registrar compras de insumos y su costo.
- **Reportes de ventas**: ventas por día, producto, método de pago y cliente; productos más y menos vendidos.
- **Tablero de control**: pantalla con indicadores clave: ventas del mes, pedidos pendientes, stock crítico.
- **Exportación**: descargar listados y reportes en CSV o PDF.
- **Historial por cliente**: ver todos los pedidos de un cliente, su gasto total y su producto favorito.
- **Fidelización**: aprovechar el campo de *likes* y el historial para puntos, descuentos o beneficios.
- **Fechas especiales**: recordatorio de cumpleaños de clientes para ofrecer tortas.
- **Promociones y combos**: descuentos por cantidad, packs (por ejemplo 6 cookies) y cupones.
- **Precios por vigencia**: listas de precios con fecha de inicio y fin, y programar aumentos.

### 15.4 Canales y comunicación

**Objetivo**: vender y comunicarse donde están los clientes.

- **Catálogo online**: página pública con productos, fotos, precios e ingredientes.
- **Pedidos desde la web**: que el cliente arme su carrito y cree el pedido solo.
- **Integración con WhatsApp e Instagram**: generar mensajes de confirmación y recibir encargos desde esos canales.
- **Cobros online**: integrar Mercado Pago para links de pago y confirmación automática.
- **Notificaciones al cliente**: avisos de pedido recibido, listo y en camino, por email o mensaje.
- **Comanda y ticket**: imprimir la orden de producción y el comprobante del pedido.
- **Facturación electrónica**: emitir comprobantes fiscales según la normativa vigente de ARCA.
- **Fotos de productos**: imágenes en tarjetas y buscadores (ya anticipado en las notas de clase).

### 15.5 Mejoras de interfaz

- **Filtros y orden en listas**: filtrar pedidos por estado, fecha o cliente; ordenar productos por nombre, stock o precio.
- **Autocompletado**: sugerir resultados mientras se escribe, sin apretar Buscar.
- **Atajos de teclado**: moverse entre pantallas, crear y confirmar sin usar el mouse.
- **Paginación**: mostrar los resultados en páginas cuando hay muchos.
- **Edición de pedido en pantalla**: cambiar cantidades directamente en las líneas.
- **Preferencias guardadas**: recordar tema, tamaño de ventana y última pantalla.
- **Ayuda contextual**: textos de ayuda y recorrido guiado para usuarios nuevos.
- **Accesibilidad**: contraste, tamaños de letra ajustables y navegación por teclado completa.
- **Multiidioma**: textos de la interfaz traducibles.

### 15.6 Plataforma y escalabilidad

- **Usuarios y roles**: inicio de sesión con perfiles (dueño, vendedor, obrador) y permisos distintos.
- **Base de datos mayor**: migrar de SQLite a un motor de servidor cuando haya varios usuarios simultáneos.
- **Versionado de la API**: prefijo de versión para no romper a quienes la consuman.
- **Contenedores**: empaquetar backend y base para instalarlos igual en cualquier equipo.
- **Ejecutable de escritorio**: distribuir la GUI como programa instalable, sin pedir Python.
- **Aplicación web o móvil**: reemplazar o complementar la GUI de escritorio.
- **Varias sucursales**: stock, precios y pedidos por local.
- **Modo sin conexión**: trabajar sin internet y sincronizar después.

### 15.7 Priorización sugerida

1. Tests automáticos, copias de seguridad, búsqueda sin tildes, mensajes limpios, alertas de stock bajo, filtros en listas.
2. Estados ampliados, fecha de entrega, calendario, retiro o delivery, reportes de ventas, exportación.
3. Historial y fidelización de clientes, comanda impresa, WhatsApp, fotos de productos, tablero de control.
4. Recetas y costos, señas, facturación, cobros online, catálogo web, usuarios y roles.
5. Base de servidor, aplicación web o móvil, varias sucursales, modo sin conexión.

### 15.8 Dependencias entre ideas

- **Costos y márgenes**: necesitan **recetas e insumos**, y estos a su vez **producción diaria**.
- **Pedidos desde la web y cobros online**: necesitan **catálogo online** y **usuarios y roles**.
- **Señas y pagos parciales**: conviene resolverlos antes de la **facturación electrónica**.
- **Calendario de entregas**: requiere **fecha y franja de entrega**.
- **Varias sucursales**: conviene abordarlas junto con una **base de datos de servidor**.
- **Notificaciones al cliente**: funcionan mejor con **estados de pedido ampliados**.

### 15.9 Relevamiento del roadmap evolutivo de la solución

Para realizar un relevamiento, algunas preguntas que deben estar incluidas:

- ¿Cuántos pedidos por día se manejan hoy y cuántos se esperan en un año?
- ¿Quiénes usan el sistema: una persona o varias a la vez?
- ¿La mayor parte de los pedidos llega por WhatsApp, Instagram, local o web?
- ¿Se trabaja con encargos a medida (tortas personalizadas) o con productos de vitrina?
- ¿Qué punto de dolor diario sería lo más valioso resolver primero: stock, entregas, cobros o costos?
- ¿Hay obligación de facturar electrónicamente?
- ¿Se planea abrir más de un local?