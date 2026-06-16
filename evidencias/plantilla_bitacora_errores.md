# Bitacora tecnica de errores

## Datos del estudiante

Nombre: mallerli yesica Doralba  
Grupo: 1  
Fecha: 2026-06-12  
Entorno utilizado: Visual Studio Code, terminal integrada y Python  
Sistema operativo: Windows

## Registro de errores corregidos

| No. | Error encontrado | Mensaje mostrado por Python | Linea o bloque | Causa identificada | Solucion aplicada | Como verifique que funciono |
|---:|---|---|---|---|---|---|
| 1 | Ruta incorrecta del archivo CSV | `FileNotFoundError: No such file or directory: data/produccion.csv` | Bloque 1: rutas del proyecto | El programa buscaba un archivo llamado `produccion.csv`, pero en la carpeta `data` el archivo correcto es `produccion_rural.csv`. | Cambie la ruta del archivo de datos a `data/produccion_rural.csv`. | Ejecute nuevamente el programa y ya pudo encontrar el archivo CSV. |
| 2 | Ruta incorrecta de la carpeta de salida | El reporte no se generaba en la ruta esperada `output/reporte_rural.txt` | Bloque 1: rutas del proyecto | El codigo usaba la carpeta `outputs`, pero la carpeta correcta del proyecto se llama `output`. | Cambie la ruta de salida a `output/reporte_rural.txt`. | La prueba final confirmo que el reporte quedo en la carpeta correcta. |
| 3 | Variable incorrecta al retornar datos | `NameError: name 'registros' is not defined` | Bloque 2: lectura del CSV | La funcion guardaba la informacion en la variable `filas`, pero intentaba devolver una variable llamada `registros` que no existia. | Cambie `return registros` por `return filas`. | La funcion `leer_csv` retorno correctamente la lista de registros. |
| 4 | Conversion numerica sin control de errores | `ValueError` al convertir datos vacios o texto a numero | Bloque 3: conversion numerica | Algunos datos del CSV pueden venir vacios o con texto invalido, y `float()` no puede convertirlos directamente. | Agregue manejo de errores con `try/except` para devolver `None` cuando el dato no sea valido. | El programa ya no se detuvo por datos invalidos y pudo clasificarlos correctamente. |
| 5 | Formato de fecha incorrecto | Fechas validas eran marcadas como invalidas | Bloque 4: validacion de fechas | El CSV usa fechas con formato `YYYY-MM-DD`, pero el programa estaba validando con formato `DD/MM/YYYY`. | Cambie el formato de validacion a `%Y-%m-%d`. | Al ejecutar la limpieza, se conservaron los registros validos y solo se marcaron los problematicos. |
| 6 | Nombre de columna mal escrito | `KeyError: 'cantida'` | Bloque 5: limpieza de datos | La columna real del CSV se llama `cantidad`, pero el codigo intentaba leer `cantida`. | Cambie `registro["cantida"]` por `registro["cantidad"]`. | El programa pudo leer la cantidad de cada registro sin detenerse. |
| 7 | Regla incorrecta para registros invalidos | No mostraba siempre un error, pero producia resultados incorrectos | Bloque 5: limpieza de datos | Las cantidades negativas se estaban enviando a registros validos, cuando debian marcarse como invalidas. | Ajuste la regla para que cantidad o precio vacio, negativo o igual a cero se clasifique como invalido. | El resultado final mostro 8200 registros validos y 5 registros invalidos. |
| 8 | Acumulacion incorrecta de cantidad total | Los totales por producto no se sumaban bien | Bloque 6: analisis de productos | El codigo reemplazaba la cantidad total en cada vuelta, en lugar de sumarla. | Cambie la asignacion por `+=` para acumular las cantidades. | Las pruebas confirmaron cantidades positivas para leche, maiz, yuca, huevo y queso. |
| 9 | Variable incorrecta para finca mayor | `NameError: name 'finca_mas_alta' is not defined` | Bloque 7: finca con mayor ingreso | El codigo calculaba `finca_mayor`, pero intentaba retornar `finca_mas_alta`, una variable que no existia. | Cambie el retorno por `return finca_mayor, ingresos[finca_mayor]`. | El programa identifico correctamente la finca con mayor ingreso estimado. |
| 10 | Nombre incorrecto de funcion en la funcion principal | `NameError: name 'analizar_productos' is not defined` | Bloque 9: funcion principal | La funcion definida se llamaba `analizar_por_producto`, pero en `main()` se llamaba `analizar_productos`. | Cambie la llamada por `analizar_por_producto(validos)`. | El script genero el reporte completo sin errores. |

## Reflexion tecnica

1. ¿Cual fue el error mas dificil de corregir?

El error mas dificil fue el de la limpieza de datos, porque no todos los errores aparecen como mensajes en la terminal. Algunos errores son logicos: el programa puede ejecutarse, pero los resultados salen mal si las condiciones no estan bien definidas.

2. ¿Que aprendiste sobre lectura de errores en la terminal?

Aprendi que la terminal muestra informacion muy importante para corregir un programa: el tipo de error, el archivo donde ocurre y la linea exacta. Leer el mensaje completo ayuda a encontrar la causa sin cambiar partes innecesarias del codigo.

3. ¿Por que es importante probar despues de cada cambio?

Es importante probar despues de cada cambio porque asi se confirma si la solucion funciono. Tambien permite encontrar el siguiente error de forma ordenada, sin mezclar varios problemas al mismo tiempo.

4. ¿Que ventaja tiene organizar el proyecto en carpetas?

Organizar el proyecto en carpetas facilita el trabajo porque separa los datos, el codigo, los documentos, las evidencias y los resultados. Esto hace que el proyecto sea mas claro, mas facil de revisar y mas profesional para entregar.

## Evidencia de prueba final

Comandos ejecutados:

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/02_reporte_rural_CON_ERRORES.py
python src/03_pruebas_reporte.py
```

Resultado obtenido:

- Registros leidos: 8205
- Registros validos: 8200
- Registros invalidos: 5
- Reporte generado: `output/reporte_rural.txt`
- Pruebas finales: superadas
