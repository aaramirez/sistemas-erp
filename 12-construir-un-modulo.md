---
titulo: "Construir un módulo paso a paso"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Construir un módulo paso a paso

*Abigail Cordero, la jefa de la tienda de Muebles del Roble, quiere que cada entrega deje registrada su garantía sin que nadie la anote. Hernán Villalobos, el administrador del ERP, lo resuelve con un módulo nuevo. Este capítulo lo construye pieza por pieza: manifiesto, modelos, vistas, permisos, lógica, la herencia que hace nacer la garantía al entregar el pedido y las pruebas que lo cuidan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html.

Hasta aquí el curso usó el **ERP** (*enterprise resource planning*, el sistema que lleva la empresa) como usuario: vendió, compró, fabricó y pagó. En este capítulo y el siguiente se abre el taller. Muebles del Roble tiene un problema concreto: los clientes reclaman por una silla o una mesa y nadie sabe, sin buscar en tres hojas, si todavía está en garantía. El ERP no trae esa función como la necesita la empresa, y construirla es un buen ejemplo de cómo crece sin romperse: **agregando un módulo, no cambiando los que ya existen**.

*Esta sección y las siguientes tienen código; si no programas, lee el primer párrafo de cada una y salta a los laboratorios: son los que muestran las ideas sin una línea de Python.* El [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) explica por dentro el núcleo (el **ORM**, *object-relational mapping*, la capa que traduce las clases de Python a tablas; el registro de modelos, la herencia, los permisos); aquí solo se usa. El módulo completo está en `codigo/erp-ejemplo/cap12/garantias/` del proyecto, y todos los fragmentos de abajo salen de ahí.

## El encargo: registrar las garantías de los muebles vendidos

Imagina que compras una casa y al año se hunde un escalón. Llamas al constructor y él pregunta: ¿cuándo se entregó, qué cubre el contrato, quién lo firmó? Si la respuesta está en tres carpetas distintas, el reclamo se pierde en papeles. Ahora imagina que cada casa trae su **carpeta de garantía** que se arma sola el día que se entrega. Eso es lo que Abigail pide para los muebles: que el día que Casimiro Zúñiga, el jefe del almacén, entregue un pedido, nazca una garantía con su fecha de inicio, su fecha de fin y su estado.

> **Imagínalo así.** Un módulo es un **anexo que se construye al lado de la casa**, con su propia puerta hacia adentro. No se derriban las paredes de la cocina (ventas, inventario) para meter el cuarto nuevo: se agrega una puerta donde hace falta y la casa sigue en pie. Si algún día ya no se quiere el cuarto, se cierra la puerta y se demuele el anexo sin tocar la cocina.

Los requisitos de Abigail, ya traducidos, son cinco:

- Una garantía por cada producto de cada **entrega**, no por cada pedido: si Benjamín Escalante recibe 7 sillas el 14 de octubre y las otras 3 el 19, cada grupo tiene su propia fecha de vencimiento.
- La duración sale de la categoría del producto (12 meses para los muebles terminados, 3 para los accesorios de reventa), y un producto puede traer su propia duración. Estas políticas son inventadas para el curso.
- La garantía pasa por estados: vigente, en reclamo, resuelta o rechazada; y si nadie reclama, vence sola.
- Solo el jefe de ventas administra las políticas; cada vendedor ve las garantías de **sus** pedidos y puede registrar un reclamo.
- La pantalla del pedido muestra cuántas garantías tiene y un botón para abrirlas.

*Diagrama: **El encargo: una garantía por cada entrega.** Arriba, quién pide (Abigail Cordero) y quién construye (Hernán Villalobos, con un módulo nuevo llamado `garantias` que depende de `ventas`). En el centro, una línea de tiempo de octubre de 2026 a noviembre de 2027 con las sillas de Benjamín Escalante: la entrega `ENT/2026/0476` del 14 de octubre (7 sillas) abre una garantía de 12 meses que vence el 14 de octubre de 2027, y la entrega `ENT/2026/0477` del 19 de octubre (3 sillas) abre otra que vence el 19. Debajo, una nota dice que un reclamo la pasa a «en reclamo» y que si nadie reclama vence sola.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-diagrama-1))

En otra empresa el encargo cambia de nombre y no de forma. Un **operador de internet** registra la garantía de los equipos que instala (la **ONT**, *optical network terminal*, el aparato que lleva la fibra al interior de la casa, y el router) desde la visita; una **distribuidora** la lleva por lote o por número de serie; una **clínica** por procedimiento; una **constructora** como posventa de cada obra. Cada una necesita algo que su ERP no trae tal cual, y cada una tiene que decidir cómo agregarlo. Para los equipos devueltos existe la **RMA** (*return merchandise authorization*, la autorización para devolver un equipo): [«Garantías y RMA»](https://aaramirez.github.io/gestion-de-servicio-en-campo/12-garantias-y-rma.html), del curso de gestión de servicio en campo, cuenta el lado del taller; [«Órdenes, garantía y reincidencias»](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html), del curso de **CRM** o *customer relationship management*, el sistema de clientes, cuenta el lado del cliente).

## La estructura de un módulo: manifiesto, modelos, vistas, seguridad y datos

Un **módulo** (*module*, en Odoo también «addon») es una carpeta con un archivo que dice quién es y varias carpetas con lo que aporta. El módulo de garantías se ve así:

```
garantias/
  __manifiesto__.py             nombre, versión, dependencias y la lista de archivos
  __init__.py                   importa modelos.py
  modelos.py                    los modelos y las extensiones, en Python
  seguridad/acceso.csv          qué grupo puede leer, crear, escribir o borrar cada modelo
  seguridad/reglas.csv          qué registros ve cada grupo
  vistas/garantia.xml           formulario, lista y búsqueda de las garantías
  vistas/extensiones.xml        cambios a las pantallas de ventas y de producto
  datos/garantias.politica.csv  datos iniciales: los meses de cada categoría
  tests/                        las pruebas
```

El archivo que manda es el **manifiesto** (*manifest*): un diccionario de Python sin lógica. Dice cómo se llama el módulo, de quién depende y qué archivos debe cargar el instalador:

```
{
    "nombre": "garantias",
    "version": "1.0",
    "resumen": "Garantías de los muebles vendidos: nacen al entregar el pedido, vencen solas y pasan por reclamo, resolución o rechazo.",
    "depende": ["ventas"],
    "seguridad": ["seguridad/acceso.csv", "seguridad/reglas.csv"],
    "vistas": ["vistas/garantia.xml", "vistas/extensiones.xml"],
    "datos": ["datos/garantias.politica.csv"],
}
```

Dos de esos campos cargan casi todo el peso. **`depende`** (*dependencies*) dice qué módulos deben estar instalados antes: garantías extiende el producto, el traslado de inventario y el pedido de venta, y los tres llegan con `ventas`, así que basta nombrar a `ventas`; el instalador trae el resto en orden. Y las listas de archivos son una **promesa**: si el manifiesto lista `vistas/garantia.xml` y el archivo no existe, la instalación se detiene con un error que lo nombra. Odoo usa la misma idea en su `__manifest__.py`, con las claves `depends` y `data` (y `demo` para datos de demostración); la [referencia de manifiestos](https://www.odoo.com/documentation/19.0/developer/reference/backend/module.html) las describe.

*Diagrama: **Cada archivo declara una cosa.** A la izquierda, la carpeta `garantias/` con sus nueve piezas (con archivos **CSV**, *comma-separated values*, texto con valores separados por comas, y vistas **XML**, *Extensible Markup Language*, texto con etiquetas anidadas) y una línea que dice qué declara cada una (el manifiesto en rojo, el código en azul, la seguridad en amarillo, las vistas en celeste y los datos en verde). A la derecha, seis pasos numerados con el orden en que el ERP instala el módulo: dependencias y manifiesto; código y registro de modelos; tablas y columnas; seguridad; vistas; datos. Una franja final dice que si algo falla, el error nombra el archivo o el módulo que lo causó.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-diagrama-2))

El orden de la derecha importa y explica errores reales. Primero el instalador resuelve las dependencias (si falta una, se detiene), después **importa el código** para que los modelos entren al registro, crea las **tablas y columnas** que falten (también en modelos ajenos: garantías le agrega una columna a `producto_producto`), y solo entonces carga la seguridad, las vistas y los datos. Por eso un archivo de datos que apunta a una categoría que todavía no existe falla al final, no al principio.

> **Laboratorio interactivo: Arma un manifiesto**
>
> Cambia la lista de dependencias y los archivos del módulo de garantías, elige en qué base lo instalas (la de Muebles del Roble o una base nueva) y pulsa «Instalar»: mira qué paso del instalador falla, con qué mensaje, y qué queda instalado cuando sí funciona.
>
> Las reglas y los mensajes son los del instalador de `erp-ejemplo` (`nucleo/modulos.py` y `nucleo/registro.py`). «Existe en la carpeta» simula borrar o no haber escrito el archivo. Las dependencias entre módulos son las reales del proyecto: ventas depende de inventario, inventario de contabilidad, y contabilidad de base_roble y producto.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-lab-1

El laboratorio enseña dos cosas que se olvidan al programar. Una: una dependencia sin declarar **no se nota en tu base**, porque los módulos ya están instalados, y explota el día que alguien lo instala en una base nueva. Otra: los datos de un módulo viven aparte de los datos de la empresa; las categorías de producto son de la empresa, no del módulo, y el archivo de políticas las necesita.

## Modelos y campos en Python, con restricciones y campos calculados

Un **modelo** (*model*) es una clase de Python que describe una tabla y sus reglas. Garantías declara dos: la política (cuántos meses por categoría) y la garantía. Esta es la política completa:

```
class Politica(Modelo):
    """Cuántos meses de garantía da una categoría de productos."""
    _nombre = "garantias.politica"
    _descripcion = "la política de garantía"
    _unicos = (("categoria_id",),)
    categoria_id = Muchos2Uno("producto.categoria", requerido=True, etiqueta="Categoría")
    meses = Entero(requerido=True, etiqueta="Meses de garantía")
    cubre = Caracter(etiqueta="Qué cubre")

    def crear(self, vals):
        if isinstance(vals, dict) and int(vals.get("meses") or 0) <= 0:
            raise ErrorValidacion("los meses de una política de garantía deben ser mayores que cero")
        return super().crear(vals)
```

Cada línea tiene un trabajo. `_nombre` crea el modelo. `Muchos2Uno` (*many-to-one*) es una flecha hacia un registro de otro modelo, aquí la categoría. `requerido=True` hace que el ORM rechace un registro sin ese dato. `_unicos` pide que no haya dos políticas para la misma categoría: el ERP crea un índice único en la base de datos. Y la **restricción** (*constraint*) de los meses es código común: se sobrescribe `crear`, se valida y se llama a `super()` para que el ORM haga el resto. Odoo hace lo mismo con el decorador `@api.constrains`; el proyecto lo hace en `crear` y en `escribir`, que es más explícito.

El modelo de la garantía tiene más campos. Estos son los que muestran ideas distintas:

```
class Garantia(Modelo):
    _nombre = "garantias.garantia"
    _descripcion = "la garantía"
    _campo_nombre = "numero"
    _auditar = True                                           # el rastro guarda quién y cuándo
    _unicos = (("traslado_id", "producto_id"),)               # una entrega no repite la garantía de un producto
    ...
    cantidad = Decimal(requerido=True)
    fecha_inicio = Fecha(requerido=True, etiqueta="Fecha de entrega (inicio)")
    meses = Entero(requerido=True, etiqueta="Meses de garantía")   # se copian al emitir
    fecha_fin = Calculado(Fecha(), "calcular_fin", almacenado=True, etiqueta="Vence el")
    dias_restantes = Calculado(Entero(), "calcular_dias", etiqueta="Días que le quedan")

    @depende("fecha_inicio", "meses")
    def calcular_fin(self):
        return sumar_meses(self.fecha_inicio, self.meses) if self.fecha_inicio else None

    def calcular_dias(self):
        return (self.fecha_fin - self.env.fecha).days if self.fecha_fin else 0
```

Hay dos campos **calculados** (*computed*) y no son iguales. `fecha_fin` es **almacenado**: se guarda en la tabla y el ORM lo recalcula solo cuando cambia algo de lo que marca `@depende` (la fecha de inicio o los meses), así se puede buscar y ordenar por él. `dias_restantes` no se guarda: depende de **hoy**, que cambia cada día, y se calcula al leerlo con la fecha del entorno. Regla práctica: lo que depende solo de otros campos se puede almacenar; lo que depende del reloj, no.

Dos decisiones merecen una frase. Los `meses` se **copian** a la garantía al emitirla, no se leen siempre de la política: si en 2027 Abigail cambia la política de 12 a 6 meses, las garantías ya emitidas siguen valiendo 12, porque eso fue lo que se le prometió al cliente. Y la fecha de fin usa una función propia, `sumar_meses`, porque sumar meses a un 31 de agosto no es sumar 30 días: el 31 de agosto más seis meses cae el 28 de febrero (o el 29, en año bisiesto), no en un día que no existe.

```
def sumar_meses(fecha, meses):
    """``fecha`` más ``meses`` meses; si el día no existe en el mes de llegada, el último día (31-08 + 6 meses = 28-02)."""
    cuenta = fecha.month - 1 + meses
    ano, mes = fecha.year + cuenta // 12, cuenta % 12 + 1
    return date(ano, mes, min(fecha.day, calendar.monthrange(ano, mes)[1]))
```

La **seguridad** del módulo es de datos, no de código. `seguridad/acceso.csv` dice qué puede hacer cada grupo, y `seguridad/reglas.csv` qué registros ve:

```
modelo,grupo,leer,crear,escribir,borrar
garantias.*,ventas_jefe,1,1,1,1
garantias.garantia,ventas_vendedor,1,0,1,0
garantias.politica,ventas_vendedor,1,0,0,0
garantias.*,almacen,1,0,0,0
garantias.*,contabilidad,1,0,0,0
```

El vendedor puede leer y escribir garantías (registrar un reclamo es escribir) pero no crearlas ni borrarlas, y solo lee las políticas. Y su regla por registro, en `reglas.csv`, es `[('pedido_id.vendedor_id','=',$usuario)]`: ve las garantías de pedidos suyos. Es el mismo patrón que ya usa `ventas` para los pedidos, y el equivalente de los archivos `ir.model.access.csv` y las reglas de registro de Odoo ([seguridad](https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html)).

## Vistas, menús y acciones en XML

Una **vista** (*view*) describe una pantalla como datos: qué campos, en qué orden y con qué botones. El ERP las lee de archivos XML, no de código. El formulario de la garantía, resumido:

```
<vista id="garantias.garantia_formulario" modelo="garantias.garantia" tipo="formulario" nombre="Garantía">
  <formulario>
    <cabecera>
      <boton nombre="reclamar" texto="Reclamar" estados="vigente"/>
      <boton nombre="resolver" texto="Resolver" estados="en_reclamo"/>
      <boton nombre="rechazar" texto="Rechazar" estados="en_reclamo"/>
    </cabecera>
    <grupo titulo="Garantía">
      <campo nombre="numero"/><campo nombre="estado"/><campo nombre="cliente_id"/>
      ...
    </grupo>
    <grupo titulo="Vigencia">
      <campo nombre="fecha_inicio"/><campo nombre="meses"/><campo nombre="fecha_fin"/><campo nombre="dias_restantes"/>
    </grupo>
  </formulario>
</vista>
```

Cada `<boton>` nombra un método del modelo (`reclamar`, `resolver`) y dice en qué estados se muestra con `estados`. Además del formulario hay una lista y una búsqueda con filtros («Vigentes», «En reclamo»). Dos aclaraciones honestas sobre el proyecto: `erp-ejemplo` no tiene **menús** ni **acciones de ventana**, que en Odoo son archivos `<menuitem>` y registros de acción que dicen «al pulsar este menú, abre esta lista»; aquí el botón del pedido devuelve esa misma información como un resultado (lo vemos más abajo). Y el comando `python -m erp.vista`, que dibuja una vista en texto, solo pinta campos y grupos: los botones se ven en el XML final, que es lo que imprime el comando de apoyo del capítulo, `python -m cap12.arch`.

> **Laboratorio interactivo: Ciclo de vida de la garantía**
>
> Dibuja los estados y las transiciones de la garantía y prueba qué botón aparece en cada estado. Hay dos cuadros que no tienen por qué coincidir: dónde se ve cada botón (la pantalla) y qué pasos permite el modelo. Marca un botón donde el modelo no deja el paso, púlsalo y lee el error.
>
> El botón solo decide si se ve; quien decide si el paso se hace es el modelo. Por eso los dos cuadros son independientes: marca un botón en un estado donde el modelo no deja el paso y mira qué responde. Los mensajes son los del módulo `cap12/garantias`.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-lab-2

## Lógica de negocio: botones, cambios de estado y validaciones

Un botón de un ERP no hace nada por sí mismo: llama a un **método** del modelo, que contiene la lógica. Los tres botones de la garantía son tres métodos, y los tres siguen el mismo patrón: validar lo que escribió el usuario, comprobar que el paso está permitido y recién entonces escribir.

```
@publico
def reclamar(self, motivo):
    """El cliente reclama: solo una garantía vigente y dentro de su plazo."""
    if not (motivo or "").strip():
        raise ErrorValidacion("el reclamo necesita un motivo")
    for g in self:
        estados.comprobar(g, "en_reclamo", "reclamar")
        if g.fecha_fin < self.env.fecha:
            raise ErrorValidacion(f"la garantía {g.numero} venció el {g.fecha_fin}: ya no se puede reclamar")
        g.escribir({"estado": "en_reclamo", "motivo_reclamo": motivo})
    return True
```

`@publico` marca el método como llamable desde fuera: la **API** (*application programming interface*, la puerta por la que otros programas usan el ERP) lo ofrece como `/api/metodo/garantias.garantia.reclamar`, y quien lo llama necesita el derecho de escribir en el modelo, como en Odoo. `estados.comprobar` consulta la **máquina de estados** del modelo, que es una tabla:

```
_transiciones = {"vigente": ("en_reclamo", "vencida"), "en_reclamo": ("resuelta", "rechazada"),
                 "resuelta": (), "rechazada": (), "vencida": ()}
```

Si alguien intenta resolver una garantía vigente, el error está escrito con palabras del negocio: `TransicionProhibida: no se puede resolver la garantía en vigente`. Y como `_estados_bloqueados` lista `resuelta`, `rechazada` y `vencida`, una garantía en esos estados ya no se edita: es un documento cerrado, como una factura confirmada. El rastro de auditoría (`_auditar = True`) guarda quién y cuándo hizo cada cambio.

*Diagrama: **La garantía como máquina de estados.** Cinco estados: `vigente` (nace al entregar), `en reclamo`, `resuelta`, `rechazada` y `vencida`. De `vigente` sale `reclamar()` hacia `en reclamo`, y una flecha punteada, `vencer_vencidas()` (una tarea programada), hacia `vencida`. De `en reclamo` salen `resolver()` hacia `resuelta` y `rechazar()` hacia `rechazada`. Bajo cada estado, los botones que muestra el formulario (en vigente, Reclamar; en reclamo, Resolver y Rechazar). Resuelta, rechazada y vencida son estados finales: el modelo ya no deja editar la garantía.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-diagrama-3))

Queda una pieza: el vencimiento. Nadie pulsa un botón para que una garantía venza; lo hace el paso del tiempo. Ese es el trabajo de una **tarea programada** (*scheduled job*): un método que alguien llama cada noche y que pasa a «vencida» toda garantía vigente cuya fecha de fin ya pasó. En el módulo es `vencer_vencidas()`; en Odoo se declara como una acción planificada y en Frappe en la clave `scheduler_events` de `hooks.py` (las dos las verás en la última sección). Un detalle del modelo: lo que simplifica esta versión es que un reclamo **cierra** la garantía. En un ERP real habría varios reclamos por garantía, cada uno con su historia; aquí un reclamo resuelto es el final, para que el ejemplo quepa en una página.

## Extender un modelo existente: la garantía nace al entregar el pedido

Falta lo principal: que la garantía nazca sola. La entrega no es un modelo del módulo: es `inventario.traslado`, del módulo de inventario, y quien la valida es Casimiro. Hay que enchufarse a ella **sin modificarla**. Para eso el módulo de inventario dejó un **punto de extensión** (*extension point*, también llamado gancho o *hook*): un método vacío, `_despues_de_validar`, que se llama justo después de mover la mercadería. El módulo de ventas ya lo usa para anotar lo entregado en el pedido; garantías lo usa también:

```
class TrasladoGarantias(Modelo):
    """Aquí nace la garantía: cuando se valida una entrega a un cliente."""
    _hereda = "inventario.traslado"

    def _despues_de_validar(self, hechas):
        super()._despues_de_validar(hechas)               # primero lo que ya hacían inventario y ventas
        if self.destino_tipo == "cliente" and self.pedido_id:
            self.env.sudo()["garantias.garantia"]._desde_entrega(self, hechas)
```

`_hereda` no crea un modelo: **extiende** uno existente. Las clases de todos los módulos que extienden `inventario.traslado` se combinan en una sola, y el último módulo instalado va primero en la cadena. Por eso este método llama a `super()`: para que inventario y ventas hagan lo suyo, y después agrega lo propio. La condición `destino_tipo == "cliente"` deja afuera las entregas intermedias entre ubicaciones y las devoluciones. Y `env.sudo()` (de *superuser do*, «hacer como superusuario», un nombre heredado de Unix) crea la garantía sin los permisos del usuario: Casimiro entrega pedidos, no administra garantías, y no debería necesitar el derecho de crearlas. (`pedido_id` es un campo que agregó `ventas` al traslado: otro ejemplo de extensión.)

```
def _desde_entrega(self, traslado, hechas):
    """Crea la garantía de cada producto con garantía que salió en esta entrega. ``hechas``: {línea: cantidad}.
    Si la entrega ya tiene garantía de ese producto, no la repite."""
    ...
    for producto_id, cantidad in por_producto.items():
        producto = env["producto.producto"].navegar(producto_id)
        meses = producto.meses_de_garantia()
        ya = env["garantias.garantia"].buscar([("traslado_id", "=", traslado.id), ("producto_id", "=", producto_id)], limite=1)
        if meses <= 0 or ya:
            continue
        nuevas = nuevas | env["garantias.garantia"].crear({... "cantidad": cantidad, "meses": meses,
                                                             "fecha_inicio": traslado.fecha_hecha or env.fecha})
```

La fecha de inicio es la de la **entrega**, no la del pedido: lo que cuenta es el día que el mueble llegó a la casa. Y la duración la decide `meses_de_garantia()`, que el módulo le agregó al **producto** con otra extensión: si el producto trae sus propios meses (un campo nuevo, `meses_garantia`) manda ese número; si no, la política de su categoría.

*Diagrama: **Cómo nace la garantía al entregar.** Cinco participantes: Casimiro (almacén), `inventario.traslado.validar()`, la extensión de `ventas`, la extensión de `garantias` y el modelo `garantias.garantia`. En orden: ① Casimiro entrega el pedido; ② el traslado mueve el inventario y deja el asiento de costo; ③ llama a `_despues_de_validar`, que cae primero en la extensión de garantías (el último módulo instalado va primero); ④ garantías llama a `super()`, y ventas suma lo entregado y cierra el pedido si está completo; ⑤ vuelve la llamada; ⑥ garantías crea una garantía por cada producto con política; ⑦ nace la garantía, vigente, con su fecha de fin. Una franja final dice que si se desinstala el módulo la entrega funciona igual.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-diagrama-4))

Falta la pantalla. El pedido de ventas es una pantalla que no es nuestra y le agregamos dos cosas (un botón que abre las garantías y un campo que las cuenta) con una vista heredada, que apunta con una expresión **xpath** (de *XML Path Language*, una ruta para señalar un elemento dentro de un XML) al lugar donde insertar:

```
<vista id="garantias.pedido_garantias" modelo="ventas.pedido" tipo="formulario" hereda="ventas.pedido_formulario">
  <xpath expr="//grupo[@titulo='Pedido']" posicion="antes">
    <cabecera><boton nombre="ver_garantias" texto="Ver garantías"/></cabecera>
  </xpath>
  <xpath expr="//grupo[@titulo='Totales']" posicion="despues">
    <grupo titulo="Garantías"><campo nombre="garantias_cantidad"/></grupo>
  </xpath>
</vista>
```

Y el botón llama a un método que el módulo le agregó al pedido con una tercera extensión:

```
@publico
def ver_garantias(self):
    """El botón «Ver garantías»: devuelve qué abrir (en Odoo, una acción de ventana)."""
    p = self.uno()
    return {"modelo": "garantias.garantia", "titulo": f"Garantías de {p.numero}",
            "dominio": [["pedido_id", "=", p.id]], "ids": list(p.garantias.ids)}
```

*Diagrama: **Una pantalla que no es tuya, extendida sin tocarla.** Tres columnas. A la izquierda, la vista base del módulo `ventas`: un grupo «Pedido», las líneas y un grupo «Totales». En el centro, la vista heredada del módulo `garantias`, con dos instrucciones `xpath`: antes del grupo «Pedido» inserta una cabecera con el botón «Ver garantías», y después de «Totales» inserta un grupo «Garantías» con el campo `garantias_cantidad`. A la derecha, la vista final que ve el usuario, con las dos piezas combinadas. Abajo, la misma técnica agrega «Meses de garantía» al formulario del producto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-diagrama-5))

Odoo usa la misma mecánica, y la [documentación de herencia](https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101/12_inheritance.html) es el mejor complemento de esta sección: `_inherit` sin `_name` extiende un modelo en su lugar, y una vista heredada apunta con `inherit_id` y `xpath`, con `position` `before`, `after`, `inside` o `replace`. Lo que `erp-ejemplo` llama `_hereda` y `posicion="despues"` allá es `_inherit` y `position="after"`.

### Práctica (en la terminal): Instala el módulo de garantías y crea una garantía desde una entrega

Vas a instalar el módulo en una base **aparte** (así tu `erp.db` queda intacta), crear una entrega y ver nacer la garantía. Necesitas el proyecto `erp-ejemplo` con su entorno virtual activado (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` del proyecto explican la instalación). Lo primero es apuntar esta terminal a otra base y crearla (unos diez segundos):

```
# Windows (PowerShell)
$env:ERP_DB = "garantias.db"
python -m erp.iniciar

# macOS y Linux
export ERP_DB=garantias.db
python -m erp.iniciar
```

Después instala el módulo y mira la lista (`--ruta cap12` le dice al ERP dónde buscar módulos que no son suyos, como el `--addons-path` de Odoo; la base recuerda esa carpeta, así que los demás comandos ya no la piden):

```
python -m erp.instalar garantias --ruta cap12
python -m erp.modulos
```

Primero crea las garantías de las entregas que ya estaban hechas (el módulo se instaló con el negocio andando) y mira las dos sillas de Benjamín:

```
python -m cap12.desde_entregas
python -m erp.ver ventas.pedido PV/2026/0477
```

Y después haz una entrega nueva: el programa vende dos sillas, las entrega desde el almacén y muestra la garantía que nació. Mira también cómo quedó la pantalla del pedido:

```
python -m cap12.entregar
python -m cap12.arch ventas.pedido formulario
```

1. En `erp.modulos`, busca `garantias` y mira de qué depende.
2. En `erp.ver` del pedido `PV/2026/0477` (las 10 sillas de Benjamín), mira el bloque `garantias`: anota las dos cantidades, las entregas de las que vienen y el número de cada garantía (`GAR/2026/0795` y `GAR/2026/0796`; si los tuyos difieren, usa los que imprima). Para ver sus fechas corre `python -m erp.ver garantias.garantia GAR/2026/0795` y mira `fecha_inicio` y `fecha_fin`; repítelo con la otra.
3. En la salida de `cap12.entregar`, compara «Garantías antes de entregar» con «Garantías ahora», y mira la fecha de inicio y la de fin de la garantía nueva.
4. En la salida de `cap12.arch`, busca el elemento `boton` y la línea `viene de`.

**Qué observar:** el pedido `PV/2026/0477` tiene dos garantías, de 7 y de 3 sillas, cada una atada a su entrega (`ENT/2026/0476` y `ENT/2026/0477`) y con su propia fecha de inicio (14 y 19 de octubre de 2026), así que vencen (14 y 19 de octubre de 2027) con cinco días de diferencia. El pedido nuevo pasa de 0 a 1 garantía **sin que nadie la creara**: la creó el gancho al validar la entrega, con 12 meses porque la silla es un mueble terminado. Y la pantalla final del pedido dice que viene de dos vistas, `ventas.pedido_formulario` y `garantias.pedido_garantias`: el botón «Ver garantías» está ahí sin que nadie haya editado el archivo de ventas. Cuando termines, libera la terminal con `Remove-Item Env:ERP_DB` (PowerShell) o `unset ERP_DB` (macOS y Linux); tu `erp.db` sigue como estaba.

## Pruebas automáticas del módulo y entornos de desarrollo

Un módulo que nadie prueba se rompe en silencio. Las **pruebas automáticas** (*automated tests*) son programas que ejecutan el módulo y verifican el resultado, y se corren cada vez que se cambia algo. El módulo trae `tests/test_garantias.py` con 20 pruebas escritas con **pytest**, la herramienta de pruebas más usada de Python. Esta es la que pide el temario: confirma un pedido, lo entrega y verifica que nace la garantía.

```
def test_al_entregar_el_pedido_nace_la_garantia(sim):
    pedido = vender_y_entregar(sim, "MUE-001", 2)
    (g,) = garantias_de(sim, pedido)
    assert g.numero.startswith("GAR/2026/") and g.estado == "vigente"
    assert g.cantidad == 2 and g.meses == 12 and g.cliente_id.nombre == "Benjamín Escalante"
    assert g.fecha_inicio == date(2026, 7, 1) and g.fecha_fin == date(2027, 7, 1)
    assert pedido.sudo().garantias_cantidad == 1
```

El argumento `sim` es una **fixture** (*fixture*): una preparación que pytest arma una vez y entrega a cada prueba que la pide. Esta crea una empresa con sus maestros y sus saldos, instala el módulo y devuelve el entorno. Lo importante es **dónde** se hace: en una base **en memoria** (SQLite puede vivir solo en la memoria de la computadora, sin archivo), que desaparece cuando termina el proceso. La prueba puede confirmar pedidos, entregar y romper cosas sin dejar rastro ni tocar tu `erp.db`.

Las 20 pruebas cubren lo que el capítulo fue enseñando: que el manifiesto sea válido y que un archivo que falta dé un error claro; que una entrega parcial dé **una garantía por entrega**, cada una con su fecha; que el producto mande sobre la política de su categoría; que cambiar la política no toque las garantías ya emitidas; que una devolución no cree otra; que `generar_desde_entregas` no duplique; que las transiciones prohibidas den su error; que un reclamo fuera de plazo se rechace; que un vendedor vea solo las garantías de sus pedidos y el almacén las lea sin poder reclamar; y que la pantalla del pedido reciba el botón. Cada una es corta porque la preparación está en la fixture.

### Práctica (en la terminal): Corre las pruebas del módulo y mira que no dejan nada

Con el mismo entorno virtual activado, corre las pruebas del módulo (no necesitas haber hecho la práctica anterior), primero todas y después una sola, con detalle:

```
python -m pytest cap12 -q
python -m pytest cap12 -q -k "entrega_parcial" -v
```

Luego rompe algo a propósito para ver cómo avisa una prueba. **Hazlo en una copia del proyecto** (o con git limpio, para poder volver atrás). Abre `cap12/garantias/modelos.py`, en el método `reclamar` cambia `g.fecha_fin < self.env.fecha` por `g.fecha_fin > self.env.fecha`, guarda, y corre otra vez las pruebas. Al terminar, devuelve el cambio o borra la copia.

```
python -m pytest cap12 -q
```

1. En la primera corrida, anota cuántas pruebas pasaron y cuánto tardaron.
2. En la segunda, mira el nombre completo de la prueba que se ejecutó.
3. Después de romper `reclamar`, mira **cuáles** pruebas fallan y lee el mensaje de la primera.
4. Revisa que no apareció ningún archivo `.db` nuevo en la carpeta del proyecto.

**Qué observar:** las 20 pruebas pasan en unos tres segundos, y ninguna deja un archivo de base de datos: corren sobre una base que se crea en memoria y se descarta al terminar. Con el cambio roto fallan **cinco**: `test_ciclo_de_vida_reclamar_y_resolver`, `test_rechazar_un_reclamo_deja_el_motivo`, `test_no_se_reclama_fuera_de_plazo_y_las_vencidas_se_marcan`, la de que cada vendedor ve solo las garantías de sus pedidos y la de que el almacén lee pero no reclama; las otras 15 siguen pasando, y la lectura del error dice qué esperaba y qué recibió. Esa es la ventaja de las pruebas: el error aparece en tu computadora en segundos, no en la tienda con un cliente delante. Si tu `erp.db` está intacta después de correrlas, la prueba hizo lo que prometía.

Las pruebas son parte de un **entorno de desarrollo**: un lugar donde se puede romper todo. En este proyecto es un entorno virtual de Python (los paquetes del curso viven aparte de los de tu computadora), una base de datos distinta de la «de verdad» (la variable `ERP_DB` apunta a otro archivo) y el código en un repositorio de **git** para volver atrás. Una empresa real suma un entorno de ensayo con una copia de la base de producción y un paso automático que corre las pruebas antes de cada cambio; esa parte, la integración y el despliegue continuos, está en el curso de [DevOps](https://aaramirez.github.io/devops/). Para los lectores que no programan: lo que debe quedarte es la pregunta que se hace en un proyecto serio antes de aceptar un módulo propio, **¿tiene pruebas?**, porque sin ellas cada actualización del ERP se vuelve una apuesta (el [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html) sigue ese hilo).

## El mismo módulo en ERPNext: DocTypes y controladores en Frappe

**ERPNext** corre sobre **Frappe**, un marco de aplicaciones con otra manera de pensar el mismo problema. Lo que en Odoo y en `erp-ejemplo` es una clase de Python con campos y una vista XML, en Frappe es un **DocType** (*document type*): una definición, guardada como datos, que describe los campos de un documento, sus permisos y su aspecto. La pantalla de formulario sale del DocType en lugar de escribirse aparte. La lógica va en el **controlador** (*controller*), una clase de Python que extiende `Document`, con métodos que el marco llama en momentos fijos de la vida del documento (antes de guardar, al validar, al confirmar…). La [documentación de controladores](https://docs.frappe.io/framework/user/en/basics/doctypes/controllers) lista esos ganchos.

Así sería, a grandes rasgos, la garantía. Es un **boceto** para ver la forma, no un módulo probado:

```
# Controlador del DocType «Garantia» (boceto): la validación vive en un método del documento
import frappe
from frappe.model.document import Document

class Garantia(Document):
    def validate(self):
        if self.meses <= 0:
            frappe.throw("Una garantía necesita al menos un mes")
```

```
# hooks.py de la app (boceto): al confirmar una nota de entrega, llamar a nuestra función
doc_events = {
    "Delivery Note": {"on_submit": "garantias.eventos.crear_garantias"},
}
scheduler_events = {
    "daily": ["garantias.tareas.vencer_vencidas"],
}
```

Mira la correspondencia, porque es lo que se aprende al pasar de un sistema a otro: el **gancho** `_despues_de_validar` de `erp-ejemplo` es el `doc_events` de Frappe; la tarea programada `vencer_vencidas` es una entrada en `scheduler_events`; el manifiesto es la carpeta de la app con su `hooks.py` (con `required_apps` para declarar dependencias); y `Delivery Note` es el nombre, en ERPNext, de la nota de entrega. La [documentación de hooks](https://docs.frappe.io/framework/user/en/python-api/hooks) cuenta `doc_events` y `scheduler_events`, y desde la versión 16 agrega `extend_doctype_class`, que permite a una app agregar métodos a la clase de un DocType ajeno, la herencia de modelos de este capítulo. Para agregar un campo a un DocType ajeno, en cambio, Frappe tiene el *Custom Field*, un campo que vive en la base de datos (el [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html) lo compara con el módulo).

*Diagrama: **El mismo módulo en tres sistemas.** Una tabla con tres columnas, Odoo, `erp-ejemplo` y Frappe/ERPNext, y ocho filas: declarar el módulo (manifiesto, `__manifiesto__.py` o una app con `hooks.py`), un modelo nuevo (clase con `_name`, clase con `_nombre` o DocType con controlador), extender uno ajeno (`_inherit`, `_hereda`, o Custom Field, `doc_events` y `extend_doctype_class`), la pantalla (vista XML con `inherit_id` y `xpath`, vista XML con `hereda` y `xpath`, o formulario que sale del DocType), permisos, datos iniciales, tarea programada y reacción a un cambio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html#12-diagrama-6))

Una advertencia antes de programar: **mira lo que ya trae**. ERPNext tiene un documento propio, *Warranty Claim*, que registra el reclamo de un cliente contra un número de serie con los estados «Open», «Work In Progress», «Closed» y «Cancelled» (según su [manual](https://docs.frappe.io/erpnext/user/manual/en/warranty-claim)); funciona por número de serie, no por entrega y cantidad como el módulo de este capítulo, así que quizá no calzara con Muebles del Roble, pero antes de escribir código se compara. Es la pregunta que abre el capítulo 13: **¿hace falta programar esto?**

> **Un caso real.** Un operador **FTTH** (*fiber to the home*, fibra hasta la casa) de la región llevaba la garantía de los equipos que instalaba (la ONT y el router) en una hoja que el despacho llenaba al cerrar cada visita. Cuando un cliente reclamaba al año, el agente buscaba la fecha de instalación en la hoja, la de la visita en el sistema de campo y el contrato en otra carpeta. El operador resolvió el problema con un módulo muy parecido al de este capítulo: una garantía que nace cuando la orden de instalación se cierra, con su fecha de fin y sus estados, y una pantalla en la ficha del cliente. Dos lecciones salieron del proyecto: que la fecha de inicio es la del cierre de la visita, no la de la venta, y que sin pruebas el módulo habría roto en la siguiente actualización del sistema.

> **En la práctica.** Los tres ERP del capítulo resuelven un módulo nuevo con la misma receta: un lugar donde declararlo (manifiesto o app), modelos con sus campos, pantallas descritas como datos, permisos aparte y ganchos para reaccionar a lo que hacen otros. En Odoo se escribe en Python y XML dentro de un directorio de módulos; en Frappe se crea la app con `bench` (la herramienta de línea de comandos de Frappe para crear y administrar apps y sitios) y se arma el DocType desde la propia interfaz del sistema, y el controlador y el **JSON** (*JavaScript Object Notation*, texto estructurado de pares nombre-valor) quedan guardados como archivos de la app. **En otra empresa:** una distribuidora que vende electrodomésticos haría un módulo de garantías muy parecido, pero atado al número de serie del equipo y no a la entrega; una constructora haría uno de posventa por obra. Lo que cambia es el modelo; lo que se mantiene es la estructura de carpetas y la herencia.

Lo que te llevas: **un módulo bien hecho agrega sin modificar: extiende modelos y vistas ajenos por herencia y declara sus propios permisos.**

### Pruébate

- **¿Por qué el módulo de garantías declara `depende: ["ventas"]` y no lista también `inventario` y `producto`?**
  Respuesta: Porque `ventas` ya depende de `inventario`, y este de `contabilidad`, que trae `base_roble` y `producto`. El instalador resuelve las dependencias de las dependencias; basta con nombrar la más cercana. Lo que no se puede es omitirla: en tu base no se notaría, pero en una base nueva el registro fallaría al extender un modelo que no existe.
- **¿Por qué los meses se copian a cada garantía en lugar de leerse siempre de la política?**
  Respuesta: Porque lo que se le prometió al cliente no debe cambiar si después cambia la política. Con la copia, la garantía emitida en octubre de 2026 vale 12 meses aunque en 2027 la política baje a 6.
- **Casimiro entrega un pedido y la garantía nace aunque él no tiene derecho a crearla. ¿Cómo es posible?**
  Respuesta: El gancho `_despues_de_validar` llama a `env.sudo()`, que ejecuta esa creación sin los permisos del usuario: es una acción del sistema como consecuencia de la entrega, no una decisión de Casimiro.
- **Aparece un botón «Resolver» en una garantía vigente y el usuario lo pulsa. ¿Qué pasa y por qué el botón no lo evita?**
  Respuesta: El modelo responde «no se puede resolver la garantía en vigente»: la regla vive en la máquina de estados del modelo. El botón solo decide si se ve; si la pantalla y el modelo no coinciden, el usuario recibe un error en lugar de una acción imposible.
- **¿Por qué las pruebas del módulo no dejan ningún archivo de base de datos?**
  Respuesta: Porque corren sobre una base SQLite en memoria que se crea al empezar la sesión de pruebas y desaparece al terminar el proceso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es XPath y qué otras expresiones, además de `//grupo[@titulo='Pedido']`, permite escribir para señalar un elemento de un XML?
   Pista: busca «XPath tutorial».
2. ¿Qué es el versionado semántico (*semantic versioning*) y qué dicen sus tres números sobre una versión de un módulo?
   Pista: busca «semver.org».
3. ¿Qué es una transacción de base de datos y qué significa *rollback*? Odoo corre sus pruebas dentro de una que nunca se confirma.
   Pista: busca «database transaction rollback».
4. Python ordena las clases de una herencia múltiple con el **orden de resolución de métodos** (*method resolution order*, MRO). ¿Qué es la linealización C3 y qué error da Python cuando dos clases piden órdenes contradictorios?
   Pista: busca «Python C3 linearization MRO TypeError».

### Para saber más

- [Manifiestos de módulos (Odoo 19, inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/module.html) · referencia
- [Herencia de modelos y de vistas (Odoo 19, inglés)](https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101/12_inheritance.html) · lectura
- [Pruebas de un módulo de Odoo 19, TransactionCase (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/testing.html) · referencia
- [Controladores de un DocType (Frappe, inglés)](https://docs.frappe.io/framework/user/en/basics/doctypes/controllers) · referencia
- [Hooks de una app de Frappe (inglés)](https://docs.frappe.io/framework/user/en/python-api/hooks) · referencia
- [Warranty Claim en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/warranty-claim) · referencia
- [Documentación de pytest (inglés)](https://docs.pytest.org/en/stable/) · referencia
