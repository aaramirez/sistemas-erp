---
titulo: "Integraciones: APIs, EDI y conectores"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/sistemas-erp/14-integraciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integraciones: APIs, EDI y conectores

*Muebles del Roble vende en su tienda, en su página web y a una cadena de tiendas que le manda las órdenes por un archivo de otra época. Este capítulo muestra cómo el ERP intercambia pedidos, facturas y existencias con esos vecinos, por qué una integración confiable define un dueño por dato, y cómo se consigue que un pedido no entre dos veces aunque la red se corte a la mitad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/14-integraciones.html.

Un jueves de noviembre, Abigail Cordero revisa los pedidos de la tienda en línea y encuentra el de una clienta dos veces: mismas sillas, misma hora, dos números. La página web había mandado el pedido, la red se cortó antes de que llegara la respuesta, la página volvió a intentar y el **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa), que no tenía manera de saber que era el mismo, creó otro. Casimiro, en el almacén, ya había empezado a preparar los dos. Este capítulo resuelve ese problema de Muebles del Roble, que es el problema de cualquier empresa que conecta sistemas: **el ERP no vive solo**, y cada conexión es un lugar donde un dato puede perderse, duplicarse o quedar en manos del dueño equivocado.

## Mapa de integraciones de Muebles del Roble

Muebles del Roble tiene un ERP en el centro y siete vecinos que le dan o le piden datos. Una **integración** (*integration*) es cualquier camino por el que un sistema le entrega un dato a otro sin que una persona lo copie a mano: por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), por un **conector** (un programa pequeño que traduce entre dos sistemas), por un archivo o por un mensaje **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos). Los vecinos de la empresa son los siguientes:

| Vecino | Qué entrega al ERP | Qué recibe del ERP | Mecanismo |
|---|---|---|---|
| CRM (*Customer Relationship Management*, gestión de la relación con el cliente) | la venta ganada | el estado del pedido | API |
| Tienda en línea | pedidos nuevos | existencias por producto | conector |
| Almacenes Centro (cadena de tiendas) | su orden de compra | confirmación | EDI |
| Proveedores | su factura | órdenes de compra | EDI o archivo |
| Fisco | autorización o rechazo | la factura electrónica | conector |
| Banco | el extracto | el archivo de pago | archivo plano |
| Transportista | el estado del envío | la guía de despacho | API |

> **Imagínalo así.** Piensa en una oficina de correos. Cada empresa tiene su propia manera de escribir una dirección, de numerar sus paquetes y de decir «recibido». Para que una carta de una oficina llegue a otra no hace falta que ambas se parezcan por dentro: hace falta que acuerden el formato del sobre, quién firma la entrega y qué se hace si el cartero no encuentra a nadie. Una integración es ese acuerdo. El ERP y la tienda en línea no necesitan ser iguales; necesitan ponerse de acuerdo en el sobre.

*En otra empresa pasa lo mismo:* una distribuidora tiene los mismos vecinos y además el sistema del transportista que recoge en su bodega; un operador de internet, el sistema de la red y el de cobranza; una clínica, el laboratorio y las aseguradoras; una constructora, el banco que paga los anticipos y el sistema de planos.

*Diagrama: **El mapa de Muebles del Roble.** El ERP está al centro. A la izquierda, el CRM, la tienda en línea, Almacenes Centro y los proveedores; a la derecha, el fisco, el banco y el transportista. Cada caja dice quién es el dueño del dato y por dónde viaja: una API, un conector, un archivo o un mensaje EDI. Las flechas son de ida y vuelta: casi ninguna integración es en un solo sentido.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-diagrama-1))

Hay dos preguntas que se hacen antes de conectar nada y que ordenan todo el capítulo. La primera: **¿quién es dueño de este dato?** Un cliente que se llama de una manera en el CRM y de otra en el ERP es el comienzo de una pelea de «mi sistema dice otra cosa». La segunda: **¿qué pasa cuando falla?** Una integración que solo funciona cuando todo sale bien es una integración que va a fallar un día de fin de mes.

## APIs del ERP: RPC, REST y webhooks

Una API es la puerta por la que un programa le pide cosas al ERP sin usar sus pantallas. El diseño de APIs a fondo está en el curso [«Backend y APIs»](https://aaramirez.github.io/backend/13-rest-de-verdad.html); aquí interesa qué ofrece un ERP y cómo se ve en `erp-ejemplo`, que imita dos estilos del mercado.

El primero es **RPC** (*Remote Procedure Call*, llamada a procedimiento remoto): el programa dice «ejecuta este método de este modelo con estos datos». Odoo lo ofrece así, sobre **JSON** (*JavaScript Object Notation*, un formato de texto para intercambiar datos) o **XML** (*eXtensible Markup Language*, lenguaje de marcado extensible, otro formato de texto), en su [API externa](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html) con la llamada `execute_kw`, y `erp-ejemplo` lo imita en la ruta `/jsonrpc` (**JSON-RPC**, RPC con mensajes JSON). A la fecha de este curso existe la documentación de Odoo 19 y la de Odoo 20. En ambas las rutas RPC (`/xmlrpc`, `/jsonrpc`) están en desuso y se presenta una interfaz nueva, `/json/2`, disponible desde la versión 19. La página de la [versión 20](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html) agrega que el servicio `db` se retiró en Odoo 20 y que `common` y `object` (los que usa `execute_kw`) se retiran en Odoo 22: conviene mirar la documentación de la versión que uses antes de escribir un conector nuevo.

El segundo es **REST** (*Representational State Transfer*, transferencia de estado representacional): cada tipo de documento es una dirección y se usan los verbos del protocolo **HTTP** (*HyperText Transfer Protocol*), el de la web (`GET` para leer, `POST` para crear, `PUT` para cambiar, `DELETE` para borrar). El marco Frappe, sobre el que está hecho ERPNext, lo ofrece en [`/api/resource/<tipo>`](https://docs.frappe.io/framework/user/en/api/rest) y `erp-ejemplo` copia esa forma:

| Qué quieres | Llamada |
|---|---|
| leer los pedidos bloqueados | `GET /api/resource/ventas.pedido?filters=[["estado","=","bloqueado"]]&fields=["numero","total"]` |
| crear un pedido | `POST /api/resource/ventas.pedido` con el pedido en JSON |
| llamar un método de negocio | `POST /api/metodo/ventas.pedido.confirmar` |
| ver si el servicio está vivo | `GET /salud` |

El tercero no es una puerta de entrada sino de salida: el **webhook** (*webhook*, «gancho web»). En lugar de que el vecino pregunte cada minuto «¿hay pedidos nuevos?», el ERP le avisa cuando algo pasa. Funciona como un timbre. En `erp-ejemplo`, un registro del modelo `base.webhook` dice qué modelo vigilar, qué evento (crear, escribir o eliminar), a qué dirección avisar y con qué secreto firmar. Frappe tiene su propio [mecanismo de webhooks](https://docs.frappe.io/framework/user/en/guides/integration/webhooks), con una firma opcional en una cabecera, y Odoo permite lo mismo con sus reglas de automatización. El aviso no trae el documento: trae solo lo que pasó, y quien lo recibe pide el resto por la API.

*Diagrama: **Las tres puertas y el camino de una petición.** A la izquierda, tres maneras de llamar al ERP: JSON-RPC, REST y un método público. Las tres pasan por el mismo recorrido: primero el servidor identifica al usuario (si falla, responde 401, el código HTTP de «no sé quién eres»), después revisa sus derechos por modelo y las reglas por registro (si falla, 403, «sé quién eres, pero no puedes») y por último el núcleo, que usa un **ORM** (*object-relational mapping*, la capa que traduce entre los objetos del programa y las filas de la base), valida y guarda en SQLite, la base de datos de un solo archivo del proyecto (si una regla de negocio falla, 409 o 422, «el dato no es válido o choca con otro»). Abajo, el camino de vuelta: el webhook firmado que avisa a un receptor externo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-diagrama-2))

Lo importante es que **las tres puertas aplican los mismos permisos que la pantalla**. La API no es un atajo: un usuario sin derecho a leer facturas recibe un 403 igual que si abriera el menú.

### Práctica (en el navegador): Las tres puertas de la API y sus códigos de respuesta

Vas a llamar la API de `erp-ejemplo` desde su página de documentación, sin escribir una línea de código. Necesitas el proyecto con su entorno virtual y la base creada con `python -m erp.iniciar` (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` lo explican). En una terminal, con el entorno virtual activado, levanta la API:

```
python -m api.servidor
```

Abre en el navegador `http://127.0.0.1:8400/docs`. Esa página, que **FastAPI** (el marco de Python con que está hecha la API del proyecto) genera sola, lista las rutas y deja probarlas. Haz tres pruebas con la ruta `GET /api/resource/{modelo}`, pulsando «Try it out»:

1. Modelo `base.tercero`, cabecera `authorization` con el valor `token acordero:roble2026`, y pulsa «Execute».
2. Lo mismo con `token acordero:mala` (una clave equivocada).
3. Modelo `contabilidad.factura` con `token svc_tienda:tienda2026`, el usuario técnico de la tienda en línea.

Compara la forma de la llamada con la de la [API externa de Odoo](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html) y la de la [REST de Frappe](https://docs.frappe.io/framework/user/en/api/rest). Cuando termines, detén el servidor con Ctrl+C.

**Qué observar:** la primera prueba da 200 y trae los clientes con su límite de crédito; la segunda, 401 con «usuario o clave incorrectos» (no sabemos quién eres); la tercera, 403 con «el usuario 'svc_tienda' no tiene derecho a leer en contabilidad.factura» (sabemos quién eres, pero no puedes). Esos dos códigos distintos son la diferencia entre autenticar y autorizar.

## EDI: los mensajes estándar entre empresas

Almacenes Centro, la cadena que le compra a Muebles del Roble, no usa una página web para pedir. Cada vez que repone sus tiendas, su sistema le manda a Muebles del Roble un archivo de texto con la orden de compra. Eso es EDI: documentos comerciales (órdenes, avisos de envío, facturas) en un formato estándar que una computadora lee sin que nadie los transcriba. Existe desde antes de internet y sigue siendo la forma en que muchas cadenas grandes, fabricantes y aduanas se hablan.

Hay dos familias principales. **EDIFACT** (*EDI for Administration, Commerce and Transport*, intercambio electrónico de datos para la administración, el comercio y el transporte) es el estándar de las Naciones Unidas, de uso mundial ([resumen en Wikipedia](https://en.wikipedia.org/wiki/EDIFACT)); **X12** es el de Estados Unidos, mantenido por el comité de estándares acreditado (*Accredited Standards Committee*) [X12](https://x12.org/). El mensaje de pedido de EDIFACT se llama `ORDERS`, y Muebles del Roble recibe la versión «D.96A». La idea de fondo es la misma que una hoja de pedido en papel: unos renglones fijos en un orden fijo, solo que escritos con separadores en lugar de columnas.

*Diagrama: **Anatomía de la orden de compra de Almacenes Centro.** A la izquierda, los segmentos del mensaje EDIFACT; a la derecha, el campo del pedido de venta al que va cada uno. `BGM` lleva el número del pedido del cliente a la referencia externa; las dos `DTM`, la fecha del pedido y la de entrega; `NAD+BY`, la identificación que sirve para encontrar al cliente; y cada grupo `LIN`, `QTY` y `PRI`, una línea con producto, cantidad y precio. Los segmentos del sobre (`UNB`, `UNH`, `UNS`, `UNT`, `UNZ`) abren y cierran el mensaje; `UNT+17+1` dice que el mensaje tiene 17 segmentos, de `UNH` a `UNT`, contando los dos. Abajo, la base y el total con el IVA (impuesto al valor agregado).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-diagrama-3))

*Esta sección tiene código; si no programas, lee este párrafo y salta al laboratorio.* Un mensaje EDIFACT es texto plano: cada **segmento** (*segment*) termina en un apóstrofo, sus elementos van separados por `+` y los componentes de un elemento por `:`. El conector de `erp-ejemplo` lo parte con una función que respeta el carácter de escape `?`:

```
def _partir(texto, separador):
    """Parte por ``separador`` respetando el escape ``?``."""
    partes, actual, escapado = [], "", False
    for c in texto:
        if escapado:
            actual += c
            escapado = False
        elif c == "?":
            escapado = True
        elif c == separador:
            partes.append(actual)
            actual = ""
        else:
            actual += c
    partes.append(actual)
    return partes
```

Con eso, el mensaje de ejemplo (`orden_compra_almacenes_centro.edi`) se convierte en el pedido `OC-CENTRO-2026-0418`: 30 sillas `MUE-001` a 85, 12 mesas de centro `MUE-003` a 150 y 24 productos de reventa `REV-001` a 32, base de 5.118,00 y 5.885,70 con el IVA del 15 %. Dos cosas del conector merecen atención. Primera: un mensaje al que le falta el segmento de cierre `UNT` **se rechaza**, porque un archivo cortado a la mitad no debe convertirse en pedido. Segunda: el número de pedido del cliente (`BGM`) se guarda como **referencia externa** del pedido, y esa referencia es la que hará posible que leer el mensaje dos veces no cree dos pedidos.

> **Laboratorio interactivo: Sincronización con la tienda en línea**
>
> Envía los seis pedidos de la tienda en línea al ERP. Provoca un corte de red durante el envío y mira qué pasa cuando la tienda reintenta, con y sin la defensa de reconocer la referencia externa. Cuenta los duplicados y su monto.
>
> Son los seis pedidos de `pedidos_tienda.json` con sus totales con IVA del 15 %. El pedido **WEB-70005** trae un producto que no existe y el ERP lo rechaza siempre. En el proyecto real el ERP sí reconoce la referencia (la pareja canal y referencia es única); aquí puedes apagar esa defensa para ver qué pasaría sin ella. «Se corta la red» significa que el ERP recibe y guarda el pedido, pero la respuesta no llega a la tienda.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-lab-1

> **Laboratorio interactivo: Decodifica la orden de compra EDI**
>
> Toca cada segmento del mensaje de Almacenes Centro y mira a qué campo del pedido de venta corresponde. Después quita el segmento de cierre y prueba a importarlo, y finalmente importa el mensaje completo dos veces.
>
> El mensaje es `orden_compra_almacenes_centro.edi`: una orden de compra de Almacenes Centro (EDIFACT ORDERS, versión D.96A). Un apóstrofo cierra cada segmento, el `+` separa elementos y los dos puntos separan componentes. Las partes marcadas en el segmento son las que el conector lleva al pedido; las demás las ignora. Importar dos veces: la primera crea el pedido y la segunda reconoce la referencia externa y no crea otro.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-lab-2

### Práctica (en la terminal): Leer una orden de compra EDI

Vas a leer el mensaje de Almacenes Centro, ver el significado de cada segmento e importarlo dos veces en tu base. Necesitas el proyecto `erp-ejemplo` con su entorno virtual y la base creada (`python -m erp.iniciar`). Desde la raíz del proyecto:

```
python -m cap14.leer_edi --solo-leer
python -m cap14.leer_edi
```

La primera línea solo explica el mensaje; la segunda además lo importa en `erp.db`. Si corres la segunda una vez más, verás lo mismo.

**Qué observar:** en la importación 1 el programa dice «creado» y da un número de pedido (en una base recién creada, `PV/2026/0697`), estado «confirmado», base 5118.00 y total 5885.70; en la importación 2 dice «ya existía» con **el mismo número**, y la última línea cuenta un solo pedido con esa referencia. En la salida de la lectura, el cierre dice `UNT+17+1`: 17 segmentos, de `UNH` a `UNT`, contando los dos. El programa no guardó ninguna lista de lo que ya leyó: preguntó al ERP si existía un pedido del canal `edi` con esa referencia externa.

**¿Y los equivalentes modernos?** Los mismos documentos hoy viajan también como JSON o XML por una API, o por redes de intercambio de facturas y órdenes que fijan su formato por país. Un ERP actual suele ofrecer ambas: el mensaje EDI heredado para las cadenas que no van a cambiar su sistema, y una API para quien sí puede. El cliente decide, no el proveedor.

## Conectores, plataformas de integración y archivos planos

Hay tres maneras de mover un dato entre dos sistemas, y se elige según quién cambia qué:

- **Archivo plano** (*flat file*): un sistema escribe un archivo (**CSV**, *Comma-Separated Values*, valores separados por comas; o de ancho fijo) y el otro lo lee, a una hora fija. Es lo más simple y lo más antiguo, y todavía es la forma habitual de hablar con muchos bancos: el ERP genera el archivo de pago de la nómina (`salida/pago_nomina_2026-11.csv`) y el banco devuelve un extracto. Falla en silencio si nadie vigila que el archivo llegó.
- **Conector** (*connector*): un programa pequeño que sabe las dos lenguas, lee de un lado, traduce y escribe del otro. El conector de la tienda y el de la factura electrónica de `erp-ejemplo` son de este tipo. Tiene la ventaja de ser exacto y la desventaja de que alguien lo escribió y alguien debe mantenerlo.
- **Plataforma de integración** (*integration platform*): un producto que trae conectores ya hechos y una pantalla para armar flujos («cuando llegue un pedido de la tienda, créalo en el ERP»). Zapier, Make, n8n y las plataformas de integración de los grandes proveedores son ejemplos del mercado. Ahorran escribir código para los casos comunes y se vuelven caras o rígidas cuando el caso no lo es.

| Cuándo | Conviene |
|---|---|
| el vecino solo sabe dejar un archivo, o es un banco | archivo plano |
| el flujo es único de la empresa, con reglas propias | conector escrito a la medida |
| hay muchos vecinos y los conectores ya existen | plataforma de integración |
| el vecino es una cadena que exige EDI | conector EDI, o un servicio que traduce |

La regla de oro es la misma para las tres: **un conector no debe tener permisos de persona**. El de la tienda actúa como un usuario técnico con lo mínimo que necesita, y el capítulo anterior, [«Personalizar sin romper»](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html), insiste en que cada conector extra es una pieza que cambia cuando el ERP se actualiza. El patrón de «sistema con muchos conectores» y sus alternativas están en [«Backend y APIs»](https://aaramirez.github.io/backend/21-patrones-de-integracion.html).

## El pedido ganado que llega desde el CRM

Hay una integración que une el curso con otro: la que lleva al ERP lo que el CRM ganó. El [CRM](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) es el sistema que conoce al cliente; el ERP, el que lleva el pedido y el dinero. Cuando una oportunidad pasa a «ganada», el CRM le entrega al ERP lo mínimo para crear el pedido, y el ERP le devuelve el estado hito por hito. Ese camino se cuenta desde el lado del CRM en [«De la venta a la activación»](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html); aquí interesa el principio que lo hace funcionar: **cada dato tiene un solo dueño, y la sincronización va en un solo sentido por dato.**

*Diagrama: **El pedido que llega desde el CRM.** Tres participantes arriba, el CRM, el ERP y el almacén, y tres fases a la derecha. ① En el CRM la oportunidad pasa a «ganada». ② El CRM manda al ERP lo mínimo para el pedido, con una referencia externa. ③ El ERP crea el pedido y no lo duplica si la referencia ya existe. ④ El ERP responde con el número y el estado «creado». ⑤ y ⑥ El ERP deja la entrega por preparar y el almacén la valida. ⑦ El ERP factura. ⑧ y ⑨ El ERP le avisa al CRM «entregado» y «facturado», con el saldo. Todo lo que vuelve al CRM lo manda el ERP, que es el dueño del pedido.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-diagrama-6))

| Dato | Dueño | Dirección | Por qué |
|---|---|---|---|
| nombre, contacto y canal preferido del cliente | CRM | CRM → ERP | el CRM habla con la persona |
| identificación fiscal y condición de pago | ERP | ERP → CRM | tiene efectos contables y legales |
| precio, producto y monto del pedido | ERP | ERP → CRM | es quien factura |
| etapa de la venta y motivo de pérdida | CRM | no viaja | es historia comercial, no del pedido |
| estado del pedido (creado, entregado, facturado) | ERP | ERP → CRM | lo mueve el almacén, no el vendedor |
| saldo de la cuenta y facturas vencidas | ERP | ERP → CRM | el vendedor lo consulta, no lo edita |

Un dato con dos dueños termina en dos verdades. Si el nombre del cliente se puede cambiar en los dos sistemas y cada cambio se copia al otro, tarde o temprano los dos cambios chocan y gana el último que llegó, que no es necesariamente el correcto. La regla corta para decidir: **el sistema que tiene consecuencias legales o contables sobre el dato es su dueño.** Y para lo que de verdad se edita en dos sistemas, se elige uno como maestro y el otro lo recibe en solo lectura; el gobierno de datos entre varios sistemas se toca en el [capítulo 2](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html).

## Idempotencia, reintentos y la cola de errores

Volvamos al pedido de la clienta que apareció dos veces. La red se cortó **después** de que el ERP guardó el pedido y **antes** de que la respuesta llegara. Desde el punto de vista de la tienda, el envío falló; desde el del ERP, tuvo éxito. Ninguno de los dos mintió. Es el problema clásico de las redes: **no se puede saber, desde un lado, si un mensaje sin respuesta se perdió o si su respuesta se perdió.** La salida práctica es reintentar, y por eso lo que importa es que reintentar sea seguro.

Una operación **idempotente** (*idempotent*) es la que da el mismo resultado si se repite. Apagar la luz es idempotente (apagarla otra vez no cambia nada); «agregar una silla al pedido» no lo es. Para volver idempotente la creación de un pedido hace falta una **llave de idempotencia** (*idempotency key*): algo que identifica al pedido de manera estable aunque llegue diez veces. En Muebles del Roble esa llave ya existe y es la **referencia externa**: el pedido de la tienda trae `WEB-70001`, el de Almacenes Centro trae `OC-CENTRO-2026-0418`, y la pareja *canal + referencia* es única en el ERP. El [capítulo de idempotencia de «Backend y APIs»](https://aaramirez.github.io/backend/16-idempotencia.html) lo explica con más casos.

*Diagrama: **El conector que no duplica.** Un diagrama de flujo con tres decisiones. Primera: ¿ya hay un pedido del canal `en_linea` con esa referencia? Si sí, se cuenta como repetido y no se crea nada. Segunda: ¿existen todos los productos? Si falta uno, el pedido se rechaza con su motivo y va a la lista de errores. Con todos los productos, un paso aparte busca al cliente por su correo y, si no está, lo crea. Tercera: ya enviado, el ERP vuelve a comprobar que la pareja canal y referencia sea única, porque dos conectores pueden correr a la vez; si ya existe, responde un rechazo. Si todo pasa, el pedido queda creado en borrador.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-diagrama-4))

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al final.* El corazón del conector de la práctica cabe en una función. Pregunta primero, y solo crea si la respuesta es «no existe»:

```
def crear_pedido(api, p):
    ref = p["ref_externa"]
    if api.listar("ventas.pedido", [["canal", "=", CANAL], ["ref_externa", "=", ref]], ["numero"]):
        return "repetido", ref
    ...                                # busca o crea al cliente, busca los productos
    estado, cuerpo = api.crear("ventas.pedido", {"cliente_id": cliente_id, "canal": CANAL, "ref_externa": ref,
                                                  "fecha": p["fecha"], "lineas": lineas})
    if estado != 200:
        return "rechazado", cuerpo.get("message", str(cuerpo))
    return "creado", f"{cuerpo['data']['numero']}, total {cuerpo['data']['total']}"
```

Son **dos defensas**, y las dos hacen falta. La pregunta previa ahorra el error y le da al conector una respuesta limpia. La restricción de unicidad del ERP (`_unicos = (("canal", "ref_externa"),)` en el modelo del pedido) protege cuando dos conectores corren a la vez y ambos preguntan antes de que el otro termine de crear.

Pero no todo lo que falla se arregla reintentando. Hay dos clases de falla y se tratan distinto:

- **Falla de transporte** (la red, un servidor reiniciando, un 503, el código HTTP de «servicio no disponible por ahora»): vale la pena **reintentar**, con esperas que crecen (1 s, 2 s, 4 s…) y siempre con la misma llave. Es lo que hace la **cola de reintentos** del conector de factura electrónica del curso: lo que no pudo enviarse queda pendiente y se vuelve a intentar.
- **Falla de datos** (el producto no existe, la identificación es inválida): reintentar no ayuda, porque el mismo mensaje fallará igual. Va a la **cola de errores** (*error queue* o *dead-letter queue*, de «cartas muertas»): una lista que una persona revisa, con el motivo, para corregir el dato o hablar con el cliente. El pedido `WEB-70005` de la tienda trae el producto `MUE-009`, que no existe: el conector lo rechaza con su motivo y no lo reintenta.

Una cola de errores sin dueño es un cajón donde los problemas esperan en silencio. Cada vecino debería tener a alguien nombrado que la mira, y un número de pedidos detenidos que aparece en una pantalla.

### Práctica (en la terminal): Un conector que no duplica y un aviso firmado

Vas a correr el conector de pedidos de la tienda en línea contra la API de `erp-ejemplo`, dos veces seguidas, con un receptor de avisos firmados escuchando. Necesitas el proyecto con su entorno virtual y la base creada (`python -m erp.iniciar`). Abre tres terminales en la carpeta del proyecto, con el entorno virtual activado. En la primera deja corriendo la API; en la segunda, el receptor, que se registra solo como webhook de pedidos nuevos y escucha en el puerto 8426. Arráncalo **antes** de la primera corrida del conector: si no, no verás los avisos de esos pedidos (y si ya corriste el conector antes, empieza con una base nueva).

```
python -m api.servidor
python -m cap14.receptor_webhook --registrar
```

En la tercera terminal corre el conector dos veces seguidas:

```
python -m cap14.conector_pedidos
python -m cap14.conector_pedidos
```

El conector lee `integraciones/archivos/pedidos_tienda.json` y actúa como el usuario técnico `svc_tienda`. Los pedidos quedan en borrador, a la espera de que una persona los confirme. Si ya corriste antes la práctica del EDI, los números de pedido empiezan donde terminó aquella. Por último, desde la tercera terminal, manda a mano un aviso con una firma inventada:

```
# Windows (PowerShell)
curl.exe -i -X POST -H "X-Firma: mala" -d "{}" http://127.0.0.1:8426/

# macOS y Linux
curl -i -X POST -H "X-Firma: mala" -d "{}" http://127.0.0.1:8426/
```

**Qué observar:** en la primera corrida, cinco pedidos «creado» con su número y total con IVA (el primero, `WEB-70001`, de 419.75) y uno «rechazado» (`WEB-70005`: «el producto MUE-009 no existe»). En la segunda corrida, los cinco aparecen como «repetido» y el resumen dice «Creados: 0. Ya existían: 5. Rechazados: 1». La referencia externa fue la llave: el conector la usó para reconocer un pedido ya creado. En la terminal del receptor, un renglón `aviso con firma válida: crear ventas.pedido [699]` por cada pedido creado (cinco en total: del 699 al 703 si antes hiciste la práctica del EDI, del 698 al 702 en una base recién creada) y ninguno nuevo en la segunda corrida, porque no se creó nada. Con la firma «mala», `curl` muestra `HTTP/1.0 401 Unauthorized` y el receptor imprime `aviso RECHAZADO: la firma no coincide`. Detén la API y el receptor con Ctrl+C.

## Seguridad de la integración: usuarios técnicos, llaves y permisos mínimos

Cada integración es una puerta y la puerta debe tener su propia llave, que no es la de ninguna persona. Hay cuatro reglas que se repiten en cualquier ERP.

**Un usuario técnico por integración.** En Muebles del Roble el conector de la tienda actúa como `svc_tienda`, no como Abigail. Así, el rastro de auditoría dice «el conector de la tienda creó este pedido» y no «Abigail lo creó a las tres de la mañana»; y si la clave del conector se filtra, se desactiva ese usuario sin tocar a nadie más.

**Permisos mínimos.** `svc_tienda` puede leer el catálogo y los clientes, crear clientes y crear pedidos, y también **leer todos los pedidos**, porque lo necesita para buscar la referencia externa antes de crear. No ve facturas (la prueba de hace un rato da 403) y no puede cambiar ni borrar pedidos: si intenta confirmar uno, la API responde 403 con «el usuario 'svc_tienda' no tiene derecho a escribir en ventas.pedido». Leer todos los pedidos es más de lo necesario; una regla por registro con el dominio `[('canal','=','en_linea')]` para el grupo del conector lo limitaría a los pedidos de su canal (el proyecto no la trae; sería un buen ejercicio para Hernán). Un conector de la tienda que se pudiera usar para leer los asientos contables sería una fuga esperando a que alguien la encuentre. La regla es darle solo lo que necesita hoy y revisar cuando cambie lo que hace. Por eso el conector de la tienda solo crea pedidos **en borrador**: confirmarlos y entregarlos es decisión de una persona o de otra regla del ERP.

**Llaves que se pueden rotar.** Una clave escrita dentro del programa del conector es una clave que no se puede cambiar sin editar el programa. Las claves van en la configuración o en un almacén de secretos, nunca en el código ni en el repositorio, y se cambian cada cierto tiempo y cada vez que alguien que las conocía deja la empresa. Las de `erp-ejemplo` están escritas en el código a propósito: son de ejemplo y todas inventadas.

**Los avisos se firman.** Un webhook es una puerta que el ERP abre hacia afuera, y quien recibe no puede saber a simple vista si el aviso viene del ERP o de alguien que adivinó la dirección. La respuesta es la **firma HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensajes basado en una función hash): el ERP calcula, con un secreto que solo él y el receptor conocen, una huella del cuerpo del mensaje con la función **SHA-256** (*Secure Hash Algorithm*, algoritmo de hash seguro: una función que resume cualquier texto en 64 caracteres) y la manda en una cabecera (`X-Firma`). El receptor recalcula la huella y solo si coincide acepta el aviso.

*Diagrama: **Un webhook firmado.** Tres participantes: el conector de la tienda, el ERP y un receptor externo. ① El conector crea un pedido. ② El ERP valida los permisos, guarda y confirma la transacción. ③ El ERP arma un aviso corto, lo firma con el secreto y lo manda en `X-Firma`. ④ El receptor recalcula la firma con su copia del secreto y la compara. ⑤ Responde 200 si coincide y 401 si no. ⑥ Pide el documento completo por la API, con sus propios permisos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/14-integraciones.html#14-diagrama-5))

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al final.* El receptor de `erp-ejemplo` verifica la firma con una función de cuatro líneas. Usa `compare_digest`, que compara en tiempo constante para que un atacante no pueda adivinar la firma por cuánto tarda la respuesta:

```
def firma_valida(cuerpo: bytes, firma: str, secreto: str = SECRETO) -> bool:
    esperada = hmac.new(secreto.encode(), cuerpo, hashlib.sha256).hexdigest()
    return hmac.compare_digest(esperada, firma or "")
```

Esa función es la que decidió «firma válida» o «RECHAZADO» en la práctica del conector.

> **Un caso real.** Un operador de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región conectó su tienda en línea al sistema de pedidos con un programa que reintentaba cada pedido que no recibía respuesta, sin llave de idempotencia. Durante una caída de red en plena promoción, muchos pedidos se duplicaron: el almacén los preparó y la facturación los facturó dos veces. Lo corrigió agregando el número de pedido de la tienda como referencia única del sistema y una lista de pedidos rechazados con alguien responsable de mirarla cada mañana; los duplicados dejaron de aparecer y las devoluciones de dinero, también.

> **En la práctica.** Los ERP del mercado ofrecen las mismas tres puertas con otros nombres. Odoo expone sus modelos por RPC y, desde la versión 19, por `/json/2`; ERPNext, por `/api/resource`; **SAP** (la empresa alemana de software) publica, en su ERP S/4HANA, interfaces de servicio y mensajes por **IDoc** (*Intermediate Document*, documento intermedio: el formato con que SAP intercambia documentos) y **OData** (*Open Data Protocol*, protocolo abierto de datos, un estilo de API sobre REST); Oracle y NetSuite, REST y **SOAP** (*Simple Object Access Protocol*, protocolo simple de acceso a objetos: un estándar de mensajes XML); Dynamics 365, OData. Para EDI, casi todos cuentan con una plataforma de integración o un socio que traduce los mensajes. **En otra empresa:** una distribuidora conecta su ERP a la plataforma de un transportista y a un marketplace; una clínica, a su laboratorio y a las aseguradoras con mensajes estándar de salud; el principio es el mismo: un dueño por dato, una llave por pedido, un usuario técnico por conector.

Lo que te llevas: **una integración confiable define un dueño por dato y reintenta sin duplicar: la referencia externa es la llave de todo.**

### Pruébate

- **¿Por qué una tienda que reintenta un pedido sin respuesta puede crearlo dos veces aunque nadie se equivoque?**
  Respuesta: Porque no puede saber si falló el envío o solo se perdió la respuesta: el ERP pudo guardar el pedido y la red cortarse antes de contestar. Sin una llave que identifique el pedido, reintentar equivale a crear uno nuevo.
- **¿Qué dos defensas contra los pedidos duplicados tiene `erp-ejemplo` y para qué sirve cada una?**
  Respuesta: Primero, el conector pregunta si ya existe un pedido del canal con esa referencia externa; segundo, el ERP tiene una restricción de unicidad sobre canal y referencia. La primera ahorra el error; la segunda protege cuando dos conectores corren a la vez.
- **Un pedido llega con un producto que no existe. ¿Se reintenta o va a la cola de errores? ¿Por qué?**
  Respuesta: Va a la cola de errores: es una falla de datos, y repetir el mismo mensaje fallará igual. Una persona debe corregir el producto o hablar con el cliente.
- **¿Qué diferencia hay entre un 401 y un 403?**
  Respuesta: El 401 dice que no se sabe quién eres (usuario o clave incorrectos); el 403, que se sabe quién eres pero no tienes derecho a lo que pides.
- **¿Por qué se firma un webhook con un secreto compartido?**
  Respuesta: Porque quien recibe no puede saber a simple vista si el aviso viene del ERP. El receptor recalcula la firma con el mismo secreto y solo acepta el aviso si coincide.
- **En una sincronización CRM y ERP, ¿quién debe ser dueño del nombre comercial del cliente y quién de su identificación fiscal?**
  Respuesta: El nombre comercial y el canal preferido son del CRM, que habla con la persona; la identificación fiscal y la condición de pago, del ERP, porque tienen consecuencias contables y legales.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OAuth 2.0 y en qué se diferencia de una llave de API que viaja en una cabecera?
   Pista: busca «OAuth 2.0 client credentials grant».
2. ¿Qué es una **colisión** de una función hash y por qué se dejó de confiar en SHA-1 para firmar?
   Pista: busca «SHA-1 collision SHAttered».
3. ¿Qué significa el código HTTP 429 y para qué sirve la cabecera `Retry-After`?
   Pista: busca «HTTP 429 Too Many Requests Retry-After».
4. ¿Qué es la captura de cambios de datos (*change data capture*, CDC) y en qué se diferencia de un webhook?
   Pista: busca «change data capture vs webhooks».
5. ¿Qué es Peppol y por qué algunos países lo usan en lugar de EDIFACT para las facturas entre empresas?
   Pista: busca «Peppol network e-invoicing».

### Para saber más

- [API externa de Odoo 19 (documentación oficial, inglés)](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html) · referencia
- [API externa de Odoo 20: retiro de los servicios RPC (inglés)](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html) · referencia
- [API REST de Frappe, el marco de ERPNext (inglés)](https://docs.frappe.io/framework/user/en/api/rest) · referencia
- [Webhooks en Frappe (inglés)](https://docs.frappe.io/framework/user/en/guides/integration/webhooks) · referencia
- [Receptor idempotente, patrón de integración (inglés: Idempotent Receiver)](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html) · referencia
- [«Idempotencia», curso Backend y APIs](https://aaramirez.github.io/backend/16-idempotencia.html) · lectura
- [«Asíncronas y webhooks», curso Backend y APIs](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html) · lectura
