---
titulo: "Implantar y migrar: fases, datos, pruebas, salida en vivo y por qué fracasan"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Implantar y migrar: fases, datos, pruebas, salida en vivo y por qué fracasan

*El miércoles 1 de julio de 2026 Muebles del Roble dejó sus hojas de cálculo y abrió el día en el ERP, con sus saldos al 30 de junio. Este capítulo reconstruye cómo se hizo: las fases del proyecto, la migración de datos con su informe de cuadre, las pruebas, la salida en vivo y lo que cuentan los casos públicos de implantaciones que salieron mal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html.

El martes 30 de junio de 2026, a las seis de la tarde, Casimiro Zúñiga cerró el último conteo del almacén y Amalia Cifuentes guardó la última copia de las tres hojas: ventas, almacén y contabilidad. A la mañana siguiente, Abigail Cordero vendió una silla en la tienda y el pedido nació en el **ERP** (*enterprise resource planning*, el sistema que lleva la empresa). Todo lo que había en medio, seis meses de trabajo, de enero a junio de 2026, es lo que este capítulo cuenta; Teodoro había elegido el ERP a fines de 2025, como se cuenta en el [capítulo 15](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html). Los capítulos 1 a 14 mostraron el sistema ya funcionando; este reconstruye **cómo llegó a funcionar**, porque la mayoría de los ERP que fracasan no fracasan por el software, sino por el proyecto, los datos y las personas.

> **Imagínalo así.** Una mudanza. Antes de cargar el camión decides qué te llevas y qué regalas, embalas por habitación, rotulas las cajas, haces un primer viaje con lo que menos necesitas para probar la ruta y el día de la mudanza llegas con los muebles en el orden en que se van a armar. Si cargas todo sin mirar, descubres en la casa nueva que las patas de la mesa quedaron en otra caja. Una implantación es una mudanza de la empresa entera, con la diferencia de que la empresa no puede cerrar mientras se muda.

*En otra empresa pasa lo mismo:* una distribuidora migra su catálogo de miles de productos y sus precios por cliente; un operador de internet, sus clientes con sus planes y su facturación en curso; una clínica, historias clínicas que no se pueden perder; una constructora, sus obras abiertas con lo ya facturado y lo que falta. La forma del proyecto es la misma; cambia qué dato no puede fallar.

## Las fases de una implantación

Una **implantación** (*implementation*) es el proyecto que pone un ERP a funcionar en una empresa. Casi todas tienen seis fases, aunque cada consultora les ponga otros nombres:

1. **Diagnóstico** (*discovery*): se levantan los procesos reales y se miden los datos. En Muebles del Roble, aquí apareció lo que mostró el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html): tres hojas que decían tres cosas distintas de las mismas sillas.
2. **Diseño** (*design*): se decide qué se configura, qué se programa y qué proceso cambia. Es la fase de las decisiones difíciles, como la de si la empresa cambia su manera de trabajar o si cambia el sistema ([capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html)).
3. **Construcción** (*build*): se configura el ERP, se escriben los conectores y se prepara la carga de datos.
4. **Pruebas** (*testing*): se comprueba que cada pieza funciona, que juntas funcionan, que los usuarios pueden hacer su trabajo y que los datos migran completos.
5. **Salida en vivo** (*go-live*): el día en que la empresa deja el sistema viejo y opera con el nuevo.
6. **Estabilización** (*hypercare*, «cuidado intensivo»): las primeras semanas con soporte reforzado, ajustes y la corrección de lo que ningún ensayo mostró.

*Diagrama: **Las fases de la implantación de Muebles del Roble.** De izquierda a derecha: diagnóstico, diseño, construcción, pruebas, salida en vivo y estabilización, con quién la lleva y qué se entrega. El calendario es **inventado para el curso**; solo la salida, el 1 de julio de 2026, es dato de la historia. En el centro, el ciclo del ensayo de migración, que se repite: cargar, cuadrar, anotar los errores, limpiar y volver a cargar, hasta que un ensayo cuadre entero.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-diagrama-1))

Los protagonistas son los de siempre: **Teodoro** patrocina y decide, **Hernán Villalobos** (administrador del ERP) escribe los conectores y la migración, **Trinidad Ugalde**, de **Implanta Consultores**, lleva el diseño funcional, y cada jefe de área, Abigail, Casimiro, Yolanda, Fermín, Wilmer y Fabiola, es dueño de su proceso y prueba lo suyo. Amalia es dueña de los saldos: ella firma que los números del sistema nuevo son los de la contabilidad.

## Metodologías: cascada, ágil y la implantación por oleadas

La **cascada** (*waterfall*) hace las fases una tras otra y cada una termina con un documento que se aprueba antes de pasar a la siguiente. Es predecible y entiende bien los proyectos con una fecha dura, y falla cuando los requisitos cambian a mitad de camino. El **ágil** (*agile*) trabaja en ciclos cortos, con una demostración al final de cada uno, y deja corregir el rumbo; falla cuando los usuarios no tienen tiempo de participar o cuando un dato de entrada, como los saldos, no se puede decidir por partes.

En un ERP casi siempre se mezclan: **ágil para configurar y construir** (cada área ve su proceso funcionando cada pocas semanas y corrige) y **cascada para los datos y la salida** (el orden de carga y el día del cambio no se improvisan). La **implantación por oleadas** (*phased rollout*) es otra cosa: no es una forma de trabajar el proyecto, sino de repartir el cambio, una sede o una empresa a la vez, de modo que lo aprendido en la primera oleada sirva a la siguiente. Muebles del Roble Sur, la segunda sociedad del [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html), fue en la práctica la segunda oleada: abrió el 1 de octubre de 2026 sobre un sistema que ya estaba en marcha.

## Migrar datos: maestros, saldos iniciales e historial

**Migrar** (*migrate*) es llevar los datos del sistema viejo, aquí las hojas de cálculo, al nuevo. Es la parte que más se subestima, y se hace en cuatro verbos: **limpiar** el origen, **mapear** cada columna al campo que le toca, **cargar** y **cuadrar** (comprobar que lo cargado es lo que había). Hay tres clases de dato y cada una se trata distinto:

- **Maestros** (*master data*): productos, clientes, proveedores, listas de materiales. Se migran **completos y limpios**: ya vimos en el [capítulo 2](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html) que un maestro sucio contamina cada documento. La limpieza de los duplicados de `clientes_viejo.csv` se hizo antes de cargar.
- **Saldos iniciales** (*opening balances*): cuánto había en cada producto, cuánto debía cada cliente, cuánto se le debía a cada proveedor y cuánto había en el banco **al día del corte**, el 30 de junio de 2026. Son lo mínimo que el sistema nuevo necesita para operar el primer día.
- **Historial** (*history*): lo que pasó antes. Aquí hay una decisión y la de Muebles del Roble fue **no migrarlo**: las ventas, compras y movimientos de enero a junio son pedidos que ya se entregaron y se cobraron; cargarlos como documentos obligaría a inventar entregas y facturas que duplicarían los saldos. Se quedaron en las hojas, en solo lectura, para consultar. Migrar el historial cuesta mucho y rara vez se necesita; cuando sí, se carga como un dato de consulta, no como documentos vivos.

### El orden: las dependencias mandan

Cada dato apunta a otros: un producto apunta a su categoría; la tarifa de un proveedor, a un producto y a un tercero; un saldo de inventario, a un producto, a un almacén y a una cuenta. **No se puede cargar un dato antes de aquello a lo que apunta.** El orden de Muebles del Roble sale directo de esas dependencias.

*Diagrama: **El orden de la migración de Muebles del Roble.** Un grafo de izquierda a derecha. Primero los módulos instalados y el plan de cuentas (64 cuentas, que vienen con la localización). Luego las categorías (10 filas) y los terceros (186). De las categorías salen los productos (69); de los productos, las listas de materiales (9 productos fabricados), las tarifas de proveedor (58, que también dependen de los terceros) y los saldos de inventario (57 productos), que además dependen del almacén y sus ubicaciones (un almacén principal, que no depende de nada). La línea punteada dice que las listas van antes de los saldos, porque el costo estándar de lo fabricado sale de ellas. De los terceros salen las facturas abiertas (6 de clientes, 3 de proveedores) y de estas y del banco, el asiento de apertura. Al final, el informe de cuadre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-diagrama-2))

> **Laboratorio interactivo: Plan de migración**
>
> Elige el orden de carga de las entidades de Muebles del Roble y mira qué cargas fallan porque todavía no existe aquello a lo que apuntan. Prueba también migrar el historial de ventas y mira por qué sobra.
>
> Son las entidades que carga el programa de la práctica sobre una base vacía (con sus módulos instalados). Las cifras son las de las hojas de Muebles del Roble: 10 categorías, 69 productos, 186 terceros, 58 tarifas, 9 listas de materiales, 57 saldos de inventario, 6 facturas de clientes y 3 de proveedores. Los mensajes de falla imitan los del importador del proyecto. Tocar es suficiente; no hace falta arrastrar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-lab-1

*Esta sección tiene código; si no programas, lee el párrafo siguiente y salta a la práctica.* El programa de la práctica carga cada maestro con el mismo importador que usa `python -m erp.importar`, en el orden de las dependencias y contando, por archivo, filas leídas, creadas y rechazadas:

```
MAESTRO_EN_ORDEN = [("producto.categoria", "categorias.csv"), ("producto.producto", "productos.csv"),
                    ("base.tercero", "terceros.csv"), ("compras.tarifa", "tarifas_proveedor.csv")]

def cargar_maestros(env, orden):
    resultado = {}
    for modelo, archivo in orden:
        r = importar_csv(env, modelo, MAESTROS / archivo)
        resultado[archivo] = (contar_filas(MAESTROS / archivo), r.creados, r.rechazos)
        env.base.commit()
    return resultado
```

### Cuadrar: contra las hojas, no contra el sistema

Una carga que no dio errores no es una carga correcta. El **informe de cuadre** (*reconciliation report*) compara cada total del sistema nuevo con el del origen: filas leídas contra filas creadas, unidades y valor del inventario por producto, cuentas por cobrar, cuentas por pagar y banco. Y hay una trampa que conviene entender de entrada: **los controles que miran solo por dentro del sistema no descubren una carga incompleta.** El asiento de apertura se arma con lo que se cargó, así que siempre balancea: si falta un producto, falta en el inventario y también en la contabilidad, y el debe sigue igual al haber. Solo la comparación con las hojas, que son la fuente, lo descubre.

*Diagrama: **El cuadre de saldos de Muebles del Roble.** A la izquierda lo que dicen las hojas, a la derecha lo que quedó en el sistema, y en el centro el control de cada fila: 10 + 69 + 186 + 58 filas de maestros; 57 productos, 15.111 unidades y 34.575,80 de inventario; 6 facturas de clientes por 18.380,00; 3 de proveedores por 9.550,00; y 230.000,00 en el banco. Debajo, los controles internos (el debe igual al haber, 282.955,80; los activos menos los pasivos igual al patrimonio), con la advertencia de que cuadran siempre, incluso con una carga incompleta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-diagrama-4))

> **Laboratorio interactivo: Cuadre de saldos**
>
> Introduce una falla en la carga (un código mal escrito, una factura repetida, un proveedor olvidado, un cero de menos en el banco, las listas de materiales sin cargar) y mira qué controles se ponen en rojo. Después mira solo los controles internos del sistema y compruébalo: siguen en verde con la carga mal hecha.
>
> Las cifras de las hojas y del sistema con la carga correcta son las reales de `python -m cap16.migrar`. El código mal escrito y las listas olvidadas se pueden reproducir con `--con-error` y `--sin-listas`; las otras tres fallas son **hipotéticas** y se calculan aquí con la misma lógica (el asiento de apertura se arma con lo que se cargó, y por eso los controles internos siempre cuadran). Los controles en cursiva solo miran el sistema por dentro; los demás comparan con las hojas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-lab-2

### Práctica (en la terminal): Migrar las hojas de Muebles del Roble a una base vacía

Vas a cargar maestros y saldos al 30 de junio de 2026 en una base vacía, solo con los módulos instalados, y a leer el informe de cuadre. Necesitas el proyecto `erp-ejemplo` con su entorno virtual (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` lo explican); no necesitas la base `erp.db`, porque el programa crea una propia, `migracion.db`, y la borra y vuelve a crear cada vez. Queda en la raíz del proyecto (o junto a la base de `ERP_DB`, si la definiste) y se puede borrar al terminar. Desde la raíz del proyecto:

```
python -m cap16.migrar
```

El programa instala los módulos, carga las categorías, los productos, los terceros, las tarifas y las listas de materiales, carga los saldos de las hojas (`hojas/saldos_al_2026_06_30.csv`) y escribe el informe. Después, rompe la carga de tres maneras distintas y mira qué avisa cada una:

```
python -m cap16.migrar --desordenado
python -m cap16.migrar --con-error
python -m cap16.migrar --sin-listas
```

La primera intenta cargar los productos antes que sus categorías; la segunda escribe mal un código (`MAD-0O2` con la letra O en lugar de `MAD-002`); la tercera se olvida de las listas de materiales.

**Qué observar:** en la primera corrida, la línea `RESULTADO: todo cuadra` y doce controles en `[OK]`, entre ellos `inventario, valor por movimientos: hojas 34,575.80; sistema 34,575.80`. Con `--desordenado`, el ensayo rechaza 69 filas con «categoría 'Maderas y tableros' no existe» (y después carga todo en el orden correcto). Con `--con-error`, la carga avisa que `MAD-0O2` no existe, **pero ese aviso se pierde entre otras líneas**: lo que de verdad lo descubre es el cuadre, que marca `NO CUADRA` en unidades (-120), en valor por movimientos y en cuentas (-5,040.00) y nombra el producto; fíjate en que los dos controles de abajo, «debe contra haber» y «activos menos pasivos contra patrimonio», siguen en `[OK]`. Con `--sin-listas`, el valor del inventario queda 7,226.90 por debajo, porque los productos fabricados valen cero sin su lista de materiales: sin el cuadre, nadie habría notado que el costo de los muebles terminados no se cargó.

## Pruebas: unitarias, integrales, de aceptación y ensayos de migración

Una implantación se prueba en cuatro capas, de lo más chico a lo más grande:

- **Pruebas unitarias** (*unit tests*): comprueban una pieza sola, como una regla de aprobación o un conector. Son las que escribe Hernán y las que el [capítulo 12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html) muestra para un módulo.
- **Pruebas integrales** (*integration tests*): comprueban que las piezas funcionan juntas, de punta a punta: confirmar un pedido, ver bajar el inventario, ver el asiento. En Muebles del Roble son los casos de los capítulos 3 a 9 corridos como un solo flujo.
- **Pruebas de aceptación de usuarios** (*user acceptance testing*, UAT): las hacen los futuros usuarios con sus propios casos, no el equipo del proyecto. Si Casimiro no puede hacer una recepción parcial a su manera, el sistema no está aceptado, aunque pase todas las pruebas técnicas.
- **Ensayos de migración** (*migration rehearsals*): se corre la carga completa, de cero, las veces que haga falta, hasta que el cuadre dé verde. Cada ensayo descubre datos sucios que el anterior no mostró, y el último se hace con el tiempo cronometrado, para saber cuánto dura la carga real.

Una regla vale para las cuatro: las pruebas corren sobre una **copia** de los datos, nunca sobre el sistema vivo, y se repiten cada vez que algo cambia.

## La salida en vivo: de una vez, por fases o en paralelo, y la vuelta atrás

La **salida en vivo** (*go-live* o *cutover*) es el día en que la empresa cambia de sistema. Hay cuatro maneras de hacerlo y se eligen según el riesgo que la empresa tolera:

*Diagrama: **Cuatro maneras de salir en vivo.** Todo de una vez, por fases, por oleadas y en paralelo, comparadas en qué son, qué riesgo tienen, cómo se vuelve atrás y cuándo conviene cada una. Muebles del Roble salió de una vez el 1 de julio de 2026, con las hojas en solo lectura, y la segunda empresa entró después como una oleada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-diagrama-3))

- **Todo de una vez** (*big bang*): un día se cambia todo. Es rápido y limpio, pero el riesgo se concentra en ese día. Conviene a una empresa pequeña con procesos simples.
- **Por fases** (*phased*): módulo por módulo (primero finanzas, después inventario, y así). Reparte el riesgo, pero exige meses de convivencia con dos sistemas y puentes entre ellos.
- **Por oleadas** (*wave*): sede por sede o sociedad por sociedad.
- **En paralelo** (*parallel run*): los dos sistemas operan a la vez durante un tiempo y se comparan. Es lo que da más seguridad y cuesta más: todo se registra dos veces y la gente se cansa.

Muebles del Roble eligió salir de una vez, por una razón concreta: tiene 32 empleados y un proceso de punta a punta que no se puede partir sin volver a las hojas para la mitad de la operación. Para compensar el riesgo, ensayó la migración varias veces, dejó las tres hojas congeladas al 30 de junio y fijó antes un **plan de vuelta atrás** (*rollback plan*): si el cuadre del primer día no coincidía con las hojas, o si el almacén no podía entregar un pedido, se volvía a las hojas ese mismo día y se arreglaba en el ensayo siguiente. Un plan de vuelta atrás se escribe antes de la salida, con un criterio claro de cuándo se activa y quién decide; nunca se improvisa con la empresa mirando.

## Capacitación y gestión del cambio: el sistema que nadie quiere usar

Un sistema perfecto que nadie usa es un fracaso. La **gestión del cambio** (*change management*) es el trabajo de que las personas adopten la manera nueva de trabajar. Casi todo lo que sale mal aquí se puede predecir:

- Se capacita **con casos de la empresa**, no con las pantallas de ejemplo: Casimiro aprende recibiendo la mercadería de Herrajes Andinos, no «registrando un traslado».
- Cada área tiene un **usuario clave** (*key user*), que conoce el sistema a fondo y contesta a sus compañeros antes de que tengan que llamar al soporte.
- **Se cierran las hojas.** Si el almacén sigue llevando su hoja «por si acaso», en un mes hay dos verdades otra vez. Por eso las hojas de Muebles del Roble quedaron en solo lectura el 1 de julio.
- Los primeros días hay alguien al lado de cada usuario. El soporte reforzado cuesta menos que un mes de datos mal cargados.
- Se mide el uso: cuántos pedidos se crean en el sistema contra cuántos se siguen anotando en otro lado.

Algo parecido, desde la mirada de un **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), se cuenta en [«Permisos, implantación y migración»](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html) del curso hermano.

## Por qué fracasan: alcance, personalización, datos sucios y casos públicos

Las implantaciones que salen mal se parecen. Cuatro causas aparecen una y otra vez:

1. **El alcance crece**: cada área pide una función más «ya que estamos», y el proyecto termina haciendo lo que la empresa quería hacer hace diez años.
2. **La personalización escapa al control**: se programa la manera vieja de trabajar en lugar de cambiarla, y cada adaptación se paga otra vez en cada versión ([capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html)).
3. **Los datos están sucios** y nadie lo midió hasta el ensayo (o hasta la salida).
4. **Las personas no cambian**: faltó patrocinio de la dirección, faltó capacitación, o se salió en la peor semana del año.

Hay también casos públicos de grandes empresas, y conviene contarlos como lo que son, con su fuente y sin adornos. Las cifras que siguen son las de esas fuentes; las causas completas casi nunca se conocen desde afuera.

*Diagrama: **Cuatro casos públicos, con su fuente.** Hershey (1999), Nike (2001), Lidl (2018) y Revlon (2018), cada uno con lo que dicen las fuentes citadas: la cifra, el sistema y la explicación que dio la propia empresa. El caso de FoxMeyer, que solo tiene una fuente académica, se cuenta en el texto. Debajo, una advertencia: lo que se sabe desde afuera es lo que la empresa y la prensa publicaron.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-diagrama-5))

- **Hershey, 1999.** La empresa de chocolates instaló en julio de 1999 un sistema de US$112 millones basado en R/3, el producto de **SAP** (la empresa alemana de software), con software de Manugistics y de Siebel. Según [Computerworld](https://www.computerworld.com/article/1377294/it-woes-contribute-to-hershey-sales-profits-decline.html), los problemas de entrega aparecieron en el otoño de 1999 y siguieron en la temporada de Navidad: en el cuarto trimestre de 1999 las ventas cayeron 11 %, de US$1.240 millones a US$1.110 millones, y el director dijo que la empresa aún no había regresado por completo a sus niveles históricos de servicio.
- **Nike, 2001.** Según [Computerworld](https://www.computerworld.com/article/2798758/nike-says-i2-hurt-its-profits.html) (5 de marzo de 2001), Nike atribuyó sus resultados flojos del trimestre, en parte, a complicaciones por la implantación de su nuevo sistema de planificación de la demanda y el suministro, con faltantes y excesos de producto y entregas tardías, y dijo que superarlo tomaría de seis a nueve meses. Nike no nombró al proveedor, pero un vocero de i2 confirmó que los sistemas en cuestión eran los suyos. La acción de Nike bajó 19,5 % en un día. Los US$400 millones no son el costo medido del proyecto: son una frase del director en la llamada con analistas, «this is what I get for our $400 million, huh?» («¿esto es lo que me dan por nuestros 400 millones, eh?»).
- **FoxMeyer Drugs.** Es el caso más antiguo y el más discutido. Su implantación de un ERP se estudió como posible causa de su quiebra, y un trabajo académico de 1999 ([Scott, AMCIS 1999](https://aisel.aisnet.org/amcis1999/80/)) lo dice desde el título: «¿Fue un fracaso del ERP?». Según su resumen, es un estudio de caso que analiza el proyecto con los riesgos de los proyectos de software y la escalada, que es seguir invirtiendo en un proyecto que va mal. Con esa fuente solo se puede decir eso: la pregunta está abierta y una quiebra casi nunca tiene una sola causa.
- **Lidl, 2018.** La cadena de supermercados alemana detuvo en 2018 su proyecto de gestión de mercancía con SAP, en planificación desde 2011. La prensa estimó su costo en 500 millones de euros, cifra que, según [Consultancy.uk](https://www.consultancy.uk/news/18243/lidl-cancels-sap-introduction-having-sunk-500-million-into-it), ni Lidl ni SAP confirmaron. La prensa explicó que Lidl valora su inventario a precio de compra y el software estándar usa el precio de venta, y que Lidl prefirió adaptar el software antes que cambiar su manera de trabajar. Su director escribió al personal que los objetivos originales no eran posibles «a un costo aceptable». Es, además, un ejemplo de la causa 2: personalización para no cambiar un proceso.
- **Revlon, 2018.** Según la nota de [Reuters](https://finance.yahoo.com/news/revlon-finds-material-weakness-financial-220515196.html) del 18 de marzo de 2019, la empresa de cosméticos dijo que había identificado una «debilidad material» (*material weakness*) en su control interno de la información financiera, relacionada con la implantación de su ERP de SAP en Estados Unidos. La nota cuenta además gastos por US$54 millones en el cuarto trimestre para corregir un problema del ERP en su fábrica de Oxford (Carolina del Norte). Aquí solo se cita lo que dice esa nota.

Un hilo común: en ninguno el problema es «el software no funciona». Es la combinación de proyecto, datos, personalización y puesta en marcha que no se manejó. Y todos son de empresas con presupuesto y equipos que Muebles del Roble no tiene: la lección no es que fallan los grandes, sino que **el riesgo es el mismo a cualquier escala** y que por eso se ensaya.

> **Laboratorio interactivo: Simulador de proyecto**
>
> Decide el alcance, la personalización, los ensayos de migración, la capacitación, las pruebas, la estrategia de salida y el patrocinio de la dirección, y mira cómo suben o bajan la probabilidad de un retraso y la de una salida fallida. El modelo está inventado: sirve para ver qué decisiones pesan.
>
> **Este modelo está inventado para el laboratorio**: no sale de una estadística. Parte de un riesgo base de 20 puntos y suma o resta según tus decisiones (más módulos, más personalización, menos ensayos, menos capacitación, pruebas solo del equipo, salida de golpe y dirección ausente suben el riesgo; lo contrario lo baja). La probabilidad de retraso es el riesgo acotado entre 3 y 97; la de salida fallida (tener que volver atrás o detener operaciones), la mitad del riesgo por encima de 25, entre 1 y 80. Sirve para ver qué decisiones pesan más, no para predecir un proyecto.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html#16-lab-3

## Después de la salida: soporte, mejora continua y la próxima actualización

El día de la salida no es el final. Las primeras semanas traen preguntas, errores y ajustes, y por eso existe la estabilización: un equipo de soporte con nombre y apellido, una lista de pendientes visible para todos y una reunión corta cada día. Pasado ese periodo, el sistema entra en **mejora continua** (*continuous improvement*): se mide qué se usa, se retiran las personalizaciones que nadie usa, se escuchan los pedidos de los usuarios y se decide, uno por uno, si se resuelven con configuración o con código ([capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html)).

Y llega la **próxima actualización**. Una versión nueva del ERP es un proyecto en chico, con sus pruebas y su ensayo; cuanto menos se tocó el núcleo, menos duele. Los reportes que la dirección mira para saber si el sistema vale la pena, ventas, inventario y margen, son los del [capítulo 10](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html). Si tres meses después de salir en vivo esos reportes coinciden con la realidad de la empresa, la implantación salió bien.

> **Un caso real.** Un operador de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región migró su base de clientes de un sistema antiguo a uno nuevo en un solo fin de semana. Hizo dos ensayos, pero los dos contra una muestra pequeña; el tercero, el real, mostró que un campo de dirección tenía el barrio y la calle mezclados en miles de filas y que la mitad de las visitas de instalación de la primera semana se asignaron a la zona equivocada. Lo arregló con una limpieza en caliente y varias noches de trabajo. Desde entonces ensaya con la carga completa, mide cuánto tarda y no sale en vivo si el cuadre contra el origen no da cero.

> **En la práctica.** Los grandes ERP del mercado, SAP S/4HANA, Oracle, Microsoft Dynamics 365, NetSuite, Odoo y ERPNext, traen herramientas de importación de datos y metodologías propias de implantación, y la mayoría de las implantaciones las hace un socio que las conoce. Odoo documenta cómo [importar y exportar datos](https://www.odoo.com/documentation/19.0/applications/essentials/export_import_data.html) con plantillas de columnas y cómo [actualizar entre versiones](https://www.odoo.com/documentation/19.0/administration/upgrade.html). **En otra empresa:** una clínica migra pacientes y citas, y su cuadre es contar que ninguno falta; una distribuidora migra saldos por cliente y cuadra contra la cuenta de cobrar; un operador de internet migra planes y facturas en curso. En todas, el control es el mismo: lo cargado es igual a lo que había, comprobado contra el origen.

Lo que te llevas: **una implantación es un proyecto de personas y datos con algo de software: se migra en ensayos repetidos y se sale en vivo solo cuando los saldos cuadran.**

### Pruébate

- **¿Por qué Muebles del Roble no migró el historial de ventas de enero a junio?**
  Respuesta: Porque son pedidos ya entregados y cobrados: cargarlos como documentos obligaría a inventar entregas y facturas que duplicarían los saldos, y rara vez se necesitan. Se quedaron en las hojas, en solo lectura.
- **¿Por qué se cargan las categorías antes que los productos?**
  Respuesta: Porque cada producto apunta a su categoría; sin ella, el importador rechaza la fila («categoría no existe»). No se puede cargar un dato antes de aquello a lo que apunta.
- **¿Por qué las listas de materiales se cargan antes que los saldos de inventario?**
  Respuesta: Porque el costo estándar de los productos fabricados sale de su lista de materiales; sin ella, esos productos quedan valorados en cero y el inventario queda con menos valor del que las hojas dicen.
- **Una carga terminó sin errores y el debe es igual al haber. ¿Se puede salir en vivo?**
  Respuesta: No: esos controles internos cuadran incluso con una carga incompleta, porque el asiento de apertura se arma con lo cargado. Hay que comparar cada total con las hojas, que son la fuente.
- **¿Cuál es la diferencia entre pruebas de aceptación y pruebas integrales?**
  Respuesta: Las integrales comprueban que las piezas funcionan juntas y las hace el equipo del proyecto; las de aceptación las hacen los futuros usuarios con sus casos reales y deciden si el sistema les sirve.
- **¿Qué debe tener un plan de vuelta atrás?**
  Respuesta: Un criterio claro de cuándo se activa (por ejemplo, un cuadre que no coincide), quién decide y qué se hace: volver a las hojas congeladas y arreglar en el ensayo siguiente. Se escribe antes de la salida.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una matriz RACI y cómo ayuda a repartir responsabilidades en un proyecto de implantación?
   Pista: busca «RACI matrix project management».
2. ¿Qué es una prueba de humo (*smoke test*) y por qué se corre justo después de una carga o de una salida en vivo?
   Pista: busca «smoke testing software».
3. ¿Qué es el modelo ADKAR de gestión del cambio?
   Pista: busca «ADKAR model change management».
4. ¿Qué es un despliegue *blue-green* y en qué se parece a tener un plan de vuelta atrás?
   Pista: busca «blue green deployment».

### Para saber más

- [Importar y exportar datos en Odoo (inglés)](https://www.odoo.com/documentation/19.0/applications/essentials/export_import_data.html) · referencia
- [Actualizar una base de Odoo (inglés)](https://www.odoo.com/documentation/19.0/administration/upgrade.html) · referencia
- [«Hershey: los problemas de sistemas y la caída de ventas y ganancias» (Computerworld, inglés)](https://www.computerworld.com/article/1377294/it-woes-contribute-to-hershey-sales-profits-decline.html) · lectura
- [«Nike dice que i2 dañó sus ganancias» (Computerworld, inglés)](https://www.computerworld.com/article/2798758/nike-says-i2-hurt-its-profits.html) · lectura
- [«Lidl cancela SAP» (Consultancy.uk, inglés)](https://www.consultancy.uk/news/18243/lidl-cancels-sap-introduction-having-sunk-500-million-into-it) · lectura
- [«Revlon halla una debilidad material en su información financiera» (Reuters, inglés)](https://finance.yahoo.com/news/revlon-finds-material-weakness-financial-220515196.html) · lectura
- [«La quiebra de FoxMeyer Drugs: ¿fue un fracaso del ERP?» (AMCIS 1999, inglés)](https://aisel.aisnet.org/amcis1999/80/) · lectura
- [«Permisos, implantación y migración», curso CRM](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html) · lectura
