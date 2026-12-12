---
titulo: "De las hojas sueltas al sistema único: qué es un ERP"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De las hojas sueltas al sistema único: qué es un ERP

*Muebles del Roble llevó durante años sus ventas, su almacén y su contabilidad en tres hojas de cálculo que nunca coincidían. Este capítulo cuenta qué es un ERP, de dónde viene, qué módulos tiene, qué no es y cómo se ve el mercado, y deja instalado en tu computadora el pequeño ERP con el que practicarás todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html.

Teodoro Arce, el fundador de **Muebles del Roble**, abrió la empresa en 2009 con un banco de carpintero y una libreta. En 2026 tiene 32 empleados, una tienda, un almacén, un taller, una cuadrilla que instala cocinas a domicilio y una tienda en línea. Y tiene un problema que no se ve desde afuera: cuando le pregunta a tres personas cuántas sillas se vendieron en el primer semestre, recibe tres respuestas. Este capítulo explica por qué pasa eso y qué es un **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa), el tipo de sistema que Teodoro decidió comprar. Al final instalas en tu computadora el ERP pequeño del curso, `erp-ejemplo`, que usaremos capítulo tras capítulo.

## La empresa como una cocina con un solo pizarrón

Imagina un restaurante con tres cocineros que no se hablan. Uno anota en su cuaderno los platos que salen, otro anota en el suyo lo que gasta de la despensa y el tercero, al final del día, copia los dos a un libro de cuentas. Si un plato sale dos veces, o si el segundo cocinero olvida anotar el aceite, los tres cuadernos dicen cosas distintas y nadie sabe cuál es la verdad. La solución no es un cocinero más cuidadoso: es **un solo pizarrón** donde cada cosa se anota una vez y todos la leen.

> **Imagínalo así.** Una cocina con un solo pizarrón. Cuando sale un plato, alguien lo tacha de la lista de pedidos, y esa misma marca le dice al de la despensa que bajó el aceite y al de la caja que hay que cobrar. Nadie copia nada: el pizarrón es el único lugar donde existe el pedido. Un ERP es ese pizarrón para toda la empresa.

Así vivió Muebles del Roble hasta el 30 de junio de 2026. La tienda llevaba una **hoja de cálculo** de ventas, el almacén otra con sus entradas y salidas, y la contabilidad una tercera con los totales de cada mes. Cada hoja era razonable por separado. Juntas no cuadraban, y no por descuido de nadie: cada vez que una venta pasaba de un departamento a otro, alguien tenía que **copiarla a mano**, y cada copia es una oportunidad de olvidar, de equivocarse al teclear o de copiar una versión que ya cambió.

*Diagrama: **Tres hojas contra una base de datos.** A la izquierda, las tres hojas de Muebles del Roble: ventas, almacén y contabilidad, cada una con su dueño (Abigail, Casimiro y Amalia) y unidas por flechas punteadas que dicen «copiar a mano». Cada hoja guarda su propio total: ventas dice 143 sillas, el almacén anota 135 salidas y contabilidad suma otro valor por mes. A la derecha, los mismos tres equipos leen y escriben en una sola base de datos, donde un dato nace una vez y todos lo ven igual.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-1))

Los números de las hojas reales del ejemplo lo muestran. La hoja de ventas del primer semestre dice que se vendieron **143 sillas**; la del almacén anota **135 salidas** de sillas, ocho menos. En enero, ventas suma US$37.331,00 y contabilidad registra US$38.812,72, y en junio US$27.782,00 contra US$27.087,81. En todo el semestre, la hoja de ventas suma US$158.650,00 y la de contabilidad US$160.934,21. Ninguna de las dos tiene necesariamente la razón: lo que falta es **un lugar único** donde mirar. El primer laboratorio te deja probarlo con una venta inventada.

> **Laboratorio interactivo: Tres hojas sueltas contra un ERP**
>
> Una venta inventada de sillas Roble. A la izquierda, tecléala hoja por hoja, como se hacía antes del 1 de julio de 2026, y mira cuántas copias del dato existen y cuáles quedan desactualizadas (con un error de dedo opcional en el almacén). A la derecha, confírmala una sola vez en el ERP y mira cómo las tres áreas leen el mismo registro.
>
> La venta es **inventada para este laboratorio**: un cliente de la tienda compra sillas (`MUE-001`) a US$85,00 más IVA del 15 %. Las cifras de partida sí son las reales de las hojas de Muebles del Roble de enero a junio de 2026 (`hojas/` en `erp-ejemplo`): la hoja de ventas dice 143 sillas vendidas en el semestre, el almacén anota 135 salidas, y en junio la hoja de ventas suma US$27.782,00 contra US$27.087,81 de contabilidad. Antes de que anotes nada, las hojas ya no cuadraban.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-lab-1

*En otra empresa pasa lo mismo:* una distribuidora de alimentos con una hoja de pedidos, otra de bodega y otra de cobranza; un operador de internet con la lista de instalaciones en una hoja y la facturación en otra; una clínica con la agenda de citas, el inventario de medicamentos y los cobros en tres sitios. La falla no está en la hoja de cálculo, que es una herramienta excelente: está en que **el mismo hecho vive en varios lugares**.

## De MRP a MRP II y a ERP: la historia

El ERP no se inventó de golpe: nació en las fábricas y fue creciendo hacia el resto de la empresa. Conviene conocer los pasos porque explican por qué un ERP todavía se parece a una fábrica, incluso cuando lo usa un hotel.

- **MRP** (*Material Requirements Planning*, planificación de requerimientos de materiales). A mediados de los años sesenta, Joseph Orlicky, con computadores de IBM, formalizó una idea simple: si sé qué muebles voy a fabricar, qué lleva cada uno y cuánto tengo en el almacén, puedo **calcular** qué materiales comprar y cuándo. Su libro *Material Requirements Planning* (1975) la dejó escrita. El capítulo 6 muestra ese cálculo con las mesas de Muebles del Roble.
- **MRP II** (*Manufacturing Resource Planning*, planificación de recursos de manufactura). Oliver Wight, a comienzos de los años ochenta (su libro *MRP II: Unlocking America's Productivity Potential* es de 1981), amplió el MRP: además de los materiales, planifica la capacidad de las máquinas y las personas, y conecta el plan con el dinero.
- **ERP.** En 1990 la firma de análisis Gartner usó la sigla *ERP* para describir lo que venía después del MRP II: ya no solo la fábrica, sino también las finanzas, las compras, las ventas y las personas, todo sobre una base de datos común. SAP (empresa alemana de software, cuyo nombre empezó como *Systeme, Anwendungen und Produkte*, «sistemas, aplicaciones y productos»), que existe desde 1972, lanzó R/2 en 1979 para computadores centrales y R/3 en 1992, con la arquitectura de cliente y servidor.
- **Nube.** Desde finales de los noventa el ERP empezó a venderse como servicio por internet: NetSuite nació en 1998 y fue de las primeras empresas de aplicaciones de negocio en la nube. SAP presentó S/4HANA en 2015, y Microsoft reunió sus productos en Dynamics 365 en 2016.

*Diagrama: **De la fábrica a la nube, 1964 a 2026.** Una línea de tiempo con tres franjas de color: fábricas (MRP y MRP II, hasta 1990), ERP en servidores (de 1990 a 2005) y del servidor a la nube (de 2005 en adelante). Arriba y abajo de la línea están los hitos: 1964 MRP de Orlicky con IBM; 1979 SAP R/2; a comienzos de los ochenta, MRP II de Oliver Wight; 1990 Gartner acuña el término ERP; 1992 SAP R/3; 1998 NetSuite; 2005 Oracle compra PeopleSoft y nace TinyERP; 2008 ERPNext; 2015 SAP S/4HANA; 2016 Dynamics 365 y la compra de NetSuite por Oracle.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-2))

Entre medias hubo compras que reordenaron el mercado: PeopleSoft compró a J.D. Edwards en 2003 y Oracle compró a PeopleSoft en 2005; Microsoft se hizo con Great Plains y Navision a comienzos de los años 2000, y Oracle compró NetSuite en 2016. También nacieron alternativas abiertas: **Odoo** empezó en 2005 como TinyERP, se llamó OpenERP desde 2008 y Odoo desde 2014, y **ERPNext** salió en 2008 de la empresa india Frappe. Una advertencia sobre las fechas: salen de fuentes públicas (Wikipedia y la documentación de cada producto, que enlazamos al final) y conviene confirmarlas en la página oficial antes de citarlas en un documento formal.

## Los módulos de un ERP y lo que no es un ERP

Un ERP se arma con **módulos** (*modules*): piezas que cubren una función de la empresa y que comparten la misma base de datos. Los de Muebles del Roble son los de casi cualquier ERP:

| Módulo | Qué lleva | Capítulo |
|---|---|---|
| Datos maestros | productos, clientes, proveedores, plan de cuentas | 2 |
| Ventas | cotizaciones, pedidos, entregas, facturas, cobros | 3 |
| Compras | solicitudes, órdenes de compra, recepciones | 4 |
| Inventario | movimientos, ubicaciones, lotes, valor del almacén | 5 |
| Manufactura | listas de materiales, órdenes de producción, MRP | 6 |
| Proyectos | tareas, partes de horas, facturación por avance | 7 |
| Nómina | empleados, recibos, asiento y archivo de pago | 8 |
| Contabilidad | asientos, impuestos, factura electrónica | 9 |
| Reportes | informes y analítica | 10 |

Lo importante no es la lista sino lo que une a los módulos: **no son programas separados que se mandan archivos**, son partes de uno solo que leen y escriben las mismas tablas. Por eso el pedido de ventas puede mover el inventario y dejar un asiento sin que ningún humano copie nada.

Igual de importante es saber qué **no** es un ERP, porque en una empresa grande conviven varios sistemas y se confunden fácilmente:

- **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente): conoce a la persona y su historia antes de que compre: prospectos, oportunidades, atención. El ERP recibe el pedido ya ganado. Está en el curso [«CRM»](https://aaramirez.github.io/sistemas-crm/), y el paso del pedido de uno a otro, en [«De la venta a la activación»](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html).
- **BSS** (*Business Support Systems*, sistemas de soporte del negocio): la facturación recurrente de un operador de telecomunicaciones, con millones de cobros pequeños cada mes. Un ERP puede llevar suscripciones, pero no está hecho para ese volumen ([«Facturación»](https://aaramirez.github.io/bss/07-facturacion.html) en el curso de BSS).
- **Punto de venta** (*point of sale*, POS) y tienda en línea: la caja y el carrito, donde la venta se hace en segundos. Alimentan al ERP con ventas y existencias ([«Puntos de venta»](https://aaramirez.github.io/puntos-de-venta/temario.html), en preparación).
- **WMS** (*Warehouse Management System*, sistema de gestión de almacén): el ERP sabe que hay 7 sillas en el almacén; un WMS sabe en qué pasillo, estante y nivel, y dirige al montacargas. El capítulo 5 explica cuándo el ERP ya no alcanza.

*Diagrama: **El ERP y sus vecinos.** En el centro, una caja con los módulos de Muebles del Roble sobre una base de datos común: ventas, compras, inventario, manufactura, proyectos, nómina, contabilidad y reportes. A los lados, cuatro sistemas que **no son** el ERP: el CRM (entrega el pedido ganado), el punto de venta y la tienda en línea (mandan ventas y reciben existencias), el WMS (detalla los movimientos del almacén) y el BSS de un operador (factura servicios recurrentes). Más abajo, el fisco (recibe la factura electrónica) y el banco (recibe pagos y devuelve el extracto).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-3))

## Una sola base de datos, un solo documento que pasa de mano en mano

La idea que lo explica todo cabe en una frase: **un dato nace una vez**. Cuando la tienda confirma el pedido de un cliente, el ERP no manda un aviso al almacén: **crea la entrega** en la misma base de datos, y el almacén la ve porque mira la misma tabla. Cuando el almacén entrega, la factura puede salir de lo entregado, y cuando se factura, el asiento contable nace de la factura. Cada paso toma el **documento** anterior y lo transforma en el siguiente, con su número, su estado y su dueño.

Los números de los documentos llevan un prefijo que dice qué son: **PV** (pedido de venta), **ENT** (entrega), **FAC** (factura) y **PAG** (pago o cobro), seguido del año y de un consecutivo.

*Diagrama: **Un pedido pasa de mano en mano.** Cuatro documentos en fila, con sus números reales de Muebles del Roble: el pedido de venta PV/2026/0477 (tienda), la entrega ENT/2026/0476 (almacén), la factura FAC/2026/0478 y el cobro PAG/2026/0536 (finanzas). Las flechas entre ellos dicen la acción que hace nacer al siguiente: confirmar, entregar, facturar. Debajo, una sola base de datos en la que se guardan los cuatro, enlazados entre sí.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-4))

Los números de la figura son los del caso de Benjamín Escalante, un cliente que compró 10 sillas en octubre de 2026 (el pedido lo tomó Lorena Mora, vendedora de la tienda que dirige Abigail); el capítulo 3 lo sigue paso a paso. Lo que importa aquí es que el **mismo pedido** aparece, con distinto rostro, en la pantalla de cada departamento, y que ninguno tiene su propia copia. El segundo laboratorio recorre ese viaje.

> **Laboratorio interactivo: El viaje de un pedido**
>
> Elige un departamento (tienda, almacén, taller, compras, finanzas, gerencia) y mira qué documento recibe, qué hace con él, a quién se lo pasa y qué ve del pedido. Alterna entre «hojas sueltas» y «ERP» para comparar la misma tarea en los dos mundos.
>
> El recorrido sigue el pedido real de **Benjamín Escalante** en `erp-ejemplo` (PV/2026/0477, 10 sillas, 14-10-2026): el almacén tenía solo 7, el taller entregó 10 sillas terminadas el 17-10 y el resto salió el 19-10. Lo que cada departamento hace con las hojas es la descripción de cómo trabajaba Muebles del Roble antes de julio de 2026; lo del compras es el caso general (cuando el taller gasta madera), no de este pedido.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-lab-2

Esa base de datos no es mágica: es una **base de datos relacional** (*relational database*), la misma tecnología que usa casi cualquier sistema de negocio, con tablas enlazadas por identificadores. Cómo se diseñan esas tablas está en el curso [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/); aquí basta con saber que el pedido, la entrega y la factura son **filas** de tablas distintas que se apuntan entre sí.

## El mercado: SAP, Oracle, Microsoft, NetSuite, Odoo y ERPNext

Un ERP se compra, se alquila o se descarga, y casi todos los productos tienen una misma estructura de módulos con diferencias de tamaño, precio y manera de adaptarlos. Estos seis aparecen en el curso solo como **ejemplos del mercado**, junto a muchos otros:

| Producto | Fabricante | Modelo | Para quién se suele usar |
|---|---|---|---|
| SAP S/4HANA | SAP | propietario; nube o instalado en la empresa | grandes empresas y grupos multinacionales |
| Oracle (Fusion Cloud ERP, JD Edwards, PeopleSoft) | Oracle | propietario; nube o instalado | grandes y medianas |
| Microsoft Dynamics 365 (Business Central, Finance) | Microsoft | propietario; nube | medianas y grandes, sobre todo en el mundo Microsoft |
| NetSuite | Oracle | propietario; nube | medianas y en crecimiento |
| Odoo | Odoo S.A. | núcleo abierto (Community) y versión comercial (Enterprise); nube o propio | pequeñas y medianas |
| ERPNext | Frappe | abierto; nube propia o instalado | pequeñas y medianas |

Los precios y las versiones cambian cada año, por eso este curso no los cita: la fuente de verdad es la página de cada producto. A la fecha de este curso, Odoo documenta varias versiones activas y ERPNext publica sus versiones en GitHub. Para saber qué tan grande es cada uno, y qué cubre sin programar, hay un capítulo entero, el [15](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html).

> **En la práctica.** Casi todos estos productos cubren lo mismo (ventas, compras, inventario, contabilidad) y se diferencian por **cómo se adaptan** y **quién los sostiene**. SAP y Oracle se implantan con equipos especializados y se personalizan con herramientas propias. Dynamics 365 se integra con las demás herramientas de Microsoft. Odoo y ERPNext se pueden descargar y modificar porque su código es abierto, y por eso son buenos para aprender cómo funciona un ERP por dentro.

## Código abierto, licencia y nube: qué cambia

Hay dos preguntas independientes que a veces se mezclan: **quién puede ver y cambiar el código** y **dónde corre el sistema**.

- **Código abierto** (*open source*) quiere decir que el código se puede leer, y que una licencia dice qué se puede hacer con él. El núcleo de **Odoo Community** se publica bajo la licencia **LGPLv3** (*GNU Lesser General Public License*, licencia pública general menor de GNU), que permite usarlo y construir módulos propios; la versión **Enterprise** de Odoo agrega funciones con licencia comercial. **ERPNext** se publica bajo **GPLv3** (*GNU General Public License*), una licencia que obliga a publicar bajo la misma licencia lo que se derive del código que se distribuya. Para quien **programa**, lo abierto permite leer cómo funciona algo y hacerle cambios. Para quien **usa**, lo que cambia es el costo de licencia y quién puede ayudarle, no la calidad.
- **Nube** (*cloud*) o **SaaS** (*Software as a Service*, software como servicio) significa que el proveedor lo ejecuta en sus servidores y se paga una suscripción. Lo contrario es instalarlo en servidores propios (*on-premises*). Una empresa pequeña suele elegir la nube porque no tiene quien mantenga servidores; una con reglas estrictas sobre sus datos puede preferir instalarlo ella.

Las dos preguntas se combinan: hay ERP abierto en la nube (Odoo y ERPNext tienen servicio alojado) y ERP propietario instalado en servidores propios. Lo que **cambia para quien lo usa** son tres cosas concretas: cada cuánto se actualiza el sistema (en la nube lo decide el proveedor), cuánto se puede personalizar (más cerca del código, más libertad y más costo de mantenimiento, tema del capítulo 13) y dónde viven los datos de la empresa (tema de [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/)).

## Muebles del Roble y sus hojas de cálculo: el ejemplo del curso

**Muebles del Roble S.A.** es un fabricante ficticio de muebles de madera, fundado en 2009 por Teodoro, un carpintero. Tiene una tienda con sala de exhibición, un almacén, un taller con dos centros de trabajo (**Corte y armado** y **Lijado y barniz**), una cuadrilla que instala cocinas a domicilio y una tienda en línea. Factura en dólares (USD) con un impuesto al valor agregado (**IVA**) del 15 %, inventado para el curso. Las personas que la mueven son diez:

| Quién | Qué hace |
|---|---|
| Teodoro Arce | fundador y gerente general; decide comprar el ERP |
| Amalia Cifuentes | administración y finanzas: contabilidad, impuestos, cierre |
| Abigail Cordero | jefa de la tienda y de ventas |
| Yolanda Peralta | compradora |
| Casimiro Zúñiga | jefe del almacén |
| Fermín Maldonado | jefe del taller |
| Wilmer Bustamante | jefe de la cuadrilla de instalación |
| Fabiola Escobar | recursos humanos y nómina |
| Hernán Villalobos | administrador y desarrollador del ERP |
| Trinidad Ugalde | consultora funcional del socio implantador, Implanta Consultores |

Hasta el 30 de junio de 2026 todo vivía en hojas. El **miércoles 1 de julio de 2026** la empresa empezó a usar su ERP, con los saldos iniciales cargados al 30 de junio. El curso cuenta el sistema ya funcionando (capítulos 1 a 14) y el [capítulo 16](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html) reconstruye cómo se hizo la migración. Los datos de los capítulos llegan hasta el **lunes 30 de noviembre de 2026**.

Y hay algo que hace el curso distinto de uno que solo mire pantallas: **el ERP de Muebles del Roble existe**. Es `erp-ejemplo`, un ERP pequeño escrito en **Python** (un lenguaje de programación) y **SQLite** (una base de datos que vive en un solo archivo), cuya arquitectura imita la de Odoo: modelos que se heredan entre módulos, un **ORM** (*Object-Relational Mapping*, el traductor entre objetos de Python y tablas), permisos por registro. Corre en tu computadora, sin Docker y sin cuentas, y trae toda la historia de la empresa de julio a noviembre de 2026: 69 productos, 171 clientes, 15 proveedores, 697 pedidos de venta, 175 órdenes de compra y 48 órdenes de producción. Cada asiento y cada movimiento de inventario **nació de una operación**, no se escribió a mano: la simulación llamó a los mismos métodos que usarías tú (confirmar, entregar, facturar, cobrar). Por eso `erp-ejemplo` sirve para mirar un ERP por dentro. Las hojas viejas también están, en `hojas/`, para el «antes» (ventas, almacén y contabilidad de enero a junio, más la lista de clientes con duplicados y el catálogo con errores del capítulo 2).

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El código del proyecto está en `nucleo/` (el marco: ORM, módulos, permisos), `modulos/` (el negocio), `datos/` (los maestros y la simulación) y `api/`, `servicios/` e `integraciones/` (la **API**, *Application Programming Interface*, es la puerta por la que un programa le habla a otro; y los simuladores del fisco, el banco y la tienda en línea). El `README.md` del proyecto manda: si algún capítulo y él difieren, vale el README. En cada módulo, un archivo `__manifiesto__.py` dice de quién depende:

```
{
    "nombre": "ventas",
    "version": "1.0",
    "depende": ["inventario"],
    "seguridad": ["seguridad/acceso.csv", "seguridad/reglas.csv"],
    "vistas": ["vistas/pedido.xml"],
}
```

*Diagrama: **Las dependencias de los módulos de `erp-ejemplo`.** De izquierda a derecha: `base_roble` (sin dependencias), `producto`, `contabilidad` (que también depende de `base_roble`, flecha punteada), y de ella cuelgan `inventario`, `nomina` y las localizaciones `l10n_ejemplo` y `l10n_co_simple`. De `inventario` cuelgan `ventas` y `compras`; `manufactura` depende de las dos, y `proyectos` de `ventas` y `nomina`. `reportes` lee de cinco módulos por un colector (líneas punteadas) y por eso instalarlo trae diez.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-5))

### Práctica (en la terminal): Instala erp-ejemplo, crea la base de Muebles del Roble y lista sus módulos

Necesitas Python 3.11 o más nuevo. Descarga [`erp-ejemplo.zip`](https://aaramirez.github.io/sistemas-erp/erp-ejemplo.zip), descomprímelo y abre una terminal dentro de la carpeta `erp-ejemplo`. Primero el entorno virtual y los paquetes (`fastapi`, `uvicorn`, `httpx`, `pandas`, `pytest`; nada más):

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Después, con el entorno activado, crea la base (tarda unos diez segundos) y mira sus cifras y sus módulos:

```
python -m erp.iniciar
python -m erp.resumen
python -m erp.modulos
python -m cap01.dependencias manufactura
```

Para ver qué se instala solo, crea una base **vacía** aparte (en `vacia.db`) y pide solo un módulo:

```
# Windows (PowerShell)
$env:ERP_DB = "vacia.db"
python -m erp.instalar manufactura
python -m erp.modulos
Remove-Item Env:ERP_DB

# macOS y Linux
ERP_DB=vacia.db python -m erp.instalar manufactura
ERP_DB=vacia.db python -m erp.modulos
```

1. Con `erp.resumen`, anota cuántos productos, clientes y pedidos de venta tiene la base y cuánto vendió Muebles del Roble en octubre de 2026.
2. Con `erp.modulos`, anota qué módulos hay y de cuáles depende cada uno.
3. En la base vacía, pediste **un** módulo (`manufactura`). Mira la línea «Instalados ahora» y la segunda tabla.

**Qué observar:** al pedir `manufactura`, el sistema instaló siete módulos y no uno: `base_roble`, `producto`, `contabilidad`, `inventario`, `ventas`, `compras` y `manufactura`, en ese orden, porque cada uno necesita a los anteriores. Quedaron como «disponible» las localizaciones, la nómina, los proyectos y los reportes, que nadie pidió. En la base completa, `erp.resumen` muestra 69 productos, 171 clientes, 697 pedidos de venta y ventas de US$78.315,00 en octubre (sin impuesto, con un margen de 48,2 %). Si tus cifras difieren, el proyecto cambió: manda lo que imprime `erp.resumen`.

Las respuestas de la práctica y un pequeño programa para ver las dependencias de cualquier módulo están en `cap01/` (con su `README.md`).

Lo que te llevas: **un ERP no es un programa por departamento: es una base de datos compartida donde cada documento nace una vez y todos lo ven.**

### Pruébate

- **La hoja de ventas dice 143 sillas vendidas y la del almacén anota 135 salidas. ¿Cuál es la verdad?**
  Respuesta: Ninguna se puede dar por verdadera sin revisar: cada hoja la teclea una persona distinta y el dato vive copiado en varios sitios. Un ERP evita la pregunta porque la venta, la entrega y el asiento salen del mismo registro.
- **¿Por qué un ERP todavía se parece a una fábrica aunque lo use un hotel?**
  Respuesta: Porque nació en las fábricas con el MRP y el MRP II (planificar materiales y recursos) y fue sumando finanzas, compras, ventas y personas sobre la misma idea: documentos enlazados en una base común.
- **¿En qué se diferencia un ERP de un CRM?**
  Respuesta: El CRM conoce a la persona antes de la venta (prospectos, oportunidades, atención); el ERP lleva lo que sigue: el pedido, el inventario, la factura y el dinero. El pedido ganado pasa del CRM al ERP.
- **¿Qué dos preguntas distintas se mezclan al hablar de «ERP abierto» y «ERP en la nube»?**
  Respuesta: Quién puede ver y modificar el código (licencia) y dónde corre el sistema (servidores del proveedor o propios). Se combinan: hay abiertos en la nube y propietarios instalados en casa.
- **En `erp-ejemplo`, ¿qué módulos se instalan al pedir solo `manufactura`?**
  Respuesta: Siete: `base_roble`, `producto`, `contabilidad`, `inventario`, `ventas`, `compras` y `manufactura`, porque cada módulo declara de quién depende y el instalador pone primero las dependencias.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el ***copyleft*** y por qué la licencia **AGPL** lo extiende al software que se ofrece como servicio por internet, aunque nunca se entregue una copia?
   Pista: busca «AGPL network copyleft SaaS».
2. ¿Qué es un **sistema central** (*mainframe*) y por qué SAP R/2 se escribió para ellos?
   Pista: busca «SAP R/2 mainframe 1979».
3. ¿Qué es **cliente y servidor** y por qué el SAP R/3 de 1992 fue un cambio de arquitectura?
   Pista: busca «arquitectura cliente-servidor tres capas».
4. ¿Qué significa **multiinquilino** (*multi-tenant*) en un ERP en la nube?
   Pista: busca «multi-tenant SaaS architecture».
5. ¿Qué es **SQLite** y por qué sirve para un ejemplo, pero un ERP grande usa otra base de datos?
   Pista: busca «SQLite vs PostgreSQL».

### Para saber más

- [Enterprise resource planning (inglés)](https://en.wikipedia.org/wiki/Enterprise_resource_planning) · lectura
- [Material requirements planning (inglés)](https://en.wikipedia.org/wiki/Material_requirements_planning) · lectura
- [Documentación de Odoo](https://www.odoo.com/documentation/19.0/) · referencia
- [Documentación del marco Frappe, el de ERPNext (inglés)](https://docs.frappe.io/framework/user/en/api/rest) · referencia
- [Licencia de ERPNext (GPLv3)](https://raw.githubusercontent.com/frappe/erpnext/develop/license.txt) · referencia
