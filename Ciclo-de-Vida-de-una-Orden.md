# 🔄 Ciclo de Vida de una Orden y Descuento Automático de Stock

Este documento detalla el flujo completo de una comanda desde que se origina en la **Tienda Online** o en el **Punto de Venta (POS)** hasta su preparación en cocina, el descuento automático de materia prima según las recetas y su impacto en las métricas gerenciales.

---

## Diagrama de Flujo de Punta a Punta

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as 👤 ClienteWeb / Cajero POS
    participant App as 🛒 Tienda o POS (/admin/pos)
    participant DB as 🗄️ Supabase (orders & inventory)
    participant Cocina as 👨‍🍳 Cocina en Vivo (/admin/cocina)
    participant Tracking as 📍 Seguimiento (/seguimiento)

    Cliente->>App: Arma comanda y confirma pedido/venta
    App->>DB: INSERT en 'orders' (status: 'pending') + 'order_items'
    App->>DB: Consulta 'product_ingredients' (Recetas de los platos)
    App->>DB: Descuenta insumos en 'inventory_items' y registra 'inventory_movements' (out)
    DB-->>Cocina: Evento Realtime WebSocket (postgres_changes)
    Note over Cocina: Aparece comanda al instante en columna "Pendientes"
    
    Cocina->>DB: Cocinero pulsa "Comenzar Preparación" (status: 'preparing')
    DB-->>Tracking: Actualiza estado a "En Preparación"
    
    Cocina->>DB: Cocinero pulsa "Marcar Listo" (status: 'ready')
    DB-->>Tracking: Actualiza estado a "Listo para Entregar"
    
    Cliente->>App: Entrega / Retiro del pedido
    App->>DB: Actualiza status a 'completed'
    Note over DB: Impacta en KPIs de Ventas de Hoy y Ticket Promedio
```

---

## Etapas Detalladas del Proceso

### 1. Emisión de la Orden (Tienda Online o POS de Mostrador)
Una orden puede originarse por dos canales:
1. **Tienda Online (`/carrito`):** El cliente elige sus platos, selecciona *Delivery* o *Retiro en Local*, elige el medio de pago (aplicándose el descuento en efectivo si corresponde) y confirma el pedido.
2. **Punto de Venta (`/admin/pos`):** El vendedor (`seller`) o administrador (`admin`) selecciona los platos en mostrador, indica el nombre o referencia del cliente, el medio de pago (*Efectivo*, *Transferencia* o *Tarjeta*) y pulsa **"Confirmar Venta"**.

En ambos casos se invoca `createOrder()`, que:
* Inserta la cabecera en `public.orders` con `status = 'pending'` asociada al `restaurant_id`.
* Inserta el detalle de platos y precios unitarios en `public.order_items`.

---

### 2. Descuento Automático de Insumos por Receta (`deductInventoryForItems`)
Inmediatamente después de registrar la orden:
1. El sistema consulta en `public.product_ingredients` la receta asociada a cada `product_id` vendido.
2. Multiplica la cantidad vendida de cada plato por la cantidad de cada insumo requerido en su receta.
3. Actualiza `quantity_available` en `public.inventory_items` restando el consumo total.
4. Inserta el registro de auditoría en `public.inventory_movements` con `movement_type = 'out'`.
5. Si algún insumo queda por debajo o igual a su `min_stock`, pasa automáticamente a estado **Crítico** en `/admin/inventario` y en las alertas del Dashboard Gerencial (`/admin`).

---

### 3. Recepción Instantánea en Cocina (`/admin/cocina`)
* La pantalla de **Cocina en Vivo** escucha en tiempo real la tabla `public.orders` filtrada por el `restaurant_id` del local:
  ```ts
  supabase
    .channel(`kitchen-orders-${restaurantId}`)
    .on('postgres_changes', {
      event: '*',
      schema: 'public',
      table: 'orders',
      filter: `restaurant_id=eq.${restaurantId}`
    }, () => loadOrders())
    .subscribe()
  ```
* Sin tocar el teclado ni recargar la página, la tarjeta de la comanda entra en la columna **Pendientes**, mostrando:
  - Código corto de orden (`#XXXXX`) y hora de entrada.
  - Platos y cantidades exactas.
  - Notas especiales de cocción o entrega.

---

### 4. Preparación y Despacho en KDS
1. **En Marcha (`preparing`):** El cocinero (`cook`) presiona **"Comenzar Preparación"**. La tarjeta pasa a la columna central **En Preparación**.
2. **Listo (`ready`):** Al emplatar y empaquetar, el cocinero presiona **"Marcar Listo"**. La orden pasa a **Listos (Recientes)** y notifica al cliente en `/seguimiento` que su pedido está listo para retirar o en manos del repartidor.

---

### 5. Impacto en KPIs y Cierre
* Todas las órdenes del día se contabilizan en tiempo real en el **Dashboard Gerencial (`/admin`)**, actualizando la facturación diaria, el número de pedidos y el ticket promedio del restaurante.
