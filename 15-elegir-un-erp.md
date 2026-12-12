---
titulo: "Cómo se elige un ERP"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cómo se elige un ERP

*Teodoro Arce decidió a fines de 2025 que Muebles del Roble dejaría sus hojas de cálculo, pero decidir comprar un ERP no dice cuál. Este capítulo recorre cómo se pasa de una lista de requisitos a una decisión: se parte de los procesos, se mide cada brecha, se compara el costo de cinco años y no el precio de la licencia, y se prueba con casos de la empresa antes de firmar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html.

A fines de 2025, Teodoro Arce ya no tenía dudas de que Muebles del Roble necesitaba un sistema único: ventas, almacén y contabilidad le daban tres números distintos para las mismas sillas. Lo que no sabía era **cuál** comprar: un **ERP** (*enterprise resource planning*, planificación de los recursos de la empresa) es el sistema que lleva en un solo lugar las ventas, las compras, el almacén, la producción y la contabilidad. Tres proveedores le habían hecho tres demostraciones espléndidas, cada una con sus propios datos y sus propias pantallas bonitas, y los tres le decían que su sistema «hace todo». Este capítulo trata de cómo se sale de esa situación sin elegir por la presentación más vistosa: es la decisión más cara y más difícil de deshacer que toma una empresa de este tamaño en sistemas.

> **Imagínalo así.** Elegir un ERP por sus pantallas es como comprar un camión por el color de la cabina. Lo que importa es qué carga lleva, cuánto cuesta moverlo cada kilómetro durante diez años, quién lo arregla cuando se descompone en un camino de montaña y si cabe por el portón de tu bodega. Las pantallas se parecen todas; la carga, no. Por eso se parte de la carga, que son los procesos de la empresa.

*En otra empresa pasa lo mismo:* una distribuidora elige pensando en miles de pedidos al día y en sus rutas de reparto; un operador de internet, en cómo se factura un servicio recurrente; una clínica, en la historia clínica y en las aseguradoras; una constructora, en presupuestos por obra. El proceso que más duele es el que decide.

## Empezar por los procesos, no por las pantallas

La primera semana no se llama a ningún proveedor. Se dibujan los procesos de la empresa como en los capítulos anteriores: [de la venta al cobro](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html), [de la compra al pago](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html), [la fabricación con su lista de materiales](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html), los proyectos de instalación y la nómina. Para cada uno se anota quién participa, qué documentos nacen y dónde hoy se pierde tiempo o se pierde el dato.

En Muebles del Roble esa hoja de procesos dijo cosas que ninguna demostración habría descubierto. Que las ventas por la tienda en línea y las de mostrador deben descontar el mismo inventario. Que el taller fabrica contra pedido y también para almacén. Que la cuadrilla de Wilmer Bustamante factura por avance y que sus horas se costean por proyecto. Que una cadena de tiendas pide por **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos). Que la empresa piensa abrir una segunda sociedad en otro país, con otra moneda. Cada una de esas cosas es una pregunta que el sistema elegido tiene que poder contestar.

*Diagrama: **Las seis etapas de elegir un ERP.** De izquierda a derecha: los procesos, los requisitos, el análisis de brechas, la demostración con guiones propios, la prueba de concepto con datos reales y la decisión con el contrato del socio. Debajo, un embudo muestra cuántas opciones quedan en cada etapa: de seis a tres, a dos y a una. Lo que cambia entre etapas no es solo el número de opciones, sino lo que se sabe de ellas: primero lo que prometen, al final lo que de verdad hicieron con tus datos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html#15-diagrama-1))

## Requisitos funcionales y no funcionales, y el análisis de brechas

De los procesos salen los **requisitos** (*requirements*): frases cortas que dicen qué tiene que poder hacer el sistema. Hay dos clases. Los **requisitos funcionales** (*functional requirements*) dicen qué hace: «bloquear pedidos de un cliente que supera su límite de crédito». Los **requisitos no funcionales** (*non-functional requirements*) dicen cómo debe comportarse: cuántos usuarios aguanta a la vez, en qué idioma habla, qué pasa con los datos si se cae el servidor, qué tan seguro es, qué tan fácil es sacar los datos, quién lo opera. Se olvidan con facilidad y producen las peores sorpresas.

Cuando los requisitos están escritos, cada uno se compara con cada opción en un **análisis de brechas** (*fit-gap analysis*, «ajuste y brecha»). La pregunta para cada requisito es una sola: **¿cómo lo cubre el sistema?** Hay cuatro respuestas, de la más barata a la más cara:

1. **Configuración** (*configuration*): ya viene hecho; se usa con datos y parámetros.
2. **Módulo o campo propio**: se agrega un campo o un módulo pequeño que extiende el sistema sin tocar su núcleo (lo explican los capítulos [12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html) y [13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html)).
3. **Conector o desarrollo**: no existe como función; se escribe un programa aparte que lo resuelve, como el conector EDI del [capítulo 14](https://aaramirez.github.io/sistemas-erp/14-integraciones.html).
4. **No existe**: ni función ni forma razonable de construirla; habría que cambiar de herramienta o vivir sin ella.

*Diagrama: **La escalera del fit-gap con el resultado de `erp-ejemplo`.** Cuatro peldaños de izquierda a derecha, de lo más barato a lo más caro. De los diez requisitos de Muebles del Roble, ocho se cubren con configuración, uno pide desarrollo (recibir órdenes de compra por EDI) y uno no existe (vender en mostrador con lector de códigos de barras, que es el tema del curso «Puntos de venta»). Una flecha inferior recuerda que el costo y el riesgo al actualizar crecen hacia la derecha.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html#15-diagrama-2))

*Esta sección tiene código; si no programas, lee la tabla de abajo y salta a la práctica.* Estos son los diez requisitos de Muebles del Roble, cada uno con quien lo pide. El programa de la práctica **mira** modelos y archivos del proyecto (qué modelos y campos tiene, qué archivos de código existen); las respuestas posibles de cada uno de los diez requisitos están fijas en el programa, escritas de antemano, así que no es un detector general de brechas:

| N.º | Requisito | Lo pide | En `erp-ejemplo` |
|---|---|---|---|
| 1 | Bloquear pedidos de un cliente que supera su límite de crédito | Abigail, ventas | configuración |
| 2 | Vender en dólares y en pesos, con tasas de cambio y dos empresas | Amalia, finanzas | configuración |
| 3 | Lista de materiales de varios niveles y plan de materiales (**MRP**, *material requirements planning*, planificación de necesidades de materiales) | Fermín, taller | configuración |
| 4 | Saber a qué clientes llegó un lote defectuoso de herrajes | Casimiro, almacén | configuración |
| 5 | Costear la madera por promedio, los herrajes por **PEPS** (primero en entrar, primero en salir; *FIFO*, *first in, first out*) y lo fabricado a costo estándar | Amalia, finanzas | configuración |
| 6 | Aprobar compras por monto y por categoría | Yolanda, compras | configuración |
| 7 | Facturar la instalación de una cocina por avance, por hitos o por horas | Wilmer, cuadrilla | configuración |
| 8 | Calcular la nómina con reglas ordenadas que dependen unas de otras | Fabiola, nómina | configuración |
| 9 | Recibir las órdenes de compra de una cadena de tiendas por EDI | Abigail, ventas | desarrollo |
| 10 | Vender en mostrador con pantalla táctil y lector de códigos de barras | Abigail, ventas | no existe |

Lo que mira es sencillo: si el modelo existe en el registro del ERP.

```
def tiene_modelo(base, nombre, *campos):
    clase = base.registro.modelos.get(nombre)
    return clase is not None and all(c in clase._campos for c in campos)
```

Lo que el programa no puede hacer es llenar las columnas de Odoo y de ERPNext, y eso es a propósito: **esa es la parte del análisis que sí hay que hacer a mano**, leyendo la documentación de cada producto y, mejor aún, probándolo.

### Práctica (en la terminal): El análisis de brechas de diez requisitos

Vas a correr el análisis contra `erp-ejemplo` y después a llenar a mano las columnas de Odoo y de ERPNext con su documentación pública. Necesitas el proyecto con su entorno virtual y la base creada (`python -m erp.iniciar`). Desde la raíz del proyecto, imprime la tabla y guárdala en un archivo que puedas abrir en una hoja de cálculo (`brecha.csv` queda en la carpeta del proyecto y se puede borrar al terminar):

```
python -m cap15.brecha
python -m cap15.brecha --csv brecha.csv
```

Abre `brecha.csv` en tu hoja de cálculo. Para cada uno de los diez requisitos, busca en la documentación pública de [Odoo](https://www.odoo.com/documentation/19.0/applications.html) y de [ERPNext](https://docs.frappe.io/erpnext) la función que lo cubre (por ejemplo, para el requisito 3, la sección de manufactura de [Odoo](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing.html) y la de [ERPNext](https://docs.frappe.io/erpnext/user/manual/en/manufacturing)) y escribe una de las cuatro respuestas: «configuración», «módulo o campo», «desarrollo» o «no existe». Si la documentación no lo dice con claridad, escribe «no se pudo comprobar»: eso también es un resultado y es el que se lleva a la prueba de concepto. Esto es solo lectura de documentación pública: no crees cuentas ni instales nada.

**Qué observar:** en `erp-ejemplo` salen ocho requisitos por configuración, uno por desarrollo (el 9, EDI) y uno inexistente (el 10, mostrador), y la última línea del programa lo resume. Al llenar tus dos columnas, cuenta cuántos cubre cada producto con configuración y cuántos piden desarrollo: la diferencia entre esos dos números es el costo futuro de cada opción. Fíjate también cuántos requisitos no pudiste comprobar con la documentación y por qué.

## Nube, local o híbrido; código abierto o propietario; un sistema o el mejor de cada área

Tres decisiones de arquitectura se cruzan y a veces se confunden, así que conviene separarlas.

**¿Dónde corre?** En la **nube** (*cloud*), el proveedor opera el sistema y la empresa paga una suscripción: hay menos trabajo propio y menos control. **Local** (*on-premises*) significa en servidores de la empresa: más control y más trabajo (copias de seguridad, actualizaciones, seguridad). **Híbrido** significa una parte en cada lado, y duplica los problemas de ambos si no se diseña bien. S/4HANA (2015), de **SAP** (la empresa alemana de software), NetSuite (nacido en la nube en 1998 y comprado por Oracle en 2016), Microsoft Dynamics 365 (2016), Odoo y ERPNext se ofrecen hoy en más de una modalidad; cuáles, y a qué precio, es información que cambia y se verifica en la página del proveedor el mismo día de la decisión.

**¿Código abierto o propietario?** En un ERP de **código abierto** (*open source*) el código se puede leer, cambiar y ejecutar con licencia libre. La edición Community de Odoo se publica con la licencia [LGPLv3](https://github.com/odoo/odoo/blob/master/LICENSE) (*GNU Lesser General Public License*, versión 3), y ERPNext, con la [GPLv3](https://github.com/frappe/erpnext/blob/develop/license.txt) (*GNU General Public License*, versión 3). **Abierto no es gratis**: la licencia no cuesta, pero la implantación, el soporte, el servidor y las actualizaciones se pagan igual, y a veces más. En uno **propietario** (*proprietary*), el código es del proveedor y no se puede tocar: la empresa compra el derecho de usarlo.

**¿Un sistema o el mejor de cada área?** Un ERP único tiene un dato con un dueño y un solo mapa de permisos, pero algún módulo puede ser más flojo que el de un especialista. La alternativa es el **mejor de cada área** (*best of breed*): un sistema para el almacén, otro para la nómina, otro para el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), unidos por integraciones. Cada área queda bien servida; a cambio hay un mapa de conectores que mantener y, cada vez que alguno se actualiza, el riesgo de que otro se rompa ([capítulo 14](https://aaramirez.github.io/sistemas-erp/14-integraciones.html)). En su historia, Muebles del Roble elige un ERP único y deja el CRM como vecino conectado.

*Diagrama: **Tres preguntas que no son la misma.** A la izquierda, dónde corre el sistema: nube, local o híbrido. A la derecha, cuántos sistemas: un ERP único o el mejor de cada área con integraciones. Debajo, una tercera pregunta que cruza las dos: código abierto o propietario. Ninguna combinación es la correcta en abstracto: depende de cuántos usuarios, cuánta personalización y quién sostiene el sistema.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html#15-diagrama-3))

> **Laboratorio interactivo: Matriz de decisión**
>
> Pondera seis criterios y mira cómo tres ERP ficticios se ordenan. Cambia los pesos o usa los repartos de ejemplo («manda el costo», «manda el ajuste», «manda no quedar atado») y mira cómo el mismo cuadro de puntajes da un ganador distinto.
>
> Las tres opciones son **ficticias** (no son productos reales) y los puntajes del 1 al 5 están **inventados para el laboratorio**: sirven para ver cómo se comporta una matriz, no para elegir un ERP. En una elección de verdad, los puntajes salen del análisis de brechas, de las demostraciones y de la prueba de concepto, y los pesos los fija quien paga y quien usa el sistema antes de ver los puntajes. Puntaje total = suma de peso × puntaje; se muestra sobre 100.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html#15-lab-1

## El costo total de propiedad

El precio de la licencia es la parte visible del costo. El **costo total de propiedad** (*total cost of ownership*, TCO) suma todo lo que se paga durante la vida del sistema, normalmente cinco años:

- **Licencias o suscripción**: lo que se paga por usar el software.
- **Implantación** (*implementation*): configurar, migrar los datos, capacitar. Casi siempre cuesta tanto o más que la licencia del primer año.
- **Personalización** (*customization*): lo que se programa a la medida, y **mantenerlo** cuando llega una versión nueva ([capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html)).
- **Soporte e infraestructura**: quién atiende cuando algo falla, y los servidores en que corre.
- **Actualizaciones**: pasar a la versión siguiente es un proyecto, no un clic.

*Diagrama: **Costo a cinco años de tres opciones ficticias.** Para 30 usuarios y 300 horas de personalización, la nube por suscripción suma US$261.000; el código abierto con un socio, US$161.000; la licencia local, US$277.300. Cada barra apila cinco costos. Las cifras son inventadas para el laboratorio. Lo que sí es real es la forma: la suscripción domina en la primera barra, el soporte y el servidor en la segunda, y las licencias con su mantenimiento en la tercera; y en todas la personalización pesa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html#15-diagrama-4))

> **Laboratorio interactivo: Costo total a cinco años**
>
> Mueve los usuarios, las horas de personalización y el precio de la suscripción y compara las curvas acumuladas de las tres opciones. Mira en qué año se cruzan y qué parte del costo crece más rápido con cada decisión.
>
> Todas las cifras de este laboratorio son **inventadas para el curso**; no son precios de ningún producto. Las tres opciones son ficticias. Suposiciones: implantación = base + costo por usuario (nube 18.000 + 300 por usuario; abierto 14.000 + 400; local 30.000 + 450); personalización a US$150, US$90 y US$130 la hora, y mantener lo personalizado cuesta cada año, desde el segundo, el 15 %, el 25 % y el 30 % de lo que costó hacerlo; abierto paga soporte (9.000 al año), servidor (4.800) y 6.000 por una actualización en los años 2 y 4; local paga licencia de 1.200 por usuario, mantenimiento del 20 % anual de esa licencia, soporte (4.000), servidores (7.200) y 20.000 por una actualización mayor en el año 3; la nube incluye soporte y actualizaciones.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html#15-lab-2

Hay una trampa clásica en el TCO: **la opción más barata el primer año rara vez es la más barata al quinto.** Una suscripción baja por usuario puede dar la curva más suave al comienzo y la más empinada al final si la empresa crece. Una licencia cara pesa al principio y se amortiza. Y la personalización es el costo que más se subestima: una hora de programación hoy son varias horas de mantenimiento en las próximas versiones.

## La demostración guiada por guiones y la prueba de concepto

Una demostración normal sigue el guion del proveedor y muestra lo que el sistema hace mejor. La **demostración guiada por guiones** (*scripted demo*) la invierte: **la empresa escribe el guion** y el proveedor tiene que recorrerlo con los datos de la empresa, incluidas las partes difíciles. Un buen guion lleva casos reales, con sus excepciones. Los de Muebles del Roble fueron cuatro:

| Guion | El caso | Qué se debe ver |
|---|---|---|
| 1 | Las diez sillas de un cliente particular, con solo siete en el almacén | entrega parcial y factura por lo entregado |
| 2 | Un revendedor que supera su límite de crédito | el pedido queda bloqueado y lo libera la jefa de ventas |
| 3 | Un pedido de 20 mesas con lista de materiales de tres niveles | las órdenes de producción y de compra que propone el plan de materiales |
| 4 | Un lote de bisagras que se oxida | los clientes a los que llegó, hacia adelante |

Cada guion se puntúa con un criterio claro («lo hizo sin salirse del sistema», «necesitó un programa a la medida», «no pudo»). Las puntuaciones alimentan la matriz del laboratorio anterior.

Cuando quedan una o dos opciones, viene la **prueba de concepto** (*proof of concept*, POC): se monta el sistema con **datos reales de la empresa**, una parte pequeña pero suficiente, y se hace funcionar un ciclo completo. No es una demostración: la hace el equipo de la empresa, con apoyo del proveedor. Lo que más enseña es el ensayo de cargar los datos: cuántas filas rechaza el importador, qué maestros estaban sucios, cuánto tiempo toma. El [capítulo 16](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html) muestra ese ensayo con las hojas de Muebles del Roble.

## El socio implantador y el ecosistema

Un ERP casi nunca lo implanta quien lo fabrica. Lo implanta un **socio implantador** (*implementation partner*), una empresa de consultoría que configura, migra y capacita. En la historia de Muebles del Roble es **Implanta Consultores**, y su consultora funcional, **Trinidad Ugalde**, es la persona que traduce entre lo que Teodoro y sus jefes de área dicen y lo que el sistema puede hacer. Elegir el socio pesa tanto como elegir el producto, porque de él depende cómo sale el proyecto y quién responde después.

Se le pide al socio lo mismo que se le pidió al producto, con más énfasis en tres cosas. **Casos parecidos**: proyectos en empresas del mismo tamaño y rubro, con referencias que se pueden llamar. **Equipo estable**: quién va a trabajar de verdad en el proyecto, no solo quién vino a la venta. **Cómo sostiene el sistema después**: soporte, actualizaciones, qué pasa si el consultor clave se va.

Y se mira el **ecosistema** (*ecosystem*): cuántos socios hay en la región, cuántos desarrolladores conocen el sistema, qué módulos de terceros existen, cuánto tiempo lleva viva la comunidad. Un ERP excelente con tres consultores en todo el país es un riesgo. La pregunta de fondo es **quién sostiene este sistema dentro de diez años**, y tiene dos mitades: el proveedor del software y el socio que lo conoce. Esa dependencia se llama **atadura a un proveedor** (*vendor lock-in*): cuanto más personalizado el sistema y más cerrado su formato de datos, más caro es irse. Se reduce de tres maneras: datos que se pueden exportar en formatos abiertos, personalización que sigue las reglas del núcleo y un contrato que dice qué pasa al terminar.

> **Un caso real.** Un operador de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región eligió su sistema de gestión después de una demostración con los datos del proveedor, y firmó. Al ensayar la carga de sus propios datos descubrió que su manera de facturar planes con descuentos por permanencia no cabía en el producto sin programar, y que el socio que le habían recomendado tenía a una sola persona con experiencia en esa parte. El proyecto se retrasó varios meses y costó más que lo presupuestado. La siguiente vez que eligió, escribió sus casos más difíciles como guiones, exigió la prueba de concepto con una muestra de sus datos y pidió las referencias del equipo concreto que iba a trabajar.

> **En la práctica.** El mercado ofrece desde sistemas pensados para grandes corporaciones, como [Oracle](https://www.oracle.com/erp/) o SAP S/4HANA, hasta sistemas de código abierto como Odoo y ERPNext, pasando por Dynamics 365 y NetSuite. Ninguno es mejor en abstracto: se compara con los requisitos propios. **En otra empresa:** una distribuidora pesará más la logística y el volumen; un operador de internet, la facturación recurrente y la integración con su plataforma; una clínica, el registro de pacientes y las aseguradoras; una constructora, los presupuestos por obra. Todos los proveedores publican su documentación y casi todos permiten una prueba gratuita o una demostración: son la mejor fuente para el análisis de brechas.

Lo que te llevas: **se elige el ERP que mejor cubre los procesos con configuración, no el que tiene más funciones: cada brecha es un costo futuro.**

### Pruébate

- **¿Por qué se parte de los procesos y no de las pantallas?**
  Respuesta: Porque las pantallas de los ERP se parecen entre sí y lo que decide si sirve es si cubre los procesos propios: qué documentos nacen, quién participa, dónde hoy se pierde el dato.
- **¿Qué diferencia hay entre un requisito funcional y uno no funcional? Da un ejemplo de cada uno.**
  Respuesta: El funcional dice qué hace el sistema («bloquear pedidos por límite de crédito»); el no funcional dice cómo se comporta («aguantar 40 usuarios a la vez», «poder exportar los datos»).
- **En el análisis de brechas, ¿por qué «configuración» es mejor respuesta que «desarrollo»?**
  Respuesta: Porque lo que se configura viene con el sistema y sobrevive a las actualizaciones; lo que se programa se paga al hacerlo y otra vez en cada versión nueva.
- **¿Por qué «código abierto» no significa «gratis»?**
  Respuesta: Porque la licencia no cuesta, pero la implantación, el soporte, el servidor y las actualizaciones se pagan igual.
- **¿Por qué la opción más barata el primer año puede no ser la más barata a cinco?**
  Respuesta: Porque algunos costos crecen con el tiempo o con el tamaño de la empresa (la suscripción por usuario, el mantenimiento de lo personalizado) y otros pesan al inicio (la licencia): la curva acumulada decide, no el primer año.
- **¿Qué diferencia hay entre una demostración y una prueba de concepto?**
  Respuesta: La demostración la hace el proveedor con sus datos o con un guion; la prueba de concepto la hace el equipo de la empresa con datos reales y un ciclo completo, y revela problemas de datos y de ajuste que la demostración esconde.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor presente neto y por qué los costos de años futuros se «descuentan» al comparar opciones?
   Pista: busca «net present value explained».
2. ¿Qué diferencia hay entre las licencias GPL, LGPL y AGPL y por qué importa a quien programa sobre un ERP de código abierto?
   Pista: busca «GPL vs LGPL vs AGPL».
3. ¿Qué es la residencia de datos y por qué una empresa regulada puede no poder usar un ERP en la nube de otro país?
   Pista: busca «data residency cloud».
4. ¿Qué es la norma ISO/IEC 27001 y qué pide un comprador cuando exige que el proveedor la tenga?
   Pista: busca «ISO 27001 certification what it means».

### Para saber más

- [Documentación de aplicaciones de Odoo (inglés)](https://www.odoo.com/documentation/19.0/applications.html) · referencia
- [Documentación de ERPNext (inglés)](https://docs.frappe.io/erpnext) · referencia
- [Licencia de Odoo (LGPLv3)](https://github.com/odoo/odoo/blob/master/LICENSE) · referencia
- [Licencia de ERPNext (GPLv3)](https://github.com/frappe/erpnext/blob/develop/license.txt) · referencia
- [«Implantar y migrar», capítulo 16 de este curso](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html) · lectura
