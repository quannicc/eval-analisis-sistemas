# EVAL · Análisis y diseño de un sistema de información

Análisis y diseño de un sistema para una distribuidora de envases que recibe pedidos por su local, su tienda web y WhatsApp. La propuesta une pedido, stock, pago y despacho en un solo flujo.

Proyecto en equipo de tres personas para la asignatura Análisis y Diseño de Sistemas de Información, Universidad Central de Chile, 2026.

**Prototipo navegable:** https://eval-distribuidora.netlify.app (datos ficticios, pago y DTE simulados)

![Inicio del prototipo](prototipo/01-inicio.jpg)

## Problema y propuesta

Cada canal registraba sus pedidos por separado y la tienda web no estaba conectada con la bodega, por lo que era posible vender productos sin stock.

La regla central del diseño es que **ninguna venta se cobra sin stock verificado y reservado**, donde `Disponible = Físico − Reservado`.

## Diagramas de flujo de datos

El proceso inicial se rediseñó para validar el stock antes de vender y separar el pago del cliente del pago a proveedores.

**Nivel contextual**
![DFD contextual](diagramas/01-dfd-contextual.png)

**Nivel cero propuesto**
![DFD nivel cero propuesto](diagramas/03-dfd-nivel-0-propuesto.png)

**Nivel hijo: gestionar productos y stock**
![DFD hijo](diagramas/04-dfd-hijo-productos-stock.png)

También están el [nivel cero inicial](diagramas/02-dfd-nivel-0-inicial.png), el [DFD físico](diagramas/05-dfd-fisico.png) y sus [diagramas hijos](diagramas/06-dfd-fisico-hijos.png).

## Casos de uso

Catorce casos de uso en el nivel azul, vinculados con los procesos del DFD.

![Casos de uso nivel azul](diagramas/09-casos-uso-azul.png)

Otros niveles: [blanco](diagramas/07-casos-uso-blanco.png) y [cometa](diagramas/08-casos-uso-cometa.png).

## Diagramas de actividades

**Recibir ticket de bodega y validar stock**
![Actividad: validar stock](diagramas/10-actividad-validar-stock.png)

**Pagar pedido y emitir documento tributario**
![Actividad: pago y DTE](diagramas/11-actividad-pago-dte.png)

## Prototipo

| Catálogo | Verificación de stock |
|---|---|
| ![Catálogo](prototipo/02-catalogo.jpg) | ![Verificación de stock](prototipo/03-verificacion-stock.jpg) |

| Bodega | Reportes |
|---|---|
| ![Bodega](prototipo/05-bodega.jpg) | ![Reportes](prototipo/08-reportes.jpg) |

Más pantallas en la carpeta [`prototipo`](prototipo).

## Herramientas

Lucidchart, UML, DFD, HTML5, CSS3, JavaScript y Netlify.
