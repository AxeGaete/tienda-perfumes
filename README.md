# 🧴 Parfum Studio — Tienda online de perfumes

Tienda online full stack que desarrollé para mi propio emprendimiento de perfumería en Ciudadela, Buenos Aires. Refleja la operatoria real del negocio: catálogo, carrito, envíos/retiros, descuentos y cierre del pedido por WhatsApp.

🔗 **Demo en vivo:** [URL de Render]
> ⏱️ Está en un plan gratuito: la primera carga puede tardar unos segundos.

![Captura de la home](docs/home.png)
![Catálogo con filtros](docs/catalogo.gif)

## ✨ Funcionalidades

- **Catálogo** con detalle por fragancia (notas de salida, corazón y fondo) y productos relacionados.
- **Buscador con filtros combinables** por tipo, género, familia olfativa, notas, ocasión y presupuesto, con orden por precio y novedad.
- **Carrito** con subtotal dinámico, códigos de descuento y opciones de envío/retiro con costo asociado.
- **Cierre del pedido por WhatsApp** con el detalle armado automáticamente.
- **Panel de administración** para gestionar el catálogo sin tocar el código.

## 🛠️ Stack

| Capa | Tecnología |
|------|------------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js [+ Express, si lo usás] |
| Base de datos | [MySQL / MariaDB / otra] |
| Deploy | Render |

## 🧠 Decisiones técnicas

- **[Ej: Filtros combinables]**: [cómo los resolviste, en el cliente o con consultas en el servidor, y por qué].
- **[Ej: Panel admin]**: [cómo autenticás, cómo guardás contraseñas].
- **[Ej: Cierre por WhatsApp]**: [por qué elegí WhatsApp en vez de una pasarela de pagos: así compran mis clientes reales].

## ▶️ Cómo correrlo localmente

```bash
git clone https://github.com/AxeGaete/tienda-perfumes.git
cd tienda-perfumes
npm install
cp .env.example .env   # completá tus variables
npm start
```

## 🚧 Próximos pasos

- [Ej: tests de la API]
- [Ej: paginación en el catálogo]
- [Ej: pasarela de pago]

## 👤 Autor

**Axel Gaete** — [LinkedIn](https://www.linkedin.com/in/axel-gaete-134981321/) · [Portfolio](https://axelgaete-portfolio.netlify.app)
