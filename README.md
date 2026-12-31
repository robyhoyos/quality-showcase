# Quality 323 · Gestión para un taller de latonería y pintura

Aplicación de escritorio que lleva el taller completo, desde que entra el vehículo hasta saber cuánto se ganó con él. **Funciona sin internet.**

**Estado:** en producción, más de 50 usuarios · **Equipo:** 2 personas · **Mis principales aportes:** visor 3D de daños, órdenes de trabajo y su PDF, cotizaciones, nómina y cartera

## El problema
El taller necesitaba controlar vehículos, trabajos y dinero en un solo lugar.

## Capturas

Datos de ejemplo, no corresponden a clientes reales.

**Visor 3D para marcar daños**

![Visor 3D con dos daños marcados](capturas/visor-3d.png)

**Tablero**

![Tablero con órdenes y alertas](capturas/tablero.png)

## Qué hace

| Módulo | Funciones |
|---|---|
| Clientes y vehículos | Ficha por cédula y placa, historial de visitas, archivos adjuntos y cambio de propietario |
| Recepción | Ingreso del vehículo con accesorios, combustible y daños marcados en 3D |
| Cotizaciones | Evaluación de piezas, tarifario de procesos y tiempo de entrega |
| Órdenes de trabajo | Consecutivo continuo, estados, historial, operario asignado y PDF |
| Inventario | Consumo por orden, movimientos, proveedores y alertas de poca existencia |
| Dinero | Abonos, recibos, cartera, gastos por categoría, presupuesto, caja y cierres los días 1 y 15 |
| Nómina | Liquidación quincenal por mano de obra y documento soporte local |
| Gerencia | Tablero, rentabilidad por vehículo y reportes en PDF y Excel |
| Seguridad | Dos roles, bloqueo de pantalla, bitácora de cambios y respaldos verificados |
| Comunicación | Mensajes por WhatsApp desde la app |

## Arquitectura

```mermaid
flowchart LR
  R[Interfaz<br/>React + Tailwind] --> P[Preload<br/>API mínima y cerrada]
  P --> I[Canales IPC<br/>permiso por rol]
  I --> S[Servicios<br/>reglas del negocio]
  S --> DB[(SQLite<br/>migraciones versionadas)]
  S --> F[PDF, Excel<br/>y respaldos]
```

- La interfaz **solo muestra datos**: el acceso a la base y la autorización ocurren en el proceso principal.
- Las operaciones que tocan varias tablas van en **transacciones**.
- Los respaldos se restauran solo si pasan la verificación de integridad.
- Contraseñas con bcrypt, política de contenido (CSP) y navegación externa bloqueada.

## Calidad
Más de 290 pruebas automatizadas con Vitest (base de datos, permisos, seguridad e interfaz), ESLint y manuales de uso.

## Tecnologías
Electron · React · Tailwind CSS · SQLite · Vitest · pdfkit · exceljs

El código fuente es privado; puedo mostrarlo en una entrevista.
