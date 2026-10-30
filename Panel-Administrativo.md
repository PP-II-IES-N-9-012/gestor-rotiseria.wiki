# 🖥️ Panel Administrativo y Operativo (ComandApp Admin)

El **Panel Administrativo** centraliza toda la operación gastronómica del comercio: métricas gerenciales, facturación en mostrador, comandera de cocina en vivo, catálogo con recetas, control de insumos y estudio de diseño de la tienda.

---

## 1. Inicio de Sesión, Subdominios y Control de Roles (RBAC)
* **Ruta de acceso:** `/login`
* Autenticación mediante **Supabase Auth** con soporte de traspaso de sesión automática hacia el subdominio propio del restaurante (`buildTenantUrl`).
* **Verificación de Perfil y Rol:** Al ingresar a `/admin`, el layout consulta la tabla `public.profiles` (`id, restaurant_id, role, full_name`):
  - **👑 Administrador (`admin`):** Accede a los 5 módulos principales y a *Personalización & Ajustes*.
  - **💳 Ventas / POS (`seller`):** Solo visualiza y accede a **Punto de Venta** (`/admin/pos`) y **Cocina en Vivo** (`/admin/cocina`).
  - **👨‍🍳 Cocina (`cook`):** Solo visualiza y accede a **Cocina en Vivo** (`/admin/cocina`). Si intenta navegar manualmente a otra ruta, el **Route Guard** lo redirige automáticamente a `/admin/cocina`.
  - **👤 Cliente (`customer`):** Es redirigido de inmediato a `/tienda`.
* Debajo del logo y nombre del local en la barra lateral se muestra la insignia del rol activo.

---

## 2. Dashboard Gerencial (KPIs en Vivo)
* **Ruta:** `/admin` *(Exclusivo rol `admin`)*
* Brinda un resumen ejecutivo en tiempo real de la jornada:
  - 💵 **Ventas de hoy:** Facturación acumulada del día.
  - 🛍️ **Pedidos Totales:** Cantidad de órdenes recibidas hoy (tienda online + mostrador).
  - 📈 **Ticket Promedio:** Importe promedio por venta (`Ventas / Pedidos`).
  - ⚠️ **Insumos Críticos:** Cantidad de materias primas cuyo stock actual es menor o igual al stock mínimo (`quantity_available <= min_stock`).
* **Alertas de Inventario:** Lista directa de insumos críticos con botón de reposición rápida.

---

## 3. Punto de Venta (POS / Mostrador)
* **Ruta:** `/admin/pos` *(Habilitado para `admin` y `seller`)*
* Diseñado para cobrar ventas presenciales o pedidos telefónicos con máxima agilidad:
  - **Buscador y Filtro de Categorías:** Encuentra platos o bebidas al instante.
  - **Ticket Interactivo:**
    - Clic en cualquier producto de la grilla para sumarlo al ticket.
    - Controles `+` y `-` por ítem, botón de eliminar fila (`Trash2`) y botón **"Vaciar"** para limpiar el ticket.
    - Campos rápidos para **Nombre del Cliente / Referencia** (por defecto `"Mostrador"`) y **Nota para Cocina**.
  - **Medios de Pago:** Selección rápida entre **Efectivo**, **Transferencia** y **Tarjeta**.
  - **Confirmar Venta:** Registra la orden en `public.orders` y `public.order_items`, descuenta automáticamente los insumos de la receta del inventario y dispara la comanda en tiempo real hacia **Cocina en Vivo** mostrando una notificación de confirmación con el número de orden.

---

## 4. Comandera de Cocina en Vivo (KDS)
* **Ruta:** `/admin/cocina` *(Habilitado para `admin`, `seller` y `cook`)*
* **Sincronización Realtime:** Suscrita mediante WebSockets (`postgres_changes`) a los cambios de la tabla `orders` del restaurante activo.
* **Tablero Kanban de 3 Columnas:**
  1. **Pendientes (`pending`):** Muestra código corto de la orden (`#XXXXX`), hora de ingreso, listado de platos con cantidades y notas destacadas.
     - *Acción:* Botón **"Comenzar Preparación"** ➔ Cambia el estado a `preparing`.
  2. **En Preparación (`preparing`):** Comandas actualmente en cocción u horno.
     - *Acción:* Botón **"Marcar Listo"** ➔ Cambia el estado a `ready`.
  3. **Listos (`ready`):** Pedidos terminados listos para empaquetar y entregar.

---

## 5. Catálogo de Productos & Recetas
* **Ruta:** `/admin/productos` *(Exclusivo rol `admin`)*
* Gestión integral de la carta digital y sus costos operativos:
  - **Crear / Editar Plato:** Nombre, código de referencia, categoría, precio, descripción detallada e imagen (subida desde PC optimizada a WebP/PNG o mediante URL).
  - **Interruptor de Disponibilidad:** Activa o pausa un plato de la tienda pública con un clic (`is_available`).
  - **Receta del Plato (`product_ingredients`):** Permite vincular qué insumos del inventario y en qué cantidad exacta consume cada unidad vendida del plato (ej: *1x Docena de Empanadas consume 0.5 kg de Carne Picada y 12 Tapas*). Al confirmarse una venta, estos insumos se descuentan solos.

---

## 6. Inventario de Insumos
* **Ruta:** `/admin/inventario` *(Exclusivo rol `admin`)*
* Control completo de materias primas y envases del local:
  - **➕ Nuevo Insumo:** Abre un modal para dar de alta cualquier insumo definiendo:
    - *Nombre del Insumo* (ej: `Muzzarella en Barra`, `Harina 0000`).
    - *Stock Disponible inicial*.
    - *Unidad de Medida* (`kg`, `gramos`, `unidades`, `docenas`, `litros`, `ml`, `paquetes`, `latas`, `porciones`).
    - *Stock Mínimo de Alerta* (umbral a partir del cual se marca como **Crítico**).
  - **✏️ Editar Insumo:** Permite modificar nombre, stock actual, unidad o umbral mínimo de cualquier insumo existente.
  - **🗑️ Eliminar Insumo:** Borra el insumo del inventario previa confirmación (limpiando en cascada sus referencias).
  - **📦 + Ingreso:** Suma mercadería recibida de proveedores directamente sobre el stock actual.

---

## 7. Estudio de Personalización & Operaciones
* **Ruta:** `/admin/configuracion` *(Exclusivo rol `admin`)*
* Panel todo-en-uno con **Vista Previa Interactiva en Tiempo Real** que actualiza de inmediato la tienda y el panel:
  1. **Operación & Políticas de Pedidos:**
     - Interruptor **Local Abierto / Cerrado Temporalmente** y mensaje personalizado de cierre.
     - **Monto Mínimo de Pedido ($)** y **Costo / Modalidad de Envío**.
  2. **Medios de Pago & Promociones:**
     - Activación individual de **Efectivo**, **Transferencia** (con **Alias / CBU** visible en el checkout) y **Tarjeta**.
     - **Descuento Especial en Efectivo (%)**: aplica automáticamente la rebaja en el carrito y muestra insignias promocionales en la tienda.
  3. **Logo & Imagen de Portada:**
     - Subida directa de **Foto de Perfil / Logotipo** (visualizada en tamaño destacado en el Hero, Navbar, Footer y Sidebar) y **Banner de Portada** con compresión automática del lado del cliente y almacenamiento en Supabase Storage (`restaurant-media`).
  4. **Colores de Marca, Atmósfera & Tipografía:**
     - 6 paletas recomendadas de 1 clic + selectores de color primario y secundario.
     - 5 temas de fondo (*Rústico Cálido*, *Negro Carbón*, *Bodegón Tradicional*, *Espresso & Tostado*, *Oliva & Jardín*).
     - Estilo tipográfico (*Rústica Tradicional* vs *Moderna Sans*) y **Texto del Botón de Compra (CTA)** (ej: `"Pedir al plato"`).
  5. **Barra de Anuncios Promocionales:** Mensaje destacado en la franja superior de la tienda.
  6. **Canales de Contacto, Redes & Pie de Página:** Dirección física, enlace a Google Maps, Teléfono, WhatsApp, Instagram, Facebook, TikTok, demora estimada, horarios de atención, 3 sellos de garantía y texto personalizado del footer.
