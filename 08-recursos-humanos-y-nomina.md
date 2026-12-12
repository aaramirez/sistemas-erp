---
titulo: "Recursos humanos y nómina como módulo"
curso: "ERP: el sistema que lleva la empresa"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Recursos humanos y nómina como módulo

*A fin de mes, Fabiola Escobar tiene que pagar a 32 personas con salarios, horas extra, aportes y una retención que cambia según lo que gana cada una. Este capítulo muestra cómo el ERP lo hace con un motor de reglas ordenadas: del empleado como dato maestro al recibo, al asiento contable y al archivo que se sube al banco.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html.

El último día de cada mes, en Muebles del Roble, Fabiola Escobar tiene que hacer, en el **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa), una cuenta que no admite errores: pagar a 32 personas el salario del mes, más las horas extra de quienes las trabajaron, menos lo que se les descuenta, y además calcular lo que la empresa debe aportar por ellas. Antes del ERP era una hoja de cálculo con una fórmula distinta por fila. Con el ERP es un módulo: un **empleado** (*employee*) como dato maestro, una **asistencia** (*attendance*) mensual y un conjunto de reglas que se aplican igual a todos y producen un **recibo** (*payslip*) por persona. Este capítulo recorre ese módulo con la nómina de noviembre de 2026.

Una advertencia que vale para todo el capítulo: **todas las reglas y tasas de nómina de `erp-ejemplo` son inventadas para el curso** (4 % de salud, 4 % de pensión, 12 % de aporte patronal, una tabla simple de **retención**, *withholding*: el impuesto que se descuenta del pago). La ley de cada país dice otra cosa. Lo que el curso enseña es cómo un ERP organiza el cálculo, no cuánto se descuenta.

## El empleado: contrato, cargo, departamento y lo que es dato personal

En el [capítulo 2](https://aaramirez.github.io/sistemas-erp/02-datos-maestros.html) vimos que un cliente o un proveedor es un **dato maestro** (*master data*): un registro que casi no cambia y que usan muchos procesos. El empleado es otro. Su ficha, el modelo `nomina.empleado`, guarda el nombre, la identificación, el cargo, el departamento, el tipo de contrato (indefinido o a término fijo), la fecha de ingreso, el salario mensual, una cuenta bancaria y, si la persona usa el ERP, su usuario. Esa ficha la usan al menos tres módulos: la nómina para pagarle, los proyectos para saber cuánto cuesta cada hora ([capítulo 7](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html)) y los permisos para saber quién es quién.

*Diagrama: **La ficha del empleado y quién la lee.** A la izquierda, el modelo `nomina.empleado` con sus campos, marcados por sensibilidad: nombre, cargo, departamento, contrato y fecha de ingreso son datos de trabajo; la identificación es un dato personal; el salario y la cuenta bancaria son datos sensibles. A la derecha, quién la lee en `erp-ejemplo`: el grupo `nomina` lee y escribe todo y ve los recibos; `proyectos` y `taller` leen los empleados para registrar horas pero no ven los recibos; contabilidad lee sin escribir; el jefe de ventas no tiene acceso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-diagrama-1))

Lo que hace especial a esta ficha es que casi todo en ella es un **dato personal** (*personal data*): permite identificar a una persona, y el salario y la cuenta bancaria son de los más delicados. Las leyes de protección de datos (el curso de [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) las explica) piden que solo vea esos datos quien los necesita para su trabajo, y que se pueda saber quién los vio.

*Esta sección tiene código; si no programas, lee este párrafo y salta a la siguiente.* El módulo declara sus derechos por grupo en `modulos/nomina/seguridad/acceso.csv`: `nomina` lee, crea, escribe y borra todo; `contabilidad` lee todo; `proyectos` y `taller` leen solo `nomina.empleado`, para poder registrar horas. Es un buen ejemplo de una limitación que conviene conocer: los derechos de `erp-ejemplo` son **por modelo, no por campo**. Quien puede leer los empleados ve también el salario. Un ERP grande suele resolverlo exponiendo a los demás módulos una vista reducida del empleado (nombre, cargo, departamento) sin los datos sensibles; en el [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) se ve cómo funcionan los permisos y qué se puede hacer cuando el ERP no los separa por campo. Lo que sí hace `erp-ejemplo` es separar por empresa: los recibos, la asistencia y las ausencias siguen la empresa del empleado mediante reglas por registro, de modo que quien lleva la nómina de una empresa no ve la de la otra.

## Asistencia, turnos, vacaciones y ausencias

La nómina necesita saber **cuánto trabajó** cada persona en el período. En `erp-ejemplo` eso se resume en una ficha mensual, `nomina.asistencia`, con tres datos: el empleado, el período (por ejemplo `2026-11`), los **días trabajados** (30 por omisión) y las **horas extra** (*overtime*). Con esos dos números el motor de reglas calcula el salario del período y las horas extra, que se pagan con un **recargo del 50 %** (1,5 veces el valor de la hora).

Las **ausencias** (*absences*) se registran aparte, en `nomina.ausencia`: vacaciones, enfermedad o permiso, con fecha de inicio y de fin. En la base del curso hay una, unas vacaciones del 7 al 18 de septiembre. Aquí hay una limitación que conviene ver con los ojos abiertos: el módulo del curso **no convierte automáticamente una ausencia en días descontados**. Quien carga la asistencia decide los días trabajados. Un ERP completo une las dos cosas (una ausencia aprobada baja los días, las vacaciones tienen saldo que se acumula, los permisos se aprueban por un jefe), y es una de las razones por las que la nómina real se vuelve un proyecto grande. El de Odoo, por ejemplo, tiene una aplicación aparte de [ausencias](https://www.odoo.com/documentation/19.0/applications/hr/time_off.html), y Frappe HR trae [asistencia y turnos](https://docs.frappe.io/hr) con registro por dispositivos.

Los **turnos** (*shifts*) son el otro lado: quién trabaja cuándo, para saber cuántas horas fueron extra. Muebles del Roble no los modela (el taller y la cuadrilla trabajan en horario fijo), pero una fábrica con tres turnos o una tienda con horarios rotativos los necesita, porque lo que una regla llama «hora extra» depende del turno de la persona.

## La nómina como motor de reglas: devengos, deducciones, aportes y la legislación que cambia cada año

Esta es la idea central del capítulo. Una **nómina** (*payroll*) no es una fórmula: es una **lista de reglas ordenadas**. Cada regla tiene un código, una secuencia, una condición y una fórmula, y puede usar el resultado de las reglas anteriores por su código. Las de `erp-ejemplo` son nueve (el **bruto**, *gross*, es lo devengado antes de descontar; el **neto**, *net*, es lo que se le paga a la persona):

| Sec. | Código | Qué calcula |
|---|---|---|
| 10 | `SALARIO` | salario × días trabajados / 30 |
| 20 | `HORAS_EXTRA` | horas extra × valor de la hora × 1,5, o sea con recargo del 50 % (solo si hay horas extra) |
| 30 | `BRUTO` | `SALARIO` + `HORAS_EXTRA` (el total devengado) |
| 40 | `SALUD_EMP` | 4 % del `BRUTO` |
| 50 | `PENSION_EMP` | 4 % del `BRUTO` |
| 60 | `RETENCION` | tabla simple sobre `BRUTO` − `SALUD_EMP` − `PENSION_EMP` |
| 70 | `NETO` | `BRUTO` − `SALUD_EMP` − `PENSION_EMP` − `RETENCION` (lo que se paga) |
| 80 | `APORTE_PATRONAL` | 12 % del `BRUTO` (lo paga la empresa, no se le descuenta al empleado) |
| 90 | `PROV_VACACIONES` | 4,17 % del `BRUTO` (se aparta para las vacaciones) |

Las reglas se agrupan por **categoría**: los **devengos** (*earnings*) suman a lo que gana la persona; las **deducciones** (*deductions*) se le restan; el **aporte patronal** (*employer contribution*) es un costo extra de la empresa, y la **provisión** (*provision*) es dinero que se aparta hoy para una obligación futura, como las vacaciones.

*Diagrama: **La cadena de reglas, en orden de cálculo.** Con el recibo de Anselmo Quiroga, carpintero del taller. Primera fila: `SALARIO` 950,00, `HORAS_EXTRA` 83,12, `BRUTO` 1.033,12, `SALUD_EMP` 41,32 y `PENSION_EMP` 41,32. Segunda fila: `RETENCION` 0,00, `NETO` 950,48, `APORTE_PATRONAL` 123,97 y `PROV_VACACIONES` 43,08. Cada regla dice qué resultados anteriores usa. Si una regla va antes de lo que usa, el ERP lanza un error.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-diagrama-2))

Veamos el recibo de **Anselmo Quiroga** (carpintero, salario de 950,00) en noviembre, con 14 horas extra. El valor de su hora es 950,00 / 240 = 3,9583…; sus 14 horas extra, con el recargo del 50 %, suman 14 × 950/240 × 1,5 = 83,12 (las 240 horas al mes son un dato inventado del curso). Su bruto es 1.033,12. Salud y pensión le descuentan 41,32 cada una. La retención es 0,00 porque la base (950,48) no pasa de 1.000,00, que es donde empieza la tabla inventada. Su neto es 950,48. Además, la empresa paga 123,97 de aporte patronal y aparta 43,08 de vacaciones. Cada número es una regla aplicada sobre el resultado de las anteriores.

> **Laboratorio interactivo: Motor de nómina**
>
> Elige un empleado, mueve las horas extra y los días trabajados, apaga reglas y cambia su orden con las flechas. Mira el recibo recalcularse línea por línea y lee el error que da el motor cuando una regla usa algo que todavía no se calculó.
>
> Las nueve reglas son las de **nomina.regla** de erp-ejemplo, inventadas para el curso. Con Anselmo Quiroga (salario 950,00, 14 horas extra) el recibo es el de la nómina de noviembre de 2026: neto 950,48. Los otros tres empleados usan su salario de la base; sus horas extra las eliges tú (en la nómina real no tuvieron). «Activa» imita el campo del mismo nombre: una regla apagada no se calcula, y las que la usan fallan.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-lab-1

El segundo hallazgo del laboratorio es que **el orden es parte de la regla**. Si pones `NETO` antes de `SALUD_EMP`, el motor no puede calcularlo, y lo dice. En el código, `nomina.regla.evaluar` (en `modulos/nomina/modelos.py`) es corto:

```
resultados = []
for r in self.env.sudo()["nomina.regla"].buscar([("activa", "=", True)], orden="secuencia, id"):
    try:
        aplica = eval(r.condicion, {"__builtins__": {}}, contexto) if r.condicion else True
        monto = round(float(eval(r.formula, {"__builtins__": {}}, contexto)), 2) if aplica else 0.0
    except NameError as e:
        raise ErrorERP(f"la regla {r.codigo} usa {e.name!r}, que todavía no se calculó: revisa el orden (secuencia) de las reglas") from None
    contexto[r.codigo] = monto          # las reglas siguientes pueden usar este resultado por su código
```

Nota técnica: las fórmulas se evalúan con `eval`, la función de Python que ejecuta un texto como código, y `{"__builtins__": {}}` le quita las funciones del sistema. Es un mínimo didáctico, **no una barrera segura**: hay formas conocidas de saltárselo. En un ERP de verdad se usa un intérprete de expresiones restringido y, además, se limita quién puede editar las reglas (en el proyecto, solo el grupo `nomina` puede escribir `nomina.regla`), porque una fórmula mal escrita en la nómina equivale a pagar mal a toda la empresa.

Esto responde también a la pregunta de la **legislación que cambia cada año**. Cuando el gobierno sube un aporte o cambia una tabla, no se cambia el motor: se cambia una regla, o su tabla de valores. La tabla de retención de `erp-ejemplo` es un ejemplo: una función con tres tramos que se reemplaza sin tocar nada más. Y por eso quien mantiene la nómina necesita dos cosas al mismo tiempo: saber la ley y saber en qué orden se calculan las cosas.

### Práctica (en la terminal): Un motor de reglas de nómina de juguete

Vas a correr un motor de nómina de 40 líneas (`cap08/motor_juguete.py`), que no usa la base de datos, con las nueve reglas del curso en una lista ordenada. Después lo compararás con el recibo real que calculó el ERP. Abre una terminal en la raíz de `erp-ejemplo`, con el entorno virtual activado y la base creada (`python -m erp.iniciar`, como explica el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html)).

```
python -m cap08.motor_juguete
python -m cap08.recibo_real
python -m cap08.motor_juguete --orden-malo
python -m cap08.motor_juguete --sin PENSION_EMP
python -m cap08.motor_juguete --salario 3200 --horas-extra 0
```

1. La primera salida es el recibo de Anselmo: `SALARIO 950.00`, `HORAS_EXTRA 83.12`, `BRUTO 1033.12`, `SALUD_EMP 41.32`, `PENSION_EMP 41.32`, `RETENCION 0.00`, `NETO 950.48`, `APORTE_PATRONAL 123.97` y `PROV_VACACIONES 43.08`. La segunda, `recibo_real`, es el mismo recibo leído de la base. Compara línea por línea.
2. `--orden-malo` pone `NETO` justo después de `BRUTO`. Lee el error.
3. `--sin PENSION_EMP` quita una regla de la que otras dependen. Lee qué regla falla (el programa imprime su código) y por qué.
4. Con `--salario 3200` el neto es 2.799,60 y la retención, 144,40: es el recibo de Teodoro Arce. Abre `RETENCION` en `cap08/motor_juguete.py` y encuentra qué tramo de la tabla se usó.

**Qué observar:** por qué el orden de cálculo es parte de la regla. En el segundo caso, `NETO` pide `SALUD_EMP` antes de que exista y el motor lanza un `NameError`, que el ERP real convierte en un mensaje de negocio. En el tercero, el error aparece en `RETENCION`, que usa `PENSION_EMP` para calcular su base, y si arreglaras esa, después fallaría `NETO`: el error no está en la regla que quitaste, sino en las que dependen de ella. Y la lista `REGLAS` tiene el mismo orden que la secuencia 10 a 90 de la tabla: el orden se declara una vez y no se recalcula.

## Del recibo al asiento y al archivo de pago para el banco

Calcular los recibos no es el final. La nómina de un mes es un **lote** (*payroll batch*) con una máquina de estados, igual que un pedido (el [capítulo 3](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html) la explica): `borrador`, `calculada`, `confirmada` y `pagada`. Cada paso tiene un efecto distinto:

- **Calcular** crea un recibo por empleado activo. Se puede repetir las veces que haga falta, porque rehace los recibos.
- **Confirmar** cierra la nómina: los recibos ya no se editan y **nace el asiento** de la nómina.
- **Generar el archivo de pago** produce el **CSV** (*comma-separated values*, texto con valores separados por comas) que se sube al banco.
- **Pagar** registra que el dinero salió, con su propio asiento.

El asiento de la confirmación de noviembre es `ASI/2026/2815`, en el diario Nómina. Súmale los 32 recibos y sale esto:

*Diagrama: **Del recibo al asiento.** A la izquierda, los 32 recibos de noviembre sumados: bruto 35.066,25, deducciones 3.148,90, neto 31.917,35, aporte patronal 4.207,95 y provisión 1.462,26. En el centro, la nómina del período. A la derecha, el asiento `ASI/2026/2815`: al debe, `5205 Gastos de personal` 35.066,25, `5210 Aportes patronales` 4.207,95 y `5215 Gasto de provisión de vacaciones` 1.462,26; al haber, `2505 Sueldos por pagar` 31.917,35, `2510 Aportes por pagar` 7.013,25, `2515 Retención de empleados por pagar` 343,60 y `2610 Provisión de vacaciones` 1.462,26. Debe y haber suman 40.736,46.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-diagrama-3))

Mira la lógica del asiento, sin necesidad de saber contabilidad (la partida doble está en el curso de [Finanzas](https://aaramirez.github.io/finanzas/temario.html)). Por un lado, **la empresa reconoce un gasto**: lo que cuesta su gente, 35.066,25 de salarios, 4.207,95 de aportes y 1.462,26 de vacaciones. Por el otro, **reconoce lo que debe**: 31.917,35 a los empleados, 7.013,25 en aportes (los 2.805,30 que se les descontó más los 4.207,95 de la empresa), 343,60 de retención que es del fisco y 1.462,26 de vacaciones futuras. Nadie escribió ese asiento: lo armó el método `confirmar` del lote con los totales de los recibos.

Para el archivo de pago, el lote genera un CSV con una línea por empleado: cuenta, nombre, monto y referencia (`EJ-001017,Anselmo Quiroga,950.48,NOMINA-2026-11`). Es el formato más simple; un banco real pide el suyo, a veces de **ancho fijo** (*fixed width*): cada campo ocupa un número exacto de caracteres. `erp-ejemplo` sabe generar los dos. El archivo se sube a la banca en línea (aquí, a un simulador, `servicios.banco`) y el banco responde con un extracto: cuántas líneas pagó y cuántas rechazó, por ejemplo por falta de cuenta.

*Diagrama: **La nómina de un mes, de punta a punta.** Cuatro participantes: Fabiola de recursos humanos, el ERP, la contabilidad y el banco simulado. Arriba, los estados del lote. Uno: calcular, y el ERP crea un recibo por empleado. Dos: confirmar, y la contabilidad recibe el asiento. Tres: el ERP genera el archivo de pago. Cuatro: se envía al banco. Cinco: el banco responde con el extracto, 32 pagadas por 31.917,35, o «duplicado» si se reenvía la misma referencia. Seis: pagar, y la contabilidad registra el asiento del pago.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-diagrama-4))

Dos detalles para no confundirse. Primero, **enviar el archivo al banco no es pagar en el ERP**: el ERP no sabe qué hizo el banco hasta que alguien pulsa «pagar» (o, en un sistema más integrado, hasta que el extracto bancario se concilia). Segundo, el **banco no paga dos veces la misma referencia**: si por error se sube el archivo de nuevo, responde «duplicado». Es la misma idea de [**idempotencia**](https://aaramirez.github.io/backend/16-idempotencia.html) (*idempotency*: repetir la misma petición no cambia el resultado) que protege a los pedidos de la tienda en línea.

Al corte, la nómina de noviembre está **confirmada y sin pagar**: el asiento existe (`2505 Sueldos por pagar` suma 31.917,35) y el archivo está generado, pero el dinero no ha salido. En los meses anteriores, la nómina se pagó el día siguiente a la confirmación. Recórrela tú mismo:

> **Laboratorio interactivo: Del recibo al asiento**
>
> Cierra la nómina de Muebles del Roble paso a paso: calcula, confirma, genera el archivo, envíalo al banco y págala. En cada paso mira el estado del lote, el asiento que nace y la respuesta del banco. Prueba también el orden equivocado, por ejemplo pagar antes de confirmar, y lee el error.
>
> Los totales son los de la nómina de noviembre de 2026 de la base del curso (bruto 35.066,25; neto 31.917,35; asiento **ASI/2026/2815**). Al corte esa nómina está **confirmada y sin pagar**; aquí puedes recorrer también el pago, que en los meses anteriores se hizo al día siguiente (el del 1-12-2026 es imaginado). Los botones no se deshabilitan: prueba el orden equivocado y lee el error, que es el que da el ERP.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-lab-2

## Gastos de empleados y anticipos

Hay dos movimientos de dinero entre la empresa y su gente que no son salario. Un **gasto de empleado** (*expense report*) es lo que la persona pagó de su bolsillo por la empresa (un almuerzo con un cliente, la gasolina de la visita) y se le reembolsa con un comprobante. Un **anticipo** (*advance*) es lo contrario: la empresa le entrega dinero antes, para un viaje o una compra, y después la persona lo justifica con facturas o lo devuelve.

`erp-ejemplo` **no trae** este módulo; es una buena candidata para construir con las herramientas de los capítulos [12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html) y [13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html). Funciona como un documento más, con su máquina de estados (borrador, enviado, aprobado, pagado), una aprobación por monto como las de compras ([capítulo 4](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html)) y un asiento al aprobarse. La parte difícil no es técnica: son las políticas (qué se reembolsa, hasta cuánto, con qué comprobante) y la separación de funciones: quien aprueba un gasto no debe ser quien lo presentó.

## Cuándo la nómina sale del ERP: sistemas especializados por país y su integración

La nómina de Muebles del Roble cabe en el ERP porque la nómina del proyecto es solo de la primera empresa, en un solo país y con reglas inventadas. En la vida real, **la nómina es el módulo que más a menudo sale del ERP**. La razón es que las reglas dependen de la ley de cada país, que cambia cada año, y de los convenios colectivos de cada sector, y mantenerlas al día es un oficio. Por eso existen sistemas de nómina especializados, y los grandes ERP tienen versiones por país o aliados que las mantienen: Odoo ofrece [una aplicación de nómina](https://www.odoo.com/documentation/19.0/applications/hr/payroll.html), Frappe HR trae su [módulo de nómina](https://docs.frappe.io/hr/payroll), y SAP, Oracle y Microsoft tienen soluciones propias o de socios.

*Diagrama: **Cuándo la nómina sale del ERP.** A la izquierda, el ERP con los empleados, los proyectos y la contabilidad; a la derecha, un sistema de nómina especializado por país. Tres flechas los unen: del ERP al sistema de nómina viajan las altas, bajas y cambios de salario; del sistema de nómina al ERP vuelve un asiento resumen del período; y el sistema de nómina genera el archivo de pago para el banco. Abajo, cuatro razones para sacarla: leyes que cambian cada año, varios países, convenios colectivos complejos y declaraciones que el ERP no genera.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html#08-diagrama-5))

La integración típica es sencilla de describir y difícil de hacer bien. El ERP sigue siendo el dueño de **quién es el empleado** (altas, bajas, cargo, departamento) y manda esos cambios al sistema de nómina. El sistema de nómina calcula, emite los recibos y las declaraciones, y devuelve al ERP **un asiento resumen** por período, con los totales por cuenta, igual al de la figura 3. El ERP no necesita saber cómo se calculó una retención: solo recibe su resultado. Una consecuencia práctica es que los **proyectos** siguen leyendo el costo de la hora del empleado desde el ERP (capítulo 7), aunque el cálculo del salario viva afuera. Cómo viajan esos datos entre sistemas se estudia en el [capítulo 14](https://aaramirez.github.io/sistemas-erp/14-integraciones.html).

> **Un caso real.** Un fabricante de la región con dos empresas y unos cien empleados llevaba la nómina en el módulo de su ERP. Cuando el gobierno cambió el cálculo de un aporte a mitad de año, la actualización de las reglas la hizo una sola persona, a mano, el último día del mes, y una fila de empleados quedó con la tasa anterior: dos meses después, un auditor lo encontró. La empresa no cambió de ERP: puso una prueba de nómina (un empleado de cada tipo, con resultado esperado) que corre cada vez que se toca una regla, y que la persona de recursos humanos revisa antes de confirmar el lote.

> **En la práctica.** Los ERP del mercado resuelven la nómina de tres maneras. **Un módulo propio por país**, como Odoo y Frappe HR (sobre ERPNext), con el motor de reglas ordenadas y las reglas del país como datos que se actualizan con cada versión. **Una solución especializada**, como los sistemas de nómina de cada país, integrada por archivos o por **API** (interfaz para que un programa hable con otro). Y **una nube de recursos humanos** (SAP SuccessFactors, Oracle HCM, Microsoft Dynamics 365 Human Resources, entre otras) para las empresas grandes. **En otra empresa:** una clínica con turnos y guardias necesita reglas de recargos nocturnos y festivos que cambian por contrato; una distribuidora con vendedores a comisión agrega una regla que depende de las ventas del mes, que el ERP ya tiene.

Lo que te llevas: **la nómina es un motor de reglas ordenadas sobre los datos del empleado; la ley cambia las reglas, no el motor.**

### Pruébate

- **¿Por qué el ERP lanza un error si pones `NETO` antes de `SALUD_EMP`?**
  Respuesta: Porque el motor calcula las reglas en el orden de su secuencia y cada una solo puede usar el resultado de las anteriores; `NETO` necesita `SALUD_EMP` y todavía no existe.
- **Anselmo Quiroga trabajó 14 horas extra y su salario es 950,00. ¿Cómo se calcula su pago de horas extra?**
  Respuesta: Valor de la hora = 950,00 / 240 = 3,9583…; con el recargo del 50 %: 14 × 950/240 × 1,5 = 83,12, que se suma a su salario en el bruto (las 240 horas al mes son un dato inventado).
- **¿Qué pasa con el asiento si se vuelve a calcular la nómina después de confirmarla?**
  Respuesta: No se puede: el lote confirmado ya no pasa a «calculada». Un asiento confirmado no se edita; se corrige con otro documento.
- **¿Qué diferencia hay entre `2510 Aportes por pagar` y `2515 Retención de empleados por pagar`?**
  Respuesta: Los aportes (salud, pensión y el aporte patronal) son lo que se debe a las entidades de seguridad social: 7.013,25, de los cuales 4.207,95 los paga la empresa. La retención es el impuesto que se descontó a los empleados y se le debe al fisco: 343,60.
- **¿Por qué enviar el archivo de pago al banco no basta para que la nómina quede pagada en el ERP?**
  Respuesta: Porque el ERP no sabe lo que hizo el banco: la nómina pasa a «pagada», y se registra el asiento del pago, solo cuando alguien (o una integración) lo confirma.
- **¿Cuándo conviene sacar la nómina del ERP?**
  Respuesta: Cuando las leyes cambian a menudo, hay varios países o convenios complejos y mantener las reglas al día es más caro que integrar un sistema especializado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los aportes a la seguridad social (salud y pensión) y por qué los paga en parte el empleado y en parte la empresa?
   Pista: busca «cotizaciones sociales empleador empleado».
2. ¿Cómo funciona una tabla de retención progresiva y por qué el último tramo es el que más pesa en el impuesto?
   Pista: busca «tasa marginal retención en la fuente impuesto progresivo».
3. Si un aumento de salario se aprueba en noviembre con efecto desde septiembre, ¿cómo se pagan y se contabilizan las diferencias de los meses ya cerrados?
   Pista: busca «retroactive pay payroll adjustment».
4. ¿Por qué los bancos siguen usando archivos de ancho fijo?
   Pista: busca «fixed-width file format banking».

### Para saber más

- [Nómina, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/hr/payroll.html) · referencia
- [Frappe HR: documentación de nómina (inglés)](https://docs.frappe.io/hr/payroll) · referencia
- [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso
- [«Finanzas»: la partida doble y el plan de cuentas](https://aaramirez.github.io/finanzas/temario.html) · curso
