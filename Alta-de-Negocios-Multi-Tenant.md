# 🏢 Guía Maestra: Crear un Nuevo Negocio para un Nuevo Cliente (Multi-Tenant)

Esta guía explica en detalle cómo dar de alta una nueva rotisería o restaurante para un nuevo cliente en el sistema, asegurando que todos sus datos (pedidos, productos, comandas e insumos) queden rigurosamente aislados mediante las políticas de seguridad **Row Level Security (RLS)** de PostgreSQL en Supabase.

---

## 1. Arquitectura del Modelo de Datos

Para que un cliente pueda operar su negocio, deben existir y relacionarse 5 entidades fundamentales:

```mermaid
graph TD
    A[auth.users\nUsuario y Contraseña en Supabase] -->|id| B(profiles\nPerfil de Usuario y Rol)
    C[restaurants\nEntidad del Negocio / Inquilino] -->|restaurant_id| B
    C -->|restaurant_id| D[products\nPlatos y Menú]
    C -->|restaurant_id| E[inventory_items\nInsumos y Stock]
    C -->|restaurant_id| F[orders\nÓrdenes y Ventas]
    F -->|order_id| G[order_items\nDetalle de Productos por Orden]
```

1. **`auth.users`:** Cuenta de autenticación gestionada por Supabase (correo y contraseña).
2. **`restaurants`:** Registro que representa al comercio (nombre, subdominio único).
3. **`profiles`:** Puente que asocia el usuario de `auth.users` con su restaurante y le asigna el rol `admin`.
4. **`products` e `inventory_items`:** Datos exclusivos del local, indexados por `restaurant_id`.

---

## 2. Procedimiento Paso a Paso

### Paso 1: Crear el Usuario en Supabase Auth
1. Ingresa a la consola de [Supabase Dashboard](https://supabase.com/dashboard) y selecciona tu proyecto.
2. En la barra lateral izquierda, dirígete a **Authentication** ➔ **Users**.
3. Haz clic en el botón superior **"Add user"** ➔ **"Create user"**.
4. Completa:
   - **User Email:** Por ejemplo `admin@doncarlos.com`.
   - **User Password:** Contraseña segura para el cliente.
   - Marca la casilla **"Auto Confirm User?"** para que no requiera validación de correo y pueda ingresar de inmediato.
5. Haz clic en **"Create user"**.

---

### Paso 2: Ejecutar el Script Unificado de Alta

En el menú lateral de Supabase, entra a **SQL Editor**, crea una nueva consulta y ejecuta el siguiente bloque SQL parametrizable. Solo debes ingresar el correo que creaste en el Paso 1:

```sql
DO $$
DECLARE
  -- 👈 1. Reemplaza por el correo que creaste en Authentication > Users:
  v_user_email TEXT := 'admin@doncarlos.com';
  
  -- 👈 2. Reemplaza con los datos del nuevo comercio:
  v_restaurant_name TEXT := 'Rotisería Don Carlos';
  v_subdomain TEXT := 'don-carlos';
  v_admin_name TEXT := 'Carlos Gómez';
  v_admin_phone TEXT := '+54 11 5555-4321';
  v_admin_address TEXT := 'Av. San Martín 789';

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

  -- B. Crear el registro del restaurante
  INSERT INTO public.restaurants (name, subdomain)
  VALUES (v_restaurant_name, v_subdomain)
  RETURNING id INTO v_restaurant_id;

  -- C. Crear el perfil de administrador asociado
  INSERT INTO public.profiles (id, restaurant_id, full_name, role, phone, address)
  VALUES (
    v_user_id,
    v_restaurant_id,
    v_admin_name,
    'admin',
    v_admin_phone,
    v_admin_address
  );

  -- D. Cargar menú inicial de productos para este local
  INSERT INTO public.products (restaurant_id, code, name, description, price, category, is_available)
  VALUES 
    (v_restaurant_id, 'POLL-01', 'Pollo al Spiedo con Papas', 'Pollo asado a leña con papas fritas crocantes.', 12500, 'Pollos', true),
    (v_restaurant_id, 'TART-01', 'Tarta Pascualina', 'Acelga fresca, huevo duro y queso parmesano.', 6800, 'Tartas', true),
    (v_restaurant_id, 'EMP-CRI', 'Empanada Criolla Suave', 'Carne cortada a cuchillo con verdeo.', 1400, 'Empanadas', true);

  -- E. Cargar inventario inicial de insumos para este local
  INSERT INTO public.inventory_items (restaurant_id, name, quantity_available, unit, min_stock)
  VALUES 
    (v_restaurant_id, 'Pollo Entero', 20.0, 'unidades', 5),
    (v_restaurant_id, 'Bolsa de Papas', 60.0, 'kg', 15),
    (v_restaurant_id, 'Acelga', 10.0, 'kg', 3),
    (v_restaurant_id, 'Carne de Ternera', 15.0, 'kg', 4);

  RAISE NOTICE '¡Nuevo negocio creado con éxito!';
  RAISE NOTICE 'Restaurant ID: % | Negocio: %', v_restaurant_id, v_restaurant_name;
END $$;
```

---

## 3. Comprobación y Aislamiento por RLS

Para comprobar que el nuevo cliente está 100% operativo y aislado:

1. Abre una ventana en modo incógnito del navegador.
2. Ingresa a `http://localhost:3000/login`.
3. Inicia sesión con las credenciales creadas (`admin@doncarlos.com` y su contraseña).
4. **Verificaciones:**
   - **Dashboard (`/admin`):** Las ventas inician en `$0` y los pedidos en `0` (no se mezclan con los pedidos de otros locales).
   - **Punto de Venta (`/admin/pos`):** El catálogo solo lista los productos de Don Carlos (*Pollo al Spiedo, Tarta Pascualina, Empanada Criolla*).
   - **Inventario (`/admin/inventario`):** Solo se observan sus insumos de stock.
   - **Cocina (`/admin/cocina`):** La comandera solo recibirá las órdenes generadas para este local.

---

## 4. Funcionamiento de las Políticas de Seguridad (RLS)

El aislamiento no depende del código frontend; está forzado a nivel de motor de base de datos en PostgreSQL. Por ejemplo, la política de productos:

```sql
CREATE POLICY "Users can manage their products" 
ON public.products FOR ALL 
USING (restaurant_id = (SELECT restaurant_id FROM public.profiles WHERE id = auth.uid()));
```

Cualquier consulta `SELECT`, `INSERT`, `UPDATE` o `DELETE` ejecutada por el usuario autenticado solo devolverá o afectará filas donde el `restaurant_id` coincida con el asignado a su perfil.

---

## 5. Asignación de Subdominios en Producción

Cada registro en la tabla `restaurants` cuenta con una columna `subdomain` única (ejemplo: `don-carlos`).

Al desplegar la aplicación en producción (por ejemplo en Vercel o AWS):
1. Se configura un dominio con comodín (*Wildcard Subdomain*): `*.turegistro.com`.
2. El sistema lee el host de la petición entrante (ej: `don-carlos.turegistro.com`).
3. Resuelve dinámicamente el `restaurant_id` correspondiente para renderizar la tienda online propia de ese cliente particular.
