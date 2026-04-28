# CRUD-Asignacion4

Aplicación Laravel básica para administrar productos con operaciones CRUD (Crear, Leer, Actualizar, Eliminar).

## Funcionalidad

- Registro de usuarios y autenticación básica.
- Gestión de productos mediante rutas de recurso `products`.
- Listado paginado de productos.
- Formularios para crear y editar productos.
- Validación de datos en el servidor usando `ProductRequest`.
- Almacenamiento de `description`, `price` y `stock` de cada producto.

## Estructura principal

- `app/Models/Product.php` — modelo Eloquent para productos.
- `app/Http/Controllers/ProductController.php` — controlador de recurso con métodos `index`, `create`, `store`, `show`, `edit`, `update` y `destroy`.
- `app/Http/Requests/ProductRequest.php` — validación de formularios de producto.
- `database/migrations/2026_04_27_163842_create_products_table.php` — migración de la tabla `products`.
- `resources/views/product/` — vistas Blade para CRUD de productos.
- `routes/web.php` — define la ruta raíz y el recurso `products`.

## Requisitos

- PHP 8.3
- Composer
- Servidor web compatible con Laravel (por ejemplo, Apache en WAMP)
- Base de datos configurada en `.env`

## Instalación

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

## Uso

1. Inicia el servidor local:

```bash
php artisan serve
```

2. Abre la aplicación en el navegador:

```text
http://127.0.0.1:8000
```

3. Regístrate o inicia sesión.
4. Accede a la sección de productos para crear, ver, editar o eliminar productos.

## Rutas principales

- `GET /products` — lista de productos.
- `GET /products/create` — formulario de creación.
- `POST /products` — guardar producto nuevo.
- `GET /products/{product}` — ver detalle.
- `GET /products/{product}/edit` — formulario de edición.
- `PUT/PATCH /products/{product}` — actualizar producto.
- `DELETE /products/{product}` — eliminar producto.

## Notas

- El modelo `Product` permite asignación masiva de `description`, `price` y `stock`.
- La migración define `price` como `decimal(8,2)` y `stock` como entero.
- El proyecto está pensado como una plantilla de CRUD sencilla con autenticación.
