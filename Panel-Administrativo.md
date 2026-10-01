# 🖥️ Panel Administrativo y Operativo (RotiAdmin)

**RotiAdmin** es el núcleo de gestión interna del negocio. Integra en un solo entorno el monitoreo de ventas, la toma de pedidos en mostrador, la coordinación en cocina y la administración de insumos.

---

## 1. Inicio de Sesión y Control de Acceso
* **Ruta:** `/login`
* Autenticación segura mediante correo y contraseña administrada por Supabase Auth.
* El sistema comprueba inmediatamente que el usuario posea un registro asociado en la tabla `profiles` con un `restaurant_id` válido. Si no lo posee, bloquea el acceso con un mensaje de aviso para resguardar la consistencia multi-inquilino.
* Tras autenticarse, el usuario es redirigido a `/admin`.

---

## 2. Dashboard Gerencial (KPIs en Vivo)
* **Ruta:** `/admin`
* Proporciona un paneo inmediato del rendimiento operativo de la jornada:
  - 💵 **Ventas de hoy:** Facturación total acumulada durante el día.
  - 🛍️ **Pedidos Totales:** Conteo de comandas recibidas hoy (online + mostrador).
  - 📈 **Ticket Promedio:** Gasto medio por comanda (`Facturación / Pedidos`).
  - ⚠️ **Insumos Críticos:** Conteo de artículos del inventario que han igualado o perforado su nivel mínimo de stock.
* **Alertas Rápidas:** Lista desplegable de los insumos en falta con un botón de recarga directa (+10 unidades) para mitigar quiebres de stock.
* **Gráfica de Ventas Horarias:** Visualización de la afluencia de pedidos a lo largo de los turnos de mediodía y noche.

---

## 3. Punto de Venta (POS / Mostrador)
* **Ruta:** `/admin/pos`
* Diseñado para tomar pedidos en salón o por teléfono con la mayor velocidad:
  - **Buscador en tiempo real:** Filtra platos por nombre al instante.
  - **Filtro de Categorías:** Pestañas para segmentar entre Minutas, Pizzas, Tartas, etc.
  - **Generación de Ticket:** Al hacer clic en un plato se agrega al ticket de venta con su subtotal.
  - **Medios de Pago:** Selección rápida entre *Efectivo* y *Tarjeta*.
  - **Confirmar Venta:** Crea la orden con estado inicial `pending` y la envía de inmediato a la pantalla de cocina.

---

## 4. Comandera de Cocina en Vivo (KDS)
* **Ruta:** `/admin/cocina`
* **Tecnología en Tiempo Real:** Emplea canales WebSocket de Supabase (`postgres_changes` sobre la tabla `orders`). Cualquier orden nueva aparece en pantalla sin necesidad de refrescar el navegador.
* **Tablero Kanban de 3 Columnas:**
  1. **Pendientes:** Muestra la hora exacta, número de orden, lista de platos, cantidades y notas especiales del comensal.
     - *Acción:* Botón **"Comenzar Preparación"** ➔ Pasa la orden a *En Preparación*.
  2. **En Preparación:** Resalta las órdenes activas en los fogones y hornos.
     - *Acción:* Botón **"Marcar Listo"** ➔ Pasa la orden a *Listo*.
  3. **Listos (Recientes):** Comandas terminadas listas para entregar al repartidor o llamar al cliente.

---

## 5. Control de Inventario
* **Ruta:** `/admin/inventario`
* Registro centralizado de las materias primas del restaurante:
  - Nombre del insumo (ej: *Carne Picada*, *Harina*, *Queso Muzzarella*).
  - Cantidad disponible y unidad de medida (`kg`, `litros`, `unidades`).
  - Stock Mínimo fijado como umbral de seguridad.
  - Estado: Etiqueta verde **"Normal"** o roja **"Crítico"** con indicador visual.
* **Acciones:**
  - Botón **"+ Ingreso"**: Cuadro de diálogo para sumar la cantidad de mercadería provista por el proveedor y recalcular el stock al instante.

---

## 6. Configuración del Local
* **Ruta:** `/admin/configuracion`
* Permite actualizar la información pública del negocio:
  - Nombre de fantasía del establecimiento.
  - Subdominio web asignado (ej: `central` o `don-carlos`).
  - Teléfono de contacto comercial.
  - Dirección física del local.
  - Descripción breve y propuesta gastronómica.
