# ❓ Preguntas Frecuentes y Resolución de Problemas (Troubleshooting)

Respuestas a las dudas más habituales sobre la operación, configuración y despliegue del sistema.

---

### 1. Al intentar iniciar sesión aparece el error: *"No tienes un perfil de rotisería asignado"*
* **Causa:** El usuario fue registrado en Supabase Auth (`auth.users`), pero no se insertó su fila correspondiente en la tabla `public.profiles` vinculándolo a un `restaurant_id`.
* **Solución:** Ejecuta el script unificado de la sección **[[Alta-de-Negocios-Multi-Tenant|🏢 Crear Negocio (Multi-Tenant)]]** o inserta manualmente el perfil en SQL Editor:
  ```sql
  INSERT INTO public.profiles (id, restaurant_id, full_name, role)
  VALUES ('UUID_DEL_USUARIO', 'UUID_DEL_RESTAURANTE', 'Nombre del Administrador', 'admin');
  ```

---

### 2. No se visualizan los productos en la tienda pública
* **Causa 1:** Los productos tienen el campo `is_available = false` (deshabilitados).
* **Causa 2:** En entorno de desarrollo local, la función auxiliar `getPublicTenantId()` en `src/lib/api.ts` consulta el primer restaurante disponible. Si creaste un nuevo restaurante y deseas que sea el predeterminado en desarrollo, actualiza el fallback en `src/lib/api.ts` o el filtro de búsqueda.

---

### 3. La pantalla de cocina no recibe pedidos automáticamente en tiempo real
* **Causa:** La publicación de replicación en Supabase no tiene habilitada la tabla `orders`.
* **Solución:**
  1. En el panel de Supabase, ve a **Database** ➔ **Replication**.
  2. En la lista de tablas de `public`, localiza `orders` y activa la casilla para habilitar los eventos en tiempo real.

---

### 4. ¿Cómo crear un empleado de cocina sin darle acceso al dinero ni a las ventas?
* Crea la cuenta del cocinero en Supabase Auth y en `public.profiles` establece el campo `role = 'cook'`.
* El personal de cocina solo utilizará la ruta `/admin/cocina` para procesar comandas.

---

### 5. ¿Qué ocurre si un insumo llega a cero en el inventario?
* El panel de administración (`/admin` y `/admin/inventario`) marca el insumo en color rojo con la etiqueta **"Crítico"** siempre que el stock actual sea menor o igual a `min_stock`.
* El administrador o encargado puede hacer clic en **"+ Ingreso"** o **"Pedir"** para registrar la reposición del insumo.

---

### 6. ¿Cómo se ejecutan los scripts de base de datos en un proyecto nuevo de Supabase?
1. En tu proyecto de Supabase, abre el **SQL Editor**.
2. Copia y ejecuta primero el archivo `supabase/schema.sql`.
3. Copia y ejecuta a continuación el archivo `supabase/policies.sql`.
