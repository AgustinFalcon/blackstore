# Evidencia local — BlackStore ferretería showcase

Fecha: 2026-11-22  
Rama: `feat/blackstore-ferreteria-showcase-20261122`  
Base: `master` (`ff22c12`)

## Dataset demostrable

- 80 productos ficticios, 80 SKUs únicos y 14 categorías.
- Imágenes HTTPS de presentación con carga diferida y fallback local tipado.
- 15 clientes ficticios con dominios `example.invalid` y teléfonos no reales.
- 24 ventas históricas: cuatro medios de pago cerrados, multilínea,
  descuentos y dos devoluciones.
- 40 movimientos iniciales de stock, caja abierta, ingresos, egresos y cierres
  históricos.
- Estados de stock normal, bajo, agotado e inactivo.

## Flujos ejercitados

Catálogo, búsqueda, filtros, detalle, CRUD demo, carrito, descuentos, cobro en
efectivo/tarjeta/transferencia/QR simulado, pagos mixtos, rechazo/reintento,
recibos, devolución, inventario, caja, reportes, CSV, roles, responsive y
accesibilidad de teclado.

## Gates locales

| Gate | Resultado |
| --- | --- |
| `npm run typecheck` | PASS |
| `npm run build` | PASS; demo lazy chunk 173.97 kB |
| `npm run test:demo:domain` | 80/80 PASS |
| `npm run test -- --no-progress` | 438/438 PASS |
| `npm run test:demo` | 53/53 PASS, incluido CDN caído → fallback local |

La ejecución del browser se realizó fuera del sandbox porque Chromium y las
imágenes HTTPS necesitan el entorno Windows completo. No se observaron llamadas
HTTP de negocio desde la superficie demo.

## Límites explícitos

Esta evidencia certifica únicamente el modo demostración local. No certifica
StoreCore live, Mercado Libre, Mercado Pago, ARCA, Correo Argentino ni ninguna
homologación externa. No se incorporaron credenciales, tokens ni PII real.

## Revisiones independientes

La primera pasada de bugs, seguridad y SDD encontró el mismo P2: las imágenes
remotas no activaban el fallback. Se incorporó un handler con guard contra
bucles en tarjetas y modal, más un E2E que aborta Unsplash. La segunda pasada de
los tres reviewers resultó **APPROVE**, sin P0–P3 pendientes.

## Evidencia hospedada del corte de implementación (antecedente)

- Commit de implementación: `67fc4e12ae4d08bd679fab1721544d48c30535e3`.
- Pull request: `#72` (`feat/blackstore-ferreteria-showcase-20261122`).
- GitHub Verify: ejecución `45000055529`.
- `frontend`: PASS en 27 s.
- `backend`: PASS en 3 min 48 s.
- `frontend-browser`: PASS en 2 min; contratos demo y rutas operativas.
- `dct-browser`: PASS en 8 min 20 s; PostgreSQL 16 y reinicio del JAR real.

BFS-04 queda cerrado en modo demo. La exigencia de CI del head documental final
de #72 quedó cubierta por el registro siguiente; no permanece como tarea local.

## Cierre integrado reconciliado — 2026-11-29

- PR [#72](https://github.com/AgustinFalcon/blackstore/pull/72): head final
  `019e6087a6768d7c09ff29d06999ccb138fe4e13`, merge
  `cf61c25a25e0e50e9bc7bf054fed387dc09c3965`.
- Verify del head final
  [45001319162](https://github.com/AgustinFalcon/blackstore/actions/runs/45001319162):
  `frontend`, `backend`, `frontend-browser` y `dct-browser` PASS (4/4).
- PR [#73](https://github.com/AgustinFalcon/blackstore/pull/73): head `074247a0`,
  merge `b23902e43e2c866e20959bd88f26748f7d2be192`. Sólo ajusta la aserción
  browser de `frontend/e2e/demo/payment-scenarios.spec.ts` para aceptar imagen
  remota o fallback local; no es una nueva integración de negocio.
- Base documental comprobada: `origin/master b23902e43e2c866e20959bd88f26748f7d2be192`.
- No hay evidencia CI post-merge #72/#73 incorporada a este cierre; no se
  infiere PASS desde el merge ni se hereda Verify #72 para #73.

Las validaciones locales de arriba corresponden al corte original, no a una
nueva ejecución durante esta reconciliación. El piloto, contrato canónico,
adapter live y homologaciones externas siguen sujetos a sus gates. La
integración operativa StoreCore↔BlackStore se reserva a `release/1.0` después
de facturación y Correo Argentino homologados. Este registro no autoriza
activación, canary, deploy, tag ni publicación.
