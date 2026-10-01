# 🍽️ Bienvenido a la Wiki del Gestor de Rotisería

¡Te damos la bienvenida a la documentación oficial del **Gestor de Rotisería (RotiAdmin & RotiExpress)**!

Este sistema es una solución integral y **Multi-Tenant** diseñada para rotiserías, casas de comidas preparadas y restaurantes de comida rápida. Proporciona una experiencia de autoservicio digital para comensales junto con un conjunto de herramientas operativas en tiempo real para el personal del comercio.

---

## 🗺️ Mapa de la Documentación

Utiliza el menú lateral (**Sidebar**) o los enlaces a continuación para acceder a cada sección:

| Sección | Descripción |
| :--- | :--- |
| **[[Tienda-Online\|🛒 Tienda Online (RotiExpress)]]** | Catálogo por categorías, carrito de compras, checkout para invitados y seguimiento de pedidos por código único. |
| **[[Panel-Administrativo\|🖥️ Panel Administrativo (RotiAdmin)]]** | Dashboard de métricas gerenciales, Punto de Venta (POS), pantalla de cocina en tiempo real (KDS), inventario y configuración. |
| **[[Alta-de-Negocios-Multi-Tenant\|🏢 Crear Negocio (Multi-Tenant)]]** | **Guía Maestra:** Cómo crear un nuevo restaurante para un nuevo cliente en Supabase, paso a paso con scripts SQL unificados. |
| **[[Ciclo-de-Vida-de-una-Orden\|🔄 Ciclo de Vida de una Orden]]** | Flujo completo de una comanda desde que se emite hasta que se despacha y suma a las estadísticas diarias. |
| **[[Preguntas-Frecuentes\|❓ Preguntas Frecuentes (FAQ)]]** | Solución a problemas comunes de login, permisos RLS, sincronización y configuración de Supabase. |

---

## 👥 Roles de Usuario en el Sistema

El modelo de datos incluye roles predefinidos mediante el enum `user_role`:

* 👑 **`admin`**: Titular o gerente del local. Tiene acceso a todas las áreas de su rotisería (KPIs, POS, Cocina, Inventario y Configuración).
* 💼 **`seller`**: Personal de mostrador y cajeros. Enfocado en la toma ágil de pedidos presenciales o telefónicos en el Punto de Venta.
* 🧑‍🍳 **`cook`**: Personal de cocina. Acceso a la comandera en tiempo real para visualizar y avanzar el estado de preparación de los pedidos.
* 👤 **`customer`**: Clientes o comensales que se registren en la plataforma para recordar sus pedidos anteriores.

---

## 🛡️ Aislamiento y Seguridad Multi-Tenant

El sistema aloja a múltiples clientes en una única base de datos garantizando confidencialidad absoluta mediante **Row Level Security (RLS)** de PostgreSQL:
* Cada restaurante tiene asignado un identificador único (`restaurant_id`).
* Ningún administrador, cocinero o cajero puede ver datos pertenecientes a otra rotisería.
* La capa pública del e-commerce únicamente accede a los productos habilitados del local seleccionado.
