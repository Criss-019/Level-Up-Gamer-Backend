# Level-Up Gamer - Backend REST API

Sistema Backend desarrollado con **Spring Boot 4.1.3** y **Java 21**, conectado a una base de datos relacional **MySQL 8.0** y orquestado mediante **Docker Compose**. Implementa seguridad sin estado (**Stateless**) con **JWT (JSON Web Tokens)**, arquitectura por capas, validación transaccional de stock con rollback automático y documentación interactiva con **OpenAPI 3 / Swagger UI (`BearerAuth`)**.

---

## Integrantes del Equipo (Duoc UC)

- **Cristián Carvajal**
- **Sebastián Castillo**

* **Repositorio Backend:** https://github.com/Criss-019/Level-Up-Gamer-Backend.git
* **Repositorio Frontend:** https://github.com/Criss-019/Level-Up-Gamer.git

---

## Accesos Directos del Sistema (Docker / Local)

Una vez iniciados los contenedores con Docker Compose, todos los servicios quedan disponibles en las siguientes URLs:

| Servicio | URL / Host | Descripción | Credenciales / Acceso |
| :--- | :--- | :--- | :--- |
| **Frontend Web (React)** | http://localhost:5173 | Aplicación cliente (catálogo, carrito, boletas y panel) | Roles `ROLE_CLIENTE`, `ROLE_VENDEDOR`, `ROLE_ADMIN` |
| **Documentación Swagger UI** | http://localhost:8089/swagger-ui/index.html | Pruebas interactivas con seguridad `BearerAuth` (JWT) | Probar endpoints bajo `/api/v1/...` |
| **API Base Backend** | http://localhost:8089/api/v1 | Endpoint base versionado de la API REST | Respuestas en formato JSON |
| **phpMyAdmin (BD Visual)** | http://localhost:8081 | Gestor web visual de base de datos MySQL | Usuario: `root` \| Pass: *(vacío)* |
| **Conexión MySQL Directa** | `localhost:3307` | Conexión externa (DBeaver, Workbench) | BD: `level_up_gamer_db` \| User: `root` |

> **Nota sobre puertos:** MySQL expone externamente el puerto `3307` en el host para evitar conflictos con instalaciones locales (como XAMPP en puerto `3306`), mientras que en la red interna de Docker se comunica en el puerto `3306` (`mysql:3306`).

---

## Stack Tecnológico

- **Lenguaje:** Java 21 (LTS)
- **Framework:** Spring Boot 4.1.3
  - Spring Web (Controladores REST bajo `/api/v1/...`)
  - Spring Data JPA & Hibernate ORM (Persistencia y mapeo relacional)
  - Spring Security 6 (Autenticación sin estado, `JwtFilter` y autorización RBAC con `.hasAuthority("ROLE_ADMIN")`)
  - JJWT `0.12.6` (`io.jsonwebtoken` para firma HMAC-SHA256 y validación de tokens Bearer)
- **Base de Datos:** MySQL 8.0 (`level_up_gamer_db`)
- **Documentación API:** OpenAPI 3 / Springdoc Swagger UI `2.8.5` (`SwaggerConfig.java` con `BearerAuth`)
- **Contenedores:** Docker & Docker Compose (Multi-stage builds con Maven/JDK 21 → JRE 21 Alpine)

---

## Arquitectura del Backend

El proyecto implementa una arquitectura en capas con separación de responsabilidades y DTOs explícitos:

```
[ Cliente HTTP / Frontend (fetch) ]
          │ (Peticiones JSON + Authorization: Bearer <JWT>)
          ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. Seguridad (JwtFilter & SecurityConfig)                   │
│    - OncePerRequestFilter, sesión STATELESS, CORS y RBAC    │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Controladores (@RestController bajo /api/v1/...)         │
│    - AuthController, ProductoController, CategoriaController│
│    - BoletaController, UsuarioController (+ HomeController) │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Servicios y DTOs (/service y /dto)                       │
│    - BoletaService (@Transactional con rollback de stock)   │
│    - LoginRequest, LoginResponse, RegistroRequest,          │
│      ProductoDTO, BoletaDTO, DetalleBoletaDTO               │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Repositorios JPA (/repository) & Entidades (/model)      │
│    - 5 Tablas (schema.sql) + Enum Rol                       │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Base de Datos Relacional (MySQL 8.0 - level_up_gamer_db) │
└─────────────────────────────────────────────────────────────┘
```

### Estructura de Paquetes (`com.duoc.level_up_gamer_backend`)

```
src/main/java/com/duoc/level_up_gamer_backend/
├── config/       # DataInitializer.java y SwaggerConfig.java (BearerAuth)
├── controller/   # AuthController, BoletaController, CategoriaController,
│                 # HomeController, ProductoController, UsuarioController
├── dto/          # BoletaDTO, DetalleBoletaDTO, LoginRequest,
│                 # LoginResponse, ProductoDTO, RegistroRequest
├── model/        # Boleta, Categoria, DetalleBoleta, Producto, Usuario y Enum Rol
├── repository/   # Interfaces JpaRepository para las 5 tablas
├── security/     # CustomUserDetailsService, JwtFilter, JwtService, SecurityConfig
└── service/      # BoletaService, CategoriaService, ProductoService, UsuarioService
```

---

## Modelo de Datos Relacional (`schema.sql` — 5 Tablas)

El esquema relacional definido en `src/main/resources/schema.sql` consta exactamente de **5 tablas** (`CATEGORIA`, `USUARIO`, `PRODUCTO`, `BOLETA`, `DETALLE_BOLETA`). El campo `rol` de `USUARIO` se almacena como `VARCHAR(50)` y se mapea en Java al Enum **`Rol`** (`ROLE_ADMIN`, `ROLE_VENDEDOR`, `ROLE_CLIENTE`):

```
[CATEGORIA] ◄─── [PRODUCTO] ◄─── [DETALLE_BOLETA] ───► [BOLETA] ───► [USUARIO (rol: Enum Rol)]
```

1. **`CATEGORIA`:** Catálogo de categorías de productos (`id`, `nombre`, `descripcion`).
2. **`USUARIO`:** Cuentas del sistema (`id`, `username`, `password`, `nombre`, `apellidos`, `email`, `run`, `fecha_nacimiento`, `region`, `comuna`, `direccion`, `puntos`, `es_duoc`, `activo`, `rol` como Enum `Rol`).
3. **`PRODUCTO`:** Productos gamer con clave foránea `categoria_id` hacia `CATEGORIA` (`stock`, `stock_critico`, `precio`, `codigo`, `activo`).
4. **`BOLETA`:** Encabezado de orden/boleta con clave foránea `usuario_id` hacia `USUARIO` (`fecha`, `subtotal`, `descuento`, `total`, `estado`).
5. **`DETALLE_BOLETA`:** Tabla asociativa entre `BOLETA` (`boleta_id`) y `PRODUCTO` (`producto_id`) que registra `cantidad`, `precio_unitario` y `subtotal`.

---

## Cómo Ejecutar el Proyecto

### Opción 1: Con Docker Compose (Recomendada)

Con **Docker Desktop** abierto, ejecuta desde la raíz de `level-up-gamer-backend/`:

```bash
docker compose up --build -d
```

Esto compila la aplicación con Maven (JDK 21) y levanta `levelup-mysql` (con `healthcheck`), `levelup-backend` y `levelup-phpmyadmin`.

Para revisar logs y detener los servicios:

```bash
# Ver logs de arranque del backend
docker compose logs -f backend

# Detener contenedores
docker compose down

# Detener y borrar volumen de MySQL para reiniciar desde cero
docker compose down -v
```

### Opción 2: Ejecución Local sin Docker

Requiere MySQL activo en el puerto `3307` (por defecto `application.yaml` usa `localhost:3307/level_up_gamer_db`, usuario `root`, contraseña vacía):

```bash
# Windows
.\mvnw.cmd spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

---

## Usuarios y Credenciales Semilla (`DataInitializer.java`)

Al arrancar la aplicación, `DataInitializer.java` verifica y crea automáticamente las categorías iniciales, 8 productos, 1 boleta de prueba y los siguientes usuarios con contraseñas encriptadas con **BCrypt**:

| Rol (`Enum Rol`) | Correo Electrónico | Usuario | Contraseña | Permisos y Características |
| :--- | :--- | :--- | :--- | :--- |
| **`ROLE_ADMIN`** | `admin@duoc.cl` | `admin` | `admin123` | Acceso total al panel administrativo, CRUD de productos/categorías, gestión de usuarios y todas las boletas (`esDuoc = true`). |
| **`ROLE_VENDEDOR`** | `vendedor@duoc.cl` | `vendedor` | `vendedor123` | Acceso a listado/detalle de productos y visualización de todas las boletas. Sin acceso a usuarios ni administración exclusiva. |
| **`ROLE_CLIENTE`** | `juan.perez@gmail.com` | `cliente` | `user123` | Tienda pública, carrito, emisión de boletas y consulta de sus propias órdenes. |

---

## Seguridad, JWT y Transaccionalidad

- **`SwaggerConfig.java` (`BearerAuth`):** Registra el esquema de seguridad HTTP `Bearer` (formato `JWT`) en OpenAPI 3 para autorizar pruebas directamente desde Swagger UI mediante el botón **Authorize**.
- **`JwtFilter.java`:** Filtro `OncePerRequestFilter` que intercepta peticiones protegidas, extrae el token de `Authorization: Bearer <token>`, valida firma/expiración mediante `JwtService` y carga las autoridades del usuario en el `SecurityContextHolder` (excluyendo `/`, `/index.html`, `/api/v1/auth/login`, `/api/v1/auth/registro`, `/swagger-ui/**` y `/v3/api-docs/**`).
- **`SecurityConfig.java`:** Política `SessionCreationPolicy.STATELESS`, CORS habilitado y control de acceso por rutas:
  - Público: `GET /`, `POST /api/v1/auth/login`, `POST /api/v1/auth/registro`, `GET /api/v1/productos/**`, `GET /api/v1/categorias/**`, Swagger UI.
  - Exclusivo **`ROLE_ADMIN`** (`.hasAuthority("ROLE_ADMIN")`): `POST`, `PUT`, `DELETE` en `/api/v1/productos/**`, `POST` en `/api/v1/categorias/**` y todas las rutas `/api/v1/usuarios/**`.
  - Autenticado (`.authenticated()`): `/api/v1/boletas/**` y `GET /api/v1/auth/me`.
- **`BoletaService.java` (Validación de stock y rollback):** El método `crearBoleta` está anotado con `@Transactional`. Por cada ítem verifica si `prod.getStock() < cant`; si el stock es insuficiente lanza `RuntimeException("Stock insuficiente para el producto: ...")`, provocando **rollback** automático de toda la transacción (no se guarda la boleta ni se descuenta stock parcial).

---

## Endpoints Únicos de la API REST (`/api/v1/...`)

Todos los endpoints de la API están unificados bajo `/api/v1/...` sin rutas duplicadas:

### Autenticación (`/api/v1/auth`)
- `POST /api/v1/auth/login` — Autentica por correo o username (`LoginRequest`) y retorna JWT + datos del usuario (`LoginResponse`). *(Público)*
- `POST /api/v1/auth/registro` — Registra un nuevo cliente con rol `ROLE_CLIENTE` (`RegistroRequest`). *(Público)*
- `GET /api/v1/auth/me` — Retorna el perfil del usuario autenticado. *(Requiere JWT)*

### Productos (`/api/v1/productos`)
- `GET /api/v1/productos` — Lista todos los productos (`ProductoDTO`). Soporta filtro opcional `?soloActivos=true`. *(Público)*
- `GET /api/v1/productos/{id}` — Obtiene el detalle de un producto por ID. *(Público)*
- `POST /api/v1/productos` — Crea un nuevo producto (`ProductoDTO`). *(Solo `ROLE_ADMIN`)*
- `PUT /api/v1/productos/{id}` — Actualiza un producto existente (`ProductoDTO`). *(Solo `ROLE_ADMIN`)*
- `DELETE /api/v1/productos/{id}` — Elimina un producto por ID. *(Solo `ROLE_ADMIN`)*

### Categorías (`/api/v1/categorias`)
- `GET /api/v1/categorias` — Lista todas las categorías disponibles. *(Público)*
- `POST /api/v1/categorias` — Crea una nueva categoría. *(Solo `ROLE_ADMIN`)*

### Boletas y Órdenes (`/api/v1/boletas`)
- `GET /api/v1/boletas` — Lista boletas (`ROLE_ADMIN` y `ROLE_VENDEDOR` ven todas; `ROLE_CLIENTE` ve solo las suyas). *(Requiere JWT)*
- `GET /api/v1/boletas/{id}` — Detalle de boleta por ID (Admin, Vendedor o dueño de la boleta). *(Requiere JWT)*
- `POST /api/v1/boletas` — Emite una boleta (`BoletaDTO`), descuenta stock de forma transaccional con rollback ante stock insuficiente y suma puntos LevelUp. *(Requiere JWT)*

### Usuarios (`/api/v1/usuarios`)
- `GET /api/v1/usuarios` — Lista todos los usuarios registrados. *(Solo `ROLE_ADMIN`)*
- `GET /api/v1/usuarios/{id}` — Obtiene un usuario por ID. *(Solo `ROLE_ADMIN`)*
- `PUT /api/v1/usuarios/{id}` — Modifica datos, estado o rol de un usuario. *(Solo `ROLE_ADMIN`)*
- `DELETE /api/v1/usuarios/{id}` — Elimina un usuario por ID. *(Solo `ROLE_ADMIN`)*

> Además, `HomeController` expone `GET /` con el estado operacional de la API y enlaces rápidos.

---

## Ejemplos JSON para Pruebas en Swagger UI

### 1. `POST /api/v1/auth/login` (`LoginRequest`)
```json
{
  "username": "admin@duoc.cl",
  "password": "admin123"
}
```
Respuesta (`LoginResponse`): incluye `token`, `id`, `username`, `nombre`, `apellidos`, `email`, `rol`, `puntos`, `esDuoc`.

### 2. `POST /api/v1/auth/registro` (`RegistroRequest`)
```json
{
  "run": "20456789K",
  "nombre": "María",
  "apellidos": "González",
  "email": "maria.gonzalez@duocuc.cl",
  "username": "maria.gonzalez@duocuc.cl",
  "password": "Password123",
  "fechaNacimiento": "2002-05-14",
  "region": "Región Metropolitana de Santiago",
  "comuna": "Providencia",
  "direccion": "Av. Providencia 1234",
  "referido": ""
}
```

### 3. `POST /api/v1/productos` (`ProductoDTO` con `categoriaId`)
*(Requiere autorizar en Swagger con el token de `admin@duoc.cl` en **Authorize → BearerAuth**)*
```json
{
  "codigo": "TC001",
  "nombre": "Teclado Mecánico HyperX Alloy",
  "descripcion": "Teclado mecánico RGB switches lineales para gaming.",
  "precio": 69990,
  "stock": 10,
  "stockCritico": 2,
  "imagen": "img/Logo.png",
  "activo": true,
  "categoriaId": 8
}
```

### 4. `POST /api/v1/boletas` (`BoletaDTO` con `DetalleBoletaDTO`)
```json
{
  "descuento": 0,
  "items": [
    {
      "productoId": 1,
      "cantidad": 2
    }
  ]
}
```
