# Análisis de las causas de la disminución de ventas en el sector mobiliario

Equipo E__ · Análisis de Datos Básico · Estud-IA (Capa 2)

> **Cómo llenar este archivo:** borra «Escribe aquí» y responde debajo de cada pregunta. Si todavía no sabes algo, escribe **PENDIENTE:** y qué te falta confirmar. No inventes datos.

## Ficha del proyecto · versión 1

### 1. Usuario y decisión
¿Quién usará el resultado (una persona o un área) y qué va a decidir con él?


> Gerentes comerciales y directores de ventas de empresas constructoras en Medellín. Determinar si es necesario ajustar las estrategias comerciales, los precios y los incentivos de compra para mejorar las ventas de vivienda nueva.
### 2. Pregunta principal


> ¿Cómo han evolucionado las ventas de vivienda en Medellín?

### 3. Fuente de datos

> Muestra sintetica


### 4. Qué representa una fila


> Una vivienda

### 5. Periodo


> 2024-2025

### 6. Cuatro indicadores
> Nombre de cada indicador y, si ya puedes, cómo se calcula (qué se divide entre qué).

1. Variación
2. Porcentaje
3. Total de viviendas vendidas
4. Tiempo promedio de venta

### 7. Fuera de alcance
> Lo que este proyecto NO va a responder.

Determinar las causas exactas de la disminución de las ventas de vivienda

## Si alcanzas hoy (para el jueves es obligatorio)

### Dos comparaciones útiles
> Por ejemplo: por mes, por comuna, por categoría.

1. Comparación por periodo: comparar el valor de las ventas inmobiliarias entre enero y octubre de 2025 y el mismo periodo de 2026, para identificar su crecimiento o disminución.
2. Comparación por municipio: identificar cuáles municipios presentan el mayor y menor valor de ventas, así como su variación entre ambos años.

### Tres riesgos de calidad
> ¿Qué podría venir mal en los datos? ¿Qué harías si la fuente falla?

1. Registros duplicados: podrían generar una sobreestimación de las ventas. Para evitarlo, se deben identificar y validar los posibles duplicados antes de realizar los cálculos.
2. Inconsistencia en los datos: diferencias en los formatos de fechas, valores monetarios, nombres de municipios y tipos de inmueble. Para solucionarlo, se realiza un proceso de limpieza y estandarización de la información.
3. Datos faltantes o fuente no disponible: la ausencia de información podría afectar los resultados del análisis. Se recomienda conservar una copia de seguridad de la base de datos, validar los registros incompletos y documentar las limitaciones encontradas.

### Mapa de preguntas
- ¿Qué pasó? El valor de las ventas inmobiliarias en Medellín disminuyó un 68,04 %, pasando de $7.489,2 millones en 2025 a $2.393,8 millones en 2026.
- ¿Dónde o cuándo es distinto?
- ¿Qué recomendaría y con qué límites?

## Archivos del proyecto

| Archivo o carpeta | Qué contiene |
|---|---|
| [diccionario.md](diccionario.md) | Qué significa cada columna de la muestra |
| [bitacora.md](bitacora.md) | Decisiones y por qué; uso de IA |
| `datos/originales/` | La muestra tal como se descargó (no se modifica) |
| `consultas/` | Consultas SQL comentadas (sesión 3) |
| `notebooks/` | Cuadernos de Colab (sesiones 3 a 5) |
| `tablero/` | Capturas y enlace del tablero (sesión 6) |

## Reglas del repositorio

- Es **público**: nada de datos personales (nombres, cédulas, teléfonos, correos, direcciones), contraseñas ni llaves.
- Lo que está en `datos/originales/` no se modifica: se guarda tal como se descargó.
- Cada commit dice en su mensaje **qué** se decidió y **por qué**.

---

Proyecto desarrollado en Estud-IA · Capa 2 · Análisis de Datos.
