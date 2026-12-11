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
| 1 | [Rediseño completo en staging](docs/01-staging-redesign.md) | Rediseño de todo el sitio en un entorno local (LocalWP) para proteger la tienda en vivo y sus pedidos. |
| 2 | [Arreglos en productos de suscripción](docs/02-subscription-fixes.md) | Validación del carrito, envíos que no cotizaban y productos internos en la lista de reorden. |
| 3 | [Limpieza después de la migración](docs/03-post-migration-cleanup.md) | Imágenes (132 registros, 375 miniaturas), carrito, categorías y diseño del checkout tras la migración y el cambio de tema. |

## Cómo trabajo

1. **Reproducir:** confirmo el problema en el sitio en vivo y en staging, con las DevTools del navegador.
2. **Encontrar la causa raíz:** rastreo la falla hasta su origen (configuración, datos, scripts o tema) en vez de tapar el síntoma.
3. **Proteger los datos:** hago backup de la base de datos antes de cualquier cambio masivo, y los cambios riesgosos van primero a staging.
4. **Arreglar y verificar:** pruebo de punta a punta con pedidos de prueba reales por el carrito, el checkout y el envío.
5. **Documentar:** registro cada cambio en la documentación versionada y en el checklist de despliegue.

Uso herramientas de IA (Claude, Claude Code) para diagnosticar más rápido y escribir scripts de diagnóstico. Reviso y pruebo todo lo que producen antes de que llegue a la tienda.

## Contacto

**Daniel Uribe**, Desarrollador WordPress / WooCommerce · New Jersey
uribearciladaniel@gmail.com · Bilingüe (inglés/español)
