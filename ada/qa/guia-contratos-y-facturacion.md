# Contratos y facturación recurrente: cómo se comportan

Del pedido o la solicitud hasta la factura que se repite cada mes. Sirve para probar y para saber qué esperar sin abrir el código.

| Busco | Sección |
|---|---|
| Qué se vuelve qué, y quién lo mueve | [1. El camino](#1-el-camino) |
| Qué elijo en la condición del contrato | [2. La condición](#2-la-condición-del-contrato) |
| Cuándo se cobra y cuánto | [3. Ciclos](#3-ciclos-de-facturación) · [4. Permanencia](#4-permanencia-renovación-y-descuento) |
| Qué queda debiendo | [5. Métodos de pago](#5-métodos-de-pago) |
| Cambiar o terminar un contrato | [6. Cambios](#6-cambios-sobre-un-contrato) |
| Casos para probar | [7. Pruebas](#7-casos-para-probar) |

## 1. El camino

```mermaid
---
title: De la solicitud o el pedido al cobro que se repite
---
flowchart LR
    S(["📝 Solicitud<br/>calculadora"]):::entrada --> E["⏳ Espera aprobación"]:::espera
    P(["🛒 Pedido<br/>del negocio"]):::entrada --> E
    E -->|"Rechazar, con motivo"| X["🚫 Cancelado"]:::fuera
    X -.->|"Volver a pendiente"| E
    E -->|"Aprobar + medio de pago"| F["🧾 Primera factura<br/>y sus pagos"]:::venta
    F -->|"lleva condición y<br/>algo recurrente"| C["📄 Contrato activo"]:::venta
    F -->|"sin condición"| Z(["✅ Venta cerrada"]):::fin
    C -->|"cada día, al llegar la fecha"| R["🔁 Factura recurrente"]:::venta
    R --> C
    C --> T(["🏁 Terminado o<br/>Cancelado"]):::fin

    classDef entrada fill:#f7f5ff,stroke:#cfc3f2,color:#4c1d95
    classDef espera fill:#fff8f1,stroke:#f3c9a0,color:#8a4b16
    classDef venta fill:#f3faf4,stroke:#a7d9b4,color:#1d4d2b
    classDef fuera fill:#fdf4f4,stroke:#e7b3b3,color:#7f1d1d
    classDef fin fill:#f5f5f5,stroke:#c9c9c9,color:#333
```

| | Solicitud | Pedido del negocio |
|---|---|---|
| Nace en | la calculadora (alguien quiere entrar) | la pantalla de pedidos, por alguien del negocio |
| Se decide en | **Solicitudes**: Aprobar, Rechazar, Editar | **Pedidos** |
| Se puede editar | mientras espera y no tenga factura | mientras espera aprobación |
| Vence | sí: vencida no se aprueba, se guarda de nuevo con los precios de hoy | no |
| Después de aprobar | **Por aprovisionar** → **Aprovisionadas** | sigue su alistamiento y entrega |

Reglas que conviene saber:

- **Aprobar es facturar y cobrar en un solo paso.** Los pagos deben sumar lo mismo que la factura.
- Una solicitud, o un pedido con condición, **no se aprueba sin medio de pago**.
- **Volver a pendiente** solo aplica a una solicitud rechazada que nunca se facturó.
- El contrato nace solo si hay **condición** y al menos un producto **recurrente**.
- El contrato muestra **Firmado**, **Aceptado sin firma** o **Sin aceptación**. Son señales: no detienen el cobro.

## 2. La condición del contrato

| Campo | De dónde sale | Qué hace |
|---|---|---|
| Se factura | catálogo de ciclos | cada cuánto se cobra |
| Permanencia (meses) | se escribe | compromiso mínimo; 0 = sin permanencia |
| Descuento | catálogo de descuentos | el porcentaje |
| El descuento se muestra | fijo | **En cada línea** o **A pie de página** |
| Se aplica a | fijo | **Solo productos recurrentes** o **Todos los productos** |
| Cuántas veces | fijo | **En cada cobro**, **Mientras dure la permanencia** o **Solo en la primera factura** |
| Se renueva sola al terminar | casilla | sigue cobrando cuando se cumple la permanencia |
| Se ofrece | casilla | aparece en la calculadora y en el pedido; no afecta contratos ya firmados |

> Los «fijo» son comportamientos programados: no se crean desde un catálogo.

**Qué paga de ahí en adelante** una línea de 100.000 con 20 % de descuento y 12 meses de permanencia:

| Cuántas veces | Primera factura | Dentro de la permanencia | Después, si se renueva |
|---|---:|---:|---:|
| En cada cobro | 80.000 | 80.000 | 80.000 |
| Mientras dure la permanencia | 80.000 | 80.000 | **100.000** |
| Solo en la primera factura | 80.000 | 100.000 | 100.000 |

El descuento que escribe quien vende va al pie, sobre lo que dejó el de la condición, y tiene su propia opción de repetirse o no.

## 3. Ciclos de facturación

El ciclo pregunta cada cuántos meses, el día de corte, el medio de pago, los días de plazo y si es mes vencido.

- **El ciclo es del cliente, no del contrato.** Todos sus contratos se cobran en el mismo.
- Un cliente sin contratos activos toma el ciclo de la condición que firma.
- Si ya tiene contratos activos en otro ciclo, la aprobación se rechaza: primero **Cambiar ciclo del cliente** (pide motivo y permiso propio).

| Ciclo | Cuándo es el siguiente cobro | Primer periodo |
|---|---|---|
| Mensual | en el próximo día de corte | se cobra solo la parte que falta (prorrateo); si empieza el día de corte, completo |
| De varios meses (ej. anual) | el mismo día, N meses después; el día de corte no cuenta | completo |

Ejemplo mensual con corte el día 1: quien entra el 16 de un mes de 30 días paga la mitad y el 1 siguiente paga el mes completo.
Ese primer periodo corto **no cuenta** para la permanencia: los meses completos se cobran después.

**El cobro automático** corre una vez al día (03:00 UTC, 22:00 en Colombia):

```mermaid
---
title: Lo que hace la corrida diaria, en orden
---
flowchart LR
    A["1 · Aplica los cambios<br/>programados"]:::paso --> B["2 · Cierra los contratos<br/>cumplidos que no renuevan"]:::paso --> C["3 · Factura lo que<br/>llegó a su fecha"]:::paso
    classDef paso fill:#f3faf4,stroke:#a7d9b4,color:#1d4d2b
```

- Una factura por contrato, en tiquete o electrónica según diga el contrato.
- Correrlo dos veces el mismo día no cobra doble.
- Si hay atraso, cobra **un periodo por día** hasta ponerse al día.
- Si un contrato falla, se registra y los demás se cobran.

## 4. Permanencia, renovación y descuento

| Permanencia | Se renueva sola | Qué pasa |
|---|---|---|
| 0 meses | da igual | se cobra hasta que se rescinda |
| 12 meses | sí | al cumplirse sigue cobrando, **sin una permanencia nueva** |
| 12 meses | no | cobra los 12 y el contrato queda **Terminado** al acabar lo pagado |

- En un contrato anual de 12 meses, la primera factura ya cubre la permanencia: sin renovación hay **un solo cobro**.
- **No renovar**, desde el contrato, apaga la renovación de uno ya firmado.
- **Rescindir** antes de tiempo deja de cobrar. El sistema **no cobra penalidad ni devuelve dinero**.

## 5. Métodos de pago

El plazo del medio decide todo:

| Días de plazo del medio | La factura queda |
|---|---|
| 0 (efectivo, transferencia) | pagada al emitirse |
| Más de 0 (crédito) | con saldo en cartera, a ese plazo |

**En las facturas que se repiten** manda el medio del ciclo:

| Caso | Plazo para pagar |
|---|---|
| Ciclo con medio de plazo 0 | ninguno: **la factura nace pagada**, aunque nadie haya recibido el dinero |
| Ciclo con medio a crédito, anticipado | los días de plazo del ciclo (mínimo 1) |
| Ciclo con medio a crédito, mes vencido | esos días + 30 |
| Cliente sin ciclo | crédito, con el plazo propio del medio |

Al aprobar una venta a crédito con condición, el cupo del cliente **se sube solo** hasta cubrir lo que debe, esta venta y el resto de la permanencia.

## 6. Cambios sobre un contrato

| Acción | Cuándo aplica | Qué cobra |
|---|---|---|
| Aumentar una cantidad | de inmediato | la diferencia, por lo que falta del periodo |
| Agregar un producto | de inmediato | lo mismo; no puede repetir uno que ya está |
| Reducir o Retirar una línea | desde la próxima facturación | nada; no se puede retirar la última línea |
| Cambiar ciclo del cliente | desde el siguiente cobro | nada |
| No renovar | al cumplirse la permanencia | nada |
| Rescindir | hoy o antes: ya. Con fecha futura: ese día | nada |
| Anular el otrosí | solo lo que aún está programado | nada |

**Ampliar desde una solicitud** (otrosí): al aprobar, lo que se paga una vez va por el medio elegido y lo recurrente, por los días que faltan, queda a crédito. Si el contrato tiene un cobro vencido ese día, primero se corre la facturación.

| Estado del contrato | Significa |
|---|---|
| Activo | se cobra |
| Terminado | cumplió su permanencia |
| Cancelado | se rescindió |
| Suspendido | no se cobra; el catálogo permite reactivarlo o cancelarlo |

## 7. Casos para probar

| # | Haga | Debe pasar |
|---|---|---|
| 1 | Condición anual, 12 meses, «Se renueva sola» sin marcar; apruebe | una factura de 12 meses; ningún cobro más |
| 2 | Condición mensual, 12 meses, «Mientras dure la permanencia», «Se renueva sola» | el texto a leer dice a cuánto pasa la cuota |
| 3 | La misma con 0 meses | la condición no se deja guardar |
| 4 | «Solo en la primera factura» | la cuota del texto es la completa, sin descuento |
| 5 | Ciclo mensual, apruebe un día que no sea de corte | primera factura prorrateada y fecha siguiente en el corte |
| 6 | Cliente con contrato mensual; apruébele una condición anual | se rechaza y dice que cambie el ciclo del cliente |
| 7 | Rechace una solicitud y use **Volver a pendiente** | vuelve a la pestaña Pendientes |

**Última revisión:** 2026-12-19.
