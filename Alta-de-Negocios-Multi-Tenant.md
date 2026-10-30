# 🏢 Guía Maestra: Alta de Negocios Multi-Tenant, Roles y Migraciones SQL

Esta guía explica cómo funciona la arquitectura **Multi-Tenant** de ComandApp, cómo ejecutar las migraciones en Supabase y cómo dar de alta una nueva rotisería junto con su personal (`admin`, `seller`, `cook`).

---

## 1. Arquitectura de Datos Multi-Tenant

```mermaid
graph TD
    A["auth.users (Supabase Auth)"] -->|id| B["profiles (Rol: admin | seller | cook | customer)"]
    C["restaurants (Inquilino: subdominio, colores, ajustes)"] -->|restaurant_id| B
    C -->|restaurant_id| D["products (Catálogo de Platos)"]
    C -->|restaurant_id| E["inventory_items (Insumos y Stock)"]
    D -->|product_id| H["product_ingredients (Recetas)"]
    E -->|inventory_item_id| H
    C -->|restaurant_id| F["orders (Comandas Web y POS)"]
    F -->|order_id| G["order_items (Platos por Comanda)"]
```

---

## 2. Scripts SQL de Configuración Inicial y Migraciones

Para dejar una base de datos de Supabase 100% actualizada con todas las funciones del sistema, ejecuta en **Supabase Dashboard ➔ SQL Editor** los siguientes archivos del repositorio en este orden:

1. **`supabase/schema.sql`**: Crea los tipos enumerados (`user_role`, `delivery_type`, `order_status`, `inventory_movement_type`) y las tablas base (`restaurants`, `profiles`, `products`, `orders`, `order_items`, `inventory_items`, `inventory_movements`).
2. **`supabase/migration_restaurant_branding.sql`**: Añade a `public.restaurants` todas las columnas de personalización estética, horarios, redes sociales, apertura/cierre, pedido mínimo, medios de pago, descuentos y crea el bucket público `restaurant-media` en Supabase Storage.
3. **`supabase/migration_product_ingredients.sql`**: Crea la tabla `public.product_ingredients` para vincular cada plato con los insumos que consume su receta.
4. **`supabase/migration_roles_rls.sql` (o `supabase/policies.sql`)**: Crea las funciones seguras `public.get_auth_role()` y `public.get_auth_restaurant_id()` e instala todas las políticas **Row Level Security (RLS)** diferenciadas por rol (`admin`, `seller`, `cook`, `customer`).

---

## 3. Alta de un Nuevo Restaurante y su Administrador

### Paso 1: Crear el Usuario en Supabase Auth
1. En **Supabase Dashboard**, ve a **Authentication ➔ Users**.
2. Haz clic en **"Add user" ➔ "Create user"**.
3. Ingresa el correo (ej: `admin@doncarlos.com`), contraseña y marca **"Auto Confirm User?"**.

### Paso 2: Ejecutar el Script SQL de Alta del Local
En **SQL Editor**, ejecuta el siguiente bloque adaptando los datos del comercio:

```sql
DO $$
DECLARE
  -- 1. Correo creado en Authentication > Users:
  v_user_email TEXT := 'admin@doncarlos.com';
  
  -- 2. Datos del nuevo restaurante:
  v_restaurant_name TEXT := 'Rotisería Don Carlos';
  v_subdomain TEXT := 'don-carlos';
  v_admin_name TEXT := 'Carlos Gómez';
  v_admin_phone TEXT := '+54 9 11 4455-8899';
  v_admin_address TEXT := 'Av. San Martín 1420';

  v_user_id UUID;
  v_restaurant_id UUID;
BEGIN
  -- A. Buscar el ID del usuario en auth.users
  SELECT id INTO v_user_id 
  FROM auth.users 
  WHERE email = v_user_email;

  IF v_user_id IS NULL THEN
    RAISE EXCEPTION 'El usuario % no existe en auth.users. Créalo primero en Authentication > Users.', v_user_email;
  END IF;

  -- B. Crear el restaurante con su subdominio
  INSERT INTO public.restaurants (name, subdomain, phone, address)
  VALUES (v_restaurant_name, v_subdomain, v_admin_phone, v_admin_address)
  RETURNING id INTO v_restaurant_id;

  -- C. Crear el perfil con rol 'admin'
  INSERT INTO public.profiles (id, restaurant_id, full_name, role, phone, address)
  VALUES (
    v_user_id,
    v_restaurant_id,
    v_admin_name,
    'admin',
    v_admin_phone,
    v_admin_address
  );

  RAISE NOTICE '¡Negocio creado! Restaurant ID: % | Subdominio: %', v_restaurant_id, v_subdomain;
END $$;
```

---

## 4. Cómo Agregar Empleados (`seller` o `cook`) a un Restaurante Existente

Si el dueño del local desea crear cuentas para sus cajeros/vendedores o cocineros:

1. Crea el usuario en **Authentication ➔ Users** (ej: `cocina@doncarlos.com` o `caja@doncarlos.com`).
2. Ejecuta en **SQL Editor**:

```sql
INSERT INTO public.profiles (id, restaurant_id, full_name, role)
VALUES (
  (SELECT id FROM auth.users WHERE email = 'cocina@doncarlos.com'),
  (SELECT id FROM public.restaurants WHERE subdomain = 'don-carlos'),
  'Juan Pérez (Cocinero)',
  'cook' -- Usa 'cook' para Cocina en Vivo o 'seller' para Punto de Venta + Cocina
);
```

### ¿Qué verá cada empleado al iniciar sesión?
* **`role = 'cook'`**: Será dirigido automáticamente a `/admin/cocina` y en su barra lateral solo existirá el módulo **Cocina en Vivo**.
* **`role = 'seller'`**: Será dirigido a `/admin/pos` y solo podrá alternar entre **Punto de Venta** y **Cocina en Vivo**.
* **`role = 'admin'`**: Tendrá acceso completo a métricas, catálogo, recetas, inventario y personalización de la tienda.
