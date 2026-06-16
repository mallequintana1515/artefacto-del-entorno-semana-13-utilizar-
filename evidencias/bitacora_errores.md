# Bitacora tecnica de errores

## Datos del estudiante

Nombre: Pendiente por completar  
Grupo: Pendiente por completar  
Fecha: 2026-06-12  
Entorno utilizado: Visual Studio Code, terminal integrada y Python  
Sistema operativo: Windows

## Registro de errores corregidos

| No. | Error encontrado | Mensaje mostrado por Python | Linea o bloque | Causa identificada | Solucion aplicada | Como verifique que funciono |
|---:|---|---|---|---|---|---|
| 1 | Ruta incorrecta del CSV | `FileNotFoundError: ... data\\produccion.csv` | Bloque 1 | El archivo real se llama `produccion_rural.csv` | Cambie la ruta a `data/produccion_rural.csv` | El script pudo leer 8205 registros |
| 2 | Carpeta de salida incorrecta | Prueba indicaba ruta distinta a `output/reporte_rural.txt` | Bloque 1 | Se usaba `outputs` en vez de `output` | Cambie la ruta a `output/reporte_rural.txt` | La prueba confirmo la ruta esperada |
| 3 | Variable retornada inexistente | `NameError: name 'registros' is not defined` | Bloque 2 | La funcion creaba `filas` pero retornaba `registros` | Retorne `filas` | `leer_csv` devolvio la lista de registros |
| 4 | Conversion numerica fragil | `ValueError` ante datos vacios o texto | Bloque 3 | `float(valor)` no manejaba datos invalidos | Agregue `try/except` y retorno `None` si falla | La limpieza detecto registros invalidos sin detenerse |
| 5 | Formato de fecha incorrecto | Fechas validas eran tratadas como invalidas | Bloque 4 | El CSV usa `YYYY-MM-DD`, no `DD/MM/YYYY` | Cambie el formato a `%Y-%m-%d` | Se conservaron mas de 7000 registros validos |
| 6 | Nombre de columna incorrecto | `KeyError: 'cantida'` | Bloque 5 | La columna real es `cantidad` | Cambie `cantida` por `cantidad` | La limpieza proceso todos los registros |
| 7 | Regla de limpieza invertida | Resultados logicos incorrectos | Bloque 5 | Cantidades negativas se estaban agregando a validos | Marque cantidad/precio no positivos como invalidos | Se detectaron 5 registros invalidos |
| 8 | Acumulacion incorrecta por producto | Totales de cantidad incompletos | Bloque 6 | Se reemplazaba `cantidad_total` en cada fila | Use `+=` para acumular | Las pruebas confirmaron cantidades positivas por producto |
| 9 | Variable incorrecta en finca mayor | `NameError: name 'finca_mas_alta' is not defined` | Bloque 7 | Se retornaba una variable que no existia | Retorne `finca_mayor` | Se identifico `La Esperanza` como finca con mayor ingreso |
| 10 | Funcion llamada con nombre incorrecto | `NameError: name 'analizar_productos' is not defined` | Bloque 9 | La funcion real se llama `analizar_por_producto` | Cambie la llamada en `main` | El script principal finalizo correctamente |

## Reflexion tecnica

1. El error mas dificil fue el de limpieza, porque no siempre detiene el programa; puede producir resultados incorrectos si la regla logica esta mal.

2. Aprendi que el mensaje de la terminal indica el archivo, la linea y el tipo de error, lo cual ayuda a corregir por pasos.

3. Probar despues de cada cambio es importante porque confirma si la correccion resolvio el problema o si aparecio el siguiente error.

4. Organizar el proyecto en carpetas facilita encontrar datos, codigo, salidas, documentos y evidencias sin mezclar archivos.
