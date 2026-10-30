# 🛒 Tienda Online y Autoservicio (ComandApp Store)

La **Tienda Online de ComandApp** es el portal gastronómico de cara al comensal. Permite que cada rotisería ofrezca su propia carta digital bajo su identidad de marca y subdominio propio, con **0% de comisiones** y sin obligar al cliente a registrarse con usuario y contraseña.

---

## 1. Acceso Multi-Tenant y Rutas de la Tienda
Cada comercio cuenta con su propia vidriera digital accesible mediante:
* **Subdominio propio:** `https://<subdominio>.comandapp.com/tienda` (o en entorno local `http://<subdominio>.localhost:3000/tienda`).
* **Ruta amigable por slug:** `/tienda/<subdominio>` (ej: `/tienda/don-carlos`).
* **Ruta general / demo:** `/tienda`.

Toda la navegación interna (`Carta & Menú`, `Mi Comanda / Carrito`, `Seguimiento en Vivo`) conserva automáticamente el inquilino (`tenant`) activo mediante el hook `useStoreTenant()`.

---

## 2. Encabezado, Anuncios y Banner Hero Personalizado
* **Barra Superior de Anuncios:** Franja configurable desde el panel admin para comunicar promociones u hornos encendidos en vivo (`announcement_banner`).
* **Navbar de la Tienda:** Muestra la foto de perfil del local ampliada (`logo_url`), el nombre del comercio, enlaces rápidos a la carta y seguimiento, y el botón **"Mi Comanda"** con contador reactivo de platos agregados.
* **Aviso de Local Cerrado:** Si el administrador marca el local como cerrado (`is_store_open = false`), se despliega un aviso destacado en la parte superior con el mensaje personalizado (`closed_message`) e impide enviar pedidos fuera de horario.
* **Banner Hero Limpio y Destacado:**
  - **Foto de Perfil del Local Agrandada:** Imagen destacada del comercio con borde del color primario de marca.
  - **Insignias Dinámicas:** Subdominio oficial, etiqueta de **`⚡ % OFF en Efectivo`** (si el local configuró descuento en efectivo) y aviso de **Pedido Mínimo** (si aplica).
  - **Título y Descripción:** Nombre de la rotisería y reseña gastronómica con tipografía y opacidad de portada adaptables (`light`, `medium`, `dark`).
  - **Caja de 3 Sellos de Garantía:** Tres distintivos personalizables (ej: *Horno a Leña & Fuego*, *100% Casero*, *Atención Directa*).

---

## 3. Catálogo Interactivo y Modal de Detalle de Plato
* **Agrupación por Categorías:** Los platos disponibles (`is_available = true`) se organizan por categoría con contador de especialidades.
* **Tarjetas de Producto:**
  - Imagen del plato con zoom suave al pasar el cursor.
  - Precio formateado en pesos argentinos (`es-AR`).
  - Botón de acción rápida con el texto personalizado por el local (`hero_cta_text`, por defecto *"Pedir al plato"*).
* **Modal de Vista Detallada (`ProductDetailModal`):**
  - Al hacer clic sobre cualquier tarjeta se abre una vista ampliada con la foto en gran formato, categoría, código de referencia (`REF`), descripción completa, lista de ingredientes, demora estimada, cálculo automático del precio con descuento en efectivo y selector de cantidad (`+` / `-`).

---

## 4. Pie de Página (Footer) con Burbujas de Contacto y Servicios
Para mantener el Banner Hero limpio y despejado, todos los canales de contacto e información operativa se ubican organizados en el **Footer** de la tienda:
* 📍 **Dirección Física + Enlace directo a Google Maps** (`address` y `google_maps_url`).
* 📞 **Teléfono de línea / pedidos** (`tel:`).
* 💬 **Botón directo a WhatsApp** (`wa.me/`).
* 📸 **Redes Sociales Oficiales:** Burbujas con enlace directo a **Instagram**, **Facebook** y **TikTok**.
* ⏱️ **Demora Estimada** (`estimated_delivery_time`) y **Costo de Envío** (`delivery_cost`).
* 🕒 **Días y Horarios de Atención** (`opening_hours`) y reseña personalizada del pie de página (`footer_custom_text`).

---

## 5. Carrito de Compras y Checkout (`/carrito`)
* **Gestión de Ítems:** Permite ajustar cantidades (`+`, `-`) o quitar platos de la comanda.
* **Validaciones Inteligentes:**
  - Verifica que el local se encuentre **Abierto** (`is_store_open`).
  - Comprueba que el subtotal alcance el **Monto Mínimo de Pedido** (`min_order_amount`) configurado por el restaurante.
* **Formulario de Entrega y Pago Dinámico:**
  - **Modalidad:** *Envío a Domicilio (Delivery)* (solicita dirección y muestra el costo de envío del local) o *Retiro por el Local (Take Away)* (envío gratis).
  - **Medios de Pago Habilitados por el Local:**
    - 💵 **Efectivo:** Si el restaurante tiene configurado un porcentaje de descuento (`cash_discount_percentage`), calcula y descuenta automáticamente el monto en el desglose del total.
    - 📱 **MercadoPago / Transferencia:** Muestra automáticamente un recuadro con el **Alias o CBU** (`transfer_alias`) del comercio listo para copiar.
    - 💳 **Tarjeta Débito / Crédito**.
* Al confirmar, la orden viaja en vivo a la pantalla de cocina y descuenta del inventario los insumos correspondientes a la receta de cada plato.

---

## 6. Seguimiento de Pedido en Tiempo Real (`/seguimiento`)
* Permite al comensal consultar el estado en vivo de su comida en 4 etapas claras:
  1. 🟡 **Recibido (`pending`)**
  2. 🔵 **En Preparación (`preparing`)**
  3. 🟢 **Listo para Entregar / Retirar (`ready`)**
  4. ⚪ **Completado (`completed`)**
