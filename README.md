# Laravel API - Prueba Técnica

API RESTful desarrollada con Laravel para gestión de productos y categorías.

## Requisitos Previos

- Docker >= 20.10
- Docker Compose >= 2.0
- Git

## Instalación y Configuración

### 1. Clonar el repositorio
```bash
git clone <repository-url>
cd laravel-api
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
```

### 3. Levantar el entorno con Docker
```bash
docker-compose up -d
```

### 4. Instalar dependencias
```bash
docker-compose exec app composer install
```

### 5. Generar key de aplicación
```bash
docker-compose exec app php artisan key:generate
```

### 6. Ejecutar migraciones y seeders
```bash
docker-compose exec app php artisan migrate --seed
```

## URLs Base

- API: `http://localhost:8000/api`
- Base de datos MySQL: `localhost:3306`

## Endpoints Disponibles

### Productos
- `GET /api/products` - Listar todos los productos
- `GET /api/products/{id}` - Obtener un producto
- `POST /api/products` - Crear producto
- `PUT /api/products/{id}` - Actualizar producto
- `DELETE /api/products/{id}` - Eliminar producto

### Categorías
- `GET /api/categories` - Listar todas las categorías
- `GET /api/categories/{id}` - Obtener una categoría
- `POST /api/categories` - Crear categoría
- `PUT /api/categories/{id}` - Actualizar categoría
- `DELETE /api/categories/{id}` - Eliminar categoría

## Estructura del Proyecto

```
laravel-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/
│   │   └── Requests/
│   ├── Models/
│   └── Traits/
├── database/
│   ├── migrations/
│   └── seeders/
├── docker/
│   ├── nginx/
│   └── php/
├── routes/
│   └── api.php
└── docker-compose.yml
```

## Comandos Docker Útiles

### Iniciar contenedores
```bash
docker-compose up -d
```

### Detener contenedores
```bash
docker-compose down
```

### Ver logs
```bash
docker-compose logs -f
```

### Acceder al contenedor de la aplicación
```bash
docker-compose exec app bash
```

### Ejecutar comandos Artisan
```bash
docker-compose exec app php artisan <comando>
```

### Limpiar caché
```bash
docker-compose exec app php artisan cache:clear
docker-compose exec app php artisan config:clear
```

### Ejecutar tests
```bash
docker-compose exec app php artisan test
```

## Manejo de Errores

La API utiliza un trait ApiResponse para estandarizar las respuestas:

### Respuesta exitosa
```json
{
  "success": true,
  "message": "Mensaje descriptivo",
  "data": {}
}
```

### Respuesta de error
```json
{
  "success": false,
  "message": "Mensaje de error",
  "errors": {}
}
```

### Códigos de estado HTTP
- `200` - OK
- `201` - Created
- `400` - Bad Request
- `404` - Not Found
- `422` - Unprocessable Entity
- `500` - Internal Server Error

## Configuración de Base de Datos

Credenciales por defecto (definidas en docker-compose.yml):
- Host: `mysql`
- Puerto: `3306`
- Base de datos: `laravel_db`
- Usuario: `laravel`
- Contraseña: `laravel`

## Troubleshooting

### Error de permisos
```bash
docker-compose exec app chmod -R 777 storage bootstrap/cache
```

### Reconstruir contenedores
```bash
docker-compose down -v
docker-compose up -d --build
```

### Resetear base de datos
```bash
docker-compose exec app php artisan migrate:fresh --seed
```

## Licencia

MIT License
