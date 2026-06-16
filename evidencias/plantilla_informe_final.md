# Informe final del artefacto

## 1. Nombre del proyecto

Artefacto del entorno: reporte rural automatico.

## 2. Problema contextual

Una comunidad rural necesita analizar miles de registros de produccion relacionados con leche, maiz, yuca, huevo y queso. La informacion se encuentra en archivos CSV y debe procesarse para conocer la produccion total, los ingresos estimados, la finca con mayor ingreso y los registros que presentan problemas de calidad.

El proyecto resuelve este problema mediante un script en Python que lee los datos, limpia registros invalidos, calcula resumenes por producto y genera un reporte automatico en texto plano.

## 3. Entorno utilizado

- IDE o editor: Visual Studio Code
- Version de Python: 3.13.7
- Sistema operativo: Windows
- Herramientas usadas: terminal integrada de VS Code, archivos CSV y scripts de Python

## 4. Comandos ejecutados

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/02_reporte_rural_CON_ERRORES.py
python src/03_pruebas_reporte.py
```

El primer comando verifico que el entorno y las carpetas principales existieran.  
El segundo comando permitio revisar las columnas y registros del archivo CSV.  
El tercer comando genero el reporte rural despues de corregir el script.  
El cuarto comando ejecuto las pruebas finales del proyecto.

## 5. Resultado obtenido

Se genero correctamente el archivo:

```text
output/reporte_rural.txt
```

El reporte contiene:

- resumen por producto;
- cantidad total producida;
- ingreso estimado por producto;
- cantidad de registros por producto;
- finca con mayor ingreso estimado;
- cantidad de registros invalidos detectados.

Resultados principales:

- Registros leidos: 8205
- Registros validos: 8200
- Registros invalidos: 5
- Finca con mayor ingreso estimado: La Esperanza
- Pruebas finales: superadas

## 6. Errores corregidos

Durante la depuracion se corrigieron los siguientes errores principales:

1. Ruta incorrecta del archivo CSV.
2. Ruta incorrecta de la carpeta de salida.
3. Variable mal nombrada al retornar los datos leidos.
4. Conversion numerica sin manejo de valores invalidos.
5. Formato de fecha diferente al formato real del CSV.
6. Nombre de columna mal escrito.
7. Regla incorrecta para clasificar registros validos e invalidos.
8. Acumulacion incorrecta de cantidades por producto.
9. Variable incorrecta al retornar la finca con mayor ingreso.
10. Nombre incorrecto de funcion en la funcion principal.

Estas correcciones permitieron que el programa leyera los datos, limpiara registros problematicos, calculara los totales y generara el reporte final.

## 7. Comparacion tecnica del entorno

| Criterio | Valoracion 1 a 5 | Justificacion tecnica |
|---|---:|---|
| Funcionalidad | 5 | El entorno permitio abrir el proyecto, editar codigo, ejecutar scripts, leer el CSV y generar el reporte. |
| Compatibilidad | 5 | El proyecto funciono en Windows con Python 3.13.7 y utiliza librerias estandar como `csv`, `pathlib` y `datetime`. |
| Costo | 5 | Se trabajo con herramientas gratuitas como Python y Visual Studio Code. |
| Facilidad de uso | 4 | La terminal integrada y el explorador de archivos facilitaron encontrar errores y resultados. |
| Rendimiento | 5 | El entorno proceso 8205 registros sin bloquearse. |
| Depuracion | 5 | Los mensajes de error de Python ayudaron a ubicar archivo, linea y causa del problema. |
| Organizacion | 5 | La estructura por carpetas separa datos, codigo, documentos, evidencias y salidas. |
| Recomendacion final | 5 | Se recomienda este entorno para proyectos similares porque es gratuito, claro y suficiente para analisis de datos CSV. |

## 8. Conclusion

Si recomendaria este entorno para proyectos de analisis de datos rurales. Visual Studio Code permite revisar carpetas, editar codigo y usar la terminal integrada de forma sencilla. Python permite procesar archivos CSV sin necesidad de herramientas pagas ni dependencias externas obligatorias.

El proyecto quedo corregido, documentado y probado. Ademas, la organizacion por carpetas facilita entregar evidencias como la bitacora, el informe, la matriz tecnica, el reporte generado y las pruebas finales.
