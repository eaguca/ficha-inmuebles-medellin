# Ficha automática de mercado y entorno para evaluar inmuebles en Medellín

Solución al Reto 13 de Venture One SAS en la Hackatón EstudIA 2026. Convierte 117 anuncios dispersos, repetidos y con vacíos en una **ficha de mercado y entorno por inmueble**, validada contra el cálculo manual de la empresa y lista para un tablero en Power BI. El equipo de inversión pasa de armar hojas de cálculo a mano a revisar una ficha estandarizada.

Equipo: Esteban Agudelo, William Everth Enriquez Diaz, Oscar Dario Nino Briceno, Daniela Polania Lopez y Manuela Arango Henao.

[Tablero en PDF](salidas/tablero_venture_one.pdf) · [Presentación del pitch](presentacion/presentacionpitch_venture_one_estudia.pdf) · [Cuaderno principal](ficha_mercado_entorno.ipynb)

## El problema

Antes de comprar o renovar una propiedad, Venture One necesita precios por m² de comparables, conexión con transporte, equipamientos cercanos y norma urbanística. Esa información vive dispersa en portales y geoportales, con formatos distintos, duplicados y vacíos, y se consolida a mano en hojas de cálculo que cambian en cada análisis. El proceso es lento, difícil de comparar entre analistas y no deja registro de los datos faltantes.

## Resultados

- **117 anuncios → 84 únicos → 63 válidos.** Se agruparon 33 duplicados y se marcaron 21 inválidos (20 sin estado y 1 sin área). Cada corrección quedó registrada: 71 problemas documentados en la tabla de calidad.
- **11 fichas generadas** (JSON y vista de lectura de una página) para 11 inmuebles de prueba: 8 en Medellín y 3 en Itagüí. Suman 85 comparables; 10 fichas tienen confianza media y 1, alta.
- **3 de 3 validadas** contra el cálculo manual de Venture One con `validacion/validar.py`:

| Inmueble | Estado | Comparables | Mediana $/m² | CV | Confianza | Validación |
|---|---|---:|---:|---:|---|---|
| INM-04 | habitable | 9 | $4.375.000 | 23,57 % | media | coincide con el cálculo manual |
| INM-06 | remodelado | 6 | $6.729.529 | 17,00 % | media | coincide con el cálculo manual |
| INM-09 | remodelado | 9 | $7.058.824 | 6,39 % | alta | coincide con el cálculo manual |

- **Hallazgos que la ficha hace visibles:** INM-04 se ofrece a $2,66 millones/m² frente a una mediana de $4,38 millones/m² en su zona y estado (−39 %); INM-06 se ofrece 35 % por encima de su mediana ($9,11 M frente a $6,73 M/m²). Solo 3 de los 11 inmuebles tienen una estación a 800 m o menos (todas de tranvía); el resto está entre 832 m y 1.994 m de la estación más cercana. Siete de los 11 tienen ubicación aproximada (centro del barrio), por lo que su entorno es orientativo.

## Cómo funciona

1. **Captura** — plantilla `plantilla/captura_inmuebles.xlsx` con listas desplegables, validaciones, detección de duplicados en rojo y matrícula inmobiliaria como llave propuesta.
2. **Limpieza y cálculo** — `ficha_mercado_entorno.ipynb` lee las reglas de `config/parametros.yaml` (radio, estados, tolerancias, confianza); no hay números fijos en el código. Genera las fichas y registra cada problema en la tabla de calidad.
3. **Validación** — `validacion/validar.py` compara las fichas de INM-04, INM-06 e INM-09 con `validacion/esperado.json`, calculado a mano.
4. **Decisión** — `tablero_venture_one.pbix` (y su exportación en PDF) con cinco páginas: Resumen, Ficha, Mercado, Entorno y Calidad.

Reglas principales:

| Paso | Regla |
|---|---|
| Estados | Se normalizan 13 variantes de texto a 3 estados: remodelado, habitable y por remodelar; lo que no se reconoce queda sin_clasificar |
| Duplicados | Mismo id_anuncio o misma combinación zona + área + precio; se conserva la primera aparición y se guardan los orígenes agrupados |
| Inválidos | Sin área, sin precio, precio/m² fuera de $1 a $20 millones o estado sin clasificar; no se borran, se explican |
| Comparables | Misma zona y estado, área ±30 % y distinto del propio inmueble |
| Confianza | Alta: n ≥ 5 y CV ≤ 15 %. Media: n ≥ 3 y CV ≤ 25 %. Si no, baja |
| Entorno | Distancia haversine; estaciones de metro, tranvía y metrocable y equipamientos a 800 m o menos |
| Norma | POT solo en Medellín; si falta la capa queda pendiente_capa y fuera de Medellín, no_disponible |

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `config/parametros.yaml` | Reglas editables: radio, estados, deduplicación, confianza y categorías del entorno |
| `ficha_mercado_entorno.ipynb` | Cuaderno principal: limpia, calcula, valida y exporta el modelo para Power BI |
| `datos/originales/` | Anuncios, inmuebles de prueba y capas geográficas (OSM); no se modifican |
| `datos/limpios/powerbi/` | `modelo_powerbi.xlsx` y CSV de las tablas del tablero |
| `salidas/fichas/` | 11 fichas JSON y 11 vistas de lectura `.txt` |
| `salidas/tablero_venture_one.pdf` | Tablero exportado a PDF |
| `tablero_venture_one.pbix` | Tablero en Power BI Desktop |
| `validacion/` | Cálculo manual de 3 inmuebles, valores esperados y `validar.py` |
| `docs/` | Diccionario de datos y plantilla oficial de la ficha |
| `ejemplos/ficha_ejemplo.json` | Ejemplo completo del formato de salida |
| `plantilla/captura_inmuebles.xlsx` | Propuesta de plantilla de captura con validaciones |
| `presentacion/` | Presentación del pitch en PDF |
| [`GUIA.md`](GUIA.md) | Guía de ejecución y montaje del tablero paso a paso |
| `requirements.txt` | Dependencias de Python |

## Cómo reproducirlo

1. Instala las dependencias: `pip install -r requirements.txt`.
2. Abre `ficha_mercado_entorno.ipynb` y ejecuta todas las celdas en orden. El cuaderno lee `config/parametros.yaml`, genera las fichas en `salidas/fichas/` y exporta el modelo a `datos/limpios/powerbi/`.
3. Verifica la validación: `python validacion/validar.py salidas/fichas` (debe marcar INM-04, INM-06 e INM-09 como coincidentes).
4. Para el tablero, sigue la sección 4 de [`GUIA.md`](GUIA.md): carga `datos/limpios/powerbi/modelo_powerbi.xlsx`, crea las relaciones, columnas y medidas y publica `tablero_venture_one.pbix`.

Si cambias una regla en `config/parametros.yaml`, vuelve a ejecutar el cuaderno. Ten en cuenta que el cálculo manual se hizo con la versión 1.0 de los parámetros.

## Límites

- **Capa del POT:** no se recibió. Las fichas de Medellín quedan en `pendiente_capa` y las de Itagüí en `no_disponible`. Cuando llegue `pot_tratamientos.geojson`, basta con copiarla en `datos/originales/geo/` y volver a ejecutar.
- **Fechas de publicación:** la columna `fecha` está vacía en los 117 anuncios; no se puede medir antigüedad ni liquidez.
- **Precios de cierre:** todos los precios son de pedido (`pedido`), no de cierre; la referencia es de oferta, no de venta.
- **Ubicación:** 7 de los 11 inmuebles tienen coordenada aproximada (centro del barrio); su bloque de entorno se marca como aproximado.
- **Entorno:** los equipamientos y estaciones vienen de OpenStreetMap (foto del 2026-11-13); Metroplús no se cuenta porque OSM solo tiene 1 estación mapeada y pueden faltar sitios.
- **Alcance de la ficha:** es información de mercado y entorno, no una recomendación de compra. La decisión queda en el equipo de inversión.
- **Captura:** la plantilla propuesta y el cuaderno todavía no están conectados.

## Datos y créditos

- Datos de anuncios e inmuebles: Venture One SAS (muestra de 117 anuncios de tres zonas de Medellín e Itagüí, sin datos personales).
- Capas geográficas: OpenStreetMap, ODbL; POT del Distrito de Medellín (pendiente).
- Reto 13 · Venture One SAS · Hackatón EstudIA 2026.

---

Equipo del Reto 13 · Hackatón EstudIA 2026
