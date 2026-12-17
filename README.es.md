# Cogent Coatings — Rediseño y mantenimiento en WooCommerce (Caso de estudio)

*[Read in English](README.md)*

Caso de estudio de mi trabajo como responsable técnico principal de **cogentcoatings.com**, una tienda WooCommerce en vivo en EE. UU. (~1.600 pedidos, ~200 productos), desde 2024 hasta hoy.

> **Nota:** Es un sitio en vivo de un cliente. Este repositorio es solo documentación. No contiene código del cliente, credenciales, exportaciones de la base de datos ni datos de clientes o pedidos.

## Mi rol

- Responsable técnico principal de la tienda: solución de problemas, mantenimiento y actualizaciones.
- Trabajo directo con el dueño para priorizar solicitudes, con un alto grado de autonomía.
- Documentación técnica versionada y checklists de despliegue para cada cambio.

## Proyectos

| # | Proyecto | Resumen |
|---|----------|---------|
| 1 | [Rediseño completo del sitio](docs/01-staging-redesign.md) | Reconstrucción de todo el front-end como child theme a medida sobre Storefront (Divi → Storefront), con sistema de diseño propio, ficha de producto, checkout y páginas de contenido. En vivo en la tienda (desarrollado entre abril y noviembre de 2026). [Versión completa en español](docs/es/rediseno-completo.md). |
| 2 | [Arreglos en productos de suscripción](docs/02-subscription-fixes.md) | Validación del carrito, envíos que no cotizaban y productos internos en la lista de reorden. |
| 3 | [Limpieza después de la migración](docs/03-post-migration-cleanup.md) | Imágenes (132 registros, 375 miniaturas), carrito, categorías y diseño del checkout tras la migración y el cambio de tema. |
| 4 | [Lógica del Pro Kit por suscripción](docs/04-pro-kit-subscription.md) | Precios por tamaño, cobros recurrentes correctos, envío UPS por cajas con crédito y el kit completo en cada renovación. |
| 5 | [Método de pago Front Desk](docs/05-front-desk-gateway.md) | Gateway propio, visible solo para el personal, que registra como pagados los pedidos cobrados en persona. |
| 6 | [Migración segura a producción](docs/06-safe-production-migration.md) | Herramienta WP-CLI que aplica solo los cambios de diseño, con backup por paso y rollback automático. 106/106 comprobaciones en una copia de producción, sin tocar pedidos ni suscripciones. |

## Cómo trabajo

1. **Reproducir:** confirmo el problema en el sitio en vivo y en staging, con las DevTools del navegador.
2. **Encontrar la causa raíz:** rastreo la falla hasta su origen (configuración, datos, scripts o tema) en vez de tapar el síntoma.
3. **Proteger los datos:** hago backup de la base de datos antes de cualquier cambio masivo, y los cambios riesgosos van primero a staging.
4. **Arreglar y verificar:** pruebo de punta a punta con pedidos de prueba reales por el carrito, el checkout y el envío.
5. **Documentar:** registro cada cambio en la documentación versionada y en el checklist de despliegue.

Uso herramientas de IA (Claude, Claude Code) para diagnosticar más rápido y escribir scripts de diagnóstico. Reviso y pruebo todo lo que producen antes de que llegue a la tienda.

## Tecnologías

PHP 8.2 · WordPress (hooks, filtros, child themes, WP-CLI) · WooCommerce (gateways, carrito, envíos, suscripciones, HPOS) · Storefront · ACF · WPC Composite Products · Fluent Forms · FiboSearch · UPS · Stripe / PayPal · JavaScript / jQuery / AJAX · CSS (BEM, variables, mobile-first) · MySQL · Python (rembg) · LocalWP · DevTools del navegador

## Contacto

**Daniel Uribe**, Desarrollador WordPress / WooCommerce · New Jersey
uribearciladaniel@gmail.com · Bilingüe (inglés/español)
