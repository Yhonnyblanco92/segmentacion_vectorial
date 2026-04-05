# Segmentacion Vectorial de Clientes

Este proyecto realiza una segmentacion vectorial de clientes a partir de su comportamiento de cobranza y pago. En lugar de clasificar solo por reglas fijas, construye un perfil textual por cliente, genera embeddings semanticos y calcula que tan parecido es cada cliente a un grupo objetivo de clientes que si pagaron en los ultimos 30 dias.

El resultado final es un archivo Excel con clientes priorizados segun su similitud con ese perfil de pago.

## Objetivo

Identificar clientes que aun no han pagado, pero que se parecen a clientes con comportamiento favorable de pago, para priorizar acciones de contacto y gestion.

## Estructura del proyecto

- `segmentacion_vectorial.ipynb`: notebook principal con todo el flujo de procesamiento.
- `clientes.csv`: dataset de entrada.
- `clientes_priorizados_vectorial.xlsx`: archivo generado con la priorizacion final.
- `requirements`: archivo reservado para dependencias, actualmente vacio.

## Datos de entrada

El archivo `clientes.csv` debe contener estas columnas:

- `cliente_id`
- `dias_mora`
- `ciudad`
- `canal_preferido`
- `intentos_contacto`
- `respondio_whatsapp`
- `pago_ultimos_30d`
- `valor_deuda`
- `segmento_actual`

Ejemplo de registros:

```csv
cliente_id,dias_mora,ciudad,canal_preferido,intentos_contacto,respondio_whatsapp,pago_ultimos_30d,valor_deuda,segmento_actual
1000,20,Medellin,sms,11,1,1,2284489,preventivo
1001,10,Manizales,sms,8,0,0,2188242,preventivo
```

## Flujo del proceso

1. Carga el archivo `clientes.csv`.
2. Valida las columnas requeridas.
3. Normaliza valores nulos y tipos de datos.
4. Construye un perfil textual para cada cliente.
5. Genera embeddings con `SentenceTransformer`.
6. Toma como grupo objetivo a los clientes con `pago_ultimos_30d = 1`.
7. Calcula la similitud coseno entre cada cliente y el vector promedio del grupo objetivo.
8. Prioriza los clientes que no pagaron, ordenandolos por similitud.
9. Clasifica el resultado en bandas: `Baja prioridad`, `Media`, `Alta` y `Muy alta`.
10. Exporta el resultado a `clientes_priorizados_vectorial.xlsx`.

## Dependencias

Segun el notebook, este proyecto utiliza al menos:

- `pandas`
- `numpy`
- `sentence-transformers`
- `scikit-learn`
- `openpyxl`
- `jupyter`

Puedes instalarlas con:

```bash
pip install pandas numpy sentence-transformers scikit-learn openpyxl jupyter
```

## Como ejecutarlo

1. Crea y activa un entorno virtual.
2. Instala las dependencias.
3. Abre el notebook:

```bash
jupyter notebook segmentacion_vectorial.ipynb
```

4. Ejecuta las celdas en orden.

Al finalizar se generara:

```text
clientes_priorizados_vectorial.xlsx
```

## Salida esperada

El Excel generado incluye, entre otras, estas columnas:

- `cliente_id`
- `score_similitud_pago`
- `segmento_vectorial`
- `perfil_textual`

Esto permite revisar tanto la prioridad asignada como la descripcion usada para construir la representacion vectorial del cliente.

## Nota actual

El notebook muestra que en una ejecucion previa falto instalar `sentence_transformers`, por lo que conviene instalar las dependencias antes de correrlo. Ademas, el archivo `requirements` aun no esta diligenciado.
