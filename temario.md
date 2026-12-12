---
titulo: "Tabla de contenido"
curso: "ERP: el sistema que lleva la empresa"
url: https://aaramirez.github.io/sistemas-erp/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
