# Rediseño de la tienda online de Cogent Coatings

*[Volver al README](../../README.es.md)*

**Cliente:** Tub Klass Corporation d/b/a Cogent Coatings (EE. UU.)
**Rubro:** tienda B2B de productos profesionales para restaurar bañeras (WooCommerce)
**Rol:** desarrollador WordPress / WooCommerce, front-end y back-end
**Período:** abril – noviembre de 2026
**Estado:** terminado y probado en local. La migración a producción está lista y en pausa, esperando acceso al hosting (Bluehost).

---

## 1. Resumen

El sitio original estaba hecho con **Divi**, con un diseño anticuado, contenido maquetado con shortcodes y una ficha de producto genérica. Reconstruí todo el front-end como un **child theme a medida sobre Storefront**, siguiendo un sistema de diseño propio. Además:

- Programé la lógica de negocio de un **kit de suscripción** (precio, cobros recurrentes y envío).
- Añadí un **método de pago para ventas en mostrador**.
- Creé una **herramienta de migración con rollback** para llevar el rediseño a producción sin tocar pedidos, clientes ni suscripciones.

**Stack:** WordPress 6.9 · WooCommerce 10.7 · PHP 8.2 · MySQL 8.0 · Storefront (tema padre) · Advanced Custom Fields · WPC Composite Products · Subscriptions for WooCommerce · Fluent Forms · FiboSearch · UPS Shipping · Stripe / PayPal · JavaScript (vanilla + jQuery) · CSS · Python (rembg) · WP-CLI · Local by Flywheel.

**Volumen de código propio (tema):** ~2.900 líneas de PHP (`functions.php` 1.556, plantillas, gateway), ~250 KB de CSS en 9 hojas y 3 scripts JS.

---

## 2. Sistema de diseño

Definido en `style.css` como variables CSS y reutilizado en todas las hojas:

- Paleta: fondo `#FAFAF7`, superficie `#FFFFFF`, texto `#1A1A1A`, bordes `#E5E5E0`, acento azul industrial `#2B4C7E`, rojo de marca `#FF4337`, colores de éxito y error.
- Tipografía **Inter**: títulos con tracking ajustado (-0.02em) y cuerpo con line-height 1.6.
- Radios 8px / 4px, y forma de píldora solo para chips y badges. Sin sombras ni degradados.
- Estética "industrial-profesional" (referencias: Linear.app y McMaster-Carr).
- **Mobile-first** con media queries `min-width`. Áreas táctiles de al menos 44–48px.
- **Lienzo oscuro de marca** (`body.cogent-dark`): fondo `#1A1A1A` con las curvas del *Logo Guide* en un SVG declarado una sola vez como variable CSS (`--cg-swoosh`). Se aplica a las páginas de contenido y se excluye a propósito del carrito, el checkout y Mi cuenta para no arriesgar el flujo de pago.
- Convenciones: funciones PHP con prefijo `cogent_`, clases CSS con `cogent-` y metodología BEM (`cogent-pp__gallery-main`), escapado sistemático (`esc_html`, `esc_attr`, `esc_url`, `wp_kses_post`).

---

## 3. Arquitectura del tema

- **Cambio de tema padre de Divi a Storefront**: más ligero y más compatible con WooCommerce. Divi sigue instalado para poder volver atrás.
- **Carga de CSS/JS por página**: cada hoja (home, producto, archivo, checkout, about, contacto, SDS, training) solo se carga donde se usa, con dependencias declaradas (por ejemplo, el JS de producto depende de `wc-add-to-cart-variation`).
- **Header y footer propios** (`template-parts/`), que reemplazan los hooks de Storefront.
- **Overrides de WooCommerce** solo donde hacía falta (`content-single-product`, `content-product`, `cart/cross-sells`). En lo demás, hooks y filtros.
- **Sidebar eliminada** en la web pública y layout a ancho completo.
- **Fuente única para las categorías**: una sola función define las 8 categorías visibles y la usan tanto la grilla del home como el menú desplegable del header. En el lanzamiento solo hay que cambiar los slugs en un sitio.

---

## 4. Páginas y plantillas

### Header (`header-cogent.php`)
- Logo, buscador (en línea en escritorio y en overlay en móvil, con un único render), cuenta y carrito con **contador que se actualiza por AJAX** (fragments de WooCommerce).
- Navegación secundaria: Home · Categories (desplegable) · Training (desplegable) · About Us · Pro Tips · Contact Us · Subscription Service. Incluye menú hamburguesa en móvil, teléfono y enlace en español.
- JavaScript accesible para abrir y cerrar los desplegables, que se resetean al pasar a escritorio.

### Footer (`footer-cogent.php`)
- Marca, datos de contacto, redes sociales con iconos SVG propios, enlaces legales y copyright.

### Home (`front-page.php`, ~1.060 líneas)
1. **Hero** con carrusel de slides.
2. **Barra de confianza** ("Trusted by 2,000+ refinishers", "25+ years in business").
3. **Quick Reorder**: tarjetas de productos con botón de añadir al carrito directo, pensadas para el cliente profesional que repite compra.
4. **Grilla de categorías** con imágenes propias.
5. **Shop by Job Type**: compra por tipo de trabajo.
6. **Productos destacados**.
7. **Bloque de formación.**

### Ficha de producto (`woocommerce/content-single-product.php`, ~37 KB)
- Diseño en dos columnas con breadcrumb.
- **Galería** con imagen principal y tira de miniaturas.
- **Pestañas** (Descripción / Especificaciones técnicas) accesibles, con `aria-selected`.
- **Chips de especificaciones rápidas** alimentados por **ACF**: relación de mezcla, pot life, cobertura, tiempo de secado y rango de temperatura. También ficha SDS en PDF, video y productos compatibles.
- **Selectores de variación generados automáticamente** (`cogent_render_variation_selectors`):
  - Hasta 10 opciones: grupo de botones segmentados. Más de 10: desplegable nativo con estilo.
  - Se sincronizan con el `<select>` oculto de WooCommerce disparando eventos `change`, así el cálculo de `variation_id` lo sigue haciendo WooCommerce y no se rompe nada.
  - UI especial para los colores de esmalte: botones de color base y un **modal de color personalizado**.
  - Respaldo que busca sin distinguir mayúsculas cuando el slug no coincide con el valor del `<option>`.
- **Añadir al carrito por AJAX propio** (endpoint `?wc-ajax=cogent_add_to_cart`) para productos simples, variables y de suscripción, sin recargar la página.
- **"Pros Also Buy"**: recomendaciones con una cadena de respaldo en 3 niveles (upsells/cross-sells curados → misma categoría o etiqueta → destacados, más vendidos o cualquier producto). Filtra duplicados, productos sin stock, no publicados u ocultos.
- **Reseñas reales**: solo muestra reseñas verdaderas de WooCommerce y oculta la sección si no hay. Eliminé las reseñas y los testimonios inventados que tenía el diseño original.
- Related y upsells nativos desactivados, y el atributo "color" oculto en la información adicional.

### Archivo de categoría (`content-product.php` + `cogent-archive.css`)
- Tarjetas de producto rediseñadas.
- Orden por defecto: **más vendidos primero**.
- Las categorías muestran solo los productos asignados directamente, igual que el sitio en vivo. Lo resolví con el hook `parse_tax_query`, porque el filtro habitual de WooCommerce no llega a esa consulta.
- La página "Shop" redirige al home: la navegación se hace por categorías curadas.

### Carrito
- Cross-sells movidos debajo del bloque carrito + totales y limitados a 3.
- Al añadir un producto el usuario se queda en la ficha (se anula la redirección configurada en la base de datos).

### Checkout (`cogent-checkout.css` ~29 KB + `cogent-checkout.js`)
- Rediseño completo del checkout clásico **solo con CSS**, limitado a `body.woocommerce-checkout`, sin tocar plantillas ni nombres de campos. Así no hay riesgo para Stripe, PayPal ni UPS.
- El botón "Place order" muestra el **total actualizado** y se resincroniza en cada `updated_checkout` (cambio de envío, cupón, etc.).

### Páginas de contenido
- **About Us**, **Contact Us** (información de contacto + formulario de **Fluent Forms** en tarjeta), **SDS Sheets** (fichas de seguridad), **Professional Bathtub Refinishing Training**, **Qualifications of a TubKlass Refinisher** y **Pro Tips** (acordeón con 6 guías: reglazing de bañeras, cómo restaurar una bañera, mezcla del esmalte, reglazing de azulejos, encimeras y buenas prácticas de envío).
- **Limpieza automática del contenido heredado de Divi**:
  - Filtro que elimina shortcodes de Divi que quedaron en el contenido.
  - Filtro que elimina el texto basura `facebooktwitteryoutubeinstagram` que deja el módulo Social Follow de Divi.
  - Filtro que quita el título duplicado cuando el contenido empieza con un encabezado igual al título de la página.
- Página nueva de **Términos y Condiciones**.

### Otros detalles
- **Sticker "Call for order"** de la mascota (Babo) fijo en la esquina, solo en escritorio, con `aria-label` accesible.
- **Búsqueda por atributos en FiboSearch** (versión gratuita): por ejemplo, buscar "China White" devuelve el esmalte que viene en ese color. Es una función de la versión Pro que conseguí extendiendo un filtro del plugin.

---

## 5. Lógica de negocio: Pro Kit por suscripción

Kit compuesto (WPC Composite Products) que se vende como suscripción (Subscriptions for WooCommerce). Fue la parte más compleja del proyecto.

- **Modelo de precios** (especificación del cliente, octubre de 2026): el precio depende del tamaño del kit (10/20/30/40 bañeras). El precio normal es el del material y el de oferta es el del kit en suscripción. Las frecuencias (semanal, quincenal, mensual) valen $0 y solo definen el intervalo y el plazo de 12 meses.
- **Etiquetas de tamaño con ahorro calculado**: "10-Tub Kit — $251.80 (Save 5%)".
- **Precio trasladado a la línea de suscripción**: el plugin de suscripciones cobra las renovaciones con el precio de la línea de frecuencia, pero el precio estaba en el componente de tamaño. Lo moví a esa línea después de que WPC calcula los precios (prioridad 10000). El total del carrito no cambia y la cuota recurrente pasa a ser la correcta. La función es idempotente.
- **Envío**: una caja de 28 lb por cada 10 bañeras. Se multiplica la cantidad solo en la copia del paquete que se usa para calcular el envío, así UPS cotiza cada caja como bulto aparte. Además se aplica un **crédito de envío** por envío (10 → $0, 20 → $20, 30 → $40, 40 → $60), sin bajar nunca de $0.
- **Renovaciones completas**: el plugin solo volvía a añadir la línea de frecuencia y las renovaciones perdían el kit y sus componentes. Un hook copia el kit en cada pedido de renovación antes de cobrar (funciona con HPOS, posts y PayPal IPN), con líneas a $0 para no cambiar el importe, y mantiene el mismo envío durante los 12 meses.
- **Bug de validación resuelto**: el plugin limpia las claves de componente con una expresión regular que quita los guiones bajos (`k_color` → `kcolor`), así que nunca coincidían con las de la base de datos y el kit no se podía añadir al carrito. Lo diagnostiqué con logs y lo arreglé aplicando la misma normalización a las claves guardadas. Este arreglo sobrevive a cualquier edición del producto en wp-admin, a diferencia de la solución anterior de renombrar las claves una sola vez.
- **Robustez**: "Vendido individualmente" forzado con un filtro en lugar de metadatos (wp-admin los borraba). Desplegable nativo en lugar de ddslick, que fallaba y dejaba vacío el campo requerido. Se quitó el prefijo "1 ×" de las opciones.
- **IDs resueltos por slug** (`pro-kit`, `bathtub-count`): el mismo código funciona en local, staging y producción sin editar nada.

---

## 6. Método de pago "Pago Local (Front Desk)"

- Gateway propio de WooCommerce (`WC_Cogent_Front_Desk_Gateway`) para pedidos que el cliente ya pagó en persona (transferencia o datáfono). Registra el pedido como pagado sin hacer ningún cobro online.
- Solo lo ven **administradores y gestores de la tienda**. Los clientes no lo ven en el checkout.
- El botón cambia a "Confirmar Pago" cuando se selecciona este método.
- Detalle técnico: el registro va en el filtro `woocommerce_payment_gateways` y no en `plugins_loaded`, porque los temas cargan después de que ese hook se dispara.

---

## 7. Imágenes de producto

- **Pipeline en Python con rembg** (IA para quitar fondos) sobre todo el catálogo:
  - Fase 1: procesa en lote las imágenes de producto leídas desde la base de datos.
  - Fase 2: aplica solo las aprobadas (con lista de exclusiones). Guarda el original como `.orig`, actualiza en MySQL la ruta y el tipo MIME, regenera los metadatos de WordPress y deja un inventario de cambios.
- Backup completo de la base de datos antes de la corrección de medios.
- Imágenes de categoría y SVG del hero propios.

---

## 8. Migración a producción sin riesgo

En lugar de reemplazar la base de datos de producción (que tiene pedidos y suscripciones reales), construí una **herramienta de migración propia** que aplica solo los cambios de diseño.

- **Exportador** (`export.php`): genera un paquete con un `manifest.json` y los medios. Incluye 20 páginas, 16 productos actualizados (solo textos, imágenes y especificaciones, nunca precios ni stock), 6 productos nuevos del Pro Kit, 10 destacados, 424 imágenes (3.174 archivos, 387 MB), el grupo de ACF, el formulario de Fluent Forms, el CSS personalizado, los menús y los ajustes.
- **Importador** (`cogent-migrate.php`, ~1.100 líneas, se ejecuta con WP-CLI) con estas fases:
  - `check`: muestra el plan sin cambiar nada.
  - `prepare`: añade elementos invisibles para los visitantes.
  - `switch`: cambia al diseño nuevo.
  - `rollback`: vuelve al diseño anterior.
  - `status`: muestra qué se ha hecho.
- **Garantías de seguridad**:
  - Todas las escrituras pasan por una función guardiana que solo acepta páginas, productos, variaciones, adjuntos y CSS. Pedidos, clientes, suscripciones, cupones y reseñas no se pueden tocar.
  - **Backup de cada valor antes de cambiarlo**, guardado en disco paso a paso.
  - Cuenta pedidos, usuarios, suscripciones y reseñas antes y después. Si algún número baja, **hace rollback automático**.
  - **Detección de conflictos**: si una página o un producto se editó en producción después de la copia, lo salta salvo que se indique lo contrario.
  - Remapeo de IDs de medios y productos entre entornos.
- **Verificador** (`verify.php`): compara el sitio después del cambio con el diseño local.
- **Simulación sobre una copia de producción**:
  - 3 ciclos completos check → prepare → switch → verify → rollback.
  - **106/106** comprobaciones idénticas al sitio local.
  - Pedidos, clientes, suscripciones y notas con **huella de contenido idéntica** antes y después (no solo los recuentos).
  - Un fallo forzado a mitad del cambio provocó la **vuelta atrás automática** y el sitio quedó intacto.
  - La simulación encontró 4 bugs, que corregí antes de entregar.
- **Documentación paso a paso** para el despliegue (`LEEME.md`).

---

## 9. Seguridad y auditoría

- Auditoría de la copia del sitio y de los plugins instalados. El escaneo de malware en producción y la revisión de los usuarios administradores son el primer paso del plan de lanzamiento.
- Inventario de plugins innecesarios o abandonados para limpiarlos.

---

## 10. Cronología aproximada (por fecha de los archivos)

| Mes (2026) | Trabajo |
|---|---|
| Abril | Clonado del sitio a local, child theme inicial, sistema de diseño, campos ACF |
| Mayo | Checkout, ficha de producto con AJAX, gateway Front Desk, cross-sells, About, Contacto, Training, Qualifications, pipeline de imágenes con rembg, arreglo del Pro Kit |
| Septiembre | Páginas About, Contacto y de categoría refinadas |
| Octubre | Header y footer nuevos, SDS Sheets, lienzo oscuro de marca, Pro Tips, modelo de precios y envío del Pro Kit |
| Noviembre | Home y ficha de producto finales, eliminación de reseñas inventadas, IDs por slug, herramienta de migración y simulación completa |
