---
titulo: "Inventario y almacenes: movimientos, ubicaciones, lotes y costeo"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Inventario y almacenes: movimientos, ubicaciones, lotes y costeo

*Hasta junio de 2026 la hoja del almacén de Muebles del Roble anotaba 135 salidas de sillas mientras ventas decía haber vendido 143: cada hoja guardaba su número y a ninguna le tocaba cuadrar con la otra. Este capítulo muestra el inventario de un sistema de gestión de la empresa: un libro de movimientos entre ubicaciones donde las existencias se calculan en vez de guardarse, las rutas de uno a tres pasos, los lotes que permiten retirar un producto defectuoso y los tres métodos de costeo que deciden cuánto vale lo que hay en el estante.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html.

Casimiro Zúñiga lleva el almacén de Muebles del Roble. Antes del **ERP** (*enterprise resource planning*, el sistema que lleva en un solo lugar las ventas, las compras, el almacén y la contabilidad), su hoja tenía una fila por producto con un número: la existencia. Cada vez que algo entraba o salía, alguien borraba el número y escribía otro. Cuando el 30 de junio de 2026 se compararon las hojas, la de ventas decía 143 sillas vendidas y la de almacén anotaba 135 salidas: ocho sillas que nadie podía explicar, porque el número viejo se había borrado. Un ERP resuelve eso con una idea sencilla que este capítulo recorre: **el inventario no guarda cuánto hay; guarda lo que pasó, y cuánto hay se calcula**.

Seguimos el almacén de `erp-ejemplo`: 69 productos, 1.206 traslados y 2.014 movimientos entre el 1 de julio y el 30 de noviembre de 2026, con un inventario al corte de **US$46.119,15** que da la misma cifra si se suman los movimientos o si se suman las cuentas contables de inventario. Esa igualdad no es casualidad: es la consecuencia de un diseño.

> **Imagínalo así.** Mira tu cuenta de ahorros. El banco no guarda un número «saldo» que borra y reescribe: guarda una **libreta** de depósitos y retiros, y el saldo es la suma de las filas. Si te equivocas en un depósito, no se borra la fila: se hace un retiro que lo compensa, y la libreta cuenta la historia completa. El inventario de un ERP es una libreta así. Cada fila dice «tantas unidades pasaron de aquí a allá», y lo que hay en un estante es la suma de lo que entró menos lo que salió. Y como en el banco, las unidades no aparecen ni desaparecen: si algo sale del estante, llegó a algún sitio (un cliente, el taller, la basura).

*En otra empresa pasa lo mismo:* una clínica mueve el suero de la farmacia central al piso 3 y de ahí a un paciente; un operador de internet mueve un **ONT** (*optical network terminal*, el aparato que convierte la fibra en red de casa) de su bodega a la camioneta de un técnico y de la camioneta a la casa de un cliente; una constructora, el cemento del almacén de obra a una losa. Es la misma libreta con otros nombres de lugar.

## El inventario como libro de movimientos: nada se edita, todo se mueve de una ubicación a otra

Hay dos piezas, y conviene no confundirlas. El **movimiento** (*stock move*) es el hecho: «tantas unidades de este producto pasaron de esta ubicación a esa, tal día, de tal lote, valoradas en tanto». El **traslado** (*transfer*, o *picking* en Odoo) es el documento que agrupa los movimientos de una operación y tiene estados: una recepción, una entrega, un movimiento interno, un consumo para producción, un ajuste.

El traslado pasa por estados: `borrador` → `esperando` → `listo` → `hecho` (o `cancelado`). «Esperando» significa que le falta mercancía; «listo» que la mercancía está **reservada**; «hecho» que los movimientos ocurrieron. El inventario solo cambia cuando el traslado queda **hecho**: reservar aparta unidades para un traslado, pero no las mueve.

Los movimientos **nunca se editan ni se borran**. Si se corrige algo, se crea otro movimiento que compensa. El proyecto lo impone en el modelo: intentar cambiar uno devuelve «los registros de inventario.movimiento nunca se editan: se compensan con otro movimiento». Y un traslado `hecho` también queda bloqueado: se cancela o se revierte con un documento nuevo.

*Diagrama: **Estados de un traslado.** Cuatro cajas en fila: `borrador`, `esperando`, `listo` y `hecho`. De `borrador` se pasa a `esperando` al confirmar; de `esperando` a `listo` al reservar las unidades (y se vuelve a `esperando` si la reserva se pierde); de `listo` a `hecho` al validar. Un arco por arriba muestra que una recepción de proveedor puede pasar de `esperando` a `hecho` sin reservar nada. Desde `borrador`, `esperando` y `listo` se puede ir a `cancelado`. La caja de `hecho` recuerda que solo ahí se crean los movimientos y cambian las existencias.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-diagrama-6))

De ahí sale la regla central del capítulo: **no existe una columna «existencia» en el producto**. La existencia de un producto en una ubicación es la suma de las cantidades que llegaron a ella menos la suma de las que salieron:

`existencias = Σ movimientos que entran − Σ movimientos que salen`

Y de ella derivan dos más: lo **disponible** (existencias menos lo reservado para otros traslados) y lo **proyectado** (existencias más lo que viene menos lo comprometido; el cálculo que usan el reabastecimiento del [capítulo 4](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html) y el **MRP** (*material requirements planning*, planificación de necesidades de materiales) del [capítulo 6](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html)). Es una consulta sobre una tabla, y por eso una corrección nunca puede dejar un número «viejo» en algún lado.

*Diagrama: **El libro de movimientos y sus ubicaciones.** En el centro, las ubicaciones internas del almacén `WH` (Entrada, Control, Stock, Empaque y Salida), que son las únicas donde hay existencias. Alrededor, las ubicaciones virtuales: Proveedores (de donde llegan las compras), Producción (adonde van los componentes y de donde salen los productos terminados), Clientes, Pérdidas y Ajuste de inventario. Cada flecha es un tipo de movimiento. Abajo, el ejemplo del Tablero roble 18 mm: 49 movimientos y, sumándolos por ubicación, 168 unidades en `WH/Stock` al corte, y la fórmula de las existencias.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-diagrama-1))

*Esta sección tiene código; si no programas, lee la práctica y mira la salida: lo importante es que la existencia aparece sumando filas.* En el proyecto, `existencias` hace exactamente la suma de arriba con una consulta a la base de datos sobre la tabla `inventario_movimiento`. Ninguna otra parte del sistema guarda existencias.

### Práctica (en la terminal): Reconstruir las existencias desde los movimientos

Vas a pedirle a la **API** (*application programming interface*, la puerta por la que un programa habla con otro) de `erp-ejemplo` los movimientos del Tablero roble 18 mm y a sumarlos tú, ubicación por ubicación. La API habla al estilo de la API externa de Odoo (**JSON-RPC**, *JSON remote procedure call*: llamar a un método remoto con mensajes en formato JSON, con un solo punto de entrada, `/jsonrpc`, al que se le dice el modelo y el método). Necesitas el proyecto con su entorno virtual activado y la base creada (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) explica la instalación). Abre una terminal en la raíz de `erp-ejemplo` (desde ahí se corren todos los comandos), levanta la API y déjala corriendo:

```
python -m api.servidor
```

En otra terminal, también en la raíz de `erp-ejemplo` y con el mismo entorno virtual activado, corre el programa. Consulta la API con la clave de `czuniga`, el jefe del almacén:

```
python -m cap05.existencias MAD-002
python -m cap05.existencias MAD-002 --hasta 2026-07-31
```

1. Mira la primera línea: ¿tiene el producto un campo que hable de existencias?
2. Lee los primeros y los últimos movimientos: cada uno dice de dónde salió, adónde llegó y por qué (`ref`).
3. Mira el saldo por ubicación y compara la ubicación `WH/Stock` con las existencias que imprime al final.
4. Repite con `--hasta 2026-07-31`: es el mismo cálculo, pero sobre menos movimientos.
5. Lee la última línea: el programa intentó cambiar la cantidad del primer movimiento.

**Qué observar:** la lista de campos del producto **no tiene ninguna existencia**: el saldo de 168 unidades al corte (y las 8 unidades del 31 de julio) sale de sumar los 49 (o menos) movimientos. Fíjate en que `Producción` suma 1.589, `Proveedores` resta 1.637 y los saldos iniciales restan 120: las ubicaciones virtuales quedan **negativas o positivas** y en total todo suma cero, porque nada aparece ni desaparece. Y el intento de editar un movimiento termina en el error «nunca se editan: se compensan con otro movimiento». Detén la API con Ctrl+C cuando termines.

## Almacenes, ubicaciones y ubicaciones virtuales (proveedor, cliente, pérdidas, producción)

Una **ubicación** (*location*) es un lugar donde puede haber existencias. Un **almacén** (*warehouse*) agrupa las ubicaciones internas de una empresa. Muebles del Roble tiene el almacén `WH`, con cinco ubicaciones internas: `WH/Stock` (donde vive lo que se guarda), `WH/Entrada`, `WH/Control`, `WH/Empaque` y `WH/Salida` (para las rutas de la sección siguiente). La segunda empresa, Muebles del Roble Sur, tiene el suyo, `WHS`, con las mismas cinco: cada empresa ve solo sus almacenes (el [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) explica por qué).

Lo ingenioso son las ubicaciones **virtuales**: lugares que no existen como estantes pero que hacen cuadrar el libro. Hay siete tipos:

| Ubicación virtual | Qué representa | Un movimiento típico |
|---|---|---|
| Proveedores | el mundo de donde llega lo que se compra | recepción: Proveedores → `WH/Entrada` |
| Clientes | el mundo adonde sale lo que se vende | entrega: `WH/Stock` → Clientes |
| Producción | el taller: lo que se transforma | consumo: `WH/Stock` → Producción; terminado: Producción → `WH/Stock` |
| Pérdidas | lo que se rompió, se oxidó o se perdió | merma: `WH/Stock` → Pérdidas |
| Ajuste de inventario | la diferencia de un conteo físico | ajuste: `WH/Stock` → Ajuste de inventario |
| Saldos iniciales | el origen de lo que ya había el día de salida en vivo | carga inicial del 30-06-2026 |
| Proyectos | la obra o instalación a la que se imputa material | consumo en un proyecto (capítulo 7) |

Todo movimiento tiene origen y destino, y por eso las unidades no pueden aparecer de la nada: «aparecen» desde Proveedores o desde Saldos iniciales. Solo las ubicaciones **internas** cuentan como «lo que hay»: la existencia de la empresa es lo que entró a una ubicación interna menos lo que salió de una.

> **Laboratorio interactivo: Tablero de ubicaciones**
>
> Mueve unidades del Tablero roble 18 mm entre Proveedores, el almacén, el taller y los clientes: arrastra la ficha de un lugar a otro (o pulsa el origen y luego el destino). Mira cómo crece el libro de movimientos, cuánto hay en cada ubicación y cuánto vale la existencia de la empresa. Prueba sacar más de lo que hay, o «anular» un movimiento, y mira qué pasa.
>
> Tablero roble 18 mm. Pulsa el lugar de **origen** y luego el de **destino** (o arrastra uno sobre otro), o elígelos en las listas y pulsa «Mover». La cantidad la fija el deslizador.
>
> No existe un campo «existencia»: cada número de arriba es la suma de los movimientos de la tabla. Los lugares con borde sólido son **internos** (ahí hay existencias); los de borde punteado son **virtuales** (el origen y el destino del resto del mundo) y pueden quedar negativos o positivos. Un movimiento hecho no se borra: «Anular» crea otro que lo compensa. Las 120 unidades del primer movimiento son las existencias reales del 30-06-2026; el valor usa US$42,00, el precio de compra del tablero; los demás movimientos son de práctica.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-lab-1

## Rutas de recepción y entrega en uno, dos o tres pasos

¿Cuántas paradas hace una mercancía entre el camión y el estante? Depende de la empresa. Una **ruta** (*route*) configura cuántos pasos tienen las recepciones y las entregas de un almacén:

- **Recepción en 1 paso:** `Proveedores → Stock`. El camión descarga directo en el estante.
- **Recepción en 2 pasos:** `Proveedores → Entrada → Stock`. La mercancía llega a una zona de recepción y de ahí se guarda.
- **Recepción en 3 pasos:** `Proveedores → Entrada → Control → Stock`. Entre la descarga y el estante hay una revisión de calidad.
- **Entrega en 1, 2 o 3 pasos:** `Stock → Clientes`; `Stock → Salida → Clientes`; o `Stock → Empaque → Salida → Clientes` (preparar, empacar, despachar).

Muebles del Roble recibe en **2 pasos** y entrega en **1**. Por eso la compra del Tablero roble 18 mm del capítulo anterior generó dos traslados: `REC/2026/0009` (Proveedores → `WH/Entrada`) e `INT/2026/0002` (`WH/Entrada` → `WH/Stock`). Cada paso es un **traslado con su propio estado y su propio número**; y el segundo se crea solo, con la cantidad que de verdad llegó, cuando se valida el primero. Si el camión trae 7 de las 12 unidades, el segundo paso mueve 7.

*Diagrama: **Rutas de uno, dos y tres pasos.** Tres filas con la ruta de recepción (arriba) y tres con la de entrega (abajo). La recepción en un paso va de Proveedores al Stock; en dos, pasa por Entrada; en tres, además por Control. La entrega en un paso va del Stock a Clientes; en dos, pasa por Salida; en tres, por Empaque y Salida. Cada flecha es un traslado con su número (`REC`, `INT`, `ENT`). La ruta que usa Muebles del Roble, recepción en dos pasos y entrega en uno, está resaltada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-diagrama-2))

¿Por qué complicarse con pasos intermedios? Porque cada uno responde a una pregunta del negocio. El paso de **control** da un lugar físico donde la mercancía espera mientras alguien revisa si llegó bien; sin él, lo defectuoso se mezcla con lo bueno en el estante. El paso de **empaque y salida** separa «lo que ya se preparó» de «lo que todavía está en el estante», y permite que el despacho vea de un vistazo qué se lleva el camión. Con una ruta simple, un almacén pequeño; con una compleja, uno que necesita trazar cada etapa.

## Lotes, números de serie y fechas de vencimiento: la trazabilidad hacia atrás y hacia adelante

Un **lote** (*lot*, *batch*) agrupa unidades que comparten un origen: la misma compra o la misma tanda de fabricación. En `erp-ejemplo` los productos pueden llevar rastreo por lote, y lo llevan seis: las bisagras (`HER-001`), las correderas (`HER-002`), los roperos (`MUE-004`), los dos gabinetes de cocina (`MUE-005` y `MUE-006`) y la cocina integral (`MUE-007`). Hay 42 lotes. Al recibir una compra, el lote se crea con el nombre que dice la línea (el del proveedor); al fabricar, con el número de la orden de producción.

La **trazabilidad** (*traceability*) es la capacidad de seguir un lote en las dos direcciones:

- **Hacia atrás** (*upstream*): de este mueble, ¿de qué lotes de componentes salió y qué proveedor los vendió?
- **Hacia adelante** (*downstream*): de este lote de bisagras, ¿en qué muebles se usó y a qué clientes llegaron?

La hacia adelante es la que importa el día malo. El **caso del lote defectuoso** de Muebles del Roble: el 18 de agosto de 2026 llegaron dos compras a Herrajes Andinos con bisagras, una de 750 (lote `HA-2026-0811`, orden `OC/2026/0047`) y otra de 400 (lote `HA-2026-0818`, orden `OC/2026/0048`). Meses después se descubre que las del lote `HA-2026-0818` se oxidan. ¿A quién llegaron?

Como el sistema gasta primero el lote más viejo con existencias (**PEPS** por lote: primero en entrar, primero en salir; en inglés *FIFO*, *first in, first out*), las 750 del lote normal se gastaron antes y las 400 chicas se empezaron a usar tarde: 26 bisagras el 30 de octubre y 208 el 16 de noviembre (el rastro dice 144 más 64). Solo se gastaron en roperos y gabinetes de cocina: tres órdenes de producción (`OP/2026/0039`, `OP/2026/0045` y `OP/2026/0047`), once entregas y **diez clientes**. Todavía quedaban en el almacén 166 bisagras sueltas y 73 muebles terminados con ellas (25 gabinetes bajos, 16 roperos y 32 gabinetes altos): esas unidades se pueden retirar antes de que salgan. Sin los lotes, la única opción habría sido llamar a todos los clientes que compraron un ropero o un gabinete desde agosto.

*Diagrama: **Trazabilidad hacia adelante del lote HA-2026-0818.** De izquierda a derecha: la compra `OC/2026/0048` a Herrajes Andinos del 18-08 (400 bisagras en el lote `HA-2026-0818`); las tres órdenes de producción que lo consumieron, `OP/2026/0039` (gabinetes bajos, 26 bisagras), `OP/2026/0045` (roperos, 144) y `OP/2026/0047` (gabinetes altos, 64); los muebles que salieron de cada una (32, 24 y 32) y sus destinos: 7 gabinetes bajos y 8 roperos entregados, que suman 11 entregas a 10 clientes, y 73 muebles todavía en el almacén. Una flecha punteada en sentido contrario muestra la trazabilidad hacia atrás, de un ropero entregado de vuelta a su compra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-diagrama-3))

> **Laboratorio interactivo: Retirada de un lote defectuoso**
>
> Elige un lote de bisagras (el chico y defectuoso, o el normal) y la dirección: hacia adelante (¿a qué muebles y clientes llegó?) o hacia atrás (de una orden de producción, ¿de qué lotes salió?). Mira el árbol del lote, cuántas unidades siguen en el almacén y cuántas salieron, y compara el alcance de los dos lotes.
>
> Los datos son los reales de `erp-ejemplo` al corte del 30-11-2026 (`python -m cap05.trazar_lote` los imprime): dos lotes de bisagras que llegaron el 18-08-2026 de Herrajes Andinos, uno de 750 (`OC/2026/0047`) y otro de 400 (`OC/2026/0048`). Que el lote de 400 sea el «defectuoso» es una suposición del ejercicio. Por seguridad, el laboratorio muestra cantidades de clientes y no sus nombres. Hacia atrás solo aparecen los dos lotes de bisagras: una orden de producción puede haber usado además otros lotes. Las dos órdenes de cocinas integrales (`OP/2026/0026` y `OP/2026/0029`) no consumieron bisagras sueltas, sino gabinetes del lote normal: por eso cuentan hacia adelante y no aparecen en la lista de «Hacia atrás».
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-lab-3

*Esta sección tiene código; si no programas, corre la práctica y mira la salida.* Los dos recorridos son métodos del modelo de lote, `trazar_adelante` y `trazar_atras`, que siguen los movimientos con el lote y, cuando llegan a una orden de producción, cambian al lote del producto fabricado.

### Práctica (en la terminal): Trazar un lote hacia adelante y hacia atrás

Vas a preguntarle a `erp-ejemplo` qué muebles y qué clientes tocó el lote de bisagras defectuoso, y de dónde salió un ropero. El programa lee la base (el entorno virtual activado y `erp.db` creada) y no escribe nada.

```
python -m cap05.trazar_lote HA-2026-0818
python -m cap05.trazar_lote OP/2026/0045 --atras
python -m cap05.trazar_lote HA-2026-0811
```

1. En la primera corrida, cuenta las órdenes de producción, las entregas y los clientes, y mira lo que todavía está en el almacén.
2. En la segunda, parte de un ropero y llega hasta la compra a Herrajes Andinos.
3. En la tercera, compara el alcance del lote normal con el del chico.

**Qué observar:** el lote chico llegó a 3 órdenes de producción, 11 entregas y 10 clientes; el normal, que se gastó antes y más, a muchas más (12 órdenes de producción, 101 entregas y 70 clientes). El tamaño del lote decide qué tan grande es la retirada. Y la trazabilidad hacia atrás termina siempre en una **recepción**: una compra, con su proveedor y su fecha. Los nombres de los clientes que imprime la primera corrida son filas de datos del ejemplo.

El proyecto no modela **números de serie** (*serial numbers*, un identificador por unidad: un ONT, un televisor) ni **fechas de vencimiento**; los ERP del mercado sí. Odoo, por ejemplo, permite rastrear por lote o por número de serie, guarda fechas de caducidad y retira primero lo que vence primero (**FEFO**, *first expired, first out*), como se explica en [su documentación de lotes y números de serie](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/product_management/product_tracking.html). Una clínica y una fábrica de alimentos viven de eso.

## Costeo: costo estándar, promedio ponderado y PEPS (FIFO), y el margen que cambia con cada uno

Contar unidades es la mitad del trabajo; la otra mitad es **valorarlas**: ¿cuánto vale lo que hay en el estante, y cuánto costó lo que se vendió? Si compras 20 lámparas a US$17,00, otras 20 a US$18,50 y otras 20 a US$20,00, y vendes 30, ¿cuánto costó cada una? Hay tres respuestas honestas, y cada una es un **método de costeo** (*costing method*):

- **Costo estándar** (*standard cost*): cada unidad vale un costo fijo, decidido de antemano (US$17,00), sin importar a cuánto se compró. Lo que se pagó de más o de menos es una **variación** que se analiza aparte.
- **Promedio ponderado** (*weighted average cost*): cada vez que entra mercancía se recalcula el costo medio de lo que hay: (20 × 17,00 + 20 × 18,50 + 20 × 20,00) ÷ 60 = US$18,50. Las salidas se valoran a ese promedio.
- **PEPS** (el de los lotes de la sección anterior): se gastan primero las unidades más viejas, con su costo. Las 30 lámparas vendidas son las 20 de US$17,00 y 10 de US$18,50: US$525,00.

Si vendes las 30 lámparas a US$32,00, el costo de ventas y el margen cambian con el método:

| Método | Costo de ventas | Margen | Valor que queda en el estante |
|---|---|---|---|
| Estándar (US$17,00) | 510,00 | 450,00 | 510,00 |
| Promedio ponderado | 555,00 | 405,00 | 555,00 |
| PEPS | 525,00 | 435,00 | 585,00 |

(Las compras de US$18,50 y US$20,00 son inventadas para el ejemplo; el estándar de la lámpara, US$17,00, es el del proyecto.) La mercancía y el dinero son los mismos; cambia el **momento** en que el costo pasa del inventario al costo de ventas. Con promedio y PEPS, costo de ventas más valor del estante suman siempre lo que se compró (US$1.110,00). Con el estándar, la diferencia con lo realmente pagado es una variación que hay que explicar.

*Diagrama: **Tres métodos, la misma venta.** Arriba, las tres compras de lámparas como tres bloques (20 a US$17,00, 20 a US$18,50 y 20 a US$20,00) y la venta de 30 unidades a US$32,00. Abajo, tres columnas, una por método: con el estándar, las 30 unidades salen a US$17,00 (US$510,00); con el promedio, a US$18,50 (US$555,00); con PEPS salen las 20 primeras y 10 de la segunda compra (US$525,00). Cada columna muestra el costo de ventas, el margen y lo que queda valorado en el estante.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-diagrama-4))

Cada categoría de productos de Muebles del Roble usa el método que le conviene: **madera y tableros, acabados, tapicería y reventa usan promedio ponderado** (el precio cambia poco entre compras y no importa cuál se gastó primero), **los herrajes usan PEPS** (llegan por lotes, y el lote más viejo es el que sale), y **los fabricados usan costo estándar**, con la variación al cerrar la orden de producción (lo verás en el [capítulo 6](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html)). Es un campo de la categoría, no del producto, y cambiarlo a mitad de año cambia el costo de ventas de los meses siguientes: una decisión contable, no del almacén.

Este costeo se aplica en la **valorización perpetua** (*perpetual inventory*): cada movimiento que cruza la puerta de la empresa se valora y **deja su asiento** (la contabilidad de la entrega de siete sillas de Benjamín Escalante, del [capítulo 3](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html), es el ejemplo):

| Cuenta | Debe | Haber |
|---|---|---|
| 5105 Costo de ventas | 389,90 |  |
| 1410 Inventario de productos terminados |  | 389,90 |

Son 7 sillas × US$55,70 de costo estándar. La contabilidad del inventario se explica en el [capítulo 9](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html). Aquí importa la consecuencia: el inventario al corte, US$46.119,15, se reparte así por categoría, y la suma por movimientos es igual a la suma de las cuentas `1405`, `1410` y `1420`:

| Categoría | Valor al corte |
|---|---|
| Muebles terminados | 18.812,78 |
| Maderas y tableros | 18.347,00 |
| Herrajes | 3.338,08 |
| Accesorios de reventa | 3.067,00 |
| Acabados y químicos | 2.165,79 |
| Tapicería | 388,50 |
| Subensambles | 0,00 |
| **Total** | **46.119,15** |

> **Laboratorio interactivo: Tres métodos de costeo**
>
> Registra tres compras de lámparas de mesa a precios distintos y una venta, y cambia entre estándar, promedio ponderado y PEPS. Mira el costo de venta, el margen y el valor que queda en el estante con cada método, y mueve los precios y el momento de la venta para ver cuándo se parecen y cuándo se separan.
>
> Es la Lámpara de mesa (`REV-001`), con precio de venta de US$32,00 y costo estándar de US$17,00 en el proyecto. **Los precios de la compra 2 (US$18,50) y la compra 3 (US$20,00) están inventados para el laboratorio**: en los datos, la lámpara se compró siempre al mismo precio. Cada compra es de 20 unidades. Con promedio ponderado, cada compra recalcula el costo medio de lo que hay; con PEPS, se gastan primero las unidades más viejas con su costo; con estándar, cada unidad vale US$17,00 y lo que se pagó de más o de menos es una variación de precio de compra.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-lab-2

## Inventario físico, ajustes y mermas

El libro dice cuánto *debería* haber; el estante dice cuánto *hay*. Rara vez coinciden: se rompe algo, se moja algo, alguien se equivoca al despachar. El **inventario físico** (*physical inventory*, *cycle count*) cuenta lo que hay y lo compara con el sistema. El **ajuste** registra la diferencia, y lo hace de la única forma que el libro permite: con un movimiento que compensa. Si se contaron menos unidades, sale una cantidad hacia la ubicación virtual de **Ajuste de inventario** o de **Pérdidas** (si el motivo es una **merma**, la pérdida natural); si se contaron más, entra desde ahí. Cada ajuste deja su asiento contra `5305 Pérdidas y ajustes de inventario`.

El caso de los tornillos: el 5 de septiembre de 2026, una gotera mojó las cajas y Casimiro contó y descartó 3.339 tornillos oxidados. Era un conteo físico con el motivo escrito en el ajuste `AJU/2026/0002`: 3.339 × US$0,04 = US$133,56 que salieron del inventario hacia Ajuste de inventario. Ese ajuste cambió el plan de producción: al quedar 400 tornillos disponibles, el MRP del capítulo 6 tuvo que sugerir comprar 12 para las mesas del hotel. Una corrección de inventario es una decisión de negocio.

Los ajustes de Muebles del Roble suman al corte US$2.009,84 en `5305`: el de los tornillos, ocho pequeñas mermas de fin de mes (un 1 % de algunos productos, en los conteos del 30 de septiembre y del 30 de octubre) y un conteo del 13 de octubre que encontró 33 sillas menos de las que decía el sistema (33 × US$55,70 = US$1.838,10, casi toda la cuenta). Esa cuenta es un indicador: si crece, el control del almacén tiene un problema.

Las reglas de este proceso son las del libro: el ajuste necesita su motivo, deja su rastro de auditoría (quién y cuándo) y solo lo hace alguien con permiso de almacén. Contar todo a la vez detiene el almacén; por eso los ERP ofrecen el **conteo cíclico**: contar un grupo de productos cada día, de modo que cada producto se cuenta varias veces al año sin cerrar.

## Cuánto y cuándo pedir: el lote económico y el inventario de seguridad están en Investigación de operaciones, cap. «Modelos de inventario»

Este capítulo explica cómo se *cuenta y se valora* el inventario, no cuánto conviene tener. Cuánto pedir cada vez (el **lote económico de pedido**, *economic order quantity*, EOQ) y cuánto guardar de reserva para la incertidumbre (el **inventario de seguridad**, *safety stock*) son modelos matemáticos del curso de Investigación de operaciones: [«Modelos de inventario»](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html). El ERP los usa como datos: el mínimo y el máximo de las reglas de reabastecimiento del [capítulo 4](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html) son los números que esos modelos calculan y que una persona carga.

## Del ERP al sistema de almacén (WMS): cuándo el ERP ya no alcanza

El inventario de un ERP sabe **qué hay y en qué ubicación**, y es suficiente cuando la ubicación es «el almacén» o una zona. Pero cuando el almacén tiene miles de posiciones, un **WMS** (*Warehouse Management System*, sistema de gestión de almacén) hace trabajo que el ERP no hace: ubicaciones a nivel de pasillo, estante y nivel; escaneo con lector de código de barras en cada paso; rutas de recolección optimizadas (*picking* por olas o por zonas); reposición de la zona de recolección desde la de reserva; asignación de la mejor ubicación para guardar (*slotting*); y desvío directo del camión que llega al que sale (*cross-docking*).

Un criterio práctico: el ERP alcanza mientras el almacén lo maneja una persona que conoce cada estante, como Casimiro. Se necesita un WMS cuando varias personas recolectan a la vez, cuando el costo de equivocarse de ubicación es alto o cuando el almacén es de otra empresa (un operador logístico) que atiende a varios clientes. Los dos sistemas se reparten el trabajo: el ERP sigue siendo dueño del **valor** (qué cuesta y qué asiento deja) y del **documento** (el pedido, la entrega), y el WMS, del **movimiento físico** dentro de las cuatro paredes. Se conectan por integración (el [capítulo 14](https://aaramirez.github.io/sistemas-erp/14-integraciones.html)): el ERP manda las entregas por preparar y el WMS devuelve lo que de verdad salió.

*Diagrama: **ERP y WMS: quién hace qué.** Dos columnas. A la izquierda, el inventario del ERP: documentos (pedido, entrega, recepción), existencias por ubicación, lotes, costeo y asientos, y reservas. A la derecha, el WMS: posiciones por pasillo y estante, escaneo, recolección por olas, reposición de la zona de recolección, *slotting* y *cross-docking*. En el centro, la integración: el ERP manda las órdenes de entrega y de recepción, y el WMS devuelve las cantidades confirmadas, que el ERP registra como movimientos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html#05-diagrama-5))

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región llevaba el inventario de equipos de cliente en una hoja: cuántos **ONT** había «en bodega». Cuando las instalaciones aumentaron, la hoja no explicaba dónde estaba cada equipo: en la bodega, en la camioneta de un técnico, en casa de un cliente o perdido. Al modelarlo como movimientos entre ubicaciones (bodega, camionetas, clientes, pérdidas) las existencias dejaron de ser una opinión: cada equipo tenía un recorrido, y lo «perdido» dejó de ser una cifra al cierre del mes para ser un movimiento con fecha y responsable.

> **En la práctica.** Los ERP del mercado comparten el modelo: **Odoo** llama *transferencias* (*transfers*) a los traslados, tiene ubicaciones virtuales para proveedores, clientes, producción y pérdidas, rutas de uno, dos y tres pasos, y estrategias de salida (*removal strategies*): PEPS (*FIFO*), UEPS (*LIFO*, *last in, first out*: el último en entrar es el primero en salir), FEFO y otras; **ERPNext** registra un *Stock Ledger Entry* por cada movimiento y valora con FIFO, con promedio móvil o con una tasa estándar; **SAP S/4HANA** y **Dynamics 365** separan el movimiento físico del valorado y trabajan con almacenes extendidos. La diferencia que importa es el método de costeo: lo elige la empresa, y los tres mercados lo ofrecen. **En otra empresa:** una distribuidora usa PEPS para productos que vencen, y una fábrica de cemento, promedio, porque los lotes no se distinguen.

Lo que te llevas: **las existencias no se guardan: se calculan sumando movimientos entre ubicaciones, y el costeo decide cuánto vale cada uno.**

### Pruébate

- **¿Por qué un producto del ERP no tiene una columna «existencia»?**
  Respuesta: Porque la existencia se calcula sumando los movimientos que entraron a una ubicación menos los que salieron. Guardar un número aparte invita a que se desactualice y se pierda el historial.
- **¿Qué pasa si te equivocas al registrar un movimiento?**
  Respuesta: No se edita ni se borra: se crea otro movimiento que lo compensa, y el libro conserva la historia completa.
- **¿Para qué sirven las ubicaciones virtuales como Proveedores o Pérdidas?**
  Respuesta: Para que todo movimiento tenga origen y destino: las unidades no aparecen ni desaparecen, vienen de un lugar y van a otro, aunque ese lugar no sea un estante.
- **Un camión trae 7 de las 12 unidades de una orden y la recepción es de dos pasos. ¿Qué mueve el segundo traslado?**
  Respuesta: Las 7 unidades que de verdad llegaron; el segundo traslado se crea solo al validar el primero, con lo recibido.
- **¿Por qué el lote chico de bisagras llegó a pocos clientes y el normal a muchos más?**
  Respuesta: Porque el sistema gasta primero el lote más viejo con existencias, y el chico se empezó a usar tarde: esa diferencia decide qué tan grande es la retirada.
- **Compras 20 unidades a 17, 20 a 18,50 y 20 a 20, y vendes 30. ¿Cuánto cuesta lo vendido con PEPS y con promedio?**
  Respuesta: Con PEPS, 20 × 17 + 10 × 18,50 = 525,00; con promedio, 30 × 18,50 = 555,00.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método UEPS (*LIFO*), por qué se usa en algunos países para calcular el costo y por qué las normas internacionales de información financiera (NIIF) no lo permiten?
   Pista: busca «LIFO IFRS prohibited IAS 2».
2. ¿Qué es el costo de aterrizaje (*landed cost*) y cómo se reparte el flete y el arancel en el costo de cada producto que se importa?
   Pista: busca «landed cost inventory valuation».
3. ¿Qué es la rotación de inventario y qué pasa con el capital de una empresa cuando es muy baja?
   Pista: busca «inventory turnover ratio».
4. ¿En qué se diferencian la variación de precio y la variación de cantidad (*price variance*, *usage variance*) de un costo estándar, y cada cuánto se revisa el estándar?
   Pista: busca «standard costing variance analysis».
5. ¿Qué es un código de barras GS1-128 y qué información de lote y vencimiento puede llevar?
   Pista: busca «GS1-128 application identifiers lote».

### Para saber más

- [Seguimiento de productos por lote y número de serie en Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/product_management/product_tracking.html) · referencia
- [Inventario de ERPNext: libro de existencias y valoración (inglés)](https://docs.erpnext.com/docs/user/manual/en/stock) · referencia
- [«Modelos de inventario», curso de Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) · lectura
- [«Transacciones y recuperación», curso de Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) · lectura
