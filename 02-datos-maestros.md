---
titulo: "Los datos maestros: productos, clientes, proveedores y plan de cuentas"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los datos maestros: productos, clientes, proveedores y plan de cuentas

*El día que Muebles del Roble cargó su catálogo y su lista de clientes en el sistema nuevo, descubrió que la lista traía a un mismo cliente escrito de tres maneras y que cinco productos tenían errores que nadie había visto en la hoja. Este capítulo explica qué son los datos maestros, qué tiene cada uno, por qué un maestro sucio contamina cada documento que lo usa y cómo se mantienen limpios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html.

Antes de que Muebles del Roble pudiera vender nada en su **ERP** (*Enterprise Resource Planning*, el sistema único de la empresa del capítulo 1), Hernán Villalobos, el administrador, tuvo que cargar dos listas: el catálogo de productos y los clientes de las hojas viejas. La primera lista no cargó entera: cinco filas del catálogo nuevo traían errores que el ERP rechazó una por una. La segunda cargó, pero al revisarla Hernán encontró a un mismo cliente escrito de tres maneras, con tres números de cliente. Esas dos listas son **datos maestros** (*master data*), y este capítulo trata de ellos: qué son, qué lleva cada uno, quién es su dueño y qué pasa cuando salen mal.

## Maestros y transacciones: el directorio y el diario

Imagina una oficina con dos libros. Uno es el **directorio**: nombres, teléfonos y direcciones de las personas con quienes se trabaja. Casi no cambia: se corrige cuando alguien se muda. El otro es el **diario**: lo que pasó hoy, quién llamó, qué se pidió, qué se pagó. Cada día se llena una página nueva, y cada página **usa** el directorio, pero nunca lo reescribe.

> **Imagínalo así.** El directorio y el diario. Cuando anotas «hoy hablé con Benjamín por 10 sillas», copias su nombre del directorio; si el directorio lo tiene mal escrito, tu diario lo tendrá mal escrito en cada página. Un ERP separa igual: los **maestros** son el directorio y las **transacciones** son el diario.

Un **dato maestro** es un registro que describe algo duradero del negocio (un producto, una persona o empresa, una cuenta contable, un empleado) y que muchos procesos consultan. Una **transacción** (*transaction*) es un hecho con fecha: un pedido, una entrega, una factura, un cobro. En Muebles del Roble hay hoy 69 productos, 186 terceros (171 clientes y 15 proveedores), 64 cuentas contables repartidas entre las dos empresas, 32 empleados y un puñado de reglas de impuestos y monedas. Frente a eso, en julio a noviembre de 2026 se crearon 697 pedidos de venta, 727 facturas de cliente y 2.014 movimientos de inventario. Los maestros son cientos; las transacciones, miles.

*Diagrama: **El directorio y el diario.** A la izquierda, los maestros de Muebles del Roble (productos, terceros, plan de cuentas, impuestos y monedas, empleados) con cuántos hay. A la derecha, el pedido `PV/2026/0477` (**PV** es el prefijo del pedido de venta), que toma de los maestros su cliente (Benjamín Escalante), su producto (Silla Roble), su impuesto (**IVA**, impuesto al valor agregado, del 15 %) y, más abajo, las cuentas del asiento. Debajo del pedido salen la entrega, la factura y el asiento. Flechas punteadas unen cada maestro con el dato de la transacción que lo copia.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-diagrama-1))

Lo que distingue a un maestro no es su tamaño sino su **papel**: cada documento nuevo lo cita en vez de repetirlo. Por eso importa tanto que esté bien. Un error en un maestro se copia en cada transacción que lo usa, y una transacción confirmada ya no se edita, así que el error queda grabado en el diario. Y como los maestros sí se corrigen, hay que decidir **quién** tiene permiso para cambiarlos, tema de la sexta sección.

*En otra empresa pasa lo mismo:* en una clínica los maestros son los pacientes, los médicos, los procedimientos y los medicamentos; en una distribuidora, los clientes, los productos y las rutas; en un operador de internet, los planes y los clientes. Las transacciones son las citas, los pedidos o las instalaciones.

## El producto: variantes, unidades, categorías, precios y cuentas

El **producto** (*product*, también *item* o *artículo*) es el maestro más usado: lo citan el pedido, la compra, el inventario, la manufactura y la factura. En `erp-ejemplo` cada producto tiene un código, un nombre, un **tipo** y unos pocos datos más. Hay tres tipos: **almacenable** (se guarda y se cuenta en el almacén: 59 en la base), **consumible** (se gasta sin llevar la cuenta de existencias: 6) y **servicio** (no se guarda ni se entrega: 4, como la instalación de una cocina).

*Esta sección tiene código; si no programas, lee la tabla y salta al laboratorio.* Así se declara el producto en `modulos/producto/modelos.py` (resumido):

```
class Producto(Modelo):
    _nombre = "producto.producto"
    codigo = Caracter(requerido=True)                      # MUE-001
    nombre = Caracter(requerido=True)
    tipo = Seleccion([("almacenable", ...), ("consumible", ...), ("servicio", ...)])
    categoria_id = Muchos2Uno("producto.categoria", requerido=True)
    unidad_id = Muchos2Uno("producto.unidad", etiqueta="Unidad de venta", requerido=True)
    unidad_compra_id = Muchos2Uno("producto.unidad", etiqueta="Unidad de compra")
    precio_venta = Monetario(etiqueta="Precio de venta (sin impuesto)")
    plantilla_id = Muchos2Uno("producto.producto", etiqueta="Producto del que es variante")
```

Cinco ideas cuelgan de esa ficha.

**La categoría decide las cuentas.** El producto no sabe qué asiento dejar: lo sabe su **categoría** (*category*). Cada una trae sus cuentas por defecto y su método de costeo, y todos los productos de la categoría los heredan. De los métodos, **promedio** es el costo medio de lo que hay; **PEPS** (primeras en entrar, primeras en salir) gasta primero lo más viejo; **estándar** es un costo fijado de antemano.

| Categoría | Inventario | Ingresos | Costo | Costeo |
|---|---|---|---|---|
| Maderas y tableros | 1405 | (la de omisión, 4135) | 5105 | promedio |
| Herrajes | 1405 | (la de omisión, 4135) | 5105 | PEPS |
| Muebles terminados | 1410 | 4135 | 5105 | estándar |
| Accesorios de reventa | 1420 | 4135 | 5105 | promedio |
| Servicios | (la de omisión, 1405) | 4140 | (la de omisión, 5105) | promedio |

La palabra *costeo* (cuánto cuesta lo que hay en el estante) se explica en el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html); aquí basta con ver que **una categoría equivocada manda el asiento a la cuenta equivocada**. Las cuentas se nombran con su código y su nombre, por ejemplo `1410 Inventario de productos terminados`; qué es cada una se estudia en [Finanzas](https://aaramirez.github.io/finanzas/temario.html).

**La unidad de medida tiene una familia y un factor.** Una **unidad de medida** (*unit of measure*, UdM) dice en qué se cuenta el producto. En el proyecto hay seis: `unidad` y `docena` (familia «conteo», factores 1 y 12), `metro` (longitud), `m²` (superficie), `litro` (volumen) y `tablón` (madera). Solo se puede convertir dentro de una misma familia: de docena a unidad, sí; de metro a docena, no, y el sistema lo dice con las palabras `no se puede convertir de metro (longitud) a docena (conteo)`. Un producto puede **comprarse** en una unidad y **venderse** o guardarse en otra (se compra la lija por docena y se vende por unidad); el factor hace la conversión.

**Las variantes son el mismo producto con otro atributo.** La `MUE-001 Silla Roble` cuesta US$85,00; su variante `MUE-008 Silla Roble Nogal` tiene otro acabado y cuesta US$92,00. Son códigos distintos (se venden, se compran y se cuentan por separado) pero la variante apunta a la silla de la que parte (`plantilla_id`). Así los reportes pueden juntar las dos o separarlas. Odoo organiza esto con un producto «plantilla» y sus variantes; ERPNext con un artículo «plantilla» (*template*) y sus variantes de artículo.

**El precio de venta va sin impuesto.** El IVA se suma encima, y no vive en el producto: sale del cliente y de su posición fiscal, como se verá en la cuarta sección. Los precios del catálogo de Muebles del Roble van todos sin impuesto.

**Un producto mal configurado se equivoca en cada documento.** En el laboratorio, el mismo producto, la lija grano 120, cambia de unidad de compra, de unidad de venta y de categoría.

> **Laboratorio interactivo: Un producto mal configurado**
>
> Cambia la unidad de compra, la unidad de venta y la categoría de la lija grano 120 y mira, en tres cuadros, el efecto en una compra de 10 docenas, en una venta de 2 y en el asiento que nace. Las cuentas y las unidades son las del proyecto; las cantidades y el precio de venta son inventados y la consigna lo dice.
>
> Producto de partida: **Lija grano 120** (`ACA-003`), que en `erp-ejemplo` se guarda, se compra y se vende por **docena**, de la categoría **Acabados y químicos**, con costo de US$4,80 por docena. Las unidades (`unidad` y `docena` son de la familia «conteo», con factor 1 y 12; `metro` es de longitud) y las cuentas de cada categoría (1405, 1410, 1420, 4135, 4140, 5105) son las del proyecto, y el texto del error es el que da `Unidad.convertir`. **Inventados para el laboratorio:** las cantidades (10 docenas compradas, 2 vendidas), el precio de venta de US$6,00 la docena y la regla simple de que el sistema multiplica lo que se teclea por el precio sin mirar si la unidad es la del proveedor o del cliente. Si una categoría no define una cuenta, el proyecto usa 1405, 5105 y 4135 por omisión.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-lab-2

Si no ves la contabilidad, ve esto: el producto casi no tiene reglas propias, **hereda** de su categoría y de sus unidades. Por eso cargar un producto es, en el fondo, escoger bien tres cosas: categoría, unidad de venta y unidad de compra.

## El tercero: un solo registro para cliente y proveedor

Un **tercero** (*partner*, en Odoo, o *business partner*, en SAP S/4HANA, el producto de la empresa alemana SAP) es cualquier persona o empresa con la que la empresa tiene trato: un cliente, un proveedor, o las dos cosas. En `erp-ejemplo` hay **un solo modelo** (`base.tercero`) con dos casillas, `es_cliente` y `es_proveedor`. Si una empresa le compra y le vende a Muebles del Roble, es un solo registro con las dos casillas marcadas, no dos fichas que se desactualizan por separado. Así su deuda y su crédito se ven juntos, y la identificación fiscal se corrige en un solo sitio.

*Diagrama: **Un solo registro para clientes y proveedores.** En el centro, el tercero con sus datos comunes (nombre, identificación fiscal, correo, teléfono, condición de pago, límite de crédito, posición fiscal y empresa) y dos casillas, «es cliente» y «es proveedor». A la izquierda, un ejemplo como cliente, Decoraciones Lumen, con límite de crédito de 3.500 y 30 días de plazo, que usa el pedido de venta y la factura. A la derecha, un ejemplo como proveedor, Maderas del Sur, con 30 días de plazo, que usa la orden de compra. Debajo, dos cajas: las direcciones y los contactos, y la «empresa» del tercero.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-diagrama-3))

Los datos que cuelgan de un tercero son pocos y todos los procesos los usan:

- **Identificación fiscal** (*tax ID*): el número que el fisco usa para reconocerlo. Es la llave natural para detectar repetidos. En el proyecto todas empiezan en `9999…` porque son inventadas.
- **Condición de pago** (*payment terms*): en cuántos días paga, o cobra: contado, 15, 30 o 60 días. En Muebles del Roble 150 de los 171 clientes pagan de contado y 21 tienen 30 días; los 15 proveedores cobran a 30.
- **Límite de crédito** (*credit limit*): cuánto se le puede fiar. Decoraciones Lumen tiene 3.500, y el capítulo siguiente cuenta qué pasa cuando se pasa.
- **Posición fiscal** (*fiscal position*): la regla que decide qué impuestos se le aplican (capítulo 9).
- **Direcciones y contactos:** un cliente tiene una dirección de facturación y varias de entrega, y varias personas de contacto. El modelo los trae; la base de ejemplo no los llena.
- **Empresa:** `empresa_id` dice a qué empresa pertenece. Vacío significa «compartido». Los 15 proveedores de Muebles del Roble están vacíos porque las dos empresas, Roble y Roble Sur, les compran a los mismos; los clientes son de una sola empresa. Hogar Norte Importaciones, por ejemplo, es solo de Sur.

Cómo lo resuelven otros: Odoo usa un único modelo de contacto para clientes y proveedores; SAP S/4HANA obliga a pasar por el *business partner*, que unifica las dos figuras; ERPNext, en cambio, tiene un tipo de documento aparte para el cliente (*Customer*) y otro para el proveedor (*Supplier*). Ninguna decisión es mejor en abstracto: depende de qué tanto trato cruzado haya.

## Listas de precios, monedas e impuestos por defecto

Hay tres maestros más, más pequeños, que acompañan al producto y al tercero.

**Lista de precios** (*price list*). Es una tabla de precios por producto y por cantidad mínima: la silla vale US$85,00 si compras una, y quizás menos si compras veinte. En `erp-ejemplo` el modelo existe (`producto.lista_precios`, con líneas de precio y cantidad mínima) y la función `precio_de` escoge la línea de cantidad mínima más alta que se cumpla; pero la base de Muebles del Roble **no carga listas**: usa el precio del producto. En una empresa con descuentos por volumen o por canal (mayorista, tienda en línea) las listas son un maestro más.

**Monedas y tasas** (*currencies and exchange rates*). Muebles del Roble factura en dólares estadounidenses (`USD`); su segunda empresa, Muebles del Roble Sur, abre el 1 de octubre de 2026 en Colombia y lleva pesos colombianos (`COP`). Las tasas de cambio del curso son inventadas (1 USD = 4.050 COP el 1 de octubre y 4.180 el 12 de noviembre) y se guardan por fecha: así la diferencia de cambio del capítulo 11 se puede calcular.

**Impuestos** (*taxes*). Son reglas con una tasa, una cuenta contable y un tipo (venta, compra o retención). La base trae cinco: `IVA 15 % ventas`, `IVA 15 % compras`, `Retención 2 % compras` (para Roble) y `IVA 19 % ventas` e `IVA 19 % compras` (para Sur). Las tasas son inventadas para el curso. Qué impuesto lleva cada línea se decide al crearla, según el cliente y su posición fiscal: no se teclea. El capítulo 9 muestra cómo.

## El plan de cuentas como dato maestro

El **plan de cuentas** (*chart of accounts*) es la lista de cuentas en que se clasifica lo que ocurre con el dinero: `1105 Caja y bancos`, `1205 Clientes`, `4135 Ventas de muebles`, `5105 Costo de ventas`. Para el ERP es un maestro más: casi no cambia y todos los asientos lo citan. En `erp-ejemplo` el plan **no es un archivo suelto de los maestros**, sino parte de la **localización**, el paquete que trae lo propio de cada país: `l10n_ejemplo` tiene el plan de la empresa de Roble, con códigos de cuatro dígitos (32 cuentas), y `l10n_co_simple` el de Sur (otras 32), de modo que la base tiene 64 cuentas.

Qué es cada cuenta, qué significa debe y haber, y cómo se arma un plan están en el curso [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html) (capítulo «El ERP: el libro mayor y los módulos que lo alimentan»), que está en preparación. En este curso basta con tres ideas:

1. **Las cuentas se identifican por código.** La categoría de un producto guarda `1410`, no la fila de la cuenta, y así el mismo catálogo sirve a las dos empresas, cada una con su plan.
2. **Cada cuenta tiene un tipo** (activo, pasivo, patrimonio, ingreso, gasto) que decide dónde aparece en los informes.
3. **Una cuenta con movimientos no se borra.** Es la regla general de los ERP: si hay asientos con la cuenta, desaparecerla rompería el historial, y por eso se desactiva.

## Calidad de datos: duplicados, códigos y dueños

Casi todos los problemas de un ERP que parecen «errores del sistema» son errores de maestros: un cliente repetido que parte su historial en dos, un producto con la unidad equivocada, una identificación mal escrita que rechazará la factura electrónica. La calidad de los datos es un trabajo continuo con cuatro ideas.

**Duplicados.** Nacen de cargar listas de varias fuentes y de que dos personas den de alta al mismo cliente. La lista vieja de Muebles del Roble tiene 47 filas: 8 clientes con 9 copias (por ejemplo, el Hotel Costa Linda aparece como `Hotel Costa Linda`, `HOTEL COSTA LINDA S.A.` y `Hotel Costa Linda`), más 30 «clientes de mostrador» que son personas distintas con nombres casi iguales. Para encontrarlos hay dos familias de reglas. Las **exactas** comparan un dato preciso después de **limpiarlo**: la identificación sin guiones ni espacios, el correo en minúsculas y sin espacios, el teléfono solo con dígitos. Casi no se equivocan, pero no ven lo que no coincide. Las **difusas** (*fuzzy*) comparan nombres parecidos; encuentran más y se equivocan más, y por eso conviene mandar sus hallazgos a una revisión humana. Cómo nacen los duplicados y cómo se fusiona se explica con otro ejemplo en el curso de **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), [«Vista 360 e integración»](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html); aquí lo practicas.

> **Laboratorio interactivo: Cazador de duplicados**
>
> Las 47 filas reales de la lista vieja de clientes de Muebles del Roble. Enciende reglas de coincidencia (identificación, correo, teléfono, identificación con un dígito de más o de menos y nombre parecido, con un umbral que puedes mover) y mira cuántos registros se fusionan, cuántos duplicados reales aparecen y cuántas fusiones equivocadas provocas. Prueba apagar la limpieza previa: la regla del dígito de menos solo corre con la limpieza encendida, igual que en la práctica de más abajo.
>
> Los datos son las 47 filas reales de `hojas/clientes_viejo.csv` de `erp-ejemplo`: 8 clientes con 9 copias repetidas, más 30 «clientes de mostrador» que son personas distintas con nombres casi iguales (Cliente de mostrador 01, 02, 03…). Lo que cuenta como «duplicado real» y «falso positivo» sale de la columna `nota` y del número de cliente del archivo. La medida de parecido de nombres es un coeficiente de Dice sobre pares de letras, con las palabras ordenadas; es una de varias maneras de medir y no la del ERP.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-lab-1

Con las reglas exactas y la limpieza encendida se hallan 7 de los 9 duplicados y ninguna fusión equivocada: la lista pasa de 47 a 40 filas. Agregar el parecido de nombre con umbral 95 % encuentra uno más y sigue sin errores (39 filas). Pero **baja el umbral a 90 % y se funden veinte registros que no debían**: los clientes de mostrador. Sin limpiar, en cambio, solo se hallan 4 de los 9 y la lista queda en 43 filas. El duplicado que queda, `Decoraciones Arco Iris` contra `Decoraciones Arcoíris`, es un dato sucio plantado a propósito en la lista (uno sin identificación ni teléfono, el otro con tilde): no se puede atrapar sin ese riesgo y lo resuelve una persona.

**Códigos inteligentes.** Un **código inteligente** (*smart code*) es el que codifica significado: `MUE-001` empieza por el grupo del producto. Ayuda a leer, pero tiene un riesgo: si el significado cambia (el producto pasa de categoría) el código miente, y cambiar un código es difícil porque lo citan todos los documentos. Una buena práctica es usar códigos cortos y estables, que no codifiquen atributos que puedan cambiar (color, proveedor, precio) y dejar esos datos en campos aparte. Los de `erp-ejemplo` (`MAD-`, `MUE-`, `HER-`) codifican solo el grupo, y el campo `categoria_id` es la verdad.

**Campos obligatorios y restricciones.** El ERP puede **negarse** a guardar un registro incompleto o repetido: el código del producto es único y el nombre, obligatorio. Es una defensa barata y se aplica en el modelo, no en la pantalla, para que valga igual por la importación y por la **API** (*Application Programming Interface*, la puerta por la que otros programas le hablan al ERP).

**Un dueño por maestro.** Un maestro sin dueño se llena entre todos y no lo cuida nadie. En Muebles del Roble se decidió así:

| Maestro | Quién lo cuida | Qué decide |
|---|---|---|
| Productos (código, categoría, unidades) | Casimiro, con Fermín para los fabricados | cuándo crear un producto y qué unidad lleva |
| Precio de venta | Abigail | cuánto vale y cuándo cambia |
| Clientes | Abigail | quién entra, con qué límite de crédito |
| Proveedores | Yolanda | a quién se le compra y a cuántos días |
| Plan de cuentas e impuestos | Amalia | qué cuentas existen y qué tasa aplican |
| Empleados | Fabiola | contratos, cargos y salarios |
| Usuarios y permisos | Hernán | quién puede cambiar qué maestro |

Importar un archivo sigue siempre el mismo camino corto: **probar, corregir, cargar**. La opción `--probar` valida cada fila sin guardar nada, y el sistema dice por qué rechaza cada una; se corrige el archivo y se vuelve a probar hasta que no queden rechazadas; solo entonces se carga de verdad.

*Diagrama: **Probar, corregir, cargar.** Cinco pasos numerados. Uno: el archivo **CSV** (*comma-separated values*, texto con una fila por línea y columnas separadas) de 15 productos con cinco errores. Dos: `--probar` valida sin guardar y da 10 válidas y 5 rechazadas, cada una con su motivo. Tres: se corrige el archivo según esos motivos y se vuelve a probar (flecha punteada de regreso al paso dos). Cuatro: sin rechazadas, se carga de verdad y se crean 14 productos. Cinco: si la carga se repite, el sistema rechaza los 14 porque el código es único y no duplica nada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-diagrama-6))

### Práctica (en la terminal): Importa el catálogo con errores a propósito

Muebles del Roble prepara 15 productos nuevos (códigos `NUE-`) en un archivo CSV (`hojas/catalogo_con_errores.csv`) que trae cinco errores plantados. Vas a probar la importación sin guardar nada, a corregir el archivo y a importarlo de verdad. Como la importación **escribe en la base**, trabajas en una base aparte (`catalogo.db`) para no cambiar las cifras de los demás capítulos. Necesitas el proyecto de la [primera práctica](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) con el entorno activado. Los comandos crean la base aparte (unos diez segundos), prueban el archivo con errores, prueban el corregido, lo cargan, repiten la carga y miran un producto.

```
# Windows (PowerShell)
$env:ERP_DB = "catalogo.db"
python -m erp.iniciar
python -m erp.importar producto.producto hojas/catalogo_con_errores.csv --probar
python -m erp.importar producto.producto cap02/catalogo_corregido.csv --probar
python -m erp.importar producto.producto cap02/catalogo_corregido.csv
python -m erp.importar producto.producto cap02/catalogo_corregido.csv
python -m erp.ver producto.producto 70
Remove-Item Env:ERP_DB

# macOS y Linux
export ERP_DB=catalogo.db
python -m erp.iniciar
python -m erp.importar producto.producto hojas/catalogo_con_errores.csv --probar
python -m erp.importar producto.producto cap02/catalogo_corregido.csv --probar
python -m erp.importar producto.producto cap02/catalogo_corregido.csv
python -m erp.importar producto.producto cap02/catalogo_corregido.csv
python -m erp.ver producto.producto 70
unset ERP_DB
```

1. Con el primer comando (`--probar` solo valida) anota las filas rechazadas y su motivo.
2. Abre `hojas/catalogo_con_errores.csv`, y para cada fila rechazada piensa cómo la arreglarías. `cap02/catalogo_corregido.csv` es una solución posible (la fila repetida se descarta y a la fila sin nombre se le da uno).
3. Importa el archivo corregido (tercer comando), y vuelve a importarlo (cuarto).

**Qué observar:** el primer comando dice «Válidas: 10. Rechazadas: 5», con las filas 6 (la unidad `caja` no existe), 10 (el precio `89,50` usa coma decimal: el importador pide punto), 11 (la categoría `Mobiliario infantil` no existe), 15 (el código `NUE-001` está repetido) y 16 (el nombre está vacío). El importador no adivina: rechaza cada fila con su motivo. Con el archivo corregido crea 14 productos (`Creadas: 14`), y al importarlo por segunda vez rechaza los 14 con «ya existe un registro… codigo=NUE-001», porque el código es único: repetir la carga no duplica nada. El último comando muestra el producto `NUE-001` ya creado, con sus categoría y unidad. En `catalogo.db`, `erp.resumen` cuenta 83 productos; la base principal sigue con 69 porque no la tocaste. Para volver a empezar, borra `catalogo.db`.

### Práctica (en la terminal): Busca los clientes repetidos de la lista vieja

El programa `cap02/duplicados.py` aplica al archivo `hojas/clientes_viejo.csv` las mismas reglas del laboratorio. Solo lee el archivo, no toca la base.

```
python -m cap02.duplicados
python -m cap02.duplicados --sin-limpiar
python -m cap02.duplicados --nombre 0.95
python -m cap02.duplicados --nombre 0.85
```

1. En la primera corrida, cuenta los grupos y mira qué regla unió a cada uno.
2. Repite sin limpiar los datos.
3. Prueba el parecido de nombre con 0,95 y con 0,85.

**Qué observar:** con los datos limpios encuentra 6 grupos, 7 filas sobran y quedan 40; sin limpiar, solo 4 grupos y quedan 43 filas: se escapan `HOTEL COSTA LINDA S.A.` (identificación con guiones, correo con mayúsculas y un espacio), `Hostal la Ceiba` (correo en mayúsculas) y `Prisma Oficinas` (la regla del dígito de menos solo corre con datos limpios). Con 0,95 de parecido hay una fila menos (39) y ninguna fusión equivocada; con 0,85 el programa decide que los 30 clientes de mostrador son un solo cliente y deja 9 registros. Ninguno de los dos umbrales extremos es «el correcto»: por eso las reglas difusas se usan para **proponer** fusiones y una persona las confirma.

## Gobierno de datos maestros cuando hay varios sistemas

Hasta aquí todo vivía en un ERP. Pero una empresa con CRM, tienda en línea y punto de venta tiene **al mismo cliente en varios sistemas**, cada uno con su copia: el CRM guarda sus contactos y su consentimiento; el ERP, su identificación fiscal, su condición de pago y su límite de crédito; la tienda en línea, su cuenta y sus direcciones de envío. Si cada sistema corrige a su manera, las copias se alejan, y el problema de las tres hojas vuelve, ahora entre programas.

El **gobierno de datos maestros** (*master data management*, MDM) es el conjunto de reglas y herramientas que lo evita. Se apoya en cuatro ideas, ninguna técnica:

1. **Un dueño por dato**: cada campo lo manda un sistema y los demás lo reciben. El nombre y los contactos mandan desde el CRM; el límite de crédito, desde el ERP.
2. **Una llave que no cambia**: la identificación fiscal, o un identificador del cliente que todos los sistemas guardan, para reconocer al mismo cliente aunque su nombre cambie.
3. **Un registro «dorado»** (*golden record*): la versión única del cliente, armada con lo que manda cada dueño.
4. **Un proceso para corregir**: quién puede cambiar un dato, quién lo aprueba y cómo se propaga el cambio.

*Diagrama: **Un dueño por dato.** Arriba, tres sistemas que guardan al mismo cliente: el CRM (nombre, contactos, historia, consentimiento), el ERP (identificación fiscal, condición de pago, límite de crédito) y la tienda en línea (correo de la cuenta, direcciones de envío). Flechas punteadas llegan a un cliente único, el registro dorado, que toma de cada sistema solo los campos de los que es dueño. Abajo, una franja resume la regla: un dueño por dato, una llave que no cambia y un proceso para corregir.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-diagrama-5))

*Diagrama: **Un maestro sucio contamina la cadena.** Un producto con la unidad de compra equivocada (el ejemplo inventado del laboratorio: la lija grano 120 con «unidad» en vez de «docena») produce cinco consecuencias en fila: la compra entra 0,83 docenas en vez de 10, el inventario guarda un costo de US$57,60 por docena en vez de US$4,80, la venta descuenta 0,17 docenas en vez de 2, el asiento sale con el valor equivocado y el informe de existencias no coincide con el estante. Cada etapa hizo bien su trabajo con el dato que recibió: el error nació en el maestro.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html#02-diagrama-4))

El mercado ofrece herramientas dedicadas (SAP Master Data Governance o Informatica MDM, por ejemplo), pero las reglas importan más que la herramienta, y una empresa de la talla de Muebles del Roble se arregla con el dueño por dato y el ERP como sistema de registro. Más sobre el registro dorado, con el caso de un operador, en el [capítulo 2 del curso de CRM](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html); y la **migración** de maestros viejos a un sistema nuevo, con su orden de carga, en el [capítulo 16](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html) de este curso.

> **En la práctica.** Los grandes ERP tratan a los maestros como un producto aparte. SAP S/4HANA obliga a pasar por el *business partner* para clientes y proveedores y vende, además, una herramienta de gobierno de maestros; Odoo usa un único modelo de contacto y permite ordenar duplicados con una función de fusión; ERPNext separa *Customer* y *Supplier* y trae una herramienta de importación de datos con vista previa de los errores, parecida al `--probar` de la práctica. Los detalles cambian cada versión: la fuente de verdad es la documentación de cada producto.

Lo que te llevas: **los procesos heredan los errores de los maestros: un producto o un cliente mal cargado se equivoca en cada documento que lo usa.**

### Pruébate

- **¿Qué distingue a un dato maestro de una transacción?**
  Respuesta: El maestro describe algo duradero y lo consultan muchos procesos (un producto, un cliente, una cuenta); la transacción es un hecho con fecha (un pedido, una factura). Las transacciones citan a los maestros.
- **¿Por qué `MUE-001` y `MUE-008` son productos distintos si ambos son la Silla Roble?**
  Respuesta: Porque son variantes: se compran, venden y cuentan por separado (acabado nogal, otro precio), pero la variante apunta a la silla de la que parte para poder agruparlas en un informe.
- **¿Qué pasa si un cliente que es también proveedor se carga como dos registros?**
  Respuesta: Su deuda y su crédito se ven por separado, su identificación se corrige en dos sitios y el límite de crédito no ve lo que debemos. Por eso `erp-ejemplo` usa un solo tercero con dos casillas.
- **¿Por qué el importador rechazó la fila del precio `89,50`?**
  Respuesta: Porque pide punto decimal y no separador de miles: el CSV no es texto bonito, es un formato, y el ERP valida antes de guardar en vez de adivinar.
- **¿Por qué no basta con un umbral «bien alto» de parecido de nombres para encontrar todos los duplicados?**
  Respuesta: Porque hay duplicados cuyos nombres difieren más que los de personas distintas (`Arco Iris` y `Arcoíris` se parecen menos que los clientes de mostrador entre sí): las reglas exactas ven lo que comparten un dato, y el resto lo decide una persona.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **GTIN** (*Global Trade Item Number*, el número del código de barras) y por qué se usa como identificador de producto entre empresas?
   Pista: busca «GTIN barcode».
2. ¿Qué es la **distancia de Levenshtein** y en qué se diferencia del coeficiente de Dice que usa el laboratorio?
   Pista: busca «edit distance Levenshtein».
3. ¿Qué es una **dimensión de cambio lento** (*slowly changing dimension*) y qué problema resuelve cuando un maestro cambia?
   Pista: busca «slowly changing dimension type 2».
4. ¿Qué es la norma **ISO 4217** y por qué `USD` y `COP` son códigos de moneda?
   Pista: busca «ISO 4217 currency codes».
5. ¿Qué es una **clave subrogada** (*surrogate key*), el número interno sin significado que el sistema asigna a cada registro, y cuándo conviene usarla aunque ya exista una identificación fiscal?
   Pista: busca «surrogate key vs natural key».

### Para saber más

- [«Vista 360 e integración», curso CRM](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) · lectura
- [Documentación de Odoo: contactos y productos](https://www.odoo.com/documentation/19.0/) · referencia
- [Master data management (inglés)](https://en.wikipedia.org/wiki/Master_data_management) · lectura
- [Documentación del marco Frappe, el de ERPNext (inglés)](https://docs.frappe.io/framework/user/en/api/rest) · referencia
