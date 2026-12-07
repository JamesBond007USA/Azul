# ORIGEN Y PROCEDENCIA DE LOS ARCHIVOS · SPRINT 15

## 1. DESCARGAS PÚBLICAS · GitHub

Archivos publicados en el repositorio público:

- **banco_preguntas.csv**
  https://github.com/JamesBond007USA/Azul/blob/main/descargas/banco_preguntas.csv

- **modelo_candidato.joblib**
  https://github.com/JamesBond007USA/Azul/blob/main/descargas/modelo_candidato.joblib

## 2. DESCARGAS PRIVADAS · Repositorio Nauzet

**Seleccionamos estas versiones como referencias de trabajo:**

- **banco_preguntas.csv → Sprint 16 → carpeta descargas**
  https://github.com/nauzetramos007-alt/Azul/blob/main/sprint-16/descargas/banco_preguntas.csv

- **modelo_candidato.joblib → Sprint 15**
  https://github.com/nauzetramos007-alt/Azul/blob/main/sprint-15/modelo_candidato.joblib

## 3. PROCEDENCIA CORRECTA DE LOS TRES ARCHIVOS

| Archivo | Procedencia | Función |
|---|---|---|
| `asistente_fp.sqlite` | Sprint 14 | Entrada |
| `banco_preguntas.csv` | Sprint 16 (referencia seleccionada) | Entrada |
| `modelo_candidato.joblib` | Sprint 15 | Salida del entrenamiento |

## 4. RUTAS DE LOS ARCHIVOS EN LAS ENTREGAS

**Base de datos SQLite:**

`Proyecto_S14_Rev_OK\sprint-14\datos\db\asistente_fp.sqlite`

También puede existir una copia en `descargas`.

**Banco de preguntas:**

`Proyecto_S14_Rev_OK\sprint-14\banco_preguntas.csv`

Como referencia alternativa seleccionada, utilizamos el banco publicado en Sprint 16.

**Modelo entrenado:**

`Proyecto_S15_Rev_OK\modelo_candidato.joblib`

## 5. FUNCIONAMIENTO DEL CUADERNO `03_modelos.ipynb`

El cuaderno del Sprint 15 distingue dos archivos de entrada y uno de salida:

1. `asistente_fp.sqlite`: se utiliza como entrada.
2. `banco_preguntas.csv`: se utiliza como entrada.
3. `modelo_candidato.joblib`: se genera durante el entrenamiento en la **celda 21** y se comprueba posteriormente en la **celda 23**.

**IMPORTANTE:** No es necesario descargar previamente `modelo_candidato.joblib` si se va a generar ejecutando el entrenamiento.

## 6. CONCLUSIÓN

- Utilizar la base de datos original del Sprint 14.
- Utilizar el banco de preguntas seleccionado del Sprint 16.
- Generar el modelo candidato mediante el cuaderno `03_modelos.ipynb` del Sprint 15.
- Comprobar el archivo generado al finalizar la ejecución.

**Criterio:** mantener la trazabilidad de los archivos y evitar utilizar versiones de procedencia desconocida.
