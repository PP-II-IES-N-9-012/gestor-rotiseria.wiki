# 🍽️ Bienvenido a la Wiki Oficial de ComandApp (Gestor de Rotisería)

¡Te damos la bienvenida a la documentación oficial de **ComandApp — Gestor de Rotisería Multi-Tenant**!

Este sistema es una plataforma integral **SaaS Multi-Tenant** diseñada específicamente para rotiserías, casas de empanadas, pizzerías y bodegones. Combina una **Tienda Online sin comisiones** personalizable por cada local con un **Panel de Gestión Gastronómica en Tiempo Real** (KDS de Cocina, Punto de Venta, Recetas con descuento automático de stock, Inventario y Control de Roles RBAC).

---

## 🗺️ Mapa de la Documentación

Utiliza el menú lateral (**Sidebar**) o la tabla a continuación para explorar cada módulo:

| Sección | Descripción |
| :--- | :--- |
| **[[Tienda-Online\|🛒 Tienda Online & E-Commerce]]** | Carta digital por subdominio (`/tienda/[tenant]`), vista detallada de platos, carrito con descuentos automáticos, barra de anuncios y pie de página con burbujas de contacto. |
| **[[Panel-Administrativo\|🖥️ Panel Administrativo & RBAC]]** | Dashboard de KPIs, Punto de Venta (POS), Cocina en Vivo (KDS), Catálogo & Recetas, Inventario de Insumos, Estudio de Personalización y Permisos por Rol. |
| **[[Alta-de-Negocios-Multi-Tenant\|🏢 Crear Negocio (Multi-Tenant)]]** | **Guía Maestra:** Arquitectura multi-inquilino, subdominios, migraciones SQL y alta de restaurantes y personal (`admin`, `seller`, `cook`). |
| **[[Ciclo-de-Vida-de-una-Orden\|🔄 Ciclo de Vida de una Orden]]** | Flujo de punta a punta desde la compra en tienda o POS hasta la cocina, el descuento automático de insumos por receta y el impacto en KPIs. |
| **[[Preguntas-Frecuentes\|❓ Preguntas Frecuentes (FAQ)]]** | Solución a dudas frecuentes sobre roles, políticas RLS, migraciones en Supabase, personalización visual y operación diaria. |

---

## 👥 Sistema de Roles y Permisos (RBAC)

El sistema implementa control de acceso basado en roles (**RBAC**) tanto en la interfaz (**Sidebar dinámica + Route Guard en tiempo real**) como a nivel de motor de base de datos (**Políticas RLS con `get_auth_role()`**):

| Rol (`user_role`) | Distintivo | Módulos Habilitados | Permisos en Base de Datos (RLS) |
| :--- | :--- | :--- | :--- |
| **`admin`** | `👑 Administrador` | **Todos:** Gerencia (KPIs), Punto de Venta, Cocina en Vivo, Catálogo & Recetas, Inventario y Personalización & Ajustes. | Control total (`ALL`) sobre productos, recetas, insumos, órdenes y configuración estética del restaurante. |
| **`seller`** | `💳 Ventas / POS` | **Punto de Venta** (`/admin/pos`) y **Cocina en Vivo** (`/admin/cocina`). | Creación y actualización de pedidos e ítems de mostrador; lectura de catálogo e inventario. |
| **`cook`** | `👨‍🍳 Cocina` | **Exclusivamente Cocina en Vivo** (`/admin/cocina`). Cualquier otra ruta redirige a `/admin/cocina`. | Lectura de comandas activas, ítems y recetas; actualización del estado de preparación (`preparing`, `ready`). |
| **`customer`** | `👤 Cliente` | **Tienda Pública** (`/tienda`). Sin acceso al panel administrativo. | Lectura del catálogo público y creación de nuevos pedidos online. |

---

## 🎨 Personalización Visual Multi-Tema

Cada rotisería puede configurar su propia identidad visual desde `/admin/configuracion`, reflejándose en vivo tanto en su tienda pública como en su panel interno:
* **5 Atmósferas Visuales (Temas):** *Rústico Cálido*, *Negro Carbón (Dark)*, *Bodegón Tradicional*, *Espresso & Tostado* y *Oliva & Jardín*.
* **6 Paletas Gastronómicas + Colores Custom:** Afectan botones, insignias, bordes y acentos mediante variables CSS dinámicas (`--brand-primary`, `--brand-secondary`).
* **Identidad de Marca:** Foto de perfil del local destacada, imagen de portada (con subida directa o galería), tipografía (*Serif Rústica* o *Sans Moderna*) y texto personalizado en los botones de compra.

---

## 🛡️ Aislamiento Multi-Tenant y Seguridad RLS

El sistema aloja múltiples comercios en una misma instancia garantizando aislamiento estricto mediante **Row Level Security (RLS)** en PostgreSQL:
* Cada restaurante posee un `restaurant_id` (UUID) y un `subdomain` único (ej: `don-carlos.comandapp.com` o `/tienda/don-carlos`).
* Las funciones `public.get_auth_restaurant_id()` y `public.get_auth_role()` aseguran que ningún empleado o administrador pueda consultar ni modificar registros de otro local.
