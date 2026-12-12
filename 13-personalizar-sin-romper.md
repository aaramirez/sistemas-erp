---
titulo: "Personalizar sin romper las actualizaciones"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Personalizar sin romper las actualizaciones

*Muebles del Roble recibe cada semana pedidos de cambio al ERP: un campo, un aviso, un cálculo distinto. Hernán Villalobos aprendió que cada uno se paga dos veces: el día que se hace y el día que llega una versión nueva. Este capítulo ordena las opciones en una escalera y enseña a elegir el peldaño más bajo que alcance.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html.

En el capítulo anterior, Hernán construyó un módulo de garantías. Ahora la fila de pedidos de cambio al **ERP** (*enterprise resource planning*, el sistema que lleva la empresa) es más larga: Abigail Cordero quiere un campo nuevo en el cliente, Amalia Cifuentes un aviso cuando una orden de compra pasa de cierto monto, Casimiro Zúñiga otro informe del almacén. Todos parecen pequeños. La pregunta de este capítulo es la que Hernán se hace antes de decir que sí: **¿dónde vive este cambio y cuánto me costará cuando salga la versión siguiente?**

*Las secciones con código lo avisan al principio; si no programas, lee el primer párrafo y salta al laboratorio.* El [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) explica el núcleo y el [capítulo 12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html) construye un módulo; aquí se comparan las alternativas. En otra empresa la fila de pedidos es la misma con otros nombres: una clínica quiere un campo en la ficha del paciente, un operador de internet, un aviso cuando un equipo no responde.

## La escalera de la personalización: configuración, campos de usuario, automatizaciones, módulos propios y modificar el núcleo

Piensa en una casa que alquilas. Puedes **mover los muebles** (configuración), **colgar cuadros y poner estantes** que se quitan sin dejar huella (campos y automatizaciones), **hacer una ampliación** con permiso del dueño y planos propios (un módulo) o **tumbar una pared maestra** (modificar el núcleo). Todo es posible; lo que cambia es qué pasa el día que el dueño pinta el edificio o lo reforma.

> **Imagínalo así.** Cada peldaño de la escalera te acerca al corazón del sistema y te aleja de las actualizaciones fáciles. Mover muebles no le importa al dueño; tumbar una pared maestra sí: cada reforma del edificio exigirá volver a revisar tu pared.

Los cinco peldaños, de abajo hacia arriba:

1. **Configuración** (*configuration*): usar las opciones que el sistema ya trae: listas de precios, impuestos, plantillas de impresión, límites de crédito. Cuesta casi nada y sobrevive a todas las versiones.
2. **Campos de usuario** (*custom fields*): agregar un dato más a un documento desde la interfaz, sin programar. En Odoo se hace con Studio y en ERPNext con *Custom Field* ([la guía](https://docs.frappe.io/erpnext/user/manual/en/custom-field)); el dato vive en la base y el sistema lo conserva al actualizar.
3. **Automatizaciones y scripts** (*automations*, *server scripts*): reglas «cuando pasa X, haz Y» o un trozo corto de código guardado en la base. ERPNext tiene [scripts del servidor](https://docs.frappe.io/framework/user/en/desk/scripting/server-script); Odoo, acciones automatizadas. Son pocas líneas, pero ya hay código que mantener.
4. **Módulo propio por herencia** (*custom module*): el del capítulo 12. Código versionado que **extiende** lo existente sin modificarlo.
5. **Modificar el núcleo** (*core patch*, *fork*): editar los archivos del propio sistema. Hace lo que quieras, y se convierte en una copia que ya no recibe las versiones nuevas sin trabajo.

*Diagrama: **La escalera de la personalización.** Cinco peldaños que suben de izquierda a derecha: configuración, campo de usuario, automatización, módulo por herencia y modificar el núcleo. Debajo de cada uno, qué le pasa cuando llega una versión: se conserva, casi siempre se conserva, se rompe si cambia lo que usa, se prueba en cada versión, o cada versión es un proyecto. Una flecha vertical roja dice: más altura, más libertad y más costo al actualizar. *git* es el programa que guarda el historial de los cambios del código.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-diagrama-1))

El caso de este capítulo viene de Abigail: la cadena Almacenes Centro, uno de los clientes grandes de la tienda, exige que en cada pedido de venta figure **el código con que la cadena identifica a Muebles del Roble**, escrito `PRV-` y cinco dígitos. Es un dato más con un formato. En la práctica lo resolvemos de dos maneras y comparamos.

> **Laboratorio interactivo: Simulador de actualización**
>
> Diez pedidos de cambio de Muebles del Roble. Elige en qué peldaño resuelves cada uno (nunca por debajo del mínimo que alcanza), pasa a la versión siguiente y mira cuáles se conservan, cuáles hay que revisar y cuáles se rompen, con las horas (inventadas) que cuesta repararlas.
>
> Es un juguete para ver la mecánica: las horas son inventadas y los «cambios del núcleo» son una lista fija de doce piezas (campos, métodos, vistas y rutas). Cada personalización depende de algunas de ellas según el peldaño donde la pongas. Un peldaño por debajo del mínimo no alcanza para lo que se pidió y está desactivado.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-lab-1

Fíjate en lo que muestra el simulador: los peldaños bajos casi no se tocan, el módulo por herencia solo se rompe cuando cambia justo lo que extiende, y el núcleo modificado paga siempre, haya cambiado lo suyo o no.

## Adaptar el proceso o adaptar el sistema: la pregunta antes de cada cambio

Un ERP no es una hoja en blanco: trae una manera de trabajar escrita por miles de empresas. Cuando alguien pide un cambio hay una pregunta anterior al peldaño: **¿el sistema debe cambiar o debe cambiar el proceso?** Un paso extra de revisión para pedidos de menos de US$ 100 en la tienda en línea cuesta más en horas de la gente que lo que protege. Quizá lo correcto no es programar nada: es cambiar la regla.

*Diagrama: **Cómo decidir ante un pedido de cambio.** Un árbol de decisión con cinco preguntas en cascada, siempre la más barata primero: ¿se puede cambiar el proceso y no el sistema? (sí: cambia el proceso); ¿hay una opción de configuración que lo hace? (sí: configúralo, peldaño 1); ¿basta un dato más o validar un formato? (campo de usuario, peldaño 2); ¿es una regla simple «cuando pasa X, haz Y»? (automatización, peldaño 3); ¿se logra extendiendo con herencia, ganchos o la API (*application programming interface*, la interfaz con la que un programa le pide cosas a otro)? (módulo, peldaño 4). Si todas las respuestas son «no», el último recurso, en rojo: modificar el núcleo, y antes preguntar si este sistema es el adecuado para ese proceso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-diagrama-2))

Cuatro preguntas que Hernán hace antes de aceptar, en este orden: ¿qué problema hay detrás del pedido (no la solución que alguien imaginó)?, ¿cuántas personas lo usarán y cada cuánto?, ¿lo hace ya el sistema con otro nombre?, ¿qué pasa si no se hace? El laboratorio siguiente entrena justamente esa mirada, con costos a cinco años.

> **Laboratorio interactivo: ¿Configurar o programar?**
>
> Diez pedidos de usuarios. Clasifica cada uno en el camino que elegirías, compara con el más bajo que alcanza y mira el costo a cinco años según cuántas actualizaciones haya. Las horas son inventadas: lo que importa es la proporción.
>
> Los costos son inventados, para comparar caminos: cada peldaño tiene un costo de construir y un costo de mantener en cada actualización (peldaño 0: capacitar y cambiar el proceso; 1: configurar; 2: campo de usuario; 3: automatización; 4: módulo por herencia; 5: modificar el núcleo). Si eliges un camino que no alcanza para lo pedido, se cuenta lo gastado y además hacerlo bien después.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-lab-2

## Por qué tocar el código del núcleo convierte cada actualización en un proyecto

*Esta sección tiene código; si no programas, lee el primer párrafo y salta a la siguiente.* Modificar el núcleo es tentador porque es el camino más corto: el método que valida un traslado está ahí, y basta agregar tres líneas. El problema llega después. Tu copia ya no es la del proveedor; cuando sale la versión 2, el proveedor reescribe ese método, y ahora hay que **mezclar** (*merge*) a mano su cambio con el tuyo, probar todo el flujo de nuevo y rezar. Cada versión se vuelve un proyecto. Y como el cambio no está separado, nadie sabe ya cuáles son «los cambios de la empresa»: están desparramados por el código.

*Diagrama: **El mismo cambio, en el núcleo y en un módulo, el día que llega la versión 2.** Tres columnas: versión 1, versión 2 y lo que tienes que hacer. Arriba, «modificar el núcleo»: el archivo del pedido ya trae tu cambio escrito dentro; la versión 2 lo reescribe y aparece un conflicto de dos cambios en las mismas líneas (fusionar a mano, volver a probar el proceso entero, repetirlo en cada versión). Abajo, «extender con un módulo»: el núcleo no se toca y cambia, el módulo sigue igual en su carpeta; solo hay que revisar los puntos de contacto (un gancho, un campo, una vista), correr las pruebas y corregir lo que falle.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-diagrama-3))

Con las proporciones del juguete, esto es lo que el simulador te mostró. Las cifras reales dependen del equipo, pero la forma es la de la regla que cierra el capítulo: lo que está cerca del núcleo se paga en cada versión.

## Puntos de extensión: herencia, ganchos, eventos y scripts del servidor

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.* Los buenos sistemas dejan **puntos de extensión** (*extension points*): lugares previstos para enchufarse sin tocar lo de dentro. Hay cuatro tipos y ya viste tres en el capítulo 12:

- **Herencia de modelos** (*model inheritance*): `_hereda` en `erp-ejemplo`, `_inherit` en Odoo. Agrega campos y métodos a un modelo ajeno.
- **Herencia de vistas** (*view inheritance*): una vista que apunta con `xpath` (**XPath**, el lenguaje que señala un lugar dentro de un documento **XML**, *extensible markup language*) al lugar de otra donde insertar.
- **Ganchos** (*hooks*): un método que el núcleo llama en un momento fijo y que está hecho para sobrescribirse, como `_despues_de_validar`.
- **Eventos y scripts del servidor** (*events*, *server scripts*): código que el sistema ejecuta cuando ocurre algo. En Frappe son los `doc_events` de `hooks.py` ([hooks](https://docs.frappe.io/framework/user/en/python-api/hooks)) y los scripts del servidor.

El caso de Almacenes Centro, resuelto por el peldaño 4, es un módulo mínimo: `cliente_cadena`. Su código real (`cliente_cadena/modelos.py`) cabe aquí:

```
import re

from nucleo.orm import Caracter, ErrorValidacion, Modelo

FORMATO = re.compile(r"PRV-\d{5}")      # la cadena asigna códigos como PRV-00123

class TerceroCadena(Modelo):
    _hereda = "base.tercero"
    codigo_cadena = Caracter(etiqueta="Código de proveedor en la cadena")

    @staticmethod
    def _validar_codigo(vals):
        codigo = (vals.get("codigo_cadena") or "").strip()
        if codigo and not FORMATO.fullmatch(codigo):
            raise ErrorValidacion(f"'{codigo}' no cumple el formato PRV- y cinco dígitos del código de la cadena")

    def crear(self, vals):
        if isinstance(vals, dict):
            self._validar_codigo(vals)
        return super().crear(vals)

    def escribir(self, vals):
        self._validar_codigo(vals)
        return super().escribir(vals)
```

`_validar_codigo` comprueba con una **expresión regular** (*regular expression*) que el valor cumpla `PRV-\d{5}`: la letra `\d` es un dígito y `{5}` pide cinco. Una vista heredada agrega el campo al formulario del tercero, después del teléfono. Son 30 líneas de Python en `modelos.py`, 6 de XML y 10 pruebas, y el módulo no modifica ni una línea de `base_roble`. Qué pasa con los datos al retirarlo depende del sistema (en Odoo, desinstalar un módulo elimina sus campos con lo que guardaban), y por eso se ensaya antes en una copia.

La misma necesidad por el **peldaño 2** es otra cosa: el módulo `campos_usuario` guarda cada campo como una **fila de datos** (nombre, etiqueta, tipo y una expresión regular de validación) y los valores en otra tabla. Se crea sin programar, pero el valor no es una columna del tercero: no se ordena ni se busca como un campo normal, y no pasa por la API igual. Es el equilibrio de siempre: más fácil de hacer, algo menos potente.

### Práctica (en la terminal): Resuelve el mismo pedido dos veces: campo de usuario y módulo

El pedido: un campo «código en la cadena» en el cliente, con el formato `PRV-` y cinco dígitos. Vas a resolverlo por el peldaño 2 y por el peldaño 4 en una base aparte y comparar dónde vive cada solución. Con el entorno virtual activado, apunta a una base nueva (unos diez segundos):

```
# Windows (PowerShell)
$env:ERP_DB = "personalizar.db"
python -m erp.iniciar

# macOS y Linux
export ERP_DB=personalizar.db
python -m erp.iniciar
```

Primero la solución A, el campo de usuario: instala el mecanismo, crea el campo y prueba un código bueno y uno malo.

```
python -m erp.instalar campos_usuario --ruta cap13
python -m cap13.como_campo_de_usuario
```

Después la solución B, el módulo: instálalo, prueba lo mismo y busca por el campo nuevo.

```
python -m erp.instalar cliente_cadena --ruta cap13
python -m cap13.como_modulo
```

Por último mira dónde vive cada solución, y si quieres, corre las pruebas del módulo con `pytest`, la herramienta que ejecuta pruebas automáticas de Python:

```
python -m cap13.donde_vive
python -m pytest cap13 -q
```

1. En `como_campo_de_usuario`, compara el mensaje de rechazo con el de `como_modulo`: ¿quién lo escribió en cada caso?
2. En `como_modulo`, mira la última línea: se buscó por el campo nuevo.
3. En `donde_vive`, anota para cada solución cuántas filas ocupa en la base y cuántas líneas de código tiene.

**Qué observar:** en la solución A el campo son **filas de datos** (una en `personalizacion_campo` y una por cada valor en `personalizacion_valor`) y la tabla del tercero **no** tiene columna nueva; no hay código propio, porque el mecanismo ya existía. En la solución B hay una columna real, `codigo_cadena`, en la tabla de terceros y archivos versionados: 30 líneas de Python, 6 de XML y 10 pruebas, que se pueden revisar, probar y volver a instalar en otra base. Lo que está en la base viaja con un respaldo; lo que está en código viaja con el repositorio de git. Los dos sobreviven a una actualización del núcleo, pero solo el segundo se puede buscar y probar como un campo propio. Cuando termines, libera la terminal con `Remove-Item Env:ERP_DB` o `unset ERP_DB`.

## Migrar módulos propios entre versiones y probar antes de actualizar

Cuando sale la versión siguiente, un módulo propio hay que **migrarlo** (*migrate*): ajustarlo a lo que cambió (un campo renombrado, un método con otra firma) y a veces mover datos. Odoo documenta cómo [actualizar una base con módulos propios](https://www.odoo.com/documentation/19.0/developer/howtos/upgrade_custom_db.html) y su [guía de actualización](https://www.odoo.com/documentation/19.0/administration/upgrade.html); Frappe tiene su [comando `migrate`](https://docs.frappe.io/framework/user/en/bench/reference/migrate). Lo común a todos es un orden de trabajo, y **nunca** se hace sobre la base de verdad:

1. Sacar una **copia** de la base de producción.
2. Actualizar **la copia**, con los módulos propios instalados.
3. Correr las pruebas automáticas y repasar las pantallas clave con el equipo.
4. Arreglar lo que se rompió y repetir hasta que quede limpio.
5. Elegir una ventana de bajo movimiento y actualizar la base de verdad, con la copia como plan B.

*Diagrama: **Actualizar primero en una copia.** Una cadena de siete pasos: 1) copiar producción a un entorno de ensayo; 2) instalar la versión nueva y actualizar tus módulos; 3) correr las pruebas de tus módulos, con una flecha de regreso («no: se corrige el módulo y se repite») si no pasan todas; 4) aceptación por usuarios clave, sobre la copia; 5) ensayo de migración (cuánto tarda, si cuadran los saldos); 6) ventana y vuelta atrás, con la copia guardada y un plan escrito; 7) producción y vigilar los primeros días. Debajo, qué mirar en los pasos 2, 3, 5 y 6.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-diagrama-4))

La razón de las pruebas del capítulo 12 es esta. Un módulo con 20 pruebas le dice a Hernán **en minutos** que `reclamar` dejó de funcionar con la versión nueva; un módulo sin pruebas se descubre roto cuando un vendedor llama quejándose. Si el módulo es de un proveedor y no de la empresa, la pregunta se traslada: ¿mantiene el proveedor la compatibilidad y cada cuánto?

## La deuda de personalización: inventariar, medir y retirar lo que ya nadie usa

Cada personalización es como un préstamo: da algo hoy y cobra **intereses** en cada actualización. Una empresa con cuarenta personalizaciones que nadie recuerda ha acumulado una **deuda de personalización** (*customization debt*): paga el interés sin saberlo. El remedio es administrativo antes que técnico: un **inventario** donde cada personalización tiene un dueño, un motivo, un peldaño y la fecha de la última vez que se usó.

*Diagrama: **El tablero de la deuda de personalización.** Una tabla de ejemplo (datos inventados) con siete personalizaciones, cada una con su peldaño, su dueño, cuánto se usó en los últimos doce meses, si tiene pruebas y una decisión: mantener, mantener y probar, reemplazar por configuración (el redondeo del impuesto al valor agregado, **IVA**, que está en el núcleo) o retirar (el informe de comisiones del año pasado y un campo que nadie usa, ambos sin dueño). Debajo, la regla: un cambio sin dueño, sin uso y sin pruebas es deuda, y la decisión sale de dos preguntas: ¿alguien lo usa? y ¿puede hacerse en un peldaño más bajo?* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html#13-diagrama-5))

Tres preguntas ordenan la limpieza. ¿Alguien la usó en el último año? Si no, se retira. ¿Se puede **bajar** un peldaño (un script que ya es una configuración, un módulo que ahora el sistema trae de serie)? Si sí, se baja. ¿Es del núcleo? Entonces es la primera candidata a convertirse en un módulo. Medir sirve para decidir: cuántas veces al mes se usa, cuántas horas costó la última actualización y quién la pide.

> **Un caso real.** Un operador de internet por fibra hasta el hogar (**FTTH**, *fiber to the home*) de la región heredó un sistema con decenas de personalizaciones hechas durante años, algunas directamente en el código del producto. Al llegar una versión mayor, el equipo no pudo actualizar durante meses: nadie sabía qué parte del código era del proveedor y cuál había sido modificada. Resolvieron en tres pasos: inventariar cada cambio con su dueño, retirar los que ya nadie usaba y convertir los que importaban en módulos separados. La siguiente actualización fue un proyecto de días y no de meses.

> **En la práctica.** Los tres sistemas del curso ofrecen la misma escalera con otros nombres: configuración, campos de usuario (Studio en Odoo, Custom Field en ERPNext), automatizaciones y scripts del servidor, módulos o apps propios y, por último, modificar el núcleo, que se desaconseja en los tres. ERPNext documenta [cómo personalizar](https://docs.frappe.io/erpnext/user/manual/en/customize-erpnext) con esa misma preferencia por lo configurable. **En otra empresa:** una clínica empieza por configurar su ficha de paciente y agrega campos de usuario; un operador de internet, por reglas de automatización sobre sus órdenes. Quien pasa de «tengo que programarlo» a «¿ya existe?» ahorra gran parte del trabajo.

Lo que te llevas: **cada personalización se paga dos veces: al hacerla y en cada actualización; cuanto más cerca del núcleo, más cara.**

### Pruébate

- **¿Por qué se recomienda empezar por el peldaño más bajo que alcance?**
  Respuesta: Porque cuesta menos construirlo y casi nada mantenerlo: las configuraciones y los campos de usuario viven en la base y sobreviven a las versiones, mientras que cada peldaño más alto suma código que hay que revisar en cada actualización.
- **Un amigo dice «modificar el núcleo es más rápido». ¿Qué le respondes?**
  Respuesta: Que es más rápido hoy y más lento en cada versión posterior: el cambio queda mezclado con el código del proveedor, cada actualización exige mezclarlo a mano y volver a probar todo, y nadie sabe qué es de la empresa.
- **¿En qué se parecen y en qué se diferencian el campo de usuario y el módulo del caso del código PRV?**
  Respuesta: Los dos validan el formato y sobreviven a la actualización. El campo vive como filas de datos, se hace sin programar y no es una columna buscable como un campo propio; el módulo es código versionado, con prueba, y su campo es una columna real.
- **¿Por qué se actualiza primero una copia de la base?**
  Respuesta: Para descubrir qué se rompe sin afectar la operación y con un plan B: si algo falla en la copia, se arregla; si falla en producción, se detiene la empresa.
- **¿Qué es la deuda de personalización y cómo se mide?**
  Respuesta: El costo acumulado de mantener personalizaciones que se pagan en cada actualización. Se mide inventariando cada una con su dueño, su peldaño, su última fecha de uso y las horas que costó la última versión.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa que un software sea «de soporte extendido» (*long-term support*, LTS) y cómo afecta cada cuánto se actualiza?
   Pista: busca «LTS versus rolling release».
2. ¿Qué es una **expresión regular** (*regular expression*) y cómo se lee `PRV-\d{5}`?
   Pista: busca «regex tutorial» y prueba tu patrón en una página de práctica, sin datos reales.
3. ¿Qué es el **versionado semántico** (*semantic versioning*) y qué te dice un cambio del primer número de una versión?
   Pista: busca «semantic versioning 2.0.0».
4. ¿Qué es una **prueba de regresión** (*regression test*) y por qué protege una personalización cuando sale una versión nueva?
   Pista: busca «regression testing explained».

### Para saber más

- [Actualizar una base con módulos propios (Odoo 19, inglés)](https://www.odoo.com/documentation/19.0/developer/howtos/upgrade_custom_db.html) · lectura
- [Guía de actualización (Odoo 19, inglés)](https://www.odoo.com/documentation/19.0/administration/upgrade.html) · referencia
- [Odoo Studio: personalizar sin programar (inglés)](https://www.odoo.com/documentation/19.0/applications/studio.html) · referencia
- [Personalizar ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/customize-erpnext) · lectura
- [Campos personalizados en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/custom-field) · referencia
- [Scripts del servidor en Frappe (inglés)](https://docs.frappe.io/framework/user/en/desk/scripting/server-script) · referencia
- [Comando bench migrate (Frappe, inglés)](https://docs.frappe.io/framework/user/en/bench/reference/migrate) · referencia
