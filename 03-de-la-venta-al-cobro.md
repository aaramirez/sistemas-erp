---
titulo: "De la venta al cobro: cotización, pedido, entrega y factura"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la venta al cobro: cotización, pedido, entrega y factura

*Benjamín Escalante entra a la tienda de Muebles del Roble y pide diez sillas, pero el almacén solo tiene siete. En esa venta se ve todo el flujo del ERP: una cotización que se vuelve pedido, una entrega que nace sola, una factura que sigue a la entrega y un cobro que cierra la cuenta. Este capítulo la recorre documento por documento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html.

El 14 de octubre de 2026, Benjamín Escalante pidió diez sillas Roble en la tienda de Muebles del Roble; el almacén tenía siete. Con ese pedido, Lorena Mora, vendedora de la tienda que dirige Abigail Cordero, y Casimiro, el jefe del almacén, usaron en el **ERP** (*Enterprise Resource Planning*, el sistema único de la empresa del capítulo 1) cuatro documentos que se enlazan solos. Eso es el flujo **de la venta al cobro** (*order-to-cash*): lo que pasa desde que alguien acepta comprar hasta que el dinero entra a la caja.

## El pedido llega ganado: aquí empieza la cotización

Antes de la cotización hay una conversación: un prospecto, una visita, una oportunidad que se gana o se pierde. Eso es del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y se cuenta en el curso de CRM, en el capítulo [«Oportunidades, embudo y pronóstico»](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html) y en el de [«De la venta a la activación»](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html). Este capítulo empieza cuando el cliente ya dijo que sí y hay que convertir ese sí en documentos que muevan al almacén y a la contabilidad.

> **Imagínalo así.** La cadena de postas. Un relevo se gana pasando el testigo sin soltarlo: el pedido se lo pasa al almacén, el almacén a facturación y facturación a la caja. Cada corredor sabe exactamente quién le entregó el testigo y a quién se lo debe entregar. Los documentos de un ERP son los testigos, y cada uno lleva escrito de quién viene.

Cada número de documento lleva un prefijo que dice qué es: **PV** (pedido de venta), **ENT** (entrega), **FAC** (factura) y **PAG** (pago o cobro), seguido del año y un consecutivo. Con la **cadena de documentos** de una venta se ve así:

*Diagrama: **La cadena de documentos de una venta.** Un pedido de 10 sillas (PV/2026/0477) produce una entrega de 7 sillas (ENT/2026/0476), de la cual cuelga una entrega pendiente de 3 sillas (ENT/2026/0477); después, una factura por lo entregado (FAC/2026/0478, US$684,25) con su cobro (PAG/2026/0536), y una segunda factura (FAC/2026/0496, US$293,25) con su cobro (PAG/2026/0557). Cada documento nace del anterior y lleva su estado. Debajo, los asientos contables que dejan el costo, la factura y el cobro.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-1))

## Cotización, pedido de venta y la confirmación que lo cambia todo

En `erp-ejemplo`, la **cotización** (*quotation*) y el **pedido de venta** (*sales order*) son **el mismo documento** en dos momentos. Lorena crea el pedido en estado **borrador**: es una cotización. Se puede editar, mandar al cliente, cambiar el precio o las cantidades, y no toca nada fuera de sí misma: sin reserva, sin movimiento de inventario, sin asiento contable. El número ya existe desde que se crea, y no cambia al confirmarse (`PV/2026/0477`).

El pedido tiene tres cosas:

- **Cabecera**: cliente, fecha, fecha prometida de entrega, vendedor, canal (tienda, en línea, mayorista o **EDI**, *Electronic Data Interchange*: el cliente grande manda su pedido como archivo), empresa y política de facturación.
- **Líneas**: producto, cantidad, precio y el impuesto. Las de Benjamín son una: 10 × Silla Roble (`MUE-001`) a US$85,00, con **IVA** (impuesto al valor agregado) del 15 %: base 850,00, IVA 127,50 y total US$977,50.
- **Estado**: en qué punto de su vida está.

**Confirmar** es el verbo que lo cambia todo. Es el momento en que el pedido pasa de la oferta al compromiso: desde ahí no se edita más (si el cliente cambia de idea, se cancela o se corrige con un documento nuevo), y el ERP hace por su cuenta lo que antes hacía una persona con una hoja: **crea la entrega** y **reserva** lo que hay en el almacén. Nadie teclea la entrega. En otras empresas, y en Odoo, el efecto es el mismo con otros nombres: *confirm* en Odoo, *submit* en ERPNext.

*Esta sección tiene código; si no programas, lee la práctica al final del capítulo.* Esto es lo esencial de `confirmar` en `modulos/ventas/modelos.py` (resumido):

```
@publico
def confirmar(self):
    for p in self:
        if not p.lineas:
            raise ErrorValidacion("un pedido sin líneas no se confirma")
        if p.estado == "bloqueado":                              # quien vende no se salta el límite
            raise TransicionProhibida("no se puede confirmar un pedido bloqueado por crédito: lo libera el jefe de ventas")
        estados.comprobar(p, "confirmado", "confirmar")          # ¿el estado actual permite confirmar?
        motivo = p._motivo_de_bloqueo() if p.estado == "borrador" else ""   # ¿se pasa del límite de crédito?
        if motivo:
            estados.pasar(p, "bloqueado", "bloquear")
            continue
        p._confirmar_sin_credito()                                # crea la entrega y reserva el stock
```

El decorador `@publico` marca el método como un «botón» que también puede llamarse desde la API (el capítulo 11 lo explica). Cuatro decisiones están en esas líneas: un pedido sin líneas no se confirma; un pedido bloqueado por crédito no se confirma otra vez, solo lo libera `aprobar_credito`; el sistema pregunta si la transición es legal; y revisa el crédito antes de comprometer mercadería.

> **Laboratorio interactivo: De la cotización al último cobro**
>
> El caso real de Benjamín Escalante en nueve pasos: cotizar, confirmar, entregar 7 sillas, facturar 7, cobrar, recibir las sillas que faltaban, entregar 3, facturar 3 y cobrar. En cada paso pulsa un documento de la cinta para ver su estado, su asiento contable y cómo cambia el almacén.
>
> Es el caso real de **Benjamín Escalante** en `erp-ejemplo`: pedido **PV/2026/0477** del 14-10-2026, 10 sillas (`MUE-001`) a US$85,00 más IVA del 15 %, política de facturación «por lo entregado» y solo 7 sillas en el almacén. El costo de cada silla en esos días era de US$55,70. Los números de cada documento y de cada asiento son los que muestra `python -m erp.ver`. Un pedido tiene más estados (bloqueado, cancelado); aquí se muestra el camino feliz.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-lab-1

## Reservar inventario, entregar y facturar

La **reserva** (*reservation*) aparta mercadería del stock para un pedido concreto, sin sacarla todavía del almacén: nadie más puede venderla. Al confirmar, el almacén reservó 7 de las 10 sillas, porque solo había siete. Los principales estados de una entrega son tres (el modelo tiene además borrador y cancelado): **esperando** (falta mercadería), **listo** (todo reservado) y **hecho** (la mercadería salió). Con 7 reservadas de 10, la entrega queda «esperando».

Casimiro entrega lo que hay. Con las 7 sillas, el ERP:

1. mueve el inventario de `WH/Stock` a «Clientes»;
2. deja el primer **asiento contable**: el costo de lo entregado, 7 × US$55,70 = US$389,90, que sale de la cuenta 1410 Inventario de productos terminados y entra a 5105 Costo de ventas;
3. crea una **entrega pendiente** (*backorder*) por las 3 sillas que faltan, `ENT/2026/0477`, que queda esperando mercadería.

El 17 de octubre el taller fabrica 10 sillas y las lleva al almacén. Al entrar mercadería, el ERP revisa las entregas que esperaban: la pendiente reserva sola las 3 sillas y pasa a «lista». El 19 de octubre Casimiro la entrega. Total: **un pedido, dos entregas, dos facturas, dos cobros**.

Si el cliente devuelve mercadería, el flujo corre al revés: una **devolución** (*return*) mete las sillas de nuevo al stock y, si ya estaban facturadas, el ERP emite una **nota de crédito** (*credit note*) que reduce la deuda del cliente o se le reembolsa. En la base de ejemplo hay seis notas de crédito de ese tipo. El sistema no deja devolver más de lo que se entregó: «no se puede devolver 5 de Silla Roble: solo se entregaron 2».

El inventario a fondo (ubicaciones, lotes, costeo) está en el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html).

## Políticas de facturación: por lo pedido o por lo entregado

Cuando el almacén entregó 7 de 10, ¿qué se factura? Depende de la **política de facturación** del pedido. En `erp-ejemplo` hay tres:

- **Por lo entregado**: se factura lo que ya salió del almacén. Es la de casi todos los pedidos de Muebles del Roble (696 de 697).
- **Por lo pedido**: se factura todo al confirmar, aunque aún no se haya entregado. Sirve cuando el cliente paga anticipado o cuando hay un contrato.
- **Por hitos**: se factura por avance de un proyecto. Es el caso de la cocina instalada (capítulo 7).

Con «por lo entregado», Benjamín recibe una factura por 7 sillas el 14 de octubre: 7 × 85,00 = 595,00 más IVA de 89,25, es decir US$684,25. El 19 de octubre, al entregar las 3 restantes, el ERP factura lo entregado que no se había facturado: 255,00 más IVA de 38,25, US$293,25. Con «por lo pedido» habría una sola factura de US$977,50 desde el primer día, tres sillas facturadas que el cliente todavía no tenía.

*Diagrama: **La entrega parcial y las dos políticas de facturación.** Arriba, las 10 sillas se entregan en dos veces: 7 el 14-10 y 3 el 19-10. Con la política por lo entregado hay dos facturas (7 sillas por US$684,25 y 3 por US$293,25) y lo facturado nunca supera lo entregado. Con la política por lo pedido hay una sola factura de 10 sillas por US$977,50 el 14-10, y quedan 3 sillas facturadas sin entregar (US$293,25).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-3))

> **Laboratorio interactivo: Entrega parcial: 7 de 10**
>
> Mueve el deslizador de sillas entregadas, cambia entre «por lo pedido» y «por lo entregado» y mira, en tres cuadros, la entrega, la factura y el saldo. Marca si el cliente pagó la primera factura.
>
> Pedido de 10 sillas (`MUE-001`) a US$85,00 más IVA del 15 %, como el de Benjamín Escalante en `erp-ejemplo`: 7 sillas en el almacén al confirmar. El pedido real se facturó por lo entregado; la comparación con «por lo pedido» y la idea de mover el deslizador a otros valores (por ejemplo, 4 de 10) son ejercicios inventados para este laboratorio. Las cifras salen de la misma cuenta que hace el ERP: cantidad × 85,00, más 15 % de IVA.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-lab-2

*En otra empresa pasa lo mismo:* en un taller de reparaciones se factura por lo entregado cuando el equipo sale; en una consultora, por hitos del proyecto; en una suscripción, por lo pedido al inicio de cada periodo.

## Límite de crédito, condiciones de pago y bloqueos

La **condición de pago** (*payment terms*) dice cuándo debe pagar el cliente: contado, o a 15, 30 o 60 días. Si no es de contado, el cliente tiene un **límite de crédito** (*credit limit*): lo máximo que Muebles del Roble está dispuesta a dejar debiendo. Antes de confirmar, el ERP suma lo que ya debe (facturas con saldo, más pedidos confirmados sin facturar) y lo que pide ahora; si pasa del límite, el pedido no se confirma: queda **bloqueado**.

El caso de **Decoraciones Lumen** (30 días, límite de 3.500,00): el 6 de octubre pide 30 lámparas y 10 espejos por 1.656,00 (`PV/2026/0437`). Pero Lumen tiene dos facturas abiertas y vencidas: `FAC/2026/0001`, con saldo de 1.350,00 desde el 25 de junio, y `FAC/2026/0074`, con 1.242,00 desde el 15 de agosto. Deben 2.592,00, y 2.592,00 + 1.656,00 = 4.248,00 supera los 3.500,00. El sistema responde con su motivo:

```
supera el límite de crédito de Decoraciones Lumen: debe 2592.00 + este pedido 1656.00 > límite 3500.00; tiene 2 factura(s) vencida(s)
```

*Diagrama: **El bloqueo por crédito.** A la izquierda lo que Lumen ya debe (dos facturas vencidas, 2.592,00 en total); en el centro el pedido nuevo (PV/2026/0437, 1.656,00); a la derecha el límite de 3.500,00, que la suma de 4.248,00 supera. El pedido queda bloqueado. Abajo, dos salidas: la jefa de ventas aprueba el crédito, o Lumen paga sus facturas vencidas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-4))

Quien vende no se salta el límite: lo libera otra persona, con otro permiso. Abigail Cordero, la jefa de ventas (usuario `acordero`), usa **aprobar crédito**; la vendedora que lo intente recibe «solo el jefe de ventas puede aprobar un pedido bloqueado por crédito», y si solo vuelve a pulsar «Confirmar» sobre el pedido bloqueado recibe `TransicionProhibida: no se puede confirmar un pedido bloqueado por crédito: lo libera el jefe de ventas`. Eso es separación de funciones, que vuelve en las aprobaciones de compra (capítulo 4). Una venta de contado, o a un cliente sin límite, no pasa por este control. La cobranza del dinero vencido (cartas, intereses, conciliación del banco) es de finanzas y se estudia en el curso [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).

## Registrar el cobro y aplicarlo a la factura

El **cobro** (*payment received*) es el último documento de la cadena. Benjamín paga en la tienda el mismo día; el cobro `PAG/2026/0536` se aplica a la factura `FAC/2026/0478`: su asiento mueve el dinero de la cuenta 1205 Clientes a 1105 Caja y bancos, y la factura pasa de «confirmada» a «pagada». Un cobro **se aplica a una factura concreta**; así el ERP sabe cuánto debe el cliente factura por factura, y no solo en total. Si el cliente paga una parte, la factura queda con saldo, y el saldo se ve donde se necesite.

En la base de ejemplo, 712 facturas de cliente están pagadas y 15 siguen abiertas, entre ellas las dos de Lumen. Todo el cobro y la conciliación del banco son parte de Finanzas.

## La venta en tienda y en línea

Una venta no siempre entra por Lorena en la tienda. En `erp-ejemplo` el pedido de venta tiene un **canal**: tienda, en línea, mayorista o EDI. De los 697 pedidos de la base, 525 son de tienda, 132 de la tienda en línea y 40 mayoristas. Los tres canales llegan al **mismo documento**, reservan del **mismo almacén** y dejan el **mismo asiento**: por eso el inventario que ve la tienda es el que ve el comercio electrónico, sin copias.

*Diagrama: **Tres canales, un mismo inventario.** La tienda, la tienda en línea y el pedido mayorista llegan al mismo pedido de venta (con canal, referencia externa, vendedor y política de facturación), que reserva, entrega y contabiliza contra un solo inventario. La referencia externa es única por canal: un pedido en línea que llega dos veces no se duplica.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-5))

Para que un pedido en línea no se duplique cuando el sitio web reintenta el envío, el pedido guarda una **referencia externa** (el número que le puso el sitio), y la combinación canal más referencia es única. El **punto de venta** (**POS**, *point of sale*: caja, lector de códigos, cierre de turno) y la conexión con la tienda en línea se estudian a fondo en el curso [«Puntos de venta»](https://aaramirez.github.io/puntos-de-venta/temario.html); aquí basta con ver que ambos terminan creando un pedido de venta en el ERP.

## Los estados del pedido como máquina de estados

Un pedido solo puede estar en uno de cinco estados: **borrador** (cotización), **bloqueado** por crédito, **confirmado**, **cerrado** y **cancelado**. Y solo se pasa de uno a otro por caminos permitidos: eso es una **máquina de estados** (*state machine*).

*Diagrama: **Los estados del pedido de venta.** De borrador se puede ir a confirmado, a bloqueado (si se pasa del crédito) o a cancelado; de bloqueado, a confirmado (lo libera la jefa de ventas) o a cancelado; de confirmado, a cerrado (solo, cuando todo está entregado y facturado) o a cancelado. Cerrado y cancelado son finales. Cualquier otro camino lo rechaza el sistema con un mensaje en palabras del negocio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-2))

Dos cosas importan. La primera: **cerrado** no se pide, el pedido **se cierra solo** cuando todo está entregado y facturado; lo hace el sistema al revisar, después de cada entrega y cada factura. La segunda: los caminos prohibidos **se rechazan en el modelo**, no en la pantalla, así que valen igual cuando el pedido llega por la importación o por la **API** (*Application Programming Interface*, la puerta por la que otros programas le hablan al ERP). Algunos mensajes reales:

| Intento | Mensaje del sistema |
|---|---|
| Facturar un pedido en borrador | `no se puede facturar un pedido en borrador` |
| Entregar un pedido cerrado | `no se puede entregar un pedido en cerrado` |
| Confirmar un pedido ya confirmado | `no se puede confirmar un pedido en confirmado` |
| Confirmar un pedido bloqueado por crédito | `no se puede confirmar un pedido bloqueado por crédito: lo libera el jefe de ventas` |
| Cancelar con entregas hechas | `no se puede cancelar un pedido con entregas hechas: se hace una devolución` |
| Facturar sin nada entregado | `no hay nada que facturar según la política «Por lo entregado»` |

> **Laboratorio interactivo: Transiciones prohibidas**
>
> Intenta lo que no debes (facturar un borrador, cancelar lo entregado, confirmar dos veces) y mira qué mensaje da el sistema, y si el pedido cambió. Marca el crédito pasado para ver el bloqueo, intenta confirmar otra vez el pedido bloqueado y cambia de usuario para liberarlo con «Aprobar crédito».
>
> Las transiciones y los mensajes de error son los de `erp-ejemplo` (módulo `ventas`, `nucleo/estados.py`), copiados tal cual; el número **PV/2026/0477** es el del pedido de Benjamín Escalante. Es una simplificación: el almacén entrega 7 sillas y luego 3, la factura es por lo entregado, y el nombre del pedido en el mensaje es «un pedido». No incluye devoluciones ni notas de crédito.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-lab-3

### Práctica (en la terminal): Recorre una venta con entrega parcial

El programa `cap03/recorrer_venta.py` hace en `erp-ejemplo` lo que hizo Lorena con Benjamín: crea un pedido de 10 sillas, lo confirma, entrega 7, factura, cobra, entrega el resto y cierra. Cada persona usa su propio usuario. **Escribe en la base**: crea un cliente «Cliente de la práctica» y un pedido con fecha 1-12-2026, así que trabaja en una base aparte (`venta.db`, con la variable `ERP_DB`) para no cambiar las cifras de los demás capítulos. Necesitas el proyecto de la [primera práctica](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) con el entorno activado. El programa **no reproduce** el caso de las 7 de 10 sillas de Benjamín: su pedido nuevo nace con las 10 reservadas (entrega «lista») y la entrega parcial la decide el parámetro `--primera`.

```
# Windows (PowerShell)
$env:ERP_DB = "venta.db"
python -m erp.iniciar
python -m cap03.recorrer_venta
python -m cap03.recorrer_venta --politica pedido
python -m cap03.recorrer_venta --cantidad 12 --primera 5
python -m erp.ver ventas.pedido PV/2026/0477
Remove-Item Env:ERP_DB

# macOS y Linux
export ERP_DB=venta.db
python -m erp.iniciar
python -m cap03.recorrer_venta
python -m cap03.recorrer_venta --politica pedido
python -m cap03.recorrer_venta --cantidad 12 --primera 5
python -m erp.ver ventas.pedido PV/2026/0477
unset ERP_DB
```

1. Corre el primer comando y anota, por cada paso, qué documentos hay y en qué estado.
2. Repite con política «pedido» y mira la factura que sale en el paso 4.
3. Con el último comando mira el pedido real de Benjamín.

**Qué observar:** al confirmar (paso 2) **nace una entrega** sola, `ENT/…` en estado «listo», sin que nadie la teclee. Al entregar 7 de 10 (paso 3) aparece una segunda entrega, por 3, «pendiente de» la primera, y cada entrega hecha deja su asiento. Con la política «entregado» la primera factura es de 684,25 (7 sillas) y la segunda de 293,25; con «pedido», una sola de 977,50 (el costo y la entrega se mueven igual). Al final el pedido está en «cerrado»: lo cerró el sistema. Para volver a empezar, borra `venta.db`. Los números de documento dependen de la base: en una recién creada el primer pedido de la práctica es `PV/2026/0697`.

> **En la práctica.** Odoo llama a este flujo «ventas» (cotización, orden de venta, entrega, factura) y deja elegir en cada producto si se factura lo pedido o lo entregado; ERPNext lo organiza como una cadena de documentos (*Quotation*, *Sales Order*, *Delivery Note*, *Sales Invoice*, *Payment Entry*) que se crean uno a partir de otro; **SAP** S/4HANA (de la empresa alemana de software) lo describe como el flujo de documentos de ventas, que enlaza pedido, entrega y factura. En los tres, el principio es el de este capítulo: cada documento nace del anterior. Los nombres y los detalles cambian con la versión.

Lo que te llevas: **un proceso de negocio es una cadena de documentos enlazados; cada uno nace del anterior y lleva su estado.**

### Pruébate

- **¿Qué se crea solo cuando se confirma un pedido de venta, y qué no se crea?**
  Respuesta: Se crea la entrega y se reserva el stock; no se crea la factura ni ningún asiento contable, que nacen al entregar y al facturar.
- **Si el almacén entrega 7 de 10 sillas con política «por lo entregado», ¿de cuánto es la factura?**
  Respuesta: De 7 sillas: 595,00 más IVA de 89,25, es decir US$684,25. Las otras 3 se facturan cuando se entreguen.
- **¿Por qué Lumen no pudo confirmar su pedido de 1.656,00 si su límite es 3.500,00?**
  Respuesta: Porque ya debe 2.592,00 en dos facturas vencidas; 2.592,00 más 1.656,00 son 4.248,00, que supera el límite. Lo libera la jefa de ventas o se resuelve pagando.
- **¿Por qué `cerrado` no es un botón?**
  Respuesta: Porque el pedido se cierra solo cuando todo está entregado y facturado; si fuera un botón, alguien podría cerrar un pedido con mercadería sin entregar.
- **¿Por qué se rechaza cancelar un pedido con entregas hechas?**
  Respuesta: Porque la mercadería ya salió: cancelar borraría el pedido sin deshacer el movimiento de inventario ni el asiento. Lo correcto es una devolución, que sí deja rastro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una venta ***drop shipping*** y cómo cambiaría la cadena de documentos si el proveedor envía directo al cliente?
   Pista: busca «dropshipping order flow».
2. ¿Qué es una venta ***back-to-back*** y en qué se diferencia de vender desde el stock?
   Pista: busca «back-to-back order ERP».
3. ¿Qué es el **ATP** (*available to promise*) y cómo ayuda a prometer una fecha de entrega?
   Pista: busca «available to promise ATP».
4. ¿Qué son los **Incoterms** y qué dejan fijado en una venta a otro país, como las de Muebles del Roble Sur?
   Pista: busca «Incoterms 2020 explained».
5. ¿Qué es el **DSO** (*days sales outstanding*) y qué dice del flujo de venta a cobro?
   Pista: busca «days sales outstanding».

### Para saber más

- [Documentación de Odoo: ventas](https://www.odoo.com/documentation/19.0/applications/sales.html) · referencia
- [Documentación de ERPNext: ciclo de ventas (inglés)](https://docs.erpnext.com/docs/user/manual/en/selling) · referencia
- [«Puntos de venta», curso de esta biblioteca](https://aaramirez.github.io/puntos-de-venta/temario.html) · lectura
- [Máquina de estados finitos (Wikipedia)](https://en.wikipedia.org/wiki/Finite-state_machine) · lectura
