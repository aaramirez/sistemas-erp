---
titulo: "Manufactura y planificación: listas de materiales, órdenes de producción y MRP"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Manufactura y planificación: listas de materiales, órdenes de producción y MRP

*El 7 de septiembre de 2026 el Hotel Brisas del Valle pide 20 mesas de comedor para el 25 y Fermín Maldonado, el jefe del taller, tiene 4 mesas terminadas, 3 tableros y 3 juegos de patas. Este capítulo muestra cómo el sistema convierte ese pedido en un plan: la receta de cada mueble, la orden que lo fabrica y el cálculo (el MRP) que dice qué fabricar, qué comprar y en qué fecha lanzarlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html.

Un pedido de 20 mesas parece sencillo hasta que alguien pregunta: ¿cuántos tablones hacen falta?, ¿hay tornillos?, ¿cuándo hay que empezar para llegar el 25? Antes del **ERP** (*enterprise resource planning*, el sistema que lleva en un solo lugar las ventas, las compras, el almacén y la contabilidad), Fermín Maldonado respondía con la memoria y con una libreta, y el costo de olvidar un tornillo era una mesa parada a medio armar. En este capítulo seguimos el caso del hotel hasta el final: el pedido `PV/2026/0298` del 7 de septiembre de 2026 por 20 **Mesas Comedor Roble 6 puestos** (`MUE-002`), por US$12.420,00 con IVA (impuesto al valor agregado, del 15 % en el ejemplo).

Es el capítulo donde el ERP se parece más a un **sistema que piensa**: toma lo que los clientes pidieron, lo que hay en el almacén y lo que ya viene en camino, y calcula qué falta, en qué orden y para cuándo. Esa idea tiene un nombre, el **MRP** (*Material Requirements Planning*, planificación de las necesidades de materiales), y una historia de más de medio siglo; el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) la cuenta. Aquí la usamos.

> **Imagínalo así.** Una receta de cocina te dice qué ingredientes y en qué cantidad. Si vas a cocinar para 20 personas, multiplicas, y si dentro de la receta hay otra receta (la salsa tiene su propia lista), multiplicas también hacia adentro. Después abres la despensa, restas lo que ya tienes y haces la lista del mercado. Como la masa tarda en subir, no empiezas el mismo día de la cena: cuentas hacia atrás desde la hora de servir. Eso es el MRP: **multiplicar la receta, restar la despensa, contar hacia atrás en el tiempo y escribir la lista de compras y de cocina**. Y como la salsa se hace antes del plato, el orden importa: primero se decide el plato final, después se calcula lo que necesita cada preparación.

*En otra empresa pasa lo mismo:* una panadería industrial tiene recetas con masas madre que se preparan antes; un fabricante de ropa tiene patrones, telas y botones; un constructor de módulos de vivienda, planos y materiales por módulo; un taller de computadores, tarjetas y componentes. Un operador de internet no fabrica, pero arma «paquetes de instalación» (un equipo terminal de fibra, el **ONT** o *optical network terminal*, más cable y conectores) que son listas de materiales sencillas.

## La lista de materiales (BOM) como receta: componentes, cantidades, niveles y subensambles

La **lista de materiales** (*bill of materials*, BOM) es la receta de un producto: qué componentes lleva y cuántos de cada uno. Cada línea dice «este producto lleva tanto de este componente». Y un componente puede tener su propia lista: es un **subensamble** (*subassembly*), una pieza que el taller hace antes y que luego entra al producto final. Así se arman los **niveles**: el producto terminado es el nivel 0; sus componentes, el 1; los componentes de los subensambles, el 2.

La mesa de comedor de Muebles del Roble tiene **tres niveles**:

- **Nivel 0:** `MUE-002` Mesa Comedor Roble 6 puestos. Lleva 1 tablero de mesa, 1 juego de patas, 16 tornillos, 4 escuadras de unión, 0,4 litros de barniz y 0,1 de cola.
- **Nivel 1:** lo que lleva la mesa: los dos subensambles, `SUB-001` Tablero de mesa y `SUB-002` Juego de patas, y los componentes que la mesa lleva directo (los 16 tornillos, las 4 escuadras, el barniz y la cola).
- **Nivel 2:** lo que llevan los subensambles: `SUB-001` Tablero de mesa (4 tablones de roble, 3 listones, 12 tornillos, 0,5 de barniz y 0,15 de cola) y `SUB-002` Juego de patas (1 tablón, 4 barras de roble, 4 patas niveladoras, 8 escuadras, 0,3 de barniz y 0,1 de cola). Es lo que se compra.

*Diagrama: **El árbol de la lista de materiales de la mesa.** En la raíz, `MUE-002` Mesa Comedor Roble 6 puestos. De ella salen dos subensambles en el nivel 1, `SUB-001` Tablero de mesa y `SUB-002` Juego de patas de mesa, y cuatro componentes directos: 16 tornillos `HER-003`, 4 escuadras `HER-007`, 0,4 de barniz `ACA-001` y 0,1 de cola `ACA-002`. De cada subensamble salen sus propios componentes en el nivel 2. Cada rama lleva su cantidad por unidad. Los tornillos aparecen en dos niveles: los 16 directos de la mesa son de nivel 1 y los 12 dentro de cada tablero, de nivel 2. Por eso el MRP los calcula al final, cuando ya sabe todo lo que se necesita.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-diagrama-1))

Hay una consecuencia que conviene ver desde el principio: un mismo producto puede aparecer **en más de un nivel**. Los tornillos `HER-003` entran directo a la mesa (16) y también dentro del tablero (12 por tablero). Para saber cuántos se necesitan hay que **explotar** (*explode*) la lista nivel por nivel: la **explosión de materiales** multiplica las cantidades hacia abajo hasta llegar a lo que se compra. Para las 20 mesas del hotel: 20 tableros y 20 juegos de patas; 20 × 16 + 20 × 12 = **560 tornillos**; 100 tablones; 60 listones; 80 barras; y así hasta el último tornillo.

> **Laboratorio interactivo: Explosión de materiales**
>
> Elige un pedido de mesas (empieza en 20, el del hotel) y mira el árbol de la lista de materiales multiplicarse nivel por nivel, hasta los tornillos y los tablones. Abajo, la lista de compras: cada componente del nivel más bajo con su cantidad total y su costo estándar. Cambia la cantidad y mira qué se multiplica y qué no.
>
> Es la lista de materiales real de la Mesa Comedor Roble 6 puestos (`MUE-002`) de `erp-ejemplo`, con los costos estándar de cada componente. El costo que ves es solo el de los **componentes comprados**: la mano de obra de los centros no está (la mesa cuesta en total US$277,15, de los cuales US$243,90 son componentes comprados). Por eso no coincide con los «materiales» de US$266,15 de la orden de producción, que cuentan los subensambles a su costo estándar completo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-lab-1

La BOM es un **dato maestro** (capítulo 2): vive en el módulo `manufactura` y sale de un archivo **CSV** (*comma-separated values*, texto con los valores separados por comas), `listas_materiales.csv`. Y se hereda el principio del capítulo 2: una receta mal cargada se equivoca en cada orden que la usa. Los ERP del mercado tienen lo mismo: en Odoo, «Listas de materiales» ([documentación](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/basic_setup/bill_configuration.html)); en ERPNext, *Bill of Materials* ([documentación](https://docs.erpnext.com/docs/user/manual/en/bill-of-materials)), que también permite varias versiones de una BOM.

## Rutas y centros de trabajo: operaciones, tiempos y capacidad

La receta dice *qué* lleva; falta decir *cómo* y *dónde se hace*. Un **centro de trabajo** (*work center*) es un lugar del taller con una capacidad y un costo. Muebles del Roble tiene dos:

| Centro de trabajo | Capacidad | Costo por hora |
|---|---|---|
| Corte y armado | 16 horas por día | US$9,50 |
| Lijado y barniz | 8 horas por día | US$8,00 |

La **capacidad** es el tiempo que un centro puede trabajar por día (16 horas son, por ejemplo, dos personas con turnos de 8). La **ruta** (*routing*) de un producto es la lista de sus **operaciones**, cada una con su centro y su tiempo. La de la mesa:

| Producto | Operación | Centro | Minutos |
|---|---|---|---|
| `MUE-002` Mesa | Ensamble de la mesa | Corte y armado | 40 |
| `MUE-002` Mesa | Retoque y barniz final | Lijado y barniz | 35 |
| `SUB-001` Tablero | Corte y encolado | Corte y armado | 55 |
| `SUB-001` Tablero | Lijado y barniz | Lijado y barniz | 40 |
| `SUB-002` Patas | Corte y ensamble | Corte y armado | 35 |
| `SUB-002` Patas | Lijado y barniz | Lijado y barniz | 20 |

*Diagrama: **Las rutas y los dos centros de trabajo.** A la izquierda, los dos centros como columnas con su capacidad (Corte y armado, 16 horas por día; Lijado y barniz, 8 horas por día). A la derecha, las operaciones de los tres productos de la mesa como bloques de ancho proporcional a sus minutos, colocados bajo el centro donde se hacen: el tablero pasa 55 minutos en corte y 40 en lijado; las patas, 35 y 20; la mesa, 40 y 35. Se ve de un vistazo que el lijado, con la mitad de capacidad, recibe casi tanto trabajo como el corte.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-diagrama-4))

Los tiempos permiten dos cálculos. El primero es la **mano de obra** de un producto (minutos × costo por hora del centro): la mesa cuesta 40 min × US$9,50 ÷ 60 + 35 min × US$8,00 ÷ 60 = US$11,00. El segundo es la **carga**: cuántas horas de cada centro exige un conjunto de órdenes, y si caben. Esa pregunta se retoma en la última sección.

## La orden de producción: consumir componentes, registrar tiempos y obtener el producto

La **orden de producción** (*manufacturing order*, MO) es el documento que dice «fabrica tantas unidades de este producto». Pasa por estados como los demás: `borrador` → `confirmada` → `en_proceso` → `hecha` (o `cancelada`). En `erp-ejemplo` hace cuatro cosas:

1. **Confirmar:** la orden recibe su número (`OP/2026/0019`), calcula los componentes multiplicando su BOM por la cantidad, y crea **dos traslados abiertos**: uno de *consumo* (de `WH/Stock` a la ubicación virtual Producción) y otro de *producción* (de Producción a `WH/Stock`). Aquí se ve la idea del capítulo anterior: fabricar es **mover inventario**; los componentes salen de Stock hacia el taller y el producto terminado vuelve de él.
2. **Consumir:** valida el traslado de consumo. Si falta algún componente, no se consume nada y el error dice cuál (por ejemplo, «faltan componentes: Juego de patas de mesa (12)»).
3. **Registrar tiempos:** el taller anota los minutos reales de cada centro.
4. **Producir:** valida el traslado de producción, calcula el costo real y cierra la orden.

Con los números de la orden `OP/2026/0019` (16 mesas del hotel, producidas el 22 de septiembre), los asientos que dejan esos pasos son:

| Traslado | Cuenta | Debe | Haber |
|---|---|---|---|
| Consumo `CON/2026/0019` | 1415 Inventario en proceso | 4.258,40 |  |
|  | 1412 Inventario de subensambles |  | 4.132,16 |
|  | 1405 Inventario de materias primas |  | 126,24 |
| Mano de obra | 1415 Inventario en proceso | 176,00 |  |
|  | 5225 Mano de obra aplicada |  | 176,00 |
| Producción `PRD/2026/0019` | 1410 Inventario de productos terminados | 4.434,40 |  |
|  | 1415 Inventario en proceso |  | 4.434,40 |

(El consumo se asienta en dos pares de líneas, subensambles y materias primas, que aquí se suman en una.) La cuenta `1415 Inventario en proceso` es el taller: recibe los componentes y la mano de obra, y entrega el mueble terminado; cuando la orden se cierra, su saldo es cero. Fíjate en que nadie escribió esos asientos: nacieron de mover componentes y registrar tiempos.

*Diagrama: **La orden de producción mueve inventario.** Una línea de tiempo con los cuatro pasos de `OP/2026/0019`. Arriba, los estados de la orden: borrador, confirmada, en proceso, hecha. Abajo, tres ubicaciones: `WH/Stock`, Producción y de nuevo `WH/Stock`. Al consumir, los componentes (16 tableros, 16 juegos de patas, 256 tornillos, 64 escuadras, 6,4 de barniz y 1,6 de cola) pasan de Stock a Producción; al registrar tiempos se acumulan 640 minutos en Corte y armado y 560 en Lijado y barniz; al producir, las 16 mesas pasan de Producción a Stock. Debajo de cada paso, el asiento que deja contra `1415 Inventario en proceso`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-diagrama-3))

En el proyecto, el método `hacer` recorre los cuatro pasos de una vez; es lo que usa la simulación. En un taller real cada paso ocurre en un momento distinto y por una persona distinta, y la orden puede quedarse esperando: la del hotel no pudo consumir hasta que los subensambles estuvieran listos, y por eso las órdenes de los subensambles se ejecutan primero.

## El MRP paso a paso: demanda, existencias, explosión de materiales, desfase por tiempo de entrega y órdenes sugeridas

El **MRP** responde tres preguntas: ¿qué se necesita?, ¿cuánto de eso ya tenemos o viene en camino?, ¿qué falta y cuándo hay que pedirlo o empezarlo? En `erp-ejemplo` lo ejecuta el método `planificar` de las sugerencias, y sigue siempre estos pasos:

1. **Demanda:** los pedidos de venta confirmados con cantidad pendiente de entregar, cada uno con su fecha de entrega. Para el hotel: 20 `MUE-002` el 25 de septiembre.
2. **Existencias:** lo que hay en el almacén, más las **recepciones programadas** (*scheduled receipts*: órdenes de compra y de producción abiertas, con su fecha prevista). El 7 de septiembre había 4 mesas terminadas, 3 tableros de mesa, 3 juegos de patas y, después de la gotera, 400 tornillos.
3. **Necesidad neta** (*net requirement*): demanda menos existencias. 20 mesas menos 4 en el almacén: faltan **16**.
4. **Desfase por tiempo de entrega** (*lead time offset*): la orden hay que lanzarla antes de la fecha de necesidad, tanto como tarda en fabricarse o llegar. La mesa tarda 3 días: lanzar el 22 de septiembre.
5. **Explosión:** una orden de producción sugerida **crea demanda de sus componentes**, con la fecha en que se lanza. Las 16 mesas piden 16 tableros y 16 juegos de patas el 22; con 3 de cada uno en el almacén faltan **13 y 13**. Tardan 2 días: lanzar el 20 de septiembre.
6. **Nivel siguiente:** esos 13 tableros piden 13 × 12 = 156 tornillos el 20 de septiembre y las 16 mesas piden 16 × 16 = 256 el 22: en total 412. Con 400 en el almacén faltan **12**. Los tornillos se compran con 7 días de plazo (los que dice la tarifa del proveedor): lanzar el **15 de septiembre**.

*Diagrama: **El MRP del pedido del hotel, de derecha a izquierda en el tiempo.** Un eje de fechas del 13 al 26 de septiembre de 2026. A la derecha, la entrega del 25 de septiembre. Hacia la izquierda, cada orden sugerida es una barra con su duración: la de 16 mesas del 22 al 25 (3 días); las de 13 tableros y 13 juegos de patas, del 20 al 22 (2 días); y la compra de 12 tornillos, del 15 al 22 (7 días). Los niveles están en tres filas, de arriba hacia abajo: producto final, subensambles, material comprado. Una nota señala que el 20 de septiembre de 2026 es domingo: el MRP ignora el calendario de trabajo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-diagrama-2))

El resultado, que el proyecto imprime en `python -m erp.resumen`, son cuatro **órdenes sugeridas**: producir 16 `MUE-002` (lanzar el 22), producir 13 `SUB-001` y 13 `SUB-002` (el 20) y comprar 12 `HER-003` (el 15). Son propuestas, no órdenes: una persona revisa y **convierte** cada una. Convertir una sugerencia de producción crea y confirma la orden; convertir una de compra crea una solicitud que entra al flujo de aprobación del [capítulo 4](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html). Aquí se ejecutaron `OP/2026/0017` (13 tableros), `OP/2026/0018` (13 juegos de patas) y `OP/2026/0019` (16 mesas), y la solicitud `SOL/2026/0079` por 12 tornillos que Amalia aprobó y se volvió la orden `OC/2026/0080`. La entrega `ENT/2026/0298` salió el 25 de septiembre y la factura `FAC/2026/0392` (US$12.420,00) quedó pagada.

El orden en que el MRP procesa los productos importa, y es la clave del cálculo. Los tornillos reciben demanda de **dos** sitios: de la mesa (un producto de nivel 0) y de los tableros (productos de nivel 1). Para saber cuántos faltan hay que haber calculado antes todo lo que los usa. Por eso cada producto recibe un **código de nivel bajo** (*low-level code*): el nivel más profundo en el que aparece, y el MRP procesa por nivel, de arriba hacia abajo. Si se procesaran los tornillos en cuanto se descubren, con solo la demanda de la mesa (256 de 400), se concluiría que alcanzan y se perdería la compra.

> **Laboratorio interactivo: MRP en una línea de tiempo**
>
> Mueve las existencias de mesas, tableros, patas y tornillos y los tiempos de entrega, y mira cómo se desplazan las órdenes sugeridas de producción y de compra sobre la línea de tiempo del 7 al 25 de septiembre. Con los valores del caso reales (4, 3, 3 y 400) aparecen las cuatro órdenes del hotel: 16 mesas, 13 tableros, 13 juegos de patas y 12 tornillos.
>
> Reproduce el cálculo de `planificar()` para el pedido del hotel (`PV/2026/0298`, hecho el 7 de septiembre para el 25) con las listas de materiales reales de la mesa: cada mesa lleva 1 tablero, 1 juego de patas y 16 tornillos, y cada tablero lleva 12 tornillos. Los valores por defecto (4, 3, 3 y 400 en el almacén; plazos de 3, 2 y 7 días) son los del caso. Los demás valores que muevas son de práctica. El MRP cuenta días corridos: no sabe que el 20 de septiembre es domingo, ni cuánta capacidad tiene el taller.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-lab-2

*Esta sección tiene código; si no programas, lee el primer párrafo de cada práctica y mira las salidas.* El núcleo es un bucle sobre los productos por nivel que resta existencias de la demanda y la empuja hacia abajo:

```
for fecha, cantidad, origen in sorted(demanda[producto]):
    if disponible >= cantidad:                 # alcanza: se gasta y se sigue
        disponible -= cantidad
        continue
    falta = cantidad - max(disponible, 0)      # lo que no alcanza
    disponible = 0                             # lo poco que había ya se gastó
    lanzar = fecha - timedelta(days=plazo)     # el desfase por tiempo de entrega
    # se sugiere una orden y, si se fabrica, su lista crea demanda de componentes en la fecha de lanzamiento
```

El fragmento está simplificado: el planificador real también cuenta como demanda los componentes que todavía faltan por consumir de las órdenes de producción ya confirmadas, no solo los de las sugeridas.

### Práctica (en la terminal): Un MRP de juguete

Vas a correr un MRP sin base de datos, de unas 60 líneas, con las listas de materiales y los tiempos del pedido del hotel, y a romperlo a propósito para ver por qué importa el orden de los niveles. Corre los comandos desde la raíz de `erp-ejemplo`; solo necesita Python (no el entorno virtual): usa las cifras del caso, y las existencias de los componentes que no escasean son inventadas y de sobra.

```
python -m cap06.mrp_juguete
python -m cap06.mrp_juguete --sin-nivel
```

1. En la primera corrida, lee las cuatro líneas: nivel, producto, qué se sugiere, cuánto y cuándo lanzarlo. Compara con las cifras del hotel.
2. En la segunda, el programa procesa los productos por orden de código, sin mirar el nivel. Compara las dos salidas.
3. Abre `cap06/mrp_juguete.py` y busca dónde se calcula el nivel de cada producto (`niveles`).

**Qué observar:** la primera corrida da las cuatro órdenes del hotel (16 mesas el 22, 13 y 13 subensambles el 20 y 12 tornillos el 15). La segunda **pierde la compra de tornillos** y termina con «No se sugiere comprar nada»: procesó los tornillos con solo la demanda de la mesa (256 de 400) y cuando los tableros agregaron 156 más ya los había dado por cubiertos. Ese es el error silencioso del MRP sin nivel bajo: el plan parece correcto y el taller se queda sin tornillos el 22.

### Práctica (en la terminal): La lista de materiales de una mesa nueva y el planificador

Vas a crear en `erp-ejemplo` una mesa de comedor de 4 puestos (un producto **inventado** para la práctica, `MUE-020`), darle su lista de materiales y su ruta, pedir 12 para el hotel y correr el planificador. Corre los comandos desde la raíz de `erp-ejemplo`, con el entorno virtual activado y la base creada. El programa usa la fecha de corte (30-11-2026) y **no guarda nada**: tu `erp.db` queda igual.

```
python -m cap06.mesa_nueva
python -m cap06.mesa_nueva --cantidad 30 --entrega 2026-12-21
```

1. Lee la explosión de una unidad: la mesa nueva reúsa el juego de patas `SUB-002` de la mesa grande, y por eso aparecen niveles.
2. Mira las órdenes que sugiere el planificador, su nivel y su fecha de lanzamiento, y la fecha en que las lanzaría.
3. En la segunda corrida, con 30 mesas, el planificador sugiere además una **compra**: lee de qué producto.
4. Fíjate en el final: las órdenes se ejecutan de abajo hacia arriba, y la de la mesa puede quedarse esperando.

**Qué observar:** con 12 mesas el planificador sugiere solo dos órdenes de producción (la mesa y sus patas) porque lo demás alcanza en el almacén; con 30, los tablones ya no alcanzan y aparece la compra de 13 `MAD-001`, que impide ejecutar la orden de la mesa: «faltan componentes: Tablón de roble 2" (13)». Es el MRP en pequeño: el plan lo dicen los pedidos, el almacén y los tiempos, no la intuición. El costo estándar que calcula el ERP para la mesa nueva (US$201,74 contra un precio de venta de US$410,00) sale de la lista: lo que cuestan los componentes más la mano de obra de la ruta.

## Fabricar contra pedido o contra almacén, y el plan maestro de producción

Hay dos formas de decidir *cuándo* fabricar. **Contra pedido** (*make-to-order*): se espera a que el cliente pida y entonces se fabrica; es el caso del hotel, y el MRP es el que lo traduce a órdenes. Ventaja: no se guardan muebles que nadie compra. Desventaja: el cliente espera. **Contra almacén** (*make-to-stock*): se fabrica antes de que lo pidan, para tener producto terminado en el estante; ventaja: la entrega es inmediata; desventaja: si el pronóstico falla, el dinero queda dormido.

Muebles del Roble hace las dos. De las 48 órdenes de producción, **33 son de reposición del stock**: el taller repone los muebles de alta rotación (la silla, la mesa de centro, el ropero, los gabinetes) cuando lo proyectado baja de un mínimo, en lotes: por ejemplo, 24 mesas cuando bajan de 4 o 60 sillas cuando bajan de 14. Las demás son para pedidos grandes o proyectos (el hotel, la Constructora Altamira, un faltante de Benjamín Escalante) o para los subensambles de esas órdenes. El caso del hotel dejó las mesas del almacén en cero, por debajo del mínimo de 4: el 24 de septiembre el taller ordenó 24 mesas de **reposición** (`OP/2026/0022`) y, para ellas, 24 tableros (`OP/2026/0020`) y 24 juegos de patas (`OP/2026/0021`).

Un **plan maestro de producción** (*master production schedule*, MPS) es el calendario de qué producto terminado se va a fabricar, cuántas unidades y en qué semana. Se alimenta de los pedidos confirmados y del pronóstico, y alimenta al MRP, que calcula los componentes. Fuera del ERP pequeño del curso, es el lugar donde ventas y producción negocian: ¿prometemos 20 mesas para el 25 o para el 2? El proyecto no tiene un módulo de MPS: la reposición del stock hace de plan maestro mínimo.

## El costo de un producto fabricado: materiales, mano de obra y costos indirectos

Lo que cuesta un mueble fabricado tiene tres partes: **materiales** (los componentes que se consumieron), **mano de obra** (el tiempo de los centros por su costo por hora) y **costos indirectos** (luz, alquiler del taller, depreciación de las máquinas, supervisión). En `erp-ejemplo` los indirectos no se modelan por separado: se asume que cada centro los lleva incorporados en su costo por hora.

Como los productos fabricados usan **costo estándar** (capítulo 5), el costo de la mesa se calcula una vez, de abajo hacia arriba: primero los subensambles y después la mesa, porque la mesa suma el costo de sus subensambles.

| Producto | Materiales | Mano de obra | Costo estándar |
|---|---|---|---|
| `SUB-001` Tablero de mesa | 168,26 | 14,04 | 182,30 |
| `SUB-002` Juego de patas | 67,75 | 8,21 | 75,96 |
| `MUE-002` Mesa de comedor | 266,15 | 11,00 | 277,15 |

(Los materiales de la mesa incluyen los dos subensambles: 182,30 + 75,96 = 258,26, más 7,89 de tornillos, escuadras, barniz y cola.) Al cerrar la orden, el ERP compara lo que **realmente** costó con el estándar: la diferencia es la **variación**, y va a la cuenta `5120 Variación de costo de producción`. La orden de las 16 mesas del hotel no tuvo variación (los 4.258,40 de materiales más 176,00 de mano de obra dan exactamente los 4.434,40 del estándar). En cambio, `OP/2026/0020`, de 24 tableros, costó 4.038,12 de materiales y 382,83 de mano de obra contra un estándar de 4.375,20: **variación de 45,75** a la cuenta de gasto, porque el taller tardó más que el tiempo de la ruta. La suma de las 48 órdenes deja US$389,12 en `5120`.

*Diagrama: **De qué está hecho el costo de una mesa.** Una barra horizontal apilada del costo estándar de US$277,15 de la mesa de comedor, dividida en dos tramos: materiales (US$266,15) y mano de obra (US$11,00). Los materiales se abren en sus partes: el tablero de mesa (US$182,30), el juego de patas (US$75,96) y los herrajes, el barniz y la cola de la mesa (US$7,89). A su vez, el tablero y las patas se abren en sus propios materiales y mano de obra. Debajo, una nota de la variación de `OP/2026/0020`: 4.420,95 de costo real contra 4.375,20 de estándar, es decir 45,75.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-diagrama-5))

Este es uno de los lugares donde el ERP gana contra la hoja de cálculo: el costo de un mueble cambia cuando cambia el precio de un tablón, y recalcular a mano veinte recetas encadenadas es un error esperando ocurrir. En el proyecto basta llamar `recalcular_costos` para repetirlo.

## Por qué el MRP ignora la capacidad y cómo se optimiza de verdad (la programación lineal y entera está en Investigación de operaciones)

El MRP calcula **cuándo** hay que lanzar cada orden, pero supone que el taller puede hacer todo lo que se le pida. Se le llama planificación con **capacidad infinita**. El plan del hotel lo muestra: el MRP dice que los subensambles se lancen el 20 de septiembre, un domingo, porque cuenta días corridos y no sabe que el taller descansa. Y no se pregunta si Lijado y barniz, con 8 horas diarias, puede con todo lo que el plan le encarga.

La **carga** de un centro es la suma de los minutos que le piden las órdenes. El plan del hotel (16 mesas, 13 tableros, 13 juegos de patas) pide 1.810 minutos a Corte y armado (30,2 horas, 1,9 días de su capacidad) y 1.340 a Lijado y barniz (22,3 horas: **2,8 días** de sus 8 horas diarias). El **cuello de botella** (*bottleneck*) es el lijado, aunque la mitad del trabajo parece estar en el corte. Y si en la misma semana se suma la reposición del 24 de septiembre (24 mesas, 24 tableros y 24 juegos de patas), el lijado llega a 60,3 horas (**7,5 días** de sus 8 horas) y el corte a 82,2 (5,1 días): ningún plan de una semana cabe.

> **Laboratorio interactivo: Capacidad del taller**
>
> Carga órdenes de mesas, tableros, patas, sillas y roperos en los dos centros de trabajo y mira cuántas horas pide cada uno contra lo que puede dar en los días que tienes. Encuentra el cuello de botella y mira qué pasa al subir los días disponibles o cuando una sola orden grande llega a la semana. El primer botón carga el plan del hotel; el segundo, el hotel más la reposición del 24 de septiembre.
>
> Los minutos por unidad son los de las rutas reales de `erp-ejemplo` (por ejemplo, la mesa pide 40 minutos de Corte y armado y 35 de Lijado y barniz; el tablero, 55 y 40; las patas, 35 y 20; la silla, 25 y 20; el ropero, 100 y 55). La capacidad de Corte y armado es de 16 horas por día; la de Lijado y barniz, de 8. Los **«días disponibles» y las horas extra del lijado son de práctica**: el MRP del proyecto no usa calendario. El segundo botón suma la reposición del 24-09 (24 mesas, 24 tableros y 24 patas).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html#06-lab-3

MRP II (*Manufacturing Resource Planning*, el MRP extendido de Oliver Wight) agregó una verificación de capacidad **después** de calcular el plan (*capacity requirements planning*): si un centro se pasa, alguien mueve órdenes a mano. Los sistemas de **planificación y programación avanzada** (*advanced planning and scheduling*, APS) hacen lo contrario: tratan el taller como un problema de **optimización** con restricciones, y buscan el mejor calendario dadas las capacidades, los costos de cambio entre productos y las fechas de entrega. Eso es **programación lineal y entera**, que se estudia en el curso de Investigación de operaciones: [programación lineal](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) y [programación entera](https://aaramirez.github.io/investigacion-de-operaciones/05-programacion-entera.html). El ERP pequeño no la usa; un ERP grande la ofrece como módulo aparte o por integración.

Antes de optimizar, conviene mirar la carga: casi siempre el plan se arregla con una conversación (hacer el barniz de la mesa en otro turno, mover la entrega dos días) y no con un algoritmo.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región armaba en bodega «kits de instalación»: un equipo terminal, patch cords y conectores según el tipo de vivienda. Sin lista de materiales, el kit lo armaba quien se acordaba, y en un mes de mucha instalación faltaban conectores justo a mitad de la semana. Al definir cada kit como una lista de materiales y calcular los componentes a partir de las instalaciones agendadas de las dos semanas siguientes, las compras de conectores se adelantaron a la necesidad y las instalaciones dejaron de aplazarse por una pieza de unos centavos.

> **En la práctica.** Todos los ERP del mercado tienen el módulo de manufactura y el MRP. **Odoo** lo ofrece en la aplicación Fabricación con listas de materiales, centros de trabajo, órdenes de fabricación y un planificador que genera las órdenes de compra y de fabricación ([documentación](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing.html)). **ERPNext** tiene el *Production Plan*, que explota las BOM y genera solicitudes de material y órdenes de trabajo ([documentación](https://docs.erpnext.com/docs/user/manual/en/production-plan)). **SAP S/4HANA** y **Oracle** ofrecen su propia ejecución del MRP y de la planificación avanzada, y **Dynamics 365** tiene planificación maestra. **En otra empresa:** un fabricante de ropa usa MRP para telas y botones por temporada; un hospital, para el kit quirúrgico de cada cirugía agendada.

Lo que te llevas: **el MRP resta lo que hay de lo que hace falta, nivel por nivel y hacia atrás en el tiempo, y convierte un pedido en un plan de compras y producción.**

### Pruébate

- **¿Qué es un subensamble y por qué hace que la lista de materiales tenga niveles?**
  Respuesta: Es una pieza que se fabrica antes y entra al producto final: tiene su propia lista, y esa lista dentro de otra forma un nivel más.
- **La mesa lleva 16 tornillos y cada tablero de mesa, 12. ¿Cuántos tornillos pide un pedido de 20 mesas?**
  Respuesta: 20 × 16 + 20 × 12 = 560: 320 de la mesa y 240 de los 20 tableros.
- **Hay 4 mesas en el almacén y el pedido es de 20. ¿Cuántas sugiere producir el MRP y por qué no 20?**
  Respuesta: 16: el MRP resta lo que ya hay (la necesidad neta es 20 − 4).
- **¿Qué significa «desfase por tiempo de entrega» y qué fecha de lanzamiento le sale a la compra de tornillos si se necesitan el 22 de septiembre y el proveedor tarda 7 días?**
  Respuesta: Que la orden se lanza antes de la fecha de necesidad, tanto como tarda en hacerse o llegar: el 15 de septiembre.
- **¿Por qué el MRP procesa los productos por nivel, de arriba hacia abajo?**
  Respuesta: Porque un producto puede recibir demanda de varios niveles: hasta no calcular todo lo que lo usa, no se sabe cuánto falta.
- **¿Qué es el código de nivel bajo (*low-level code*) y cuánto vale el de los tornillos `HER-003`?**
  Respuesta: El nivel más profundo en el que aparece un producto: los tornillos están en el nivel 1 (directos de la mesa) y en el 2 (dentro del tablero), así que su código es 2 y el MRP los procesa después de los tableros.
- **¿Qué cuenta recibe la variación entre el costo real y el estándar de una orden de producción y de dónde sale?**
  Respuesta: La cuenta `5120 Variación de costo de producción`: es la diferencia entre materiales y mano de obra reales y el costo estándar de lo producido.
- **¿Por qué se dice que el MRP «ignora la capacidad»?**
  Respuesta: Porque calcula qué y cuándo, pero supone que el taller puede hacerlo: no revisa si un centro de trabajo tiene horas para la carga que le toca.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Cuando el MRP sugiere comprar 12 tornillos, ¿cómo se sabe para qué pedidos se compran? Esa trazabilidad entre la necesidad y su origen se llama *pegging* (anclaje).
   Pista: busca «MRP pegging».
2. ¿Qué es el *kanban* y en qué se diferencia de planificar con MRP (empujar contra jalar)?
   Pista: busca «push vs pull production kanban MRP».
3. ¿Qué es el dimensionamiento de lotes (*lot sizing*) y qué reglas existen (lote por lote, cantidad fija, periodo fijo)?
   Pista: busca «MRP lot sizing rules».
4. ¿Qué es la teoría de las restricciones (*theory of constraints*) y por qué se concentra en el cuello de botella?
   Pista: busca «theory of constraints Goldratt bottleneck».
5. ¿Qué es la eficiencia general de los equipos (*overall equipment effectiveness*, OEE) y cómo se mide?
   Pista: busca «OEE overall equipment effectiveness».

### Para saber más

- [Fabricación en Odoo 19: listas de materiales (inglés)](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/basic_setup/bill_configuration.html) · referencia
- [Lista de materiales en ERPNext (inglés)](https://docs.erpnext.com/docs/user/manual/en/bill-of-materials) · referencia
- [Plan de producción en ERPNext (inglés)](https://docs.erpnext.com/docs/user/manual/en/production-plan) · referencia
- [«Programación lineal», curso de Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/02-programacion-lineal.html) · lectura
