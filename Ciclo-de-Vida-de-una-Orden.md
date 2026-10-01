# 🔄 Ciclo de Vida de una Orden (Flujo Integral de Punta a Punta)

Este documento describe la interacción y sincronización en tiempo real entre los diferentes módulos cuando un comensal o cajero realiza un pedido.

---

## Diagrama de Flujo Operativo

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as 👤 Cliente / Mostrador
    participant Tienda as 🛒 Web o POS
    participant DB as 🗄️ Supabase DB
    participant Cocina as 🧑‍🍳 Pantalla Cocina (KDS)
    participant Tracking as 📍 Seguimiento

    Cliente->>Tienda: Selecciona platos y confirma pedido
    Tienda->>DB: Inserta registro en 'orders' (status: 'pending')
    DB-->>Cocina: Evento Realtime (postgres_changes)
    Note over Cocina: Aparece comanda en columna "Pendientes"
    
    Cocina->>DB: Cocinero pulsa "Comenzar Preparación" (status: 'preparing')
    DB-->>Tracking: Actualiza barra de progreso a "En Preparación"
    
    Cocina->>DB: Cocinero pulsa "Marcar Listo" (status: 'ready')
    DB-->>Tracking: Actualiza barra a "Listo para Entregar"
    
    Cliente->>Tienda: Retira / Repartidor entrega pedido
    Tienda->>DB: Actualiza status a 'completed'
    Note over DB: Suma a métricas y KPIs de ventas de hoy
```

---

## Etapas Detalladas

### 1. Generación de la Comanda
* **Vía Tienda Online (`/` y `/carrito`):** El cliente añade platos a su carrito, ingresa sus datos personales y forma de entrega.
* **Vía Punto de Venta (`/admin/pos`):** El cajero confecciona el ticket de venta en mostrador o por llamada telefónica y confirma la venta.
* **Resultado:** Se genera la orden en la tabla `orders` con `status = 'pending'` y se graban los ítems asociados en `order_items` con sus precios unitarios congelados.

### 2. Detección en Cocina (Sin recargar la página)
* La comandera de cocina (`/admin/cocina`) está suscrita al canal WebSocket de Supabase:
  ```ts
  supabase.channel('kitchen-orders')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'orders' }, () => {
      loadOrders()
    })
    .subscribe()
  ```
* La nueva orden ingresa inmediatamente a la columna **Pendientes** con su número identificador, la hora exacta, los ítems y las notas o indicaciones especiales.

### 3. Cocción y Preparación
* El personal de cocina presiona **"Comenzar Preparación"**.
* La orden transiciona a estado `preparing` y pasa visualmente a la columna central con borde azul.
* Si el comensal consulta su orden en `/seguimiento`, verá que su línea de tiempo avanza a *"En Preparación"*.

### 4. Listo para Despacho
* Al terminar la cocción, el cocinero presiona **"Marcar Listo"**.
* La orden transiciona a estado `ready` y pasa a la columna verde de pedidos finalizados.
* En mostrador y en la pantalla de seguimiento del cliente se indica que el pedido ya puede ser retirado o entregado al repartidor de delivery.

### 5. Cierre y Actualización de Métricas
* Cuando la comida es entregada y abonada, el pedido pasa a estado `completed`.
* El Dashboard Gerencial (`/admin`) suma automáticamente el importe a las **Ventas de hoy** y recalcula el **Ticket Promedio** de la jornada.
