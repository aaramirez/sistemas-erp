# ERP: el sistema que lleva la empresa

> Qué es un ERP y cómo funciona por dentro: los datos maestros, los procesos de la venta al cobro, de la compra al pago, el inventario, la manufactura y la nómina, la contabilidad que nace sola de cada operación, la arquitectura de módulos, ORM y permisos, las integraciones, cómo se construye un módulo y cómo se elige, se implanta y se migra un ERP sin que fracase.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/sistemas-erp/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/temario.html.

## Parte 1 · La idea del ERP

Por qué una empresa termina con un solo sistema y cuáles son los datos que todo lo demás comparte.

### 01. De las hojas sueltas al sistema único: qué es un ERP

Cada departamento con su hoja y su verdad, y cómo un ERP pone la empresa entera en una sola base de datos.

- La empresa como una cocina con un solo pizarrón: lo que pasa cuando cada área tiene su propio cuaderno
- De MRP a MRP II y a ERP: la historia, de las fábricas de los años sesenta a la nube
- Los módulos de un ERP y lo que no es un ERP: CRM, BSS, punto de venta y sistemas de almacén como vecinos
- Una sola base de datos, un solo documento que pasa de mano en mano
- El mercado: SAP S/4HANA, Oracle, Microsoft Dynamics 365, NetSuite, Odoo y ERPNext como ejemplos
- Código abierto, licencia y nube: qué cambia para quien lo usa y para quien lo programa
- Muebles del Roble y sus hojas de cálculo: el ejemplo que se reconstruye en todo el curso

**Laboratorios**

- Tres hojas sueltas contra un ERP: registra una venta en cada una y mira cuántas copias del dato hay y cuáles quedan desactualizadas
- El viaje de un pedido: haz clic en cada departamento y mira qué documento recibe, qué hace con él y a quién lo pasa

**Prácticas**

- Descarga erp-ejemplo, crea su base con la historia de Muebles del Roble y lista sus módulos y sus dependencias. Qué observar: qué módulos se instalan solos porque otro depende de ellos

**Lo que te llevas:** Un ERP no es un programa por departamento: es una base de datos compartida donde cada documento nace una vez y todos lo ven.

### 02. Los datos maestros: productos, clientes, proveedores y plan de cuentas

Los registros que casi no cambian y que todos los procesos usan, y por qué un dato maestro sucio contamina la empresa entera.

- Maestros y transacciones: el directorio y el diario
- El producto: variantes, unidades de medida, categorías, precios y cuentas asociadas
- El tercero: un solo registro para cliente y proveedor, con direcciones, contactos y condiciones de pago
- Listas de precios, monedas e impuestos por defecto
- El plan de cuentas como dato maestro (qué es cada cuenta está en Finanzas, cap. «El ERP: el libro mayor y los módulos que lo alimentan»)
- Calidad de datos: duplicados, códigos inteligentes, campos obligatorios y quién es dueño de cada maestro
- Gobierno de datos maestros (MDM) cuando hay varios sistemas

**Laboratorios**

- Cazador de duplicados: una lista de clientes con nombres escritos de cinco maneras; ajusta las reglas de coincidencia y mira cuántos registros se fusionan y cuántos falsos positivos aparecen
- Un producto mal configurado: cambia su unidad de compra, su unidad de venta y su cuenta de ingresos, y mira el efecto en una compra, una venta y un asiento

**Prácticas**

- Importa en erp-ejemplo el catálogo de Muebles del Roble desde un CSV con errores a propósito. Qué observar: qué filas rechaza el importador y por qué

**Lo que te llevas:** Los procesos heredan los errores de los maestros: un producto o un cliente mal cargado se equivoca en cada documento que lo usa.

## Parte 2 · Los procesos de punta a punta

La empresa contada como flujos de documentos: lo que pasa desde que alguien pide algo hasta que el dinero entra o sale.

### 03. De la venta al cobro: cotización, pedido, entrega y factura

El flujo *order-to-cash* documento por documento, desde el pedido ganado hasta el pago aplicado.

- El pedido llega ganado: prospectos y oportunidades están en «CRM», aquí empieza la cotización
- Cotización, pedido de venta y la confirmación que lo cambia todo
- Reservar inventario, entregar y facturar: entregas parciales, pedidos pendientes y devoluciones
- Políticas de facturación: por lo pedido o por lo entregado
- Límite de crédito, condiciones de pago y bloqueos
- Registrar el cobro y aplicarlo a la factura (la cobranza, la mora y la conciliación bancaria están en Finanzas)
- La venta en tienda y en línea: puntos de venta y comercio electrónico conectados al mismo inventario (el punto de venta a fondo está en «Puntos de venta»)
- Los estados del pedido como máquina de estados

**Laboratorios**

- Confirma un pedido de Muebles del Roble y mira, paso a paso, la reserva en el almacén, la entrega, la factura y el cobro, con el documento que nace en cada uno
- Entrega parcial: entrega 7 de 10 sillas, factura por lo pedido o por lo entregado y mira el saldo pendiente en cada caso
- Máquina de estados del pedido: intenta transiciones prohibidas (facturar un borrador, cancelar algo entregado) y mira qué regla lo impide

**Prácticas**

- Recorre en erp-ejemplo el flujo completo de una venta con entrega parcial y anota los documentos y sus estados. Qué observar: qué documento se crea solo al confirmar el pedido

**Lo que te llevas:** Un proceso de negocio es una cadena de documentos enlazados; cada uno nace del anterior y lleva su estado.

### 04. De la compra al pago: solicitud, orden, recepción y factura del proveedor

El flujo *procure-to-pay*: pedir lo que falta, recibirlo, controlar la factura y dejar el pago listo.

- La solicitud interna, la aprobación y la cotización a varios proveedores
- La orden de compra y el compromiso con el proveedor
- Recibir: cantidades, calidad y recepciones parciales
- La factura del proveedor y la conciliación de tres vías en una línea (a fondo en Finanzas, cap. «Facturación electrónica, cuentas por cobrar y cuentas por pagar»)
- Reglas de reabastecimiento: mínimo y máximo, y compras que se crean solas
- Flujos de aprobación por monto y separación de funciones
- Dejar el pago listo: la tesorería y el lote de pagos están en Finanzas

**Laboratorios**

- Flujo de aprobación: define reglas por monto y por categoría, envía cinco solicitudes y mira quién aprueba cada una y cuál se queda trabada
- Reabastecimiento automático: mueve el mínimo y el máximo de tableros de madera, simula un mes de consumo y mira cuántas órdenes de compra se generan solas

**Prácticas**

- Configura en erp-ejemplo una regla de reabastecimiento y deja correr el planificador. Qué observar: qué solicitud de material aparece y con qué cantidad

**Lo que te llevas:** Comprar bien es controlar tres papeles que deben decir lo mismo: lo pedido, lo recibido y lo facturado.

### 05. Inventario y almacenes: movimientos, ubicaciones, lotes y costeo

Cada unidad que entra, se mueve o sale como un movimiento entre ubicaciones, y cuánto vale lo que hay en el estante.

- El inventario como libro de movimientos: nada se edita, todo se mueve de una ubicación a otra
- Almacenes, ubicaciones y ubicaciones virtuales (proveedor, cliente, pérdidas, producción)
- Rutas de recepción y entrega en uno, dos o tres pasos
- Lotes, números de serie y fechas de vencimiento: la trazabilidad hacia atrás y hacia adelante
- Costeo: costo estándar, promedio ponderado y PEPS (FIFO), y el margen que cambia con cada uno
- Inventario físico, ajustes y mermas
- Cuánto y cuándo pedir: el lote económico y el inventario de seguridad están en Investigación de operaciones, cap. «Modelos de inventario»
- Del ERP al sistema de almacén (WMS): cuándo el ERP ya no alcanza

**Laboratorios**

- Tablero de ubicaciones: arrastra unidades entre proveedor, almacén, taller y cliente, y mira el libro de movimientos y las existencias en cada lugar
- Tres métodos de costeo: registra compras a precios distintos y una venta, cambia entre estándar, promedio y PEPS y mira el costo de venta y el margen
- Retirada de un lote defectuoso: elige un lote de bisagras y sigue hacia adelante a qué muebles y a qué clientes llegó

**Prácticas**

- Consulta en Python, con la API de erp-ejemplo (al estilo de la API externa de Odoo), los movimientos de un producto y reconstruye sus existencias por ubicación. Qué observar: que la existencia es una suma de movimientos, no un número guardado

**Lo que te llevas:** Las existencias no se guardan: se calculan sumando movimientos entre ubicaciones, y el costeo decide cuánto vale cada uno.

### 06. Manufactura y planificación: listas de materiales, órdenes de producción y MRP

La receta de cada producto, la orden que lo fabrica y el cálculo que dice qué comprar y qué producir, y cuándo.

- La lista de materiales (BOM) como receta: componentes, cantidades, niveles y subensambles
- Rutas y centros de trabajo: operaciones, tiempos y capacidad
- La orden de producción: consumir componentes, registrar tiempos y obtener el producto
- El MRP paso a paso: demanda, existencias, explosión de materiales, desfase por tiempo de entrega y órdenes sugeridas
- Fabricar contra pedido o contra almacén, y el plan maestro de producción
- El costo de un producto fabricado: materiales, mano de obra y costos indirectos
- Por qué el MRP ignora la capacidad y cómo se optimiza de verdad (la programación lineal y entera está en Investigación de operaciones)

**Laboratorios**

- Explosión de materiales: elige un pedido de 20 mesas y mira el árbol de la lista de materiales multiplicarse nivel por nivel hasta tornillos y tablas
- MRP en una línea de tiempo: mueve existencias y tiempos de entrega y mira cómo se desplazan las órdenes sugeridas de compra y de producción
- Capacidad del taller: carga órdenes en dos centros de trabajo y mira dónde se forma el cuello de botella

**Prácticas**

- Escribe en Python un MRP de juguete: explota una lista de materiales de tres niveles y calcula necesidades netas con desfase. Qué observar: por qué el orden de los niveles importa
- Crea en erp-ejemplo la lista de materiales de una mesa y corre el planificador. Qué observar: qué órdenes de producción y de compra propone

**Lo que te llevas:** El MRP resta lo que hay de lo que hace falta, nivel por nivel y hacia atrás en el tiempo, y convierte un pedido en un plan de compras y producción.

### 07. Proyectos y servicios: tareas, horas y facturación por avance

Cuando lo que se vende es trabajo: proyectos, partes de horas, servicio técnico y la factura que sale del avance.

- Vender horas y no cajas: en qué se parece y en qué no un proyecto a un pedido
- Proyecto, tareas, etapas y partes de horas (*timesheets*)
- Presupuesto contra real: horas, materiales y gastos imputados al proyecto
- Facturar por hitos, por avance o por horas consumidas
- Servicio técnico en campo: órdenes de trabajo, técnicos y repuestos (las solicitudes de servicio al cliente están en «CRM»)
- Contratos recurrentes y suscripciones como módulo del ERP (la facturación de un operador telco está en «BSS»)

**Laboratorios**

- La instalación de una cocina: registra horas y materiales día por día y mira el presupuesto contra lo real y el margen del proyecto
- Tres formas de facturar el mismo proyecto: por hitos, por avance y por horas; mira cuándo entra el dinero en cada una

**Prácticas**

- Crea en erp-ejemplo un proyecto con tareas y partes de horas y genera la factura. Qué observar: de dónde sale cada línea de la factura

**Lo que te llevas:** En un proyecto el producto es el tiempo: cada hora imputada es costo y, según el contrato, también factura.

### 08. Recursos humanos y nómina como módulo

El empleado como dato maestro, la asistencia, las ausencias y la nómina que calcula, paga y contabiliza.

- El empleado: contrato, cargo, departamento y lo que es dato personal (la protección de datos está en «Protección de datos»)
- Asistencia, turnos, vacaciones y ausencias
- La nómina como motor de reglas: devengos, deducciones, aportes y la legislación que cambia cada año
- Del recibo de pago al asiento y al archivo de pago para el banco
- Gastos de empleados y anticipos
- Cuándo la nómina sale del ERP: sistemas especializados por país y su integración

**Laboratorios**

- Motor de nómina: activa y desactiva reglas (horas extra, aporte de salud, retención) para un empleado y mira el recibo recalcularse línea por línea
- Del recibo al asiento: cierra la nómina de Muebles del Roble y mira qué cuentas se mueven y qué archivo de pago se genera

**Prácticas**

- Escribe en Python un pequeño motor de reglas de nómina con reglas que dependen de otras. Qué observar: por qué el orden de cálculo es parte de la regla

**Lo que te llevas:** La nómina es un motor de reglas ordenadas sobre datos del empleado; la ley cambia las reglas, no el motor.

## Parte 3 · Lo que el ERP genera solo

La recompensa de tener un solo sistema: la contabilidad, los impuestos y los reportes salen de las operaciones sin que nadie los copie.

### 09. La contabilidad que se genera sola, los impuestos y la factura electrónica

Cada operación deja su asiento por una plantilla contable, los impuestos se calculan por reglas y la factura viaja al fisco por una integración.

- El asiento como efecto secundario: qué asiento deja una venta, una entrega, una compra y una nómina (la partida doble y el plan de cuentas se explican en Finanzas)
- Diarios, cuentas por defecto y posiciones fiscales: dónde decide el ERP qué cuenta usar
- Contabilidad perpetua: el inventario que se valoriza en cada movimiento
- Impuestos como reglas: tasas, exenciones, retenciones e impuestos incluidos en el precio
- La factura electrónica como integración: el ERP arma el documento, un conector lo firma y lo envía, el fisco responde (el formato y los modelos de cada país están en Finanzas)
- Localizaciones: el paquete por país con plan de cuentas, impuestos y formatos legales
- Por qué un asiento confirmado no se edita: el rastro de auditoría

**Laboratorios**

- Rayos X de una operación: confirma una venta, una entrega y un cobro y mira, al lado de cada documento, el asiento que nace y la regla que eligió cada cuenta
- Calculadora de impuestos: combina tasa, exención, retención y precio con impuesto incluido y mira cómo cambian las líneas de la factura
- El viaje de la factura electrónica: sigue el documento del ERP al conector y al fisco, y provoca un rechazo para ver cómo vuelve el error

**Prácticas**

- En erp-ejemplo, confirma una factura con la localización de un país instalada y abre su asiento. Qué observar: qué cuentas e impuestos vienen de la localización y cuáles del producto

**Lo que te llevas:** En un ERP nadie escribe asientos: se configuran reglas, y cada documento deja su huella contable al confirmarse.

### 10. Reportes y analítica: del documento al indicador

Los informes que trae el ERP, las dimensiones analíticas y cuándo los datos tienen que salir a un almacén.

- Informes operativos y de gestión: existencias, ventas por cliente, antigüedad de saldos
- Dimensiones y cuentas analíticas: ver el negocio por tienda, proyecto o línea de producto
- Vistas de pivote, gráficos y tableros dentro del ERP
- Reportes impresos: plantillas de factura, remito y orden de compra
- Sacar los datos: réplicas de lectura, extracciones y el almacén de datos (a fondo en «Ingeniería de datos»; los tableros financieros, en Finanzas)
- Un indicador, una definición: por qué ventas y contabilidad dicen números distintos

**Laboratorios**

- Pivote de ventas: arrastra dimensiones (cliente, producto, mes, tienda) a filas y columnas y mira el mismo total recortado de cinco maneras
- Dos números de ventas: compara pedidos confirmados, entregas y facturas del mes y descubre por qué no coinciden

**Prácticas**

- Extrae con Python las facturas de erp-ejemplo por su API REST (al estilo de la de ERPNext) y arma con `pandas` las ventas por producto y mes. Qué observar: qué filtros hacen falta para no contar borradores ni notas de crédito dos veces

**Lo que te llevas:** Un reporte es una consulta sobre documentos con estado; definir qué estados cuentan es la mitad del indicador.

## Parte 4 · El ERP por dentro

Abrir el sistema: cómo está construido, cómo se le agrega un módulo, cómo se adapta sin romperlo y cómo habla con los demás.

### 11. La arquitectura de un ERP: módulos, ORM, flujos y permisos

Cómo está hecho por dentro: modelos que se heredan, un ORM sobre la base de datos, flujos de estados, permisos por registro, varias empresas y varias monedas.

- Un núcleo y muchos módulos: dependencias, instalación y actualización
- El ORM: modelos, campos, relaciones y campos calculados (las tablas y el SQL a fondo están en «Bases de datos»)
- Modelos que se extienden por herencia: cómo un módulo agrega campos a otro sin tocarlo
- Vistas declarativas: formularios, listas y búsquedas descritas como datos
- Flujos y acciones: estados, botones, tareas programadas y automatizaciones
- Permisos: grupos, derechos por modelo y reglas por registro
- Multiempresa y multimoneda: separar datos, compartir maestros, tasas de cambio y diferencias de cambio
- Odoo y Frappe, el marco de ERPNext, lado a lado

**Laboratorios**

- Del modelo a la tabla: define un modelo con campos y relaciones y mira las tablas y las columnas que el ORM crea
- Reglas por registro: ajusta grupos y reglas y mira qué pedidos ve un vendedor, un jefe de tienda y un contador de la otra empresa
- Multimoneda: factura en dólares, cobra un mes después con otra tasa y mira aparecer la diferencia de cambio

**Prácticas**

- Examina en erp-ejemplo el modelo de pedido de venta: campos, vistas y reglas de acceso, y compáralo con la documentación de Odoo. Qué observar: cuántos módulos agregan campos al mismo modelo

**Lo que te llevas:** Un ERP moderno es un marco de aplicaciones: modelos declarados, extendidos por herencia, sobre un ORM con permisos por registro.

### 12. Construir un módulo paso a paso

Un módulo nuevo para Muebles del Roble, del manifiesto a las pruebas: modelos, vistas, permisos, lógica y datos iniciales.

- El encargo: registrar las garantías de los muebles vendidos
- La estructura de un módulo: manifiesto, modelos, vistas, seguridad y datos
- Modelos y campos en Python, con restricciones y campos calculados
- Vistas, menús y acciones en XML
- Lógica de negocio: botones, cambios de estado y validaciones
- Extender un modelo existente: la garantía nace al entregar el pedido
- Pruebas automáticas del módulo y entornos de desarrollo (el despliegue continuo está en «DevOps»)
- El mismo módulo en ERPNext: DocTypes y controladores en Frappe

**Laboratorios**

- Arma un manifiesto: marca dependencias y archivos y mira qué falla al instalar si falta uno
- Ciclo de vida de la garantía: dibuja estados y transiciones y prueba qué botón aparece en cada estado

**Prácticas**

- Escribe el módulo de garantías para erp-ejemplo, instálalo y crea una garantía desde una entrega. Qué observar: cómo la herencia agrega un botón a una pantalla que no es tuya
- Escribe una prueba automática que confirme un pedido, lo entregue y verifique que nace la garantía. Qué observar: que la prueba corre sobre una base que se descarta al terminar

**Lo que te llevas:** Un módulo bien hecho agrega sin modificar: extiende modelos y vistas ajenos por herencia y declara sus propios permisos.

### 13. Personalizar sin romper las actualizaciones

Configurar, extender o modificar: el costo de cada personalización el día que llega una versión nueva.

- La escalera de la personalización: configuración, campos de usuario, automatizaciones, módulos propios y modificar el núcleo
- Adaptar el proceso o adaptar el sistema: la pregunta antes de cada cambio
- Por qué tocar el código del núcleo convierte cada actualización en un proyecto
- Puntos de extensión: herencia, ganchos, eventos y scripts del servidor
- Migrar módulos propios entre versiones y probar antes de actualizar
- La deuda de personalización: inventariar, medir y retirar lo que ya nadie usa

**Laboratorios**

- Simulador de actualización: elige diez personalizaciones en distintos peldaños, pasa a la versión siguiente y mira cuáles sobreviven, cuáles se rompen y cuántas horas cuesta repararlas
- ¿Configurar o programar? Diez pedidos de un usuario; clasifícalos y compara tu respuesta con el costo a cinco años

**Prácticas**

- Resuelve el mismo pedido (un campo nuevo en el cliente con una validación) primero como campo de usuario y luego como módulo, en erp-ejemplo. Qué observar: qué parte de cada solución queda en la base de datos y qué parte en código versionado

**Lo que te llevas:** Cada personalización se paga dos veces: al hacerla y en cada actualización; cuanto más cerca del núcleo, más cara.

### 14. Integraciones: APIs, EDI y conectores

El ERP no vive solo: cómo intercambia pedidos, facturas y existencias con la tienda en línea, los bancos, los proveedores y el CRM.

- Mapa de integraciones de Muebles del Roble: CRM, tienda en línea, bancos, transportistas, fisco y proveedores
- APIs del ERP: RPC, REST y webhooks (el diseño de APIs a fondo está en «Backend y APIs»)
- EDI: los mensajes estándar entre empresas (EDIFACT, X12) y sus equivalentes modernos
- Conectores, plataformas de integración y archivos planos: cuándo usar cada uno
- El pedido ganado que llega desde el CRM: quién es dueño de cada dato y en qué dirección se sincroniza
- Idempotencia, reintentos y la cola de errores: que un pedido no entre dos veces
- Seguridad de la integración: usuarios técnicos, llaves de API y permisos mínimos

**Laboratorios**

- Sincronización con la tienda en línea: provoca un corte de red durante el envío de pedidos y mira duplicados con y sin clave de idempotencia
- Decodifica un mensaje EDI de orden de compra: haz clic en cada segmento y mira a qué campo del pedido corresponde

**Prácticas**

- Escribe en Python un conector que lea pedidos de un archivo JSON y los cree en erp-ejemplo por su API, sin duplicar si se corre dos veces. Qué observar: qué campo usas como referencia externa para reconocer un pedido ya creado

**Lo que te llevas:** Una integración confiable define un dueño por dato y reintenta sin duplicar: la referencia externa es la llave de todo.

## Parte 5 · Elegir, implantar y migrar

La mayoría de los ERP no fracasan por el software: aquí se ve cómo se elige, cómo se pone en marcha y cómo se trae la historia de la empresa.

### 15. Cómo se elige un ERP

De la lista de requisitos a la decisión: procesos, ajuste, costo total y el riesgo de quedar atado a un proveedor.

- Empezar por los procesos, no por las pantallas
- Requisitos funcionales y no funcionales, y el análisis de brechas (*fit-gap*)
- Nube, local o híbrido; código abierto o propietario; un sistema o el mejor de cada área
- El costo total de propiedad: licencias, implantación, personalización, soporte y actualizaciones
- La demostración guiada por guiones y la prueba de concepto
- El socio implantador y el ecosistema: quién sostiene el sistema en diez años

**Laboratorios**

- Matriz de decisión: pondera criterios y puntúa tres ERP ficticios, y mira cómo cambia el ganador con los pesos
- Costo total a cinco años: mueve usuarios, personalización y modelo de licencia y compara las curvas de tres opciones

**Prácticas**

- Haz el análisis de brechas de diez requisitos de Muebles del Roble contra erp-ejemplo y la documentación pública de Odoo y ERPNext. Qué observar: cuántos se cubren con configuración y cuántos piden desarrollo

**Lo que te llevas:** Se elige el ERP que mejor cubre los procesos con configuración, no el que tiene más funciones: cada brecha es un costo futuro.

### 16. Implantar y migrar: fases, datos, pruebas, salida en vivo y por qué fracasan

El proyecto de punta a punta: diseño, configuración, migración de datos, pruebas, capacitación, el día de la salida en vivo y lo que viene después.

- Las fases de una implantación: diagnóstico, diseño, construcción, pruebas, salida en vivo y estabilización
- Metodologías: cascada, ágil y la implantación por oleadas
- Migrar datos: maestros, saldos iniciales e historial; limpiar, mapear, cargar y cuadrar
- Pruebas: unitarias, integrales, de aceptación con usuarios y ensayos de migración
- La salida en vivo: todo de una vez, por fases o en paralelo, y el plan para volver atrás
- Capacitación y gestión del cambio: el sistema que nadie quiere usar
- Por qué fracasan: alcance que crece, personalización sin control, datos sucios y casos públicos de grandes implantaciones fallidas
- Después de la salida: soporte, mejora continua y la próxima actualización

**Laboratorios**

- Plan de migración: arrastra entidades (plan de cuentas, productos, clientes, saldos, pedidos abiertos) al orden correcto y mira qué carga falla por una dependencia que todavía no existe
- Cuadre de saldos: compara los saldos del sistema viejo con los cargados en el nuevo y encuentra las diferencias antes del día de la salida
- Simulador de proyecto: decide alcance, personalización, pruebas y capacitación y mira la probabilidad de que la salida en vivo se retrase o fracase

**Prácticas**

- Migra con Python el historial de Muebles del Roble desde sus hojas de cálculo a una base vacía de erp-ejemplo: maestros primero, después saldos iniciales y pedidos abiertos, con un informe de cuadre al final. Qué observar: qué controles te avisan de que la carga quedó completa y correcta

**Lo que te llevas:** Una implantación es un proyecto de personas y datos con algo de software: se migra en ensayos repetidos y se sale en vivo solo cuando los saldos cuadran.

---

# De las hojas sueltas al sistema único: qué es un ERP

*Muebles del Roble llevó durante años sus ventas, su almacén y su contabilidad en tres hojas de cálculo que nunca coincidían. Este capítulo cuenta qué es un ERP, de dónde viene, qué módulos tiene, qué no es y cómo se ve el mercado, y deja instalado en tu computadora el pequeño ERP con el que practicarás todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html.

Teodoro Arce, el fundador de **Muebles del Roble**, abrió la empresa en 2009 con un banco de carpintero y una libreta. En 2026 tiene 32 empleados, una tienda, un almacén, un taller, una cuadrilla que instala cocinas a domicilio y una tienda en línea. Y tiene un problema que no se ve desde afuera: cuando le pregunta a tres personas cuántas sillas se vendieron en el primer semestre, recibe tres respuestas. Este capítulo explica por qué pasa eso y qué es un **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa), el tipo de sistema que Teodoro decidió comprar. Al final instalas en tu computadora el ERP pequeño del curso, `erp-ejemplo`, que usaremos capítulo tras capítulo.

## La empresa como una cocina con un solo pizarrón

Imagina un restaurante con tres cocineros que no se hablan. Uno anota en su cuaderno los platos que salen, otro anota en el suyo lo que gasta de la despensa y el tercero, al final del día, copia los dos a un libro de cuentas. Si un plato sale dos veces, o si el segundo cocinero olvida anotar el aceite, los tres cuadernos dicen cosas distintas y nadie sabe cuál es la verdad. La solución no es un cocinero más cuidadoso: es **un solo pizarrón** donde cada cosa se anota una vez y todos la leen.

> **Imagínalo así.** Una cocina con un solo pizarrón. Cuando sale un plato, alguien lo tacha de la lista de pedidos, y esa misma marca le dice al de la despensa que bajó el aceite y al de la caja que hay que cobrar. Nadie copia nada: el pizarrón es el único lugar donde existe el pedido. Un ERP es ese pizarrón para toda la empresa.

Así vivió Muebles del Roble hasta el 30 de junio de 2026. La tienda llevaba una **hoja de cálculo** de ventas, el almacén otra con sus entradas y salidas, y la contabilidad una tercera con los totales de cada mes. Cada hoja era razonable por separado. Juntas no cuadraban, y no por descuido de nadie: cada vez que una venta pasaba de un departamento a otro, alguien tenía que **copiarla a mano**, y cada copia es una oportunidad de olvidar, de equivocarse al teclear o de copiar una versión que ya cambió.

*Diagrama: **Tres hojas contra una base de datos.** A la izquierda, las tres hojas de Muebles del Roble: ventas, almacén y contabilidad, cada una con su dueño (Abigail, Casimiro y Amalia) y unidas por flechas punteadas que dicen «copiar a mano». Cada hoja guarda su propio total: ventas dice 143 sillas, el almacén anota 135 salidas y contabilidad suma otro valor por mes. A la derecha, los mismos tres equipos leen y escriben en una sola base de datos, donde un dato nace una vez y todos lo ven igual.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-1))

Los números de las hojas reales del ejemplo lo muestran. La hoja de ventas del primer semestre dice que se vendieron **143 sillas**; la del almacén anota **135 salidas** de sillas, ocho menos. En enero, ventas suma US$37.331,00 y contabilidad registra US$38.812,72, y en junio US$27.782,00 contra US$27.087,81. En todo el semestre, la hoja de ventas suma US$158.650,00 y la de contabilidad US$160.934,21. Ninguna de las dos tiene necesariamente la razón: lo que falta es **un lugar único** donde mirar. El primer laboratorio te deja probarlo con una venta inventada.

> **Laboratorio interactivo: Tres hojas sueltas contra un ERP**
>
> Una venta inventada de sillas Roble. A la izquierda, tecléala hoja por hoja, como se hacía antes del 1 de julio de 2026, y mira cuántas copias del dato existen y cuáles quedan desactualizadas (con un error de dedo opcional en el almacén). A la derecha, confírmala una sola vez en el ERP y mira cómo las tres áreas leen el mismo registro.
>
> La venta es **inventada para este laboratorio**: un cliente de la tienda compra sillas (`MUE-001`) a US$85,00 más IVA del 15 %. Las cifras de partida sí son las reales de las hojas de Muebles del Roble de enero a junio de 2026 (`hojas/` en `erp-ejemplo`): la hoja de ventas dice 143 sillas vendidas en el semestre, el almacén anota 135 salidas, y en junio la hoja de ventas suma US$27.782,00 contra US$27.087,81 de contabilidad. Antes de que anotes nada, las hojas ya no cuadraban.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-lab-1

*En otra empresa pasa lo mismo:* una distribuidora de alimentos con una hoja de pedidos, otra de bodega y otra de cobranza; un operador de internet con la lista de instalaciones en una hoja y la facturación en otra; una clínica con la agenda de citas, el inventario de medicamentos y los cobros en tres sitios. La falla no está en la hoja de cálculo, que es una herramienta excelente: está en que **el mismo hecho vive en varios lugares**.

## De MRP a MRP II y a ERP: la historia

El ERP no se inventó de golpe: nació en las fábricas y fue creciendo hacia el resto de la empresa. Conviene conocer los pasos porque explican por qué un ERP todavía se parece a una fábrica, incluso cuando lo usa un hotel.

- **MRP** (*Material Requirements Planning*, planificación de requerimientos de materiales). A mediados de los años sesenta, Joseph Orlicky, con computadores de IBM, formalizó una idea simple: si sé qué muebles voy a fabricar, qué lleva cada uno y cuánto tengo en el almacén, puedo **calcular** qué materiales comprar y cuándo. Su libro *Material Requirements Planning* (1975) la dejó escrita. El capítulo 6 muestra ese cálculo con las mesas de Muebles del Roble.
- **MRP II** (*Manufacturing Resource Planning*, planificación de recursos de manufactura). Oliver Wight, a comienzos de los años ochenta (su libro *MRP II: Unlocking America's Productivity Potential* es de 1981), amplió el MRP: además de los materiales, planifica la capacidad de las máquinas y las personas, y conecta el plan con el dinero.
- **ERP.** En 1990 la firma de análisis Gartner usó la sigla *ERP* para describir lo que venía después del MRP II: ya no solo la fábrica, sino también las finanzas, las compras, las ventas y las personas, todo sobre una base de datos común. SAP (empresa alemana de software, cuyo nombre empezó como *Systeme, Anwendungen und Produkte*, «sistemas, aplicaciones y productos»), que existe desde 1972, lanzó R/2 en 1979 para computadores centrales y R/3 en 1992, con la arquitectura de cliente y servidor.
- **Nube.** Desde finales de los noventa el ERP empezó a venderse como servicio por internet: NetSuite nació en 1998 y fue de las primeras empresas de aplicaciones de negocio en la nube. SAP presentó S/4HANA en 2015, y Microsoft reunió sus productos en Dynamics 365 en 2016.

*Diagrama: **De la fábrica a la nube, 1964 a 2026.** Una línea de tiempo con tres franjas de color: fábricas (MRP y MRP II, hasta 1990), ERP en servidores (de 1990 a 2005) y del servidor a la nube (de 2005 en adelante). Arriba y abajo de la línea están los hitos: 1964 MRP de Orlicky con IBM; 1979 SAP R/2; a comienzos de los ochenta, MRP II de Oliver Wight; 1990 Gartner acuña el término ERP; 1992 SAP R/3; 1998 NetSuite; 2005 Oracle compra PeopleSoft y nace TinyERP; 2008 ERPNext; 2015 SAP S/4HANA; 2016 Dynamics 365 y la compra de NetSuite por Oracle.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-2))

Entre medias hubo compras que reordenaron el mercado: PeopleSoft compró a J.D. Edwards en 2003 y Oracle compró a PeopleSoft en 2005; Microsoft se hizo con Great Plains y Navision a comienzos de los años 2000, y Oracle compró NetSuite en 2016. También nacieron alternativas abiertas: **Odoo** empezó en 2005 como TinyERP, se llamó OpenERP desde 2008 y Odoo desde 2014, y **ERPNext** salió en 2008 de la empresa india Frappe. Una advertencia sobre las fechas: salen de fuentes públicas (Wikipedia y la documentación de cada producto, que enlazamos al final) y conviene confirmarlas en la página oficial antes de citarlas en un documento formal.

## Los módulos de un ERP y lo que no es un ERP

Un ERP se arma con **módulos** (*modules*): piezas que cubren una función de la empresa y que comparten la misma base de datos. Los de Muebles del Roble son los de casi cualquier ERP:

| Módulo | Qué lleva | Capítulo |
|---|---|---|
| Datos maestros | productos, clientes, proveedores, plan de cuentas | 2 |
| Ventas | cotizaciones, pedidos, entregas, facturas, cobros | 3 |
| Compras | solicitudes, órdenes de compra, recepciones | 4 |
| Inventario | movimientos, ubicaciones, lotes, valor del almacén | 5 |
| Manufactura | listas de materiales, órdenes de producción, MRP | 6 |
| Proyectos | tareas, partes de horas, facturación por avance | 7 |
| Nómina | empleados, recibos, asiento y archivo de pago | 8 |
| Contabilidad | asientos, impuestos, factura electrónica | 9 |
| Reportes | informes y analítica | 10 |

Lo importante no es la lista sino lo que une a los módulos: **no son programas separados que se mandan archivos**, son partes de uno solo que leen y escriben las mismas tablas. Por eso el pedido de ventas puede mover el inventario y dejar un asiento sin que ningún humano copie nada.

Igual de importante es saber qué **no** es un ERP, porque en una empresa grande conviven varios sistemas y se confunden fácilmente:

- **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente): conoce a la persona y su historia antes de que compre: prospectos, oportunidades, atención. El ERP recibe el pedido ya ganado. Está en el curso [«CRM»](https://aaramirez.github.io/sistemas-crm/), y el paso del pedido de uno a otro, en [«De la venta a la activación»](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html).
- **BSS** (*Business Support Systems*, sistemas de soporte del negocio): la facturación recurrente de un operador de telecomunicaciones, con millones de cobros pequeños cada mes. Un ERP puede llevar suscripciones, pero no está hecho para ese volumen ([«Facturación»](https://aaramirez.github.io/bss/07-facturacion.html) en el curso de BSS).
- **Punto de venta** (*point of sale*, POS) y tienda en línea: la caja y el carrito, donde la venta se hace en segundos. Alimentan al ERP con ventas y existencias ([«Puntos de venta»](https://aaramirez.github.io/puntos-de-venta/temario.html), en preparación).
- **WMS** (*Warehouse Management System*, sistema de gestión de almacén): el ERP sabe que hay 7 sillas en el almacén; un WMS sabe en qué pasillo, estante y nivel, y dirige al montacargas. El capítulo 5 explica cuándo el ERP ya no alcanza.

*Diagrama: **El ERP y sus vecinos.** En el centro, una caja con los módulos de Muebles del Roble sobre una base de datos común: ventas, compras, inventario, manufactura, proyectos, nómina, contabilidad y reportes. A los lados, cuatro sistemas que **no son** el ERP: el CRM (entrega el pedido ganado), el punto de venta y la tienda en línea (mandan ventas y reciben existencias), el WMS (detalla los movimientos del almacén) y el BSS de un operador (factura servicios recurrentes). Más abajo, el fisco (recibe la factura electrónica) y el banco (recibe pagos y devuelve el extracto).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-3))

## Una sola base de datos, un solo documento que pasa de mano en mano

La idea que lo explica todo cabe en una frase: **un dato nace una vez**. Cuando la tienda confirma el pedido de un cliente, el ERP no manda un aviso al almacén: **crea la entrega** en la misma base de datos, y el almacén la ve porque mira la misma tabla. Cuando el almacén entrega, la factura puede salir de lo entregado, y cuando se factura, el asiento contable nace de la factura. Cada paso toma el **documento** anterior y lo transforma en el siguiente, con su número, su estado y su dueño.

Los números de los documentos llevan un prefijo que dice qué son: **PV** (pedido de venta), **ENT** (entrega), **FAC** (factura) y **PAG** (pago o cobro), seguido del año y de un consecutivo.

*Diagrama: **Un pedido pasa de mano en mano.** Cuatro documentos en fila, con sus números reales de Muebles del Roble: el pedido de venta PV/2026/0477 (tienda), la entrega ENT/2026/0476 (almacén), la factura FAC/2026/0478 y el cobro PAG/2026/0536 (finanzas). Las flechas entre ellos dicen la acción que hace nacer al siguiente: confirmar, entregar, facturar. Debajo, una sola base de datos en la que se guardan los cuatro, enlazados entre sí.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-4))

Los números de la figura son los del caso de Benjamín Escalante, un cliente que compró 10 sillas en octubre de 2026 (el pedido lo tomó Lorena Mora, vendedora de la tienda que dirige Abigail); el capítulo 3 lo sigue paso a paso. Lo que importa aquí es que el **mismo pedido** aparece, con distinto rostro, en la pantalla de cada departamento, y que ninguno tiene su propia copia. El segundo laboratorio recorre ese viaje.

> **Laboratorio interactivo: El viaje de un pedido**
>
> Elige un departamento (tienda, almacén, taller, compras, finanzas, gerencia) y mira qué documento recibe, qué hace con él, a quién se lo pasa y qué ve del pedido. Alterna entre «hojas sueltas» y «ERP» para comparar la misma tarea en los dos mundos.
>
> El recorrido sigue el pedido real de **Benjamín Escalante** en `erp-ejemplo` (PV/2026/0477, 10 sillas, 14-10-2026): el almacén tenía solo 7, el taller entregó 10 sillas terminadas el 17-10 y el resto salió el 19-10. Lo que cada departamento hace con las hojas es la descripción de cómo trabajaba Muebles del Roble antes de julio de 2026; lo del compras es el caso general (cuando el taller gasta madera), no de este pedido.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-lab-2

Esa base de datos no es mágica: es una **base de datos relacional** (*relational database*), la misma tecnología que usa casi cualquier sistema de negocio, con tablas enlazadas por identificadores. Cómo se diseñan esas tablas está en el curso [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/); aquí basta con saber que el pedido, la entrega y la factura son **filas** de tablas distintas que se apuntan entre sí.

## El mercado: SAP, Oracle, Microsoft, NetSuite, Odoo y ERPNext

Un ERP se compra, se alquila o se descarga, y casi todos los productos tienen una misma estructura de módulos con diferencias de tamaño, precio y manera de adaptarlos. Estos seis aparecen en el curso solo como **ejemplos del mercado**, junto a muchos otros:

| Producto | Fabricante | Modelo | Para quién se suele usar |
|---|---|---|---|
| SAP S/4HANA | SAP | propietario; nube o instalado en la empresa | grandes empresas y grupos multinacionales |
| Oracle (Fusion Cloud ERP, JD Edwards, PeopleSoft) | Oracle | propietario; nube o instalado | grandes y medianas |
| Microsoft Dynamics 365 (Business Central, Finance) | Microsoft | propietario; nube | medianas y grandes, sobre todo en el mundo Microsoft |
| NetSuite | Oracle | propietario; nube | medianas y en crecimiento |
| Odoo | Odoo S.A. | núcleo abierto (Community) y versión comercial (Enterprise); nube o propio | pequeñas y medianas |
| ERPNext | Frappe | abierto; nube propia o instalado | pequeñas y medianas |

Los precios y las versiones cambian cada año, por eso este curso no los cita: la fuente de verdad es la página de cada producto. A la fecha de este curso, Odoo documenta varias versiones activas y ERPNext publica sus versiones en GitHub. Para saber qué tan grande es cada uno, y qué cubre sin programar, hay un capítulo entero, el [15](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html).

> **En la práctica.** Casi todos estos productos cubren lo mismo (ventas, compras, inventario, contabilidad) y se diferencian por **cómo se adaptan** y **quién los sostiene**. SAP y Oracle se implantan con equipos especializados y se personalizan con herramientas propias. Dynamics 365 se integra con las demás herramientas de Microsoft. Odoo y ERPNext se pueden descargar y modificar porque su código es abierto, y por eso son buenos para aprender cómo funciona un ERP por dentro.

## Código abierto, licencia y nube: qué cambia

Hay dos preguntas independientes que a veces se mezclan: **quién puede ver y cambiar el código** y **dónde corre el sistema**.

- **Código abierto** (*open source*) quiere decir que el código se puede leer, y que una licencia dice qué se puede hacer con él. El núcleo de **Odoo Community** se publica bajo la licencia **LGPLv3** (*GNU Lesser General Public License*, licencia pública general menor de GNU), que permite usarlo y construir módulos propios; la versión **Enterprise** de Odoo agrega funciones con licencia comercial. **ERPNext** se publica bajo **GPLv3** (*GNU General Public License*), una licencia que obliga a publicar bajo la misma licencia lo que se derive del código que se distribuya. Para quien **programa**, lo abierto permite leer cómo funciona algo y hacerle cambios. Para quien **usa**, lo que cambia es el costo de licencia y quién puede ayudarle, no la calidad.
- **Nube** (*cloud*) o **SaaS** (*Software as a Service*, software como servicio) significa que el proveedor lo ejecuta en sus servidores y se paga una suscripción. Lo contrario es instalarlo en servidores propios (*on-premises*). Una empresa pequeña suele elegir la nube porque no tiene quien mantenga servidores; una con reglas estrictas sobre sus datos puede preferir instalarlo ella.

Las dos preguntas se combinan: hay ERP abierto en la nube (Odoo y ERPNext tienen servicio alojado) y ERP propietario instalado en servidores propios. Lo que **cambia para quien lo usa** son tres cosas concretas: cada cuánto se actualiza el sistema (en la nube lo decide el proveedor), cuánto se puede personalizar (más cerca del código, más libertad y más costo de mantenimiento, tema del capítulo 13) y dónde viven los datos de la empresa (tema de [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/)).

## Muebles del Roble y sus hojas de cálculo: el ejemplo del curso

**Muebles del Roble S.A.** es un fabricante ficticio de muebles de madera, fundado en 2009 por Teodoro, un carpintero. Tiene una tienda con sala de exhibición, un almacén, un taller con dos centros de trabajo (**Corte y armado** y **Lijado y barniz**), una cuadrilla que instala cocinas a domicilio y una tienda en línea. Factura en dólares (USD) con un impuesto al valor agregado (**IVA**) del 15 %, inventado para el curso. Las personas que la mueven son diez:

| Quién | Qué hace |
|---|---|
| Teodoro Arce | fundador y gerente general; decide comprar el ERP |
| Amalia Cifuentes | administración y finanzas: contabilidad, impuestos, cierre |
| Abigail Cordero | jefa de la tienda y de ventas |
| Yolanda Peralta | compradora |
| Casimiro Zúñiga | jefe del almacén |
| Fermín Maldonado | jefe del taller |
| Wilmer Bustamante | jefe de la cuadrilla de instalación |
| Fabiola Escobar | recursos humanos y nómina |
| Hernán Villalobos | administrador y desarrollador del ERP |
| Trinidad Ugalde | consultora funcional del socio implantador, Implanta Consultores |

Hasta el 30 de junio de 2026 todo vivía en hojas. El **miércoles 1 de julio de 2026** la empresa empezó a usar su ERP, con los saldos iniciales cargados al 30 de junio. El curso cuenta el sistema ya funcionando (capítulos 1 a 14) y el [capítulo 16](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html) reconstruye cómo se hizo la migración. Los datos de los capítulos llegan hasta el **lunes 30 de noviembre de 2026**.

Y hay algo que hace el curso distinto de uno que solo mire pantallas: **el ERP de Muebles del Roble existe**. Es `erp-ejemplo`, un ERP pequeño escrito en **Python** (un lenguaje de programación) y **SQLite** (una base de datos que vive en un solo archivo), cuya arquitectura imita la de Odoo: modelos que se heredan entre módulos, un **ORM** (*Object-Relational Mapping*, el traductor entre objetos de Python y tablas), permisos por registro. Corre en tu computadora, sin Docker y sin cuentas, y trae toda la historia de la empresa de julio a noviembre de 2026: 69 productos, 171 clientes, 15 proveedores, 697 pedidos de venta, 175 órdenes de compra y 48 órdenes de producción. Cada asiento y cada movimiento de inventario **nació de una operación**, no se escribió a mano: la simulación llamó a los mismos métodos que usarías tú (confirmar, entregar, facturar, cobrar). Por eso `erp-ejemplo` sirve para mirar un ERP por dentro. Las hojas viejas también están, en `hojas/`, para el «antes» (ventas, almacén y contabilidad de enero a junio, más la lista de clientes con duplicados y el catálogo con errores del capítulo 2).

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El código del proyecto está en `nucleo/` (el marco: ORM, módulos, permisos), `modulos/` (el negocio), `datos/` (los maestros y la simulación) y `api/`, `servicios/` e `integraciones/` (la **API**, *Application Programming Interface*, es la puerta por la que un programa le habla a otro; y los simuladores del fisco, el banco y la tienda en línea). El `README.md` del proyecto manda: si algún capítulo y él difieren, vale el README. En cada módulo, un archivo `__manifiesto__.py` dice de quién depende:

```
{
    "nombre": "ventas",
    "version": "1.0",
    "depende": ["inventario"],
    "seguridad": ["seguridad/acceso.csv", "seguridad/reglas.csv"],
    "vistas": ["vistas/pedido.xml"],
}
```

*Diagrama: **Las dependencias de los módulos de `erp-ejemplo`.** De izquierda a derecha: `base_roble` (sin dependencias), `producto`, `contabilidad` (que también depende de `base_roble`, flecha punteada), y de ella cuelgan `inventario`, `nomina` y las localizaciones `l10n_ejemplo` y `l10n_co_simple`. De `inventario` cuelgan `ventas` y `compras`; `manufactura` depende de las dos, y `proyectos` de `ventas` y `nomina`. `reportes` lee de cinco módulos por un colector (líneas punteadas) y por eso instalarlo trae diez.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html#01-diagrama-5))

### Práctica (en la terminal): Instala erp-ejemplo, crea la base de Muebles del Roble y lista sus módulos

Necesitas Python 3.11 o más nuevo. Descarga [`erp-ejemplo.zip`](https://aaramirez.github.io/sistemas-erp/erp-ejemplo.zip), descomprímelo y abre una terminal dentro de la carpeta `erp-ejemplo`. Primero el entorno virtual y los paquetes (`fastapi`, `uvicorn`, `httpx`, `pandas`, `pytest`; nada más):

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Después, con el entorno activado, crea la base (tarda unos diez segundos) y mira sus cifras y sus módulos:

```
python -m erp.iniciar
python -m erp.resumen
python -m erp.modulos
python -m cap01.dependencias manufactura
```

Para ver qué se instala solo, crea una base **vacía** aparte (en `vacia.db`) y pide solo un módulo:

```
# Windows (PowerShell)
$env:ERP_DB = "vacia.db"
python -m erp.instalar manufactura
python -m erp.modulos
Remove-Item Env:ERP_DB

# macOS y Linux
ERP_DB=vacia.db python -m erp.instalar manufactura
ERP_DB=vacia.db python -m erp.modulos
```

1. Con `erp.resumen`, anota cuántos productos, clientes y pedidos de venta tiene la base y cuánto vendió Muebles del Roble en octubre de 2026.
2. Con `erp.modulos`, anota qué módulos hay y de cuáles depende cada uno.
3. En la base vacía, pediste **un** módulo (`manufactura`). Mira la línea «Instalados ahora» y la segunda tabla.

**Qué observar:** al pedir `manufactura`, el sistema instaló siete módulos y no uno: `base_roble`, `producto`, `contabilidad`, `inventario`, `ventas`, `compras` y `manufactura`, en ese orden, porque cada uno necesita a los anteriores. Quedaron como «disponible» las localizaciones, la nómina, los proyectos y los reportes, que nadie pidió. En la base completa, `erp.resumen` muestra 69 productos, 171 clientes, 697 pedidos de venta y ventas de US$78.315,00 en octubre (sin impuesto, con un margen de 48,2 %). Si tus cifras difieren, el proyecto cambió: manda lo que imprime `erp.resumen`.

Las respuestas de la práctica y un pequeño programa para ver las dependencias de cualquier módulo están en `cap01/` (con su `README.md`).

Lo que te llevas: **un ERP no es un programa por departamento: es una base de datos compartida donde cada documento nace una vez y todos lo ven.**

### Pruébate

- **La hoja de ventas dice 143 sillas vendidas y la del almacén anota 135 salidas. ¿Cuál es la verdad?**
  Respuesta: Ninguna se puede dar por verdadera sin revisar: cada hoja la teclea una persona distinta y el dato vive copiado en varios sitios. Un ERP evita la pregunta porque la venta, la entrega y el asiento salen del mismo registro.
- **¿Por qué un ERP todavía se parece a una fábrica aunque lo use un hotel?**
  Respuesta: Porque nació en las fábricas con el MRP y el MRP II (planificar materiales y recursos) y fue sumando finanzas, compras, ventas y personas sobre la misma idea: documentos enlazados en una base común.
- **¿En qué se diferencia un ERP de un CRM?**
  Respuesta: El CRM conoce a la persona antes de la venta (prospectos, oportunidades, atención); el ERP lleva lo que sigue: el pedido, el inventario, la factura y el dinero. El pedido ganado pasa del CRM al ERP.
- **¿Qué dos preguntas distintas se mezclan al hablar de «ERP abierto» y «ERP en la nube»?**
  Respuesta: Quién puede ver y modificar el código (licencia) y dónde corre el sistema (servidores del proveedor o propios). Se combinan: hay abiertos en la nube y propietarios instalados en casa.
- **En `erp-ejemplo`, ¿qué módulos se instalan al pedir solo `manufactura`?**
  Respuesta: Siete: `base_roble`, `producto`, `contabilidad`, `inventario`, `ventas`, `compras` y `manufactura`, porque cada módulo declara de quién depende y el instalador pone primero las dependencias.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el ***copyleft*** y por qué la licencia **AGPL** lo extiende al software que se ofrece como servicio por internet, aunque nunca se entregue una copia?
   Pista: busca «AGPL network copyleft SaaS».
2. ¿Qué es un **sistema central** (*mainframe*) y por qué SAP R/2 se escribió para ellos?
   Pista: busca «SAP R/2 mainframe 1979».
3. ¿Qué es **cliente y servidor** y por qué el SAP R/3 de 1992 fue un cambio de arquitectura?
   Pista: busca «arquitectura cliente-servidor tres capas».
4. ¿Qué significa **multiinquilino** (*multi-tenant*) en un ERP en la nube?
   Pista: busca «multi-tenant SaaS architecture».
5. ¿Qué es **SQLite** y por qué sirve para un ejemplo, pero un ERP grande usa otra base de datos?
   Pista: busca «SQLite vs PostgreSQL».

### Para saber más

- [Enterprise resource planning (inglés)](https://en.wikipedia.org/wiki/Enterprise_resource_planning) · lectura
- [Material requirements planning (inglés)](https://en.wikipedia.org/wiki/Material_requirements_planning) · lectura
- [Documentación de Odoo](https://www.odoo.com/documentation/19.0/) · referencia
- [Documentación del marco Frappe, el de ERPNext (inglés)](https://docs.frappe.io/framework/user/en/api/rest) · referencia
- [Licencia de ERPNext (GPLv3)](https://raw.githubusercontent.com/frappe/erpnext/develop/license.txt) · referencia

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

---

# De la venta al cobro: cotización, pedido, entrega y factura

*Benjamín Escalante entra a la tienda de Muebles del Roble y pide diez sillas, pero el almacén solo tiene siete. En esa venta se ve todo el flujo del ERP: una cotización que se vuelve pedido, una entrega que nace sola, una factura que sigue a la entrega y un cobro que cierra la cuenta. Este capítulo la recorre documento por documento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html.

El 14 de octubre de 2026, Benjamín Escalante pidió diez sillas Roble en la tienda de Muebles del Roble; el almacén tenía siete. Con ese pedido, Lorena Mora, vendedora de la tienda que dirige Abigail Cordero, y Casimiro, el jefe del almacén, usaron en el **ERP** (*Enterprise Resource Planning*, el sistema único de la empresa del capítulo 1) cuatro documentos que se enlazan solos. Eso es el flujo **de la venta al cobro** (*order-to-cash*): lo que pasa desde que alguien acepta comprar hasta que el dinero entra a la caja.

## El pedido llega ganado: aquí empieza la cotización

Antes de la cotización hay una conversación: un prospecto, una visita, una oportunidad que se gana o se pierde. Eso es del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y se cuenta en el curso de CRM, en el capítulo [«Oportunidades, embudo y pronóstico»](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html) y en el de [«De la venta a la activación»](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html). Este capítulo empieza cuando el cliente ya dijo que sí y hay que convertir ese sí en documentos que muevan al almacén y a la contabilidad.

> **Imagínalo así.** La cadena de postas. Un relevo se gana pasando el testigo sin soltarlo: el pedido se lo pasa al almacén, el almacén a facturación y facturación a la caja. Cada corredor sabe exactamente quién le entregó el testigo y a quién se lo debe entregar. Los documentos de un ERP son los testigos, y cada uno lleva escrito de quién viene.

Cada número de documento lleva un prefijo que dice qué es: **PV** (pedido de venta), **ENT** (entrega), **FAC** (factura) y **PAG** (pago o cobro), seguido del año y un consecutivo. Con la **cadena de documentos** de una venta se ve así:

*Diagrama: **La cadena de documentos de una venta.** Un pedido de 10 sillas (PV/2026/0477) produce una entrega de 7 sillas (ENT/2026/0476), de la cual cuelga una entrega pendiente de 3 sillas (ENT/2026/0477); después, una factura por lo entregado (FAC/2026/0478, US$684,25) con su cobro (PAG/2026/0536), y una segunda factura (FAC/2026/0496, US$293,25) con su cobro (PAG/2026/0557). Cada documento nace del anterior y lleva su estado. Debajo, los asientos contables que dejan el costo, la factura y el cobro.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-1))

## Cotización, pedido de venta y la confirmación que lo cambia todo

En `erp-ejemplo`, la **cotización** (*quotation*) y el **pedido de venta** (*sales order*) son **el mismo documento** en dos momentos. Lorena crea el pedido en estado **borrador**: es una cotización. Se puede editar, mandar al cliente, cambiar el precio o las cantidades, y no toca nada fuera de sí misma: sin reserva, sin movimiento de inventario, sin asiento contable. El número ya existe desde que se crea, y no cambia al confirmarse (`PV/2026/0477`).

El pedido tiene tres cosas:

- **Cabecera**: cliente, fecha, fecha prometida de entrega, vendedor, canal (tienda, en línea, mayorista o **EDI**, *Electronic Data Interchange*: el cliente grande manda su pedido como archivo), empresa y política de facturación.
- **Líneas**: producto, cantidad, precio y el impuesto. Las de Benjamín son una: 10 × Silla Roble (`MUE-001`) a US$85,00, con **IVA** (impuesto al valor agregado) del 15 %: base 850,00, IVA 127,50 y total US$977,50.
- **Estado**: en qué punto de su vida está.

**Confirmar** es el verbo que lo cambia todo. Es el momento en que el pedido pasa de la oferta al compromiso: desde ahí no se edita más (si el cliente cambia de idea, se cancela o se corrige con un documento nuevo), y el ERP hace por su cuenta lo que antes hacía una persona con una hoja: **crea la entrega** y **reserva** lo que hay en el almacén. Nadie teclea la entrega. En otras empresas, y en Odoo, el efecto es el mismo con otros nombres: *confirm* en Odoo, *submit* en ERPNext.

*Esta sección tiene código; si no programas, lee la práctica al final del capítulo.* Esto es lo esencial de `confirmar` en `modulos/ventas/modelos.py` (resumido):

```
@publico
def confirmar(self):
    for p in self:
        if not p.lineas:
            raise ErrorValidacion("un pedido sin líneas no se confirma")
        if p.estado == "bloqueado":                              # quien vende no se salta el límite
            raise TransicionProhibida("no se puede confirmar un pedido bloqueado por crédito: lo libera el jefe de ventas")
        estados.comprobar(p, "confirmado", "confirmar")          # ¿el estado actual permite confirmar?
        motivo = p._motivo_de_bloqueo() if p.estado == "borrador" else ""   # ¿se pasa del límite de crédito?
        if motivo:
            estados.pasar(p, "bloqueado", "bloquear")
            continue
        p._confirmar_sin_credito()                                # crea la entrega y reserva el stock
```

El decorador `@publico` marca el método como un «botón» que también puede llamarse desde la API (el capítulo 11 lo explica). Cuatro decisiones están en esas líneas: un pedido sin líneas no se confirma; un pedido bloqueado por crédito no se confirma otra vez, solo lo libera `aprobar_credito`; el sistema pregunta si la transición es legal; y revisa el crédito antes de comprometer mercadería.

> **Laboratorio interactivo: De la cotización al último cobro**
>
> El caso real de Benjamín Escalante en nueve pasos: cotizar, confirmar, entregar 7 sillas, facturar 7, cobrar, recibir las sillas que faltaban, entregar 3, facturar 3 y cobrar. En cada paso pulsa un documento de la cinta para ver su estado, su asiento contable y cómo cambia el almacén.
>
> Es el caso real de **Benjamín Escalante** en `erp-ejemplo`: pedido **PV/2026/0477** del 14-10-2026, 10 sillas (`MUE-001`) a US$85,00 más IVA del 15 %, política de facturación «por lo entregado» y solo 7 sillas en el almacén. El costo de cada silla en esos días era de US$55,70. Los números de cada documento y de cada asiento son los que muestra `python -m erp.ver`. Un pedido tiene más estados (bloqueado, cancelado); aquí se muestra el camino feliz.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-lab-1

## Reservar inventario, entregar y facturar

La **reserva** (*reservation*) aparta mercadería del stock para un pedido concreto, sin sacarla todavía del almacén: nadie más puede venderla. Al confirmar, el almacén reservó 7 de las 10 sillas, porque solo había siete. Los principales estados de una entrega son tres (el modelo tiene además borrador y cancelado): **esperando** (falta mercadería), **listo** (todo reservado) y **hecho** (la mercadería salió). Con 7 reservadas de 10, la entrega queda «esperando».

Casimiro entrega lo que hay. Con las 7 sillas, el ERP:

1. mueve el inventario de `WH/Stock` a «Clientes»;
2. deja el primer **asiento contable**: el costo de lo entregado, 7 × US$55,70 = US$389,90, que sale de la cuenta 1410 Inventario de productos terminados y entra a 5105 Costo de ventas;
3. crea una **entrega pendiente** (*backorder*) por las 3 sillas que faltan, `ENT/2026/0477`, que queda esperando mercadería.

El 17 de octubre el taller fabrica 10 sillas y las lleva al almacén. Al entrar mercadería, el ERP revisa las entregas que esperaban: la pendiente reserva sola las 3 sillas y pasa a «lista». El 19 de octubre Casimiro la entrega. Total: **un pedido, dos entregas, dos facturas, dos cobros**.

Si el cliente devuelve mercadería, el flujo corre al revés: una **devolución** (*return*) mete las sillas de nuevo al stock y, si ya estaban facturadas, el ERP emite una **nota de crédito** (*credit note*) que reduce la deuda del cliente o se le reembolsa. En la base de ejemplo hay seis notas de crédito de ese tipo. El sistema no deja devolver más de lo que se entregó: «no se puede devolver 5 de Silla Roble: solo se entregaron 2».

El inventario a fondo (ubicaciones, lotes, costeo) está en el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html).

## Políticas de facturación: por lo pedido o por lo entregado

Cuando el almacén entregó 7 de 10, ¿qué se factura? Depende de la **política de facturación** del pedido. En `erp-ejemplo` hay tres:

- **Por lo entregado**: se factura lo que ya salió del almacén. Es la de casi todos los pedidos de Muebles del Roble (696 de 697).
- **Por lo pedido**: se factura todo al confirmar, aunque aún no se haya entregado. Sirve cuando el cliente paga anticipado o cuando hay un contrato.
- **Por hitos**: se factura por avance de un proyecto. Es el caso de la cocina instalada (capítulo 7).

Con «por lo entregado», Benjamín recibe una factura por 7 sillas el 14 de octubre: 7 × 85,00 = 595,00 más IVA de 89,25, es decir US$684,25. El 19 de octubre, al entregar las 3 restantes, el ERP factura lo entregado que no se había facturado: 255,00 más IVA de 38,25, US$293,25. Con «por lo pedido» habría una sola factura de US$977,50 desde el primer día, tres sillas facturadas que el cliente todavía no tenía.

*Diagrama: **La entrega parcial y las dos políticas de facturación.** Arriba, las 10 sillas se entregan en dos veces: 7 el 14-10 y 3 el 19-10. Con la política por lo entregado hay dos facturas (7 sillas por US$684,25 y 3 por US$293,25) y lo facturado nunca supera lo entregado. Con la política por lo pedido hay una sola factura de 10 sillas por US$977,50 el 14-10, y quedan 3 sillas facturadas sin entregar (US$293,25).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-3))

> **Laboratorio interactivo: Entrega parcial: 7 de 10**
>
> Mueve el deslizador de sillas entregadas, cambia entre «por lo pedido» y «por lo entregado» y mira, en tres cuadros, la entrega, la factura y el saldo. Marca si el cliente pagó la primera factura.
>
> Pedido de 10 sillas (`MUE-001`) a US$85,00 más IVA del 15 %, como el de Benjamín Escalante en `erp-ejemplo`: 7 sillas en el almacén al confirmar. El pedido real se facturó por lo entregado; la comparación con «por lo pedido» y la idea de mover el deslizador a otros valores (por ejemplo, 4 de 10) son ejercicios inventados para este laboratorio. Las cifras salen de la misma cuenta que hace el ERP: cantidad × 85,00, más 15 % de IVA.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-lab-2

*En otra empresa pasa lo mismo:* en un taller de reparaciones se factura por lo entregado cuando el equipo sale; en una consultora, por hitos del proyecto; en una suscripción, por lo pedido al inicio de cada periodo.

## Límite de crédito, condiciones de pago y bloqueos

La **condición de pago** (*payment terms*) dice cuándo debe pagar el cliente: contado, o a 15, 30 o 60 días. Si no es de contado, el cliente tiene un **límite de crédito** (*credit limit*): lo máximo que Muebles del Roble está dispuesta a dejar debiendo. Antes de confirmar, el ERP suma lo que ya debe (facturas con saldo, más pedidos confirmados sin facturar) y lo que pide ahora; si pasa del límite, el pedido no se confirma: queda **bloqueado**.

El caso de **Decoraciones Lumen** (30 días, límite de 3.500,00): el 6 de octubre pide 30 lámparas y 10 espejos por 1.656,00 (`PV/2026/0437`). Pero Lumen tiene dos facturas abiertas y vencidas: `FAC/2026/0001`, con saldo de 1.350,00 desde el 25 de junio, y `FAC/2026/0074`, con 1.242,00 desde el 15 de agosto. Deben 2.592,00, y 2.592,00 + 1.656,00 = 4.248,00 supera los 3.500,00. El sistema responde con su motivo:

```
supera el límite de crédito de Decoraciones Lumen: debe 2592.00 + este pedido 1656.00 > límite 3500.00; tiene 2 factura(s) vencida(s)
```

*Diagrama: **El bloqueo por crédito.** A la izquierda lo que Lumen ya debe (dos facturas vencidas, 2.592,00 en total); en el centro el pedido nuevo (PV/2026/0437, 1.656,00); a la derecha el límite de 3.500,00, que la suma de 4.248,00 supera. El pedido queda bloqueado. Abajo, dos salidas: la jefa de ventas aprueba el crédito, o Lumen paga sus facturas vencidas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-4))

Quien vende no se salta el límite: lo libera otra persona, con otro permiso. Abigail Cordero, la jefa de ventas (usuario `acordero`), usa **aprobar crédito**; la vendedora que lo intente recibe «solo el jefe de ventas puede aprobar un pedido bloqueado por crédito», y si solo vuelve a pulsar «Confirmar» sobre el pedido bloqueado recibe `TransicionProhibida: no se puede confirmar un pedido bloqueado por crédito: lo libera el jefe de ventas`. Eso es separación de funciones, que vuelve en las aprobaciones de compra (capítulo 4). Una venta de contado, o a un cliente sin límite, no pasa por este control. La cobranza del dinero vencido (cartas, intereses, conciliación del banco) es de finanzas y se estudia en el curso [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).

## Registrar el cobro y aplicarlo a la factura

El **cobro** (*payment received*) es el último documento de la cadena. Benjamín paga en la tienda el mismo día; el cobro `PAG/2026/0536` se aplica a la factura `FAC/2026/0478`: su asiento mueve el dinero de la cuenta 1205 Clientes a 1105 Caja y bancos, y la factura pasa de «confirmada» a «pagada». Un cobro **se aplica a una factura concreta**; así el ERP sabe cuánto debe el cliente factura por factura, y no solo en total. Si el cliente paga una parte, la factura queda con saldo, y el saldo se ve donde se necesite.

En la base de ejemplo, 712 facturas de cliente están pagadas y 15 siguen abiertas, entre ellas las dos de Lumen. Todo el cobro y la conciliación del banco son parte de Finanzas.

## La venta en tienda y en línea

Una venta no siempre entra por Lorena en la tienda. En `erp-ejemplo` el pedido de venta tiene un **canal**: tienda, en línea, mayorista o EDI. De los 697 pedidos de la base, 525 son de tienda, 132 de la tienda en línea y 40 mayoristas. Los tres canales llegan al **mismo documento**, reservan del **mismo almacén** y dejan el **mismo asiento**: por eso el inventario que ve la tienda es el que ve el comercio electrónico, sin copias.

*Diagrama: **Tres canales, un mismo inventario.** La tienda, la tienda en línea y el pedido mayorista llegan al mismo pedido de venta (con canal, referencia externa, vendedor y política de facturación), que reserva, entrega y contabiliza contra un solo inventario. La referencia externa es única por canal: un pedido en línea que llega dos veces no se duplica.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-5))

Para que un pedido en línea no se duplique cuando el sitio web reintenta el envío, el pedido guarda una **referencia externa** (el número que le puso el sitio), y la combinación canal más referencia es única. El **punto de venta** (**POS**, *point of sale*: caja, lector de códigos, cierre de turno) y la conexión con la tienda en línea se estudian a fondo en el curso [«Puntos de venta»](https://aaramirez.github.io/puntos-de-venta/temario.html); aquí basta con ver que ambos terminan creando un pedido de venta en el ERP.

## Los estados del pedido como máquina de estados

Un pedido solo puede estar en uno de cinco estados: **borrador** (cotización), **bloqueado** por crédito, **confirmado**, **cerrado** y **cancelado**. Y solo se pasa de uno a otro por caminos permitidos: eso es una **máquina de estados** (*state machine*).

*Diagrama: **Los estados del pedido de venta.** De borrador se puede ir a confirmado, a bloqueado (si se pasa del crédito) o a cancelado; de bloqueado, a confirmado (lo libera la jefa de ventas) o a cancelado; de confirmado, a cerrado (solo, cuando todo está entregado y facturado) o a cancelado. Cerrado y cancelado son finales. Cualquier otro camino lo rechaza el sistema con un mensaje en palabras del negocio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-diagrama-2))

Dos cosas importan. La primera: **cerrado** no se pide, el pedido **se cierra solo** cuando todo está entregado y facturado; lo hace el sistema al revisar, después de cada entrega y cada factura. La segunda: los caminos prohibidos **se rechazan en el modelo**, no en la pantalla, así que valen igual cuando el pedido llega por la importación o por la **API** (*Application Programming Interface*, la puerta por la que otros programas le hablan al ERP). Algunos mensajes reales:

| Intento | Mensaje del sistema |
|---|---|
| Facturar un pedido en borrador | `no se puede facturar un pedido en borrador` |
| Entregar un pedido cerrado | `no se puede entregar un pedido en cerrado` |
| Confirmar un pedido ya confirmado | `no se puede confirmar un pedido en confirmado` |
| Confirmar un pedido bloqueado por crédito | `no se puede confirmar un pedido bloqueado por crédito: lo libera el jefe de ventas` |
| Cancelar con entregas hechas | `no se puede cancelar un pedido con entregas hechas: se hace una devolución` |
| Facturar sin nada entregado | `no hay nada que facturar según la política «Por lo entregado»` |

> **Laboratorio interactivo: Transiciones prohibidas**
>
> Intenta lo que no debes (facturar un borrador, cancelar lo entregado, confirmar dos veces) y mira qué mensaje da el sistema, y si el pedido cambió. Marca el crédito pasado para ver el bloqueo, intenta confirmar otra vez el pedido bloqueado y cambia de usuario para liberarlo con «Aprobar crédito».
>
> Las transiciones y los mensajes de error son los de `erp-ejemplo` (módulo `ventas`, `nucleo/estados.py`), copiados tal cual; el número **PV/2026/0477** es el del pedido de Benjamín Escalante. Es una simplificación: el almacén entrega 7 sillas y luego 3, la factura es por lo entregado, y el nombre del pedido en el mensaje es «un pedido». No incluye devoluciones ni notas de crédito.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html#03-lab-3

### Práctica (en la terminal): Recorre una venta con entrega parcial

El programa `cap03/recorrer_venta.py` hace en `erp-ejemplo` lo que hizo Lorena con Benjamín: crea un pedido de 10 sillas, lo confirma, entrega 7, factura, cobra, entrega el resto y cierra. Cada persona usa su propio usuario. **Escribe en la base**: crea un cliente «Cliente de la práctica» y un pedido con fecha 1-12-2026, así que trabaja en una base aparte (`venta.db`, con la variable `ERP_DB`) para no cambiar las cifras de los demás capítulos. Necesitas el proyecto de la [primera práctica](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) con el entorno activado. El programa **no reproduce** el caso de las 7 de 10 sillas de Benjamín: su pedido nuevo nace con las 10 reservadas (entrega «lista») y la entrega parcial la decide el parámetro `--primera`.

```
# Windows (PowerShell)
$env:ERP_DB = "venta.db"
python -m erp.iniciar
python -m cap03.recorrer_venta
python -m cap03.recorrer_venta --politica pedido
python -m cap03.recorrer_venta --cantidad 12 --primera 5
python -m erp.ver ventas.pedido PV/2026/0477
Remove-Item Env:ERP_DB

# macOS y Linux
export ERP_DB=venta.db
python -m erp.iniciar
python -m cap03.recorrer_venta
python -m cap03.recorrer_venta --politica pedido
python -m cap03.recorrer_venta --cantidad 12 --primera 5
python -m erp.ver ventas.pedido PV/2026/0477
unset ERP_DB
```

1. Corre el primer comando y anota, por cada paso, qué documentos hay y en qué estado.
2. Repite con política «pedido» y mira la factura que sale en el paso 4.
3. Con el último comando mira el pedido real de Benjamín.

**Qué observar:** al confirmar (paso 2) **nace una entrega** sola, `ENT/…` en estado «listo», sin que nadie la teclee. Al entregar 7 de 10 (paso 3) aparece una segunda entrega, por 3, «pendiente de» la primera, y cada entrega hecha deja su asiento. Con la política «entregado» la primera factura es de 684,25 (7 sillas) y la segunda de 293,25; con «pedido», una sola de 977,50 (el costo y la entrega se mueven igual). Al final el pedido está en «cerrado»: lo cerró el sistema. Para volver a empezar, borra `venta.db`. Los números de documento dependen de la base: en una recién creada el primer pedido de la práctica es `PV/2026/0697`.

> **En la práctica.** Odoo llama a este flujo «ventas» (cotización, orden de venta, entrega, factura) y deja elegir en cada producto si se factura lo pedido o lo entregado; ERPNext lo organiza como una cadena de documentos (*Quotation*, *Sales Order*, *Delivery Note*, *Sales Invoice*, *Payment Entry*) que se crean uno a partir de otro; **SAP** S/4HANA (de la empresa alemana de software) lo describe como el flujo de documentos de ventas, que enlaza pedido, entrega y factura. En los tres, el principio es el de este capítulo: cada documento nace del anterior. Los nombres y los detalles cambian con la versión.

Lo que te llevas: **un proceso de negocio es una cadena de documentos enlazados; cada uno nace del anterior y lleva su estado.**

### Pruébate

- **¿Qué se crea solo cuando se confirma un pedido de venta, y qué no se crea?**
  Respuesta: Se crea la entrega y se reserva el stock; no se crea la factura ni ningún asiento contable, que nacen al entregar y al facturar.
- **Si el almacén entrega 7 de 10 sillas con política «por lo entregado», ¿de cuánto es la factura?**
  Respuesta: De 7 sillas: 595,00 más IVA de 89,25, es decir US$684,25. Las otras 3 se facturan cuando se entreguen.
- **¿Por qué Lumen no pudo confirmar su pedido de 1.656,00 si su límite es 3.500,00?**
  Respuesta: Porque ya debe 2.592,00 en dos facturas vencidas; 2.592,00 más 1.656,00 son 4.248,00, que supera el límite. Lo libera la jefa de ventas o se resuelve pagando.
- **¿Por qué `cerrado` no es un botón?**
  Respuesta: Porque el pedido se cierra solo cuando todo está entregado y facturado; si fuera un botón, alguien podría cerrar un pedido con mercadería sin entregar.
- **¿Por qué se rechaza cancelar un pedido con entregas hechas?**
  Respuesta: Porque la mercadería ya salió: cancelar borraría el pedido sin deshacer el movimiento de inventario ni el asiento. Lo correcto es una devolución, que sí deja rastro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una venta ***drop shipping*** y cómo cambiaría la cadena de documentos si el proveedor envía directo al cliente?
   Pista: busca «dropshipping order flow».
2. ¿Qué es una venta ***back-to-back*** y en qué se diferencia de vender desde el stock?
   Pista: busca «back-to-back order ERP».
3. ¿Qué es el **ATP** (*available to promise*) y cómo ayuda a prometer una fecha de entrega?
   Pista: busca «available to promise ATP».
4. ¿Qué son los **Incoterms** y qué dejan fijado en una venta a otro país, como las de Muebles del Roble Sur?
   Pista: busca «Incoterms 2020 explained».
5. ¿Qué es el **DSO** (*days sales outstanding*) y qué dice del flujo de venta a cobro?
   Pista: busca «days sales outstanding».

### Para saber más

- [Documentación de Odoo: ventas](https://www.odoo.com/documentation/19.0/applications/sales.html) · referencia
- [Documentación de ERPNext: ciclo de ventas (inglés)](https://docs.erpnext.com/docs/user/manual/en/selling) · referencia
- [«Puntos de venta», curso de esta biblioteca](https://aaramirez.github.io/puntos-de-venta/temario.html) · lectura
- [Máquina de estados finitos (Wikipedia)](https://en.wikipedia.org/wiki/Finite-state_machine) · lectura

---

# De la compra al pago: solicitud, orden, recepción y factura del proveedor

*Antes del ERP, una compra de Muebles del Roble existía tres veces: en lo que pedía Yolanda, en lo que anotaba Casimiro al recibir y en lo que Amalia registraba cuando llegaba la factura. Este capítulo sigue ese camino documento por documento: la solicitud que se aprueba, la orden que compromete, la mercancía que se recibe, la factura que tiene que coincidir y el pago que queda listo, con el reabastecimiento que pide solo lo que baja del mínimo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html.

Muebles del Roble fabrica con madera, tableros, herrajes y barniz que compra a quince proveedores, y cada mueble que sale por la puerta se llevó algo que alguien tuvo que pedir antes. En el capítulo anterior ([De la venta al cobro](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html)) el pedido de un cliente se volvió entrega, factura y cobro dentro del **ERP** (*Enterprise Resource Planning*, el sistema único de la empresa). Este capítulo es la cara contraria: **de la compra al pago** (*procure-to-pay*, P2P), la cadena que empieza cuando falta algo y termina cuando el proveedor cobra. Yolanda Peralta, la compradora, ya no depende de que el taller le avise que se acabó el tablero: el sistema lo sabe porque las existencias son suma de movimientos (lo mira el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html)) y la contabilidad se entera sin que nadie le pase una hoja.

Seguimos un caso real del proyecto `erp-ejemplo`: el **Tablero roble 18 mm** (`MAD-002`), la materia prima que más se gasta en el taller. Su compra del 3 de julio de 2026 pasa por todos los documentos: solicitud `SOL/2026/0009`, orden `OC/2026/0009`, recepción `REC/2026/0009`, factura `FP/2026/0005` y pago `PAG/2026/0180`. El prefijo de cada número dice qué documento es (`SOL` solicitud, `OC` orden de compra, `REC` recepción, `FP` factura del proveedor, `PAG` pago), seguido del año y un consecutivo.

> **Imagínalo así.** Piensa en el pedido del mercado de un restaurante. Un cocinero apunta en la pizarra que faltan tomates (la **solicitud**). El dueño mira la cuenta y dice «sí» o «no» (la **aprobación**). Alguien llama al mercadero y le encarga cinco cajas: desde ese momento hay un compromiso (la **orden**). Llega el camión y se cuentan las cajas contra la nota (la **recepción**). Más tarde llega la cuenta y se compara con lo encargado y con lo contado (la **factura** y sus tres papeles). Solo entonces se paga. Cada paso lo hace una persona distinta a propósito: si el mismo que pide aprueba, recibe y paga, nadie puede notar un error ni un fraude.

*En otra empresa pasa lo mismo:* una distribuidora repone mercancía por bodega con el mismo mínimo y máximo; un operador de internet pide equipos de cliente (la **ONT**, *Optical Network Terminal*, el aparato que convierte la fibra en red de casa) y cable cuando su almacén baja de un nivel; una clínica compra insumos con lote y vencimiento y los revisa al recibirlos; una constructora recibe materiales en la obra contra una orden. Los documentos tienen otros nombres, la cadena es la misma.

*Diagrama: **La cadena de la compra al pago.** Cinco documentos de izquierda a derecha, cada uno nace del anterior: la solicitud `SOL/2026/0009` (aprobada por Teodoro), la orden de compra `OC/2026/0009`, la recepción `REC/2026/0009` con su paso al stock, la factura del proveedor `FP/2026/0005` y el pago `PAG/2026/0180`. Debajo de cada uno están sus estados y el asiento que deja: la solicitud y la orden no dejan ninguno (son promesas), la recepción deja el inventario contra «Recepciones por facturar», la factura cierra esa cuenta puente y abre la deuda con el proveedor, y el pago la cancela contra el banco.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-1))

## La solicitud interna, la aprobación y la cotización a varios proveedores

Quien necesita algo no lo compra: lo **solicita**. La **solicitud de compra** (*purchase requisition*; en ERPNext se llama *Material Request*) es un documento interno con una línea por producto, su cantidad y un precio estimado. Separar pedir de comprar tiene una razón práctica: la solicitud puede salir del taller, de un conteo o de un cálculo automático, y antes de gastar dinero alguien con autoridad la mira.

La solicitud es una **máquina de estados** como el pedido de venta del capítulo anterior: nace en `borrador`, pasa a `pendiente` (de aprobación) cuando se envía, y de ahí a `aprobada` o `rechazada`; una aprobada puede `convertirse` en orden, y desde `borrador`, `pendiente` o `aprobada` se puede `cancelar`. Los estados finales (`rechazada`, `convertida`, `cancelada`) no se mueven. El ERP impide los saltos: no se aprueba un borrador ni se convierte una rechazada.

*Diagrama: **Los estados de una solicitud de compra.** De izquierda a derecha, `borrador`, `pendiente`, `aprobada` y `convertida`, unidos por las acciones «enviar», «aprobar» y «convertir en orden». Desde `pendiente` sale una rama a `rechazada`, y de los tres primeros estados salen flechas punteadas a `cancelada`. Debajo, la regla que decide quién aprueba: la primera que coincide con la categoría y el monto, por orden de secuencia (herramientas siempre el gerente; hasta 1.500, la jefa de administración; más de 1.500, el gerente).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-2))

En `erp-ejemplo` hay 175 solicitudes entre el 3 de julio y el 30 de noviembre. Casi todas (171) tienen `origen` «reabastecimiento»: las creó el planificador, no una persona. Tres son manuales (las herramientas de las que habla la sección de aprobaciones) y una la creó el **MRP** (*Material Requirements Planning*, planificación de las necesidades de materiales), el planificador de manufactura del [capítulo 6](https://aaramirez.github.io/sistemas-erp/06-manufactura-y-planificacion.html).

Cuando hay más de un proveedor que vende lo mismo, se les pide precio a todos: la **solicitud de cotización** (*request for quotation*, RFQ). Cada proveedor contesta con su **cotización** y el sistema las pone lado a lado. El Tablero roble 18 mm lo venden dos proveedores, con estas tarifas del proyecto:

| Proveedor | Precio | Plazo de entrega |
|---|---|---|
| Maderas del Sur | US$42,00 | 5 días |
| Maderas Cumbre | US$43,68 | 4 días |

El método `elegir_mejor` del proyecto marca como ganadora la cotización de **menor total** y descarta las demás; el módulo, en cambio, convierte la solicitud con la tarifa más barata de cada producto. Ninguno de los dos mira el plazo: un día menos de espera a US$1,68 más por tablero puede valer la pena en una semana de urgencia y no valerla en una tranquila, y esa es una decisión de Yolanda, no del sistema. Por eso el ERP **compara** y la persona **decide**. En los dos casos nace una orden por proveedor: si una solicitud mezcla productos de dos proveedores, salen dos órdenes.

Ni la solicitud ni la cotización dejan asiento contable: no se debe nada todavía.

## La orden de compra y el compromiso con el proveedor

La **orden de compra** (*purchase order*, PO) es el documento que obliga a la empresa con un proveedor: «te compro estas cantidades a estos precios para esta fecha». Es el centro de la cadena. La solicitud `SOL/2026/0009` pidió 152 tableros (el planificador calculó cuántos faltaban, como se ve más abajo) y, ya aprobada por Teodoro, se convirtió en la orden `OC/2026/0009`:

| Campo | Valor |
|---|---|
| Proveedor | Maderas del Sur |
| Fecha y fecha prevista | 3-07-2026 y 8-07-2026 (los 5 días de la tarifa) |
| Línea | 152 Tablero roble 18 mm × US$42,00 |
| Base | US$6.384,00 |
| **IVA** (impuesto al valor agregado) 15 % | US$957,60 |
| Total | US$7.341,60 |

La orden nace en `borrador`, con un número provisional, y **recibe su número definitivo al confirmarse**. Al confirmar ocurren tres cosas a la vez, como en la venta: el documento queda **bloqueado** (confirmada, ya no se edita: si algo cambia, se cancela o se hace otra), se le asigna el número `OC/2026/0009` y el ERP **crea solo la recepción**, `REC/2026/0009`, abierta y esperando. Quien trabaja en el almacén no teclea nada: ve que viene un camión.

Aquí aparece uno de los controles de **separación de funciones** (*segregation of duties*): el ERP no deja que confirme la orden quien aprobó la solicitud. En la práctica, Teodoro aprobó y Yolanda confirmó. Más adelante se ven los tres controles juntos.

El plazo de entrega tiene un efecto que se verá en el capítulo 6: la fecha prevista de cada orden abierta es una **recepción programada** que el MRP descuenta de lo que falta. Una fecha prevista mal puesta no es un detalle de la orden: es un error en el plan de producción.

## Recibir: cantidades, calidad y recepciones parciales

El camión llegó el 8 de julio. En el almacén, Casimiro Zúñiga abre `REC/2026/0009`, cuenta las cajas y **valida** la recepción por la cantidad que de verdad llegó. Al validar se mueve el inventario (la mercancía pasa de la ubicación virtual «Proveedores» a `WH/Entrada`, y el ERP programa el siguiente paso hacia `WH/Stock`: son las rutas de uno, dos o tres pasos del [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html)) y nace el asiento de la entrada, valorada al **precio de la orden**:

| Cuenta | Debe | Haber |
|---|---|---|
| 1405 Inventario de materias primas | 6.384,00 |  |
| 2210 Recepciones por facturar |  | 6.384,00 |

La cuenta `2210 Recepciones por facturar` es una **cuenta puente**: el inventario ya está en el almacén pero la factura del proveedor todavía no llegó, así que la empresa debe algo que aún no tiene comprobante. El saldo de esa cuenta es la lista de lo que se recibió y no se ha facturado, y se cierra cuando llega la factura (las partidas del debe y el haber se explican en [Finanzas](https://aaramirez.github.io/finanzas/temario.html)).

Rara vez llega todo de una vez. Un caso real del proyecto es el de los **12 tornillos** de la orden `OC/2026/0080` (los que el MRP sugirió comprar para las mesas del hotel, que se ven en el capítulo 6): llegaron 7 el 22 de septiembre y 5 el 28. Cuando se valida una recepción por menos de lo pedido, el ERP hace dos cosas: mueve **solo lo que llegó** y crea una **recepción pendiente** por lo que falta. La orden sigue `confirmada` hasta que se reciba y se facture todo.

La **calidad** se decide en la recepción, y el ERP ofrece dos herramientas. Una es la ruta de tres pasos (`Entrada`, `Control`, `Stock`): lo que llega espera en una ubicación de control hasta que alguien lo revise y lo pase al stock. La otra es un movimiento a la ubicación virtual de **Pérdidas** para lo que se rechaza. Cuando el defecto se descubre meses después, como el lote de bisagras de Herrajes Andinos, ya no sirve el control de la recepción: sirve la **trazabilidad por lote**, del [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html).

## La factura del proveedor y la conciliación de tres vías

Tres días después, el 11 de julio, llegó la factura de Maderas del Sur (la que el proveedor numeró `MAD-4002`) y Amalia Cifuentes la registró como `FP/2026/0005`, ligada a la orden. Al confirmarla nace su asiento, que **cierra la cuenta puente** y abre la deuda con el proveedor:

| Cuenta | Debe | Haber |
|---|---|---|
| 2210 Recepciones por facturar | 6.384,00 |  |
| 1355 IVA crédito fiscal | 957,60 |  |
| 2365 Retención por pagar |  | 127,68 |
| 2205 Proveedores |  | 7.213,92 |

El IVA de las compras (15 % en el país del ejemplo, un dato inventado para el curso) no es un costo: es un **crédito** que la empresa descuenta del IVA que cobra en sus ventas. La **retención** del 2 % (también inventada) es lo que la empresa le descuenta al proveedor y entrega al fisco por su cuenta: por eso a Maderas del Sur se le debe US$7.213,92 (7.341,60 menos 127,68) y no US$7.341,60. La factura electrónica y las cuentas por pagar se estudian a fondo en [Finanzas](https://aaramirez.github.io/finanzas/temario.html).

Lo importante para este capítulo es el control. Antes de aceptar la factura, el ERP compara **tres papeles** (la **conciliación de tres vías**, *three-way match*): lo **pedido** en la orden, lo **recibido** en el almacén y lo **facturado** por el proveedor. Si los tres dicen lo mismo, la factura pasa. Si no, algo está mal: el proveedor cobra de más, el almacén recibió menos o alguien escribió mal un precio.

*Diagrama: **La conciliación de tres vías.** Arriba, tres papeles lado a lado con el ejemplo de la práctica de abajo: la orden (100 chapas a US$9,00), la recepción (60 recibidas) y la factura del proveedor (la que llega). Debajo, las dos preguntas que hace el ERP en orden: ¿la cantidad facturada es mayor que lo recibido sin facturar, con una tolerancia del 2 %? Si sí, se rechaza. ¿El precio de la factura difiere del de la orden más de esa tolerancia? Si sí, se rechaza. Si no a las dos, se registra la factura, nace su asiento y se actualiza lo facturado de cada línea de la orden.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-3))

Un ejemplo con los números del proyecto. La orden compra 100 chapas de roble a US$9,00; llegan 60; el proveedor factura 100. La factura se rechaza porque ya se cobran 40 chapas que nadie ha visto. Después factura las 60 a US$9,90 y se rechaza otra vez, porque el precio cambió. Solo se acepta la factura de 60 a US$9,00. La **tolerancia** del 2 % evita rechazar por centavos de redondeo; no es una licencia para cobrar de más.

### Práctica (en la terminal): La conciliación de tres vías, paso a paso

Vas a comprar 100 chapas de roble con una recepción parcial, intentar facturar de más y a otro precio, y ver cómo el ERP lo impide. Necesitas el proyecto `erp-ejemplo` con su entorno virtual activado y la base creada con `python -m erp.iniciar` (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` explican la instalación). El programa usa el código del proyecto directamente y **no guarda nada**: tu `erp.db` queda igual.

```
python -m cap04.tres_vias
```

1. Lee el paso 1: la orden pide 100 y llegaron 60. La tabla de tres vías marca la línea como `falta facturar`.
2. Los pasos 2 y 3 son los rechazos: facturar 100 (de más) y facturar 60 a otro precio. Copia las dos frases de error.
3. En el paso 4, el asiento de la factura de lo recibido debe mostrar `2210 Recepciones por facturar` en el debe, y la retención del 2 % restada de lo que se le debe al proveedor.
4. El paso 5 recibe el resto y factura lo que falta: la orden pasa sola a `cerrada`.

**Qué observar:** la salida de ejemplo del paso 4 es base 540,00, IVA 81,00, retención 10,80 y total 621,00, con 610,20 en `2205 Proveedores`. Nadie escribió el asiento: lo dejó la factura. Y el control no está en una pantalla de aprobación sino dentro del método que registra la factura: es una regla del sistema, no un favor de la persona que mira.

## Reglas de reabastecimiento: mínimo y máximo, y compras que se crean solas

La mejor solicitud es la que nadie tiene que escribir. Una **regla de reabastecimiento** (*reordering rule*, en Odoo; en ERPNext el nivel de reorden de un artículo) dice dos números por producto: un **mínimo** y un **máximo**. Cuando lo que habrá baja del mínimo, el sistema pide lo necesario para llegar al máximo.

Lo que *habrá* no es lo que hay en el estante. El ERP lo calcula así:

`proyectado = existencias + lo que viene − lo que ya está comprometido`

Si no sumara lo que viene, pediría de nuevo cada día mientras llega el camión; si no restara lo comprometido, no vería la presión de los pedidos pendientes. La regla del Tablero roble 18 mm es mínimo 60 y máximo 200. El 3 de julio de 2026 el almacén tenía 120 de saldo inicial, el taller gastó 40 el día 2 y 32 el día 3: quedaron 48, menos que 60. El planificador pidió **200 − 48 = 152** tableros: la solicitud `SOL/2026/0009`. Nadie la escribió.

La solicitud siguiente, `SOL/2026/0015`, del 6 de julio, parece un error: ¿por qué pedir otros 152 si ya viene un camión con 152? La respuesta está en lo comprometido: el taller había abierto el 4 de julio dos órdenes de producción que necesitaban 152 tableros y no podían consumirlos hasta que llegara el camión; mientras esperaban, esos 152 estaban comprometidos. Proyectado: 48 + 152 − 152 = 48, otra vez bajo el mínimo. Es una consecuencia correcta de la regla, y una buena razón para que quien mira los mínimos entienda el cálculo antes de culpar al sistema.

El planificador sigue siempre el mismo camino, que la figura resume con el caso del 3 de julio:

*Diagrama: **Cómo decide el planificador.** Cinco pasos numerados con el Tablero roble 18 mm del 3 de julio. Uno: calcula lo proyectado (existencias más lo que viene menos lo comprometido: 48). Dos: pregunta si está bajo el mínimo de 60; sí lo está, y si no lo estuviera no pediría nada y esperaría la próxima corrida. Tres: pide hasta el máximo, 200 menos 48, es decir 152 tableros. Cuatro: crea la solicitud `SOL/2026/0009`. Cinco: la aprobación por monto (6.384 pasa de 1.500, así que le toca a Teodoro) y, aprobada, la orden de compra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-diagrama-4))

El planificador del proyecto corre los lunes, miércoles y viernes. Entre julio y noviembre creó 171 solicitudes de 28 reglas. Para el tablero fueron nueve, de 6.048 a 9.744 dólares, y **todas las aprobó Teodoro**: cuando se pide material por miles de dólares, cae del lado del gerente. Cómo elegir el mínimo y el máximo (el inventario de seguridad, el lote económico) es de la Investigación de operaciones: [«Modelos de inventario»](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html).

> **Laboratorio interactivo: Reabastecimiento automático**
>
> Vive el mes de julio de 2026 del Tablero roble 18 mm. Mueve el mínimo, el máximo y el plazo de entrega, y mira cuántas solicitudes crea el planificador, de qué cantidad y cuándo, y cómo sube y baja la existencia. Con los valores de la regla real (60, 200 y 5 días) aparecen las tres compras de julio: 152, 152 y 192 tableros.
>
> Es el Tablero roble 18 mm (`MAD-002`) en julio de 2026, con el consumo real del taller: salen 40 el 2, 32 el 3, 120 y 32 el 4 (son las dos órdenes de producción que el taller abre ese día; quedan esperando material y se consumen el 9), 32 el 23 y 40 y 120 el 25. Se parte de las 120 unidades del 30-06 y la compra es a US$42,00 el tablero. El planificador corre los lunes, miércoles y viernes, calcula *proyectado = existencia + por recibir − comprometido* y, si queda por debajo del mínimo, pide *máximo − proyectado*. Con la regla real reproduce las tres solicitudes de julio: SOL/2026/0009 (152, recibida el 8), SOL/2026/0015 (152, el 11) y SOL/2026/0036 (192; en los datos llegó el 3 de agosto, dos días tarde, y aquí el 1). La simulación es una versión simplificada: ordena las órdenes de producción por llegada y no consume una orden mientras no alcance para toda.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-lab-2

### Práctica (en la terminal): Una regla de reabastecimiento y el planificador

Vas a crear una regla de mínimo y máximo para un producto que no la tiene, correr el planificador y seguir la solicitud que nace hasta la orden de compra. El programa usa el código del proyecto, trabaja con la fecha de corte (30-11-2026) y **no guarda nada**: tu `erp.db` queda igual. Necesitas el entorno virtual activado.

```
python -m cap04.reabastecer MAD-009 --minimo 40 --maximo 100
python -m cap04.reabastecer MAD-012 --minimo 30 --maximo 70
```

1. En la primera corrida, mira las existencias del tablero de nogal (`MAD-009`), la solicitud que nace y quién tiene que aprobarla.
2. Fíjate en la línea donde Yolanda intenta aprobar su propia solicitud: el ERP la rechaza.
3. Compara con la segunda corrida (tablero de melamina, `MAD-012`): la cantidad es parecida, pero la solicitud la aprueba otra persona.

**Qué observar:** en la primera corrida el proyectado es 12 (el mínimo 40 no se cumple), así que se piden 88 tableros por US$5.104,00 y le toca a **Teodoro**, porque pasa de 1.500. En la segunda se piden 50 por US$1.300,00 y le toca a **Amalia**. La regla del mínimo y máximo no decide quién aprueba: eso lo decide el monto, como se ve en la sección siguiente. El planificador revisa todas las reglas activas, no solo la que creaste: si otra regla estuviera bajo su mínimo, también habría creado su solicitud.

## Flujos de aprobación por monto y separación de funciones

Una **regla de aprobación** responde una pregunta: ¿quién autoriza esta compra? En `erp-ejemplo` son tres, y el ERP aplica la **primera que coincide**, por orden de secuencia:

| Secuencia | Regla | Aprueba |
|---|---|---|
| 5 | Categoría «Herramientas y equipos»: siempre | Teodoro (gerente) |
| 10 | Monto hasta US$1.500 | Amalia (jefa de administración) |
| 20 | Monto de más de US$1.500 | Teodoro (gerente) |

Si ninguna regla cubre una solicitud, el ERP no la envía y dice cuál falta: es mejor un error claro que una compra sin dueño. De las 175 solicitudes, Amalia aprobó 155 y Teodoro 18; las dos restantes fueron una rechazada y una **trabada**.

Los tres casos manuales del proyecto muestran cómo se mueve una solicitud por la máquina de estados:

- `SOL/2026/0025`, dos lijadoras por US$360,00: aunque el monto es chico, es herramienta, y la aprueba Teodoro (se convierte en orden).
- `SOL/2026/0073`, un compresor de aire por US$640,00: Teodoro la **rechaza** con el motivo «Ya hay un compresor en el taller». El motivo queda escrito: es el valor de la regla.
- `SOL/2026/0169`, una sierra circular de banco por US$2.400,00, del 24 de noviembre: lleva días **pendiente** con Teodoro. Nadie la rechazó ni la aprobó. Esa es la solicitud trabada.

Una solicitud trabada no es un error del sistema: es un proceso que depende de una persona ocupada o de vacaciones. Los ERP resuelven esto con **delegación** (el aprobador designa a otro mientras falta), **escalamiento** (si pasan tres días, sube al jefe del aprobador) y **avisos por antigüedad** (un tablero de lo pendiente, con quién lo tiene). `erp-ejemplo` muestra el problema y no lo resuelve: la solicitud sigue pendiente, sin avisos, hasta que alguien la mire.

> **Laboratorio interactivo: Flujo de aprobación**
>
> Cinco solicitudes reales de Muebles del Roble esperan a su aprobador. Mueve el tope del monto, activa o desactiva la regla de herramientas y marca quién está ausente. Mira quién aprueba cada una, cuál se queda trabada y qué pasa si el tope baja tanto que todo cae del lado del gerente.
>
> Las cinco solicitudes son reales de `erp-ejemplo` (SOL/2026/0009, 0010, 0025, 0073 y 0169) con sus montos y productos. La solicitud 0073, el compresor de US$640,00, terminó **rechazada** en los datos y la 0169, la sierra de US$2.400,00, sigue **pendiente** desde el 24-11: el laboratorio solo calcula a quién le tocaría aprobar con las reglas que elijas, no reproduce lo que pasó. Las reglas de los datos son tres, evaluadas por secuencia: la 5 (herramientas, Teodoro), la 10 (hasta 1.500, Amalia) y la 20 (más de 1.500, Teodoro). El caso de la ausencia es inventado: el proyecto no modela vacaciones ni delegación.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html#04-lab-1

Las reglas de aprobación tienen un efecto que sorprende: **un tope invita a fraccionar**. Si todo lo que pasa de US$1.500 pide al gerente, es tentador partir una compra de US$3.000 en dos de US$1.500. Los controles reales suman por proveedor y por día, o aprueban por el total de la orden y no por la línea. El ejemplo no lo implementa y por eso conviene nombrarlo.

La **separación de funciones** es la otra mitad del control. En el proyecto hay tres controles, y todos son código, no costumbre (están en `modulos/compras/modelos.py`, resumidos):

```
# aprobar la solicitud
if s.solicitante_id.id == self.env.usuario_id and not self.env.es_super:
    raise AccesoDenegado("separación de funciones: quien pide una compra no la aprueba")

# convertir la solicitud en orden (convertir_en_ordenes)
if s.aprobada_por_id.id == self.env.usuario_id and not self.env.es_super:
    raise AccesoDenegado("separación de funciones: quien aprueba una solicitud no emite la orden de compra")

# confirmar la orden (confirmar)
if o.solicitud_id and o.solicitud_id.aprobada_por_id.id == self.env.usuario_id and not self.env.es_super:
    raise AccesoDenegado("separación de funciones: quien aprobó la solicitud no confirma la orden de compra")
```

*Esta sección tiene código; si no programas, lee las reglas en español: quien pide no aprueba, y quien aprueba no emite ni confirma la orden de compra.* Solo el superusuario `admin` se salta estos controles, y por eso su uso es una decisión del administrador (Hernán Villalobos), no de la compradora. Un ERP real suma más: quien recibe la mercancía no registra la factura, y quien registra la factura no autoriza el pago. Los permisos por grupo y por registro se explican en el [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html).

## Dejar el pago listo: la tesorería y el lote de pagos están en Finanzas

La cadena termina cuando el proveedor cobra. La factura `FP/2026/0005` vencía el 10 de agosto (30 días después del 11 de julio, la condición de pago del proveedor). Ese día se hizo el **pago** `PAG/2026/0180` por US$7.213,92, que se aplica a la factura (que pasa a `pagada`) y deja su asiento: el banco baja y la deuda con el proveedor se cancela.

| Cuenta | Debe | Haber |
|---|---|---|
| 2205 Proveedores | 7.213,92 |  |
| 1105 Caja y bancos |  | 7.213,92 |

Aquí termina el trabajo del módulo de compras: dejar la factura **conciliada, con su fecha de vencimiento y su saldo**, lista para pagarse. Qué facturas pagar primero, con qué flujo de caja, el archivo que se manda al banco y cómo se concilia el extracto con los pagos es de **Finanzas**: [«Facturación electrónica, cuentas por cobrar y cuentas por pagar»](https://aaramirez.github.io/finanzas/temario.html) (en preparación).

Al corte de noviembre, Muebles del Roble debe a sus proveedores US$37.448,90 (cuenta `2205`) y tiene US$3.129,52 de retenciones pendientes de entregar al fisco (cuenta `2365`). Dos cifras que nadie calculó en una hoja: salen de sumar los asientos que dejó cada factura de proveedor.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región pedía los equipos terminales a sus proveedores con correos que alguien escribía cuando el almacén «se veía vacío». A veces se pedía tarde y las instalaciones esperaban; a veces se pedía de más y el dinero dormía en cajas. Al fijar un mínimo y un máximo por equipo, con aprobación por monto y la conciliación de tres vías al recibir la factura, la compra dejó de depender de la memoria de una persona, y una factura de más se detectaba antes de pagarla, no en el cierre del mes.

> **En la práctica.** Los ERP del mercado siguen la misma cadena con otros nombres. **Odoo** (Community y Enterprise) tiene el módulo Compras: presupuesto o solicitud de cotización (*RFQ*), orden de compra, recepción en Inventario y factura del proveedor, con una política de control de facturas que elige si se factura por lo **pedido** o por lo **recibido**; las reglas de reabastecimiento de Odoo son las de mínimo y máximo (ver [la documentación](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.html)). **ERPNext** pasa de la solicitud de material (*Material Request*) a la solicitud de cotización, la cotización del proveedor, la orden de compra, la recepción y la factura de compra. **SAP S/4HANA** y **Microsoft Dynamics 365** agregan flujos de liberación por estrategia y verificación de facturas con *three-way match*. **En otra empresa:** una distribuidora usa los mismos documentos con miles de reglas de reposición, una por producto y bodega.

Lo que te llevas: **comprar bien es controlar tres papeles que deben decir lo mismo: lo pedido, lo recibido y lo facturado.**

### Pruébate

- **¿Por qué la solicitud y la orden de compra no dejan asiento, y la recepción sí?**
  Respuesta: Porque una solicitud y una orden son promesas: no cambian lo que la empresa tiene ni lo que debe. La recepción mueve mercancía de verdad, y por eso deja su asiento: inventario contra «Recepciones por facturar».
- **¿Para qué sirve la cuenta puente `2210 Recepciones por facturar`?**
  Respuesta: Para registrar lo que ya llegó al almacén y todavía no tiene factura: la deuda existe pero no hay comprobante. Se cierra cuando llega la factura del proveedor.
- **El tablero de Muebles del Roble tiene mínimo 60 y máximo 200, y el proyectado es 48. ¿Cuánto pide el planificador y por qué?**
  Respuesta: Pide 152 (200 menos 48): la cantidad necesaria para llevar lo proyectado hasta el máximo.
- **¿Por qué `SOL/2026/0015` pidió otros 152 tableros cuando el camión de la primera ya venía en camino?**
  Respuesta: Porque el taller tenía órdenes de producción abiertas que comprometían esos mismos 152 tableros: el proyectado (existencias más lo que viene menos lo comprometido) seguía en 48.
- **Una compra de US$1.200 en herramientas, ¿quién la aprueba, Amalia o Teodoro?**
  Respuesta: Teodoro: la regla de herramientas tiene secuencia 5 y se aplica primero que la de «hasta US$1.500».
- **¿Qué impide que Yolanda apruebe la solicitud que ella misma creó?**
  Respuesta: La separación de funciones: el método de aprobar rechaza al solicitante. Es una regla del sistema, no una costumbre.
- **El proveedor factura 100 unidades y solo llegaron 60. ¿Qué hace el ERP?**
  Respuesta: Rechaza la factura en la conciliación de tres vías, porque se cobra más de lo recibido sin facturar (con una tolerancia del 2 %).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *bullwhip effect* (efecto látigo) y por qué las reglas de mínimo y máximo pueden amplificarlo a lo largo de la cadena de suministro?
   Pista: busca «bullwhip effect Forrester».
2. ¿Qué diferencia hay entre una estrategia de liberación (*release strategy*) y un flujo de aprobación configurado con reglas simples, y para qué empresas conviene cada uno?
   Pista: busca «SAP release strategy purchase requisition».
3. ¿Qué es la matriz de segregación de funciones (*segregation of duties*, SoD) y cómo la usan los auditores?
   Pista: busca «segregation of duties matrix ERP».
4. ¿Qué es el análisis **ABC** de inventario (clasificar los productos en tres grupos, A, B y C, según su peso en el valor) y cómo se usa para decidir en qué productos conviene un mínimo y un máximo cuidadosos?
   Pista: busca «ABC analysis inventory».
5. ¿Qué es la **ERS** (*evaluated receipt settlement*) y en qué se diferencia de la conciliación de tres vías?
   Pista: busca «evaluated receipt settlement ERS».

### Para saber más

- [Compras de Odoo 19: control de facturas del proveedor (inglés)](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/control_bills.html) · referencia
- [Reglas de reabastecimiento de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.html) · referencia
- [El módulo de compras de ERPNext (inglés)](https://docs.erpnext.com/docs/user/manual/en/buying) · referencia
- [«Modelos de inventario», curso de Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) · lectura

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

---

# Proyectos y servicios: tareas, horas y facturación por avance

*Cuando Muebles del Roble vende una cocina, el mueble sale del almacén, pero la instalación es trabajo de la cuadrilla de Wilmer durante semanas. Este capítulo muestra cómo el ERP lleva ese trabajo como un proyecto: las horas que se registran, los materiales que se gastan, lo presupuestado contra lo real y las tres maneras de convertir el avance en factura.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html.

Los capítulos anteriores vendían cosas: sillas, mesas, tableros. Pero en Muebles del Roble hay un cliente, Facundo Peñaloza, que compró una cocina integral y además contrató su instalación a domicilio. El mueble es una caja que sale del almacén en una entrega. La instalación no: son semanas de trabajo de Wilmer Bustamante y su cuadrilla, con medidas, desmontaje de la cocina vieja, gabinetes y remates, y nadie sabe exactamente cuánto va a costar hasta que termina. Este capítulo cuenta cómo un **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa) lleva ese tipo de venta con el módulo de **proyectos** (*projects*).

El caso es el proyecto `PRY/2026/0002` de la base del curso: contrato de 1.400,00 sin impuesto, 100 horas y 150,00 de materiales presupuestados, y un cierre con 113 horas y 161,50 de materiales. Lo acompaña el de **Constructora Altamira** (`PRY/2026/0001`), que encargó 12 cocinas y las paga por hitos. Si no sabes cómo se instala el proyecto del curso, el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) lo explica.

## Vender horas y no cajas: en qué se parece y en qué no un proyecto a un pedido

> **Imagínalo así.** Piensa en la diferencia entre comprar una silla en una tienda y contratar a un plomero. La silla tiene precio de etiqueta, está en un estante y sabes lo que costó cuando la compraste. Al plomero lo llamas, trabaja unas horas, usa tubos y llaves que no sabías que iba a necesitar, y la cuenta se arma al final con lo que de verdad hizo. En el segundo caso el producto es el tiempo de una persona, y el costo se descubre mientras pasa.

Un **pedido de venta** (*sales order*) y un proyecto comparten lo esencial: los dos terminan en una factura y en un asiento, y los dos tienen un cliente y un estado. La diferencia está en **de dónde sale el costo**. En un pedido, el costo ya existe antes de vender: las sillas están en el almacén y cada una vale 55,70 por el costeo estándar (el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html) lo explica). En un proyecto, el costo es el tiempo de la gente y los materiales que se van gastando, y crece cada día hasta que se cierra.

*Diagrama: **Cosas contra trabajo.** Dos columnas, el pedido de venta y el proyecto, comparadas en cuatro filas. Qué se vende: 10 sillas a 85,00 contra instalar una cocina por 1.400,00. De dónde sale el costo: del inventario (55,70 por silla) contra el tiempo de la cuadrilla y los materiales. Cuándo se conoce el costo: al entregar, porque ya estaba en el estante, contra mientras se trabaja. Qué dispara la factura: lo entregado o lo pedido contra el avance, un hito o las horas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-1))

En la práctica los dos conviven: Facundo compró la cocina con un pedido (`PV/2026/0468`, 1.250,00 sin impuesto) y la instalación con un proyecto (`PRY/2026/0002`, 1.400,00). Son dos documentos enlazados, porque el proyecto guarda su `pedido_id`. Y hay un caso intermedio, el de Constructora Altamira: el pedido `PV/2026/0369` vende 12 cocinas por 15.000,00 sin impuesto con política de facturación «por hitos», y es el **proyecto** el que decide cuándo se factura cada parte.

*En otra empresa pasa lo mismo:* una consultora vende horas de analistas; una constructora, obras por etapas; una clínica, tratamientos de varias sesiones; un operador de internet, la instalación de un cliente corporativo. Todos usan el mismo patrón: un proyecto con tareas, horas registradas y facturas que salen del avance.

## Proyecto, tareas, etapas y partes de horas

*Esta sección tiene código; si no programas, lee el primer párrafo y la tabla, y salta al laboratorio.* En `erp-ejemplo`, el módulo `proyectos` depende de `ventas` (para el pedido y la factura) y de `nomina` (para saber cuánto cuesta cada hora de cada persona). Su modelo es pequeño y se parece al de cualquier ERP:

*Diagrama: **El modelo de datos de un proyecto.** En el centro, `proyectos.proyecto`, con número, cliente, modo de facturación, monto del contrato y presupuestos. Arriba, el pedido de venta relacionado, opcional. A la izquierda, sus tareas (con horas previstas, peso y etapa) y sus hitos (con porcentaje, monto y estado). A la derecha, los partes de horas (empleado, horas y costo por hora) y los materiales (producto, cantidad, costo y el traslado de inventario del que salieron). Abajo, las facturas del proyecto, que son facturas de contabilidad con el campo `proyecto_id`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-2))

- **Proyecto** (*project*): el contrato. Guarda al cliente, el monto, el presupuesto de horas y de materiales y el **modo de facturación**. Su **máquina de estados** (*state machine*: la lista de estados y de pasos permitidos entre ellos) es corta: planificado, en curso, terminado o cancelado.
- **Tarea** (*task*): un pedazo de trabajo con sus horas previstas, su **peso** en el avance y su etapa (por hacer, en curso, hecha). Las tareas de Facundo son cuatro: medidas y diseño (12 horas), desmontaje de la cocina vieja (16), instalación de gabinetes (40, con peso 3) y conexiones y remates (32, con peso 2).
- **Parte de horas** (*timesheet*): quién trabajó, cuántas horas, qué día y en qué tarea. Es el documento más repetido del módulo: el proyecto de Facundo tiene 16.
- **Hito** (*milestone*): un punto del contrato al que se le asigna un porcentaje del precio y que se factura cuando se cumple. Más abajo se ve cómo se usa.

Lo interesante del parte de horas es el **costo de la hora**. No lo escribe quien registra: sale del empleado. En `modulos/nomina/modelos.py`:

```
def costo_hora(self):
    """Salario, aporte patronal y provisión por hora: sirve para imputar horas a proyectos."""
    return round(self.salario / HORAS_MES * 1.1617, 2)      # HORAS_MES = 240 (inventado); 1,1617 = 1 + 12 % + 4,17 %
```

Así, una hora de Wilmer (salario de 1.350,00) cuesta 6,53 y una de un instalador de la cuadrilla (880,00), 4,26. Cuando el parte se crea, copia ese costo y lo congela: si el salario sube el mes que viene, las horas ya registradas no cambian. Esa copia es una regla general de los ERP para todo lo que se imputa: el valor se fija en el momento, no se recalcula.

Tres detalles que conviene saber antes del laboratorio. Primero, **las horas no dejan asiento contable**: el gasto de personal ya está en la nómina ([capítulo 8](https://aaramirez.github.io/sistemas-erp/08-recursos-humanos-y-nomina.html)); el parte solo reparte ese costo entre proyectos, para saber cuánto cuesta cada uno. Segundo, **los materiales sí dejan asiento**: se sacan del almacén hacia una ubicación virtual «Proyectos» (un traslado de inventario, `CPY/2026/0016` por ejemplo) y su costo va a la cuenta `5410 Costo de proyectos` contra `1405 Inventario de materias primas`. Tercero, los derechos son por grupo: Wilmer, del grupo `proyectos`, puede crear proyectos y partes; contabilidad y los jefes de ventas y del almacén los ven sin modificarlos. Y las tareas, los partes de horas, los materiales y los hitos siguen la empresa del proyecto mediante reglas por registro: quien no ve el proyecto no ve nada de lo que cuelga de él (el [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) lo explica).

## Presupuesto contra real: horas, materiales y gastos imputados al proyecto

Un **presupuesto** (*budget*) es una promesa que se hace antes de empezar: «esta cocina nos va a llevar 100 horas y 150,00 de materiales». Lo real es lo que los partes y los traslados van sumando. El ERP los compara en todo momento, y esa comparación es la razón de ser del módulo.

> **Laboratorio interactivo: La instalación de una cocina**
>
> Recorre día por día el proyecto de la cocina de Facundo Peñaloza, con sus 16 partes de horas, sus seis salidas de material (en dos tandas, el 20 de octubre y el 3 de noviembre) y sus tres facturas. En cada día mira el avance por tareas contra el avance facturado, las horas y los materiales contra el presupuesto, el costo real y el margen. Mueve el contrato para ver qué precio habría dado un margen distinto.
>
> Son las 16 partes de horas, las seis salidas de material (en dos tandas, el 20-10 y el 3-11) y las tres facturas por avance del proyecto **PRY/2026/0002** de la base del curso (corte del 30-11-2026). Lo único que cambia aquí es el contrato: el deslizador reescribe el monto del contrato (el real es 1.400,00) para que veas cómo se mueve el margen. El costo por hora de cada persona sale de su salario (Wilmer 6,53; los tres miembros de la cuadrilla que acompañan, entre 4,16 y 4,26). Las fechas son de 2026 (día-mes).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-lab-1

Al final del proyecto de Facundo, los números son estos:

| Concepto | Presupuesto | Real | Desvío |
|---|---|---|---|
| Horas | 100 | 113 | +13 % |
| Materiales (USD) | 150,00 | 161,50 | +7,7 % |
| Costo de las horas (USD) |  | 572,35 |  |
| Costo real (horas + materiales, USD) |  | 733,85 |  |
| Facturado sin impuesto (USD) | 1.400,00 | 1.400,00 |  |
| Margen (USD) |  | 666,15 | 47,6 % de lo facturado |

*Diagrama: **Presupuesto contra real de la cocina de Facundo.** A la izquierda, horas por tarea, previsto contra real: medidas y diseño 12 contra 12, desmontaje 16 contra 24, gabinetes 40 contra 47, conexiones 32 contra 30. A la derecha, los totales: 100 horas previstas contra 113 reales (+13 %), materiales de 150,00 contra 161,50 (+7,7 %), y el costo real de 733,85 contra los 1.400,00 facturados, con margen de 666,15.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-3))

La tabla por tarea cuenta algo que el total esconde: el desvío no fue parejo. El desmontaje de la cocina vieja llevó 8 horas más de lo previsto y los gabinetes, 7; las conexiones ahorraron 2. Un proyecto que se pasa de horas casi nunca se pasa en todas las tareas, y el ERP deja ver cuál fue, para que la próxima cotización de un desmontaje sea más realista.

Hay un efecto que el laboratorio muestra con claridad: **el avance por tareas y el avance facturado no son lo mismo**. Con los pesos de Facundo (1, 1, 3 y 2, suman 7), terminar la primera tarea es el 14,3 % del avance; sin embargo, el 16 de octubre se facturó el 30 %. No es un descuido: es el primer cobro pactado en el contrato (30, 70 y 100 %), y va por delante del trabajo hecho. El 70 % del 5 de noviembre, en cambio, casi coincide con el avance por tareas: 5 de 7 por peso son el 71,4 %. El módulo no obliga a que los dos avances coincidan: quien factura decide el porcentaje, y por eso el contrato debe decir en qué punto se cobra cada parte. Cuando el cobro pactado va muy por delante del trabajo, se está facturando por adelantado algo que todavía no se ha hecho, y hay que poder justificarlo.

*Esta sección tiene código; si no programas, salta a la tabla siguiente.* Presupuesto contra real es una función de unas pocas líneas:

```
def presupuesto_contra_real(self):
    """Lo presupuestado contra lo real, en horas y en materiales."""
    return {"horas": (self.presupuesto_horas, self.horas_reales, round(100 * (self.horas_reales / self.presupuesto_horas - 1), 1)),
            "materiales": (self.presupuesto_materiales, self.costo_materiales, ...)}
```

Todo lo demás (`horas_reales`, `costo_horas`, `costo_materiales`, `costo_real`, `facturado`, `margen`) son **campos calculados** (*computed fields*): no se guardan, se suman al consultarlos a partir de los partes, los materiales y las facturas. Es la misma idea del inventario que se calcula sumando movimientos: lo que se puede derivar no se duplica.

## Facturar por hitos, por avance o por horas consumidas

El mismo trabajo se puede cobrar de tres maneras, y elegir una es una decisión de contrato, no del sistema:

| Modo | Qué se factura | Quién carga con un imprevisto | Ejemplo del curso |
|---|---|---|---|
| **Por hitos** (*milestones*) | un porcentaje del contrato cuando se cumple cada hito | la empresa: el monto no cambia | Constructora Altamira: 30 % de anticipo, 40 % a la mitad, 30 % a la entrega |
| **Por avance** (*progress billing*) | la diferencia entre el avance acumulado y lo ya facturado | la empresa: el monto del contrato es fijo | Facundo: 30 %, 70 % y 100 % |
| **Por horas** (*time and materials*) | las horas de los partes aún sin facturar, a una tarifa | el cliente: paga cada hora trabajada | dos proyectos de la cuadrilla, con tarifas de 12,00 y 11,00 por hora |

*Diagrama: **Tres formas de facturar la misma cocina.** Tres líneas de tiempo del 12 de octubre al 20 de noviembre de 2026, con contrato de 1.400,00. Por hitos: 420,00, 560,00 y 420,00 el 12 de octubre, el 5 y el 20 de noviembre. Por avance, como ocurrió: 420,00 el 16 de octubre, 560,00 el 5 de noviembre y 420,00 el 20. Por horas, con una tarifa de ejemplo de 12,00 y una factura cada 14 días: 432,00, 564,00 y 360,00, en total 1.356,00 por las 113 horas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-4))

*Esta sección tiene código; si no programas, lee la tabla y salta al laboratorio.* Cada modo es un método del proyecto, y los tres terminan llamando a la misma función `_facturar`, que arma una factura de cliente y la confirma, con su asiento. El de avance tiene una sola idea:

```
@publico
def facturar_avance(self, porcentaje_acumulado):
    """Por avance: se factura la diferencia entre el avance acumulado y lo ya facturado."""
    p = self.uno()                              # el proyecto sobre el que se llamó
    delta = porcentaje_acumulado - p.avance_facturado
    if delta <= 0:
        raise ErrorERP(f"{p.numero}: el avance {porcentaje_acumulado:g} % no supera el ya facturado")
    f = p._facturar(f"...: avance del {p.avance_facturado:g} % al {porcentaje_acumulado:g} %", p.monto_contrato * delta / 100, "SRV-INST")
```

Fíjate en el error: no se puede facturar el 60 % si ya se facturó el 70 %. El ERP se protege solo de un error muy común, el de cobrar dos veces el mismo tramo. Y un proyecto por hitos no puede facturarse por avance: `facturar_hito` rechaza un proyecto cuyo modo es otro.

> **Laboratorio interactivo: Tres formas de facturar el mismo proyecto**
>
> Elige por hitos, por avance o por horas para la cocina de Facundo y mira, en una línea de tiempo, cuándo entra el dinero contra cuándo se gasta. Mueve la tarifa por hora, la frecuencia con que se factura y las horas de más por imprevistos, y mira quién paga lo imprevisto en cada modo.
>
> Es la cocina de Facundo Peñaloza (**PRY/2026/0002**, contrato de 1.400,00 sin impuesto, 113 horas y 161,50 de materiales entre el 12-10 y el 20-11 de 2026). «Por avance» es lo que pasó de verdad; «por hitos» y «por horas» son lo que habría pasado con otro contrato, y la tarifa por hora (12,00, la del proyecto PRY/2026/0007) y la frecuencia son de ejemplo. Se cobra el mismo día de cada factura, como en la simulación. El costo ignora cuándo se paga el sueldo: se cuenta el día que se trabaja.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-lab-2

Cada factura de proyecto es una factura de cliente normal: lleva el servicio como producto (`SRV-INST` o `SRV-HITO`), el **IVA** (impuesto al valor agregado) del 15 % y la cuenta `4140 Ventas de servicios`. Las de Facundo, por ejemplo: `FAC/2026/0486` por 420,00 más 63,00 de IVA, con un asiento de 483,00 contra clientes. Después sigue el camino de toda factura: viaja al fisco ([capítulo 9](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html)) y se cobra.

*Diagrama: **De la hora al dinero en un proyecto.** Cinco participantes arriba, cada uno con su línea de vida: la cuadrilla, el proyecto `PRY/2026/0002`, el almacén, la contabilidad y el cliente. Las flechas numeradas se leen de arriba hacia abajo. 1: la cuadrilla registra un parte de horas (8 horas de Wilmer a 6,53 son 52,24 de costo, sin asiento). 2: el proyecto imputa material del almacén, con su traslado y su asiento de costo de proyectos contra inventario. 3: una tarea se cierra y sube el avance por tareas. 4: el proyecto pide facturar el 30 %: 420,00 más 63,00 de IVA. 5: la contabilidad emite la factura (y la manda al fisco) con su asiento. 6: el cliente paga 483,00 y el cobro se asienta contra clientes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html#07-diagrama-5))

### Práctica (en la terminal): Crea un proyecto, registra sus horas y factúralo

Vas a correr, con el proyecto `erp-ejemplo`, la misma secuencia que sigue la simulación: crear un proyecto por avance con tres tareas, registrar horas de la cuadrilla, sacar materiales del almacén y facturar el 40 % y el 100 %. Necesitas el proyecto instalado, como explica el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html). Abre una terminal en la raíz de `erp-ejemplo`, con el entorno virtual activado. La práctica **escribe en la base**: agrega un proyecto, dos facturas, partes de horas y salidas de material. Por eso la corres sobre una base aparte, `proyecto.db`, que crea el primer comando (unos 10 segundos), y tu `erp.db` con las cifras del curso queda intacta. Las horas, el contrato y el presupuesto son de ejemplo: los inventa el archivo `cap07/proyecto_nuevo.py`.

```
# Windows (PowerShell)
$env:ERP_DB = "proyecto.db"
python -m erp.iniciar
python -m cap07.proyecto_nuevo
python -m erp.ver proyectos.proyecto PRY/2026/0012
python -m erp.ver contabilidad.factura FAC/2026/0727
python -m cap07.proyecto_nuevo --contrato 2000
Remove-Item Env:ERP_DB

# macOS y Linux
export ERP_DB=proyecto.db
python -m erp.iniciar
python -m cap07.proyecto_nuevo
python -m erp.ver proyectos.proyecto PRY/2026/0012
python -m erp.ver contabilidad.factura FAC/2026/0727
python -m cap07.proyecto_nuevo --contrato 2000
unset ERP_DB
```

Los números `PRY/2026/0012` y `FAC/2026/0727` valen **en una base recién creada** (trae once proyectos y 727 facturas de cliente): si corres el script una segunda vez sobre la misma base, el proyecto y las facturas nuevas llevan los números siguientes. `erp.ver` muestra cada documento completo, con sus tareas, partes, materiales y líneas.

1. Compara el resumen que imprimió el script con la tabla de este capítulo: horas presupuestadas contra reales, materiales y margen.
2. Mira la descripción de cada línea de factura: dice «avance del 0 % al 40 %» y «del 40 % al 100 %». Busca en `facturar_avance` de `modulos/proyectos/modelos.py` qué variable las arma.
3. Abre las líneas del asiento de cada factura y compáralas con las de `FAC/2026/0486`.
4. Compara la última corrida del bloque, con `--contrato 2000`, con la primera: qué cambia (el costo no; la factura y el margen, sí). Queda en `proyecto.db`: puedes borrar ese archivo cuando termines.

**Qué observar:** de dónde sale cada línea de la factura. El importe no lo escribió nadie: es el porcentaje que cambió multiplicado por el monto del contrato. La descripción sale del avance anterior y del nuevo. El producto, de un servicio configurado en los datos. Y el asiento, de la categoría de ese servicio (`4140`) y del impuesto, no del proyecto. Observa también que al confirmar las facturas el IVA suma 15 % y el total de la primera es 552,00 (480,00 + 72,00).

## Servicio técnico en campo: órdenes de trabajo, técnicos y repuestos

Un proyecto sirve para trabajos que tienen principio y fin y que se presupuestan: una cocina, una obra, una consultoría. El **servicio técnico en campo** (*field service*) es otra cosa: muchas visitas cortas e independientes, cada una con un técnico, una dirección, un horario y a veces un repuesto. En un ERP grande, se resuelve con **órdenes de trabajo** (*work orders*) que se agendan, se asignan a un técnico, consumen repuestos del almacén y terminan en una factura o en una garantía.

`erp-ejemplo` no trae un módulo de órdenes de trabajo: la cuadrilla de Wilmer lleva todo con proyectos. Es una elección honesta, porque cada instalación de cocina es un proyecto de pocas semanas. Si Muebles del Roble tuviera una flota de técnicos haciendo visitas de una hora, ese módulo se agregaría con las herramientas del [capítulo 12](https://aaramirez.github.io/sistemas-erp/12-construir-un-modulo.html), que construye justo un módulo de garantías. Los ERP del mercado traen la aplicación hecha: Odoo la llama [Field Service](https://www.odoo.com/documentation/19.0/applications/services/field_service.html) y se apoya en proyectos y partes de horas, con la visita como tarea.

Dos vecinos conviene no confundir con esto. El **servicio al cliente**, que es el que recibe la llamada y abre el caso («mi cocina no cierra bien»), es del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes): el [capítulo 9 del curso de CRM](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html) lo desarrolla. Y el funcionamiento completo de una orden en campo, con despacho, citas y rutas, está en el curso de [«Gestión de servicio en campo»](https://aaramirez.github.io/gestion-de-servicio-en-campo/02-tipos-de-orden.html). El ERP pone lo que le toca: el costo de las horas y los repuestos, y la factura.

## Contratos recurrentes y suscripciones como módulo del ERP

Hasta aquí cada proyecto se factura una vez, por partes, y se acaba. Una **suscripción** (*subscription*) o **contrato recurrente** (*recurring contract*) es lo opuesto: no tiene fin previsto y factura el mismo importe cada mes. Piensa en un plan de mantenimiento anual de las cocinas instaladas, con una visita al año y una cuota fija: Muebles del Roble no lo tiene (es un ejemplo de lo que podría sumar), pero muestra el mecanismo.

Un módulo de suscripciones guarda tres cosas: **qué se cobra** (el producto y la cuota), **cada cuánto** (mensual, anual) y **desde cuándo y hasta cuándo**. Una **tarea programada** (*scheduled action*, que en otros sistemas se llama *cron*), que corre cada noche, busca los contratos cuya próxima fecha de facturación llegó y genera sus facturas. Cada factura sigue el mismo camino que una de proyecto: asiento, fisco, cobro. Lo difícil no es generarla, sino las excepciones: un cambio de cuota a mitad de mes, una pausa, un descuento, una devolución. Odoo trae la aplicación de [suscripciones](https://www.odoo.com/documentation/19.0/applications/sales/subscriptions.html) y ERPNext tiene la suya.

La diferencia con lo que un operador de internet hace es de escala, no de idea. Un operador factura a miles de clientes cada mes, con consumos medidos, planes, promociones y una facturación que casi no se toca a mano; por eso eso vive en un sistema especializado, el **BSS** (*Business Support Systems*, sistemas de apoyo al negocio), que explica el capítulo de [facturación](https://aaramirez.github.io/bss/07-facturacion.html) del curso de BSS. El módulo de suscripciones de un ERP sirve cuando son decenas o cientos de contratos y el resto de la empresa ya vive en el mismo sistema.

> **Un caso real.** Un fabricante de muebles de la región vendía cocinas con instalación y fijaba el precio de la instalación como un porcentaje del mueble. Cuando empezó a registrar partes de horas por proyecto, descubrió que las instalaciones de cocinas con isla y de cocinas en esquina llevaban bastantes más horas que las lineales, y que buena parte del desvío estaba en el desmontaje de la cocina vieja, un trabajo que nunca se había presupuestado por separado. No cambió ningún software: empezó a cotizar el desmontaje como una tarea aparte, con sus horas previstas, y a revisar el presupuesto contra lo real al cerrar cada proyecto.

> **En la práctica.** Los ERP del mercado resuelven proyectos con el mismo modelo. En Odoo, la aplicación [Proyecto](https://www.odoo.com/documentation/19.0/applications/services/project.html) lleva tareas y etapas, y [Partes de horas](https://www.odoo.com/documentation/19.0/applications/services/timesheets.html) registra el tiempo, que se factura contra el pedido de venta. ERPNext, sobre Frappe, trae el módulo de [Proyectos](https://docs.frappe.io/erpnext/user/manual/en/projects) con tareas y hojas de tiempo. SAP S/4HANA, Oracle y Dynamics 365 tienen su gestión de proyectos, con una contabilidad de proyectos mucho más completa (costos indirectos, capitalización, facturación por contratos complejos). **En otra empresa:** una consultora de sistemas factura por horas y por hitos, y su margen por proyecto es su indicador principal; una distribuidora casi no usa este módulo.

Lo que te llevas: **en un proyecto el producto es el tiempo: cada hora imputada es costo y, según el contrato, también factura.**

### Pruébate

- **¿De dónde sale el costo de una hora en un parte de horas, y por qué se copia en vez de recalcularse?**
  Respuesta: Sale del empleado (salario, aporte patronal y provisión entre las horas del mes). Se copia en el momento para que un cambio de salario posterior no altere el costo de lo ya trabajado.
- **¿Por qué las horas de un proyecto no dejan asiento y los materiales sí?**
  Respuesta: Porque el gasto de personal ya está contabilizado por la nómina y el parte solo lo reparte entre proyectos; los materiales salen del inventario con un movimiento valorado, que deja su asiento (costo de proyectos contra inventario).
- **En la cocina de Facundo se presupuestaron 100 horas y se trabajaron 113. ¿Cuál es el desvío y quién lo absorbe con un contrato por avance?**
  Respuesta: +13 %. Lo absorbe la empresa, porque el contrato fija el monto en 1.400,00; si fuera por horas, lo pagaría el cliente.
- **¿Por qué el ERP rechaza facturar el 60 % de un proyecto al que ya se facturó el 70 %?**
  Respuesta: Porque el avance se factura como diferencia con lo ya facturado, y esa diferencia sería negativa. Es la protección contra cobrar dos veces el mismo tramo.
- **Constructora Altamira compró 12 cocinas y las paga por hitos 30/40/30. ¿Qué documento decide cuándo se factura cada parte?**
  Respuesta: El proyecto: aunque las cocinas salen en entregas del pedido, la factura de cada hito la genera el proyecto cuando el hito se cumple.
- **¿Cuándo conviene una orden de trabajo en lugar de un proyecto?**
  Respuesta: Cuando son muchas visitas cortas e independientes (un técnico, una dirección, un horario), y no un trabajo único con presupuesto y varias semanas de duración.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor ganado (*earned value*) en la gestión de proyectos y qué dice que no dice el presupuesto contra real?
   Pista: busca «earned value management».
2. ¿Qué es un contrato de costo más margen (*cost-plus*), en qué casos le conviene al cliente y en cuáles al contratista?
   Pista: busca «cost-plus contract advantages disadvantages».
3. ¿Qué es la capacidad de un equipo y por qué un parte de horas lleno no significa que el equipo esté bien cargado?
   Pista: busca «resource utilization billable hours».
4. ¿Qué es el reconocimiento de ingresos en un proyecto por porcentaje de avance y por qué lo exigen las normas contables?
   Pista: busca «percentage of completion revenue recognition».

### Para saber más

- [Aplicación Proyecto, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/services/project.html) · referencia
- [Partes de horas, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/services/timesheets.html) · referencia
- [Proyectos, manual de ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/projects) · referencia
- [«Facturación», curso BSS](https://aaramirez.github.io/bss/07-facturacion.html) · lectura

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

---

# Contabilidad e impuestos: el asiento que nace de cada operación

*Nadie en Muebles del Roble escribe un asiento contable: cada entrega, factura, cobro y pago deja el suyo solo. Este capítulo muestra de dónde lo saca el ERP (diarios, cuentas por defecto, impuestos como reglas), cómo viaja la factura electrónica al fisco y por qué un asiento confirmado no se edita.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html.

Cuando Benjamín Escalante compró diez sillas y recibió las primeras siete, ningún contador abrió un libro para anotar nada. Pero al final del día la contabilidad de Muebles del Roble sabía que había salido inventario por 389,90, que un cliente debía 684,25 y que 89,25 de eso era **IVA** (impuesto al valor agregado, *value-added tax*, VAT). Este capítulo no enseña contabilidad (eso es del curso de [Finanzas](https://aaramirez.github.io/finanzas/temario.html)): muestra **el asiento que nace de cada operación** y de dónde lo saca el **ERP** (*enterprise resource planning*, el sistema que lleva la empresa). Los datos son los de la base del curso. Las cuentas, tasas y reglas fiscales de `erp-ejemplo` son **inventadas** para el curso.

## El asiento contable como efecto secundario de cada operación

> **Imagínalo así.** Piensa en la caja registradora de una tienda: no tienes que anotar la venta aparte, porque pasar el producto por el lector ya deja el registro del dinero y la salida del inventario. Un sistema que lleva la empresa hace lo mismo con cada documento: al confirmarlo, la contabilidad se escribe sola, con las cuentas que el documento y su producto indican.

Un **asiento contable** (*journal entry*) es un registro con líneas que cargan cuentas al **debe** (*debit*) y al **haber** (*credit*), y la regla de oro es que ambos lados suman lo mismo. En `erp-ejemplo` hay una sola puerta para crearlo, `Asiento.registrar`, y todos los documentos pasan por ella. Mira lo que dejó la venta de Benjamín:

*Diagrama: **La huella contable de una venta y de una compra.** Arriba, la venta de las sillas: el pedido no deja asiento; la entrega deja `ASI/2026/1812` (5105 costo de ventas al debe y 1410 inventario al haber, 389,90); la factura deja `ASI/2026/1813` (1205 clientes 684,25 al debe; 4135 ventas 595,00 y 2408 IVA por pagar 89,25 al haber); el cobro deja `ASI/2026/1814` (1105 bancos contra 1205). Abajo, la compra a Herrajes Andinos: la orden no deja asiento; la recepción deja `ASI/2026/0777` (1405 contra 2210, 1.815,00); la factura, `ASI/2026/0810`; el pago, `ASI/2026/1336`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-1))

> **Laboratorio interactivo: Rayos X de una operación**
>
> Recorre, documento por documento, la venta de Benjamín y la compra a Herrajes Andinos. En cada uno mira si deja asiento, qué cuentas toca, qué regla eligió cada cuenta y cómo cambia el saldo de esas cuentas.
>
> Todos los números son los de la base del curso: el pedido **PV/2026/0477** de Benjamín Escalante (10 sillas, entrega parcial de 7 y 3) y la orden de compra **OC/2026/0048** a Herrajes Andinos (recibida el 18-08-2026). Cada asiento lleva al lado la regla que eligió su cuenta. En la tabla de saldos, un número positivo es saldo deudor y uno negativo, acreedor. Los cobros del segundo pedido (FAC/2026/0496) se omiten para no repetir lo mismo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-lab-1

Dos cosas se ven en el laboratorio. Primero, **no todo documento deja asiento**: el pedido y la orden de compra son promesas, y el paso interno de la mercancía de la entrada a las existencias (*stock*) no cambia el valor del inventario. Segundo, el asiento de la **entrega** (costo contra inventario) y el de la **factura** (venta contra cliente) son independientes: el primero sale cuando la mercancía se mueve; el segundo, cuando se cobra el derecho.

*En otra empresa pasa lo mismo:* en una clínica, un procedimiento terminado deja el ingreso; en un operador de internet, el cierre del ciclo de facturación; en una constructora, el avance de obra. El patrón es siempre el mismo: el evento operativo deja la huella contable.

## Diarios, plan de cuentas, cuentas por defecto y posiciones fiscales

Todo asiento pertenece a un **diario** (*journal*), que agrupa por tipo de operación y fija una numeración: cada empresa de la base tiene seis (Ventas `VEN`, Compras `COM`, Banco `BAN`, Inventario `INV`, Nómina `NOM` y Varios `VAR`). El **plan de cuentas** (*chart of accounts*) es la lista de cuentas de la empresa; el de `erp-ejemplo` lo trae el módulo `l10n_ejemplo`, que es una **localización** (se explica abajo).

*Esta sección tiene código; si no programas, lee el siguiente párrafo y salta a contabilidad perpetua.* La pregunta clave es: ¿cómo sabe el ERP que las sillas van a la cuenta 4135 y no a la 4140? No hay una tabla de «producto → cuenta». La respuesta es una **cascada**: la cuenta sale de la **categoría del producto** (la de «Muebles terminados» tiene inventario 1410, ingreso 4135, costo 5105), y si la categoría no la define, de la configuración de la empresa. La del cliente (1205) y la del proveedor (2205) salen del tercero; las de banco, del diario; las de impuestos, del propio impuesto.

*Diagrama: **Dónde elige el ERP cada cuenta.** Una línea de factura en el centro y cinco flechas hacia las fuentes: la categoría del producto (ingreso, costo e inventario), el impuesto (cuenta del IVA), el tercero (cuenta de control del cliente o proveedor), el diario (cuenta del banco) y la posición fiscal (que puede cambiar o quitar el impuesto).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-2))

Para eso, un **producto** nunca guarda cuentas: guarda una categoría. Cambiar la cuenta de ingresos de todos los muebles es editar una categoría, no mil productos. Y una **posición fiscal** (*fiscal position*) es una regla que, según quién es el cliente (por ejemplo, exento o extranjero), **cambia o quita** impuestos al armar la factura. La base del curso no trae ninguna en uso: la práctica de este capítulo crea una.

## Contabilidad perpetua e inventario valorizado

Con **contabilidad perpetua** (*perpetual inventory*) el inventario vale en los libros lo mismo que en el almacén, a todo momento, porque cada movimiento deja su asiento. Es lo que ocurrió con las sillas. La alternativa, el inventario periódico, cuenta el almacén cada tanto y ajusta.

*Diagrama: **El inventario del almacén y el de los libros.** A la izquierda, el valor del almacén calculado desde los movimientos de stock. A la derecha, el saldo de las cuentas 1405, 1410 y 1420. Ambos dan 46.119,15 en la base del curso. Entre los dos, la regla: cada movimiento valorado deja un asiento, así que no se concilian a mano.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-3))

Que ambos lados coincidan no es casualidad: es una **prueba** que el proyecto corre. Si alguien dejara de pasar por `Asiento.registrar`, la diferencia aparecería de inmediato. El método de costeo (estándar para muebles, **PEPS** para herrajes: *first in, first out*, FIFO, lo primero que entra es lo primero que sale) lo explica el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html).

## Impuestos como reglas: IVA, retenciones y la factura que se arma sola

Un **impuesto** (*tax*) en el ERP no es un número escondido en una fórmula: es un registro con nombre, tasa, tipo (ventas o compras), cuenta contable y modo (agregado o incluido). El IVA de ventas de Muebles del Roble es 15 %; el de Sur, 19 %; y hay una retención de 2 % en compras. Al armar una línea, el método `Impuesto.calcular` hace una cuenta corta (así es en `modulos/contabilidad/modelos.py`):

```
def calcular(self, importe):
    """(base, impuesto) para un importe. Si el impuesto va incluido, el importe ya lo trae; si no, se suma."""
    if self.incluido:
        base = importe / (1 + self.tasa / 100)
        return round(base, 2), round(importe - round(base, 2), 2)
    return round(importe, 2), round(importe * self.tasa / 100, 2)
```

Los redondeos importan: 7 sillas a 85,00 dan base 595,00 e IVA 89,25 exactos, pero un precio con tres decimales, o un precio con impuesto incluido, produce céntimos que el fisco revisa. Como el impuesto es un registro, un cambio de tasa no toca el código: se edita el registro (o se crea uno nuevo desde una fecha).

*Diagrama: **El impuesto como regla.** A la izquierda, un registro de impuesto con sus campos: nombre, tasa, tipo, cuenta, incluido. En el centro, la línea de la factura (cantidad, precio, descuento). A la derecha, el cálculo: subtotal, base, impuesto y la línea del asiento que va a la cuenta del impuesto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-4))

> **Laboratorio interactivo: Calculadora de impuestos**
>
> Cambia precio, cantidad, descuento, tasa y si el impuesto va incluido. Mira la base, el IVA, el total y el asiento. Prueba los dos casos reales: la factura de las 7 sillas y la primera línea de la compra de herrajes, con su retención.
>
> Replica **Impuesto.calcular** de erp-ejemplo: si el impuesto no va incluido, la base es el subtotal y el impuesto es subtotal x tasa; si va incluido, la base es subtotal / (1 + tasa) y el impuesto es lo que sobra. Los redondeos son a centavos, como en el código. Las tasas (15 %, 19 %) y la retención (2 %) son inventadas para el curso. La retención se calcula sobre la base y solo existe en la factura de proveedor, como en la base del curso.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-lab-2

La **retención** (*withholding*) es un impuesto que el comprador descuenta al pagar y entrega al fisco por cuenta del proveedor. En la factura de Herrajes Andinos, la retención de 2 % sobre 1.815,00 son 36,30, y por eso al proveedor se le debe 2.050,95 y no 2.087,25.

## La factura electrónica: firma, envío al fisco, autorización y rechazo

Muchos países exigen **factura electrónica** (*e-invoicing*): el documento no vale hasta que el fisco lo autoriza. En `erp-ejemplo`, el módulo `conector_fe` hace el viaje contra un **fisco simulado** (`servicios.fisco`, reglas inventadas): arma la factura en **JSON** (*JavaScript Object Notation*, formato de texto para intercambiar datos) con una **clave de acceso** de 49 dígitos, la firma con **HMAC-SHA256** (*Hash-based Message Authentication Code* con la función SHA-256: un código, calculado con un secreto que solo conocen los dos extremos, que prueba que el cuerpo no cambió) en el encabezado `X-Firma`, y la envía. El fisco valida y responde con una autorización (`AUT3946859357` para `FAC/2026/0486`) o con un rechazo y su código.

*Diagrama: **El viaje de la factura electrónica.** Tres participantes: ERP, conector y fisco. El ERP confirma la factura; el conector arma el JSON y la clave de acceso, firma con HMAC-SHA256 y envía; el fisco valida firma, identificación, impuesto y totales. Tres desenlaces: aceptada (autorización guardada), rechazada (código E201, E301, E302 o E401, la factura espera una corrección) o sin respuesta (error de red, entra a la cola de reintentos).* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-5))

Los estados de la factura (`fe_estado`) son `sin_enviar`, `pendiente`, `aceptada`, `rechazada` y `error_red`. En la base hay 719 aceptadas (32 tras un reintento o reenvío) y **2 rechazadas**: `FAC/2026/0637` y `FAC/2026/0691`. Cuatro códigos de rechazo, todos de las reglas inventadas del fisco simulado: E201 (identificación del comprador inválida), E301 (los totales no cuadran con las líneas), E302 (el impuesto de una línea no corresponde a su tasa) y E401 (la firma no corresponde al cuerpo).

Hay dos garantías que importan. Una factura **sin respuesta** no se pierde ni se duplica: queda en `error_red` y una **cola de reintentos** la vuelve a enviar. Y reenviar una factura ya aceptada devuelve **la misma autorización**: es **idempotente** (repetir la operación da el mismo resultado que hacerla una vez), igual que los pagos del [curso de backend](https://aaramirez.github.io/backend/16-idempotencia.html). Una **rechazada**, en cambio, no entra en la cola: alguien debe corregir el dato y reenviarla.

> **Laboratorio interactivo: El viaje de una factura rechazada**
>
> Reenvía la factura FAC/2026/0637 con su identificación mala, mira el rechazo, corrígela y vuelve a enviarla. Después apaga el fisco para ver el error de red y córrele la cola de reintentos.
>
> Es la factura **FAC/2026/0637** del 12-11-2026 (12,00 más 1,80 de IVA; comprador con la identificación `9999X00123456`), una de las dos que el fisco rechazó con **E201** y que quedaron así al corte. La identificación «corregida» (`9999000012345`) y la autorización que ves son las que da el simulador en la práctica del capítulo; las reglas del fisco son inventadas (13 dígitos que empiezan por 9999). La cola de reintentos solo recoge lo que no tuvo respuesta; una factura rechazada espera a que alguien corrija el dato y la reenvíe.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-lab-3

### Práctica (en la terminal): Reenvía una factura rechazada y apaga el fisco

Vas a correr el viaje del laboratorio contra el fisco simulado local. Abre **dos** terminales en la carpeta `erp-ejemplo`, con el entorno virtual activado. En la primera, deja corriendo el fisco simulado (se detiene con Ctrl+C). En la segunda, crea una **base aparte** (`practica09.db`, con la variable `ERP_DB`) y corre el script. La práctica **escribe en esa base**, así que tu `erp.db` y las cifras de los demás capítulos no cambian. La identificación corregida (`9999000012345`) es inventada por el script.

```
python -m servicios.fisco
```

```
# Windows (PowerShell)
$env:ERP_DB = "practica09.db"
python -m erp.iniciar
python -m cap09.enviar_a_fisco
Remove-Item Env:ERP_DB

# macOS y Linux
ERP_DB=practica09.db python -m erp.iniciar
ERP_DB=practica09.db python -m cap09.enviar_a_fisco
```

1. Lee el primer paso: el fisco rechaza `FAC/2026/0637` con E201.
2. Lee el segundo: se corrige la identificación y se reenvía; queda aceptada con una autorización.
3. Lee el tercero: se envía de nuevo y la autorización es la misma.
4. Lee el cuarto: con el fisco apagado, una factura nueva queda en `error_red`; al encenderlo y correr la cola, queda aceptada.

**Qué observar:** la diferencia entre un rechazo y un error de red. El rechazo es una respuesta: dice qué dato está mal y no se repara solo. El error de red es ausencia de respuesta, y la cola lo reintenta sin ayuda. Observa también que reenviar una aceptada no genera una segunda autorización.

## Localizaciones: lo que cambia en cada país y cómo se aísla en un módulo

Cada país tiene su plan de cuentas, sus impuestos, su factura electrónica y sus informes. Un ERP no los mezcla con el núcleo: los empaqueta en **localizaciones** (*localizations*), módulos que se instalan según el país. En `erp-ejemplo` hay dos: `l10n_ejemplo`, para Muebles del Roble S.A. (IVA 15 %, retención 2 %, dólares), y `l10n_co_simple`, para Muebles del Roble Sur, que está en Colombia (IVA 19 %, pesos colombianos). Una venta de 10 sillas a US$85 por 850,00 da IVA de 127,50 en Roble y de 161,50 en Sur, donde el asiento se guarda en pesos al tipo de cambio del día (`FAC-SUR/2026/0001` con tasa 4050).

*Diagrama: **El núcleo y sus localizaciones.** Al centro, el núcleo contable (asientos, diarios, impuestos como registros). A los lados, dos localizaciones: `l10n_ejemplo` con su plan de cuentas, IVA de 15 % y retención de 2 %; `l10n_co_simple` con su plan, IVA de 19 % y moneda en pesos. Una tercera, discontinua, es «otro país»: se agrega sin tocar el núcleo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html#09-diagrama-6))

### Práctica (en la terminal): La misma venta en dos países y con un cliente exento

Confirmarás tres facturas de 10 sillas a US$85: en Roble, en Sur y para un cliente con una posición fiscal que exime el IVA (que el script crea porque la base no trae ninguna). **Escribe en la base**, así que usa una aparte (`practica09b.db`, con la variable `ERP_DB`) y tu `erp.db` queda intacta.

```
# Windows (PowerShell)
$env:ERP_DB = "practica09b.db"
python -m erp.iniciar
python -m cap09.localizacion
Remove-Item Env:ERP_DB

# macOS y Linux
ERP_DB=practica09b.db python -m erp.iniciar
ERP_DB=practica09b.db python -m cap09.localizacion
```

1. Compara el IVA de las dos primeras (127,50 contra 161,50).
2. Mira el asiento de Sur: está en pesos, al tipo de cambio del día (4180).
3. Mira el de la tercera: no tiene línea de IVA.

**Qué observar:** el código de la venta es el mismo en los tres casos; lo que cambia es el contexto: la empresa elige la localización, y el tercero, la posición fiscal. Observa que el asiento de la tercera tiene una línea menos, y que sigue cuadrando.

## El asiento confirmado no se edita: reversión, auditoría y cierre de período

Un asiento confirmado es **inmutable**: no se borra ni se modifica. Si hubo un error, se hace un **asiento de reversión** (`revertir`), que repite las líneas con debe y haber invertidos, y luego el correcto. Así el rastro queda completo, y es lo que los auditores esperan. Los estados bloqueados están declarados en el modelo (`_estados_bloqueados`), y el **ORM** (*object-relational mapping*, la capa que traduce los modelos de Python a filas de la base) rechaza cualquier escritura sobre ellos.

Además, cada creación o cambio queda en la tabla `base_auditoria`: en la base del curso hay 6.889 filas de «crear» y 11.388 de «escribir», con quién, cuándo y qué cambió. Es el mismo principio del registro de cambios que respalda las transacciones de una base de datos (el [capítulo 11 del curso de bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) lo explica). El **cierre de período** (*period close*) lleva la idea más lejos: pasada una fecha, nadie puede registrar asientos en ese mes. `erp-ejemplo` no lo implementa; los ERP del mercado sí, y es uno de los candidatos del [capítulo 13](https://aaramirez.github.io/sistemas-erp/13-personalizar-sin-romper.html).

> **Un caso real.** Un fabricante de la región descubrió en una auditoría que una factura de cliente se había corregido «a mano» editando importes en la base, sin dejar rastro. Dos meses de balances quedaron en duda. Cambió dos cosas: prohibió editar asientos confirmados (todo cambio, por reversión) y empezó a registrar quién cambia qué. El costo fue ligeramente mayor trabajo por corrección; el beneficio, que cualquier número puede reconstruirse.

> **En la práctica.** Los grandes ERP traen localizaciones por país: Odoo tiene [localizaciones fiscales](https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations.html), con plan de cuentas, [impuestos](https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes.html) y [posiciones fiscales](https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes/fiscal_positions.html); ERPNext, sobre Frappe, maneja [impuestos](https://docs.frappe.io/erpnext/user/manual/en/taxes) y [contabilidad](https://docs.frappe.io/erpnext/user/manual/en/accounting); **SAP** (*Systems, Applications and Products*), Oracle y Dynamics hacen lo propio con sus socios. **En otra empresa:** un operador de internet tiene miles de facturas al mes y una factura electrónica integrada a su sistema de facturación; una consultora casi no tiene inventario y usa la contabilidad perpetua solo para gastos.

Lo que te llevas: **en un ERP nadie escribe asientos: se configuran reglas, y cada documento deja su huella contable al confirmarse.**

### Pruébate

- **¿Por qué el pedido de venta no deja asiento y la entrega sí?**
  Respuesta: El pedido es una promesa; la entrega mueve inventario valorado, y como el inventario es perpetuo, ese movimiento deja su asiento de costo contra inventario.
- **¿De dónde saca el ERP que las sillas van a la cuenta 4135?**
  Respuesta: De la categoría del producto («Muebles terminados»), que define ingreso, costo e inventario; el producto solo guarda la categoría.
- **En la compra de herrajes se le debe 2.050,95 al proveedor y no 2.087,25. ¿Por qué?**
  Respuesta: Porque se retiene 2 % de la base (36,30) que se le debe al fisco: 1.815,00 + 272,25 de IVA − 36,30.
- **¿Qué diferencia hay entre una factura rechazada y una en error de red?**
  Respuesta: La rechazada recibió respuesta (un código que dice qué dato corregir) y no entra a la cola de reintentos; la de error de red no tuvo respuesta y la cola la reenvía.
- **¿Qué pasa si se reenvía al fisco una factura ya aceptada?**
  Respuesta: Devuelve la misma autorización: el envío es idempotente y no autoriza dos veces el documento.
- **¿Cómo se corrige un asiento ya confirmado?**
  Respuesta: No se edita: se revierte con otro asiento de líneas invertidas y se registra el correcto, y la auditoría guarda quién lo hizo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la partida doble y por qué el debe y el haber siempre suman lo mismo?
   Pista: busca «partida doble Luca Pacioli».
2. ¿Qué es la facturación electrónica en tu país y qué entidad autoriza los documentos?
   Pista: busca el nombre del organismo tributario de tu país más «factura electrónica».
3. Si el ERP y el fisco comparten una clave secreta, ¿cómo se entera el fisco de que alguien cambió el mensaje por el camino, y por qué esa clave nunca viaja con él?
   Pista: busca «message authentication code shared secret».
4. ¿Por qué la numeración de las facturas de venta no puede tener saltos, y qué se hace con una que se emitió mal?
   Pista: busca «numeración consecutiva de facturas anulación nota de crédito».

### Para saber más

- [Localizaciones fiscales, documentación de Odoo 19 (inglés)](https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations.html) · referencia
- [Contabilidad, manual de ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/accounting) · referencia
- [«Finanzas»: la partida doble y el plan de cuentas](https://aaramirez.github.io/finanzas/temario.html) · curso
- [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso

---

# Reportes y analítica: del documento al indicador

*Teodoro Arce pregunta cuánto vendió Muebles del Roble en octubre y recibe tres respuestas distintas de tres personas honestas. Este capítulo muestra los informes que trae el ERP, cómo se recorta el negocio por tienda, proyecto o línea, cuándo los datos tienen que salir a un almacén y por qué un indicador no existe hasta que alguien decide qué documentos cuenta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html.

Muebles del Roble sale de las hojas de cálculo para tener un solo dato, y a fin de octubre Teodoro Arce, el fundador, hace la pregunta más simple del mundo: «¿cuánto vendimos?». Abigail Cordero, jefa de ventas, mira los pedidos y contesta US$68.826. Casimiro Zúñiga, jefe del almacén, suma lo que salió por la puerta y contesta US$73.368. Amalia Cifuentes, de administración y finanzas, abre la contabilidad y contesta US$78.315. Los tres leen el mismo **ERP** (*enterprise resource planning*, el sistema que lleva la empresa) y ninguno se equivoca. Este capítulo resuelve ese problema de la empresa: **qué informes trae el sistema, cómo se recorta el negocio y qué hay que acordar para que un número sea el número**.

*Este capítulo usa el proyecto `erp-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html)). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

> **Imagínalo así.** Piensa en el cuaderno de un tendero. Cada venta, cada fiado y cada pago quedan anotados como líneas sueltas, con fecha y con una marca: «pagado», «fiado», «devuelto». Al final del día el tendero hace preguntas al cuaderno: ¿cuánto entró?, ¿quién me debe?, ¿qué se acabó? Para cada pregunta recorre las líneas, **deja pasar unas y se salta otras** y suma. El cuaderno no cambia; cambian las preguntas y las reglas de qué líneas cuentan. Un reporte del ERP es exactamente eso: una pregunta hecha a los documentos, con una regla sobre cuáles entran.

*Diagrama: **Un reporte es una consulta con tres decisiones.** De izquierda a derecha: los documentos del ERP (pedidos, entregas, facturas, asientos), un primer filtro que decide **qué estados cuentan** (borrador, confirmado, cerrado, cancelado; y si la **nota de crédito**, *credit note*, el documento que devuelve parte de una venta, resta), un segundo paso que decide **qué fecha usar** (la del pedido, la de la entrega o la de la factura), un tercero que **agrupa** (por cliente, producto, mes, canal) y la tabla final. Debajo de cada paso hay un ejemplo de Muebles del Roble. Las dos primeras decisiones cambian el total; la tercera solo lo reparte.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-1))

## Informes operativos y de gestión: existencias, ventas por cliente, antigüedad de saldos

Un **informe operativo** (*operational report*) responde «qué hago hoy»: qué hay en el almacén, qué debo cobrar esta semana. Un **informe de gestión** (*management report*) responde «cómo va el negocio»: cuánto se vende, a quién, con qué margen. Los dos salen de los mismos documentos; lo que cambia es la pregunta y quién la hace.

El módulo `reportes` de `erp-ejemplo` trae los tres informes que casi todo ERP ofrece desde el primer día. Cada uno es una consulta sobre documentos con estado:

| Informe | Qué responde | De dónde sale | Regla de estados |
|---|---|---|---|
| Existencias por ubicación | ¿Cuánto hay y dónde? | Los movimientos de inventario | Solo los movimientos hechos; **no hay una columna «existencia»**, se suma |
| Ventas por cliente y producto | ¿Quién compra qué? | Las líneas de los pedidos | Pedidos confirmados o cerrados; ni borradores ni cancelados |
| Antigüedad de saldos | ¿Quién me debe y hace cuánto? | Las facturas con saldo | Facturas confirmadas con saldo pendiente; se agrupa por días de atraso |

Fíjate en la primera fila: en un ERP bien hecho las existencias no se guardan, se calculan sumando entregas y recepciones (el [capítulo 5](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html) lo explica). Por eso el informe de existencias y el valor del inventario en las cuentas coinciden al centavo: US$46.119,15 al corte, por los movimientos y por la contabilidad.

La **antigüedad de saldos** (*aged receivables*) es el informe que más se mira en finanzas. Agrupa lo que los clientes deben según cuánto se pasaron del vencimiento: «al día», «1 a 30 días», «31 a 60», «61 a 90» y «más de 90». Con la fecha de corte del 30 de noviembre de 2026, Muebles del Roble tiene US$37.690,00 por cobrar, y la tabla cuenta una historia que la suma sola no cuenta:

| Tramo | Saldo (US$) | Quién |
|---|---|---|
| Al día | 26.680,00 | Oficinas Prisma 10.568,50; Constructora Altamira 5.175,00; otros |
| 1 a 30 días | 8.418,00 | Constructora Altamira 6.900,00; Interiores Andrea 966,00; Tienda La Casona 552,00 |
| Más de 90 días | 2.592,00 | Decoraciones Lumen, con dos facturas vencidas desde junio y agosto |
| **Total** | **37.690,00** | de los cuales 11.010,00 están vencidos |

*Diagrama: **La antigüedad de saldos en una sola barra.** Los 37.690,00 por cobrar al 30 de noviembre de 2026, repartidos por días de atraso: al día 26.680,00; de 1 a 30 días 8.418,00; de 31 a 90 días 0,00; más de 90 días 2.592,00 (Decoraciones Lumen). Los 11.010,00 vencidos son los dos últimos tramos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-5))

Es la misma Decoraciones Lumen cuyo pedido bloqueó el límite de crédito en el [capítulo 3](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html): el informe y el bloqueo salen del mismo dato, la factura con saldo y vencimiento. Quien liberaba pedidos «a ojo» ahora ve la razón.

*Esta sección tiene código; si no programas, lee este párrafo y salta a la práctica.* Cada informe es una función de `modulos/reportes/informes.py` que recibe un entorno (usuario, empresa y fecha) y devuelve una tabla de `pandas`, la biblioteca de Python para tablas. La antigüedad de saldos, por ejemplo, calcula `dias_atraso` con una resta de fechas en **SQL** (*Structured Query Language*, el lenguaje de consultas de las bases de datos) y agrupa con `pd.cut`, que parte los días en los tramos:

```
df["tramo"] = pd.cut(df.dias_atraso, [-10**6, 0, 30, 60, 90, 10**6], labels=["al día", "1-30", "31-60", "61-90", "más de 90"])
```

### Práctica (en la terminal): Los informes del módulo de reportes

Vas a correr los informes que trae el ERP con el usuario de Amalia y la fecha de corte, y a mirar cómo el mismo total se recorta de dos maneras. Necesitas el proyecto `erp-ejemplo` con su entorno virtual activado y la base creada con `python -m erp.iniciar` (el [capítulo 1](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) y el `README.md` lo explican). El programa está en `cap10/informes_del_modulo.py`.

```
python -m cap10.informes_del_modulo
```

1. Mira la antigüedad de saldos: la fila **Total** debe dar 37.690,00, el mismo saldo de clientes que imprime `python -m erp.resumen`.
2. Mira «Ingresos por dimensión analítica» (la sección siguiente la explica) y suma las cuatro filas.
3. Mira el resultado por proyecto: busca la cocina de Facundo Peñaloza (`PRY/2026/0002`) y compara su costo con las 113 horas contra 100 presupuestadas.
4. Mira el bloque «La misma función con el entorno de cada usuario» y el siguiente, el de Lorena.
5. Compara las dos tablas finales: una por canal y otra por categoría. Los totales son iguales.

**Qué observar:** la misma función, `ventas_lineas`, da 290.820,00 con el entorno de Amalia (Muebles del Roble) y 5.100,00 con el de la contadora de Sur, que es el único pedido de esa empresa. La empresa se filtra porque la consulta trae `p.empresa_id = ?`, escrito **a mano**. Lo que el SQL directo no aplica son las **reglas por registro** del usuario: Lorena, vendedora, ve por el **ORM** (*object-relational mapping*, la capa que traduce los modelos a filas y aplica los permisos) solo sus 207 pedidos, 67.949,00, pero el informe le devuelve los 290.820,00 de toda la empresa. Es la trampa más común de un informe a la medida, y la documentación de Odoo la advierte: usar el cursor de la base «saltándose el ORM» deja sin efecto, entre otras cosas, los derechos de acceso. El [capítulo 11](https://aaramirez.github.io/sistemas-erp/11-arquitectura-de-un-erp.html) explica las reglas por registro.

*En otra empresa:* una distribuidora mira primero la antigüedad de saldos y las rotaciones de inventario; un operador de internet, la cartera vencida por barrio; una clínica, las cuentas por cobrar a las aseguradoras; una constructora, el avance de cada obra contra su presupuesto.

## Dimensiones y cuentas analíticas: ver el negocio por tienda, proyecto o línea de producto

La contabilidad responde «cuánto vendimos»: cuenta 4135, Ventas de muebles, y cuenta 4140, Ventas de servicios. No responde **dónde**. Una **dimensión analítica** (*analytic dimension*, también *cuenta analítica*) es una etiqueta que se le pone a cada **apunte** (*journal item*, cada línea de un asiento) para recortar el mismo dinero por otro eje: la tienda, la tienda en línea, un proyecto, una línea de producto. La cuenta dice **qué** es el dinero; la dimensión dice **de dónde** viene.

La analogía es el ticket del supermercado. El total es uno solo, pero cada producto está marcado por su sección (frutas, lácteos, limpieza), y el gerente puede pedir «lo vendido en lácteos» sin cambiar la caja registradora.

En `erp-ejemplo` hay siete cuentas analíticas, en tres ejes: **canal** (Tienda, En línea, Mayoristas), **línea** (comedor, cocinas, dormitorio) y **proyecto** (Instalaciones). El eje «línea» existe en los datos, pero la simulación no etiqueta ninguna factura con él, así que no aparece en la tabla. Cada factura de cliente se etiqueta con la dimensión de su canal al facturarse, y el asiento hereda la etiqueta. Los ingresos del 1 de julio al 30 de noviembre de 2026 quedan así:

*Diagrama: **Una factura, dos formas de leer el dinero.** A la izquierda, una factura de cliente con sus líneas y su etiqueta de canal. En el centro, el asiento que genera: la cuenta de ventas (qué es el dinero) con la dimensión (de dónde viene). A la derecha, los dos informes que salen del mismo asiento: por cuenta contable (4135 ventas de muebles 272.115,00; 4140 ventas de servicios 30.540,00) y por dimensión (Tienda 165.314,00; Mayoristas 69.814,00; En línea 40.237,00; Instalaciones 27.290,00). Una franja avisa que la nota de crédito no lleva dimensión: por eso la suma por dimensión da 302.655,00 y la contabilidad, 301.413,00.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-2))

Sumar las cuatro dimensiones da US$302.655,00; la contabilidad dice US$301.413,00. La diferencia, US$1.242,00, es el total de las seis notas de crédito del período, que **no llevan dimensión**: se restan en la cuenta 4175 Devoluciones en ventas, pero ninguna tienda las «sufre». Un informe analítico tiene que decir qué hace con lo que no tiene etiqueta, o su total no cierra con el de la contabilidad.

Los **proyectos** son la dimensión más usada por empresas que venden trabajo y no solo cosas. El informe `resultado_por_proyecto` junta lo facturado, las horas y los materiales:

| Proyecto | Ingresos | Costo (horas + materiales) | Margen |
|---|---|---|---|
| `PRY/2026/0002` Facundo Peñaloza | 1.400,00 | 733,85 | 666,15 (47,6 %) |
| `PRY/2026/0003` Instalación de Verónica Lugo | 1.250,00 | 371,12 | 878,88 |
| `PRY/2026/0007` Instalación de Pablo Aguilar, por horas | 1.248,00 | 455,86 | 792,14 |

El de Facundo tiene el margen más bajo de los tres por los desvíos del [capítulo 7](https://aaramirez.github.io/sistemas-erp/07-proyectos-y-servicios.html): 113 horas contra 100 presupuestadas, y 161,50 de materiales contra 150,00.

*En otra empresa:* una clínica etiqueta cada atención por consultorio y especialidad; un operador de internet, cada factura por barrio o por plan; una constructora, cada compra por obra; una distribuidora, por ruta o por vendedor.

**Cómo lo hacen los grandes.** En **Odoo**, la contabilidad analítica se activa en la configuración y se organiza en *planes* analíticos (por ejemplo, uno por proyecto y otro por departamento) con *cuentas* dentro de cada plan; una factura puede repartir su importe entre varias cuentas por porcentaje, y los planes pueden ser opcionales, obligatorios o no disponibles. En **ERPNext** las *dimensiones contables* (*accounting dimensions*) son etiquetas que se agregan al asiento: el centro de costo y el proyecto ya vienen, se pueden crear otras (por ejemplo, «Departamento») y cada dimensión se vuelve un filtro de los informes compatibles; lo que se registró antes de crearla no se etiqueta solo. Dos nombres distintos para la misma idea: **la cuenta contable no cambia; la etiqueta recorta**.

## Vistas de pivote, gráficos y tableros dentro del ERP

Un **pivote** (*pivot table*, tabla dinámica) es una tabla que el lector arma a su gusto: elige qué va en las filas, qué va en las columnas y qué se mide (importe, cantidad). El ERP no sabe de antemano qué recorte hará falta, así que ofrece las dimensiones y deja que cada persona las combine. En Odoo, la *vista de pivote* (`<pivot>`) existe para eso: sirve para visualizar agregaciones como una tabla dinámica, y junto a ella hay una vista de gráfico; en ERPNext, el *Report Builder* permite crear informes a la medida sin programar. Ambos trabajan con las mismas piezas que `erp-ejemplo` usa en `informes.pivote`: filas, columnas, una medida y una función (suma, conteo).

Lo importante del pivote es lo que **no** cambia. Mueve las dimensiones como quieras: por canal y mes, por cliente y producto, por categoría: el total general de las líneas de venta confirmadas de Muebles del Roble entre julio y noviembre es **US$290.820,00**. Si el total cambia al reordenar, hay un error de datos, no de presentación. Eso es lo que ves en el primer laboratorio.

> **Laboratorio interactivo: Pivote de ventas**
>
> Arrastra (o toca) las dimensiones cliente, producto, mes, canal y categoría a las filas o a las columnas y mira el mismo total recortado de cinco maneras. Usa 113 combinaciones reales de las líneas de venta de Muebles del Roble (julio a noviembre de 2026, US$, sin impuesto) y activa la casilla para ver qué pasa cuando cuentas también el pedido bloqueado por crédito.
>
> Arrastra una ficha a otra zona o tócala: cada toque la pasa de «Disponibles» a «Filas», luego a «Columnas» y de vuelta. Los datos son 113 combinaciones (mes, canal, categoría, producto, cliente; una es la del pedido bloqueado) de las líneas de venta de Muebles del Roble S.A., 1 de julio al 30 de noviembre de 2026, que salen de `informes.ventas_lineas`. Los productos y clientes de menor venta se agrupan en «Otros» (siete productos y seis clientes quedan por nombre). Los pedidos de Muebles del Roble Sur no entran: son de otra empresa y otra moneda.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-lab-1

Un **gráfico** (*chart*) es el mismo pivote dibujado, y un **tablero** (*dashboard*) es un conjunto de gráficos y cifras clave en una sola pantalla para una persona o un área: el de ventas para Abigail, el de cartera para Amalia, el de existencias para Casimiro. Los tableros de un ERP son prácticos porque nacen del mismo dato y se actualizan solos, y son limitados porque cada uno consulta la base viva. Cuando hacen falta cruces entre sistemas, historia larga o cálculos pesados, los datos salen a un almacén (sección 5). Los tableros **financieros** (flujo de caja, estados) se tratan en [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).

## Reportes impresos: plantillas de factura, remito y orden de compra

No todo reporte es una tabla en pantalla: hay documentos que salen en papel o en **PDF** (*portable document format*) y que alguien recibe. Los tres de Muebles del Roble son la **factura** (para el cliente y para el fisco), el **remito** (*delivery note*: la constancia de lo que se entrega; en otros países se llama guía de despacho o albarán) y la **orden de compra** (para el proveedor, como la `OC/2026/0048` de Herrajes Andinos).

La idea es siempre la misma y es la que separa un ERP de una hoja de cálculo: **el dato y su aspecto viven separados**. El dato es el documento (número, cliente, líneas, impuestos); el aspecto es una **plantilla** (*template*) que dice dónde va el logotipo, cuántas columnas tiene la tabla y qué texto legal va al pie. Cambiar la plantilla no toca ningún dato, y la misma factura puede salir con la plantilla de la tienda o con la de la empresa del sur sin duplicarse.

| Documento | Datos que toma | Quién lo recibe | Qué suele personalizarse |
|---|---|---|---|
| Factura (`FAC/2026/0392`) | cliente, líneas, base, impuesto, total, vencimiento | el cliente y el fisco | logotipo, datos bancarios, texto legal |
| Remito (`ENT/2026/0298`) | cliente, dirección, productos y cantidades (sin precios) | el cliente y el transportista | firma de recibido, lotes |
| Orden de compra (`OC/2026/0048`) | proveedor, productos, cantidades, precio, fecha prometida | el proveedor | condiciones de pago, dirección de entrega |

Odoo escribe estas plantillas en **QWeb**, su lenguaje de plantillas, y su documentación sobre informes las describe como páginas web convertidas a PDF, con un *formato de papel* que fija el tamaño y los márgenes. ERPNext las llama *formatos de impresión* (*print formats*): cada tipo de documento trae uno estándar, y se personalizan con un formulario, con un constructor visual o con código. `erp-ejemplo` no genera PDF a propósito: el capítulo trata los datos y la plantilla es una decisión de presentación que no enseña nada nuevo del sistema. La factura **electrónica**, la que el fisco valida, es otro asunto: la historia completa está en el [capítulo 9](https://aaramirez.github.io/sistemas-erp/09-contabilidad-e-impuestos.html) y en [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).

## Sacar los datos: réplicas de lectura, extracciones y el almacén de datos

Mientras Amalia corre un informe grande, Abigail está confirmando un pedido en la tienda. En un ERP los dos comparten la misma base de datos, y un informe que recorre medio millón de líneas le quita velocidad a quien vende. En `erp-ejemplo` se ve con claridad: la **API** (*application programming interface*, la puerta por la que otros programas le piden datos al ERP) atiende **una petición por vez** (un cerrojo protege la base), así que un informe pesado hace esperar a todas. Los sistemas grandes tienen más recursos, pero el principio es el mismo y por eso los datos que se analizan mucho **salen** de la base viva por una de tres puertas:

*Diagrama: **Tres puertas para sacar los datos del ERP.** A la izquierda, el ERP con su base de datos viva, donde se vende y se factura. De ahí salen tres caminos hacia la derecha. Arriba, la **réplica de lectura**: una copia que se mantiene al día casi al instante y solo responde consultas; sirve para informes pesados sin molestar a la venta. En el centro, la **extracción** por la API (por ejemplo una API **REST**, *representational state transfer*, el estilo de API web de la práctica) o por archivos: un programa lee lo que necesita (por ejemplo las facturas del mes) y lo entrega a una hoja de cálculo o a un script. Abajo, el **almacén de datos**: una base aparte, ordenada para el análisis, que junta el ERP con la tienda en línea, el **CRM** (*customer relationship management*, el sistema de clientes) y el banco y guarda la historia. Cada camino indica su ventaja y su costo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-3))

1. **Réplica de lectura** (*read replica*): una copia de la base que se mantiene sincronizada y solo acepta lecturas. Los informes pesados corren ahí. PostgreSQL, por ejemplo, llama a esa capacidad *hot standby*: un servidor en espera que ejecuta consultas de solo lectura mientras reproduce los cambios del principal; su documentación avisa que los datos de la réplica llegan con un pequeño retraso. Para un informe de ayer no importa; para «cuántos pedidos van en esta hora», sí.
2. **Extracción** (*extract*): un programa pide los datos por la API o por un archivo y los guarda en otro lugar. Es lo que haces en la práctica de abajo. Es barata y sirve para análisis puntuales, pero cada extracción es una copia: envejece desde el momento en que se hace y, si lleva datos de personas, trae consigo sus obligaciones de privacidad ([«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/)).
3. **Almacén de datos** (*data warehouse*): una base separada y organizada para preguntar, que recibe datos de varios sistemas, los limpia y guarda su historia. Es lo que hace falta cuando las preguntas cruzan sistemas («¿qué vendedor trajo la oportunidad del CRM que terminó en este pedido?») o necesitan años de historia. Se estudia a fondo en [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html).

Cuándo pasar de una puerta a otra es una decisión de costo y de necesidad: con 32 empleados y 697 pedidos en cinco meses, a Muebles del Roble le alcanza con informes dentro del ERP y alguna extracción. Un operador de internet con cientos de miles de facturas al mes o una cadena con tiendas en tres ciudades llegan antes al almacén.

*Diagrama: **El camino de la extracción por API, con las cifras reales.** Dos participantes: el programa del analista y la API del ERP, con el usuario de Amalia. Uno y dos: pide las facturas y recibe 902. Tres y cuatro: pide las líneas y recibe 1.478. Después, ya en el programa, seis pasos: sin filtros suma 488.303,62; sin facturas de proveedor, 322.277,00; solo confirmadas o pagadas, 322.277,00 (no quita nada); sin saldos iniciales, 303.897,00; facturas de cliente 302.655,00 menos notas de crédito 1.242,00, da 301.413,00. A la derecha, las dos fases: extraer y filtrar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-6))

### Práctica (en la terminal): Extrae las facturas por la API REST y arma las ventas por producto y mes

Vas a hacer lo que hace un analista que no tiene acceso a la base: pedir las facturas y sus líneas a la API del ERP (al estilo de la de ERPNext) y armar la tabla con `pandas`. El diagrama de arriba muestra el camino. Necesitas el proyecto con su entorno virtual y la base creada. Abre **dos terminales** en la carpeta `erp-ejemplo`, con el entorno virtual activado. En la primera deja corriendo la API (se detiene con Ctrl+C):

```
python -m api.servidor
```

En la segunda corre el programa, que usa el usuario `acifuentes` (Amalia, solo la empresa Muebles del Roble) y está en `cap10/ventas_por_producto_y_mes.py`:

```
python -m cap10.ventas_por_producto_y_mes
```

La salida debe ser parecida a esta (el programa quita un grupo de filas en cada paso):

```
facturas leídas: 902; líneas leídas: 1478; líneas con su factura: 1478

sin filtros (todo lo que devuelve la API)                        488,303.62
sin facturas de proveedor (son compras, no ventas)               322,277.00
solo estados que cuentan: confirmada o pagada                    322,277.00
sin saldos iniciales (vienen de antes del ERP)                   303,897.00
  de ese total, facturas de cliente                              302,655.00
  de ese total, notas de crédito (se RESTAN, no se suman)          1,242.00
ventas netas = facturas de cliente - notas de crédito            301,413.00
```

1. Mira cuánto quita cada filtro y escribe la cuenta: 488.303,62 − 322.277,00 son las facturas de proveedor.
2. Abre `cap10/ventas_por_producto_y_mes.py` y comenta el filtro de saldos iniciales (la línea 46, la de `es_saldo_inicial`): el total sube de nuevo.
3. Mira la tabla final de productos por mes: el «Total» de cada mes debe coincidir con las ventas de `python -m erp.resumen` (42.463, 47.680, 67.254, 78.315 y 65.701).

**Qué observar:** el total «sin filtros» es una cifra que nadie debería usar. Faltan tres filtros: los **tipos** (las facturas de proveedor son compras y las notas de crédito **restan**: sumarlas como ventas es contarlas dos veces con el signo contrario), los **saldos iniciales** (documentos de antes del ERP) y los **estados**. El filtro de estados no quita nada en esta base porque la simulación no deja borradores; en un ERP vivo sí los hay y hay que quitarlos. Las 1.478 líneas que llegan se unen todas con una de las 902 facturas, porque la API le muestra a Amalia solo su empresa. La API REST y su paginación se estudian en [«Backend y APIs»](https://aaramirez.github.io/backend/13-rest-de-verdad.html).

## Un indicador, una definición: por qué ventas y contabilidad dicen números distintos

Volvamos a octubre. Los tres números del principio eran correctos porque cada uno usa **otra definición** de «ventas»:

*Diagrama: **Cinco maneras de contar las ventas de octubre de 2026, en US$ sin impuesto.** Cinco barras horizontales. Pedidos confirmados por fecha del pedido: 68.826,00 (lo que ventas prometió). Mercancía entregada por fecha de entrega: 73.368,00 (lo que salió del almacén). Facturas por fecha de factura: 78.343,00 (lo que se cobró en papel). Notas de crédito del mes: 28,00 (lo que se devolvió). Ventas netas, facturas menos notas: 78.315,00 (lo que dice la contabilidad). A la derecha de cada barra, la regla: qué documento, qué estados, qué fecha. La diferencia entre la primera y la última, 9.489,00, no es un error: es la distancia entre prometer, entregar y facturar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-diagrama-4))

Cada definición responde una pregunta distinta y legítima:

- **Pedidos confirmados** (por la fecha del pedido): *«¿cuánto logró vender la tienda?»*. Es el indicador de ventas y de comisiones.
- **Entregado** (por la fecha de la entrega): *«¿cuánto salió del almacén?»*. Es el indicador del almacén y de la logística.
- **Facturado** (por la fecha de la factura): *«¿cuánto se facturó?»*. Es el indicador de impuestos y de cobranza.
- **Ventas netas** (facturado menos notas de crédito): *«¿cuánto ingresó para la contabilidad?»*. Es el número de los estados financieros.

Las diferencias tienen causas concretas y nombres propios. En septiembre los pedidos (80.306) pasan por mucho a lo facturado (67.254): el pedido de Constructora Altamira por 15.000, confirmado el 21 de septiembre, se factura por hitos en **tres** facturas (4.500 el 21-09, 6.000 el 24-10 y 4.500 el 17-11), y el ERP lo cuenta como «vendido» el día que se confirmó y como «facturado» en tres meses distintos. En noviembre ocurre lo contrario: los pedidos (50.498) quedan debajo de lo facturado (66.241) porque 11.090 son facturas de proyectos (entre ellas el último hito de Altamira) y, de los 55.151 facturados por pedido, 5.108 eran pedidos de octubre. Las notas de crédito (674 en agosto, 28 en octubre, 540 en noviembre) explican las pequeñas diferencias entre el facturado y las ventas netas.

*Esta sección tiene código; si no programas, lee la tabla y las dos reglas de abajo, y salta al laboratorio.* El programa de esta lección, `cap10/cinco_numeros.py`, cuenta cada cosa por **su** fecha: el pedido por la del pedido, la mercancía por la de su entrega y la factura por la de su factura.

> **Laboratorio interactivo: Cinco números de ventas**
>
> Elige un mes (o el total de julio a noviembre) y compara cinco definiciones de «ventas»: pedidos confirmados, mercancía entregada, facturado, notas de crédito y ventas netas. Escoge una como la oficial y mira cuánto se aleja de las otras cuatro, y cuáles son las causas concretas de cada diferencia en ese mes.
>
> Datos de Muebles del Roble S.A. (US$, sin impuesto), calculados por `cap10/cinco_numeros.py`. Cada cifra usa su propia fecha: el pedido, la entrega y la factura. La mercancía entregada no incluye servicios (no salen del almacén). El pedido de Muebles del Roble Sur es de otra empresa y otra moneda, y no entra.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html#10-lab-2

### Práctica (en la terminal): Cinco números de ventas, mes por mes

Vas a calcular las cinco definiciones directamente de la base, sin API, con el mismo programa que alimenta el laboratorio. Necesitas el proyecto con su entorno virtual y la base creada. El programa está en `cap10/cinco_numeros.py`.

```
python -m cap10.cinco_numeros
```

La salida debe ser esta:

```
           pedidos  entregado  facturado    notas      netas
mes                                                         
2026-07  44,413.00  41,863.00  42,463.00     0.00  42,463.00
2026-08  46,777.00  47,704.00  48,354.00   674.00  47,680.00
2026-09  80,306.00  62,054.00  67,254.00     0.00  67,254.00
2026-10  68,826.00  73,368.00  78,343.00    28.00  78,315.00
2026-11  50,498.00  62,126.00  66,241.00   540.00  65,701.00
total   290,820.00 287,115.00 302,655.00 1,242.00 301,413.00
```

1. Compara la columna `netas` con las ventas por mes de `python -m erp.resumen`: coinciden.
2. Busca el mes en que `pedidos` supera más a `netas` y el mes en que lo supera menos.
3. Abre `cap10/cinco_numeros.py`, cambia `t.fecha_hecha` por `t.fecha` en la consulta `ENTREGADO` (la fecha en que se creó la entrega, no la de cuando salió la mercancía) y vuelve a correrlo: la columna `entregado` cambia de mes.

**Qué observar:** los **totales** de pedidos (290.820) y de netas (301.413) difieren en 10.593,00 sin que nadie se haya equivocado, y la diferencia tiene cuatro piezas exactas: 290.820 − 15.455 de pedidos que siguen abiertos (el de Constructora Altamira por 15.000, que se factura por hitos del proyecto, y 455 del 30 de noviembre) + 27.290 de facturas de los once proyectos (no pasan por el pedido) − 1.242 de notas de crédito = 301.413. Un indicador de ventas sin su definición (documento, estados, fecha) es una cifra, no un dato.

La solución no es elegir «la correcta», sino **escribir una definición y usar una sola por indicador**. Una definición completa responde cuatro preguntas:

1. **¿Qué documento?** (pedido, entrega, factura, asiento).
2. **¿Qué estados cuentan?** (¿entra el borrador?, ¿el bloqueado por crédito?, ¿el cancelado?, ¿las notas de crédito restan?).
3. **¿Qué fecha manda?** (la del documento, la de su confirmación, la de su pago).
4. **¿Qué empresa y qué moneda?** (Muebles del Roble en dólares no se suma con Muebles del Roble Sur en pesos).

Esa tarjeta, escrita y firmada por quien dirige el área, vale más que cualquier tablero.

> **Un caso real.** Un operador de internet de la región tenía tres cifras de «clientes activos» en la misma reunión mensual: la de ventas (contratos firmados), la de la red (servicios que funcionan) y la de facturación (clientes con factura del mes). Durante meses cada área defendió la suya. Cuando por fin escribieron una definición, las tres resultaron correctas para su pregunta y ninguna servía como cifra de la empresa. Acordaron un solo nombre para cada una («contratos», «servicios activos», «clientes facturados») y un cuarto, «clientes activos», definido como el cliente con al menos un servicio activo y su última factura pagada o vigente. La discusión dejó de ser sobre quién tenía la razón.

> **En la práctica.** Los grandes ERP resuelven esto con las mismas armas que `erp-ejemplo`, a otra escala. En **Odoo**, los informes se arman sobre modelos con estados y las vistas de pivote y gráfico agregan los mismos datos que se ven en la lista; en **ERPNext**, los informes aceptan filtros de empresa, rango de fechas y dimensiones contables, y un informe a la medida se escribe como consulta o como script del servidor. En **SAP S/4HANA**, **Oracle**, **Microsoft Dynamics 365** y **NetSuite**, los tableros y los informes estándar son parte del producto y, para analítica pesada, se conecta además un almacén de datos. La definición de cada indicador sigue siendo del negocio, no del software.

Lo que te llevas: **un reporte es una consulta sobre documentos con estado; definir qué estados cuentan es la mitad del indicador.**

### Pruébate

- **Casimiro cuenta US$73.368 y Amalia US$78.315 como ventas de octubre. ¿Alguno está equivocado?**
  Respuesta: No. Casimiro cuenta la mercancía por la fecha de su entrega y Amalia las facturas menos notas de crédito por la fecha de la factura. Son dos definiciones válidas de dos preguntas distintas.
- **¿Por qué la suma por dimensión analítica (302.655,00) no coincide con la contabilidad (301.413,00)?**
  Respuesta: Porque las notas de crédito, que restan 1.242,00 en la cuenta de devoluciones, no llevan dimensión. El informe analítico debe decir qué hace con lo que no tiene etiqueta.
- **Mueves el pivote de «canal por mes» a «categoría por mes». ¿Qué debe pasar con el total general?**
  Respuesta: Nada: el total no cambia al reordenar dimensiones. Si cambia, el error está en los datos o en los filtros.
- **¿Por qué una extracción sin filtros de las facturas no sirve como «las ventas»?**
  Respuesta: Mezcla facturas de proveedor (compras), notas de crédito (que restan), saldos iniciales (de antes del ERP) y, en un ERP vivo, borradores y canceladas.
- **Lorena, vendedora, ve por el ERP solo sus pedidos. ¿Por qué un informe con SQL directo le muestra los de toda la empresa?**
  Respuesta: Porque el SQL directo no pasa por el ORM y no aplica las reglas por registro del usuario; la empresa sí se filtra, pero a mano, en la consulta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre un sistema **OLTP** y uno **OLAP**?
   Pista: busca «OLTP vs OLAP».
2. ¿Qué es un **esquema en estrella** (*star schema*) y qué son una tabla de hechos y una tabla de dimensiones?
   Pista: busca «star schema fact table dimension table».
3. ¿Qué es la **captura de cambios de datos** (*change data capture*, CDC) y cómo evita extraer toda la tabla cada vez?
   Pista: busca «change data capture».
4. ¿Qué es una **dimensión de cambio lento** (*slowly changing dimension*)? Piensa en un cliente que cambia de ciudad: ¿a qué ciudad pertenecen sus ventas de hace un año?
   Pista: busca «slowly changing dimension type 2».

### Para saber más

- [Contabilidad analítica en Odoo 19: planes, cuentas y distribución (inglés)](https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/analytic_accounting.html) · referencia
- [Arquitectura de las vistas de Odoo 19, con las de pivote y gráfico (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_architectures.html) · referencia
- [Informes QWeb de Odoo 19: plantillas y formato de papel (inglés)](https://www.odoo.com/documentation/19.0/developer/reference/backend/reports.html) · referencia
- [Dimensiones contables en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/accounting-dimensions) · referencia
- [Formatos de impresión en ERPNext (inglés)](https://docs.frappe.io/erpnext/user/manual/en/print-format) · referencia
- [PostgreSQL: servidor en espera para lecturas (hot standby) (inglés)](https://www.postgresql.org/docs/current/hot-standby.html) · referencia
- [pandas.pivot_table (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.pivot_table.html) · referencia
- [«El almacén de datos», curso Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html) · lectura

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
