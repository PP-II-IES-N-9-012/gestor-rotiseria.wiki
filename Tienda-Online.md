# 🛒 Tienda Online y Autoservicio (RotiExpress)

**RotiExpress** es el portal público de compra orientado a los clientes finales. Está optimizado para dispositivos móviles y de escritorio, permitiendo ordenar comida de forma ágil y sin necesidad de crear una cuenta previamente.

---

## 1. Catálogo Digital Interactivo
* **Ruta:** `/`
* **Agrupación por Categorías:** Las comidas se dividen automáticamente según su rubro (por ejemplo: *Empanadas*, *Pizzas*, *Minutas*, *Bebidas*).
* **Ficha de Producto:**
  - Fotografía en alta resolución.
  - Nombre del plato y descripción de sus ingredientes.
  - Precio unitario visible en todo momento.
  - Botón interactivo **"Agregar"** con respuesta táctil y animación suave.

---

## 2. Carrito de Compras Reactivo
* **Ruta:** `/carrito`
* La barra de navegación superior (navbar) incluye un contador flotante con la suma total de artículos seleccionados.
* Desde la vista del carrito, el cliente puede:
  - Incrementar o disminuir la cantidad de cualquier ítem mediante los controles `+` y `-`.
  - Eliminar platos con el botón de papelera.
  - Visualizar el subtotal y el total calculado al instante.

---

## 3. Formulario de Checkout Rápido
En la columna lateral de `/carrito`, el cliente formaliza su pedido completando información básica:

1. **Datos de Contacto:**
   - **Nombre Completo:** Para rotular la comanda y la entrega.
   - **Teléfono:** Imprescindible para confirmar detalles o notificar demoras.
2. **Modalidad de Entrega (`delivery_type`):**
   - **Envío a Domicilio (Delivery):** Abre el campo para ingresar la dirección completa (calle, número, piso/depto).
   - **Retiro en Local (Take Away):** Establece el costo de envío como bonificado/gratuito.
3. **Forma de Pago:**
   - **Efectivo:** Pago contra entrega al repartidor o en mostrador.
   - **MercadoPago:** Modalidad de cobro digital.
4. **Confirmación:** Al pulsar **"Confirmar Pedido"**, se genera la orden en la base de datos y se vacía el carrito automáticamente.

---

## 4. Rastreo de Pedidos en Tiempo Real
* **Ruta:** `/seguimiento`
* Al confirmar la compra, se asigna al cliente un código identificador único (UUID).
* Ingresando dicho código en la página de seguimiento, el cliente puede ver:
  - Número de pedido y monto total.
  - **Línea de tiempo gráfica de 4 etapas:**
    1. 🟡 **Recibido (Pending):** La orden fue registrada y está en fila de cocina.
    2. 🔵 **En Preparación (Preparing):** La cocina comenzó la cocción.
    3. 🟢 **Listo para Entregar (Ready):** El plato está empaquetado y listo para ser despachado o retirado.
    4. ⚪ **Completado (Completed):** La comida fue entregada al cliente.
  - Resumen detallado con cantidades y nombres de los platos solicitados.
