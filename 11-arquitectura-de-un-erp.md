---
titulo: "La arquitectura de un ERP: módulos, ORM, flujos y permisos"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La arquitectura de un ERP: módulos, ORM, flujos y permisos

*El 1 de octubre de 2026 Muebles del Roble abre una segunda empresa en otro país y Hernán Villalobos, el administrador, no instala otro sistema: abre una empresa en el mismo. Este capítulo abre el sistema por dentro, lee el código del núcleo de erp-ejemplo para ver cómo se declaran los modelos, cómo se extienden sin tocarlos, cómo se describen las pantallas y cómo se aplican los permisos y las monedas, y lo pone al lado de Odoo y de Frappe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html.

Hernán Villalobos escribe y mantiene los módulos de Muebles del Roble. El 1 de octubre de 2026 la empresa abre **Muebles del Roble Sur S.A.S.** en otro país, con moneda en pesos, **IVA** (impuesto al valor agregado, *value-added tax*) del 19 % y su propia contabilidad. Hernán no instala un segundo sistema: crea una empresa dentro del mismo, comparte el catálogo y los proveedores, separa los clientes y las cuentas, y le da a una contadora, `csur`, un usuario que solo ve lo suyo (y las líneas de cada documento siguen al documento al que pertenecen). Es posible porque el **ERP** (*enterprise resource planning*, el sistema que lleva la empresa) es un **marco** (*framework*): un núcleo pequeño con módulos de negocio encima. Este capítulo abre ese marco con el código de `erp-ejemplo`, y es la base de los capítulos [12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html) y [13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html).

*Este capítulo tiene más código que los anteriores. Cada sección empieza con una explicación sin código y una analogía: si no programas, lee eso, mira las figuras, usa los laboratorios y salta los bloques de Python. Los lectores que programan van a poder leer el núcleo entero: son unas 1.700 líneas en `nucleo/`.*

> **Imagínalo así.** Imagina un edificio de oficinas. El edificio trae lo que todas las oficinas necesitan: estructura, ascensores, electricidad, portería con lista de quién puede entrar a qué piso. Cada empresa arrienda un piso y lo adapta a lo suyo: los muebles, las paredes, la recepción. Si una empresa quiere una puerta más, la agrega en **su** piso, no rompe la estructura. Y si llega una empresa nueva, se le da un piso y una llave que abre solo ese piso. El núcleo del ERP es el edificio; los módulos (ventas, compras, inventario, nómina) son los pisos; el manifiesto es el contrato de arriendo que dice qué piso necesita cuál (el de compras necesita el de inventario debajo); y los permisos son la portería.

*Diagrama: **El edificio: un núcleo y doce módulos.** Abajo, la franja del núcleo (`nucleo/`) con sus piezas: el **ORM** (*object-relational mapping*, la capa que traduce las clases de Python a tablas de la base), registro de modelos, cargador de módulos, permisos, vistas, estados y secuencias. Encima, los doce módulos de `erp-ejemplo` en el orden de sus dependencias: `base_roble` y `producto` en la base; `contabilidad` con sus dos localizaciones (`l10n_ejemplo` y `l10n_co_simple`); `inventario`; `ventas` y `compras`; `manufactura`, `nomina` y `proyectos`; y arriba `reportes`. Las flechas van del módulo a lo que necesita. Una nota indica que el cargador instala siempre las dependencias primero.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-1))

## Un núcleo y muchos módulos: dependencias, instalación y actualización

Un **módulo** (*module*) es una carpeta con el código de un tema de negocio: modelos, pantallas, permisos y datos iniciales. Se identifica por un archivo, el **manifiesto** (*manifest*), que es un diccionario de Python con su nombre, su versión, lo que necesita y la lista de archivos que trae. Este es el de `ventas`:

```
{
    "nombre": "ventas",
    "version": "1.0",
    "resumen": "Cotización, pedido, reserva y entrega, política de facturación, límite de crédito, devoluciones y máquina de estados.",
    "depende": ["inventario"],
    "seguridad": ["seguridad/acceso.csv", "seguridad/reglas.csv"],
    "vistas": ["vistas/pedido.xml"],
}
```

La clave que manda es `depende`: dice que `ventas` necesita a `inventario` (que necesita a `contabilidad`, que necesita a `base_roble` y `producto`). El comando `python -m erp.modulos` imprime el árbol completo: `base_roble` y `producto` primero; `contabilidad` con sus localizaciones; `inventario`; `ventas`; `compras`; `manufactura`, `nomina` y `proyectos`; y al final `reportes`, que depende de casi todos.

**Instalar** un módulo es una secuencia fija, y está en `nucleo/modulos.py`:

1. **Ordenar** las dependencias (un recorrido en profundidad, de modo que cada módulo vaya después de lo que necesita). Si falta una, el error lo dice: *el módulo 'ventas' depende de 'inventario', que no se encuentra en las rutas de módulos*. Si dos módulos se necesitan entre sí, también: *dependencias en ciclo: a -> b -> a*.
2. **Importar** el código de Python del módulo: sus clases de modelos se anotan en el registro.
3. **Crear las tablas** que falten y **agregar las columnas** nuevas.
4. **Cargar** la seguridad (derechos y reglas), las vistas y los datos iniciales (archivos **CSV**, *comma-separated values*, texto con valores separados por comas).
5. **Anotar** el módulo como instalado, con su versión.

*Diagrama: **Instalar un módulo, paso a paso.** Tres participantes: el administrador, el cargador de módulos y la base de datos. Los pasos 1 y 2 (ordenar las dependencias, importar el código) ocurren en memoria; los pasos 3, 4 y 5 (crear tablas y columnas, cargar seguridad, vistas y datos, anotar el módulo) escriben en la base.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-7))

**Actualizar** (*update*) un módulo repite los pasos 2, 3 y 4 para uno ya instalado: aparecen las columnas nuevas y se releen la seguridad y las vistas. Los **datos iniciales no se vuelven a cargar**, porque podrían haber cambiado en producción. Esa asimetría (el código se actualiza, los datos son del cliente) es la razón por la que el [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html) dedica tanto espacio a las actualizaciones.

*En otra empresa:* en una distribuidora, el módulo de rutas de reparto depende de inventario y ventas; en un operador de internet, el de instalaciones depende de contratos y de inventario de equipos; en una clínica, el de historias clínicas depende del de pacientes. El mapa de dependencias es el primer plano del consultor.

## El ORM: modelos, campos, relaciones y campos calculados

El ORM (correspondencia objeto-relacional) es la capa que traduce entre dos mundos: el de la base de datos, hecho de tablas y filas, y el de Python, hecho de clases y objetos. Quien programa un módulo no escribe **SQL** (*Structured Query Language*, el lenguaje de las bases de datos): declara una clase con campos y el ORM crea la tabla, valida los datos, aplica los permisos y recalcula los totales. Las tablas y el SQL a fondo están en [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/).

La analogía es un formulario de papel con casillas. Quien lo diseña dice «aquí va el nombre (texto), aquí la fecha, aquí el cliente (uno de la lista de clientes)»; el archivo, que es la base, se organiza solo para guardar cada casilla en su columna. Declarar el modelo es diseñar el formulario.

Así se declara una parte del pedido de venta (`modulos/ventas/modelos.py`):

```
class Pedido(Modelo):
    _nombre = "ventas.pedido"
    _estados_bloqueados = ("confirmado", "cerrado", "cancelado")
    numero = Caracter(defecto="Cotización")
    cliente_id = Muchos2Uno("base.tercero", requerido=True, etiqueta="Cliente")
    fecha = Fecha(requerido=True, defecto=lambda m: m.env.fecha)
    canal = Seleccion([("tienda", "Tienda"), ("en_linea", "En línea"), ("mayorista", "Mayorista")], defecto="tienda")
    lineas = Uno2Muchos("ventas.pedido_linea", "pedido_id")
    base = Calculado(Monetario(), "calcular_base", almacenado=True)

    @depende("lineas.base_neta")
    def calcular_base(self):
        return round(sum(l.base_neta for l in self.lineas), 2)
```

Cada clase de campo tiene un papel:

| Campo | Qué guarda | Columna en la tabla |
|---|---|---|
| `Caracter`, `Entero`, `Decimal`, `Monetario` | texto, enteros, números (cantidades con 4 decimales, dinero con 2) | `TEXT`, `INTEGER`, `REAL` |
| `Fecha`, `FechaHora`, `Booleano` | fechas (en texto `2026-10-14`) y sí o no | `TEXT`, `INTEGER` |
| `Seleccion` | un valor entre una lista cerrada; otro valor es un error | `TEXT` |
| `Muchos2Uno` | un registro de otro modelo (el cliente del pedido) | `INTEGER` con índice: guarda el id |
| `Uno2Muchos` | los registros de otro modelo que apuntan a este (las líneas) | **ninguna**: vive en la otra tabla |
| `Calculado` | un valor que sale de una fórmula; puede guardarse o no | una columna solo si es `almacenado` |

El nombre del modelo, `ventas.pedido`, pasa a nombre de tabla cambiando el punto por un guion bajo: `ventas_pedido`. Un `Uno2Muchos` no crea columna: el pedido «tiene» líneas porque cada línea guarda el id de su pedido. Esa es la **relación** (*relation*) típica de un documento: **uno a muchos** de la cabecera a las líneas, y **muchos a uno** de cada línea al producto.

Los **campos calculados** (*computed fields*) son la parte más fina. El total del pedido no se escribe a mano: es la suma de sus líneas. Con `@depende("lineas.base_neta")` el modelo declara de qué campos depende el cálculo, y el registro (más adelante) arma una **tabla de disparadores**: cuando alguien escribe, crea o borra una línea, el ORM recalcula el total del pedido solo. Un calculado `almacenado` guarda el resultado en una columna (se puede buscar y ordenar por él); uno no almacenado se calcula cada vez que se lee. Las existencias de inventario son el ejemplo extremo: no existe columna, se suman los movimientos al leer.

El **conjunto de registros** (*recordset*) es la otra idea central. En este ORM, `env["ventas.pedido"]` no es un pedido: es el conjunto **vacío** de pedidos, y `buscar` devuelve un conjunto con los registros que cumplen un **dominio** (*domain*): una lista de condiciones `(campo, operador, valor)` que se compone con `&`, `|` y `!` en notación polaca y que puede seguir relaciones con un punto:

```
pedidos = env["ventas.pedido"].buscar([("estado", "=", "bloqueado"), ("cliente_id.nombre", "like", "Lumen")])
for p in pedidos:
    print(p.numero, p.total)
```

Un conjunto puede tener cero, uno o muchos registros; el mismo código sirve para todos. Y el ORM impone **reglas de documento** que un ERP necesita: `_estados_bloqueados` impide editar un pedido confirmado; `_solo_crear` hace que los movimientos de inventario nunca se editen ni se borren; `_auditar` guarda en el rastro quién hizo qué y cuándo.

*Diagrama: **Del modelo a la tabla.** A la izquierda, la clase `Pedido` con cuatro campos y una línea. Una flecha pasa por el ORM y llega a la derecha, a la sentencia SQL que crea la tabla `ventas_pedido`: `id` con clave primaria automática y una columna por cada campo almacenado (`numero TEXT`, `cliente_id INTEGER`, `fecha TEXT`, `canal TEXT`, `base REAL`), más un índice sobre `cliente_id`. Dos anotaciones: el `Uno2Muchos lineas` no genera columna (vive en `ventas_pedido_linea` como `pedido_id`), y un `Calculado` sin `almacenado=True` tampoco (`base` sí la tiene).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-2))

> **Laboratorio interactivo: Del modelo a la tabla**
>
> Arma el modelo de la factura (`contabilidad.factura`) eligiendo campos (texto, fecha, selección, relación a otro modelo, calculado almacenado o no) y mira, al instante, la clase de Python que lo declara y el SQL que el ORM ejecutaría para crear la tabla y sus índices. Después «instala» el módulo `proyectos`, que extiende la factura de contabilidad, y mira que no recrea la tabla: le agrega la columna.
>
> Es una simulación de `nucleo/base.py` (`crear_tablas`): si la tabla no existe, la crea con un `id` automático y una columna por cada campo almacenado; si existe, solo agrega con `ALTER TABLE … ADD COLUMN` las columnas que faltan. Los nombres de campo son los reales de la factura de `erp-ejemplo`, con menos campos. Quitar un campo del código no borra su columna.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-lab-1

*En Odoo y Frappe:* el ORM de **Odoo** funciona igual de fondo: los modelos son clases de Python (`models.Model` con `_name`), se opera sobre *recordsets* y los campos calculados se marcan con `@api.depends` (se almacenan solo con `store=True`). En **Frappe** el centro no es una clase sino el **DocType**: una definición, guardada como datos, que crea una tabla con prefijo `tab` (el DocType `Article` vive en `tabArticle`) y trae sus vistas de lista y de formulario.

## Modelos que se extienden por herencia: cómo un módulo agrega campos a otro sin tocarlo

Esta es la idea que hace posible un ERP modular y la que los capítulos 12 y 13 usan todo el tiempo. Pregunta: ¿cómo hace `ventas` para guardar en cada **entrega** el pedido del que vino, si el modelo de la entrega (`inventario.traslado`) es de `inventario`, que no sabe nada de pedidos? La respuesta no es editar el archivo de `inventario`. Es **extenderlo** desde `ventas`:

```
class TrasladoVentas(Modelo):
    _hereda = "inventario.traslado"
    pedido_id = Muchos2Uno("ventas.pedido", etiqueta="Pedido de venta")

    def _valores_derivados(self):
        return {**super()._valores_derivados(), "pedido_id": self.pedido_id.id}
```

Una clase con `_nombre` **crea** un modelo; una con `_hereda` lo **extiende**: agrega campos y puede sobrescribir métodos llamando a `super()` para conservar lo que hacía el anterior. Al arrancar, el **registro de modelos** (`nucleo/registro.py`) junta las clases de todos los módulos en el orden de las dependencias y fabrica la clase final de cada modelo con una sola línea:

```
final = type(nombre, tuple(reversed(clases)), {"_final": True, "_nombre": nombre, "_tabla": nombre.replace(".", "_")})
```

Esa línea hace la magia: la clase final **hereda de todas**, con la del último módulo instalado primero. Al llamar a un método, Python recorre las clases en ese orden y cada `super()` pasa la llamada a la siguiente. Al instalar el módulo se agrega la columna del campo nuevo (`ALTER TABLE … ADD COLUMN`), sin recrear la tabla ni perder datos.

El mejor ejemplo del proyecto es la entrega. Con `python -m cap11.examinar_modelo inventario.traslado` se ve que **cuatro módulos** arman ese modelo, y que `_valores_derivados` tiene cuatro versiones encadenadas:

*Diagrama: **Un modelo, cuatro módulos.** Cuatro capas apiladas, de abajo hacia arriba en el orden de instalación: `inventario` crea `inventario.traslado` (campos: número, tipo, estado, origen, destino…), `ventas` le agrega `pedido_id`, `compras` le agrega `orden_compra_id` y `manufactura` le agrega `orden_produccion_id`. A la derecha, una flecha marca el camino de la llamada a `_valores_derivados`: entra por `manufactura`, cada capa llama a `super()` y baja a `compras`, a `ventas` y por último a `inventario`, que devuelve su diccionario base; al subir, cada capa le suma su campo. Abajo, una nota: la entrega de la silla de Benjamín Escalante usa `pedido_id`, la recepción de Herrajes Andinos usa `orden_compra_id`, y las dos son el mismo modelo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-3))

Que una entrega, una recepción y un consumo de producción sean **el mismo modelo** permite que el inventario tenga un solo conjunto de movimientos y que las existencias se calculen una vez. El costo es que, para entender un modelo, hay que ver **quién lo extiende**: la práctica de abajo existe para eso.

### Práctica (en la terminal): Examina un modelo: quién lo arma, quién le agrega campos

Vas a abrir dos modelos de `erp-ejemplo` con un programa que lee el registro de modelos y cuenta qué módulo declaró cada campo, qué métodos están encadenados con `super()`, qué vistas tiene y qué permisos. Necesitas el proyecto con su entorno virtual y la base creada. El programa está en `cap11/examinar_modelo.py`.

```
python -m cap11.examinar_modelo ventas.pedido
python -m cap11.examinar_modelo inventario.traslado
python -m erp.vista base.tercero formulario
```

1. En el pedido, cuenta cuántos módulos lo arman y mira qué derechos tiene cada grupo (`l`, `c`, `e`, `b`: leer, crear, escribir, borrar) y qué reglas por registro lo filtran.
2. En la entrega, mira la lista de módulos, los campos que declara cada uno y la sección de métodos encadenados. Anota el orden de `_valores_derivados`.
3. En el formulario del tercero, mira la primera línea: «viene de: base_roble.tercero_formulario, ventas.tercero_credito». Un módulo agregó el límite de crédito a la pantalla de otro.
4. Compara con la documentación de Odoo sobre [herencia y extensión de modelos](https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html) (la sección «Inheritance and extension»): `_inherit` sin `_name` es exactamente el `_hereda` de este proyecto.

**Qué observar:** el pedido de venta lo declara **un solo módulo** (`ventas`) y nadie lo extiende; la entrega (`inventario.traslado`) la arman **cuatro** (`inventario`, `ventas`, `compras`, `manufactura`), y tres agregan un campo cada uno; la factura (`contabilidad.factura`) también cuatro. En el pedido ves 22 campos de un módulo; en la entrega ves 3 módulos que no se conocen entre sí. Eso es la herencia por módulos: el modelo es la suma de lo que cada módulo necesita de él.

*En otra empresa:* una clínica agrega a «paciente» campos de seguro médico desde el módulo de facturación y de alergias desde el de historia clínica; un operador de internet agrega al «cliente» su contrato y su zona sin tocar el módulo base de contactos.

## Vistas declarativas: formularios, listas y búsquedas descritas como datos

Una **vista** (*view*) es la descripción de cómo se muestra un modelo: qué campos van en el formulario y en qué orden, qué columnas tiene la lista, por qué se puede filtrar. En `erp-ejemplo` las vistas **no son código**: son **datos** descritos en **XML** (*Extensible Markup Language*, texto con etiquetas anidadas), guardados en una tabla y leídos al mostrar la pantalla. El formulario del pedido se ve así:

```
<vista id="ventas.pedido_formulario" modelo="ventas.pedido" tipo="formulario" nombre="Pedido de venta">
  <formulario>
    <grupo titulo="Pedido">
      <campo nombre="numero"/><campo nombre="estado"/><campo nombre="cliente_id"/><campo nombre="fecha"/>
    </grupo>
    <lineas campo="lineas"><campo nombre="producto_id"/><campo nombre="cantidad"/><campo nombre="precio_unitario"/></lineas>
  </formulario>
</vista>
```

Hay tres tipos: **formulario** (un registro), **lista** (muchos, en filas) y **búsqueda** (qué campos y qué filtros ofrece). Como la vista es un dato, puede **heredarse**: otro módulo no edita el archivo, escribe una vista que apunta a la original con la dirección de lo que quiere cambiar (un `xpath`) y la posición. Así `ventas` le agrega a la pantalla del cliente el límite de crédito:

```
<vista id="ventas.tercero_credito" modelo="base.tercero" tipo="formulario" hereda="base_roble.tercero_formulario">
  <xpath expr="//campo[@nombre='condicion_pago_id']" posicion="despues"><campo nombre="limite_credito"/></xpath>
</vista>
```

Las posiciones son `despues`, `antes`, `dentro`, `atributos` (cambiar propiedades) y `reemplazar`. Para mostrar una pantalla, `vistas.vista_final` toma la vista base, aplica todas las herederas en el orden de instalación y entrega el árbol resultante. Si el `xpath` no encuentra su blanco, el error es claro: *la vista heredada no encuentra '…' en la vista base*.

La analogía es una plantilla con casillas numeradas: cada oficina le pega encima una nota («después de la casilla 4, agrega esta») y quien abre el documento ve la plantilla con todas las notas. Este mecanismo es el que el [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html) usa para personalizar sin romper una actualización.

En **Odoo** las vistas son también registros en XML con herencia (`inherit_id`); en **Frappe** no se escriben a mano: el DocType las genera a partir de sus campos.

## Flujos y acciones: estados, botones, tareas programadas y automatizaciones

Un **flujo** (*workflow*) es el camino que sigue un documento de su creación a su fin. En un ERP se modela con una **máquina de estados** (*state machine*): una lista de estados y de las transiciones permitidas entre ellos. El pedido de venta de `erp-ejemplo` lo declara con un diccionario:

```
_transiciones = {"borrador": ("confirmado", "bloqueado", "cancelado"), "bloqueado": ("confirmado", "cancelado"),
                 "confirmado": ("cerrado", "cancelado"), "cerrado": (), "cancelado": ()}
```

*Diagrama: **La máquina de estados del pedido de venta.** Cinco estados como cajas: borrador, bloqueado por crédito, confirmado, cerrado y cancelado. Flechas rotuladas con el botón que las dispara: de borrador a confirmado, «confirmar»; de borrador a bloqueado, «confirmar» cuando el cliente se pasa de su límite de crédito (el caso de Decoraciones Lumen); de bloqueado a confirmado, «aprobar crédito» (solo el jefe de ventas, Abigail Cordero); de confirmado a cerrado, cuando lo entregado y lo facturado completan lo pedido; de cualquiera de los tres primeros a cancelado. Cerrado y cancelado son finales: no tienen flechas de salida. Debajo, el mensaje de un intento prohibido.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-4))

Cada transición la dispara un **botón**: un método del modelo marcado como público (`@publico`): `confirmar`, `entregar`, `facturar`, `aprobar_credito`. La **API** (*application programming interface*, la puerta por la que otros programas usan el ERP) los expone sin trabajo extra (`POST /api/metodo/ventas.pedido.confirmar`), y quien llama un método público por API necesita el derecho de escribir en el modelo, como en Odoo. Si alguien intenta una transición que no existe, el sistema contesta con palabras del negocio y no con un error de programador: *no se puede facturar un pedido en borrador*. Y todo documento confirmado queda bloqueado: no se edita, se cancela o se revierte (el [capítulo 9](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html) lo muestra con los asientos).

Dos cosas más completan el flujo y `erp-ejemplo` las resuelve de forma sencilla, a propósito:

- **Tareas programadas** (*scheduled jobs*, el reloj): lo que el ERP hace solo cada cierto tiempo. En `erp-ejemplo` no hay planificador: la regla de reabastecimiento tiene un método `ejecutar()` que la **simulación** llama cada día. **Odoo** tiene *acciones planificadas*; **Frappe** declara las suyas en `hooks.py` con `scheduler_events`.
- **Automatizaciones** (*automations*): reglas «cuando pase X, haz Y» sin programar el flujo. En `erp-ejemplo`, el ejemplo son los **webhooks salientes** (`base.webhook`): cuando se crea, cambia o borra un registro de un modelo, el ERP avisa por la web a una dirección, con una firma que prueba que el aviso es auténtico (el [capítulo 14](https://aaramirez.github.io/sistemas-erp/14-integraciones.html) los usa). En **Frappe** son los `doc_events` de `hooks.py` y los métodos del controlador del DocType.

## Permisos: grupos, derechos por modelo y reglas por registro

Los permisos responden tres preguntas, **en este orden**, y es importante no mezclarlas:

1. **¿Qué puedes hacer con este tipo de documento?** Es el **derecho por modelo** (*access right*): el grupo de la persona puede leer, crear, escribir o borrar pedidos, o no. Vive en `seguridad/acceso.csv` de cada módulo.
2. **¿Cuáles de esos documentos ves?** Es la **regla por registro** (*record rule*): un filtro que se agrega a toda búsqueda. Vive en `seguridad/reglas.csv`.
3. **¿De qué empresa?** La **separación por empresa**: todo modelo con un campo `empresa_id` solo muestra los registros de las empresas del usuario (más los que no tienen empresa, que son compartidos). Los modelos **hijos** (las líneas, los recibos, los partes) no llevan `empresa_id`: una regla global con camino al padre los hace seguir la empresa de su documento.

Un **grupo** (*group*) es un conjunto de personas con el mismo papel: `ventas_vendedor`, `ventas_jefe`, `compras`, `almacen`, `taller`, `contabilidad`, `nomina`, `proyectos`, `admin` y `servicio_tienda` (el usuario técnico `svc_tienda` de la tienda en línea). La analogía es la portería del edificio: la lista dice a qué pisos entra cada persona (el derecho) y, en el piso, el vigilante deja ver solo ciertas oficinas (la regla).

Para los pedidos, `ventas/seguridad/` dice:

```
ventas.*,ventas_vendedor,1,1,1,0        derecho: leer, crear, escribir, no borrar
ventas.*,ventas_jefe,1,1,1,1            el jefe también borra
Un vendedor ve solo sus pedidos,ventas.pedido,ventas_vendedor,"[('vendedor_id','=',$usuario)]"
El jefe de tienda ve todos los pedidos de sus empresas,ventas.pedido,ventas_jefe,"[('id','>',0)]"
```

Cómo se combinan está en `nucleo/permisos.py` y es la misma lógica que documenta Odoo: las reglas **de grupo se unen con «o»** (si el usuario pertenece a dos grupos con regla, ve lo que ve cualquiera de las dos), y las **reglas sin grupo (globales) se suman con «y»** a todo lo demás. Una regla de un grupo solo cuenta para quien es de ese grupo: quien pertenece a `ventas_vendedor` **y** a `contabilidad` ve solo sus pedidos, porque `contabilidad` no tiene regla en ventas y no «amplía» nada. Y hay otro detalle: **un derecho falla con error y una regla filtra en silencio**. Quien no tiene el derecho recibe «no tiene derecho a leer» (en la API, un `403`); quien lo tiene pero con una regla que lo recorta recibe una lista más corta y no sabe qué le falta.

*Diagrama: **Tres filtros antes de ver un pedido.** Un flujo de arriba abajo. Entra la petición «dame los pedidos» de un usuario. Primer filtro, **derecho por modelo**: si ninguno de sus grupos puede leer `ventas.pedido`, se detiene con el error «no tiene derecho a leer». Segundo filtro, **reglas por registro**: se arma un dominio con las reglas de sus grupos unidas con «o» (para `lmora`, `vendedor_id = su id`). Tercer filtro, **empresa**: se agrega `empresa_id in sus empresas`. Al final, las tres condiciones se combinan con «y» en un solo SELECT, y a la derecha aparece el resultado para cuatro usuarios: `lmora` 207, `acordero` 696, `csur` 1 y `hvillalobos` 697. El superusuario se salta los tres filtros.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-5))

> **Laboratorio interactivo: Reglas por registro**
>
> Elige un usuario (un vendedor, la jefa de tienda, la contadora de la empresa Sur, el administrador) y activa o desactiva sus grupos y las reglas. Mira qué filtro agrega el ORM, cuántos pedidos le llegan de los 697 reales de la base, y si en lugar de una lista recibe un error de permiso.
>
> Datos reales de `erp-ejemplo`: en Muebles del Roble, `lmora` vendió 207 pedidos, `jreyes` 154, `scastillo` 296 y `acordero` 39; en Muebles del Roble Sur, `csur` vendió 1. Las reglas se combinan como en `nucleo/permisos.py`: las de grupo con «o», las demás con «y». Los vendedores de la tienda no se ven entre sí.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-lab-2

### Práctica (en la terminal): Quién ve qué: los mismos datos, nueve usuarios

Vas a correr un programa que consulta pedidos y líneas de factura como nueve usuarios distintos, con las reglas reales del ERP, e imprime el dominio que el ORM agrega a cada búsqueda. Necesitas el proyecto con su entorno virtual y la base creada. El programa está en `cap11/quien_ve_que.py`.

```
python -m cap11.quien_ve_que
```

```
usuario      grupos                       empresas     pedidos  líneas de factura
hvillalobos  admin                        1,2              697               1479
acordero     ventas_jefe                  1                696               1478
lmora        ventas_vendedor              1                207        sin derecho
jreyes       ventas_vendedor              1                154        sin derecho
scastillo    ventas_vendedor              1                296        sin derecho
acifuentes   contabilidad                 1                696               1478
czuniga      almacen                      1                696        sin derecho
svc_tienda   servicio_tienda              1                696        sin derecho
csur         contabilidad,ventas_jefe     2                  1                  1
```

1. Compara las columnas: `lmora` ve 207 pedidos y `acordero` 696. Sumas de los tres vendedores: 657.
2. Mira «sin derecho»: el grupo `almacen` puede leer pedidos pero no líneas de factura, y la lista no llega vacía: llega un error.
3. Mira el dominio de `lmora`: `[('empresa_id', 'in', [1, False]), ('vendedor_id', '=', 11)]`. La primera condición es la separación por empresa; la segunda, la regla del vendedor. El `False` deja pasar los registros sin empresa (los compartidos).
4. Mira la última sección: la comprobación de que `csur` no ve líneas de otra empresa.

**Qué observar:** `csur` ve un pedido, una factura y **una línea de factura**; las otras 1.478, de Muebles del Roble, no le llegan. La separación automática solo filtra los modelos con `empresa_id`, y las líneas (como los recibos de nómina y los partes de proyecto) no lo tienen: por eso llevan una regla global con camino al padre, `[('factura_id.empresa_id','in',$empresas)]`, en el `seguridad/reglas.csv` del módulo que las declara. Un módulo nuevo con modelos hijos debe traer la suya, o sus líneas quedarían a la vista de otra empresa. El [capítulo 10](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html) muestra qué pasa cuando un informe se salta el ORM.

**Cómo lo hacen los grandes.** **Odoo** usa derechos por modelo en un CSV (`ir.model.access.csv`) y reglas por registro (`ir.rule`) con la misma composición: las de grupo unen, las globales intersecan, y si los derechos dan acceso y ninguna regla aplica, se permite. **Frappe** usa *roles*: cada DocType trae una tabla de permisos por rol (leer, escribir, crear, borrar, enviar, cancelar…) con *niveles de permiso*, y las restricciones por registro son *permisos de usuario* (*user permissions*).

## Multiempresa y multimoneda: separar datos, compartir maestros, tasas de cambio y diferencias de cambio

Con una sola base y dos empresas (**multiempresa**, *multi-company*), hay que decidir **qué se comparte y qué se separa**. En `erp-ejemplo`, `base.empresa` guarda su moneda; los **productos y los proveedores** no tienen empresa (son compartidos: las dos compran herrajes a Herrajes Andinos); los **clientes**, los pedidos, las facturas, los asientos y los traslados **sí** (cada documento nace en una empresa y solo la ve quien tiene esa empresa asignada). Cada empresa tiene su **plan de cuentas** y su **localización**: la primera con el IVA del 15 % y la retención del 2 %, la de Sur con el IVA del 19 % (un módulo simplificado de ejemplo, `l10n_co_simple`). La numeración también se separa: `PV/2026/0477` en una, `PV-SUR/2026/0001` en la otra, con el sufijo de la empresa.

*En otra empresa:* una distribuidora con una sociedad por país comparte el catálogo; un grupo de clínicas separa las historias y comparte los médicos; una constructora crea una empresa por obra con su propia contabilidad.

Si la segunda empresa cobra en otra moneda aparece un problema nuevo (**multimoneda**, *multi-currency*). Cada moneda guarda su **tasa de cambio** (*exchange rate*) por fecha: en el curso, 1 USD = 4.050 pesos colombianos (**COP**) desde el 1 de octubre y 4.180 COP desde el 12 de noviembre. Las tasas son **inventadas para el curso**. Una factura en dólares de la empresa de Sur se guarda en dos monedas: la de la factura y la de la empresa, con la tasa del día.

El caso del curso: el 7 de octubre de 2026 Sur vende **60 sillas** a **Hogar Norte Importaciones**, que compra en dólares: base US$5.100,00 (60 × US$85,00), IVA del 19 % de US$969,00, total **US$6.069,00**. A la tasa de ese día (4.050), la cuenta por cobrar es de **COP 24.579.450**. El 18 de noviembre el cliente paga los US$6.069,00; ese día la tasa es 4.180 y entran al banco **COP 25.368.420**. El cliente pagó lo mismo en dólares, pero esos dólares valen más pesos que cuando se facturó. La diferencia, **COP 788.970**, es una **ganancia por diferencia de cambio** (*exchange gain*) y el ERP la registra solo en una cuenta propia:

| Asiento del cobro `ASI-SUR/2026/0004` | Debe (COP) | Haber (COP) |
|---|---|---|
| `1105 Caja y bancos` (6.069 × 4.180) | 25.368.420 |  |
| `1205 Clientes` (6.069 × 4.050) |  | 24.579.450 |
| `4210 Ganancia por diferencia de cambio` |  | 788.970 |
| **Total** | **25.368.420** | **25.368.420** |

La cuenta por cobrar se cancela con la tasa **de la factura**; el banco recibe con la tasa **del día del pago**; lo que sobra o falta va a la cuenta de ganancia (`4210`) o de pérdida (`5310`). La fórmula está en el método `confirmar` del pago: `diferencia = banco − deuda`, con `banco = monto × tasa del pago` y `deuda = monto × tasa de la factura`. Si la tasa hubiera bajado, la diferencia saldría negativa y sería una pérdida. La partida doble está en [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html); aquí interesa el mecanismo del ERP, que no depende de que alguien lo recuerde.

*Diagrama: **La diferencia de cambio de Hogar Norte.** Una línea de tiempo con dos puntos. El 7 de octubre, factura `FAC-SUR/2026/0001` de US$6.069,00 a tasa 4.050: la cuenta por cobrar queda en COP 24.579.450. El 18 de noviembre, cobro `PAG-SUR/2026/0001` de los mismos US$6.069,00 a tasa 4.180: entran COP 25.368.420. Una barra entre los dos puntos mide la diferencia, COP 788.970, con un rótulo «ganancia por diferencia de cambio (4210)». Abajo, la fórmula: monto × (tasa del cobro − tasa de la factura). Una nota aclara que las tasas son inventadas para el curso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-diagrama-6))

> **Laboratorio interactivo: Multimoneda**
>
> Cambia la tasa de la factura, la tasa del cobro y el monto cobrado (entero o parcial) y mira el asiento que el ERP generaría, con su debe y su haber, y la diferencia de cambio como ganancia o como pérdida. El caso inicial es el real del curso: 60 sillas a Hogar Norte, tasas 4.050 y 4.180, COP 788.970.
>
> El caso inicial es el real de `erp-ejemplo`: la factura `FAC-SUR/2026/0001` de Muebles del Roble Sur a Hogar Norte (US$6.069,00 a tasa 4.050) y su cobro `PAG-SUR/2026/0001` (tasa 4.180, diferencia 788.970). Las tasas son inventadas para el curso. Las demás combinaciones que pruebes son simuladas con la misma fórmula del método `confirmar` del pago: `diferencia = banco − deuda`.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html#11-lab-3

### Práctica (en la terminal): La factura en dólares y su cobro, con la diferencia de cambio

Vas a abrir, con los comandos de una línea del proyecto, la factura en dólares de Muebles del Roble Sur, su cobro y los dos asientos. Necesitas el proyecto con su entorno virtual y la base creada.

```
python -m erp.ver contabilidad.factura FAC-SUR/2026/0001
python -m erp.ver contabilidad.pago PAG-SUR/2026/0001
```

1. En la factura, busca `moneda_id` (USD), `tasa` (4050.0), `base` (5100.0), `total` (6069.0) y el asiento: la cuenta `1205 Clientes` queda en **24.579.450,00** pesos aunque la factura sea en dólares.
2. En el cobro, busca `tasa` (4180.0) y `diferencia_cambio` (788970.0). Calcula a mano 6.069 × (4.180 − 4.050) y comprueba que da lo mismo.
3. Mira que el asiento del cobro **cuadra**: 25.368.420,00 en el debe contra 24.579.450,00 + 788.970,00 en el haber.
4. Compara con la documentación de [moneda extranjera en Odoo](https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/multi_currency.html), que también registra las diferencias de cambio en cuentas y un diario propios, y con la de [contabilidad multimoneda en ERPNext](https://docs.frappe.io/erpnext/user/manual/en/multi-currency-accounting).

**Qué observar:** el ERP **no** guarda la diferencia como un dato aparte que alguien tenga que digitar: nace del cobro, con las dos tasas que el documento ya trae. Y la factura queda en estado `pagada` aunque los pesos que representaban cambiaron. La empresa de Sur sigue con su plan de cuentas (`4135 Ventas de muebles`, por COP 20.655.000, es lo que facturó en octubre) y la de Roble no sabe nada de esta venta: así se ve la separación por empresa en los datos.

## Odoo y Frappe, el marco de ERPNext, lado a lado

`erp-ejemplo` imita a Odoo a propósito, pero no es Odoo: es un ERP pequeño, legible en una tarde, con las mismas ideas. Los dos grandes de código abierto resuelven el mismo problema de maneras cercanas y distintas. Esta tabla pone los conceptos del capítulo lado a lado; lo de Odoo y Frappe sale de su documentación oficial (Odoo 19.0 y Frappe, consultadas en diciembre de 2026), enlazada abajo:

| Concepto | `erp-ejemplo` | Odoo | Frappe (ERPNext) |
|---|---|---|---|
| Unidad de extensión | módulo (carpeta con `__manifiesto__.py`) | módulo con `__manifest__.py` y clave `depends` | *app* (paquete de Python con `hooks.py`), instalada en un sitio |
| Declarar un modelo | clase con `_nombre` | clase con `_name` | **DocType** (definición guardada como datos) y su clase controladora |
| Extenderlo sin tocarlo | `_hereda` | `_inherit` sin `_name` | `override_doctype_class` y `doc_events` en `hooks.py`; campos a la medida con *Customize Form* |
| Campo calculado | `Calculado` + `@depende` | `@api.depends` (almacenado con `store=True`) | lógica en los métodos del controlador (`validate`, `on_update`…) |
| Pantallas | XML heredable con `xpath` | XML heredable (`inherit_id`) | formulario y lista que genera el DocType |
| Permisos | `acceso.csv` + `reglas.csv` | `ir.model.access` + `ir.rule` | roles por DocType + permisos de usuario |
| Programar tareas | la simulación llama a `ejecutar()` | acciones planificadas y de servidor | `scheduler_events` en `hooks.py` |
| API | `/jsonrpc` y `/api/resource` | API externa (**RPC**, *remote procedure call*, llamada a un procedimiento remoto) | **REST** (*representational state transfer*, un estilo de API web) en `/api/resource` |

Tres diferencias de filosofía merecen una línea cada una:

- **Código contra datos.** Odoo declara el modelo en código (Python) y las pantallas en XML; Frappe declara el DocType como datos que luego generan una clase y un formulario, y se puede crear desde la interfaz sin programar. `erp-ejemplo` está del lado de Odoo.
- **Cómo se extiende.** Odoo extiende modelos y vistas **encima** (herencia); Frappe, con ganchos (**hooks**) que otras *apps* declaran y que el framework llama en puntos acordados. La consecuencia para las actualizaciones es el tema del [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html).
- **El módulo contra la app.** En Odoo, todo se instala en la base de datos como módulos; en Frappe, cada *app* se agrega a un sitio con `bench --site <sitio> install-app <app>`.

Para ver las APIs del lado de afuera, el [capítulo 14](https://aaramirez.github.io/sistemas-erp/14-integraciones.html) compara la API externa de Odoo y la REST de Frappe con las del proyecto, y el [capítulo 15](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html) usa estas diferencias para elegir.

*En otra empresa:* una distribuidora que elige entre los dos pregunta cuántos módulos propios va a necesitar y en qué lenguaje programa su equipo; un operador de internet, si su proceso se parece más a un documento con estados (Frappe) o a una cadena de modelos extendidos (Odoo).

> **Un caso real.** Una cadena de ferreterías de la región abrió una segunda sociedad en otro país con el mismo ERP. Al principio la dueña pidió «una copia del sistema». El consultor funcional propuso una sola base con dos empresas, y lo que más ahorró fue un cuadro de dos columnas: qué se comparte (catálogo, proveedores, listas de precios) y qué se separa (clientes, contabilidad, numeración y usuarios). Dos años después, la contadora de la primera nunca había visto un documento de la segunda. El único susto fue un informe a la medida que sumaba las dos empresas y mezclaba pesos con dólares: el reporte saltó las reglas de empresa porque leía la base directamente.

> **En la práctica.** La arquitectura que viste es la de los ERP modernos de código abierto, y por eso quien aprende una entiende la otra a medias. **SAP S/4HANA**, **Oracle**, **Microsoft Dynamics 365** y **NetSuite** son productos cerrados con otra mecánica de extensión, pero conservan las mismas ideas: un núcleo, objetos de negocio con estados, permisos por rol y por organización, y varias empresas y monedas.

Lo que te llevas: **un ERP moderno es un marco de aplicaciones: modelos declarados, extendidos por herencia, sobre un ORM con permisos por registro.**

### Pruébate

- **¿Qué pasa con los datos iniciales de un módulo cuando se actualiza?**
  Respuesta: No se vuelven a cargar: el código, las columnas, la seguridad y las vistas sí, pero los datos pueden haber cambiado en producción y se respetan.
- **`ventas` quiere guardar el pedido en cada entrega y `inventario` no sabe de pedidos. ¿Cómo lo resuelve sin editar el módulo de inventario?**
  Respuesta: Con una clase `_hereda = "inventario.traslado"` que agrega el campo `pedido_id`. El registro junta las clases de los módulos en una sola y el cargador agrega la columna a la tabla.
- **Un vendedor y la jefa de tienda piden «los pedidos». ¿Por qué uno recibe 207 y la otra 696, y por qué un jefe de almacén recibe 696 pero no puede ver líneas de factura?**
  Respuesta: Por las reglas por registro y los derechos. El vendedor tiene una regla que filtra por su identificador; la jefa, una que deja pasar todo; y el almacén puede leer pedidos pero ningún grupo suyo tiene derecho sobre las líneas de factura (un derecho que falta es un error, no una lista vacía).
- **Una factura de US$6.069,00 se emite a tasa 4.050 y se cobra a 4.180. ¿Cuánto entra al banco y qué se registra aparte?**
  Respuesta: Entran COP 25.368.420 (6.069 × 4.180); la cuenta por cobrar se cancela por COP 24.579.450 (6.069 × 4.050) y la diferencia, COP 788.970, va como ganancia por diferencia de cambio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **migración de base de datos** (*schema migration*) y por qué agregar una columna es fácil pero quitarla o cambiarle el tipo no?
   Pista: busca «database schema migration add column».
2. ¿Cómo debe guardar un sistema las contraseñas de sus usuarios (*hash* con sal, bcrypt o argon2) y por qué guardarlas tal cual es un error grave?
   Pista: busca «password hashing salt bcrypt argon2».
3. ¿Qué diferencia hay entre varias empresas en una sola base (multiempresa) y una base por cliente (*multi-tenant*, multiinquilino)?
   Pista: busca «multi-tenant vs multi-company».
4. ¿Qué es una **inyección SQL** y por qué un informe a la medida no debe armar su consulta pegando texto?
   Pista: busca «SQL injection parametrized queries».

### Para saber más

- [ORM API de Odoo 19: modelos, campos, recordsets, herencia y extensión (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html) · referencia
- [Manifiestos de módulos de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/module.html) · referencia
- [Seguridad en Odoo 19: derechos de acceso, reglas por registro y errores comunes (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html) · referencia
- [Vistas de Odoo 19: registros e herencia de vistas (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_records.html) · referencia
- [Sistema multimoneda de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/multi_currency.html) · referencia
- [DocTypes en Frappe (inglés)](https://docs.frappe.io/framework/user/en/basics/doctypes) · referencia
- [Controladores de DocType en Frappe (inglés)](https://docs.frappe.io/framework/user/en/basics/doctypes/controllers) · referencia
- [Roles y permisos en Frappe (inglés)](https://docs.frappe.io/framework/user/en/basics/users-and-permissions) · referencia
- [Ganchos de Frappe: hooks.py, eventos de documento y tareas programadas (inglés)](https://docs.frappe.io/framework/user/en/python-api/hooks) · referencia
- [Apps de Frappe y su instalación en un sitio (inglés)](https://docs.frappe.io/framework/user/en/basics/apps) · referencia
- [Contabilidad multimoneda en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/multi-currency-accounting) · referencia
