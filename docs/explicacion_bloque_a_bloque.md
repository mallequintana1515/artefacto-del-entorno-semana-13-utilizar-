# Explicacion bloque a bloque del script principal

Archivo explicado: `src/02_reporte_rural_CON_ERRORES.py`

Este script genera un reporte automatico a partir del archivo `data/produccion_rural.csv`. El programa lee los datos, limpia registros con errores, calcula produccion e ingresos por producto, identifica la finca con mayor ingreso y crea el archivo final `output/reporte_rural.txt`.

## Bloque 1: Rutas del proyecto

En este bloque se definen las rutas principales del proyecto:

```python
BASE_DIR = Path(__file__).resolve().parent.parent
DATA_FILE = BASE_DIR / "data" / "produccion_rural.csv"
OUTPUT_FILE = BASE_DIR / "output" / "reporte_rural.txt"
```

`BASE_DIR` representa la carpeta principal del proyecto. Desde esa carpeta se construye la ruta del archivo CSV y la ruta donde se guarda el reporte final.

Error corregido:

El codigo buscaba `data/produccion.csv`, pero el archivo real se llama `produccion_rural.csv`. Tambien usaba la carpeta `outputs`, pero la carpeta correcta es `output`.

Solucion:

Se corrigieron las rutas para usar el nombre real del CSV y la carpeta correcta de salida.

Importancia del bloque:

Si una ruta esta mal escrita, Python no puede encontrar el archivo y el programa se detiene con un `FileNotFoundError`.

## Bloque 2: Lectura del CSV

Este bloque contiene la funcion `leer_csv`.

```python
def leer_csv(ruta_archivo):
    with ruta_archivo.open("r", encoding="utf-8", newline="") as archivo:
        lector = csv.DictReader(archivo)
        filas = list(lector)
    return filas
```

La funcion abre el archivo CSV y usa `csv.DictReader` para convertir cada fila en un diccionario. Esto permite acceder a los datos usando el nombre de la columna, por ejemplo `registro["producto"]` o `registro["cantidad"]`.

Error corregido:

La funcion guardaba los datos en la variable `filas`, pero intentaba retornar `registros`, una variable que no existia.

Solucion:

Se cambio el retorno a `return filas`.

Importancia del bloque:

Este bloque es la entrada de datos del programa. Si no se leen los registros, no se puede limpiar, analizar ni generar el reporte.

## Bloque 3: Conversion numerica

Este bloque contiene la funcion `convertir_a_numero`.

```python
def convertir_a_numero(valor):
    try:
        return float(valor)
    except (TypeError, ValueError):
        return None
```

Los datos que vienen de un CSV se leen como texto. Por eso una cantidad como `"25.5"` debe convertirse a numero decimal `25.5` para poder hacer calculos.

Error corregido:

Antes se usaba directamente `float(valor)`. Si el valor estaba vacio o tenia texto invalido, el programa fallaba con `ValueError`.

Solucion:

Se agrego `try/except` para controlar el error. Si el dato no se puede convertir, la funcion devuelve `None`.

Importancia del bloque:

Permite detectar datos numericos invalidos sin detener todo el programa.

## Bloque 4: Validacion de fechas

Este bloque contiene la funcion `fecha_valida`.

```python
def fecha_valida(texto_fecha):
    try:
        datetime.strptime(texto_fecha, "%Y-%m-%d")
        return True
    except (TypeError, ValueError):
        return False
```

La funcion revisa si la fecha tiene el formato correcto. En este proyecto el CSV usa el formato:

```text
YYYY-MM-DD
```

Ejemplo:

```text
2026-03-15
```

Error corregido:

El programa validaba fechas con el formato `%d/%m/%Y`, pero el CSV tiene fechas con el formato `%Y-%m-%d`.

Solucion:

Se cambio el formato de validacion a `%Y-%m-%d`.

Importancia del bloque:

Ayuda a detectar registros con fechas mal escritas o imposibles.

## Bloque 5: Limpieza de datos

Este bloque contiene la funcion `limpiar_registros`.

```python
def limpiar_registros(registros):
    validos = []
    invalidos = []
```

La funcion recorre todos los registros y los separa en dos listas:

- `validos`: registros que se pueden usar para calcular el reporte.
- `invalidos`: registros con problemas de calidad.

Un registro se considera invalido cuando:

- la cantidad no se puede convertir a numero;
- el precio no se puede convertir a numero;
- la cantidad es menor o igual a cero;
- el precio es menor o igual a cero;
- la fecha no tiene formato valido;
- la finca esta vacia;
- el producto esta vacio.

Error corregido:

El codigo usaba una columna mal escrita: `cantida` en lugar de `cantidad`. Tambien tenia una regla incorrecta porque enviaba cantidades negativas a la lista de registros validos.

Solucion:

Se cambio el nombre de la columna a `cantidad` y se ajustaron las condiciones para enviar a invalidos los registros con cantidad o precio incorrecto.

Importancia del bloque:

La limpieza de datos evita que los calculos se hagan con informacion incorrecta.

## Bloque 6: Analisis por producto

Este bloque contiene la funcion `analizar_por_producto`.

```python
def analizar_por_producto(registros_validos):
    resumen = {}
```

La funcion agrupa la informacion por producto y calcula:

- cantidad total producida;
- ingreso total estimado;
- numero de registros por producto.

Para cada registro valido se toma:

```python
producto = registro["producto"]
cantidad = registro["cantidad"]
precio = registro["precio_unitario"]
```

Luego se suma:

```python
resumen[producto]["cantidad_total"] += cantidad
resumen[producto]["ingreso_total"] += cantidad * precio
resumen[producto]["registros"] += 1
```

Error corregido:

El codigo reemplazaba la cantidad total con cada registro, en vez de acumularla.

Solucion:

Se cambio:

```python
resumen[producto]["cantidad_total"] = cantidad
```

por:

```python
resumen[producto]["cantidad_total"] += cantidad
```

Importancia del bloque:

Este bloque produce el resumen principal del reporte rural.

## Bloque 7: Finca con mayor ingreso

Este bloque contiene la funcion `calcular_finca_mayor_ingreso`.

```python
def calcular_finca_mayor_ingreso(registros_validos):
    ingresos = {}
```

La funcion calcula el ingreso total de cada finca. Para cada registro multiplica:

```python
ingreso = registro["cantidad"] * registro["precio_unitario"]
```

Despues acumula ese valor por finca:

```python
ingresos[finca] = ingresos.get(finca, 0) + ingreso
```

Finalmente selecciona la finca con mayor ingreso:

```python
finca_mayor = max(ingresos, key=ingresos.get)
```

Error corregido:

El codigo calculaba `finca_mayor`, pero intentaba retornar `finca_mas_alta`, una variable que no existia.

Solucion:

Se retorno la variable correcta:

```python
return finca_mayor, ingresos[finca_mayor]
```

Importancia del bloque:

Permite identificar cual finca genero el mayor ingreso estimado.

## Bloque 8: Generacion del reporte

Este bloque contiene la funcion `generar_reporte`.

La funcion crea una lista llamada `lineas`, agrega el titulo del reporte, el resumen por producto, la finca con mayor ingreso y el total de registros invalidos.

Antes de escribir el archivo se asegura de que exista la carpeta de salida:

```python
OUTPUT_FILE.parent.mkdir(parents=True, exist_ok=True)
```

Luego escribe el archivo:

```python
with OUTPUT_FILE.open("w", encoding="utf-8") as archivo:
    archivo.write("\n".join(lineas))
```

Error corregido:

El programa no garantizaba que la carpeta de salida existiera antes de escribir el reporte.

Solucion:

Se agrego la creacion de la carpeta con `mkdir`.

Importancia del bloque:

Este bloque produce el archivo final que se entrega como evidencia: `output/reporte_rural.txt`.

## Bloque 9: Funcion principal

Este bloque contiene la funcion `main`.

```python
def main():
    print("Generando reporte rural...")
    registros = leer_csv(DATA_FILE)
    validos, invalidos = limpiar_registros(registros)
    resumen = analizar_por_producto(validos)
    finca_mayor, ingreso_mayor = calcular_finca_mayor_ingreso(validos)
    ruta_reporte = generar_reporte(resumen, invalidos, finca_mayor, ingreso_mayor)
```

La funcion principal coordina todo el proceso:

1. Lee el archivo CSV.
2. Limpia los registros.
3. Calcula el resumen por producto.
4. Calcula la finca con mayor ingreso.
5. Genera el reporte final.
6. Muestra en pantalla los resultados.

Error corregido:

En `main()` se llamaba una funcion llamada `analizar_productos`, pero esa funcion no existia. La funcion correcta se llama `analizar_por_producto`.

Solucion:

Se cambio la llamada por:

```python
resumen = analizar_por_producto(validos)
```

Importancia del bloque:

Es el punto de entrada del programa. Sin este bloque, las funciones existirian, pero no se ejecutaria el flujo completo.

## Resultado final del script

Despues de corregir los bloques, el programa genero el reporte correctamente.

Resultado obtenido:

- Registros leidos: 8205
- Registros validos: 8200
- Registros invalidos: 5
- Reporte generado: `output/reporte_rural.txt`
- Pruebas finales: superadas

## Conclusion

La division por bloques ayudo a corregir el proyecto de forma ordenada. Cada bloque tiene una responsabilidad especifica: rutas, lectura, conversion, validacion, limpieza, analisis, reporte y ejecucion principal. Esta organizacion facilita encontrar errores, corregirlos y comprobar que la solucion funciona correctamente.
