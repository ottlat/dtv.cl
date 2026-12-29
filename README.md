# DIRECTV Chile EPG

Guía XMLTV generada desde la guía oficial de DIRECTV Chile.

## Archivos publicados

- `epg.xml`: guía XMLTV.
- `epg.xml.gz`: guía XMLTV comprimida.
- `validation.json`: resultado de validación de la última ejecución.

## Fuente

https://www.directv.cl/guia/guia.aspx

## Horarios

La programación de origen se interpreta en la zona horaria `America/Santiago` y se publica en UTC (`+0000`). El cambio entre horario de verano e invierno se calcula automáticamente.

## Actualización

GitHub Actions ejecuta la actualización cada 3 horas y permite ejecución manual desde la pestaña Actions.

El proceso valida canales, programas, identificadores y referencias antes de publicar. Si falla una extracción posterior a la primera publicación, conserva la última guía válida.
