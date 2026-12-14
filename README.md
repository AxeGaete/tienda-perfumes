# 🧴 Parfum Studio — Tienda online de perfumes

Tienda online full stack que desarrollé para mi propio emprendimiento de perfumería en Ciudadela, Buenos Aires. Resuelve la operatoria real del negocio: catálogo con filtros, carrito, descuentos, envíos por zona y cierre del pedido por WhatsApp, con un panel de administración para gestionar el catálogo sin tocar el código.

🔗 **Demo en vivo:** https://tienda-perfumes-an2e.onrender.com
> ⏱️ Está en un plan gratuito de Render: la primera carga puede tardar unos segundos mientras el servidor "despierta".

<!-- Reemplazá estas rutas por tus capturas reales (carpeta docs/) -->
![Home](C:\Users\Usuario\OneDrive\Escritorio\Proyectos/home.png)
![Catálogo con filtros](docs/catalogo.gif)
![Carrito y pedido por WhatsApp](docs/carrito.png)
![Panel de administración](docs/admin.png)

## ✨ Funcionalidades

**Para el cliente**
- Catálogo de fragancias con detalle y notas olfativas (salida, corazón y fondo).
- Buscador y filtros por tipo, género, familia olfativa y precio; orden por más recientes, menor o mayor precio.
- Carrito persistente (se conserva al recargar la página) con subtotal dinámico y códigos de descuento.
- Opciones de entrega con costo asociado: retiro sin cargo o envío en moto por zona.
- Cierre del pedido por **WhatsApp**, con el detalle armado automáticamente.
- Aviso por WhatsApp cuando un perfume está sin stock.
- Reseñas de clientes con límite anti-spam.

**Para el administrador**
- Login protegido con token firmado que expira a las 2 horas.
- Alta, edición y baja de productos con hasta 5 fotos por perfume (almacenadas en Cloudinary).
- Control de stock y destacados del home.
- Tema claro/oscuro y diseño responsive.

## 🛠️ Stack

| Capa | Tecnología |
|------|------------|
| Frontend | HTML5, CSS3, JavaScript (sin frameworks) |
| Backend | Node.js 20+, Express 5 |
| Base de datos | MySQL (`mysql2`, consultas parametrizadas) |
| Imágenes | Cloudinary |
| Seguridad | Helmet (CSP, HSTS), `express-rate-limit`, `multer` |
| Testing | `node:test` — 31 pruebas |
| CI | GitHub Actions + Dependabot |
| Deploy | Render |

## 🏗️ Arquitectura

```
frontend/   → HTML/CSS/JS estático servido por el mismo servidor Express
backend/    → API REST + validaciones + subida de imágenes
tests/      → pruebas de la API con MySQL y Cloudinary simulados
.github/    → workflow de pruebas y auditoría semanal de dependencias
```

### API

| Método | Ruta | Acceso | Descripción |
|--------|------|--------|-------------|
| GET | `/api/productos` | Público | Lista el catálogo |
| POST | `/api/productos` | Admin | Crea un producto con imágenes |
| PUT | `/api/productos/:id` | Admin | Edita un producto |
| DELETE | `/api/productos/:id` | Admin | Elimina un producto |
| GET | `/api/productos/:id/resenas` | Público | Lista reseñas |
| POST | `/api/productos/:id/resenas` | Público (limitado) | Crea una reseña |
| DELETE | `/api/admin/resenas/:id` | Admin | Elimina una reseña |
| POST | `/api/admin/login` | Público (limitado) | Devuelve un token de sesión |

## 🔐 Seguridad

Le dediqué una etapa completa al endurecimiento del proyecto, y quedó cubierta con pruebas automáticas:

- **Autenticación:** token firmado (HMAC) con expiración, comparación en tiempo constante y límite de 5 intentos fallidos cada 15 minutos por IP.
- **Inyección SQL:** todas las consultas usan parámetros (`?`), nunca valores concatenados.
- **XSS:** todo lo que se inserta con `innerHTML` pasa por `escapeHtml()`; las URLs de imagen se validan contra hosts permitidos. CSP con `script-src 'self'`.
- **Subida de archivos:** el tipo real se valida por la firma del archivo (*magic bytes*), no por el `Content-Type` que declara el cliente. Máximo 5 imágenes de 5 MB. Si algo falla, se borran de Cloudinary las imágenes ya subidas.
- **Cabeceras y transporte:** Helmet, HSTS, `nosniff`, redirección a HTTPS en producción, CORS cerrado por defecto.
- **Errores:** el cliente nunca recibe detalles internos (rutas, credenciales, mensajes de la base).
- **Arranque seguro:** el servidor no inicia si falta `ADMIN_SECRET_KEY`, si es demasiado corta o si coincide con una clave que estuvo expuesta.

> 📝 **Aprendizaje:** en las primeras versiones una clave de administración quedó escrita en el código y se publicó en el historial de Git. La detecté, la rotoé en Render, agregué el chequeo de arranque y las pruebas para que no vuelva a pasar. Más detalle en [SECURITY.md](SECURITY.md).

## ▶️ Cómo correrlo localmente

Requisitos: Node.js 20+, una base MySQL y una cuenta gratuita de Cloudinary.

```bash
git clone https://github.com/AxeGaete/tienda-perfumes.git
cd tienda-perfumes
npm install
cp .env.example backend/.env   # completá tus valores
npm start
```

Variables de entorno obligatorias (ver [`.env.example`](.env.example)): `ADMIN_SECRET_KEY` (mínimo 12 caracteres), conexión a la base (`DATABASE_URL` o `DB_HOST`/`DB_USER`/`DB_PASSWORD`/`DB_NAME`) y las tres de Cloudinary.

Generar una clave segura:

```bash
node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"
```

### Esquema de base de datos

El servidor no crea las tablas automáticamente. Ejecutar una sola vez:

```sql
CREATE TABLE productos (
  id               INT AUTO_INCREMENT PRIMARY KEY,
  nombre           VARCHAR(120)  NOT NULL,
  familia          VARCHAR(60)   NOT NULL,
  descripcion      TEXT,
  precio           DECIMAL(10,2) NOT NULL,
  imagen_url       TEXT          NOT NULL,   -- JSON con hasta 5 URLs de Cloudinary
  tipo             VARCHAR(40)   DEFAULT 'Diseñador',
  genero           VARCHAR(40)   DEFAULT 'Unisex',
  estacion         VARCHAR(40)   DEFAULT 'Todo el año',
  notas_salida     VARCHAR(300),
  notas_corazon    VARCHAR(300),
  notas_fondo      VARCHAR(300),
  destacado_hero   TINYINT(1)    DEFAULT 0,
  estado_stock     INT           DEFAULT 10,
  creado_en        TIMESTAMP     DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE resenas (
  id           INT AUTO_INCREMENT PRIMARY KEY,
  producto_id  INT NOT NULL,
  autor        VARCHAR(60)  NOT NULL,
  estrellas    TINYINT      NOT NULL,
  comentario   VARCHAR(1000) NOT NULL,
  creado_en    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (producto_id) REFERENCES productos(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

## ✅ Pruebas

```bash
npm test            # 31 pruebas: autenticación, validación, XSS, rate limiting, cabeceras, arranque seguro
npm run audit:prod  # auditoría de dependencias de producción
```

Las pruebas usan la app real con MySQL y Cloudinary simulados, así que no tocan ninguna base ni cuenta real. Corren automáticamente en cada push, en cada pull request y todos los lunes con GitHub Actions.

## 🚧 Próximos pasos

- Panel de pedidos (hoy el pedido se cierra por WhatsApp).
- Paginación del catálogo.
- Pruebas de integración contra una base MySQL real en CI.

## 👤 Autor

**Axel Gaete** — Desarrollador Web Full Stack Junior
[LinkedIn](https://www.linkedin.com/in/axel-gaete-134981321/) · [Portfolio](https://axelgaete-portfolio.netlify.app) · [GitHub](https://github.com/AxeGaete)
