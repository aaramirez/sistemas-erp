---
titulo: "Reportes y analítica: del documento al indicador"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Reportes y analítica: del documento al indicador

*Teodoro Arce pregunta cuánto vendió Muebles del Roble en octubre y recibe tres respuestas distintas de tres personas honestas. Este capítulo muestra los informes que trae el ERP, cómo se recorta el negocio por tienda, proyecto o línea, cuándo los datos tienen que salir a un almacén y por qué un indicador no existe hasta que alguien decide qué documentos cuenta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html.

Muebles del Roble sale de las hojas de cálculo para tener un solo dato, y a fin de octubre Teodoro Arce, el fundador, hace la pregunta más simple del mundo: «¿cuánto vendimos?». Abigail Cordero, jefa de ventas, mira los pedidos y contesta US$68.826. Casimiro Zúñiga, jefe del almacén, suma lo que salió por la puerta y contesta US$73.368. Amalia Cifuentes, de administración y finanzas, abre la contabilidad y contesta US$78.315. Los tres leen el mismo **ERP** (*enterprise resource planning*, el sistema que lleva la empresa) y ninguno se equivoca. Este capítulo resuelve ese problema de la empresa: **qué informes trae el sistema, cómo se recorta el negocio y qué hay que acordar para que un número sea el número**.

*Este capítulo usa el proyecto `erp-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html)). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

> **Imagínalo así.** Piensa en el cuaderno de un tendero. Cada venta, cada fiado y cada pago quedan anotados como líneas sueltas, con fecha y con una marca: «pagado», «fiado», «devuelto». Al final del día el tendero hace preguntas al cuaderno: ¿cuánto entró?, ¿quién me debe?, ¿qué se acabó? Para cada pregunta recorre las líneas, **deja pasar unas y se salta otras** y suma. El cuaderno no cambia; cambian las preguntas y las reglas de qué líneas cuentan. Un reporte del ERP es exactamente eso: una pregunta hecha a los documentos, con una regla sobre cuáles entran.

*Diagrama: **Un reporte es una consulta con tres decisiones.** De izquierda a derecha: los documentos del ERP (pedidos, entregas, facturas, asientos), un primer filtro que decide **qué estados cuentan** (borrador, confirmado, cerrado, cancelado; y si la **nota de crédito**, *credit note*, el documento que devuelve parte de una venta, resta), un segundo paso que decide **qué fecha usar** (la del pedido, la de la entrega o la de la factura), un tercero que **agrupa** (por cliente, producto, mes, canal) y la tabla final. Debajo de cada paso hay un ejemplo de Muebles del Roble. Las dos primeras decisiones cambian el total; la tercera solo lo reparte.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-1))

## Informes operativos y de gestión: existencias, ventas por cliente, antigüedad de saldos

Un **informe operativo** (*operational report*) responde «qué hago hoy»: qué hay en el almacén, qué debo cobrar esta semana. Un **informe de gestión** (*management report*) responde «cómo va el negocio»: cuánto se vende, a quién, con qué margen. Los dos salen de los mismos documentos; lo que cambia es la pregunta y quién la hace.

El módulo `reportes` de `erp-ejemplo` trae los tres informes que casi todo ERP ofrece desde el primer día. Cada uno es una consulta sobre documentos con estado:

| Informe | Qué responde | De dónde sale | Regla de estados |
|---|---|---|---|
| Existencias por ubicación | ¿Cuánto hay y dónde? | Los movimientos de inventario | Solo los movimientos hechos; **no hay una columna «existencia»**, se suma |
| Ventas por cliente y producto | ¿Quién compra qué? | Las líneas de los pedidos | Pedidos confirmados o cerrados; ni borradores ni cancelados |
| Antigüedad de saldos | ¿Quién me debe y hace cuánto? | Las facturas con saldo | Facturas confirmadas con saldo pendiente; se agrupa por días de atraso |

Fíjate en la primera fila: en un ERP bien hecho las existencias no se guardan, se calculan sumando entregas y recepciones (el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html) lo explica). Por eso el informe de existencias y el valor del inventario en las cuentas coinciden al centavo: US$46.119,15 al corte, por los movimientos y por la contabilidad.

La **antigüedad de saldos** (*aged receivables*) es el informe que más se mira en finanzas. Agrupa lo que los clientes deben según cuánto se pasaron del vencimiento: «al día», «1 a 30 días», «31 a 60», «61 a 90» y «más de 90». Con la fecha de corte del 30 de noviembre de 2026, Muebles del Roble tiene US$37.690,00 por cobrar, y la tabla cuenta una historia que la suma sola no cuenta:

| Tramo | Saldo (US$) | Quién |
|---|---|---|
| Al día | 26.680,00 | Oficinas Prisma 10.568,50; Constructora Altamira 5.175,00; otros |
| 1 a 30 días | 8.418,00 | Constructora Altamira 6.900,00; Interiores Andrea 966,00; Tienda La Casona 552,00 |
| Más de 90 días | 2.592,00 | Decoraciones Lumen, con dos facturas vencidas desde junio y agosto |
| **Total** | **37.690,00** | de los cuales 11.010,00 están vencidos |

*Diagrama: **La antigüedad de saldos en una sola barra.** Los 37.690,00 por cobrar al 30 de noviembre de 2026, repartidos por días de atraso: al día 26.680,00; de 1 a 30 días 8.418,00; de 31 a 90 días 0,00; más de 90 días 2.592,00 (Decoraciones Lumen). Los 11.010,00 vencidos son los dos últimos tramos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-5))

Es la misma Decoraciones Lumen cuyo pedido bloqueó el límite de crédito en el [capítulo 3](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html): el informe y el bloqueo salen del mismo dato, la factura con saldo y vencimiento. Quien liberaba pedidos «a ojo» ahora ve la razón.

*Esta sección tiene código; si no programas, lee este párrafo y salta a la práctica.* Cada informe es una función de `modulos/reportes/informes.py` que recibe un entorno (usuario, empresa y fecha) y devuelve una tabla de `pandas`, la biblioteca de Python para tablas. La antigüedad de saldos, por ejemplo, calcula `dias_atraso` con una resta de fechas en **SQL** (*Structured Query Language*, el lenguaje de consultas de las bases de datos) y agrupa con `pd.cut`, que parte los días en los tramos:

```
df["tramo"] = pd.cut(df.dias_atraso, [-10**6, 0, 30, 60, 90, 10**6], labels=["al día", "1-30", "31-60", "61-90", "más de 90"])
```

### Práctica (en la terminal): Los informes del módulo de reportes

Vas a correr los informes que trae el ERP con el usuario de Amalia y la fecha de corte, y a mirar cómo el mismo total se recorta de dos maneras. Necesitas el proyecto `erp-ejemplo` con su entorno virtual activado y la base creada con `python -m erp.iniciar` (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` lo explican). El programa está en `cap10/informes_del_modulo.py`.

```
python -m cap10.informes_del_modulo
```

1. Mira la antigüedad de saldos: la fila **Total** debe dar 37.690,00, el mismo saldo de clientes que imprime `python -m erp.resumen`.
2. Mira «Ingresos por dimensión analítica» (la sección siguiente la explica) y suma las cuatro filas.
3. Mira el resultado por proyecto: busca la cocina de Facundo Peñaloza (`PRY/2026/0002`) y compara su costo con las 113 horas contra 100 presupuestadas.
4. Mira el bloque «La misma función con el entorno de cada usuario» y el siguiente, el de Lorena.
5. Compara las dos tablas finales: una por canal y otra por categoría. Los totales son iguales.

**Qué observar:** la misma función, `ventas_lineas`, da 290.820,00 con el entorno de Amalia (Muebles del Roble) y 5.100,00 con el de la contadora de Sur, que es el único pedido de esa empresa. La empresa se filtra porque la consulta trae `p.empresa_id = ?`, escrito **a mano**. Lo que el SQL directo no aplica son las **reglas por registro** del usuario: Lorena, vendedora, ve por el **ORM** (*object-relational mapping*, la capa que traduce los modelos a filas y aplica los permisos) solo sus 207 pedidos, 67.949,00, pero el informe le devuelve los 290.820,00 de toda la empresa. Es la trampa más común de un informe a la medida, y la documentación de Odoo la advierte: usar el cursor de la base «saltándose el ORM» deja sin efecto, entre otras cosas, los derechos de acceso. El [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) explica las reglas por registro.

*En otra empresa:* una distribuidora mira primero la antigüedad de saldos y las rotaciones de inventario; un operador de internet, la cartera vencida por barrio; una clínica, las cuentas por cobrar a las aseguradoras; una constructora, el avance de cada obra contra su presupuesto.

## Dimensiones y cuentas analíticas: ver el negocio por tienda, proyecto o línea de producto

La contabilidad responde «cuánto vendimos»: cuenta 4135, Ventas de muebles, y cuenta 4140, Ventas de servicios. No responde **dónde**. Una **dimensión analítica** (*analytic dimension*, también *cuenta analítica*) es una etiqueta que se le pone a cada **apunte** (*journal item*, cada línea de un asiento) para recortar el mismo dinero por otro eje: la tienda, la tienda en línea, un proyecto, una línea de producto. La cuenta dice **qué** es el dinero; la dimensión dice **de dónde** viene.

La analogía es el ticket del supermercado. El total es uno solo, pero cada producto está marcado por su sección (frutas, lácteos, limpieza), y el gerente puede pedir «lo vendido en lácteos» sin cambiar la caja registradora.

En `erp-ejemplo` hay siete cuentas analíticas, en tres ejes: **canal** (Tienda, En línea, Mayoristas), **línea** (comedor, cocinas, dormitorio) y **proyecto** (Instalaciones). El eje «línea» existe en los datos, pero la simulación no etiqueta ninguna factura con él, así que no aparece en la tabla. Cada factura de cliente se etiqueta con la dimensión de su canal al facturarse, y el asiento hereda la etiqueta. Los ingresos del 1 de julio al 30 de noviembre de 2026 quedan así:

*Diagrama: **Una factura, dos formas de leer el dinero.** A la izquierda, una factura de cliente con sus líneas y su etiqueta de canal. En el centro, el asiento que genera: la cuenta de ventas (qué es el dinero) con la dimensión (de dónde viene). A la derecha, los dos informes que salen del mismo asiento: por cuenta contable (4135 ventas de muebles 272.115,00; 4140 ventas de servicios 30.540,00) y por dimensión (Tienda 165.314,00; Mayoristas 69.814,00; En línea 40.237,00; Instalaciones 27.290,00). Una franja avisa que la nota de crédito no lleva dimensión: por eso la suma por dimensión da 302.655,00 y la contabilidad, 301.413,00.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-2))

Sumar las cuatro dimensiones da US$302.655,00; la contabilidad dice US$301.413,00. La diferencia, US$1.242,00, es el total de las seis notas de crédito del período, que **no llevan dimensión**: se restan en la cuenta 4175 Devoluciones en ventas, pero ninguna tienda las «sufre». Un informe analítico tiene que decir qué hace con lo que no tiene etiqueta, o su total no cierra con el de la contabilidad.

Los **proyectos** son la dimensión más usada por empresas que venden trabajo y no solo cosas. El informe `resultado_por_proyecto` junta lo facturado, las horas y los materiales:

| Proyecto | Ingresos | Costo (horas + materiales) | Margen |
|---|---|---|---|
| `PRY/2026/0002` Facundo Peñaloza | 1.400,00 | 733,85 | 666,15 (47,6 %) |
| `PRY/2026/0003` Instalación de Verónica Lugo | 1.250,00 | 371,12 | 878,88 |
| `PRY/2026/0007` Instalación de Pablo Aguilar, por horas | 1.248,00 | 455,86 | 792,14 |

El de Facundo tiene el margen más bajo de los tres por los desvíos del [capítulo 7](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html): 113 horas contra 100 presupuestadas, y 161,50 de materiales contra 150,00.

*En otra empresa:* una clínica etiqueta cada atención por consultorio y especialidad; un operador de internet, cada factura por barrio o por plan; una constructora, cada compra por obra; una distribuidora, por ruta o por vendedor.

**Cómo lo hacen los grandes.** En **Odoo**, la contabilidad analítica se activa en la configuración y se organiza en *planes* analíticos (por ejemplo, uno por proyecto y otro por departamento) con *cuentas* dentro de cada plan; una factura puede repartir su importe entre varias cuentas por porcentaje, y los planes pueden ser opcionales, obligatorios o no disponibles. En **ERPNext** las *dimensiones contables* (*accounting dimensions*) son etiquetas que se agregan al asiento: el centro de costo y el proyecto ya vienen, se pueden crear otras (por ejemplo, «Departamento») y cada dimensión se vuelve un filtro de los informes compatibles; lo que se registró antes de crearla no se etiqueta solo. Dos nombres distintos para la misma idea: **la cuenta contable no cambia; la etiqueta recorta**.

## Vistas de pivote, gráficos y tableros dentro del ERP

Un **pivote** (*pivot table*, tabla dinámica) es una tabla que el lector arma a su gusto: elige qué va en las filas, qué va en las columnas y qué se mide (importe, cantidad). El ERP no sabe de antemano qué recorte hará falta, así que ofrece las dimensiones y deja que cada persona las combine. En Odoo, la *vista de pivote* (`<pivot>`) existe para eso: sirve para visualizar agregaciones como una tabla dinámica, y junto a ella hay una vista de gráfico; en ERPNext, el *Report Builder* permite crear informes a la medida sin programar. Ambos trabajan con las mismas piezas que `erp-ejemplo` usa en `informes.pivote`: filas, columnas, una medida y una función (suma, conteo).

Lo importante del pivote es lo que **no** cambia. Mueve las dimensiones como quieras: por canal y mes, por cliente y producto, por categoría: el total general de las líneas de venta confirmadas de Muebles del Roble entre julio y noviembre es **US$290.820,00**. Si el total cambia al reordenar, hay un error de datos, no de presentación. Eso es lo que ves en el primer laboratorio.

> **Laboratorio interactivo: Pivote de ventas**
>
> Arrastra (o toca) las dimensiones cliente, producto, mes, canal y categoría a las filas o a las columnas y mira el mismo total recortado de cinco maneras. Usa 113 combinaciones reales de las líneas de venta de Muebles del Roble (julio a noviembre de 2026, US$, sin impuesto) y activa la casilla para ver qué pasa cuando cuentas también el pedido bloqueado por crédito.
>
> Arrastra una ficha a otra zona o tócala: cada toque la pasa de «Disponibles» a «Filas», luego a «Columnas» y de vuelta. Los datos son 113 combinaciones (mes, canal, categoría, producto, cliente; una es la del pedido bloqueado) de las líneas de venta de Muebles del Roble S.A., 1 de julio al 30 de noviembre de 2026, que salen de `informes.ventas_lineas`. Los productos y clientes de menor venta se agrupan en «Otros» (siete productos y seis clientes quedan por nombre). Los pedidos de Muebles del Roble Sur no entran: son de otra empresa y otra moneda.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-lab-1

Un **gráfico** (*chart*) es el mismo pivote dibujado, y un **tablero** (*dashboard*) es un conjunto de gráficos y cifras clave en una sola pantalla para una persona o un área: el de ventas para Abigail, el de cartera para Amalia, el de existencias para Casimiro. Los tableros de un ERP son prácticos porque nacen del mismo dato y se actualizan solos, y son limitados porque cada uno consulta la base viva. Cuando hacen falta cruces entre sistemas, historia larga o cálculos pesados, los datos salen a un almacén (sección 5). Los tableros **financieros** (flujo de caja, estados) se tratan en [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).

## Reportes impresos: plantillas de factura, remito y orden de compra

No todo reporte es una tabla en pantalla: hay documentos que salen en papel o en **PDF** (*portable document format*) y que alguien recibe. Los tres de Muebles del Roble son la **factura** (para el cliente y para el fisco), el **remito** (*delivery note*: la constancia de lo que se entrega; en otros países se llama guía de despacho o albarán) y la **orden de compra** (para el proveedor, como la `OC/2026/0048` de Herrajes Andinos).

La idea es siempre la misma y es la que separa un ERP de una hoja de cálculo: **el dato y su aspecto viven separados**. El dato es el documento (número, cliente, líneas, impuestos); el aspecto es una **plantilla** (*template*) que dice dónde va el logotipo, cuántas columnas tiene la tabla y qué texto legal va al pie. Cambiar la plantilla no toca ningún dato, y la misma factura puede salir con la plantilla de la tienda o con la de la empresa del sur sin duplicarse.

| Documento | Datos que toma | Quién lo recibe | Qué suele personalizarse |
|---|---|---|---|
| Factura (`FAC/2026/0392`) | cliente, líneas, base, impuesto, total, vencimiento | el cliente y el fisco | logotipo, datos bancarios, texto legal |
| Remito (`ENT/2026/0298`) | cliente, dirección, productos y cantidades (sin precios) | el cliente y el transportista | firma de recibido, lotes |
| Orden de compra (`OC/2026/0048`) | proveedor, productos, cantidades, precio, fecha prometida | el proveedor | condiciones de pago, dirección de entrega |

Odoo escribe estas plantillas en **QWeb**, su lenguaje de plantillas, y su documentación sobre informes las describe como páginas web convertidas a PDF, con un *formato de papel* que fija el tamaño y los márgenes. ERPNext las llama *formatos de impresión* (*print formats*): cada tipo de documento trae uno estándar, y se personalizan con un formulario, con un constructor visual o con código. `erp-ejemplo` no genera PDF a propósito: el capítulo trata los datos y la plantilla es una decisión de presentación que no enseña nada nuevo del sistema. La factura **electrónica**, la que el fisco valida, es otro asunto: la historia completa está en el [capítulo 9](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html) y en [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).

## Sacar los datos: réplicas de lectura, extracciones y el almacén de datos

Mientras Amalia corre un informe grande, Abigail está confirmando un pedido en la tienda. En un ERP los dos comparten la misma base de datos, y un informe que recorre medio millón de líneas le quita velocidad a quien vende. En `erp-ejemplo` se ve con claridad: la **API** (*application programming interface*, la puerta por la que otros programas le piden datos al ERP) atiende **una petición por vez** (un cerrojo protege la base), así que un informe pesado hace esperar a todas. Los sistemas grandes tienen más recursos, pero el principio es el mismo y por eso los datos que se analizan mucho **salen** de la base viva por una de tres puertas:

*Diagrama: **Tres puertas para sacar los datos del ERP.** A la izquierda, el ERP con su base de datos viva, donde se vende y se factura. De ahí salen tres caminos hacia la derecha. Arriba, la **réplica de lectura**: una copia que se mantiene al día casi al instante y solo responde consultas; sirve para informes pesados sin molestar a la venta. En el centro, la **extracción** por la API (por ejemplo una API **REST**, *representational state transfer*, el estilo de API web de la práctica) o por archivos: un programa lee lo que necesita (por ejemplo las facturas del mes) y lo entrega a una hoja de cálculo o a un script. Abajo, el **almacén de datos**: una base aparte, ordenada para el análisis, que junta el ERP con la tienda en línea, el **CRM** (*customer relationship management*, el sistema de clientes) y el banco y guarda la historia. Cada camino indica su ventaja y su costo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-3))

1. **Réplica de lectura** (*read replica*): una copia de la base que se mantiene sincronizada y solo acepta lecturas. Los informes pesados corren ahí. PostgreSQL, por ejemplo, llama a esa capacidad *hot standby*: un servidor en espera que ejecuta consultas de solo lectura mientras reproduce los cambios del principal; su documentación avisa que los datos de la réplica llegan con un pequeño retraso. Para un informe de ayer no importa; para «cuántos pedidos van en esta hora», sí.
2. **Extracción** (*extract*): un programa pide los datos por la API o por un archivo y los guarda en otro lugar. Es lo que haces en la práctica de abajo. Es barata y sirve para análisis puntuales, pero cada extracción es una copia: envejece desde el momento en que se hace y, si lleva datos de personas, trae consigo sus obligaciones de privacidad ([«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/)).
3. **Almacén de datos** (*data warehouse*): una base separada y organizada para preguntar, que recibe datos de varios sistemas, los limpia y guarda su historia. Es lo que hace falta cuando las preguntas cruzan sistemas («¿qué vendedor trajo la oportunidad del CRM que terminó en este pedido?») o necesitan años de historia. Se estudia a fondo en [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html).

Cuándo pasar de una puerta a otra es una decisión de costo y de necesidad: con 32 empleados y 697 pedidos en cinco meses, a Muebles del Roble le alcanza con informes dentro del ERP y alguna extracción. Un operador de internet con cientos de miles de facturas al mes o una cadena con tiendas en tres ciudades llegan antes al almacén.

*Diagrama: **El camino de la extracción por API, con las cifras reales.** Dos participantes: el programa del analista y la API del ERP, con el usuario de Amalia. Uno y dos: pide las facturas y recibe 902. Tres y cuatro: pide las líneas y recibe 1.478. Después, ya en el programa, seis pasos: sin filtros suma 488.303,62; sin facturas de proveedor, 322.277,00; solo confirmadas o pagadas, 322.277,00 (no quita nada); sin saldos iniciales, 303.897,00; facturas de cliente 302.655,00 menos notas de crédito 1.242,00, da 301.413,00. A la derecha, las dos fases: extraer y filtrar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-6))

### Práctica (en la terminal): Extrae las facturas por la API REST y arma las ventas por producto y mes

Vas a hacer lo que hace un analista que no tiene acceso a la base: pedir las facturas y sus líneas a la API del ERP (al estilo de la de ERPNext) y armar la tabla con `pandas`. El diagrama de arriba muestra el camino. Necesitas el proyecto con su entorno virtual y la base creada. Abre **dos terminales** en la carpeta `erp-ejemplo`, con el entorno virtual activado. En la primera deja corriendo la API (se detiene con Ctrl+C):

```
python -m api.servidor
```

En la segunda corre el programa, que usa el usuario `acifuentes` (Amalia, solo la empresa Muebles del Roble) y está en `cap10/ventas_por_producto_y_mes.py`:

```
python -m cap10.ventas_por_producto_y_mes
```

La salida debe ser parecida a esta (el programa quita un grupo de filas en cada paso):

```
facturas leídas: 902; líneas leídas: 1478; líneas con su factura: 1478

sin filtros (todo lo que devuelve la API)                        488,303.62
sin facturas de proveedor (son compras, no ventas)               322,277.00
solo estados que cuentan: confirmada o pagada                    322,277.00
sin saldos iniciales (vienen de antes del ERP)                   303,897.00
  de ese total, facturas de cliente                              302,655.00
  de ese total, notas de crédito (se RESTAN, no se suman)          1,242.00
ventas netas = facturas de cliente - notas de crédito            301,413.00
```

1. Mira cuánto quita cada filtro y escribe la cuenta: 488.303,62 − 322.277,00 son las facturas de proveedor.
2. Abre `cap10/ventas_por_producto_y_mes.py` y comenta el filtro de saldos iniciales (la línea 46, la de `es_saldo_inicial`): el total sube de nuevo.
3. Mira la tabla final de productos por mes: el «Total» de cada mes debe coincidir con las ventas de `python -m erp.resumen` (42.463, 47.680, 67.254, 78.315 y 65.701).

**Qué observar:** el total «sin filtros» es una cifra que nadie debería usar. Faltan tres filtros: los **tipos** (las facturas de proveedor son compras y las notas de crédito **restan**: sumarlas como ventas es contarlas dos veces con el signo contrario), los **saldos iniciales** (documentos de antes del ERP) y los **estados**. El filtro de estados no quita nada en esta base porque la simulación no deja borradores; en un ERP vivo sí los hay y hay que quitarlos. Las 1.478 líneas que llegan se unen todas con una de las 902 facturas, porque la API le muestra a Amalia solo su empresa. La API REST y su paginación se estudian en [«Backend y APIs»](https://aaramirez.github.io/backend/13-rest-de-verdad.html).

## Un indicador, una definición: por qué ventas y contabilidad dicen números distintos

Volvamos a octubre. Los tres números del principio eran correctos porque cada uno usa **otra definición** de «ventas»:

*Diagrama: **Cinco maneras de contar las ventas de octubre de 2026, en US$ sin impuesto.** Cinco barras horizontales. Pedidos confirmados por fecha del pedido: 68.826,00 (lo que ventas prometió). Mercancía entregada por fecha de entrega: 73.368,00 (lo que salió del almacén). Facturas por fecha de factura: 78.343,00 (lo que se cobró en papel). Notas de crédito del mes: 28,00 (lo que se devolvió). Ventas netas, facturas menos notas: 78.315,00 (lo que dice la contabilidad). A la derecha de cada barra, la regla: qué documento, qué estados, qué fecha. La diferencia entre la primera y la última, 9.489,00, no es un error: es la distancia entre prometer, entregar y facturar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-4))

Cada definición responde una pregunta distinta y legítima:

- **Pedidos confirmados** (por la fecha del pedido): *«¿cuánto logró vender la tienda?»*. Es el indicador de ventas y de comisiones.
- **Entregado** (por la fecha de la entrega): *«¿cuánto salió del almacén?»*. Es el indicador del almacén y de la logística.
- **Facturado** (por la fecha de la factura): *«¿cuánto se facturó?»*. Es el indicador de impuestos y de cobranza.
- **Ventas netas** (facturado menos notas de crédito): *«¿cuánto ingresó para la contabilidad?»*. Es el número de los estados financieros.

Las diferencias tienen causas concretas y nombres propios. En septiembre los pedidos (80.306) pasan por mucho a lo facturado (67.254): el pedido de Constructora Altamira por 15.000, confirmado el 21 de septiembre, se factura por hitos en **tres** facturas (4.500 el 21-09, 6.000 el 24-10 y 4.500 el 17-11), y el ERP lo cuenta como «vendido» el día que se confirmó y como «facturado» en tres meses distintos. En noviembre ocurre lo contrario: los pedidos (50.498) quedan debajo de lo facturado (66.241) porque 11.090 son facturas de proyectos (entre ellas el último hito de Altamira) y, de los 55.151 facturados por pedido, 5.108 eran pedidos de octubre. Las notas de crédito (674 en agosto, 28 en octubre, 540 en noviembre) explican las pequeñas diferencias entre el facturado y las ventas netas.

*Esta sección tiene código; si no programas, lee la tabla y las dos reglas de abajo, y salta al laboratorio.* El programa de esta lección, `cap10/cinco_numeros.py`, cuenta cada cosa por **su** fecha: el pedido por la del pedido, la mercancía por la de su entrega y la factura por la de su factura.

> **Laboratorio interactivo: Cinco números de ventas**
>
> Elige un mes (o el total de julio a noviembre) y compara cinco definiciones de «ventas»: pedidos confirmados, mercancía entregada, facturado, notas de crédito y ventas netas. Escoge una como la oficial y mira cuánto se aleja de las otras cuatro, y cuáles son las causas concretas de cada diferencia en ese mes.
>
> Datos de Muebles del Roble S.A. (US$, sin impuesto), calculados por `cap10/cinco_numeros.py`. Cada cifra usa su propia fecha: el pedido, la entrega y la factura. La mercancía entregada no incluye servicios (no salen del almacén). El pedido de Muebles del Roble Sur es de otra empresa y otra moneda, y no entra.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-lab-2

### Práctica (en la terminal): Cinco números de ventas, mes por mes

Vas a calcular las cinco definiciones directamente de la base, sin API, con el mismo programa que alimenta el laboratorio. Necesitas el proyecto con su entorno virtual y la base creada. El programa está en `cap10/cinco_numeros.py`.

```
python -m cap10.cinco_numeros
```

La salida debe ser esta:

```
           pedidos  entregado  facturado    notas      netas
mes                                                         
2026-07  44,413.00  41,863.00  42,463.00     0.00  42,463.00
2026-08  46,777.00  47,704.00  48,354.00   674.00  47,680.00
2026-09  80,306.00  62,054.00  67,254.00     0.00  67,254.00
2026-10  68,826.00  73,368.00  78,343.00    28.00  78,315.00
2026-11  50,498.00  62,126.00  66,241.00   540.00  65,701.00
total   290,820.00 287,115.00 302,655.00 1,242.00 301,413.00
```

1. Compara la columna `netas` con las ventas por mes de `python -m erp.resumen`: coinciden.
2. Busca el mes en que `pedidos` supera más a `netas` y el mes en que lo supera menos.
3. Abre `cap10/cinco_numeros.py`, cambia `t.fecha_hecha` por `t.fecha` en la consulta `ENTREGADO` (la fecha en que se creó la entrega, no la de cuando salió la mercancía) y vuelve a correrlo: la columna `entregado` cambia de mes.

**Qué observar:** los **totales** de pedidos (290.820) y de netas (301.413) difieren en 10.593,00 sin que nadie se haya equivocado, y la diferencia tiene cuatro piezas exactas: 290.820 − 15.455 de pedidos que siguen abiertos (el de Constructora Altamira por 15.000, que se factura por hitos del proyecto, y 455 del 30 de noviembre) + 27.290 de facturas de los once proyectos (no pasan por el pedido) − 1.242 de notas de crédito = 301.413. Un indicador de ventas sin su definición (documento, estados, fecha) es una cifra, no un dato.

La solución no es elegir «la correcta», sino **escribir una definición y usar una sola por indicador**. Una definición completa responde cuatro preguntas:

1. **¿Qué documento?** (pedido, entrega, factura, asiento).
2. **¿Qué estados cuentan?** (¿entra el borrador?, ¿el bloqueado por crédito?, ¿el cancelado?, ¿las notas de crédito restan?).
3. **¿Qué fecha manda?** (la del documento, la de su confirmación, la de su pago).
4. **¿Qué empresa y qué moneda?** (Muebles del Roble en dólares no se suma con Muebles del Roble Sur en pesos).

Esa tarjeta, escrita y firmada por quien dirige el área, vale más que cualquier tablero.

> **Un caso real.** Un operador de internet de la región tenía tres cifras de «clientes activos» en la misma reunión mensual: la de ventas (contratos firmados), la de la red (servicios que funcionan) y la de facturación (clientes con factura del mes). Durante meses cada área defendió la suya. Cuando por fin escribieron una definición, las tres resultaron correctas para su pregunta y ninguna servía como cifra de la empresa. Acordaron un solo nombre para cada una («contratos», «servicios activos», «clientes facturados») y un cuarto, «clientes activos», definido como el cliente con al menos un servicio activo y su última factura pagada o vigente. La discusión dejó de ser sobre quién tenía la razón.

> **En la práctica.** Los grandes ERP resuelven esto con las mismas armas que `erp-ejemplo`, a otra escala. En **Odoo**, los informes se arman sobre modelos con estados y las vistas de pivote y gráfico agregan los mismos datos que se ven en la lista; en **ERPNext**, los informes aceptan filtros de empresa, rango de fechas y dimensiones contables, y un informe a la medida se escribe como consulta o como script del servidor. En **SAP S/4HANA**, **Oracle**, **Microsoft Dynamics 365** y **NetSuite**, los tableros y los informes estándar son parte del producto y, para analítica pesada, se conecta además un almacén de datos. La definición de cada indicador sigue siendo del negocio, no del software.

Lo que te llevas: **un reporte es una consulta sobre documentos con estado; definir qué estados cuentan es la mitad del indicador.**

### Pruébate

- **Casimiro cuenta US$73.368 y Amalia US$78.315 como ventas de octubre. ¿Alguno está equivocado?**
  Respuesta: No. Casimiro cuenta la mercancía por la fecha de su entrega y Amalia las facturas menos notas de crédito por la fecha de la factura. Son dos definiciones válidas de dos preguntas distintas.
- **¿Por qué la suma por dimensión analítica (302.655,00) no coincide con la contabilidad (301.413,00)?**
  Respuesta: Porque las notas de crédito, que restan 1.242,00 en la cuenta de devoluciones, no llevan dimensión. El informe analítico debe decir qué hace con lo que no tiene etiqueta.
- **Mueves el pivote de «canal por mes» a «categoría por mes». ¿Qué debe pasar con el total general?**
  Respuesta: Nada: el total no cambia al reordenar dimensiones. Si cambia, el error está en los datos o en los filtros.
- **¿Por qué una extracción sin filtros de las facturas no sirve como «las ventas»?**
  Respuesta: Mezcla facturas de proveedor (compras), notas de crédito (que restan), saldos iniciales (de antes del ERP) y, en un ERP vivo, borradores y canceladas.
- **Lorena, vendedora, ve por el ERP solo sus pedidos. ¿Por qué un informe con SQL directo le muestra los de toda la empresa?**
  Respuesta: Porque el SQL directo no pasa por el ORM y no aplica las reglas por registro del usuario; la empresa sí se filtra, pero a mano, en la consulta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre un sistema **OLTP** y uno **OLAP**?
   Pista: busca «OLTP vs OLAP».
2. ¿Qué es un **esquema en estrella** (*star schema*) y qué son una tabla de hechos y una tabla de dimensiones?
   Pista: busca «star schema fact table dimension table».
3. ¿Qué es la **captura de cambios de datos** (*change data capture*, CDC) y cómo evita extraer toda la tabla cada vez?
   Pista: busca «change data capture».
4. ¿Qué es una **dimensión de cambio lento** (*slowly changing dimension*)? Piensa en un cliente que cambia de ciudad: ¿a qué ciudad pertenecen sus ventas de hace un año?
   Pista: busca «slowly changing dimension type 2».

### Para saber más

- [Contabilidad analítica en Odoo 19: planes, cuentas y distribución (inglés)](https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/analytic_accounting.html) · referencia
- [Arquitectura de las vistas de Odoo 19, con las de pivote y gráfico (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_architectures.html) · referencia
- [Informes QWeb de Odoo 19: plantillas y formato de papel (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/reports.html) · referencia
- [Dimensiones contables en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/accounting-dimensions) · referencia
- [Formatos de impresión en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/print-format) · referencia
- [PostgreSQL: servidor en espera para lecturas (hot standby) (inglés)](https://www.postgresql.org/docs/current/hot-standby.html) · referencia
- [pandas.pivot_table (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.pivot_table.html) · referencia
- [«El almacén de datos», curso Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html) · lectura
