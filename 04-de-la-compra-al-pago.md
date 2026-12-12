---
titulo: "De la compra al pago: solicitud, orden, recepción y factura del proveedor"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la compra al pago: solicitud, orden, recepción y factura del proveedor

*Antes del ERP, una compra de Muebles del Roble existía tres veces: en lo que pedía Yolanda, en lo que anotaba Casimiro al recibir y en lo que Amalia registraba cuando llegaba la factura. Este capítulo sigue ese camino documento por documento: la solicitud que se aprueba, la orden que compromete, la mercancía que se recibe, la factura que tiene que coincidir y el pago que queda listo, con el reabastecimiento que pide solo lo que baja del mínimo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html.

Muebles del Roble fabrica con madera, tableros, herrajes y barniz que compra a quince proveedores, y cada mueble que sale por la puerta se llevó algo que alguien tuvo que pedir antes. En el capítulo anterior ([De la venta al cobro](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html)) el pedido de un cliente se volvió entrega, factura y cobro dentro del **ERP** (*Enterprise Resource Planning*, el sistema único de la empresa). Este capítulo es la cara contraria: **de la compra al pago** (*procure-to-pay*, P2P), la cadena que empieza cuando falta algo y termina cuando el proveedor cobra. Yolanda Peralta, la compradora, ya no depende de que el taller le avise que se acabó el tablero: el sistema lo sabe porque las existencias son suma de movimientos (lo mira el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html)) y la contabilidad se entera sin que nadie le pase una hoja.

Seguimos un caso real del proyecto `erp-ejemplo`: el **Tablero roble 18 mm** (`MAD-002`), la materia prima que más se gasta en el taller. Su compra del 3 de julio de 2026 pasa por todos los documentos: solicitud `SOL/2026/0009`, orden `OC/2026/0009`, recepción `REC/2026/0009`, factura `FP/2026/0005` y pago `PAG/2026/0180`. El prefijo de cada número dice qué documento es (`SOL` solicitud, `OC` orden de compra, `REC` recepción, `FP` factura del proveedor, `PAG` pago), seguido del año y un consecutivo.

> **Imagínalo así.** Piensa en el pedido del mercado de un restaurante. Un cocinero apunta en la pizarra que faltan tomates (la **solicitud**). El dueño mira la cuenta y dice «sí» o «no» (la **aprobación**). Alguien llama al mercadero y le encarga cinco cajas: desde ese momento hay un compromiso (la **orden**). Llega el camión y se cuentan las cajas contra la nota (la **recepción**). Más tarde llega la cuenta y se compara con lo encargado y con lo contado (la **factura** y sus tres papeles). Solo entonces se paga. Cada paso lo hace una persona distinta a propósito: si el mismo que pide aprueba, recibe y paga, nadie puede notar un error ni un fraude.

*En otra empresa pasa lo mismo:* una distribuidora repone mercancía por bodega con el mismo mínimo y máximo; un operador de internet pide equipos de cliente (la **ONT**, *Optical Network Terminal*, el aparato que convierte la fibra en red de casa) y cable cuando su almacén baja de un nivel; una clínica compra insumos con lote y vencimiento y los revisa al recibirlos; una constructora recibe materiales en la obra contra una orden. Los documentos tienen otros nombres, la cadena es la misma.

*Diagrama: **La cadena de la compra al pago.** Cinco documentos de izquierda a derecha, cada uno nace del anterior: la solicitud `SOL/2026/0009` (aprobada por Teodoro), la orden de compra `OC/2026/0009`, la recepción `REC/2026/0009` con su paso al stock, la factura del proveedor `FP/2026/0005` y el pago `PAG/2026/0180`. Debajo de cada uno están sus estados y el asiento que deja: la solicitud y la orden no dejan ninguno (son promesas), la recepción deja el inventario contra «Recepciones por facturar», la factura cierra esa cuenta puente y abre la deuda con el proveedor, y el pago la cancela contra el banco.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-1))

## La solicitud interna, la aprobación y la cotización a varios proveedores

Quien necesita algo no lo compra: lo **solicita**. La **solicitud de compra** (*purchase requisition*; en ERPNext se llama *Material Request*) es un documento interno con una línea por producto, su cantidad y un precio estimado. Separar pedir de comprar tiene una razón práctica: la solicitud puede salir del taller, de un conteo o de un cálculo automático, y antes de gastar dinero alguien con autoridad la mira.

La solicitud es una **máquina de estados** como el pedido de venta del capítulo anterior: nace en `borrador`, pasa a `pendiente` (de aprobación) cuando se envía, y de ahí a `aprobada` o `rechazada`; una aprobada puede `convertirse` en orden, y desde `borrador`, `pendiente` o `aprobada` se puede `cancelar`. Los estados finales (`rechazada`, `convertida`, `cancelada`) no se mueven. El ERP impide los saltos: no se aprueba un borrador ni se convierte una rechazada.

*Diagrama: **Los estados de una solicitud de compra.** De izquierda a derecha, `borrador`, `pendiente`, `aprobada` y `convertida`, unidos por las acciones «enviar», «aprobar» y «convertir en orden». Desde `pendiente` sale una rama a `rechazada`, y de los tres primeros estados salen flechas punteadas a `cancelada`. Debajo, la regla que decide quién aprueba: la primera que coincide con la categoría y el monto, por orden de secuencia (herramientas siempre el gerente; hasta 1.500, la jefa de administración; más de 1.500, el gerente).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-2))

En `erp-ejemplo` hay 175 solicitudes entre el 3 de julio y el 30 de noviembre. Casi todas (171) tienen `origen` «reabastecimiento»: las creó el planificador, no una persona. Tres son manuales (las herramientas de las que habla la sección de aprobaciones) y una la creó el **MRP** (*Material Requirements Planning*, planificación de las necesidades de materiales), el planificador de manufactura del [capítulo 6](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html).

Cuando hay más de un proveedor que vende lo mismo, se les pide precio a todos: la **solicitud de cotización** (*request for quotation*, RFQ). Cada proveedor contesta con su **cotización** y el sistema las pone lado a lado. El Tablero roble 18 mm lo venden dos proveedores, con estas tarifas del proyecto:

| Proveedor | Precio | Plazo de entrega |
|---|---|---|
| Maderas del Sur | US$42,00 | 5 días |
| Maderas Cumbre | US$43,68 | 4 días |

El método `elegir_mejor` del proyecto marca como ganadora la cotización de **menor total** y descarta las demás; el módulo, en cambio, convierte la solicitud con la tarifa más barata de cada producto. Ninguno de los dos mira el plazo: un día menos de espera a US$1,68 más por tablero puede valer la pena en una semana de urgencia y no valerla en una tranquila, y esa es una decisión de Yolanda, no del sistema. Por eso el ERP **compara** y la persona **decide**. En los dos casos nace una orden por proveedor: si una solicitud mezcla productos de dos proveedores, salen dos órdenes.

Ni la solicitud ni la cotización dejan asiento contable: no se debe nada todavía.

## La orden de compra y el compromiso con el proveedor

La **orden de compra** (*purchase order*, PO) es el documento que obliga a la empresa con un proveedor: «te compro estas cantidades a estos precios para esta fecha». Es el centro de la cadena. La solicitud `SOL/2026/0009` pidió 152 tableros (el planificador calculó cuántos faltaban, como se ve más abajo) y, ya aprobada por Teodoro, se convirtió en la orden `OC/2026/0009`:

| Campo | Valor |
|---|---|
| Proveedor | Maderas del Sur |
| Fecha y fecha prevista | 3-07-2026 y 8-07-2026 (los 5 días de la tarifa) |
| Línea | 152 Tablero roble 18 mm × US$42,00 |
| Base | US$6.384,00 |
| **IVA** (impuesto al valor agregado) 15 % | US$957,60 |
| Total | US$7.341,60 |

La orden nace en `borrador`, con un número provisional, y **recibe su número definitivo al confirmarse**. Al confirmar ocurren tres cosas a la vez, como en la venta: el documento queda **bloqueado** (confirmada, ya no se edita: si algo cambia, se cancela o se hace otra), se le asigna el número `OC/2026/0009` y el ERP **crea solo la recepción**, `REC/2026/0009`, abierta y esperando. Quien trabaja en el almacén no teclea nada: ve que viene un camión.

Aquí aparece uno de los controles de **separación de funciones** (*segregation of duties*): el ERP no deja que confirme la orden quien aprobó la solicitud. En la práctica, Teodoro aprobó y Yolanda confirmó. Más adelante se ven los tres controles juntos.

El plazo de entrega tiene un efecto que se verá en el capítulo 6: la fecha prevista de cada orden abierta es una **recepción programada** que el MRP descuenta de lo que falta. Una fecha prevista mal puesta no es un detalle de la orden: es un error en el plan de producción.

## Recibir: cantidades, calidad y recepciones parciales

El camión llegó el 8 de julio. En el almacén, Casimiro Zúñiga abre `REC/2026/0009`, cuenta las cajas y **valida** la recepción por la cantidad que de verdad llegó. Al validar se mueve el inventario (la mercancía pasa de la ubicación virtual «Proveedores» a `WH/Entrada`, y el ERP programa el siguiente paso hacia `WH/Stock`: son las rutas de uno, dos o tres pasos del [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html)) y nace el asiento de la entrada, valorada al **precio de la orden**:

| Cuenta | Debe | Haber |
|---|---|---|
| 1405 Inventario de materias primas | 6.384,00 |  |
| 2210 Recepciones por facturar |  | 6.384,00 |

La cuenta `2210 Recepciones por facturar` es una **cuenta puente**: el inventario ya está en el almacén pero la factura del proveedor todavía no llegó, así que la empresa debe algo que aún no tiene comprobante. El saldo de esa cuenta es la lista de lo que se recibió y no se ha facturado, y se cierra cuando llega la factura (las partidas del debe y el haber se explican en [Finanzas](https://aaramirez.github.io/finanzas/temario.html)).

Rara vez llega todo de una vez. Un caso real del proyecto es el de los **12 tornillos** de la orden `OC/2026/0080` (los que el MRP sugirió comprar para las mesas del hotel, que se ven en el capítulo 6): llegaron 7 el 22 de septiembre y 5 el 28. Cuando se valida una recepción por menos de lo pedido, el ERP hace dos cosas: mueve **solo lo que llegó** y crea una **recepción pendiente** por lo que falta. La orden sigue `confirmada` hasta que se reciba y se facture todo.

La **calidad** se decide en la recepción, y el ERP ofrece dos herramientas. Una es la ruta de tres pasos (`Entrada`, `Control`, `Stock`): lo que llega espera en una ubicación de control hasta que alguien lo revise y lo pase al stock. La otra es un movimiento a la ubicación virtual de **Pérdidas** para lo que se rechaza. Cuando el defecto se descubre meses después, como el lote de bisagras de Herrajes Andinos, ya no sirve el control de la recepción: sirve la **trazabilidad por lote**, del [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html).

## La factura del proveedor y la conciliación de tres vías

Tres días después, el 11 de julio, llegó la factura de Maderas del Sur (la que el proveedor numeró `MAD-4002`) y Amalia Cifuentes la registró como `FP/2026/0005`, ligada a la orden. Al confirmarla nace su asiento, que **cierra la cuenta puente** y abre la deuda con el proveedor:

| Cuenta | Debe | Haber |
|---|---|---|
| 2210 Recepciones por facturar | 6.384,00 |  |
| 1355 IVA crédito fiscal | 957,60 |  |
| 2365 Retención por pagar |  | 127,68 |
| 2205 Proveedores |  | 7.213,92 |

El IVA de las compras (15 % en el país del ejemplo, un dato inventado para el curso) no es un costo: es un **crédito** que la empresa descuenta del IVA que cobra en sus ventas. La **retención** del 2 % (también inventada) es lo que la empresa le descuenta al proveedor y entrega al fisco por su cuenta: por eso a Maderas del Sur se le debe US$7.213,92 (7.341,60 menos 127,68) y no US$7.341,60. La factura electrónica y las cuentas por pagar se estudian a fondo en [Finanzas](https://aaramirez.github.io/finanzas/temario.html).

Lo importante para este capítulo es el control. Antes de aceptar la factura, el ERP compara **tres papeles** (la **conciliación de tres vías**, *three-way match*): lo **pedido** en la orden, lo **recibido** en el almacén y lo **facturado** por el proveedor. Si los tres dicen lo mismo, la factura pasa. Si no, algo está mal: el proveedor cobra de más, el almacén recibió menos o alguien escribió mal un precio.

*Diagrama: **La conciliación de tres vías.** Arriba, tres papeles lado a lado con el ejemplo de la práctica de abajo: la orden (100 chapas a US$9,00), la recepción (60 recibidas) y la factura del proveedor (la que llega). Debajo, las dos preguntas que hace el ERP en orden: ¿la cantidad facturada es mayor que lo recibido sin facturar, con una tolerancia del 2 %? Si sí, se rechaza. ¿El precio de la factura difiere del de la orden más de esa tolerancia? Si sí, se rechaza. Si no a las dos, se registra la factura, nace su asiento y se actualiza lo facturado de cada línea de la orden.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-3))

Un ejemplo con los números del proyecto. La orden compra 100 chapas de roble a US$9,00; llegan 60; el proveedor factura 100. La factura se rechaza porque ya se cobran 40 chapas que nadie ha visto. Después factura las 60 a US$9,90 y se rechaza otra vez, porque el precio cambió. Solo se acepta la factura de 60 a US$9,00. La **tolerancia** del 2 % evita rechazar por centavos de redondeo; no es una licencia para cobrar de más.

### Práctica (en la terminal): La conciliación de tres vías, paso a paso

Vas a comprar 100 chapas de roble con una recepción parcial, intentar facturar de más y a otro precio, y ver cómo el ERP lo impide. Necesitas el proyecto `erp-ejemplo` con su entorno virtual activado y la base creada con `python -m erp.iniciar` (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` explican la instalación). El programa usa el código del proyecto directamente y **no guarda nada**: tu `erp.db` queda igual.

```
python -m cap04.tres_vias
```

1. Lee el paso 1: la orden pide 100 y llegaron 60. La tabla de tres vías marca la línea como `falta facturar`.
2. Los pasos 2 y 3 son los rechazos: facturar 100 (de más) y facturar 60 a otro precio. Copia las dos frases de error.
3. En el paso 4, el asiento de la factura de lo recibido debe mostrar `2210 Recepciones por facturar` en el debe, y la retención del 2 % restada de lo que se le debe al proveedor.
4. El paso 5 recibe el resto y factura lo que falta: la orden pasa sola a `cerrada`.

**Qué observar:** la salida de ejemplo del paso 4 es base 540,00, IVA 81,00, retención 10,80 y total 621,00, con 610,20 en `2205 Proveedores`. Nadie escribió el asiento: lo dejó la factura. Y el control no está en una pantalla de aprobación sino dentro del método que registra la factura: es una regla del sistema, no un favor de la persona que mira.

## Reglas de reabastecimiento: mínimo y máximo, y compras que se crean solas

La mejor solicitud es la que nadie tiene que escribir. Una **regla de reabastecimiento** (*reordering rule*, en Odoo; en ERPNext el nivel de reorden de un artículo) dice dos números por producto: un **mínimo** y un **máximo**. Cuando lo que habrá baja del mínimo, el sistema pide lo necesario para llegar al máximo.

Lo que *habrá* no es lo que hay en el estante. El ERP lo calcula así:

`proyectado = existencias + lo que viene − lo que ya está comprometido`

Si no sumara lo que viene, pediría de nuevo cada día mientras llega el camión; si no restara lo comprometido, no vería la presión de los pedidos pendientes. La regla del Tablero roble 18 mm es mínimo 60 y máximo 200. El 3 de julio de 2026 el almacén tenía 120 de saldo inicial, el taller gastó 40 el día 2 y 32 el día 3: quedaron 48, menos que 60. El planificador pidió **200 − 48 = 152** tableros: la solicitud `SOL/2026/0009`. Nadie la escribió.

La solicitud siguiente, `SOL/2026/0015`, del 6 de julio, parece un error: ¿por qué pedir otros 152 si ya viene un camión con 152? La respuesta está en lo comprometido: el taller había abierto el 4 de julio dos órdenes de producción que necesitaban 152 tableros y no podían consumirlos hasta que llegara el camión; mientras esperaban, esos 152 estaban comprometidos. Proyectado: 48 + 152 − 152 = 48, otra vez bajo el mínimo. Es una consecuencia correcta de la regla, y una buena razón para que quien mira los mínimos entienda el cálculo antes de culpar al sistema.

El planificador sigue siempre el mismo camino, que la figura resume con el caso del 3 de julio:

*Diagrama: **Cómo decide el planificador.** Cinco pasos numerados con el Tablero roble 18 mm del 3 de julio. Uno: calcula lo proyectado (existencias más lo que viene menos lo comprometido: 48). Dos: pregunta si está bajo el mínimo de 60; sí lo está, y si no lo estuviera no pediría nada y esperaría la próxima corrida. Tres: pide hasta el máximo, 200 menos 48, es decir 152 tableros. Cuatro: crea la solicitud `SOL/2026/0009`. Cinco: la aprobación por monto (6.384 pasa de 1.500, así que le toca a Teodoro) y, aprobada, la orden de compra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-4))

El planificador del proyecto corre los lunes, miércoles y viernes. Entre julio y noviembre creó 171 solicitudes de 28 reglas. Para el tablero fueron nueve, de 6.048 a 9.744 dólares, y **todas las aprobó Teodoro**: cuando se pide material por miles de dólares, cae del lado del gerente. Cómo elegir el mínimo y el máximo (el inventario de seguridad, el lote económico) es de la Investigación de operaciones: [«Modelos de inventario»](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html).

> **Laboratorio interactivo: Reabastecimiento automático**
>
> Vive el mes de julio de 2026 del Tablero roble 18 mm. Mueve el mínimo, el máximo y el plazo de entrega, y mira cuántas solicitudes crea el planificador, de qué cantidad y cuándo, y cómo sube y baja la existencia. Con los valores de la regla real (60, 200 y 5 días) aparecen las tres compras de julio: 152, 152 y 192 tableros.
>
> Es el Tablero roble 18 mm (`MAD-002`) en julio de 2026, con el consumo real del taller: salen 40 el 2, 32 el 3, 120 y 32 el 4 (son las dos órdenes de producción que el taller abre ese día; quedan esperando material y se consumen el 9), 32 el 23 y 40 y 120 el 25. Se parte de las 120 unidades del 30-06 y la compra es a US$42,00 el tablero. El planificador corre los lunes, miércoles y viernes, calcula *proyectado = existencia + por recibir − comprometido* y, si queda por debajo del mínimo, pide *máximo − proyectado*. Con la regla real reproduce las tres solicitudes de julio: SOL/2026/0009 (152, recibida el 8), SOL/2026/0015 (152, el 11) y SOL/2026/0036 (192; en los datos llegó el 3 de agosto, dos días tarde, y aquí el 1). La simulación es una versión simplificada: ordena las órdenes de producción por llegada y no consume una orden mientras no alcance para toda.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-lab-2

### Práctica (en la terminal): Una regla de reabastecimiento y el planificador

Vas a crear una regla de mínimo y máximo para un producto que no la tiene, correr el planificador y seguir la solicitud que nace hasta la orden de compra. El programa usa el código del proyecto, trabaja con la fecha de corte (30-11-2026) y **no guarda nada**: tu `erp.db` queda igual. Necesitas el entorno virtual activado.

```
python -m cap04.reabastecer MAD-009 --minimo 40 --maximo 100
python -m cap04.reabastecer MAD-012 --minimo 30 --maximo 70
```

1. En la primera corrida, mira las existencias del tablero de nogal (`MAD-009`), la solicitud que nace y quién tiene que aprobarla.
2. Fíjate en la línea donde Yolanda intenta aprobar su propia solicitud: el ERP la rechaza.
3. Compara con la segunda corrida (tablero de melamina, `MAD-012`): la cantidad es parecida, pero la solicitud la aprueba otra persona.

**Qué observar:** en la primera corrida el proyectado es 12 (el mínimo 40 no se cumple), así que se piden 88 tableros por US$5.104,00 y le toca a **Teodoro**, porque pasa de 1.500. En la segunda se piden 50 por US$1.300,00 y le toca a **Amalia**. La regla del mínimo y máximo no decide quién aprueba: eso lo decide el monto, como se ve en la sección siguiente. El planificador revisa todas las reglas activas, no solo la que creaste: si otra regla estuviera bajo su mínimo, también habría creado su solicitud.

## Flujos de aprobación por monto y separación de funciones

Una **regla de aprobación** responde una pregunta: ¿quién autoriza esta compra? En `erp-ejemplo` son tres, y el ERP aplica la **primera que coincide**, por orden de secuencia:

| Secuencia | Regla | Aprueba |
|---|---|---|
| 5 | Categoría «Herramientas y equipos»: siempre | Teodoro (gerente) |
| 10 | Monto hasta US$1.500 | Amalia (jefa de administración) |
| 20 | Monto de más de US$1.500 | Teodoro (gerente) |

Si ninguna regla cubre una solicitud, el ERP no la envía y dice cuál falta: es mejor un error claro que una compra sin dueño. De las 175 solicitudes, Amalia aprobó 155 y Teodoro 18; las dos restantes fueron una rechazada y una **trabada**.

Los tres casos manuales del proyecto muestran cómo se mueve una solicitud por la máquina de estados:

- `SOL/2026/0025`, dos lijadoras por US$360,00: aunque el monto es chico, es herramienta, y la aprueba Teodoro (se convierte en orden).
- `SOL/2026/0073`, un compresor de aire por US$640,00: Teodoro la **rechaza** con el motivo «Ya hay un compresor en el taller». El motivo queda escrito: es el valor de la regla.
- `SOL/2026/0169`, una sierra circular de banco por US$2.400,00, del 24 de noviembre: lleva días **pendiente** con Teodoro. Nadie la rechazó ni la aprobó. Esa es la solicitud trabada.

Una solicitud trabada no es un error del sistema: es un proceso que depende de una persona ocupada o de vacaciones. Los ERP resuelven esto con **delegación** (el aprobador designa a otro mientras falta), **escalamiento** (si pasan tres días, sube al jefe del aprobador) y **avisos por antigüedad** (un tablero de lo pendiente, con quién lo tiene). `erp-ejemplo` muestra el problema y no lo resuelve: la solicitud sigue pendiente, sin avisos, hasta que alguien la mire.

> **Laboratorio interactivo: Flujo de aprobación**
>
> Cinco solicitudes reales de Muebles del Roble esperan a su aprobador. Mueve el tope del monto, activa o desactiva la regla de herramientas y marca quién está ausente. Mira quién aprueba cada una, cuál se queda trabada y qué pasa si el tope baja tanto que todo cae del lado del gerente.
>
> Las cinco solicitudes son reales de `erp-ejemplo` (SOL/2026/0009, 0010, 0025, 0073 y 0169) con sus montos y productos. La solicitud 0073, el compresor de US$640,00, terminó **rechazada** en los datos y la 0169, la sierra de US$2.400,00, sigue **pendiente** desde el 24-11: el laboratorio solo calcula a quién le tocaría aprobar con las reglas que elijas, no reproduce lo que pasó. Las reglas de los datos son tres, evaluadas por secuencia: la 5 (herramientas, Teodoro), la 10 (hasta 1.500, Amalia) y la 20 (más de 1.500, Teodoro). El caso de la ausencia es inventado: el proyecto no modela vacaciones ni delegación.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-lab-1

Las reglas de aprobación tienen un efecto que sorprende: **un tope invita a fraccionar**. Si todo lo que pasa de US$1.500 pide al gerente, es tentador partir una compra de US$3.000 en dos de US$1.500. Los controles reales suman por proveedor y por día, o aprueban por el total de la orden y no por la línea. El ejemplo no lo implementa y por eso conviene nombrarlo.

La **separación de funciones** es la otra mitad del control. En el proyecto hay tres controles, y todos son código, no costumbre (están en `modulos/compras/modelos.py`, resumidos):

```
# aprobar la solicitud
if s.solicitante_id.id == self.env.usuario_id and not self.env.es_super:
    raise AccesoDenegado("separación de funciones: quien pide una compra no la aprueba")

# convertir la solicitud en orden (convertir_en_ordenes)
if s.aprobada_por_id.id == self.env.usuario_id and not self.env.es_super:
    raise AccesoDenegado("separación de funciones: quien aprueba una solicitud no emite la orden de compra")

# confirmar la orden (confirmar)
if o.solicitud_id and o.solicitud_id.aprobada_por_id.id == self.env.usuario_id and not self.env.es_super:
    raise AccesoDenegado("separación de funciones: quien aprobó la solicitud no confirma la orden de compra")
```

*Esta sección tiene código; si no programas, lee las reglas en español: quien pide no aprueba, y quien aprueba no emite ni confirma la orden de compra.* Solo el superusuario `admin` se salta estos controles, y por eso su uso es una decisión del administrador (Hernán Villalobos), no de la compradora. Un ERP real suma más: quien recibe la mercancía no registra la factura, y quien registra la factura no autoriza el pago. Los permisos por grupo y por registro se explican en el [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html).

## Dejar el pago listo: la tesorería y el lote de pagos están en Finanzas

La cadena termina cuando el proveedor cobra. La factura `FP/2026/0005` vencía el 10 de agosto (30 días después del 11 de julio, la condición de pago del proveedor). Ese día se hizo el **pago** `PAG/2026/0180` por US$7.213,92, que se aplica a la factura (que pasa a `pagada`) y deja su asiento: el banco baja y la deuda con el proveedor se cancela.

| Cuenta | Debe | Haber |
|---|---|---|
| 2205 Proveedores | 7.213,92 |  |
| 1105 Caja y bancos |  | 7.213,92 |

Aquí termina el trabajo del módulo de compras: dejar la factura **conciliada, con su fecha de vencimiento y su saldo**, lista para pagarse. Qué facturas pagar primero, con qué flujo de caja, el archivo que se manda al banco y cómo se concilia el extracto con los pagos es de **Finanzas**: [«Facturación electrónica, cuentas por cobrar y cuentas por pagar»](https://aaramirez.github.io/finanzas/temario.html) (en preparación).

Al corte de noviembre, Muebles del Roble debe a sus proveedores US$37.448,90 (cuenta `2205`) y tiene US$3.129,52 de retenciones pendientes de entregar al fisco (cuenta `2365`). Dos cifras que nadie calculó en una hoja: salen de sumar los asientos que dejó cada factura de proveedor.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región pedía los equipos terminales a sus proveedores con correos que alguien escribía cuando el almacén «se veía vacío». A veces se pedía tarde y las instalaciones esperaban; a veces se pedía de más y el dinero dormía en cajas. Al fijar un mínimo y un máximo por equipo, con aprobación por monto y la conciliación de tres vías al recibir la factura, la compra dejó de depender de la memoria de una persona, y una factura de más se detectaba antes de pagarla, no en el cierre del mes.

> **En la práctica.** Los ERP del mercado siguen la misma cadena con otros nombres. **Odoo** (Community y Enterprise) tiene el módulo Compras: presupuesto o solicitud de cotización (*RFQ*), orden de compra, recepción en Inventario y factura del proveedor, con una política de control de facturas que elige si se factura por lo **pedido** o por lo **recibido**; las reglas de reabastecimiento de Odoo son las de mínimo y máximo (ver [la documentación](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.html)). **ERPNext** pasa de la solicitud de material (*Material Request*) a la solicitud de cotización, la cotización del proveedor, la orden de compra, la recepción y la factura de compra. **SAP S/4HANA** y **Microsoft Dynamics 365** agregan flujos de liberación por estrategia y verificación de facturas con *three-way match*. **En otra empresa:** una distribuidora usa los mismos documentos con miles de reglas de reposición, una por producto y bodega.

Lo que te llevas: **comprar bien es controlar tres papeles que deben decir lo mismo: lo pedido, lo recibido y lo facturado.**

### Pruébate

- **¿Por qué la solicitud y la orden de compra no dejan asiento, y la recepción sí?**
  Respuesta: Porque una solicitud y una orden son promesas: no cambian lo que la empresa tiene ni lo que debe. La recepción mueve mercancía de verdad, y por eso deja su asiento: inventario contra «Recepciones por facturar».
- **¿Para qué sirve la cuenta puente `2210 Recepciones por facturar`?**
  Respuesta: Para registrar lo que ya llegó al almacén y todavía no tiene factura: la deuda existe pero no hay comprobante. Se cierra cuando llega la factura del proveedor.
- **El tablero de Muebles del Roble tiene mínimo 60 y máximo 200, y el proyectado es 48. ¿Cuánto pide el planificador y por qué?**
  Respuesta: Pide 152 (200 menos 48): la cantidad necesaria para llevar lo proyectado hasta el máximo.
- **¿Por qué `SOL/2026/0015` pidió otros 152 tableros cuando el camión de la primera ya venía en camino?**
  Respuesta: Porque el taller tenía órdenes de producción abiertas que comprometían esos mismos 152 tableros: el proyectado (existencias más lo que viene menos lo comprometido) seguía en 48.
- **Una compra de US$1.200 en herramientas, ¿quién la aprueba, Amalia o Teodoro?**
  Respuesta: Teodoro: la regla de herramientas tiene secuencia 5 y se aplica primero que la de «hasta US$1.500».
- **¿Qué impide que Yolanda apruebe la solicitud que ella misma creó?**
  Respuesta: La separación de funciones: el método de aprobar rechaza al solicitante. Es una regla del sistema, no una costumbre.
- **El proveedor factura 100 unidades y solo llegaron 60. ¿Qué hace el ERP?**
  Respuesta: Rechaza la factura en la conciliación de tres vías, porque se cobra más de lo recibido sin facturar (con una tolerancia del 2 %).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *bullwhip effect* (efecto látigo) y por qué las reglas de mínimo y máximo pueden amplificarlo a lo largo de la cadena de suministro?
   Pista: busca «bullwhip effect Forrester».
2. ¿Qué diferencia hay entre una estrategia de liberación (*release strategy*) y un flujo de aprobación configurado con reglas simples, y para qué empresas conviene cada uno?
   Pista: busca «SAP release strategy purchase requisition».
3. ¿Qué es la matriz de segregación de funciones (*segregation of duties*, SoD) y cómo la usan los auditores?
   Pista: busca «segregation of duties matrix ERP».
4. ¿Qué es el análisis **ABC** de inventario (clasificar los productos en tres grupos, A, B y C, según su peso en el valor) y cómo se usa para decidir en qué productos conviene un mínimo y un máximo cuidadosos?
   Pista: busca «ABC analysis inventory».
5. ¿Qué es la **ERS** (*evaluated receipt settlement*) y en qué se diferencia de la conciliación de tres vías?
   Pista: busca «evaluated receipt settlement ERS».

### Para saber más

- [Compras de Odoo 19: control de facturas del proveedor (inglés)](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/control_bills.html) · referencia
- [Reglas de reabastecimiento de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.html) · referencia
- [El módulo de compras de ERPNext (inglés)](https://docs.erpnext.com/docs/user/manual/en/buying) · referencia
- [«Modelos de inventario», curso de Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) · lectura
