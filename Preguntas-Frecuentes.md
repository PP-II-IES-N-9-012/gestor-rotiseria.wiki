# ❓ Preguntas Frecuentes y Resolución de Problemas (FAQ)

Respuestas rápidas a las consultas más habituales sobre operación, permisos de roles, personalización y base de datos en **ComandApp**.

---

### 1. ¿Si asigno el rol de cocinero (`cook`) a un usuario, solo podrá ver las comandas?
* **Sí.** Al iniciar sesión con un perfil `role = 'cook'`:
  1. El menú lateral oculta todos los módulos gerenciales, de catálogo, inventario, POS y configuración, dejando visible únicamente **Cocina en Vivo** (`/admin/cocina`).
  2. Un **Route Guard en tiempo real** bloquea cualquier intento de ingresar manualmente por URL a otra ruta (`/admin`, `/admin/pos`, `/admin/inventario`, etc.), redirigiéndolo al instante a `/admin/cocina`.
  3. En la base de datos (**RLS**), el rol `cook` solo tiene permisos para leer comandas y actualizar su estado de preparación (`preparing` / `ready`), sin poder borrar órdenes ni alterar precios o stock.

---

### 2. ¿Cómo agrego o elimino insumos en el panel de administración?
* Ingresa con una cuenta `admin` a **Inventario** (`/admin/inventario`):
  - **Para agregar:** Haz clic en el botón superior **"+ Nuevo Insumo"**, completa el nombre, stock inicial, unidad de medida (`kg`, `gramos`, `unidades`, `litros`, etc.) y el stock mínimo de alerta, y pulsa **"Crear Insumo"**.
  - **Para editar:** Haz clic en el ícono del lápiz (`Editar`) en la fila del insumo.
  - **Para sumar mercadería rápida:** Usa el botón **"+ Ingreso"**.
  - **Para eliminar:** Haz clic en el ícono de papelera (`Eliminar`) a la derecha del insumo y confirma la acción.

---

### 3. ¿Cómo se descuentan solos los insumos cuando se vende un plato?
1. Ve a **Catálogo & Recetas** (`/admin/productos`) y edita o crea un plato.
2. En la sección **Receta / Insumos del Inventario**, selecciona qué insumos y qué cantidad lleva 1 unidad de ese plato (por ejemplo, `0.25 kg` de Muzzarella).
3. Cada vez que un cliente compre ese plato en la tienda online (`/carrito`) o un cajero confirme la venta en **Punto de Venta** (`/admin/pos`), el sistema descontará automáticamente las cantidades correspondientes de `inventory_items`.

---

### 4. ¿Dónde se ven los datos de contacto, horarios y redes sociales que edito en Configuración?
* Todos los canales de contacto (Dirección con link a Google Maps, Teléfono, botón de WhatsApp, Instagram, Facebook, TikTok, demora estimada, costo de envío y horarios de atención) se muestran como **burbujas interactivas en el pie de página (Footer)** de la tienda online, manteniendo el Banner Hero superior limpio con la foto de perfil destacada del local y los 3 sellos de garantía.

---

### 5. ¿La pantalla de cocina no actualiza sola cuando entra un pedido nuevo?
* Verifica que la replicación Realtime esté activa para la tabla `orders` en Supabase:
  1. En **Supabase Dashboard**, entra a **Database ➔ Publications** (o **Replication**).
  2. En `supabase_realtime`, asegúrate de activar el interruptor para la tabla `public.orders`.

---

### 6. ¿Qué scripts SQL debo correr si acabo de clonar el proyecto?
En el **SQL Editor** de Supabase ejecuta en orden:
1. `supabase/schema.sql`
2. `supabase/migration_restaurant_branding.sql`
3. `supabase/migration_product_ingredients.sql`
4. `supabase/migration_roles_rls.sql`
