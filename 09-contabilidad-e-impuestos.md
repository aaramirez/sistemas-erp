---
titulo: "Contabilidad e impuestos: el asiento que nace de cada operación"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contabilidad e impuestos: el asiento que nace de cada operación

*Nadie en Muebles del Roble escribe un asiento contable: cada entrega, factura, cobro y pago deja el suyo solo. Este capítulo muestra de dónde lo saca el ERP (diarios, cuentas por defecto, impuestos como reglas), cómo viaja la factura electrónica al fisco y por qué un asiento confirmado no se edita.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html.

Cuando Benjamín Escalante compró diez sillas y recibió las primeras siete, ningún contador abrió un libro para anotar nada. Pero al final del día la contabilidad de Muebles del Roble sabía que había salido inventario por 389,90, que un cliente debía 684,25 y que 89,25 de eso era **IVA** (impuesto al valor agregado, *value-added tax*, VAT). Este capítulo no enseña contabilidad (eso es del curso de [Finanzas](https://aaramirez.github.io/finanzas/temario.html)): muestra **el asiento que nace de cada operación** y de dónde lo saca el **ERP** (*enterprise resource planning*, el sistema que lleva la empresa). Los datos son los de la base del curso. Las cuentas, tasas y reglas fiscales de `erp-ejemplo` son **inventadas** para el curso.

## El asiento contable como efecto secundario de cada operación

> **Imagínalo así.** Piensa en la caja registradora de una tienda: no tienes que anotar la venta aparte, porque pasar el producto por el lector ya deja el registro del dinero y la salida del inventario. Un sistema que lleva la empresa hace lo mismo con cada documento: al confirmarlo, la contabilidad se escribe sola, con las cuentas que el documento y su producto indican.

Un **asiento contable** (*journal entry*) es un registro con líneas que cargan cuentas al **debe** (*debit*) y al **haber** (*credit*), y la regla de oro es que ambos lados suman lo mismo. En `erp-ejemplo` hay una sola puerta para crearlo, `Asiento.registrar`, y todos los documentos pasan por ella. Mira lo que dejó la venta de Benjamín:

*Diagrama: **La huella contable de una venta y de una compra.** Arriba, la venta de las sillas: el pedido no deja asiento; la entrega deja `ASI/2026/1812` (5105 costo de ventas al debe y 1410 inventario al haber, 389,90); la factura deja `ASI/2026/1813` (1205 clientes 684,25 al debe; 4135 ventas 595,00 y 2408 IVA por pagar 89,25 al haber); el cobro deja `ASI/2026/1814` (1105 bancos contra 1205). Abajo, la compra a Herrajes Andinos: la orden no deja asiento; la recepción deja `ASI/2026/0777` (1405 contra 2210, 1.815,00); la factura, `ASI/2026/0810`; el pago, `ASI/2026/1336`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-1))

> **Laboratorio interactivo: Rayos X de una operación**
>
> Recorre, documento por documento, la venta de Benjamín y la compra a Herrajes Andinos. En cada uno mira si deja asiento, qué cuentas toca, qué regla eligió cada cuenta y cómo cambia el saldo de esas cuentas.
>
> Todos los números son los de la base del curso: el pedido **PV/2026/0477** de Benjamín Escalante (10 sillas, entrega parcial de 7 y 3) y la orden de compra **OC/2026/0048** a Herrajes Andinos (recibida el 18-08-2026). Cada asiento lleva al lado la regla que eligió su cuenta. En la tabla de saldos, un número positivo es saldo deudor y uno negativo, acreedor. Los cobros del segundo pedido (FAC/2026/0496) se omiten para no repetir lo mismo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-lab-1

Dos cosas se ven en el laboratorio. Primero, **no todo documento deja asiento**: el pedido y la orden de compra son promesas, y el paso interno de la mercancía de la entrada a las existencias (*stock*) no cambia el valor del inventario. Segundo, el asiento de la **entrega** (costo contra inventario) y el de la **factura** (venta contra cliente) son independientes: el primero sale cuando la mercancía se mueve; el segundo, cuando se cobra el derecho.

*En otra empresa pasa lo mismo:* en una clínica, un procedimiento terminado deja el ingreso; en un operador de internet, el cierre del ciclo de facturación; en una constructora, el avance de obra. El patrón es siempre el mismo: el evento operativo deja la huella contable.

## Diarios, plan de cuentas, cuentas por defecto y posiciones fiscales

Todo asiento pertenece a un **diario** (*journal*), que agrupa por tipo de operación y fija una numeración: cada empresa de la base tiene seis (Ventas `VEN`, Compras `COM`, Banco `BAN`, Inventario `INV`, Nómina `NOM` y Varios `VAR`). El **plan de cuentas** (*chart of accounts*) es la lista de cuentas de la empresa; el de `erp-ejemplo` lo trae el módulo `l10n_ejemplo`, que es una **localización** (se explica abajo).

*Esta sección tiene código; si no programas, lee el siguiente párrafo y salta a contabilidad perpetua.* La pregunta clave es: ¿cómo sabe el ERP que las sillas van a la cuenta 4135 y no a la 4140? No hay una tabla de «producto → cuenta». La respuesta es una **cascada**: la cuenta sale de la **categoría del producto** (la de «Muebles terminados» tiene inventario 1410, ingreso 4135, costo 5105), y si la categoría no la define, de la configuración de la empresa. La del cliente (1205) y la del proveedor (2205) salen del tercero; las de banco, del diario; las de impuestos, del propio impuesto.

*Diagrama: **Dónde elige el ERP cada cuenta.** Una línea de factura en el centro y cinco flechas hacia las fuentes: la categoría del producto (ingreso, costo e inventario), el impuesto (cuenta del IVA), el tercero (cuenta de control del cliente o proveedor), el diario (cuenta del banco) y la posición fiscal (que puede cambiar o quitar el impuesto).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-2))

Para eso, un **producto** nunca guarda cuentas: guarda una categoría. Cambiar la cuenta de ingresos de todos los muebles es editar una categoría, no mil productos. Y una **posición fiscal** (*fiscal position*) es una regla que, según quién es el cliente (por ejemplo, exento o extranjero), **cambia o quita** impuestos al armar la factura. La base del curso no trae ninguna en uso: la práctica de este capítulo crea una.

## Contabilidad perpetua e inventario valorizado

Con **contabilidad perpetua** (*perpetual inventory*) el inventario vale en los libros lo mismo que en el almacén, a todo momento, porque cada movimiento deja su asiento. Es lo que ocurrió con las sillas. La alternativa, el inventario periódico, cuenta el almacén cada tanto y ajusta.

*Diagrama: **El inventario del almacén y el de los libros.** A la izquierda, el valor del almacén calculado desde los movimientos de stock. A la derecha, el saldo de las cuentas 1405, 1410 y 1420. Ambos dan 46.119,15 en la base del curso. Entre los dos, la regla: cada movimiento valorado deja un asiento, así que no se concilian a mano.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-3))

Que ambos lados coincidan no es casualidad: es una **prueba** que el proyecto corre. Si alguien dejara de pasar por `Asiento.registrar`, la diferencia aparecería de inmediato. El método de costeo (estándar para muebles, **PEPS** para herrajes: *first in, first out*, FIFO, lo primero que entra es lo primero que sale) lo explica el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html).

## Impuestos como reglas: IVA, retenciones y la factura que se arma sola

Un **impuesto** (*tax*) en el ERP no es un número escondido en una fórmula: es un registro con nombre, tasa, tipo (ventas o compras), cuenta contable y modo (agregado o incluido). El IVA de ventas de Muebles del Roble es 15 %; el de Sur, 19 %; y hay una retención de 2 % en compras. Al armar una línea, el método `Impuesto.calcular` hace una cuenta corta (así es en `modulos/contabilidad/modelos.py`):

```
def calcular(self, importe):
    """(base, impuesto) para un importe. Si el impuesto va incluido, el importe ya lo trae; si no, se suma."""
    if self.incluido:
        base = importe / (1 + self.tasa / 100)
        return round(base, 2), round(importe - round(base, 2), 2)
    return round(importe, 2), round(importe * self.tasa / 100, 2)
```

Los redondeos importan: 7 sillas a 85,00 dan base 595,00 e IVA 89,25 exactos, pero un precio con tres decimales, o un precio con impuesto incluido, produce céntimos que el fisco revisa. Como el impuesto es un registro, un cambio de tasa no toca el código: se edita el registro (o se crea uno nuevo desde una fecha).

*Diagrama: **El impuesto como regla.** A la izquierda, un registro de impuesto con sus campos: nombre, tasa, tipo, cuenta, incluido. En el centro, la línea de la factura (cantidad, precio, descuento). A la derecha, el cálculo: subtotal, base, impuesto y la línea del asiento que va a la cuenta del impuesto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-4))

> **Laboratorio interactivo: Calculadora de impuestos**
>
> Cambia precio, cantidad, descuento, tasa y si el impuesto va incluido. Mira la base, el IVA, el total y el asiento. Prueba los dos casos reales: la factura de las 7 sillas y la primera línea de la compra de herrajes, con su retención.
>
> Replica **Impuesto.calcular** de erp-ejemplo: si el impuesto no va incluido, la base es el subtotal y el impuesto es subtotal x tasa; si va incluido, la base es subtotal / (1 + tasa) y el impuesto es lo que sobra. Los redondeos son a centavos, como en el código. Las tasas (15 %, 19 %) y la retención (2 %) son inventadas para el curso. La retención se calcula sobre la base y solo existe en la factura de proveedor, como en la base del curso.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-lab-2

La **retención** (*withholding*) es un impuesto que el comprador descuenta al pagar y entrega al fisco por cuenta del proveedor. En la factura de Herrajes Andinos, la retención de 2 % sobre 1.815,00 son 36,30, y por eso al proveedor se le debe 2.050,95 y no 2.087,25.

## La factura electrónica: firma, envío al fisco, autorización y rechazo

Muchos países exigen **factura electrónica** (*e-invoicing*): el documento no vale hasta que el fisco lo autoriza. En `erp-ejemplo`, el módulo `conector_fe` hace el viaje contra un **fisco simulado** (`servicios.fisco`, reglas inventadas): arma la factura en **JSON** (*JavaScript Object Notation*, formato de texto para intercambiar datos) con una **clave de acceso** de 49 dígitos, la firma con **HMAC-SHA256** (*Hash-based Message Authentication Code* con la función SHA-256: un código, calculado con un secreto que solo conocen los dos extremos, que prueba que el cuerpo no cambió) en el encabezado `X-Firma`, y la envía. El fisco valida y responde con una autorización (`AUT3946859357` para `FAC/2026/0486`) o con un rechazo y su código.

*Diagrama: **El viaje de la factura electrónica.** Tres participantes: ERP, conector y fisco. El ERP confirma la factura; el conector arma el JSON y la clave de acceso, firma con HMAC-SHA256 y envía; el fisco valida firma, identificación, impuesto y totales. Tres desenlaces: aceptada (autorización guardada), rechazada (código E201, E301, E302 o E401, la factura espera una corrección) o sin respuesta (error de red, entra a la cola de reintentos).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-5))

Los estados de la factura (`fe_estado`) son `sin_enviar`, `pendiente`, `aceptada`, `rechazada` y `error_red`. En la base hay 719 aceptadas (32 tras un reintento o reenvío) y **2 rechazadas**: `FAC/2026/0637` y `FAC/2026/0691`. Cuatro códigos de rechazo, todos de las reglas inventadas del fisco simulado: E201 (identificación del comprador inválida), E301 (los totales no cuadran con las líneas), E302 (el impuesto de una línea no corresponde a su tasa) y E401 (la firma no corresponde al cuerpo).

Hay dos garantías que importan. Una factura **sin respuesta** no se pierde ni se duplica: queda en `error_red` y una **cola de reintentos** la vuelve a enviar. Y reenviar una factura ya aceptada devuelve **la misma autorización**: es **idempotente** (repetir la operación da el mismo resultado que hacerla una vez), igual que los pagos del [curso de backend](https://aaramirez.github.io/backend/16-idempotencia.html). Una **rechazada**, en cambio, no entra en la cola: alguien debe corregir el dato y reenviarla.

> **Laboratorio interactivo: El viaje de una factura rechazada**
>
> Reenvía la factura FAC/2026/0637 con su identificación mala, mira el rechazo, corrígela y vuelve a enviarla. Después apaga el fisco para ver el error de red y córrele la cola de reintentos.
>
> Es la factura **FAC/2026/0637** del 12-11-2026 (12,00 más 1,80 de IVA; comprador con la identificación `9999X00123456`), una de las dos que el fisco rechazó con **E201** y que quedaron así al corte. La identificación «corregida» (`9999000012345`) y la autorización que ves son las que da el simulador en la práctica del capítulo; las reglas del fisco son inventadas (13 dígitos que empiezan por 9999). La cola de reintentos solo recoge lo que no tuvo respuesta; una factura rechazada espera a que alguien corrija el dato y la reenvíe.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-lab-3

### Práctica (en la terminal): Reenvía una factura rechazada y apaga el fisco

Vas a correr el viaje del laboratorio contra el fisco simulado local. Abre **dos** terminales en la carpeta `erp-ejemplo`, con el entorno virtual activado. En la primera, deja corriendo el fisco simulado (se detiene con Ctrl+C). En la segunda, crea una **base aparte** (`practica09.db`, con la variable `ERP_DB`) y corre el script. La práctica **escribe en esa base**, así que tu `erp.db` y las cifras de los demás capítulos no cambian. La identificación corregida (`9999000012345`) es inventada por el script.

```
python -m servicios.fisco
```

```
# Windows (PowerShell)
$env:ERP_DB = "practica09.db"
python -m erp.iniciar
python -m cap09.enviar_a_fisco
Remove-Item Env:ERP_DB

# macOS y Linux
ERP_DB=practica09.db python -m erp.iniciar
ERP_DB=practica09.db python -m cap09.enviar_a_fisco
```

1. Lee el primer paso: el fisco rechaza `FAC/2026/0637` con E201.
2. Lee el segundo: se corrige la identificación y se reenvía; queda aceptada con una autorización.
3. Lee el tercero: se envía de nuevo y la autorización es la misma.
4. Lee el cuarto: con el fisco apagado, una factura nueva queda en `error_red`; al encenderlo y correr la cola, queda aceptada.

**Qué observar:** la diferencia entre un rechazo y un error de red. El rechazo es una respuesta: dice qué dato está mal y no se repara solo. El error de red es ausencia de respuesta, y la cola lo reintenta sin ayuda. Observa también que reenviar una aceptada no genera una segunda autorización.

## Localizaciones: lo que cambia en cada país y cómo se aísla en un módulo

Cada país tiene su plan de cuentas, sus impuestos, su factura electrónica y sus informes. Un ERP no los mezcla con el núcleo: los empaqueta en **localizaciones** (*localizations*), módulos que se instalan según el país. En `erp-ejemplo` hay dos: `l10n_ejemplo`, para Muebles del Roble S.A. (IVA 15 %, retención 2 %, dólares), y `l10n_co_simple`, para Muebles del Roble Sur, que está en Colombia (IVA 19 %, pesos colombianos). Una venta de 10 sillas a US$85 por 850,00 da IVA de 127,50 en Roble y de 161,50 en Sur, donde el asiento se guarda en pesos al tipo de cambio del día (`FAC-SUR/2026/0001` con tasa 4050).

*Diagrama: **El núcleo y sus localizaciones.** Al centro, el núcleo contable (asientos, diarios, impuestos como registros). A los lados, dos localizaciones: `l10n_ejemplo` con su plan de cuentas, IVA de 15 % y retención de 2 %; `l10n_co_simple` con su plan, IVA de 19 % y moneda en pesos. Una tercera, discontinua, es «otro país»: se agrega sin tocar el núcleo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-6))

### Práctica (en la terminal): La misma venta en dos países y con un cliente exento

Confirmarás tres facturas de 10 sillas a US$85: en Roble, en Sur y para un cliente con una posición fiscal que exime el IVA (que el script crea porque la base no trae ninguna). **Escribe en la base**, así que usa una aparte (`practica09b.db`, con la variable `ERP_DB`) y tu `erp.db` queda intacta.

```
# Windows (PowerShell)
$env:ERP_DB = "practica09b.db"
python -m erp.iniciar
python -m cap09.localizacion
Remove-Item Env:ERP_DB

# macOS y Linux
ERP_DB=practica09b.db python -m erp.iniciar
ERP_DB=practica09b.db python -m cap09.localizacion
```

1. Compara el IVA de las dos primeras (127,50 contra 161,50).
2. Mira el asiento de Sur: está en pesos, al tipo de cambio del día (4180).
3. Mira el de la tercera: no tiene línea de IVA.

**Qué observar:** el código de la venta es el mismo en los tres casos; lo que cambia es el contexto: la empresa elige la localización, y el tercero, la posición fiscal. Observa que el asiento de la tercera tiene una línea menos, y que sigue cuadrando.

## El asiento confirmado no se edita: reversión, auditoría y cierre de período

Un asiento confirmado es **inmutable**: no se borra ni se modifica. Si hubo un error, se hace un **asiento de reversión** (`revertir`), que repite las líneas con debe y haber invertidos, y luego el correcto. Así el rastro queda completo, y es lo que los auditores esperan. Los estados bloqueados están declarados en el modelo (`_estados_bloqueados`), y el **ORM** (*object-relational mapping*, la capa que traduce los modelos de Python a filas de la base) rechaza cualquier escritura sobre ellos.

Además, cada creación o cambio queda en la tabla `base_auditoria`: en la base del curso hay 6.889 filas de «crear» y 11.388 de «escribir», con quién, cuándo y qué cambió. Es el mismo principio del registro de cambios que respalda las transacciones de una base de datos (el [capítulo 11 del curso de bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) lo explica). El **cierre de período** (*period close*) lleva la idea más lejos: pasada una fecha, nadie puede registrar asientos en ese mes. `erp-ejemplo` no lo implementa; los ERP del mercado sí, y es uno de los candidatos del [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html).

> **Un caso real.** Un fabricante de la región descubrió en una auditoría que una factura de cliente se había corregido «a mano» editando importes en la base, sin dejar rastro. Dos meses de balances quedaron en duda. Cambió dos cosas: prohibió editar asientos confirmados (todo cambio, por reversión) y empezó a registrar quién cambia qué. El costo fue ligeramente mayor trabajo por corrección; el beneficio, que cualquier número puede reconstruirse.

> **En la práctica.** Los grandes ERP traen localizaciones por país: Odoo tiene [localizaciones fiscales](https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations.html), con plan de cuentas, [impuestos](https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes.html) y [posiciones fiscales](https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes/fiscal_positions.html); ERPNext, sobre Frappe, maneja [impuestos](https://docs.frappe.io/erpnext/user/manual/en/taxes) y [contabilidad](https://docs.frappe.io/erpnext/user/manual/en/accounting); **SAP** (*Systems, Applications and Products*), Oracle y Dynamics hacen lo propio con sus socios. **En otra empresa:** un operador de internet tiene miles de facturas al mes y una factura electrónica integrada a su sistema de facturación; una consultora casi no tiene inventario y usa la contabilidad perpetua solo para gastos.

Lo que te llevas: **en un ERP nadie escribe asientos: se configuran reglas, y cada documento deja su huella contable al confirmarse.**

### Pruébate

- **¿Por qué el pedido de venta no deja asiento y la entrega sí?**
  Respuesta: El pedido es una promesa; la entrega mueve inventario valorado, y como el inventario es perpetuo, ese movimiento deja su asiento de costo contra inventario.
- **¿De dónde saca el ERP que las sillas van a la cuenta 4135?**
  Respuesta: De la categoría del producto («Muebles terminados»), que define ingreso, costo e inventario; el producto solo guarda la categoría.
- **En la compra de herrajes se le debe 2.050,95 al proveedor y no 2.087,25. ¿Por qué?**
  Respuesta: Porque se retiene 2 % de la base (36,30) que se le debe al fisco: 1.815,00 + 272,25 de IVA − 36,30.
- **¿Qué diferencia hay entre una factura rechazada y una en error de red?**
  Respuesta: La rechazada recibió respuesta (un código que dice qué dato corregir) y no entra a la cola de reintentos; la de error de red no tuvo respuesta y la cola la reenvía.
- **¿Qué pasa si se reenvía al fisco una factura ya aceptada?**
  Respuesta: Devuelve la misma autorización: el envío es idempotente y no autoriza dos veces el documento.
- **¿Cómo se corrige un asiento ya confirmado?**
  Respuesta: No se edita: se revierte con otro asiento de líneas invertidas y se registra el correcto, y la auditoría guarda quién lo hizo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la partida doble y por qué el debe y el haber siempre suman lo mismo?
   Pista: busca «partida doble Luca Pacioli».
2. ¿Qué es la facturación electrónica en tu país y qué entidad autoriza los documentos?
   Pista: busca el nombre del organismo tributario de tu país más «factura electrónica».
3. Si el ERP y el fisco comparten una clave secreta, ¿cómo se entera el fisco de que alguien cambió el mensaje por el camino, y por qué esa clave nunca viaja con él?
   Pista: busca «message authentication code shared secret».
4. ¿Por qué la numeración de las facturas de venta no puede tener saltos, y qué se hace con una que se emitió mal?
   Pista: busca «numeración consecutiva de facturas anulación nota de crédito».

### Para saber más

- [Localizaciones fiscales, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations.html) · referencia
- [Contabilidad, manual de ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/accounting) · referencia
- [«Finanzas»: la partida doble y el plan de cuentas](https://aaramirez.github.io/finanzas/temario.html) · curso
- [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso
