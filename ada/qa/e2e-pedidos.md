# Prueba de Pedidos: un pedido, un ciclo, una pantalla

> **Menú principal → Pedidos** (`/pedidos`). La abre quien tenga `TABLE_SERVICE`, `ORDER_APPROVE`, `ORDER_PREPARE`,
> `ORDER_DISPATCH` u `ORDER_CHARGE`, y cada persona ve solo sus pestañas.

```mermaid
---
title: Por dónde pasa un pedido
---
flowchart LR
    N(["Nuevos"]):::nuevo --> A(["Alistando"]):::sigue
    A --> E(["Por entregar"]):::sigue
    E --> F(["Finalizados"]):::fin
    N -.->|"rechazar"| F
    classDef nuevo fill:#fff8f1,stroke:#f3c9a0,color:#8a4b16
    classDef sigue fill:#f3faf4,stroke:#a7d9b4,color:#1d4d2b
    classDef fin fill:#f7f5ff,stroke:#cfc3f2,color:#4c1d95
```

## Antes de empezar

| # | Haz | Esperado | ✓ |
|---|---|---|---|
| P-01 | En **Productos → Inventario** (o en **Platos**) usa **Marcar «Pedir»** en lo que vas a vender | Solo lo marcado se puede pedir | ☐ |
| P-02 | Intenta agregar a un pedido un producto sin marcar | Se rechaza: «no se puede pedir: primero marca «Pedir»» | ☐ |

## Quien aprueba (`ORDER_APPROVE`)

| # | Haz | Esperado | ✓ |
|---|---|---|---|
| P-10 | Pide desde el catálogo público y abre **Nuevos** | La tarjeta dice «Catálogo público»; el menú cuenta el pedido | ☐ |
| P-11 | **Aprobar** → *Aprobar* | Pasa a **Alistando** | ☐ |
| P-12 | En otro pedido, *Aprobar y cobrar* con un medio de pago | Sale «Pagado»; el inventario baja | ☐ |
| P-13 | **Rechazar** con motivo | Termina en **Finalizados** | ☐ |

## Quien alista (`ORDER_PREPARE`)

| # | Haz | Esperado | ✓ |
|---|---|---|---|
| P-20 | En **Alistando** usa **Marcar listo** | Pasa a **Por entregar**; el inventario **no** cambia | ☐ |

## Quien entrega y cobra (`ORDER_DISPATCH`, `ORDER_CHARGE`)

| # | Haz | Esperado | ✓ |
|---|---|---|---|
| P-30 | Domicilio: **Despachar** → **En camino** | Avanza; el inventario sigue igual | ☐ |
| P-31 | Mira los botones antes de cobrar | No aparece **Entregado**: primero **Cobrar** | ☐ |
| P-32 | **Cobrar** | El inventario baja una sola vez; aparece **Entregado** | ☐ |
| P-33 | **Entregado** | Termina en **Finalizados** | ☐ |
| P-34 | Cancela un pedido sin cobrar | El inventario no cambia | ☐ |

## Facturación: borradores y albaranes

| # | Haz | Esperado | ✓ |
|---|---|---|---|
| P-40 | Abre una factura en **Borrador** sin pedido → **Confirmar venta** | Queda facturada y el inventario baja | ☐ |
| P-41 | **Anular borrador** en otra | Queda anulada; el inventario no cambia | ☐ |
| P-42 | Abre la factura borrador de un pedido | Solo ofrece **Cobrar desde Pedidos** | ☐ |
| P-43 | En **Albaranes**, mira el de un borrador | No ofrece confirmar | ☐ |
