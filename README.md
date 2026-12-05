# prueba-control · CEDIS Manush

Sistema del CEDIS: lleva cada mueble desde que llega del maquilador hasta que el cliente lo recibe conforme.

Abre `index.html` (o la versión publicada en Claude, donde todo el equipo comparte los mismos datos).

## Etapas
1. **Por llegar**: con el maquilador; avisa si pasó la fecha estipulada.
2. **Revisión de calidad**: checklist de estructura (Humberto) y estética (Diseño). Aprobar libera el pago final; una falla genera una orden de reproceso.
3. **En reproceso**: folio R-###, falla, responsable (Maquilador / Manush), costo y nueva fecha.
4. **Empaque**: checklist y número de bultos; genera el aviso a Ventas para pedir la liquidación.
5. **Por liberar**: liquidación confirmada por Administración + Vo.Bo. de Coordinación. Sin liberación no sale.
6. **Por programar / Entrega programada**: local o foráneo, flete, fecha, horario, embarque (Álvaro, Brayan Daniel, Diego). Avisa si faltan piezas del mismo pedido.
7. **En ruta / Entregado**: conformidad del cliente; si no está conforme, se abre un reproceso.

## Además
- Avisos listos para copiar o abrir en WhatsApp (Administración, Ventas, cliente, maquilador).
- Programa de entregas por semana y hoja de ruta del día.
- Indicadores de 30 días: entregas a tiempo, maquiladores a tiempo, calidad a la primera, días en CEDIS, conformidad.
- Importar / exportar con las mismas 27 columnas del Programa del Tablero de Malú.
