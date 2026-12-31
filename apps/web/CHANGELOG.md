# web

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

## 1.6.1

### Patch Changes

- 55d5f12: Exige roles y permisos efectivos de Access para todas las funciones de Billing y rechaza el modo temporal basado sólo en iniciar sesión. Conserva los alcances por permiso y la lectura global independiente de los reintentos de webhooks.

## 1.6.0

## 1.5.0

## 1.4.1

## 1.4.0

## 1.3.0

## 1.2.0

## 1.1.0

## 1.0.4

## 1.0.3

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
