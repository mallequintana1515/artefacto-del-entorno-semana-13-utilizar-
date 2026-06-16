# Descripcion para Moodle

## Nombre de la actividad

Semana 13: Artefacto del entorno - configuracion, depuracion y reporte rural automatico.

## Descripcion de la entrega

En esta actividad se corrigio y organizo un proyecto en Python orientado al analisis de datos de una comunidad rural. El proyecto trabaja con un archivo CSV que contiene miles de registros de produccion relacionados con leche, maiz, yuca, huevo y queso.

El objetivo fue abrir el proyecto en Visual Studio Code, verificar el entorno, explorar los datos, identificar errores en el script principal, corregirlos paso a paso, generar un reporte automatico y documentar el proceso tecnico realizado.

## Problema trabajado

Una comunidad rural necesita revisar registros de produccion para conocer:

- total producido por producto;
- ingresos estimados por producto;
- finca con mayor ingreso;
- registros con problemas de calidad;
- reporte final generado automaticamente.

El archivo principal del proyecto tenia errores intencionales. Estos errores impedian leer correctamente el CSV, validar los registros, calcular los totales, identificar la finca con mayor ingreso y generar el archivo final en la carpeta `output`.

## Trabajo realizado

Durante el desarrollo se realizaron las siguientes acciones:

1. Se verifico que el entorno de Python funcionara correctamente.
2. Se reviso la estructura del proyecto en Visual Studio Code.
3. Se exploro el archivo `data/produccion_rural.csv`.
4. Se identificaron errores en el script `src/02_reporte_rural_CON_ERRORES.py`.
5. Se corrigieron errores de rutas, variables, columnas, conversion numerica, fechas, limpieza de datos, acumulacion de totales y generacion del reporte.
6. Se ejecuto el script corregido para generar el reporte.
7. Se ejecutaron las pruebas finales del proyecto.
8. Se diligencio la bitacora tecnica de errores.
9. Se completo el informe final y la matriz de comparacion tecnica del entorno.
10. Se preparo el proyecto corregido para entrega en formato ZIP.

## Archivos principales incluidos

- `src/02_reporte_rural_CON_ERRORES.py`: script principal corregido.
- `src/03_pruebas_reporte.py`: pruebas finales del artefacto.
- `output/reporte_rural.txt`: reporte rural generado.
- `evidencias/plantilla_bitacora_errores.md`: bitacora tecnica diligenciada.
- `evidencias/informe_final.md`: informe final del artefacto.
- `docs/matriz_comparacion_entorno.md`: matriz de comparacion tecnica.
- `docs/checklist_entrega.md`: checklist de entrega completado.
- `README.md`: descripcion general y comandos del proyecto.

## Comandos ejecutados

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/02_reporte_rural_CON_ERRORES.py
python src/03_pruebas_reporte.py
```

## Resultado obtenido

El proyecto se ejecuto correctamente y genero el archivo:

```text
output/reporte_rural.txt
```

Resultados principales:

- Registros leidos: 8205
- Registros validos: 8200
- Registros invalidos: 5
- Finca con mayor ingreso estimado: La Esperanza
- Pruebas finales: superadas

## Evidencia de funcionamiento

La prueba final `python src/03_pruebas_reporte.py` confirmo que:

- se leyeron miles de registros;
- se detectaron registros invalidos;
- el resumen contiene los productos esperados;
- las cantidades e ingresos son positivos;
- se identifico la finca con mayor ingreso;
- el reporte fue creado en la carpeta `output`;
- el reporte incluye titulo y cantidad de registros invalidos.

## Criterios tecnicos cumplidos

- Funcionalidad: el proyecto abre, ejecuta scripts, lee CSV y genera reportes.
- Compatibilidad: funciona con Python estandar y archivos CSV/TXT.
- Costo: usa herramientas gratuitas como Python y Visual Studio Code.
- Organizacion: conserva carpetas separadas para datos, codigo, salidas, documentos y evidencias.
- Evidencia: incluye bitacora, informe final, matriz, checklist y reporte generado.

## Conclusion

El artefacto quedo corregido, probado y documentado. La solucion permite analizar los datos rurales de forma automatica y generar un reporte util para revisar produccion, ingresos y calidad de los registros. El entorno usado es recomendable porque es gratuito, compatible y facilita la depuracion de errores paso a paso.
