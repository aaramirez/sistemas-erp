---
titulo: "Proyectos y servicios: tareas, horas y facturación por avance"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Proyectos y servicios: tareas, horas y facturación por avance

*Cuando Muebles del Roble vende una cocina, el mueble sale del almacén, pero la instalación es trabajo de la cuadrilla de Wilmer durante semanas. Este capítulo muestra cómo el ERP lleva ese trabajo como un proyecto: las horas que se registran, los materiales que se gastan, lo presupuestado contra lo real y las tres maneras de convertir el avance en factura.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html.

Los capítulos anteriores vendían cosas: sillas, mesas, tableros. Pero en Muebles del Roble hay un cliente, Facundo Peñaloza, que compró una cocina integral y además contrató su instalación a domicilio. El mueble es una caja que sale del almacén en una entrega. La instalación no: son semanas de trabajo de Wilmer Bustamante y su cuadrilla, con medidas, desmontaje de la cocina vieja, gabinetes y remates, y nadie sabe exactamente cuánto va a costar hasta que termina. Este capítulo cuenta cómo un **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa) lleva ese tipo de venta con el módulo de **proyectos** (*projects*).

El caso es el proyecto `PRY/2026/0002` de la base del curso: contrato de 1.400,00 sin impuesto, 100 horas y 150,00 de materiales presupuestados, y un cierre con 113 horas y 161,50 de materiales. Lo acompaña el de **Constructora Altamira** (`PRY/2026/0001`), que encargó 12 cocinas y las paga por hitos. Si no sabes cómo se instala el proyecto del curso, el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) lo explica.

## Vender horas y no cajas: en qué se parece y en qué no un proyecto a un pedido

> **Imagínalo así.** Piensa en la diferencia entre comprar una silla en una tienda y contratar a un plomero. La silla tiene precio de etiqueta, está en un estante y sabes lo que costó cuando la compraste. Al plomero lo llamas, trabaja unas horas, usa tubos y llaves que no sabías que iba a necesitar, y la cuenta se arma al final con lo que de verdad hizo. En el segundo caso el producto es el tiempo de una persona, y el costo se descubre mientras pasa.

Un **pedido de venta** (*sales order*) y un proyecto comparten lo esencial: los dos terminan en una factura y en un asiento, y los dos tienen un cliente y un estado. La diferencia está en **de dónde sale el costo**. En un pedido, el costo ya existe antes de vender: las sillas están en el almacén y cada una vale 55,70 por el costeo estándar (el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html) lo explica). En un proyecto, el costo es el tiempo de la gente y los materiales que se van gastando, y crece cada día hasta que se cierra.

*Diagrama: **Cosas contra trabajo.** Dos columnas, el pedido de venta y el proyecto, comparadas en cuatro filas. Qué se vende: 10 sillas a 85,00 contra instalar una cocina por 1.400,00. De dónde sale el costo: del inventario (55,70 por silla) contra el tiempo de la cuadrilla y los materiales. Cuándo se conoce el costo: al entregar, porque ya estaba en el estante, contra mientras se trabaja. Qué dispara la factura: lo entregado o lo pedido contra el avance, un hito o las horas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-1))

En la práctica los dos conviven: Facundo compró la cocina con un pedido (`PV/2026/0468`, 1.250,00 sin impuesto) y la instalación con un proyecto (`PRY/2026/0002`, 1.400,00). Son dos documentos enlazados, porque el proyecto guarda su `pedido_id`. Y hay un caso intermedio, el de Constructora Altamira: el pedido `PV/2026/0369` vende 12 cocinas por 15.000,00 sin impuesto con política de facturación «por hitos», y es el **proyecto** el que decide cuándo se factura cada parte.

*En otra empresa pasa lo mismo:* una consultora vende horas de analistas; una constructora, obras por etapas; una clínica, tratamientos de varias sesiones; un operador de internet, la instalación de un cliente corporativo. Todos usan el mismo patrón: un proyecto con tareas, horas registradas y facturas que salen del avance.

## Proyecto, tareas, etapas y partes de horas

*Esta sección tiene código; si no programas, lee el primer párrafo y la tabla, y salta al laboratorio.* En `erp-ejemplo`, el módulo `proyectos` depende de `ventas` (para el pedido y la factura) y de `nomina` (para saber cuánto cuesta cada hora de cada persona). Su modelo es pequeño y se parece al de cualquier ERP:

*Diagrama: **El modelo de datos de un proyecto.** En el centro, `proyectos.proyecto`, con número, cliente, modo de facturación, monto del contrato y presupuestos. Arriba, el pedido de venta relacionado, opcional. A la izquierda, sus tareas (con horas previstas, peso y etapa) y sus hitos (con porcentaje, monto y estado). A la derecha, los partes de horas (empleado, horas y costo por hora) y los materiales (producto, cantidad, costo y el traslado de inventario del que salieron). Abajo, las facturas del proyecto, que son facturas de contabilidad con el campo `proyecto_id`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-2))

- **Proyecto** (*project*): el contrato. Guarda al cliente, el monto, el presupuesto de horas y de materiales y el **modo de facturación**. Su **máquina de estados** (*state machine*: la lista de estados y de pasos permitidos entre ellos) es corta: planificado, en curso, terminado o cancelado.
- **Tarea** (*task*): un pedazo de trabajo con sus horas previstas, su **peso** en el avance y su etapa (por hacer, en curso, hecha). Las tareas de Facundo son cuatro: medidas y diseño (12 horas), desmontaje de la cocina vieja (16), instalación de gabinetes (40, con peso 3) y conexiones y remates (32, con peso 2).
- **Parte de horas** (*timesheet*): quién trabajó, cuántas horas, qué día y en qué tarea. Es el documento más repetido del módulo: el proyecto de Facundo tiene 16.
- **Hito** (*milestone*): un punto del contrato al que se le asigna un porcentaje del precio y que se factura cuando se cumple. Más abajo se ve cómo se usa.

Lo interesante del parte de horas es el **costo de la hora**. No lo escribe quien registra: sale del empleado. En `modulos/nomina/modelos.py`:

```
def costo_hora(self):
    """Salario, aporte patronal y provisión por hora: sirve para imputar horas a proyectos."""
    return round(self.salario / HORAS_MES * 1.1617, 2)      # HORAS_MES = 240 (inventado); 1,1617 = 1 + 12 % + 4,17 %
```

Así, una hora de Wilmer (salario de 1.350,00) cuesta 6,53 y una de un instalador de la cuadrilla (880,00), 4,26. Cuando el parte se crea, copia ese costo y lo congela: si el salario sube el mes que viene, las horas ya registradas no cambian. Esa copia es una regla general de los ERP para todo lo que se imputa: el valor se fija en el momento, no se recalcula.

Tres detalles que conviene saber antes del laboratorio. Primero, **las horas no dejan asiento contable**: el gasto de personal ya está en la nómina ([capítulo 8](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html)); el parte solo reparte ese costo entre proyectos, para saber cuánto cuesta cada uno. Segundo, **los materiales sí dejan asiento**: se sacan del almacén hacia una ubicación virtual «Proyectos» (un traslado de inventario, `CPY/2026/0016` por ejemplo) y su costo va a la cuenta `5410 Costo de proyectos` contra `1405 Inventario de materias primas`. Tercero, los derechos son por grupo: Wilmer, del grupo `proyectos`, puede crear proyectos y partes; contabilidad y los jefes de ventas y del almacén los ven sin modificarlos. Y las tareas, los partes de horas, los materiales y los hitos siguen la empresa del proyecto mediante reglas por registro: quien no ve el proyecto no ve nada de lo que cuelga de él (el [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) lo explica).

## Presupuesto contra real: horas, materiales y gastos imputados al proyecto

Un **presupuesto** (*budget*) es una promesa que se hace antes de empezar: «esta cocina nos va a llevar 100 horas y 150,00 de materiales». Lo real es lo que los partes y los traslados van sumando. El ERP los compara en todo momento, y esa comparación es la razón de ser del módulo.

> **Laboratorio interactivo: La instalación de una cocina**
>
> Recorre día por día el proyecto de la cocina de Facundo Peñaloza, con sus 16 partes de horas, sus seis salidas de material (en dos tandas, el 20 de octubre y el 3 de noviembre) y sus tres facturas. En cada día mira el avance por tareas contra el avance facturado, las horas y los materiales contra el presupuesto, el costo real y el margen. Mueve el contrato para ver qué precio habría dado un margen distinto.
>
> Son las 16 partes de horas, las seis salidas de material (en dos tandas, el 20-10 y el 3-11) y las tres facturas por avance del proyecto **PRY/2026/0002** de la base del curso (corte del 30-11-2026). Lo único que cambia aquí es el contrato: el deslizador reescribe el monto del contrato (el real es 1.400,00) para que veas cómo se mueve el margen. El costo por hora de cada persona sale de su salario (Wilmer 6,53; los tres miembros de la cuadrilla que acompañan, entre 4,16 y 4,26). Las fechas son de 2026 (día-mes).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-lab-1

Al final del proyecto de Facundo, los números son estos:

| Concepto | Presupuesto | Real | Desvío |
|---|---|---|---|
| Horas | 100 | 113 | +13 % |
| Materiales (USD) | 150,00 | 161,50 | +7,7 % |
| Costo de las horas (USD) |  | 572,35 |  |
| Costo real (horas + materiales, USD) |  | 733,85 |  |
| Facturado sin impuesto (USD) | 1.400,00 | 1.400,00 |  |
| Margen (USD) |  | 666,15 | 47,6 % de lo facturado |

*Diagrama: **Presupuesto contra real de la cocina de Facundo.** A la izquierda, horas por tarea, previsto contra real: medidas y diseño 12 contra 12, desmontaje 16 contra 24, gabinetes 40 contra 47, conexiones 32 contra 30. A la derecha, los totales: 100 horas previstas contra 113 reales (+13 %), materiales de 150,00 contra 161,50 (+7,7 %), y el costo real de 733,85 contra los 1.400,00 facturados, con margen de 666,15.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-3))

La tabla por tarea cuenta algo que el total esconde: el desvío no fue parejo. El desmontaje de la cocina vieja llevó 8 horas más de lo previsto y los gabinetes, 7; las conexiones ahorraron 2. Un proyecto que se pasa de horas casi nunca se pasa en todas las tareas, y el ERP deja ver cuál fue, para que la próxima cotización de un desmontaje sea más realista.

Hay un efecto que el laboratorio muestra con claridad: **el avance por tareas y el avance facturado no son lo mismo**. Con los pesos de Facundo (1, 1, 3 y 2, suman 7), terminar la primera tarea es el 14,3 % del avance; sin embargo, el 16 de octubre se facturó el 30 %. No es un descuido: es el primer cobro pactado en el contrato (30, 70 y 100 %), y va por delante del trabajo hecho. El 70 % del 5 de noviembre, en cambio, casi coincide con el avance por tareas: 5 de 7 por peso son el 71,4 %. El módulo no obliga a que los dos avances coincidan: quien factura decide el porcentaje, y por eso el contrato debe decir en qué punto se cobra cada parte. Cuando el cobro pactado va muy por delante del trabajo, se está facturando por adelantado algo que todavía no se ha hecho, y hay que poder justificarlo.

*Esta sección tiene código; si no programas, salta a la tabla siguiente.* Presupuesto contra real es una función de unas pocas líneas:

```
def presupuesto_contra_real(self):
    """Lo presupuestado contra lo real, en horas y en materiales."""
    return {"horas": (self.presupuesto_horas, self.horas_reales, round(100 * (self.horas_reales / self.presupuesto_horas - 1), 1)),
            "materiales": (self.presupuesto_materiales, self.costo_materiales, ...)}
```

Todo lo demás (`horas_reales`, `costo_horas`, `costo_materiales`, `costo_real`, `facturado`, `margen`) son **campos calculados** (*computed fields*): no se guardan, se suman al consultarlos a partir de los partes, los materiales y las facturas. Es la misma idea del inventario que se calcula sumando movimientos: lo que se puede derivar no se duplica.

## Facturar por hitos, por avance o por horas consumidas

El mismo trabajo se puede cobrar de tres maneras, y elegir una es una decisión de contrato, no del sistema:

| Modo | Qué se factura | Quién carga con un imprevisto | Ejemplo del curso |
|---|---|---|---|
| **Por hitos** (*milestones*) | un porcentaje del contrato cuando se cumple cada hito | la empresa: el monto no cambia | Constructora Altamira: 30 % de anticipo, 40 % a la mitad, 30 % a la entrega |
| **Por avance** (*progress billing*) | la diferencia entre el avance acumulado y lo ya facturado | la empresa: el monto del contrato es fijo | Facundo: 30 %, 70 % y 100 % |
| **Por horas** (*time and materials*) | las horas de los partes aún sin facturar, a una tarifa | el cliente: paga cada hora trabajada | dos proyectos de la cuadrilla, con tarifas de 12,00 y 11,00 por hora |

*Diagrama: **Tres formas de facturar la misma cocina.** Tres líneas de tiempo del 12 de octubre al 20 de noviembre de 2026, con contrato de 1.400,00. Por hitos: 420,00, 560,00 y 420,00 el 12 de octubre, el 5 y el 20 de noviembre. Por avance, como ocurrió: 420,00 el 16 de octubre, 560,00 el 5 de noviembre y 420,00 el 20. Por horas, con una tarifa de ejemplo de 12,00 y una factura cada 14 días: 432,00, 564,00 y 360,00, en total 1.356,00 por las 113 horas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-4))

*Esta sección tiene código; si no programas, lee la tabla y salta al laboratorio.* Cada modo es un método del proyecto, y los tres terminan llamando a la misma función `_facturar`, que arma una factura de cliente y la confirma, con su asiento. El de avance tiene una sola idea:

```
@publico
def facturar_avance(self, porcentaje_acumulado):
    """Por avance: se factura la diferencia entre el avance acumulado y lo ya facturado."""
    p = self.uno()                              # el proyecto sobre el que se llamó
    delta = porcentaje_acumulado - p.avance_facturado
    if delta <= 0:
        raise ErrorERP(f"{p.numero}: el avance {porcentaje_acumulado:g} % no supera el ya facturado")
    f = p._facturar(f"...: avance del {p.avance_facturado:g} % al {porcentaje_acumulado:g} %", p.monto_contrato * delta / 100, "SRV-INST")
```

Fíjate en el error: no se puede facturar el 60 % si ya se facturó el 70 %. El ERP se protege solo de un error muy común, el de cobrar dos veces el mismo tramo. Y un proyecto por hitos no puede facturarse por avance: `facturar_hito` rechaza un proyecto cuyo modo es otro.

> **Laboratorio interactivo: Tres formas de facturar el mismo proyecto**
>
> Elige por hitos, por avance o por horas para la cocina de Facundo y mira, en una línea de tiempo, cuándo entra el dinero contra cuándo se gasta. Mueve la tarifa por hora, la frecuencia con que se factura y las horas de más por imprevistos, y mira quién paga lo imprevisto en cada modo.
>
> Es la cocina de Facundo Peñaloza (**PRY/2026/0002**, contrato de 1.400,00 sin impuesto, 113 horas y 161,50 de materiales entre el 12-10 y el 20-11 de 2026). «Por avance» es lo que pasó de verdad; «por hitos» y «por horas» son lo que habría pasado con otro contrato, y la tarifa por hora (12,00, la del proyecto PRY/2026/0007) y la frecuencia son de ejemplo. Se cobra el mismo día de cada factura, como en la simulación. El costo ignora cuándo se paga el sueldo: se cuenta el día que se trabaja.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-lab-2

Cada factura de proyecto es una factura de cliente normal: lleva el servicio como producto (`SRV-INST` o `SRV-HITO`), el **IVA** (impuesto al valor agregado) del 15 % y la cuenta `4140 Ventas de servicios`. Las de Facundo, por ejemplo: `FAC/2026/0486` por 420,00 más 63,00 de IVA, con un asiento de 483,00 contra clientes. Después sigue el camino de toda factura: viaja al fisco ([capítulo 9](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html)) y se cobra.

*Diagrama: **De la hora al dinero en un proyecto.** Cinco participantes arriba, cada uno con su línea de vida: la cuadrilla, el proyecto `PRY/2026/0002`, el almacén, la contabilidad y el cliente. Las flechas numeradas se leen de arriba hacia abajo. 1: la cuadrilla registra un parte de horas (8 horas de Wilmer a 6,53 son 52,24 de costo, sin asiento). 2: el proyecto imputa material del almacén, con su traslado y su asiento de costo de proyectos contra inventario. 3: una tarea se cierra y sube el avance por tareas. 4: el proyecto pide facturar el 30 %: 420,00 más 63,00 de IVA. 5: la contabilidad emite la factura (y la manda al fisco) con su asiento. 6: el cliente paga 483,00 y el cobro se asienta contra clientes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-5))

### Práctica (en la terminal): Crea un proyecto, registra sus horas y factúralo

Vas a correr, con el proyecto `erp-ejemplo`, la misma secuencia que sigue la simulación: crear un proyecto por avance con tres tareas, registrar horas de la cuadrilla, sacar materiales del almacén y facturar el 40 % y el 100 %. Necesitas el proyecto instalado, como explica el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html). Abre una terminal en la raíz de `erp-ejemplo`, con el entorno virtual activado. La práctica **escribe en la base**: agrega un proyecto, dos facturas, partes de horas y salidas de material. Por eso la corres sobre una base aparte, `proyecto.db`, que crea el primer comando (unos 10 segundos), y tu `erp.db` con las cifras del curso queda intacta. Las horas, el contrato y el presupuesto son de ejemplo: los inventa el archivo `cap07/proyecto_nuevo.py`.

```
# Windows (PowerShell)
$env:ERP_DB = "proyecto.db"
python -m erp.iniciar
python -m cap07.proyecto_nuevo
python -m erp.ver proyectos.proyecto PRY/2026/0012
python -m erp.ver contabilidad.factura FAC/2026/0727
python -m cap07.proyecto_nuevo --contrato 2000
Remove-Item Env:ERP_DB

# macOS y Linux
export ERP_DB=proyecto.db
python -m erp.iniciar
python -m cap07.proyecto_nuevo
python -m erp.ver proyectos.proyecto PRY/2026/0012
python -m erp.ver contabilidad.factura FAC/2026/0727
python -m cap07.proyecto_nuevo --contrato 2000
unset ERP_DB
```

Los números `PRY/2026/0012` y `FAC/2026/0727` valen **en una base recién creada** (trae once proyectos y 727 facturas de cliente): si corres el script una segunda vez sobre la misma base, el proyecto y las facturas nuevas llevan los números siguientes. `erp.ver` muestra cada documento completo, con sus tareas, partes, materiales y líneas.

1. Compara el resumen que imprimió el script con la tabla de este capítulo: horas presupuestadas contra reales, materiales y margen.
2. Mira la descripción de cada línea de factura: dice «avance del 0 % al 40 %» y «del 40 % al 100 %». Busca en `facturar_avance` de `modulos/proyectos/modelos.py` qué variable las arma.
3. Abre las líneas del asiento de cada factura y compáralas con las de `FAC/2026/0486`.
4. Compara la última corrida del bloque, con `--contrato 2000`, con la primera: qué cambia (el costo no; la factura y el margen, sí). Queda en `proyecto.db`: puedes borrar ese archivo cuando termines.

**Qué observar:** de dónde sale cada línea de la factura. El importe no lo escribió nadie: es el porcentaje que cambió multiplicado por el monto del contrato. La descripción sale del avance anterior y del nuevo. El producto, de un servicio configurado en los datos. Y el asiento, de la categoría de ese servicio (`4140`) y del impuesto, no del proyecto. Observa también que al confirmar las facturas el IVA suma 15 % y el total de la primera es 552,00 (480,00 + 72,00).

## Servicio técnico en campo: órdenes de trabajo, técnicos y repuestos

Un proyecto sirve para trabajos que tienen principio y fin y que se presupuestan: una cocina, una obra, una consultoría. El **servicio técnico en campo** (*field service*) es otra cosa: muchas visitas cortas e independientes, cada una con un técnico, una dirección, un horario y a veces un repuesto. En un ERP grande, se resuelve con **órdenes de trabajo** (*work orders*) que se agendan, se asignan a un técnico, consumen repuestos del almacén y terminan en una factura o en una garantía.

`erp-ejemplo` no trae un módulo de órdenes de trabajo: la cuadrilla de Wilmer lleva todo con proyectos. Es una elección honesta, porque cada instalación de cocina es un proyecto de pocas semanas. Si Muebles del Roble tuviera una flota de técnicos haciendo visitas de una hora, ese módulo se agregaría con las herramientas del [capítulo 12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html), que construye justo un módulo de garantías. Los ERP del mercado traen la aplicación hecha: Odoo la llama [Field Service](https://www.odoo.com/documentation/19.0/applications/services/field_service.html) y se apoya en proyectos y partes de horas, con la visita como tarea.

Dos vecinos conviene no confundir con esto. El **servicio al cliente**, que es el que recibe la llamada y abre el caso («mi cocina no cierra bien»), es del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes): el [capítulo 9 del curso de CRM](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html) lo desarrolla. Y el funcionamiento completo de una orden en campo, con despacho, citas y rutas, está en el curso de [«Gestión de servicio en campo»](https://aaramirez.github.io/gestion-de-servicio-en-campo/02-tipos-de-orden.html). El ERP pone lo que le toca: el costo de las horas y los repuestos, y la factura.

## Contratos recurrentes y suscripciones como módulo del ERP

Hasta aquí cada proyecto se factura una vez, por partes, y se acaba. Una **suscripción** (*subscription*) o **contrato recurrente** (*recurring contract*) es lo opuesto: no tiene fin previsto y factura el mismo importe cada mes. Piensa en un plan de mantenimiento anual de las cocinas instaladas, con una visita al año y una cuota fija: Muebles del Roble no lo tiene (es un ejemplo de lo que podría sumar), pero muestra el mecanismo.

Un módulo de suscripciones guarda tres cosas: **qué se cobra** (el producto y la cuota), **cada cuánto** (mensual, anual) y **desde cuándo y hasta cuándo**. Una **tarea programada** (*scheduled action*, que en otros sistemas se llama *cron*), que corre cada noche, busca los contratos cuya próxima fecha de facturación llegó y genera sus facturas. Cada factura sigue el mismo camino que una de proyecto: asiento, fisco, cobro. Lo difícil no es generarla, sino las excepciones: un cambio de cuota a mitad de mes, una pausa, un descuento, una devolución. Odoo trae la aplicación de [suscripciones](https://www.odoo.com/documentation/19.0/applications/sales/subscriptions.html) y ERPNext tiene la suya.

La diferencia con lo que un operador de internet hace es de escala, no de idea. Un operador factura a miles de clientes cada mes, con consumos medidos, planes, promociones y una facturación que casi no se toca a mano; por eso eso vive en un sistema especializado, el **BSS** (*Business Support Systems*, sistemas de apoyo al negocio), que explica el capítulo de [facturación](https://aaramirez.github.io/bss/07-facturacion.html) del curso de BSS. El módulo de suscripciones de un ERP sirve cuando son decenas o cientos de contratos y el resto de la empresa ya vive en el mismo sistema.

> **Un caso real.** Un fabricante de muebles de la región vendía cocinas con instalación y fijaba el precio de la instalación como un porcentaje del mueble. Cuando empezó a registrar partes de horas por proyecto, descubrió que las instalaciones de cocinas con isla y de cocinas en esquina llevaban bastantes más horas que las lineales, y que buena parte del desvío estaba en el desmontaje de la cocina vieja, un trabajo que nunca se había presupuestado por separado. No cambió ningún software: empezó a cotizar el desmontaje como una tarea aparte, con sus horas previstas, y a revisar el presupuesto contra lo real al cerrar cada proyecto.

> **En la práctica.** Los ERP del mercado resuelven proyectos con el mismo modelo. En Odoo, la aplicación [Proyecto](https://www.odoo.com/documentation/19.0/applications/services/project.html) lleva tareas y etapas, y [Partes de horas](https://www.odoo.com/documentation/19.0/applications/services/timesheets.html) registra el tiempo, que se factura contra el pedido de venta. ERPNext, sobre Frappe, trae el módulo de [Proyectos](https://docs.frappe.io/erpnext/user/manual/en/projects) con tareas y hojas de tiempo. SAP S/4HANA, Oracle y Dynamics 365 tienen su gestión de proyectos, con una contabilidad de proyectos mucho más completa (costos indirectos, capitalización, facturación por contratos complejos). **En otra empresa:** una consultora de sistemas factura por horas y por hitos, y su margen por proyecto es su indicador principal; una distribuidora casi no usa este módulo.

Lo que te llevas: **en un proyecto el producto es el tiempo: cada hora imputada es costo y, según el contrato, también factura.**

### Pruébate

- **¿De dónde sale el costo de una hora en un parte de horas, y por qué se copia en vez de recalcularse?**
  Respuesta: Sale del empleado (salario, aporte patronal y provisión entre las horas del mes). Se copia en el momento para que un cambio de salario posterior no altere el costo de lo ya trabajado.
- **¿Por qué las horas de un proyecto no dejan asiento y los materiales sí?**
  Respuesta: Porque el gasto de personal ya está contabilizado por la nómina y el parte solo lo reparte entre proyectos; los materiales salen del inventario con un movimiento valorado, que deja su asiento (costo de proyectos contra inventario).
- **En la cocina de Facundo se presupuestaron 100 horas y se trabajaron 113. ¿Cuál es el desvío y quién lo absorbe con un contrato por avance?**
  Respuesta: +13 %. Lo absorbe la empresa, porque el contrato fija el monto en 1.400,00; si fuera por horas, lo pagaría el cliente.
- **¿Por qué el ERP rechaza facturar el 60 % de un proyecto al que ya se facturó el 70 %?**
  Respuesta: Porque el avance se factura como diferencia con lo ya facturado, y esa diferencia sería negativa. Es la protección contra cobrar dos veces el mismo tramo.
- **Constructora Altamira compró 12 cocinas y las paga por hitos 30/40/30. ¿Qué documento decide cuándo se factura cada parte?**
  Respuesta: El proyecto: aunque las cocinas salen en entregas del pedido, la factura de cada hito la genera el proyecto cuando el hito se cumple.
- **¿Cuándo conviene una orden de trabajo en lugar de un proyecto?**
  Respuesta: Cuando son muchas visitas cortas e independientes (un técnico, una dirección, un horario), y no un trabajo único con presupuesto y varias semanas de duración.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor ganado (*earned value*) en la gestión de proyectos y qué dice que no dice el presupuesto contra real?
   Pista: busca «earned value management».
2. ¿Qué es un contrato de costo más margen (*cost-plus*), en qué casos le conviene al cliente y en cuáles al contratista?
   Pista: busca «cost-plus contract advantages disadvantages».
3. ¿Qué es la capacidad de un equipo y por qué un parte de horas lleno no significa que el equipo esté bien cargado?
   Pista: busca «resource utilization billable hours».
4. ¿Qué es el reconocimiento de ingresos en un proyecto por porcentaje de avance y por qué lo exigen las normas contables?
   Pista: busca «percentage of completion revenue recognition».

### Para saber más

- [Aplicación Proyecto, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/services/project.html) · referencia
- [Partes de horas, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/services/timesheets.html) · referencia
- [Proyectos, manual de ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/projects) · referencia
- [«Facturación», curso BSS](https://aaramirez.github.io/bss/07-facturacion.html) · lectura
