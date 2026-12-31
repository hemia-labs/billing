# api

## 1.7.0

### Minor Changes

- 06beef9: Permite configurar conexiones PayPal por producto desde Integraciones de Billing, con secretos cifrados, webhooks por conexión y conservación de la app original en contratos y reintentos. Añade administración de credenciales actuales e históricas sin exponer secretos en consultas.

  El detalle del producto muestra el proveedor y tipo de cobro en modo consulta; la configuración y rotación de credenciales se realizan desde Integraciones, eligiendo primero PayPal y después el producto en un panel lateral con ayuda desplegable.

  Separa el borrador de la conexión vigente: guardar conserva los cobros actuales y activar realiza la sustitución de forma transaccional, con controles de concurrencia. El panel usa «Conectar PayPal» y «Producto asociado».

  Actualiza las tarjetas de Integraciones y PayPal con icono, descripción breve y pie separado para configurar o consultar, manteniendo estados y permisos reales.

  La card de PayPal abre una pantalla propia con conexiones por producto y creación o edición en panel lateral; el mosaico de proveedores deja de mostrar la tabla de conexiones y conserva compatibilidad con enlaces anteriores.

  Asocia los IDs de planes y complementos PayPal a su conexión, conserva mappings históricos y fija la conexión y mapping de cada intento. Permite administrar asociaciones por precio sin mezclar apps tras cambiar la conexión vigente. La migración conserva los IDs existentes sin adivinar su app.

- 06beef9: Permite desactivar, reactivar y eliminar planes desde su detalle. La eliminación es lógica y rechaza planes con suscripciones, checkouts o intentos de pago pendientes; conserva el historial comercial y coordina las compras concurrentes.

### Patch Changes

- 06beef9: Evita el ciclo de login cuando Access no está disponible, muestra recuperación manual con estados de error diferenciados y conserva HTTP 503 durante la renovación de sesión. Agrega el comando local `dev:stack` para iniciar Identity, Access y Billing con comprobaciones de disponibilidad.

  Registra las entidades TypeORM desde los módulos de Nest y comprueba metadatos y disponibilidad PostgreSQL en la readiness de Billing, evitando marcar como sana una API sin catálogo operativo.

- 06beef9: Proyecta en el intento autorizado la configuración pública de la conexión PayPal fijada y el ID de la suscripción ya creada. Reutiliza el mismo intento idempotente, omite secretos, revisiones y prorrateos, y conserva la redirección cuando la ventana no está disponible. La aprobación del navegador no activa el plan; sigue dependiendo del webhook.

  Al confirmar el receipt listo, despierta el outbox existente en la misma transacción para que un checkout lento pueda continuarse mediante un único GET disparado por webhook, sin polling. El snapshot no incorpora datos del comprador ni nuevos campos.

## 1.6.1

### Patch Changes

- 55d5f12: Exige roles y permisos efectivos de Access para todas las funciones de Billing y rechaza el modo temporal basado sólo en iniciar sesión. Conserva los alcances por permiso y la lectura global independiente de los reintentos de webhooks.

## 1.6.0

### Minor Changes

- 6dd84d9: Agrega un rol de solo lectura para los webhooks de todas las organizaciones y conserva la compatibilidad con las asignaciones existentes de Billing.

## 1.5.0

### Minor Changes

- 811b07a: Expone el historial paginado de pagos registrados del consultorio mediante una consulta de integración acotada por organización y producto. Incluye todas las suscripciones, referencias PayPal e importes de reembolsos confirmados, sin ejecutar operaciones financieras ni cambiar el esquema.

## 1.4.1

### Patch Changes

- 867977c: Process verified PayPal webhooks promptly, shorten checkout response waits, and log the duration of external checkout calls.

## 1.4.0

### Minor Changes

- 550724f: Expose Payments connection discovery and resolution v2 with the independent `billing.integration.connections.read` machine permission. Resolve only the authenticated client's published snapshot for an active authorized product. Catalog, checkout and license operations retain their existing permissions. Keep the published v1 contract available for Payments 0.11.0 clients. No Billing database migration is required.

## 1.3.0

### Minor Changes

- 4ece12c: Add public Payments connection discovery and authenticated snapshot resolution for the verified OAuth machine client. Reuse `billing.integration.catalog.read`, enforce the current client policy and active authorized product, and return only versioned configuration without secrets.

  Persist Console-published connections in the existing service-client policy, preserving omitted snapshots and merging updates under the existing transaction lock. No database migration or seed is required. Discovery derives its public Billing origin from the configured SSO redirect URI rather than request headers.

## 1.2.0

### Minor Changes

- 53b91f9: Add subscription renewal resumption and future renewal plan changes through durable, idempotent payment attempts. Expose pending renewal approval and checkout state, preserve paid access until the current period ends, and reconcile PayPal subscription payments, cancellations and refunds with the effective billing period.

  Recover pending checkout attempts without duplicating provider subscriptions, exclude abandoned checkouts from the current subscription, and retain the initiating organization and client when resuming approval.

## 1.1.0

### Minor Changes

- 78364d0: Add an opt-in authenticated authorization mode for Console while preserving signed sessions and organization isolation. Scope service-client policy management to the selected organization and isolate cached contexts by authorization mode.

## 1.0.4

### Patch Changes

- 8400a24: Use whole-second timestamps required by the PayPal notification history API and report safe recovery failure reasons.

## 1.0.3

### Patch Changes

- 0f0ef4a: Recover missing PayPal refund webhook deliveries for known Billing payments using signed redelivery from the provider history.

## 1.0.2

### Patch Changes

- b9e4651: Fix Billing publication when a newly created draft is not visible through the release-by-tag endpoint. Keep the returned release ID and locate pending drafts through the authenticated paginated release listing, without replacing images or existing assets.

## 1.0.1

### Patch Changes

- 01cc47b: Expose an authenticated, read-only Billing integration compatibility contract and deployed application version for consumer deployment preflight checks.

## 1.0.0

### Major Changes

- f95840a: Primera release de Billing con CI, imagenes privadas, tags billing-vX.Y.Z, notas de Changesets y despliegue automatico con verificacion de migraciones.

  Permite arrancar en produccion con facturacion fiscal explicitamente deshabilitada mediante BILLING_FISCAL_PROVIDER=disabled; rechaza emision y cancelacion antes de reservar operaciones y nunca simula resultados fiscales.
